# ADR-18: LBAC for logs and traces

- Status: Proposed
- Date: 2026-10-10, revised 2026-12-13 (D44), 2026-12-14 (D50) and 2026-12-20 (D79)
- Tickets: PMM-15567 (follow-up epic to be created)

## Context

PMM's label-based access control (LBAC) stores each role as a PromQL series selector:
- matchers inside a role are ANDed, and a user's roles are ORed;
- a role with an empty filter means full access.

For paths it covers, the nginx auth subrequest passes the user's selectors downstream in `X-Proxy-Filter`. vmproxy applies them to VictoriaMetrics, and qan-api2 turns them into SQL, using labels that pmm-managed copies into each QAN row at ingest.

Logs and traces carry only identity IDs (ADR-02). The labels roles match on live in PostgreSQL. ADR-07 makes logs Admin-only until this ADR is implemented.

Three facts on `main` shape the decision:
- Since 3.11.0, service-account tokens and anonymous requests are refused on LBAC-covered paths while access control is enabled (PMM-15339).
- Every node's service account has the Admin role, and a node registered with an existing token reuses it, so a token doesn't always identify one node.
- Real-Time Analytics already evaluates selectors against inventory labels in pmm-managed.

## Options

1. **A PMM query API.** It turns the user's selectors into an allow-list of service and node IDs from inventory, and binds that list as SQL parameters.
2. **Stamp LBAC labels onto records at ingest,** then translate selectors into SQL over them, as QAN does.
3. **ClickHouse row policies,** one per PMM role.
4. **A SQL-rewriting proxy** in front of ClickHouse, or Grafana-side controls only.

## Decision

Option 1, with node identity verified at ingest.

1. **Ingest.**
   - A PMM-issued node token (PMM-15320, 3.13.0) belongs to exactly one node. For such a token the auth server returns the node's id in a response header, and nginx passes it to the server collector (D79).
   - The collector compares it with the record's `pmm.node_id`. When they are equal the record is marked `pmm.identity_verified=true`. It sets `pmm.node_id` to the token's node; a differing value the sender wrote is kept in `pmm.sent_node_id` and the record stays unverified, so it shows (D91).
   - Any other credential, such as an Admin's or a Grafana token that several nodes share, can't be tied to one node. Those records keep the sender's `pmm.node_id` and are marked `pmm.identity_verified=false`. The server sets the attribute in both cases.
   - A node token can't change labels, roles or settings, so verification is a security boundary for the nodes that hold one. Legacy Grafana Admin tokens can; retiring them (PMM-15340) is a prerequisite for opening logs to non-Admins.
2. **Query.** `/v1/logs:search` and `/v1/traces:search` take structured filters only: time, node, service, app, severity and text. Both are LBAC-covered paths.
3. **Resolution.**
   - Selectors are evaluated with Prometheus matcher semantics (anchored regexes; a missing label equals `""`), by the evaluator Real-Time Analytics uses, moved to a shared package.
   - A service is allowed when the selector matches `MergeLabels(node, service)` and also `MergeLabels(node, service, agent)` for each of its agents: metrics carry agent labels, and a role must not read the logs of a service whose metrics it can't see. A node is allowed when the selector matches `MergeLabels(node)` and `MergeLabels(node, agent)` for each agent that monitors the node itself.
   - The allow-list is computed for each request, with no cache, and passed to ClickHouse as one typed array or as external data.
   - Traces are filtered by node only: the node collector removes a sender's `pmm.service_id`, so a span has no trustworthy service key.
   - The resulting predicate is `(PmmServiceId, PmmNodeId) IN {allowed pairs} OR (PmmServiceId = '' AND PmmNodeId IN {allowed nodes})`.
   - For restricted users it also requires `pmm.identity_verified=true`. Records without it, including everything stored before ingest verification ships, are visible to Admins only.
4. **Fail closed.**
   - While access control is disabled (the default, `AccessControlEnabledDefault = false`), `/v1/logs` and `/v1/traces` stay Admin-only (ADR-23).
   - Opening them to non-Admins is a setting of its own, `otel.access_roles_enabled`, off by default. Until it is on, the two paths behave exactly as before this ADR: Admin-only, tokens accepted, no filters, whether access control is on or off. So an upgrade changes nothing for anyone.
   - Non-Admins never see unverified records or PMM Server's own logs, whatever their role. The services learn from the auth server's existing `X-Proxy-Admin` header whether the caller is an Admin, and require `pmm.identity_verified=true` for everyone else, also for a user with full access. Turning access control on doesn't do it: the default role has full access, and the pmm-ha chart turns access control on by default, so it would show every Viewer every log.
   - `/v1/logs` and `/v1/traces` are LBAC-covered paths. On them the auth server sends the header in every state, with an explicit "no filters" value for full access. The services act on the headers alone and deny a request that arrives without the filter header. The generic `/v1/` nginx location sets both headers from the auth response, so no route can pass a client's own value.
   - Any selector that doesn't parse means deny.
   - With the setting on, service-account tokens are refused on these paths, as on every LBAC-covered path since 3.11.0. That includes Admin tokens. An open branch, `PMM-15534-token-access-roles`, would filter tokens by role instead; if it merges, this rule follows it.
5. **Defaults.** A PMM UI log explorer uses the API. There is no Grafana OTEL datasource (ADR-23).

Options 2–4 were rejected for these reasons:
- Labels stamped at ingest freeze access at write time.
- Row policies need per-request identity in ClickHouse, and sync on every role and inventory change.
- Any divergence between a rewriting proxy's SQL parser and ClickHouse's is a bypass.
- Grafana-side controls are not a security boundary.

## Consequences

- **Access follows current labels:**
  - revoking a role hides old logs at once;
  - logs of a deleted service become invisible to restricted users;
  - node-level logs need node labels, as node metrics do today. A negative matcher, such as `environment!="dev"`, matches every node that lacks the label, for logs as for metrics.
- **Partial traces.** A trace that crosses nodes returns only the spans of nodes the user may see, and is marked partial. A role scoped to services sees a span only when its selector also matches the span's node.
- **Shared code.** The selector evaluator is shared with Real-Time Analytics.
- **Automation.** A script that reads logs with a service-account token stops working when `otel.access_roles_enabled` is turned on.
- **Existing fleets.** A node registered before 3.13.0 holds a Grafana Admin token and sends unverified records until PMM-15340 issues it a node token, or until it is registered again. Until then its logs stay Admin-only.
- **Who sees what once the setting is on.** Every user sees the logs their roles match, an Admin with a filtered role included. A user with the default "Full access" role sees every verified log, so the settings page says what the switch does before it is turned.
- **The token's limits.** Whoever holds a node's token sends as that node, verified; rotating it is PMM-15340.
- **Records stored before ingest verification** carry no `pmm.identity_verified`, so they stay Admin-only and need no migration.
- **Spoofed rows.** The pair predicate means a record claiming another node's service never matches that service.

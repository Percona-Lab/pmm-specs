# OTel 06: LBAC for Logs and Traces (design level, re-plan before execution)

> **For agentic workers:** this is a **design-level** plan for a follow-up epic that doesn't exist yet. Do not execute it as written. Before starting:
> 1. Get the ADR in Task 0 accepted.
> 2. Re-run superpowers:writing-plans against the merged code from plans 01–05 and 08.

**Goal:** Once an Admin turns it on, users restricted by LBAC see the logs and traces of exactly the services and nodes their roles allow, with the same semantics as metrics. Until then nothing opens: logs and traces stay Admin-only (ADR-23).

**Architecture** ([analysis §7](../spec.md#7-lbac), D44, D50):
- **Enforcement:** the PMM query APIs, `LogsService` (plan 08) and `TracesService` (plan 05). This plan adds the LBAC predicate to both and builds neither.
  - The services evaluate the selectors against inventory labels, with the evaluator Real-Time Analytics already has, moved to a shared package.
- **Opt-in:** a setting of its own, off by default, opens the two APIs to non-Admins. Until then both stay as plans 05 and 08 ship them.
- **Ingest:** the server marks every record as verified or not. A record is verified only when it names the node that PMM created its token's account for.
- **Not a security boundary yet.** Every node token has the Admin role today (F9), so it can read every log and change the inventory that access is computed from. Ingest verification is a data-quality measure until node tokens lose that role; that change is a prerequisite of this plan, not a part of it.

**Spec:** analysis §7.1–§7.4, F8, F9, F25 and F28, and decisions D44, D45 and D50; ADR-18; the existing LBAC model (`managed/models/role_*`, `managed/services/grafana/auth_server.go:185-209,444-531,542-589`) and its evaluator (`managed/services/realtimeanalytics/access.go:31-113`).

**Depends on:** plans 05 and 08, and node tokens without the Admin role (no ticket yet). Plan 07 is independent of this plan.

## Findings to resolve in the re-plan

From the review of 2026-12-18, for Task 2's identity check. Not applied below, because the re-plan rewrites the task:

1. OTTL reads request metadata through `otelcol.client.metadata` (contrib v0.147 and later), but that path returns a list, and `nil == nil` is true: a record with no `X-PMM-Node-Id` header and no `pmm.node_id` would be marked verified. Compare `["x-pmm-node-id"][0]`, require it `!= nil`, and add a test with the header missing.
2. `include_metadata` also exposes the node's `Authorization` header to the pipeline. nginx clears `Authorization` and `Cookie` before proxying to the collector.

## Global Constraints

- **Selector semantics** match VictoriaMetrics:
  - matchers inside a role are ANDed, and roles are ORed;
  - a role with an empty filter means full access;
  - a missing label equals `""`, so a negative matcher matches it;
  - regexes are anchored.
- **Label sets** (D44). Metrics carry `MergeLabels(node, service, agent)` for each agent VictoriaMetrics scrapes: every enabled agent with a listen port, except pmm-agent (`managed/services/victoriametrics/prometheus.go:35,83-86`). So those agents' labels count:
  - a service is allowed only when the selectors match `MergeLabels(node, service, nil)` and also `MergeLabels(node, service, agent)` for each such agent of that service;
  - a node is allowed only when they match `MergeLabels(node, nil, nil)` and also `MergeLabels(node, nil, agent)` for each such agent that monitors the node itself;
  - so an agent's label can narrow access to logs and never widen it: a role can't read the logs of a service or node whose metrics it can't see.
- **Who reads `/v1/logs` and `/v1/traces`:**

  | `otel.access_roles_enabled` | Readers | Service-account tokens |
  |---|---|---|
  | off (the default) | Admins, unfiltered, as plans 05 and 08 ship them | accepted |
  | on | every role, filtered by its roles, Admins included | 403 |

  - The first state doesn't depend on access control, so an upgrade changes nothing, also on pmm-ha, whose chart turns access control on.
  - The setting can be turned on only while access control is enabled, and has no effect while it is disabled.
  - The rules are a static map (`resolveRule`, `auth_server.go:645-660`), so the auth handler picks the role for these two prefixes, and whether they are LBAC paths, from the two settings.
  - **Non-Admins never see unverified records or PMM Server's own logs,** not even with the default "Full access" role (`managed/models/database.go:827-830`). The auth server sets `X-Proxy-Admin: 1` for a role of Admin or higher (`auth_server.go:380-382`). The services read it from the request metadata, like the filter header, and require `pmm.identity_verified = true` from every other caller.
- **Tokens** get 403 in the second state, Admin ones included, as on every LBAC path since 3.11.0 (`auth_server.go:395-399,467-469`; PMM-15339). A request without valid credentials gets 401 in either state (`httpStatusForAuthError`). The switch's text and the release notes say so.
  - Risk: if branch `PMM-15534-token-access-roles` merges, tokens are filtered by role, not refused, and this plan's token rows are re-planned.
- **Fail closed.**
  - The auth server sends `X-Proxy-Filter` on these two prefixes in every state: the base64 JSON list of selectors, and `[]` for full access and in the first state. Today it sends none for full access or while access control is off (`auth_server.go:476-478,518-520`).
  - The services read it with a strict reader. A request with no header, or an empty one, is denied. `grafana.LBACFilters` (`auth_server.go:495-514`) is not used here, because it reads a missing header as full access.
  - The services act on the two headers alone and don't read the settings, so no second source can disagree with the auth server.
  - A selector that doesn't parse denies.
  - Both headers reach pmm-managed only as nginx sets them from the auth response. Task 3 makes the generic `/v1/` location set both: it declares a `proxy_set_header` of its own, so it inherits none from the server block (`pmm.conf:124-126,349-353`).
  - Neither service gets a gRPC location in nginx.
- **No cache.** The allow-list is computed for each request, so a role or label change applies to the next request.
- **No raw SQL from clients.** Every filter is a bound parameter or external data.

## Review Focus

1. **A role `{environment="prod"}` and a node with no `environment` label.** Expected: that node's OS logs are hidden, as its node metrics are. Test: `TestSearchNodeLogsNeedNodeLabel` (Task 4).
2. **A role `{environment!="dev"}` and the same node.** Expected: its OS logs are visible, as its node metrics are, because a negative matcher matches a missing label. Test: `TestSearchNegativeMatcherShowsUnlabelledNode` (Task 4).
3. **A role `{team!="x"}` and a service whose exporter carries the custom label `team=x`.** Expected: the service's logs are hidden, as its metrics are. Test: `TestAllowedIDsAgentLabelNarrows` (Task 4).
4. **A service deleted after its logs were stored.** Expected: hidden from restricted users, visible to full-access users. Test: `TestSearchHidesDeletedServiceFromRestrictedUsers` (Task 4).
5. **A record whose `pmm.service_id` belongs to a service on another node.** Expected: it is never shown to users allowed only on that service, because the pair predicate requires the service's own node. Test: `TestSearchHidesSpoofedServiceRow` (Task 4).
6. **Two nodes registered with one shared token.** Expected: each node's records keep their own `pmm.node_id`, are stored with `pmm.identity_verified=false`, and reach no non-Admin. Tests: `TestContractIdentityVerified` (Task 2) and `TestSearchHidesUnverifiedRecordsFromNonAdmins` (Task 4).
7. **A restricted user who sends `X-Proxy-Filter: W10=` (`[]`) and `X-Proxy-Admin: 1`.** Expected: the same rows as without them. Test: `TestLBACClientHeadersIgnored` (Task 3).
8. **Access control on, the setting off: a Viewer and an Admin token.** Expected: 403 for the Viewer; the token reads as before. Test: `TestOtelReadPathsRoleByState` (Task 3).
9. **A trace that crosses an allowed node and a forbidden one.** Expected: only the allowed node's spans are returned, and the response says the trace is partial. Test: `TestGetTracePartialUnderLBAC` (Task 5).
10. **A role edited while a user has the explorer open.** Expected: the next request applies the new role. Test: api-test `TestRoleChangeAppliesOnNextRequest` (Task 4).
11. **A role that allows 10,000 services.** Expected: every explorer query still answers. Test: `TestContractSearchWithTenThousandServices` (Task 4).

---

### Task 0: ADR-18, LBAC for OTel data

- **Files:** [`adr/ADR-18-otel-lbac.md`](../adr/ADR-18-otel-lbac.md), drafted as Proposed. This task gets it accepted.
- **Exit:** accepted by the PMM architects and the security reviewer named in PMM-15591.

### Task 1: Shared selector evaluator

- **Files:**
  - `managed/services/lbac/filter.go` and `filter_test.go`: the parser, the filter type and `matchesAll`, moved out of `managed/services/realtimeanalytics/access.go` (`:31-54` and `:105-113`)
  - `managed/services/realtimeanalytics/access.go` and `service.go`: use the shared package. Its own wrappers (`offers`, `listsSession`, `allows`) stay, and its behaviour doesn't change.
- **Produces:**
  - `type Filter [][]*labels.Matcher`; `nil` means full access;
  - `func Parse(selectors []string) (Filter, error)`;
  - `func (f Filter) Matches(labels map[string]string) bool`.
- **Tests:**
  - `TestMatchesAnchoredRegex` (`environment=~"prod"` doesn't match `preprod`);
  - `TestMatchesMissingLabelIsEmpty` (`{az!="x"}` matches a missing `az`);
  - `TestRolesOR`, `TestMatchersAND`;
  - `TestNilFilterIsFullAccess`;
  - `TestParseErrorFails`;
  - the Real-Time Analytics tests pass unchanged.

### Task 2: Verified node identity at ingest

- **Files:**
  - `managed/models` and the next migration: a nullable `service_account_id` column on `nodes`, with a unique index.
  - `managed/services/management/node.go`:
    - where PMM mints the node's account (`:143`), store the account's id on the node, in the same transaction, only when the account is new. PMM looks it up by name first: it takes over a leftover account (`client.go:781-789`), and with `reregister` Grafana returns the existing one (percona/grafana, `pkg/services/serviceaccounts/database/store.go:61-78`);
    - where the caller's own token is reused (`:136-141`), store nothing.
  - `managed/services/grafana/client.go` (`getRoleForServiceToken`, `:373-394`): return the account's id as well. Grafana's answer already carries it.
  - `managed/services/grafana/auth_server.go`: for `/otlp/`, set the `X-PMM-Node-Id` response header to the id of the node that holds the token's account, and to nothing when no node holds it.
  - `pmm.conf` `/otlp/`: `auth_request_set $pmm_node_id $upstream_http_x_pmm_node_id; proxy_set_header X-PMM-Node-Id $pmm_node_id;`. Setting it from the variable drops a client-sent header of that name.
  - `managed/services/otel/server_config.go`: OTLP HTTP `include_metadata: true`, plus a processor at the start of every pipeline, before anything that batches. It never changes `pmm.node_id` (D50):
    - the header equals the record's `pmm.node_id`: upsert `pmm.identity_verified=true`;
    - otherwise: upsert `pmm.identity_verified=false`.
    The server writes the attribute in both cases, so a sender's own value never survives.
- **What stays unverified,** and so hidden from non-Admins:
  - a node registered with the caller's token (F9), or onto an account that already existed;
  - a node registered before this task ships: stored data can't tell which nodes share a token. It gets a mapping with a new account: from the node-token prerequisite, or by unregistering and registering again with a user's credentials. Registering again in place keeps the account (`node.go:42-51`);
  - PMM Server's own logs: its collector sends to `127.0.0.1:4318` without passing nginx (ADR-06, F14);
  - every record stored before this task ships.
- The OTEL status (`OtelService.GetStatus`) lists the nodes that have a collector and no mapping.
- **Limits,** for the docs. The mapping is per account, not per token: a token added by hand to a node's account (`client.go:419-445`) can't be told apart from the node's own. A node that registers again with its own token loses its mapping: its row is replaced, and a reused token stores nothing.
- **Spike first** [I], at the pinned collector version. Record the result in the ADR.
  - Which processor can compare request metadata with the resource's `pmm.node_id` and set an attribute from the result; `transform` with OTTL is the candidate.
  - Whether request metadata is still there when that processor runs: a `batch` processor may drop it, which is why it runs before any batching (D41 batches in the exporter).
- **Tests:**
  - `TestRegisterNodeStoresNewAccount`, `TestRegisterNodeExistingAccountStoresNothing`, `TestRegisterNodeWithTokenStoresNothing`;
  - auth server unit tests: the header carries the node's id for a minted token, and is empty for a shared token and for a password login;
  - `TestContractIdentityVerified` (real collector, `oteltest.NewContractDB`): with node A's header, a record claiming `pmm.node_id=A` is stored `true`, and one claiming `other` stays `other` and is `false`; with no header, a claimed `pmm.identity_verified=true` is stored `false`;
  - an api-test through nginx: a client-sent `X-PMM-Node-Id` on `/otlp/` changes nothing.

### Task 3: Route rules, the filter header and the opt-in setting

- **Files:**
  - `api/server/v1/server.proto`: `bool access_roles_enabled` in `OtelSettings`, `optional` in `ChangeOtelSettings`, at the next free numbers, and in `ReadOnlySettings`, which the UI reads for non-Admins
  - `managed/models/settings.go`: `OtelSettings.AccessRolesEnabled`, with `OtelAccessRolesEnabledDefault = false`; `managed/services/server`: `FailedPrecondition` when it is turned on while access control is off
  - `managed/services/grafana/access_control_cache.go`: load both settings
  - `managed/services/grafana/auth_server.go`:
    - `/v1/logs` and `/v1/traces` go into `lbacPrefixes` (`:185-209`); their role, their LBAC treatment and the filter header follow Global Constraints;
    - `func RequireLBACFilters(ctx context.Context) (filters []string, admin bool, err error)`, the strict reader of both headers.
  - `build/ansible/roles/nginx/files/conf.d/pmm.conf`: the generic `location /v1/` gains `proxy_set_header X-Proxy-Filter $auth_request_proxy_filter;` and the same for `X-Proxy-Admin` and `$auth_request_proxy_admin`. [I]: that nginx then drops a client's header of either name, also when the variable is empty.
  - `managed/cmd/pmm-managed/main.go`: `headerMatcher` (`:396-403`) passes `X-Proxy-Admin` on to handlers, as it does the filter header.
  - `api-tests/accesscontrol/accesscontrol_test.go`
- **Tests:**
  - `TestOtelReadPathsRoleByState` (auth server): for `/v1/logs:search` and `/v1/traces:search`, in both states and with access control off, the status and the two headers for a Viewer, an Admin, an Admin token and a request without credentials: `[]` for full access and in the first state, `X-Proxy-Admin` for Admins only;
  - `TestRequireLBACFilters`: a missing filter header, an empty one and one that doesn't decode are `PermissionDenied`; `[]` is full access; `admin` is true only for `X-Proxy-Admin: 1`;
  - `TestChangeSettingsAccessRolesNeedsAccessControl`;
  - api-tests through nginx, next to `TestLBACFiltersRealTimeAnalytics` (`accesscontrol_test.go:334`): `TestLBACFiltersLogs` and `TestLBACFiltersTraces`. In each, with the setting on, a user with a filtered role gets only the allowed rows from every RPC of the family, a full-access Viewer every verified row, and an Admin token 403. `TestLBACClientHeadersIgnored`: the filtered user gets the same rows when sending `X-Proxy-Filter: W10=` and `X-Proxy-Admin: 1`.

### Task 4: The LBAC predicate in `LogsService`

- **Files:** `managed/services/logs/lbac.go`, plus changes to `query.go` and `service.go`, and their tests
- **Produces:**
  - `func AllowedIDs(q *reform.Querier, f lbac.Filter) (pairs []ServiceNode, nodes []string, err error)`. It applies the label-set rule to every node, service and agent in inventory, for each request.
  - For a caller with selectors, the predicate `(PmmServiceId, PmmNodeId) IN {pairs} OR (PmmServiceId = '' AND PmmNodeId IN {nodes})`; for every non-Admin, also `ResourceAttributes['pmm.identity_verified'] = 'true'`. `BuildSearchQuery` adds them, and so do the histogram, facets, context and patterns queries.
  - The two lists reach ClickHouse as one typed array parameter each (`Array(Tuple(String, String))` and `Array(String)`), or as external data. They are never written into the SQL text.
  - Names and facet labels are resolved from inventory only for allowed ids.
- **Spike first** [I]: how the pinned clickhouse-go sends a large array. If it writes the values into the query text, the query can hit ClickHouse's `max_query_size`; then the lists go as external data.
- **Tests:**
  - `TestAllowedIDsAgentLabelNarrows`, `TestAllowedIDsNodeAgentLabelNarrows`;
  - `TestSearchDeniesBadSelector`, `TestSearchDeniesWithoutFilterHeader`;
  - `TestSearchHidesSpoofedServiceRow`, `TestSearchNodeLogsNeedNodeLabel`, `TestSearchNegativeMatcherShowsUnlabelledNode`, `TestSearchHidesDeletedServiceFromRestrictedUsers`;
  - `TestSearchHidesUnverifiedRecordsFromNonAdmins`: a record without `pmm.identity_verified=true` is returned to an Admin and to nobody else, full-access users included;
  - `TestFacetsRespectLBAC`: a restricted user doesn't see facet values for hidden services;
  - `TestPatternsRespectLBAC`: a restricted user sees no pattern, and no sample line, from a hidden service;
  - `TestContractSearchWithTenThousandServices` (real ClickHouse, `oteltest.NewContractDB`): with 10,000 allowed pairs, search, histogram, facets, context and patterns all answer within the query time limit;
  - api-test `TestRoleChangeAppliesOnNextRequest`: after a role's filter is changed, the same user's next search returns the new set.

### Task 5: The LBAC predicate in `TracesService`

- **Files:** `managed/services/traces/lbac.go`, plus changes to `query.go`, `correlate.go` and `service.go`, and their tests
- **Produces:**
  - **Node only** (D44). A span carries no service key, because plan 05 removes a sender's `pmm.service_id`. So the predicate is `PmmNodeId IN {nodes}` for a caller with selectors and `ResourceAttributes['pmm.identity_verified'] = 'true'` for every non-Admin, on all five RPCs.
  - What that means, for the docs: a role that matches a node sees every span that node's collector relayed, whichever application sent it. A role scoped by service labels sees spans only when its selectors also match the node.
  - `GetTrace` also sets `partial` when the predicate removed spans.
  - Correlation (plan 05, Task 7) names a service, and accepts `Filters.service_id`, only when the service's pair is in the user's `pairs`.
  - The service map is built from visible spans only.
- **Tests:**
  - `TestTraceSearchNodeOnly`, `TestTraceSearchHidesUnverifiedSpans`, `TestTraceSearchDeniesWithoutFilterHeader`;
  - `TestGetTracePartialUnderLBAC`: a trace with spans on an allowed node and on a forbidden one returns the allowed node's spans and `partial: true`;
  - `TestCorrelationHiddenForDisallowedService`.

### Task 6: Open the Logs explorer and the Traces page to restricted users

- **Files:**
  - `ui/apps/pmm/src/pages/logs/LogsExplorer.tsx` and the Traces page: Admin-only unless access control and `accessRolesEnabled` are both on;
  - `navigation.constants.ts`: `NAV_LOGS` and `NAV_TRACES` follow the same rule;
  - Settings → OTEL (plan 03): the switch, disabled with a hint while access control is off, with the number of nodes that have no mapping and what it does: every user sees the logs their roles match, "Full access" users every verified log, and tokens are refused.
- **Tests:** Vitest for visibility in both states. A pmm-qa e2e test with a restricted user.

### Task 7: Security-negative QA and docs

- **QA** (pmm-qa, PMM-15578 style):
  - a restricted user sees only its services' logs and its nodes' spans;
  - a Viewer gets 403 until the setting is on;
  - an unparsable role denies;
  - an Admin token reads until the setting is on, and gets 403 after;
  - a record that claims another node's id, sent with a minted token, is stored unverified;
  - the logs of two nodes that share a token, and PMM Server's own, reach no non-Admin, "Full access" included.
- **Docs,** in the code PRs, each with its `release-notes/next.md` entry (D36):
  - the LBAC page gains a "Logs and traces" section that explains the semantics in Review Focus 1–4 and 9, and the two states;
  - custom labels override standard ones, and service labels override node labels, so a node's own logs and its services' logs can fall under different roles;
  - which records are unverified, how a node gets a mapping, and the mapping's limits;
  - what the switch says (Task 6), and that an Admin whose roles all have filters sees filtered logs.

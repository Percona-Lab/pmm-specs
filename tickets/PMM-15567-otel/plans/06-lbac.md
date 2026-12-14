# OTel 06: LBAC for Logs and Traces (design level, re-plan before execution)

> **For agentic workers:** this is a **design-level** plan for a follow-up epic that doesn't exist yet. Do not execute it as written. Before starting:
> 1. Get the ADR in Task 0 accepted.
> 2. Re-run superpowers:writing-plans against the merged code from plans 01–05 and 08.

**Goal:** Once an Admin turns it on, users restricted by LBAC see the logs and traces of exactly the services and nodes their roles allow, with the same semantics as metrics. Until then nothing opens: logs and traces stay Admin-only (ADR-23).

**Architecture** ([analysis §7](../spec.md#7-lbac), D44):
- **Enforcement:** the PMM query APIs, `LogsService` (plan 08) and `TracesService` (plan 05). This plan adds the LBAC predicate to both and builds neither.
  - On `/v1/logs` and `/v1/traces` the auth server always sends `X-Proxy-Filter`: the user's selectors, or an explicit empty list for full access. The services deny a request that arrives without it.
  - The services evaluate the selectors against inventory labels, with the evaluator Real-Time Analytics already has, moved to a shared package. The result is the allowed `(service_id, node_id)` pairs and the allowed node ids.
  - The lists are computed for each request and reach ClickHouse as data, never as SQL text.
- **Opt-in:** a setting of its own, off by default, opens the two APIs to non-Admins. Turning access control on doesn't.
- **Ingest:** the server marks every record as verified or not. A record is verified only when it arrives with a token that PMM minted for one node.
- **Not a security boundary yet.** Every node token has the Admin role today (F9). An Admin credential can read every log and can change the inventory that access is computed from. So ingest verification is a data-quality measure until node tokens lose that role. That change is a prerequisite of this plan, not a part of it.
- **UI:** the Logs explorer (plan 08) and the Traces page (plan 05) open to restricted users.

**Spec:** analysis §7.1–§7.4, F8, F9, F25 and F28, and decisions D44 and D45; ADR-18; the existing LBAC model (`managed/models/role_*`, `managed/services/grafana/auth_server.go:185-209,444-531,542-589`) and its evaluator (`managed/services/realtimeanalytics/access.go:31-113`).

**Depends on:** plans 05 and 08, and node tokens without the Admin role (no ticket yet). Plan 07 is independent of this plan.

## Global Constraints

- **Selector semantics** match VictoriaMetrics:
  - matchers inside a role are ANDed, and roles are ORed;
  - a role with an empty filter means full access;
  - a missing label equals `""`, so a negative matcher matches it;
  - regexes are anchored.
- **Label sets** (D44). Metrics carry `MergeLabels(node, service, agent)` (`managed/services/victoriametrics/scrape_configs.go:158-159`), so the agents' labels count:
  - a service is allowed only when the selectors match `MergeLabels(node, service, nil)` and also `MergeLabels(node, service, agent)` for each agent of that service;
  - a node is allowed only when they match `MergeLabels(node, nil, nil)` and also `MergeLabels(node, nil, agent)` for each agent that monitors the node itself;
  - so an agent's label can narrow access to logs and never widen it: a role can't read the logs of a service or node whose metrics it can't see.
- **Who reads `/v1/logs` and `/v1/traces`:**

  | Access control | `otel.access_roles_enabled` | Readers |
  |---|---|---|
  | off (the default) | either | Admins, unfiltered |
  | on | off (the default) | Admins, filtered by their roles |
  | on | on | every role, filtered by their roles |

  - Turning access control on must not open logs by itself: the default role is "Full access" (`managed/models/database.go:827-830`), and the pmm-ha chart turns access control on by default. Every Viewer would read every log, PMM Server's own included.
  - The setting can be turned on only while access control is enabled.
  - The rules are a static map (`resolveRule`, `auth_server.go:645-660`), so the auth handler picks `admin` or `viewer` for these two prefixes from the two settings. The access-control cache (`access_control_cache.go`) loads both.
  - Admins are not exempt from LBAC, consistent with today: with access control on, an Admin whose roles all have filters sees filtered logs.
- **Tokens.** Both prefixes are in `lbacPrefixes`. So while access control is on, service-account tokens, Admin ones included, and anonymous requests get 403 there, as on every LBAC path since 3.11.0 (`auth_server.go:395-399,467-469`; PMM-15339). A script that reads logs with a token stops working when access control is turned on. On pmm-ha that happens with the upgrade. The release notes say so.
- **Fail closed.**
  - The auth server sends `X-Proxy-Filter` on these two prefixes in every state: the base64 JSON list of selectors, and `[]` for full access. Today it sends no header for full access or while access control is off (`auth_server.go:476-478,518-520`).
  - The services read it with a strict reader. A request with no header, or an empty one, is denied. `grafana.LBACFilters` (`auth_server.go:495-514`) is not used here, because it reads a missing header as full access.
  - The services act on the header alone. They don't read the access-control settings, so there is no second source that can disagree with the auth server.
  - A selector that doesn't parse denies.
  - The header reaches pmm-managed only through an nginx location that re-declares it. The generic `/v1/` location (`pmm.conf:349-353`) declares a `proxy_set_header` of its own, so it inherits none from the server block (`pmm.conf:111-113`; the rule is spelled out at `:124-126`). A route without its location therefore answers 403, and an api-test through nginx for each route family proves the header arrives.
  - Neither service gets a gRPC location in nginx.
- **No cache.** The allow-list is computed for each request, so a role or label change applies to the next request.
- **No raw SQL from clients.** Every filter is a bound parameter or external data.

## Review Focus

1. **A role `{environment="prod"}` and a node with no `environment` label.** Expected: that node's OS logs are hidden, as its node metrics are. Test: `TestSearchNodeLogsNeedNodeLabel` (Task 4).
2. **A role `{environment!="dev"}` and the same node.** Expected: its OS logs are visible, as its node metrics are, because a negative matcher matches a missing label. The docs say so. Test: `TestSearchNegativeMatcherShowsUnlabelledNode` (Task 4).
3. **A role `{team!="x"}` and a service whose exporter carries the custom label `team=x`.** Expected: the service's logs are hidden, as its metrics are. Test: `TestAllowedIDsAgentLabelNarrows` (Task 4).
4. **A service deleted after its logs were stored.** Expected: hidden from restricted users, visible to full-access users. Test: `TestSearchHidesDeletedServiceFromRestrictedUsers` (Task 4).
5. **A record whose `pmm.service_id` belongs to a service on another node.** Expected: it is never shown to users allowed only on that service, because the pair predicate requires the service's own node. Test: `TestSearchHidesSpoofedServiceRow` (Task 4).
6. **Two nodes registered with one shared token.** Expected: each node's records keep their own `pmm.node_id`, are stored with `pmm.identity_verified=false`, and reach no restricted user. Tests: the contract test in Task 2 and `TestSearchHidesUnverifiedRecordsFromRestrictedUsers` (Task 4).
7. **A route whose nginx location is missing.** Expected: 403 for everyone on that route, never unfiltered data. Tests: `TestRequireLBACFilters` and the two api-tests through nginx (Task 3).
8. **Access control on, the new setting off, a Viewer.** Expected: 403 on both APIs. Test: `TestOtelReadPathsRoleByState` (Task 3).
9. **A trace that crosses an allowed node and a forbidden one.** Expected: only the allowed node's spans are returned, and the response says the trace is partial. Test: `TestGetTracePartialUnderLBAC` (Task 5).
10. **A role edited while a user has the explorer open.** Expected: the next request applies the new role. Test: api-test `TestRoleChangeAppliesOnNextRequest` (Task 4).
11. **A role that allows 10,000 services.** Expected: every explorer query still answers. Test: `TestSearchWithTenThousandServices` (Task 4).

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
    - where PMM mints the node's account (`:143`), store the account's id on the node, in the same transaction;
    - where the caller's own token is reused (`:136-141`), store nothing. If that token belongs to an account that a node already holds, clear that node's value: the account now serves two nodes.
  - `managed/services/grafana/client.go` (`getRoleForServiceToken`, `:373-394`): return the account's id as well. Grafana's answer already carries it.
  - `managed/services/grafana/auth_server.go`: for `/otlp/`, set the `X-PMM-Node-Id` response header to the id of the node that holds the token's account, and to nothing when no node holds it.
  - `pmm.conf` `/otlp/`: `auth_request_set $pmm_node_id $upstream_http_x_pmm_node_id; proxy_set_header X-PMM-Node-Id $pmm_node_id;`. Setting it from the variable drops a client-sent header of that name.
  - `managed/services/otel/server_config.go`: OTLP HTTP `include_metadata: true`, plus a processor at the start of every pipeline, before anything that batches:
    - with the header: upsert `pmm.node_id` from it, and upsert `pmm.identity_verified=true`;
    - without it: leave `pmm.node_id` as the sender set it, and upsert `pmm.identity_verified=false`.
    The server writes the attribute in both cases, so a sender's own value never survives.
- **What stays unverified,** and so Admin-only:
  - a node registered with the caller's token, shared or made by hand (F9);
  - a node registered before this task ships. PMM infers no mapping for it: stored data can't tell which nodes share a token. It gets one with a credential that PMM minted for it: from the node-token prerequisite, which has to re-issue node credentials anyway, or by registering again, which replaces the node and its services (`node.go:42-51`);
  - PMM Server's own logs: its collector sends to `127.0.0.1:4318` without passing nginx (ADR-06, F14). They are Admin-only elsewhere too (`"/v1/server/logs.zip": admin`);
  - every record stored before this task ships.
- The OTEL status (`OtelService.GetStatus`) lists the nodes that have a collector and no mapping, so an Admin sees whose logs restricted users can't read.
- The column and the two registration changes don't depend on the rest of this plan. Merged early, they shrink the set of unmapped nodes.
- **Spike first** [I], at the pinned collector version. Record the result in the ADR.
  - Which processor can copy request metadata into a resource attribute, and set a second attribute that depends on whether the metadata is there: `resource` with `from_context`, or `transform` with OTTL.
  - Whether request metadata is still there when that processor runs. A `batch` processor may drop it unless it is told which keys to keep, which is why the processor runs before any batching (D41 batches in the exporter).
- **Tests:**
  - `TestRegisterNodeStoresMintedAccount`, `TestRegisterNodeWithTokenStoresNothing`, `TestRegisterNodeWithMintedTokenClearsMapping`;
  - auth server unit tests: the header carries the node's id for a minted token, and is empty for a shared token and for a password login;
  - a contract test with the real collector: a record that claims `pmm.node_id=other` and `pmm.identity_verified=true` is stored as node A and `true` when it comes with node A's header, and as `other` and `false` when it comes with none;
  - an api-test through nginx: a client-sent `X-PMM-Node-Id` on `/otlp/` changes nothing.

### Task 3: Route rules, the filter header and the opt-in setting

- **Files:**
  - `api/server/v1/server.proto`: `bool access_roles_enabled` in `OtelSettings`, `optional` in `ChangeOtelSettings`, at the next free numbers, and in `ReadOnlySettings`, which the UI reads for non-Admins
  - `managed/models/settings.go`: `OtelSettings.AccessRolesEnabled`, with `OtelAccessRolesEnabledDefault = false`; `managed/services/server`: `FailedPrecondition` when it is turned on while access control is off
  - `managed/services/grafana/access_control_cache.go`: load both settings
  - `managed/services/grafana/auth_server.go`:
    - `/v1/logs` and `/v1/traces` go into `lbacPrefixes` (`:185-209`);
    - the role for the two prefixes follows the table in Global Constraints;
    - the header is always set on the two prefixes, `[]` included;
    - `func RequireLBACFilters(ctx context.Context) ([]string, error)`, the strict reader.
  - `build/ansible/roles/nginx/files/conf.d/pmm.conf`: a `location /v1/logs` and a `location /v1/traces`. Each proxies to `managed-json` and re-declares `proxy_set_header X-Proxy-Filter $auth_request_proxy_filter;`, like `/v1/realtimeanalytics/` (`:356-361`).
  - `api-tests/accesscontrol/accesscontrol_test.go`
  - The gateway already passes the header on to handlers (`headerMatcher`, `managed/cmd/pmm-managed/main.go:396-403`).
- **Tests:**
  - `TestOtelReadPathsRoleByState` (auth server): for `/v1/logs:search` and `/v1/traces:search`, in each of the three states, the answer for a Viewer, an Admin, an Admin token and an anonymous request;
  - `TestOtelReadPathsAlwaysCarryFilterHeader` (auth server): `[]` for full access in every state, the selectors for a filtered role;
  - `TestRequireLBACFilters`: a missing header, an empty one and one that doesn't decode are `PermissionDenied`; `[]` is full access;
  - `TestChangeSettingsAccessRolesNeedsAccessControl`;
  - api-tests through nginx, next to `TestLBACFiltersRealTimeAnalytics` (`accesscontrol_test.go:334`): `TestLBACFiltersLogs` and `TestLBACFiltersTraces`. In each, a user with a filtered role gets only the allowed rows from every RPC of the family, a user with the full-access role gets all of them, and an Admin token gets 403 while access control is on. Both fail when the nginx location is missing.

### Task 4: The LBAC predicate in `LogsService`

- **Files:** `managed/services/logs/lbac.go`, plus changes to `query.go` and `service.go`, and their tests
- **Produces:**
  - `func AllowedIDs(q *reform.Querier, f lbac.Filter) (pairs []ServiceNode, nodes []string, err error)`. It applies the label-set rule to every node, service and agent in inventory, for each request.
  - For a restricted user, the predicate `((PmmServiceId, PmmNodeId) IN {pairs} OR (PmmServiceId = '' AND PmmNodeId IN {nodes})) AND ResourceAttributes['pmm.identity_verified'] = 'true'`. `BuildSearchQuery` adds it, and so do the histogram, facets, context and patterns queries. Patterns returns a sample line per group, so it must be filtered too.
  - For full access (`[]`), no predicate.
  - The two lists reach ClickHouse as one typed array parameter each (`Array(Tuple(String, String))` and `Array(String)`), or as external data. They are never written into the SQL text.
  - Names and facet labels are resolved from inventory only for allowed ids.
- **Spike first** [I]: how the pinned clickhouse-go sends a large array. If it writes the values into the query text, the query can hit ClickHouse's `max_query_size`; then the lists go as external data.
- **Tests:**
  - `TestAllowedIDsAgentLabelNarrows`, `TestAllowedIDsNodeAgentLabelNarrows`;
  - `TestSearchDeniesBadSelector`, `TestSearchDeniesWithoutFilterHeader`;
  - `TestSearchHidesSpoofedServiceRow`, `TestSearchNodeLogsNeedNodeLabel`, `TestSearchNegativeMatcherShowsUnlabelledNode`, `TestSearchHidesDeletedServiceFromRestrictedUsers`;
  - `TestSearchHidesUnverifiedRecordsFromRestrictedUsers`: a record without `pmm.identity_verified=true` is returned to a full-access user and to no restricted user;
  - `TestFacetsRespectLBAC`: a restricted user doesn't see facet values for hidden services;
  - `TestPatternsRespectLBAC`: a restricted user sees no pattern, and no sample line, from a hidden service;
  - `TestSearchWithTenThousandServices` (real ClickHouse, in the contract suite): with 10,000 allowed pairs, search, histogram, facets, context and patterns all answer within the query time limit;
  - api-test `TestRoleChangeAppliesOnNextRequest`: after a role's filter is changed, the same user's next search returns the new set.

### Task 5: The LBAC predicate in `TracesService`

- **Files:** `managed/services/traces/lbac.go`, plus changes to `query.go`, `correlate.go` and `service.go`, and their tests
- **Produces:**
  - **Node only** (D44). A span carries no service key, because plan 05 removes a sender's `pmm.service_id`. So for a restricted user the predicate is `PmmNodeId IN {nodes} AND ResourceAttributes['pmm.identity_verified'] = 'true'`, on all five RPCs.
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
  - Settings → OTEL (plan 03): the switch, disabled with a hint while access control is off, with the number of nodes that have no mapping.
- **Tests:** Vitest for visibility in the three states. A pmm-qa e2e test with a restricted user.

### Task 7: Security-negative QA and docs

- **QA** (pmm-qa, PMM-15578 style):
  - a restricted user sees only its services' logs and its nodes' spans;
  - a Viewer gets 403 until the setting is on;
  - an unparsable role denies;
  - an Admin token gets 403 while access control is on;
  - a record that claims another node's id, sent with a minted token, is stored under the token's node;
  - the logs of two nodes that share a token reach no restricted user.
- **Docs,** in the code PRs, each with its `release-notes/next.md` entry (D36):
  - the LBAC page gains a "Logs and traces" section that explains the semantics in Review Focus 1–4 and 9, and the three states;
  - custom labels override standard ones, and service labels override node labels, so a node's own logs and its services' logs can fall under different roles;
  - which records are unverified, and how a node gets a mapping;
  - the behaviour changes: tokens are refused on the two APIs while access control is on, and an Admin whose roles all have filters sees filtered logs.

# ADR-12: Service-account tokens are principals

- Status: Accepted (2026-11-05), after the review in pmm-specs#4
- Date: 2026-10-22, revised 2026-10-24, 2026-10-30, 2026-11-02 and 2026-11-06
- Tickets: PMM-14247, PMM-15531, PMM-15534
- Implemented: not yet; lands on `main` through PMM-15534, then merges into `PMM-MCP-GA`

## Context

The MCP documentation tells users to connect with a service-account token. PMM Access Roles, which carry LBAC filters, are assigned to user IDs. Today a service token resolves to user ID 0 (`getAuthUser` in `managed/services/grafana/client.go`), so no Access Role applies to it and its data is unfiltered (PMM-15534). For a token to be governed by Access Roles, the auth path has to know which account it belongs to.

Amended 2026-11-20: "unfiltered" holds only with Access Control off, where nothing is filtered for anyone. With it on, PMM refuses a token with 403 on the routes Access Roles filter, QAN and the metrics datasource, since #5771 (`maybeAddLBACFilters`, `auth_server.go`). Every MCP tool but `pmm_version` and `pmm_catalog` then answers `unauthorized` to a token, and `mcp.md` says to connect with a PMM user's credentials until this decision lands (#6376).

Amended 2026-12-14: a token also gets `pmm_alerts`, which answers it as PMM's Alerts page does, under Grafana's folder permissions (ADR-17), so `pmm_version`, `pmm_catalog` and `pmm_alerts` answer a token under Access Control (#6381).

## Options

1. Resolve the account ID from the response pmm-managed already fetches when it authenticates a token.
2. Look the account up by name with `GET /api/serviceaccounts/search`. Rejected: an extra call per token, and option 1 already has the ID.
3. Introduce a separate machine principal for MCP. Rejected: a new identity type in PMM's auth, for a need that service accounts already meet.

## Decision

Option 1. pmm-managed already calls `GET /api/auth/serviceaccount` for every service token. Percona's Grafana fork answers with `ServiceAccountProfileDTO`, whose `id` is the account's user ID. The auth path uses that ID for Access Roles exactly as it uses an interactive user's ID. A principal seen for the first time gets the default role, as interactive users do. Roles are assigned to an account with the existing `POST /v1/accesscontrol/roles:assign`.

A principal whose identity lookup yields no positive user ID, a service account or an interactive user, is refused with 401. Access Role filters are skipped only for the anonymous identity.

Out of scope: a role picker on Grafana's service-account page; a machine principal for unattended runs; propagating caller identity to upstreams with a header (MCP authorizes nothing itself, ADR-03).

## Consequences

- Access Roles govern every token-based integration, not only MCP.
- No Grafana fork change and no extra call per request.
- A token is governed by the default role from its first request. Since tokens get no filter today, this can only narrow what a token sees, on metrics and QAN. Admins who restricted the default role should check the tokens they created before upgrading; the release notes say so. Amended 2026-11-20: under Access Control a token is refused today (Context), so the default role gives it filtered access it lacks, rather than narrowing what it sees; with Access Control off nothing changes.
- That includes the Admin service accounts PMM creates for every registered node (`CreateServiceAccount`, `managed/services/grafana/client.go:668`) [V]. pmm-agent and pmm-admin use them to read the inventory and to send metrics and QAN data, and Access Roles filter none of those paths (`lbacPrefixes`, `auth_server.go:181`) [V], so a restricted default role doesn't change what they do. PMM-15534's PR tests it, and plan 06 repeats the test after merging `main`.
- It is PMM-wide, so it lands on `main` through PMM-15534's own PR and doesn't wait for the MCP release; `main` is then merged into `PMM-MCP-GA`. It is a release prerequisite for MCP: without it, a token's MCP results are not scoped by Access Roles.
- The access-control docs describe role assignment for service accounts in PMM-15534's change; `mcp.md` points to them.

# ADR-06: Off by default, switched per request

- Status: Accepted (2026-11-05), after the review in pmm-specs#4
- Date: 2026-10-22
- Tickets: PMM-14247, PMM-15528
- Implemented: `PMM-MCP-GA`, percona/pmm#6068 (D5 in the former `DECISIONS.md`)

## Context

`/mcp` is a new, externally reachable, LLM-driven surface. An operator must be able to turn it off at once, on a running server.

## Options

1. On by default. Rejected: every server would expose a new endpoint before the security review and any usage data.
2. Off by default, read at start-up. Rejected: turning it off would need a restart, so it couldn't serve as a kill switch.
3. Off by default, read on every request.

## Decision

Option 3. `PMM_ENABLE_MCP` (also the `enable_mcp` field of the settings API) defaults to `false`. The handler reads the setting on every request and answers 404 when it is off, so a disabled endpoint answers like an unknown path and can be disabled without a restart. A wiring mistake that supplies no setting also means off. The state shows in `GET /v1/server/settings/readonly`.

Amended 2026-12-14: the settings API takes the setting as `enable_mcp` in `PUT /v1/server/settings` and reports it as `mcp_enabled` in `GET /v1/server/settings` and `GET /v1/server/settings/readonly`, the form of PMM's other read-side flags (#6416).

## Consequences

- Nobody gets the endpoint without choosing it.
- The setting doubles as a kill switch.
- One settings read per request.
- Whether the default changes at release is ADR-14's decision.

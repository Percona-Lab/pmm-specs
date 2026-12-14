# ADR-05: Read-only tools

- Status: Proposed
- Date: 2026-10-22, revised 2026-10-24, 2026-10-26, 2026-11-02 and 2026-11-06
- Tickets: PMM-14247, PMM-15529
- Implemented: read-only tool set in `PMM-MCP-GA` (percona/pmm#5942); caps, cancellation and the caller key in plan 02 (#6282), the per-service cap in plan 04 (#6290), the rate buckets in plan 05 (#6291)

## Context

The endpoint is driven by language models. A tool that changes state can be triggered by a model's mistake or by instructions injected into data the model reads. A tool that only reads can still cost the monitored database something, and an agent running in a loop can call it many times.

## Options

1. Read-only tools only.
2. Read and write tools, with confirmation left to the client. Rejected: a model's mistake or an injected instruction could change PMM or a monitored database, and confirmation depends on each client.

For the limits on live inspection:
- No limit beyond pmm-agent's own. Rejected: pmm-agent's limits don't stop one AI client from keeping a database busy.
- Keying the caps by the raw `Authorization` and `Cookie` headers. Rejected: a caller gets a new allowance by adding or reshaping a header.
- A limiter shared across HA replicas. Rejected for this epic: it needs shared state; the per-replica cap bounds each replica.

## Decision

Option 1. Every tool carries `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true` and `openWorldHint: false`. The hints are metadata for clients; what keeps a tool read-only is the backing calls it makes.

Tools are of two kinds:
- **Passive** tools read what PMM has already collected: `pmm_version`, `pmm_inventory`, `pmm_top_queries`, `pmm_query_detail`, `pmm_catalog`, `pmm_get_config`, `pmm_service_health`, `pmm_query_metrics`, `pmm_list_metrics`, `pmm_alerts`, and `pmm_get_explain` for PostgreSQL (the stored plan).
- **Live inspection** starts a pmm-agent action on the monitored database: `pmm_get_explain` for MySQL and MongoDB, and `pmm_get_schema`. MySQL EXPLAIN is always the non-executing form, never `EXPLAIN ANALYZE`. MongoDB `explain` is sent without a verbosity, so the server's default applies, which runs the candidate plans to collect statistics [I]; it never modifies data. It runs on the example QAN stored for the resolved service (spec §6.1); the free-form `query` input is removed once resolve-first lands, so a model can't have an arbitrary statement run. `queryPlanner` verbosity, which doesn't execute, needs a pmm-agent change and is left out of this epic.

Live inspection is bounded (values in [spec §8](../spec.md#8-phase-3-output-contract)):
- pmm-agent stops each action after 10 s (existing, `agent/runner/runner.go`);
- one MCP call is bounded by `PMM_MCP_ACTION_TIMEOUT` and keeps at most 4 actions in flight;
- new: a cap on live-inspection calls in flight per caller and per pmm-managed replica across all callers, and one live call per service on each replica, whoever the callers are (plan 04); a further call answers `rate_limited` at once, except at the per-service cap: since 2026-11-17 a call on a service with one in flight waits up to 10 s for it, then answers `rate_limited` (plan 04's amendment). While it waits it holds no other live slot, and it takes its token only when it runs. MCP doesn't rely on pmm-agent's own concurrency limits. Metric queries have caps of their own (ADR-15).
- new: a token bucket per caller limits how often live-inspection calls start (plan 05); an empty bucket answers `rate_limited` with `retry_after` (ADR-11).
- new: when an MCP call times out, its client disconnects, or it ends while some of its actions still run, it cancels each unfinished action with `POST /v1/actions:cancelAction`. pmm-agent registers the cancel before an action waits for a slot (`agent/runner/runner.go:349-350`) [V], so this also clears queued work: when a call ends, none of its actions stays queued or running on pmm-agent. In Stateless mode an MCP `notifications/cancelled` message doesn't reach the running handler [V, go-sdk v1.8.0], so only a disconnect or the timeout cancels.
- **The caller** is the service-account token when the request carries one, else the Basic-auth user name, else the PMM session cookie (`pmm_session`), identified by a hash; the raw headers are never the key, so adding or reshaping a header doesn't buy a new allowance. The per-caller cap is therefore **per token, user or session, per replica**: a service account with several tokens gets one allowance per token, and an HA cluster one per replica. The per-replica caps and the per-service cap bound the total. They protect load, not fairness: one principal can hold several caller keys (tokens, sessions) and so take more than one caller's share of a replica. Accepted; revisit with plan 06. Keying by the principal would need the caller's identity inside MCP, which this epic doesn't pass (spec §9.1); there is no distributed limiter.
  - Amended 2026-12-14: a request that carries both Basic credentials and a `pmm_session` cookie gets one caller key, shared by every such request (`callerKey`, `limits.go`). Grafana falls back from the Basic credentials to the session, so neither value alone identifies the caller, and a key from the Basic user name would rest on a name Grafana may not have checked. Such callers share one allowance. A token, Basic credentials alone and a session cookie alone are keyed as above (#6282).

## Consequences

- No tool can change PMM or a monitored database. Amended 2026-11-20: no tool asks PMM or a monitored database to change anything, but planning a MySQL query for EXPLAIN can evaluate a stored function that the query calls, as with QAN's Explain tab, which starts the same action. `mcp.md` says so, and the pmm-agent side is tracked as PMM-15950 (#6376).
- Live inspection needs the same Grafana role as EXPLAIN in QAN's UI; MCP adds call volume, not a new capability, and starts actions only on services in the caller's list (ADR-03). The caps bound that volume.
- `rate_limited` joins the error codes of the contract (ADR-11).
- Who may start live inspection is part of the security review ([spec §10](../spec.md#10-phase-5-release), item 2).
- Write tools, if ever wanted, need a new ADR.
- Amended 2026-11-22: a client's disconnect cancels its call, and with it the call's unfinished actions, on every protocol version: a wrapper ends the tool call's context with its HTTP request, which a call never outlives in Stateless mode. Before, the SDK's `PropagateRequestCancellation` did so only for protocol 2026-07-28 and later; the option is no longer set. A `notifications/cancelled` still doesn't reach the handler, so a disconnect or the timeout is still what cancels. In one case an action stays running after its call ends: when the request that starts it is cut short, by the timeout or a disconnect, after pmm-managed has sent the action, MCP has no action ID to cancel, and the action runs until pmm-agent's own 10 s limit. A lookup gives back its metric-call slot on every path, a recovered panic included. A Basic-auth user is keyed by the name as typed, lower-cased, and Grafana accepts a login or an email, so one user can hold two caller keys: one more case of a principal holding several keys, accepted like the others (percona/pmm#6381).
- Amended 2026-12-14: an action whose start is in flight when its call ends is cancelled too. The start runs until 5 s after the call ends (`cancelTimeout`), and an action ID it returns after the call ended is cancelled at once. A call that has already ended starts no action. An action stays running after its call only when pmm-managed hasn't answered its start 5 s after the call ended, and then until pmm-agent's own 10 s limit (#6416, #6452).

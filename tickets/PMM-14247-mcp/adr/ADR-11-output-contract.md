# ADR-11: Output contract

- Status: Accepted (2026-11-05), after the review in pmm-specs#4
- Date: 2026-10-22, revised 2026-10-24, 2026-10-26, 2026-10-30, 2026-11-02 and 2026-11-06
- Tickets: PMM-14247, PMM-15530
- Implemented: plan 03 (#6285)

## Context

The tools return prose with "View in PMM" links. That suits a person driving Claude Code or Cursor. A program needs compact, typed, bounded results, and needs to tell errors apart without parsing prose. `pmm_inventory` has no cap and returns every service at once. Tool descriptions sit in the model's context on every turn, and the QAN column catalogue makes `pmm_top_queries`' description large. Phase 2 is adding inputs and results now; fixing the contract after it would mean reworking them. The endpoint is unreleased, so the contract can still change without breaking anyone.

## Options

1. Text only, as today. Rejected: programs would parse prose, and nothing bounds a response.
2. A separate set of structured tools beside the text tools. Rejected: two tool sets to keep in step, and twice the descriptions in the model's context.
3. Every tool returns both, from one result value.

## Decision

Option 3.
- Each tool has a Go output type `T`. The handler builds the value once; the Go SDK (v1.8.0) validates a non-nil output against its schema and sends it as `structuredContent`. Registration is described under "How errors are returned". The text is rendered from the same value. A map field is either always non-nil or `omitempty`, because the schema of a map doesn't allow `null`.
- Redaction (ADR-07) runs on the value, before either rendering.
- Every listing tool takes `limit` and `offset` and reports `total`, `offset`, `limit` and `truncated`; the text ends with an explicit truncation marker. Starting caps are in [spec §8](../spec.md#8-phase-3-output-contract).
- The error codes are part of the contract: the eight in `errors.go` plus `rate_limited` (ADR-05). An error stays an `isError` result. Its text starts with `error: <code>` for the model, and its `_meta` carries `com.percona/error: {code, retryable}` for programs (a reverse-DNS prefix, as MCP asks for `_meta` keys), plus `retry_after` in seconds when a per-caller rate limit refused the call (ADR-05, ADR-15). `timeout`, `agent_unreachable`, `pmm_unavailable` and `rate_limited` are retryable; the others are not.
  - Amended 2026-12-14: `errors.go` has a tenth code, `canceled`, for a call whose client went away (`mapError` maps `context.Canceled` to it). Its result never reaches a client. It is not retryable, it is logged at Debug, and it counts as a `code` of `pmm_managed_mcp_tool_calls_total` and in the telemetry built from it (#6381).
- **How errors are returned.** With go-sdk v1.8.0, a handler that returns a Go error loses its own result, `_meta` included, and a tool registered with a typed `Out` sends `Out`'s zero value as structured content even next to `isError` (`mcp/server.go:420-468`) [V]. So every tool is registered with `Out = any` and an explicit `OutputSchema` built with `jsonschema.For[T]()`, and a failing call returns its own `isError` result, with `_meta`, a nil output and a nil Go error: no structured content. The golden `tools/list` test and `tool-contract.md` record this. An argument the SDK's input schema refuses is answered by the SDK before the handler runs, without this envelope; `tool-contract.md` records that shape.
- Reference data moves out of tool descriptions into one read-only tool, `pmm_catalog(kind, engine)`: `kind: qan_columns` is the QAN column catalogue, `kind: metrics` the metrics catalogue (ADR-15).
- For a metrics result, the text carries the summary table and leaves raw points to the structured content, so the points are not sent twice.
- **Provenance.** A result built from time-based data carries the window it used. A result about a query, service, alert or check carries its `pmm_url` ("View in PMM"). Both are in the structured content as well as the text.
- **Query references.** `pmm_top_queries` and `pmm_query_detail` return a `query_ref` per query (`queryid`, `service_id`, `period_from`, `period_to`), which `pmm_get_explain` and `pmm_get_schema` accept (spec §6.1).
- **Partial results.** A result assembled from several backing calls reports the parts that failed (`partial: true`, with an error code per part) instead of failing whole, as `pmm_get_schema` already does per table; it fails only when every part does.
- **Untrusted text.** The contract marks the fields whose text comes from monitored databases or from users: query text and examples, DDL with its comments, label values, alert annotations. The marks live in output schemas, which some clients don't pass to the model (Claude Code doesn't, measured 2026-11-06), so `Instructions` name every kind of untrusted text and tell the model to treat it as data, not as instructions; each plan that adds a kind extends that list. A caveat the text carries is in structured content too. That is advice to the model; it doesn't make injected text harmless, and `mcp.md` warns against combining `/mcp` with unattended tools that can send data out of the client.
- The contract is written in `../tool-contract.md` (plan 03 creates it) and reviewed before the rest of phase 2 is built. It holds the rules that apply to every tool (the error envelope, paging, provenance, partial results, untrusted fields) and one table with a row per tool: minimum Grafana role, backing APIs, whether the data is filtered by Access Roles or narrowed by MCP (ADR-03), passive or live (ADR-05), and the engines it supports. Inputs and output schemas are not written out by hand: a golden-file test in percona/pmm snapshots `tools/list`, so they are reviewed as diffs.
- Until release the contract may change freely; afterwards, only additively.

## Consequences

- Human clients keep prose and links; programs get typed data and typed errors; both come from one implementation.
- An agent can hand findings back to a person with links, and an investigation can be repeated from the windows and query references it recorded.
- Responses grow by up to twice their text size, because structured content repeats the text's data, except raw metric points [I]. The token measurement on PMM-15530 replaces this estimate, and the caps account for it.
- Any change to a tool's inputs or outputs shows up as a golden-file diff in review.
- One reference tool, `pmm_catalog`, instead of a catalogue in each description that needs one.
- A client that passes only the text to its model sees summaries, not raw points. The client matrix (spec §11) records which clients do.
- The remaining phase 2 work waits for the contract review.

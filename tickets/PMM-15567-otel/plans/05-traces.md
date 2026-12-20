# OTel 05: Traces Implementation Plan (task level, re-plan before execution)

> **For agentic workers:** this plan is at **task level**. Its interfaces depend on code that plans 01–04 and 08 create. Before executing it, re-run superpowers:writing-plans on this file against the merged code to expand each task into steps. Then use superpowers:subagent-driven-development.

**Goal:** Applications instrumented with OpenTelemetry send traces to their node's collector. PMM samples them, stores them in `traces`, and shows them to Admins on a native Traces page in the PMM UI, with a service map and links from spans to PMM services, QAN and logs.

**Architecture:**
- `pmm-admin add traces` turns on an OTLP receiver (gRPC and HTTP, on `127.0.0.1` only) in the node collector. That collector overwrites the PMM identity, samples probabilistically, caps the span rate, and forwards over the existing `/otlp/` path.
- The server collector gets a traces pipeline into ClickHouse.
- An Admin-only `TracesService` in pmm-managed builds the SQL from structured filters and reads as `otel_reader`, the way plan 08's `LogsService` does for logs. The Traces page is built on it. There is no Grafana datasource and no dashboard (ADR-23, D45).
- Correlation is done by `TracesService` at query time, against inventory, and only inside the span's own node (D44).

**Spec:**
- PMM-15579, PMM-15580, PMM-15582;
- [analysis](../spec.md) §1 (profiles and eBPF are out of scope), §3, and decisions D31, D41, D44–D46, D51 and D69;
- ADR-02, ADR-06 and ADR-23;
- the [roadmap](00-roadmap.md).

**Depends on:** plans 01–03; plan 04, Task 1 (the shape of `remove traces`, D9); plan 08, Tasks 1–4 (the query code and the page that this plan follows).

## Findings to resolve in the re-plan

The review of 2026-12-18 found these against this plan. They are not applied above, because the re-plan rewrites the tasks; each one must be settled before Task 1 starts.

1. **Senders off the host network can't reach the receiver.** It binds loopback only, so apps on a Docker bridge, in another pod (a pmm-client sidecar shares the database pod's network, not the app's) or on another host can't send. Contrib's `bearertokenauth` authenticates OTLP receivers today: build it in with receiver TLS, and allow a non-loopback bind with a per-collector token.
2. **No pipeline for application OTLP logs**, although ADR-03 and ADR-27 assume one. File logs rarely carry a `TraceId`, so a span's link to logs will usually be empty. Add a logs pipeline to the same receiver, with the same identity overwrite.
3. **Port clash on the PMM Server node.** The default HTTP port 4318 is the server receiver's `127.0.0.1:4318`. Refuse `add traces` there, or use other defaults.
4. **Table names, settled in this round:** `otel.traces`, to match `otel.logs`, with the helpers `traces_trace_id_ts` (view `traces_trace_id_ts_mv`) and `traces_service_name` (view `traces_service_name_mv`); the plan below uses them. With `create_schema: false` the exporter writes only to `traces_table_name`, so the config renders `traces_table_name: traces`. Plan 01's cleaner already reads each table's signal from the map in `tables.go`, not from a name prefix, and ADR-05 says so.
5. **Upstream's trace DDL changed** on 2026-12-03 (contrib #50878): its trace-id helper is now an `AggregatingMergeTree` partitioned by week and ordered by `TraceId`. A daily helper is PMM's own choice; name its engine.
6. **The sampler's default mode drops spans.** In `hash_seed` mode, a span whose `tracestate` already carries an OTel `rv` or `th` value is dropped (`fail_closed: true`), and a sender's `sampling.priority` forces keep or drop. Set `mode: proportional` and document the override.
7. **Traces share one cap with logs.** 1,000 spans a second from one node is 86M spans a day, the whole log load of ADR-12, so a trace burst would drop days of logs. Give each signal its own byte budget.
8. **Span timestamps.** Spans keep the sender's times: one far out of range fails its batch with too many partitions, taking other nodes' spans with it, and times after 2262 overflow `DateTime64(9)`. Drop and count spans outside [now − traces retention, now + 1 day] (as D55 does for logs), with a contract test that mixes one into a valid batch.
9. **`traces_service_name` isn't replicated in HA.** A plain `ReplacingMergeTree` lives on one replica, so the cleaner's drops and Purge reach only that one. Add a `ReplicatedReplacingMergeTree` value to qan-api2's engine template, and check every table's engine in `TestContractDataTablesCoverDatabase`.
10. **Trace queries need bounds.** The service map's parent-child self-join holds every span of the range in memory and fails under 1 GiB beyond short windows. Cap its range or build edges with `GROUP BY TraceId`, and keep upstream's trailing `Timestamp` in the key.
11. **Limits from the logs work:** the node's trace receiver sets `max_request_body_size: 4194304` on HTTP and `max_recv_msg_size_mib: 4` on gRPC, as the server's receiver does (D58), and the trace tables get per-table grants (D64).

## Global Constraints

The roadmap's constraints apply. In addition:

**Receiver** (PMM-15579):
- Without `add traces`, no OTLP port is open.
- **Loopback only.** The receiver has no authentication and no TLS, so it listens on `127.0.0.1` and nowhere else. The address is not a parameter: there is no `--listen-address`, and pmm-agent always renders `127.0.0.1`, so nothing the server sends can change it. This is narrower than PMM-15579, and ADR-06 is amended to match (D54): another address waits until the receiver can authenticate senders.
- In a pmm-client container `127.0.0.1` is the container's own, so `add traces` there needs host networking; the docs say so.
- Defaults are `--grpc-port` 4317 and `--http-port` 4318.

**Identity** (ADR-02, D44):
- Spans carry the node's `pmm.node_id` and `pmm.agent_id`, even when the sender set other values, and keep the sender's `service.name`.
- A sender's `pmm.service_id` and `pmm.service_name` are removed. So a span has no service key: `traces` has no `PmmServiceId` column, nothing filters spans by a stored service id, and plan 06 decides access to spans by node only.

**Sampling:**
- Sampling defaults to 10 %, set per node with `--sampling-percent`.
- A per-node span-rate cap uses a `tail_sampling` rate-limiting policy, with a provisional 1000 spans/s until PMM-15592. It holds spans in memory, so D31 does not cover spans.
- **Traces that cross nodes.** Each node samples on its own.
  - The sampler decides by trace id [I], so nodes with the same percentage keep the same traces.
  - With different percentages, a trace is complete only when the node with the lowest percentage keeps it.
  - The rate cap drops traces as this node sees them [I], so the traces a node takes part in are partial while it is over its cap.
  - `GetTrace` marks a trace `partial` when a span's parent is missing, and the page says so. The docs recommend one percentage for all nodes that serve the same application.

**Storage** (D45):
- Every trace table is partitioned by day and has no TTL.
- `traces_retention_days` and the size cap apply through plan 01's cleaner once Task 3 adds the trace tables to its list.
- A span keeps its start time, because replacing it would break its trace. One with a wrong start time lands in that day's partition, which the cleaner drops once it is older than the traces retention or more than one day ahead (D69).
- The database is the one `--clickhouse-otel-name` names (D46); no SQL writes `otel.` literally.

**Reading** (D45):
- Rule `"/v1/traces": admin`, and the page uses `<Page roles={[OrgRole.Admin]}>`. Plan 06 adds LBAC.
- Plan 08's query-safety rules and limits apply: structured filters only, every value a bound parameter, a time range of at most 31 days, `max_execution_time = 30`.

**Version gate and docs** (D36):
- `OtelTracesSupportVersion` is the release that ships this plan. Its test uses the newest pmm-agent version that must be refused.
- Each code PR carries its docs and its `release-notes/next.md` entry.

**To confirm at the pinned versions** [I]. Each is the first step of the task named:
- Task 1: the upstream exporter's trace DDL: its columns, the trace-id helper table and its materialized view, their partitioning and TTL. Also that with `create_schema: false` the exporter writes to `traces` only.
- Task 4: that `probabilistic_sampler` decides from the trace id and the percentage alone. And what the `tail_sampling` rate limit costs in memory: it may hold every trace for its decision wait.

## Review Focus

1. **A node that already runs a collector or Grafana Alloy on 4317/4318.** Expected: the collector fails to bind, and the source of the problem shows in `pmm-admin list` and in Inventory; other agents are unaffected. Test in Task 4.
2. **A sender that sets `pmm.node_id` or `pmm.service_id` itself.** Expected: `pmm.node_id` and `pmm.agent_id` are overwritten, and `pmm.service_id` is dropped. Test in Task 4 (`TestRenderTracesOverwritesIdentity`).
3. **A trace whose spans come from two nodes with different sampling percentages.** Expected: every span is stored with its own node's identity; `GetTrace` joins them by `TraceId`, and sets `partial` when a parent span is missing. Tests in Task 5 (`TestGetTraceAcrossNodes`, `TestGetTracePartialWhenParentMissing`).
4. **A trace id that is not 32 hex characters.** Expected: `InvalidArgument`. A valid one is a bound parameter. Test in Task 5 (`TestGetTraceRejectsBadID`).
5. **A span whose `server.address` is a DNS name while inventory holds an IP, or the reverse.** Expected: no link, and nothing fails. Test in Task 7 (`TestCorrelateDNSNameDoesNotLink`).
6. **A span to `127.0.0.1:3306` while every node runs a MySQL on that address.** Expected: it links to the MySQL on the span's own node, and to no other. Test in Task 7 (`TestCorrelateLoopbackStaysOnNode`).

---

### Task 1: Trace schema

- **Files:**
  - `qan-api2/migrations/otel/sql/NN_traces.up.sql` and `NN_traces.down.sql`, the next number in the `otel` chain
  - `qan-api2/migrations/otel_test.go`
- **Produces:**
  - `traces`: the upstream exporter's columns, plus `PmmNodeId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.node_id']`. `PARTITION BY toDate(Timestamp)`, `ORDER BY (PmmNodeId, ServiceName, SpanName, toDateTime(Timestamp))`, no TTL.
  - `traces_trace_id_ts (TraceId String, Start DateTime, End DateTime)`, filled by the materialized view `traces_trace_id_ts_mv`. `PARTITION BY toDate(Start)`, no TTL, whatever the upstream template has.
  - `traces_service_name (Day Date, PmmNodeId LowCardinality(String), ServiceName LowCardinality(String))`, a `ReplacingMergeTree` filled by `traces_service_name_mv`. `PARTITION BY Day`, `ORDER BY (PmmNodeId, ServiceName)`, no TTL.
- **Tests:**
  - `TestRunOtelCreatesTraces`: the tables exist, and inserting spans fills both helper tables.
  - `TestTraceTablesPartitionedByDayNoTTL`: for each of the three tables, `system.tables` shows a daily partition key and no TTL.
  - `TestTraceLookupByID`: a trace whose spans come from two nodes is found by `TraceId` through the helper table.
- **Commit:** `PMM-15579 Add otel trace tables`

### Task 2: Server traces pipeline

- **Files:**
  - `managed/services/otel/server_config.go`, its golden file and its test
  - `managed/services/otel/contract_test.go`
  - `managed/services/grafana/auth_server.go`: `{http.MethodPost, "/otlp/v1/traces"}` in `boundGrants`, so node tokens can send spans (D79), with its `TestIsGrantedByBinding` case
- **Produces:**
  - a `traces` pipeline: `[otlp] → [memory_limiter, transform/redact] → [clickhouse]`, with `traces_table_name: traces`, queued and batched the way plan 01's logs pipeline is (D41);
  - redaction that also runs on `span.attributes`, where `db.statement` can carry `password=`, on `resource.attributes` (`process.command_line`) and on span events' attributes (`trace_statements` and `spanevent` statements, with the same patterns as logs), and `transform/stringify` and `redaction/keys` in the traces pipeline (D57).
- **Tests:**
  - an updated golden file;
  - `TestContractTraces` (`oteltest.NewContractDB`): one OTLP JSON span with `db.statement` containing `password=hunter2` lands in `traces` with the password masked.
- **Commit:** `PMM-15579 Store traces on PMM Server`

### Task 3: Retention, size cap and purge for the trace tables

- **Files:**
  - `managed/services/otel/tables.go`: add `traces`, `traces_trace_id_ts` and `traces_service_name` to `dataTables` with `SignalTraces` (plan 01, Task 9)
  - `managed/services/otel/cleaner_test.go`, the purge test and `contract_test.go`
- **Produces:**
  - The cleaner drops the trace tables' partitions by `traces_retention_days` (their signal in `dataTables`), counts them in the size cap, and `Purge` truncates them.
  - The materialized views hold no data and are not listed.
- **Tests:**
  - `TestPlanCleanupTracesRetention`: with a traces retention of 3 days and a logs retention of 7, a 5-day-old partition is dropped from each trace table and kept in `logs`; one dated 3 days ahead is dropped too.
  - `TestPurgeTruncatesTraceTables`.
  - `TestContractDataTablesCoverDatabase` (real ClickHouse, `oteltest.NewContractDB`): every MergeTree-family table in the test database except `otel_schema_migrations` is in `dataTables`, with a daily partition key and no TTL.
- **Commit:** `PMM-15579 Apply retention to trace tables`

### Task 4: Node traces receiver, sampling, and `pmm-admin add/remove traces`

- **Files:**
  - `api/agent/v1/otel.proto`: `OtelTracesReceiver { bool enabled = 1; uint32 grpc_port = 2; uint32 http_port = 3; uint32 sampling_percent = 4; uint32 max_spans_per_second = 5; }` as `OtelCollectorParams.traces_receiver = 4`. It has no address field.
  - `api/otel/v1/otel.proto`: `ChangeTracesReceiver`
  - `managed/models/agent_model.go` and the next migration: a nullable JSONB `otel_options` column on `agents`, `OtelCollectorOptions{TracesEnabled bool; GRPCPort, HTTPPort, SamplingPercent, MaxSpansPerSecond uint32}`
  - `managed/services/agents/otelcollector.go`
  - `agent/agents/otelcollector/render.go`:
    - an `otlp` receiver bound to `127.0.0.1`;
    - a `traces` pipeline: `[otlp] → [memory_limiter, resource/pmm (upsert pmm.node_id, pmm.agent_id; delete pmm.service_id, pmm.service_name), probabilistic_sampler, tail_sampling (rate_limiting)] → [otlp_http]`, queued and batched the way plan 02's logs pipelines are (D41)
  - `version/features.go`: `OtelTracesSupportVersion`
  - `admin/commands/management/add_traces.go` and `remove_traces.go` (following plan 04's D9 outcome)
  - `admin/commands/list.go`: receiver ports and sampling
- **Tests:**
  - `TestRenderTracesReceiverDefaults`: `127.0.0.1:4317` and `127.0.0.1:4318`, sampling 10, 1000 spans/s.
  - `TestRenderTracesReceiverIsLoopback`: no parameter value gives another bind address.
  - `TestRenderNoOTLPWithoutTraces`.
  - `TestRenderTracesOverwritesIdentity` (Review Focus 2).
  - `TestAddTracesFlags` and `TestRemoveTraces`.
  - `TestChangeTracesReceiverOldAgent`: `FailedPrecondition` for the newest version that must be refused.
  - On a CHAOS VM: a port clash shows in `pmm-admin list`; `telemetrygen traces --otlp-insecure` at 100 % sampling lands in `traces`, and at the default about 10 % does.
- **Commit:** `PMM-15579 Add pmm-admin add/remove traces`

### Task 5: `TracesService`, Admin-only

It follows plan 08, Tasks 1 and 2: the same package layout, cursor, limits and `otel_reader` pool.

- **Files:**
  - `api/traces/v1/traces.proto` (package `traces.v1`), registered in `api/Makefile` as plan 08 registers `logs`
  - `managed/services/traces/service.go`, `query.go`, `cursor.go`, `deps.go` and their tests
  - `managed/cmd/pmm-managed/main.go`: gRPC and gateway registration, on plan 08's `otel_reader` pool
  - `managed/services/grafana/auth_server.go`: `"/v1/traces": admin`
  - `api/logs/v1/logs.proto` and `managed/services/logs/query.go`: a `trace_id` filter in `logs.v1.Filters`, at the next free field number, matched against the `TraceId` column
  - `api-tests/traces/search_test.go`
- **Produces:**

  | RPC | HTTP | Returns |
  |---|---|---|
  | `Search` | `POST /v1/traces:search` | spans matching the filters, newest first, with a keyset cursor |
  | `GetTrace` | `GET /v1/traces/{trace_id}` | every stored span of one trace, and `partial` |
  | `Histogram` | `POST /v1/traces:histogram` | per bucket: spans, error spans, and duration p50, p95 and p99 |
  | `Facets` | `POST /v1/traces:facets` | nodes, apps, span names and span kinds with counts; each ignores its own dimension |
  | `ServiceMap` | `POST /v1/traces:serviceMap` | edges from caller app to callee app, with calls, errors and p95 |

  - `Filters`: a time range, node ids, apps (`service.name`), span names, span kinds, status, a minimum duration and a trace id.
  - `GetTrace` takes the trace's time window from `traces_trace_id_ts`, caps the number of spans, and sets `partial` when the cap cut the trace or a span's parent is not in the response.
  - nginx serves it through the generic `/v1/` location. No gRPC location is added.
- **Tests:**
  - `TestBuildTraceSearchBindsEverything`, `TestTraceSearchRejectsMissingOrLongRange`;
  - `TestGetTraceRejectsBadID`, `TestGetTraceAcrossNodes`, `TestGetTracePartialWhenParentMissing`;
  - `TestTraceFacetsIgnoreOwnDimension`, `TestServiceMapEdges`;
  - api-test: a Viewer gets 403 on each of the five routes; after `telemetrygen`, an Admin gets the spans.
- **Commit:** `PMM-15580 Add the TracesService read API`

### Task 6: Traces page in the PMM UI

It follows plan 08, Tasks 3 and 4: the same hooks, URL state, details pane and empty and disabled states.

- **Files:**
  - `ui/apps/pmm/src/api/traces.ts`, `types/traces.types.ts`, `hooks/api/useTraces.ts`
  - `ui/apps/pmm/src/pages/traces/*`, the route, and `NAV_TRACES` in `navigation.constants.ts`, Admin-only
  - plan 08's log details pane: the "View trace" action
- **Content:**
  - filters: node, app, span name, span kind, status and minimum duration;
  - charts: throughput, error %, and duration p50, p95 and p99, drawn with `@mui/x-charts`, already a dependency (D51), in the user's PMM time zone;
  - top apps and span names, and a preset filter for database client spans;
  - the span table;
  - trace details: a waterfall of the trace's spans, the "partial trace" notice, a span's attributes, and a link to Logs filtered by its trace id;
  - the service map, as a table of edges that opens the spans of an edge. A drawn graph is left to the re-plan.
- **Tests:** Vitest for the disabled and empty states, the partial notice, the link to Logs and the Admin-only route.
- **Commit:** `PMM-15580 Add the Traces page`

### Task 7: Correlation

- **Files:**
  - `managed/services/traces/correlate.go` and its test
  - `api/traces/v1/traces.proto`: `pmm_service_id` and `pmm_service_name` on the returned span, and `service_id` in `Filters`
  - the Traces page: a correlated span links to its service dashboard and to QAN (`/graph/d/pmm-qan/pmm-query-analytics?var-service_name=…`, with the page's time range)
  - the service dashboards: a link to the Traces page with `service_id` set
- **Produces:**
  - **The key includes the node** (D44). A span links to a service only when the span's `PmmNodeId`, and its `server.address` and `server.port` (falling back to `net.peer.name` and `net.peer.port`), equal the service's node id, address and port exactly.
  - So `127.0.0.1:3306` means the MySQL on the span's own node. Not linked in this version: a database on another node (that needs a key the sender can't choose), a service added by socket, `localhost` against `127.0.0.1`, a DNS name against an IP. PMM-15582's acceptance is restated to match.
  - Nothing is stored. `TracesService` resolves the link from inventory at query time, with the 30 s cache plan 08 uses for names.
  - `Filters.service_id` is resolved the same way: the service looks up the service's node id, address and port in inventory and filters spans on those three. It never reads a service id from a span.
- **Tests:**
  - `TestCorrelateExactAddressAndPort`, `TestCorrelateLoopbackStaysOnNode`, `TestCorrelateOtherNodeDoesNotLink`, `TestCorrelateDNSNameDoesNotLink`;
  - `TestSearchByServiceIDUsesInventoryKey`;
  - on a Feature Build: a span to a monitored MySQL on the same node carries a link that opens QAN filtered to that service.
- **Commit:** `PMM-15582 Correlate spans with PMM services`

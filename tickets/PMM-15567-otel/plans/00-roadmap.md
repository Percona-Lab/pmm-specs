# OpenTelemetry in PMM: roadmap and shared contract

> **For agentic workers:** this file is the index. Execute plans 01–08 one at a time, each with superpowers:subagent-driven-development (recommended) or superpowers:executing-plans. Every plan's tasks implicitly include the **Shared contract** and **Global constraints** below.

**Goal:** Collect database, OS, application and PMM Server logs, and later traces, through OpenTelemetry Collectors, and store them in ClickHouse next to QAN. The work follows epic [PMM-15567](https://perconadev.atlassian.net/browse/PMM-15567).

**Spec:** [`spec.md`](../spec.md), together with PMM-15567 and its child tickets. The analysis records decisions D1–D79: D1–D17 were decided in the interview on 2026-10-10, D18–D24 in the review on 2026-10-11, D25–D28 on 2026-11-05, D29 on 2026-11-09, D30–D34 on 2026-11-10 and D35 on 2026-11-17. D36–D46 come from the review of 2026-12-13, which re-targets the work at 3.13.0, D47–D54 from the review of 2026-12-14, which read the merged documents against `main` at `5be40ed6d3`, D55–D68 from the review of 2026-12-18, against `main` at `c15d6f6c88`, and D69 to D79 from the product owner's decisions of 2026-12-20, which also move the release to 3.14.0 (D36). If the epic owner or the architects overturn one when reviewing ADR-19, ADR-20, ADR-23, ADR-24 (the D12 API path), ADR-26 or ADR-28, re-plan the tasks that decision lists under "Blocks". D80–D86 are the product owner's decisions of 2026-12-23 and replace ADR-25 (ADR-29); D87–D100 are review proposals that the product owner accepted on 2026-12-27. The spec's open questions (§8) list what they are asked to decide together.

---

## Plans and order

| Plan | Scope | Tickets | Repos | Depends on |
|---|---|---|---|---|
| (Phase 0) | ADRs in [`adr/`](../adr/), threat model, capacity harness. These are not code plans; they run alongside plan 01. The ADRs are drafted there: ADR-01..14, plus ADR-17..28. Merge the ADRs and get the threat-model sign-off before plans 01 and 02 merge. | PMM-15590, 15591, 15592 | pmm | — |
| [01](01-server-receiver.md) | OCB collector build; server receiver; `otel` schema; ClickHouse users; settings and `PMM_ENABLE_OTEL`; `/otlp/`; redaction; retention and size cap; status and purge; HA server bits | PMM-15571, 15577 (build, server image), 15594 (server side) | pmm, percona-helm-charts | D14, D56, D69, D70; PMM-15320 for Task 7 (D79) |
| [02](02-node-collector.md) | `OTEL_COLLECTOR` agent type; `log_sources`; parser presets (backend, built-ins); config params and agent-side rendering; the collector under pmm-agent's user (ADR-26); status per source; PMM Server's own logs (all 14 files in `/srv/logs`); self-metrics scrape; telemetry | PMM-15572, 15574 (backend), 15575, 15577 (client packaging), 15593 (scrape) | pmm | 01 Tasks 1–4 and 9; Tasks 8, 9 and 10b also 01 Tasks 5–7 |
| [03](03-ui-and-grafana.md) | Settings → OTEL tab (settings, presets, log sources); collector health dashboard and alerts. No Grafana OTEL datasource or Logs dashboard (ADR-23) | PMM-15574 (UI), 15593 (dashboard, alerts) | pmm | 01, 02; Task 4b also needs 04, Task 3 |
| [04](04-database-logs.md) | Tasks 1–5 in 3.14.0 (D29, D36, D100): `pmm-admin add/remove logs`, log discovery on the agent and in pmm-managed, `--collect-logs` on `add mysql/postgresql/mongodb`, on by default, database presets. Phase 1b: `--discover`, Task 6 (Valkey, including its `--collect-logs` and preset) and Task 7 (the `auto` preset and preset suggestions for unknown formats) | PMM-15573, 15584, 15585, 15586, 15587, 15723 (auto-detection), 15724 (Valkey) | pmm | 02; Task 7 also needs 03 and 08, Task 1 |
| [05](05-traces.md) | Trace schema; server traces pipeline; retention for the trace tables; node traces receiver (loopback only) and sampling; `pmm-admin add/remove traces`; the Admin-only `TracesService` and a native Traces page (D45); correlation inside the span's node (D44) | PMM-15579, 15580, 15582 | pmm | 01–03; 04, Task 1 (D9); 08, Tasks 1–4. Re-plan with writing-plans once 08 has merged |
| [06](06-lbac.md) | LBAC for logs and traces: ingest identity, the shared selector evaluator, the LBAC predicate on `LogsService` and `TracesService`, the opt-in setting, failing closed (D44) | none yet: propose a follow-up epic | pmm | 05, 08, PMM-15320 and PMM-15340 (D79). Design-level; re-plan before execution |
| [07](07-access-hardening.md) | Access hardening of existing surfaces found during research. Two parts shipped in 3.11.0 (PMM-15697, PMM-15339); the plan tracks the rest | private PMM Jira tickets | pmm, grafana | none: independent of 01–06; can start now |
| [08](08-log-explorer.md) | Native Logs explorer in the PMM UI with peak-ui: the `LogsService` API (search, context, histogram, facets) and a page with filters, histogram, table, details pane, live tail, export and deep links. The only log UI (ADR-23). Task 7 (the Patterns view) follows in the release after 3.14.0 (D27) | PMM-15722 | pmm | 01 Tasks 2–4 and 8, 02; Task 3 also 04 Task 3 |

**Order inside the release:** the preset backend (plan 02, Tasks 2, 2b and 3) merges before the rest of plan 02's collector work (Tasks 4 and later), and plan 04, Task 5 (database presets) before plan 04, Tasks 2–4.

**Release gating** (D25, D29, D30 and D32, re-targeted at 3.14.0 by D36):
- Phase 0, plans 01, 02, 03 and 08 (Tasks 1–6), and plan 04 Tasks 1–5 make up the **3.14.0** Technical Preview. 3.12.0 was branched on 2026-12-11 without OTel code, and 3.13.0 ships PMM-15320's node tokens, which `/otlp/` builds on (D79). Plan 08 is required: the native explorer is the only log UI (D26, ADR-23).
- **Release criterion** (D29, D30): Add a MySQL, PostgreSQL or MongoDB service with `pmm-admin add` on the same host as its database; a line written to its log after that shows in the explorer within a few minutes, filtered to that service, with no log source configured by hand. It must also hold when the database is down at add time, which needs `--skip-connection-check`: once it is back, its log appears within one retry interval, at most 13 minutes for the first ten failures and 73 minutes after them (plan 04, Task 3). Packaged pmm-agent runs as root, and so does the collector (D35), so it reads every database log the allow-list covers (D47). When pmm-agent runs as a non-root user and can't read a log (D30), it passes when the request's reason and `pmm-admin` give the exact command, and the log appears within one retry interval after the user runs it.
- **Release condition** (D32): QA (PMM-15578) runs that workflow on a Feature Build, on Ubuntu 24.04 and on one RHEL 9-family OS, with MySQL 8.4, PostgreSQL 17 and MongoDB 7 (Percona Server for MongoDB 7 on Ubuntu, D97) in their default configuration, and records the packages used. Numbered marker lines are written through each database while ClickHouse is stopped for 10 minutes, and while pmm-agent, the server collector, pmm-managed, Grafana and PMM Server are each restarted. It passes when every marker is in `otel.logs` at least once; duplicates are allowed (D31). A node that is refused while pmm-managed or Grafana is down gets a 503 and retries; only a credential Grafana refused gets a 401 (plan 01, Task 7). Writing a marker into MySQL's error log needs `log_error_verbosity = 3` [I], the one recorded deviation from the default configuration.
- **Default** (D80, ADR-29): on for new installs and after upgrade. Off only when the OTEL passwords of an external ClickHouse are unusable (D86) or an Admin or `PMM_ENABLE_OTEL=false` turns it off. The capacity test (PMM-15592) doesn't block the release (D81).
- Plan 04 Tasks 6 and 7, and `--discover`, are Phase 1b. Plan 08 Task 7 (the Patterns view) follows in the release after 3.14.0 (D27).
- Plan 05 is Phase 2.
- Plan 06 needs its own epic.

The QA automation ticket (PMM-15578) adds its tests in percona/pmm-qa against each Feature Build. Each plan lists the API tests it adds in this repo.

**Docs:** in [`documentation/`](https://github.com/percona/pmm/tree/main/documentation), following `documentation/AGENTS.md`. Each code PR carries the docs for what it adds and its entry in `documentation/docs/release-notes/next.md`: docs publish from the release branch, so a merge to `main` doesn't publish them (D36). Together the PRs cover:
- the "Logs & traces (OpenTelemetry)" section, marked Technical Preview;
- `PMM_ENABLE_OTEL` and the Helm value;
- the `pmm-admin` commands;
- presets;
- retention, the size cap (100 GB by default, D83) and the disk watermark: ingest pauses at 80% full, with a warning and a switch in Settings → OTEL (D84);
- who can read logs;
- redaction is best-effort: what it masks and what it doesn't (plan 01, Task 8's corpus);
- the default: on for new installs and after upgrade (D80), how to turn it off, and why it stays off on an external ClickHouse without OTEL passwords (D86);
- `pmm-admin add` collects the database's own log by default; on the default it prints nothing about logs when OTEL is off or the service is remote, and with `--collect-logs` typed it prints the state and the reason; `pmm-admin update` turns collection on or off later;
- the sizing guide, from the capacity test (PMM-15592);
- log collection across collector restarts is best-effort: what survives a rotation while the collector is down, and what doesn't (plan 02, Task 6);
- where database log discovery works: native installs, and pmm-agent sharing the database's filesystem; what `not_local` means (plan 04, Task 2);
- the collector runs under pmm-agent's user, root on packaged installs (ADR-26); with a non-root pmm-agent, the commands that add its user to `adm` and `systemd-journal`, and the one command per database that `pmm-admin` prints: plan 04, Task 2's spike fixes which databases need one (D30);
- the allow-list: its default covers the database packages' log locations only, and how to add a directory for OS and application logs in `pmm-agent.yaml` (D38); a line from a file that resolves outside its source's directory or the allow-list, such as one behind a symlink created later, is dropped on the node and not stored (D71);
- a line older than the retention is dropped and counted; one dated more than a day ahead is stored under the time the server received it, with the original in `pmm.original_timestamp`; a line without a timestamp gets the time the node read it (D55);
- the cap drops the oldest days first, never today's; when today's logs alone exceed it, an alert fires and ingest goes on, so a flood can evict older days down to today (D69);
- that a time with no zone in the line is read in the collector's zone, UTC in the pmm-client container unless `/etc/localtime` is mounted, and how to set a source's `time_zone` (D62);
- how long a node's queue lasts while it can't send: 1 GiB is about 2.5 days at 20 lines a second and about an hour at 1,000, and compaction at start needs as much free space again on the data volume (D60);
- delivery is at least once: nothing is lost across restarts and while ClickHouse is unreachable for less than the queues hold; a power loss of a node can lose its queue's last writes, and a torn queue file is renamed aside and its records lost (D60); a killed node collector can lose the multi-line entry a preset was still joining (D41); the server collector retries without a time limit, so a batch ClickHouse rejects stays queued until its cause is fixed or the queue is removed by hand, and the queue-full alert and the status show it (D70); a retry can store a line twice (D31);
- Purge deletes stored logs, not what is still queued;
- the `docker run` mounts for database log directories, and the `pmm-client-data` volume that keeps the collector's checkpoints and queue across container upgrades; journald collection needs the packaged pmm-client (RPM or DEB) on the host, not the container (D72);
- a correction of the 3.8.0/3.8.1 statement that PMM accepts no inbound OTel traffic;
- external ClickHouse: the database, the two users and `PMM_CLICKHOUSE_OTEL_DATABASE`; the two new rows in `credentials_as_files.md`;
- downgrade: not supported. An older server doesn't know the collector's agent row, which every install gets (ADR-29): it fails to send state to that pmm-agent and can't list it (`managed/services/agents/state.go:418-419`, `managed/services/converters.go:659-660`). As for any PMM release, going back means restoring a backup made before the upgrade (`documentation/docs/pmm-upgrade/upgrade_docker.md:8`). An older pmm-client never receives the agent type.

**Follow-ups** (not planned here):
- Generated passwords for every built-in ClickHouse user (`default`, `grafana`, `otel_writer`, `otel_reader`), kept across upgrades (D34). No ticket yet.
- The Patterns view (plan 08, Task 7; D27) in the release after 3.14.0. The `PatternHash` column ships in 3.14.0, so no migration is needed then.
- Open a log line's query in QAN (`findQuery`, D28). Two options: a new qan-api2 RPC that matches a statement or a MongoDB query ID against `pmm.metrics` (preferred: qan-api2 owns that table and its LBAC), or pmm-managed reading `pmm.metrics` directly, as the prototype does. The MongoDB query ID needs pmm-agent's fingerprinter moved to a shared package either way.
- AI-drafted parsers for unknown formats (D23), filed as [PMM-15725](https://perconadev.atlassian.net/browse/PMM-15725): opt-in, redacted samples, a model the admin configures, admin approval. It is blocked by PMM-15723 and PMM-15574. No ticket yet owns the setting for the admin-configured model; file one, or add it to PMM-15725's scope, before that work starts.

**Outside this repo:**
- pmm-dump support for `otel.logs` (PMM-15571 asks for it) lives in percona/pmm-dump. File a ticket there once plan 01 has merged.
- Kubernetes sidecar mounts need the Percona operators (PMM-15577). File one ticket per operator, listing the mounts from plan 02, Task 10b.

**Not planned here** (analysis D8):
- **Profiles:** OTLP profiles are Alpha, and the ClickHouse exporter marks them "development". This is recorded in ADR-17 (drafted on `PMM-15590-otel-adrs`). Revisit it when the exporter reaches beta.
- **eBPF:** it stays in PMM-15588. It reaches PMM as OTLP traces (plan 05) and as metrics for VictoriaMetrics (PMM-15589), so no extra server receiver is needed here.

---

## Shared contract

These names are fixed across all plans. A task that needs a name not listed here defines it in its own **Interfaces** block.

**Agent type**

| Item | Value |
|---|---|
| Proto enum | `AGENT_TYPE_OTEL_COLLECTOR = 22` in `api/inventory/v1/agents.proto`: 20 and 21 are the RTA MySQL and PostgreSQL agents (check that 22 is still free when you start) |
| Model constant | `models.OtelCollectorType AgentType = "otel-collector"` |
| CLI type string | `types.AgentTypeOtelCollector = "AGENT_TYPE_OTEL_COLLECTOR"`, display name `"otel_collector"` |
| Inventory message | `inventory.v1.OtelCollector { agent_id = 1; pmm_agent_id = 2; disabled = 3; map<string,string> custom_labels = 4; AgentStatus status = 10; string process_exec_path = 11; uint32 listen_port = 12; }`. `listen_port` is the collector's self-metrics port. |
| Version gate | `version.OtelCollectorSupportVersion = version.MustParse("3.14.0-0")` in `version/features.go` (D36). Change it if the target release moves; its tests use 3.13.0, the newest version that must be refused. Plan 04, Task 2 adds `version.CollectLogsSupportVersion`, also `3.14.0-0`. |

**Agent channel** (`api/agent/v1/otel.proto`, new file in package `agent.v1`)

```proto
enum OtelLogSourceKind { OTEL_LOG_SOURCE_KIND_UNSPECIFIED = 0; OTEL_LOG_SOURCE_KIND_FILE = 1; OTEL_LOG_SOURCE_KIND_JOURNALD = 2; }
enum LogSourceState { LOG_SOURCE_STATE_UNSPECIFIED = 0; LOG_SOURCE_STATE_COLLECTING = 1; LOG_SOURCE_STATE_NOT_ALLOWED = 2;
                      LOG_SOURCE_STATE_NOT_READABLE = 3; LOG_SOURCE_STATE_NOT_FOUND = 4; LOG_SOURCE_STATE_JOURNALD_UNAVAILABLE = 5;
                      LOG_SOURCE_STATE_AGENT_TOO_OLD = 6; LOG_SOURCE_STATE_PRESET_REJECTED = 7; }
message OtelLogSource { string id = 1; OtelLogSourceKind kind = 2; string path = 3; repeated string units = 4;
                        string operators_yaml = 5; map<string,string> resource_attributes = 6; bool discovered = 7; }
message OtelCollectorParams { repeated OtelLogSource log_sources = 1; map<string,string> resource_attributes = 2;
                              uint32 sending_queue_mib = 3; }
message LogSourceStatus { string log_source_id = 1; LogSourceState state = 2; string reason = 3; }
```

The params don't say where the collector sends: pmm-agent sends to `https://<server>/otlp/`, or to `127.0.0.1:4318` without credentials when its own `--otel-local-receiver` flag is set, which only PMM Server's pmm-agent has (D77). Only pmm-managed sets `LOG_SOURCE_STATE_AGENT_TOO_OLD`: a source whose preset needs a newer pmm-agent is never sent (plan 02, Task 4). pmm-agent sets `LOG_SOURCE_STATE_PRESET_REJECTED` when its own operator check refuses a source's operators (D39). `LOG_SOURCE_STATE_COLLECTING` is reported only while the collector process is running; until then an accepted source is `LOG_SOURCE_STATE_UNSPECIFIED` with a reason (D40). `OtelLogSource.discovered` is a label only: every source goes through the node's allow-lists, discovered or not (D47). pmm-agent sends the full list with every process status of the collector, when a render changes it, and once per connection, never for an unchanged `SetState`. With no accepted source the collector reports `AGENT_STATUS_DONE` and runs no process. `PRESET_REJECTED` also covers a source that the node's own `otelcol validate` refuses.

These messages are referenced from:
- `SetStateRequest.AgentProcess.otel_collector = 9` (type `OtelCollectorParams`);
- `StateChangedRequest.log_source_statuses = 7` (type `repeated LogSourceStatus`); 6 is `status_message`.

Plan 05 adds `OtelTracesReceiver traces_receiver = 4` to `OtelCollectorParams`: `OtelTracesReceiver { bool enabled = 1; uint32 grpc_port = 2; uint32 http_port = 3; uint32 sampling_percent = 4; uint32 max_spans_per_second = 5; }`. It has no address field: the receiver binds loopback only.

Plan 04 adds `api/agent/v1/log_discovery.proto`, with `ServerMessage.log_discovery = 21` and `AgentMessage.log_discovery = 23` (the next free numbers at `95edead5cd`):

```proto
enum LogDiscoveryOutcome { LOG_DISCOVERY_OUTCOME_UNSPECIFIED = 0; LOG_DISCOVERY_OUTCOME_COLLECTABLE = 1; LOG_DISCOVERY_OUTCOME_NOT_LOCAL = 2;
                           LOG_DISCOVERY_OUTCOME_NOT_COLLECTABLE = 3; LOG_DISCOVERY_OUTCOME_NOT_READABLE = 4; LOG_DISCOVERY_OUTCOME_NOT_FOUND = 5;
                           LOG_DISCOVERY_OUTCOME_NOT_ALLOWED = 6; LOG_DISCOVERY_OUTCOME_ERROR = 7; }
message LogDiscoveryRequest { string service_id = 1; inventory.v1.ServiceType service_type = 2;
                              string dsn = 3 [(extensions.v1.sensitive) = REDACT_TYPE_DSN]; google.protobuf.Duration timeout = 4;
                              TextFiles text_files = 5; bool tls = 6; bool tls_skip_verify = 7; repeated string kinds = 8; }
message LogDiscoveryResponse { repeated LogDiscoveryEntry entries = 1; }
message LogDiscoveryEntry { string kind = 1; LogDiscoveryOutcome outcome = 2; OtelLogSourceKind source_kind = 3; string path = 4;
                            repeated string units = 5; string preset = 6; string time_zone = 7; string reason = 8; }
```

A refused discovery is an empty `LogDiscoveryResponse` with a gRPC status, never a bare status. `NOT_ALLOWED` covers a path outside `allowed-paths` and a unit outside `allowed-journald-units`. A journald entry carries its database's preset. Every file source starts reading at the end of its file; lines already in it are not collected.

**Public API** (`api/otel/v1/otel.proto`, package `otel.v1`, service `OtelService`, auth rule `"/v1/otel": admin`)

| RPC | HTTP | Plan |
|---|---|---|
| `GetStatus` | `GET /v1/otel/status` | 01 |
| `Purge` | `POST /v1/otel:purge` | 01 |
| `ListLogParserPresets` / `GetLogParserPreset` | `GET /v1/otel/log-parser-presets`, `GET …/{preset_id}` | 02 |
| `AddLogParserPreset` / `ChangeLogParserPreset` / `RemoveLogParserPreset` | `POST …`, `PUT …/{preset_id}`, `DELETE …/{preset_id}` | 02 |
| `ListLogSources` / `AddLogSource` / `RemoveLogSources` | `GET /v1/otel/log-sources`, `POST /v1/otel/log-sources`, `POST /v1/otel/log-sources:remove` | 02 |
| `DiscoverLogSources` | `POST /v1/otel/log-sources:discover` | 04 |
| `CollectDefaultLogs` | `POST /v1/otel/log-sources:collectDefault` | 04 |
| `SuggestLogParserPreset` | `POST /v1/otel/log-sources/{log_source_id}:suggestPreset` | 04 |
| `ChangeTracesReceiver` | `POST /v1/otel/traces-receiver` | 05 |

`ListLogSourcesResponse.collection_requests`, and the results of adding or updating a service, carry `otel.v1.LogCollectionRequest { service_id, kind, state, reason, next_attempt_at, updated_at }`, where `state` is a `LogCollectionState`: `PENDING`, `CONFIGURED`, `FAILED`, `NOT_LOCAL` or `NOT_COLLECTABLE` (plan 04, Task 3). Removing a discovered source removes its request. An add, an update or `DiscoverLogSources` for a service on another node than its pmm-agent stores nothing and answers `LOG_COLLECTION_STATE_NOT_LOCAL`.

`AddLogSource` takes exactly one of `pmm_agent_id` and `node_id`, and is an upsert on (collector, kind, path, units): the UI changes a source's preset this way, so there is no change RPC. A source's path, kind and owner are its identity. An absent `custom_labels` keeps the stored labels. pmm-admin removes sources by listing them first and sending their ids.

The messages, in `api/otel/v1/otel.proto` (plan 02, Tasks 3 and 3b; `ListLogSourcesResponse.collection_requests` and `LogCollectionRequest` come with plan 04, Task 3):

```proto
enum LogSourceKind { LOG_SOURCE_KIND_UNSPECIFIED = 0; LOG_SOURCE_KIND_FILE = 1; LOG_SOURCE_KIND_JOURNALD = 2; }
// LogSourceState: the same names and numbers as agent.v1.LogSourceState.
message LogSource { string log_source_id = 1; string pmm_agent_id = 2; string node_id = 3; LogSourceKind kind = 4; string path = 5;
                    repeated string units = 6; string preset_name = 7; string service_id = 8; string app_name = 9;
                    map<string, string> custom_labels = 10; bool discovered = 11; LogSourceState state = 12; string state_reason = 13; string time_zone = 14; }
message ListLogSourcesRequest { string node_id = 1; string service_id = 2; string pmm_agent_id = 3; }
message ListLogSourcesResponse { repeated LogSource log_sources = 1; repeated LogCollectionRequest collection_requests = 2; }
message AddLogSourceRequest { string pmm_agent_id = 1; string node_id = 2; LogSourceKind kind = 3; string path = 4; repeated string units = 5;
                              string preset_name = 6; string service_id = 7; string app_name = 8; optional common.StringMap custom_labels = 9; optional string time_zone = 10; }
message AddLogSourceResponse { LogSource log_source = 1; bool created = 2; }
message RemoveLogSourcesRequest { repeated string log_source_ids = 1; }
message RemoveLogSourcesResponse {}
message LogParserPreset { string preset_id = 1; string name = 2; string description = 3; string operators_yaml = 4; bool built_in = 5;
                          bool selectable = 6; bool cloneable = 7; string min_agent_version = 8; uint32 usage_count = 9; }
```

On the wire enums are names (`LOG_SOURCE_KIND_FILE`, `LOG_SOURCE_STATE_COLLECTING`, `LOG_COLLECTION_STATE_FAILED`). A source's custom labels are inventory data and are not copied onto records (D52). `cloneable` is false for a built-in that uses `filter` or `router` (ADR-28). A collection request whose source exists is shown with that source; only a request without a source stands alone.

**Default preset:** an `AddLogSource` with an empty `preset_name` gets `journald` for a journald source and `raw` for a file; pmm-managed fills it in before `UpsertLogSource`, which still refuses an empty or unknown name. The `journald` preset is hidden, so this is the only way the UI adds a journald source.

**Time zones:** pmm-managed adds `location` to a source's `timestamp` operators only when the source has a `time_zone`: a discovered PostgreSQL log's `log_timezone`, or the IANA zone an Admin set on any source (D62). Without one the operators are sent unchanged, and the time is read in the collector's own zone, which in the pmm-client container is UTC unless the host's `/etc/localtime` is mounted.

**Logs read API** (`api/logs/v1/logs.proto`, package `logs.v1`, service `LogsService`, in pmm-managed, reading as `otel_reader`). The auth rule is `"/v1/logs": admin` in plan 08.

| RPC | HTTP | Plan |
|---|---|---|
| `Search` | `POST /v1/logs:search` | 08 |
| `Context` | `POST /v1/logs:context` | 08 |
| `Histogram` | `POST /v1/logs:histogram` | 08 |
| `Facets` | `POST /v1/logs:facets` | 08 |
| `Patterns` | `POST /v1/logs:patterns` | 08 (Task 7, after 3.14.0) |

Fixed across plans (plan 08, Task 1 holds the full messages):
- **Cursors** are opaque and built only by the server. `SearchResponse` returns `older_cursor`, which pages back; there is no forward cursor. The live tail re-reads from 60 seconds before the previous response's `server_time`, the server's clock that `SearchResponse` returns, with a `Search` that has no `end` (D53).
- **Time:** only `Search` may omit `end`, which then has no upper bound. One 25 s deadline bounds each RPC; past it the RPC returns `DeadlineExceeded`.
- **Severity** is the `Severity` enum name (`SEVERITY_ERROR`) in filters, histogram keys and facet values; unknown is `SEVERITY_UNSPECIFIED`.
- **Order:** `(Timestamp, RecordNumber, EventId)` (D43).
- **Bodies:** list responses carry the first 2,048 characters of a body (`body_truncated`) and no attribute maps; `Context`'s record and a search with `full_records` return whole records.
- **`Filters`:** `start = 1; end = 2; node_ids = 3; service_ids = 4; apps = 5; log_source_ids = 6; severities = 7; text = 8`. Plan 08, Task 7 adds `uint64 pattern_hash = 9` and `repeated uint64 exclude_pattern_hashes = 10`. Plan 05 adds `string trace_id` at the next free number after those.
- **Sources:** a source is identified by `pmm.log_source_id` (ADR-27). `Context` takes the record's `event_id`, `timestamp`, `node_id`, `service_id` and `app` (D65).
- **`Facets`:** `nodes`, `services` and `sources` list every log source's owner from inventory, plus any id that has rows in the range; `apps` is the top 50 from the data.

**Traces read API** (`api/traces/v1/traces.proto`, package `traces.v1`, service `TracesService`, in pmm-managed, reading as `otel_reader`; D45). The auth rule is `"/v1/traces": admin` in plan 05.

| RPC | HTTP | Plan |
|---|---|---|
| `Search` | `POST /v1/traces:search` | 05 |
| `GetTrace` | `GET /v1/traces/{trace_id}` | 05 |
| `Histogram` | `POST /v1/traces:histogram` | 05 |
| `Facets` | `POST /v1/traces:facets` | 05 |
| `ServiceMap` | `POST /v1/traces:serviceMap` | 05 |

**Access to both read APIs.** Until `otel.access_roles_enabled` is on, both stay Admin-only as plans 08 and 05 ship them, whether access control is on or off (D44). With it on, plan 06 treats `/v1/logs` and `/v1/traces` as LBAC paths: filters apply to every user, and non-Admins get only verified records. The auth server always sends `X-Proxy-Filter` on both (`[]` for full access), the services deny a request without it, and the generic `/v1/` nginx location sets `X-Proxy-Filter` and `X-Proxy-Admin` from the auth response.

**Settings**
- **Proto:** `server.v1.OtelSettings { bool collector_enabled = 1; uint32 logs_retention_days = 2; uint32 traces_retention_days = 3; uint32 max_disk_gb = 4; bool disk_pause_enabled = 5; }` as `Settings.otel`, at the next free number at merge time (27 on `main` at `95edead5cd`).
- **Partial updates:** `server.v1.ChangeOtelSettings` holds the same fields, each `optional`, as `ChangeSettingsRequest.otel`, at the next free number at merge time (21 on `main` at `95edead5cd`).
- **Model:** `models.OtelSettings` (JSON key `otel`), with `(*Settings).IsOtelCollectorEnabled() bool`.
- **Plan 06** adds `bool access_roles_enabled` to `OtelSettings`, `ChangeOtelSettings` (optional) and `ReadOnlySettings`, at the next free numbers, with `OtelAccessRolesEnabledDefault = false`. It can be turned on only while access control is enabled. It has no effect while access control is disabled.

| Default | Value |
|---|---|
| `OtelCollectorEnabledDefault` | `false`: what an unset flag means before the seed runs (D80) |
| `seedOtelDefault` | at every start, stores `collector_enabled` while unset: `true`, or `false` with unusable OTEL passwords (D80, D86) |
| `OtelLogsRetentionDaysDefault` | `7` |
| `OtelTracesRetentionDaysDefault` | `7` |
| `OtelMaxDiskGBDefault` | `100` (D83) |
| `OtelDiskPausePercent`, `OtelDiskResumePercent` | `80` and `75` (D84; the resume value is proposed) |
| `OtelMakeRoomSharePercent` | `50`: share of used bytes that logs must hold before old logs are deleted to resume (D101; the value is proposed) |
| `otel_state` | one-row table: copy of the OTEL settings, `pause_reason`, `disk_used_percent`, `evaluated_at` (plan 01, Tasks 4 and 10) |
| `SearchAttributes` | materialized column of searchable attribute values, with index `idx_attributes` (D85; plan 01, Task 3) |
| `pmm.identity_verified`, `pmm.sent_node_id` | resource attributes set by the server collector (D91) |

- **Env:** `PMM_ENABLE_OTEL`, and `PMM_OTEL_LOGS_RETENTION_DAYS` and `PMM_OTEL_MAX_DISK_GB`; each one set locks its setting in the UI and API, as `PMM_ENABLE_OTEL` does, and accepts a request that repeats its value; in HA the two are refused at runtime whenever a request differs from the stored value, as data retention is (D67). Helm: `otel.enabled`, with no default, and `otel.logsRetentionDays` and `otel.maxDiskGB`; the chart renders a variable only when its value is set.

**ClickHouse**
- Database `otel`. The name comes from `PMM_CLICKHOUSE_OTEL_DATABASE` (flag `--clickhouse-otel-name` in qan-api2 and pmm-managed, D46) and must match `^[A-Za-z_][A-Za-z0-9_]*$`. The built-in users' grants name `otel`; another name is for an external ClickHouse, and `pmm-managed-init` checks the name at container start: it refuses any other name with the built-in ClickHouse (D46), and the QAN database's name (`PMM_CLICKHOUSE_DATABASE`, default `pmm`) everywhere, as the pmm-ha chart's render does (D76). Tables `otel.logs` (plan 01), and `otel.traces`, `otel.traces_trace_id_ts`, `otel.traces_service_name` (plan 05). The trace tables are partitioned by day with no TTL; `otel.traces` has `PmmNodeId` only, with sort key `(PmmNodeId, ServiceName, SpanName, toDateTime(Timestamp))`.
- Materialized columns `PmmNodeId` and `PmmServiceId`, `PatternHash` (D27), `RecordNumber UInt64 MATERIALIZED toUInt64OrZero(LogAttributes['log.file.record_number'])` for reading order (D43), `EventId UInt64 DEFAULT rand64()` as the unique last paging key, and `PmmLogSourceId` for the source filter; all but the first two are outside the sort key. Sort key `(PmmNodeId, PmmServiceId, ServiceName, TimestampTime)`, `index_granularity = 2048`. Daily partitions `toDate(TimestampTime)`. A bloom filter on `TraceId` and an n-gram index on `lowerUTF8(Body)`; no time index (ADR-04, D56).
- Users `otel_writer` (INSERT on `otel.logs`) and `otel_reader` (SELECT on `otel.logs`), granted per table so the writer can't touch `otel_schema_migrations` (D64), in one `users.d` drop-in: `build/ansible/roles/clickhouse/files/users.d/otel.xml`. The `otel_writer` profile sets `max_partitions_per_insert_block = 400`.
- Passwords come from the secrets catalog (F27): `secrets.ClickHouseOtelWriterPassword` (file `clickhouse-otel-writer-password`, `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD_FILE`, value variable `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD`) and `secrets.ClickHouseOtelReaderPassword` (`clickhouse-otel-reader-password`, `PMM_CLICKHOUSE_OTEL_READER_PASSWORD_FILE`, `PMM_CLICKHOUSE_OTEL_READER_PASSWORD`). Read them with `readCredential` or `secrets.Value`, never `envvars.GetEnv`. The user names are flags: `PMM_CLICKHOUSE_OTEL_WRITER_USER` and `PMM_CLICKHOUSE_OTEL_READER_USER`. Defaults are user = password = the user name, with localhost-only networks, as for the existing `grafana` user. The built-in ClickHouse takes only the defaults: `pmm-managed-init secrets` refuses another OTEL password at start. With `PMM_DISABLE_BUILTIN_CLICKHOUSE`, OTEL can't be turned on until both passwords are set, as a value or a `_FILE` (D76). The pmm-ha chart generates them and passes them the way it passes the data source password: as files in its `pmm-secrets` volume with `secret.usePasswordFiles`, as value variables otherwise, and never both (plan 01, Task 11).
- qan-api2 owns the schema: `migrations.RunOtel(dsn string, templateData map[string]any, isCluster bool, clusterName string) error`, with SQL in `qan-api2/migrations/otel/sql/` and migrations table `otel_schema_migrations`. `RunOtel` expects the database to exist: `setupOtelDB` connects first and calls `createDB` only when the database is missing (the PMM-15785 path when `PMM_CLICKHOUSE_NODES` is set) and runs in a retry loop after `NewDB`, so a failure never exits qan-api2.

**Server collector**
- supervisord program `otel-collector`, log `/srv/logs/otel-collector.log`. Its ini is always present, and `autostart` carries the state; `otel.Service` is its only writer (`supervisord.UpdateOtelCollector`).
- Config `/etc/otel-collector/config.yaml`, mode 0600, owned by the UID PMM Server runs as; the directory is `pmm:root` 0775, so an arbitrary UID with gid 0 can write it.
- Pipeline `otlp → memory_limiter → transform/timestamp → filter/retention → transform/stringify → transform/redact → redaction/keys → clickhouse`. `transform/stringify` turns nested maps and arrays into the JSON text the exporter stores for them anyway, and `redaction/keys` then masks the value of every attribute and resource attribute whose key is one of the secret names in `(?i:(^|[._-])(pass|passwd|password|passphrase|pwd|secrets?|tokens?|api[._-]?key|authorization|cookies?|credentials?)($|[._-]))|(^|[a-z0-9])(Pass|Passwd|Password|Passphrase|Pwd|Secrets?|Tokens?|Api[._-]?Key|Authorization|Cookies?|Credentials?)($|[A-Z0-9._-])|^(pass|passwd|password|passphrase|pwd|secrets?|tokens?|api[._-]?key|authorization|cookies?|credentials?)[A-Z0-9]` (D57). `retry_on_failure.max_elapsed_time: 0`: the exporter retries every error, a rejected batch included, without a time limit, and the disk queue's size is the only bound (D41, D70); batching in the exporter after the disk queue (D41). The collector runs whenever OTEL is enabled (D70). A full queue answers 429 or 503, and node collectors retry.
- `pmm.original_timestamp`: set by the server collector on a record dated more than a day ahead, whose time it replaced (D55), as Unix nanoseconds in a string. A record with no timestamp gets its observed time and no attribute (D55).
- `supervisord.ProgramStatus(ctx, program) string` returns supervisord's state word. `GetStatus.collector_running` is true only for `RUNNING`, and `last_error` is the first of: a missing schema, the writer's failed insert probe, inserts ClickHouse refused in the last 10 minutes, the reconcile error (D70).
- OTLP/HTTP receiver on `127.0.0.1:4318`, `max_request_body_size` 4 MiB (D58); self-metrics on `127.0.0.1:4319`. No gRPC.
- Export queue on disk: `file_storage` in `/srv/otelcol/server-queue` (D31).
- Binary `/usr/local/percona/pmm/tools/otelcol`, from the pmm-client tarball (the Nomad precedent).
- nginx `location /otlp/ → http://127.0.0.1:4318/`, with `client_max_body_size 4m`.

**Identity attributes** (analysis §3): `pmm.node_id`, `pmm.agent_id`, `pmm.service_id`, `pmm.service_name`, `service.name`, `log.file.path`, and `pmm.log_source_id` on every record from a log source (D43, ADR-27). Plan 06 adds `pmm.identity_verified`, which only the server sets, by comparing the sender's `pmm.node_id` with the `X-PMM-Node-Id` header (it never overwrites `pmm.node_id`), and the column `nodes.service_account_id`, written only when PMM creates a new account. The server collector adds `pmm.identity_verified`, and `pmm.sent_node_id` on a mismatch (D91).

**Packages**

| Package | Holds |
|---|---|
| `managed/services/otel` | server config, `Service` (reconcile loop), `Cleaner` (leader job), the `OtelService` gRPC server |
| `managed/services/otel/presets` | built-in YAML, loader, validator |
| `managed/services/agents/otelcollector.go` | builds `OtelCollectorParams` |
| `agent/agents/otelcollector` | YAML rendering, allow-list (`CheckAllowed`, `UnitAllowed`), readability check, operator re-check, validation of a new config on the node |
| `agent/agents/supervisor/otel_collector.go` | the collector's render worker and `RerenderOtelCollector()` (D40) |
| `utils/logoperators` | operator allow-list, field rules and `$` escaping, shared by pmm-managed and pmm-agent (D39) |
| `managed/services/traces` | the `TracesService` gRPC server (plan 05) |
| `managed/services/lbac` | the selector evaluator shared with Real-Time Analytics (plan 06) |
| `utils/logpatterns` | log-pattern masking rules and their ClickHouse expressions (D27), used by qan-api2's migration test and pmm-managed |

**pmm-agent config** (`agent/config/config.go`)
- `Paths.OtelCollector`: yaml `otelcol`, default `tools/otelcol`.
- `Paths.OtelCollectorDataDir`: yaml `otelcol_data_dir`, default derived like `nomad_data_dir`. It holds `storage` only, the checkpoints and the queue. The collector's `config.yaml`, which holds the Basic credential, is in its temp directory, `<paths.tempdir>/otel_collector/<agent id>`, which pmm-agent wipes at every start (D77).
- `OtelLocalReceiver bool`: yaml `otel-local-receiver`, flag `--otel-local-receiver`. Only PMM Server's own pmm-agent sets it, on its supervisord command line; the collector then sends to `127.0.0.1:4318` without credentials (D77).
- `LogSources.AllowedPaths []string`: yaml `log-sources.allowed-paths`. Default (D38): `/var/log/mysql`, `/var/log/mysqld.log`, `/var/log/mariadb`, `/var/log/postgresql`, `/var/log/mongodb`, `/var/log/mongo`, `/var/log/valkey`, `/var/log/redis`, `/var/lib/pgsql/*/data/log` (D38). In an entry `*` matches one path segment; there is no other wildcard. PMM Server's own pmm-agent sets `/srv/logs`. An entry admits the path itself, anything below it, and its rotated siblings.
- `LogSources.AllowedJournaldUnits []string`: yaml `log-sources.allowed-journald-units`. Default (D38): `mysql.service`, `mysqld.service`, `mariadb.service`, `postgresql.service`, `postgresql@*.service`, `postgresql-*.service`, `mongod.service`, `valkey.service`, `valkey-server.service`, `redis.service`, `redis-server.service`. In a unit entry `*` stands for any run of characters. A discovered path or unit gets no bypass.
- Each list's flag and environment variable take one comma-separated value that replaces the file's list.
- Env vars `PMM_AGENT_PATHS_OTELCOL`, `PMM_AGENT_PATHS_OTELCOL_DATA_DIR`, `PMM_AGENT_LOG_SOURCES_ALLOWED_PATHS`, `PMM_AGENT_LOG_SOURCES_ALLOWED_JOURNALD_UNITS`, `PMM_AGENT_OTEL_LOCAL_RECEIVER`.

---

## Global constraints

Every task follows `AGENTS.md`; the rules agents most often miss are repeated here:
- **Git:** branch `PMM-<child ticket>-short-description`; commits titled `PMM-XXXX Short summary` and signed off (`git commit -s`). A new commit for each review round.
- **Go:**
  - reform only, and `go-sqlmock` for managed unit tests (`testdb.Open` only where migrations, fixtures or PostgreSQL's own behaviour, such as row locks, are what is tested);
  - `status.Error` with gRPC codes; `logrus` `*Entry` with fields;
  - no inline comments; no inline `err` checks; `any`; `t.Context()`;
  - the license header on every new Go file.
- **Generated code:** run `make gen` after any `.proto`, reform model or mocked interface change; never hand-edit generated files. Run `make prepare-pr` before a Go task is called done.
- **Compatibility:**
  - proto changes are additive only (`buf breaking`);
  - managed migrations are forward-only, numbered after `main`'s latest at merge time (131 at `95edead5cd`), and use no column `DEFAULT`s;
  - qan-api2 `otel` migrations are a separate chain starting at `01`;
  - older pmm-agents (3.13.0 and earlier) get a clear `FailedPrecondition` and never receive the new type.
- **Security** (from the epic and PMM-15591):
  - no OTLP port on a non-loopback address (ADR-28);
  - no gRPC on the server;
  - `/otlp/` needs Admin;
  - the collector runs under pmm-agent's user (ADR-26);
  - files that hold credentials are 0600;
  - no user string passes through `text/template`;
  - `$` in user strings is escaped as `$$`;
  - pmm-agent re-checks every operator chain it receives and drops a source that fails (D39); it rejects preset YAML with anchors, aliases, merge keys or tags, and caps every `recombine` at 1 MiB and 1,000 lines;
  - pmm-agent's own `filter` operator, first in every file source, drops every line from a file outside the source's directories or the allow-list (D71);
  - the collector's agent id and every `log_sources.id` are canonical UUIDs, and pmm-agent ignores any other;
  - logs and traces are readable by Admins only until plan 06's setting is turned on.
- **Limits:**
  - nginx body limit 10 MB, and 4 MiB on `/otlp/`, where the server's receiver also refuses a body over 4 MiB after decompression (D58);
  - the server exporter batches up to 10,000 records or 5 s, after the disk queue, and it retries a batch without a time limit, so no batch is dropped for age (D41, D70); the queue is 1 GiB on PMM Server's `/srv`, independent of `max_disk_gb` (D66);
  - client sending queue on disk, 1024 MiB by default;
  - retention 7 d; `max_disk_gb` 100 (D83); ingest pauses at 80% of the volume (D84).
- **Supply chain:** the collector is built with OCB from pinned versions, each module at the version v0.167.0 pairs it with (plan 01, Task 1; D73), with only these components:
  - receivers `file_log`, `journald`, `otlp`;
  - processors `resource`, `memory_limiter`, `transform`, `filter` (D55), `redaction` (D57), `probabilistic_sampler`, `tail_sampling`; `batch`, which ADR-09 also lists, is built in only if plan 01, Task 1's spike shows the exporter can't batch after the queue (D41);
  - exporters `otlp_http`, `clickhouse`;
  - extension `file_storage`;
  - config providers: `file` only, which is also the default scheme (`conf_resolver`), so escaping every rendered string as `$$` is the only guard against a `${/path}` file read (D39, D73).
  No AGPL dependencies. The module OCB generates is committed in `build/otelcol`, checked against the manifest, watched by Dependabot, and scanned with `govulncheck` (source and binary) and Trivy on every PR that changes the collector's paths (plan 01, Task 1) and weekly; the job fails on a finding in called code or a fixable High or Critical one. The pinned release is bumped every PMM release; in between, the manifest's `replaces:` pins a fixed transitive module (D74).
- **Contract tests** need the real collector or a real ClickHouse. They are named `TestContract…` and skip when their variable is unset. `.github/workflows/otelcol.yml` builds the collector with `build/otelcol/build.sh`, sets `PMM_OTEL_CONTRACT_BINARY` and `PMM_OTEL_CONTRACT_CLICKHOUSE` (an admin DSN, `clickhouse://default:clickhouse@127.0.0.1:19000/default`), runs `-run '^TestContract'`, and fails on any skipped test. That job has no shared `otel` database and no built-in `otel_*` user: every test gets its own through `oteltest.NewContractDB(t)` (package `managed/services/otel/oteltest`, plan 01), which migrates a database with a random name, creates a writer and a reader with the shipped profiles and grants, and exposes `AdminDSN`, `WriterDSN`, `ReaderDSN` and `Database`. Plans 02, 05, 06 and 08 add their packages to the workflow. The collector's version is pinned in `build/otelcol/manifest.yaml` and `build/otelcol/build.sh` only; `build/otelcol/go.mod` is generated from the manifest.
- **Database name:** no SQL and no query builder writes `otel.` literally; the name comes from `--clickhouse-otel-name` (D46).
- **UI:** the app's package is named `ui`. Run `cd ui && make test`, `make lint`, `make format-check` and `make check-types` before a UI task is called done.
- **Product:** OTEL is labelled **Technical Preview** in the UI. It is on by default for new installs and after upgrade (D80).

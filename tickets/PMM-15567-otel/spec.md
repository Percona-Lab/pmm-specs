# OpenTelemetry in PMM: analysis and design (PMM-15567)

- **Date:** 2026-10-10
- **Updated:** 2026-11-05, 2026-11-09, 2026-11-10 and 2026-11-17 (D25–D35, ADR-23 to ADR-26); 2026-12-13 (D36–D46, ADR-27); 2026-12-14 (D47–D54, ADR-28); 2026-12-15 and 2026-12-16 (amendments to D29, D48 and D53); 2026-12-18 (D55–D68); 2026-12-20 (D69–D78)
- **Epic:** [PMM-15567](https://perconadev.atlassian.net/browse/PMM-15567), with 21 child tickets when it was read, plus the tickets filed from this analysis (both listed in [§2](#2-sources)).
- **Prototype:** [percona/pmm#5118](https://github.com/percona/pmm/pull/5118), branch `tibi-holmes`. It is a reference only.
- **Code base:** percona/pmm `main` at `3c6cba77c` (percona/grafana `4a94c794`, percona-helm-charts `9dffe16`), rebased on 2026-11-05 from `285cefaf8`. The design was re-checked on 2026-12-13 against `95edead5cd` (percona/grafana `86eceaa3`, percona-helm-charts `a281dd9`), and the findings that changed are updated in [§5](#5-findings-on-main-that-change-the-tickets). Line numbers below refer to percona/pmm `c15d6f6c88`, percona/grafana `86eceaa3` and percona-helm-charts `ab0566a`; re-check them before you edit, because `main` moves.
- **Plans that implement this document:** [`plans/00-roadmap.md`](plans/00-roadmap.md) and plans 01 to 08 next to it.

Marks used below:
- **[V]** means verified by reading the code or the ticket.
- **[I]** means inferred, or taken from upstream documentation, and not run.

---

## 1. Summary

**What gets built.**
- An OpenTelemetry Collector, built with OCB from pinned source, runs in two places:
  - in PMM Server as a receiver: OTLP/HTTP on loopback → redaction → disk queue → ClickHouse database `otel`;
  - on every PMM Client node, as a new pmm-agent–managed agent type: file and journald log sources → OTLP/HTTP → `https://<server>/otlp/`.
- pmm-managed owns the node collector's config, log sources and parser presets.
- qan-api2 migrations own the ClickHouse schema.
- pmm-managed's `LogsService` reads the data as the read-only `otel_reader` user, for the native Logs explorer in the PMM UI. There is no Grafana OTEL datasource (ADR-23).
- The epic already records most of the design decisions (24 Sep 2026, ADR list in PMM-15590). This document builds on them and does not reopen them, except where the code on `main` makes a decision unworkable as written ([§5](#5-findings-on-main-that-change-the-tickets)).

**Where the requested goal and the epic differ.** The goal in the planning request and the epic don't match on five points:

| Goal | What the epic says [V] | Recommendation |
|---|---|---|
| The server receiver takes logs, traces, profiles and eBPF data | Logs in Phase 1a. Traces in Phase 2 (PMM-15579). eBPF moved to its own epic, PMM-15588. Profiles are not mentioned anywhere. OTLP metrics ingestion and export are out of scope (PMM-15391). | Keep the epic's phasing. Build the server config generator per signal, so traces become a table plus a pipeline entry in Phase 2. Don't build profiles now: the OTel profiles signal has been public Alpha since March 2026 [I], and the contrib ClickHouse exporter marks profiles as "development" stability [V, exporter README]. eBPF data reaches PMM as OTLP traces (ClickHouse, Phase 2) and as metrics (VictoriaMetrics, PMM-15588), so it needs no separate receiver here. A later release can take OTLP metrics from applications on any host through `/otlp/` into VictoriaMetrics with no new component; 3.13.0 only keeps that route open (D78). |
| The client collector collects database logs, traces, profiles and eBPF | Logs in Phase 1. A traces receiver on the node in Phase 2. eBPF in PMM-15588. | Same as above. |
| `pmm-admin add mysql/postgresql/mongodb/valkey` collects the database log by default, from the default location or from the database | It is opt-in through `--collect-logs`, and paths come from the database (PMM-15584/85/86). PMM-15584 says "(default `error`)" but its tests pass the flag explicitly, so the ticket is ambiguous. | Collect the **error log by default** when the service is on the same host as pmm-agent. `--collect-logs=none` opts out. Slow and general logs stay opt-in, because they contain SQL text and personal data, and QAN already reads the slow log. Read paths **from the database only**; don't guess distro defaults ([§6.3](#63-default-log-collection-on-pmm-admin-add)). Valkey is included (D18), although PMM-15587 left it out. **Decided: D2, D18.** |
| Parsers can be added in the PMM UI for any log file, and pmm-client uses them | Custom presets are managed through the API and Settings → OTEL (PMM-15574). The tickets don't say whether the UI can add or bind log sources. | Add a log-source editor to Settings → OTEL that uses the same API as `pmm-admin add logs`. The node's allow-list still checks every hand-typed path. A "test this preset on sample lines" preview is a follow-up, not part of this work ([§6.4](#64-parsers-in-the-ui)). A log in an unknown format gets the `auto` preset (a timestamp and a severity when they can be found, otherwise the raw line), and PMM suggests a matching preset from stored lines. An admin confirms the suggestion; nothing is applied silently ([§6.9](#69-logs-in-unknown-formats)). **Decided: D7, D21.** |
| PMM Server's internal logs from `/srv/logs` | PMM-15575 lists 10 files. | Collect **all 14** files PMM Server writes there, each only when its component runs (built-in PostgreSQL and ClickHouse, internal VictoriaMetrics, Nomad). A test fails CI when a new program logs to `/srv/logs` without a source (F23). **Decided: D19.** |
| Our own UI for reading logs, built with `@percona/peak-ui`, not only Grafana | Grafana datasource and Logs dashboard only (PMM-15576). | Build a native Logs explorer in the PMM UI, on a new `LogsService` API in pmm-managed: search, histogram, facets, surrounding lines, live tail, deep links. It is Admin-only now, and plan 06 adds LBAC to the same API ([plan 08](plans/08-log-explorer.md)). It is the only log UI: no Grafana datasource or Logs dashboard. It also groups lines into patterns (D27). **Decided: D20, D26 (ADR-23), D27.** |
| How LBAC works with this | Admins only, until LBAC covers logs. | Phase 1: Admin-only, enforced by the `"/v1/logs": admin` rule on the explorer's API (ADR-23); PMM-15576's approach can't work ([§5](#5-findings-on-main-that-change-the-tickets)). Later: a PMM logs query API that turns the user's LBAC selectors into an allow-list of service and node IDs and fails closed ([§7](#7-lbac)). |

**Decisions:** [§8](#8-decisions). D1–D17 were decided in the interview on 2026-10-10, D18–D24 in the review on 2026-10-11, D25–D28 on 2026-11-05, D29 on 2026-11-09, D30–D34 on 2026-11-10 and D35 on 2026-11-17. D36–D46 come from the review of 2026-12-13, which re-targets the work at 3.13.0, D47–D54 from the review of 2026-12-14, D55–D68 from the review of 2026-12-18, and D69 to D78 are the product owner's decisions of 2026-12-20. D2, D11 and D12 change the epic or its tickets, so they go to the epic owner and the architects as Proposed ADRs (ADR-19, ADR-20 and ADR-24) before coding.

---

## 2. Sources

- **Epic and children** [V], all read in full:
  - Phase 0: PMM-15590 (ADRs), PMM-15591 (threat model), PMM-15592 (capacity).
  - Phase 1a: PMM-15571 (server collector), PMM-15572 (agent type), PMM-15574 (presets), PMM-15575 (server's own logs), PMM-15576 (Grafana), PMM-15577 (packaging), PMM-15593 (self-metrics), PMM-15594 (HA), PMM-15578 (QA).
  - Phase 1b: PMM-15573 (`add logs`), PMM-15584/85/86 (discovery), PMM-15587 (database presets).
  - Phase 2: PMM-15579 (traces), PMM-15580 (traces dashboard), PMM-15582 (correlation).
  - Separate epic: PMM-15588 (eBPF).
  - Also returned as a child: PMM-4180 (PostgreSQL slowlog agent, On Hold). It is unrelated.
  - Filed from this analysis on 2026-10-11: [PMM-15722](https://perconadev.atlassian.net/browse/PMM-15722) (Logs explorer, D20), [PMM-15723](https://perconadev.atlassian.net/browse/PMM-15723) (`auto` preset and suggestions, D21) and [PMM-15724](https://perconadev.atlassian.net/browse/PMM-15724) (Valkey, D18) under the epic; [PMM-15725](https://perconadev.atlassian.net/browse/PMM-15725) (AI-drafted parsers, D23) is linked to it as a follow-up.
- **Prototype:** PR #5118. On 2026-11-03 it was a draft based on `pmm-3.10.0`: 614 files, +112k lines, 413 commits. Earlier it had 491 files and +76k lines. It mixes OTel with ADRE/Holmes AI work. Nobody has reviewed it: every review thread comes from the lint bot, and the codecov patch coverage is 2.88 %. [V]
- **Older prior art, also unmerged:** branch `PMM-14689-logs-and-traces-phase1` (last merge 2026-08-27) [V].
  - It ships `otelcol-contrib` 0.120.0 through an Ansible role.
  - pmm-managed owns the schema there, in its own migration chain (`logs_schema_migrations`), with tables `pmm.logs` and `pmm.traces` and retention through `MODIFY TTL`.
  - Client logs travel over a gRPC `LogShipService`.
  - The datasource uses the privileged ClickHouse user.
  - It is useful for its filelog configs and tests. Its architecture is superseded by the epic's decisions.
- **`main`:** pmm-managed, pmm-agent, pmm-admin, qan-api2, build/, ui/, plus percona/grafana and percona-helm-charts (pmm-ha chart 1.10.0 at `ab0566a`, ClickHouse 26.3).

---

## 3. Target architecture

```
PMM Client node                                          PMM Server
───────────────                                          ──────────
pmm-agent (root in packages, uid 1002 in Docker)         nginx :443
 └─ otel-collector  (agent type OTEL_COLLECTOR,           └─ /otlp/  auth_request → rule "/otlp": admin
    runs as pmm-agent's user, §6.1)                            │ proxy_pass http://127.0.0.1:4318/
     receivers: file_log/<source-id> per file source            ▼
                journald/<source-id> per journald src    otel-collector (supervisord program, user pmm)
                otlp (only after `add traces`, Phase 2)    receivers: otlp http 127.0.0.1:4318 (no gRPC)
     processors: memory_limiter → resource(identity)       processors: memory_limiter → transform(redaction,
                                                                       timestamp window, D42)
     exporter: otlp_http → https://<server>/otlp/            exporter: clickhouse (user otel_writer, db otel)
       sending_queue on file_storage (disk),                  sending_queue on file_storage (disk, D31),
       batched after the queue (D41)                          batched after the queue (D41)
     extension: file_storage (paths.otelcol_data_dir)           │
                                                                ▼
                                                         ClickHouse  otel.logs (Phase 1)
PMM Server node (its own pmm-agent):                                 otel.traces (+2 helpers, Phase 2)
 └─ otel-collector with the server log sources           ▲
    → http://127.0.0.1:4318 directly (no nginx hop)      │ pmm-managed (leader only): retention and size cap:
                                                         │ ALTER TABLE otel.* DROP PARTITION
                                                         │
                               pmm-managed LogsService (user otel_reader)
                               ── PMM UI Logs explorer (Admins only, ADR-23)
```

**Identity contract** (ADR-02, PMM-15582) [V, ticket]. pmm-managed writes these into the `resource` processor of the node collector's config. Log-source config is never copied onto records.

| Attribute | Set on | Value |
|---|---|---|
| `pmm.node_id` | every record | the node of the pmm-agent that runs the collector |
| `pmm.agent_id` | every record | the OTEL collector agent's id |
| `pmm.service_id`, `pmm.service_name` | records from a service-bound source | the PMM service |
| `service.name` | app sources and server components; senders set it themselves for OTLP | the application or component name, never the PMM service |
| `log.file.path` | file sources | set by `file_log` `include_file_path: true` |
| `pmm.log_source_id` | records from a log source | the source's id, the same for every rotated file of one source (D43, ADR-27) |

**Table layout** (ADR-04, see D4). The database is `otel` unless `PMM_CLICKHOUSE_OTEL_DATABASE` names another (D46). PMM's own column set, written out in its migration: the columns the pinned exporter inserts, plus PMM's (D56). Materialized identity columns, sorted by:
- `PmmNodeId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.node_id']`
- `PmmServiceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.service_id']`
- `ORDER BY (PmmNodeId, PmmServiceId, ServiceName, TimestampTime)`
- `PatternHash UInt64 MATERIALIZED cityHash64(<masked Body>)`, for the explorer's Patterns view, outside the sort key (D27).
- `RecordNumber UInt64 MATERIALIZED toUInt64OrZero(LogAttributes['log.file.record_number']) CODEC(Delta(8), ZSTD(1))`, outside the sort key: the number `file_log` gives each line it reads from a file, counting from 1 where collection of that file began and again after a rotation, so lines of one file that share a timestamp are read in the order they were written (D43, D56).
- `EventId UInt64 DEFAULT rand64()`, outside the sort key. The explorer orders and pages on `(Timestamp, RecordNumber, EventId)`: `EventId` is the unique last key, so paging is stable (D56).
- `PmmLogSourceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.log_source_id']`, for the source filter and facet (D56).
- `TimestampTime DateTime DEFAULT toDateTime(Timestamp)`, PMM's own column since upstream dropped it (D56).
- `PARTITION BY toDate(TimestampTime)`, `index_granularity = 2048`; a bloom filter on `TraceId` and an `ngrambf_v1` index on `lowerUTF8(Body)` for text search (D56).

---

## 4. The prototype: what to keep and what not to copy

**Keep** [V]:
- **Server shape:** a supervisord program behind nginx `/otlp/`, writing to the dedicated ClickHouse database `otel`, with `create_schema: false`.
- **Schema:** DDL modelled on the upstream exporter's (codecs, `ttl_only_drop_parts`), with PMM's own columns and indexes (D56), and the cluster pattern of qan-api2 on `main`, which plan 01 follows.
- **Delivery:** the collector as a pmm-agent `AgentProcess`, pushed in `SetStateRequest` like vmagent (`managed/services/agents/vmagent.go:54-56`). Unlike the prototype, which sent rendered YAML in `TextFiles`, pmm-managed sends typed `OtelCollectorParams`, and pmm-agent renders the YAML and fills in the server URL and credentials itself (D11, ADR-20, §6.6).
- **Presets:** an API with an "in use" guard, and the built-in operator chains as a starting set (mysql_error, nginx, grafana, pmm logfmt, postgres, clickhouse, supervisord). Re-test every one.
- **UI:** a Settings → OTEL tab using TanStack Query hooks.

**Don't copy** [V]:
1. **Receivers on `0.0.0.0:4317/4318`** on the server and on every client. Every monitored host becomes an unauthenticated relay that forwards with the agent's credentials.
2. **`"/otlp": viewer`** in the auth rules. The preset RPCs have no rule and only work through the `grafanaAdmin` fallback.
3. **Fixed `{{ }}` template delimiters** with preset YAML and paths pasted into the agent template. A preset containing `{{ .server_auth_b64 }}` would copy the agent's credentials into every log record.
4. **Config built by string concatenation** from user YAML, with no operator allow-list. On top of that, a heuristic "normalizer" rewrites the YAML users paste, and is duplicated in TypeScript.
5. **Log sources stored as JSON** in the agent's `custom_labels`. They become resource attributes on every record, and the UI's camelCase converter mangles the keys.
6. **The ClickHouse superuser shared** by the collector, Grafana and ADRE. Its password sits in a 0644 file.
7. **Retention set only at CREATE.** Changing it later does nothing, and DDL runs on every `UpdateConfiguration` with `context.Background()`.
8. **`start_at: end` with no `file_storage`**, so lines are lost across restarts. `memory_limiter` is not first in the pipeline, and multi-line entries are not handled.
9. **No version gate.** An older pmm-agent logs "unhandled agent type" and does nothing (`agent/agents/supervisor/supervisor.go:1010-1011,1154-1155` on `main`).
10. **The prebuilt `otelcol-contrib` 0.148.0** downloaded without a checksum, and two ~95 MB `pmm-managed` binaries committed.
11. **A textbox dashboard variable interpolated into SQL** (`'${trace_id}'`). There is also an unsigned service-map panel plugin.
12. **Migrations numbered 127–150** (127–142 in earlier builds). `main`'s latest is 131 (`managed/models/database.go:1382`), so they already collide.

---

## 5. Findings on `main` that change the tickets

| # | Finding [V] | Where | Consequence |
|---|---|---|---|
| F1 | Packaged pmm-agent runs as **root**: the unit has no `User=`. Child processes inherit its uid, because `exec.Cmd` gets no `SysProcAttr.Credential`. | `build/packages/config/pmm-agent.service`; `agent/agents/process/process.go:165-193` | "Run as `pmm-agent`" (PMM-15572) would need a new privilege drop in pmm-agent. D35 runs the collector under pmm-agent's own user instead ([§6.1](#61-the-collectors-user)). |
| F2 | The pmm-agent temp dir is **wiped** on every start and on every re-render. | `agent/commands/run.go:109,164`; `agent/utils/templates/template.go:65-74` | Checkpoints and the disk queue need a persistent `paths.otelcol_data_dir`, like `paths.nomad_data_dir` (`agent/config/config.go:128,304-306`). |
| F3 | Child processes get an **empty environment**, and `Dir` is `/`. | `process.go:174-178` | The journald receiver must be given an absolute `journalctl` path, or a `PATH`. |
| F4 | An older pmm-agent **silently ignores** unknown agent types. | `supervisor.go:1011,1155` | The server must withhold the type and reject `add` (`models.PMMAgentSupported`, `managed/models/agentversion.go:48`; `managed/services/agents/state.go:326-331`). |
| F5 | The JSON gateway **drops unknown fields** (`DiscardUnknown: true`). So a new pmm-admin sending `collect_logs` to an old server gets no error. | `managed/cmd/pmm-managed/main.go:421` | pmm-admin checks the server version from local pmm-agent status before sending new fields (`admin/agentlocal/agentlocal.go:77`). |
| F6 | `pmm-admin remove` takes positional arguments `<service-type> <service-name>`. | `admin/commands/management/remove.go:41-45` | `remove logs` and `remove traces` need a restructured command (D9). |
| F7 | PMM Server's inventory fixtures run **only on first boot**. | `managed/models/database.go:1939-1950` | The server node's collector is ensured on connect (the Nomad pattern, `managed/services/agents/registry.go:378-429,555-573`), not in fixtures. |
| F8 | nginx strips the body from the auth subrequest. | `build/ansible/roles/nginx/files/conf.d/pmm.conf:150-153` | PMM-15576's plan to "reject queries to the OTEL datasource from non-Admins" in `auth_server` can't see which datasource a `/graph/api/ds/query` body targets. Enforce it in the Grafana fork instead, as a plugin-client middleware next to the existing `X-Proxy-Filter` forwarder (`grafana/pkg/services/pluginsintegration/pluginsintegration.go:222-223`). Superseded by ADR-23: there is no OTEL datasource. |
| F9 | Every node's service account has the **Admin** role. A node registered with an existing token reuses that token, so one service account can serve many nodes. | `managed/services/grafana/client.go:489-496`; `managed/services/management/node.go:136-141` | `"/otlp": admin` admits pmm-agents (PMM-15571 holds). Any node can claim any `pmm.node_id`, and any node token can read every node's logs through `/v1/logs`. A token doesn't identify one node unless PMM minted it for that node. Both matter for LBAC later ([§7](#7-lbac), D44). |
| F10 | pmm-managed already has a privileged ClickHouse client. | `managed/cmd/pmm-managed/main.go:1130` | The leader-only retention and cap job can live in pmm-managed without a new ClickHouse user (D5). |
| F11 | QAN retention runs in qan-api2 on **every replica**. That is harmless only because a time-based `DROP PARTITION` is idempotent. | `qan-api2/main.go:300,471` | A size-cap drop is not idempotent across replicas. It must run on the leader only (PMM-15594), so not in qan-api2. |
| F12 | Inventory (Agents tab) is native in the PMM UI; it left the Grafana fork with PMM-15002. | `ui/apps/pmm/src/types/agent.types.ts`; `ui/apps/pmm/src/pages/inventory/agents/` | A new agent type needs its label and type there, in the same repo, or the Agents tab shows an unknown type. No Grafana fork PR. |
| F13 | The upstream exporter fills `ServiceName` from `service.name`. | exporter README [I] | PMM-15571's "`ServiceName` column filled from the identity attributes" would clash with it. Use `PmmServiceId`/`PmmNodeId` materialized columns, and keep `ServiceName` = `service.name` (D4). |
| F14 | PMM Server's own pmm-agent is set up with `--skip-registration` and has **no token**. It is admitted only for Connect and RTA from 127.0.0.1. | `build/docker/server/entrypoint.sh:333`; `auth_server.go` | The server node's collector can't authenticate to `/otlp/`. It must send to `http://127.0.0.1:4318` directly, which PMM-15575 already intends. |
| F15 | qan-api2 migrations are bound to the DSN database (`pmm`), with one `schema_migrations` table. `createDB(dsn, clusterName, nodes)` lives in qan-api2's `main` package; with `PMM_CLICKHOUSE_NODES` set it no longer runs `ON CLUSTER` but reuses the database UUID the other nodes have (PMM-15785). | `qan-api2/migrations/migrations.go`; `qan-api2/db.go:114-148`; `qan-api2/pmmdb.go` | The `otel` database needs its own embedded migration chain (`qan-api2/migrations/otel/sql/`) with its own `x-migrations-table` (`otel_schema_migrations`). Its create-database step follows what `main` does for the QAN database today, and its failure never stops QAN (D46). |
| F16 | pmm-managed never reloads nginx. Env-conditional locations are rendered by `entrypoint.sh` at start. | `pmm.conf:172`; `entrypoint.sh:222-288` | `/otlp/` is a **static** location. While the collector is stopped it answers 502, and node collectors keep the data in their disk queue and retry. |
| F17 | When a feature is turned off, the dynamic supervisord path deletes the `.ini` but doesn't run `supervisorctl update`. A running program keeps running. | `managed/services/supervisord/supervisord.go:131-137` | The `otel-collector` ini is never removed: `autostart` carries the state, and pmm-managed stops or starts the program itself (plan 01, Task 6). |
| F18 | The shipped release notes say PMM does not accept inbound OpenTelemetry traffic. | `documentation/docs/release-notes/3.8.0.md:162`, `3.8.1.md:139` | The release notes and security docs for the release that ships `/otlp/` must say this has changed. |
| F19 | No size-cap logic exists for ClickHouse anywhere. | grep `bytes_on_disk` | The cap is new code. Nothing exists to reuse. |
| F21 | PMM Server runs PostgreSQL 18 with `logging_collector=off`, and supervisord writes its output to `/srv/logs/postgresql.log`. | `managed/services/supervisord/pmm_config.go:106-128` | PMM-15575's `postgresql14.log` is stale. The server source is `postgresql.log`, and a test ties the source list to the shipped log files. |
| F22 | PMM-15587 explicitly leaves Valkey out ("Not in this ticket: Valkey and audit logs"). PMM's documented Valkey user has `+config\|get`, and pmm-agent already talks to Valkey with redigo. | PMM-15587; `documentation/docs/install-pmm/install-pmm-client/connect-database/valkey-redis.md:38`; `agent/serviceinfobroker/service_info_broker.go:288-296` | Valkey log discovery is filed as PMM-15724. It needs no new dependency: `CONFIG GET` of `logfile`, `dir`, `daemonize`, `syslog-enabled`, `log-format` and `log-timestamp-format`, plus `INFO server` for the instance check [I; plan 04, Task 6 checks the grant]. |
| F23 | 14 log files are written to `/srv/logs`. Besides PMM-15575's 10, there are `victoriametrics.log`, `vmalert.log`, `pmm-init.log` (Ansible output) and `nomad-server.log` (when Nomad is on). In HA, PostgreSQL, ClickHouse and VictoriaMetrics are external, so their files don't exist. | grep of `stdout_logfile = /srv/logs/` across `managed/services/supervisord/` and `build/ansible/roles/supervisord/files/` | The server sources are derived from what actually runs, and a test ties the list to the shipped programs. |
| F24 | peak-ui lives in the monorepo (`workspace:*`). Since PMM-15878 the app depends on `@mui/x-charts ^9.16.0`, and peak-ui has small chart components (`Sparkline`, `TimeSeriesChart`, `BarList`, `DistributionBar`), but no stacked bar chart. peak-ui provides `Table`, `Chip`, `CodeBlock`, `AutoCompleteInput`, `DateTimePickerInput`, `DetailsPane`, `useNavigableRows`, URL-synced table state, illustrations and a chart colour palette. The RTA overview page (table, details pane, auto-refresh, export) is the closest precedent. | `ui/apps/pmm/package.json:29`; `ui/packages/peak-ui/llms.txt`; `ui/apps/pmm/src/pages/rta/overview/` | The native explorer is mostly peak-ui. The histogram is drawn with `@mui/x-charts` directly (D51). |
| F20 | In HA, every pmm-server pod runs the same supervisord programs, and HAProxy sends external traffic to the leader only. Leader-only work is registered with `haService.AddLeaderService`. | `percona-helm-charts/charts/pmm-ha/templates/haproxy-configmap.yaml:66-93`; `managed/cmd/pmm-managed/main.go:1292-1393` | Every pod runs `otel-collector`; only the leader's gets client traffic, and each pod's own pmm-agent ships its own server logs. The cleanup job is a leader service. |
| F25 | Since 3.11.0, service-account tokens and anonymous requests are **refused** on LBAC paths while access control is enabled (PMM-15339). | `managed/services/grafana/auth_server.go:467-469` | An LBAC path can't be opened to tokens by "an explicit rule": once `/v1/logs` is one, every token gets 403 there while access control is on (D44). |
| F26 | pmm-agent's supervisor restarts an agent only when the parameters the server sent differ from the running ones. | `agent/agents/supervisor/supervisor.go:697-722` | A change on the node (a file that appears, a file that becomes readable) re-renders nothing. The collector needs its own re-render trigger (D40). |
| F27 | PMM Server resolves every credential into `/run/pmm/secrets` and unsets the password variables, so no child process inherits them (PMM-15891). | `managed/utils/secrets/secrets.go`; `build/docker/server/entrypoint.sh:161-167` | The `otel_writer` and `otel_reader` passwords enter through that catalog, not through plain environment variables. |
| F28 | Real-Time Analytics already evaluates LBAC selectors against inventory labels in pmm-managed. | `managed/services/realtimeanalytics/access.go:31-113` | Plan 06 extracts and reuses it; it doesn't write a second evaluator (D44). |

---

## 6. Design details that the tickets leave open

### 6.1 The collector's user

The collector runs under pmm-agent's own user, as the exporters do (D35, ADR-26, which supersedes ADR-08's choice of user):
- Packaged pmm-agent runs as root (F1), so today the collector runs as root. When pmm-agent moves to a non-root user, the collector follows with no change.
- In the Docker image pmm-agent runs as uid 1002, and so does the collector.
- A separate `pmm-agent` user would not be a boundary: the packages give it the whole install tree (`chown -R pmm-agent:pmm-agent /usr/local/percona/pmm`), which root runs, so a collector running as that user could replace `bin/pmm-agent`.
- What the collector reads is bounded by the allow-list (§6.2), checked when the config is rendered, and by the read-time guard on files opened later. While it runs as root, file permissions add nothing.
- Because the reader is root, the allow-list's default is the database packages' log locations, not all of `/var/log` (D38). OS and application logs need the node's admin to add their directory.

The collector reaches the network only through `otlp_http`. The OCB build includes no `file` exporter, and pmm-agent rejects operators that write files (D39), so a compromised config can't write files outside `file_storage`. The build lists only the `file` config provider, also as the default scheme, so a `${env:…}` or `${http:…}` reference has nothing to resolve it, and `${/path}` would read that file: escaping every rendered string as `$$` is the only guard against it (D73).

The read-time guard (§6.2) is best-effort against a local user who can write in an allowed directory: it resolves a file's name after the file is opened, and a hard link from an allowed directory passes unless the host sets `fs.protected_hardlinks=1`.

### 6.2 Log sources

- **Storage:** their own PostgreSQL table, `log_sources`:
  - `id`, `otel_collector_agent_id` (FK, `ON DELETE CASCADE`)
  - `kind` (`file`/`journald`), `path`, `units`, `preset_id` (FK, `ON DELETE RESTRICT`)
  - `service_id` (FK, `ON DELETE CASCADE`), `app_name`
  - `discovery` (`""`, `mysql_error`, `mysql_slow`, `mysql_general`, `postgresql`, `mongodb`, `valkey`)
  - `time_zone` (an IANA name from PostgreSQL's `log_timezone`; empty otherwise)
  - `custom_labels`, `state`, `state_reason` (`state` holds the `LogSourceState` enum name)
  - `created_at`, `updated_at`
  - unique (`otel_collector_agent_id`, `kind`, `path`, `units`)
  - check: `service_id` and `app_name` are never both set
- **One collector per pmm-agent:** it is created under a row lock on the pmm-agent, with a partial unique index on `agents(pmm_agent_id) WHERE agent_type = 'otel-collector'` as the backstop, not a check-then-insert as in the prototype. A node with more than one pmm-agent is addressed by `pmm_agent_id`.
- **PMM Server's default sources** are created once. A table, `server_log_source_seeds`, records which defaults a collector was given, so a preset an admin changed or a source an admin removed survives the next reconnect.
- **State flow:** pmm-agent reports a `state` and `state_reason` for each source in a new repeated field on `StateChangedRequest`. For example: a path outside the allow-list, a file it can't read, or `journalctl` missing. It reports them with every process status, when they change and once per connection, also when no source is accepted and the collector isn't started, and it reports `COLLECTING` only once the process runs (D40). The server resets the states when the pmm-agent connects, and reports a disconnected pmm-agent's sources as not collecting.
- **Allow-list:** pmm-agent checks paths before rendering. It drops sources that fail, and keeps the collector running for the rest. The readability check accepts regular files only and can't block on a FIFO or a hung mount (D39).
- **Re-render:** pmm-agent compares the rendered config, not only what the server sent. It re-renders when a node-local input changes (a file that appears or becomes readable) and restarts the collector only when the config changed (D40, F26).
- **Files opened later:** a glob or a rotation pattern can match a file after the check, for example a symlink created in the log directory. The node collector records each file's resolved path, and pmm-agent's own first operator, a `filter`, drops every line from a file that resolves outside the source's own directory or outside the allow-list (D71; plan 02, Task 6). A line without a resolved path is dropped too. The filter runs before any preset operator, so no preset can change what it reads. A dropped line isn't stored. This applies ADR-08's rule, which ADR-26 keeps, that symlinks are resolved before the check. It stops content leaving the node, not the read itself: while the collector runs as root (D35), file permissions don't limit the read.
- **Presets on the node:** pmm-agent checks every operator chain it receives itself, and doesn't rely on the server's validation. Operators may write only to the body and to attributes other than `log.file.*`, and can't read or write resource attributes (D39). pmm-agent caps the size of every multi-line (`recombine`) operator and leaves its grouping key at the default, the file's path. A parser that writes to the bare `attributes` can still overwrite a `log.file.*` key. That changes only the path and the reading order the explorer shows and how lines are grouped, never which file's lines are stored (D71).

### 6.3 Default log collection on `pmm-admin add`

- **Discovery runs on the client.** pmm-agent connects to the database and can `stat` the file. It attributes a log to a service only when it can show it sees the same database instance: a marker file in the data directory, such as MySQL's `auto.cnf`, matches what the database reports. The marker is required on every connection type, a Unix socket included, because a socket can be mounted from a container. When it can't confirm the instance it fails closed (D33); a database reached through a port Docker publishes from another container is `not_local`. This check keeps a log from being filed under the wrong service. It is not a security boundary: every value it compares comes from the endpoint (D47).
- **A discovered path bypasses nothing.** It is checked against the node's allow-list like a hand-typed path, and a discovered journald unit against the allowed units (D47). The allow-list's default covers the database packages' log locations, including PostgreSQL's `log` directory inside its data directory on RHEL (D38). A database that logs elsewhere gets no source until the node's admin adds the directory to `pmm-agent.yaml`; the request's reason names the directory and the key.
- **Transport:** a new server→agent request, `LogDiscoveryRequest{service_id, service_type, dsn, kinds}` → `LogDiscoveryResponse{entries[]{kind, outcome, source_kind, path, units, preset, time_zone, reason}}`, one entry per requested kind. `outcome` tells apart collectable, not local, not collectable, not readable, not found, not allowed and error.
  - It is version-gated.
  - The add transaction stores one `log_collection_requests` row per requested kind, in state `pending`. After the commit, discovery runs with a 5 s timeout, outside any transaction, and only while OTEL is on: while it is off nothing else is created, neither a source nor a collector.
  - A reconciler retries failed kinds with a capped backoff (1 to 10 minutes, then hourly), so a database that was down at add time gets its log later. It runs on every replica for the pmm-agents connected to it, claims a request for one pass at a time, and drops an answer if the service's connection changed while it was out. It re-checks every other kind hourly, and runs on every pmm-agent reconnect and when `pmm-admin update` changes the service's connection, so a path changed at runtime (`SET GLOBAL slow_query_log_file`, a new `log_directory`) is followed (PMM-15584), inside the allow-list (D47). A definite "not collectable" from the database removes that discovered source; an error or a timeout never does.
  - Removing a discovered source removes its request, so it is not created again, and a preset an Admin chose for it is kept. Sources added by hand are never touched or taken over.
  - Reuse `slowlog.go:226-282` (relative path resolution against `@@datadir`) and `mongolog.go:241-267` (`getCmdLineOpts`).
- **Default:** the CLI default is `--collect-logs=error` for MySQL. For PostgreSQL, MongoDB and Valkey it is `--collect-logs` on (one log each). Valkey's path comes from `CONFIG GET logfile`; a relative path is joined with `CONFIG GET dir`, which Valkey reports as its working directory. Valkey has no data-directory marker, so pmm-agent confirms the instance from its process (`INFO server` and `/proc`) [I], and its log path always goes through the allow-list (plan 04, Task 6). An empty `logfile` means stdout (journald) with `daemonize no`, and no log at all with `daemonize yes`. Syslog is written in addition to the file (PMM-15724). A remote service gets no source, and the command says why when the flag was typed. `--collect-logs=none` (MySQL) or `--no-collect-logs` (the others) opts out, and the same flag on `pmm-admin update` turns collection on or off for an existing service.
- **Why not guess default paths:**
  - `@@log_error`, PostgreSQL settings and `getCmdLineOpts` are readable with the privileges PMM already documents.
  - A guessed path is wrong whenever two instances share a host.
  - A guessed path is also wrong under custom layouts, and it attributes the wrong file to a service without saying so.
  - One path is derived rather than read: Debian and Ubuntu run PostgreSQL with `logging_collector=off`, and `pg_ctlcluster` writes `/var/log/postgresql/postgresql-<version>-<cluster>.log`, which no setting reports [I, distro defaults]. pmm-agent derives it from `cluster_name` (`16/main`), which names the instance, and uses it only when `SameInstance` passes (D30).
- **Old server:** pmm-admin doesn't send `collect_logs` to a server older than the release that adds it, and prints that logs need a newer server (F5).

### 6.4 Parsers in the UI

- Presets are added in Settings → OTEL → Parser presets. Built-ins are read-only and can be cloned.
- Settings → OTEL → Log sources lists every node's sources with their status. The same tab adds and removes a source and changes its preset (node, file or journald, path, preset, owner) through the same `OtelService` API that pmm-admin uses (ADR-24). A source's path, kind and owner are its identity: to change one, remove the source and add it again. The path is still checked against the node's allow-list, so the UI can't widen what a node exposes.
- A change reaches the node's collector through the normal `SetState` push. Only the agents that use the preset get it.
- **Not in scope:** a preview that runs a preset on sample lines. It needs a parser on the server, either the stanza library in pmm-managed or a debug pipeline in the collector. Do it as a follow-up if users ask for it.

### 6.5 Retention and size cap

- Retention is enforced by **dropping daily partitions**, as QAN does, in a job that pmm-managed runs on the leader every 2 minutes (ADR-05), reading part sizes from every replica on a cluster. The same job enforces `max_disk_gb` by dropping the oldest `otel` partitions first. One mechanism covers both limits, and a retention change applies to stored data on the next pass, with no `MODIFY TTL` and no part rewrites (D1, D69).
- **More than the cap.** While the `otel` tables use more than `max_disk_gb`, the job drops the oldest partition, but never today's. If today's partition alone exceeds the cap, pmm-managed raises an alert and keeps ingesting (D69).
- **No disk watermark.** On a single PMM Server the ClickHouse volume is usually `/srv`, shared with VictoriaMetrics, PostgreSQL and QAN. In pmm-ha it is ClickHouse's own PVC, shared with QAN and ClickHouse's own `system.*_log` tables, while the server collectors' queues are on each PMM pod's `/srv` (D66). Nothing pauses log ingest when that volume fills, as for QAN and VictoriaMetrics today, and a flood of logs can evict older days down to today. The docs say to size `max_disk_gb` to the volume (D69).
- **Timestamps outside the window.** Partitions follow each record's own timestamp. A record without a timestamp gets the time the node read it. The server collector then drops a record older than the logs retention, and counts it, and replaces a timestamp more than a day ahead with the time it received the record, keeping the original in `pmm.original_timestamp`, which the explorer shows. A partition dated more than a day ahead is dropped like one older than the retention. So a wrong parser or an old file can't create partitions outside the retention window, and an old line is never shown as new (D42, D49, D55).

### 6.6 Who renders the node collector's config

PMM-15572 says pmm-managed "generates the collector config and pushes it". Taken literally, the agent receives opaque YAML. Then the agent can't apply its allow-list per source without parsing that YAML, and every preset and path passes through the agent's `text/template`, which is the prototype's credential-leak path (§4, item 3).

**Decision (D11):**
- pmm-managed decides everything and sends it as typed data: a new `OtelCollectorParams` message in `SetStateRequest.AgentProcess` (`api/agent/v1/agent.proto:59-69`). It carries the sources, the preset operator chains (validated on the server), the identity attributes, the queue size and, from Phase 2, the traces receiver.
- pmm-agent turns that data into collector YAML with typed Go structs and `yaml.v3`. No `text/template` is involved.
  - It checks each source against its allow-list, and readability, and leaves out the sources that fail.
  - It checks each operator chain against the operator rules itself, whatever the server validated (`utils/logoperators`, D39).
  - It renders off the supervisor's lock and compares the rendered config with the last one (D40).
  - It validates a new config with the node's collector before swapping it in. A source the collector refuses is dropped, and if no single source explains the failure the running config stays.
  - It fills in the exporter endpoint and credentials from its own config, and sends to PMM Server's local receiver only when its own `--otel-local-receiver` flag is set, which only PMM Server's pmm-agent has (D77).
  - It writes the config, which holds the credential, into its temp directory, which it wipes at every start (D77).
  - It escapes every `$` in user-supplied strings as `$$`, so the collector's `${env:…}` and `${file:…}` expansion can't run.
  - It reports a status for each source.
- This keeps the contract of PMM-15572 (the server owns content; nothing is configured by hand on the node) and removes the template-injection class entirely.

### 6.7 Built-in presets

- Built-in presets live as YAML files in `managed/services/otel/presets/builtin/`, embedded with `go:embed` and versioned with the code.
- At startup pmm-managed upserts them into `log_parser_presets` with `built_in = true`, so log sources reference every preset by foreign key, and `usage_count` is a plain `COUNT`.
- If a new release adds a built-in whose name an existing custom preset already uses, pmm-managed renames the custom one to `<name>_custom` and logs a warning. Sources keep their foreign key, so nothing changes for them (D13).

### 6.8 Settings in HA

Nothing on `main` propagates a settings change to other replicas. Each replica applies config only for its own requests (`managed/services/server/server.go`). PMM-15594 needs OTEL settings to apply on every replica.

**Decision (D14):** each replica runs a small reconcile loop (`otel.Service.Run`). Every 30 s it reads the settings row and calls `UpdateConfiguration` when the OTEL part has changed. It also restarts a collector that supervisord reports as stopped or failed while OTEL is on, and asks for a state update of the pod's own pmm-agent. The cleanup job (§6.5) is a leader service and reads the settings on every pass anyway.

### 6.9 Logs in unknown formats

**Today's plan:** a log whose format no preset covers is stored raw. The whole line is the body, the timestamp is the time the line was read, and there is no severity.

**Changes (D21):**
- **A safe default.** A built-in `auto` preset becomes the default for file sources.
  - It recognises JSON lines (common keys for time, level and message).
  - It recognises leading ISO-8601, syslog and `dd Mon yyyy` timestamps, and the first level word (`ERROR`, `WARN`, …).
  - When nothing matches, it keeps the line as `raw` would, so it never loses data.
  - It does not handle multi-line entries: an unknown format has no reliable entry start.
- **Suggestions, confirmed by an admin.**
  - Every built-in preset carries a `detect` block, a regex for the first line of an entry. The preset tests keep it in step with the parser.
  - For a source, PMM reads the last 200 stored lines (no new file access on the node), scores every preset, and offers those that cover at least 90 % of the lines.
  - The admin applies one with a click.
- **Why nothing is applied automatically:** a wrong parser corrupts timestamps and severities without anyone noticing.

**AI-drafted parsers (D23, decided: a follow-up, PMM-15725):** a language model could draft a custom preset from sample lines. Two problems:
- Samples can contain secrets and personal data.
- Crafted log lines could steer the model, which PMM-15591 lists as a threat.

So it would have to:
- be opt-in;
- run on redacted samples, with a model the admin configures;
- produce output that passes the same checks as any custom preset (operator allow-list, `otelcol validate`, at least 90 % detection on the samples);
- wait for an admin's approval.

---

## 7. LBAC

### 7.1 How it works today [V]

- **Roles:** `roles(id, title, filter, description)` and `user_roles` (migrations 73 and 76, `managed/models/database.go:803-850`).
  - A filter is a PromQL series selector; matchers inside one role are ANDed, and a user's roles are ORed.
  - A role with an empty filter means full access.
  - LBAC is switched on by `settings.access_control.enabled` or `PMM_ENABLE_ACCESS_CONTROL`. It is on by default in the pmm-ha chart.
- **Header:** for paths in `lbacPrefixes` (`managed/services/grafana/auth_server.go:185-209`), the nginx `auth_request` handler returns the user's selectors in the `X-Proxy-Filter` header. It sends no header when the user has no filters. Service-account tokens and anonymous requests are refused on these paths while access control is enabled (F25).
- **Enforcement:**
  - vmproxy replaces `extra_filters[]` for VictoriaMetrics.
  - qan-api2 turns the selectors into a ClickHouse `WHERE` clause.
  - QAN can do this because pmm-managed denormalizes the service and node labels into every QAN row at ingest (`managed/services/qan/client.go:307-456`).
- **Labels that can be filtered** come from `models.MergeLabels(node, service, agent)` (`managed/models/models.go:58-86`):
  - node: `node_id`, `node_name`, `region`, `az`, …
  - service: `service_id`, `service_name`, `environment`, `cluster`, `replication_set`, …
  - plus custom labels.

### 7.2 What this means for logs and traces

- An OTel record carries only IDs (`pmm.node_id`, `pmm.service_id`). The labels LBAC filters on live in PostgreSQL.
- Grafana OSS lets every org member query every datasource [I].
- A ClickHouse datasource takes raw SQL, so a proxy can't safely append `WHERE` clauses to it.
- nginx can't inspect the query body (F8).
- **Conclusion: LBAC can't be enforced on a Grafana ClickHouse datasource.** It needs a PMM API that builds the SQL itself.

### 7.3 Phase 1 (this epic): Admin-only, enforced in three places

1. **Ingest:** `"/otlp": admin` in the auth rules. Nobody else can write.
2. **Read** (ADR-23):
   - Logs are read only through `LogsService`, under the rule `"/v1/logs": admin`.
   - `LogsService` reads as the `otel_reader` ClickHouse user, which has `SELECT` on `otel.logs` only (D64).
   - There is no Grafana OTEL datasource and no Logs dashboard.
   - Traces (Phase 2) are read only through `TracesService`, under `"/v1/traces": admin` (D45).
3. **Content:** a redaction `transform` on the server masks bearer and `glsa_` tokens, `Authorization` headers and `password=` values before they are stored, and the `redaction` processor masks the value of every attribute whose key names a secret (D57).

A user restricted by LBAC sees no logs in Phase 1. That is fail-closed, and it matches the epic.

### 7.4 Phase 3 (follow-up epic): LBAC for logs and traces

**Recommended: a logs query API with an ID allow-list, plus identity checked at ingest.**

1. **Ingest identity.**
   - When PMM creates a new service account for a node at registration, it stores which node the account belongs to. It stores nothing for an account it takes over or for one Grafana returns on a forced re-registration. For a token of such an account, the auth server returns the node's id, and nginx passes it on as `X-PMM-Node-Id`.
   - The server collector's OTLP receiver keeps request metadata (`include_metadata: true`). It marks a record `pmm.identity_verified=true` when the record's `pmm.node_id` equals the node in the header, and `false` otherwise; it never overwrites `pmm.node_id` (D50) [I; verify in the spike].
   - Any other credential, including a token several nodes share (F9), can't be tied to one node. Those records keep the sender's `pmm.node_id` and are marked `pmm.identity_verified=false`. The server sets the attribute in both cases, so a sender can't.
   - PMM Server's own collector doesn't pass nginx, so its logs are always unverified.
   - While every node token is Admin (F9), this is a data-quality measure, not a security boundary: such a token can change labels and settings itself. Taking the Admin role away from node tokens is a prerequisite for opening logs to non-Admins (D44).
2. **Query API.**
   - `LogsService` already exists by then: plan 08 builds it in pmm-managed for the native explorer, Admin-only, and plan 05 builds `TracesService` the same way (D45). Plan 06 adds the LBAC predicate to both, under `/v1/logs` and `/v1/traces`. Both are in `lbacPrefixes`, served by the generic `/v1/` nginx location. On `main` that location sets neither `X-Proxy-Filter` nor `X-Proxy-Admin`: its own `proxy_set_header` drops the server-level ones (`pmm.conf:113,128,349-353`). Plan 06, Task 3 adds them.
   - Each request takes structured filters only (time range, node, service, app, severity, text) and never raw SQL.
3. **Resolution.**
   - Parse and evaluate the selectors with the evaluator Real-Time Analytics already has (F28), moved to a shared package.
   - A service is allowed when the selector matches `MergeLabels(node, svc, nil)` and also `MergeLabels(node, svc, agent)` for each of its agents: metrics carry the agent's labels too, and a role must not see the logs of a service whose metrics it can't see. A node is allowed when the selector matches `MergeLabels(node, nil, nil)` and `MergeLabels(node, nil, agent)` for each agent that monitors the node itself. A missing label counts as `""`, the VictoriaMetrics semantics, including anchored regexes.
   - For restricted users, require `pmm.identity_verified=true` too: records stored before ingest verification stay Admin-only (ADR-18).
   - The allow-list is computed for each request, with no cache, and passed to ClickHouse as one typed array or as external data: `(PmmServiceId, PmmNodeId) IN {allowed pairs} OR (PmmServiceId = '' AND PmmNodeId IN {allowed nodes})` (ADR-18). The pairs mean that a record claiming another node's service never matches that service.
   - Traces are filtered by node only: plan 05 removes a sender's `pmm.service_id`, so a span has no trustworthy service key (D44).
4. **Fail closed.**
   - While access control is disabled (the default, `AccessControlEnabledDefault = false`), `/v1/logs` and `/v1/traces` stay Admin-only (ADR-23).
   - Opening them to non-Admins is a setting of its own, `otel.access_roles_enabled`, off by default. Until it is on, both paths behave as plans 08 and 05 ship them: Admin-only, tokens accepted, no filters, whether access control is on or off, so an upgrade changes nothing (D50). Turning it on shows every user the logs their roles match, and a user with the default "Full access" role every verified log; the settings page says so.
   - Non-Admins never see unverified records or PMM Server's own logs, whatever their role: the services learn from the auth server's `X-Proxy-Admin` header whether the caller is an Admin, and require `pmm.identity_verified=true` for everyone else (D50).
   - The auth server sends the filter header on these two paths in every state, with an explicit "no filters" value for full access. The services act on the headers alone and deny a request that arrives without the filter header. The generic `/v1/` nginx location sets both headers from the auth response, so no route can pass a client's own value (D50).
   - Any selector that doesn't parse means deny.
   - Service-account tokens, Admin ones included, get 403 on these paths while the setting is on, as on every LBAC path since 3.11.0 (F25). A request without valid credentials gets 401.
5. **UI.** The log explorer (plan 08) and the trace view (plan 05) in the PMM UI, built on this API.
6. **Semantics to document.**
   - Access follows current labels. Revoking a role hides old logs at once, and the logs of a deleted service become invisible to restricted users.
   - Node-level logs are visible only through node labels, as node metrics are today.
   - A trace that crosses nodes shows only the spans of nodes the user can see.

**Rejected options:**
- **ClickHouse row policies per PMM role.** They need per-request identity, ClickHouse access management, and sync on every inventory change. Keep them only as possible defence in depth under the API.
- **A SQL-rewriting proxy in front of ClickHouse.** Any divergence between its parser and ClickHouse's is a bypass.
- **Grafana-side controls only.** They are not a security boundary.

Plan 06 holds the task list. It is a design-level plan, to be re-planned once Phase 2 lands.

---

## 8. Decisions

| # | Decision | Recommendation | Blocks |
|---|---|---|---|
| D1 | Retention mechanism (ADR-05) | Daily partitions dropped by a pmm-managed job on the leader, every 2 minutes, reading every replica on a cluster. The same job enforces the cap and the watermark. Amended by D69. | Plan 01 |
| D2 | `--collect-logs` default | On for local services (MySQL: `error`; PostgreSQL and MongoDB: their one log), with `none` to opt out. Slow and general logs stay opt-in. The same flag on `pmm-admin update` opts in or out later. Services that exist when 3.13.0 is installed get the same default only if an Admin accepts: when OTEL is turned on, Settings → OTEL offers once to collect the error logs of every eligible local service (plan 04, Task 3; plan 03, Task 4c), and an Inventory action does it for one service later. This changes the epic, so the epic owner must agree. | Plan 04 |
| D3 | Collector uid when pmm-agent is root | pmm-agent drops to user `pmm-agent` for this process type only. Superseded by D35 ([§6.1](#61-the-collectors-user)). | Plan 02 |
| D4 | Columns and sort key (ADR-04; it can't change after release) | Keep `ServiceName` = `service.name`. Add `PmmNodeId` and `PmmServiceId` as materialized columns. `ORDER BY (PmmNodeId, PmmServiceId, ServiceName, TimestampTime)`. Database sources set `service.name` to the program (`mysqld`, `postgres`, `mongod`). Amended by D56. | Plan 01 |
| D5 | Where the cleanup job runs | pmm-managed, leader only, using the existing ClickHouse client (F10, F11). | Plan 01 |
| D6 | A single day larger than the cap | Stop `otel-collector` and raise a health warning; clients buffer. Superseded by D55: the cap raises an alert and never pauses. | Plan 01 |
| D7 | UI scope for log sources | Add and remove sources, and change a source's preset, in Settings → OTEL through the same API (`AddLogSource` updates an existing source); checked against the allow-list. | Plan 03 |
| D8 | Profiles and eBPF | No profiles work until the ClickHouse exporter supports them; record this as an ADR. eBPF stays in PMM-15588. | Roadmap |
| D9 | `pmm-admin remove logs` shape | Make `remove` a Kong command group: `remove logs`, `remove traces`, and a default service form that keeps today's positional syntax. If Kong can't combine a default positional form with subcommands, add `logs` and `traces` to the service-type enum instead. Check with a spike in plan 04, task 1. | Plan 04 |
| D10 | Where the server's own logs are collected | Through the server node's own pmm-agent collector, sending to `127.0.0.1:4318` (PMM-15575). This avoids a second `file_log` config in supervisord. | Plan 02 |
| D11 | Who renders the node collector's YAML | pmm-agent renders it from typed `OtelCollectorParams` sent by pmm-managed, with no templates ([§6.6](#66-who-renders-the-node-collectors-config)). This departs from the literal wording of PMM-15572. | Plan 02 |
| D12 | API home | One new domain, `api/otel/v1` (`OtelService`), under `/v1/otel/…`: presets, log sources, discovery, status and purge. Settings stay in `/v1/server/settings`. This differs from PMM-15574 (`/v1/server/log-parser-presets`) and PMM-15571 (`/v1/server/otel:purge`), and gives one `"/v1/otel": admin` rule. Recorded as ADR-24. | Plans 01, 02 |
| D13 | Built-in and custom presets | One table. Built-ins are upserted from embedded files at startup, and a clashing custom preset is renamed ([§6.7](#67-built-in-presets)). | Plan 02 |
| D14 | Settings in HA | A per-replica reconcile loop for the OTEL settings ([§6.8](#68-settings-in-ha)). | Plan 01 |
| D15 | Node collectors when OTEL is turned off | Every collector stops, the server's and every node's (`IgnoreOtelCollector`). File checkpoints are kept, so turning it back on resumes each file where it stopped. | Plan 02 |
| D16 | When the server side of traces lands | Phase 2, together with the node receiver, as the epic says, with an Admin-only `TracesService` and a native Traces page (D45). | Plan 05 |
| D17 | Existing access gaps found during research | Fixed in this programme, in plan 07. Two shipped in 3.11.0. For the open ones the plan names the component and the required property; their detail is in private tickets. | Plan 07 |
| D18 | Valkey logs | In scope: discovery through `CONFIG GET`, a `valkey` preset, and collection on by default on `pmm-admin add valkey`, like the other databases. Ticket: PMM-15724. | Plan 04 |
| D19 | Which PMM Server logs are collected | Every file in `/srv/logs`, conditional on the component running, with a completeness test. | Plan 02 |
| D20 | How users read logs | A native PMM UI Logs explorer built with peak-ui on a new `LogsService` API. It is Admin-only until plan 06, and it is the only log UI (D26). Ticket: PMM-15722. The table holds at most 1,000 lines per view and pages back only; the live tail and export follow D53. | Plan 08 |
| D21 | Logs in unknown formats | The `auto` preset becomes the default for file sources, and an admin confirms preset suggestions computed from stored lines. Parsers are never applied silently. Ticket: PMM-15723. | Plan 04 |
| D22 | Histogram drawing in the explorer | `@mui/x-charts` (MIT), themed with peak-ui's chart palette. Plan 05's Traces page reuses it. Amended by D51: the app already has `@mui/x-charts` 9. | Plan 08 |
| D23 | AI-drafted parsers for unknown formats | A follow-up after logs ship, filed as PMM-15725. It must be opt-in, run on redacted samples, use a model the admin configures, validate its output with the same checks as custom presets, and never apply anything without an admin's approval. | Follow-up |
| D24 | Grafana Logs dashboard alongside the native explorer | Build both. Decide which one to keep after Technical Preview feedback; until then the explorer is the one service dashboards link to. Superseded by D26. | Plans 03, 08 |
| D25 | Release target and the default | The Technical Preview targets 3.13.0 (D36; first set at 3.12.0) with Phase 0, plans 01, 02, 03 and 08, and plan 04 Tasks 2–5 (D29). Upgraded installs stay off until an Admin turns OTEL on; new installs are on only if PMM-15592 has passed by code freeze. Recorded as ADR-25, which amends ADR-12 for 3.13.0 (revised 2026-11-09). | Roadmap |
| D26 | Read path for logs | The native explorer is the only log UI: no Grafana OTEL datasource, no fork middleware, no Logs dashboard. Recorded as ADR-23, which supersedes ADR-07 once accepted. Supersedes D24 and amends D20. | Plans 03, 08 |
| D27 | Log patterns in the explorer | In 3.13.0. `otel.logs` stores `PatternHash`, a hash of the line with its variable parts masked. The masking rules live in `utils/logpatterns`, shared by the qan-api2 migration test and pmm-managed. A rules change ships as a new migration with `MODIFY COLUMN` only; old rows keep their old hash until retention drops them (ADR-04). Amended 2026-11-09: the column and the package ship in 3.13.0; the Patterns API and view (plan 08, Task 7) follow in the next release. | Plans 01, 08 |
| D28 | Open a log line's query in QAN (`findQuery`) | A follow-up, not planned. Two options are recorded: a new qan-api2 RPC that matches a statement or a MongoDB query ID against `pmm.metrics` (preferred, because qan-api2 owns that table and its LBAC), or pmm-managed reading `pmm.metrics` directly, as the prototype does. | Follow-up |
| D29 | What the 3.13.0 Technical Preview is | A usable database-logs preview, not only the pipeline. Release criterion: Add a MySQL, PostgreSQL or MongoDB service with `pmm-admin add` on the same host as its database; a line written to its log after that shows in the explorer within a few minutes, filtered to that service, with no log source configured by hand. So plan 04 Tasks 2–5 (discovery on pmm-agent and in pmm-managed, `--collect-logs` on `pmm-admin add mysql\|postgresql\|mongodb`, the database presets) ship in 3.13.0; Tasks 1, 6 and 7 (`pmm-admin add/remove logs`, Valkey, the `auto` preset and suggestions) stay in Phase 1b. | Roadmap, plan 04 |
| D30 | The release criterion per OS family | Packaged pmm-agent runs as root, and so does the collector (D35), so it reads the log every database reports: hands-off on every OS, including PostgreSQL's default `logging_collector=off` on Debian and Ubuntu, whose log path pmm-agent derives from `cluster_name`. When pmm-agent runs as a non-root user, a log its groups can't read needs one documented command per database and OS: MongoDB on every OS, because it creates its logs with mode 0600 by default [I], and all three databases on RHEL-family systems. There the criterion passes when the collection request's reason and `pmm-admin` give that command, and the log appears within one retry interval after the user runs it. Revised on 2026-11-17 for MongoDB and D35, and on 2026-12-13: a root collector reads a log the allow-list covers (D38, D47), and a non-root pmm-agent must also read the marker in the data directory, so the list of databases that need a command is fixed by plan 04, Task 2's spike. | Roadmap, plan 04 |
| D31 | Delivery guarantee | At least once. No gaps across collector restarts, PMM Server restarts and ClickHouse outages while the queues have room; a retry can store a record twice. The server collector's export queue is on disk (`file_storage`), like the node collector's. Amended by D60. | Plan 01, docs |
| D32 | Release condition for the 3.13.0 preview | QA (PMM-15578) runs the D29 workflow on a Feature Build, on Ubuntu 24.04 and on one RHEL 9-family OS, with MySQL 8.4, PostgreSQL 17 and MongoDB 7 in their default configuration, and records the packages used. Numbered marker lines are written through each database while ClickHouse is stopped for 10 minutes, and while pmm-agent, the server collector, pmm-managed, Grafana and PMM Server are each restarted. It passes when every marker is in `otel.logs` at least once; duplicates are allowed (D31). A node that is refused while pmm-managed or Grafana is down gets a 503 and retries; only a credential Grafana refused gets a 401 (plan 01, Task 7). It runs with the packaged pmm-agent, as root (D35); plan 04, Task 2 checks the commands for a non-root pmm-agent (D30). | Roadmap, PMM-15578 |
| D33 | When pmm-agent can't confirm the database instance | Fail closed: the request is `not_local`, with a reason that suggests adding the log by hand. A loopback address alone is never enough, because a container can publish its port there. Plan 04, Task 2 starts with a spike that checks the markers on every supported version, and falls back to the process start time in `/proc`, for the PID read from a file inside the data directory, before giving up; that fallback works only for a database that reports a start time, and MySQL has the marker only. | Plan 04 |
| D34 | Passwords of the OTel ClickHouse users | Keep password = user name, localhost only, as for the existing `grafana` user. The built-in `default` user's password is well known (`clickhouse`) and it owns the `otel` schema, so new passwords for the OTel users alone would protect nothing. pmm-ha generates them, since it has no well-known `default` user and its networks reach beyond localhost (plan 01, Task 11). Generated passwords for every built-in ClickHouse user, kept across upgrades, are a follow-up; the threat model (PMM-15591) records it. Amended by D76. | Follow-up |
| D35 | The collector's user | The collector runs under pmm-agent's own user, as the exporters do: root in today's packages, uid 1002 in Docker, and non-root once pmm-agent moves to a non-root user. The packages give the `pmm-agent` user the whole install tree, which root runs, so dropping to that user would let a compromised collector get root. The allow-list and the read-time guard bound what it reads. Recorded as ADR-26, which supersedes ADR-08 once accepted. Amends PMM-15572's "never as root". Supersedes D3. | Plan 02, ADR-26 |
| D36 | Release target after 3.12.0 was cut | 3.12.0 was branched on 2026-12-11 with no OTel code, so the Technical Preview ships in **3.13.0**. D25, D27, D29, D30 and D32 apply to 3.13.0 unchanged, the version gates are `3.13.0-0`, and ADR-25's default applies to the release that first ships OTEL. A gate's test uses 3.12.0, the newest version that must be refused. Each code PR carries its docs and release note. | Roadmap, all plans |
| D37 | What a discovered path may bypass | Only a file inside the data directory that the same-instance marker proved is accepted outside the allow-list. A log directory elsewhere goes through the allow-list. The marker is required on every connection type, a Unix socket included. A directory the database can change at runtime is never the boundary. Amends D33. The bypass is withdrawn by D47; the marker stays as an attribution check. | Plans 02, 04, ADR-26 |
| D38 | The allow-list's default | The database packages' log locations (`/var/log/mysql`, `/var/log/mysqld.log`, `/var/log/mariadb`, `/var/log/postgresql`, `/var/log/mongodb`, `/var/log/valkey`, `/var/log/redis`) [I], not all of `/var/log`: the reader is root (D35), and every node token is Admin (F9). OS and application logs need the node's admin to widen it. The packages no longer add the `pmm-agent` user to `adm` and `systemd-journal`. D47 adds two paths and the default units. | Plans 02, 04, ADR-26 |
| D39 | Presets and the guard are enforced on the node | pmm-agent checks every operator chain itself: allowed operator types only, no output operators, writes only to the body and to attributes other than `log.file.*`. A blocked record keeps nothing but the fixed body. The readability check can't block. The OCB build lists only the `file` config provider [I]. The tests that need the real collector run in CI, and one proves that `${…}` in every user string arrives as text. Amended by D71 and D73. | Plan 02, ADR-20 |
| D40 | When the node collector's config is re-rendered | pmm-agent compares the rendered config, not only the server's parameters, and re-renders when a node-local input changes: a source that wasn't collecting is checked every minute. With no accepted source the collector isn't started, which is not a failure, and the per-source states are still reported. `COLLECTING` is reported only once the process runs. | Plans 02, 04 |
| D41 | No acknowledged record is dropped | Both collectors retry without a time limit; the disk queue's size is the only bound. Batching happens after the disk queue, in the exporter, so nothing is acknowledged before it is on disk [I; a spike at the pinned version confirms it, or D31 gains a stated loss window]. On the node, every `file_log` and journald receiver retries a refused hand-off, and the collector runs with the stanza synchronous emitter, so a checkpoint never passes a line the queue doesn't hold (plan 02, Task 6). The exception is a multi-line preset: `recombine` holds a partial entry in memory while the checkpoint moves past it, so killing the collector (SIGKILL or the OOM killer) loses at most that entry, up to the preset's `force_flush_period`; on SIGTERM it flushes within 1 s, and loses the entry too if the queue is refusing the hand-off for longer. The contract test stops ClickHouse for 10 minutes (D32). Amends D31. Amended by D48 and D70. | Plans 01, 02 |
| D42 | The cleaner on a shared disk, and record timestamps | The watermark drops `otel` partitions only when that can bring the volume under it; otherwise it pauses ingest and drops nothing. Space not yet freed isn't counted twice, the 50 GB drop limit is lifted for the cleaner's own statements, an unreachable replica is skipped, and "today" comes from ClickHouse [I for each]. The server collector moves a timestamp outside the retention window to the time it received the record and keeps the original. Amends ADR-05. Amended by D49, D55 and D69. | Plan 01, ADR-05 |
| D43 | Reading order and source identity | `otel.logs` gets `RecordNumber`, the number `file_log` gives each line it reads from a file (D56), and the explorer orders on `(Timestamp, RecordNumber, EventId)`. Every record from a log source carries `pmm.log_source_id`, which the source filter and "surrounding lines" use, for files and journald alike. Amends ADR-04; recorded as ADR-27, which extends ADR-02. Amended by D56. | Plans 01, 02, 08, ADR-27 |
| D44 | LBAC for logs and traces, on what 3.11.0 shipped | Tokens and anonymous requests are refused on LBAC paths (F25), so plan 07's token task is dropped. The auth server always sends the filter header on `/v1/logs` and `/v1/traces`, and the services deny a request without it. Opening logs to non-Admins is a setting of its own, `otel.access_roles_enabled`, off by default. Identity is verified only through a mapping PMM wrote when it minted the node's account, and it isn't a security boundary while node tokens are Admin. A service is allowed only if its agents' labels match too. Traces are filtered by node only, and a span is linked to a database only on its own node. Plan 06 reuses the Real-Time Analytics evaluator (F28). Amended by D50. | Plans 05, 06, 07, ADR-18 |
| D45 | How traces are read | Plan 05 builds an Admin-only `TracesService` (`/v1/traces`) and a native trace view, as plan 08 does for logs; plan 06 only adds LBAC. Plan 05 adds its tables to the cleaner, each partitioned by day. The node's trace receiver binds loopback only in this version: the non-loopback bind that ADR-06 lets an admin set waits until the receiver can authenticate senders. Completes ADR-23's open consequence for PMM-15580, which is re-scoped from a Grafana dashboard to that page. | Plan 05, roadmap |
| D46 | The `otel` database | Its name comes from `PMM_CLICKHOUSE_OTEL_DATABASE`, default `otel`, so two PMM Servers can share one ClickHouse. qan-api2 creates it the way `main` creates the QAN database in HA today (F15). A failure of its migrations is reported in the OTEL status and never stops QAN. Amended by D76. | Plan 01 |
| D47 | No allow-list bypass for discovered paths | A discovered path or unit is checked against the node's allow-lists like a hand-typed one, so pmm-agent keeps no discovery cache. The same-instance marker stays as a check that a log is filed under the right service; it is not a security boundary, because the endpoint supplies every value it compares. Files read for it are opened safely and only inside the reported data directory. The default allow-list gains `/var/log/mongo` and `/var/lib/pgsql/*/data/log` (`*` is one path segment), and the default units are the database units [I]. Replaces the bypass in D37; amends ADR-26. | Plans 02, 04, ADR-26 |
| D48 | A batch ClickHouse rejects | Unlimited retries are for an unreachable or overloaded ClickHouse. A rejected batch is dropped and counted: at once if the exporter reports it as permanent, after one hour of retries if it can't tell [I; plan 01's spike]. `GetStatus` shows failing inserts and the last error, and checks the right to insert, not only a login. A bad database name is refused at start. D31 does not cover spans, which tail sampling holds in memory. Amends D41. The server collector stops when ClickHouse reports a missing schema or grant, so `/otlp/` answers 502 and nodes keep their records on disk; while ClickHouse is unreachable or slow it keeps running and buffers. Amended by D59 and D70. | Plans 01, 05 |
| D49 | Cleaner and timestamp corrections | A record with no timestamp gets the time the node read it, with no original-timestamp attribute. The watermark drops only when that can bring the volume under 90 % of it. While paused, the cleaner drops down to the resume threshold, and resumes when a raised limit allows. A partition dated more than a day ahead is dropped. A pass without disk numbers does nothing. Amends D42 and ADR-05. Amended by D69. | Plans 01, 03, 05, 08 |
| D50 | LBAC corrections | Two states: until `otel.access_roles_enabled` is on, the read APIs stay as plans 08 and 05 ship them, so an upgrade changes nothing. Non-Admins never see unverified records or PMM Server's own logs. The generic `/v1/` nginx location sets the filter and admin headers. Identity is compared, not overwritten, and the mapping is written only when PMM creates the account. Amends D44 and ADR-18. | Plan 06, ADR-18 |
| D51 | Histogram, after peak-ui gained charts | `@mui/x-charts` 9 is already a dependency (PMM-15878), so there is no install step. peak-ui has no stacked bar chart; the histogram is a stacked `BarChart` from `@mui/x-charts` in the app, with severity colours from the theme and the user's PMM time zone. Amends D22. | Plans 05, 08 |
| D52 | No custom labels on records | pmm-managed sends only identity attributes for a source. Its custom labels stay in inventory, as ADR-02 says. | Plan 02 |
| D53 | Live tail | The tail keeps a buffer capped at 1,000 rows, re-reads the last 60 seconds on each tick and de-duplicates by `event_id`, so a line from a slower source still appears. A line more than 60 seconds late shows after a reload. Each tick starts 60 seconds before the server's time at the previous request, so neither a line stamped in the future nor a filter that matched nothing for days can stop the tail or widen what it reads. | Plan 08 |
| D54 | Amendments to Accepted ADRs | ADR-28 records five: one collector per pmm-agent (ADR-03), a loopback-only trace receiver for now (ADR-06), no `batch` processor and only the `file` config provider in the build (ADR-09), no cloning of a built-in preset that uses expression operators (ADR-11), and no downgrade without a backup (ADR-12). Amended by D69. | ADR-28 |
| D55 | The cap, and records older than the retention | The server collector drops a record older than the logs retention and counts it, instead of re-stamping it; only a timestamp more than a day ahead is replaced by the time it was received, with the original kept. The cap never drops a partition of the last three days (today and the two before), and it no longer pauses ingest: while the logs stay over it, the cleaner raises an alert and ingest goes on. Only the watermark pauses ingest. So a flood, or OTEL turned back on after weeks off, can no longer erase every stored log at midnight, and old lines are not shown as new. Amends D6, D42 and D49, and ADR-05. Amended by D69. | Plans 01, 03 |
| D56 | Collector version and the `otel.logs` columns, codecs and indexes (they can't change after release) | The collector is pinned at v0.167.0, the release the review of 2026-12-18 checked. `otel.logs` has PMM's own column set, written out in its migration: upstream removed `TimestampTime` in v0.151, so it is PMM's column. `EventId UInt64 DEFAULT rand64()`, which compresses where a UUID doesn't; `RecordNumber` with `CODEC(Delta(8), ZSTD(1))`; `PmmLogSourceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.log_source_id']` from the first migration, since a column added later is computed from the map on every read of older parts. Indexes: a bloom filter on `TraceId` and `ngrambf_v1(4, 65536, 2, 0)` on `lowerUTF8(Body)` with `GRANULARITY 16`, one filter per 32,768 rows, which the explorer's text search uses through `lowerUTF8(Body) LIKE` with `\`, `%` and `_` escaped; no `minmax` index on `TimestampTime`, because the sort key's last column already prunes by time; `index_granularity = 2048`. The server exporter renders `async_insert: false` and `batch.sizer: items`, and is restarted once after ClickHouse comes back, because it reads the table's columns only at start. Amends D4, D43 and ADR-04. Amended by D70. | Plans 01, 02, 08 |
| D57 | Redaction of parsed records, and the Grafana datasource on an external ClickHouse | The server collector also masks, with the `redaction` processor, the value of every attribute and resource attribute whose key is one of the secret names in `(?i:(^\|[._-])(pass\|passwd\|password\|passphrase\|pwd\|secrets?\|tokens?\|api[._-]?key\|authorization\|cookies?\|credentials?)($\|[._-]))\|(^\|[a-z0-9])(Pass\|Passwd\|Password\|Passphrase\|Pwd\|Secrets?\|Tokens?\|Api[._-]?Key\|Authorization\|Cookies?\|Credentials?)($\|[A-Z0-9._-])\|^(pass\|passwd\|password\|passphrase\|pwd\|secrets?\|tokens?\|api[._-]?key\|authorization\|cookies?\|credentials?)[A-Z0-9]`. Nested maps and arrays are first turned into the JSON text the exporter stores for them anyway, so the value patterns reach secrets inside them and nothing changes in storage: a preset that parsed a line leaves the secret without the text the body patterns match. Traces get the same, and their resource attributes and span events are redacted too. The docs require a grant list on an external ClickHouse's Grafana datasource user, `SELECT` on the QAN database only, because a user without one can read `otel.*`; ADR-23 states that premise. | Plans 01, 05, ADR-23 |
| D58 | Load when a fleet drains its queues | Each node sends with 2 queue consumers and requests of 1 to 2 MiB, `/otlp/` takes at most 64 requests at once and answers 503 beyond that, nginx buffers at most 2 MiB of each in memory, a body over 4 MiB is refused, by nginx and, after decompression, by the receiver, so 64 requests hold at most 256 MiB of decoded bodies, and the server collector runs with `GOMEMLIMIT=320MiB`. With 10 consumers and 8 MiB requests per node and no limit in nginx, 100 nodes resuming after a pause could hold gigabytes of decoded requests before `memory_limiter` runs, and the kernel would likely kill ClickHouse. The receiver's default limit of 20 MiB of decoded body would allow 1.25 GiB at 64 requests. The capacity test runs that drain (PMM-15592). Amended by D75. | Plans 01, 02 |
| D59 | When the server collector runs | The exporter retries every error at v0.167.0, so the D48 branch is decided: `max_elapsed_time: 1h`. The collector runs only while `otel_schema_migrations` is at the latest version of qan-api2's chain and not dirty, so a new collector never writes to an old schema after an upgrade. It stops after 3 permanent errors in a row, and after 30 minutes of an unreachable ClickHouse, before a retried batch reaches the hour; it keeps its queue on disk. A collector stopped for an error starts after 2 successes in a row. The hour is a real limit on at-least-once: a batch is still dropped after it when ClickHouse accepts the probe but keeps failing real inserts (overloaded, timing out large ones), when it flaps so that no 30 minutes of failures run in a row, or when pmm-managed is down during the outage, since it counts the failures. GetStatus shows the refused inserts, and the docs state the limit. Amends D48. Superseded by D70. | Plan 01 |
| D60 | The disk queues themselves | The server's queue writes with `fsync`, so an acknowledged record survives a power loss; a node's doesn't, because it writes once per emitted batch, and a power loss can lose its last writes. Both set `recreate`, so a torn queue file is renamed aside instead of failing every start, and the server sets `compaction.directory`, without which `otelcol validate` refuses `compaction.on_start`. A node's data directory is no longer keyed by the collector's id, which changes when the node is registered again, so the queue is kept. The checkpoints aren't: `file_storage` keeps one file per receiver, named after the source's id, and registering again creates the sources with new ids, so the new receivers start at the end of their files and lines written in between are lost; the old files stay until removed by hand. The docs state how long a node's queue lasts. Amends D31. | Plans 01, 02 |
| D61 | What a node's log content can do | The guard also checks each record against its source's own directory, not only the allow-list. pmm-agent caps every `recombine` at 1 MiB and 1,000 lines, and `PatternHash` masks only the first 1,024 characters. It moves `file_log`'s `log.file.*` attributes out of the presets' reach and back, so a parser writing to bare `attributes` can't change them. `container`, `file_output` and `stdout` stay off the operator lists. The node collector runs with `GOMEMLIMIT=160MiB` and `oom_score_adj` 500. `start_at: end` applies to each source's first poll: a new source starts at the end of its file, and a file that appears later under an existing source, such as a rotation, is read from its start. Amended by D71. | Plans 01, 02 |
| D62 | Time zone of a source | Any source can carry an IANA `time_zone`, set through `AddLogSource` and the UI, and pmm-managed adds it as `location` to the source's `timestamp` operators, as it does for a discovered PostgreSQL log. A line with no zone is otherwise read in the collector's zone, which is UTC in the pmm-client container; the docs say to mount `/etc/localtime` or set the zone. | Plans 02, 03, 04 |
| D63 | One noisy sender | `GetStatus` lists the 5 nodes with the most records in the last hour, so an Admin sees which node fills the cap; failed logins and connection lines, which unprivileged actors can cause, are the expected source. There is no per-sender rate limit on `/otlp/`: the documented install registers every node with one service-account token, and behind pmm-ha's HAProxy, or any proxy, every node has one address, so neither can tell nodes apart; and a limit on requests doesn't bound bytes. A noisy node is bounded by the cap's alert, the three-day floor (D55) and the watermark. Amended by D69. | Plans 01, 03 |
| D64 | ClickHouse grants for OTEL | `otel_writer` and `otel_reader` are granted per table, `otel.logs` (plan 05 adds the trace tables), so the writer can't write `otel_schema_migrations`. Two PMM Servers sharing a ClickHouse use their own user names as well as their own databases. `GetStatus` probes, as the Grafana datasource's user, whether that user can read `<db>.logs`, and the UI warns while it can. | Plans 01, 03, ADR-23 |
| D65 | What the explorer may ask of ClickHouse | `otel_reader` gets `max_threads` 2, `max_concurrent_queries_for_user` 8, the explorer pool's size, and `max_memory_usage_for_user` 2 GiB, so two explorer tabs can't starve QAN. `Context` pins the clicked line's node, service and app, a service filter is sent as (node, service) pairs from inventory, and histogram buckets align in UTC. | Plans 01, 08 |
| D66 | Where pmm-ha keeps the queues and the logs | In pmm-ha the server collector's queue is on its PMM pod's `/srv` (40Gi by default), and the logs are on ClickHouse's PVCs (50Gi to 400Gi in the chart's profiles). So the server queue has a fixed size of 1 GiB, not a tenth of `max_disk_gb`: a `max_disk_gb` sized to ClickHouse's volume would otherwise fill `/srv`, which takes Grafana and that replica's pmm-agent down with it. `max_disk_gb` applies on each ClickHouse replica. | Plans 01, 03 |
| D67 | OTEL settings in a GitOps install | `PMM_OTEL_LOGS_RETENTION_DAYS`, `PMM_OTEL_MAX_DISK_GB` and `PMM_OTEL_DISK_WATERMARK_PERCENT` set the three settings and lock them, as `PMM_ENABLE_OTEL` does, and the pmm-ha chart renders them from `otel.*` values. pmm-ha refuses retention changes at runtime and drives retention from the chart, so the UI alone wasn't enough. In HA the three are refused at runtime whenever a request differs from the stored value, as data retention is. The chart's README recommends a 75 % watermark, below its own 80 % disk alert, and the render checks the ranges and `otel.maxDiskGB` against `clickhouse.storage.size`. Amended by D69. | Plans 01, 03 |
| D68 | Capacity in pmm-ha | HAProxy sends all client traffic to the leader, and after a failover or a rolling upgrade every node replays its queue to the new one (`docs/SIZING.md`). D58's numbers (64 connections, `memory_limiter` 256 MiB, `GOMEMLIMIT` 320 MiB) were set for a 100-node drain; with 1,000 nodes and 2 consumers each, most requests get 503 and the drain is slow. PMM-15592 runs the chart's 500- and 1,000-node profiles with a failover, and its results set these values, which become chart values if one size doesn't fit both profiles. Sending `/otlp/` to every ready replica instead is an open question (§8). | Plans 01, 02 |
| D69 | The cleaner in the 3.13.0 Technical Preview | Retention plus a hard size cap that alerts, as QAN keeps retention. Every 2 minutes the leader drops each daily partition older than its signal's retention, and each dated more than a day ahead. Then, while the `otel` tables use more than `max_disk_gb`, it drops the oldest partition before today; when what is left, today's partition and tomorrow's if a clock runs ahead, still exceeds the cap, it sets `pmm_managed_otel_over_cap`, an alert fires, and ingest goes on. There is no disk watermark, no ingest pause and no three-day floor, so the setting `disk_watermark_percent`, its variable `PMM_OTEL_DISK_WATERMARK_PERCENT` and the chart value `otel.diskWatermarkPercent` don't exist, and the cleaner reads no disk numbers. What this gives up: a disk filled by other data no longer pauses log ingest, as for QAN and VictoriaMetrics today, and a flood can evict older days down to today. The docs say to size `max_disk_gb` to the volume. The server collector still drops and counts a record older than the retention (D55). ADR-28 gains a point for ADR-01 and ADR-13. Replaces the watermark and the pause of D42, D49 and D55, and D55's three-day floor; amends D1, D54, D63 and D67, and ADR-05. | Plans 01, 03, 05 |
| D70 | When the server collector runs, and a batch ClickHouse rejects | The server collector runs whenever OTEL is enabled, and its exporter retries without a time limit (`max_elapsed_time: 0`), as the node's does; the disk queue's size is the only bound. pmm-managed renders the config, starts or stops the program with the setting, restarts it when the config changes, and restarts a stopped or failed one. There is no schema-version gate, no writer probe that starts or stops it, no stop after 3 permanent errors or 30 minutes of an unreachable ClickHouse, and no restart after start or after an outage. A batch ClickHouse permanently rejects is retried until its cause is fixed or the queue is removed by hand; the "dropping records" and "queue full" alerts and `GetStatus`'s refused inserts tell the admin, and the docs say so. After an upgrade, inserts fail until qan-api2 applies the new migration, and then succeed through the retry. The exporter reads the table's columns only at start, so `EventName` is filled once the collector restarts after the table has it, for any reason; nothing in 3.13.0 reads it. The writer probe stays as a `GetStatus` diagnostic. Supersedes D59; amends D41, D48 and D56. | Plans 01, 03 |
| D71 | The node's read-time guard | pmm-agent puts one stanza `filter` operator first in every file source, before any preset operator. It drops an entry unless `attributes["log.file.path_resolved"]` matches the source's own directories and the allow-list. An entry without that attribute, or whose expression fails, is dropped too: the guard fails closed. A dropped line isn't stored or shown in the explorer; at v0.167.0 no collector metric counts it [I]. `recombine` keeps its default `source_identifier`, `attributes["log.file.path"]`, and pmm-agent still caps it at 1 MiB and 1,000 lines (D61). `Check` still refuses any field under `log.file.*` and any field rooted at `resource`. The race after the file is opened and hard links remain the guard's limits (§6.1). A parser that writes to the bare `attributes` can overwrite a `log.file.*` key, which changes only the path and the reading order shown and how `recombine` groups lines. Replaces the copy of the resolved path to a resource attribute, the move of the `log.file.*` attributes around the presets, the forced `source_identifier`, and the per-source `transform` processor with its fixed "blocked" record. Amends D39 and D61, and ADR-26. | Plan 02, ADR-26 |
| D72 | journald in the pmm-client container | The pmm-client Docker image doesn't ship `journalctl`: files copied from the builder stage carry no RPM metadata, so Trivy can't see their CVEs. In a pmm-client container a journald source reports `JOURNALD_UNAVAILABLE`, through the same check as any node without `journalctl`, and the docs say journald collection needs the packaged pmm-client (RPM or DEB) on the host. Containerized databases log to stdout, which Phase 1 doesn't collect. The image gets `/usr/local/percona/pmm/data` owned by uid 1002 and group 0 with group write, so an arbitrary UID on OpenShift can write it too, and the docs give the named volume `-v pmm-client-data:/usr/local/percona/pmm/data`. Replaces the copy of `journalctl` and its libraries into the image, and the journald mounts in the `docker run` docs, of plan 02, Task 10b. | Plan 02 |
| D73 | The collector build at v0.167.0 | The manifest pins each module at the version v0.167.0 pairs it with, not one version for all: `transformprocessor` v1.6.0 (with `pkg/ottl` v1.6.0), `otlpreceiver` and `fileprovider` v1.73.0, and the other contrib modules and the core `otlphttpexporter` and `memorylimiterprocessor` v0.167.0. The builder, `go.opentelemetry.io/collector/cmd/builder`, is released with core and pinned at v0.167.0. It sets `conf_resolver: {default_uri_scheme: file}`, without which a build with only the `file` provider doesn't start. `--config=env:…` is then refused, and `${/path}` in a value reads that file, so escaping every rendered string as `$$` stays the only guard against such a read. Configs, the expected-components list and the docs use `file_log` and `otlp_http`, the names `otelcol components` prints; `filelog` and `otlphttp` are deprecated aliases that log a warning at start. `build.sh` sets `GOTOOLCHAIN=local`, so the shipped standard library is the build image's Go. A build of v0.167.0 showed all of this. Amends D39 and ADR-28. | Plans 01, 02, ADR-28 |
| D74 | CVEs in the collector | The module OCB generates from the manifest (`builder --skip-compilation`) is committed in `build/otelcol`: `go.mod`, `go.sum` and its Go files, so Dependabot and govulncheck see the collector's dependencies, and CI fails when it differs from what the manifest generates. `.github/workflows/otelcol.yml` runs on every pull request and weekly: `govulncheck` on that module, and `govulncheck -mode=binary` and `trivy rootfs` on the built binary. It fails on a govulncheck finding in code the binary calls and on a fixable High or Critical finding. Dependabot watches `build/otelcol`; its PR names the module, and the fix goes into the manifest. The pinned release is bumped every PMM release, and in between a `replaces:` line in the manifest may pin a fixed transitive module. At review time the v0.167.0 build had no finding in govulncheck, source or binary, or in Trivy 0.77.0. | Plan 01, roadmap |
| D75 | Request size on `/otlp/` | nginx's `location /otlp/` sets `client_max_body_size 4m`, and the server's OTLP HTTP receiver sets `max_request_body_size: 4194304`, which applies after decompression [I; a contract test checks it]. Nodes send at most 2 MiB uncompressed, so they never reach it; the receiver's default of 20 MiB of decoded body, times 64 connections, could exhaust the collector's memory. Plan 05's node trace receiver sets `max_request_body_size`, and `max_recv_msg_size_mib` on gRPC, the same way. Amends D58. | Plans 01, 02, 05 |
| D76 | ClickHouse safety for OTEL | An OTEL database named like the QAN database (`PMM_CLICKHOUSE_OTEL_DATABASE` equal to `PMM_CLICKHOUSE_DATABASE`, default `pmm`) is refused at start by `checkOtelDatabase` in `pmm-managed-init`, and by the pmm-ha chart's render: the Grafana datasource user may read the whole QAN database, so it would read every log. With `PMM_DISABLE_BUILTIN_CLICKHOUSE`, OTEL can't be turned on while either OTEL password is at its default, which equals the user name: `pmm-managed-init secrets` refuses `PMM_ENABLE_OTEL=true` unless both are set, as a value or a `_FILE`, and pmm-managed refuses to turn it on through the API and doesn't run the collector for the new-install default. With the built-in ClickHouse, whose drop-in holds the hash of each user's own name, `pmm-managed-init secrets` refuses a custom OTEL password at start. Amends D34 and D46. | Plan 01 |
| D77 | Where the node collector sends, and where its config lives | pmm-managed doesn't send `send_to_local_receiver`: pmm-agent sends to PMM Server's local receiver, `127.0.0.1:4318` without credentials, only when its own `--otel-local-receiver` flag is set, which only PMM Server's `[program:pmm-agent]` line has, as it has `--log-sources-allowed-paths`. So a server can't make a node send its logs, unauthenticated, to whatever listens on that node's port 4318. The node collector's `config.yaml`, which holds the Basic credential, is written into pmm-agent's temp directory (`paths.tempdir`, wiped at every start), not the persistent data directory, which keeps `storage` only. Amends ADR-20. | Plan 02, ADR-20 |
| D78 | OTLP metrics from applications: a reserved route, nothing built in 3.13.0 | An application on any host, with no pmm-client there, sends OTLP metrics over HTTPS to PMM Server's `/otlp/` (`/otlp/v1/metrics`), through the same nginx location and auth as logs. A later release adds a `metrics` pipeline to the server collector that forwards them with `otlp_http` to VictoriaMetrics' OTLP endpoint `/opentelemetry/v1/metrics`: the built-in one (under its `/prometheus` path prefix), an external one (`PMM_VM_URL`), or pmm-ha's vmauth, which today routes only `/api/v1/write` to vminsert (`templates/vmauth.yaml:80-87`) and then gains a route for that path to vminsert's `/insert/0/opentelemetry/v1/metrics` [I]. PMM's VictoriaMetrics fork, `pmm-6401-v1.156.0` (`build/scripts/vars:58`), serves `/opentelemetry/v1/metrics` [V, `app/vminsert/main.go:235`]. No new component: the `otlp` receiver and the `otlp_http` exporter are already in the build, and a credential in `PMM_VM_URL` goes into the exporter's `headers`, so no `basicauth` extension is needed [I]. The server collector runs whenever OTEL is on (D70), so a ClickHouse problem doesn't stop metrics. Until that release `/otlp/v1/metrics` answers 404, because the receiver serves only signals that have a pipeline [I]. What 3.13.0 keeps true, so the route needs no rework: the server collector's pipelines stay per signal; `OtelSettings` gets no metrics fields, since metrics follow PMM's existing VictoriaMetrics retention; the cleaner only ever touches the `otel` ClickHouse tables; and ADR-28's component list stays closed, since no `prometheusremotewrite` is needed. Left for the metrics release: (1) label naming: the application is not a PMM node, so its series carry labels from its own resource attributes, not `node_id`, and `service.name` must not become PMM's `service_name`; (2) a cardinality guard; (3) `memory_limiter` and `GOMEMLIMIT` sized for metrics; (4) dashboards. Which credential an application uses is an open question (§8). ADR-14 keeps general OTel metrics ingestion out of PMM-15567; this row only reserves the route. | None in 3.13.0 |

**Interview of 2026-10-10:**
- Every recommendation above was accepted: D1–D14, and D15–D17 as written.
- D8 is decided as "defer profiles and record ADR-17".
- The ADRs follow PMM-15590's numbering:
  - ADR-01..14 as in the ticket; ADR-15 and ADR-16 stay reserved for eBPF (PMM-15588).
  - Then ADR-17 (profiles deferred), ADR-18 (LBAC for OTel data), ADR-19 (default database log collection, D2) and ADR-20 (node collector config rendered by pmm-agent, D11).
- ADR-19, ADR-20, and the D12 path change differ from the epic as written. They stay **Proposed** until the epic owner and the architects accept them.

**Review of 2026-11-05:**
- D25–D28 were decided, and D24 is superseded by D26.
- ADR-23 (logs are read through the explorer only), ADR-24 (one OTel API domain, D12) and ADR-25 (the default state in 3.12.0, D25) were added as Proposed.

**Review of 2026-11-09:**
- D29 was decided: 3.12.0 is a usable database-logs preview, so plan 04 Tasks 2–5 move into it.
- D27 was amended: the Patterns view moves to the next release; the column stays.
- ADR-25 was revised: upgraded installs stay off; new installs are on only if PMM-15592 passes.

**Review of 2026-11-10:**
- D30–D32 were decided: the release criterion per OS family, at-least-once delivery, and the release condition.
- After a fourth review, D33 (fail closed when the instance can't be confirmed) and D34 (ClickHouse passwords as a follow-up) were decided.

**Review of 2026-11-17:**
- D35 was decided after JiriCtvrtka's second review: the collector runs under pmm-agent's own user (ADR-26), because the packages give the `pmm-agent` user the whole install tree.
- D30 was revised: MongoDB needs one command on every OS when pmm-agent isn't root, and packaged (root) installs need none.
- ADR-04's `minmax` index on `TimestampTime`, added on 2026-11-10 because the explorer opens across all nodes and services, is recorded here. D56 removed it again.

**Review of 2026-12-13:**
- The spec, the plans and the ADRs were reviewed against `main` at `95edead5cd`, after the `pmm-3.12.0` branch was cut without OTel code.
- D36–D46 were added. They are proposed by that review and are confirmed with the pull request that adds them.
- ADR-27 (a log-source id on every record, D43) was added as Proposed. ADR-04, ADR-05, ADR-18, ADR-19, ADR-20, ADR-21, ADR-25 and ADR-26, all still Proposed, were revised to match.
- Scope is unchanged: no task was removed.

**Review of 2026-12-14:**
- A second review read the documents as merged, against `main` at `5be40ed6d3`.
- D47–D54 were added. D47 withdraws the allow-list bypass that D37 kept, and D48, D49 and D50 correct D41, D42 and D44, which did not hold. They are proposed by that review and confirmed with the pull request that adds them.
- ADR-28 (amendments to five Accepted records) was added as Proposed. ADR-04, ADR-05, ADR-18, ADR-19, ADR-21, ADR-23, ADR-26 and ADR-27 were revised to match.
- The `otel.v1` log-source and preset messages are now written out in the roadmap, with one rule for the contract tests.
- Scope is unchanged.

**Review of 2026-12-15:**
- A review of the merged plans found five defects; D29, D48 and D53 are amended for three of them.
- The collector's scrape config depends on its port, not its status, so a restart doesn't restart the node's vmagent (plan 02, Task 9).
- The explorer's empty state says when a source collects but has no lines yet, so a quiet log, which is read from its end, isn't mistaken for missing collection (plan 08).
- The server collector stops when ClickHouse reports a missing schema or grant (plan 01, Task 6b).
- Plan 04's presets merge before the tasks that name them.
- The live tail is anchored to the server's time at the previous request (plan 08, Task 5).
- A follow-up review of the same pull request found more: reading a small log's existing lines would have filed old lines at today's date, and that feature was removed after a further review; the pmm-client container gets a volume for the collector's checkpoints and queue; the collector isn't scraped while OTEL is off; the explorer's empty state shows a collection request's reason; and only a permanent ClickHouse error stops the server collector. ADR-28 adds that a downgrade means restoring a backup.


**Review of 2026-12-18:**
- A review of the merged plans, against `main` at `c15d6f6c88`, found two ways to lose acknowledged logs and several decisions that can't change after release.
- D55 was added: the cap no longer pauses ingest or cuts into the last three days, and records older than the retention are dropped, not re-stamped.
- D56 was added: the collector is pinned at v0.167.0, and `otel.logs` gets the columns, codecs and indexes the review measured, before the first release fixes them.
- D57 was added: redaction by key name for parsed records, and a grant list for the Grafana datasource user on an external ClickHouse.
- D58 was added: limits on what a fleet draining its queues can send at once.
- D59 was added: the schema-version gate, the D48 branch, and when the server collector stops and starts.
- D60 was added: `fsync`, `recreate` and compaction for the queues, and a node queue that survives registering the node again.
- D61 was added: limits on what a node's log content can do, and the corrected `start_at` behaviour.
- D62 was added: a time zone on any log source.
- D63 was added: the top senders in the status, and no per-sender limit on `/otlp/`, because nodes can't be told apart there.
- D64 was added: per-table grants, distinct user names on a shared ClickHouse, and a warning while the Grafana datasource can read the logs.
- D65 was added: limits on the reader, and query shapes the sort key can use.
- D66 to D68 were added after reading the pmm-ha chart (percona-helm-charts `ab0566a`): where pmm-ha keeps the queues, how pmm-ha sets the OTEL settings, and the capacity test's profiles.


**Decisions of 2026-12-20:**
- The product owner simplified the 3.13.0 Technical Preview.
- D69 was added: the cleaner keeps retention and a size cap that alerts; the disk watermark, the ingest pause and the three-day floor are removed. ADR-05 was revised to match, and ADR-28 gains a point for ADR-01 and ADR-13.
- D70 was added: the server collector runs whenever OTEL is enabled and retries without a time limit; the schema-version gate, the probe-driven stop and start and the restart after an outage are removed. It supersedes D59.
- D71 was added: the node's read-time guard is one `filter` operator before the presets, which drops lines from files outside the source's directories or the allow-list. The resource copy, the `log.file.*` round trip, the forced `source_identifier` and the `transform` processor that wrote a "blocked" record are removed. ADR-26 was revised to match.
- D72 was added: the pmm-client Docker image ships no `journalctl`, so journald collection needs the packaged pmm-client on the host. The image gets a data directory in group 0 with group write, for the `pmm-client-data` volume.
- D73 was added: the collector build pins each module at the version v0.167.0 pairs it with, sets `conf_resolver`, uses the component names `file_log` and `otlp_http`, and builds with `GOTOOLCHAIN=local`. ADR-28's point 3 says so.
- D74 was added: the collector's generated module is committed, checked against the manifest and scanned with govulncheck and Trivy on every PR and weekly; the pinned release is bumped every PMM release.
- D75 was added: `/otlp/` refuses a request body over 4 MiB, in nginx and in the server's receiver after decompression.
- D76 was added: an OTEL database named like the QAN one is refused at start and in the chart; an external ClickHouse needs both OTEL passwords set before OTEL can be turned on; the built-in ClickHouse refuses a custom OTEL password at start.
- D77 was added: pmm-agent decides from its own flag whether to send to PMM Server's local receiver, and keeps the node collector's config in its temp directory. ADR-20 was revised to match.
- D78 was added: a later release may take OTLP metrics from applications through `/otlp/` into VictoriaMetrics; 3.13.0 builds nothing for it and keeps the route open.

**Open questions for the architects and the epic owner** (reviews of 2026-12-18 and 2026-12-20; nothing here is decided):
1. **Accept or reject ADR-20 and ADR-26 together.** Running the collector as root (ADR-26) is safe only because pmm-agent renders and checks its config on the node (ADR-20): the allow-list, the operator check and the guard. Accepting ADR-26 while rejecting ADR-20 would leave a root collector running operators the server sent. The review also proposes ADR-04, ADR-20 and ADR-26 as a merge gate for plans 01 and 02, since ADR-04's sort key can't change after release; today the roadmap only re-plans when one is overturned.
2. **Databases in containers.** Phase 1 collects a log only where pmm-agent sees the database's files at their own paths. A database in Docker or a Kubernetes pod has no path: there is no container source kind or preset, and the default allow-list leaves out `/var/lib/docker/containers` and `/var/log/pods`. The epic owner decides whether a `container` preset joins the Phase 1b list; the operator teams decide whether their sidecars mount the log and data directories (§9).
3. **`/otlp/` to every replica in pmm-ha.** Every PMM pod already runs a server collector with its own queue on its own `/srv`, and the cleaner is the only leader-only part (F20). An HAProxy backend that sends `/otlp/` round-robin to every ready replica would spread the load D68 puts on the leader and remove the 503 window of a failover. It needs `auth_request` to work on a follower [I], and each replica's queue then holds part of the logs, so a replica that is lost with its PVC takes its part. The chart owners decide.
4. **Which credential an application uses for OTLP metrics (D78).** `/otlp/` accepts only Admin tokens today (`"/otlp": admin`), so each application would hold an Admin service-account token, which can also change settings and read every log. An ingest-only permission, one that allows nothing but sending to `/otlp/`, would be safer. Decide before the metrics release.

---

## 9. Risks

- **Log volume shares ClickHouse and its disk with QAN on the 8 GB profile.** The cap and the separate ClickHouse users with resource limits are release blockers (PMM-15571, PMM-15592). Nothing pauses log ingest when the volume fills, so `max_disk_gb` has to be sized to it (D69). The capacity test includes the `PatternHash` insert cost, and measures QAN, not only the logs pipeline: QAN query latency and ingest under a log burst, with the logs at the cap, with one ClickHouse replica down (HA), and after a long collector outage drains its queues, with 100 nodes resuming at once (D58), and while two explorer tabs run 24-hour searches (D65). For pmm-ha it also runs on the chart's 500- and 1,000-node profiles (`examples/values-500-nodes.yaml`, `values-1000-nodes.yaml`), with a leader failover while the nodes send (D68). It also runs the explorer's opening queries, which span all nodes and services: search, histogram and facets over the last hour and the last 24 hours (ADR-04).
- **On for new installs** (ADR-25) means a fresh install starts a new process, creates a schema and collects the server's own logs from the start. Upgrades stay off. The capacity test (PMM-15592) decides whether new installs are on.
- **pmm-ha collects only PMM's own logs.** Each PMM pod ships its own `/srv/logs`, about ten files. ClickHouse logs to an emptyDir in its pod and PMM's PostgreSQL runs under its operator, so neither is collected; the chart's README says so (plan 01, Task 11).
- **Discovery doesn't work in Kubernetes sidecars:** the uid is 1002, there is no `journalctl`, and database log directories are not mounted. The operators must mount the log directory and the data directory, which holds the marker `SameInstance` reads, at the database's own paths, and set `log-sources.allowed-paths` to cover them (PMM-15577). Until they do, document that `--collect-logs` reports "file not visible" there. The pmm-client container also needs a persistent volume for `/usr/local/percona/pmm/data`, which holds the collector's checkpoints and disk queue; without one, recreating the container loses both (plan 02, Task 10b). A journald source in a pmm-client container reports that `journalctl` isn't available; journald collection needs the packaged pmm-client on the host (D72).
- **A root collector.** While pmm-agent runs as root, so does the collector (D35, ADR-26). It parses log content that database users can influence with full privileges, and the allow-list and the read-time guard are the only limits on what it reads and ships. The threat model (PMM-15591) records it; it goes away when pmm-agent moves to a non-root user.
- **Non-root reads:** when pmm-agent runs as a non-root user, MongoDB's logs (mode 0600 by default [I]) and, on RHEL, all three databases' logs [I, distro defaults] are not readable by it. Users run one command per database, which the collection request's reason and `pmm-admin` print, and the docs list (D30). PostgreSQL keeps its logs inside the data directory (mode 0700) and creates them with mode 0600, so an ACL on the directory alone gives no access; its command also sets `log_file_mode` [I]. Plan 04, Task 2 writes and verifies the commands.
- **Well-known ClickHouse passwords.** PMM's built-in ClickHouse users have well-known passwords: `default` (`clickhouse`), which pmm-managed and qan-api2 use and which owns the `otel` schema, and `grafana`. `otel_writer` and `otel_reader` follow the same pattern, limited to localhost. A process inside PMM Server can read `otel.logs` as `default` whatever the OTel users' passwords are, so generating only those two would protect nothing. pmm-ha is the exception: it removes `default`, connects as a user whose password is in its Secret, and generates the OTel users' passwords too, because there they are reachable from the pod networks (plan 01, Task 11). Any other external ClickHouse can't turn OTEL on until both OTel passwords are set (D76). Generated passwords for every built-in user, kept across upgrades, are a follow-up (D34); the threat model (PMM-15591) records the gap.
- **A schema written by qan-api2 and a collector built from a pinned version can drift.** A CI contract test runs the pinned collector against the migrated schema (PMM-15571). After an upgrade, inserts fail until qan-api2 has applied the new migration, and go through on retry (D70).
- **The work is large.** 21 tickets, plus the three filed under the epic on 2026-10-11, across pmm, grafana, the helm charts and the build. The prototype took 413 commits without review. Follow the roadmap's order, and merge ADRs and the threat model first.
- **Schedule.** On 2026-12-13 every epic ticket except PMM-15577 was still unassigned, and 3.12.0 had been cut without OTel code. 3.13.0 needs plans 01, 02, 03 and 08, and plan 04 Tasks 2–5, merged by its code freeze (D29, D36).
- **Decisions still Proposed.** Fourteen ADRs wait for the architects, among them ADR-23 and ADR-26, which the plans follow while the Accepted ADR-07 and ADR-08 they supersede still say the opposite, and ADR-28, which amends seven Accepted records. Phase 0 asks for the ADRs to be merged before plans 01 and 02; until then a plan can be overturned.
- **No downgrade.** An older server doesn't know the collector's agent row, which every install gets (ADR-25): it fails to send state to that pmm-agent and can't list it (`managed/services/agents/state.go:418-419`, `managed/services/converters.go:659-660`). As for any PMM release, going back means restoring a backup made before the upgrade (`documentation/docs/pmm-upgrade/upgrade_docker.md:8`). The docs say so (plan 01, Task 12).
- **Upstream behaviour not yet run.** Several design points rest on OpenTelemetry Collector and ClickHouse behaviour marked [I]: where the exporter batches (D41), what the cleaner's statements cost and free (D42), what stanza operators can write (D39). Each plan starts the affected task with a spike at the pinned versions.

## 10. Security-sensitive findings

The research turned up access-control gaps in existing surfaces on `main`, outside this epic. At the requester's direction they are fixed in [plan 07](plans/07-access-hardening.md). Two shipped in 3.11.0 (PMM-15697, PMM-15339). Following `AGENTS.md` (keep exploit detail out of public places), plan 07 names the component and the property each remaining change must establish; the test cases live in the private Jira tickets, filed per `SECURITY.md` so that Percona's fix timelines apply.

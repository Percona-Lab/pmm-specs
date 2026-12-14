# OTel 08: Native Log Explorer in PMM UI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Admins search, filter, chart and read logs on a native PMM UI page built with `@percona/peak-ui`, without going through Grafana. The page ships in 3.13.0 (D36) and:
- shows a severity histogram;
- groups lines into patterns, with counts and what is new (D27; Task 7, in the release after 3.13.0);
- filters by node, PMM service, app, source, severity and text, with counts;
- has a details pane with surrounding lines;
- tails live;
- has shareable URLs;
- links to service dashboards and QAN.

The same API becomes the LBAC-enforced read path in plan 06.

**Architecture:**
- A new `LogsService` in pmm-managed builds ClickHouse SQL from structured filters and sends every value as a query parameter. It reads the logs table of the otel database (`--clickhouse-otel-name`, D46) as the read-only reader user, and resolves node, service and log-source names from inventory.
- The PMM UI page `/logs` uses TanStack Query hooks over that API and peak-ui components: `Table`, `DetailsPane`, `useDetailsPaneNavigation`, `EmptyState`, `Chip`, `CodeBlock` and the illustrations. Filter values sit outside a form, so their controls are MUI `Autocomplete` and MUI X `DateTimePicker` (peak-ui `llms.txt`, "Not exported: use MUI").
- All filter state lives in the URL through `useTableUrlState` (`ui/AGENTS.md`, Tables).
- The page follows the RTA overview page (`ui/apps/pmm/src/pages/rta/overview/`) and the alerts page (`ui/apps/pmm/src/pages/alerting/status/`).
- It is Admin-only in this phase (ADR-23). Plan 06 opens it to other roles once `otel.access_roles_enabled` is on (D50).

**Tech Stack:** Go (pmm-managed, clickhouse-go), protobuf/grpc-gateway, React, MUI v7, `@percona/peak-ui` (`workspace:*` in the monorepo), `@mui/x-charts` 9 (already a dependency of the app, D51), TanStack Query, Vitest.

**Spec:**
- [analysis](../spec.md) §7 and decisions D20, D36 and D43;
- ADR-04, ADR-18, ADR-21, ADR-23 and ADR-27 (proposed);
- the [roadmap](00-roadmap.md) for the shared names.
- [PMM-15722](https://perconadev.atlassian.net/browse/PMM-15722) (Logs explorer, under PMM-15567). Where its acceptance criteria differ from this plan, the ticket is current.

**Depends on:**
- plan 01, Tasks 2–4: the logs table with `PatternHash` and `RecordNumber` (D43), the reader user and its password in the secrets catalog, settings;
- plan 01, Task 8: the contract workflow, and `oteltest.NewContractDB` (roadmap, Contract tests);
- plan 02: data flowing, `pmm.log_source_id` on every record from a log source (D43, ADR-27), and `models.FindLogSources`.

It can run in parallel with plan 03.

**Code base:** re-checked against percona/pmm `main` at `5be40ed6d3`. Line numbers in references this check did not touch may still be off.

## Global Constraints

The roadmap's constraints apply, together with `ui/AGENTS.md` and peak-ui's `AGENTS.md` and `llms.txt`. In addition:

**Query safety:**
- Clients send structured filters only, never SQL. No identifier, operator or SQL fragment comes from a request: the builder takes them from fixed lists.
- Every value is a ClickHouse query parameter: a `{name:Type}` placeholder in the SQL and a `clickhouse.Named` argument. The server receives the values apart from the SQL text and parses each as its declared type [I: Task 1, Step 1 checks it with the pinned clickhouse-go over `database/sql`].
- The builder never uses `?` placeholders: clickhouse-go formats those into the SQL text on the client (`bind.go`, read at v2.51.0; `go.mod` pins v2.52.0).
- Every query has a time range: at most 31 days, and `end` after `start`. `Search` alone also takes a request without `end`, which has no upper time bound (the live tail, D53). `Context` reads at most 24 hours on each side of its line.
- Every query runs as the reader user, which can only `SELECT` on the otel database (plan 01, Task 2).
- One deadline of 25 s bounds each RPC, from its arrival: the wait for one of the pool's 8 connections and every query it runs. nginx sets no `proxy_read_timeout` on `location /v1/` (`build/ansible/roles/nginx/files/conf.d/pmm.conf:349-353`) and gives up after its default of 60 s [I]. Past the deadline the RPC returns `DeadlineExceeded`, "the query took too long: narrow the time range or add a filter". `SETTINGS max_execution_time = 30` on every query is for a cancellation that doesn't reach ClickHouse. One `Facets` call runs at most 2 of its queries at a time.
- Every UI request passes TanStack Query's `signal` to axios, so a changed filter or a closed page cancels the running ClickHouse query [I: Task 2b checks it in `system.processes`].

**Limits:**
- `limit` defaults to 200 and is capped at 1000; with `full_records` it is capped at 200.
- A list response carries the first 2,048 characters of each body and no attribute maps. `Context` returns the clicked record whole, and `Search` returns whole records only with `full_records`.
- The histogram has at most 120 buckets.
- The `apps` facet returns at most 50 values. The node, service and source lists come from inventory, plus the ids that have rows in the range, and are not cut (Task 2).

**Reading order** (D43, ADR-04):
- Rows are ordered and paged on `(Timestamp, RecordNumber, EventId)`. `RecordNumber` is the line's number in its file, so lines of one file that share a timestamp come back in file order. `EventId` only makes the key unique.
- journald records have no record number (it is 0), so `EventId` decides among journald lines with equal timestamps.
- A log source is identified by `ResourceAttributes['pmm.log_source_id']` (ADR-27), for file and journald sources alike and across rotated file names. Records pushed over OTLP have none.

**Wire format:**
- `api.ts` wraps every `/v1` call in `axios-case-converter`, which renames the keys of every object, map keys included. An attribute key such as `log.file.path`, or a `counts` key such as `SEVERITY_ERROR`, would not arrive as sent. The logs API module therefore sends and reads its payloads as they are on the wire, with `RAW_REQUEST` and `RAW_RESPONSE` (`ui/apps/pmm/src/api/inventory.utils.ts:27-34`, which Inventory uses for the same reason), and maps field names by hand. Map keys are never changed.
- grpc-gateway sends `uint64` as a JSON string. Counts are converted with `Number()` in the mapper; pattern hashes (Task 7) stay strings.
- Timestamps are RFC 3339 strings with nanoseconds. The UI formats them for display, and sends one back (`Context`) as the string it received, never through `Date` or a number.
- Cursors are opaque strings that only the server builds and reads.

**Severity classes** follow OTel `SeverityNumber` ranges:

| Class | `SeverityNumber` |
|---|---|
| TRACE | 1–4 |
| DEBUG | 5–8 |
| INFO | 9–12 |
| WARN | 13–16 |
| ERROR | 17–20 |
| FATAL | 21–24 |
| UNKNOWN | 0 |

A class has one spelling on the wire, its `Severity` enum name (`SEVERITY_ERROR`), in filters, URLs, histogram keys and facet values; UNKNOWN is `SEVERITY_UNSPECIFIED`.

**Phase 1 access:** rule `"/v1/logs": admin`, and the page uses `<Page roles={[OrgRole.Admin]}>`.

**UI rules:**
- peak-ui components first, MUI for the rest. No ad-hoc CSS.
- Tables are peak-ui `Table`, each with its own `tableName` and `paramPrefix`. No URL parameter for table state is written by hand.
- Query keys follow `['domain:action', params]`: `['logs:search', filters]`.
- Severity colours come from the theme palette (`error`, `warning`, `informative`, `neutral`), in the chips and the histogram. Times are shown in the user's PMM time zone (`useTimezone()`).
- Load the `dataviz` skill before building the histogram.

**UI commands.** The app's package is named `ui` (`ui/apps/pmm/package.json:2`). Run `cd ui && make setup` once. Then:
- one test folder or file: `cd ui/apps/pmm && pnpm exec vitest run src/pages/logs`;
- before a task is called done: `cd ui && make format-check lint check-types test`, which is what CI runs (`.github/workflows/ui.yml`).

**Docs:** every PR that changes what users see carries its part of the docs page and its `release-notes/next.md` entry (Task 6b; root `AGENTS.md`, "User documentation").

## Review Focus

1. **A log line of 64 KiB, or one with no newline at all.** Expected: the list response carries its first 2,048 characters with `body_truncated`, the table shows one line (CSS ellipsis, no layout break), and the details pane shows the whole body, fetched by `Context`, in a wrapping `CodeBlock`. Tests in Task 1 (`TestSearchListRecordsAreTruncated`) and Task 4 (`renders truncated body in table and full body in pane`).
2. **Many lines sharing the same nanosecond timestamp across a page boundary.** Expected: no duplicates and no gaps when loading older pages or tailing newer ones, and lines of one file in file order. Tests in Task 1, on a real ClickHouse in CI (`TestContractSearchPagesBothWays`, `TestContractSearchOrdersTiesByRecordNumber`).
3. **A search text or a filter value with `%`, `_`, `'`, `\`, `?`, `{x:String}` or `; DROP TABLE`.** Expected: a literal, case-insensitive substring match, and the value never appears in the SQL the server logs. Test in Task 1, on a real ClickHouse in CI (`TestContractSearchHostileValues`).
4. **OTEL disabled, or no data yet.** Expected: the page shows the "turned off" illustration linking to Settings → OTEL, or the "nothing found" illustration, never an error. Test in Task 3 (`shows disabled state`, `shows empty state`).
5. **Live tail left running for hours, on an idle source, or through a burst faster than it polls** (D53). Expected: an idle tail keeps its rows; a line that arrives up to 60 seconds behind the newest one shown appears, once; at most 1,000 rows stay in the table; it pauses while the tab is hidden; and when more lines arrive than it shows, it says about how many it skipped and links to them. Tests in Task 5 (`live tail keeps its rows through empty ticks`, `live tail shows a late row once`, `live tail caps rows`, `pauses when hidden`, `live tail reports skipped lines`).
6. **A source whose file rotated, and a journald source.** Expected: the source filter and "surrounding lines" follow the log source, not the file name. Tests in Task 1 (`TestContractSourceFilter`, `TestContractContextSameSourceAround`).
7. **An install with hundreds of services.** Expected: a service added a minute ago can be picked in the filter, although it has few lines. Test in Task 2 (`TestFacetsListEverySourceOwner`).

---

### Task 1: `LogsService.Search` and `Context`

**Files:**
- Create:
  - `api/logs/v1/logs.proto` (package `logs.v1`)
  - `managed/services/logs/`: `service.go`, `query.go`, `cursor.go`, `deps.go` and `*_test.go`, with the tests that need a real ClickHouse in `contract_test.go`
  - `api-tests/logs/search_test.go`
- Modify:
  - `api/Makefile` (register the domain the way realtimeanalytics is registered at :22,39,59,78,127)
  - `managed/cmd/pmm-managed/main.go`: a ClickHouse pool for the reader (`newClickhouseDB`, 8 connections), and gRPC and gateway registration. The user is a new flag, `--clickhouse-otel-reader-username` (`PMM_CLICKHOUSE_OTEL_READER_USER`, default `otel_reader`); the password is `secrets.ClickHouseOtelReaderPassword`, read with `readCredential`; the database is plan 01's `--clickhouse-otel-name` (D46).
  - `managed/services/grafana/auth_server.go`: `"/v1/logs": admin`
  - `.github/workflows/otelcol.yml` (plan 01, Tasks 1 and 8): add `managed/services/logs/**` to its paths and `./managed/services/logs/` to its `-run '^TestContract'` step.

**Interfaces:**
- **Proto:**
  - `enum Severity { SEVERITY_UNSPECIFIED = 0; SEVERITY_TRACE = 1; SEVERITY_DEBUG = 2; SEVERITY_INFO = 3; SEVERITY_WARN = 4; SEVERITY_ERROR = 5; SEVERITY_FATAL = 6; }`
  - `message Filters { google.protobuf.Timestamp start = 1; google.protobuf.Timestamp end = 2; repeated string node_ids = 3; repeated string service_ids = 4; repeated string apps = 5; repeated string log_source_ids = 6; repeated Severity severities = 7; string text = 8; }`
  - `message LogRecord { google.protobuf.Timestamp timestamp = 1; Severity severity = 2; string severity_text = 3; string body = 4; string app = 5; string node_id = 6; string node_name = 7; string service_id = 8; string service_name = 9; string source = 10; string trace_id = 11; string span_id = 12; map<string,string> attributes = 13; map<string,string> resource_attributes = 14; string event_id = 15; string log_source_id = 16; bool body_truncated = 17; string service_type = 18; }`
    - `source` is the log source's label from inventory: its path, or its journald units.
    - `service_type` is the string `management.v1.UniversalService.service_type` uses (`mysql`, `postgresql`, …), so the UI can build dashboard and QAN links.
    - In a list response, `body` is cut to 2,048 characters with `body_truncated` set, and both maps are empty.
    - Strings from a log line (`body`, `severity_text`, attribute keys and values) are made valid UTF-8 in the query: one invalid byte in a proto3 `string` fails the whole response [I: protobuf-go].
  - `rpc Search(SearchRequest{Filters filters = 1; uint32 limit = 2; string cursor = 3; bool full_records = 4;}) returns (SearchResponse{repeated LogRecord records = 1; string older_cursor = 2; string newer_cursor = 3;})` at `POST /v1/logs:search`. Rows always come newest first.
    - With no `cursor`: the newest `limit` rows of the range.
    - With an `older_cursor` from a response: the next older rows.
    - With a `newer_cursor` from a response: the rows right after that position, read oldest first, so a client that is behind never gets a gap.
    - `older_cursor` is the position of the oldest row returned. It is empty when a first or older page came back shorter than `limit`: nothing older is left.
    - `newer_cursor` is always set: the position of the newest row returned or, with no rows, the request's own position (the range's `start` on a first page).
    - `full_records` returns whole bodies and both attribute maps. Only export uses it (Task 5).
  - `rpc Context(ContextRequest{string event_id = 1; google.protobuf.Timestamp timestamp = 2; uint32 before = 3; uint32 after = 4;}) returns (ContextResponse{repeated LogRecord before = 1; LogRecord record = 2; repeated LogRecord after = 3;})` at `POST /v1/logs:context`.
    - `timestamp` is required: the lookup reads one second of one partition (`TimestampTime`, `Timestamp` and `EventId` all equal). An unknown line is `NotFound`.
    - `record` is the clicked line, whole. `before` and `after` are list-shaped, oldest first; each defaults to 50 and is capped at 200.
    - The surrounding lines come from the same log source: the same `pmm.log_source_id` or, for a record without one, the same node, service and app. The query also pins `PmmNodeId`, `PmmServiceId` and `ServiceName` to the line's values, so it reads one range of the sort key, and looks at most 24 hours to each side.
    - Everything stays inside the caller's access filter (plan 06).
- **Go:**
  - `type SearchParams struct { Database string; Filters *logsv1.Filters; Limit uint32; Cursor Cursor; Lower time.Time; Full bool }` and `func BuildSearchQuery(p SearchParams) (string, []any, error)` in `query.go`.
    - It reads `<Database>.logs`, as every builder does; no SQL writes `otel` (D46). `main.go` passes the database name and the RPC deadline to the service.
    - It filters on `TimestampTime`, `PmmNodeId IN {node_ids:Array(String)}`, `PmmServiceId IN {…}`, `ServiceName IN {…}` and `ResourceAttributes['pmm.log_source_id'] IN {…}`.
    - Severity is a set of `SeverityNumber` ranges taken from the class table. Text is a case-insensitive literal substring match on `Body`, for non-ASCII text too [I: `positionCaseInsensitiveUTF8`; `TestContractSearchTextCaseInsensitive` decides the function, and Task 2b records whether any index helps it].
    - It orders by `Timestamp, RecordNumber, EventId`, descending, or ascending for a newer cursor, and ends with `LIMIT {limit:UInt32} SETTINGS max_execution_time = 30`.
    - A list query selects `substringUTF8(toValidUTF8(Body), 1, 2048)`, with `lengthUTF8(Body) > 2048` as `body_truncated`, and no map column. A full query passes `Body` and both maps' keys and values through `toValidUTF8` [I: the function names; `TestContractSearchReturnsLongAndBrokenBodies` decides].
  - `type Cursor struct { Newer bool; Ns int64; RecordNumber uint64; EventID string }`, base64-JSON encoded by `Encode` and `Decode` in `cursor.go`. A cursor that doesn't decode is `InvalidArgument`.
    - An older page adds `(Timestamp, RecordNumber, EventId) < (…)` and `TimestampTime <=` the cursor's second, so the `minmax` index and the partitions bound what it reads. A newer page adds the same with `>` and `>=`.
    - This is keyset pagination (ADR-04): ClickHouse doesn't order rows with equal keys the same way from one query to the next, so skipping a count of rows would give duplicates and gaps.
  - **Stepped read.** A first or older page doesn't sort the whole range. `Search` runs the page query with `Lower` 15 minutes below the upper bound (the server's clock when `end` is unset), then 6 hours below, then at `start`, and returns the first result that has `limit` rows, or the last one. A newer page runs once: its range starts at the cursor.
  - Node and service names and types are resolved through `models.FindNodesByIDs` and `models.FindServicesByIDs`, and source labels through `models.FindLogSources` (plan 02), with a 30 s cache.
  - `ClickHouse` in `deps.go` is the same small interface as in plan 01, Task 9. Unit tests use its mockery mock and assert on the SQL and the arguments `BuildSearchQuery` returns. No test passes a slice through sqlmock.
  - A test in `contract_test.go` is named `TestContract…` and gets its own migrated database and reader user from `oteltest.NewContractDB(t)` (roadmap, Contract tests). It is skipped when `PMM_OTEL_CONTRACT_CLICKHOUSE` (an admin DSN) is unset, and never fails because `CI` is set. Fixtures, `OPTIMIZE` and `SYSTEM FLUSH LOGS` go through `AdminDSN`; the service under test uses `ReaderDSN` and `Database`.

- [ ] **Step 1: Check the unverified facts.** With the pinned clickhouse-go (`go.mod`) over `database/sql`, against the qan-api2 test ClickHouse:
  - a query with `{ids:Array(String)}`, `{text:String}`, `{ns:Int64}` and `{n:UInt32}` placeholders and `clickhouse.Named` arguments returns the right rows;
  - after `SYSTEM FLUSH LOGS`, its `system.query_log.query` holds the placeholders, not the values.

  If the driver can't do that, stop and report: the first two Query-safety lines change to "client-side escaping by clickhouse-go", and Review Focus 3 keeps only the literal-match half.
- [ ] **Step 2: Write the failing tests.**
  ```go
  // Unit tests, no ClickHouse.
  func TestBuildSearchQueryUsesParameters(t *testing.T) {
      q, args, err := BuildSearchQuery(SearchParams{Database: "logs2", Filters: &logsv1.Filters{Start: ts(t0), End: ts(t1), ServiceIds: []string{"s1"}, Text: "x' OR 1=1 --"}, Limit: 200, Lower: t0})
      require.NoError(t, err)
      assert.Contains(t, q, "FROM logs2.logs")
      assert.NotContains(t, q, "OR 1=1")
      assert.NotContains(t, q, "?")
      assert.Contains(t, q, "{text:String}")
      assert.Contains(t, args, clickhouse.Named("text", "x' OR 1=1 --"))
      assert.Contains(t, q, "SETTINGS max_execution_time = 30")
  }
  func TestBuildSearchQueryBoundsByCursor(t *testing.T) { /* older cursor: TimestampTime <= and tuple <, descending; newer cursor: >= and >, ascending */ }
  func TestCursorRoundTrip(t *testing.T) { /* Ns above 2^53 and RecordNumber = MaxUint64 survive Encode/Decode */ }
  func TestSearchRejectsBadCursor(t *testing.T) { /* "abc" → InvalidArgument */ }
  func TestSearchRejectsMissingOrLongRange(t *testing.T) { /* no start → InvalidArgument; 32 days → InvalidArgument; no end → no upper TimestampTime bound */ }
  func TestSearchDeadlineBoundsTheRPC(t *testing.T) { /* a 50 ms deadline and a mock whose first query blocks until its context ends: DeadlineExceeded with the message, and no second step */ }
  func TestSearchLimitCapped(t *testing.T) { /* limit 5000 → 1000; with full_records → 200 */ }
  func TestSearchListRecordsAreTruncated(t *testing.T) { /* list query selects the cut body and no map; Full selects both maps */ }
  func TestSearchWidensWindow(t *testing.T) { /* 15-minute step returns 3 of 200 rows → a second query at 6 hours; a full first step → one query */ }
  func TestSearchReturnsBothCursors(t *testing.T) { /* newer_cursor = newest row; short page → older_cursor empty; empty first page → newer_cursor decodes to start */ }
  func TestSearchResolvesNames(t *testing.T) { /* node_id, service_id, log_source_id → names, service_type and source label from the inventory mocks */ }
  func TestContextRequiresTimestamp(t *testing.T) { /* … */ }
  func TestContextUnknownEventIsNotFound(t *testing.T) { /* … */ }

  // contract_test.go: a real ClickHouse, through oteltest.NewContractDB; these run in otelcol.yml.
  func TestContractSearchPagesBothWays(t *testing.T) { /* 500 rows over 3 timestamps, half of them journald rows (RecordNumber 0), which only EventId orders; limit 37: walk older to the end, with OPTIMIZE TABLE <db>.logs FINAL between pages; each row exactly once. Then insert 50 rows above the first page's newer_cursor and walk newer in pages of 20: those 50, each once, and no old row. A row stamped an hour ahead comes back without end, not with end = now */ }
  func TestContractSearchOrdersTiesByRecordNumber(t *testing.T) { /* 5 lines of one file, same timestamp, record numbers 1..5, inserted shuffled: Search returns 5..1, Context returns 1..5 */ }
  func TestContractSearchHostileValues(t *testing.T) { /* bodies and ids holding % _ ' \ ? {x:String} "; DROP TABLE logs" NUL newline: each is found by itself and only by itself, the table keeps its row count, and the reader's queries in system.query_log (the fixture's INSERT runs as the admin) show none of the values */ }
  func TestContractSearchTextCaseInsensitive(t *testing.T) { /* "error" finds "ERROR"; "ошибка" finds "ОШИБКА"; a body with invalid UTF-8 doesn't fail the query */ }
  func TestContractSearchReturnsLongAndBrokenBodies(t *testing.T) { /* a body of 3,000 two-byte characters, and a body and an attribute value with the bytes 0xFF 0xFE: Search, Search with full_records and Context return them and proto.Marshal accepts each response; the list body is the first 2,048 characters with body_truncated, the broken bytes are U+FFFD, and paging goes on past both rows */ }
  func TestContractSearchSteppedEqualsSingle(t *testing.T) { /* sparse and dense fixtures: the stepped read returns the rows one query over the whole range returns */ }
  func TestContractSourceFilter(t *testing.T) { /* a file source with rows under error.log and error.log.1, and a journald source with no log.file.path: filtering by each log_source_id returns that source's rows, all of them */ }
  func TestContractContextSameSourceAround(t *testing.T) { /* two sources with interleaved lines; context for a line next to a rotation returns its neighbours from both file names of its own source, none from the other, in time order (the fixture shares no timestamp across the rotation, where record numbers restart); the journald source works too */ }
  ```
- [ ] **Step 3: Run them**, from the repo root. `make gen && go test ./managed/services/logs/`. Expected: FAIL. Then, after `make -C qan-api2 start-clickhouse`: `PMM_OTEL_CONTRACT_CLICKHOUSE="clickhouse://default:clickhouse@127.0.0.1:19000/default" go test -count=1 -run '^TestContract' ./managed/services/logs/`. Expected: FAIL.
- [ ] **Step 4: Implement** the proto, the query builder, the cursor, the service, the pool, the registration and the workflow step.
- [ ] **Step 5: Run them again.** Same commands, then `make prepare-pr`. Expected: PASS, and the `otelcol.yml` run on the PR shows this package's `TestContract…` tests as run. Then run the api-test against a Feature Build; it turns `otel.collector_enabled` on and restores the settings in `t.Cleanup`:
  - search the server's own logs for the last 10 minutes, polling for up to 2 minutes, and get records with `node_name` and `log_source_id` set;
  - follow `older_cursor` once, then `newer_cursor` once, and get no row twice;
  - a Viewer gets 403;
  - a 32-day range gets 400.
- [ ] **Step 6: Commit.**
  ```bash
  git add api/logs api/Makefile managed api-tests/logs .github/workflows/otelcol.yml
  git commit -s -m "PMM-15722 Add LogsService search and context API"
  ```

### Task 2: `Histogram` and `Facets`

**Files:**
- Modify:
  - `api/logs/v1/logs.proto`
  - `managed/services/logs/query.go` and `service.go`, and their tests

**Interfaces:**
- **Histogram:**
  - `rpc Histogram(HistogramRequest{Filters filters = 1;}) returns (HistogramResponse{uint32 interval_seconds = 1; repeated HistogramBucket buckets = 2;})` at `POST /v1/logs:histogram`.
  - `message HistogramBucket { google.protobuf.Timestamp start = 1; map<string,uint64> counts = 2; }`. `counts` is keyed by the class's enum name. Buckets without rows are left out; the chart draws them as zero.
  - `func HistogramInterval(rangeDur time.Duration) time.Duration` returns the smallest of 1s, 5s, 10s, 30s, 1m, 5m, 10m, 30m, 1h, 3h, 6h, 12h and 24h that the range holds at most 119 times.
  - Buckets start at multiples of the interval in UTC, whatever the range's start (`toStartOfInterval` [I: `TestContractHistogram` checks it]), so there are at most 120, and the first and last count only rows inside the range.
- **Facets:**
  - `rpc Facets(FacetsRequest{Filters filters = 1;}) returns (FacetsResponse{repeated FacetValue nodes = 1; repeated FacetValue services = 2; repeated FacetValue apps = 3; repeated FacetValue sources = 4; repeated FacetValue severities = 5;})` at `POST /v1/logs:facets`.
  - `message FacetValue { string value = 1; string label = 2; uint64 count = 3; }`.
  - **`nodes`, `services` and `sources` come from inventory**, not from the data: one entry for every log source in `log_sources` (`models.FindLogSources`), for the node it is on, and for the service it belongs to. `value` is the id and `label` the name (for a source: its path or units, and its node's name). The list is not cut, so a source with few lines, or none yet, can still be picked.
  - `count` is the number of matching lines in the range, from one `GROUP BY` per dimension; an entry with no lines has 0. An id with lines in the range but no inventory entry (a removed source keeps its lines until retention), or a selected one, is listed with its id as the label.
  - `apps` comes from the data (`ServiceName`): the 50 values with the most lines, plus any selected value. `severities` is the seven classes, each `value` its enum name.
  - Each count applies every filter **except its own dimension**, the usual faceted-search rule, so a user can widen the selection.
  - Plan 06 cuts all five lists to the caller's allow-list.

- [ ] **Step 1: Write the failing tests.**
  - `TestHistogramInterval`: 15 minutes → 10s, 2 hours → 5m, 24 hours → 30m, 7 days → 3h.
  - `TestHistogramGroupsBySeverityClass`.
  - `TestFacetsIgnoreOwnDimension`: with `service_ids=[s1]`, the services count query has no `PmmServiceId IN`, and the apps query has it.
  - `TestFacetsListEverySourceOwner`: 300 services with a log source in inventory, and lines for 2 of them: `services` has 300 entries, 298 with count 0; an id with lines and no inventory row is a 301st, labelled with its id.
  - `TestFacetsAppsCappedAt50`.
  - `TestFacetsRunTwoQueriesAtATime`.
  - `TestContractHistogram` and `TestContractFacets` (`contract_test.go`): every query the two RPCs build runs on a real ClickHouse and returns the fixture's counts, with a file source, a rotated file and a journald source in it. The histogram's range starts and ends inside a bucket: bucket starts are multiples of the interval, and rows outside the range are not counted.
- [ ] **Step 2: Run them.** `make gen && go test ./managed/services/logs/ -run 'Histogram|Facets'`, and the contract run as in Task 1. Expected: FAIL.
- [ ] **Step 3: Implement** both RPCs.
- [ ] **Step 4: Run them again.** Same commands, then `make prepare-pr`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/logs managed/services/logs
  git commit -s -m "PMM-15722 Add log histogram and facets API"
  ```

### Task 2b: Measure the explorer's own queries

The capacity test (PMM-15592) sizes ingest. This task measures what the page itself asks of ClickHouse, before the UI is built on it.

**Files:**
- Create:
  - `managed/services/logs/testdata/bench_load.sql`: fills the logs table (the database is a parameter) with `INSERT … SELECT … FROM numbers(…)`: 100 million rows over 7 days, 200 nodes, 600 services, 1,000 log sources, bodies of about 200 bytes with one in a thousand at 8 KiB, and a 90/8/2 INFO/WARN/ERROR mix.
  - `managed/services/logs/bench_test.go`: `TestExplorerQueryCost`, skipped unless `PMM_OTEL_BENCH_CLICKHOUSE` is set (never in CI). It runs each query below through `Service` and prints, from `system.query_log`: duration, `read_rows`, `read_bytes` and peak memory.

**Interfaces:**
- **Queries measured**, each over 15 minutes, 24 hours and 7 days, unfiltered and filtered to one service:
  - a page open: the first page, the histogram and the facets, started together;
  - "Load older" from the tenth page;
  - a tail tick (the newest 60 seconds, no `end`), with a few rows and with 1,000;
  - `Context`;
  - a text search for a rare word;
  - `Search` with `full_records`;
  - two page opens at once.
- **Budget**, on the built-in ClickHouse 26.3 of a PMM Server with the documented minimum resources:
  - a page open over 15 minutes or 24 hours: every query under 2 s;
  - "Load older", a tail tick and `Context`: under 1 s;
  - a page open over 7 days: every query under 10 s;
  - nothing reaches `max_execution_time`.
- **Also recorded:**
  - `EXPLAIN indexes = 1` of the first page: whether partitions and the `minmax` index on `TimestampTime` prune it;
  - whether ClickHouse reads `Body` only for the rows it returns [I: lazy materialization], with the list query's cut body;
  - what the source count costs: it reads `ResourceAttributes` for every row in range;
  - whether a query whose HTTP request was aborted leaves `system.processes`.

- [ ] **Step 1: Load the table** on a development VM running a Feature Build of Tasks 1 and 2. First set `otel.logs_retention_days` to 30 and `otel.max_disk_gb` above the load's size, so the cleaner (plan 01, Task 10) drops nothing; after the load, check that `count()` is 100 million and that `GET /v1/otel/status` shows no pause. Then run `TestExplorerQueryCost`.
- [ ] **Step 2: Record the numbers**, and the VM's CPU, memory and disk, in the PR description and on PMM-15592.
- [ ] **Step 3: Act on a miss before Task 3 starts.** Each has one remedy:
  - the source count is over budget: plan 01's chain gains a migration with `PmmLogSourceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.log_source_id']`, and the builder uses it;
  - a 7-day page open is over budget: the page's quick ranges stop at 24 hours, and longer ranges are absolute only;
  - the first page is over budget: shorten the first step of the stepped read;
  - an aborted request keeps running: `Search`, `Histogram` and `Facets` cancel on the gateway's context, with a test;
  - any other query over budget: stop and report its numbers.
- [ ] **Step 4: Commit.**
  ```bash
  git add managed/services/logs
  git commit -s -m "PMM-15722 Measure the log explorer's queries"
  ```

### Task 3: Logs page, filters, and URL state

**Files:**
- Create, under `ui/apps/pmm/src/`:
  - `api/logs.ts`, `api/logs.utils.ts` (the wire-to-UI mappers), `api/logs.wire.test.tsx` and `api/__mocks__/logs.ts`
  - `types/logs.types.ts` (the `*Payload` wire shapes in snake_case, and the camelCase UI types)
  - `hooks/api/useLogs.ts`
  - `pages/logs/LogsExplorer.tsx`, `LogsExplorer.constants.ts`, `LogsExplorer.messages.ts`, `LogsExplorer.test.tsx`, and `LogsExplorer.utils.ts` with its test
  - `pages/logs/filters/LogsFilters.tsx` and `LogsFilters.test.tsx`
- Modify:
  - `ui/apps/pmm/src/router.tsx`: route `logs`, next to `rta` (:136)
  - `ui/apps/pmm/src/types/settings.types.ts`: `otel: OtelSettings` in `Settings`, unless plan 03, Task 1 has added it already; the page reads `collectorEnabled` from it
  - `ui/apps/pmm/src/contexts/navigation/navigation.constants.ts`: `NAV_LOGS`, next to `NAV_RTA` (:463), with url `${PMM_NEW_NAV_PATH}/logs`. Where the item is placed it gets the `<PreviewChip level="tech" />` badge (the pattern at `navigation.utils.tsx:370`) and is shown to Admins only.

**Interfaces:**
- **API module** (`api/logs.ts`): `searchLogs`, `getLogsHistogram`, `getLogsFacets` and `getLogContext`. Each takes an axios config for the `signal`, calls with `RAW_REQUEST` and `RAW_RESPONSE`, and returns the mapped UI type (Global Constraints, Wire format).
- **Hooks** (`hooks/api/useLogs.ts`):
  - `useLogsSearch(filters, { enabled })` is the app's first `useInfiniteQuery`, with key `['logs:search', filters]` and pages of 200:
    - `getNextPageParam` returns the last page's `olderCursor`, or `undefined` when it is empty;
    - `getPreviousPageParam` returns the first page's `newerCursor`;
    - `maxPages: 5`, so at most 1000 rows stay in memory;
    - `refetchOnWindowFocus: false`, so rows don't move under the reader.
  - `useLogsHistogram(filters)` with key `['logs:histogram', filters]`, and `useLogsFacets(filters)` with key `['logs:facets', filters]`.
  - `useLogsContext(ref)` with key `['logs:context', ref]`, enabled only while the details pane is open. `ref` is `{ eventId, timestamp }`, both strings as received.
  - A relative range stays relative in the key and is resolved to `start` and `end` inside the query function.
- **URL state.** The page calls `useTableUrlState({ paramPrefix: 'logs', sync: { sort: false, pagination: false } })` once. Every filter is a column filter of the lines table, and the text is its global filter:

  | Filter | Column id | URL parameter |
  |---|---|---|
  | time range | `timestamp` | `logs.f.timestamp=["now-15m","now"]` |
  | nodes | `nodeId` | `logs.f.nodeId=["…"]` |
  | services | `serviceId` | `logs.f.serviceId=["…"]` |
  | apps | `app` | `logs.f.app=["…"]` |
  | sources | `logSourceId` | `logs.f.logSourceId=["…"]` |
  | severities | `severity` | `logs.f.severity=["SEVERITY_ERROR"]` |
  | text | (global filter) | `logs.q=…` |

  - A time value is an ISO 8601 instant, `now`, or `now-<N><s|m|h|d>`. `parseTimeExpr` in `LogsExplorer.utils.ts` resolves it. A URL with no `timestamp` filter means the default range, `now-15m` to `now`: the page applies it when it reads the state. It is not a `defaults` entry, because the hook drops default filters as soon as the URL has any filter.
  - The filter bar reads `tableProps.state` and writes through `tableProps.onColumnFiltersChange` and `onGlobalFilterChange`, as Nodes' "PMM Server only" toggle does (`pages/inventory/nodes/Nodes.tsx:75-84`). The histogram, the facets and the table all read the same state.
  - `getLogsUrl({ serviceIds, nodeIds, from, to })` in `LogsExplorer.utils.ts` builds a link from `buildTableUrlParamKeys('logs')`, as `getFilteredTabUrl` does (`pages/inventory/Inventory.utils.ts:88-97`). It is the only code that writes these parameter names; Task 6's links use it.
- **Filter bar:**
  - quick ranges (15m, 1h, 6h, 24h, 7d) and an absolute range through two MUI X `DateTimePicker`s;
  - one MUI `Autocomplete` (multiple) each for nodes, services, apps and sources, with options and counts from `useLogsFacets` (the pattern in `pages/rta/components/services-autocomplete-input/ServicesAutocompleteInput.tsx`);
  - severity toggle chips, using peak-ui `Chip` with theme colours;
  - a text field. `useTableUrlState` already debounces its URL write by 300 ms; the query keys use the text debounced by the same 300 ms.
  - the tail control (Task 5).
- **States:**
  - OTEL turned off (`settings.otel.collectorEnabled` from `useSettings`): peak-ui `EmptyState` with `RealTimeDatabaseOffIllustration` and a link to `/settings/otel`;
  - no rows: the table's `EmptyState` with `NothingFoundIllustration`. With a service filter set it adds how that service's log is collected: `pmm-admin add … --collect-logs`, or Settings → OTEL → Log sources;
  - an API error: an MUI `Alert` with `error.response?.data?.message`, or the axios text when the answer has none. The logs calls set `disableNotifications` (as `api/advisors.ts:106`), so there is no second toast.

- [ ] **Step 1: Write the failing tests.**
  - `logs.wire.test.tsx`, following `pages/rta/overview/export/exportRtaQueriesToCsv.wire.test.tsx:64-73`: it sets `api.defaults.adapter` to return what the gateway puts on the wire, and reads through the hooks.
    - `keeps attribute keys as sent`: a `Context` response with `attributes: {"log.file.path": "/var/log/a.log", "http_status": "500"}` gives exactly those keys.
    - `keeps histogram class keys`: `counts: {"SEVERITY_ERROR": "3", "SEVERITY_INFO": "18446744073709551557"}` gives those two keys and numeric counts.
    - `maps snake_case fields`: `node_name`, `log_source_id`, `body_truncated`, `older_cursor` and `newer_cursor` arrive as `nodeName`, `logSourceId`, `bodyTruncated`, `olderCursor` and `newerCursor`.
    - `sends the request as the API names it`: the body the adapter receives has `service_ids`, `log_source_ids` and `full_records`, and the cursor and the `Context` timestamp (`2026-12-13T10:00:00.123456789Z`) character for character.
  - `LogsExplorer.utils.test.ts`: `parseTimeExpr` for `now`, `now-15m`, an ISO instant and a bad value; `getLogsUrl` gives `logs.f.serviceId=["s1"]`.
  - `reads filters from URL`, `writes filters to URL` (with `logs.f.*` and `logs.q`), and `a link with only a service filter opens the last 15 minutes`.
  - `facet options show counts`, and `lists a service with no lines`.
  - `shows disabled state`, `shows empty state`.
  - `debounces text search`.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/pages/logs src/api/logs.wire.test.tsx`. Expected: FAIL.
- [ ] **Step 3: Implement** the API module, the mappers, the hooks, the page shell, the filters, the route and the nav entry.
- [ ] **Step 4: Run them again.** Same command, then `cd ui && make format-check lint check-types test`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add ui/apps/pmm/src
  git commit -s -m "PMM-15722 Add the Logs page with filters"
  ```

### Task 4: Histogram, log table, details pane

**Files:**
- Create:
  - `ui/apps/pmm/src/pages/logs/histogram/LogsHistogram.tsx` and its test
  - `ui/apps/pmm/src/pages/logs/table/LogsTable.tsx`, `LogsTable.constants.tsx` and their test
  - `ui/apps/pmm/src/pages/logs/details-pane/LogDetailsPane.tsx` and its test
- Modify:
  - `ui/apps/pmm/src/pages/inventory/Inventory.utils.ts`: `getServiceDashboardUrl` and `getServiceQanUrl` (:99-117) take `Pick<ManagedService, 'serviceType' | 'serviceName'>`, so a log record can call them.

**Interfaces:**
- **Histogram:**
  - a stacked `BarChart` from `@mui/x-charts`, which the app already depends on (`ui/apps/pmm/package.json:29`); peak-ui has no stacked bar chart (D51);
  - one series per severity class, each with its `color` set from the severity tokens: the theme's default series colours are the categorical `palette.charts` ones (peak-ui `llms.txt`, Charts);
  - clicking a bar sets the `timestamp` filter to that bucket, cut to the current range;
  - a tooltip shows the counts.
- **Table:**
  - peak-ui `Table` with `tableName="logs"`, `{...tableProps}` from the page's `useTableUrlState`, `manualFiltering`, and sorting and pagination turned off: the order is fixed, and the API pages by cursor and has no row count;
  - `enableColumnFilters={false}` and `enableGlobalFilter={false}`: otherwise the URL hook opens the table's own filter row and search box whenever the URL has a filter (`usePerconaTableUrlState.ts:129-132`);
  - `data` is the infinite query's pages flattened, newest first;
  - columns: time (with milliseconds), severity `Chip`, node, service or app, source, and message (one line, ellipsis);
  - a "Load older" button under the rows calls `fetchNextPage` and is disabled without `hasNextPage`; once `maxPages` has dropped the newest pages, a "Load newer" button above the rows calls `fetchPreviousPage`.
- **Details pane:**
  - peak-ui `DetailsPane`, with `useDetailsPaneNavigation` over the loaded rows for next and previous, as `pages/alerting/status/AlertsPage.tsx:69-74` does;
  - it loads the record with `useLogsContext`: the whole body in a `CodeBlock` with `wrap` and `copyable`, and a table of `attributes` and `resource_attributes` with their keys as sent;
  - "Original timestamp", for a record with the attribute `pmm.original_timestamp` (Unix nanoseconds in a string; D49);
  - a "Surrounding lines" tab with `before` and `after` from the same call;
  - links:
    - "Open service dashboard": `getServiceDashboardUrl` with the record's `serviceType` and `serviceName`, plus `from` and `to` 5 minutes around the line;
    - "Open QAN for this service and time": `getServiceQanUrl`, with the same `from` and `to`;
    - "View trace", hidden until plan 05.

- [ ] **Step 1: Write the failing tests.**
  - `histogram click narrows time range`, and `histogram draws missing buckets as zero, each class in its colour`.
  - `times follow the user's time zone`: in `Asia/Tokyo`, a row at `15:30:00Z` shows 00:30 in the table and on the histogram's axis.
  - `table has no filter row of its own`, with `logs.f.severity` in the URL.
  - `renders truncated body in table and full body in pane`, and `pane shows the original timestamp`.
  - `severity chip colour by class`.
  - `pane next/previous walks loaded rows`.
  - `context loads when pane opens`, with the request's timestamp equal to the row's string.
  - `load older appends a page`, and `load older is disabled at the end`.
  - `QAN link carries service and range`, and `no dashboard link for a record without a service`.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/pages/logs`. Expected: FAIL. [I: that `BarChart` 9 stacks series sharing a `stack` id and reports the clicked bar; if not, use its axis click.]
- [ ] **Step 3: Implement** the histogram, the table and the details pane.
- [ ] **Step 4: Run them again.** Same command, then `cd ui && make format-check lint check-types test`. Expected: PASS. Then on a Feature Build, run `pmm-qa:ui-evidence` to capture screenshots of the page in light and dark mode for the PR.
- [ ] **Step 5: Commit.**
  ```bash
  git add ui/apps/pmm
  git commit -s -m "PMM-15722 Add log histogram, table and details pane"
  ```

### Task 5: Live tail and export

**Files:**
- Create:
  - `ui/apps/pmm/src/pages/logs/export/exportLogs.ts` and its test, following `pages/rta/overview/export/exportRtaQueriesToCsv.ts`
  - `ui/apps/pmm/src/hooks/api/useLogs.test.tsx`
- Modify:
  - `ui/apps/pmm/src/hooks/api/useLogs.ts`: `useLogsTail`
  - `ui/apps/pmm/src/pages/rta/overview/auto-refresh-select/AutoRefreshSelect.tsx`: an optional `options` prop; it defaults to `REFRESH_INTERVAL_OPTIONS`, so RTA is unchanged
  - `ui/apps/pmm/src/pages/logs/LogsExplorer.tsx`, `LogsExplorer.constants.ts` and `filters/LogsFilters.tsx`

The API needs no change: Task 1's `Search` without `end` serves the tail, and `full_records` the export.

**Interfaces:**
- **Live tail** (D53): `useLogsTail(filters, shown, { intervalMs, enabled })` keeps a buffer of its own. While it is on, the table shows the buffer, then the rows of `shown` (the rows of `useLogsSearch`) that are not in it, cut to 1,000 rows.
  - A tick is its own request (query key `['logs:tail', filters]`), not a page of `useLogsSearch`, so it never cancels a "Load older" in flight: `searchLogs` with `start` 60 seconds before the newest row shown (the range's start while there is none), no `end`, no cursor and `limit: 1000`.
  - The new buffer is the response, then the old buffer's rows it lacks, by `eventId`. A response under 1,000 rows holds its whole window, so those rows are all older and the browser sorts nothing; a line from a slower source lands inside the window and appears in its place.
  - A response of 1,000 rows without the row that was newest means lines were skipped: the tail shows "About N lines skipped", with a link that opens the skipped range in the table with the tail off. N is the sum of one `Histogram` call over that range.
  - It stops while `document.visibilityState === 'hidden'`, and while the details pane is open (as `RealtimeOverview.tsx:146-160` pauses its refresh).
  - It can be on only while the range ends at `now`; an absolute range turns it off.
  - The control is `AutoRefreshSelect` with the intervals 5 s, 10 s, 30 s and 1 m, default 5 s: the server collector stores records in batches of 5 s (roadmap, Limits), so a faster poll shows nothing sooner. While the tail is on, the histogram and the facets refetch every 30 s, or at the tail's interval when that is longer.
  - A line that arrives more than 60 seconds behind the newest one shown (a node that was offline, a retried batch; D31) is not added to the tail; it is there after a reload. The tail's help text says so.
- **Export:** `exportLogs(filters, rows, format: 'csv' | 'ndjson')`, where `rows` is what the table shows (at most 1,000).
  - It reads the span of those rows again, a second wider at each end, with the other filters, `full_records` and 200 rows per request, following `older_cursor`, and keeps the records whose `event_id` the table shows. So the file holds the lines shown, with whole bodies and every attribute, and its toast names the number of lines and their time span.
  - CSV goes through `toCsvValue` and `downloadCsv` (`ui/apps/pmm/src/utils/csv.utils.ts:19-71`), which neutralise cells that start with `=`, `+`, `-`, `@`, a tab or a carriage return. Column names are the API's field names; each attribute is a column named by its key as sent, through `sanitizeCsvCell` (:9-15), because `downloadCsv` neutralises cells, not headers.
  - NDJSON writes one record per line, as the API sent it.

- [ ] **Step 1: Write the failing tests.**
  - `live tail keeps its rows through empty ticks`: ten ticks that return only rows already shown leave the table as it was.
  - `live tail shows a late row once`: the tick asks for `start` 60 s before the newest row shown, with no `end` and no cursor; its response adds a row 10 s below the newest. The table shows that row where the response has it, and no row twice.
  - `live tail caps rows`: four ticks of 300 new rows leave 1,000 rows, newest first.
  - `a tick leaves load older alone`: a tick runs while a "Load older" is pending; that request's `signal` is not aborted, and its page is appended.
  - `live tail reports skipped lines`: a tick returns 1,000 rows without the row that was newest; the notice shows the histogram's count, and the link holds the skipped range.
  - `pauses when hidden`, and `pauses while the pane is open`.
  - `absolute range disables live tail`.
  - `refetches histogram at most every 30 s while tailing`.
  - `export reads full records`: every request has `full_records: true` and `limit: 200`, and the file holds a 10,000-character body whole.
  - `export holds the rows shown`: the span's answer has a row the table doesn't show; the file leaves it out.
  - `csv neutralises formula cells`: bodies and attribute keys starting with `=`, `+`, `-` and `@` are prefixed, and quotes and newlines are escaped.
  - `AutoRefreshSelect` keeps its five RTA options without the prop.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/pages/logs src/hooks/api src/pages/rta/overview/auto-refresh-select`. Expected: FAIL.
- [ ] **Step 3: Implement** the live tail and the export.
- [ ] **Step 4: Run them again.** Same command, then `cd ui && make format-check lint check-types test`. Expected: PASS. Then on a Feature Build, leave the tail on for 10 minutes on the server's own logs and compare its lines with a fresh search of the same range: no gap.
- [ ] **Step 5: Commit.**
  ```bash
  git add ui/apps/pmm/src
  git commit -s -m "PMM-15722 Add live tail and export to Logs"
  ```

### Task 6: Links into the explorer

A dashboard runs inside the Grafana iframe, so a plain link to `/pmm-ui/logs` would load the PMM UI inside that frame. The link goes to `/graph/logs` instead: PMM UI serves that path itself and redirects to the native page, as it does for Inventory (`ui/AGENTS.md`, Routing).

**Files:**
- Create:
  - `ui/apps/pmm/src/components/redirect/LogsRedirect.tsx` and its test, following `InventoryRedirect.tsx`
  - `dashboards/misc/test_logs_links.py` (`unittest`)
- Modify:
  - `ui/apps/pmm/src/router.tsx`: a fallback route `graph/logs` with `<LogsRedirect />`, next to `graph/inventory/*` (:284)
  - `ui/apps/pmm/src/contexts/grafana/grafana.utils.ts`: `'/graph/logs'` in `MIGRATED_GRAFANA_PATHS` (:13-19), so the iframe stays hidden
  - `ui/apps/pmm/src/pages/inventory/Inventory.utils.ts`: `getServiceLogsUrl`, built on `getLogsUrl` (Task 3)
  - `ui/apps/pmm/src/pages/inventory/services/Services.tsx`: a "Logs" item in `renderRowActionMenuItems` (:137-189), next to the dashboard and QAN items; `Services.messages.ts` and `Services.test.tsx`
  - the service summary dashboards `dashboards/dashboards/MySQL/MySQL_Instance_Summary.json`, `PostgreSQL/PostgreSQL_Instance_Summary.json` and `MongoDB/MongoDB_Instance_Summary.json`, and `OS/Node_Summary.json`: a link "Logs" to `/graph/logs?service_id=${service_id}&from=${__from:date:iso}&to=${__to:date:iso}`, or `node_id=${node_id}` from Node Summary. All four have those variables.

**Interfaces:**
- `LogsRedirect` reads `service_id`, `node_id`, `from` and `to` and navigates, with `replace`, to `getLogsUrl({ serviceIds, nodeIds, from, to })`. The dashboards know only these four names; the explorer's own parameter names stay in `getLogsUrl`.
- The Inventory "Logs" item is shown to Admins while OTEL is on (`settings.otel.collectorEnabled`). A service with no lines opens the explorer's empty state, which says how to collect its log (Task 3).
- Inventory is native (`ui/apps/pmm/src/pages/inventory/`), so nothing changes in percona/grafana.

- [ ] **Step 1: Check the link mechanism** [I] on a development VM, before editing four dashboards: add the link to the MySQL summary by hand and click it. Expected: Grafana routes it through its history, pmm-compat relays the change (`ui/apps/pmm-compat/src/compat.ts:144-165`), and PMM UI lands on `/pmm-ui/graph/logs?…`. If Grafana loads the URL inside the iframe instead, the links are `/pmm-ui/graph/logs?…` with `"targetBlank": true`, and the test below asserts that form.
- [ ] **Step 2: Write the failing checks.**
  - `test_logs_links.py`: each of the four dashboards has a link whose URL starts with `/graph/logs?`, with `service_id=${service_id}` (Node Summary: `node_id=${node_id}`) and both time macros. Run `python3 -m unittest discover -s dashboards/misc -p 'test_*.py'`. CI runs it whenever a PR changes a dashboard (`.github/workflows/dashboards.yml:127-128,167-169`).
  - `LogsRedirect.test.tsx`: `/graph/logs?service_id=s1&from=2026-12-13T10:00:00.000Z&to=2026-12-13T11:00:00.000Z` lands on the URL `getLogsUrl` gives for the same values; `/graph/logs` alone lands on `/logs`.
  - `grafana.utils` test: `isMigratedPage('/graph/logs')` is true.
  - `Services.test.tsx`: the "Logs" item links to `getServiceLogsUrl(service)`, and is absent while OTEL is off.

  Expected: FAIL.
- [ ] **Step 3: Implement** the redirect, the route, the Inventory item and the dashboard links, and run `cleanup-dash.py` on each changed dashboard.
- [ ] **Step 4: Run the checks again.** The unittest, `cleanup-dash.py --check-only` on every changed dashboard, `cd ui/apps/pmm && pnpm exec vitest run src/components/redirect src/pages/inventory src/contexts/grafana`, then `cd ui && make format-check lint check-types test`. Expected: PASS.
- [ ] **Step 5: Prove the links on a Feature Build.** With `pmm-qa:ui-evidence`, record a click on "Logs" in the MySQL summary and in Node Summary, and on the Inventory row action. Each must open the explorer outside the iframe, filtered to that service or node and, from a dashboard, to its time range. This recording is the check that the links work; the unittest only guards the JSON.
- [ ] **Step 6: Commit.** `git commit -s -m "PMM-15722 Link dashboards and Inventory to Logs"`.

### Task 6b: Documentation and release note

These land in the same PRs as the code they describe (D36): each PR of Tasks 3–6 adds its part.

**Files:**
- Create: `documentation/docs/use/logs/explore-logs.md`, in the "Logs & traces (OpenTelemetry)" section, marked Technical Preview
- Modify: `documentation/mkdocs-base.yml` (nav), `documentation/docs/release-notes/next.md`

**Interfaces:**
- The page covers, following `documentation/AGENTS.md`:
  - who can open Logs (Admins), and what the page shows while OTEL is off;
  - the filters, the time range and the shareable URL;
  - the histogram, the details pane and surrounding lines;
  - live tail: its intervals, the 1000-line window, the skipped-lines notice, and that a line arriving more than 60 seconds late is shown after a reload (D53);
  - export: the formats, and the 1000-line limit;
  - the links from service dashboards and Inventory.
- `next.md` gets one entry under `## 📈 Improvements`, opening with `[PMM-15722](https://perconadev.atlassian.net/browse/PMM-15722):` and linking to `../use/logs/explore-logs.md`.

- [ ] **Step 1: Write the page and the entry** with the PR whose behaviour they describe.
- [ ] **Step 2: Build the preview** with `make doc-build-preview` and read the rendered page. CI runs `linkspector` on it.
- [ ] **Step 3: Commit** with that PR: `git commit -s -m "PMM-15722 Document the Logs explorer"`.

### Task 7: Patterns (after 3.13.0, D27)

This task ships in the release after 3.13.0. The `PatternHash` column it reads ships in 3.13.0 (plan 01, Task 3).

**Files:**
- Modify:
  - `api/logs/v1/logs.proto`
  - `managed/services/logs/query.go` and `service.go`, and their tests
  - `ui/apps/pmm/src/api/logs.ts`, `logs.utils.ts`, `logs.wire.test.tsx`, `ui/apps/pmm/src/types/logs.types.ts`, `ui/apps/pmm/src/hooks/api/useLogs.ts`
  - `ui/apps/pmm/src/pages/logs/LogsExplorer.tsx`, `LogsExplorer.utils.ts` and `table/LogsTable.constants.tsx`
  - `documentation/docs/use/logs/explore-logs.md` and `documentation/docs/release-notes/next.md`
- Create:
  - `ui/apps/pmm/src/pages/logs/patterns/LogPatterns.tsx` and its test

**Interfaces:**
- Consumes the logs table's `PatternHash` column and `logpatterns.Expr` (plan 01, Task 3; D27).
- **Proto** (additive to Task 1's messages):
  - `Filters`: `uint64 pattern_hash = 9; repeated uint64 exclude_pattern_hashes = 10;`. `BuildSearchQuery` and every other query apply them as `PatternHash = {pattern_hash:UInt64}` and `PatternHash NOT IN {exclude_pattern_hashes:Array(UInt64)}`.
  - `message LogPattern { string pattern = 1; uint64 pattern_hash = 2; uint64 count = 3; uint64 previous_count = 4; bool is_new = 5; Severity max_severity = 6; google.protobuf.Timestamp first_seen = 7; google.protobuf.Timestamp last_seen = 8; string sample = 9; }`
  - `rpc Patterns(PatternsRequest{Filters filters = 1; uint32 limit = 2;}) returns (PatternsResponse{repeated LogPattern patterns = 1;})` at `POST /v1/logs:patterns`. `limit` defaults to 50 and is capped at 200. Rows are ordered by `count`, highest first.
- **Semantics:**
  - Lines are grouped by the stored `PatternHash`. `pattern` is `logpatterns.Expr` applied, in ClickHouse, to one sample `Body` per group, so only returned groups are masked. `sample` is cut to 2,048 characters.
  - `previous_count` covers the window of the same length just before `start`.
  - `is_new` is `previous_count == 0` while the previous window has rows for the same filters, so a source added in this window doesn't mark everything new.
- **UI:**
  - a Lines | Patterns toggle on `/logs`. The view is page state, not table state, so it is its own URL parameter, `view=patterns`;
  - the Patterns table is a peak-ui `Table` with `tableName="logs-patterns"` and its own `useTableUrlState({ paramPrefix: 'patterns' })`. Its columns: the pattern, the count, the change against the previous window, a "New" `Chip`, and the max-severity `Chip`. Query key `['logs:patterns', filters]`;
  - the pattern filters are column filters of the lines table, on two hidden columns: `patternHash` (`logs.f.patternHash`) and `excludedPatternHashes` (`logs.f.excludedPatternHashes`), written through `tableProps.onColumnFiltersChange` (`ui/AGENTS.md`, Toolbar toggles). `getLogsUrl` gains both;
  - a row click switches to Lines with `patternHash` set;
  - a row action "Hide" adds the pattern to `excludedPatternHashes`.
  - `pattern_hash` and `exclude_pattern_hashes` are `uint64`. grpc-gateway sends them as JSON strings, and most `cityHash64` values exceed 2⁵³, so the mapper leaves them as strings and the UI keeps them as strings everywhere (types, URL, query keys). `count` and `previous_count` become numbers.

- [ ] **Step 1: Write the failing tests.**
  - `TestPatternsQueryGroupsByStoredHash`: the SQL groups by `PatternHash`, and `logpatterns.Expr` appears only around the sample column.
  - `TestPatternsIsNewNeedsPreviousRows`: no rows in the previous window gives `is_new = false`; rows there but none of this pattern gives `true`.
  - `TestSearchExcludesPatternHashes`: `exclude_pattern_hashes = [1, 2]` gives `PatternHash NOT IN {exclude_pattern_hashes:Array(UInt64)}` with both values in the argument.
  - `TestContractPatterns` (`contract_test.go`): the query runs on a real ClickHouse, groups the fixture's lines, and a hash of `18446744073709551557` passes through the filter.
  - `logs.wire.test.tsx`: `keeps pattern hashes as strings`: `"pattern_hash": "18446744073709551557"` on the wire is that string in the UI type and in the next request.
  - Vitest: `row click filters lines by pattern`, `hide adds the hash to logs.f.excludedPatternHashes`, and the hash survives the round trip through the table, the URL and the next request unchanged.
- [ ] **Step 2: Run them.** `make gen && cd managed && go test ./services/logs/ -run 'Pattern'`, the contract run as in Task 1, and `cd ui/apps/pmm && pnpm exec vitest run src/pages/logs src/api/logs.wire.test.tsx`. Expected: FAIL.
- [ ] **Step 3: Implement** the RPC, the filters, the Patterns view, and the docs page's Patterns section with its `next.md` entry.
- [ ] **Step 4: Run them again.** Same commands, then `make prepare-pr` and `cd ui && make format-check lint check-types test`. Expected: PASS. Then on a Feature Build, check that the server's own logs group into patterns and that "Hide" removes their lines from Lines.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/logs managed/services/logs ui/apps/pmm/src documentation
  git commit -s -m "PMM-15722 Group log lines into patterns"
  ```

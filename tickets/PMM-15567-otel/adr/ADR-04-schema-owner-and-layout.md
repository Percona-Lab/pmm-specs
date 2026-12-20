# ADR-04: Schema owner and table layout

- Status: Proposed. The schema owner was decided on 2026-09-24. The sort key and the `service.name` value for database sources were chosen on 2026-10-10, and wait for architect confirmation. Revised on 2026-12-13: the reading-order column, the database name and the create-database step (D43, D46). Revised on 2026-12-18 (D56): PMM's own column set, `EventId` as `UInt64`, a source column, a text index in place of the time index, and `index_granularity = 2048`.
- Date: 2026-10-10, revised 2026-11-10, 2026-12-13, 2026-12-14 and 2026-12-18
- Tickets: PMM-15567, PMM-15590, PMM-15571

## Context

- **Who creates the schema.** The upstream ClickHouse exporter can create its own tables (`create_schema: true`), but then nothing versions them, makes them cluster-aware, or migrates them. QAN's schema is owned by qan-api2's versioned migrations, which handle `Replicated` engines on clusters.
- **Sort key.** A table's sort key can't change after the first release.
- **Column naming.** The exporter fills its `ServiceName` column from `service.name`, which ADR-02 defines as the application, not the PMM service.
- **Migration chain.** qan-api2 migrations are bound to one database (`pmm`) with one `schema_migrations` table.

## Options

**Owner:**
1. exporter `create_schema`;
2. pmm-managed;
3. qan-api2 migrations.

**Sort key:**
1. the upstream key, `(ServiceName, TimestampTime)`;
2. time first;
3. PMM node and service first.

## Decision

- **Owner:** qan-api2 owns the `otel` schema, in a separate embedded migration chain (`qan-api2/migrations/otel/sql/`) with its own migrations table, `otel_schema_migrations`. The collector runs with `create_schema: false`.
- **Database** (decided on 2026-12-13, D46): its name comes from `PMM_CLICKHOUSE_OTEL_DATABASE`, default `otel`. qan-api2 creates it the way it creates the QAN database on a cluster today, reusing the UUID the other nodes have. A failure of this chain is reported in the OTEL status and never stops qan-api2.
- **Columns** (revised on 2026-12-18, D56): PMM's own column set, written out in the migration: the columns the pinned exporter (v0.167.0) inserts, with `TimestampTime DateTime DEFAULT toDateTime(Timestamp)` as PMM's own column, since upstream removed it in v0.151. Plus three materialized columns:
  - `PmmNodeId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.node_id']`
  - `PmmServiceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.service_id']`
  - `PmmLogSourceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.log_source_id']`, for the source filter and facet. Added later, it would be computed from the map on every read of older parts for a whole retention.
- **Layout:** `PARTITION BY toDate(TimestampTime)`, `ORDER BY (PmmNodeId, PmmServiceId, ServiceName, TimestampTime)`, `index_granularity = 2048`. There is no table TTL (ADR-05).
- **`service.name` for database sources:** the server program (`mysqld`, `postgres`, `mongod`).
- **Indexes** (revised on 2026-12-18, D56): `INDEX idx_trace_id TraceId TYPE bloom_filter(0.001) GRANULARITY 1` and `INDEX idx_body lowerUTF8(Body) TYPE ngrambf_v1(4, 65536, 2, 0) GRANULARITY 16`, one filter per 32,768 rows as in the review's measurement, which the explorer's text search uses through `lowerUTF8(Body) LIKE`. No `minmax` index on `TimestampTime`: the review of 2026-12-18 measured that the sort key's last column already prunes a query across all nodes by time, and that the index adds nothing. The smaller granule is what bounds such a query: in the review's 20M synthetic rows over one day, a 15-minute page read 2.81M rows at 8,192 and 1.83M at 2,048. Plan 08, Task 2b measures it again after `OPTIMIZE … FINAL`.
- **Stable paging** (decided on 2026-11-09, type revised on 2026-12-18, D56): `otel.logs` gets `EventId UInt64 DEFAULT rand64()`, outside the sort key. A random UUID doesn't compress and took 31 % of the table on disk. ClickHouse doesn't order rows with equal timestamps the same way from one query to the next, so the explorer needs a unique last key.
- **Reading order** (decided on 2026-12-13, D43): `otel.logs` gets `RecordNumber UInt64 MATERIALIZED toUInt64OrZero(LogAttributes['log.file.record_number']) CODEC(Delta(8), ZSTD(1))`, outside the sort key. `file_log` numbers the lines it reads from a file, from 1 where collection of that file began and again after a rotation [I]. A random `EventId` alone would shuffle lines that share a timestamp, which is common in formats with one-second or one-millisecond resolution. The explorer orders and pages on `(Timestamp, RecordNumber, EventId)`.
- **Patterns** (D27, decided on 2026-11-05):
  - `otel.logs` gets `PatternHash UInt64 MATERIALIZED cityHash64(<masked Body>) CODEC(ZSTD(1))`. It is not in the sort key.
  - The masking rules live in one Go package, `utils/logpatterns`. The otel migration writes the expression out literally, and a qan-api2 test fails when the newest migration's expression differs from the package's. pmm-managed uses the same package to mask the sample line it shows for each pattern.
  - Changing the rules means a new migration with `ALTER TABLE otel.logs MODIFY COLUMN PatternHash …`, never `MATERIALIZE COLUMN`: existing rows keep their old hash until retention drops them.

## Consequences

- The exporter inserts named columns, so PMM's extra columns don't break it; the contract test proves it at the pinned version.
- Filtering by PMM node and service, the common case and the shape LBAC needs (ADR-18), reads only the matching ranges.
- A query across all nodes and services, which is how the explorer opens, is bounded by daily partitions and by the sort key's last column, at a granule of 2,048 rows. The capacity test (PMM-15592) measures the explorer's opening queries, and plan 08, Task 2b measures the explorer's own queries against a budget.
- Filtering by source reads `PmmLogSourceId`, not the `ResourceAttributes` map.
- A text search reads only the granules whose n-grams match; it is a literal, case-insensitive substring match.
- A CI contract test runs the pinned collector against the migrated schema, so a collector upgrade can't break inserts unnoticed.
- `PatternHash` costs about a dozen regex replacements per inserted row. The capacity test (PMM-15592) measures it.
- `EventId` costs 8 bytes per row before compression, and `RecordNumber` little after its delta codec.
- Lines that share a timestamp are read in file order within one file. Across files and for journald, which has microsecond timestamps, the order of such lines is stable but arbitrary.
- Two PMM Servers can share one ClickHouse when each sets its own database name.
- After a change of the masking rules, one pattern can appear twice, under its old and new hash, until retention drops the old rows.

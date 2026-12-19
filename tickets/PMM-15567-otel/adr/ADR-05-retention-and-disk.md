# ADR-05: Retention, size cap and disk watermark

- Status: Proposed. This was left open on 2026-09-24; the option below was chosen on 2026-10-10. Revised on 2026-12-13 for a shared disk and for record timestamps (D42), on 2026-12-14 (D49), and on 2026-12-18 (D55): the cap no longer pauses ingest or cuts into the last three days, and old records are dropped, not re-stamped.
- Date: 2026-10-10
- Tickets: PMM-15567, PMM-15590, PMM-15571, PMM-15594

## Context

- OTEL can be on for every ClickHouse profile, including the 8 GB one (ADR-12; in the first release for new installs only, ADR-25), and logs share ClickHouse's disk with QAN.
- A changed retention must apply to data already stored.
- A size cap and a disk watermark must stop logs from starving QAN.
- QAN drops daily partitions in qan-api2, on every replica. That is harmless only because a time-based drop is idempotent; a cap or watermark drop is not.
- There is no disk-space logic for ClickHouse yet.
- The ClickHouse volume is usually `/srv`, which VictoriaMetrics, PostgreSQL and QAN share. Dropping logs can't free a disk that other data filled.
- Partitions follow each record's own timestamp, which a parser reads from the log line and can get wrong.

## Options

1. **`ALTER TABLE … MODIFY TTL`** for retention. Changing it either rewrites parts or leaves existing parts on their old TTL until they merge. A separate job is still needed for the cap and the watermark.
2. **A daily partition drop for retention, cap and watermark,** in one job.

## Decision

Option 2. A leader-only job in pmm-managed runs every 2 minutes (revised on 2026-11-09 from 10, because a burst can fill much of a disk in 10 minutes; the queries are cheap). On a ClickHouse cluster it reads disk and part sizes from every replica and acts on the fullest:
1. It drops each `otel` partition older than its signal's retention, or dated more than one day ahead: `logs_retention_days` for `logs`, and `traces_retention_days` for the trace tables (`traces` and its helpers, Phase 2). Each table's signal comes from an explicit list in pmm-managed, not from its name.
2. While `otel` uses more than `max_disk_gb`, it drops the oldest remaining partition. It never drops a partition of the last three days, today included. If those alone exceed the cap, it raises an alert and ingest goes on (D55).
3. While the ClickHouse volume is used above `disk_watermark_percent` (default 80), it drops the oldest remaining partition, but only if dropping every partition except today's would bring the volume under 90 % of the watermark. If it would not, the disk is full of other data: it drops nothing.
4. If the watermark is still broken, it pauses ingest: it stops `otel-collector` on every replica and raises an alert whose reason says that the disk is full of other data, or that logs over `max_disk_gb` fill it. Node collectors buffer in their disk queues. The cap alone never pauses.
5. While ingest is paused it drops the oldest partitions down to 90 % of the watermark, as soon as partitions older than today's exist. It resumes ingest once the disk is under 90 % of the watermark, or when the watermark was raised: raising it clears the pause, and the next pass pauses again if usage is still over it.

Details that keep the job correct (D42):
- Space a drop hasn't freed yet is not counted again: the job subtracts the inactive parts of partitions that have no active part left [I].
- Its drop and truncate statements lift ClickHouse's 50 GB drop limit for themselves [I].
- An unreachable replica is skipped, and the pass runs on the others [I]. A pass that gets no disk numbers does nothing and reports it.
- "Today" is ClickHouse's date, and the disk is the one the table's storage policy uses.

**Timestamps.** A record with no timestamp gets the time the node read it. Before storing, the server collector then drops a record older than the logs retention and counts it, and replaces a timestamp more than one day ahead with the time it received the record, keeping the original in the attribute `pmm.original_timestamp` (D55). The `otel_writer` profile also raises `max_partitions_per_insert_block`, so a retention above about 100 days can't make an insert fail for good.

QAN tables are never touched.

## Consequences

- One mechanism covers all three limits, and a retention change takes effect on the next pass, with no part rewrites.
- Retention granularity is one day.
- A flood never pauses ingest on its own and never makes the cap erase the last three days: the cap raises an alert, and only a disk above the watermark pauses ingest. The watermark still drops any day before today when the disk is full. Clients keep the data in their queues meanwhile, up to 1 GiB each by default.
- A node's backlog older than the retention when it arrives is dropped and counted, like stored data of that age.
- A disk filled by metrics or QAN pauses log ingest and keeps the stored logs. Ingest resumes when the disk has room again.
- Every partition lies inside the retention window, so one insert can't span more partitions than ClickHouse allows, and no partition stays dated more than one day ahead. A line dated in the future is filed under the time the server received it; one older than the retention is dropped.
- The cap and watermark defaults come from the capacity test (PMM-15592).

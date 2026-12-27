# ADR-05: Retention and size cap

- Status: Proposed. This was left open on 2026-09-24; the option below was chosen on 2026-10-10. Revised on 2026-12-13 for a shared disk and for record timestamps (D42), on 2026-12-14 (D49), on 2026-12-18 (D55): old records are dropped, not re-stamped, and on 2026-12-20 (D69): the disk watermark, the ingest pause and the three-day floor were removed for the 3.14.0 Technical Preview, leaving retention and a size cap that alerts. Revised on 2026-12-23: the disk watermark is back and the cap defaults to 100 GB (D83, D84, ADR-29).
- Date: 2026-10-10
- Tickets: PMM-15567, PMM-15590, PMM-15571, PMM-15594

## Context

- OTEL can be on for every ClickHouse profile, including the 8 GB one (ADR-12, ADR-29), and logs share ClickHouse's disk with QAN.
- A changed retention must apply to data already stored.
- A size cap must keep logs to a bounded share of the disk QAN uses.
- QAN drops daily partitions in qan-api2, on every replica. That is harmless only because a time-based drop is idempotent; a cap drop is not.
- There is no size logic for ClickHouse yet.
- The ClickHouse volume is usually `/srv`, which VictoriaMetrics, PostgreSQL and QAN share. Dropping logs can't free a disk that other data filled.
- Partitions follow each record's own timestamp, which a parser reads from the log line and can get wrong.

## Options

1. **`ALTER TABLE … MODIFY TTL`** for retention. Changing it either rewrites parts or leaves existing parts on their old TTL until they merge. A separate job is still needed for the cap.
2. **A daily partition drop for retention and the cap,** in one job.

## Decision

Option 2. A leader-only job in pmm-managed runs every 2 minutes (revised on 2026-11-09 from 10, because a burst can fill much of a disk in 10 minutes; the queries are cheap). On a ClickHouse cluster it reads part sizes from every replica and takes, for each partition, the largest size any replica reports: The same job pauses log ingest when the volume is 80% full, while the switch in Settings is on (D84). While paused, and only when logs are a large share of what fills the volume, it deletes the oldest log days, never today's, so that ingest resumes (D101). The job does nothing while this server's OTEL is off (D94).
1. It drops each `otel` partition older than its signal's retention, or dated more than one day ahead: `logs_retention_days` for `logs`, and `traces_retention_days` for the trace tables (`traces` and its helpers, Phase 2). Each table's signal comes from an explicit list in pmm-managed, not from its name.
2. While `otel` uses more than `max_disk_gb`, it drops the oldest remaining partition dated before today; today's is never dropped. If today's partition, with tomorrow's if a clock runs ahead, still exceeds the cap, it raises an alert and ingest goes on (D69).

Details that keep the job correct (D69):
- Only active parts are counted, so a partition already dropped is not counted again [I].
- Its drop and truncate statements lift ClickHouse's 50 GB drop limit for themselves [I].
- An unreachable replica is skipped, and the pass runs on the others [I].
- "Today" is ClickHouse's date.

**Timestamps.** A record with no timestamp gets the time the node read it. Before storing, the server collector then drops a record older than the logs retention and counts it, and replaces a timestamp more than one day ahead with the time it received the record, keeping the original in the attribute `pmm.original_timestamp` (D55). The `otel_writer` profile also raises `max_partitions_per_insert_block`, so a retention above about 100 days can't make an insert fail for good.

QAN tables are never touched.

## Consequences

- One mechanism covers both limits, and a retention change takes effect on the next pass, with no part rewrites.
- Retention granularity is one day.
- The cap can evict older days down to today, and raises an alert when today alone is over it. A flood pauses ingest only when the volume reaches 80% (D84).
- A disk filled by metrics, QAN or other data also pauses log ingest at 80%, unless an Admin turns the switch off. While paused, nodes hold new lines in their disk queues and lose them only when a queue fills.
- A node's backlog older than the retention when it arrives is dropped and counted, like stored data of that age.
- Every partition lies inside the retention window, so one insert can't span more partitions than ClickHouse allows, and no partition stays dated more than one day ahead. A line dated in the future is filed under the time the server received it; one older than the retention is dropped.
- The cap's default comes from the capacity test (PMM-15592).

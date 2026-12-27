# ADR-29: Default state, size cap and disk watermark

- Status: Proposed. The choices below were made by the product owner on 2026-12-23; the architects review the record. Amends ADR-05 and ADR-12, and supersedes ADR-25.
- Date: 2026-12-23
- Tickets: PMM-15567, PMM-15571, PMM-15592

## Context

A design review before implementation found that the plans kept upgraded installs off (ADR-25), had no protection for a filling disk, and capped logs at 10 GB, which holds only a short history for a large fleet.

## Options

1. Keep ADR-25: upgrades off, new installs on only if the capacity test passes; size cap only.
2. On for new installs and after upgrade, with no disk watermark.
3. On for new installs and after upgrade, with a larger cap and a disk watermark.

## Decision

Option 3.

- OTEL is on by default for new installs and after upgrade (D80), as ADR-12 decided. The capacity test (PMM-15592) doesn't block the release (D81).
- PMM Server's own logs are collected from the start, the internal PostgreSQL log included. Database services monitored before the upgrade are collected only after an Admin accepts (D82).
- On an external ClickHouse without both OTEL passwords, OTEL stays off and the UI says why (D86).
- The size cap is 100 GB by default and is set in Settings (D83).
- Log ingest pauses when the ClickHouse volume is 80% full, with a warning in the UI and an alert. A switch in Settings, on by default, turns this off (D84). While paused, the oldest log days are deleted when logs are a large share of what fills the volume (D101).
- Ingest also pauses while the Grafana datasource user can read the logs, whatever the switch says (D89).
- The cleaner does nothing while this server's OTEL is off (D94).

## Consequences

- Upgraded servers start a new workload without anyone opting in, and its load next to QAN may ship unmeasured.
- 100 GB is more than many volumes hold, so there the watermark, not the cap, is the limit.
- While ingest is paused, nodes keep new lines in their disk queues; lines are lost when a queue fills.

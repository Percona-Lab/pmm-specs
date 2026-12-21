# ADR-27: A log-source id on every record

- Status: Proposed. Extends ADR-02's attribute table; ADR-02's rule that log-source configuration is never copied onto records stays.
- Date: 2026-12-13, revised 2026-12-14
- Tickets: PMM-15567, PMM-15572, PMM-15722

## Context

The explorer filters by source and shows the lines around a record "from the same source" (ADR-21). Records carry no source identity:
- A file source reads rotated files too (`error.log`, `error.log.1`, `mysqld.log-20261109`), so `log.file.path` splits one source into several values and breaks "surrounding lines" at every rotation.
- A journald source has no file path at all.
- ADR-02 forbids copying log-source configuration (path, preset, labels) onto records. An id is not configuration.

## Options

1. Derive the source from `log.file.path` or the journald unit when querying.
2. Put the log source's id on every record as a resource attribute.
3. Add a ClickHouse column that maps paths to sources when the row is inserted.

## Decision

Option 2. Every record that comes from a log source carries the resource attribute `pmm.log_source_id`, the id of its row in `log_sources`.

- pmm-managed sends it in `OtelLogSource.resource_attributes`, and pmm-agent sets it in that source's pipeline, like the other `pmm.` attributes. A preset can't change it (ADR-26).
- Records that an application sends over OTLP have no source and no such attribute.
- The explorer's source filter and its `Context` request use it. They read it from `ResourceAttributes`; it is not a column and not in the sort key.

## Consequences

- One source is one value, across rotated files and for journald.
- A source that is removed and added again gets a new id, so its old and new lines are two sources in the explorer. That includes a discovered source whose path changes, for example when a database's log directory moves.
- The id is a few dozen bytes per record before compression, and the same in every record of a block.
- Option 1 was rejected because rotation patterns differ per source, and option 3 because the mapping lives in PostgreSQL, not in ClickHouse.

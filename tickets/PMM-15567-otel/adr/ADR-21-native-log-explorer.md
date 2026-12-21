# ADR-21: Native log explorer in the PMM UI

- Status: Proposed
- Date: 2026-10-11, revised 2026-12-13 (D43) and 2026-12-14
- Tickets: PMM-15567, PMM-15576, PMM-15722

## Context

PMM-15576 gives users a Grafana ClickHouse datasource and a Logs dashboard. That has three limits:
- **Access control:** raw SQL from a datasource can't be filtered per user (ADR-07, ADR-18).
- **Names:** dashboards get node and service names only through workarounds, because records carry IDs (ADR-02).
- **Log reading:** common log tasks are awkward in a dashboard: surrounding lines, live tail, a details view, links to QAN and dashboards.

The PMM UI already has native data pages built with `@percona/peak-ui` (for example Real-Time Analytics). peak-ui provides a data table, chips, code blocks, autocomplete and date-time inputs, details-pane navigation, URL-synced table state, and illustrations. When this was written it had no chart components; it has small ones now (D51).

## Options

1. Grafana only: a datasource plus dashboards.
2. A native explorer that queries ClickHouse directly from the browser through Grafana's datasource proxy.
3. A native explorer on a PMM API that builds the SQL from structured filters.

## Decision

Option 3:
- **API:** pmm-managed exposes `LogsService` (`Search`, `Context`, `Histogram`, `Facets`, `Patterns`) under `/v1/logs`.
  - It reads `otel.logs` as `otel_reader`, and sends every filter value as a ClickHouse query parameter, apart from the SQL text [I; checked in plan 08, Task 1].
  - It orders and pages on `(Timestamp, RecordNumber, EventId)`, and identifies a source by `pmm.log_source_id` (ADR-04, ADR-27).
  - List responses carry cut bodies; the details pane fetches the whole record.
  - The table holds at most 1,000 lines per view and pages back only. The live tail re-reads the last 60 seconds and removes duplicates, so a line from a slower source still appears (D53).
  - The node, service and source filters list inventory, not the data, so a new or quiet source can always be picked.
  - It caps the time range, result size and execution time.
  - It resolves node and service names from inventory.
- **Page:** a PMM UI page, `/logs`, built with peak-ui and TanStack Query, offers filters with counts, a severity histogram, a table, a details pane with surrounding lines, live tail, export, and shareable URLs.
- **Links:** service dashboards and Inventory link into it.
- **Access:** Admins only until ADR-18 is implemented. Then an Admin can open the page to other roles with a setting of its own, and the same API applies LBAC; turning access control on doesn't do it (ADR-18, ADR-23).
- **Grafana:** no OTEL datasource or Logs dashboard (ADR-23).

## Consequences

- One read path that PMM controls: the place where LBAC (ADR-18) is enforced later, with no SQL from clients.
- **The histogram uses `@mui/x-charts`**, which the app already depends on (version 9, PMM-15878). peak-ui has no stacked bar chart, so the page draws one with `@mui/x-charts` directly (D51), and the trace view reuses it.
- It ships with the first OTEL release, 3.14.0 (D36), and is the only log UI, so it is on the release's critical path.

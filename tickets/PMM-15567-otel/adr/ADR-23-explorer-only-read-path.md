# ADR-23: Logs are read through the PMM explorer only

- Status: Proposed. Supersedes ADR-07 once accepted. Revised on 2026-12-18: the Grafana datasource premise and redaction by key name (D57).
- Date: 2026-11-05, revised 2026-11-06, 2026-11-09, 2026-12-13, 2026-12-14 and 2026-12-18
- Tickets: PMM-15567, PMM-15576, PMM-15722

## Context

- ADR-07 makes logs Admin-only by reading them through a Grafana ClickHouse datasource (uid `pmm-otel`), guarded by a plugin-client middleware in Percona's Grafana fork.
- ADR-21 adds a native explorer in the PMM UI, on a `LogsService` API that builds the SQL itself. Until now both read paths were planned.
- Keeping both has a cost:
  - the fork middleware needs a matching change in every Grafana release (ADR-07, Consequences);
  - a datasource takes raw SQL, so it can never carry LBAC (ADR-18), and would stay Admin-only for good;
  - two log UIs to build, test and document in the same Technical Preview.

## Options

1. Both, as ADR-07 and ADR-21 say: the Grafana datasource and Logs dashboard, plus the native explorer.
2. The native explorer only.
3. Grafana only, with the explorer later.

## Decision

Option 2.

**Kept from ADR-07:**
- Reading logs is Admin-only until ADR-18 is implemented and an Admin turns on the setting it adds. The rule is `"/v1/logs": admin`.
- The ClickHouse user `otel_reader` has `SELECT` on `otel.logs` only (D64). `LogsService` in pmm-managed reads as that user.
- This holds only while no other path reads `otel.*`. The Grafana ClickHouse datasource's user must have no grant on it: the built-in user is granted `SELECT ON pmm.*` only, and the docs require the same grant list on an external ClickHouse, because a user without one has every privilege (D57). `GetStatus` warns while that user can read the logs (D64).
- The server collector redacts bearer and `glsa_` tokens, `Authorization` headers and `password=` values before storage, and also key/value secrets, credentials in URLs and MySQL `IDENTIFIED BY` clauses (plan 01, Task 5), and the value of every attribute whose key names a secret, and the secrets inside nested values, which are turned into the JSON text the exporter stores for them before the patterns run (D57). Redaction is best-effort: a test corpus records what it doesn't mask (plan 01, Task 8).

**Removed:**
- the `pmm-otel` Grafana datasource;
- the Admin-only middleware in the Grafana fork;
- the Grafana Logs dashboard and its Admin-only folder.

**Links:** service dashboards and Inventory link into the explorer.

## Consequences

- No Grafana fork change is needed for logs in each release.
- One read path, the one where LBAC (ADR-18) is later enforced.
- Admins can no longer run ad-hoc SQL over logs from Grafana Explore.
- The explorer is the only log UI, so it is on the critical path of the first OTEL release, 3.14.0 (D25, D36).
- The planned Grafana traces dashboard (PMM-15580) also loses its datasource. Traces get an Admin-only `TracesService` and a native view in plan 05 (D45).
- PMM-15576 is re-scoped to the links into the explorer, or closed, once this ADR is accepted.

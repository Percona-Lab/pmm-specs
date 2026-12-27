# ADR-19: Database logs collected by default

- Status: Proposed. This changes PMM-15584, PMM-15585 and PMM-15586, which make collection opt-in, and adds Valkey, which PMM-15587 left out.
- Date: 2026-10-11, revised 2026-12-13 (D33), 2026-12-14 (D47) and 2026-12-18 (D2's offer for existing services)
- Tickets: PMM-15567, PMM-15573, PMM-15584, PMM-15585, PMM-15586, PMM-15724 (Valkey)

## Context

The epic adds `--collect-logs` to `pmm-admin add mysql|postgresql|mongodb` and leaves Valkey out. The tickets' tests pass the flag explicitly, so collection is opt-in. A flag users must know about leaves most installs without database logs. The other questions are where log paths come from, and which logs are safe to collect without asking:
- slow and general logs contain SQL text and personal data, and can be very large;
- QAN already reads the slow log.

## Options

**Default:**
1. opt-in;
2. the error log on by default;
3. all logs on by default.

**Paths:**
1. from the database only;
2. from the database, with distro default paths as a fallback.

## Decision

**What is collected by default:**
- `--collect-logs` defaults to `error` for MySQL, and is on for PostgreSQL, MongoDB and Valkey, which have one log each.
- This applies only when pmm-agent can show that it sees the same database instance: a marker file in the instance's data directory matches what the database reports. A socket or a loopback address alone is not enough, because a container can publish either (D33). The check keeps a log from being filed under the wrong service; it is not a security boundary (D47).
- `--collect-logs=none` (MySQL) or `--no-collect-logs` opts out.
- Slow and general logs stay opt-in.

**Where paths come from:**
- Paths come from the database only:
  - MySQL: `@@log_error`, resolved against `@@datadir`;
  - PostgreSQL: `log_directory`, `log_filename`, `data_directory` and `log_destination`;
  - MongoDB: `getCmdLineOpts`;
  - Valkey: `CONFIG GET` of `logfile`, `dir`, `daemonize` and `syslog-enabled`. PMM's documented Valkey user already has `+config|get`. A relative `logfile` is joined with `dir`, which Valkey reports as its working directory. Valkey has no marker file in a data directory, so pmm-agent confirms the instance from its process (`INFO server` and `/proc`) [I], and its log path always goes through the allow-list. An empty `logfile` means stdout (a journald source) with `daemonize no`, and no log at all with `daemonize yes`.
- One path is derived, not read: Debian and Ubuntu run PostgreSQL with `logging_collector=off`, and pmm-agent derives `/var/log/postgresql/postgresql-<version>-<cluster>.log` from `cluster_name` (D30).
- pmm-agent discovers them, because it connects to the database and can see the files.
- A discovered path is checked against the node's allow-list like any other; its default covers the packages' log locations (D38, D47, ADR-26). A database that logs elsewhere gets no source until the node's admin allows the directory, and the request's reason says which.
- Services that exist when the first OTEL release is installed get the same default only if an Admin accepts the offer shown while OTEL is on, including right after an upgrade (ADR-29), or uses the per-service action in Inventory (D2; plan 04, Task 3; plan 03, Task 4c). PMM Server's own logs need no acceptance (D82).
- Discovery runs again on every pmm-agent reconnect, with a capped backoff while a request has failed, and every hour for every requested kind, collected or not (plan 04, Task 3).

**When nothing can be collected:**
- The service is still added. The API and the UI show why: remote host, missing file, unreadable file, logs going only to syslog, Valkey writing no log, or Valkey's `CONFIG` not permitted. pmm-admin prints it only when `--collect-logs` was typed; on the default it prints nothing about logs (plan 04, Task 4).
- A new pmm-admin doesn't send the field to a PMM Server older than this feature.

## Consequences

- Most local database installs get error logs with no extra steps.
- No default path is guessed, apart from the Debian PostgreSQL path, which is derived from the instance's own `cluster_name`. Guessing would attribute the wrong file whenever two instances share a host, or the layout is custom.
- A database whose instance can't be confirmed gets no source, and pmm-admin says how to add the log by hand.
- MariaDB gets no log collection in 3.14.0: it has no instance marker that pmm-agent can read [I; plan 04, Task 2's spike].
- Remote and RDS services get no source.
- The epic owner must agree, because this changes the tickets' acceptance criteria.

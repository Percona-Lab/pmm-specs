# OTel 04: Database, OS and Application Logs from pmm-admin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **Order:** Task 5 merges before Tasks 2–4, because their discovery results and checks name its presets (`mongodb_json`, `mysql_slow`, `mysql_general`, `postgres_csv`, `postgres_json`). An unknown preset stays an error that names it; nothing falls back to `raw`.
>
> **Release split (D29, D36):** Tasks 1–5 ship in 3.14.0 (Task 1 by D100). Tasks 6 and 7, and the `--discover` flag, are Phase 1b. Task 3's `DiscoverLogSources` RPC ships in 3.14.0. Services that exist at the upgrade get the default of a new add only when an Admin accepts the offer that Task 3's `CollectDefaultLogs` makes possible and plan 03, Task 4c shows while OTEL is on, including right after an upgrade (D80, D82); otherwise an existing service is switched on or off with `pmm-admin update <type> <name> --collect-logs` (Task 4) or the Inventory action of plan 03, Task 4c.
>
> **Code base:** re-checked against percona/pmm `main` at `95edead5cd` (2026-12-11). Line numbers in references that this re-check did not touch may still be off.
>
> **`[I]`** marks behaviour of a database, the collector or an OS that is inferred and not yet checked. A spike step checks each one before the code that relies on it is written: Step 0 of Tasks 2, 5 and 6. Run Task 2's and Task 5's spikes first; Task 5's decides whether Task 2's `time_zone` field is used.

**Goal:**
- `pmm-admin add logs` / `remove logs` manage log sources on a node.
- `pmm-admin add mysql|postgresql|mongodb|valkey` collects the database's own log **by default** when the database runs on the same host.
- pmm-agent asks the database where that log is.
- Built-in presets parse the MySQL slow and general logs, PostgreSQL csvlog and jsonlog, MongoDB JSON logs, and Valkey logs.
- A log in a format PMM has never seen still gets a timestamp and a severity (the `auto` preset), and PMM suggests a matching preset from the lines it has stored.

**Architecture:**
- pmm-agent discovers log paths. It is connected to the database and can `stat` the files.
- pmm-managed asks for them with a new `LogDiscoveryRequest` on the agent channel:
  - right after the add-service transaction commits, which stores the requested collection first;
  - for `DiscoverLogSources` and `pmm-admin update … --collect-logs`;
  - again on every pmm-agent reconnect, when `UpdateService` changes how the service is reached, with a capped backoff while a request has failed, and every hour otherwise (Task 3's reconciler);
  - never while OTEL is turned off.
- **Trust (D33, D47):** a discovered path or journald unit is checked against the node's allow-lists like a hand-typed one; nothing bypasses them. pmm-agent first confirms that it sees the same database instance, from a marker in the data directory on its own filesystem (Task 2's `SameInstance`). That keeps a log from being filed under the wrong service; it is not a security boundary.
- **Supported setups:** native installs, and pmm-agent sharing the database's filesystem (the data directory and the log mounted at the same paths, or a sidecar with them mounted). Anything else is `not_local`.

**Tech Stack:** Go (pmm-admin with Kong, pmm-agent, pmm-managed), protobuf, MySQL, PostgreSQL and MongoDB drivers already in `go.mod`, the stanza preset harness from plan 02, Task 2.

**Spec:**
- [analysis](../spec.md): §6.2, §6.3, F5, F6, decisions D2, D9, D29–D33, D36, D38–D40, D47;
- ADR-19 (default collection), ADR-26 (the collector's user and the allow-list);
- PMM-15573, PMM-15584, PMM-15585, PMM-15586, PMM-15587;
- [PMM-15724](https://perconadev.atlassian.net/browse/PMM-15724) for Valkey (Task 6; PMM-15587 left Valkey out) and [PMM-15723](https://perconadev.atlassian.net/browse/PMM-15723) for the `auto` preset and suggestions (Task 7). Where a ticket's acceptance criteria differ from its task here, the ticket is current, except where D33 rules otherwise (Task 6 lists the one case);
- the [roadmap](00-roadmap.md) for the shared names.

**Depends on:** plan 02: the `log_sources` API, the presets harness, `CheckAllowed`, `Readable` (D39), and the supervisor's one-minute re-check of sources that aren't collecting yet (D40). Task 7 also needs plan 03 (the log sources UI) and plan 08, Task 1 (the `otel_reader` client).

**Release criterion for Tasks 2–5** (D29, D30): Add a MySQL, PostgreSQL or MongoDB service with `pmm-admin add` on the same host as its database; a line written to its log after that shows in the explorer within a few minutes, filtered to that service, with no log source configured by hand. It also holds when the database is down at add time, which needs `--skip-connection-check`: once it is back, its log appears within one retry interval (Task 3). That is at most 13 minutes for the first ten failures and 73 minutes after them: the delay, its 20 % spread and the scheduler's one-minute tick. Packaged pmm-agent runs as root, and so does the collector (D35), so it reads every database log the allow-list covers, and the default covers the packages' default locations (D38, D47). When pmm-agent runs as a non-root user and can't read the marker or the log (D30), it passes when the request's reason and `pmm-admin` print the exact command, and the log appears after the user runs it: within a minute when only the log was unreadable (D40's ticker), within one retry interval when the marker was. Each task's Feature Build check builds toward it, and QA (PMM-15578) runs it for all three databases, with the outages and restarts of D32.

## Global Constraints

The roadmap's **Shared contract** and **Global constraints** apply. In addition, from the tickets:

**`pmm-admin add logs` flags:**
- `--path`, or `--journald` with `--units`;
- `--preset` (default `raw`);
- `--service-name` / `--service-id`;
- `--discover`;
- `--app`;
- `--custom-labels`.

**Rules:**
- `--service-name` and `--app` can't be used together.
- An unknown service, a service on another node, or an unknown preset fails with an error that names it.
- `--help` lists the presets the server has.

**Trust rules** (D33, D38, D47):
- Every discovered path goes through `CheckAllowed`, and every discovered journald unit through `log-sources.allowed-journald-units`. Outside them the outcome is `NOT_ALLOWED`, with a reason that names the directory or the unit and the `pmm-agent.yaml` key to add it to.
- The allow-lists' defaults are the roadmap's [I, distro defaults; Task 2's spike confirms them].
- The same-instance marker is required on every connection type. A Unix socket is not proof: a socket can be mounted from a container. The endpoint supplies every value the marker is compared with, so it checks attribution and is not a security boundary.
- A file pmm-agent opens for that check lies inside the reported data directory and is opened as plan 02's `Readable` opens files: `Lstat` says regular file, then `O_NONBLOCK|O_NOFOLLOW`, and at most 64 KiB is read. Its content never goes into a reason or a log line. No other path the database names is opened.
- A path from a database that contains a glob metacharacter (`*`, `?`, `[`, `]`, `{`, `}`, `\`) is refused: the collector would read it as a pattern. The only pattern is the one pmm-agent builds from PostgreSQL's `log_filename`.
- When pmm-agent can't confirm the instance it fails closed: `not_local`.

**Discovery:**
- A remote service, or a file that is missing on this host, still gets the service added. The API and the UI show why no logs are collected, and so does the command when `--collect-logs` was typed (Task 4).
- **MySQL:**
  - error log: `@@log_error`, with a relative path resolved against `@@datadir`; `stderr` means a journald source;
  - slow and general logs: only when `@@log_output` includes `FILE`.
- **PostgreSQL:**
  - `log_directory` is relative to `data_directory` unless absolute;
  - `log_filename` becomes a glob; for `csvlog` and `jsonlog`, a trailing `.log` becomes `.csv` or `.json`, or that suffix is appended, which is how PostgreSQL names those files [I];
  - `log_destination` picks the preset, and `log_timezone` goes with the entry (Task 5);
  - `logging_collector=off`: on Debian and Ubuntu, `cluster_name` (`16/main`) gives `/var/log/postgresql/postgresql-16-main.log`, which `pg_ctlcluster` writes [I]; otherwise journald, or a message.
- **MongoDB:**
  - `getCmdLineOpts` `systemLog.path`, with an `--logpath` argv fallback;
  - `destination: syslog` gives a message and no source.
- **Valkey** (PMM-15724): Task 6 holds its rules.
- When the collector can't read the marker or a log, the reason gives the command that makes it readable, if there is one for that database and OS (D30). This only happens when pmm-agent runs as a non-root user.
- A reason from Tasks 2–5 that tells the user to add a log by hand names `pmm-admin add logs` (Task 1, D100) and Settings → OTEL → Log sources.

**Supported versions.** Discovery fails closed on anything else, and the service is always added.

| Database | Collected by default | Not supported in 3.14.0 |
|---|---|---|
| MySQL and Percona Server for MySQL 8.0, 8.4 | yes | — |
| MySQL and Percona Server for MySQL 5.7 | yes, if Task 2's spike confirms the marker [I]; otherwise `not supported` | the `mysql_slow` and `mysql_general` samples cover 8.0 and 8.4 only |
| MariaDB | no | The kind is `not_collectable`, reason "MariaDB log discovery is not supported yet; add the log in Settings → OTEL → Log sources". It has no `@@server_uuid` and no `auto.cnf` [I], so there is no marker, and its slow log starts entries differently [I]. |
| PostgreSQL versions in upstream support (15–18 today) | yes | Older versions are past PostgreSQL's end of life, which PMM's support follows: discovery runs, nothing is tested. `postgres_csv` keeps 13 and 14 samples, because their column sets are the two that differ. |
| MongoDB and Percona Server for MongoDB 6, 7, 8 | yes | 5.0 and older: discovery runs, nothing is tested |
| Valkey 7.2, 8.0, 8.1 and Redis 7.2 | Task 6 | — |

**Marker lines** (D32: "numbered marker lines written through each database"). Each needs only a client connection [I; Task 2's spike confirms each and records the exact text]:
- **PostgreSQL:** `DO $$ BEGIN RAISE LOG 'pmm-marker <n>'; END $$;`.
- **MongoDB:** a failed login as the user `pmm-marker-<n>`, which `mongod` logs at its default verbosity.
- **MySQL:** the default `log_error_verbosity` (2) writes errors and warnings only, and no statement puts a numbered line there. QA runs `SET GLOBAL log_error_verbosity = 3` (dynamic, no restart) and makes a failed login as the user `pmm_marker_<n>`. This is the one recorded deviation from the default configuration.
- A check that waits for rows first writes a marker after the source reports `COLLECTING`: the collector starts at the end of a file, so a quiet log produces nothing.

**Test names:** every `-run` filter in this plan matches every test its task names. The pmm-managed tests of Tasks 3 and 6 carry `LogDiscovery` or `LogCollection` in their names for that; pmm-admin and pmm-agent tests run whole packages. Each "Run them" step uses `-v` and checks that every test named in Step 1 appears in the output. `make prepare-pr` generates, lints and formats, and runs no tests.

**Docs** (D36): a task that changes what a user sees carries its docs and a `documentation/docs/release-notes/next.md` entry in the same PR, following `documentation/AGENTS.md`.

**D2:** `--collect-logs` defaults to `error` for MySQL and to `on` for PostgreSQL, MongoDB and Valkey. `--collect-logs=none` (MySQL) or `--no-collect-logs` (the others) opts out, at add time and later with `pmm-admin update`.

**D21:** a file source with no `--preset` gets `auto`, not `raw` as PMM-15573 says. `auto` behaves like `raw` when nothing matches, so it never loses data.

## Review Focus

1. **`log_error` set to `./host.err` under a `datadir` that is a symlink** (common with LVM and bind mounts). Expected: the resolved path follows the symlink, and is reported as discovered under that resolved path. Test in Task 2 (`TestResolveMySQLLogPath`).
2. **Two MySQL instances on one host whose error logs sit in one directory.** Expected: one source each, with the rows told apart by `pmm.service_id`. Test in Task 3 (`TestLogCollectionTwoLocalMySQLGetSeparateSources`, sqlmock with two services).
3. **A new pmm-admin talking to a 3.13.0 server** (`DiscardUnknown`, F5). Expected: pmm-admin doesn't send `collect_logs`, and with an explicit flag prints "log collection needs PMM Server 3.14.0 or newer", with the version from `version.CollectLogsSupportVersion`. Test in Task 4 (`TestAddMySQLCollectLogsSkippedOn3_13Server`).
4. **The service is added with `--skip-connection-check`, or the database is down at add time.** Expected: the service is added and the request is stored. When discovery can't reach the database, the kind is `failed`; the reconciler retries it with backoff, and the log appears once the database is reachable, with no user action. Test in Task 3 (`TestLogCollectionDiscoveryFailureDoesNotFailAdd`, `TestLogCollectionSkipConnectionCheckStoresRequest`, `TestLogCollectionCollectsAfterDatabaseReturns`).
5. **A PostgreSQL `log_filename` with escapes other than `%Y%m%d%H%M%S`** (for example `%a` or `%j`), or none at all. Expected: every escape becomes `*`, adjacent `*` collapse into one, and a name without escapes is used as is. Test in Task 2 (`TestPostgresLogGlob`).
6. **A Valkey instance whose `CONFIG` command is renamed or not permitted.** Expected: the service is added, and the message says to add the log with `pmm-admin add logs --service-name=… --path=…`. Test in Task 6 (`TestDiscoverValkeyConfigDenied`).
7. **A format no built-in matches** (a custom application log). Expected: `auto` still extracts an ISO-8601 or syslog timestamp and a level word when present, and keeps the line otherwise. Suggest returns no candidate rather than a wrong one. Test in Task 7 (`TestAutoPresetFallsBackToRaw`, `TestSuggestNoCandidate`).
8. **A Valkey 8.1 instance with `log-format logfmt` or `log-timestamp-format iso8601`.** Expected: the source gets `auto` instead of `valkey`, the message says why, and no line is lost. Test in Task 6 (`TestDiscoverValkey`, cases `logfmt` and `iso8601 timestamps`).
9. **PostgreSQL with `log_destination` set to `csvlog` or `jsonlog`.** Expected: the glob ends in `.csv` or `.json`, because PostgreSQL replaces a trailing `.log`, and the preset matches the file it reads. Test in Task 2 (`TestPostgresLogGlob`), and on a VM in Step 4.
10. **Ubuntu's packaged PostgreSQL, with `logging_collector=off`.** Expected: the source is `/var/log/postgresql/postgresql-<version>-<cluster>.log`, found from `cluster_name`, not an empty journald source. Test in Task 2 (`TestDebianClusterLog`), and on an Ubuntu 24.04 VM in Step 4.
11. **pmm-agent running as a non-root user that can't read the marker or the log.** Expected: an unreadable marker gives a `failed` kind; an unreadable log gives a source in state `NOT_READABLE`. Both carry the exact command in the reason and in `pmm-admin`'s output. After the user runs it, the log appears within a minute, or within one retry interval when the marker was unreadable. Test in Task 2 (`TestPermissionHint`, `TestSameInstance`), and on Ubuntu 24.04 and RHEL 9 VMs in Step 4.
12. **A log path changed while its source is in use** (`SET GLOBAL slow_query_log_file`, or a new `log_directory` and a reload). Expected: a new path inside the allow-list is followed within an hour, with no reconnect; any other path removes the source and the kind is `failed` with a reason that names the directory. Test in Task 3 (`TestLogCollectionFollowsPathChangedWhileConfigured`, `TestLogCollectionPathMovedOutsideIsNotFollowed`).
13. **OTEL is turned off.** Expected: an add stores the request and nothing else: no agent round trip, no log source, no `otel-collector` agent row. The reconciler does nothing. After an Admin turns OTEL on, the next pass reconciles every request once. Test in Task 3 (`TestLogCollectionOtelOffStoresOnlyRequest`, `TestLogCollectionOtelOnCollectsPending`).
14. **A database stops writing a log PMM collects** (the MySQL slow log turned off, or `log_output` set to `TABLE`), **or is briefly unreachable.** Expected: in the first case the next reconcile removes that discovered source, and the kind is `not_collectable` with the reason; in the second, nothing is removed. Sources added by hand are never removed. Test in Task 3 (`TestLogCollectionRemovesObsoleteSource`, `TestLogCollectionKeepsSourcesOnError`, `TestLogCollectionLeavesManualSources`).
15. **A database added over TCP**, the `pmm-admin add` default for all three (`add_mysql.go:144`, `add_postgresql.go:101`, `add_mongodb.go:107`). Expected: `SameInstance` confirms the instance from the marker in the data directory; if it can't, the kind is `not_local` with a reason that says how to add the log by hand (D33). Checked first, by Task 2's spike.
16. **A database whose log is outside the allow-list, inside its data directory or not.** Expected: the outcome is `NOT_ALLOWED`, and the reason names the directory and `log-sources.allowed-paths`; with the directory added, the log is collected. Test in Task 2 (`TestDiscoverMySQLLogOutsideAllowList`, `TestDiscoverPostgreSQLLogOutsideAllowList`).
17. **A database in a container, reached through a bind-mounted socket or a published port.** Expected: `not_local`, because the marker is missing or different on pmm-agent's filesystem; with the data directory and the log mounted at the same paths, it is collected. Test in Task 2 (`TestSameInstance`), and on a VM in Step 0.
18. **An Admin removes a discovered source, or changes its preset.** Expected: the removal also removes that kind's request, so nothing recreates the source; a changed preset is kept across reconciles until the log format itself changes. Test in Task 3 (`TestLogCollectionRemovedSourceIsNotRecreated`, `TestLogCollectionKeepsAdminPreset`).
19. **Discovery reports a path that another source already has.** Expected: a hand-added source is never taken over, and of two services reporting one file the first keeps it; the other kind is `failed` with a reason naming the owner. Test in Task 3 (`TestLogCollectionSamePathManualSourceWins`, `TestLogCollectionSamePathSecondServiceFails`).
---

### Task 1: `pmm-admin add logs`, `remove logs`, and log sources in `list`

> D100: this task ships in 3.14.0, without `--discover`, which stays in Phase 1b. It comes after Task 3, whose collection requests `list` shows.

**Files:**
- Create:
  - `admin/commands/management/add_logs.go`
  - `admin/commands/management/add_logs_test.go`
  - `admin/commands/management/remove_logs.go`
  - `admin/commands/management/remove_logs_test.go`
- Modify:
  - `admin/commands/management/add.go` (:23-32): a `Logs AddLogsCommand \`cmd\`` entry
  - `admin/commands/management/remove.go` (:41-45) and `admin/cli/cli.go` (:45-61): the D9 restructure
  - `admin/commands/list.go`: a "Log sources" table with node, kind, path or units, preset, owner and state with its reason, and the collection requests that have no source. The collector's agent line also shows a health summary, "`<n>` collecting, `<m>` not collecting", so health isn't just "running" (PMM-15593).
  - `admin/cmd/bootstrap.go` (`kong.Vars`, :152): `${logPresets}`
  - the docs page for `pmm-admin` and `documentation/docs/release-notes/next.md` (D36)

**Interfaces:**
- Consumes the generated client `client.Default.OtelService` (`AddLogSource`, `RemoveLogSources`, `ListLogSources`, `ListLogParserPresets`), and `agentlocal.GetStatus` for `PMMAgentID` and `NodeID` (pattern at `add_mysql.go:183-194`).
- Produces:
  - `type AddLogsCommand struct { Path string; Journald bool; Units []string; Preset string \`default:"raw" help:"Parser preset, one of: ${logPresets}"\`; ServiceName, ServiceID string; App string; CustomLabels map[string]string }`
  - `type RemoveLogsCommand struct { Path string; ServiceName, ServiceID string }`. It lists the node's sources, and sends the ids of those that match in `log_source_ids`. Removing a discovered source also removes its request (Task 3), so it is not recreated.
  - `logPresetsHelp(args []string, fetch func(context.Context) ([]string, error)) string`. It fetches with a 2 s timeout only when `args` contain `logs` together with `--help`/`-h`. Otherwise it returns `"see 'pmm-admin add logs --help'"`. When the fetch fails, it returns the built-in names compiled into pmm-admin and the suffix "(server unreachable)".
- **D9 spike, first step of this task:** try to make `remove` a Kong command group that has subcommands `logs` and `traces` and a default `service` form, so `pmm-admin remove mysql name1` keeps working. If Kong rejects positional arguments combined with sibling subcommands, add `logs` and `traces` to `serviceTypesEnum` (`admin/commands/management/management.go:38`) instead, and dispatch on them in `RemoveCommand.RunCmd`. Record which option was taken in the PR description.

- [ ] **Step 1: Write the failing tests.**
  ```go
  func TestAddLogsValidation(t *testing.T) {
      for name, cmd := range map[string]AddLogsCommand{
          "service and app":  {Path: "/var/log/x.log", ServiceName: "mysql-1", App: "billing"},
          "no path nor journald": {},
          "path and journald": {Path: "/var/log/x.log", Journald: true},
      } {
          t.Run(name, func(t *testing.T) { _, err := cmd.RunCmd(); require.Error(t, err) })
      }
  }

  func TestLogPresetsHelpFetchesOnlyForHelp(t *testing.T) {
      called := false
      fetch := func(context.Context) ([]string, error) { called = true; return []string{"raw", "mysql_error"}, nil }
      assert.Equal(t, "see 'pmm-admin add logs --help'", logPresetsHelp([]string{"add", "mysql"}, fetch))
      assert.False(t, called)
      assert.Equal(t, "raw, mysql_error", logPresetsHelp([]string{"add", "logs", "--help"}, fetch))
      assert.True(t, called)
  }
  ```
  Add `TestRemoveServiceStillPositional`, which parses `remove mysql name1` with the real Kong parser, and `TestRemoveLogsByPath`, which asserts the list call and the ids in the remove body sent to a fake server (the pattern of `runUpdateWithResponse`, `update_test.go:101`). Add `TestListRendersLogSources`, a golden test of `list` output with three sources, one of them `NOT_ALLOWED`, and one request with no source.
- [ ] **Step 2: Run them.** `cd admin && go test -v ./commands/... ./cli/... ./cmd/...`, with no `-run` filter. Expected: FAIL, and every test named above is in the output.
- [ ] **Step 3: Implement** the spike, then the commands and the `list` table.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS. Then on a CHAOS VM with a Feature Build, run each owner and kind from the PMM-15573 AC: an OS file (its directory added to `log-sources.allowed-paths` first, D38), a journald unit, an app file and a service-bound file. Expect one collector, and the identity from the table on each row in the `logs` table.
- [ ] **Step 5: Commit.**
  ```bash
  git add admin documentation
  git commit -s -m "PMM-15573 Add pmm-admin add/remove logs"
  ```

### Task 2: Log discovery on pmm-agent

**Files:**
- Create:
  - `api/agent/v1/log_discovery.proto` (package `agent.v1`)
  - `agent/logdiscovery/discover.go` (the `Discoverer` and its dispatch by service type)
  - `agent/logdiscovery/mysql.go`
  - `agent/logdiscovery/postgresql.go`
  - `agent/logdiscovery/mongodb.go`
  - `agent/logdiscovery/instance.go` (`SameInstance`, `UnitOfPID`)
  - `agent/logdiscovery/resolve.go` (the pure resolvers and `PermissionHint`)
  - `agent/logdiscovery/*_test.go`
  - `agent/utils/mongodb/logpath.go` and `logpath_test.go`
- Modify, for the new request to reach its handler:
  - `api/agent/v1/agent.proto`: `LogDiscoveryRequest log_discovery = 21` in the `ServerMessage` payload oneof and `LogDiscoveryResponse log_discovery = 23` in the `AgentMessage` payload oneof (:749-770, :781-800), the next free numbers at `95edead5cd`; check them again when you start.
  - `api/agent/v1/agent.go`, which is hand-written: `AgentMessageResponsePayload()` for the response (next to `ServiceInfoResponse`, :126), `ServerMessageRequestPayload()` for the request (:250), `sealed()` for both (:273-274), and the two interface assertions (:309, :329).
  - `agent/client/channel/channel.go` (`runReceiver`): a `case *agentv1.ServerMessage_LogDiscovery` in the request switch, after `ServiceInfo` (:420). Without it the default branch answers `Unimplemented` (:433-450).
  - `managed/services/agents/channel/channel.go` (`runReceiver`): a `case *agentv1.AgentMessage_LogDiscovery` that publishes the response, after `ServiceInfo` (:328).
  - `agent/client/client.go` (`processChannelRequests`, :568-655): the `LogDiscoveryRequest` case, off the request loop (below).
  - `agent/client/deps.go` (:27-37) and `.mockery.yaml` (:113-117): a `logDiscoverer` interface with `Discover`; `agent/commands/run.go` (:79-83): build the `Discoverer` and pass it to the client.
- Modify, other:
  - `agent/agents/mongodb/mongolog/internal/mongolog.go` (:241-266): move the parsing in `getLogFilePath` to `agent/utils/mongodb/logpath.go` as `func LogPath(cmdLineOpts bson.M) (path, destination string)`, which both callers use; it handles `--logpath=<x>` as well as `--logpath <x>`, and returns `systemLog.destination`
  - `version/features.go`: `CollectLogsSupportVersion FeatureVersion = MustParse("3.14.0-0")` (D36)
  - `agent/AGENTS.md` (:24, :39): add `LogDiscovery` to the server-to-agent list, and say it runs off the request loop

**Interfaces:**
- Consumes, from plan 02: `otelcollector.CheckAllowed`, `otelcollector.Readable` and the unit check `Render` applies to a journald source (injected as functions, so `logdiscovery` doesn't import the renderer), and `config.LogSources`.
- Produces:
  - **Proto** (`api/agent/v1/log_discovery.proto`):
    ```proto
    enum LogDiscoveryOutcome {
      LOG_DISCOVERY_OUTCOME_UNSPECIFIED = 0;
      LOG_DISCOVERY_OUTCOME_COLLECTABLE = 1;
      LOG_DISCOVERY_OUTCOME_NOT_LOCAL = 2;
      LOG_DISCOVERY_OUTCOME_NOT_COLLECTABLE = 3;
      LOG_DISCOVERY_OUTCOME_NOT_READABLE = 4;
      LOG_DISCOVERY_OUTCOME_NOT_FOUND = 5;
      LOG_DISCOVERY_OUTCOME_NOT_ALLOWED = 6;
      LOG_DISCOVERY_OUTCOME_ERROR = 7;
    }
    message LogDiscoveryRequest {
      string service_id = 1;
      inventory.v1.ServiceType service_type = 2;
      string dsn = 3 [(extensions.v1.sensitive) = REDACT_TYPE_DSN];
      google.protobuf.Duration timeout = 4;
      TextFiles text_files = 5;
      bool tls = 6;
      bool tls_skip_verify = 7;
      repeated string kinds = 8;
    }
    message LogDiscoveryResponse { repeated LogDiscoveryEntry entries = 1; }
    message LogDiscoveryEntry {
      string kind = 1;
      LogDiscoveryOutcome outcome = 2;
      OtelLogSourceKind source_kind = 3;
      string path = 4;
      repeated string units = 5;
      string preset = 6;
      string time_zone = 7;
      string reason = 8;
    }
    ```
    - `kinds` take the values `error`, `slow` and `general` for MySQL, and `log` for PostgreSQL, MongoDB and Valkey (Task 6).
    - The response has exactly one entry for each requested kind. A failure of the whole request (not local, no connection, a timeout) is repeated on every entry, so there is no top-level error.
    - **Outcomes:**
      - `COLLECTABLE`: the instance is confirmed, the path or the units passed the trust rules, and the collector can read the file now. A pattern with no match yet is collectable.
      - `NOT_READABLE`: with a path, the trust rules passed but the collector's user can't read the file; with no path, pmm-agent can't read the marker. The reason ends with `PermissionHint`'s command, if there is one.
      - `NOT_FOUND`: the trust rules passed and the file doesn't exist yet.
      - `NOT_ALLOWED`: the path is outside `log-sources.allowed-paths`, or the unit is outside `log-sources.allowed-journald-units` (D47). The reason names the directory or the unit, and that key.
      - `NOT_LOCAL`: `IsLocalAddress` or `SameInstance` failed (D33).
      - `NOT_COLLECTABLE`: a definite answer from the database: the log is off, or goes to a table or to syslog only, or the database is not supported (MariaDB).
      - `ERROR`: anything that may pass on a retry: no connection, a timeout, a setting the PMM user can't read.
    - `path` and `units` are set only when the trust rules passed, except with `NOT_ALLOWED`, where they are there for the message.
    - A journald entry carries its database's preset; plan 02, Task 4 sends its operators after the hidden `journald` preset's.
    - `time_zone` is PostgreSQL's `log_timezone`, an IANA name; empty for the other databases (Task 5).
  - **Pure resolvers:**
    - `func ResolveMySQLLogPath(value, datadir string) (path string, journald bool)`
    - `func PostgresLogGlob(logDirectory, dataDirectory, logFilename, destination string) (string, error)`. Every `%` escape becomes `*`, and adjacent `*` collapse into one. For `csvlog` and `jsonlog` it replaces a trailing `.log` with `.csv` or `.json`, and otherwise appends that suffix [I, from the PostgreSQL docs; Step 4 confirms it]. It returns an error for a `log_filename` or a `log_directory` that contains a glob metacharacter, and for a relative `log_directory` with an empty `dataDirectory`: it never builds a relative path.
    - `func DebianClusterLog(clusterName string) (string, bool)`: `16/main` gives `/var/log/postgresql/postgresql-16-main.log` and `true`; any other form gives `false`. It is used only when `logging_collector=off` and `SameInstance` passed.
    - `func PermissionHint(serviceType inventoryv1.ServiceType, osRelease, dataDir, path string) string`: the one command line that lets a non-root pmm-agent read the marker in the data directory and the log, by service type and OS family (`ID_LIKE` in `/etc/os-release`); `""` when none is needed or known. A root pmm-agent never needs it (D35). The marker lives in the data directory, so every database may need a command on every OS; Step 0 finds out which, and Step 4 writes and verifies the commands. The docs list the same commands. PostgreSQL creates its logs with mode 0600 inside a 0700 data directory, so its command also sets `log_file_mode = 0640` [I].
    - `func PostgresPreset(logDestination string) (preset string, journald bool, reason string)`: `stderr` → `postgres`, `csvlog` → `postgres_csv`, `jsonlog` → `postgres_json`, and `syslog` → no source, reason "PostgreSQL logs to syslog; add the OS log instead". When `log_destination` lists several, prefer `jsonlog`, then `csvlog`, then `stderr`.
    - `func IsLocalAddress(host string, socket string) bool`: true for a socket, a loopback address, or an address of one of the host's interfaces. It only saves dialling a database that is plainly remote; it proves nothing (D33).
  - **Same instance** (D33, D47):
    - `type Instance struct { DataDir, MarkerFile, MarkerValue string; ClockMarker bool; PIDFile string; StartTime time.Time }`: what the database reports about itself. `MarkerFile` and `PIDFile` are file names inside `DataDir`; a name with a path separator is refused.
    - `func SameInstance(inst Instance, procRoot string) (dataDir string, pid int, outcome agentv1.LogDiscoveryOutcome, reason string)`. It is pure over the filesystem, and runs on every connection type, sockets included:
      1. it resolves `inst.DataDir` with `filepath.EvalSymlinks` on pmm-agent's filesystem and requires a directory;
      2. it reads the marker file from inside that directory, the way **Global Constraints** says files are opened, and compares it with `inst.MarkerValue`: exactly, or within the clock tolerance when `ClockMarker` is set (2 s to start with; Step 0 measures it);
      3. **fallback** (D33), only when the marker file is there but can't decide: the PID in `inst.PIDFile`, also read from inside the data directory, names a process under `procRoot` whose start time is within the tolerance of `inst.StartTime`. It needs pmm-agent in the database's PID namespace;
      4. it returns the resolved data directory and the PID from `inst.PIDFile` (0 when there is none) with `COLLECTABLE`; `NOT_READABLE` when it lacks permission for the directory or the marker; `ERROR` when the database reported no data directory; `NOT_LOCAL` in every other case, with a reason that says the database's files aren't visible to pmm-agent and how to add the log by hand.
    - **Markers** [I; Step 0 checks each before the tests are written]:
      - MySQL: `auto.cnf` holds `@@server_uuid`. MySQL reports no start time, so it has no fallback. `PIDFile` is `@@pid_file` when that file is inside the data directory, and empty otherwise: a PID file elsewhere is never opened.
      - PostgreSQL: `postmaster.pid`, whose line 1 is the PID and whose line 3 is the start time in epoch seconds, against `extract(epoch from pg_postmaster_start_time())`. These are two clock readings, so `ClockMarker` is set.
      - MongoDB: `mongod.lock` holds `serverStatus().pid`. The data directory is `storage.dbPath` from `getCmdLineOpts`, or `/data/db` when it isn't set.
    - A marker that Step 0 can't confirm is dropped, and that database relies on the fallback; with neither, it is `not supported` (the table above).
  - **Checking a path or a unit** (D47), after `SameInstance` passed:
    - Every path a database reports goes through the same steps in `Discoverer`. A glob metacharacter gives `NOT_COLLECTABLE`, with the reason "the log path contains a glob character"; only the pattern `PostgresLogGlob` builds skips this step, because that function refuses one in its inputs. Then `CheckAllowed(path, cfg.LogSources.AllowedPaths)` failing gives `NOT_ALLOWED`. Then `Readable` on the resolved path decides between `COLLECTABLE`, `NOT_READABLE` and `NOT_FOUND`; the collector runs as pmm-agent's user (D35), so what pmm-agent can't read, it can't either.
    - `func UnitOfPID(procRoot string, pid int) string`: the systemd unit the process runs in, from `/proc/<pid>/cgroup` (the path element that ends in `.service`) [I]; `""` when there is none, as in a container. A journald entry is produced only for that unit. For MySQL and PostgreSQL the PID is used only when `/proc/<pid>/cwd` resolves to the data directory `SameInstance` returned [I: both servers run in it; Step 0], so a stale PID file, or one written in another PID namespace, names no unit. A unit the allowed units don't admit is `NOT_ALLOWED`. With no PID or no unit, the outcome is `NOT_COLLECTABLE`, with the reason "the database logs to stdout and no systemd unit runs it; collect the container log instead".
  - **Discovery:**
    - `type Discoverer struct{…}` with `func (d *Discoverer) Discover(ctx context.Context, req *agentv1.LogDiscoveryRequest) *agentv1.LogDiscoveryResponse`. It connects the way `serviceinfobroker` does (`agent/serviceinfobroker/service_info_broker.go:64-98`): the request's timeout, and TLS files rendered into a per-request temp dir that is removed afterwards. It keeps no state between requests.
  - **The handler in `processChannelRequests`:** it starts the discovery in a goroutine of its own, under the loop's `ctx`, and goes on to the next request. The goroutine captures the channel the request came from and sends the response on it itself; a send on a closed channel is a no-op. It stays outside `runProcessors`' `WaitGroup`, as `SendActualStatuses` does (`client.go:295-311`): `Done()` gates the reconnect, and a filesystem call on a hung mount can't be cancelled. At most two discoveries run at once. A third is answered at once with an empty `LogDiscoveryResponse` that carries the gRPC status `ResourceExhausted`, which pmm-managed treats as an error and retries; a status with no payload is an unknown message type to it (`managed/services/agents/channel/channel.go:331-342`).
  - **MySQL:** `SELECT @@version` first: a value that contains `MariaDB` is `NOT_COLLECTABLE`, and nothing else is read. Then `SELECT @@server_uuid, @@datadir, @@pid_file, @@log_error, @@log_output, @@slow_query_log, @@slow_query_log_file, @@general_log, @@general_log_file`. Presets are `mysql_error`, `mysql_slow` and `mysql_general`. `log_error=stderr` gives a journald entry for `UnitOfPID`'s unit.
  - **PostgreSQL:** `SELECT name, setting FROM pg_catalog.pg_settings WHERE name IN ('logging_collector','log_destination','log_directory','log_filename','data_directory','cluster_name','log_timezone')`, and `SELECT extract(epoch from pg_catalog.pg_postmaster_start_time())`.
    - PMM's docs ask for a `SUPERUSER` account, or `rds_superuser` on RDS (`documentation/docs/install-pmm/install-pmm-client/connect-database/postgresql.md:35-69`). For a less privileged user `pg_settings` leaves out `data_directory` and `log_directory` [I]. A missing row is `ERROR`, with the reason "the PMM user can't read data_directory; it needs SUPERUSER or pg_read_all_settings".
    - Call `pg_current_logfile(<format>)` only to confirm the glob, and treat a permission error as "not needed".
  - **MongoDB:** one `getCmdLineOpts` reply, for the shared `LogPath` and for `storage.dbPath`, and `serverStatus` for the PID. The resolver that turns them into an entry is pure. A file destination gives preset `mongodb_json` (Task 5). Destination `syslog` is `NOT_COLLECTABLE`, with the reason "MongoDB logs to syslog; add the OS log instead".

- [ ] **Step 0: Spike [I].** On CHAOS VMs with Ubuntu 24.04 and a RHEL 9-family OS, with these from their vendors' packages: MySQL 8.0 and 8.4, Percona Server for MySQL 8.0 and 8.4, MySQL 5.7 where a package exists, MariaDB 10.11 and 11.4, PostgreSQL 15, 17 and 18, MongoDB and Percona Server for MongoDB 6, 7 and 8. Use a throwaway Go program or `psql`/`mysql`/`mongosh`; record the results in this task before writing the tests.
  1. Each `SameInstance` marker and the fallback, over TCP and over the socket, against the running server. Also check that `getCmdLineOpts` reports `storage.dbPath`, that the working directory of `mysqld` and of `postgres` is the data directory, and what MariaDB offers as a marker.
  2. The negative cases, with the same database in a Docker container: a published port; its socket directory bind-mounted to the host; its data directory and its log bind-mounted at the same paths. The first two must be `not_local`, the third collectable.
  3. PostgreSQL's two clock readings: restart it 20 times under load, record the largest difference, and set the tolerance.
  4. `/proc/<pid>/cgroup` gives the unit on both OS families.
  5. The default allow-lists (D38): where each package writes its log in its default configuration, the unit its server runs in, and whether a default entry covers each. Report any missing entry to the roadmap.
  6. PostgreSQL as a user with only `pg_monitor`, and with no role: which `pg_settings` rows it sees.
  7. With pmm-agent as a non-root user: which databases need a command to read the marker and the log, on each OS.
  8. The marker lines of **Global Constraints**: each statement writes one line with the number in it, on the D32 versions.
  - A marker that doesn't hold is dropped, and that database relies on the fallback. If neither holds for MySQL 8.4, PostgreSQL 17 or MongoDB 7, stop and raise it: D32 can't pass for that database.
- [ ] **Step 1: Write the failing tests.**
  ```go
  func TestResolveMySQLLogPath(t *testing.T) {
      dir := t.TempDir()
      real := filepath.Join(dir, "real"); require.NoError(t, os.Mkdir(real, 0o755))
      link := filepath.Join(dir, "datadir"); require.NoError(t, os.Symlink(real, link))
      p, j := ResolveMySQLLogPath("./host.err", link+"/")
      assert.Equal(t, filepath.Join(real, "host.err"), p)
      assert.False(t, j)
      _, j = ResolveMySQLLogPath("stderr", link)
      assert.True(t, j)
      p, _ = ResolveMySQLLogPath("/var/log/mysql/error.log", link)
      assert.Equal(t, "/var/log/mysql/error.log", p)
  }

  func TestPostgresLogGlob(t *testing.T) {
      for _, tc := range []struct{ dir, data, name, dest, want string }{
          {"log", "/var/lib/pgsql/16/data", "postgresql-%a.log", "stderr", "/var/lib/pgsql/16/data/log/postgresql-*.log"},
          {"/var/log/postgresql", "/x", "postgresql-%Y-%m-%d_%H%M%S.log", "stderr", "/var/log/postgresql/postgresql-*-*-*_*.log"},
          {"/var/log/pg", "/x", "fixed.log", "stderr", "/var/log/pg/fixed.log"},
          {"log", "/var/lib/pgsql/16/data", "postgresql-%a.log", "csvlog", "/var/lib/pgsql/16/data/log/postgresql-*.csv"},
          {"/var/log/pg", "/x", "pg-%j", "jsonlog", "/var/log/pg/pg-*.json"},
      } {
          got, err := PostgresLogGlob(tc.dir, tc.data, tc.name, tc.dest)
          require.NoError(t, err)
          assert.Equal(t, tc.want, got)
      }
      _, err := PostgresLogGlob("log", "", "postgresql-%a.log", "stderr")
      require.EqualError(t, err, "log_directory is relative and data_directory is unknown")
      _, err = PostgresLogGlob("log", "/data", "*", "stderr")
      require.EqualError(t, err, "log_filename contains a glob character")
      _, err = PostgresLogGlob("/var/log/p*", "/data", "postgresql.log", "stderr")
      require.EqualError(t, err, "log_directory contains a glob character")
  }

  func TestPostgresPreset(t *testing.T) { /* stderr, csvlog, jsonlog, "stderr,jsonlog", syslog */ }
  func TestIsLocalAddress(t *testing.T) { /* 127.0.0.1, ::1, localhost, socket → true; 10.255.255.1 → false */ }
  func TestSameInstance(t *testing.T) { /* temp dirs as data directory and procRoot. A marker that matches → COLLECTABLE and the resolved directory; a data directory behind a symlink → the resolved one; no marker file (the bind-mounted socket: the database reports a directory pmm-agent doesn't have) → NOT_LOCAL; a marker with another value (another instance at the same path) → NOT_LOCAL; a clock marker 1 s off → COLLECTABLE, 10 s off → NOT_LOCAL; an empty marker with a PID file whose process start matches → COLLECTABLE, with no such process → NOT_LOCAL; a marker file with mode 0000 → NOT_READABLE (skipped as root); an empty DataDir → ERROR. A marker that is a FIFO with no writer, a symlink to a matching file outside, or a match after 64 KiB of padding → NOT_LOCAL within a second; a matching MarkerFile or PIDFile named "../x" → NOT_LOCAL. Each NOT_LOCAL reason says how to add the log by hand, and none contains the marker's content. */ }
  func TestUnitOfPID(t *testing.T) { /* fake procRoot: a cgroup v2 line for /system.slice/mysql.service → "mysql.service"; a cgroup v1 name=systemd line; a docker scope → ""; no such PID → "" */ }
  func TestDebianClusterLog(t *testing.T) { /* "16/main" → /var/log/postgresql/postgresql-16-main.log, true; "", "main", "16/main/x", "16/../x" → false */ }
  func TestPermissionHint(t *testing.T) { /* for each database on RHEL 9, Oracle Linux 9 and Ubuntu os-release: the command Step 0 recorded, naming the data directory and the log; the PostgreSQL one sets log_file_mode; "" where Step 0 found none is needed */ }
  ```
  Also write:
  - `TestDiscoverMySQL` with `sqlmock`, a temp data directory and a fake `procRoot`: `log_output=TABLE` (slow and general `NOT_COLLECTABLE`, with the reason "log_output does not include FILE"), `log_output=FILE,TABLE`, and a MariaDB `@@version` (`NOT_COLLECTABLE`, with the reason from the table above). Each response has one entry per requested kind. `log_error=stderr`, with a process in `mysql.service` whose `cwd` is the data directory: a journald entry with that unit and the `mysql_error` preset when the unit is allowed, and `NOT_ALLOWED` with a reason that names it and `log-sources.allowed-journald-units` when it isn't; with a `cwd` elsewhere, or `@@pid_file` outside the data directory, `NOT_COLLECTABLE`.
  - `TestDiscoverMySQLLogOutsideAllowList`: `@@slow_query_log_file` inside the data directory, and then in a second temp directory, with an allow-list that covers neither: both are `NOT_ALLOWED`, with a reason that names the file's directory and `log-sources.allowed-paths`. With the directory in the allow-list the entry is `COLLECTABLE`.
  - `TestDiscoverPostgreSQLLogOutsideAllowList`: the same for the relative default `log_directory` and for an absolute one. Add a case where `pg_settings` returns no `data_directory` row: `ERROR`, with the reason above, and no path.
  - `TestDiscoverRefusesReportedGlob`: `@@slow_query_log_file = '/var/log/mysql/*'` with `/var/log/mysql` allowed, a PostgreSQL `log_directory` of `/var/log/p*`, and a MongoDB path with a `?`: each is `NOT_COLLECTABLE`, with a reason that ends in "contains a glob character" and no path.
  - `TestDiscoverMongoDBSyslog`: the MongoDB resolver, given a `getCmdLineOpts` reply with destination `syslog`, returns `NOT_COLLECTABLE`. `TestLogPath`, in `agent/utils/mongodb`: `systemLog.path`, `--logpath x` and `--logpath=x` in `argv`, destination `syslog`, and a reply with none of them.
  - `TestLogDiscoveryRoundTrip`, in `agent/client/client_test.go`, with the real gRPC stream of `setup` (:83): the test server sends a `ServerMessage` with a `LogDiscoveryRequest`, the mocked `logDiscoverer` expects exactly that request `.Once()`, and the server receives an `AgentMessage` with its `LogDiscoveryResponse` and no `Unimplemented` status.
  - `TestLogDiscoveryDoesNotBlockRequestLoop`, modelled on `TestSetStateDoesNotBlockRequestLoop` (:329): while the discoverer blocks, a `GetVersionsRequest` sent after it is answered first; a third concurrent discovery gets an `AgentMessage` with a `LogDiscoveryResponse` payload and the status `ResourceExhausted`; and with both discoverers still blocked, `Done()` closes after the connection ends.
  - `TestLogDiscoveryResponseIsPublished`, in `managed/services/agents/channel/channel_test.go`, modelled on `TestServerRequest` (:163): `SendAndWaitResponse` with a `LogDiscoveryRequest` returns the `LogDiscoveryResponse` the fake agent sends. When the fake agent sends an empty `LogDiscoveryResponse` with the status `ResourceExhausted`, the caller gets that error, and the agent receives no `Unimplemented` message.
  - `TestDiscoverLive`, skipped unless `PMM_DEV_LOGDISCOVERY_TYPE` and `PMM_DEV_LOGDISCOVERY_DSN` are set: it runs `Discover` against a real database and prints the response. Step 4 runs it on the VMs, since pmm-managed's side comes in Task 3.
- [ ] **Step 2: Run them.** `make gen && cd agent && go test -v ./logdiscovery/ ./utils/mongodb/ ./client/... ./agents/mongodb/mongolog/internal/` and `cd managed && go test -v ./services/agents/channel/`. Expected: FAIL, and every test named above is in the output.
- [ ] **Step 3: Implement** the proto and the channel plumbing, the resolvers, `SameInstance`, the per-database discovery, the off-loop handler and the move of the mongolog helper.
- [ ] **Step 4: Run them again.** Same commands, then `make prepare-pr`. Expected: PASS. Then run `TestDiscoverLive` on the Step 0 VMs, with PMM's documented accounts (`SUPERUSER` for PostgreSQL), and for the D30 criterion:
  - **Ubuntu 24.04**, with MySQL, PostgreSQL (from apt) and MongoDB from their vendors' packages, in their default configuration and with the default allow-list: each log is found and `COLLECTABLE`, PostgreSQL's through `DebianClusterLog`.
  - **A RHEL 9-family OS**, with the same three databases and the default allow-list: with pmm-agent as root, each log is `COLLECTABLE`, PostgreSQL's inside its data directory.
  - **pmm-agent as a non-root user** (run the test as the `pmm-agent` user), on both: for each database Step 0 listed, the outcome is `NOT_READABLE` with a `PermissionHint` command. Run the command, and check that the outcome is `COLLECTABLE`, and still is after `logrotate -f`. Record the commands in this plan and in the docs.
  - **On both:** set PostgreSQL's `log_destination` to `csvlog` and then to `jsonlog`, and check that the files have the names `PostgresLogGlob` predicts. Record whether `pg_current_logfile()` needs anything more than the documented account (PMM-15585 AC).
- [ ] **Step 5: Commit.**
  ```bash
  git add api/agent agent managed/services/agents/channel version .mockery.yaml
  git commit -s -m "PMM-15584 Discover database log paths on pmm-agent"
  ```

### Task 3: Discovery in pmm-managed: requests, retries and reconnect

**Files:**
- Create:
  - `managed/services/agents/log_discovery.go` and `log_discovery_test.go` (the `LogDiscoverer`: one request, and applying its answer)
  - `managed/services/agents/log_reconciler.go` and `log_reconciler_test.go` (the queue, the workers and the scheduler)
  - `managed/models/log_collection_request_model.go`, `log_collection_request_helpers.go`, their reform file and tests
- Modify:
  - `api/management/v1/mysql.proto`: `string collect_logs` at the next free number in `AddMySQLServiceParams`, and `optional string collect_logs` in `UpdateMySQLServiceParams` (:109-179). Its values are a comma list of `error`, `slow` and `general`, or `none`. Add `repeated otel.v1.LogSource log_sources` and `repeated otel.v1.LogCollectionRequest log_collection_requests` at the next free numbers in `MySQLServiceResult` (:181-188).
  - `api/management/v1/postgresql.proto` and `api/management/v1/mongodb.proto`: `bool collect_logs` in the add params, `optional bool collect_logs` in the update params, and the same two result fields. `api/management/v1/service.proto`: the same two fields in `UpdateServiceResponse` (:75-82).
  - `api/otel/v1/otel.proto`:
    - `enum LogCollectionState { LOG_COLLECTION_STATE_UNSPECIFIED = 0; LOG_COLLECTION_STATE_PENDING = 1; LOG_COLLECTION_STATE_CONFIGURED = 2; LOG_COLLECTION_STATE_FAILED = 3; LOG_COLLECTION_STATE_NOT_LOCAL = 4; LOG_COLLECTION_STATE_NOT_COLLECTABLE = 5; }`
    - `message LogCollectionRequest { string service_id = 1; string kind = 2; LogCollectionState state = 3; string reason = 4; google.protobuf.Timestamp next_attempt_at = 5; google.protobuf.Timestamp updated_at = 6; }`
    - `DiscoverLogSources(DiscoverLogSourcesRequest{service_id, kinds}) → {log_sources, collection_requests}`
    - `CollectDefaultLogs(CollectDefaultLogsRequest{bool dry_run = 1; bool decline = 2;}) returns (CollectDefaultLogsResponse{repeated string service_ids = 1; repeated string skipped_service_ids = 2;})` at `POST /v1/otel/log-sources:collectDefault` (D2).
    - `ListLogSourcesResponse` gains `repeated LogCollectionRequest collection_requests = 2`, so the API and the UI show requests that have no source yet.
  - `managed/models/database.go`: one migration, numbered after `main`'s latest at merge time (131 at `95edead5cd`) and after plan 02's, with no column `DEFAULT` left behind (`managed/AGENTS.md`):
    - `CREATE TABLE log_collection_requests (service_id VARCHAR NOT NULL, kind VARCHAR NOT NULL, state VARCHAR NOT NULL, reason TEXT NOT NULL, discovered_preset VARCHAR NOT NULL, attempts INTEGER NOT NULL, next_attempt_at TIMESTAMP NOT NULL, claimed_until TIMESTAMP, created_at TIMESTAMP NOT NULL, updated_at TIMESTAMP NOT NULL, PRIMARY KEY (service_id, kind), FOREIGN KEY (service_id) REFERENCES services (service_id) ON DELETE CASCADE)`, and an index on `next_attempt_at`;
    - `CREATE TABLE log_collection_offers (service_id VARCHAR PRIMARY KEY REFERENCES services (service_id) ON DELETE CASCADE, accepted BOOLEAN NOT NULL, answered_at TIMESTAMP NOT NULL)`: one row per service whose collection somebody has chosen (D93);
    - No change to `log_sources`: plan 02, Task 3b creates it with the `time_zone` column that Task 5 uses.
  - `managed/services/management/mysql.go` (`addMySQL`, :63-219), `postgresql.go` (:36-194) and `mongodb.go` (:33-211): the add path below.
  - `managed/services/management/service_update.go` (`UpdateService`, :46-116) and `service_update_params.go` (`serviceChange`, :30-62; the per-type converters from :90): the update path below.
  - `managed/services/management/deps.go` and `.mockery.yaml` (:38-50): a `logDiscoverer` interface with `ReconcileNow` and `Request`; `service.go` (`ManagementService`, :39-62; `NewManagementService`, :83-97) takes it.
  - `managed/services/agents/handler.go`: `NewHandler` (:60-71) takes the `LogDiscoverer`; in `Run`, after `register` succeeds (:78) and next to `RequestStateUpdate` (:97), call `logDiscovery.RequestAgent(agent.id)`, which only queues. Not from `authenticate`: it runs inside `register`'s transaction (`registry.go:282-283`), before the connection's channel exists (:342).
  - `managed/services/otel/log_sources_grpc.go`: the `DiscoverLogSources` and `CollectDefaultLogs` handlers; `RemoveLogSources` also deletes the request of each removed discovered source, in the same transaction; `ListLogSources` returns the requests. `managed/services/otel/deps.go` and `.mockery.yaml`: a `logDiscoverer` interface with `ReconcileNow`, which the `OtelService` server takes.
  - `managed/cmd/pmm-managed/main.go`: build the `LogDiscoverer` next to `serviceInfoBroker` (:1062), pass it to `NewManagementService` (:330), `NewHandler` (:1121) and the `OtelService` server, and start its workers and its scheduler on every replica.

**Interfaces:**
- Consumes `models.UpsertLogSource`, `FindLogSources` and `RemoveLogSources` (plan 02, Task 3b), `(*Settings).IsOtelCollectorEnabled()` (plan 01), and `LogDiscoveryRequest`/`Response` from Task 2.
- Produces:
  - **Model:** `models.LogCollectionRequest` and:
    - `state` is stored as `pending`, `configured`, `failed`, `not_local` or `not_collectable`, and shown in the API as the `LogCollectionState` name: `failed` is `LOG_COLLECTION_STATE_FAILED`.
    - `func SetLogCollectionKinds(q *reform.Querier, serviceID string, kinds []string) ([]*LogCollectionRequest, error)`: inserts a `pending` row, with `next_attempt_at = now`, for each kind that has none; deletes the rows of kinds not listed, together with their discovered sources; an empty list removes them all. Sources added by hand are not touched. It returns the service's rows.
    - `func FindDueLogCollectionRequests(q *reform.Querier, now time.Time) ([]*LogCollectionRequest, error)`, `func FindLogCollectionRequests(q *reform.Querier, serviceIDs []string) ([]*LogCollectionRequest, error)`, and `func LogCollectionKind(discovery string) string`, which maps a source's `discovery` (`mysql_error`, `mysql_slow`, `mysql_general`, `postgresql`, `mongodb`, `valkey`) to its kind.
  - `type LogDiscoverer struct{ r *Registry; db *reform.DB; send func(ctx context.Context, pmmAgentID string, req *agentv1.LogDiscoveryRequest) (*agentv1.LogDiscoveryResponse, error); now func() time.Time; spread func(time.Duration) time.Duration }`. `send` is the registry's channel in production (`SendAndWaitResponse`) and a fake in tests; `now` and `spread` are injected so tests get exact times.
  - `func (d *LogDiscoverer) ReconcileNow(ctx context.Context, serviceID string) ([]*models.LogSource, []*models.LogCollectionRequest, error)`: one reconcile of one service, synchronously, with a 5 s timeout. It returns what is stored afterwards. A discovery that fails is not a Go error: it is recorded in the rows. The error is for a failing PostgreSQL only.
    1. In a short transaction it locks the service's request rows (`SELECT … FOR UPDATE`), takes those whose `claimed_until` is empty or has passed, sets it two minutes ahead as a claim, and commits. A row another pass has claimed is skipped until that pass applies its answer or the claim runs out. With no row taken there is nothing to do: a removal in between is honoured.
    2. With no transaction open, it builds the request from the service's exporter agent, the way `serviceInfoRequest` does (`managed/services/agents/service_info_broker.go:50`), and sends it. A pmm-agent older than `version.CollectLogsSupportVersion` is never sent the request: the answer is an error with "log discovery needs pmm-agent 3.14.0 or newer". A pmm-agent that is not connected is an error too.
    3. In a second transaction it locks the rows again, keeps those that still carry its claim, clears the claim, and builds the request again. If that equals the request it sent (`proto.Equal`), it applies the answer with `applyDiscovery`. If not, the service's connection or kinds changed during the round trip: the answer is dropped, and the rows are due at once.
    4. It calls `RequestStateUpdate` for the pmm-agent only when a source was created, removed or changed.
  - `func (d *LogDiscoverer) Request(serviceID string)` and `RequestAgent(pmmAgentID string)`: queue a reconcile and return at once. `Request` queues one service. `RequestAgent`, called when a pmm-agent connects, queues every service of that pmm-agent that has requests, whatever their state. The queue holds each service once.
  - `func (d *LogDiscoverer) Run(ctx context.Context)`: the workers, on every replica. At most 10 pmm-agents are reconciled at once, the bound `UpdateAgentsState` uses (`state.go:113`), and a pmm-agent's services run one after another. So a fleet that reconnects together, as after a PMM Server restart (D32), is worked off 10 at a time.
  - `func (d *LogDiscoverer) RunScheduler(ctx context.Context)`, on every replica. Every minute it queues the services that have a request whose `next_attempt_at` has passed and whose pmm-agent is connected to this replica: in HA a replica reaches only its own pmm-agents (`registry.go:614`). A request whose pmm-agent is connected nowhere is left alone, without counting an attempt, until the reconnect.
  - **While OTEL is off** (`IsOtelCollectorEnabled()` is false; D80): the workers and the scheduler do nothing, and `ReconcileNow` returns the stored rows without a round trip. A scheduler pass that finds OTEL on after a pass that found it off queues every service of this replica's pmm-agents once, due or not.
  - `func applyDiscovery(q *reform.Querier, service *models.Service, pmmAgentID string, rows []*models.LogCollectionRequest, entries []*agentv1.LogDiscoveryEntry, now time.Time) (changed bool, err error)`, unexported and called only by `ReconcileNow`. A discovered source is identified by its service and its `discovery`, not by its path. For each kind:

    | Answer | That kind's discovered source | State | Next attempt |
    |---|---|---|---|
    | `COLLECTABLE`; `NOT_READABLE` or `NOT_FOUND` with a path | created, kept or replaced | `configured`; the reason is the agent's hint, if any | 1 hour |
    | `NOT_COLLECTABLE` | removed | `not_collectable` | 1 hour |
    | `NOT_ALLOWED` | removed | `failed` | backoff |
    | `NOT_LOCAL` | kept on the first answer, removed on the second in a row | `not_local` | 1 minute after the first, then 1 hour |
    | `NOT_READABLE` with no path | unchanged | `failed` | backoff |
    | `ERROR`, a timeout, pmm-agent not connected or too old | unchanged | `failed` | backoff |

    - **Backoff:** `attempts` counts the failures in a row. The delay is 1, 2, 4, 8 and then 10 minutes for the first ten, and one hour after that, each spread by ±20 % so requests that failed together don't retry together. Any other state resets `attempts`.
    - **Created, kept or replaced:** a stored source whose kind, path and units match the entry is kept. A different one is removed and the new one created, because the path is part of the unique key. The source's `time_zone` follows the entry, unless `time_zone_set_by_admin` is true: then an Admin's zone stays (D62).
    - **Preset:** the row's `discovered_preset` is the preset discovery reported last. A new source gets the entry's preset. A stored source whose preset differs from `discovered_preset` was changed by an Admin, and keeps its preset, also when it is replaced. When the entry's preset differs from `discovered_preset`, the log format changed, and the source gets the entry's preset.
    - **Same path:** before it creates a source, it looks for one with the same collector, kind, path and units (`FindLogSources` by pmm-agent and path). A source added by hand is never changed: when it is bound to this service the kind is `configured`, with the reason "collected by a source added by hand"; otherwise the kind is `failed`, with the reason "the path is already collected by another log source (<owner>)". A discovered source of another service keeps the path, and this kind is `failed` with the same reason.
    - A source with an empty `discovery`, added by hand, is never touched.
    - `configured` says that the source exists; whether lines arrive is the source's own state (plan 02's `LogSourceState`), which the API and the UI show with it.
  - **The add path** (`addMySQL` and the two others):
    - Inside the add transaction, after the exporter agent row is created and outside the `if !req.SkipConnectionCheck` block (`mysql.go:127`), call `SetLogCollectionKinds` whenever `collect_logs` is set, `none` and `false` included, and the service's node is the pmm-agent's node. So `--skip-connection-check` stores the request too.
    - A service on another node (a remote add) gets no rows. The response carries one `LogCollectionRequest` per kind, in state `LOG_COLLECTION_STATE_NOT_LOCAL`, with the reason "the service is on another node than pmm-agent"; it is not stored and never retried.
    - After the commit, call `ReconcileNow`, and put what it returns into `log_sources` and `log_collection_requests`. While OTEL is off these are the `pending` rows, with the reason "OTEL is turned off; this log is collected once an Admin turns it on".
    - **Nothing in discovery fails the add.** When `ReconcileNow` returns an error, the handler logs it and answers with the rows `SetLogCollectionKinds` returned.
    - A request that asks for a kind always gets at least one `LogCollectionRequest` back. pmm-admin relies on that to tell an older server (Task 4).
  - **The update path** (`UpdateService`):
    - `serviceChange` gains `collectLogs *[]string`; nil leaves the requests as they are. Inside the transaction, when it is set, call `SetLogCollectionKinds`, under the add path's rule for a service on another node: no rows, and the same answer. So `pmm-admin update` turns collection on for a service added before this feature, changes the MySQL kinds, and turns it off (`none`, `--no-collect-logs`), which removes the requests and their discovered sources.
    - After the commit, and not on a dry run: call `ReconcileNow` when `collectLogs` was set, and `Request(serviceID)` when `connectionChanged` (:70, :304), which is true for a new address, port, socket, credentials or TLS setting.
  - **`CollectDefaultLogs`** (D2, D93): the candidates are the `mysql`, `postgresql` and `mongodb` services whose node is the node of the pmm-agent of one of their agents, the add path's rule, that have no `log_collection_requests` row and no `log_collection_offers` row, are not `pmm-server-postgresql` (plan 02 already collects `/srv/logs/postgresql.log`), and whose pmm-agent is at `version.CollectLogsSupportVersion` or newer, so no request is made that can only fail. Services that pass every rule but the version are returned in `skipped_service_ids`, so the offer can name them; they get no row, so they are offered once their pmm-agent is upgraded. With `dry_run` it lists the candidates and changes nothing. With `decline` it stores a declined row for each candidate. Otherwise it calls `SetLogCollectionKinds` with D2's default kinds (MySQL `error`, the others `log`) for each candidate, `Request`s each, stores an accepted row, and lists them.
  - **The answer per service** (D93): `SetLogCollectionKinds` also upserts the service's `log_collection_offers` row, so a choice made with `pmm-admin add` or `update`, `--collect-logs=none` included, is never offered again. There is no settings flag for the offer. The row's `accepted` is false when the kinds are empty.
  - **`DiscoverLogSources`:** calls `SetLogCollectionKinds` with the stored kinds plus the requested ones, under the same rule for a service on another node, then `ReconcileNow`. So what it creates is reconciled like any other request.
  - **`RemoveLogSources`** on a discovered source deletes that kind's request, so the reconciler does not recreate it. `pmm-admin update … --collect-logs`, or `DiscoverLogSources`, asks for it again.

- [ ] **Step 1: Write the failing tests.** Every mock is built with mockery's `newMockX(t)` and given exact arguments and `.Once()`.
  - In `managed/models` (`testdb.Open`, because the tests cover the migration, the keys and the cascade): `TestLogCollectionSetKinds` (insert, keep, delete with the discovered source, leave the hand-added source), `TestLogCollectionRequestsCascadeWithService`.
  - In `managed/services/agents` (sqlmock, and a fake `send`):
    - `TestLogCollectionApplyCreatesSource`: an error-log entry gives one `log_sources` insert with `discovery='mysql_error'`, the `mysql_error` preset and the service id, and the row becomes `configured` with `next_attempt_at` one hour ahead.
    - `TestLogCollectionTwoLocalMySQLGetSeparateSources`: two services, two inserts, distinct `service_id`.
    - `TestLogCollectionPerKindState`: `error` is `COLLECTABLE` and `slow` is `NOT_COLLECTABLE`; the rows are `configured` and `not_collectable`.
    - `TestLogCollectionStoresRequestBeforeDiscovery`: the claim is committed before `send` is called, and no transaction is open during it.
    - `TestLogCollectionClaimIsExclusive`: rows with a `claimed_until` in the future are not sent and not changed; with one in the past they are. `TestLogCollectionDropsStaleAnswer`: the exporter agent's address changes while `send` waits; no source and no state changes, the claim is cleared, and `next_attempt_at` is now.
    - `TestLogCollectionCollectsAfterDatabaseReturns`: `send` answers `ERROR` (state `failed`, `attempts` 1, next attempt one minute ahead); the next call answers `COLLECTABLE` and the state becomes `configured` with one source and `attempts` 0.
    - `TestLogCollectionBackoffIsCapped`: after 4 failures the delay is 8 minutes, after 5 to 10 it is 10 minutes, after 11 it is one hour; with the real `spread`, 1,000 delays of 10 minutes all lie between 8 and 12 minutes and are not all equal.
    - `TestLogCollectionFollowsPathChangedWhileConfigured`: a `configured` row; the entry has a new path; the old source is replaced by one with the new path (one row, not two).
    - `TestLogCollectionPathMovedOutsideIsNotFollowed`: the entry is `NOT_ALLOWED`; the source is removed and the row is `failed` with the agent's reason.
    - `TestLogCollectionRemovesObsoleteSource`: `slow` is `NOT_COLLECTABLE` ("slow_query_log is OFF"); the `mysql_slow` source is removed, and the row is `not_collectable` with that reason.
    - `TestLogCollectionKeepsSourcesOnError`: `send` times out; no source changes.
    - `TestLogCollectionNotLocalRemovesOnSecondAnswer`.
    - `TestLogCollectionLeavesManualSources`: a source added by hand for the same service stays when its discovered sibling is removed.
    - `TestLogCollectionSamePathManualSourceWins` and `TestLogCollectionSamePathSecondServiceFails`: no update or delete of the existing source, and the exact reason.
    - `TestLogCollectionKeepsAdminPreset`: a stored source whose preset differs from `discovered_preset` keeps it when kept and when replaced. `TestLogCollectionFollowsFormatChange`: the entry's preset differs from `discovered_preset`, and the source gets it.
    - `TestLogCollectionRemovedSourceIsNotRecreated`: after the request row is deleted, `ReconcileNow` and a scheduler pass send nothing and insert nothing.
    - `TestLogDiscoveryRefusesOldAgent`: with a pmm-agent at 3.13.0, `send` is not called, and the row is `failed` with "log discovery needs pmm-agent 3.14.0 or newer"; at 3.14.0 it is called.
    - `TestLogCollectionReconnectQueuesAgentOnce`: `RequestAgent` twice for one pmm-agent gives one pass over its rows, whatever their state. `TestLogCollectionFanOutIsBounded`: with 50 queued pmm-agents and a blocking `send`, at most 10 calls are in flight.
    - `TestLogCollectionReconcileStartsAfterRegister` (in `handler_test.go`): `Run` calls `RequestAgent` after `register` returns, and the request is sent on the new connection.
    - `TestLogCollectionSchedulerPicksDueRows`: only a service with a row whose `next_attempt_at` has passed is queued, and another service of the same node, in backoff, is not sent; a row whose pmm-agent is not connected to this replica is left as it is.
    - `TestLogCollectionOtelOffStoresOnlyRequest`: with OTEL off, `ReconcileNow` returns the `pending` rows, `send` is not called, and there is no insert into `log_sources` or `agents`. `TestLogCollectionOtelOnCollectsPending`: the scheduler pass after OTEL is turned on reconciles the same rows and a `configured` row that is not due; the pass after it sends nothing.
  - In `managed/services/management` (sqlmock, the mocked `logDiscoverer`):
    - `TestLogCollectionAddMySQLStoresRequests`: `collect_logs: "error,slow"` gives two inserts inside the add transaction, then `ReconcileNow` once, after the commit; its result is in the response.
    - `TestLogCollectionSkipConnectionCheckStoresRequest`: with `skip_connection_check`, the rows are stored and `ReconcileNow` is called.
    - `TestLogCollectionDiscoveryFailureDoesNotFailAdd`: `ReconcileNow` returns an error; the add succeeds, and the response has the `pending` rows.
    - `TestLogCollectionRemoteServiceNoRequest`: a service on another node gets no insert, no `ReconcileNow`, and one `NOT_LOCAL` entry with the exact reason, on add and on update.
    - `TestLogCollectionAddNoneStoresNoRequest`: `collect_logs: "none"`, and `false` for PostgreSQL, store no request and one declined offer row.
    - `TestLogCollectionUpdateSetsKinds`, `TestLogCollectionUpdateNoneRemoves`, `TestLogCollectionUpdateConnectionChangeQueues` (`Request` once when the address changes, and not when only a label does), `TestLogCollectionUpdateDryRunDoesNothing`.
  - `TestLogDiscoveryKeepsAdminTimeZone`: a discovered PostgreSQL source with `time_zone_set_by_admin` true and the zone `Asia/Tokyo` keeps it when an answer reports `Europe/Prague`; with the flag false, it takes `Europe/Prague`.
  - In `managed/services/otel`, `TestLogCollectionDefaultForExistingServices` (with `testdb.Open`, since the candidate query is what it tests): fixtures with a local MySQL, a local PostgreSQL and a local MongoDB on a 3.14.0 pmm-agent, a MySQL whose pmm-agent is on another node, `pmm-server-postgresql`, a local ProxySQL, a local MySQL on a 3.13.0 pmm-agent, and a local PostgreSQL that already has a request. `dry_run` lists exactly the first three, returns the MySQL on the 3.13.0 pmm-agent in `skipped_service_ids`, and writes nothing; a plain call creates their rows (`error`, `log`, `log`) and accepted offer rows, and queues three `Request`s; `decline` on a fresh database stores declined offer rows only. `TestLogCollectionOfferAfterAgentUpgrade`: after an answer, upgrading the 3.13.0 pmm-agent's version makes its MySQL, and nothing else, a candidate (D93). `TestLogCollectionNoneIsNotOffered`: a service added with `collect_logs: "none"` is never a candidate. Also `TestLogCollectionRemoveSourceRemovesRequest`, `TestLogCollectionDiscoverStoresRequests`.
- [ ] **Step 2: Run them.** `make gen && cd managed && go test -v ./models/ ./services/agents/ ./services/management/ ./services/otel/ -run 'LogDiscovery|LogCollection'`. The `models` tests need the development PostgreSQL. Expected: FAIL, and every test named above is in the output.
- [ ] **Step 3: Implement** everything listed above.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS. Then write api-tests, each asserting one definite result. They turn OTEL on through the settings API first, and restore the setting afterwards:
  - `api-tests/management/mysql_test.go`, and the PostgreSQL and MongoDB equivalents: an add with `collect_logs` for a database that is not on the pmm-agent's host returns no log source and a `log_collection_requests` entry in state `LOG_COLLECTION_STATE_NOT_LOCAL`; with `collect_logs: "none"` (or `false`) it returns neither field.
  - `api-tests/otel/log_sources_test.go`, skipped in HA, where PostgreSQL is external: `DiscoverLogSources` for the server's own `pmm-server-postgresql` service returns the kind `log` in state `LOG_COLLECTION_STATE_FAILED`, with Task 2's reason for a missing `data_directory` row: its exporter connects as the pmm-managed role, which is not a superuser (`managed/models/database.go:1569`, `:1997`) [I: Task 2's spike, item 6; if that role sees `data_directory`, the state is `LOG_COLLECTION_STATE_NOT_COLLECTABLE`, for `logging_collector=off`]. It creates no source and leaves plan 02's source for `/srv/logs/postgresql.log` unchanged. The test then turns the request off with `UpdateService`.
  - `TestLogDiscoveryCollectable`, in the same file, skipped unless `PMM_DEV_API_TESTS_LOCAL_SERVICE` names a service whose database runs on its pmm-agent's host: the api-tests workflow has only the `pmm-server` container, so Task 4, Step 4 runs it. `DiscoverLogSources` returns the kind in state `LOG_COLLECTION_STATE_CONFIGURED` and one discovered log source with a path; `ListLogSources` shows it in `LOG_SOURCE_STATE_COLLECTING` within two minutes; `RemoveLogSources` then removes the source and its request.
  - `api-tests/management/update_service_test.go`: an update with `collect_logs` set stores the request; one with `none` removes it.
- [ ] **Step 5: Commit.**
  ```bash
  git add api managed api-tests .mockery.yaml
  git commit -s -m "PMM-15584 Create log sources when adding a database"
  ```

### Task 4: `--collect-logs` on `pmm-admin add` and `update` for `mysql|postgresql|mongodb` (D2)

**Files:**
- Create:
  - `admin/commands/management/collect_logs.go` and `collect_logs_test.go`
  - `admin/commands/management/add_postgresql_test.go`
- Modify:
  - `admin/commands/management/add_mysql.go`: `CollectLogs string \`default:"error" help:"Database logs to collect from this host: error,slow,general or none"\`` in `AddMySQLCommand` (:94-130), passed into the body (:210-251)
  - `admin/commands/management/add_postgresql.go` and `add_mongodb.go`: `CollectLogs bool \`default:"true" negatable:"" help:"Collect the database log from this host"\``
  - `admin/commands/management/update_mysql.go`, `update_postgresql.go` and `update_mongodb.go`: the update commands embed the add commands (`update_mysql.go:31-34`), so they get the flag; send `collect_logs` only when `typed["collect-logs"]` is set (`update.go:66-95`)
  - the result templates of the add and update commands: a "Logs:" block from `log_sources` and `log_collection_requests`
  - `admin/helpers/helpers.go` (:34-52): split the comparison out of `ServerVersionLessThan` as `func VersionLessThan(serverVersion, minVersion string) (bool, error)`, which `ServerVersionLessThan` calls
  - the docs pages for `pmm-admin add` and `update`, the page on database logs, and `documentation/docs/release-notes/next.md` (D36)
- Test:
  - `admin/commands/management/add_mysql_test.go`, `add_mongodb_test.go`, `update_test.go`

**Interfaces:**
- Consumes the `collect_logs` body fields and the two result fields (Task 3), `version.CollectLogsSupportVersion` (Task 2), `helpers.ServerVersionLessThan` (`admin/helpers/helpers.go:35`), which reads `ServerVersion` from the local pmm-agent's status (`admin/agentlocal/agentlocal.go:77`), and `commands.TypedFlags` (`admin/commands/helpers.go:35`).
- Produces, in `collect_logs.go`:
  - `type CollectLogsGate struct { typed map[string]bool; serverLessThan func(minVersion string) (bool, error) }`, embedded in the three add commands, with unexported fields that Kong skips, as in `UpdateCommonFlags`. `serverLessThan` is `helpers.ServerVersionLessThan` unless a test sets it.
    - `func (g *CollectLogsGate) SetTypedFlags(names map[string]bool)` lets an add command learn whether `--collect-logs` was typed (`admin/cli/cli.go:90-117`). Keep the method on the embedded gate, not on the add commands: the update commands embed an add command next to `UpdateCommonFlags`, and a second `SetTypedFlags` at the same depth would be ambiguous and silently take the method away from them. One level deeper, `UpdateCommonFlags`' method wins, and the update commands read `typed["collect-logs"]` from it.
  - `func (g *CollectLogsGate) decide() (send bool, serverTooOld bool)`:
    - the server is older than `version.CollectLogsSupportVersion`: don't send. `serverTooOld` is true;
    - the server is that version or newer: send;
    - **the version can't be learned** (no local pmm-agent, as with `--server-url` and both IDs given, or pmm-agent not connected): send. A 3.13.0 server drops the unknown field without an error (`DiscardUnknown`, `managed/cmd/pmm-managed/main.go:421`), so sending is harmless. When kinds were asked for, a response with no `log_sources` and no `log_collection_requests` then means the server ignored the field, and counts as `serverTooOld`. With `none` or `--no-collect-logs` both are empty on every server, and nothing is inferred.
  - **What is printed**, in text output:
    - `serverTooOld`: "log collection needs PMM Server 3.14.0 or newer" when the flag was typed, nothing on the default. `add` still adds the service and exits 0. `update` with a typed `--collect-logs` fails with that message, because it was asked for exactly that.
    - otherwise the "Logs:" block lists each source with its path and preset, and each request with its state and reason. On the default it leaves out requests that are `pending` (OTEL is off) or `not_local`, so adding a remote service or using a server with OTEL off prints nothing new. With the flag typed it lists everything.
    - `--json` output always carries both fields.

- [ ] **Step 1: Write the failing tests.** The command tests parse real arguments with Kong and run against a fake server that records the request body (the pattern of `runUpdateWithResponse`, `update_test.go:101`), with `--pmm-agent-id` and `--node-id` given, and `serverLessThan` set to `func(min string) (bool, error) { return helpers.VersionLessThan(<server version>, min) }`.
  - `TestAddMySQLCollectLogsDefault`: with server `3.14.0`, the body has `"collect_logs": "error"`.
  - `TestAddMySQLCollectLogsNone`: the value is `"none"`.
  - `TestAddMySQLCollectLogsSkippedOn3_13Server`: with server `3.13.0`, the newest version that must be refused (D36), the body has no `collect_logs` and the output has no "Logs" text. With an explicit `--collect-logs=slow`, the body still has none, and the output is exactly "log collection needs PMM Server 3.14.0 or newer". With `3.14.0-rc1` and `3.14.0` the field is sent.
  - `TestAddMySQLCollectLogsUnknownServerVersion`: `serverLessThan` returns an error; the field is sent. With a response that has neither result field and an explicit flag, the "needs PMM Server" message is printed; with a response that has a request, or with `--collect-logs=none`, it isn't.
  - `TestAddPostgreSQLCollectLogsDefault` and `TestAddPostgreSQLNoCollectLogs` (`--no-collect-logs` gives `false`); the same two for MongoDB.
  - `TestUpdateMySQLCollectLogsOnlyWhenTyped` (in `update_test.go`): `update mysql name --log-level=debug` sends no `collect_logs`; `--collect-logs=none` sends `"none"`; against a 3.13.0 server the command fails with the message.
  - `TestUpdateCommandsKeepTypedFlagsSetter`: each update command still satisfies `cli.TypedFlagsSetter`, and `SetTypedFlags` fills `UpdateCommonFlags.typed`.
  - `TestCollectLogsResultTemplate`: a configured source, a `failed` request with a hint, and a `pending` one; with the flag typed all three are under "Logs:", on the default the `pending` one is not.
  - `TestVersionLessThan` (in `admin/helpers`): `3.13.0` and `3.13.5` are less than `3.14.0-0`; `3.14.0`, `3.14.0-rc1` and `3.15.0` are not.
- [ ] **Step 2: Run them.** `cd admin && go test -v ./commands/... ./helpers/... ./cli/...`, with no `-run` filter. Expected: FAIL, and every test named above is in the output.
- [ ] **Step 3: Implement** the flags, the gate, the update wiring and the templates.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS. Then on CHAOS VMs with MySQL 8.4, PostgreSQL 17 and MongoDB 7 (`pmm-qa:chaos-docker-provisioning`), with OTEL turned on, check the acceptance criteria of PMM-15584/85/86:
  - a default add creates the source; once it reports `COLLECTING`, write a marker line (**Global Constraints**) and find it in the `logs` table within 1 minute, labelled with the service. Then run Task 3's `TestLogDiscoveryCollectable` against that service;
  - with OTEL turned off, a default add prints nothing about logs, `pmm-admin list` shows no `otel_collector` agent, and after OTEL is turned on the marker arrives within two minutes;
  - upgrade a PMM Server 3.13.0 that monitors a local MySQL, PostgreSQL and MongoDB to this build, where OTEL is then on (D80): Settings → OTEL offers to collect the error logs of the three services (plan 03, Task 4c); accepting gives each its source, and a marker arrives. On a second such server, declining leaves them without a source, the offer doesn't come back for those services, and the Inventory action collects one of them;
  - for one of them, `pmm-admin update mysql <name> --collect-logs=none` removes the source and it does not come back after an hour, and `--collect-logs=error` starts collection again;
  - a remote add prints nothing on the default, and the `not_local` reason with the flag typed;
  - with the database stopped, `pmm-admin add … --skip-connection-check` adds the service and prints the request as `failed`; after the database starts, a marker arrives within the time the release criterion gives, with no user action;
  - restart pmm-agent: the source goes back to `COLLECTING` with no user action, and a marker written after the restart arrives;
  - a pmm-admin from this build against a PMM Server 3.13.0: the service is added, and an explicit `--collect-logs` prints the "needs PMM Server" message;
  - with pmm-agent running as the `pmm-agent` user, the reason printed for a database Task 2 listed gives its command, and after running it the marker arrives within the time the release criterion gives.
- [ ] **Step 5: Commit.**
  ```bash
  git add admin documentation
  git commit -s -m "PMM-15584 Collect database logs by default on add"
  ```

### Task 5: Database log presets

**Files:**
- Create:
  - `managed/services/otel/presets/builtin/mongodb_json.yml`
  - `managed/services/otel/presets/builtin/mysql_slow.yml`
  - `managed/services/otel/presets/builtin/mysql_general.yml`
  - `managed/services/otel/presets/builtin/postgres_csv.yml`
  - `managed/services/otel/presets/builtin/postgres_json.yml`
  - `managed/services/otel/presets/testdata/<name>/input.log` and `expected.json`, one sample per supported version:
    - MongoDB 6, 7, 8;
    - MySQL and Percona Server for MySQL 8.0 and 8.4 for `mysql_slow` and `mysql_general`; a MySQL 5.7 sample for plan 02's `mysql_error`;
    - PostgreSQL 13–18 for csv, 15–18 for json; for plan 02's `postgres` preset, a PostgreSQL 18 sample, one sample with PostgreSQL's default `log_line_prefix` (`%m [%p] `) and one with Debian's (`%m [%p] %q%u@%d `) [I]
- Modify:
  - `managed/services/otel/presets/validate_test.go` (`TestBuiltInsLoad`, adding the five names)
  - `managed/services/agents/otelcollector.go` (plan 02, Task 4) and its test: the time-zone rule below

**Interfaces:**
- Every preset keeps the record when a parser doesn't match (`on_error: send`), so an unexpected line is stored unparsed, not dropped.
- The parsing rules (PMM-15587). Each rests on stanza behaviour marked [I]; Step 0 checks it at the pinned collector version, and the fallback applies if it fails:
  - **`mongodb_json`:** `json_parser`. Timestamp from `t.$date` (RFC 3339, with its offset). Severity from `s`: F→fatal, E→error, W→warn, I→info, D1–D5→debug. Body from `msg`. `move` `c`, `id` and `ctx` to `attributes["mongodb.component"]`, `["mongodb.id"]` and `["mongodb.context"]`. `attr` stays an attribute.
  - **`mysql_slow`,** in this order:
    1. a built-in `filter` drops the three header lines that `mysqld` writes when it opens the file (`…, Version: … started with:`, `Tcp port: …`, `Time  Id Command  Argument`). It comes first, so a header after `FLUSH LOGS` or a restart is not glued to the entry before it;
    2. `recombine` with `is_first_entry: body matches "^# Time: "` and a `force_flush_period`, so the last entry is not held back [I]. It sets no `source_identifier`: plan 02's operator check refuses that key in a preset, and the default, `attributes["log.file.path"]`, keeps each file's lines apart (plan 02, Task 6);
    3. `regex_parser` for `# Time:`, `# User@Host:` and `# Query_time:`. The time is ISO 8601 with `Z` or an offset, so it needs no zone.
    - *Fallback,* if `recombine` can't do this: the lines arrive as separate records, the `# Time:` line parsed and the others kept as they are; the docs say so.
  - **`mysql_general`:** the same header `filter` first; then `recombine` where a line that doesn't start with an ISO timestamp continues the previous entry; then a tab-separated `regex_parser` into time, thread id, command and argument.
  - **`postgres_csv`:**
    1. `recombine` with `is_first_entry` on the record's first column: a line that starts with `log_time` (`^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d{3} \S+,`). A quoted field may contain newlines, and `recombine` can't count quotes, so a continuation line that itself starts like a `log_time` splits the record; the two halves are then kept unparsed.
    2. `csv_parser` with the 26-column header of PostgreSQL 14 and newer; if it fails, a second `csv_parser` with the 24-column header of 13, run only when the first set no attribute (`if:` on the operator, or a `router` with a `default` route) [I: the `if` field, and `csv_parser` on a body with newlines inside quotes].
    3. **Fallback route,** for any other column count, such as a future version: a `regex_parser` takes `log_time` from the first column and keeps the whole record as the body, so the record still has its time and is never dropped.
    - *Fallback,* if `csv_parser` can't read a recombined record: every record takes the fallback route, and discovery's preference for `jsonlog` is the documented way to get parsed fields.
  - **`postgres_json`:** `json_parser`; severity from `error_severity`; body from `message`; time from `timestamp`.
  - **Time zones.** MySQL and MongoDB write an offset or `Z`, which parses as it is. PostgreSQL writes a zone abbreviation (`2026-12-13 10:15:30.123 CET`) in `%m`, in csvlog's `log_time` and in jsonlog's `timestamp` [I]. An abbreviation is ambiguous, and Go's `time` resolves one only when it belongs to the process's own zone [I], so the presets never parse it:
    - `postgres_csv` and `postgres_json` cut the timestamp without the abbreviation and parse it with a layout that has no zone, as plan 02's `postgres` does;
    - the zone is `log_timezone`, which discovery reads (`LogDiscoveryEntry.time_zone`, Task 2) and pmm-managed stores on the source (`log_sources.time_zone`, Task 3);
    - `otelCollectorConfig` follows the roadmap's time-zone rule: it adds `location: <time_zone>` to every `timestamp` block of a source's operators only when the source, discovered or added by hand (D62), has a `time_zone` that `time.LoadLocation` accepts [I: stanza's `location` setting]. Any other source's operators are sent unchanged, whatever its preset, and its times are read in the collector's own zone;
    - in the hour a zone repeats when daylight saving ends, a timestamp can be an hour off. The docs say so, and that `log_timezone = 'UTC'` avoids it.
    - *Fallback,* if `location` doesn't work at the pinned version, or the collector can't load IANA zones on a host without `tzdata` and the OCB build can't embed them (`-tags timetzdata`): no `location` is sent and `time_zone` stays unused, so every PostgreSQL log is read in the collector's own zone. The docs then say that its times are right only when `log_timezone` is the host's zone.

- [ ] **Step 0: Spike [I].** With plan 02's harness and the pinned collector binary, check each of these and record the result in this task. Where one fails, switch that preset to its fallback before writing the tests.
  1. A `timestamp` block with a zone-less layout and `location: Europe/Prague` gives the right UTC instant on a host in another zone. Also record what `%Z` does with an abbreviation that isn't the host's.
  2. The collector binary loads an IANA zone on a host with no `/usr/share/zoneinfo`; if not, whether the OCB manifest can add the `timetzdata` build tag.
  3. `recombine`: `is_first_entry` and `force_flush_period` behave as above, and the last entry is flushed.
  4. `csv_parser` reads a recombined body with a quoted field that holds newlines, commas and doubled quotes.
  5. A parser's `if:` field, or a `router` with a `default` route, expresses "try the next header".
  6. A `filter` before `recombine` drops the header lines, and operators run in the listed order.
  7. PostgreSQL 13, 14 and 18: the csvlog column counts (24, 26, 26) and the jsonlog keys; the time format in `%m`, csvlog and jsonlog.
  8. Every slow-log entry starts with `# Time:` on MySQL and Percona Server for MySQL 8.0 and 8.4.
- [ ] **Step 1: Write the failing tests.** Add the testdata, including:
  - a multi-line slow-log entry, and a slow log with the header lines in the middle (a restart), which must give the entries before and after it and no header record;
  - a multi-line general-log statement;
  - a csvlog record with a field that holds a newline, a comma and a doubled quote; a 13 record and an 18 record; a record with one column more than any known header, which must keep its time and its whole text;
  - PostgreSQL csv and json samples in `Europe/Prague` with a `CEST` and a `CET` line, and one in `UTC`, each with a `time_zone` file for plan 02's harness and the UTC instant in `expected.json`;
  - a MySQL `+02:00` timestamp and a `Z` timestamp.
  Extend `TestBuiltInsLoad`. In `otelcollector_test.go` add `TestOtelCollectorConfigSetsTimeZone`: a source with `time_zone: "Europe/Prague"` gets `location: Europe/Prague` on its `timestamp` blocks; the operators of one with an empty zone, or with a name `time.LoadLocation` refuses, are sent unchanged.
- [ ] **Step 2: Run them.** `cd build/otelcol/presettest && go test -v ./...`, and `cd managed && go test -v ./services/otel/presets/ ./services/agents/ -run 'BuiltIns|OtelCollectorConfig'`. Expected: FAIL, and every test named above is in the output.
- [ ] **Step 3: Implement** the five preset files and the time-zone rule.
- [ ] **Step 4: Run them again.** Same commands. Expected: PASS. Check that `GET /v1/otel/log-parser-presets` on a Feature Build lists the new presets (`pmm-admin add logs` is Task 1). On the Task 4 VMs, set PostgreSQL's `log_timezone` to a zone other than the host's and check that a marker line's `Timestamp` in the `logs` table is the real instant.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed/services/otel/presets managed/services/agents
  git commit -s -m "PMM-15587 Add database log parser presets"
  ```

### Task 6: Valkey logs, end to end

**Files:**
- Create:
  - `agent/logdiscovery/valkey.go` and `agent/logdiscovery/valkey_test.go`
  - `managed/services/otel/presets/builtin/valkey.yml`
  - `managed/services/otel/presets/testdata/valkey/input.log` and `expected.json`, with samples from Valkey 7.2, 8.0 and 8.1 and Redis 7.2
- Modify:
  - `agent/logdiscovery/discover.go` (the dispatch from Task 2): add `SERVICE_TYPE_VALKEY_SERVICE`
  - `api/management/v1/valkey.proto`: `bool collect_logs` at the next free number in `AddValkeyServiceParams`, `optional bool collect_logs` in `UpdateValkeyServiceParams` (:86-129), plus `log_sources` and `log_collection_requests` in the result (as in Task 3)
  - `managed/services/management/valkey.go` (`addValkey`, :32-115) and `service_update_params.go`: the add and update paths of Task 3, with `Discovery = "valkey"`; `models.LogCollectionKind` learns `valkey`
  - `managed/services/agents/otelcollector.go`: `service.name = "valkey-server"` for Valkey services
  - `admin/commands/management/add_valkey.go` and `update_valkey.go`: `CollectLogs bool \`default:"true" negatable:"" help:"Collect the Valkey log from this host"\``, the gate and the result template of Task 4
  - `managed/services/otel/presets/validate_test.go`: add `valkey` to `TestBuiltInsLoad`
  - the docs page for Valkey and `documentation/docs/release-notes/next.md` (D36)

**Interfaces:**
- **Trust** (D33, D47). Its path and its unit go through the allow-lists like every discovered one. Valkey has no marker file in a data directory, so:
  - the instance proof is the process [I; Step 0]. `INFO server` gives `process_id` and `uptime_in_seconds`. `func ValkeyInstance(procRoot string, pid int, uptime time.Duration, now time.Time) (bool, string)` requires a process under `procRoot` with that PID, whose `comm` is `valkey-server` or `redis-server`, and whose start time is within the clock tolerance of `now − uptime`. A Valkey in a container, reached through a published port or a mounted socket, has no such process in pmm-agent's PID namespace, so it is `not_local`;
  - PMM's documented Valkey user has `+info` and `+config|get` (`documentation/docs/install-pmm/install-pmm-client/connect-database/valkey-redis.md:38`), and pmm-agent already calls `INFO server` (`agent/serviceinfobroker/service_info_broker.go:296`);
  - this needs `INFO server` and `/proc`, which PMM-15724 rules out; D33 decides, and the ticket's criterion is updated.
- **Discovery:** `func DiscoverValkey(ctx context.Context, conn redis.Conn, deps valkeyDeps) *agentv1.LogDiscoveryEntry`, with `valkeyDeps{ readable func(string) error; checkAllowed func(string) error; unitAllowed func(string) bool; procRoot string; now func() time.Time }`. It returns one entry of kind `log`. It uses the redigo client pmm-agent already uses (`agent/serviceinfobroker/service_info_broker.go:289-296`), dialled the same way, TLS included. It runs:
  - `INFO server`, for the proof above;
  - one `CONFIG GET` for each of `logfile`, `dir`, `daemonize`, `syslog-enabled`, `log-format` and `log-timestamp-format`. One call per parameter works on every version; `CONFIG GET` with several parameters needs Redis 7.0 or newer. An empty reply means the parameter doesn't exist on that version.
- **Resolution rules,** checked in this order (PMM-15724, criteria 2–6 and 9):
  1. A remote address is `NOT_LOCAL`, as with the other databases: `Discover` checks `IsLocalAddress` before dialling, so nothing is called.
  2. `ValkeyInstance` failing is `NOT_LOCAL`, with a reason that says how to add the log by hand.
  3. `CONFIG` failing (renamed, or no `+config|get`) is `NOT_COLLECTABLE`, with the message "CONFIG GET is not available to the PMM user; add the log with pmm-admin add logs --service-name=<name> --path=<file>".
  4. An absolute `logfile` is used as is. A relative `logfile` is joined with `dir`: Valkey returns its working directory for `dir` and reopens the log file on every write [I], so this is the file it writes to. The path then takes Task 2's steps for a reported path: the glob check, `checkAllowed` and `readable`. `syslog-enabled` doesn't matter here, because syslog is written in addition to the file.
  5. `logfile ""` with `syslog-enabled yes` is `NOT_COLLECTABLE`, with the message "Valkey logs to syslog; add the OS log instead".
  6. `logfile ""` with `daemonize yes` is `NOT_COLLECTABLE`, with the message "Valkey writes no log: logfile is empty and daemonize is yes". Valkey sends the log to `/dev/null` in that case [I].
  7. `logfile ""` with `daemonize no` means stdout. It gives a journald entry for `UnitOfPID(procRoot, process_id)` (Task 2), or `NOT_ALLOWED` when `unitAllowed` refuses that unit. With no unit (for example in a container), it is `NOT_COLLECTABLE`, with the message "Valkey logs to stdout and no systemd unit runs it; PMM doesn't collect a container's output yet". There is no container source kind or preset, and the default allow-list leaves out `/var/lib/docker/containers` and `/var/log/pods` (spec §8, open questions).
  8. The preset is `valkey`, unless `log-format` or `log-timestamp-format` is set and is not `legacy` (both exist from Valkey 8.1). Then the preset is `auto`, or `raw` until Task 7 has merged, and the entry stays collectable with the reason "Valkey log-format is '<value>', which the valkey preset does not parse; using the auto preset" (or the same for `log-timestamp-format`).
- **`valkey` preset:** a `regex_parser` for `^(?P<pid>\d+):(?P<role>[XCSM]) (?P<ts>\d{1,2} \w{3} \d{4} \d{2}:\d{2}:\d{2}\.\d{3}) (?P<level>[.\-*#]) (?P<message>.*)$`.
  - Time layout `%d %b %Y %H:%M:%S.%L`, read in the node's local time zone [I: the collector's default for a layout with no zone, with the empty environment pmm-agent gives it]. The collector runs on the same host, and the format has no offset.
  - Severity: `.` is debug, `-` is info (verbose), `*` is info (notice), `#` is warn.
  - `role` moves to `attributes["valkey.role"]`, with M = primary, S = replica, C = child process, X = sentinel.
- **Existing services:** `pmm-admin update valkey <name> --collect-logs` turns collection on for a Valkey service added before this feature, which runs the discovery of Task 3.

- [ ] **Step 0: Spike [I].** On a CHAOS VM with Valkey 7.2, 8.0 and 8.1 and Redis 7.2 from packages, and with Valkey in a Docker container (a published port; its socket directory mounted): `ValkeyInstance` passes for the packaged server and fails for both container cases; the process's `comm`; `dir` and `logfile` behave as rules 4–7 say; the packages' default log path and unit are in the default allow-lists; the `valkey` preset's time is right with the collector's empty environment. If the process proof can't be made to hold, stop and raise it: Valkey logs then can't be on by default (D18), and `add valkey` only prints how to add the log by hand.
- [ ] **Step 1: Write the failing tests.**
  ```go
  func TestDiscoverValkey(t *testing.T) {
      for name, tc := range map[string]struct {
          config      map[string]string
          allowed     []string
          unit        string
          wantOutcome agentv1.LogDiscoveryOutcome
          wantPath    string
          wantUnits   []string
          wantPreset  string
          wantReason  string
      }{
          "absolute":               {config: map[string]string{"logfile": "/var/log/valkey/valkey.log"}, allowed: []string{"/var/log/valkey"}, wantOutcome: collectable, wantPath: "/var/log/valkey/valkey.log", wantPreset: "valkey"},
          "relative, allowed":      {config: map[string]string{"logfile": "valkey.log", "dir": "/var/lib/valkey"}, allowed: []string{"/var/lib/valkey"}, wantOutcome: collectable, wantPath: "/var/lib/valkey/valkey.log", wantPreset: "valkey"},
          "relative, not allowed":  {config: map[string]string{"logfile": "valkey.log", "dir": "/var/lib/valkey"}, allowed: []string{"/var/log/valkey"}, wantOutcome: notAllowed, wantPath: "/var/lib/valkey/valkey.log", wantReason: "log-sources.allowed-paths"},
          "glob character":         {config: map[string]string{"logfile": "/var/log/valkey/*.log"}, allowed: []string{"/var/log/valkey"}, wantOutcome: notCollectable, wantReason: "glob character"},
          "file and syslog":        {config: map[string]string{"logfile": "/var/log/valkey/valkey.log", "syslog-enabled": "yes"}, allowed: []string{"/var/log/valkey"}, wantOutcome: collectable, wantPath: "/var/log/valkey/valkey.log", wantPreset: "valkey"},
          "syslog only":            {config: map[string]string{"logfile": "", "syslog-enabled": "yes"}, wantOutcome: notCollectable, wantReason: "logs to syslog"},
          "daemonized to null":     {config: map[string]string{"logfile": "", "daemonize": "yes", "syslog-enabled": "no"}, wantOutcome: notCollectable, wantReason: "logfile is empty and daemonize is yes"},
          "stdout under systemd":   {config: map[string]string{"logfile": "", "daemonize": "no"}, unit: "valkey-server.service", wantOutcome: collectable, wantUnits: []string{"valkey-server.service"}, wantPreset: "valkey"},
          "stdout, unit not allowed": {config: map[string]string{"logfile": "", "daemonize": "no"}, unit: "other.service", wantOutcome: notAllowed, wantUnits: []string{"other.service"}, wantReason: "log-sources.allowed-journald-units"},
          "stdout without systemd": {config: map[string]string{"logfile": "", "daemonize": "no"}, wantOutcome: notCollectable, wantReason: "PMM doesn't collect a container's output yet"},
          "logfmt":                 {config: map[string]string{"logfile": "/var/log/valkey/valkey.log", "log-format": "logfmt"}, allowed: []string{"/var/log/valkey"}, wantOutcome: collectable, wantPath: "/var/log/valkey/valkey.log", wantPreset: "auto", wantReason: "log-format"},
          "iso8601 timestamps":     {config: map[string]string{"logfile": "/var/log/valkey/valkey.log", "log-timestamp-format": "iso8601"}, allowed: []string{"/var/log/valkey"}, wantOutcome: collectable, wantPath: "/var/log/valkey/valkey.log", wantPreset: "auto", wantReason: "log-timestamp-format"},
          "explicit legacy":        {config: map[string]string{"logfile": "/var/log/valkey/valkey.log", "log-format": "legacy"}, allowed: []string{"/var/log/valkey"}, wantOutcome: collectable, wantPath: "/var/log/valkey/valkey.log", wantPreset: "valkey"},
      } {
          t.Run(name, func(t *testing.T) { /* fake redis.Conn answering INFO server and one CONFIG GET per parameter (empty reply when absent); a fake procRoot with the Valkey process, in the cgroup of tc.unit when set; checkAllowed over tc.allowed; unitAllowed admitting only valkey-server.service; readable returning nil; assert every field of the single entry */ })
      }
  }
  func TestValkeyInstance(t *testing.T) { /* a process with the PID, comm valkey-server and a matching start → true; comm redis-server → true; comm systemd (PID 1 on the host, a container's Valkey) → false; no such PID → false; start 10 s off → false, 1 s off → true; each false has a reason */ }
  func TestDiscoverValkeyNotSameInstance(t *testing.T) { /* INFO reports a PID with no matching process: NOT_LOCAL, and CONFIG GET is never called */ }
  func TestDiscoverValkeyConfigDenied(t *testing.T) { /* CONFIG GET returns NOPERM, then "unknown command": NOT_COLLECTABLE, reason contains "pmm-admin add logs" */ }
  func TestDiscoverValkeyRemote(t *testing.T) { /* Discover with a non-local Valkey DSN: no dial, NOT_LOCAL */ }
  ```
  Add the testdata for the `valkey` preset, including a `#` warning line and a sentinel (`X`) line, and extend `TestBuiltInsLoad`. In pmm-managed add `TestLogCollectionAddValkeyStoresRequest` and `TestOtelCollectorConfigValkeyServiceName`, and in pmm-admin `TestAddValkeyCollectLogsDefault` and `TestAddValkeyNoCollectLogs`.
- [ ] **Step 2: Run them.** `make gen && cd agent && go test -v ./logdiscovery/`, `cd build/otelcol/presettest && go test -v ./...`, `cd managed && go test -v ./services/management/ ./services/agents/ ./services/otel/presets/ -run 'LogCollectionAddValkey|OtelCollectorConfig|BuiltIns'` and `cd admin && go test -v ./commands/...`. Expected: FAIL, and every test named above is in the output.
- [ ] **Step 3: Implement** the discovery, the preset, the proto fields, the add and update paths and the pmm-admin flag.
- [ ] **Step 4: Run them again.** Same commands, then `make prepare-pr`. Expected: PASS. Then on a CHAOS VM with Valkey 8.0 and 8.1, check that `pmm-admin add valkey` (default) creates the source and that the lines Valkey writes when the service is restarted afterwards are in the `logs` table within 1 minute, labelled with the service and `service.name = valkey-server`, with `valkey.role` set; that `--no-collect-logs` creates no source; that 8.1 with `log-format logfmt` gets the `auto` preset and prints why; and that a Valkey in a container with a published port is `not_local`.
- [ ] **Step 5: Commit.**
  ```bash
  git add agent api managed admin build/otelcol documentation
  git commit -s -m "PMM-15724 Collect Valkey logs by default on add"
  ```

### Task 7: Logs in unknown formats: the `auto` preset and preset suggestions

PMM never applies a parser it guessed without someone confirming it. A wrong parser would silently corrupt timestamps and severities, which is worse than unparsed lines. So the automation is two parts:
- a safe fallback that always applies;
- a suggestion that an admin confirms.

**Files:**
- Create:
  - `managed/services/otel/presets/builtin/auto.yml`
  - `managed/services/otel/presets/detect.go` and `managed/services/otel/presets/detect_test.go`
  - `managed/services/otel/suggest_grpc.go` and its test
- Modify:
  - every built-in preset file: add a `detect:` block, `{first_line: '<RE2>', continuation: '<RE2, optional>'}`
  - `build/otelcol/presettest/main_test.go`: `TestDetectMatchesSamples`
  - `api/otel/v1/otel.proto`: `SuggestLogParserPreset` at `POST /v1/otel/log-sources/{log_source_id}:suggestPreset`
  - `admin/commands/management/add_logs.go`: change the `--preset` default to `auto`
  - `ui/apps/pmm/src/pages/settings/components/otel/sources/`: a "Suggest a parser" action and its dialog (plan 03, Task 4)
  - the docs page on parser presets and `documentation/docs/release-notes/next.md` (D36)

**Interfaces:**
- **`auto` preset**, a built-in that may use expressions:
  1. A `router` sends a line that starts with `{` to a `json_parser`. It reads the timestamp from the first present key of `timestamp`, `time`, `ts` and `@timestamp`, the severity from `level`, `severity` or `lvl`, and the body from `msg`, `message` or `log`.
  2. Otherwise, a `regex_parser` extracts a leading timestamp in one of these forms, each routed to its own `time_parser`:
     - RFC 3339 / ISO 8601, with an optional fraction and zone;
     - `YYYY-MM-DD HH:MM:SS[.,]fff`;
     - syslog `Mmm dd HH:MM:SS`;
     - `dd Mmm yyyy HH:MM:SS.fff`.
  3. A timestamp with an offset or `Z` is parsed as it is. One without is read in the node's local zone. A zone abbreviation after it is left in the body and never parsed (Task 5's rule).
  4. A `severity_parser` reads the first level word: `TRACE`, `DEBUG`, `INFO`, `NOTICE`, `WARN`/`WARNING`, `ERROR`/`ERR`, `CRIT`/`CRITICAL`, `FATAL`, `PANIC`, `ALERT` or `EMERG`, any case, alone or in `[]` or `level=`.
  5. Every operator has `on_error: send`, so an unmatched line is kept whole, as `raw` would keep it.
  6. There is no multi-line handling: an unknown format has no reliable entry start.
- **Detection:** `func Detect(lines []string, candidates []Preset) []Candidate`, with `type Candidate struct { Preset string; MatchedPercent float64; SampleMatches []string }`.
  - An entry starts at a line that matches `first_line`. A following line that matches `continuation` belongs to it.
  - The score is the percentage of lines that fall into an entry.
  - It returns the candidates at or above 90 %, best first, at most 3.
  - `auto` is never returned as a candidate.
- **Suggest RPC:**
  - It reads the last 200 `Body` values of that source from the `logs` table, through the `otel_reader` client from plan 08, Task 1, which takes the database name from `--clickhouse-otel-name` (D46).
  - It runs `Detect` over every selectable built-in preset. A custom preset has no `detect` block, so it is never suggested.
  - It returns the candidates.
  - It changes nothing: applying a candidate is a normal `AddLogSource` upsert with the new preset. On a discovered source that upsert keeps the source discovered, and the reconciler keeps the chosen preset (Task 3).
- **Sampling:** the suggestion samples lines PMM has already stored, so pmm-agent gets no new way to read files.

- [ ] **Step 1: Write the failing tests.**
  ```go
  func TestDetectPicksMySQLError(t *testing.T) {
      lines := readLines(t, "testdata/mysql_error/input.log")
      c := Detect(lines, mustBuiltIns(t))
      require.NotEmpty(t, c)
      assert.Equal(t, "mysql_error", c[0].Preset)
      assert.GreaterOrEqual(t, c[0].MatchedPercent, 90.0)
  }
  func TestSuggestNoCandidate(t *testing.T) {
      assert.Empty(t, Detect([]string{"hello", "world", "!!"}, mustBuiltIns(t)))
  }
  func TestDetectNeverReturnsAuto(t *testing.T) { /* lines that auto parses fully: no candidate is named "auto" */ }
  ```
  Extend `TestBuiltInsLoad` with `auto`. Also write:
  - In the harness: `TestDetectMatchesSamples` checks that each built-in's `detect.first_line` matches the first line of every entry in its testdata, which keeps the detection regexes in step with the parsers. `TestAutoPresetFallsBackToRaw` checks that an unmatched line keeps its body, with no severity. `TestAutoPresetParsesCommonShapes` covers an ISO line with `ERROR`, a syslog line with `warning`, a JSON line with `level` and `msg`, and a line with a zone abbreviation, whose abbreviation stays in the body.
  - `suggest_grpc_test.go` (sqlmock for ClickHouse): `TestSuggestQueriesOnlyThatSource` asserts the one query, on the `logs` table of the configured database for that source, and that the candidates are returned without any write.
  - A UI test, `suggest dialog applies chosen preset`, asserts that `addLogSource` is called with the chosen preset name.
- [ ] **Step 2: Run them.** `cd managed && go test -v ./services/otel/... -run 'Detect|Suggest|BuiltIns'`, `cd build/otelcol/presettest && go test -v ./...`, `cd admin && go test -v ./commands/...` and `cd ui && pnpm --filter ui test LogSourcesSection` (the app's package is named `ui`; its `test` script is `vitest run`). Expected: FAIL, and every test named above is in the output.
- [ ] **Step 3: Implement** the `auto` preset, the `detect` blocks, `Detect`, the RPC, the pmm-admin default and the UI action.
- [ ] **Step 4: Run them again.** Same commands, then `make prepare-pr` and `cd ui && make test && make lint && make format-check && make check-types`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed api admin ui build/otelcol documentation
  git commit -s -m "PMM-15723 Add auto preset and parser suggestions"
  ```

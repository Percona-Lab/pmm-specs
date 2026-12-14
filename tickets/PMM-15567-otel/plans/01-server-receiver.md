# OTel 01: Server Receiver and Storage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** PMM Server receives OTLP/HTTP logs on `/otlp/` from Admin credentials only, masks secrets, and stores them in ClickHouse `otel.logs`. Retention, a size cap and a disk watermark mean the data can never starve QAN. All of this can be turned on and off at runtime.

**Architecture:**
- An OCB-built `otelcol` binary ships in the pmm-client tarball, which the server image installs.
- pmm-managed renders `/etc/otel-collector/config.yaml` from typed structs and runs it as the supervisord program `otel-collector` on `127.0.0.1:4318`.
- nginx proxies `/otlp/` to it behind `auth_request`.
- qan-api2 creates and migrates a separate `otel` database, without ever blocking QAN on it.
- A leader-only cleaner in pmm-managed drops partitions to enforce retention, the size cap and the watermark.

**Tech Stack:** Go (pmm-managed, qan-api2), OpenTelemetry Collector Builder, ClickHouse 26.3, supervisord 4.2.4, nginx, protobuf/grpc-gateway, Helm.

**Spec:**
- [analysis](../spec.md): §3, §5 F8–F20, §6.5, §6.8, decisions D1, D4, D5, D6, D12, D14, D27, D31, D32, D34, and D36, D41, D42, D43 and D46 from the review of 2026-12-13, and D48 and D49 from 2026-12-14;
- PMM-15571, PMM-15577 (build and server image), PMM-15594 (server side);
- the [roadmap](00-roadmap.md) for the shared names.

**Code base:** the plan was re-checked against percona/pmm `main` at `95edead5cd` and percona-helm-charts at `a281dd9`. References that check changed carry current line numbers; untouched ones may still be off by a few lines.

**`[I]`** marks behaviour of the collector, ClickHouse or supervisord that is inferred and was not run, as in the spec. Each one has a spike or a test that checks it at the pinned version before code depends on it.

## Global Constraints

The roadmap's **Shared contract** and **Global constraints** apply to every task. In addition, from PMM-15571:
- The receiver listens on `127.0.0.1` only, over HTTP. Nothing listens on 4317.
- `/otlp/` returns 401 without credentials and 403 for a Viewer. It accepts OTLP from an Admin or from a pmm-agent.
- Redaction covers bearer tokens, `glsa_` tokens, `Authorization` headers and `password=` values, in the body and in attributes.
- The ClickHouse passwords come from the secrets catalog (`managed/utils/secrets`, files in `/run/pmm/secrets`), never from the environment of a supervisord child. The collector config holds one of them, so it is written 0600.
- Every path pmm-managed writes at runtime is writable for an arbitrary UID in group 0, as `/etc/supervisord.d` is.
- The `otel` database name comes from `PMM_CLICKHOUSE_OTEL_DATABASE` (default `otel`, D46). No SQL and no config hard-codes it.
- A failure to create or migrate the `otel` database never stops qan-api2 or QAN (D46).
- `collector_enabled` is `optional bool` in the API, so a request that changes only retention keeps it as it was.
- Settings changes run no DDL under the supervisord lock, and every ClickHouse call has a timeout.
- Disable keeps the data. Purge deletes what is stored; records still in a queue, on the server or on a node, are stored afterwards.
- The cleanup never touches QAN tables.
- The release is 3.13.0 (D36). A task that changes what a user sees carries its docs in the same PR, with an entry in `documentation/docs/release-notes/next.md` (Task 12).

## Review Focus

These inputs and conditions are implied by the spec but no task naturally tests them. Each line names the task that adds the test.

1. **Upgrade from a release whose stored settings have no `otel` key.** Expected: OTEL is off (ADR-25), with the other defaults, until an Admin turns it on. Test in Task 4 (`TestSettings/otel defaults on upgrade`).
2. **A ClickHouse password containing `$`, `'`, `"`, `#` or `${env:HOME}`.** Expected: the collector receives it verbatim, with no confmap expansion and no YAML breakage. Tests in Task 5 (`TestServerCollectorConfigEscapesSecrets`, at YAML level) and Task 8 (`TestContractRedactionAndSchema`, where the real collector must log in to ClickHouse with such a password).
3. **External ClickHouse (`PMM_DISABLE_BUILTIN_CLICKHOUSE`) without the `otel_*` users, or where PMM's user may not create a database.** Expected: `GET /v1/otel/status` says what is missing, QAN keeps working, and the collector does not fail silently. Tests in Task 3 (`TestRunOtelSetupLoopRetriesUntilSuccess`) and Task 9 (`TestGetStatusReportsWriterProbeFailure`, `TestGetStatusReportsMissingSchema`).
4. **Clients pushing while the collector is disabled or paused.** Expected: `/otlp/` answers 502, the clients keep the data queued, and nothing reaches ClickHouse. Test in Task 7 (api-test `TestOTLPWhenCollectorDisabled`).
5. **A cap smaller than one day's data, and a retention lowered below existing partitions.** Expected: the next pass drops the old partitions, never today's, and ingest pauses when today alone exceeds the cap. Test in Task 10 (`TestPlanCleanup`).
6. **PMM Server is killed or restarted while ClickHouse is down, and ClickHouse stays down for longer than 10 minutes.** Expected: the server collector's queue is on disk and is never dropped for age, so everything it acknowledged is written once ClickHouse is back. Gaps are not allowed; duplicates are (D31, D41). Tests in Task 8 (`TestContractQueueSurvivesRestart`, `TestContractQueueSurvivesKill`, `TestContractLongOutage`).
7. **The disk is above the watermark because of data that isn't logs** (VictoriaMetrics, PostgreSQL and QAN share `/srv` with ClickHouse). Expected: no log partition is dropped, ingest pauses with the reason "the disk is full of other data" (D42). Test in Task 10 (`TestPlanCleanup`).
8. **PMM Server runs as an arbitrary UID in group 0** (OpenShift, `docker run --user`). Expected: pmm-managed can write the collector config, and the collector starts. Check in Task 6 (Step 6, on a Feature Build).
9. **A record whose timestamp is years old, in the future or missing, and a backfilled file whose lines span months.** Expected: the first is stored in today's partition, with the original time kept (D42), or at the time the node read it when it has none (D49); the second is stored under its own dates, and the batch does not fail on the number of partitions. Tests in Task 8 (`TestContractTimestampWindow`, `TestContractBackfillAcrossManyDays`).

---

### Task 1: OCB-built collector in the pmm-client tarball

**Files:**
- Create:
  - `build/otelcol/manifest.yaml`
  - `build/otelcol/build.sh`
  - `build/otelcol/expected-components.txt`
  - `build/otelcol/check-components.sh`
  - `.github/workflows/otelcol.yml`
- Modify:
  - `build/scripts/build-client-binary` (~:71, :135-136, :169-170)
  - `build/scripts/install_tarball` (~:83-90, the `pt-*|nomad` case)
  - `build/packages/rpm/client/pmm-client.spec` (~:113 and `%files`, ~:212)
  - `build/packages/deb/install`
  - `build/packages/deb/files`

**Interfaces:**
- Produces `/usr/local/percona/pmm/tools/otelcol` on every client package, and on the server image through the tarball.
- `build/otelcol/build.sh` is the one recipe for the binary: it installs the builder at the version pinned in the script, runs it on `manifest.yaml`, which pins every module, and leaves the binary in `./_build/otelcol`. `build-client-binary` and the CI workflow both call it, so the binary CI tests is built the way the shipped one is.

- [ ] **Step 1: Spike: pick the collector release and check what the design assumes [I].** Use the latest collector release at implementation time, with core modules at the matching `v1.x`/`v0.x` pair from its release notes. Check each point below and write the result in the PR description. Point 1 needs a build with OCB; the others can use the upstream `otelcol-contrib` binary of that release and the qan-api2 test ClickHouse (`cd qan-api2 && make start-clickhouse`). Tasks 5 and 8 rely on them, and Task 8 turns points 3–7 into CI tests.
  1. OCB accepts a `providers:` list in the manifest, and a binary built with only the `file` provider loads `--config=<path>` (D39).
  2. The `clickhouse` and `otlphttp` exporters accept `sending_queue` with `storage`, `sizer: bytes`, and the exporter helper's batching inside it. Record the exact key names at that version (`sending_queue.batch` with a flush timeout and a size limit in recent releases).
  3. `retry_on_failure.max_elapsed_time: 0` means "never give up" (D41).
  4. Batching happens after the disk queue: send records, kill the collector with SIGKILL inside the flush timeout while ClickHouse is unreachable, start it again, and every record that was answered 200 arrives (D41).
  5. With the queue full, the OTLP receiver answers with a retryable status (429 or 503), not 200, so node collectors keep the data.
  6. The collector starts and stays up while ClickHouse is unreachable (`create_schema: false`).
  7. What the exporter does with a batch ClickHouse **rejects** (D48): send one as a user without the INSERT grant, and one that spans more days than `max_partitions_per_insert_block`. Record the `type` and `exception` of the refused insert in `system.query_log`, and that an `INSERT … SELECT … WHERE 0` is refused without the grant and stores nothing with it. Task 9 relies on both; without them it reads `SHOW GRANTS` as the writer and reports no refused inserts.
     - The exporter reports the error as permanent: the batch is dropped at once and counted. `max_elapsed_time` stays 0.
     - It retries every error: Task 5 renders `max_elapsed_time: 1h`, so a rejected batch is dropped and counted after an hour. So is a batch retried through a longer ClickHouse outage [I]; Task 12 says so, and the roadmap owner is told.
  8. OTTL in the `transform` processor has `Now()`, `Duration()`, time comparison and the `observed_time` path (D42, D49; without that path, Task 5 sets `time_unix_nano` from `observed_time_unix_nano`); filelog's `include_file_record_number` sets `log.file.record_number` (D43).

  If point 2 or 4 fails, D41's fallback applies: the `batch` processor goes back in front of the exporter (and into the list in Step 2), and the docs say that up to 5 s of acknowledged records can be lost on a hard kill. Tell the roadmap owner before going on: D31's wording changes.
- [ ] **Step 2: Write the component check.** `check-components.sh <binary>` runs `<binary> components`, extracts the component names, sorts them, and `diff`s them against `expected-components.txt`. The expected list:
  - `receivers: filelog, journald, otlp`
  - `processors: memory_limiter, probabilistic_sampler, resource, tail_sampling, transform`
  - `exporters: clickhouse, otlphttp`
  - `extensions: file_storage`
  - `providers: file` [I: that `components` prints providers at the pinned version; if it doesn't, the script runs the binary with `--config=env:PMM_NO_SUCH_VAR` and expects it to refuse the scheme]

  It exits non-zero on any difference. There is no `batch` processor: both collectors batch in the exporter, after the disk queue (D41).
- [ ] **Step 3: Run it against the prototype's `otelcol-contrib` 0.148.0.** Expected: FAIL. The diff lists hundreds of extra components.
- [ ] **Step 4: Write `manifest.yaml` and `build.sh`.**
  - `dist.name: otelcol`, `dist.output_path: ./_build`.
  - One `gomod:` line per component above, all at the release chosen in Step 1, and `providers:` with the `file` provider only.
  - `build.sh` runs, with `CGO_ENABLED=0`:
    1. `go install go.opentelemetry.io/collector/cmd/builder@v<pinned builder version>`
    2. `builder --config build/otelcol/manifest.yaml`
  - `build-client-binary` calls it inside the existing rpmbuild container and copies `_build/otelcol` into the tarball's `tools/`. Add `otelcol` to the `pt-*|nomad` case in `install_tarball`, and to the RPM and DEB file lists.
- [ ] **Step 5: Add CI.** `.github/workflows/otelcol.yml` runs on pull requests and on pushes to `main` that change `build/otelcol/**`, `managed/services/otel/**`, `qan-api2/migrations/**`, `qan-api2/Makefile`, `build/ansible/roles/clickhouse/files/users.d/**`, `utils/logpatterns/**` or the workflow itself. It runs `build/otelcol/build.sh` for amd64 and then `check-components.sh`. Expected: PASS. Record the binary size in the PR description (PMM-15577 AC). Tasks 5 and 8 add steps to this workflow.
- [ ] **Step 6: Commit.**
  ```bash
  git add build/otelcol build/scripts build/packages .github/workflows/otelcol.yml
  git commit -s -m "PMM-15577 Build otelcol with OCB from pinned source"
  ```

### Task 2: ClickHouse users `otel_writer` and `otel_reader`, and their credentials

**Files:**
- Create:
  - `build/ansible/roles/clickhouse/files/users.d/otel.xml`
  - `qan-api2/otel_users_test.go`
- Modify:
  - `build/ansible/roles/clickhouse/tasks/main.yml`: create `/etc/clickhouse-server/users.d` and copy the drop-in to `users.d/otel.xml`, owner `pmm`, group `root`, mode 0640, next to the task that makes `/etc/clickhouse-server` group-writable (:106-115). ClickHouse runs under the container's UID, which is in group 0.
  - `qan-api2/Makefile` (`start-clickhouse`, :43-60):
    - mount the one file `../build/ansible/roles/clickhouse/files/users.d/otel.xml` at `/etc/clickhouse-server/users.d/otel.xml:ro`. Not the whole directory: the image writes `users.d/default-user.xml` when `CLICKHOUSE_USER` is set [I, upstream image];
    - add `-e CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT=1`, so the tests' `default` user can run `SHOW GRANTS` and create a user [I, upstream image; if the image ignores it, mount a test-only drop-in that sets `<access_management>1</access_management>` for `default`].
  - `managed/utils/secrets/secrets.go` (names :59-67, `catalog` :127-186): two credentials.
  - `build/docker/server/entrypoint.sh` (:165-167): add both value variables to the `unset` list.
  - `managed/utils/envvars/parser.go` (:121-127): add `PMM_CLICKHOUSE_OTEL_DATABASE`, `PMM_CLICKHOUSE_OTEL_WRITER_USER`, `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD`, `PMM_CLICKHOUSE_OTEL_READER_USER` and `PMM_CLICKHOUSE_OTEL_READER_PASSWORD` to the ClickHouse case. The `_FILE` names come from `secrets.EnvVarNames()` (:82). The "unknown environment variable" warning (:370) prints the name only; today it puts `KEY=value` into the container's log and pmm-managed.log.
  - `managed/cmd/pmm-managed-init/main.go`: `checkOtelDatabase`, appended to `errs` next to the ClickHouse config check (:66-77).
- Test:
  - `managed/utils/secrets/secrets_test.go`
  - `managed/utils/envvars/parser_test.go`
  - `managed/cmd/pmm-managed-init/main_test.go`

**Interfaces:**
- Produces the users `otel_writer` and `otel_reader`, both with `password_sha256_hex` of their own name and networks `::1`, `127.0.0.1`, as for the existing `grafana` user (`default-users.xml:121-135`). Generated passwords for every built-in ClickHouse user are a follow-up (D34).
  - `otel_writer`: profile `otel_writer`, `GRANT INSERT ON otel.*`. The profile also sets `max_partitions_per_insert_block` to 400: retention can be 365 days, and one batch of a backfilled file may hold more than the default 100 days [I: the setting's name and default; `TestContractBackfillAcrossManyDays` in Task 8 checks the effect].
  - `otel_reader`: profile `otel_reader` (`readonly=1`, `max_execution_time` changeable in readonly, the same as the `datasource` profile at `default-users.xml:27-34`), `GRANT SELECT ON otel.*`.
  - Both profiles: `max_memory_usage` 1073741824 and `max_execution_time` 60. These values are provisional until PMM-15592.
  - The built-in drop-in grants on the database `otel`; another name is for an external ClickHouse (Task 12).
- Produces `func checkOtelDatabase(name string, builtIn bool) error` in `pmm-managed-init`, called with `PMM_CLICKHOUSE_OTEL_DATABASE` and whether `PMM_DISABLE_BUILTIN_CLICKHOUSE` is unset, so a bad name stops the container at start (D48). An empty name passes. A name that does not match `^[A-Za-z_][A-Za-z0-9_]*$` gets `PMM_CLICKHOUSE_OTEL_DATABASE: invalid database name '<name>'`. A name other than `otel` with the built-in ClickHouse, whose users could not insert into it, gets `PMM_CLICKHOUSE_OTEL_DATABASE: the built-in ClickHouse supports only the database 'otel'`.
- Produces two catalog entries, resolved by `pmm-managed-init secrets` like the others:

  | `secrets.Name` | File in `/run/pmm/secrets` and in `PMM_SECRETS_DIR` | File variable | Value variable | Default |
  |---|---|---|---|---|
  | `ClickHouseOtelWriterPassword` | `clickhouse-otel-writer-password` | `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD_FILE` | `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD` | `otel_writer` |
  | `ClickHouseOtelReaderPassword` | `clickhouse-otel-reader-password` | `PMM_CLICKHOUSE_OTEL_READER_PASSWORD_FILE` | `PMM_CLICKHOUSE_OTEL_READER_PASSWORD` | `otel_reader` |

  Both use `refusePadding`, as `ClickHousePassword` does. The user names are not secrets: `PMM_CLICKHOUSE_OTEL_WRITER_USER` and `PMM_CLICKHOUSE_OTEL_READER_USER`, default `otel_writer` and `otel_reader`, are ordinary flags of pmm-managed (Task 6b; plan 08 for the reader).

- [ ] **Step 1: Write the failing tests.** `qan-api2/otel_users_test.go` is an integration test on the test container. A host connection to `127.0.0.1:19000` reaches ClickHouse from the Docker bridge address, so the loopback-only users are exercised from inside the container with `docker exec`, as `setupDB` already does (`qan-api2/db_test.go:37-42`):
  ```go
  func TestOtelUsers(t *testing.T) {
      node := testNode(t, "otel")
      ctx := t.Context()
      _, err := node.db.ExecContext(ctx, "CREATE DATABASE IF NOT EXISTS otel")
      require.NoError(t, err)
      _, err = node.db.ExecContext(ctx, "CREATE OR REPLACE TABLE otel.users_probe (x UInt8) ENGINE = Memory")
      require.NoError(t, err)

      for user, grant := range map[string]string{
          "otel_writer": "GRANT INSERT ON otel.* TO otel_writer",
          "otel_reader": "GRANT SELECT ON otel.* TO otel_reader",
      } {
          var grants []string
          require.NoError(t, node.db.SelectContext(ctx, &grants, "SHOW GRANTS FOR "+user))
          assert.Equal(t, []string{grant}, grants)
          var hosts string
          require.NoError(t, node.db.GetContext(ctx, &hosts,
              "SELECT arrayStringConcat(arraySort(host_ip), ',') FROM system.users WHERE name = ?", user))
          assert.Equal(t, "127.0.0.1,::1", hosts)
      }

      _, err = clickhouseClientAs(t, "otel_writer", "INSERT INTO otel.users_probe VALUES (1)")
      require.NoError(t, err)
      out, err := clickhouseClientAs(t, "otel_writer", "SELECT count() FROM otel.users_probe")
      require.Error(t, err)
      assert.Contains(t, out, "ACCESS_DENIED")
      out, err = clickhouseClientAs(t, "otel_writer", "SELECT count() FROM pmm_test.metrics")
      require.Error(t, err)
      assert.Contains(t, out, "ACCESS_DENIED")

      out, err = clickhouseClientAs(t, "otel_reader", "SELECT count() FROM otel.users_probe")
      require.NoError(t, err)
      assert.Equal(t, "1", strings.TrimSpace(out))
      out, err = clickhouseClientAs(t, "otel_reader", "INSERT INTO otel.users_probe VALUES (2)")
      require.Error(t, err)
      assert.Contains(t, out, "ACCESS_DENIED")

      var limit string
      require.NoError(t, node.db.GetContext(ctx, &limit, `SELECT value FROM system.settings_profile_elements
          WHERE profile_name = 'otel_writer' AND setting_name = 'max_partitions_per_insert_block'`))
      assert.Equal(t, "400", limit)
  }
  ```
  `testNode` exists (`qan-api2/pmmdb_test.go:83-105`). `clickhouseClientAs(t, user, query)` is a new helper in the same file: it runs `docker exec pmm-clickhouse-test clickhouse client --user <user> --password <user> --query <query>` and returns the combined output and the command's error. The column names of `system.users` and `system.settings_profile_elements` are [I]; the first run of Step 4 shows them.

  In `secrets_test.go`, add `TestPrepare` cases for one of the two credentials: with nothing set, the link `clickhouse-otel-writer-password` holds `otel_writer` and the source is `SourceDefault`; with `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD=s3cret` it holds `s3cret` (`SourceEnv`); with a file of that name in `PMM_SECRETS_DIR` it links to that file (`SourceDir`). `TestEntrypointUnsetsLegacyValues` (:711) already fails for any catalog value variable the entrypoint does not unset; add `PMM_CLICKHOUSE_OTEL_READER_PASSWORD_FILE` to `TestEnvVarNames`.

  In `parser_test.go`, add a `TestEnvVarValidator` subtest: the five variables above produce no "unknown environment variable" warning and change nothing in the returned params. The existing "Unknown env variables" subtest (:61-74) expects `unknown environment variable UNKNOWN_VAR`, without `=VAL`.

  In `main_test.go`, `TestCheckOtelDatabase`: `("", true)`, `("otel", true)` and `("logs2", false)` return nil; `("a;b", false)` and `("logs2", true)` return the two errors above, compared with `EqualError`.
- [ ] **Step 2: Run them.**
  - `cd qan-api2 && make test-env-down test-env-up && go test -run TestOtelUsers .` Expected: FAIL, "There is no user `otel_writer`".
  - `cd managed && go test ./utils/secrets/ ./utils/envvars/ ./cmd/pmm-managed-init/`. Expected: FAIL: the new `TestPrepare` cases find no link, the parser warns about unknown variables, and `checkOtelDatabase` is undefined.
- [ ] **Step 3: Implement.** Write `users.d/otel.xml` with the two profiles and two users, the Makefile changes and the Ansible tasks. Add the two catalog entries, the entrypoint `unset` names, the parser names and warning, and `checkOtelDatabase`.
- [ ] **Step 4: Run them again.** Same commands. Expected: PASS. `TestOtelUsers` runs in CI in `.github/workflows/qan-api2.yml`, whose `make test-env-up` starts the container. On a Feature Build, check that the built-in server loaded the drop-in: `docker exec <container> clickhouse-client --user otel_writer --password otel_writer --query 'SELECT 1'` prints 1 [I: that it reads `users.d` next to its `users.xml` symlink].
- [ ] **Step 5: Commit.**
  ```bash
  git add build/ansible/roles/clickhouse build/docker/server/entrypoint.sh qan-api2/Makefile qan-api2/otel_users_test.go managed/utils managed/cmd/pmm-managed-init
  git commit -s -m "PMM-15571 Add otel_writer and otel_reader users"
  ```

### Task 3: `otel` schema owned by qan-api2

**Files:**
- Create:
  - `qan-api2/migrations/otel/sql/01_logs.up.sql`
  - `qan-api2/migrations/otel/sql/01_logs.down.sql`
  - `qan-api2/migrations/otel_test.go`
  - `qan-api2/oteldb.go` and `qan-api2/oteldb_test.go`
  - `utils/logpatterns/logpatterns.go` and `logpatterns_test.go`, with the Apache-2.0 header that `.licenserc.yaml` requires for `utils/**/*.go` (copy it from another `utils/` file)
- Modify:
  - `qan-api2/migrations/migrations.go`: a second `//go:embed otel/sql/*.sql` and `RunOtel`. `Run` (:86-145) and `RunOtel` share one unexported function that takes the embedded FS, its directory and the migrations table.
  - `qan-api2/pmmdb.go` (`readCopy` :93-109, `fixPmm` :113-156, `replaceCopy` :159-196, `runPmmRepairLoop` :239-261): take the database as a value that also names the table whose row count ranks the copies.
  - `qan-api2/db.go` (`createDB`, :114-152): take that value, and the database name from it.
  - `qan-api2/main.go`: the flag `--clickhouse-otel-name` (`PMM_CLICKHOUSE_OTEL_DATABASE`, default `otel`) next to `--clickhouse-name` (:375); the otel setup loop next to the repair loop (:476-480), which gets both databases.

**Interfaces:**
- Consumes, as they are on `main`:
  - `createDB(dsn string, clusterName string, nodes []chNode) error` (`qan-api2/db.go:114`). With `PMM_CLICKHOUSE_NODES` set it calls `fixPmm`, which gives a new replica the database UUID the others have (PMM-15785).
  - `GetEngine(isCluster bool) string` (`migrations.go:78-84`).
- Produces:
  - `type replicatedDB struct { name, rowsTable string }` in `pmmdb.go`. `readCopy`, `fixPmm` and `replaceCopy` take it in place of the bare database name, and `createDB` becomes `createDB(dsn string, db replicatedDB, clusterName string, nodes []chNode) error`. QAN passes `{name: <PMM_CLICKHOUSE_DATABASE>, rowsTable: "metrics"}`, OTEL passes `{name: <PMM_CLICKHOUSE_OTEL_DATABASE>, rowsTable: "logs"}`. `runPmmRepairLoop(ctx, nodes, dbs []replicatedDB)` repairs each one on the HA leader.
  - `func RunOtel(dsn string, templateData map[string]any, isCluster bool, clusterName string) error` in package `migrations`. It expects the DSN's database to exist. It uses `x-migrations-table=otel_schema_migrations`, with the cluster engine for that table set as `addSchemaMigrationsParams` does (:62-76).
  - `func setupOtelDB(ctx context.Context, dsn string, db replicatedDB, isCluster bool, clusterName string, nodes []chNode) error` in `qan-api2/oteldb.go`: replace the DSN's database with `db.name`, connect, call `createDB` only when the connection fails with error 81, as `NewDB` does (`db.go:71-76`), then `migrations.RunOtel`. So a database that exists needs neither every replica to answer nor the right to create one. It is safe to repeat.
  - `func runOtelSetupLoop(ctx context.Context, retry time.Duration, setup func(context.Context) error)` in `oteldb.go`: call `setup` until it succeeds, waiting `retry` (one minute in `main`) between attempts, and log an error only when it differs from the previous one. `main` starts it in a goroutine **after** `NewDB` has returned. So a failure of the otel chain is logged, never exits qan-api2, and is retried (D46); pmm-managed reports the missing schema (Task 9).
  - `setupOtelDB` first returns `invalid otel database name '<name>'` when the name does not match `^[A-Za-z_][A-Za-z0-9_]*$`, because it goes into DDL. The loop logs it and QAN runs on; `pmm-managed-init` refuses such a name earlier (Task 2).
  - Table `logs` in that database:
    - the upstream exporter's columns: `Timestamp DateTime64(9)`, `TimestampTime DateTime DEFAULT toDateTime(Timestamp)`, `TraceId`, `SpanId`, `TraceFlags`, `SeverityText`, `SeverityNumber`, `ServiceName`, `Body`, `ResourceSchemaUrl`, `ResourceAttributes Map(LowCardinality(String), String)`, `ScopeSchemaUrl`, `ScopeName`, `ScopeVersion`, `ScopeAttributes`, `LogAttributes`, with the upstream codecs and indexes (copy them from the pinned exporter's `internal/sqltemplates`);
    - plus `PmmNodeId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.node_id']` and `PmmServiceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.service_id']`;
    - plus `PatternHash UInt64 MATERIALIZED <logpatterns.HashExpr("Body")> CODEC(ZSTD(1))`, written out literally in `01_logs.up.sql` and not in the sort key (D27, ADR-04);
    - plus `RecordNumber UInt64 MATERIALIZED toUInt64OrZero(LogAttributes['log.file.record_number'])`, not in the sort key: the position of the line in its file, which filelog sets (D43; plan 02). It is 0 for journald and OTLP records;
    - plus `EventId UUID DEFAULT generateUUIDv4()`, not in the sort key. The explorer orders and pages on `(Timestamp, RecordNumber, EventId)`; `EventId` is the unique last key (D43, ADR-04);
    - plus `INDEX idx_timestamp TimestampTime TYPE minmax GRANULARITY 1` (ADR-04). If the upstream template already indexes `TimestampTime`, keep its index and leave this one out;
    - `ENGINE = {{ .engine }} PARTITION BY toDate(TimestampTime) ORDER BY (PmmNodeId, PmmServiceId, ServiceName, TimestampTime) SETTINGS index_granularity = 8192, ttl_only_drop_parts = 1`;
    - no TTL (D1).
    - The file names no database: the table is created in the DSN's database.
  - `package logpatterns` (`utils/logpatterns`):
    - `var rules [][2]string`: the 12 rules of `managed/otel/patterns.go` on the prototype branch `tibi-holmes` at `f5a9e9a19`, in that order;
    - `func Expr(column string) string`: nested `replaceRegexpAll(…)` over the rules, wrapped in `substringUTF8(…, 1, 200)`, with string literals quoted as the prototype's `sqlString` does (`:` written as `\x3A`, because clickhouse-go reads `{…:…}` as a named parameter);
    - `func HashExpr(column string) string`: `cityHash64(` + `Expr(column)` + `)`.

- [ ] **Step 1: Write the failing tests.** In `qan-api2/migrations/otel_test.go` (package `migrations`). Its helper `otelTestDB(t, name) (string, *sqlx.DB)` drops and creates the database `name` through `clickhouse://default:clickhouse@127.0.0.1:19000/default`, returns the new database's DSN and a connection to it, and drops the database in `t.Cleanup`:
  ```go
  func TestRunOtelCreatesLogs(t *testing.T) {
      dsn, db := otelTestDB(t, "otel_test_logs")
      data := map[string]any{"engine": GetEngine(false)}
      require.NoError(t, RunOtel(dsn, data, false, ""))
      require.NoError(t, RunOtel(dsn, data, false, ""))

      var ddl string
      require.NoError(t, db.GetContext(t.Context(), &ddl, "SHOW CREATE TABLE logs"))
      assert.Contains(t, ddl, "PARTITION BY toDate(TimestampTime)")
      assert.Contains(t, ddl, "ORDER BY (PmmNodeId, PmmServiceId, ServiceName, TimestampTime)")
      assert.NotContains(t, ddl, "TTL ")
      assert.Regexp(t, `INDEX \w+ TimestampTime TYPE minmax`, ddl)

      _, err := db.ExecContext(t.Context(), `INSERT INTO logs (Timestamp, Body, ResourceAttributes, LogAttributes) VALUES
          (now64(9), 'x', map('pmm.node_id','n1','pmm.service_id','s1'), map('log.file.record_number','42')),
          (now64(9), 'y', map('pmm.node_id','n1','pmm.service_id','s1'), map('other','1'))`)
      require.NoError(t, err)
      var rows []struct {
          Node   string `db:"PmmNodeId"`
          Svc    string `db:"PmmServiceId"`
          Record uint64 `db:"RecordNumber"`
          Event  string `db:"EventId"`
      }
      require.NoError(t, db.SelectContext(t.Context(), &rows,
          "SELECT PmmNodeId, PmmServiceId, RecordNumber, toString(EventId) AS EventId FROM logs ORDER BY Body"))
      require.Len(t, rows, 2)
      assert.Equal(t, []string{"n1", "s1"}, []string{rows[0].Node, rows[0].Svc})
      assert.Equal(t, []uint64{42, 0}, []uint64{rows[0].Record, rows[1].Record})
      assert.NotEqual(t, uuid.Nil.String(), rows[0].Event)
      assert.NotEqual(t, rows[0].Event, rows[1].Event)
  }
  ```
  Add, in the same file:
  - `TestPatternHashMatchesRules`: read `otel/sql/*.up.sql` in file order, take the last `PatternHash UInt64 MATERIALIZED ` expression up to ` CODEC(`, and assert it equals `logpatterns.HashExpr("Body")`. On failure, print the expected expression and "add a new migration with ALTER TABLE … MODIFY COLUMN; never MATERIALIZE COLUMN (ADR-04)".
  - `TestPatternExprMasksVariableParts`, on the test ClickHouse: `SELECT ` + `logpatterns.Expr("'2026-10-11T10:00:00Z took 15ms id=3f2a9c1e7b user=''bob'''")` returns `? took ? id=? user='?'`.
  - `TestRunOtelKeepsItsOwnMigrationsTable`: `Run` (QAN) on one database and `RunOtel` on another; `schema_migrations` exists only in the first and `otel_schema_migrations` only in the second.

  In `logpatterns_test.go`, pure Go because `make test-common` runs `utils/` without ClickHouse: `TestExprWrapsEveryRule` (`Expr("Body")` starts with `substringUTF8(` and contains one `replaceRegexpAll(` per rule) and `TestExprQuotesColons` (no literal `:` inside a quoted rule).

  In `qan-api2/oteldb_test.go` (package `main`):
  - `TestSetupOtelDBCreatesAndMigrates`: with `testNode(t, "otel_setup_test")` for cleanup, `setupOtelDB(ctx, dsn, replicatedDB{name: "otel_setup_test", rowsTable: "logs"}, false, "", nil)` twice; `otel_setup_test.logs` exists and both calls return nil.
  - `TestRunOtelSetupLoopRetriesUntilSuccess`: a `setup` that fails twice and then succeeds is called exactly three times, with a 1 ms retry interval, and the loop returns. A second case cancels the context while `setup` keeps failing and expects the loop to return.
  - `TestSetupOtelDBRefusesABadName`: for `otel;drop`, `1otel` and the empty string, `setupOtelDB` returns `invalid otel database name '<name>'` and creates nothing.
  - `TestReadCopyCountsTheRankingTable`: a database with a two-row `logs` table; `readCopy(ctx, node, replicatedDB{name: db, rowsTable: "logs"})` returns `rows: 2`. Update the existing `readCopy`, `fixPmm` and `createDB` tests (`pmmdb_test.go:108-140`, `db_test.go:120-138`) for the new argument.
- [ ] **Step 2: Run them.** `cd qan-api2 && go test -run 'TestRunOtel|TestPattern|TestSetupOtelDB|TestReadCopy' . ./migrations/` and `go test ./utils/logpatterns/` from the repo root. Expected: FAIL, `undefined: RunOtel`, `undefined: setupOtelDB` and `undefined: logpatterns`.
- [ ] **Step 3: Implement.** Write the migration, `RunOtel`, `replicatedDB` and its callers, `setupOtelDB`, the loop and the flag. `NewDB` (`db.go:42-112`) changes only in what it passes to `createDB` (:76): it still exits on a QAN migration error, and it never sees the otel chain.
- [ ] **Step 4: Run them again.** Same commands, then `go test ./...` in `qan-api2`. Expected: PASS.
- [ ] **Step 5: Check the HA path on a cluster [I].** On a test Kubernetes cluster with the pmm-ha chart and a Feature Build: after the first start every ClickHouse replica has the `otel` database with the same UUID (`SELECT hostName(), uuid FROM clusterAllReplicas('<cluster>', system.databases) WHERE name = 'otel'`), and `otel.logs` exists on each. Delete one replica's volume and restart it: the leader's repair loop gives it the same UUID again. Record the output in the PR.
- [ ] **Step 6: Commit.**
  ```bash
  git add qan-api2 utils/logpatterns
  git commit -s -m "PMM-15571 Create the otel schema in qan-api2"
  ```

### Task 4: OTEL settings, `PMM_ENABLE_OTEL`, env lock

**Files:**
- Modify:
  - `api/server/v1/server.proto` (`OtelSettings` as `Settings.otel` and `ChangeOtelSettings` as `ChangeSettingsRequest.otel`, at the next free numbers at merge time: 27 and 21 on `main` at `95edead5cd`, where `Settings` uses up to 26 and `ChangeSettingsRequest` up to 20)
  - `managed/models/settings.go` (defaults consts :28-41, struct :68-144, `IsOtelCollectorEnabled`, `fillDefaults` :246-274)
  - `managed/models/database.go` (`migrateDB`, :1676-1741): `seedOtelDefault`, called next to `seedDefaultAdvisorSchedule` (:1703, defined at :1758), the precedent for data that one migration run writes
  - `managed/models/settings_helpers.go` (`ChangeSettingsParams` :57-110, `UpdateSettings` :126-246, `ValidateSettings` :249-322)
  - `managed/utils/envvars/parser.go` (a `case "PMM_ENABLE_OTEL":` like `PMM_ENABLE_ALERTING` at :206-212)
  - `managed/services/server/server.go` (`convertSettings` :434-468, `validateChangeSettingsRequest` :529-588, `ChangeSettings` :641)
- Test:
  - `managed/models/settings_helpers_test.go`
  - `managed/models/database_test.go`
  - `managed/utils/envvars/parser_test.go`
  - `managed/services/server/server_test.go`
  - `api-tests/server/settings/otel_settings_test.go`

**Interfaces:**
- Produces:
  - `type OtelSettings struct { CollectorEnabled *bool \`json:"collector_enabled"\`; LogsRetentionDays uint32 \`json:"logs_retention_days"\`; TracesRetentionDays uint32 \`json:"traces_retention_days"\`; MaxDiskGB uint32 \`json:"max_disk_gb"\`; DiskWatermarkPercent uint32 \`json:"disk_watermark_percent"\`; IngestPaused bool \`json:"ingest_paused"\`; IngestPausedReason string \`json:"ingest_paused_reason"\` }`.
  - `func (s *Settings) IsOtelCollectorEnabled() bool`.
  - `ChangeSettingsParams.Otel *ChangeOtelParams`, with pointer fields that mirror the proto `optional`s.
  - `IngestPaused` and `IngestPausedReason` are internal: Task 10 writes them, they never appear in the API settings, and `GetStatus` exposes them.
  - `const OtelOnForNewInstalls` in `settings.go`: `true` if PMM-15592 has passed by 3.13.0 code freeze, else `false` (ADR-25, D36).
  - `func seedOtelDefault(tx *reform.TX, currentVersion, latestVersion int) error` in `database.go`: when `currentVersion` is 0 and `latestVersion` is the full schema, it stores `otel.collector_enabled = OtelOnForNewInstalls`. It runs before the `SkipFixtures` return, as `seedDefaultAdvisorSchedule` does. In HA the migration lock means exactly one node sees version 0.
- Validation, in `ValidateSettings`:
  - retention 1–365 days for each signal;
  - `max_disk_gb` ≥ 1;
  - `disk_watermark_percent` 50–95;
  - an out-of-range value makes `models.UpdateSettings` return `*models.InvalidArgumentError` naming the field, which `ChangeSettings` already turns into `codes.InvalidArgument` (`server.go:702-710`).

- [ ] **Step 1: Write the failing tests.** In `managed/models/settings_helpers_test.go`, inside the existing `TestSettings` (it uses `testdb.Open(t, models.SkipFixtures, nil)` at :33), add the subtests below at its end; they leave OTEL settings behind that earlier subtests must not see. Defaults are applied by the unexported `fillDefaults`, which `GetSettings` calls, so the upgrade case goes through the database:
  ```go
  t.Run("otel defaults on upgrade", func(t *testing.T) {
      _, err := sqlDB.Exec(`UPDATE settings SET settings = settings - 'otel'`)
      require.NoError(t, err)
      s, err := models.GetSettings(sqlDB)
      require.NoError(t, err)
      assert.False(t, s.IsOtelCollectorEnabled())
      assert.Equal(t, models.OtelSettings{LogsRetentionDays: 7, TracesRetentionDays: 7, MaxDiskGB: 10, DiskWatermarkPercent: 80}, s.Otel)
  })
  t.Run("otel retention change keeps collector_enabled", func(t *testing.T) {
      _, err := models.UpdateSettings(sqlDB, &models.ChangeSettingsParams{Otel: &models.ChangeOtelParams{CollectorEnabled: new(true)}})
      require.NoError(t, err)
      s, err := models.UpdateSettings(sqlDB, &models.ChangeSettingsParams{Otel: &models.ChangeOtelParams{LogsRetentionDays: new(uint32(3))}})
      require.NoError(t, err)
      assert.True(t, s.IsOtelCollectorEnabled())
      assert.Equal(t, uint32(3), s.Otel.LogsRetentionDays)
  })
  t.Run("otel values out of range", func(t *testing.T) {
      for msg, p := range map[string]*models.ChangeOtelParams{
          "invalid argument: otel.logs_retention_days: should be between 1 and 365":   {LogsRetentionDays: new(uint32(0))},
          "invalid argument: otel.traces_retention_days: should be between 1 and 365": {TracesRetentionDays: new(uint32(366))},
          "invalid argument: otel.max_disk_gb: should be at least 1":                  {MaxDiskGB: new(uint32(0))},
          "invalid argument: otel.disk_watermark_percent: should be between 50 and 95": {DiskWatermarkPercent: new(uint32(96))},
      } {
          _, err := models.UpdateSettings(sqlDB, &models.ChangeSettingsParams{Otel: p})
          _, ok := errors.AsType[*models.InvalidArgumentError](err)
          assert.True(t, ok)
          require.EqualError(t, err, msg)
      }
  })
  ```
  The first subtest removes the `otel` key, which is what an upgraded install's row looks like. The second starts from `true`, the value that differs from the default, so it fails if a retention change resets the field. The existing `Defaults` subtest (:38-57) gains the four OTEL defaults and `CollectorEnabled: new(models.OtelOnForNewInstalls)`, because its database is a new install.

  In `managed/models/database_test.go`, add `TestSeedOtelDefault`:
  - a new install (`testdb.Open(t, models.SkipFixtures, nil)`) has a non-nil `Otel.CollectorEnabled` equal to `models.OtelOnForNewInstalls`;
  - a database first set up at a shipped schema version below the latest (`testdb.Open(t, models.SkipFixtures, new(130))`) and then migrated with `testdb.SetupDB(t, sqlDB, models.SkipFixtures, nil)`, as `TestDatabaseMigrations` does (:579), has a nil `Otel.CollectorEnabled`.

  Also add:
  - In `parser_test.go`, `TestEnvVarValidator` subtests: `PMM_ENABLE_OTEL=false` gives `Otel: &models.ChangeOtelParams{CollectorEnabled: new(false)}`; `PMM_ENABLE_OTEL=maybe` gives the error `invalid value 'maybe' for environment variable PMM_ENABLE_OTEL`.
  - In `server_test.go`, in `TestServer/ValidateChangeSettingsRequest` (:243): with `s.envSettings.Otel = &models.ChangeOtelParams{CollectorEnabled: new(false)}`, a request with `otel.collector_enabled=true` gets `FailedPrecondition`, "OTEL is configured via PMM_ENABLE_OTEL environment variable."; the same request with `false` passes, and so does one that sets only `otel.logs_retention_days`.
- [ ] **Step 2: Run them.** `cd managed && go test ./models/ ./utils/envvars/ ./services/server/ -run 'TestSettings|TestSeedOtelDefault|TestEnvVarValidator|TestServer'`. Expected: FAIL to compile, `undefined: models.OtelSettings`.
- [ ] **Step 3: Implement.** Add the proto messages and run `make gen`. Add the model, the defaults, validation, the seed, the env case and the env lock. Then add the response conversion: `IngestPaused` is not exported in `Settings`.
- [ ] **Step 4: Run them again.** Same command. Expected: PASS. Then write the api-test (`api-tests/server/settings/otel_settings_test.go`), which reads the current settings first and restores them in `t.Cleanup`:
  - `GET /v1/server/settings` has `otel.logs_retention_days`, `otel.max_disk_gb` and `otel.disk_watermark_percent` within their ranges, and no `ingest_paused` field;
  - a `PUT` with only `{"otel":{"logs_retention_days":3}}` returns `logs_retention_days=3` and the `collector_enabled` it had before;
  - `logs_retention_days: 0` gets 400 with a message that names `otel.logs_retention_days`.

  On a fresh Feature Build, check by hand that `otel.collector_enabled` equals `OtelOnForNewInstalls`; the api-test can't assume a fresh server.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/server managed/models managed/utils managed/services/server api-tests/server/settings
  git commit -s -m "PMM-15571 Add OTEL settings and PMM_ENABLE_OTEL"
  ```

### Task 5: Server collector config generator

**Files:**
- Create:
  - `managed/services/otel/server_config.go`
  - `managed/services/otel/server_config_test.go`
  - `managed/services/otel/testdata/server-config.golden.yaml`
- Modify: `.github/workflows/otelcol.yml` (Task 1): after the build, run `sudo mkdir -p /srv/otelcol/server-queue`, in case `file_storage` checks its directory when validating [I], and `_build/otelcol validate --config managed/services/otel/testdata/server-config.golden.yaml`.

**Interfaces:**
- Consumes the key names and behaviour recorded in Task 1, Step 1.
- Produces:
  - `type ServerConfigParams struct { ClickHouseAddr, Database, Username, Password string; ReceiverEndpoint, TelemetryEndpoint string; QueueDir string; QueueBytes int64; LogsRetentionDays uint32 }`. `QueueDir` is `/srv/otelcol/server-queue` in production; tests use a temp directory. `QueueBytes` is a tenth of `max_disk_gb` (1 GiB at the default 10 GB), provisional until PMM-15592. A change of `max_disk_gb` or `logs_retention_days` re-renders the config.
  - `func ServerCollectorConfig(p ServerConfigParams) ([]byte, error)`, which marshals typed structs with `gopkg.in/yaml.v3`. Keys are sorted, so the output is deterministic.
  - `func escapeConfmap(s string) string`, which replaces `$` with `$$`. It is applied to every string that comes from env, files or settings.
- Config content:
  - `receivers.otlp.protocols.http.endpoint` = `ReceiverEndpoint` (`127.0.0.1:4318`). No `grpc` key.
  - Processors, in this order: `memory_limiter` (`check_interval: 1s`, `limit_mib: 256`), then `transform/timestamp`, then `transform/redact`, both with `error_mode: ignore`, so a statement that fails on one record doesn't fail the batch [I]. No `batch` processor (D41).
  - `transform/timestamp` (D42, D49), `log_statements`, context `log`, with `<H>` = `LogsRetentionDays` × 24 [I: function and path names; Task 1, Step 1, point 8]:
    - `delete_key(attributes, "pmm.original_timestamp")`, so a sender can't set it;
    - `set(time, observed_time) where time_unix_nano == 0`, then `set(time, Now()) where time_unix_nano == 0` for a sender that set neither;
    - `set(attributes["pmm.original_timestamp"], String(time_unix_nano)) where time < Now() - Duration("<H>h") or time > Now() + Duration("24h")`;
    - `set(time, Now()) where attributes["pmm.original_timestamp"] != nil`.

    A record with no timestamp gets the time the node read it, and no attribute. After that, a record older than the logs retention, or more than one day ahead, is stored at the time the server received it, and keeps its own time in the attribute, in Unix nanoseconds. So every partition stays inside the retention window.
  - `transform/redact`, `log_statements`, context `log`:
    - `replace_pattern(body, "(?i)(bearer\\s+)[A-Za-z0-9._~+/=-]+", "$$1[REDACTED]")`
    - `replace_pattern(body, "glsa_[A-Za-z0-9_]+", "[REDACTED]")`
    - `replace_pattern(body, "(?i)(authorization\"?\\s*[:=]\\s*\"?)[^\\s\",]+(\\s+[^\\s\",]+)?", "$$1[REDACTED]")`
    - `replace_pattern(body, "(?i)(password\\s*=\\s*)[^\\s&;,]+", "$$1[REDACTED]")`
    - `replace_pattern(body, "(?i)(\"?(?:password|passwd|pwd|secret|token|api_key)\"?\\s*[:=]\\s*\"?)[^\\s\",&;)]{4,}", "$$1[REDACTED]")`, for key/value secrets, JSON included. A value has at least 4 characters, so MySQL's `(using password: YES)` stays readable;
    - `replace_pattern(body, "(://[^:/@\\s]+:)[^@/\\s]+@", "$$1[REDACTED]@")`, for credentials in URLs and connection strings;
    - `replace_pattern(body, "(?i)(identified\\s+(?:with\\s+\\S+\\s+)?by\\s+')[^']*", "$$1[REDACTED]")`, for MySQL `IDENTIFIED BY '…'`;
    - `replace_pattern(body, "(?i)(\\bpassword\\s+')[^']*", "$$1[REDACTED]")`, for PostgreSQL `CREATE ROLE` and `ALTER ROLE … PASSWORD '…'`, which the default `log_min_error_statement = error` writes to the log when the statement fails [I];
    - the same eight as `replace_all_patterns(attributes, "value", …)` and `replace_all_patterns(resource.attributes, "value", …)`.
    - The regexes above are a starting point; Task 8's corpus decides them.
  - `exporters.clickhouse`:
    - `endpoint: tcp://<addr>?dial_timeout=10s`, `database: <Database>`, `username`, `password`, `logs_table_name: logs`, `create_schema: false`, `timeout: 10s`;
    - `retry_on_failure: {enabled: true, initial_interval: 5s, max_interval: 30s, max_elapsed_time: 0}`, or `1h` if Task 1, Step 1, point 7 found that the exporter retries a rejected batch (D48). With 0 a batch is never dropped for age (D41). The struct field for `max_elapsed_time` has no `omitempty`: a missing key means the exporter's default, which gives up;
    - `sending_queue: {enabled: true, storage: file_storage, sizer: bytes, queue_size: QueueBytes}`, with the exporter helper's batching inside it: batches of up to 10,000 records, flushed after 5 s at the latest, under the key names Task 1, Step 1 recorded. A record is acknowledged to the sender only once it is in the queue on disk, and leaves the queue only after ClickHouse took it (D31, D41).
    - The queue is sized in bytes, because it shares its volume with PostgreSQL, VictoriaMetrics and ClickHouse. When it is full the receiver refuses new data and the node collectors keep it.
  - `extensions.file_storage`: `directory: QueueDir`, `compaction.on_start: true`; listed in `service.extensions`. In HA each replica has its own, on its `/srv` volume. pmm-managed creates the directory (Task 6b).
  - `service.telemetry.metrics`: a pull reader on `TelemetryEndpoint` (`127.0.0.1:4319`), level `normal`.
  - `service.pipelines.logs: [otlp] → [memory_limiter, transform/timestamp, transform/redact] → [clickhouse]`.

- [ ] **Step 1: Write the failing tests.** `testParams` is a package-level value in the test file: `ClickHouseAddr: "127.0.0.1:9000"`, `Database: "otel"`, `Username: "otel_writer"`, `Password: "otel_writer"`, `ReceiverEndpoint: "127.0.0.1:4318"`, `TelemetryEndpoint: "127.0.0.1:4319"`, `QueueDir: "/srv/otelcol/server-queue"`, `QueueBytes: 1 << 30`, `LogsRetentionDays: 7`.
  ```go
  func TestServerCollectorConfigGolden(t *testing.T) {
      b, err := ServerCollectorConfig(testParams)
      require.NoError(t, err)
      expected, err := os.ReadFile(filepath.Join("testdata", "server-config.golden.yaml"))
      require.NoError(t, err)
      assert.Equal(t, string(expected), string(b))
  }

  func TestServerCollectorConfigEscapesSecrets(t *testing.T) {
      p := testParams
      p.Password = `p$a'"#ss${env:HOME}`
      b, err := ServerCollectorConfig(p)
      require.NoError(t, err)
      var cfg map[string]any
      require.NoError(t, yaml.Unmarshal(b, &cfg))
      pw := cfg["exporters"].(map[string]any)["clickhouse"].(map[string]any)["password"]
      assert.Equal(t, `p$$a'"#ss$${env:HOME}`, pw)
  }

  ```
  Add `TestServerCollectorConfigHasNoGRPC`: the keys of `receivers.otlp.protocols` are exactly `[http]`.

  Add `TestServerCollectorConfigDelivery`: unmarshal into a map and assert that `exporters.clickhouse.retry_on_failure` **has** the key `max_elapsed_time` with the value Task 1 chose (0 or `1h`), that `sending_queue.storage` is `file_storage` and `sending_queue.sizer` is `bytes`, and that the logs pipeline's processors are exactly `[memory_limiter, transform/timestamp, transform/redact]`.

  Add `TestServerCollectorConfigTimestampWindow`: with `LogsRetentionDays: 3`, the `transform/timestamp` statements contain `Duration("72h")` and `Duration("24h")`.
- [ ] **Step 2: Run them.** `cd managed && go test ./services/otel/ -run ServerCollectorConfig`. Expected: FAIL, the package does not exist.
- [ ] **Step 3: Implement `ServerCollectorConfig`** with typed structs, one per config section.
- [ ] **Step 4: Run them again.** Same command. Expected: PASS. Then add the `validate` step to the workflow and check that it is green: the pinned binary accepts the golden config. Task 8 proves that the timestamp window, the redaction regexes, `$$1` and the disk queue behave as intended in the real collector.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed/services/otel .github/workflows/otelcol.yml
  git commit -s -m "PMM-15571 Generate the server collector config"
  ```

### Task 6: supervisord program `otel-collector`

**Files:**
- Create: `managed/testdata/supervisord.d/otel-collector.ini`
- Modify:
  - `managed/services/supervisord/supervisord.go`:
    - a `{{define "otel-collector"}}` block in `templates` (:222-413);
    - `UpdateOtelCollector`, and a `continue` for `otel-collector` in the loop of `UpdateConfiguration` (:118-151), next to the `victoriametrics` and `nomad-server` cases;
    - the `OtelCollectorEnabled` param in `marshalConfig` (:450-533): `settings.IsOtelCollectorEnabled() && !settings.Otel.IngestPaused`.
  - `build/ansible/roles/pmm-images/tasks/main.yml`: a `file` task for `/etc/otel-collector`, `state: directory`, owner `pmm`, group `root`, mode `0775`, next to the `/etc/victoriametrics-promscrape.yml` task (:172-178). The image runs as UID 1000 or as any UID in group 0 (`build/docker/server/entrypoint.sh:31-32`), so the directory can't be created at runtime and must be group-writable, like `/etc/supervisord.d`.
  - `build/ansible/pmm-docker/post-build.yml`: add `otel-collector.ini` to "Remove auto-generated config files" (:48-58), and a task that removes `/etc/otel-collector/config.yaml`. pmm-managed runs during the image build and writes both.
- Test: `managed/services/supervisord/supervisord_test.go`

**Interfaces:**
- Consumes the `OtelSettings` fields `CollectorEnabled` and `IngestPaused` (Task 4).
- Produces:
  - the supervisord program `otel-collector`, with every field the other programs set:
    ```ini
    [program:otel-collector]
    priority = 13
    command = /usr/local/percona/pmm/tools/otelcol --config=/etc/otel-collector/config.yaml
    autorestart = true
    autostart = {{ .OtelCollectorEnabled }}
    startretries = 1000
    startsecs = 1
    stopsignal = INT
    stopwaitsecs = 30
    stdout_logfile = /srv/logs/otel-collector.log
    stdout_logfile_maxbytes = 10MB
    stdout_logfile_backups = 3
    redirect_stderr = true
    ```
    The collector logs to stderr, so `redirect_stderr` is what fills the log file. `startretries = 1000` is qan-api2's value, for the same reason: ClickHouse may not be ready at boot.
  - `func (s *Service) UpdateOtelCollector(settings *models.Settings) (bool, error)`: under `supervisordConfigsM`, render only this template, and call `saveConfigAndReload("otel-collector", …)` (:601) when it differs from the file. When it doesn't, skip that function, which logs every unchanged call at Info (:613-615) and would on each pass of Task 6b's loop, and call `reload` only if `ProgramStatus` is `ERROR`: supervisord has not loaded the program, because pmm-managed stopped between the write and the reload. It returns whether the file changed.
  - **The file is never removed; `autostart` carries the state.** A change of `autostart` changes the file, so `reload` (:432-447) runs `supervisorctl reread` and `update otel-collector`. supervisord then stops the group, loads the new definition, and starts it only if `autostart` is true [I: supervisor 4.2.4; Step 1 tests it]. That is the start path and the stop path (F17).
  - `func (s *Service) ProgramStatus(ctx context.Context, program string) string`: the second word of `supervisorctl status <program>`: `RUNNING`, `BACKOFF`, …, `ERROR` for a program supervisord doesn't know, "" without output. `GetStatus` needs it (Task 9, D48): `ProgramState` (:185) is true for `STARTING` and `BACKOFF` too (:199-201).
  - `UpdateConfiguration` does not write this program: Task 6b's service is its only writer, and a pause or resume re-renders no other program.

- [ ] **Step 1: Check the supervisord behaviour the design rests on [I].** Add a subtest to `TestDevContainer` (`supervisord_test.go:153`), which runs against the real supervisord 4.2.4 wherever PMM's supervisord is present: in the dev container, and in CI in `.github/workflows/managed.yml`, which runs the managed tests inside it:
  - `AutostartToggle`: with `saveConfigAndReload`, write a program `t-otel-toggle` (`command = /usr/bin/sleep 600`, `autostart = true`, `startsecs = 0`); `ProgramState` is `true`. Write it again with `autostart = false`; `ProgramState` is a non-nil `false`. Write it with `autostart = true` again; `ProgramState` is `true`. The subtest removes its file and runs `update` in a `defer` of its own, as the `UpdateConfiguration` subtest does (:177-192).

  Run it in the dev container (`make env-up`): `docker exec -u root pmm-server go test ./managed/services/supervisord/ -run TestDevContainer`. Expected: PASS. If the second assertion fails (the program keeps running), `UpdateOtelCollector` also runs `supervisorctl stop otel-collector` when the program should not run; add that to Step 4 and to the tests below.
- [ ] **Step 2: Write the failing tests.**
  - `TestConfig` (:36) picks up the new template; its golden file `managed/testdata/supervisord.d/otel-collector.ini` has `autostart = false`, because the test's settings don't enable OTEL.
  - `TestConfigOtelCollectorAutostart`: `marshalConfig` renders `autostart = true` for settings with `CollectorEnabled: new(true)`, and `autostart = false` for the same settings with `IngestPaused: true`.
  - `TestUpdateOtelCollector`, with a temp config directory and a fake `supervisorctl` that appends its arguments to a file (extend `fakeSupervisorctl`, :248-262, with that one line):
    - first call, enabled: returns `true`; the file has `autostart = true`; the recorded calls are exactly `reread` and `update otel-collector`;
    - same settings again: returns `false`; the only further call is `status otel-collector`;
    - the same, with the fake printing `otel-collector: ERROR (no such process)`: `reread` and `update otel-collector` again;
    - disabled: returns `true`; the file is still there, with `autostart = false`; `reread` and `update otel-collector` again.
  - `TestUpdateConfigurationSkipsOtelCollector`: after `UpdateConfiguration(settings)` on a temp directory with the fake `supervisorctl`, there is no `otel-collector.ini`.
  - `TestProgramStatus`, with the status lines of `TestProgramRunningStatuses` (:265-295): `RUNNING`, `BACKOFF`, `ERROR` for "no such process", and "" for no output.
- [ ] **Step 3: Run them.** `cd managed && go test ./services/supervisord/`. Expected: FAIL.
- [ ] **Step 4: Implement** the template, the param, `UpdateOtelCollector`, `ProgramStatus`, the skip, and the Ansible tasks.
- [ ] **Step 5: Run them again.** Same command. Expected: PASS.
- [ ] **Step 6: Check the image on a Feature Build.**
  - `docker run --rm --entrypoint sh <image> -c 'ls -ld /etc/otel-collector; ls /etc/otel-collector /etc/supervisord.d'` shows the directory as `drwxrwxr-x pmm root`, empty, and no `otel-collector.ini`.
  - Start the image with `--user 12345:0`, turn OTEL on (after Task 6b), and check that `supervisorctl status otel-collector` is `RUNNING` and `/etc/otel-collector/config.yaml` is mode 0600, owned by 12345.
- [ ] **Step 7: Commit.**
  ```bash
  git add managed/services/supervisord managed/testdata build/ansible/roles/pmm-images build/ansible/pmm-docker/post-build.yml
  git commit -s -m "PMM-15571 Add the otel-collector supervisord program"
  ```

### Task 6b: `otel.Service`: config file, runtime toggle, HA reconcile

**Files:**
- Create:
  - `managed/services/otel/service.go`
  - `managed/services/otel/deps.go`
  - `managed/services/otel/service_test.go`
- Modify:
  - `.mockery.yaml`: the `managed/services/otel` interfaces, and `otelService` under `managed/services/server` (:80-88).
  - `managed/services/server/deps.go` and `server.go`: `Params.Otel` (:91-108), and a call in `UpdateConfigurations` (:871-899) after the supervisord call.
  - `managed/services/server/logs_test.go` (`TestFiles`, :178) and `api-tests/server/logs_test.go` (:85): skip `otel-collector.log` in the loop over the files, as `TestFiles` skips `extensions.conf` (:186). `logs.zip` takes every `/srv/logs/*.log` (`logs.go:157-160`), and this one exists only where supervisord has opened it. `logs.go` does not change: the collector config holds a password and stays out of `logs.zip`.
  - `managed/cmd/pmm-managed/main.go`:
    - flags `--clickhouse-otel-name` (`PMM_CLICKHOUSE_OTEL_DATABASE`, default `otel`) and `--clickhouse-otel-writer-username` (`PMM_CLICKHOUSE_OTEL_WRITER_USER`, default `otel_writer`), next to the ClickHouse flags (:850-853). `pmm-managed-init` has checked the name before supervisord starts (Task 2);
    - the writer password, read once at startup with `readCredential(l, "", secrets.ClickHouseOtelWriterPassword, "otel_writer")` (:724-735), next to the ClickHouse password (:916);
    - construct `otel.Service`, pass it to `server.Params` (:1186), and run `Run` on every replica (not as a leader service).

**Interfaces:**
- Consumes:
  - `ServerCollectorConfig` (Task 5);
  - `models.GetSettings`, and the `OtelSettings` fields `CollectorEnabled`, `IngestPaused`, `MaxDiskGB` and `LogsRetentionDays` (Task 4);
  - the credential `secrets.ClickHouseOtelWriterPassword` (Task 2). Nothing here reads a password from the environment;
  - from `supervisord.Service`, in the `supervisordService` interface in `deps.go`: `UpdateOtelCollector(settings *models.Settings) (bool, error)` (Task 6), and, as they exist on `main`, `RestartSupervisedService(ctx context.Context, serviceName string) error` (`supervisord.go:217`) and `ProgramState(ctx context.Context, program string) *bool` (:185).
- Produces:
  - `func New(params Params) *Service`, with `Params{DB *reform.DB; Supervisord supervisordService; StateUpdater stateUpdater; ConfigPath string; ClickHouse ServerConfigParams}`. `stateUpdater` is `RequestStateUpdate(ctx context.Context, pmmAgentID string)` in `deps.go`. `ClickHouse` holds the fixed part of the config; the service fills `QueueBytes` and `LogsRetentionDays` from the settings.
  - `func (s *Service) UpdateConfiguration(ctx context.Context, settings *models.Settings) error`. Under the service's own mutex, which the API path and the loop share:
    1. `run` is `settings.IsOtelCollectorEnabled() && !settings.Otel.IngestPaused`.
    2. If `run`: create `QueueDir` with `os.MkdirAll`, render the config, and write it with `dir.WriteFileAtomic` (`managed/utils/dir/dir.go:51`), mode 0600, only when the content differs from the file. If not `run`, the config file is left as it is.
    3. Call `Supervisord.UpdateOtelCollector(settings)`. This starts or stops the program when the state changed, and the config is already in place when it starts.
    4. If `run`, the config changed and the ini did not: `RestartSupervisedService(ctx, "otel-collector")`.
    5. If `run` and nothing changed: ask `ProgramState(ctx, "otel-collector")`, and restart the program when the answer is a non-nil `false` (STOPPED or FATAL). A nil answer is left alone.
  - `func (s *Service) LastError() string`: the error of the last `UpdateConfiguration`, or "". `GetStatus` shows it (Task 9).
  - `func (s *Service) Run(ctx context.Context)`: call `reconcile` at start and then every 30 s until `ctx` is done.
  - `func (s *Service) reconcile(ctx context.Context) error` (unexported, so tests drive it without a clock): read the settings, call `UpdateConfiguration`, and, when the effective state `run` differs from the one the previous call saw, call `StateUpdater.RequestStateUpdate(ctx, models.PMMServerAgentID)`. The first call after start only records the state. The id is read at call time: HA setup reassigns that variable (`managed/models/agent_model.go:115-118`).

    In HA, each pod's pmm-agent talks only to its own pod's pmm-managed (F14), so this is how the other replicas' server collectors start or stop (plan 02, Task 8), also after a pause or resume the leader's cleaner wrote.
  - `Server.UpdateConfigurations` calls `otel.UpdateConfiguration` and logs its error; it does not return it. Startup retries `UpdateSettingsFromEnv` until it succeeds (`server.go:140-180`), and an OTEL problem must not hold PMM Server's start. The loop tries again within 30 s.

- [ ] **Step 1: Write the failing tests.** Settings are built explicitly, because `Settings.fillDefaults` is unexported:
  ```go
  func enabledSettings() *models.Settings {
      return &models.Settings{Otel: models.OtelSettings{CollectorEnabled: new(true), LogsRetentionDays: 7,
          TracesRetentionDays: 7, MaxDiskGB: 10, DiskWatermarkPercent: 80}}
  }

  func newTestService(t *testing.T) (*Service, *mockSupervisordService, string, ServerConfigParams) {
      t.Helper()
      sv := newMockSupervisordService(t)
      path := filepath.Join(t.TempDir(), "config.yaml")
      ch := testParams
      ch.QueueDir = filepath.Join(t.TempDir(), "queue")
      return New(Params{Supervisord: sv, ConfigPath: path, ClickHouse: ch}), sv, path, ch
  }

  func TestUpdateConfigurationFirstEnable(t *testing.T) {
      s, sv, path, want := newTestService(t)
      settings := enabledSettings()
      sv.On("UpdateOtelCollector", settings).Return(true, nil).Once()

      require.NoError(t, s.UpdateConfiguration(t.Context(), settings))

      fi, err := os.Stat(path)
      require.NoError(t, err)
      assert.Equal(t, os.FileMode(0o600), fi.Mode().Perm())
      want.QueueBytes, want.LogsRetentionDays = 1<<30, 7
      expected, err := ServerCollectorConfig(want)
      require.NoError(t, err)
      actual, err := os.ReadFile(path)
      require.NoError(t, err)
      assert.Equal(t, string(expected), string(actual))
      assert.DirExists(t, want.QueueDir)
  }
  ```
  Add, in the same style:
  - `TestUpdateConfigurationRestartsOnConfigChange`: the file holds `stale`; `UpdateOtelCollector(settings)` returns `false`; `RestartSupervisedService(ctx, "otel-collector")` is called once.
  - `TestUpdateConfigurationUnchangedLeavesRunningProgram`: the file already holds the rendered config; `UpdateOtelCollector` returns `false`; `ProgramState(ctx, "otel-collector")` returns `new(true)`. No restart: the mock has no such expectation, so a call fails the test.
  - `TestUpdateConfigurationStartsStoppedProgram`: the same, with `ProgramState` returning `new(false)`; `RestartSupervisedService` is called once.
  - `TestUpdateConfigurationDisabled`: with `CollectorEnabled: new(false)`, and again with enabled settings and `IngestPaused: true`: `UpdateOtelCollector(settings)` once, no config file is written, nothing else is called.
  - `TestUpdateConfigurationRecordsError`: `UpdateOtelCollector` returns an error; `UpdateConfiguration` returns it wrapped, and `LastError()` is its text; after a successful call `LastError()` is "".
  - `TestReconcileRequestsStateUpdateOnChange`, with `go-sqlmock` for the settings row (`SELECT settings FROM settings`) and, for each pass, the supervisord expectations its state needs: the first `reconcile` reads `{"otel":{"collector_enabled":false}}` and makes no state request; the second reads `{"otel":{"collector_enabled":true}}` and calls `RequestStateUpdate(ctx, models.PMMServerAgentID)` once; a third with the same row makes none; a fourth with `"ingest_paused":true` added calls it once more.

  In `managed/services/server/server_test.go`, add `TestUpdateConfigurationsAppliesOtel`: with `newMockOtelService(t)`, `UpdateConfigurations` calls `UpdateConfiguration(ctx, <the stored settings>)` once, and returns nil when that call returns an error. Give the shared `newTestServerWithHA` (:61-121) the mock as well.
- [ ] **Step 2: Run them.** `cd managed && go test ./services/otel/ ./services/server/`. Expected: FAIL.
- [ ] **Step 3: Implement** the service and the wiring, and the skip in the two `logs.zip` tests. Run `make gen` for the mocks.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed .mockery.yaml api-tests/server/logs_test.go
  git commit -s -m "PMM-15571 Reconcile otel-collector on every replica"
  ```

### Task 7: `/otlp/` behind `auth_request` with the Admin role

**Files:**
- Modify:
  - `build/ansible/roles/nginx/files/conf.d/pmm.conf`:
    - an upstream `otel-collector { server 127.0.0.1:4318; keepalive 32; }` next to the others (:1-48);
    - `location /otlp/ { proxy_pass http://otel-collector/; proxy_http_version 1.1; proxy_set_header Connection ""; client_body_buffer_size 10m; }`, modelled on `location = /victoriametrics/api/v1/write` (:261-267). Unlike that one it is a prefix location. It inherits the server-level `auth_request` (:109) and `client_max_body_size 10m` (:71).
  - `managed/services/grafana/auth_server.go`: `"/otlp": admin` in `rules` (:55-155). The key has no trailing slash: `resolveRule` (:645) walks prefixes with `nextPrefix`, and `/otlp` would never reach `"/otlp/"`.
- Test:
  - `managed/services/grafana/auth_server_test.go` (`TestResolveRule`, :192)
  - `api-tests/server/otlp_test.go`

- [ ] **Step 1: Write the failing tests.** Add `TestResolveRule` cases `{http.MethodPost, "/otlp/v1/logs", admin}` and `{http.MethodPost, "/otlp", admin}`. In `api-tests/server/otlp_test.go`, with a helper `setCollectorEnabled(t, enabled)` that changes `otel.collector_enabled` through `PUT /v1/server/settings` and restores the previous value in `t.Cleanup`:
  - `TestOTLPAuth`: a POST of `{"resourceLogs":[]}` to `/otlp/v1/logs` gives 401 without credentials and 403 with a Viewer created in the test (`createUserWithRole`, `api-tests/server/auth_test.go:318`). Both hold whatever the collector's state is. Then `setCollectorEnabled(t, true)`, and poll the same POST as Admin for up to 90 s until it returns 200.
  - `TestOTLPWhenCollectorDisabled`: `setCollectorEnabled(t, false)`, then poll the POST as Admin for up to 90 s until it returns 502. api-tests can't run `supervisorctl`; the status code is the observable effect.

  The two tests change one server-wide setting, so they don't run in parallel with each other.
- [ ] **Step 2: Run the unit test.** `cd managed && go test ./services/grafana/ -run TestResolveRule`. Expected: FAIL, `/otlp/v1/logs` resolves to `grafanaAdmin`.
- [ ] **Step 3: Implement** the rule and the nginx location.
- [ ] **Step 4: Run them again.** The unit test is expected to PASS. The nginx location and the `otelcol` binary are part of the image, so run the api-tests against a Feature Build: `PMM_SERVER_URL=https://admin:<password>@<host>/ go test -count=1 -p 1 -v ./api-tests/server -run OTLP -pmm.server-insecure-tls`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add build/ansible/roles/nginx managed/services/grafana api-tests/server/otlp_test.go
  git commit -s -m "PMM-15571 Proxy /otlp/ to the collector for Admins"
  ```

### Task 8: Contract tests against the pinned collector and the migrated schema

**Files:**
- Create: `managed/services/otel/oteltest/oteltest.go`, `managed/services/otel/contract_test.go` and `managed/services/otel/testdata/redaction-corpus.txt`
- Modify: `.github/workflows/otelcol.yml` (Task 1). After the build it runs:
  ```bash
  make -C qan-api2 start-clickhouse
  set -o pipefail
  PMM_OTEL_CONTRACT_BINARY="$PWD/_build/otelcol" \
  PMM_OTEL_CONTRACT_CLICKHOUSE="clickhouse://default:clickhouse@127.0.0.1:19000/default" \
    go test -count=1 -timeout 30m -v -run '^TestContract' ./managed/services/otel/ | tee contract.log
  ! grep -q -- '--- SKIP' contract.log
  ```
  The last line makes a skipped contract test a CI failure (D39).

**Interfaces:**
- Consumes `ServerCollectorConfig` (Task 5), the `otelcol` binary (Task 1), `migrations.RunOtel` (Task 3) and the `otel_writer` profile and grant (Task 2).
- Every test here is named `TestContract…`. It is skipped when `PMM_OTEL_CONTRACT_BINARY` or `PMM_OTEL_CONTRACT_CLICKHOUSE` is unset, which is the case in `managed.yml`, and fails when either is set but unusable. `PMM_OTEL_CONTRACT_CLICKHOUSE` is the DSN of a user that may create databases and users.
- Produces `package oteltest`, for the contract tests of every plan: `func NewContractDB(t *testing.T) *ContractDB`, with the fields `AdminDSN`, `WriterDSN`, `ReaderDSN` and `Database`. It skips the test when `PMM_OTEL_CONTRACT_CLICKHOUSE` is unset. It creates a database `otel_contract_<random>` and runs `migrations.RunOtel` on it, so no test depends on a database another one made, and the configurable name is exercised (D46). It creates a writer and a reader with random names, the password ``p$a'"#ss${env:HOME}${file:/etc/hostname}``, the profiles `otel_writer` and `otel_reader` from the drop-in that `start-clickhouse` mounts (Task 2), and the grants `SHOW GRANTS` prints for those two users, rewritten for the new users and database: a host connection can't log in as the loopback-only users themselves. `t.Cleanup` drops all three.
- Test helpers in `contract_test.go`:
  - `startCollector(t, db, params) *collector`: skip without `PMM_OTEL_CONTRACT_BINARY`; take the user, password and database from `db.WriterDSN`; render the config with free ports for the receiver and telemetry endpoints and a temp `QueueDir`, and start the binary. `stop()` sends SIGINT and waits up to 30 s; `kill()` sends SIGKILL. `t.Cleanup` stops a collector that still runs. The command is not bound to the test context: cancelling one kills with SIGKILL, which would turn every graceful stop into a crash.
  - `newProxy(t, target) *proxy`: a TCP forwarder inside the test, with `close()` (stop listening and cut every connection) and `open()` (listen again on the same port). The collector's `ClickHouseAddr` is the proxy, so a test takes ClickHouse away and gives it back without touching the container.
  - `postLogs(t, endpoint, records…) int`: POST OTLP JSON and return the status code. `storedBodies(t, like string) []string`: the distinct `Body` values that match, read as the admin user.

- [ ] **Step 1: Write the tests.** All of them call `t.Parallel()`; each has its own collector, ports, queue directory and database.
  - `TestContractRedactionAndSchema`: POST one record with the body `contract-<uuid> Authorization: Bearer secret-token-123 password=hunter2 glsa_abc_123 ^anchor$` and resource attributes `pmm.node_id=n1`, `pmm.service_id=s1`. Poll up to 30 s for the row. Assert:
    - the stored body is exactly `contract-<uuid> Authorization: [REDACTED] password=[REDACTED] [REDACTED] ^anchor$`, so `$$1` reached the regexp as `$1`;
    - `PmmNodeId` is `n1`; `PatternHash` is not zero; `EventId` is not the nil UUID (the exporter inserts named columns, so the `DEFAULT` applies);
    - a TCP connection to `127.0.0.1:4317` is refused;
    - the row arrived at all, which proves the collector logged in with the password above, taken verbatim (Review Focus 2).

    Also send every line of `testdata/redaction-corpus.txt`. It has three sections:
    - `# must-mask`: JSON `"password": "…"`, MySQL, PostgreSQL and MongoDB connection strings with credentials, `https://user:pass@host`, `PGPASSWORD=…`, `--password=…`, `IDENTIFIED BY '…'`, PostgreSQL `ALTER ROLE … PASSWORD '…'` and `CREATE ROLE … ENCRYPTED PASSWORD '…'`, bearer and `glsa_` tokens. Each line names its secret; the test fails if any secret is stored.
    - `# must-keep`: lines the test expects stored unchanged, such as MySQL's `Access denied for user 'u'@'h' (using password: YES)`.
    - `# known-gaps`: personal data and free-text secrets that the patterns don't cover. The test asserts they pass through unmasked, so the docs can list exactly what redaction misses.
  - `TestContractQueueSurvivesRestart`: close the proxy; POST 100 records `queue-<uuid>-<n>`, each answered 200; `stop()`; start a second collector on the same `QueueDir`; open the proxy. Within 60 s all 100 bodies are stored. Duplicates are allowed (D31), gaps are not.
  - `TestContractQueueSurvivesKill`: the same, with `kill()` straight after the last 200. This is what fails if batching sits in front of the queue (D41).
  - `TestContractLongOutage`: POST 100 records, close the proxy for 11 minutes while posting 10 more every minute, open it. Within 2 minutes every record is stored. 11 minutes is longer than D32's 10-minute outage.
  - `TestContractFullQueueRefuses`: a collector with `QueueBytes` of 256 KiB and the proxy closed. POST 1 KiB records until one is refused, at most 2,000; assert that one was refused and that its status is 429 or 503. Open the proxy; every record that was answered 200 is stored.
  - `TestContractTimestampWindow`, with `LogsRetentionDays: 7`: four records: 400 days old, 3 days ahead, 2 days old, and one with no timestamp and an observed time 2 hours old. The first two are stored with a `Timestamp` less than 5 minutes from `now64()` and a `pmm.original_timestamp` attribute equal to the time sent; the third keeps its timestamp; the fourth has its observed time as `Timestamp` (D49). Neither of the last two has the attribute.
  - `TestContractBackfillAcrossManyDays`, with `LogsRetentionDays: 365`: one request with 150 records, one per day going back 150 days. It is answered 200 and all 150 are stored under their own dates. This fails without the writer profile's `max_partitions_per_insert_block` (Task 2).
  - `TestContractRejectedBatchDoesNotBlock` (D48): the same request with the writer moved to the `default` profile, so ClickHouse refuses it, and 10 s later 10 records dated now. Within 60 s the 10 are stored, and `system.query_log` has a refused insert of the writer with a non-empty `exception`.
- [ ] **Step 2: Prove the tests can fail.** Run each against a scratch copy of the generator's output with the change it covers taken out, and record the failures in the PR:
  - without `transform/redact`: `TestContractRedactionAndSchema` fails on the secrets;
  - with `max_elapsed_time: 300s`: `TestContractLongOutage` loses records;
  - with a `batch` processor in front and no batching in the exporter: `TestContractQueueSurvivesKill` loses records;
  - without `transform/timestamp`: `TestContractTimestampWindow` fails;
  - with a user on the `default` profile: `TestContractBackfillAcrossManyDays` fails.
- [ ] **Step 3: Restore the generator's config.** No production code changes, unless a test exposes a regex, `$$` or key-name problem; fix that in `server_config.go`. If `TestContractQueueSurvivesKill` can't pass at the pinned version, D41's fallback applies (Task 1, Step 1): the test then asserts the documented bound instead, that only records sent in the last 5 s before the kill are missing.
- [ ] **Step 4: Run it.** Locally: `cd qan-api2 && make start-clickhouse`, then the workflow's `go test` command with a locally built binary. Then check that the CI workflow is green. Expected: PASS, in about 13 minutes.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed/services/otel .github/workflows/otelcol.yml
  git commit -s -m "PMM-15571 Add collector-schema contract tests"
  ```

### Task 9: `OtelService`: status and purge

**Files:**
- Create:
  - `api/otel/v1/otel.proto`
  - `managed/services/otel/grpc.go`
  - `managed/services/otel/tables.go`
  - `managed/services/otel/grpc_test.go`
  - `api-tests/otel/status_test.go`
- Modify:
  - `api/Makefile` (register the domain the way realtimeanalytics is registered at :22,39,59,78,127)
  - `managed/cmd/pmm-managed/main.go` (gRPC and gateway registration, next to the realtimeanalytics service at :359-363)
  - `managed/services/grafana/auth_server.go` (`"/v1/otel": admin`) and `auth_server_test.go`
  - `managed/services/otel/deps.go` and `.mockery.yaml` (Task 6b): `ClickHouse`, `writerProbe`, and `ProgramStatus` in `supervisordService`

**Interfaces:**
- Produces:
  - `rpc GetStatus(GetStatusRequest) returns (GetStatusResponse)` at `GET /v1/otel/status`. The response: `bool collector_enabled = 1; bool collector_running = 2; bool ingest_paused = 3; string ingest_paused_reason = 4; uint64 disk_bytes = 5; float disk_used_percent = 6; string last_error = 7;`.
  - `rpc Purge(PurgeRequest) returns (PurgeResponse)` at `POST /v1/otel:purge`. It truncates exactly the tables in `dataTables`, each with `TRUNCATE TABLE <db>.<table> SETTINGS max_table_size_to_drop = 0` (D42): the server default of 50 GB (`build/ansible/roles/clickhouse/files/default-config.xml:1298-1306`) would refuse a larger table [I: the setting is accepted per query on 26.3; `TestContractCleaner` in Task 10 checks it].
  - `var dataTables = []string{"logs"}` in `managed/services/otel/tables.go`. Plan 05 appends its trace tables in a task of its own (D45). Purge and the cleaner use only this list, so `otel_schema_migrations` is never touched.
  - `type ClickHouse interface { QueryRowContext(ctx context.Context, q string, args ...any) *sql.Row; ExecContext(ctx context.Context, q string, args ...any) (sql.Result, error); QueryContext(ctx context.Context, q string, args ...any) (*sql.Rows, error) }` in `deps.go`. The existing ClickHouse client (`main.go:1130`) satisfies it. Its DSN names the QAN database, so every statement here names the otel database explicitly, from `--clickhouse-otel-name` (Task 6b).
  - `type writerProbe interface { Probe(ctx context.Context) error }` in `deps.go`: as the writer, runs `INSERT INTO <db>.logs (Body) SELECT '' WHERE 0`, with a 5 s timeout. It stores nothing and needs the INSERT grant, which a login does not prove (D48) [I: Task 1, Step 1, point 7].
  - `collector_running` is true only when `ProgramStatus(ctx, "otel-collector")` is `RUNNING` (Task 6; added to `supervisordService`), so a collector that keeps failing to start is not reported as running (D48).
  - `disk_used_percent` comes from the disks in the storage policy of `<db>.logs`, not from the literal disk `default`, which an external ClickHouse may not use for this table: `SELECT sum(free_space), sum(total_space) FROM system.disks WHERE name IN (SELECT arrayJoin(disks) FROM system.storage_policies WHERE policy_name = (SELECT storage_policy FROM system.tables WHERE database = ? AND name = 'logs'))` [I: the column names; `TestContractCleaner` in Task 10 runs it on 26.3]. With a total of 0 the percentage is 0.
  - `last_error` is the first of these that applies:
    1. "the `<db>` schema is missing in ClickHouse; see qan-api2.log", when `system.tables` has no `<db>.logs` (D46);
    2. "`<user>` cannot insert into `<db>.logs`: <error>", when the probe fails; the error tells a refused login, a missing grant and an unreachable server apart;
    3. "ClickHouse refused <n> inserts in the last 10 minutes: <exception>" (D48), from `SELECT count(), argMax(exception, event_time) FROM system.query_log WHERE event_time > now() - INTERVAL 10 MINUTE AND user = ? AND query_kind = 'Insert' AND exception != ''` for the writer, on a cluster through `clusterAllReplicas` as in Task 10. A failure of this query is ignored: an external ClickHouse may keep no query log [I: Task 1, Step 1, point 7];
    4. "ClickHouse reports no disk for `<db>.logs`", when the disk query's total is 0 (D49);
    5. `Service.LastError()` (Task 6b).
  - Every ClickHouse call uses a context with a 10 s timeout.

- [ ] **Step 1: Write the failing tests** (`grpc_test.go`, with `go-sqlmock` standing in for ClickHouse and for PostgreSQL, and mockery mocks for the probe and supervisord). sqlmock fails a test on any statement that was not expected:
  - `TestGetStatusSumsOtelParts`: expect `SELECT sum(bytes_on_disk) FROM system.parts WHERE database = ? AND active` with the argument `otel` → 1024, the schema check → 1, the query-log query with the argument `otel_writer` → 0, and the disk query → free 25, total 100; `ProgramStatus` returns `RUNNING`. Assert `DiskBytes == 1024`, `DiskUsedPercent == 75`, `CollectorRunning` and an empty `LastError`. With `BACKOFF`, `CollectorRunning` is false.
  - `TestGetStatusReportsWriterProbeFailure`: `Probe` returns `errors.New("code: 497")`; `LastError` is "otel_writer cannot insert into otel.logs: code: 497".
  - `TestGetStatusReportsRefusedInserts`: the query-log query returns 3 and "Too many partitions"; `LastError` is "ClickHouse refused 3 inserts in the last 10 minutes: Too many partitions". When that query fails, `LastError` is empty.
  - `TestGetStatusWithoutDiskNumbers`: the disk query returns 0 and 0; `DiskUsedPercent` is 0 and `LastError` is "ClickHouse reports no disk for otel.logs".
  - `TestGetStatusReportsMissingSchema`: the schema check returns 0; `LastError` names the database and qan-api2.log, and the probe is not called.
  - `TestGetStatusUsesTheConfiguredDatabase`: a service built with the database `logs2` binds `logs2` in every query.
  - `TestPurgeTruncatesOnlyDataTables`: expect exactly one statement, `TRUNCATE TABLE otel.logs SETTINGS max_table_size_to_drop = 0`, and nothing else.
- [ ] **Step 2: Run them.** `cd managed && go test ./services/otel/ -run 'GetStatus|Purge'`. Expected: FAIL.
- [ ] **Step 3: Implement.** Write the proto, run `make gen`, then write the handlers, the registration and the auth rule. Add `TestResolveRule` cases `{http.MethodGet, "/v1/otel/status", admin}` and `{http.MethodPost, "/v1/otel:purge", admin}`.
- [ ] **Step 4: Run them again.** Same command: PASS. Then the api-test, against a Feature Build:
  - `GET /v1/otel/status` as Admin gets 200 and its `collector_enabled` equals the one in `GET /v1/server/settings`; as a Viewer it gets 403.
  - Purge: turn the collector off (the helper from Task 7), poll the status until `collector_running` is false, POST `/v1/otel:purge` as Admin, and assert `disk_bytes` is 0. With the collector running, PMM Server's own logs would refill the table between the two calls.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/otel api/Makefile managed .mockery.yaml api-tests/otel
  git commit -s -m "PMM-15571 Add OTEL status and purge API"
  ```

### Task 10: Leader-only cleaner: retention, size cap, watermark, pause

**Files:**
- Create:
  - `managed/services/otel/cleaner.go`
  - `managed/services/otel/cleanup_plan.go`
  - `managed/services/otel/cleanup_plan_test.go`
  - `managed/services/otel/cleaner_test.go`
- Modify:
  - `managed/services/otel/contract_test.go` (Task 8): `TestContractCleaner`.
  - `managed/cmd/pmm-managed/main.go`: `haService.AddLeaderService(ha.NewContextService("otel-cleaner", cleaner.Run))`, next to `"cleaner"` (:1388).
  - `managed/models/settings_helpers.go` and its test file: `GetSettingsForUpdate`, `SetOtelIngestPaused`, and the locking read in `UpdateSettings` (:145) and `SetPMMServerID` (:113-123).
  - `managed/models/database.go` (:1721-1729), `managed/services/telemetry/telemetry.go` (:343-355) and `managed/cmd/pmm-managed/main.go` (:1017): the other places that read the settings row and write all of it back.

**Interfaces:**
- Produces, in `managed/models`:
  - `func GetSettingsForUpdate(tx *reform.TX) (*Settings, error)`: `SELECT settings FROM settings FOR UPDATE`. It takes a `*reform.TX`, so it can't be called outside a transaction.
  - `func SetOtelIngestPaused(tx *reform.TX, paused bool, reason string) error`: read with `GetSettingsForUpdate`, change only `otel.ingest_paused` and `otel.ingest_paused_reason`, save.
  - `UpdateSettings` clears the pause and its reason when it raises `max_disk_gb` or `disk_watermark_percent`. The cleaner's next pass pauses again if usage is still over the new limit, so ingest resumes when a raised limit allows it (D49).
  - Every path that reads the row and saves all of it takes the same lock, so none can write back a row read before a pause or resume was committed:
    - `UpdateSettings` selects `FOR UPDATE`. Its callers all run in a transaction: `managed/services/server/server.go:155-161` and `:652-703`, and `managed/models/role_helpers.go:205`.
    - the startup fill and `seedOtelDefault` (Task 4) in `migrateDB`, and the telemetry UUID write, use `GetSettingsForUpdate`;
    - `SetPMMServerID` takes a `*reform.DB` and runs its read and write in one transaction.
- Produces, in `managed/services/otel`:
  - `type Partition struct { Table string; ID string; Day time.Time; Bytes uint64 }`
  - `type CleanupInput struct { Partitions []Partition; PendingBytes, DiskTotal, DiskFree uint64; LogsRetentionDays, TracesRetentionDays, MaxDiskGB, WatermarkPercent uint32; Paused bool; Today time.Time }`
  - `type CleanupPlan struct { Drop []Partition; Pause bool; Resume bool; Reason string }`
  - `func PlanCleanup(in CleanupInput) CleanupPlan`, a pure function.
  - `func NewCleaner(db *reform.DB, ch ClickHouse, database, cluster string, interval time.Duration) *Cleaner` and `func (c *Cleaner) Run(ctx context.Context) error`, with interval 2 minutes and a first pass at start. `cluster` is `PMM_CLICKHOUSE_CLUSTER_NAME`, empty outside a cluster.
  - Each pass reads, with a 10 s timeout per statement:
    - **today** from ClickHouse, `SELECT today()`, because the partition key is evaluated in ClickHouse's time zone, not pmm-managed's (D42);
    - **parts:** `SELECT hostName(), table, partition_id, partition, active, sum(bytes_on_disk) FROM <parts> WHERE database = ? AND table IN (?) GROUP BY 1, 2, 3, 4, 5`. Active parts make the `Partitions`. `PendingBytes` is the sum of the inactive parts of partitions that have no active part left: space a drop has not freed yet, which a pass must not count as still used and drop more for (D42, D49) [I];
    - **disks:** Task 9's disk query, grouped by `hostName()`;
    - `<parts>` and `<disks>` are `system.parts` and `system.disks`, or on a cluster `clusterAllReplicas('<cluster>', system.…)` with `SETTINGS skip_unavailable_shards = 1`, so a pass still runs on the replicas it can reach (D42) [I]. It acts on the fullest replica: that replica's disk and pending bytes, and for each partition the largest size any replica reports.
  - Only partitions whose id matches `^[0-9]{8}$` are considered, as qan-api2's retention does (`qan-api2/db.go:165-174`). Each planned drop runs `ALTER TABLE <db>.<table> DROP PARTITION ID '<id>' SETTINGS max_partition_size_to_drop = 0` (D42) [I]. On a cluster the tables are replicated, so one statement on one replica reaches the others.
  - It writes the pause flag with `models.SetOtelIngestPaused`, in a transaction. Task 6b's reconcile loop then stops or starts the collector on every replica.
  - It exports `pmm_managed_otel_ingest_paused` (gauge), `pmm_managed_otel_dropped_partitions_total{reason}` (counter, reasons `retention`, `cap`, `watermark`) and `pmm_managed_otel_cleaner_unreachable_replicas` (gauge: replicas in `system.clusters` minus hosts that answered).
- The algorithm, which the tests determine. `used` is `DiskTotal − DiskFree − PendingBytes`; a partition is **droppable** when its `Day` is before `Today`. Today's and tomorrow's partitions are never dropped. The cap is `MaxDiskGB·2³⁰` and the watermark `WatermarkPercent`; while `Paused`, steps 2 and 3 use 90 % of each, the resume threshold, so a pause for the cap ends after midnight, once an older partition exists (D49). With a `DiskTotal` of 0 (no table, no disk, or no replica answered) the plan is empty, with `Reason = "ClickHouse reports no disk for the logs table"`: the cleaner logs it and changes nothing.
  1. **Retention.** Drop each partition whose `Day` is more than the retention before `Today`, or more than one day after it (D49). `logs` uses the logs retention; tables starting with `otel_traces` use the traces retention.
  2. **Cap.** While the remaining otel bytes exceed the cap, drop the oldest droppable partition across all tables. Ties go to the larger partition first.
  3. **Watermark** (D42, D49). If `used / DiskTotal` is above the watermark after steps 1 and 2, and dropping every droppable partition would bring it under 90 % of `WatermarkPercent`, drop the oldest until it is no longer above. Otherwise drop nothing for the watermark: that would destroy logs without ending the pause.
  4. **Pause.** If not `Paused`: `Pause = true`, with `Reason = "the disk is full of other data"` when the disk is still above the watermark, else with `Reason = "today's data exceeds max_disk_gb"` when the otel bytes still exceed the cap.
  5. **Resume.** If `Paused`, and neither the otel bytes nor `used / DiskTotal` is above 90 % of its limit: `Resume = true`.

- [ ] **Step 1: Spike: check ClickHouse 26.3 does what the design assumes [I].** On the qan-api2 test container, and for the cluster point on a test Kubernetes cluster with the pmm-ha chart. Write the results in the PR description.
  1. After `ALTER TABLE … DROP PARTITION`, the dropped parts stay in `system.parts` with `active = 0`, and `system.disks.free_space` does not grow until they are removed. Record how long that takes.
  2. `SETTINGS max_partition_size_to_drop` on `DROP PARTITION` and `SETTINGS max_table_size_to_drop` on `TRUNCATE` are read per query: with the value 1 the statement is refused, with 0 it runs.
  3. `system.parts.partition` for a `toDate` key, the default of `max_partitions_per_insert_block`, and the `system.storage_policies` and `system.tables` columns the disk query uses.
  4. On the cluster, as PMM's ClickHouse user: `clusterAllReplicas` with `skip_unavailable_shards = 1` returns the rows of the reachable replicas while one ClickHouse pod is scaled down, and is allowed under the chart's hardening (`remote_url_allow_hosts`, `charts/pmm-ha/templates/clickhouse-cluster.yaml:169-182`). A `DROP PARTITION` and a `TRUNCATE` on one replica reach the others.

  If point 1 or 2 fails, tell the roadmap owner: D42 changes. If point 4 fails, the cleaner opens one connection per host in `PMM_CLICKHOUSE_NODES` instead, as qan-api2's `openNodes` does (`qan-api2/pmmdb.go:60-80`), and skips a host that doesn't answer.
- [ ] **Step 2: Write the failing table test.**
  ```go
  func TestPlanCleanup(t *testing.T) {
      today := time.Date(2026, 10, 10, 0, 0, 0, 0, time.UTC)
      day := func(d int) time.Time { return today.AddDate(0, 0, -d) }
      gb := uint64(1 << 30)
      logs := func(id string, d int, bytes uint64) Partition { return Partition{Table: "logs", ID: id, Day: day(d), Bytes: bytes} }
      base := CleanupInput{DiskTotal: 100 * gb, DiskFree: 80 * gb, LogsRetentionDays: 7, TracesRetentionDays: 7,
          MaxDiskGB: 10, WatermarkPercent: 80, Today: today}
      with := func(f func(*CleanupInput)) CleanupInput { in := base; f(&in); return in }

      for name, tc := range map[string]struct {
          in     CleanupInput
          drop   []string
          pause  bool
          resume bool
          reason string
      }{
          "retention lowered drops old partitions": {
              in: with(func(in *CleanupInput) {
                  in.LogsRetentionDays = 3
                  in.Partitions = []Partition{logs("a", 5, 1), logs("b", 1, 1)}
              }),
              drop: []string{"a"},
          },
          "traces use their own retention": {
              in: with(func(in *CleanupInput) {
                  in.TracesRetentionDays = 3
                  in.Partitions = []Partition{logs("l", 5, 1), {Table: "otel_traces", ID: "t", Day: day(5), Bytes: 1}}
              }),
              drop: []string{"t"},
          },
          "cap drops oldest first, never today": {
              in:   with(func(in *CleanupInput) { in.Partitions = []Partition{logs("old", 2, 6*gb), logs("today", 0, 6*gb)} }),
              drop: []string{"old"},
          },
          "tomorrow's partition stays, a later one is dropped": {
              in: with(func(in *CleanupInput) {
                  in.Partitions = []Partition{logs("old", 2, 6*gb), logs("tomorrow", -1, 6*gb), logs("later", -2, 1)}
              }),
              drop: []string{"later", "old"},
          },
          "today alone over cap pauses": {
              in:     with(func(in *CleanupInput) { in.Partitions = []Partition{logs("today", 0, 12*gb)} }),
              pause:  true,
              reason: "today's data exceeds max_disk_gb",
          },
          "watermark drops only as many as needed": {
              in: with(func(in *CleanupInput) {
                  in.DiskTotal, in.DiskFree = 10*gb, 1*gb
                  in.Partitions = []Partition{logs("d3", 3, 1*gb), logs("d2", 2, 1*gb), logs("d1", 1, 1*gb)}
              }),
              drop: []string{"d3"},
          },
          "disk full of other data drops nothing and pauses": {
              in: with(func(in *CleanupInput) {
                  in.DiskTotal, in.DiskFree = 100*gb, 5*gb
                  in.Partitions = []Partition{logs("d2", 2, 2*gb), logs("today", 0, 1*gb)}
              }),
              pause:  true,
              reason: "the disk is full of other data",
          },
          "watermark with no margin drops nothing and pauses": {
              in: with(func(in *CleanupInput) {
                  in.DiskTotal, in.DiskFree = 10*gb, 1*gb
                  in.Partitions = []Partition{logs("d1", 1, 1*gb)}
              }),
              pause:  true,
              reason: "the disk is full of other data",
          },
          "paused for the cap drops down to 90 % of it and resumes": {
              in: with(func(in *CleanupInput) {
                  in.Paused = true
                  in.Partitions = []Partition{logs("d1", 1, 9*gb+gb/2), logs("today", 0, gb/2)}
              }),
              drop:   []string{"d1"},
              resume: true,
          },
          "no disk numbers does nothing": {
              in: with(func(in *CleanupInput) {
                  in.DiskTotal, in.DiskFree, in.LogsRetentionDays = 0, 0, 3
                  in.Partitions = []Partition{logs("a", 5, 1)}
              }),
              reason: "ClickHouse reports no disk for the logs table",
          },
          "space an earlier drop has not freed is not counted twice": {
              in: with(func(in *CleanupInput) {
                  in.DiskTotal, in.DiskFree, in.PendingBytes = 10*gb, 1*gb, 2*gb
                  in.Partitions = []Partition{logs("d1", 1, 1*gb)}
              }),
          },
          "paused and well under limits resumes": {
              in: with(func(in *CleanupInput) {
                  in.Paused, in.DiskFree = true, 90*gb
                  in.Partitions = []Partition{logs("today", 0, 1*gb)}
              }),
              resume: true,
          },
          "paused for other data stays paused until the disk is under 90 % of the watermark": {
              in: with(func(in *CleanupInput) {
                  in.Paused, in.DiskFree = true, 25*gb
                  in.Partitions = []Partition{logs("today", 0, 1*gb)}
              }),
          },
      } {
          t.Run(name, func(t *testing.T) {
              p := PlanCleanup(tc.in)
              var ids []string
              for _, d := range p.Drop {
                  ids = append(ids, d.ID)
              }
              assert.Equal(t, tc.drop, ids)
              assert.Equal(t, tc.pause, p.Pause)
              assert.Equal(t, tc.resume, p.Resume)
              assert.Equal(t, tc.reason, p.Reason)
          })
      }
  }
  ```
  In "watermark drops only as many as needed" the disk is 90 % used and one 1 GB drop brings it to 80 %, which is not above the watermark. In "disk full of other data" it is 95 % used and dropping `d2` would leave 93 %. In "no margin" dropping `d1` would leave 80 %, not under 72 %. In "paused for the cap" the 10 GB are over 90 % of the cap. In "not counted twice" 2 GB are already on their way out, so the disk counts as 70 % used.

  In `cleaner_test.go`, with `go-sqlmock` for both databases:
  - `TestCleanerDropsWithSizeLimitOff`: one partition past retention; the only write statement is exactly `ALTER TABLE otel.logs DROP PARTITION ID '20261001' SETTINGS max_partition_size_to_drop = 0`.
  - `TestCleanerUsesFullestReplica`: a cluster name is set; the parts and disks queries read through `clusterAllReplicas('pmmdb', …)` with `skip_unavailable_shards = 1`; two hosts answer, at 50 % and 85 % used, each with enough droppable logs to get under the 80 % watermark → a drop. `system.clusters` lists three replicas, so `pmm_managed_otel_cleaner_unreachable_replicas` is 1.
  - `TestCleanerNeverTouchesOtherTables`: the parts query binds exactly `dataTables`; a partition with the id `all` is ignored; no statement names another database or `otel_schema_migrations`.
  - `TestCleanerWritesPause`: a plan that pauses runs `SELECT settings FROM settings FOR UPDATE` and one `UPDATE settings` whose JSON has `"ingest_paused":true` and the reason, inside one transaction, and sets the gauge to 1.

  In `managed/models/settings_helpers_test.go`:
  - `TestSettingsWritersLockTheRow` (`go-sqlmock`): `UpdateSettings`, `SetOtelIngestPaused` and `SetPMMServerID` each read with `SELECT settings FROM settings FOR UPDATE`. A plain `SELECT settings FROM settings` in any of them fails the test.
  - `TestSetOtelIngestPausedKeepsOtherSettings` (`go-sqlmock`): the row holds a retention of 3 days; after `SetOtelIngestPaused(tx, true, "x")` the saved JSON still has it.
  - `TestUpdateSettingsClearsPauseWhenALimitIsRaised` (`go-sqlmock`): the row holds a pause and `max_disk_gb` 10. A change to 11 saves `"ingest_paused":false` and an empty reason; a change to 9, and a change of the retention only, save the pause as it was.
  - In `TestSettings`, which already uses the real database, the subtest "a pause survives a concurrent settings change": one transaction calls `SetOtelIngestPaused(true, "x")` and stays open; a second, in a goroutine, calls `UpdateSettings` with a retention change; the test waits until `pg_locks` shows a lock that is not granted, commits the first, waits for the second, and reads the row: the pause and the retention change are both stored. Row locking is PostgreSQL's behaviour, so this one needs the database.

  In `contract_test.go`, `TestContractCleaner`, on the real ClickHouse with sqlmock for PostgreSQL: insert rows into three daily partitions of the test database, run one cleaner pass with a retention of 1 day, and assert the two old partitions are gone and today's is left. Then run `Purge` and assert the table is empty. This is what catches a column name or a `SETTINGS` clause that 26.3 doesn't accept.
- [ ] **Step 3: Run them.** `cd managed && go test ./services/otel/ ./models/ -run 'PlanCleanup|Cleaner|Settings'`. Expected: FAIL.
- [ ] **Step 4: Implement** `PlanCleanup` and the `Cleaner` (queries, drops, the settings write, metrics), the locking reads, and register the leader service.
- [ ] **Step 5: Run them again.** Same command, then `make prepare-pr`, then the contract workflow. Expected: PASS.
- [ ] **Step 6: Commit.**
  ```bash
  git add managed/services/otel managed/models managed/services/telemetry managed/cmd/pmm-managed/main.go
  git commit -s -m "PMM-15571 Enforce OTEL retention, size cap and watermark"
  ```

### Task 11: pmm-ha chart (percona/percona-helm-charts)

**Files** (in percona/percona-helm-charts, on branch `PMM-15594-otel-ha`; the chart is 1.9.1 at `a281dd9`):
- Create:
  - `charts/pmm-ha/templates/clickhouse-otel-secret.yaml`
  - `charts/pmm-ha/tests/otel_test.yaml`
- Modify:
  - `charts/pmm-ha/values.yaml`: `otel.enabled` with no default, and `clickhouse.otel.writer` / `clickhouse.otel.reader`, each with `user` and `password`, like `clickhouse.datasource`. Extend the `offlineRender` description (:344-378).
  - `charts/pmm-ha/templates/_helpers.tpl`: user and password helpers that copy `pmm.clickhouse.datasourceUser` and `pmm.clickhouse.datasourcePassword` (:869-893), and two checks in `pmm.offlineRender.validate` (:148-159).
  - `charts/pmm-ha/templates/clickhouse-cluster.yaml`: a `users.d/pmm-otel-users.xml` drop-in next to the data source user's (:117-150), the two user-name checks (:8-12), the shards check (:13-16), and the ClickHouse container's `env` (:227-235).
  - `charts/pmm-ha/templates/statefulset.yaml`: `PMM_ENABLE_OTEL` and the `PMM_CLICKHOUSE_OTEL_*` entries, next to the data source ones (:318-338), and a secret volume with its mount, next to `encryption-key` (:421-423, :515-518).
  - `charts/pmm-ha/README.md` and `Chart.yaml` (version bump).

**Interfaces:**
- Consumes the env names from the roadmap's Shared contract and Task 2's catalog. PMM Server gets the two passwords as files: the secret's password keys are mounted read-only at `/etc/pmm-otel`, and `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD_FILE` and `PMM_CLICKHOUSE_OTEL_READER_PASSWORD_FILE` name them. Never as value variables: an image older than 3.13.0 logs every variable it doesn't know with its value (`managed/utils/envvars/parser.go:370`).
- Produces:
  - **The ClickHouse users**, in one drop-in: `otel_writer` and `otel_reader` (names from values, checked with `pmm.clickhouse.validateIdentifier` and against the other users, :8-12), the two profiles of Task 2, networks from `clickhouse.users.networks.ip`, and grants `INSERT` and `SELECT` on `` `<db>`.* ``. `<db>` is `pmmEnv.PMM_CLICKHOUSE_OTEL_DATABASE`, default `otel`, checked with `pmm.clickhouse.validateIdentifier`.
  - **Without `offlineRender`:** the drop-in is always rendered, so OTEL can be turned on in Settings with no chart change (ADR-25). The passwords follow the data source password exactly: the value if set, else the one in the chart-managed secret `<fullname>-clickhouse-otel` read back with `lookup`, else `randAlphaNum 32` memoised on `.Values`. The secret holds the four `PMM_CLICKHOUSE_OTEL_*` keys; the drop-in holds the SHA-256 of each password; PMM Server takes the user names from it as variables and mounts the passwords.
  - **With `offlineRender.enabled`:** the chart never calls `lookup` and renders no Secret, so nothing may be generated: a new hash on every Argo CD sync would lock the collector out. The drop-in, the ClickHouse container's `env` and PMM Server's entries are rendered only when `otel.enabled` is `true`. The passwords are then the keys `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD` and `PMM_CLICKHOUSE_OTEL_READER_PASSWORD` of `secret.name`; the drop-in reads them with `<password from_env="…"/>`, as the data source user does (:131-134); PMM Server mounts the same two keys, and the user names come from values. A password in values is refused. Without `otel.enabled: true` the users don't exist; if an Admin turns OTEL on in Settings anyway, `GET /v1/otel/status` says the writer can't insert (Task 9).
  - **`PMM_ENABLE_OTEL`:** rendered only when `otel.enabled` is set, as `"true"` or `"false"`. With no value the chart renders nothing, so a chart upgrade can't turn OTEL on (ADR-25).
  - **Shards:** the render fails when `otel.enabled` is `true` and `clickhouse.cluster.shards` is above 1, as it does for backups (:13-16): `logs` is not a distributed table, so each shard would hold a part of the logs.

- [ ] **Step 1: Write the failing tests** (`charts/pmm-ha/tests/otel_test.yaml`, helm-unittest, in the style of `tests/clickhouse-user_test.yaml` and `tests/offline-render_test.yaml`):
  - default values: no `PMM_ENABLE_OTEL` in the StatefulSet; the drop-in has both users with `password_sha256_hex` and the grants on `` `otel`.* ``; the secret `<fullname>-clickhouse-otel` has four keys; the StatefulSet reads the two user names from it, mounts its two password keys at `/etc/pmm-otel` and sets the two `_FILE` variables to those files; here and in every case below, none of its containers has `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD` or `PMM_CLICKHOUSE_OTEL_READER_PASSWORD`;
  - an existing `<fullname>-clickhouse-otel` secret (through `kubernetesProvider`): the drop-in's hash is the SHA-256 of the stored password;
  - `otel.enabled: false` renders `PMM_ENABLE_OTEL` as `"false"`, and `true` as `"true"`;
  - `pmmEnv.PMM_CLICKHOUSE_OTEL_DATABASE: logs2` puts `` `logs2`.* `` in both grants; `a;b` fails the render;
  - `offlineRender.enabled` without `otel.enabled`: no OTEL drop-in, no `PMM_CLICKHOUSE_OTEL_*` entry anywhere, no chart-managed OTEL secret;
  - `offlineRender.enabled` with `otel.enabled: true`: no chart-managed secret; the drop-in uses `from_env` for both users; the ClickHouse container has both variables from `secret.name`; the StatefulSet takes the user names from values and mounts the two password keys of `secret.name`;
  - `offlineRender.enabled` with `clickhouse.otel.writer.password` set fails the render;
  - `otel.enabled: true` with `clickhouse.cluster.shards: 2` fails the render.
- [ ] **Step 2: Run them.** `helm unittest charts/pmm-ha -f 'tests/otel_test.yaml'`. Expected: FAIL.
- [ ] **Step 3: Implement** the values, the helpers, the secret, the drop-in, the env entries and the checks. In the README:
  - OTEL needs `clickhouse.cluster.shards: 1`;
  - size the ClickHouse volume (`clickhouse.storage.size`, 50Gi by default, which also holds Query Analytics) against `max_disk_gb`;
  - with `offlineRender.enabled`, set `otel.enabled: true` and add the two keys to the secret before turning OTEL on;
  - the new secret, in the table of chart-managed secrets.
- [ ] **Step 4: Run them again, then `helm lint charts/pmm-ha` and the whole suite (`helm unittest charts/pmm-ha`).** Expected: PASS and a clean lint.
- [ ] **Step 5: Commit.**
  ```bash
  git add charts/pmm-ha
  git commit -s -m "PMM-15594 Add OTEL users and settings to pmm-ha"
  ```
  The HA failover AC ("deleting the leader during ingest leaves no gap") is tested by QA in PMM-15578, with plan 02's disk queue in place. Run the chart's HA test job on the branch before the PR is marked ready.

### Task 12: User docs and release note

**Files** (in percona/pmm, following `documentation/AGENTS.md`):
- Create: the first page of the "Logs & traces (OpenTelemetry)" section the roadmap names, marked Technical Preview, and its entry in `documentation/mkdocs-base.yml` `nav`. Plans 02, 04 and 08 add their pages to the same section.
- Modify:
  - `documentation/docs/admin/security/credentials_as_files.md` (the table at :20-28): the two credentials of Task 2.
  - `documentation/docs/install-pmm/install-pmm-server/deployment-options/docker/env_var.md`: `PMM_ENABLE_OTEL`, `PMM_CLICKHOUSE_OTEL_DATABASE`, and the user and password variables.
  - `documentation/api/`: the status and purge endpoints, and the `otel` block of the settings (PR template checkbox).
  - `documentation/docs/release-notes/next.md`: one entry per ticket under `## 📈 Improvements`.

Each part goes into the PR of the task it documents (D36). The docs are published from the release branch, so merging them to `main` publishes nothing before 3.13.0 ships.

- [ ] **Step 1: Write the section page.** It covers what plan 01 ships:
  - what the Technical Preview is, and how to turn it on and off: Settings, `PMM_ENABLE_OTEL`, the Helm value `otel.enabled`;
  - the default: off after an upgrade, and for new installs whatever `OtelOnForNewInstalls` is at 3.13.0 code freeze (ADR-25);
  - retention, the size cap and the watermark; when ingest pauses, including "the disk is full of other data", and how it resumes;
  - delivery is at least once: nothing is lost across restarts and while ClickHouse is unreachable for less than the queues hold, a batch ClickHouse rejects is dropped and counted, and a retry can store a line twice (D31, D41, D48). If D41's fallback applied, say what a hard kill can lose; if retries stop after an hour (Task 1, Step 1, point 7), say that too;
  - a record whose time is older than the retention or more than a day ahead is stored at the time PMM Server received it (D42); a line with no time of its own is stored at the time the node read it (D49);
  - redaction is best-effort: what it masks and what it doesn't, from Task 8's corpus;
  - external ClickHouse: the database and the two users to create, their grants, `PMM_CLICKHOUSE_OTEL_DATABASE` for two PMM Servers on one ClickHouse, and what `GET /v1/otel/status` shows when one is missing;
  - `/otlp/` accepts OpenTelemetry data from Admin credentials. This replaces the statement in the 3.8.0 and 3.8.1 release notes that PMM accepts no inbound OpenTelemetry traffic (F18);
  - downgrade: the `otel` database stays in place, unused. After a downgrade to a release before 3.13.0 and a later upgrade, OTEL is off and its settings are back at their defaults; the stored logs are kept.
- [ ] **Step 2: Update the other pages and write the release-note entries**, each linking to the section page.
- [ ] **Step 3: Build and read it.** `make doc-build-preview`, and read every changed page in the browser. CI runs `linkspector` on the PR.
- [ ] **Step 4: Commit**, in each task's PR:
  ```bash
  git add documentation
  git commit -s -m "PMM-15571 Document the OTEL server receiver"
  ```

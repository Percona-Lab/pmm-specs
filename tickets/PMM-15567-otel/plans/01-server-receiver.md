# OTel 01: Server Receiver and Storage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** PMM Server receives OTLP/HTTP logs on `/otlp/` from Admin credentials only, masks secrets, and stores them in ClickHouse `otel.logs`. Retention and a size cap keep the logs to a bounded share of ClickHouse's disk. All of this can be turned on and off at runtime.

**Architecture:**
- An OCB-built `otelcol` binary ships in the pmm-client tarball, which the server image installs.
- pmm-managed renders `/etc/otel-collector/config.yaml` from typed structs and runs it as the supervisord program `otel-collector` on `127.0.0.1:4318`.
- nginx proxies `/otlp/` to it behind `auth_request`.
- qan-api2 creates and migrates a separate `otel` database, without ever blocking QAN on it.
- A leader-only cleaner in pmm-managed drops partitions to enforce retention and the size cap.

**Tech Stack:** Go (pmm-managed, qan-api2), OpenTelemetry Collector Builder, ClickHouse 26.3, supervisord 4.2.4, nginx, protobuf/grpc-gateway, Helm.

**Spec:**
- [analysis](../spec.md): §3, §5 F8–F20, §6.5, §6.8, decisions D12, D14, D27, D31, D32, D34, D36, D41, D43, D46, D55, D56, D58, D69, D70, D73, D74, D76 and D77;
- PMM-15571, PMM-15577 (build and server image), PMM-15594 (server side);
- the [roadmap](00-roadmap.md) for the shared names.

**Code base:** percona/pmm `main` at `5be40ed6d3`, and percona-helm-charts at `ab0566a` (chart 1.10.0) for Task 11. Line numbers may be off by a few lines.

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
- Disable keeps the data. Purge deletes what is stored; what is still in a queue is stored afterwards.
- The cleanup never touches QAN tables.
- The release is 3.14.0 (D36). A task that changes what a user sees carries its docs in the same PR, with an entry in `documentation/docs/release-notes/next.md` (Task 12).

## Review Focus

These inputs and conditions are implied by the spec but no task naturally tests them. Each line names the task that adds the test.

1. **Upgrade from a release whose stored settings have no `otel` key.** Expected: OTEL is on (D80), with the other defaults; on an external ClickHouse with the default OTEL passwords it is off (D86). Tests in Task 4 (`TestSettings/otel defaults on upgrade`, `TestSeedOtelDefault`).
2. **A ClickHouse password containing `$`, `'`, `"`, `#` or `${env:HOME}`.** Expected: the collector receives it verbatim. Tests in Task 5 (`TestServerCollectorConfigEscapesSecrets`) and Task 8 (`TestContractRedactionAndSchema`, where the real collector logs in with such a password).
3. **External ClickHouse (`PMM_DISABLE_BUILTIN_CLICKHOUSE`) without the `otel_*` users, or where PMM's user may not create a database.** Expected: `GET /v1/otel/status` says what is missing, and QAN keeps working. Tests in Task 3 (`TestRunOtelSetupLoopRetriesUntilSuccess`) and Task 9 (`TestGetStatusReportsWriterProbeFailure`, `TestGetStatusReportsMissingSchema`).
4. **Clients pushing while the collector is disabled.** Expected: `/otlp/` answers 502, the clients keep the data queued, and nothing reaches ClickHouse. Test in Task 7 (api-test `TestOTLPWhenCollectorDisabled`).
5. **A cap smaller than the stored logs, and a retention lowered below existing partitions.** Expected: the next pass drops the partitions past the retention, then the oldest until the logs fit the cap, never today's (D69). Test in Task 10 (`TestPlanCleanup`).
6. **PMM Server is killed or restarted while ClickHouse is down for longer than 10 minutes.** Expected: everything the server collector acknowledged is written once ClickHouse is back. Gaps are not allowed; duplicates are (D31, D41). Tests in Task 8 (`TestContractQueueSurvivesRestart`, `TestContractQueueSurvivesKill`, `TestContractLongOutage`).
7. **Today's logs alone exceed the cap.** Expected: today's partition is not dropped, `pmm_managed_otel_over_cap` is 1, and ingest goes on (D69). Test in Task 10 (`TestPlanCleanup`, `TestCleanerReportsOverCap`).
8. **PMM Server runs as an arbitrary UID in group 0** (OpenShift, `docker run --user`). Expected: pmm-managed can write the collector config, and the collector starts. Check in Task 6 (Step 6, on a Feature Build).
9. **A record whose timestamp is years old, in the future or missing, and a backfilled file whose lines span months.** Expected: one older than the retention is dropped and counted, one in the future is stored in today's partition with the original time kept, and one with none at the time the node read it (D55); the second is stored under its own dates, and the batch does not fail on the number of partitions. Tests in Task 8 (`TestContractTimestampWindow`, `TestContractBackfillAcrossManyDays`).
10. **pmm-managed or Grafana restarts while nodes push.** Expected: `/otlp/` answers 503, which `otlp_http` retries, and never a 401 or 500, which it treats as permanent and drops the batch. Only a credential that Grafana itself refused gets a 401 (D32). Tests in Task 7 (`TestAuthDefinitiveHeader`, `TestOTLPAuth`); the restarts themselves are in the D32 run.
11. **ClickHouse refuses the inserts: the writer lacks its grant, or qan-api2 hasn't applied a new `otel` migration yet after an upgrade.** Expected: the collector keeps running, the refused batch stays queued and doesn't hold up others, and once the cause is fixed it is stored; nothing is dropped (D70). Test in Task 8 (`TestContractRejectedBatchDoesNotBlock`).
12. **An OTEL database named like the QAN one, OTEL passwords left at their defaults on an external ClickHouse, or a custom OTEL password with the built-in ClickHouse.** Expected: the first and the last stop the container at start; the second can't turn OTEL on, from the environment, the API or the default for new installs, and says why (D76). Tests in Task 2 (`TestCheckOtelDatabase`, `TestCheckOtelPasswords`), Task 4 (`TestSeedOtelDefault`), Task 6b (`TestEnableError`, `TestServer/ValidateChangeSettingsRequest`) and Task 11.

---

### Task 1: OCB-built collector in the pmm-client tarball

**Files:**
- Create:
  - `build/otelcol/manifest.yaml`
  - `build/otelcol/build.sh`
  - the module OCB generates from the manifest, committed: `build/otelcol/go.mod`, `go.sum`, `components.go` and `main*.go`
  - `build/otelcol/expected-components.txt`
  - `build/otelcol/check-components.sh`
  - `.github/workflows/otelcol.yml`
- Modify:
  - `.github/dependabot.yml`: a `gomod` entry for `/build/otelcol`, daily like the root one
  - `.licenserc.yaml`: `build/otelcol/*.go` in the first rule's `paths-ignore`, next to the other generated files: OCB writes `components.go` and `main*.go` without PMM's header, and CI's `license-eye header check` (`main.yml`) covers `**/*.go`. Hand-written Go files below it, such as plan 02's `presettest`, keep the header
  - `build/scripts/build-client-binary` (~:71, :135-136, :169-170)
  - `build/scripts/install_tarball` (~:83-90, the `pt-*|nomad` case)
  - `build/packages/rpm/client/pmm-client.spec` (~:113 and `%files`, ~:212)
  - `build/packages/deb/install`
  - `build/packages/deb/files`

**Interfaces:**
- Produces `/usr/local/percona/pmm/tools/otelcol` on every client package, and on the server image through the tarball.
- `build/otelcol/build.sh` is the one recipe for the binary: it installs the builder at the version pinned in the script, runs it with `--skip-compilation` on `manifest.yaml`, which pins each module (Step 4), and builds the module it generates in `build/otelcol` into `_build/otelcol` at the repository root. It sets `GOTOOLCHAIN=local`, so the binary's standard library is the build image's Go, which must be 1.26 or newer: the v0.167.0 modules say `go 1.26.0`, and with `GOTOOLCHAIN=local` an older Go refuses to build them instead of downloading a newer one. The image has 1.27.5 today. `build-client-binary` and the CI workflow both call it, so CI tests the binary that ships.

- [ ] **Step 1: Spike: pick the collector release and check what the design assumes [I].** Use v0.167.0 (D73), the release the review of 2026-12-18 checked, with the module versions of Step 4 (D73). Check each point below and write the result in the PR description. Point 1 needs a build with OCB; the others can use the upstream `otelcol-contrib` binary of that release and the qan-api2 test ClickHouse (`cd qan-api2 && make start-clickhouse`). Tasks 5 and 8 rely on them, and Task 8 turns points 3–7 into CI tests.
  1. A build with only the `file` provider and `conf_resolver: {default_uri_scheme: file}` loads `--config=<path>` and refuses `--config=env:FOO`; without `conf_resolver` it doesn't start ("DefaultScheme not found in providers list"). `otelcol components` prints `file_log` and `otlp_http`; `filelog` and `otlphttp` are deprecated aliases that log a warning at start. A build of v0.167.0 showed this (D39, D73); repeat it on the pinned build.
  2. The `clickhouse` and `otlp_http` exporters accept `sending_queue` with `storage`, `sizer: bytes`, and the exporter helper's batching inside it. Record the exact key names at that version.
  3. `retry_on_failure.max_elapsed_time: 0` means "never give up" (D41).
  4. Batching happens after the disk queue: send records, kill the collector with SIGKILL inside the flush timeout while ClickHouse is unreachable, start it again, and every record that was answered 200 arrives (D41).
  5. With the queue full, the OTLP receiver answers with a retryable status (429 or 503), not 200, so node collectors keep the data.
  6. The collector starts and stays up while ClickHouse is unreachable (`create_schema: false`).
  7. What the exporter does with a batch ClickHouse **rejects** (D70): send one as a user without the INSERT grant, and one that spans more days than `max_partitions_per_insert_block`. At v0.167.0 the exporter retries every rejected insert [I], so with `max_elapsed_time: 0` the batch stays in the queue until its cause is fixed. Confirm it, and that a batch sent alongside is not held up behind it. `otelcol_exporter_send_failed_log_records` counts only a batch the exporter gave up on, because exporterhelper v0.167.0 puts the obsreport sender outside the retry sender (`internal/base_exporter.go`), so with `max_elapsed_time: 0` it never rises for the server collector: only the server queue's panel and the queue-full alert (plan 03, Task 7) and `GetStatus`'s refused inserts (Task 9) show a rejected batch.

     Record also how the refused insert appears in `system.query_log`, and that `INSERT … SELECT … WHERE 0` is refused without the grant and stores nothing with it. Task 9 relies on both; without them it reads `SHOW GRANTS` as the writer and reports no refused inserts.
  8. OTTL in the `transform` processor has `Now()`, `Duration()`, time comparison, `error_mode: ignore` and the `observed_time` path (D55; without that path, Task 5 sets `time_unix_nano` from `observed_time_unix_nano`); `file_log`'s `include_file_record_number` sets `log.file.record_number` (D43); the `filter` processor drops log records with an OTTL condition on `time`, and the name of the metric that counts them (D55); the `redaction` processor with `allow_all_keys: true` and `blocked_key_patterns` masks the value of every matching top-level key of log and resource attributes and keeps every other key (D57); it reads only top-level keys, and a matching value that isn't a string is masked as an empty string, so Task 5 runs `stringify_all` first.

  If point 2 or 4 fails, D41's fallback applies: the `batch` processor goes back in front of the exporter (and into the list in Step 2), and the docs say that up to 5 s of acknowledged records can be lost on a hard kill. Tell the roadmap owner before going on: D31's wording changes.
- [ ] **Step 2: Write the component check.** `check-components.sh <binary>` runs `<binary> components`, extracts the component names, sorts them, and `diff`s them against `expected-components.txt`. The expected list:
  - `receivers: file_log, journald, otlp`
  - `processors: filter, memory_limiter, probabilistic_sampler, redaction, resource, tail_sampling, transform`
  - `exporters: clickhouse, otlp_http`
  - `extensions: file_storage`
  - `providers: file` [I: that `components` prints providers at the pinned version; if it doesn't, the script runs the binary with `--config=env:PMM_NO_SUCH_VAR` and expects it to refuse the scheme, as a v0.167.0 build does]

  It exits non-zero on any difference. There is no `batch` processor: both collectors batch in the exporter, after the disk queue (D41).
- [ ] **Step 3: Run it against the prototype's `otelcol-contrib` 0.148.0.** Expected: FAIL, with hundreds of extra components.
- [ ] **Step 4: Write `manifest.yaml` and `build.sh`.**
  - `dist.name: otelcol`, `dist.module: github.com/percona/pmm/build/otelcol`, `dist.output_path: .`: the generated `go.mod`, `go.sum` and Go files land next to the manifest and are committed (D74). It is a module of its own, so PMM's `go.mod` gains none of the collector's dependencies.
  - One `gomod:` line per component above. The modules of v0.167.0 are not all at one version (D73):
    - contrib: `transformprocessor` v1.6.0, which uses `pkg/ottl` v1.6.0; `filelogreceiver`, `journaldreceiver`, `filterprocessor`, `redactionprocessor`, `resourceprocessor`, `probabilisticsamplerprocessor`, `tailsamplingprocessor`, `clickhouseexporter` and `filestorage` v0.167.0;
    - core: `otlpreceiver` v1.73.0, and `otlphttpexporter` and `memorylimiterprocessor` v0.167.0.
  - `providers:` with `fileprovider` v1.73.0 only, and `conf_resolver: {default_uri_scheme: file}`: a file-only build doesn't start without it. With it, `--config=env:…` is refused, and `${/path}` in a config value reads that file, so escaping every rendered string as `$$` (Task 5; plan 02, Task 6) is the only guard against such a read.
  - `build.sh` runs, with `CGO_ENABLED=0` and `GOTOOLCHAIN=local`:
    1. `go install go.opentelemetry.io/collector/cmd/builder@v0.167.0`
    2. `builder --config manifest.yaml --skip-compilation`, in `build/otelcol`
    3. `go build -trimpath -ldflags='-s -w' -o <repository root>/_build/otelcol .`
  - `build-client-binary` calls it inside the existing rpmbuild container and copies `_build/otelcol` into the tarball's `tools/`. Add `otelcol` to the `pt-*|nomad` case in `install_tarball`, and to the RPM and DEB file lists.
- [ ] **Step 5: Add CI.** `.github/workflows/otelcol.yml` runs on pull requests and on pushes to `main` that change `build/otelcol/**`, `managed/services/otel/**`, `qan-api2/migrations/**`, `qan-api2/Makefile`, `build/ansible/roles/clickhouse/files/users.d/**`, `utils/logpatterns/**` or the workflow itself. It also runs weekly (`schedule`), so a CVE published after a merge fails it. With the Go version of the rpmbuild image, so the scans see the standard library that ships, it runs (D74):
  1. `build/otelcol/build.sh` for amd64;
  2. `git diff --exit-code build/otelcol`: the committed module is what the manifest generates;
  3. `build/otelcol/check-components.sh _build/otelcol`;
  4. `govulncheck -C build/otelcol ./...` and `govulncheck -mode=binary _build/otelcol`, at a pinned govulncheck version; a finding in code the binary calls fails the job;
  5. `trivy rootfs --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 _build/otelcol`, at a pinned Trivy version.

  Expected: PASS; at review time a v0.167.0 build had no finding in govulncheck, source or binary mode, or in Trivy 0.77.0. Record the binary size in the PR description (PMM-15577 AC). Tasks 5 and 8 add steps to this workflow.

  Then run `make check-license` (`go tool license-eye -c .licenserc.yaml header check`, the check `main.yml` runs) with the generated module in place. Expected: PASS, and FAIL without the `.licenserc.yaml` entry.

  How a finding is fixed: the pinned release is bumped every PMM release, with Step 1's checks and the contract tests run again. In between, a `replaces:` line in the manifest pins the fixed version of a transitive module, and the module is regenerated. A Dependabot PR on `build/otelcol` fails step 2 by design: it names the module to fix, and the fix goes into the manifest.
- [ ] **Step 6: Commit.**
  ```bash
  git add build/otelcol build/scripts build/packages .github/workflows/otelcol.yml .github/dependabot.yml .licenserc.yaml
  git commit -s -m "PMM-15577 Build otelcol with OCB from pinned source"
  ```

### Task 2: ClickHouse users `otel_writer` and `otel_reader`, and their credentials

> D95: `max_memory_usage_for_user` is 1 GiB for `otel_reader`. Before release, QAN query latency under log ingest on an 8 GB server is measured and recorded on PMM-15592; it isn't a gate (D81).

**Files:**
- Create:
  - `build/ansible/roles/clickhouse/files/users.d/otel.xml`
  - `qan-api2/otel_users_test.go`
- Modify:
  - `build/ansible/roles/clickhouse/tasks/main.yml`: create `/etc/clickhouse-server/users.d` and copy the drop-in to `users.d/otel.xml`, owner `pmm`, group `root`, mode 0640, next to the task that makes `/etc/clickhouse-server` group-writable (:106-115).
  - `qan-api2/Makefile` (`start-clickhouse`, :43-60):
    - mount the one file `../build/ansible/roles/clickhouse/files/users.d/otel.xml` at `/etc/clickhouse-server/users.d/otel.xml:ro`. Not the whole directory: the image writes `users.d/default-user.xml` when `CLICKHOUSE_USER` is set [I, upstream image];
    - mount a `config.d` file with PMM's `access_control_improvements` from `../build/ansible/roles/clickhouse/files/default-config.xml` (`select_from_system_db_requires_grant` among them), so the contract tests run under the hardening production has (Task 8);
    - add `-e CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT=1`, so the tests' `default` user can run `SHOW GRANTS` and create a user [I, upstream image; if the image ignores it, mount a test-only drop-in that sets `<access_management>1</access_management>` for `default`].
  - `managed/utils/secrets/secrets.go` (names :59-67, `catalog` :127-186): two credentials.
  - `build/docker/server/entrypoint.sh` (:165-167): add both value variables to the `unset` list.
  - `managed/utils/envvars/parser.go` (:121-127): add `PMM_CLICKHOUSE_OTEL_DATABASE` and the two `_USER` and two `_PASSWORD` variables of the Interfaces below to the ClickHouse case. The `_FILE` names come from `secrets.EnvVarNames()` (:82). The "unknown environment variable" warning (:370) prints the name only; today it logs `KEY=value`.
  - `managed/cmd/pmm-managed-init/main.go`: `checkOtelDatabase`, appended to `errs` next to the ClickHouse config check (:65-75).
  - `managed/cmd/pmm-managed-init/secrets.go`: `checkOtelPasswords`, called by `runSecrets` (:28-53) after `secrets.Prepare`.
- Test:
  - `managed/utils/secrets/secrets_test.go`
  - `managed/utils/envvars/parser_test.go`
  - `managed/cmd/pmm-managed-init/main_test.go`
  - `managed/cmd/pmm-managed-init/secrets_test.go` (new)

**Interfaces:**
- Produces the users `otel_writer` and `otel_reader`, both with `password_sha256_hex` of their own name and networks `::1`, `127.0.0.1`, as for the existing `grafana` user (`default-users.xml:121-135`).
  - `otel_writer`: profile `otel_writer`, `GRANT INSERT ON otel.logs`: a grant on `otel.*` would also let it write `otel_schema_migrations` (D64). Plan 05 adds its trace tables' grants. The profile also sets `max_partitions_per_insert_block` to 400: retention can be 365 days, and one batch of a backfilled file may hold more than the default 100 days [I: the setting's name and default; `TestContractBackfillAcrossManyDays` in Task 8 checks the effect].
  - `otel_reader`: profile `otel_reader` (`readonly=1`, `max_execution_time` changeable in readonly, the same as the `datasource` profile at `default-users.xml:27-34`), `GRANT SELECT ON otel.logs` (D64).
  - Both profiles: `max_memory_usage` 1073741824 and `max_execution_time` 60. `otel_reader` also sets `max_threads` 2, `max_concurrent_queries_for_user` 8 and `max_memory_usage_for_user` 1073741824 (D65, D95): each query would otherwise take every core, and 8 × 1 GiB is more than the server-wide memory limit, so two explorer tabs could starve QAN. 8 is the explorer pool's size (plan 08): ClickHouse refuses a query past the per-user limit at once (`TOO_MANY_SIMULTANEOUS_QUERIES`) instead of queueing it, while the pool makes a ninth query wait for a connection within its deadline. One page load sends 4 queries. These values are provisional until PMM-15592, which measures QAN's p95 latency while two explorer tabs run 24-hour searches.
  - The built-in drop-in grants on the database `otel`; another name is for an external ClickHouse (Task 12).
- Produces `func checkOtelDatabase(name, qanName string, builtIn bool) error` in `pmm-managed-init`, called with `PMM_CLICKHOUSE_OTEL_DATABASE`, `PMM_CLICKHOUSE_DATABASE` and `!disableInternalClickhouse` (:64), so a bad name stops the container at start (D46). An empty name means `otel`, and an empty `qanName` means `pmm`, as the flags' defaults do. In this order:
  - a name that does not match `^[A-Za-z_][A-Za-z0-9_]*$` gets `PMM_CLICKHOUSE_OTEL_DATABASE: invalid database name '<name>'`;
  - a name equal to the QAN database's gets `PMM_CLICKHOUSE_OTEL_DATABASE: must differ from the QAN database '<name>'` (D76): the Grafana datasource user may read the whole QAN database, so it would read every log;
  - a name other than `otel` with the built-in ClickHouse, whose users have no grant on it, gets `PMM_CLICKHOUSE_OTEL_DATABASE: the built-in ClickHouse supports only the database 'otel'`.
- Produces `func checkOtelPasswords(resolved []secrets.Resolved, builtIn, enableOtel bool) error` in `managed/cmd/pmm-managed-init/secrets.go`. `runSecrets` calls it with what `secrets.Prepare` returned, `!PMM_DISABLE_BUILTIN_CLICKHOUSE` and `PMM_ENABLE_OTEL` read with `strconv.ParseBool` (an unset or invalid value is false; the environment parser reports an invalid one), and returns its error, so the container stops before supervisord starts (D76):
  - with the built-in ClickHouse, an OTEL credential whose `Source` isn't `SourceDefault` gets `credential <name>: the built-in ClickHouse accepts only the default password`, with `<name>` the credential's file name: the built-in drop-in holds the hash of the user's own name, so another password would lock the collector out;
  - with `PMM_DISABLE_BUILTIN_CLICKHOUSE` and `PMM_ENABLE_OTEL=true`, either OTEL credential at `SourceDefault` gets `PMM_ENABLE_OTEL: an external ClickHouse needs both OTEL passwords: set PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD and PMM_CLICKHOUSE_OTEL_READER_PASSWORD, or their _FILE variables`: the defaults equal the user names, and on an external ClickHouse the users can be reached from other hosts. Task 6b refuses the same when OTEL is turned on at runtime.
- Produces two catalog entries, resolved by `pmm-managed-init secrets` like the others:

  | `secrets.Name` | File in `/run/pmm/secrets` and in `PMM_SECRETS_DIR` | File variable | Value variable | Default |
  |---|---|---|---|---|
  | `ClickHouseOtelWriterPassword` | `clickhouse-otel-writer-password` | `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD_FILE` | `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD` | `otel_writer` |
  | `ClickHouseOtelReaderPassword` | `clickhouse-otel-reader-password` | `PMM_CLICKHOUSE_OTEL_READER_PASSWORD_FILE` | `PMM_CLICKHOUSE_OTEL_READER_PASSWORD` | `otel_reader` |

  Both use `refusePadding`, as `ClickHousePassword` does. The user names are not secrets: `PMM_CLICKHOUSE_OTEL_WRITER_USER` and `PMM_CLICKHOUSE_OTEL_READER_USER`, default `otel_writer` and `otel_reader`, are ordinary flags of pmm-managed (Task 6b; plan 08 for the reader).

- [ ] **Step 1: Write the failing tests.** `qan-api2/otel_users_test.go` is an integration test on the test container. A host connection to `127.0.0.1:19000` reaches ClickHouse from the Docker bridge address, so the loopback-only users are exercised from inside the container with `docker exec`, as `setupDB` already does (`qan-api2/db_test.go:37-42`). `TestOtelUsers` takes `testNode(t, "otel")` (`qan-api2/pmmdb_test.go:83-105`), which drops that database before and after, creates it with a table `otel.logs (x UInt8) ENGINE = Memory` and `otel.otel_schema_migrations (x UInt8) ENGINE = Memory`, and asserts:
  - `SHOW GRANTS FOR otel_writer` is exactly `GRANT INSERT ON otel.logs TO otel_writer`, and for `otel_reader` exactly `GRANT SELECT ON otel.logs TO otel_reader`;
  - `SELECT arrayStringConcat(arraySort(host_ip), ',') FROM system.users WHERE name = ?` is `127.0.0.1,::1` for both;
  - as `otel_writer`, `INSERT INTO otel.logs VALUES (1)` works; an INSERT into `otel.otel_schema_migrations`, and `SELECT count()` from `otel.logs` and from `pmm_test.metrics`, fail with `ACCESS_DENIED` in the output;
  - as `otel_reader`, `SELECT count() FROM otel.logs` prints 1; an INSERT into it, and a SELECT from `otel.otel_schema_migrations`, fail with `ACCESS_DENIED`;
  - `SELECT value FROM system.settings_profile_elements WHERE profile_name = 'otel_writer' AND setting_name = 'max_partitions_per_insert_block'` is `400`, and for `otel_reader` `max_threads` is `2`, `max_concurrent_queries_for_user` `8` and `max_memory_usage_for_user` `1073741824`.

  `clickhouseClientAs(t, user, query)` is a new helper in the same file: it runs `docker exec pmm-clickhouse-test clickhouse client --user <user> --password <user> --query <query>` and returns the combined output and the command's error. The column names of `system.users` and `system.settings_profile_elements` are [I]; the first run of Step 4 shows them.

  In `secrets_test.go`, add `TestPrepare` cases for one of the two credentials: with nothing set, the link `clickhouse-otel-writer-password` holds `otel_writer` and the source is `SourceDefault`; with `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD=s3cret` it holds `s3cret` (`SourceEnv`); with a file of that name in `PMM_SECRETS_DIR` it links to that file (`SourceDir`). `TestEntrypointUnsetsLegacyValues` (:711) already fails for any catalog value variable the entrypoint does not unset; add `PMM_CLICKHOUSE_OTEL_READER_PASSWORD_FILE` to `TestEnvVarNames`.

  In `parser_test.go`, add a `TestEnvVarValidator` subtest: the five variables above produce no "unknown environment variable" warning and change nothing in the returned params. The existing "Unknown env variables" subtest (:61-74) expects `unknown environment variable UNKNOWN_VAR`, without `=VAL`.

  In `main_test.go`, `TestCheckOtelDatabase`: `("", "", true)`, `("otel", "pmm", true)` and `("logs2", "pmm", false)` return nil; `("a;b", "pmm", false)`, `("pmm", "", false)`, `("", "otel", false)` and `("logs2", "pmm", true)` return the errors above, the second and third naming `pmm` and `otel`, compared with `EqualError`.

  In `secrets_test.go`, `TestCheckOtelPasswords`, with `secrets.Resolved` values built in the test and `EqualError`:
  - built-in, both credentials at `SourceDefault`, OTEL on: nil;
  - built-in, the writer's at `SourceEnv`: the error naming `clickhouse-otel-writer-password`; the reader's at `SourceFile`: the one naming `clickhouse-otel-reader-password`;
  - external, both at `SourceDefault`: nil with OTEL off, the `PMM_ENABLE_OTEL` error with it on;
  - external, OTEL on, the writer's at `SourceFile` and the reader's at `SourceDefault`: the `PMM_ENABLE_OTEL` error; both set (`SourceFile` and `SourceEnv`): nil.
- [ ] **Step 2: Run them.**
  - `cd qan-api2 && make test-env-down test-env-up && go test -run TestOtelUsers .` Expected: FAIL, "There is no user `otel_writer`".
  - `cd managed && go test ./utils/secrets/ ./utils/envvars/ ./cmd/pmm-managed-init/`. Expected: FAIL: the new `TestPrepare` cases find no link, the parser warns about unknown variables, and `checkOtelDatabase` and `checkOtelPasswords` are undefined.
- [ ] **Step 3: Implement.** Write `users.d/otel.xml` with the two profiles and two users, the Makefile changes and the Ansible tasks. Add the two catalog entries, the entrypoint `unset` names, the parser names and warning, `checkOtelDatabase` and `checkOtelPasswords`.
- [ ] **Step 4: Run them again.** Same commands. Expected: PASS. On a Feature Build, check that the built-in server loaded the drop-in: `docker exec <container> clickhouse-client --user otel_writer --password otel_writer --query 'SELECT 1'` prints 1 [I: that it reads `users.d` next to its `users.xml` symlink].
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
  - `func setupOtelDB(ctx context.Context, dsn string, db replicatedDB, isCluster bool, clusterName string, nodes []chNode) error` in `qan-api2/oteldb.go`: replace the DSN's database with `db.name`, connect, call `createDB` only when the connection fails with error 81, as `NewDB` does (`db.go:71-76`), then `migrations.RunOtel`. So an existing database needs neither every replica to answer nor the right to create one.
  - `func runOtelSetupLoop(ctx context.Context, retry time.Duration, setup func(context.Context) error)` in `oteldb.go`: call `setup` until it succeeds, waiting `retry` (one minute in `main`) between attempts, and log an error only when it differs from the previous one. `main` starts it in a goroutine **after** `NewDB` has returned. So a failure of the otel chain is logged, never exits qan-api2, and is retried (D46); pmm-managed reports the missing schema (Task 9).
  - Table `logs` in that database:
    - PMM's own column set (D56), written out here and not copied at build time: every column the pinned exporter's insert names, with the types and codecs of its `internal/sqltemplates` at v0.167.0 (`Timestamp DateTime64(9)`, `Body`, `ResourceAttributes Map(LowCardinality(String), String)`, `LogAttributes`, `EventName` and the rest), as Task 1, Step 1 records them; plus `TimestampTime DateTime DEFAULT toDateTime(Timestamp)`, which upstream removed in v0.151 and PMM keeps for its key and partitions;
    - plus `PmmNodeId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.node_id']`, `PmmServiceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.service_id']` and `PmmLogSourceId LowCardinality(String) MATERIALIZED ResourceAttributes['pmm.log_source_id']`;
    - plus `PatternHash UInt64 MATERIALIZED <logpatterns.HashExpr("Body")> CODEC(ZSTD(1))`, written out literally in `01_logs.up.sql` and not in the sort key (D27, ADR-04);
    - plus `RecordNumber UInt64 MATERIALIZED toUInt64OrZero(LogAttributes['log.file.record_number']) CODEC(Delta(8), ZSTD(1))`, not in the sort key: the number `file_log` gives each line it reads from a file (D43; plan 02). It is 0 for journald and OTLP records;
    - plus `EventId UInt64 DEFAULT rand64()`, not in the sort key. The explorer orders and pages on `(Timestamp, RecordNumber, EventId)`; `EventId` is the unique last key (D43, D56);
    - the body and trace indexes: `INDEX idx_trace_id TraceId TYPE bloom_filter(0.001) GRANULARITY 1` and `INDEX idx_body lowerUTF8(Body) TYPE ngrambf_v1(4, 65536, 2, 0) GRANULARITY 16` (D56). At `index_granularity = 2048`, `GRANULARITY 16` gives one 64 KiB filter per 32,768 rows, the ratio the review of 2026-12-18 measured (6 of 611 index granules read, 38 MiB per 20M rows); `GRANULARITY 1` would be about 600 MiB per 20M rows, three times `Body` [I: inferred from the review's granule counts; plan 08, Task 2b measures the size and the skip rate]. Unlike the sort key, an index can be dropped and added again by a later migration. No time index: the sort key's last column prunes by time;
    - plus `SearchAttributes String MATERIALIZED` the lower-cased attribute values that text search reads, joined by newlines, `CODEC(ZSTD(1))` (D85): the values of `LogAttributes` except keys starting `log.file.` or `pmm.`, and of `ResourceAttributes` except keys starting `pmm.` and `service.name`;
    - a third index, `INDEX idx_attributes SearchAttributes TYPE ngrambf_v1(4, 65536, 2, 0) GRANULARITY 16` (D85). Its size is measured with `idx_body` (plan 08, Task 2b) [I];
    - `ENGINE = {{ .engine }} PARTITION BY toDate(TimestampTime) ORDER BY (PmmNodeId, PmmServiceId, ServiceName, TimestampTime) SETTINGS index_granularity = 2048, ttl_only_drop_parts = 1`;
    - no TTL (D69).
    - The file names no database: the table is created in the DSN's database.
  - `package logpatterns` (`utils/logpatterns`):
    - `var rules [][2]string`: the 12 rules of `managed/otel/patterns.go` on the prototype branch `tibi-holmes` at `f5a9e9a19`, in that order;
    - `func Expr(column string) string`: nested `replaceRegexpAll(…)` over the rules, applied to `substringUTF8(<column>, 1, 1024)` and wrapped in `substringUTF8(…, 1, 200)`, so a record of up to 1 MiB costs no more than a short one (D61), with string literals quoted as the prototype's `sqlString` does (`:` written as `\x3A`, because clickhouse-go reads `{…:…}` as a named parameter);
    - `func HashExpr(column string) string`: `cityHash64(` + `Expr(column)` + `)`.

- [ ] **Step 1: Write the failing tests.** `qan-api2/migrations/otel_test.go` (package `migrations`) has a helper: `otelTestDB(t, name) (string, *sqlx.DB)` drops and creates the database `name` through `clickhouse://default:clickhouse@127.0.0.1:19000/default`, returns the new database's DSN and a connection to it, and drops the database in `t.Cleanup`.

  `TestRunOtelCreatesLogs`, on `otelTestDB(t, "otel_test_logs")` with `data := map[string]any{"engine": GetEngine(false)}`:
  - `RunOtel(dsn, data, false, "")` succeeds twice;
  - `SHOW CREATE TABLE logs` contains `PARTITION BY toDate(TimestampTime)`, `ORDER BY (PmmNodeId, PmmServiceId, ServiceName, TimestampTime)`, `index_granularity = 2048`, `EventId UInt64` and `ngrambf_v1(4, 65536, 2, 0)`, has the `SearchAttributes` column and exactly the three indexes, and has no `TTL `;
  - two rows are inserted with `ResourceAttributes` `map('pmm.node_id','n1','pmm.service_id','s1','pmm.log_source_id','src1')`, the first with `LogAttributes` `map('log.file.record_number','42')`, the second with `map('other','1')`. Then `PmmNodeId` is `n1`, `PmmServiceId` is `s1` and `PmmLogSourceId` is `src1`; `RecordNumber` is 42 and 0; the two `EventId`s differ, and neither is 0.

  In the same file:
  - `TestPatternHashMatchesRules`: read `otel/sql/*.up.sql` in file order, take the last `PatternHash UInt64 MATERIALIZED ` expression up to ` CODEC(`, and assert it equals `logpatterns.HashExpr("Body")`. On failure, print the expected expression and "add a new migration with ALTER TABLE … MODIFY COLUMN; never MATERIALIZE COLUMN (ADR-04)".
  - `TestPatternExprMasksVariableParts`, on the test ClickHouse: `SELECT ` + `logpatterns.Expr("'2026-10-11T10:00:00Z took 15ms id=3f2a9c1e7b user=''bob'''")` returns `? took ? id=? user='?'`.
  - `TestRunOtelKeepsItsOwnMigrationsTable`: `Run` (QAN) on one database and `RunOtel` on another; `schema_migrations` exists only in the first and `otel_schema_migrations` only in the second.

  In `logpatterns_test.go`, pure Go because `make test-common` runs `utils/` without ClickHouse: `TestExprWrapsEveryRule` (`Expr("Body")` starts with `substringUTF8(`, contains one `replaceRegexpAll(` per rule, and applies the innermost to `substringUTF8(Body, 1, 1024)`) and `TestExprQuotesColons` (no literal `:` inside a quoted rule).

  In `qan-api2/oteldb_test.go` (package `main`):
  - `TestSetupOtelDBCreatesAndMigrates`: with `testNode(t, "otel_setup_test")` for cleanup, `setupOtelDB(ctx, dsn, replicatedDB{name: "otel_setup_test", rowsTable: "logs"}, false, "", nil)` twice; `otel_setup_test.logs` exists and both calls return nil.
  - `TestRunOtelSetupLoopRetriesUntilSuccess`: a `setup` that fails twice and then succeeds is called exactly three times, with a 1 ms retry interval, and the loop returns. A second case cancels the context while `setup` keeps failing and expects the loop to return.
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
  - `managed/models/database.go` (`SetupDBParams` :1446-1460, `migrateDB` :1676-1741): `seedOtelDefault`, called next to `seedDefaultAdvisorSchedule` (:1703, defined at :1758), the precedent for data that one migration run writes
  - `managed/models/settings_helpers.go` (`ChangeSettingsParams` :57-110, `UpdateSettings` :126-246, `ValidateSettings` :249-322)
  - `managed/utils/envvars/parser.go` (a `case "PMM_ENABLE_OTEL":` like `PMM_ENABLE_ALERTING` at :206-212, and cases for `PMM_OTEL_LOGS_RETENTION_DAYS` and `PMM_OTEL_MAX_DISK_GB`, validated as the API validates them; D67)
  - `managed/services/server/server.go` (`convertSettings` :434-468, `validateChangeSettingsRequest` :529-588, `ChangeSettings` :641)
- Test:
  - `managed/models/settings_helpers_test.go`
  - `managed/models/database_test.go`
  - `managed/utils/envvars/parser_test.go`
  - `managed/services/server/server_test.go`
  - `api-tests/server/settings/otel_settings_test.go`

**Interfaces:**
- Produces:
  - `type OtelSettings struct { CollectorEnabled *bool \`json:"collector_enabled"\`; LogsRetentionDays uint32 \`json:"logs_retention_days"\`; TracesRetentionDays uint32 \`json:"traces_retention_days"\`; MaxDiskGB uint32 \`json:"max_disk_gb"\` }`. Also `DiskPauseEnabled *bool` (`disk_pause_enabled`; unset means on, D84). The default of `MaxDiskGB` is 100 (D83). The pause state is not part of `Settings` (below).
  - A managed migration, numbered after `main`'s latest, creates `otel_state`, one row: `id INTEGER PRIMARY KEY CHECK (id = 1)`, `settings JSONB`, `pause_reason VARCHAR NOT NULL`, `disk_used_percent INTEGER NOT NULL`, `evaluated_at TIMESTAMP`. `settings` is a copy of the stored `OtelSettings`, written in the same transaction as every change to them. `pause_reason` is empty, `disk` or `datasource_reads_logs`; a null `evaluated_at` means ingest was never evaluated. Only the cleaner writes the pause columns (Task 10), so it never rewrites the settings row and can't undo an Admin's change. The API conversion carries `disk_pause_enabled` as `optional bool`, with a test that sets it off and reads it back.
  - `func (s *Settings) IsOtelCollectorEnabled() bool`.
  - `ChangeSettingsParams.Otel *ChangeOtelParams`, with pointer fields that mirror the proto `optional`s.
  - No build-time default constant: PMM-15592 decides nothing (D81).
  - `SetupDBParams.OtelExternalDefaultPasswords bool`, which pmm-managed's `main.go` sets from the same comparison as `otel.Params.ExternalDefaultPasswords` (Task 6b; false until then).
  - `func seedOtelDefault(tx *reform.TX, externalDefaultPasswords bool) error` in `database.go`, called from `migrateDB` at every start: while the stored settings have no `otel.collector_enabled`, it stores `!externalDefaultPasswords` (D80, D86). It never overwrites a stored value. It runs before the `SkipFixtures` return, as `seedDefaultAdvisorSchedule` does. When the `otel` key is missing but `otel_state.settings` holds a copy, it restores the copy instead: an older HA replica that saves settings during a rolling upgrade drops the key, and an Admin's choice to turn OTEL off must survive that.
- Validation, in `ValidateSettings`:
  - retention 1–365 days for each signal;
  - `max_disk_gb` ≥ 1;
  - an out-of-range value makes `models.UpdateSettings` return `*models.InvalidArgumentError` naming the field, which `ChangeSettings` already turns into `codes.InvalidArgument` (`server.go:702-710`).

- [ ] **Step 1: Write the failing tests.** In `managed/models/settings_helpers_test.go`, inside the existing `TestSettings` (it uses `testdb.Open(t, models.SkipFixtures, nil)` at :33), add the subtests below at its end; they leave OTEL settings behind that earlier subtests must not see. Defaults are applied by the unexported `fillDefaults`, which `GetSettings` calls, so the upgrade case goes through the database:
  - "otel defaults on upgrade": after ``UPDATE settings SET settings = settings - 'otel'``, which leaves the row an upgraded install has, `models.GetSettings(sqlDB)` returns `IsOtelCollectorEnabled() == false` before the seed and `true` after the next `models.SetupDB` (D80), and `Otel` equal to `models.OtelSettings{CollectorEnabled: new(true), LogsRetentionDays: 7, TracesRetentionDays: 7, MaxDiskGB: 100}`.
  - "otel retention change keeps collector_enabled": `UpdateSettings` with `Otel: &models.ChangeOtelParams{CollectorEnabled: new(true)}`, then with only `LogsRetentionDays: new(uint32(3))`. The result is enabled, with a retention of 3. It starts from `true`, the value that differs from the default, so it fails if a retention change resets the field.
  - "otel values out of range": each of these makes `UpdateSettings` return a `*models.InvalidArgumentError` (`errors.AsType`) with exactly this text:
    - `LogsRetentionDays: 0`: `invalid argument: otel.logs_retention_days: should be between 1 and 365`;
    - `TracesRetentionDays: 366`: `invalid argument: otel.traces_retention_days: should be between 1 and 365`;
    - `MaxDiskGB: 0`: `invalid argument: otel.max_disk_gb: should be at least 1`.

  The existing `Defaults` subtest (:38-57) gains the three OTEL defaults (`MaxDiskGB` 100) and `CollectorEnabled: new(true)`: its database is seeded (D80).

  In `managed/models/database_test.go`, add `TestSeedOtelDefault`:
  - a new install (`testdb.Open(t, models.SkipFixtures, nil)`) has a non-nil `Otel.CollectorEnabled` equal to `true`;
  - an upgraded database (the `otel` key removed, then `SetupDB` again) gets `true`, and `false` with `OtelExternalDefaultPasswords: true`;
  - a stored `false` stays `false` across `SetupDB`;
  - a new install on an external ClickHouse with the default passwords: on an empty database created the way `testdb.Open` creates one (`managed/utils/testdb/db.go:54-84`), `models.SetupDB` with `SetupFixtures: models.SkipFixtures` and `OtelExternalDefaultPasswords: true` stores a non-nil `Otel.CollectorEnabled` equal to `false`;
  - a database first set up at a shipped schema version below the latest (`testdb.Open(t, models.SkipFixtures, new(130))`) and then migrated with `testdb.SetupDB(t, sqlDB, models.SkipFixtures, nil)`, as `TestDatabaseMigrations` does (:579), has `Otel.CollectorEnabled` equal to `true` (D80);
  - OTEL turned off, then the `otel` key removed as an older replica would, then `SetupDB`: still off, with the stored retention and cap.

  Also add:
  - In `parser_test.go`, `TestEnvVarValidator` subtests: `PMM_ENABLE_OTEL=false` gives `Otel: &models.ChangeOtelParams{CollectorEnabled: new(false)}`; `PMM_ENABLE_OTEL=maybe` gives the error `invalid value 'maybe' for environment variable PMM_ENABLE_OTEL`.
  - In `server_test.go`, in `TestServer/ValidateChangeSettingsRequest` (:243): with `s.envSettings.Otel = &models.ChangeOtelParams{CollectorEnabled: new(false)}`, a request with `otel.collector_enabled=true` gets `FailedPrecondition`, "OTEL is configured via PMM_ENABLE_OTEL environment variable."; the same request with `false` passes, and so does one that sets only `otel.logs_retention_days`. With `PMM_OTEL_MAX_DISK_GB=30` in `envSettings` and HA off, a request that sets `otel.max_disk_gb` to 40 gets `FailedPrecondition`, "max_disk_gb is configured via PMM_OTEL_MAX_DISK_GB environment variable.", one that sets it to 30 passes, and one that sets only the retention passes; the same for `PMM_OTEL_LOGS_RETENTION_DAYS`. With HA on, the two settings follow `refuseDataRetentionChangeInHA` (`server.go:602-610`) whatever this replica's environment holds: a request that differs from the stored value is refused, naming the chart's `otel.*` value, and one that repeats it passes, because during a `helm upgrade` the replicas' environments differ (D67).
  - In `parser_test.go`, `PMM_OTEL_MAX_DISK_GB=0` and `PMM_OTEL_LOGS_RETENTION_DAYS=0` are errors with the API's messages.
- [ ] **Step 2: Run them.** `cd managed && go test ./models/ ./utils/envvars/ ./services/server/ -run 'TestSettings|TestSeedOtelDefault|TestEnvVarValidator|TestServer'`. Expected: FAIL to compile, `undefined: models.OtelSettings`.
- [ ] **Step 3: Implement.** Add the proto messages and run `make gen`. Add the model, the defaults, validation, the seed, the env cases and the env locks. Then add the response conversion.
- [ ] **Step 4: Run them again.** Same command. Expected: PASS. Then write the api-test (`api-tests/server/settings/otel_settings_test.go`), which reads the current settings first and restores them in `t.Cleanup`:
  - `GET /v1/server/settings` has `otel.logs_retention_days` and `otel.max_disk_gb` within their ranges;
  - a `PUT` with only `{"otel":{"logs_retention_days":3}}` returns `logs_retention_days=3` and the `collector_enabled` it had before;
  - `logs_retention_days: 0` gets 400 with a message that names `otel.logs_retention_days`.

  On a fresh Feature Build, check by hand that `otel.collector_enabled` is `true`; the api-test can't assume a fresh server.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/server managed/models managed/utils managed/services/server api-tests/server/settings
  git commit -s -m "PMM-15571 Add OTEL settings and PMM_ENABLE_OTEL"
  ```

### Task 5: Server collector config generator

> D90: `transform/stringify` also turns a map or array body into its JSON text before `transform/redact` (`set(body, String(body)) where IsMap(body) or IsList(body)`) [I]. Task 8's must-mask corpus also holds Go MySQL DSNs, bare `pmmat_` tokens, `Cookie` headers, `SET PASSWORD`, `requirepass` and `AUTH`, escaped and quoted values, array-valued authorization headers, and a map and an array body; the patterns are extended until it passes.

**Files:**
- Create:
  - `managed/services/otel/server_config.go`
  - `managed/services/otel/server_config_test.go`
  - `managed/services/otel/testdata/server-config.golden.yaml`
- Modify: `.github/workflows/otelcol.yml` (Task 1): after the build, run `sudo mkdir -p /srv/otelcol/server-queue`, the directory the golden config names, and `_build/otelcol validate --config managed/services/otel/testdata/server-config.golden.yaml`.

**Interfaces:**
- Consumes the key names and behaviour recorded in Task 1, Step 1.
- Produces:
  - `type ServerConfigParams struct { ClickHouseAddr, Database, Username, Password string; ReceiverEndpoint, TelemetryEndpoint string; QueueDir string; QueueBytes int64; LogsRetentionDays uint32 }`. `QueueDir` is `/srv/otelcol/server-queue` in production; tests use a temp directory. `QueueBytes` is 1 GiB, a constant provisional until PMM-15592, and not derived from `max_disk_gb`: the queue lives on PMM Server's `/srv`, while `max_disk_gb` bounds ClickHouse's volume, which in pmm-ha is a separate PVC, often ten times larger than `/srv` (`clickhouse.storage.size` 50Gi to 400Gi against `storage.size` 40Gi; D66). A change of `logs_retention_days` re-renders the config.
  - `func ServerCollectorConfig(p ServerConfigParams) ([]byte, error)`, which marshals typed structs with `gopkg.in/yaml.v3`. Keys are sorted, so the output is deterministic.
  - `func escapeConfmap(s string) string`, which replaces `$` with `$$`. It is applied to every string that comes from env, files or settings.
- Config content:
  - `receivers.otlp.protocols.http.endpoint` = `ReceiverEndpoint` (`127.0.0.1:4318`), and `max_request_body_size: 4194304` (D58): a node sends at most 2 MiB of serialized records (plan 02), and the default of 20 MiB of decoded body times 64 connections could exhaust the collector's memory. No `grpc` key.
  - Processors, in this order: `memory_limiter` (`check_interval: 1s`, `limit_mib: 256`), then `transform/timestamp`, `filter/retention`, `transform/stringify`, `transform/redact` and `redaction/keys`, the transforms with `error_mode: ignore`, so one record's failing statement doesn't fail the batch [I: Task 1, Step 1, point 8]. No `batch` processor (D41).
  - `transform/timestamp` (D55), `log_statements`, context `log`, with `<H>` = `LogsRetentionDays` × 24 [I: function and path names; Task 1, Step 1, point 8]:
    - `delete_key(attributes, "pmm.original_timestamp")`, so a sender can't set it;
    - `set(time, observed_time) where time_unix_nano == 0`, then `set(time, Now()) where time_unix_nano == 0` for a sender that set neither;
    - `set(attributes["pmm.original_timestamp"], String(time_unix_nano)) where time > Now() + Duration("24h")`;
    - `set(time, Now()) where attributes["pmm.original_timestamp"] != nil`.

    A record with no timestamp gets the time the node read it, and no attribute. After that, a record more than one day ahead is stored at the time the server received it, and keeps its own time in the attribute, in Unix nanoseconds.
  - `filter/retention` (D55), `log_conditions`: `log.time < Now() - Duration("<H>h")`; `logs.log_record` is deprecated at v0.167.0. A record older than the logs retention is dropped and counted by the processor's own metric, so every partition stays inside the retention window and an old line is never filed as new.
  - `transform/redact`, `log_statements`, context `log`:
    - `replace_pattern(body, "(?i)(bearer\\s+)[A-Za-z0-9._~+/=-]+", "$$1[REDACTED]")`
    - `replace_pattern(body, "glsa_[A-Za-z0-9_]+", "[REDACTED]")`
    - `replace_pattern(body, "(?i)(authorization\"?\\s*[:=]\\s*\"?)[^\\s\",]+(\\s+[^\\s\",]+)?", "$$1[REDACTED]")`
    - `replace_pattern(body, "(?i)(password\\s*=\\s*)[^\\s&;,]+", "$$1[REDACTED]")`
    - `replace_pattern(body, "(?i)(\"?(?:password|passwd|pwd|secret|token|api_key)\"?\\s*[:=]\\s*\"?)[^\\s\",&;)]{4,}", "$$1[REDACTED]")`, for key/value secrets, JSON included. A value has at least 4 characters, so MySQL's `(using password: YES)` stays readable;
    - `replace_pattern(body, "(://[^:/@\\s]+:)[^@/\\s]+@", "$$1[REDACTED]@")`, for credentials in URLs and connection strings;
    - `replace_pattern(body, "(?i)(identified\\s+(?:with\\s+\\S+\\s+)?(?:by|as)\\s+')[^']*", "$$1[REDACTED]")`, for MySQL `IDENTIFIED BY '…'` and `IDENTIFIED WITH … AS '…'`;
    - `replace_pattern(body, "(?i)(identified\\s+(?:with\\s+\\S+\\s+)?(?:by|as)\\s+\")[^\"]*", "$$1[REDACTED]")`, for the same in double quotes;
    - `replace_pattern(body, "(?i)(\\bpassword\\s+E?')[^']*", "$$1[REDACTED]")`, for PostgreSQL `CREATE ROLE` and `ALTER ROLE … PASSWORD '…'` or `PASSWORD E'…'`, which the default `log_min_error_statement = error` writes to the log when the statement fails [I];
    - `replace_pattern(body, "(?i)(\\bpassword\\s+\\$$[A-Za-z0-9_]*\\$$)[^$$]*", "$$1[REDACTED]")`, for a dollar-quoted `PASSWORD $$…$$` or `PASSWORD $tag$…$tag$`; in the rendered YAML `$$` stands for one `$`;
    - the same ten as `replace_all_patterns(attributes, "value", …)` and `replace_all_patterns(resource.attributes, "value", …)`.
    - The regexes above are a starting point; Task 8's corpus decides them.
  - `redaction/keys` (D57): `allow_all_keys: true`, `blocked_key_patterns: ["(?i:(^|[._-])(pass|passwd|password|passphrase|pwd|secrets?|tokens?|api[._-]?key|authorization|cookies?|credentials?)($|[._-]))|(^|[a-z0-9])(Pass|Passwd|Password|Passphrase|Pwd|Secrets?|Tokens?|Api[._-]?Key|Authorization|Cookies?|Credentials?)($|[A-Z0-9._-])|^(pass|passwd|password|passphrase|pwd|secrets?|tokens?|api[._-]?key|authorization|cookies?|credentials?)[A-Z0-9]"]`, `summary: silent`. The patterns above match the text in front of a secret, which a preset that parsed the line into attributes has removed: after a JSON, key/value or CSV preset the attribute `password` holds only the secret, and the `json` preset replaces the body with its message. Matching on the key name covers those records; the key must be a whole word: between `.`, `_` or `-` in any case, or a camelCase part such as `accessToken`, `clientSecret`, `dbPassword` or `apiKey`, so `bypass`, `compass` or `passive` don't match (checked with Go's `regexp`, which the processor uses). It errs toward masking: `tokenType`, `passThrough` or `cookieName` are masked too. Both the processor and `replace_all_patterns` read only top-level string values, so `transform/stringify` runs `stringify_all(attributes)` and `stringify_all(resource.attributes)` before both redactions: a nested map or array becomes its JSON text, which is exactly what the exporter stores for it (`AsString`), so nothing changes in `LogAttributes`, and the value patterns above then reach a nested secret such as `"pwd":"hunter2"` in MongoDB's `attr` (D57). `stringify_all` is a standard OTTL function in the OTTL release contrib v0.167.0 uses [I: Task 1, Step 1, point 8].
  - `exporters.clickhouse`:
    - `endpoint: tcp://<addr>?dial_timeout=10s`, `database: <Database>`, `username`, `password`, `logs_table_name: logs`, `create_schema: false`, `timeout: 10s`, `async_insert: false` (D41): the exporter already batches, and its default `true` would make D41's no-loss claim depend on `wait_for_async_insert`, which nothing pins;
    - `retry_on_failure: {enabled: true, initial_interval: 5s, max_interval: 30s, max_elapsed_time: 0}` (D41, D70): a batch is never dropped for age, and the disk queue's size is the only bound. The exporter retries every error, a rejected batch included, so a batch ClickHouse will never take stays queued until its cause is fixed or the queue is removed by hand (Task 12). The struct field for `max_elapsed_time` has no `omitempty`: a missing key means the exporter's default, which gives up;
    - `sending_queue: {enabled: true, storage: file_storage, sizer: bytes, queue_size: QueueBytes}`, with the exporter helper's batching inside it: `batch: {sizer: items, max_size: 10000, flush_timeout: 5s}`, under the key names Task 1, Step 1 recorded. The batch needs its own `sizer`: without one it inherits the queue's `bytes`, and 10,000 would mean bytes (D41). A record is acknowledged to the sender only once it is in the queue on disk, and leaves the queue only after ClickHouse took it (D31, D41).
    - The queue is sized in bytes, because it shares its volume with PostgreSQL, VictoriaMetrics and ClickHouse. When it is full the receiver refuses new data and the node collectors keep it.
  - `extensions.file_storage`: `directory: QueueDir`, `compaction: {on_start: true, directory: QueueDir}`, `fsync: true`, `recreate: true` (D60); listed in `service.extensions`. Without `compaction.directory`, `otelcol validate` refuses `on_start`. `fsync` makes a record acknowledged to a node survive a power loss of the server; `recreate` renames a torn database aside and starts an empty one instead of failing on every start [I: Task 1, Step 1, point 2 records the keys and the name it renames to]. In HA each replica has its own, on its `/srv` volume. pmm-managed creates the directory (Task 6b).
  - `service.telemetry.metrics`: a pull reader on `TelemetryEndpoint` (`127.0.0.1:4319`), level `normal`.
  - **Node identity** (D91): `receivers.otlp.protocols.http.include_metadata: true`. Then `resource/identity` deletes `pmm.token_node_id`, `pmm.sent_node_id` and `pmm.identity_verified`, so a sender can't set them, and upserts `pmm.token_node_id` from `metadata.x-pmm-node-id` [I]. Then `transform/identity` (context `resource`): when `pmm.token_node_id` exists and differs from `pmm.node_id`, it copies `pmm.node_id` to `pmm.sent_node_id`; it sets `pmm.identity_verified` to `true` when the token's node exists and nothing was copied, else `false`; it sets `pmm.node_id` to the token's node when there is one; and it deletes `pmm.token_node_id` [I]. Both processors are in the golden file. Contract cases: matching id, other id, no header, and sender-supplied `pmm.identity_verified`.
  - `service.pipelines.logs: [otlp] → [memory_limiter, resource/identity, transform/identity, transform/timestamp, filter/retention, transform/stringify, transform/redact, redaction/keys] → [clickhouse]`.

- [ ] **Step 1: Write the failing tests.** `testParams` is a package-level value in the test file: `ClickHouseAddr: "127.0.0.1:9000"`, `Database: "otel"`, `Username: "otel_writer"`, `Password: "otel_writer"`, `ReceiverEndpoint: "127.0.0.1:4318"`, `TelemetryEndpoint: "127.0.0.1:4319"`, `QueueDir: "/srv/otelcol/server-queue"`, `QueueBytes: 1 << 30`, `LogsRetentionDays: 7`.
  - `TestServerCollectorConfigGolden`: `ServerCollectorConfig(testParams)` equals `testdata/server-config.golden.yaml`, read with `os.ReadFile`.
  - `TestServerCollectorConfigEscapesSecrets`: with the password ``p$a'"#ss${env:HOME}``, the unmarshalled `exporters.clickhouse.password` is ``p$$a'"#ss$${env:HOME}``.
  - `TestServerCollectorConfigHasNoGRPC`: the keys of `receivers.otlp.protocols` are exactly `[http]`.
  - `TestServerCollectorConfigLimitsRequestSize`: `receivers.otlp.protocols.http.max_request_body_size` is `4194304`.
  - `TestServerCollectorConfigDelivery`: `exporters.clickhouse.async_insert` is `false` and `sending_queue.batch.sizer` is `items`; `exporters.clickhouse.retry_on_failure.max_elapsed_time` is `0`; `sending_queue.storage` is `file_storage` and `sending_queue.sizer` is `bytes`; the logs pipeline's processors are exactly `[memory_limiter, transform/timestamp, filter/retention, transform/stringify, transform/redact, redaction/keys]`.
  - `TestServerCollectorConfigTimestampWindow`: with `LogsRetentionDays: 3`, the `filter/retention` condition contains `Duration("72h")` and the `transform/timestamp` statements `Duration("24h")`.
- [ ] **Step 2: Run them.** `cd managed && go test ./services/otel/ -run ServerCollectorConfig`. Expected: FAIL, the package does not exist.
- [ ] **Step 3: Implement `ServerCollectorConfig`** with typed structs, one per config section.
- [ ] **Step 4: Run them again.** Same command. Expected: PASS. Then add the `validate` step to the workflow and check that it is green: the pinned binary accepts the golden config.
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
    - the `OtelCollectorEnabled` param: `marshalConfig` (:450-533) sets it to `false`, so every template still renders through it (`missingkey=error`, :222); `UpdateOtelCollector` renders this template with `marshalOtelCollectorConfig(tmpl, settings, run)`, which sets it to `run`. Task 6b decides whether the collector runs.
  - `build/ansible/roles/pmm-images/tasks/main.yml`: a `file` task for `/etc/otel-collector`, `state: directory`, owner `pmm`, group `root`, mode `0775`, next to the `/etc/victoriametrics-promscrape.yml` task (:172-178). The image runs as UID 1000 or as any UID in group 0 (`build/docker/server/entrypoint.sh:31-32`), so the directory can't be created at runtime and must be group-writable, like `/etc/supervisord.d`.
  - `build/ansible/pmm-docker/post-build.yml`: add `otel-collector.ini` to "Remove auto-generated config files" (:48-58), and a task that removes `/etc/otel-collector/config.yaml`. pmm-managed runs during the image build and writes both.
- Test: `managed/services/supervisord/supervisord_test.go`

**Interfaces:**
- Consumes nothing from the OTEL settings: whether the collector runs is the `run` argument, which Task 6b computes.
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
    environment = GOMEMLIMIT="320MiB"
    stdout_logfile = /srv/logs/otel-collector.log
    stdout_logfile_maxbytes = 10MB
    stdout_logfile_backups = 3
    redirect_stderr = true
    ```
    `GOMEMLIMIT` sits above `memory_limiter`'s 256 MiB: the receiver decodes a request before `memory_limiter` sees it, so the Go runtime has to collect before the heap reaches what would get ClickHouse OOM-killed beside it (D58). The collector logs to stderr, so `redirect_stderr` is what fills the log file. `startretries = 1000` is qan-api2's value, for the same reason: ClickHouse may not be ready at boot.
  - `func (s *Service) UpdateOtelCollector(run bool) (bool, error)`: under `supervisordConfigsM`, render only this template, with `autostart = run`, and return `saveConfigAndReload("otel-collector", …)` (:601) when it differs from the file. When it doesn't, it returns `false` without calling that function, which logs every unchanged call at Info (:613-615) and would on each pass of Task 6b's loop.
  - **The file is never removed; `autostart` carries the state.** A change of `autostart` changes the file, so `reload` (:432-447) runs `supervisorctl reread` and `update otel-collector`. supervisord then stops the group, loads the new definition, and starts it only if `autostart` is true [I: supervisor 4.2.4; Step 1 tests it]. That is the start path and the stop path (F17).
  - `func (s *Service) ProgramStatus(ctx context.Context, program string) string`: the second word of `supervisorctl status <program>`: `RUNNING`, `BACKOFF` and so on, or "" without output. `GetStatus` needs it (Task 9, D70): `ProgramState` (:185) is true for `STARTING` and `BACKOFF` too (:199-201).
  - `UpdateConfiguration` does not write this program: Task 6b's service is its only writer.

- [ ] **Step 1: Check the supervisord behaviour the design rests on [I].** Add a subtest to `TestDevContainer` (`supervisord_test.go:153`), which runs against the real supervisord 4.2.4 in the dev container, and in CI in `.github/workflows/managed.yml`:
  - `AutostartToggle`: with `saveConfigAndReload`, write a program `t-otel-toggle` (`command = /usr/bin/sleep 600`, `autostart = true`, `startsecs = 0`); `ProgramState` is `true`. Write it again with `autostart = false`; `ProgramState` is a non-nil `false`. Write it with `autostart = true` again; `ProgramState` is `true`. The subtest removes its file and runs `update` in a `defer` of its own, as the `UpdateConfiguration` subtest does (:177-192).

  Run it in the dev container (`make env-up`): `docker exec -u root pmm-server go test ./managed/services/supervisord/ -run TestDevContainer`. Expected: PASS. If the second assertion fails (the program keeps running), `UpdateOtelCollector` also runs `supervisorctl stop otel-collector` when the program should not run; add that to Step 4 and to the tests below.
- [ ] **Step 2: Write the failing tests.**
  - `TestConfig` (:36) picks up the new template; its golden file `managed/testdata/supervisord.d/otel-collector.ini` has `autostart = false`, because `marshalConfig` always renders it so.
  - `TestConfigOtelCollectorAutostart`: `marshalOtelCollectorConfig` renders `autostart = true` with `run` true and `autostart = false` with `run` false, for the same settings, OTEL enabled in both.
  - `TestUpdateOtelCollector`, with a temp config directory and a fake `supervisorctl` that appends its arguments to a file (extend `fakeSupervisorctl`, :248-262, with that one line):
    - first call, `run` true: returns `true`; the file has `autostart = true`; the recorded calls are exactly `reread` and `update otel-collector`;
    - `run` true again: returns `false`; no further call;
    - `run` false: returns `true`; the file is still there, with `autostart = false`; `reread` and `update otel-collector` again.
  - `TestUpdateConfigurationSkipsOtelCollector`: after `UpdateConfiguration(settings)` on a temp directory with the fake `supervisorctl`, there is no `otel-collector.ini`.
  - `TestProgramStatus`, with the status lines of `TestProgramRunningStatuses` (:265-295): `RUNNING`, `BACKOFF`, and "" for no output.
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
  - `managed/services/server/logs_test.go` (`TestFiles`, :178) and `api-tests/server/logs_test.go` (:85): skip `otel-collector.log` in the loop over the files, as `TestFiles` skips `extensions.conf` (:186). `logs.zip` takes every `/srv/logs/*.log` (`logs.go:164`), and this one exists only where supervisord has opened it. `logs.go` does not change: the collector config holds a password and stays out of `logs.zip`.
  - `managed/cmd/pmm-managed/main.go`:
    - flags `--clickhouse-otel-name` (`PMM_CLICKHOUSE_OTEL_DATABASE`, default `otel`) and `--clickhouse-otel-writer-username` (`PMM_CLICKHOUSE_OTEL_WRITER_USER`, default `otel_writer`), next to the ClickHouse flags (:850-853). `pmm-managed-init` has checked the name before supervisord starts (Task 2);
    - the writer password, read once at startup with `readCredential(l, "", secrets.ClickHouseOtelWriterPassword, "otel_writer")` (:724-735), next to the ClickHouse password (:916), and the reader password the same way, with `"otel_reader"`;
    - `ExternalDefaultPasswords`: true when `PMM_DISABLE_BUILTIN_CLICKHOUSE` is set and either password equals its default (`otel_writer`, `otel_reader`). pmm-managed can't see where a password came from, so it compares the values (D76). The same value goes into `SetupDBParams.OtelExternalDefaultPasswords` (:978-989), so `seedOtelDefault` leaves such an install, new or upgraded, off (Task 4, D86);
    - construct `otel.Service`, pass it to `server.Params` (:1186), and run `Run` on every replica (not as a leader service).

**Interfaces:**
- Consumes:
  - `ServerCollectorConfig` (Task 5);
  - `models.GetSettings`, and the `OtelSettings` fields `CollectorEnabled` and `LogsRetentionDays` (Task 4);
  - the credential `secrets.ClickHouseOtelWriterPassword` (Task 2). Nothing here reads a password from the environment;
  - from `supervisord.Service`, in the `supervisordService` interface in `deps.go`: `UpdateOtelCollector` (Task 6) and, as they exist on `main`, `RestartSupervisedService` (`supervisord.go:217`) and `ProgramState` (:185).
- Produces:
  - `func New(params Params) *Service`, with `Params{DB *reform.DB; Supervisord supervisordService; StateUpdater stateUpdater; ConfigPath string; ClickHouse ServerConfigParams; ExternalDefaultPasswords bool}`. `stateUpdater` is `RequestStateUpdate(ctx context.Context, pmmAgentID string)` in `deps.go`. `ClickHouse` holds the fixed part of the config; the service fills `LogsRetentionDays` from the settings and `QueueBytes` with the constant.
  - `func (s *Service) UpdateConfiguration(ctx context.Context, settings *models.Settings) error`. Under the service's own mutex, which the API path and the loop share:
    1. `run` is `settings.IsOtelCollectorEnabled()` (D70), and `otel_state` has `evaluated_at` set and an empty `pause_reason` (D84, D89). A never-evaluated state doesn't run. A paused collector is stopped, keeps its queue, and nodes retry `/otlp/` from theirs, which they do without a time limit (D41). With an external ClickHouse and default OTEL passwords the flag can't be true: the seed leaves it off (Task 4), `pmm-managed-init secrets` refuses `PMM_ENABLE_OTEL=true` (Task 2), and `ChangeSettings` refuses turning it on (`EnableError`, below) (D76). Whether ClickHouse is reachable, migrated or grants the insert doesn't decide it: the collector keeps what it accepts in its disk queue and retries it without a time limit (Task 5).
    2. If `run`: create `QueueDir` with `os.MkdirAll`, render the config, and write it with `dir.WriteFileAtomic` (`managed/utils/dir/dir.go:51`), mode 0600, only when the content differs from the file. If not `run`, the config file is left as it is.
    3. Call `Supervisord.UpdateOtelCollector(run)`. This starts or stops the program when the state changed, and the config is already in place when it starts.
    4. If `run`, the config changed and the ini did not: `RestartSupervisedService(ctx, "otel-collector")`.
    5. If `run` and nothing changed: ask `ProgramState(ctx, "otel-collector")`, and restart the program when the answer is a non-nil `false` (STOPPED or FATAL). A nil answer is left alone.

    An error is the call's error, so `LastError` and `GetStatus` show it, and the loop tries again within 30 s.

    After an upgrade, pmm-managed can start the collector before qan-api2 has applied a new `otel` migration. Its inserts then fail and are retried, and succeed once the migration lands. The exporter reads the table's columns with `DESC TABLE` only at start, so if ClickHouse was down or behind then, it fills `EventName` only after the collector's next restart, for whatever reason that comes (D70; v0.167.0). Nothing in 3.14.0 reads `EventName`.
  - `func (s *Service) LastError() string`: the error of the last `UpdateConfiguration`, or "". `GetStatus` shows it (Task 9).
  - `func (s *Service) EnableError() error`: with `ExternalDefaultPasswords`, the error `an external ClickHouse needs both OTEL passwords: set PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD and PMM_CLICKHOUSE_OTEL_READER_PASSWORD, or their _FILE variables`; otherwise nil (D76). The `otelService` interface in `managed/services/server/deps.go` has it, next to `UpdateConfiguration`, and `validateChangeSettingsRequest` (`server.go:529-588`) refuses a request that sets `otel.collector_enabled` to true with `FailedPrecondition` and that text while it isn't nil.
  - `func (s *Service) Run(ctx context.Context)`: call `reconcile` at start and then every 30 s until `ctx` is done.
  - `func (s *Service) reconcile(ctx context.Context) error` (unexported, so tests drive it without a clock): read the settings, call `UpdateConfiguration`, and, when the effective state `run` differs from the one the previous call saw, call `StateUpdater.RequestStateUpdate(ctx, models.PMMServerAgentID)`. The first call after start only records the state. The id is read at call time: HA setup reassigns that variable (`managed/models/agent_model.go:115-118`).

    In HA, each pod's pmm-agent talks only to its own pod's pmm-managed (F14), so this is how the other replicas' server collectors start or stop (plan 02, Task 8).
  - `Server.UpdateConfigurations` calls `otel.UpdateConfiguration` and logs its error; it does not return it. Startup retries `UpdateSettingsFromEnv` until it succeeds (`server.go:140-180`), and an OTEL problem must not hold PMM Server's start. The loop tries again within 30 s.

- [ ] **Step 1: Write the failing tests.** Settings are built explicitly, because `Settings.fillDefaults` is unexported: `enabledSettings()` returns `CollectorEnabled: new(true)`, `LogsRetentionDays: 7`, `TracesRetentionDays: 7` and `MaxDiskGB: 10`. `newTestService(t)` builds a `Service` with `newMockSupervisordService(t)`, a `ConfigPath` in `t.TempDir()`, and `testParams` (Task 5) with a `QueueDir` in a second temp directory.
  - `TestUpdateConfigurationFirstEnable`: `UpdateOtelCollector(true)` returns `true`, once. After `UpdateConfiguration`, the config file has mode 0600 and equals `ServerCollectorConfig` of those params with `QueueBytes: 1 << 30` and `LogsRetentionDays: 7`, and `QueueDir` exists.
  - `TestUpdateConfigurationRestartsOnConfigChange`: the file holds `stale`; `UpdateOtelCollector(true)` returns `false`; `RestartSupervisedService(ctx, "otel-collector")` is called once.
  - `TestUpdateConfigurationUnchangedLeavesRunningProgram`: the file already holds the rendered config; `UpdateOtelCollector` returns `false`; `ProgramState(ctx, "otel-collector")` returns `new(true)`. No `RestartSupervisedService`, on the first call or the second.
  - `TestUpdateConfigurationStartsStoppedProgram`: the same, with `ProgramState` returning `new(false)`; `RestartSupervisedService` is called once.
  - `TestUpdateConfigurationDisabled`: with `CollectorEnabled: new(false)`: `UpdateOtelCollector(false)` once, no config file is written, nothing else is called.
  - `TestUpdateConfigurationRecordsError`: `UpdateOtelCollector` returns an error; `UpdateConfiguration` returns it wrapped, and `LastError()` is its text; after a successful call `LastError()` is "".
  - `TestEnableError`: with `ExternalDefaultPasswords`, `EnableError()` returns exactly the error above; without it, nil.
  - `TestReconcileRequestsStateUpdateOnChange`, with `go-sqlmock` for the settings row (`SELECT settings FROM settings`) and, for each pass, the supervisord expectations its state needs: the first `reconcile` reads `{"otel":{"collector_enabled":false}}` and makes no state request; the second reads `{"otel":{"collector_enabled":true}}` and calls `RequestStateUpdate(ctx, models.PMMServerAgentID)` once; a third with the same row makes none; a fourth with `{"otel":{"collector_enabled":false}}` calls it once more.

  In `managed/services/server/server_test.go`, in `TestServer/ValidateChangeSettingsRequest`: with the mock's `EnableError` returning that error, a request with `otel.collector_enabled=true` gets `FailedPrecondition` with its text, and one with `false` passes; with `EnableError` returning nil, `true` passes. Add `TestUpdateConfigurationsAppliesOtel`: with `newMockOtelService(t)`, `UpdateConfigurations` calls `UpdateConfiguration(ctx, <the stored settings>)` once, and returns nil when that call returns an error. Give the shared `newTestServerWithHA` (:61-121) the mock as well.
- [ ] **Step 2: Run them.** `cd managed && go test ./services/otel/ ./services/server/`. Expected: FAIL.
- [ ] **Step 3: Implement** the service and the wiring, and the skip in the two `logs.zip` tests. Run `make gen` for the mocks.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed .mockery.yaml api-tests/server/logs_test.go
  git commit -s -m "PMM-15571 Reconcile otel-collector on every replica"
  ```

### Task 7: `/otlp/` behind `auth_request` for Admins and node tokens

**Files:**
- Modify:
  - `build/ansible/roles/nginx/files/conf.d/pmm.conf`:
    - an upstream `otel-collector { server 127.0.0.1:4318; keepalive 32; }` next to the others (:1-48);
    - `location /otlp/ { proxy_pass http://otel-collector/; proxy_http_version 1.1; proxy_set_header Connection ""; client_body_buffer_size 2m; }`, modelled on `location = /victoriametrics/api/v1/write` (:261-267). Unlike that one it is a prefix location. It inherits the server-level `auth_request` (:109). It also sets `client_max_body_size 4m`, in place of the server-level 10m (:71), so nginx refuses a larger body with 413 before the collector reads it (D58).
    - `limit_conn_zone $server_name zone=otlp_conn:1m;` at the top of the file, and in the location `limit_conn otlp_conn 64; limit_conn_status 503;` (D58). Nodes send requests of 1 to 2 MiB of serialized records (plan 02), so about 128 MiB of request bodies are in flight, and nginx keeps at most 2 MiB of each in memory (`client_body_buffer_size 2m`; a larger body goes to a temp file). The receiver refuses a body over 4 MiB after decompression (Task 5), so 64 requests hold at most 256 MiB of decoded bodies; with its default of 20 MiB that would be 1.25 GiB (D58). Decoded records take more memory than their serialized size, so whether this stays under the collector's 256 MiB `memory_limiter` is for PMM-15592 to measure [I]. A node refused here retries from its queue. The per-credential limit is below (D88). The values are for a 100-node drain; PMM-15592 sets them for pmm-ha's 500- and 1,000-node profiles (D68).
    - **Per credential** (D88): `limit_conn_zone $http_authorization zone=otlp_cred:1m;` and, in the location, `limit_conn otlp_cred 32;`, so one node's token can't use all 64 slots. The key is the credential, not the client address, because behind pmm-ha's HAProxy every node has one address. `limit_conn` runs before `auth_request`, so it can only use what the request carries. Nodes that share a legacy token share its 32 slots. A request with no `Authorization` header isn't counted here and stays under the global limit. 32 is provisional (PMM-15592) [I]. Test (api-test): 40 slow uploads with one node token get 503 for those past 32, while a second token is still served.
    - **Node identity** (D91): in the location, `auth_request_set $otlp_node_id $upstream_http_x_pmm_node_id;` and `proxy_set_header X-Pmm-Node-Id $otlp_node_id;`, which also removes a header the client sent. `auth_server.go` sets the response header for a node token (PMM-15320's binding) [I]. The collector side is in Task 5. An api-test sends another node's `pmm.node_id` with a node token and checks that the stored row holds the token's node, `pmm.sent_node_id` holds the sent one, and `pmm.identity_verified` is `false`. Service ids stay as sent until plan 06.
    - In that location, the answers a node must retry. `otlp_http` retries only 429, 502, 503 and 504 and drops the batch on any other status, but `auth_request` answers 401 when pmm-managed can't reach Grafana (`httpStatusForAuthError`, :422) and 500 when pmm-managed itself is down. So the location adds `auth_request_set $otlp_auth_definitive $upstream_http_x_pmm_auth_definitive;`, `error_page 401 = @otlp_unauthorized;`, `error_page 500 = @otlp_unavailable;` and `error_page 403 = @access_denied;`: a location's own `error_page` replaces every server-level one (:94, :137-138). `@otlp_unauthorized` returns 401 when `$otlp_auth_definitive` is set and 503 otherwise; `@otlp_unavailable` returns 503. `auth_request_set` sets its variables before the status is acted on, so they survive the redirect to the named location [I: Task 7's api-test confirms the 401 branch; the 503 branches are checked in the D32 run].
  - `managed/services/grafana/auth_server.go`:
    - `"/otlp": admin` in `rules` (:55-155). The key has no trailing slash: `resolveRule` (:645) walks prefixes with `nextPrefix`, and `/otlp` would never reach `"/otlp/"`. It admits Admins and the Grafana Admin tokens of nodes registered before 3.13.0.
    - `{http.MethodPost, "/otlp/v1/logs"}` in `boundGrants`, which PMM-15320 adds in 3.13.0 (D79). A node's `pmmat_` token is checked against that list before `rules` and refused with 403 for anything not on it, so the Admin rule alone would refuse every node registered since 3.13.0. An exact path, so a node token can't send metrics or traces.
    - `authError` gains `definitive bool`, set where Grafana answered 401 or 403 for the credentials (the `definitive` of :831) and cached with the error; `returnAuthError` sets the header `X-Pmm-Auth-Definitive: 1` when it is true. An internal error, an unreachable Grafana and a rejected service token (Grafana answers 400 on a hiccup) never set it. Other locations ignore the header.
- Test:
  - `managed/services/grafana/auth_server_test.go` (`TestResolveRule`, :192)
  - `api-tests/server/otlp_test.go`

- [ ] **Step 1: Write the failing tests.** Add `TestResolveRule` cases `{http.MethodPost, "/otlp/v1/logs", admin}` and `{http.MethodPost, "/otlp", admin}`. Add `TestAuthDefinitiveHeader`, with a test server standing in for Grafana: when it answers 401, the 401 to nginx has `X-Pmm-Auth-Definitive: 1`, also on the second request, served from the cache; when it answers 500, answers 400 to a service token, or is closed, the 401 has no such header. In `api-tests/server/otlp_test.go`, with a helper `setCollectorEnabled(t, enabled)` that changes `otel.collector_enabled` through `PUT /v1/server/settings` and restores the previous value in `t.Cleanup`:
  - `TestOTLPAuth`: a POST of `{"resourceLogs":[]}` to `/otlp/v1/logs` gives 401 without credentials and with a wrong Admin password, and 403 with a Viewer created in the test (`createUserWithRole`, `api-tests/server/auth_test.go:318`). Both hold whatever the collector's state is. Then `setCollectorEnabled(t, true)`, and poll the same POST as Admin for up to 90 s until it returns 200.
  The limit on connections and the 500 → 503 mapping need pmm-managed or the collector stopped, which an api-test can't do; the D32 run covers them.
  - `TestOTLPWhenCollectorDisabled`: `setCollectorEnabled(t, false)`, then poll the POST as Admin for up to 90 s until it returns 502. api-tests can't run `supervisorctl`; the status code is the observable effect.
  - `TestOTLPBodyLimit`: a POST of 5 MiB to `/otlp/v1/logs` as Admin gets 413, whatever the collector's state (D58).
  - `TestOTLPNodeToken`: register a node in the test and take the token from the response; with it, the POST to `/otlp/v1/logs` passes auth (not 401 or 403), and one to `/otlp/v1/metrics` gets 403.

  In `auth_server_test.go`, `TestIsGrantedByBinding` gains `{POST, "/otlp/v1/logs", true}`, `{GET, "/otlp/v1/logs", false}`, `{POST, "/otlp/v1/metrics", false}` and `{POST, "/otlp/v1/traces", false}`.

  The two tests change one server-wide setting, so they don't run in parallel with each other.
- [ ] **Step 2: Run the unit tests.** `cd managed && go test ./services/grafana/ -run 'TestResolveRule|TestAuthDefinitiveHeader|TestIsGrantedByBinding'`. Expected: FAIL, `/otlp/v1/logs` resolves to `grafanaAdmin`, no 401 has the header, and a node token is refused on `/otlp/v1/logs`.
- [ ] **Step 3: Implement** the rule, the grant, the header and the nginx location.
- [ ] **Step 4: Run them again.** The unit test is expected to PASS. The nginx location and the `otelcol` binary are part of the image, so run the api-tests against a Feature Build: `PMM_SERVER_URL=https://admin:<password>@<host>/ go test -count=1 -p 1 -v ./api-tests/server -run OTLP -pmm.server-insecure-tls`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add build/ansible/roles/nginx managed/services/grafana api-tests/server/otlp_test.go
  git commit -s -m "PMM-15571 Proxy /otlp/ to the collector"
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
  The last line makes a skipped contract test a CI failure (D39). The contract ClickHouse runs with PMM's `access_control_improvements` from `build/ansible/roles/clickhouse/files/default-config.xml` (`select_from_system_db_requires_grant` among them), which the built-in ClickHouse and pmm-ha both set (`charts/pmm-ha/templates/clickhouse-cluster.yaml:169-182`), so an exporter that reads `system.*` as `otel_writer` fails here and not only in production [I: whether the v0.167.0 exporter reads any `system` table].

**Interfaces:**
- Consumes `ServerCollectorConfig` (Task 5), the `otelcol` binary (Task 1), `migrations.RunOtel` (Task 3) and the `otel_writer` profile and grant (Task 2).
- Every test here is named `TestContract…`. It is skipped where `PMM_OTEL_CONTRACT_BINARY` or `PMM_OTEL_CONTRACT_CLICKHOUSE` is unset, as in `managed.yml`, and fails when either is set but unusable. `PMM_OTEL_CONTRACT_CLICKHOUSE` is the DSN of a user that may create databases and users.
- Produces `package oteltest`, for the contract tests of every plan: `func NewContractDB(t *testing.T) *ContractDB`, with the fields `AdminDSN`, `WriterDSN`, `ReaderDSN` and `Database`. It skips the test when `PMM_OTEL_CONTRACT_CLICKHOUSE` is unset. It creates a database `otel_contract_<random>` and runs `migrations.RunOtel` on it, so no test depends on another's database, and the configurable name is exercised (D46). It creates a writer and a reader with random names, the password ``p$a'"#ss${env:HOME}${file:/etc/hostname}``, the profiles `otel_writer` and `otel_reader` from the drop-in that `start-clickhouse` mounts (Task 2), and the grants `SHOW GRANTS` prints for the built-in `otel_writer` and `otel_reader`, rewritten for the new users and database: a host connection can't log in as the loopback-only users themselves. `t.Cleanup` drops all three.
- Test helpers in `contract_test.go`:
  - `startCollector(t, db, params) *collector`: skip without `PMM_OTEL_CONTRACT_BINARY`; take the user, password and database from `db.WriterDSN`; render the config with free ports for the receiver and telemetry endpoints and a temp `QueueDir`, and start the binary. `stop()` sends SIGINT and waits up to 30 s; `kill()` sends SIGKILL. `t.Cleanup` stops a collector that still runs. The command is not bound to the test context: cancelling one kills with SIGKILL, which would turn every graceful stop into a crash.
  - `newProxy(t, target) *proxy`: a TCP forwarder inside the test, with `close()` (stop listening and cut every connection) and `open()` (listen again on the same port). The collector's `ClickHouseAddr` is the proxy, so a test takes ClickHouse away and gives it back without touching the container.
  - `postLogs(t, endpoint, records…) int`: POST OTLP JSON and return the status code. `storedBodies(t, like string) []string`: the distinct `Body` values that match, read as the admin user.

- [ ] **Step 1: Write the tests.** All of them call `t.Parallel()`; each has its own collector, ports, queue directory and database.
  - `TestContractRedactionAndSchema`: POST one record with the body `contract-<uuid> Authorization: Bearer secret-token-123 password=hunter2 glsa_abc_123 ^anchor$` and resource attributes `pmm.node_id=n1`, `pmm.service_id=s1`, and the event name `contract.event`. Poll up to 30 s for the row. Assert:
    - the stored body is exactly `contract-<uuid> Authorization: [REDACTED] password=[REDACTED] [REDACTED] ^anchor$`, so `$$1` reached the regexp as `$1`;
    - `PmmNodeId` is `n1`; `PatternHash` is not zero; `EventId` is not 0 and `EventName` is `contract.event` (the exporter inserts named columns, so the `DEFAULT` applies, and it found `EventName` in `DESC TABLE`);
    - a TCP connection to `127.0.0.1:4317` is refused;
    - the row arrived at all, which proves the collector logged in with the password above, taken verbatim (Review Focus 2).

    Also send every line of `testdata/redaction-corpus.txt`, and every record of `testdata/redaction-parsed.json`: records as presets leave them, with the secret in attributes and not in the body, such as `password: hunter2` from the `json` preset, MongoDB's nested `attr.authInfo.pwd`, an `http.request.header.authorization` array, and a resource attribute `db.connection_token`. No secret of the second file is stored; every other attribute is stored, a nested one as the same JSON text the exporter stores without redaction (D57). The file also has the camelCase keys `accessToken`, `refreshToken`, `clientSecret`, `dbPassword` and `apiKey`, whose values are masked; an integer `token_count`, which is masked; and keys named `bypass`, `compass` and `passive`, which are stored unchanged. The first file has three sections:
    - `# must-mask`: JSON `"password": "…"`, MySQL, PostgreSQL and MongoDB connection strings with credentials, `https://user:pass@host`, `PGPASSWORD=…`, `--password=…`, MySQL `IDENTIFIED BY '…'`, `IDENTIFIED BY "…"` and `IDENTIFIED WITH … AS '…'`, PostgreSQL `ALTER ROLE … PASSWORD '…'`, `CREATE ROLE … ENCRYPTED PASSWORD '…'`, `PASSWORD E'…'` and the dollar-quoted `PASSWORD $$…$$`, bearer and `glsa_` tokens. Each line names its secret; the test fails if any secret is stored.
    - `# must-keep`: lines the test expects stored unchanged, such as MySQL's `Access denied for user 'u'@'h' (using password: YES)`.
    - `# known-gaps`: personal data and free-text secrets that the patterns don't cover. The test asserts they pass through unmasked, so the docs can list exactly what redaction misses.
  - `TestContractQueueSurvivesRestart`: close the proxy; POST 100 records `queue-<uuid>-<n>`, each answered 200; `stop()`; start a second collector on the same `QueueDir`; open the proxy. Within 60 s all 100 bodies are stored. Duplicates are allowed (D31), gaps are not.
  - `TestContractQueueSurvivesKill`: the same, with `kill()` straight after the last 200. This is what fails if batching sits in front of the queue (D41).
  - `TestContractLongOutage`: POST 100 records, close the proxy for 11 minutes, longer than D32's outage, while posting 10 more every minute, open it. Within 2 minutes every record is stored.
  - `TestContractRequestSizeLimit` (D58): a gzip request under 1 MiB that decodes to 5 MiB of OTLP JSON gets 400 and stores nothing, because at v0.167.0 confighttp wraps the decoded body in `http.MaxBytesReader` and the receiver answers a failed read with 400 (nginx answers 413 only for a body whose compressed size is over 4 MiB), so the limit holds where nginx sees only the compressed size; one that decodes to 3 MiB is stored.
  - `TestContractFullQueueRefuses`: a collector with `QueueBytes` of 256 KiB and the proxy closed. POST 1 KiB records until one is refused, at most 2,000; assert that one was refused and that its status is 429 or 503. Open the proxy; every record that was answered 200 is stored.
  - `TestContractTimestampWindow`, with `LogsRetentionDays: 7`: four records: 400 days old, 3 days ahead, 2 days old, and one with no timestamp and an observed time 2 hours old. The first is not stored, and the filter's drop count on the telemetry endpoint is 1 (D55); the second is stored with a `Timestamp` less than 5 minutes from `now64()` and a `pmm.original_timestamp` attribute equal to the time sent; the third keeps its timestamp; the fourth has its observed time as `Timestamp` (D55). Neither of the last two has the attribute.
  - `TestContractBackfillAcrossManyDays`, with `LogsRetentionDays: 365`: one request with 150 records, one per day going back 150 days. It is answered 200 and all 150 are stored under their own dates. This fails without the writer profile's `max_partitions_per_insert_block` (Task 2).
  - `TestContractRejectedBatchDoesNotBlock` (D70): the same request and retention, with the writer moved to the `default` profile, so ClickHouse refuses it; 10 s later, 10 records dated now. Within 60 s the 10 are stored, and `system.query_log` has the writer's refused insert with its `exception`. Then move the writer back to its own profile: within 60 s the 150 records are stored too, retried from the queue.
- [ ] **Step 2: Prove the tests can fail.** Run each against a scratch copy of the generator's output with the change it covers taken out, and record the failures in the PR:
  - without `transform/redact`: `TestContractRedactionAndSchema` fails on the secrets;
  - without `redaction/keys`: it fails on the secrets of `redaction-parsed.json`;
  - with `max_elapsed_time: 300s`: `TestContractLongOutage` loses records;
  - with a `batch` processor in front and no batching in the exporter: `TestContractQueueSurvivesKill` loses records;
  - without `transform/timestamp`, and again without `filter/retention`: `TestContractTimestampWindow` fails;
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
  - `rpc GetStatus(GetStatusRequest) returns (GetStatusResponse)` at `GET /v1/otel/status`. The response: `bool collector_enabled = 1; bool collector_running = 2; uint64 disk_bytes = 3; string last_error = 4; repeated TopSender top_senders = 5; bool datasource_reads_logs = 6; bool ingest_paused = 7; string ingest_pause_reason = 8; uint32 disk_used_percent = 9;`, with `message TopSender { string node_id = 1; string node_name = 2; uint64 records = 3; }`.
  - `rpc Purge(PurgeRequest) returns (PurgeResponse)` at `POST /v1/otel:purge`. It truncates exactly the tables in `dataTables`, each with `TRUNCATE TABLE <db>.<table> SETTINGS max_table_size_to_drop = 0` (D69): the server default of 50 GB (`build/ansible/roles/clickhouse/files/default-config.xml:1298-1306`) would refuse a larger table [I: the setting is accepted per query on 26.3; `TestContractCleaner` in Task 10 checks it].
  - `var dataTables = map[string]Signal{"logs": SignalLogs}` in `managed/services/otel/tables.go`, with `type Signal int` and the constants `SignalLogs` and `SignalTraces`. Plan 05 adds its trace tables, `traces` and its two helpers, with `SignalTraces`, in a task of its own (D45). The cleaner sets each partition's `Signal` from this map, so no rule depends on a table's name. Purge and the cleaner use only this list, so `otel_schema_migrations` is never touched.
  - `type ClickHouse interface` in `deps.go`, with the `QueryRowContext`, `ExecContext` and `QueryContext` methods of `*sql.DB`. The existing ClickHouse client (`main.go:1130`) satisfies it. Its DSN names the QAN database, so every statement here names the otel database explicitly, from `--clickhouse-otel-name` (Task 6b).
  - `type writerProbe interface { Probe(ctx context.Context) error }` in `deps.go`: as the writer, runs `INSERT INTO <db>.logs (Body) SELECT '' WHERE 0`, with a 5 s timeout. It stores nothing and needs the INSERT grant, which a login does not prove (D70) [I: Task 1, Step 1, point 7].
  - `collector_running` is true only when `ProgramStatus(ctx, "otel-collector")` is `RUNNING` (Task 6; added to `supervisordService`), not while it keeps failing to start (D70).
  - In pmm-ha, `GetStatus` is served by the replica HAProxy sends the request to, the leader, so `collector_running` and `Service.LastError()` describe that pod's collector only. Every pod's collector is on the collector dashboard and in its alerts, through its own vmagent (plan 02, Task 9; plan 03, Task 7), and the docs say so. `disk_bytes` is the largest sum any replica reports, read through `clusterAllReplicas` as the cleaner reads part sizes (Task 10).
  - `last_error` is the first of these that applies:
    1. "the `<db>` schema is missing in ClickHouse; see qan-api2.log", when `system.tables` has no `<db>.logs` (D46);
    2. "`<user>` cannot insert into `<db>.logs`: <error>", when the probe fails;
    3. "ClickHouse refused <n> inserts in the last 10 minutes: <exception>" (D70), from `SELECT count(), argMax(exception, event_time) FROM system.query_log WHERE event_time > now() - INTERVAL 10 MINUTE AND user = ? AND query_kind = 'Insert' AND exception != ''` for the writer, on a cluster through `clusterAllReplicas` as in Task 10. A failure of this query is ignored: an external ClickHouse may keep no query log [I: Task 1, Step 1, point 7];
    4. `Service.LastError()` (Task 6b).
  - `datasource_reads_logs` (D64): as the Grafana ClickHouse datasource's user (`PMM_CLICKHOUSE_DATASOURCE_USER` and `secrets.ClickHouseDatasourcePassword`, which pmm-managed already holds), `SELECT 1 FROM <db>.logs WHERE 0`. Success means every org member who can query that datasource can read the logs, around `/v1/logs` and ADR-23; it is true then, and false on `ACCESS_DENIED` or any other error. Cached for one minute, as below.
  - `ingest_paused`, `ingest_pause_reason` and `disk_used_percent` come from `otel_state` (Task 10). `TestGetStatusReportsPause` covers both reasons and the not-paused case.
  - `top_senders` (D63): the 5 nodes with the most records over the last hour, `SELECT PmmNodeId, count() FROM <db>.logs WHERE TimestampTime > now() - INTERVAL 1 HOUR GROUP BY PmmNodeId ORDER BY count() DESC LIMIT 5`, with names from `models.FindNodesByIDs`. It is cached for one minute, because the UI polls every 10 s, and a failure leaves the list empty. It counts by each record's own time, so a node sending an old backlog doesn't appear; the collector dashboard's queue panel shows that (plan 03, Task 7).
  - Every ClickHouse call uses a context with a 10 s timeout.

- [ ] **Step 1: Write the failing tests** (`grpc_test.go`, with `go-sqlmock` standing in for ClickHouse and for PostgreSQL, and mockery mocks for the probe and supervisord):
  - `TestGetStatusSumsOtelParts`: expect `SELECT sum(bytes_on_disk) FROM system.parts WHERE database = ? AND active` with the argument `otel` → 1024, the table check (`system.tables`) → 1, the query-log query with the argument `otel_writer` → 0; `ProgramStatus` returns `RUNNING`. Assert `DiskBytes == 1024`, `CollectorRunning` and an empty `LastError`. With `BACKOFF`, `CollectorRunning` is false.
  - `TestGetStatusReportsWriterProbeFailure`: `Probe` returns `errors.New("code: 497")`; `LastError` is "otel_writer cannot insert into otel.logs: code: 497".
  - `TestGetStatusReportsRefusedInserts`: the query-log query returns 3 and "Too many partitions"; `LastError` is "ClickHouse refused 3 inserts in the last 10 minutes: Too many partitions". When that query fails, `LastError` is empty.
  - `TestGetStatusReportsMissingSchema`: the table check returns 0; `LastError` names the database and qan-api2.log, and the probe is not called.
  - `TestGetStatusDatasourceReadsLogs`: the datasource probe succeeds → true; it fails with `ACCESS_DENIED` → false; a connection error → false.
  - `TestGetStatusTopSenders`: the top-senders query returns two nodes; the response lists them in that order with their names. A second call within a minute runs no such query; one after it does. When the query fails, the list is empty and `LastError` is unchanged.
  - `TestGetStatusUsesTheConfiguredDatabase`: a service built with the database `logs2` binds `logs2` in every query.
  - `TestPurgeTruncatesOnlyDataTables`: expect exactly one statement, `TRUNCATE TABLE otel.logs SETTINGS max_table_size_to_drop = 0`, and nothing else.
- [ ] **Step 2: Run them.** `cd managed && go test ./services/otel/ -run 'GetStatus|Purge'`. Expected: FAIL.
- [ ] **Step 3: Implement.** Write the proto, run `make gen`, then write the handlers, the registration and the auth rule. Add `TestResolveRule` cases `{http.MethodGet, "/v1/otel/status", admin}` and `{http.MethodPost, "/v1/otel:purge", admin}`.
- [ ] **Step 4: Run them again.** Same command: PASS. Then the api-test, against a Feature Build:
  - `GET /v1/otel/status` as Admin gets 200 and its `collector_enabled` equals the one in `GET /v1/server/settings`; as a Viewer it gets 403.
  - Purge: turn the collector off (the helper from Task 7), poll the status until `collector_running` is false, POST `/v1/otel:purge` as Admin, and assert `disk_bytes` is 0. A running collector would refill the table.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/otel api/Makefile managed .mockery.yaml api-tests/otel
  git commit -s -m "PMM-15571 Add OTEL status and purge API"
  ```

### Task 10: Leader-only cleaner: retention and size cap

**Files:**
- Create:
  - `managed/services/otel/cleaner.go`
  - `managed/services/otel/cleanup_plan.go`
  - `managed/services/otel/cleanup_plan_test.go`
  - `managed/services/otel/cleaner_test.go`
- Modify:
  - `managed/services/otel/contract_test.go` (Task 8): `TestContractCleaner`.
  - `managed/cmd/pmm-managed/main.go`: `haService.AddLeaderService(ha.NewContextService("otel-cleaner", cleaner.Run))`, next to `"cleaner"` (:1388).

**Interfaces:**
- Produces, in `managed/services/otel`:
  - `type Partition struct { Table string; Signal Signal; ID string; Day time.Time; Bytes uint64 }`
  - `type CleanupInput struct { Partitions []Partition; LogsRetentionDays, TracesRetentionDays, MaxDiskGB uint32; Today time.Time }`
  - `type CleanupPlan struct { Drop []Partition; OverCap bool }`
  - `func PlanCleanup(in CleanupInput) CleanupPlan`, a pure function.
  - `func NewCleaner(db *reform.DB, ch ClickHouse, database, cluster string, interval time.Duration, datasource datasourceProbe) *Cleaner`, with `func (c *Cleaner) Trigger()`, which `ChangeSettings` calls when OTEL is turned on or the pause switch changes. `datasourceProbe` is Task 9's check, returning reads, denied or no answer, in `deps.go` and `func (c *Cleaner) Run(ctx context.Context) error`, with interval 2 minutes and a first pass at start. `cluster` is `PMM_CLICKHOUSE_CLUSTER_NAME`, empty outside a cluster.
  - Each pass reads the settings (`models.GetSettings`) and, with a 10 s timeout per statement:
    - **today** from ClickHouse, `SELECT today()`, because the partition key is evaluated in ClickHouse's time zone, not pmm-managed's (D69);
    - **parts:** `SELECT hostName(), table, partition_id, partition, sum(bytes_on_disk) FROM <parts> WHERE database = ? AND table IN (?) AND active GROUP BY 1, 2, 3, 4`. Only active parts count, so a partition an earlier pass dropped is not counted again (D69) [I];
    - `<parts>` is `system.parts`, or on a cluster `clusterAllReplicas('<cluster>', system.parts)` with `SETTINGS skip_unavailable_shards = 1`, so a pass still runs on the replicas it can reach (D69) [I]. For each partition it takes the largest size any replica reports.
  - Only partitions whose id matches `^[0-9]{8}$` are considered, as qan-api2's retention does (`qan-api2/db.go:165-174`). Each planned drop runs `ALTER TABLE <db>.<table> DROP PARTITION ID '<id>' SETTINGS max_partition_size_to_drop = 0` (D69) [I]. On a cluster the tables are replicated, so one statement on one replica reaches the others.
  - It exports `pmm_managed_otel_over_cap` (gauge, from `OverCap`, set to 0 when `Run` returns, so a replica that lost the lead doesn't keep the alert firing), `pmm_managed_otel_dropped_partitions_total{reason}` (counter, reasons `retention`, `cap` and `disk`) and `pmm_managed_otel_cleaner_unreachable_replicas` (gauge: replicas in `system.clusters` minus hosts that answered).
- The algorithm, which the tests determine (D69). The cap is `MaxDiskGB·2³⁰`, compared with the sum of the partitions' bytes across all tables in `dataTables`.
- **Idle while off** (D94): the pass drops nothing, pauses nothing and clears its gauges while `IsOtelCollectorEnabled()` is false, so a server with OTEL off can't delete another server's logs. Servers that share one ClickHouse use different `otel` database names (D46), and the docs say so. Stored logs don't age out while OTEL is off. Test: `TestCleanerIdleWhileOtelOff`.
- **Datasource pause** (D89): each pass also runs Task 9's `datasource_reads_logs` probe. Success stores `pause_reason = datasource_reads_logs`, whatever the disk switch says; the other value is `disk`, and `datasource_reads_logs` wins when both hold. `ACCESS_DENIED` clears this reason. Any other error, a missing table or database included, is no answer and keeps the previous state [I: ClickHouse's error for a denied select on a missing table]. While the state was never evaluated, the pass runs every 10 s and stores nothing until the probe answers, so nothing is inserted before the first answer; nodes queue meanwhile. Later restarts use the stored state, so a ClickHouse outage doesn't stop the receiver (D32, D70). Tests: `TestCleanerPausesWhileDatasourceReadsLogs`, `TestCleanerResumesAfterGrantFixed`, `TestCleanerWaitsForFirstProbeAnswer`, and in Task 6b, a never-evaluated state leaves the collector stopped.
  1. **Retention.** Drop each partition whose `Day` is more than the retention before `Today`, or more than one day after it (D69). A partition's `Signal` picks the retention: `SignalLogs` the logs retention, `SignalTraces` the traces retention.
  2. **Cap.** While the remaining bytes exceed the cap, drop the oldest remaining partition whose `Day` is before `Today`, across all tables. Ties go to the larger partition first. Today's partition, and tomorrow's if a clock runs ahead, are never dropped. If the bytes still exceed the cap, `OverCap = true`: an alert, and ingest goes on.
  3. **Disk watermark (D84).** A separate pure function, `PlanPause(disks []Disk, paused, enabled bool) bool`, after the drops. The pass reads `free_space` and `total_space` of the disks that hold the `otel` tables from `system.disks` (on a cluster, every replica it can reach) [I]. With `enabled`, ingest pauses when any of them is 80% used or more and resumes when all are below 75%. With the switch off it never pauses. The leader stores the result and the fullest disk's used percent in `otel_state`; each pod's reconcile loop (Task 6b) stops or starts its collector. It sets the gauge `pmm_managed_otel_ingest_paused`. A failed disk query leaves the state as it was and is logged.
  - Tests: `TestPlanPause` (79% stays running; 80% pauses; 77% stays paused; 74% resumes; switch off never pauses and clears a pause; one full replica of three pauses), and `TestCleanerPausesIngest` (the setting and the gauge follow the plan).
  4. **Make room (D101).** While the disk condition holds and the switch is on, and only then: if the `otel` tables' active bytes are at least 50% of the volume's used bytes (the 50% is proposed), drop the oldest partitions dated before today until the volume would be below 75%. Count the bytes of inactive `otel` parts as already freed, because ClickHouse removes dropped parts later, so a following pass doesn't delete more than needed [I]. Today's partition and tomorrow's are never dropped. When other data fills the volume, nothing is deleted and ingest stays paused. A pure function, `PlanMakeRoom(partitions, disk, today) []Partition`, counted under `reason="disk"`. Tests: `TestPlanMakeRoom` (share 49% drops nothing; 60% drops oldest first and stops at the target; pending inactive bytes count; only today left drops nothing) and `TestCleanerMakesRoomOnlyWithSwitchOn`.

  Apart from the watermark (step 3) and making room (step 4), disk numbers change nothing.

- [ ] **Step 1: Spike: check ClickHouse 26.3 does what the design assumes [I].** On the qan-api2 test container, and for the cluster point on a test Kubernetes cluster with the pmm-ha chart. Write the results in the PR description.
  1. After `ALTER TABLE … DROP PARTITION`, the dropped parts are no longer `active` in `system.parts`, so the next pass doesn't count them.
  2. `SETTINGS max_partition_size_to_drop` on `DROP PARTITION` and `SETTINGS max_table_size_to_drop` on `TRUNCATE` are read per query: with the value 1 the statement is refused, with 0 it runs.
  3. `system.parts.partition` for a `toDate` key, and the default of `max_partitions_per_insert_block`.
  4. On the cluster, as PMM's ClickHouse user: `clusterAllReplicas` with `skip_unavailable_shards = 1` returns the rows of the reachable replicas while one ClickHouse pod is scaled down, and is allowed under the chart's hardening (`remote_url_allow_hosts`, `charts/pmm-ha/templates/clickhouse-cluster.yaml:169-182`). A `DROP PARTITION` and a `TRUNCATE` on one replica reach the others. With one ClickHouse pod down, record what a `DROP PARTITION` in the `Replicated` database does within the cleaner's 10 s statement timeout: DDL there waits up to `distributed_ddl_task_timeout` for every replica, so a drop may still be queued when the call times out; if so, the cleaner counts a drop as done only once its partition is gone from `system.parts`, and doesn't queue it again meanwhile.

  If point 1 or 2 fails, tell the roadmap owner: D69 changes. If point 4 fails, the cleaner opens one connection per host in `PMM_CLICKHOUSE_NODES` instead, as qan-api2's `openNodes` does (`qan-api2/pmmdb.go:60-80`), and skips a host that doesn't answer.
- [ ] **Step 2: Write the failing table test.**
  ```go
  func TestPlanCleanup(t *testing.T) {
      today := time.Date(2026, 10, 10, 0, 0, 0, 0, time.UTC)
      day := func(d int) time.Time { return today.AddDate(0, 0, -d) }
      gb := uint64(1 << 30)
      logs := func(id string, d int, bytes uint64) Partition { return Partition{Table: "logs", Signal: SignalLogs, ID: id, Day: day(d), Bytes: bytes} }
      traces := func(id string, d int, bytes uint64) Partition { return Partition{Table: "traces", Signal: SignalTraces, ID: id, Day: day(d), Bytes: bytes} }
      base := CleanupInput{LogsRetentionDays: 7, TracesRetentionDays: 7, MaxDiskGB: 10, Today: today}
      with := func(f func(*CleanupInput)) CleanupInput { in := base; f(&in); return in }

      for name, tc := range map[string]struct {
          in   CleanupInput
          drop []string
          over bool
      }{
          "within retention and under the cap drops nothing": {
              in: with(func(in *CleanupInput) { in.Partitions = []Partition{logs("d6", 6, 4*gb), logs("today", 0, 4*gb)} }),
          },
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
                  in.Partitions = []Partition{logs("l", 5, 1), traces("t", 5, 1)}
              }),
              drop: []string{"t"},
          },
          "tomorrow's partition stays, a later one is dropped": {
              in: with(func(in *CleanupInput) {
                  in.Partitions = []Partition{logs("tomorrow", -1, 1), logs("later", -2, 1)}
              }),
              drop: []string{"later"},
          },
          "the cap counts what retention left": {
              in: with(func(in *CleanupInput) {
                  in.LogsRetentionDays = 3
                  in.Partitions = []Partition{logs("d5", 5, 8*gb), logs("d2", 2, 4*gb), logs("today", 0, 4*gb)}
              }),
              drop: []string{"d5"},
          },
          "the cap drops the oldest first and stops under it": {
              in: with(func(in *CleanupInput) {
                  in.Partitions = []Partition{logs("d4", 4, 6*gb), logs("d2", 2, 6*gb), logs("today", 0, 1*gb)}
              }),
              drop: []string{"d4"},
          },
          "the cap drops yesterday when it must": {
              in:   with(func(in *CleanupInput) { in.Partitions = []Partition{logs("d1", 1, 6*gb), logs("today", 0, 6*gb)} }),
              drop: []string{"d1"},
          },
          "on the same day the larger partition goes first, across tables": {
              in: with(func(in *CleanupInput) {
                  in.Partitions = []Partition{logs("l3", 3, 2*gb), traces("t3", 3, 9*gb), logs("today", 0, 1*gb)}
              }),
              drop: []string{"t3"},
          },
          "the cap keeps today's and tomorrow's partitions and alerts": {
              in: with(func(in *CleanupInput) {
                  in.Partitions = []Partition{logs("d1", 1, 3*gb), logs("today", 0, 8*gb), logs("tomorrow", -1, 3*gb)}
              }),
              drop: []string{"d1"},
              over: true,
          },
          "today alone over the cap alerts and drops nothing": {
              in:   with(func(in *CleanupInput) { in.Partitions = []Partition{logs("today", 0, 12*gb)} }),
              over: true,
          },
      } {
          t.Run(name, func(t *testing.T) {
              p := PlanCleanup(tc.in)
              var ids []string
              for _, d := range p.Drop {
                  ids = append(ids, d.ID)
              }
              assert.Equal(t, tc.drop, ids)
              assert.Equal(t, tc.over, p.OverCap)
          })
      }
  }
  ```
  In "the cap counts what retention left" retention drops `d5`, which leaves 8 GB, under the cap of 10, so `d2` stays. In "oldest first" dropping `d4` leaves 7 GB, so `d2` stays. In "yesterday" 12 GB are over the cap and `d1` is the only partition before today. In "larger first" `l3` and `t3` are both 3 days old; dropping the 9 GB `t3` leaves 3 GB, so `l3` stays. In "keeps today's and tomorrow's" dropping `d1` leaves 11 GB: the plan alerts and stops; without the rule that spares today, the cap would drop today's 8 GB next, the oldest left. In "today alone" nothing is dated before today, so nothing is dropped and the plan alerts.

  In `cleaner_test.go`, with `go-sqlmock` for both databases:
  - `TestCleanerDropsWithSizeLimitOff`: one partition past retention; the only write statement is exactly `ALTER TABLE otel.logs DROP PARTITION ID '20261001' SETTINGS max_partition_size_to_drop = 0`, and `pmm_managed_otel_dropped_partitions_total{reason="retention"}` is 1.
  - `TestCleanerUsesLargestReplicaSize`: a cluster name is set; the parts query reads through `clusterAllReplicas('pmmdb', system.parts)` with `skip_unavailable_shards = 1`; `SELECT today()` returns 2026-10-10; with `max_disk_gb` 10, two hosts report partition `20261009` at 4 GB and 12 GB and today's at 1 GB. The cleaner takes 12 GB, drops `20261009`, and counts it under `reason="cap"`. `system.clusters` lists three replicas, so `pmm_managed_otel_cleaner_unreachable_replicas` is 1.
  - `TestCleanerNeverTouchesOtherTables`: the parts query binds exactly `dataTables`; a partition with the id `all` is ignored; no statement names another database or `otel_schema_migrations`.
  - `TestCleanerReportsOverCap`: a pass whose only partition is today's, at 12 GB with `max_disk_gb` 10, drops nothing and sets `pmm_managed_otel_over_cap` to 1, read with `testutil.ToFloat64` as `managed/services/alerting/threshold_metrics_test.go:151` reads a gauge; when `Run` returns, the gauge is 0.

  In `contract_test.go`, `TestContractCleaner`, on the real ClickHouse with sqlmock for PostgreSQL: insert rows into three daily partitions of a `NewContractDB` database, run one cleaner pass with a retention of 1 day, and assert the two old partitions are gone and today's is left. Then run `Purge` and assert the table is empty.
- [ ] **Step 3: Run them.** `cd managed && go test ./services/otel/ -run 'PlanCleanup|Cleaner'`. Expected: FAIL.
- [ ] **Step 4: Implement** `PlanCleanup` and the `Cleaner` (queries, drops, metrics), and register the leader service.
- [ ] **Step 5: Run them again.** Same command, then `make prepare-pr`, then the contract workflow. Expected: PASS.
- [ ] **Step 6: Commit.**
  ```bash
  git add managed/services/otel managed/cmd/pmm-managed/main.go
  git commit -s -m "PMM-15571 Enforce OTEL retention and size cap"
  ```

### Task 11: pmm-ha chart (percona/percona-helm-charts)

**Files** (in percona/percona-helm-charts, on branch `PMM-15594-otel-ha`; the chart is 1.10.0 at `ab0566a`, and line numbers refer to it):
- Create:
  - `charts/pmm-ha/templates/clickhouse-otel-secret.yaml`
  - `charts/pmm-ha/tests/otel_test.yaml`
- Modify:
  - `charts/pmm-ha/values.yaml`: `otel.logsRetentionDays` and `otel.maxDiskGB`, with no defaults (D67); `otel.diskPauseEnabled` is not a chart value (D84: the switch is in Settings); `otel.enabled` with no default, and `clickhouse.otel.writer` / `clickhouse.otel.reader`, each with `user` and `password`, like `clickhouse.datasource`. Extend the `offlineRender` description (:344-378).
  - `charts/pmm-ha/templates/_helpers.tpl`: user and password helpers that copy `pmm.clickhouse.datasourceUser` and `pmm.clickhouse.datasourcePassword`; the two password files in `pmm.passwordFiles.keys` (:1434-1448) when `offlineRender.enabled` and `otel.enabled: true`; range checks of the two `otel.*` settings; and checks in `pmm.offlineRender.validate` (:148-159).
  - `charts/pmm-ha/templates/clickhouse-cluster.yaml`: a `users.d/pmm-otel-users.xml` drop-in next to the data source user's (:117-150), the two user-name checks (:8-12), a check that fails the render with `pmmEnv.PMM_CLICKHOUSE_OTEL_DATABASE must differ from pmmEnv.PMM_CLICKHOUSE_DATABASE ('<name>')` when the two names are equal, defaults `otel` and `pmm` included (D76), the shards check (:13-16), and the ClickHouse container's `env` (:227-235).
  - `charts/pmm-ha/templates/statefulset.yaml`: `PMM_ENABLE_OTEL`, the `PMM_OTEL_*` settings and the `PMM_CLICKHOUSE_OTEL_*` entries next to the data source ones (:352-377), the two `_FILE` variables next to the others (:228-244), and the password files: in the projected `pmm-secrets` volume (:586-620) with `secret.usePasswordFiles`, otherwise a volume of the chart-managed secret mounted at `/etc/pmm-otel`.
  - `charts/pmm-ha/templates/_helpers.tpl`: `PMM_CLICKHOUSE_OTEL_DATABASE`, default `otel`, in the backup job's env next to `PMM_CLICKHOUSE_DATABASE` (:968-969 at `ab0566a`).
  - `charts/pmm-ha/files/pmm-backup.sh` and `charts/pmm-ha/tests/pmm-backup-unit.sh`: `ch_one_pmm` (:4020) takes the database name, and `restore_clickhouse` runs it for `CH_DB` and for `CH_OTEL_DB="${PMM_CLICKHOUSE_OTEL_DATABASE:-otel}"`, each with its own UUID, before `clickhouse-backup restore --rm`. Without that, the backup's `otel` is restored without the one-UUID guard that keeps replicas from splitting (PMM-15785), and restoring a backup is the only way back from an upgrade (ADR-28). A backup made before OTEL has no `otel` tables, so the database comes back empty and qan-api2's chain migrates it again. The dry-run line and the usage text name both databases.
  - `charts/pmm-ha/files/pmm-backup.sh`: the `/srv` archive (:2844-2857) leaves out `/srv/otelcol`, the server collector's live queue files: restoring them would replay records the backup's ClickHouse already holds, or bring back a torn file. The ClickHouse backup itself has no table filter (:2487), so it includes `otel`; the README says it grows by up to `otel.maxDiskGB`.
  - `charts/pmm-ha/ci/ci-values-otel.yaml`: values for the HA test job with OTEL on, since `ci/ci-values.yaml` gives PMM 1Gi of memory and 5Gi of `/srv` and ClickHouse 1Gi and 5Gi: PMM 2Gi and 10Gi, ClickHouse 4Gi and 10Gi, and `otel.maxDiskGB: 2`. With the default 1Gi, `otel_reader`'s 1 GiB per-user memory limit (D65, D95) would be all of ClickHouse's.
  - `charts/pmm-ha/README.md` and `Chart.yaml` (version bump).

**Interfaces:**
- Consumes the env names from the roadmap's Shared contract and Task 2's catalog. PMM Server gets the two passwords exactly as it gets the data source password, so it never sees one credential both as a value and as a file, which `pmm-managed-init secrets` refuses at start (`managed/utils/secrets/secrets.go:369-371`):
  - **Without `offlineRender`**, always as files: the two password keys of the chart-managed secret `<fullname>-clickhouse-otel`, in the projected `pmm-secrets` volume with `secret.usePasswordFiles` and otherwise in a secret volume at `/etc/pmm-otel`, each named by its `PMM_CLICKHOUSE_OTEL_*_PASSWORD_FILE` variable, as the chart names every other credential file (`statefulset.yaml:228-244`). PMM reads no `PMM_SECRETS_DIR` here: the chart doesn't set it. A file path isn't a secret, so a 3.13.0 image that logs the unknown `_FILE` variables leaks nothing, and no image check is needed.
  - **With `offlineRender` and `secret.usePasswordFiles`**, the same, from `secret.name`'s two keys through `pmm.passwordFiles.keys`, rendered only with `otel.enabled: true`: the projected items aren't optional, so without that condition an install that hasn't added the keys couldn't start its pods.
  - **With `offlineRender` and without `secret.usePasswordFiles`**, as the value variables `PMM_CLICKHOUSE_OTEL_*_PASSWORD`, which the existing `envFrom` of `secret.name` (`statefulset.yaml:190-193`) already passes; the chart adds no entry of its own. An image older than 3.14.0 logs an unknown variable with its value (`managed/utils/envvars/parser.go:370`), so the README orders the steps: upgrade the image to 3.14.0 or newer, add the two keys to `secret.name`, then set `otel.enabled: true`, which also adds the keys to the ClickHouse container's `env` and so rolls ClickHouse.
- Produces:
  - **The ClickHouse users**, in one drop-in: `otel_writer` and `otel_reader` (names from values, checked with `pmm.clickhouse.validateIdentifier` and against the other users, :8-12), the two profiles of Task 2, networks from `clickhouse.users.networks.ip`, and the grants of Task 2 per table, `INSERT` and `SELECT` on `` `<db>`.`logs` `` (D64). `<db>` is `pmmEnv.PMM_CLICKHOUSE_OTEL_DATABASE`, default `otel`, checked with `pmm.clickhouse.validateIdentifier`.
  - **Without `offlineRender`:** the drop-in is always rendered, so OTEL is on after the upgrade with no chart change (D80). The passwords follow the data source password exactly: the value if set, else the one in the chart-managed secret `<fullname>-clickhouse-otel` read back with `lookup`, else `randAlphaNum 32` memoised on `.Values`. The secret holds the four `PMM_CLICKHOUSE_OTEL_*` keys; the drop-in holds the SHA-256 of each password; PMM Server takes the user names from it as variables and the passwords as files, as above.
  - **With `offlineRender.enabled`:** the chart never calls `lookup` and renders no Secret, so nothing may be generated: a new hash on every Argo CD sync would lock the collector out. The drop-in, the ClickHouse container's `env` and PMM Server's entries are rendered only when `otel.enabled` is `true`. The passwords are then the keys `PMM_CLICKHOUSE_OTEL_WRITER_PASSWORD` and `PMM_CLICKHOUSE_OTEL_READER_PASSWORD` of `secret.name`; the drop-in reads them with `<password from_env="…"/>`, as the data source user does (:131-134); PMM Server gets the same two keys as above, and the user names come from values. A password in values is refused. Without `otel.enabled: true` the users don't exist; Settings refuses to turn OTEL on while PMM Server has no OTEL passwords of its own (Task 6b, D76), and otherwise `GET /v1/otel/status` says the writer can't insert (Task 9).
  - **`PMM_ENABLE_OTEL`:** rendered only when `otel.enabled` is set, as `"true"` or `"false"`. With no value the chart renders nothing, and D80's seed decides: on, or off when PMM Server has no OTEL passwords (D86), which is the case with `offlineRender.enabled` until they are added. This (D87) replaces rendering `"false"` for offline render, which would lock the setting.
  - **Settings** (D67): `otel.logsRetentionDays` and `otel.maxDiskGB` render `PMM_OTEL_LOGS_RETENTION_DAYS` and `PMM_OTEL_MAX_DISK_GB` when set. The render checks the API's ranges (1–365, ≥ 1): `pmm-managed-init` would refuse an out-of-range value at start and every PMM pod would crash-loop. HA refuses retention changes at runtime and drives retention from the chart (`_helpers.tpl:1216-1241`, `managed/services/server/server.go:590-610`), so these are how a GitOps install sets them. When `clickhouse.storage.size` is in `Gi`, the render fails if `otel.maxDiskGB` is above 80 % of that size, the PVC alert the chart documents (`docs/SIZING.md:180`): `max_disk_gb` applies on each ClickHouse replica, each replica has one such volume, and nothing else stops log ingest when it fills (D69).
  - **Shards:** the render fails when `otel.enabled` is `true` and `clickhouse.cluster.shards` is above 1, as it does for backups (:13-16): `logs` is not a distributed table, so each shard would hold a part of the logs.

- [ ] **Step 1: Write the failing tests** (`charts/pmm-ha/tests/otel_test.yaml`, helm-unittest, in the style of `tests/clickhouse-user_test.yaml` and `tests/offline-render_test.yaml`):
  - default values: no `PMM_ENABLE_OTEL` and no `PMM_OTEL_*` in the StatefulSet; the drop-in has both users with `password_sha256_hex` and the grants on `` `otel`.`logs` ``; the secret `<fullname>-clickhouse-otel` has four keys; the StatefulSet reads the two user names from it, mounts its two password keys at `/etc/pmm-otel`, sets the two `_FILE` variables to those files, and has no `PMM_CLICKHOUSE_OTEL_*_PASSWORD` variable;
  - `image.tag: 3-dev-latest` and `image.tag: 3.13.0`: the same entries as with the default tag;
  - `secret.usePasswordFiles: true`: the projected `pmm-secrets` volume has `clickhouse-otel-writer-password` and `clickhouse-otel-reader-password` from the chart-managed secret, the two `_FILE` variables point there, and there is no `/etc/pmm-otel` mount;
  - `offlineRender.enabled` and `secret.usePasswordFiles: true` without `otel.enabled`: the projected volume has no OTEL item;
  - `otel.logsRetentionDays: 400` and `otel.maxDiskGB: 0` each fail the render;
  - an existing `<fullname>-clickhouse-otel` secret (through `kubernetesProvider`): the drop-in's hash is the SHA-256 of the stored password;
  - `otel.enabled: false` renders `PMM_ENABLE_OTEL` as `"false"`, and `true` as `"true"`;
  - `pmmEnv.PMM_CLICKHOUSE_OTEL_DATABASE: logs2` puts `` `logs2`.`logs` `` in both grants; `a;b` fails the render; `pmm` fails it with the message above, and so does `qan` with `pmmEnv.PMM_CLICKHOUSE_DATABASE: qan`;
  - `offlineRender.enabled` without `otel.enabled`: no OTEL drop-in, no `PMM_CLICKHOUSE_OTEL_*` entry anywhere, no chart-managed OTEL secret, and no `PMM_ENABLE_OTEL` (D87);
  - `offlineRender.enabled` with `otel.enabled: true`: no chart-managed secret; the drop-in uses `from_env` for both users; the ClickHouse container has both variables from `secret.name`; the StatefulSet takes the user names from values and no password entry of its own (the `envFrom` of `secret.name` carries them); with `secret.usePasswordFiles: true` as well, the projected volume has the two files from `secret.name`'s keys and the two `_FILE` variables point at them;
  - `offlineRender.enabled` with `clickhouse.otel.writer.password` set fails the render;
  - `otel.enabled: true` with `clickhouse.cluster.shards: 2` fails the render.
  - `otel.maxDiskGB: 30` renders `PMM_OTEL_MAX_DISK_GB` as `"30"`; with `clickhouse.storage.size: 20Gi` it fails the render; without `otel.logsRetentionDays` there is no `PMM_OTEL_LOGS_RETENTION_DAYS`.
  - In `tests/pmm-backup-unit.sh`, next to the `ch_one_pmm` cases (:3971-3989): a restore drops and creates both `pmm` and `otel` on each of three pods, with one UUID per database and different UUIDs for the two; `PMM_CLICKHOUSE_OTEL_DATABASE=logs2` recreates `logs2` and never `otel`.
- [ ] **Step 2: Run them.** `helm unittest charts/pmm-ha -f 'tests/otel_test.yaml'` and `bash charts/pmm-ha/tests/pmm-backup-unit.sh`. Expected: FAIL.
- [ ] **Step 3: Implement** the values, the helpers, the secret, the drop-in, the env entries, the checks and the restore of both databases. In the README:
  - OTEL needs `clickhouse.cluster.shards: 1`;
  - size `otel.maxDiskGB` to the ClickHouse volume (`clickhouse.storage.size`, 50Gi by default, which also holds Query Analytics and ClickHouse's own `system.*_log` tables), below the chart's 80 % disk alert: it applies on each replica, and log ingest pauses when the volume is 80% full (D84). Set the OTEL settings through the chart, because they are locked in the UI once set;
  - with `offlineRender.enabled`: upgrade the image to 3.14.0 or newer, then add the two keys to the secret, then set `otel.enabled: true`. Without `secret.usePasswordFiles` every key of the secret reaches PMM Server as a variable, and an older image logs it with its value; and the keys must exist before ClickHouse rolls;
  - the new secret, in the table of chart-managed secrets.
  - each PMM pod keeps its own server queue on its `/srv`; scaling `replicas` down or losing a pod's PVC loses what that pod's queue still held, and its node, collector and log-source rows stay until removed;
  - which logs pmm-ha collects: each PMM pod's own files in `/srv/logs`, through its pmm-agent; not ClickHouse's, which go to an emptyDir in the ClickHouse pod (`templates/clickhouse-cluster.yaml:237-241`), and not PMM's PostgreSQL's, which runs under its operator; the pmm-client StatefulSet monitors remote services only, which get no log source.
- [ ] **Step 4: Run them again, then `helm lint charts/pmm-ha` and the whole suite (`helm unittest charts/pmm-ha`).** Expected: PASS and a clean lint.
- [ ] **Step 5: Commit.**
  ```bash
  git add charts/pmm-ha
  git commit -s -m "PMM-15594 Add OTEL users and settings to pmm-ha"
  ```
  The HA failover AC ("deleting the leader during ingest leaves no gap") is tested by QA in PMM-15578, with plan 02's disk queue in place. Run the chart's HA test job (`pmm3-ha-tests`) on the branch with `ci/ci-values-otel.yaml` before the PR is marked ready.

### Task 12: User docs and release note

**Files** (in percona/pmm, following `documentation/AGENTS.md`):
- Create: the first page of the "Logs & traces (OpenTelemetry)" section the roadmap names, marked Technical Preview, and its entry in `documentation/mkdocs-base.yml` `nav`. Plans 02, 04 and 08 add their pages to the same section.
- Modify:
  - `documentation/docs/admin/security/credentials_as_files.md` (the table at :20-28): the two credentials of Task 2.
  - `documentation/docs/install-pmm/install-pmm-server/deployment-options/docker/env_var.md`: `PMM_ENABLE_OTEL`, `PMM_CLICKHOUSE_OTEL_DATABASE`, and the user and password variables.
  - `documentation/docs/reference/third-party/clickhouse.md` (:100-116): the XML example of the `grafana` user gets `<grants><query>GRANT SELECT ON pmm.*</query></grants>`, as the built-in user has (`build/ansible/roles/clickhouse/files/default-users.xml`); without a grant list a ClickHouse user has every privilege, and the Grafana datasource would let every org member read `otel.*`. The page says to grant that user nothing on the OTEL database (D57, ADR-23). For two PMM Servers that share one ClickHouse (D46), each sets its own database and its own `PMM_CLICKHOUSE_OTEL_*_USER` names: with the default names, one server's reader would also read the other's logs (D64).
  - `documentation/api/`: the status and purge endpoints, and the `otel` block of the settings (PR template checkbox).
  - `documentation/docs/release-notes/next.md`: one entry per ticket under `## 📈 Improvements`.

Each part goes into the PR of the task it documents (D36).

- [ ] **Step 1: Write the section page.** It covers what plan 01 ships:
  - what the Technical Preview is, and how to turn it on and off: Settings, `PMM_ENABLE_OTEL`, the Helm value `otel.enabled`;
  - the default: on for new installs and after upgrade (D80), off on an external ClickHouse without OTEL passwords (D86), and PMM Server's own logs, the internal PostgreSQL log included, are collected from the start (D82);
  - retention and the size cap (D69): the cap drops the oldest days first, never today's, so a flood can evict older days down to today; when today's logs alone exceed it, an alert fires and ingest goes on. The cap is 100 GB by default (D83). Ingest pauses when the volume is 80% full, unless that switch is turned off (D84). Size `max_disk_gb` to the volume and leave room for the rest of it, which in pmm-ha includes ClickHouse's own `system.*_log` tables (`docs/SIZING.md` in the chart). Purge deletes what is stored, not what is still queued;
  - delivery is at least once: nothing is lost across restarts and while ClickHouse is unreachable for less than the queues hold, and a retry can store a line twice (D31, D41). If D41's fallback applied, say what a hard kill can lose. The server collector retries without a time limit (D70): a batch ClickHouse rejects, for a missing grant or a schema qan-api2 hasn't migrated yet, is retried until the cause is fixed, and the "queue full" alert and the status's refused inserts show it. After an upgrade, inserts can fail until qan-api2 has migrated, and then go through. To give such a batch up, turn OTEL off and delete `/srv/otelcol/server-queue` on each PMM Server or pod, which loses everything still queued there;
  - a record whose time is more than a day ahead is stored at the time PMM Server received it, one older than the retention is dropped and counted, and a line with no time of its own is stored at the time the node read it (D55);
  - redaction is best-effort: what it masks and what it doesn't, from Task 8's corpus;
  - external ClickHouse: the database and the two users to create, their grants and the writer's `max_partitions_per_insert_block`, `PMM_CLICKHOUSE_OTEL_DATABASE` for two PMM Servers on one ClickHouse, and what `GET /v1/otel/status` shows when one is missing; both OTEL passwords must be set, or OTEL can't be turned on, and the OTEL database must not be the QAN database (D76);
  - the built-in ClickHouse takes only the default OTEL passwords: setting one stops the container at start (D76);
  - `/otlp/` accepts OpenTelemetry data from Admin credentials. This replaces the statement in the 3.8.0 and 3.8.1 release notes that PMM accepts no inbound OpenTelemetry traffic (F18);
  - downgrade: not supported; an older server doesn't know the collector's agent row, which every install gets (ADR-29): it fails to send state to that pmm-agent and can't list it (`managed/services/agents/state.go:418-419`, `managed/services/converters.go:659-660`). As for any PMM release, going back means restoring a backup made before the upgrade (`documentation/docs/pmm-upgrade/upgrade_docker.md:8`).
- [ ] **Step 2: Update the other pages and write the release-note entries**, each linking to the section page.
- [ ] **Step 3: Build and read it.** `make doc-build-preview`, and read every changed page in the browser. CI runs `linkspector` on the PR.
- [ ] **Step 4: Commit**, in each task's PR:
  ```bash
  git add documentation
  git commit -s -m "PMM-15571 Document the OTEL server receiver"
  ```

# OTel 02: Node Collector, Log Sources and Parser Presets Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

> Re-checked against percona/pmm `main` at `95edead5cd` (2026-12-11). Line numbers in references that the re-check didn't touch may still be off.

**Goal:** Every pmm-agent runs at most one OpenTelemetry Collector, so a node with one pmm-agent has one. The collector runs under pmm-agent's own user (D35, ADR-26). It ships the node's log sources to PMM Server through a disk-backed queue, tags each record with PMM identity, and survives restarts and server outages without losing lines. PMM Server's own logs flow through the same path.

**Architecture:**
- pmm-managed stores log sources and parser presets in PostgreSQL. It builds a typed `OtelCollectorParams` for each collector and sends it in `SetStateRequest`.
- pmm-agent turns those params into collector YAML (typed structs, no templates). It trusts the server for neither paths nor operators: it checks every path against its local allow-list and every operator chain against the operator rules (D39). It runs the binary under its own user, and reports a status for each source.
- pmm-agent's supervisor compares the rendered config, not only the server's parameters. A node-local change (a file that appears) restarts the collector only when the config it produces differs (D40).
- Built-in presets ship as embedded YAML and are upserted at startup.

**Tech Stack:** Go (pmm-managed, pmm-agent, pmm-admin), protobuf, reform/PostgreSQL, OpenTelemetry Collector (file_log, journald, otlp_http, file_storage), the stanza library (preset tests only, in a separate Go module).

**Spec:**
- [analysis](../spec.md): §3, §5 F1–F7, F9, F12, F14, §6.1, §6.2, §6.6, §6.7, decisions D10, D11, D13, D35, D36, D38–D41, D43, D47, D52, D54, D58, D71, D72, D73 and D77;
- PMM-15572, PMM-15574 (backend), PMM-15575, PMM-15577 (client), PMM-15593 (scrape);
- the [roadmap](00-roadmap.md) for the shared names.

**Depends on:** plan 01, Tasks 1–4 (binary, users, schema, settings) and Task 9 (the `api/otel/v1` domain exists). Tasks 8, 9 and 10b verify against `/otlp/`, so they also need plan 01, Tasks 5–7: the server collector, its supervisord program and the nginx location. From Task 1 this plan uses the OCB manifest, built with the `file` confmap provider only (D73), and the `.github/workflows/otelcol.yml` workflow that builds the binary.

## Global Constraints

The roadmap's **Shared contract** and **Global constraints** apply. In addition:

**From PMM-15572:**
- The collector process runs under pmm-agent's own user, as the exporters do (D35, ADR-26). PMM-15572 asks for "never as root"; D35 amends that, and the ticket is updated after approval.
- No OTLP port is open in this plan; the node traces receiver comes in plan 05.
- Every record carries `pmm.node_id`, `pmm.agent_id` and `pmm.log_source_id` (D43). Service-bound sources add `pmm.service_id` and `pmm.service_name`. App sources add `service.name`.
- A source bound to a service on another node is rejected.
- Checkpoints live in a persistent state dir, never in `paths.tempdir`. The collector's config, which holds the Basic credential, lives in `paths.tempdir`, which pmm-agent wipes at every start, never in the state dir (D77).
- The disk-backed sending queue is 1024 MiB by default.
- Config is deterministic, and is pushed only to agents whose params changed.
- Files that contain credentials are 0600.
- An older pmm-agent gets `FailedPrecondition` on add, and is never sent the type. The gate is `3.14.0-0` (D36): a 3.13.0 pmm-agent has no collector code and would ignore the type without a word (F4).

**From PMM-15574:**
- Built-ins are read-only. One can be cloned unless it uses `filter` or `router` (D54).
- Custom presets allow only known operator types. `EXPR(`, a call to `env` or `os_env_func`, and environment expansion (`${`) are rejected.
- Operators write only to `body` and `attributes`. No operator names a `resource` field or an `attributes["log.file.*"]` key, and there are no output operators (D39). Parsed content stays in the body and the log attributes.
- Every preset is validated with the bundled `otelcol validate`.
- Deleting a preset that is in use fails.
- A literal `{{` in a preset works.
- No credential can reach `otel.logs` through a preset.

**Node-side enforcement (D38–D40, D47):**
- The default allow-lists hold the database packages' log locations and units, not all of `/var/log`: the reader is root (ADR-26). The node's admin adds anything else in `pmm-agent.yaml`. A discovered path or unit gets no bypass (D47).
- pmm-agent re-checks every `operators_yaml` it receives. A source whose operators fail, or that the node's collector refuses, is dropped with a state and a reason, and the collector keeps running for the rest.
- A line from a file that resolves outside its source's own directories or the allow-list is dropped on the node (D71). The guard is pmm-agent's own `filter` operator, first in every file source, so no preset can change what it reads.
- No filesystem check runs while the supervisor's lock is held.
- With no accepted source the collector process doesn't run, and that is not a failed start. `COLLECTING` is reported only while the process is running.

**Tests with the real collector binary (D39):**
- They follow plan 01, Task 8: each is named `TestContract…` and is skipped when `PMM_OTEL_CONTRACT_BINARY` is unset, as in `agent.yml` and `managed.yml`.
- `.github/workflows/otelcol.yml` (plan 01, Task 1) builds the binary, runs them with `-run '^TestContract' -v` and fails on a `--- SKIP` line. Merge Gatekeeper waits for every check, so that job blocks the merge, and "Expected: PASS" for such a test means it is green.

**Docs (D36):** a task that changes what a user sees carries its docs and a `documentation/docs/release-notes/next.md` entry in the same PR. Docs publish from the release branch, so merging to `main` doesn't publish them.

## Review Focus

1. A symlink under an allowed prefix that points outside it (`/var/log/mysql/x -> /etc/shadow`): Task 6, `TestRenderRejectsSymlinkEscape`.
2. Globs, `..`, and a file that a glob or a rotation pattern matches after the check, such as a symlink created later: Task 6, `TestAllowListGlobsAndDotDot`, `TestRenderGuardRoots`, `TestContractGuardBlocksSymlinkEscape`.
3. Log lines of 64 KiB or more, or binary content, against `/otlp/`'s 4 MiB limit (D58): Task 6, `TestContractRequestsStayUnder4MiB`.
4. Two collectors created at once for one pmm-agent (two `pmm-admin add <db>` on a fresh node): Task 3b, `TestAddLogSourceConcurrentCreatesOneCollector`.
5. A log file rotated while the collector is down, which is best-effort and documented so: Task 6, `TestContractRotationWhileStopped`.
6. Operators from a server the node doesn't trust, or that only the node's collector refuses: Task 2, `TestCheckRejects`; Task 6, `TestRenderDropsSourceWithForbiddenOperators`, `TestRenderDropsSourceTheCollectorRejects`.
7. `${file:/etc/hostname}` or `${env:PATH}` in a path, an app name or an operator value: Task 6, `TestRenderEscapesEveryUserString`, `TestContractProviderSyntaxIsText`.
8. A node-local change with unchanged server parameters (a file that appears, a FIFO at an allowed path, nothing accepted), and a `SetState` that changes nothing: Tasks 7 and 7b.

---

### Task 1: The `OTEL_COLLECTOR` agent type in inventory

**Files:**
- Modify:
  - `api/inventory/v1/agents.proto`:
    - enum `AGENT_TYPE_OTEL_COLLECTOR = 22` (:16-39; 20 and 21 are the RTA MySQL and PostgreSQL agents);
    - message `OtelCollector`, following `NomadAgent` at :81-101;
    - `otel_collector = 22` in `ListAgentsResponse` (:848-870) and in the `GetAgentResponse` oneof (:879-903);
    - `otel_collector` in `ChangeAgentRequest/Response` (:969-1019), at the next free number at merge time (20 at `95edead5cd`), with `ChangeOtelCollectorParams { optional bool enable = 1; optional common.StringMap custom_labels = 2; }`;
    - no Add RPC: plan 02, Task 3b creates collectors.
  - `api/inventory/v1/agents.go` (sealed interface, :23-49)
  - `api/inventory/v1/types/agent_types.go` (:20-67)
  - `managed/models/agent_model.go` (:79-100, `OtelCollectorType`)
  - `managed/models/agent_helpers.go`: `AgentFilters.IgnoreOtelCollector`, next to `IgnoreNomad` (:265-266, applied at :325-329)
  - `managed/models/agentversion.go`: `PMMAgentMinVersionForOtelCollector`
  - `version/features.go`: `OtelCollectorSupportVersion`
  - `managed/models/database.go`: a migration with the next free number at merge time (`main`'s latest is 131 at `95edead5cd`), `CREATE UNIQUE INDEX agents_one_otel_collector_per_pmm_agent ON agents (pmm_agent_id) WHERE agent_type = 'otel-collector'`
  - `managed/services/converters.go` (:581-588)
  - `managed/services/inventory/grpc/agents_server.go` (:42-63 enum map, `ListAgents` :73-135, `GetAgent` :138-192, `ChangeAgent` :252-295)
  - `managed/services/inventory/agents.go` (`ChangeOtelCollector`, following `ChangeNomadAgent` :1780-1806)
  - the six places that list agents with `IgnoreNomad`: `managed/services/inventory/agents.go:115`, `managed/services/management/agent.go:70,116`, `managed/services/management/node.go:268`, `managed/services/management/service.go:276`, `managed/services/inventory/inventory_metrics.go:194`. Each also sets `IgnoreOtelCollector: !settings.IsOtelCollectorEnabled()`.
  - `managed/services/agents/state.go`: the same filter in `AgentFilters` (:243-248), and a `case models.OtelCollectorType` in `sendSetStateRequest` that sends nothing until Task 4 fills it. Without the case a collector row reaches the `default` branch (:418-420), which fails the pmm-agent's whole `SetStateRequest`.
  - `admin/commands/list.go` (:311, :558-572)
  - `admin/commands/inventory/list_agents.go` (:46,55,134-144,200,304)
  - `admin/commands/inventory/change_agent_otel_collector.go` (new, following `change_agent_nomad_agent.go`)
  - `managed/services/management/agent.go` (`agentToAPI` :141-247)
  - `api-tests/management/helpers.go` (`removeAllAgentsInList`, :138-168)
- Test:
  - `managed/services/converters_test.go`
  - `managed/models/agent_helpers_test.go` (`testdb`, because the unique index is migration behaviour)
  - `admin/commands/list_test.go`

**Interfaces:**
- Produces the version constants, both for `3.14.0-0` (D36):
  - `models.PMMAgentMinVersionForOtelCollector = version.Must(version.NewVersion("3.14.0-0"))`, a hashicorp `*version.Version` next to the other `PMMAgentMinVersionFor…` values, because `models.PMMAgentSupported` (`managed/models/agentversion.go:48`) takes that type (Task 3b);
  - `version.OtelCollectorSupportVersion`, the shared-contract `FeatureVersion`, for `state.go` (Task 4).
- Produces the shared-contract enum, message and model constant, and `func (s *AgentsService) ChangeOtelCollector(ctx context.Context, agentID string, p *inventoryv1.ChangeOtelCollectorParams) (*inventoryv1.ChangeAgentResponse, error)`.
- Produces `AgentFilters.IgnoreOtelCollector bool`. While OTEL is off, collector rows are hidden from inventory, the management lists, the inventory metrics and `SetStateRequest`, as Nomad agents are while Nomad is off: PMM Server's own collector row exists on every install (Task 8), and an Admin can turn OTEL off (D80).

- [ ] **Step 1: Write the failing tests.**
  - `TestToAPIAgentOtelCollector`: a `models.Agent{AgentType: models.OtelCollectorType, ...}` converts to `*inventoryv1.OtelCollector` with every field.
  - `TestOneOtelCollectorPerPMMAgent` (`testdb.Open`): creating a second `otel-collector` agent for the same `pmm_agent_id` returns a unique-violation error. A collector for another pmm-agent succeeds.
  - `TestFindAgentsIgnoreOtelCollector` (`testdb.Open`): with the filter set, `FindAgents` returns the pmm-agent's other agents and no `otel-collector`; without it, the collector is in the list.
  - `TestListShowsOtelCollector` in pmm-admin: the rendered list contains `otel_collector` and its status.
  - `TestSendSetStateSkipsOtelCollectorRow` in `managed/services/agents`: with OTEL on, a pmm-agent that has a `node_exporter` and an `otel-collector` row gets a request with the exporter only, and no error.
- [ ] **Step 2: Run them.** `make gen` (the protos fail first), then `go test ./managed/services/ ./managed/services/agents/ ./managed/models/ ./admin/commands/ -run 'OtelCollector'`. Expected: FAIL.
- [ ] **Step 3: Implement** every file listed above. `AgentTypeName` panics on an unknown type (`types/agent_types.go:70-77`), so register the name.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add api managed admin version api-tests/management/helpers.go
  git commit -s -m "PMM-15572 Add the OTEL collector agent type"
  ```

### Task 2: Built-in presets, the operator rules, the validator, and a preset test harness

> D99: CI checks each built-in preset against the operator table and the collector of its `min_agent_version`, not only the current ones. Keep each released version's table as test data; a built-in that uses a newer key with an older `min_agent_version` fails the test.

**Files:**
- Create:
  - `utils/logoperators/logoperators.go` and `logoperators_test.go`: the operator rules and the `$` escaping, shared by pmm-managed and pmm-agent
  - `managed/services/otel/presets/builtin/*.yml` for the generic presets `syslog`, `json`, `raw` and the hidden `journald` (`selectable: false`). Task 2b adds the database and server presets.
  - `managed/services/otel/presets/presets.go`
  - `managed/services/otel/presets/validate.go`
  - `managed/services/otel/presets/validate_test.go`
  - `managed/services/otel/presets/testdata/<name>/input.log`
  - `managed/services/otel/presets/testdata/<name>/expected.json`
  - `build/otelcol/presettest/go.mod`: a **separate module** that requires `github.com/open-telemetry/opentelemetry-collector-contrib/pkg/stanza` at the version in `build/otelcol/go.mod`, the module generated from the manifest (plan 01, Task 1)
  - `build/otelcol/presettest/main_test.go`
- Modify: `.github/workflows/otelcol.yml` (plan 01, Task 1):
  - add `utils/logoperators/**` to its path triggers (`managed/services/otel/**` is there already);
  - run `go test ./...` in `build/otelcol/presettest`, and check that its stanza version equals the one in `build/otelcol/go.mod`;
  - after the binary is built, run `go test -count=1 -v -run '^TestContract' ./managed/services/otel/presets/` with `PMM_OTEL_CONTRACT_BINARY` set to it, and fail on a `--- SKIP` line.

**Interfaces:**
- Produces:
  - File format:
    ```yaml
    name: mysql_error
    description: …
    min_agent_version: 3.14.0
    selectable: true
    operators: [ … ]
    ```
  - `type Preset struct { Name, Description, OperatorsYAML, MinAgentVersion string; Selectable bool }`
  - `func BuiltIn() ([]Preset, error)`, which reads the embed FS and checks each preset with `logoperators.Check(…, logoperators.Node)`, so a built-in that pmm-agent would refuse fails at load.
  - **The operator rules**, in `utils/logoperators` (D39):
    - `type Level int`, with `Custom` (what an admin may save) and `Node` (what pmm-agent accepts from the server).
    - `func Check(operatorsYAML string, level Level) error`:
      - the YAML parses as a non-empty list of maps, each with a `type`. An anchor, an alias, a merge key (`<<`) or an explicit tag is rejected, so `Check` and the collector can't read two different documents;
      - at `Custom`, `type` is one of `regex_parser`, `json_parser`, `csv_parser`, `key_value_parser`, `syslog_parser`, `time_parser`, `severity_parser`, `trace_parser`, `scope_name_parser`, `move`, `copy`, `remove`, `retain`, `flatten`, `add`, `recombine`, `noop`. `Node` adds `filter` and `router`, which only built-ins use. No output operator (`file_output`, `stdout`) is in either list, and neither is `container`: it writes resource attributes by default (`add_metadata_from_filepath`) and has its own `recombine` keyed on `log.file.path` (D61);
      - a table in the package lists, for each allowed type, the keys it may carry, and marks which hold a field and which hold an expression. A key that isn't in the table is rejected, so a field-typed key that a newer collector adds can't slip through. It has `location` on a `timestamp` block (pmm-managed sets it; plan 04, Task 5), `on_error` and `force_flush_period` (plan 04's presets), and no `source_identifier`, `max_log_size` or `max_batch_size` for `recombine`: the default identifier, `attributes["log.file.path"]`, keeps each file's lines apart, and pmm-agent sets the two caps (Task 6);
      - a field is `body`, `body.<key>`, `attributes.<key>` or `attributes["<key>"]`. Anything rooted elsewhere is rejected, which covers `resource` in every spelling (`resource.x`, `$resource.x`, `$$resource.x`), for reading as well as writing;
      - a field under `attributes["log.file.…"]` or `attributes.log.file.…` is rejected: `file_log` owns those keys;
      - any string containing `EXPR(` or `${`, or matching `\b(env|os_env_func)\s*\(`, is rejected, at both levels, and the error quotes the matched text. stanza exposes `os_env_func` in expressions as well as `env`, and `env ("X")` with a space calls it too. An expression-typed key (`is_first_entry`, `if`, a `filter` or `router` `expr`) holds a bare expression and needs none of them;
      - errors name the operator index and the offending value.
    - `func EscapeDollars(s string) string`, which replaces every `$` with `$$`. Task 6 applies it to every user string in the node config, and the validator below to its temp config.
  - `func CheckCustom(operatorsYAML string) error` in `presets`: `logoperators.Check(operatorsYAML, logoperators.Custom)`.
  - `type Validator interface { Validate(ctx context.Context, operatorsYAML string) error }`
  - `func NewValidator(otelcolPath string) Validator`. It writes a temp config, mode 0600, with one `file_log` receiver carrying the operators and an `otlp_http` exporter to `http://127.0.0.1:1`. Every scalar goes through `EscapeDollars` first. It runs `otelcol validate --config=<tmp>` with an empty environment and a 10 s timeout, and returns the collector's message on failure.
- Built-in fixes from PMM-15574 (applied in Task 2b):
  - `mysql_error` parses `log_timestamps=SYSTEM` offsets (`2026-10-10T12:00:00.123456+02:00`) as well as `Z`, and the MySQL 5.7 line format as well as the 8.x one.
  - `postgres` cuts the timestamp without its zone abbreviation and parses it with a layout that has no zone. An abbreviation is ambiguous, so the preset never parses one. The zone comes from a `location` that pmm-managed sets on the operators it sends (plan 04, Task 5); until a source has one, a line's time is read in the collector's own zone, which is UTC on PMM Server.
  - Both use `recombine` so that a multi-line entry (an InnoDB deadlock dump, a stack trace) becomes one record.
  - `nginx_error` drops lines in the access-log format: a built-in may use a `filter` expression, a custom preset may not.
  - Built-ins pass `Check` at the `Node` level, so they differ from custom presets only in `filter` and `router`. One that uses either can't be cloned (D54).

- [ ] **Step 0: Spike [I].** Nothing below about stanza or `otelcol validate` has been checked against the pinned version. Check it with the binary from plan 01, Task 1, and with stanza at the manifest's version, and record the results in the PR description:
  - the body of a record from the journald receiver, which the `journald` preset turns into a text body and a severity (Task 4 puts a database preset after it);
  - the operator types the pinned `file_log` receiver registers, and which of them write somewhere other than the record (`file`, `stdout`, any other output). Each one gets a row in `TestCheckRejects`;
  - the config keys of each allowed operator type, to fill the key table;
  - every spelling stanza accepts for a field (`resource`, `$resource`, `$$resource`, `$body`, `$attributes`, bracket and dot forms). Each spelling that isn't plain `body…` or `attributes…` gets a row in `TestCheckRejects`;
  - whether `retain`, `flatten` or `remove` can delete resource fields without naming them. If one can, drop it from both lists and say so in the PR;
  - whether `otelcol validate` builds the operators: feed it an invalid regex, an unknown operator type and a bad `time_parser` layout. If it accepts any of them, `Validate` instead starts the collector on the temp config with a file source on an empty temp file, waits for its start-up message or its exit, 10 s at most, and stops it; an early exit is the validation error.
- [ ] **Step 1: Write the failing tests.**
  ```go
  // utils/logoperators/logoperators_test.go
  func TestCheckRejects(t *testing.T) {
      for name, tc := range map[string]struct{ yaml, want string }{
          "unknown op":     {"- type: router\n", "operator 0: type 'router' is not allowed"},
          "file output":    {"- type: file\n  path: /tmp/x\n", "operator 0: type 'file' is not allowed"},
          "stdout output":  {"- type: stdout\n", "operator 0: type 'stdout' is not allowed"},
          "unknown key":    {"- type: add\n  field: body.x\n  value: y\n  write_to: z\n", "operator 0: key 'write_to' is not allowed for type 'add'"},
          "expr add":       {"- type: add\n  field: body.x\n  value: EXPR(body.y)\n", "operator 0: 'EXPR(' is not allowed in 'EXPR(body.y)'"},
          "env in expr":    {"- type: recombine\n  combine_field: body\n  is_first_entry: env(\"HOME\") == \"\"\n", "operator 0: 'env(' is not allowed in 'env(\"HOME\") == \"\"'"},
          "env with space": {"- type: recombine\n  combine_field: body\n  is_first_entry: env (\"HOME\") == \"\"\n", "operator 0: 'env (' is not allowed in 'env (\"HOME\") == \"\"'"},
          "os_env_func":    {"- type: recombine\n  combine_field: body\n  is_first_entry: os_env_func(\"HOME\") == \"\"\n", "operator 0: 'os_env_func(' is not allowed in 'os_env_func(\"HOME\") == \"\"'"},
          "env expansion":  {"- type: add\n  field: body.x\n  value: ${env:PMM_AGENT_SERVER_PASSWORD}\n", "operator 0: '${' is not allowed in '${env:PMM_AGENT_SERVER_PASSWORD}'"},
          "to resource":    {"- type: move\n  from: body.x\n  to: resource.x\n", "operator 0: field 'resource.x' must be under body or attributes"},
          "to $resource":   {"- type: move\n  from: body.x\n  to: $resource.x\n", "operator 0: field '$resource.x' must be under body or attributes"},
          "to $$resource":  {"- type: move\n  from: body.x\n  to: $$resource.x\n", "operator 0: field '$$resource.x' must be under body or attributes"},
          "from resource":  {"- type: copy\n  from: resource[\"pmm.node_id\"]\n  to: attributes.x\n", "operator 0: field 'resource[\"pmm.node_id\"]' must be under body or attributes"},
          "remove file key": {"- type: remove\n  field: attributes[\"log.file.path_resolved\"]\n", "operator 0: field 'attributes[\"log.file.path_resolved\"]' is set by pmm-agent"},
          "add file key":   {"- type: add\n  field: attributes[\"log.file.path\"]\n  value: x\n", "operator 0: field 'attributes[\"log.file.path\"]' is set by pmm-agent"},
          "nested field":   {"- type: regex_parser\n  regex: '(?P<t>.*)'\n  timestamp:\n    parse_from: resource.t\n    layout: '%Y'\n", "operator 0: field 'resource.t' must be under body or attributes"},
          "empty":          {"", "no operators"},
      } {
          t.Run(name, func(t *testing.T) { require.EqualError(t, Check(tc.yaml, Custom), tc.want) })
      }
  }

  func TestCheckNodeLevel(t *testing.T) {
      filter := "- type: filter\n  expr: 'body matches \"^GET \"'\n"
      require.NoError(t, Check(filter, Node))
      require.EqualError(t, Check(filter, Custom), "operator 0: type 'filter' is not allowed")
      require.EqualError(t, Check("- type: filter\n  expr: 'env(\"HOME\") != \"\"'\n", Node), "operator 0: 'env(' is not allowed in 'env(\"HOME\") != \"\"'")
      require.EqualError(t, Check("- type: filter\n  expr: 'os_env_func (\"HOME\") != \"\"'\n", Node), "operator 0: 'os_env_func (' is not allowed in 'os_env_func (\"HOME\") != \"\"'")
      require.NoError(t, Check("- type: filter\n  expr: 'body contains \"getenv(\"'\n", Node))
      require.EqualError(t, Check("- type: file\n  path: /tmp/x\n", Node), "operator 0: type 'file' is not allowed")
  }

  func TestCheckAcceptsLiteralBraces(t *testing.T) {
      require.NoError(t, Check("- type: add\n  field: body.x\n  value: '{{ .server_auth_b64 }}'\n", Custom))
  }

  func TestEscapeDollars(t *testing.T) {
      assert.Equal(t, "a$$b $${file:/etc/hostname} $$$$", EscapeDollars("a$b ${file:/etc/hostname} $$"))
  }

  // managed/services/otel/presets/validate_test.go
  func TestBuiltInsLoad(t *testing.T) {
      ps, err := BuiltIn()
      require.NoError(t, err)
      var names []string
      for _, p := range ps { names = append(names, p.Name) }
      assert.ElementsMatch(t, []string{"syslog", "json", "raw", "journald"}, names)
  }
  ```
  Add the rows the spike found, and these: an alias (`- &a\n  type: noop\n- *a\n`), a merge key and a tagged value (`type: !!str file`) each give "anchors, aliases, merge keys and tags are not allowed"; `source_identifier` on a `recombine` gives "operator 0: key 'source_identifier' is not allowed for type 'recombine'". In `validate_test.go`:
  - `TestValidatorEscapesDollar`: with the collector run replaced by a stub that reads the temp config, `Validate` of an operator whose value is `${file:/etc/hostname}` writes `$${file:/etc/hostname}`; with every `$$` removed, the temp config has no `$` left.
  - `TestContractValidator` (the real collector): a valid preset gives nil; an invalid regex (`(?P<x`), an unknown operator type and a bad `time_parser` layout each give an error that names the problem.

  In `build/otelcol/presettest/main_test.go`, `TestPresetsParseSamples`: for each `testdata/<name>/`, build a stanza pipeline from the preset's operators, feed `input.log` line by line, and compare `[]{timestamp(UTC RFC3339Nano), severity_text, body}` with `expected.json`. When a sample directory has a `time_zone` file, the harness first sets that IANA name as `location` on every `timestamp` block, the way pmm-managed does for a source with a zone (plan 04, Task 5) [I: stanza's `location` setting]. The harness runs with `TZ=America/New_York`, so a preset that depends on the host's zone fails. Write the samples from real logs. This task writes the syslog and JSON samples; Task 2b writes the rest:
  - MySQL 5.7, 8.0 and 8.4 error logs, the 8.x ones with both `log_timestamps` modes;
  - PostgreSQL 13–17 stderr logs with `log_timezone=Europe/Berlin` and a `time_zone` file that says so, with a `CET` and a `CEST` line;
  - nginx access and error logs;
  - the Grafana console format;
  - logrus text for pmm-managed, pmm-agent, qan-api2 and vmproxy;
  - ClickHouse server logs;
  - supervisord logs;
  - VictoriaMetrics and vmalert logs, a Nomad hclog sample, and `pmm-init.log` Ansible output with a failed task;
  - RFC 3164 and 5424 syslog;
  - JSON with `ts`/`level`/`msg` and `timestamp`/`severity`/`message`.

  Each multi-line sample asserts one record.
- [ ] **Step 2: Run them.** `go test ./utils/logoperators/`, `cd managed && go test ./services/otel/presets/` and `cd build/otelcol/presettest && go test ./...`. Expected: FAIL.
- [ ] **Step 3: Implement** the files: `logoperators.go`, `presets.go` (`//go:embed builtin/*.yml`), `validate.go`, the harness and the workflow steps. Start from the prototype's operator chains (`git show origin/tibi-holmes:managed/models/database.go`, migrations 127–129 and 134), and correct them until the samples pass and `Check` accepts them.
- [ ] **Step 4: Run them again.** Same commands. Expected: PASS, and the `otelcol.yml` job is green with `TestContractValidator` run, not skipped.
- [ ] **Step 5: Commit.**
  ```bash
  git add utils/logoperators managed/services/otel/presets build/otelcol/presettest .github/workflows/otelcol.yml
  git commit -s -m "PMM-15574 Add the preset format, validator and harness"
  ```

### Task 2b: The database and server presets

**Files:**
- Create:
  - `managed/services/otel/presets/builtin/*.yml` for `mysql_error`, `syslog_mysql_systemd`, `nginx_access`, `nginx_error`, `grafana`, `pmm_managed`, `pmm_agent`, `postgres`, `clickhouse_server`, `otel_collector`, `supervisord`, `victoriametrics`, `hclog` and `ansible`
  - `managed/services/otel/presets/testdata/<name>/input.log` and `expected.json` for each of them
- Modify: `managed/services/otel/presets/validate_test.go` (`TestBuiltInsLoad`)

**Interfaces:**
- Consumes the file format, `BuiltIn`, `logoperators.Check` and the harness (Task 2).
- Applies the built-in fixes from PMM-15574 listed in Task 2's Interfaces.
- `qan-api2.log` and `vmproxy.log` use `pmm_agent` (Task 8). If their samples don't parse under it, widen `pmm_agent` until they do; don't add a preset.

- [ ] **Step 1: Write the failing tests.** Extend `TestBuiltInsLoad` to Task 2's four presets plus this task's. Add the samples from Task 2's list that Task 2 didn't cover; each multi-line sample asserts one record.
- [ ] **Step 2: Run them.** `cd managed && go test ./services/otel/presets/` and `cd build/otelcol/presettest && go test ./...`. Expected: FAIL.
- [ ] **Step 3: Implement** the presets as in Task 2, Step 3, until the samples pass and `BuiltIn()` loads them.
- [ ] **Step 4: Run them again.** Same commands. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed/services/otel/presets
  git commit -s -m "PMM-15574 Add database and server log presets"
  ```

### Task 3: Table `log_parser_presets` and the preset RPCs

**Files:**
- Create:
  - `managed/models/log_parser_preset_model.go`
  - `managed/models/log_parser_preset_helpers.go`
  - its `_reform.go` file (generated by `make gen`)
  - `managed/services/otel/presets_grpc.go`
  - their tests
  - `api-tests/otel/presets_test.go`
- Modify:
  - `managed/models/database.go`: a migration with the next free number at merge time, after Task 1's, creating `log_parser_presets (id VARCHAR PRIMARY KEY, name VARCHAR NOT NULL UNIQUE, description TEXT NOT NULL, operators_yaml TEXT NOT NULL, built_in BOOLEAN NOT NULL, selectable BOOLEAN NOT NULL, min_agent_version VARCHAR NOT NULL, cloned_from VARCHAR NOT NULL, created_at TIMESTAMP NOT NULL, updated_at TIMESTAMP NOT NULL)`. No column has a `DEFAULT` (`managed/AGENTS.md`): reform writes every column.
  - `api/otel/v1/otel.proto`: the preset RPCs and `LogParserPreset` from the roadmap's Public API section. `cloneable` is true when `presets.CheckCustom` accepts the operators, so it is false for a built-in that uses `filter` or `router` (D54).
  - `managed/cmd/pmm-managed/main.go`: call `presets.BuiltIn()` at startup, convert each `presets.Preset` to `models.BuiltInPreset`, and upsert them through `models.SyncBuiltInPresets`.

**Interfaces:**
- Consumes `presets.BuiltIn`, `presets.CheckCustom` and the `presets.Validator` (Task 2).
- Produces:
  - `type BuiltInPreset struct { Name, Description, OperatorsYAML, MinAgentVersion string; Selectable bool }` in `models`, so `models` imports no service package.
  - `func SyncBuiltInPresets(q *reform.Querier, builtIns []BuiltInPreset) error`. It upserts each built-in by name. A custom preset with a clashing name is renamed to `<name>_custom`, and a warning is logged.
  - `func FindLogParserPresets(q *reform.Querier) ([]*LogParserPreset, error)`. Task 3b adds `UsageCount`.
  - `CreateLogParserPreset`, `ChangeLogParserPreset` and `RemoveLogParserPreset`:
    - change and remove of a built-in return `codes.FailedPrecondition` "built-in presets are read-only; clone it".
  - The add and change handlers call `CheckCustom`, then `Validator.Validate`, before any write, and return `InvalidArgument` with the check's message.

- [ ] **Step 1: Write the failing tests.**
  - `log_parser_preset_helpers_test.go` (`testdb.Open`):
    - `TestSyncBuiltInPresetsRenamesClash`: a custom `syslog` exists before sync; afterwards the custom one is `syslog_custom`, keeps its id, and the built-in `syslog` exists.
    - `TestChangeBuiltInFails`.
  - `presets_grpc_test.go`, with a mocked `Validator`: `TestAddPresetRejectsForbiddenOperator` sends an operator that writes to `resource.x`, gets `InvalidArgument` with `CheckCustom`'s message, and the `Validator` mock is never called. `TestListPresetsCloneable`: a built-in with a `filter` comes back with `cloneable` false, `syslog` with true.
- [ ] **Step 2: Run them.** `cd managed && go test ./models/ ./services/otel/ -run 'Preset'`. Expected: FAIL.
- [ ] **Step 3: Implement** the model, the migration, the helpers, the proto (then `make gen`), the handlers and the startup sync.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS. Then write the api-test against a Feature Build: the list contains every selectable built-in in `presets.BuiltIn()`; add, change and clone a custom preset; changing a built-in gets 400; invalid YAML, an invalid regex and a `file` operator each get 400 with a clear message; a Viewer gets 403.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/otel managed api-tests/otel
  git commit -s -m "PMM-15574 Add the parser presets API"
  ```

### Task 3b: Table `log_sources` and the log source RPCs

**Files:**
- Create:
  - `managed/models/log_source_model.go`
  - `managed/models/log_source_helpers.go`
  - its `_reform.go` file (generated by `make gen`)
  - `managed/services/otel/log_sources_grpc.go`
  - their tests
  - `api-tests/otel/log_sources_test.go`
- Modify:
  - `managed/models/database.go`: a migration with the next free number at merge time, after Task 3's, creating `log_sources` as described in analysis §6.2, with no column `DEFAULT`s.
    - `id` is `uuid.New().String()`, as agent ids are: pmm-agent refuses any other form (Task 6).
    - `units` and `custom_labels` are stored like `agents.custom_labels`.
    - `state` holds the proto enum name (`LOG_SOURCE_STATE_COLLECTING`, …), and `state_reason` the agent's text.
    - `discovery` is `""`, `mysql_error`, `mysql_slow`, `mysql_general`, `postgresql`, `mongodb` or `valkey`.
    - `time_zone VARCHAR NOT NULL` holds an IANA zone name: a discovered PostgreSQL log's, or the one an Admin set on any source (D62); empty otherwise. `time_zone_set_by_admin BOOLEAN NOT NULL` is true while an Admin's zone is in it, so rediscovery doesn't overwrite it (plan 04, Task 3). `AddLogSource` writes it; plan 04, Task 5 reads it, and so needs no `ALTER`.
  - `api/otel/v1/otel.proto`: the log source RPCs and messages from the roadmap's Public API section.

**Interfaces:**
- Consumes `models.OtelCollectorType` and `models.PMMAgentMinVersionForOtelCollector` (Task 1), and the preset table (Task 3).
- Produces:
  - `func EnsureOtelCollector(q *reform.Querier, pmmAgentID string) (*Agent, error)`, the only code that creates a collector row.
    - It locks the pmm-agent's row with `FindAgentByIDForUpdate` (`managed/models/agent_helpers.go:425-443`), then looks for that pmm-agent's `otel-collector` and returns it, or creates it with `CreateAgent`. A second transaction waits on the lock and then finds the first one's row, so both succeed. The partial unique index (Task 1) stays as the backstop.
    - The row has `pmm_agent_id`, `node_id` set to the pmm-agent's `runs_on_node_id`, and no `service_id` or `runs_on_node_id`: the check `node_id_or_service_id_for_non_pmm_agent` (`managed/models/database.go:314-315`) needs exactly one of node and service, and `MergeLabels` needs the node for the scrape labels (Task 9).
    - `ExporterOptions.PushMetrics` is false on every PMM Server node (`models.PMMServerNodeID`, or `Node.IsPMMServerNode` for an HA pod), and true on every other node, whose own vmagent scrapes the collector on loopback (Task 9). A server node's scrape config is `buildVMConfig`, which takes only agents without `push_metrics` (`managed/services/victoriametrics/victoriametrics.go:436`), as the node's own `node_exporter` is. So the rule can't follow whether the pmm-agent has a `vmagent` row: with an external VictoriaMetrics, as in pmm-ha (`PMM_VM_URL`), every server pod's pmm-agent has one (`managed/services/agents/registry.go:532-535`), and a collector with `push_metrics` there would be scraped by nothing.
  - `func UpsertLogSource(q *reform.Querier, p UpsertLogSourceParams) (*LogSource, bool, error)` (the bool means "created"), with `UpsertLogSourceParams{ PMMAgentID string; Kind string; Path string; Units []string; PresetName string; ServiceID string; AppName string; Discovery string; TimeZone *string; CustomLabels *map[string]string }`. A nil `CustomLabels` keeps the stored labels, and a nil `TimeZone` the stored zone.
    - It calls `EnsureOtelCollector`.
    - It rejects a `ServiceID` whose `node_id` differs from the pmm-agent's `runs_on_node_id` with `InvalidArgument` "service %s runs on node %s, not on this node".
    - It rejects an unknown preset with `NotFound` naming it.
    - It rejects `ServiceID` and `AppName` together with `InvalidArgument`, and a `TimeZone` that `time.LoadLocation` refuses with `InvalidArgument` naming it.
    - Adding the same `(collector, kind, path, units)` again updates the row, so the last preset wins.
    - On an existing row that has a `discovery`, a call with an empty `Discovery` changes only the preset and, when given, the custom labels and the time zone; `discovery` and `service_id` stay, and so does `time_zone` when the request leaves it unset; a zone sets it with `time_zone_set_by_admin` true, and an empty one clears it with the flag false, which lets discovery set it again, so an Admin's preset change doesn't turn a discovered source into a hand-added one. With a different owner such a call returns `AlreadyExists`.
  - `func RemoveLogSources(q *reform.Querier, f LogSourceFilters) (int, error)` and `func FindLogSources(q *reform.Querier, f LogSourceFilters) ([]*LogSource, error)`, with `LogSourceFilters{ID, NodeID, PMMAgentID, ServiceID, Path string}`. Plan 04, Task 3 makes the `RemoveLogSources` handler also delete a removed discovered source's collection request.
  - Removing a service deletes its sources through the foreign key.
  - `FindLogParserPresets` gains `UsageCount`, a `COUNT` over `log_sources`; removing a preset in use returns `FailedPrecondition` with the count.
  - **Preset changes** call `RequestStateUpdate` for each pmm-agent whose collector uses the preset (`SELECT DISTINCT pmm_agent_id …`), and for no other agent.
  - **gRPC:**
    - `LogSource.discovered` is true when the row's `discovery` is set; plan 03's UI reads it. On the wire enums are names (`LOG_SOURCE_KIND_FILE`).
    - `AddLogSource` is an upsert on `(collector, kind, path, units)`, as `UpsertLogSource` is. An absent `custom_labels` keeps the stored labels. The UI changes a preset by sending the row's `pmm_agent_id`, kind, path, units, owner and the new `preset_name`. An empty `preset_name` means `journald` for a journald source and `raw` for a file (roadmap, Default preset).
    - `AddLogSourceRequest` takes exactly one of `pmm_agent_id` and `node_id`. A `node_id` resolves through `FindPMMAgentsRunningOnNode` (`agent_helpers.go:548`), which returns a slice. With none, the request fails with `FailedPrecondition` "node %s has no pmm-agent". With more than one, it fails with `FailedPrecondition` "node %s has %d pmm-agents; pass pmm_agent_id": the collector belongs to a pmm-agent, not to a node.
    - The handlers call `models.PMMAgentSupported(q, pmmAgentID, "OpenTelemetry log collection", models.PMMAgentMinVersionForOtelCollector)` before any write, and map the result to `FailedPrecondition`.
    - After the transaction they call `state.RequestStateUpdate(ctx, pmmAgentID)` for that pmm-agent only.

- [ ] **Step 1: Write the failing tests.**
  - `log_source_helpers_test.go` (`testdb.Open`, because the tests cover foreign keys, unique and check constraints):
    - `TestUpsertLogSourceOwners`: a file source, a journald source, an app source and a service-bound source on one node give one collector agent, with 4 rows and the right owner columns. The collector row has the pmm-agent's node as `node_id`, a nil `service_id` and a nil `runs_on_node_id`.
    - `TestEnsureOtelCollectorPushMetrics`: true for a client node's pmm-agent; false for a PMM Server node's, with and without a `vmagent` row (an HA pod has one).
    - `TestUpsertLogSourceLastPresetWins`: the second call changes the preset; with nil `CustomLabels` the stored labels stay, and with an empty map they are cleared.
    - `TestUpsertLogSourceKeepsDiscovery`: a row with `discovery: "postgresql"`, a service and `time_zone: "Europe/Prague"` is upserted again with another preset and an empty `Discovery`, `ServiceID` and `TimeZone`. The preset changes; `discovery`, `service_id` and `time_zone` don't. The same call with an `AppName` returns `AlreadyExists`.
    - `TestUpsertLogSourceRejectsForeignService`, asserting that the error contains both node ids.
    - `TestUpsertLogSourceRejectsServiceAndApp`.
    - `TestRemoveServiceRemovesItsSources`.
    - `TestAddLogSourceConcurrentCreatesOneCollector`: two goroutines with `sync.WaitGroup.Go`, each in its own transaction, add different paths for one pmm-agent that has no collector. Both return nil, there is one collector row, and both sources carry its id. The test fails if either transaction returns an error.
    - `TestRemovePresetInUseFails` (in `log_parser_preset_helpers_test.go`).
  - `log_sources_grpc_test.go`:
    - `TestAddLogSourceTimeZone`: `time_zone: "Europe/Prague"` is stored and listed; `Mars/Base` is `InvalidArgument` naming it; on the same source, an unset one keeps the zone and an empty one clears it, discovered or not; `time_zone_set_by_admin` is true after a zone is set and false after it is cleared.
    - `TestAddLogSourceDefaultPreset`: an empty `preset_name` stores `journald` for a journald source and `raw` for a file; `no_such_preset` is `NotFound` naming it.
    - `TestAddLogSourceRejectsOldAgent`: a pmm-agent at 3.13.0, the newest version that must be refused, gets `FailedPrecondition` with `AgentNotSupportedError`'s exact message, and no row is written. One at 3.14.0 is accepted.
    - `TestAddLogSourceNodeWithTwoAgents`: `node_id` of a node with two pmm-agents gets the `FailedPrecondition` above, with the count.
  - `presets_grpc_test.go`, with mocks for `Validator` and the state updater: `TestChangePresetPushesOnlyUsers` asserts that `RequestStateUpdate` is called once for agent A, which uses the preset, and never for agent B.
- [ ] **Step 2: Run them.** `cd managed && go test ./models/ ./services/otel/ -run 'LogSource|Preset|OtelCollector'`. Expected: FAIL.
- [ ] **Step 3: Implement** the model, the migration, the helpers, the proto (then `make gen`) and the handlers.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS. Then the api-test against a Feature Build (connect a pmm-agent from `api-tests` setup, or use the server's own node): add, list and remove a source; an unknown preset gets 404 naming it; removing a preset in use gets 400; a Viewer gets 403.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/otel managed api-tests/otel
  git commit -s -m "PMM-15572 Add the log sources API"
  ```

### Task 4: Build `OtelCollectorParams` in pmm-managed

**Files:**
- Create:
  - `api/agent/v1/otel.proto` (the messages from the roadmap). `LogSourceState` includes `LOG_SOURCE_STATE_PRESET_REJECTED = 7`: pmm-agent's operator check refused the source (D39; Task 6).
  - `managed/services/agents/otelcollector.go`
  - `managed/services/agents/otelcollector_test.go`
- Modify:
  - `api/agent/v1/agent.proto`: `AgentProcess.otel_collector = 9` (8 is `env_variable_names`, :68) and `StateChangedRequest.log_source_statuses = 7` (6 is `status_message`, :50)
  - `managed/services/agents/state.go`:
    - Task 1's `case models.OtelCollectorType` in `sendSetStateRequest`, next to the Nomad case (:303-312), builds the params. For a pmm-agent below `version.OtelCollectorSupportVersion` it logs at Debug and continues, as the RTA rows do (:362-365): an old agent is an expected state, not a warning;
    - after the collector's params are built, store `LOG_SOURCE_STATE_AGENT_TOO_OLD` for the sources that were left out.
  - `managed/models/log_source_helpers.go` (Task 3b): `UpdateLogSourceStates`.

**Interfaces:**
- Consumes `models.FindLogSources` (Task 3b), `FindLogParserPresets` (Task 3), `version.OtelCollectorSupportVersion` and `AgentFilters.IgnoreOtelCollector` (Task 1), and `models.MergeLabels`.
- Produces `func otelCollectorConfig(agent *models.Agent, node *models.Node, sources []*models.LogSource, presetsByID map[string]*models.LogParserPreset, services map[string]*models.Service, pmmAgentVersion *version.Parsed) (*agentv1.SetStateRequest_AgentProcess, []string)`. The process has:
  - `Type: AGENT_TYPE_OTEL_COLLECTOR`;
  - `OtelCollector.ResourceAttributes = {"pmm.node_id", "pmm.agent_id"}`;
  - for each source:
    - `Id = log_sources.id`, `Kind`, `Path`, `Units`;
    - `OperatorsYaml` = the preset's operators. For a journald source they follow the hidden `journald` preset's, which make a text body and a severity of a journal entry [I, Task 2's spike], so a discovered journald entry keeps its database's preset (plan 04); the preset `journald` gives those alone. Plan 04, Task 5 adds a `location` to the `timestamp` blocks of a source that has a `time_zone`; without one the operators are sent as they are.
    - `ResourceAttributes`: the identity keys only (D52); a source's custom labels stay in inventory. `pmm.log_source_id` = `log_sources.id` on every source (D43, ADR-27); for a service source, `pmm.service_id` and `pmm.service_name`, plus `service.name` set to the program (`mysqld`, `postgres`, `mongod`, by service type; D56); for an app source, `service.name = app_name`.
    - `Discovered = discovery != ""`. It is a label for pmm-agent's log and decides nothing (D47).
  - `SendingQueueMib = 1024`. Nothing says where the collector sends: pmm-agent decides that from its own flag (Task 5, D77), so a server can't point a node's credentials or logs at another endpoint.
  - Sources are sorted by id, and map keys are sorted on marshal, so equal input always gives an equal message.
  - `Args` and `TextFiles` are empty: pmm-agent renders the config itself (D11).
- The second result holds the ids of the sources left out because their preset's `MinAgentVersion` is above the pmm-agent's version. `sendSetStateRequest` stores `LOG_SOURCE_STATE_AGENT_TOO_OLD` for them with `models.UpdateLogSourceStates`.
- Produces, in `models`, so that `models` doesn't import `api/agent`:
  - `type LogSourceStateUpdate struct { ID, State, Reason string }`. `State` is the proto enum name.
  - `func UpdateLogSourceStates(q *reform.Querier, collectorAgentID string, updates []LogSourceStateUpdate) error`. It updates only sources of that collector, so one pmm-agent can't set another's states.

- [ ] **Step 1: Write the failing tests.**
  ```go
  func TestOtelCollectorConfigIdentity(t *testing.T) {
      p, tooOld := otelCollectorConfig(collector, node, []*models.LogSource{svcSource, appSource, osSource}, presets, services, v3_14)
      require.Empty(t, tooOld)
      require.Len(t, p.OtelCollector.LogSources, 3)
      assert.Equal(t, map[string]string{"pmm.node_id": node.NodeID, "pmm.agent_id": collector.AgentID}, p.OtelCollector.ResourceAttributes)
      assert.Equal(t, map[string]string{"pmm.log_source_id": "src-svc", "pmm.service_id": "svc1", "pmm.service_name": "mysql-1", "service.name": "mysqld"}, byID(p, "src-svc").ResourceAttributes)
      assert.Equal(t, map[string]string{"pmm.log_source_id": "src-app", "service.name": "billing"}, byID(p, "src-app").ResourceAttributes)
      assert.Equal(t, map[string]string{"pmm.log_source_id": "src-os"}, byID(p, "src-os").ResourceAttributes)
      assert.Empty(t, p.Args)
      assert.Empty(t, p.TextFiles)
  }
  ```
  Add:
  - `TestOtelCollectorConfigDeterministic`: the sources in shuffled order give a message that is `proto.Equal` to the one for the sorted order.
  - `TestOtelCollectorConfigSendsNoCustomLabels`: a source with the custom label `team=dba` has only its identity keys in `ResourceAttributes`.
  - `TestOtelCollectorConfigJournaldOperators`: a journald source with the preset `valkey` gets the `journald` operators, then `valkey`'s; one with the preset `journald` gets them once.
  - `TestOtelCollectorConfigLeavesOutTooOldPreset`: a preset with `min_agent_version: 3.15.0` and a pmm-agent at 3.14.0 give a process without that source, and its id in the second result.
  - `TestSendSetStateStoresOtelAgentTooOld` (sqlmock, exact SQL and arguments, once): the same case through `sendSetStateRequest` gives one UPDATE on `log_sources` that sets `LOG_SOURCE_STATE_AGENT_TOO_OLD` for that id and collector.
  - `TestSendSetStateWithholdsOtelFromOldAgent`: with a pmm-agent at 3.13.0, the newest version that must be refused (D36), the request has no `otel-collector` process. With one at 3.14.0 it has.
  - `TestSendSetStateIgnoresOtelWhenDisabled`.
- [ ] **Step 2: Run them.** `make gen && cd managed && go test ./services/agents/ -run Otel`. Expected: FAIL.
- [ ] **Step 3: Implement** `otelCollectorConfig` and the `state.go` changes.
- [ ] **Step 4: Run them again.** Same command. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add api/agent version managed/services/agents managed/models
  git commit -s -m "PMM-15572 Send typed collector params to pmm-agent"
  ```

### Task 5: pmm-agent config: binary path, data dir, allow-list

> D96: the default paths include `/var/lib/pgsql/data/log`, used by RHEL's own PostgreSQL packages [I].
>
> D98: pmm-agent applies the default lists when it reads them and never writes them into `pmm-agent.yaml`, which it saves on every start. An absent key stays absent after load and save (test load, save, load), so a later fix to a default reaches existing nodes. This goes before any statement below that fills the field with its default.

**Files:**
- Modify:
  - `agent/config/config.go`:
    - `Paths.OtelCollector` and `Paths.OtelCollectorDataDir` (:112-136);
    - defaults in `applyDefaults` (`tools/otelcol` in the defaults map at :263-283 and the absolute-path loop at :315-326; `<paths_base>/data/otelcol` like `NomadDataDir` at :304-307);
    - `clearDerivedPaths` (:434-467);
    - Kingpin flags with `PMM_AGENT_*` env vars (:511-548). Each list's flag takes one comma-separated value that replaces the list: a repeatable flag would append to the file's list at every start, because `get()` parses the flags again onto the config loaded from the file (:384-391) and the result is saved;
    - new `type LogSources struct { AllowedPaths []string \`yaml:"allowed-paths"\`; AllowedJournaldUnits []string \`yaml:"allowed-journald-units"\` }`, added to `Config` (:173-205) as `LogSources LogSources \`yaml:"log-sources"\``. When a key is absent, its list is the default below; an explicit empty list stays empty.
    - `OtelLocalReceiver bool \`yaml:"otel-local-receiver"\``, with the flag `--otel-local-receiver` and `PMM_AGENT_OTEL_LOCAL_RECEIVER`, default false (D77).
  - `agent/config/config_test.go`
  - `managed/services/supervisord/pmm_config.go` (:180-192): add `--paths-otelcol-data-dir=/srv/otelcol/data --log-sources-allowed-paths=/srv/logs --otel-local-receiver` to the server's `[program:pmm-agent]` command, and update both goldens, `managed/testdata/supervisord.d/pmm-db_enabled.ini` and `pmm-db_disabled.ini`.
  - `documentation/`: the allow-list page of the OTEL section (the roadmap's docs list): the default, and how to add a directory for OS or application logs.

**Interfaces:**
- Produces `cfg.Paths.OtelCollector`, `cfg.Paths.OtelCollectorDataDir`, `cfg.LogSources` and `cfg.OtelLocalReceiver`. Task 6 reads them.
- **Default allow-lists (D38):** the two lists in the roadmap's pmm-agent config section, for `log-sources.allowed-paths` and `log-sources.allowed-journald-units` [I: distro defaults; plan 04, Task 2's spike confirms them on the D32 matrix].
  - A discovered path or unit gets no bypass (D47). Both lists are stored in `pmm-agent.yaml` at the first start, as every path is, so a later change of a default doesn't reach existing nodes.
  - It is not all of `/var/log`, which holds `auth.log`, `secure` and `audit/`: the collector reads as root (ADR-26). The node's admin adds other directories in `pmm-agent.yaml`; the server can't. PMM Server's own node gets `/srv/logs` from the supervisord flag above.
  - An entry is a directory or a file; Task 6's `CheckAllowed` defines what it admits.

- [ ] **Step 1: Write the failing tests.**
  - `TestLoadDefaultsOtel`: an empty config file gives `Paths.OtelCollector == "/usr/local/percona/pmm/tools/otelcol"`, `OtelCollectorDataDir == "/usr/local/percona/pmm/data/otelcol"`, and `LogSources.AllowedPaths` and `AllowedJournaldUnits` equal to the defaults, in that order.
  - `TestLoadEmptyAllowListStaysEmpty`: `allowed-paths: []` in the file gives an empty list, not the default.
  - `TestLoadKeepsAllowListAcrossSave`: load a file with `allowed-paths: [/var/log/mysql, /opt/app/logs]`, call `SaveToFile`, reload, and get the same list. This is the upgrade-survival AC from PMM-15577.
  - `TestEnvAllowListReplacesFile`: with `allowed-paths: [/a]` in the file, `PMM_AGENT_LOG_SOURCES_ALLOWED_PATHS=/srv/logs,/b` gives `[/srv/logs /b]`, also after `SaveToFile` and a second load.
  - `TestLoadOtelLocalReceiver`: false by default; `--otel-local-receiver` or `PMM_AGENT_OTEL_LOCAL_RECEIVER=true` gives true.
- [ ] **Step 2: Run them.** `cd agent && go test ./config/ -run 'Otel|AllowList'`. Expected: FAIL.
- [ ] **Step 3: Implement** the fields, defaults and flags, then the server program flags and the docs page. pmm-agent creates `/srv/otelcol/data` itself (Task 7).
- [ ] **Step 4: Run them again.** Same command, plus `cd managed && go test ./services/supervisord/`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add agent/config managed/services/supervisord managed/testdata documentation
  git commit -s -m "PMM-15572 Add collector paths and log allow-list"
  ```

### Task 6: Render the collector config on pmm-agent

**Files:**
- Create:
  - `agent/agents/otelcollector/render.go`
  - `agent/agents/otelcollector/allowlist.go`
  - `agent/agents/otelcollector/render_test.go`
  - `agent/agents/otelcollector/allowlist_test.go`
  - `agent/agents/otelcollector/collector_test.go` (the tests that run the real collector)
  - `agent/agents/otelcollector/testdata/*.golden.yaml`
- Modify: `.github/workflows/otelcol.yml`: add `agent/agents/otelcollector/**` to its path triggers. After the binary is built, run `go test -count=1 -v -run '^TestContract' ./agent/agents/otelcollector/` with `PMM_OTEL_CONTRACT_BINARY` set to it, and fail on a `--- SKIP` line.

**Interfaces:**
- Consumes `agentv1.OtelCollectorParams` (Task 4), `config.LogSources` (Task 5), and `logoperators.Check` and `EscapeDollars` (Task 2).
- Produces:
  - `type RenderInput struct { ServerAddress string; WithoutTLS, InsecureTLS, LocalReceiver bool; Username, Password string; DataDir string; TelemetryPort uint16; AllowedPaths, AllowedUnits []string; Readable func(path string) error; Validate func(yaml []byte) error; JournalctlAvailable bool }`.
    - The endpoint is built from `ServerAddress` and `WithoutTLS`, as the vmagent case does (`agent/agents/supervisor/supervisor.go:1139-1148`). `config.Server.URL()` (`agent/config/config.go:76-93`) is not used: it embeds `user:password` and always says `https`.
  - `func Render(p *agentv1.OtelCollectorParams, in RenderInput) (yaml []byte, statuses []*agentv1.LogSourceStatus, err error)`. `yaml` is nil when no source is accepted; every status is still returned, and the caller (Task 7) starts no process.
  - `func UnitAllowed(unit string, allowed []string) bool`: the unit matches an entry, in which `*` stands for any run of characters. `Render` and plan 04's discovery both use it.
  - `func CheckAllowed(path string, allowed []string) (resolved string, err error)`.
    - It rejects a path that is not absolute or has a `..` element, then cleans it.
    - It resolves symlinks with `filepath.EvalSymlinks` on the longest part of the path that exists, and keeps the rest as written. For a glob it does so for the static directory prefix, so a pattern with a glob in the file name only, as plan 04's `PostgresLogGlob` builds, is accepted in a directory an entry covers. It resolves an entry the same way, up to its first `*`.
    - The resolved path must be admitted by an entry. An entry admits the path itself, anything below it, and its rotated siblings: the entry followed by `.` or `-` and no further `/`. So `/var/log/mysqld.log` admits `/var/log/mysqld.log-20261109`, and `/var/log/mysql` admits `/var/log/mysql/error.log` and `/var/log/mysql.err`, but not `/var/log/mysql-x/y` or `/var/log/mysqlx`. In an entry `*` matches exactly one path segment, and nothing else is a wildcard (D38).
- Rendering rules (D11):
  - **One pipeline per accepted source,** `logs/<id>`: receivers `[file_log/<id>]` or `[journald/<id>]`, processors `[memory_limiter, resource/pmm, resource/<id>]`, exporters `[otlp_http]`. There is no `batch` processor: batching happens in the exporter, after the disk queue (D41).
  - **Ids:** a source whose id is not a canonical UUID (`uuid.Parse` gives the same string back) is left out and logged at Error, with no status: the id goes into component names.
  - **Operator check (D39):** each source's `OperatorsYaml` goes through `logoperators.Check(…, logoperators.Node)`, whatever the server validated. A source that fails, or whose YAML doesn't parse, is left out with `PRESET_REJECTED` and the check's message as its reason.
  - **The node's collector decides last:** when `Validate` (nil skips this) refuses the config, `Render` validates each accepted source alone, drops those that fail with `PRESET_REJECTED` and the collector's message, and validates the rest. If that fails too, it returns the error and no YAML.
  - **`file_log/<id>`:** `include: [path, path + ".*", path + "-*"]`, which match rotated names such as `error.log.1`, `mysqld.log-20261109` and `mongod.log.2026-11-09T00-00-00`; `exclude: [path + "*.gz", path + "*.xz", path + "*.bz2", path + "*.zst"]` (a renamed file keeps being read from its checkpoint; compressed rotations are skipped), `include_file_path: true`, `include_file_path_resolved: true`, `include_file_record_number: true` (D43), `start_at: end` for every source. Each source is its own receiver with its own checkpoints, so `start_at` applies to that receiver's first poll: a new source starts at the end of its file. A file that appears later under an existing source, a rotation or one created while the collector was stopped, is read from its start, and lines in it older than the retention are dropped on the server (D55) [I: `fileconsumer` at v0.167.0 sets `FromBeginning` only when the receiver's own storage holds offsets; Step 0 confirms]; `retry_on_failure: {enabled: true, initial_interval: 1s, max_interval: 30s, max_elapsed_time: 0}`, because without it the stanza adapter only logs a refused hand-off and the line is lost past its checkpoint (D41); the explorer's empty state says when a source collects but has no lines yet (plan 08). Showing a file's existing lines can be added after the collector spike settles how `file_log` treats `start_at` and old timestamps; `storage: file_storage`, `max_log_size: 65536`. These patterns are the only rotation handling: every file source gets them, PMM Server's own included (Task 8).
    - `operators` starts with the read-time guard, one `filter` operator that pmm-agent writes itself (D71). The source's checked operators follow. On each `recombine` among them pmm-agent sets `max_log_size: 1048576` and `max_batch_size: 1000`, keys no preset may carry (Task 2), so a record stays under a node's 2 MiB request even when another session's lines join it (D61) [I, Step 0]. `source_identifier` keeps its default, `attributes["log.file.path"]`, which `file_log` sets: the guard has already dropped every line of a file outside the roots, so grouping needs no stronger key.
  - **`journald/<id>`:** `units`, `start_at: end`, `storage: file_storage`, the same `retry_on_failure` as `file_log`, `operators`.
  - **The read-time guard** (file sources only, D71):
    - The operator is `{type: filter, expr: 'not (attributes["log.file.path_resolved"] matches <source roots> and attributes["log.file.path_resolved"] matches <roots>)'}`. `filter` drops an entry when its expression is true.
    - It fails closed. A missing `log.file.path_resolved` matches nothing, so its entry is dropped, and an entry whose expression fails to evaluate is dropped too: at v0.167.0 `filter` passes an entry on only when the expression returns `false` (`operator/transformer/filter/transformer.go`).
    - It runs before any preset operator, so no preset can change what it reads. `Check` still refuses any field under `log.file.*` and any field rooted at `resource` (Task 2).
    - A dropped line isn't stored and isn't shown in the explorer. At v0.167.0 `filter` keeps no counter, and `otelcol_receiver_accepted_log_records` counts the entries left after the operators, so no collector metric counts the drop [I, Step 0].
    - It stops content leaving the node; it doesn't stop the read. While pmm-agent runs as root, so does the collector (ADR-26), and the allow-list and this guard are the only limits on what it reads and ships. The threat model (PMM-15591) records the guard as an egress filter with two limits: `file_log` resolves the name after opening the file [I], so a local user who can write an allowed directory can race it; and a hard link from a root to a file outside it passes unless the host sets `fs.protected_hardlinks=1`.
    - A parser that writes to the bare `attributes`, as `json_parser` does by default, merges keys from the line, so a line can overwrite a `log.file.*` key after the guard has read it. That changes only what the explorer shows, the file path and the reading order (`log.file.record_number`), and how `recombine` groups lines. It can't bring back a line the guard dropped.
    - `<source roots>` is the source's own directories (D71), one regular expression, `^(…)$`, with one alternative for files directly in the directory of its path and, when the path exists, one for the directory it resolves to at render, each `regexp.QuoteMeta(dir) + "/[^/]+"`, with each `*` as `[^/]+`. Without it a symlink in one source's directory to another allowed file, say from the PostgreSQL log directory to `/var/log/mysqld.log`, would ship that file under the PostgreSQL service. It doesn't separate two files in one directory; a stricter rule, the file and its rotations only, would block a log symlink that is re-pointed on rotation to a new file, and nothing re-renders a source that is collecting.
    - `<roots>` is one regular expression, `^(…)$`, with one alternative per resolved allow-list entry: `regexp.QuoteMeta(entry)`, with each `*` of the entry as `[^/]+`, followed by `(/.*|[.-][^/]*)?`, the same rule as `CheckAllowed`.
    - pmm-agent writes each regular expression into the expression with `strconv.Quote`; `expr` reads Go's string escapes [I, Step 0]. Then, like every operator scalar, the expression goes through `EscapeDollars`. Both regular expressions are constants, so `Validate` refuses one that doesn't compile.
    - It covers files that the collector opens after `CheckAllowed` ran: a glob or a rotation pattern can match a symlink created later (ADR-08 resolves symlinks before the check).
  - **`resource/pmm` and `resource/<id>`:** `actions` with `upsert` for each attribute.
  - **`memory_limiter`:** `check_interval: 1s`, `limit_mib: 128`.
  - **`otlp_http`:**
    - `endpoint`: `http://127.0.0.1:4318` when `LocalReceiver`, which is pmm-agent's own `OtelLocalReceiver` (Task 5, D77), otherwise `https://<ServerAddress>/otlp` (`http://` with `WithoutTLS`);
    - `headers.Authorization`: `Basic base64(user:pass)`, and only when not local;
    - `tls.insecure_skip_verify: InsecureTLS`, `compression: gzip`;
    - `retry_on_failure: {enabled: true, initial_interval: 5s, max_interval: 30s, max_elapsed_time: 0}`: a batch is never dropped for age (D41);
    - `sending_queue: {enabled: true, storage: file_storage, sizer: bytes, queue_size: SendingQueueMib·2²⁰, num_consumers: 2}` (D58): with the default 10 consumers, a fleet draining its queues after an outage sends ten requests per node at once;
    - **Request size:** the exporter's own batcher, after the queue, bounded by bytes: `sending_queue.batch: {sizer: bytes, min_size: 1 MiB, max_size: 2 MiB, flush_timeout: 5s}` (D41, D58). Without `min_size` the batcher flushes at its default of 8 KiB, so a busy node would send hundreds of small requests a second. `otlp_http` batches only when `sending_queue.batch` is set. A line leaves `file_log` or journald only once the queue holds it: the receivers retry a refused hand-off (a `memory_limiter` refusal, a full queue), and the collector runs with `--feature-gates=stanza.synchronousLogEmitter`, so a line isn't held in the emitter's buffer past the checkpoint that covers it. A multi-line preset is the exception: `recombine` holds a partial entry in memory until it is complete or its `force_flush_period` passes, and the checkpoint moves past it meanwhile, so a SIGKILL or an OOM kill loses at most that entry; on SIGTERM `recombine` flushes within 1 s, inside pmm-agent's 5 s, and the entry is lost too if the queue refuses the hand-off for that whole second (D41). Every request stays under `/otlp/`'s 4 MiB limit before compression, which nginx and the server's receiver enforce (D58). pmm-agent sends SIGKILL 5 s after SIGTERM (`agent/agents/process/process.go:40,274-281`), so the collector can't count on a clean shutdown to flush.
  - **`extensions.file_storage`:** `directory: <DataDir>/storage`, `create_directory: true`, `compaction.on_start: true`, `compaction.directory: <DataDir>/storage`, `recreate: true` and `fsync: false` (D60). A torn database is renamed aside and the collector starts with an empty one, instead of failing on every start. Without `fsync`, a power loss of the node can lose the queue's last writes; a node writes once per batch the receivers emit, and an fsync each time would cost a busy node more than those seconds are worth. Compaction at start writes a second copy of the queue, so the volume needs as much free space again.
  - **`service.telemetry.metrics`:** a pull reader on `127.0.0.1:<TelemetryPort>`.
  - **No `receivers.otlp`.**
  - **Escaping:** every string that comes from params, from local config or from credentials goes through `logoperators.EscapeDollars` before marshalling: paths, units, resource attribute keys and values, the server address, and each scalar in the operators. The binary has only the `file` confmap provider (plan 01, Task 1; D73), and `${file:…}` or `${/path}` in a root collector's config would be a file read outside the allow-list (D73).
  - **Statuses:**
    - A file source that `CheckAllowed` refuses gives `NOT_ALLOWED`, with a reason that names the directory and the key to add it to, `log-sources.allowed-paths` (D47).
    - `Readable(resolved path)` failing gives `NOT_FOUND` when the error wraps `fs.ErrNotExist`, otherwise `NOT_READABLE`.
    - A journald source gives `JOURNALD_UNAVAILABLE` when `journalctl` is unavailable, and `NOT_ALLOWED` when `UnitAllowed` is false for a unit, with a reason that names the unit and `log-sources.allowed-journald-units`.
    - Operators that fail the check, or that the node's collector refuses, give `PRESET_REJECTED`.
    - An accepted source gives `COLLECTING`. It means "accepted"; the supervisor reports it as `COLLECTING` only while the process runs (Task 7b).

- [ ] **Step 0: Spike [I].** None of the collector behaviour below has been checked against the pinned version. Check each point with the binary from plan 01, Task 1, record the result in the PR description, and adjust the rule above where the pinned version differs:
  - **confmap:** `$$` in a value arrives as one `$`; `${env:PATH}` and `${http://…}` fail to resolve, because the binary has only the `file` provider; `${/etc/hostname}` resolves to that file's content, because `file` is the default scheme (D73).
  - **file_log:** `include_file_path_resolved` and `include_file_record_number` exist, and name their attributes `log.file.path_resolved` and `log.file.record_number`.
  - **The guard:** a `filter` as the first operator sees `log.file.path_resolved` on every entry, before any preset operator; an entry without it, or outside either set of roots, is dropped; a root holding `\` and `"`, written with `strconv.Quote`, matches its own files. Check whether any collector metric counts a dropped entry; the source shows none at v0.167.0. If none does, the docs say a dropped line leaves no trace on the server.
  - **`start_at`:** with a checkpoint for file A, a new file B under the same source's pattern is read from its start; a new source's existing file C is read from its end, also while other sources have checkpoints.
  - **`recombine`:** with the default `source_identifier`, lines of two files under one source are never merged, and `max_log_size` and `max_batch_size` flush an entry at 1 MiB and at 1,000 lines.
  - **`otelcol validate`:** it refuses what only the node can know, such as a `location` zone the host can't load. What it misses makes the collector exit at start, and every source reports that it isn't running (Task 7b).
  - **`file_storage`:** the `compaction.directory` key, and where compaction writes when it is unset.
  - **Hand-off to the queue (D41):** with `retry_on_failure` on the receiver and the `stanza.synchronousLogEmitter` feature gate, a `ConsumeLogs` error is retried and the checkpoint never passes a line the queue doesn't hold, except the entry a `recombine` is still joining; record how long that window is with the presets' `force_flush_period`. If the gate has another name or doesn't exist at the pinned version, record what the emitter does instead and add the loss window to D31.
  - **Delivery (D41):** the exporter batches after the persistent queue, with a byte limit on a request, and `sending_queue.sizer: bytes` exists. If the exporter can't batch after the queue at the pinned version, use the `batch` processor with `timeout: 5s`, `send_batch_size: 32`, `send_batch_max_size: 32` (32 × 64 KiB is 2 MiB of bodies) and `sizer: requests` with `queue_size: SendingQueueMib / 2`, and tell the plan's owner: D31's wording then gains "up to 5 s of acknowledged records can be lost on a hard kill", and the docs say so.
  - **Telemetry:** the config keys for a pull reader on a loopback port.
- [ ] **Step 1: Write the failing tests.**
  ```go
  func TestRenderGolden(t *testing.T) { /* params with one file, one journald, one app source; compare with testdata/mixed.golden.yaml */ }

  func TestRenderRejectsSymlinkEscape(t *testing.T) { /* x.log -> /etc/hostname in a temp dir that is the only allowed path: err is nil, yaml is nil, the state is NOT_ALLOWED */ }

  func TestAllowListGlobsAndDotDot(t *testing.T) {
      // root is a temp dir resolved with EvalSymlinks, holding the directories mysql/ and pgsql/16/data/log/ and the file mysqld.log.
      allowed := []string{root + "/mysql", root + "/mysqld.log", root + "/pgsql/*/data/log"}
      for _, ok := range []string{"/mysql/*.log", "/mysql/error.log", "/mysql.err", "/mysqld.log", "/mysqld.log-20261109", "/pgsql/16/data/log/postgresql-*.log"} {
          resolved, err := CheckAllowed(root+ok, allowed)
          require.NoError(t, err, ok)
          assert.Equal(t, root+ok, resolved)
      }
      // "/mysql/../mysql/error.log" cleans to an allowed path, so only the ".." rule refuses it.
      for _, bad := range []string{"/mysql/../mysql/error.log", "/mysqlx/x.log", "/mysql-x/y.log", "/mysqld.log.d/y", "/auth.log", "/pgsql/16/x/data/log/a.log"} {
          _, err := CheckAllowed(root+bad, allowed)
          require.Error(t, err, bad)
      }
      _, err := CheckAllowed("relative/path.log", allowed)
      require.Error(t, err)
  }

  func TestRenderEscapesEveryUserString(t *testing.T) { /* "${file:/etc/hostname}" is in the path, a unit, an app name (service.name), a resource attribute's key and, through the unexported renderer that runs after Check, an operator value next to '{{ .server_auth_b64 }}'. The YAML holds "$${file:/etc/hostname}" in each place, keeps the braces, and with every "$$" taken out has no "$" left */ }
  func TestRenderDropsSourceWithForbiddenOperators(t *testing.T) { /* A's operators remove attributes["log.file.path_resolved"], B is plain: A is PRESET_REJECTED with Check's message, B is COLLECTING, the YAML has logs/B and no logs/A. Repeat with a `file` output operator and with `to: resource.x` */ }
  func TestRenderGuardIsFirst(t *testing.T) { /* operators[0] of every file_log receiver is pmm-agent's filter on attributes["log.file.path_resolved"]; every recombine of a file source has max_log_size 1048576, max_batch_size 1000 and no source_identifier; the processors are exactly memory_limiter, resource/pmm and resource/<id> */ }
  func TestRenderIgnoresDiscoveredFlag(t *testing.T) { /* outside the allow-lists a path and a unit are NOT_ALLOWED with Discovered true and false; each reason names the directory or the unit and its pmm-agent.yaml key; the entry "postgresql@*.service" admits postgresql@16-main.service */ }
  func TestRenderGuardRoots(t *testing.T) { /* a file source's filter has its own source roots (the directory of its path and of its resolved path) and the resolved allow-list, with the sibling rule and [^/]+ for an entry's *; a journald source has no filter; a root named `a.b+c (d)"e` is quoted for the regular expression and for the expr string (golden) */ }
  func TestRenderRejectsNonUUIDSourceID(t *testing.T) { /* a source with the id "../x" is in neither the YAML nor the statuses; the one next to it is COLLECTING */ }
  func TestRenderDropsSourceTheCollectorRejects(t *testing.T) { /* Validate fails for any YAML that holds source A's path: A is PRESET_REJECTED with Validate's message, B is COLLECTING, the YAML has logs/B only. With a Validate that always fails, Render returns that error and a nil YAML */ }
  func TestRenderedFileLogUsesStorageAndStartAtEnd(t *testing.T) { /* assert storage, start_at, include_file_path, include_file_path_resolved, include_file_record_number, the .* and -* rotation patterns and the compressed excludes */ }
  func TestRenderNoAcceptedSources(t *testing.T) { /* two sources outside the allow-list: yaml is nil, err is nil, both statuses are NOT_ALLOWED */ }
  func TestRenderEndpoint(t *testing.T) { /* ServerAddress "pmm.example:8443": https://pmm.example:8443/otlp; with WithoutTLS: http://; neither holds the username or the password outside the Authorization header */ }
  func TestRenderLocalReceiverHasNoAuth(t *testing.T) { /* LocalReceiver: endpoint 127.0.0.1:4318, no Authorization header */ }
  func TestRenderHasNoOTLPReceiver(t *testing.T) { /* receivers has no key "otlp" */ }

  // The tests below run the real collector; each is skipped when PMM_OTEL_CONTRACT_BINARY is unset.
  func TestContractRequestsStayUnder4MiB(t *testing.T) { /* render a config for one file source, point otlp_http at an httptest server that records each request's body size after decompression and answers 400 above 4,194,304 bytes, as the server's receiver does; write 2,000 lines, each 64 KiB of base64 text from random bytes (no newline inside a line, hardly compressible); assert every decompressed request < 4,194,304 bytes, no 400, and all 2,000 lines received */ }
  func TestContractProviderSyntaxIsText(t *testing.T) { /* a file named `$5.log` (braces would be a glob alternation); an app name and (through the unexported renderer) an `add` operator value, each `${file:/etc/hostname} ${/etc/hostname} ${env:PATH} $5`; assert the collector starts and the httptest server receives exactly those strings in log.file.path, service.name and the added attribute */ }
  func TestContractGuardBlocksSymlinkEscape(t *testing.T) { /* dir A is named `a.b+c (d)` and holds x.log; dir B holds secret.log; the source is A/x.log, and A and B are both allowed, so only the source roots can drop B's lines. The preset is json_parser to attributes and a recombine that joins every line not starting with `{"first"` to the entry before it. Start the collector; create A/x.log.1 -> B/secret.log; append a `{"first"` line to A/x.log and, at once, JSON lines to secret.log, some not starting with `{"first"`, that carry their own "log.file.path" and "log.file.path_resolved" keys pointing into A. Assert that no byte of a secret line reaches the server, alone or joined to a line of A/x.log, and that lines appended to A/x.log arrive parsed. If Step 0 found a metric that counts a dropped entry, assert that it rose by the number of secret lines. */ }
  func TestContractRotationWhileStopped(t *testing.T) { /* subtests rename-create and copy-truncate: write lines A, stop the collector, write lines B, rotate, write lines C, start it; assert A and B arrive once each for rename-create, C is skipped, nothing arrives twice; for copy-truncate assert no duplicates and record what is lost */ }
  func TestContractNoLossAtHandOff(t *testing.T) { /* subtests: memory_limiter refusing (limit_mib tiny) while 1,000 lines are written, then lifted; the queue full and SIGTERM sent under back pressure, then a restart; where the job has journald, a journald source restarted while it retries; and the MySQL error preset, whose recombine joins multi-line entries, sent SIGTERM in the middle of an entry. Every line arrives at least once. A last subtest sends that one SIGKILL instead and asserts that only lines of the unfinished entry may be missing */ }
  func TestContractQueuedRecordsSurviveKill(t *testing.T) { /* the httptest server answers 503; write 500 lines; SIGKILL the collector once its queue holds them; start it again with the server answering 200; assert all 500 lines arrive (D41) */ }
  ```
- [ ] **Step 2: Run them.** `cd agent && go test ./agents/otelcollector/`. Expected: FAIL.
- [ ] **Step 3: Implement `Render` and `CheckAllowed`.** Model each config section as a struct; parse operators into `[]yaml.Node`, so they are embedded without re-serialising through `map[string]any`. Add the workflow step.
- [ ] **Step 4: Run them again.** Same command, then with `PMM_OTEL_CONTRACT_BINARY` set to a locally built binary. Expected: PASS, and the `otelcol.yml` job is green with the six real-collector tests run, not skipped.
- [ ] **Step 5: Commit.**
  ```bash
  git add agent/agents/otelcollector .github/workflows/otelcol.yml
  git commit -s -m "PMM-15572 Render collector config on pmm-agent"
  ```

### Task 7: Run the collector under pmm-agent's user

> D92: restrict the collector with Landlock where the kernel supports it. The collector keeps pmm-agent's user. Not a release blocker: if the spike fails, record why on PMM-15572 and ship without it.
>
> - **Spike first** [I]: which supported distributions and kernels have Landlock enabled; how to apply it to the child only, for example with a pmm-agent wrapper subcommand that restricts itself and then execs the collector; what `journalctl`, globs, rotation and directories created later need. The spike must cover single-file sources (`/var/log/mysqld.log`) and rotation globs (`path.*`, `path-*`): a rule on a file follows its inode, and matching a glob needs to list the parent directory. If a source can't be covered without granting more than the allow-list names, the collector starts unrestricted and reports it.
> - **Behaviour:** read access to the allow-listed paths, the journal when units are collected, the collector's binary, config and the libraries it needs; write access to its data directory only. Without Landlock the collector starts unrestricted and pmm-agent logs it once.
> - **Status:** pmm-agent reports it in a new `StateChangedRequest` field, `collector_unrestricted = 8`. pmm-managed stores it in a new nullable column `agents.collector_unrestricted` (managed migration, `managed/models/agent_model.go`, `managed/services/agents/handler.go`), and returns it from `ListLogSources` and in the inventory agent (`managed/services/converters.go`), which Settings → OTEL and `pmm-admin list` show. Tests: the handler stores it, and both outputs show it.
> - **Tests:** on a kernel with Landlock, a collector config that names a file outside the allow-list gets permission denied and a listed one is read; on one without it, the collector runs and the status says unrestricted.

**Files:**
- Create:
  - `agent/agents/otelcollector/readable.go`
  - `agent/agents/otelcollector/readable_test.go`
  - `agent/agents/supervisor/otel_collector.go` and `otel_collector_test.go`: the collector's state, the render worker and `RerenderOtelCollector`
- Modify:
  - `agent/agents/supervisor/supervisor.go`:
    - `setAgentProcesses` (:563-633), `RestartAgents` (:310-359) and `AgentsList` (:174-204) treat the collector as the contract below says;
    - `Run` (:168-171) starts the render worker, and waits for it before `stopAll`;
    - a `case inventoryv1.AgentType_AGENT_TYPE_OTEL_COLLECTOR` in `processParams` (:1107-1202);
    - `version()` (:1252-1273) with a regex for `otelcol version`, in `deps.go:19-28`.
  - `documentation/`: for a pmm-agent that doesn't run as root, the command that lets it read the journal and `/var/log` (`usermod -aG systemd-journal,adm <user>` on Debian and Ubuntu, `systemd-journal` elsewhere). The packages don't add the `pmm-agent` user to those groups: nothing runs as that user today (D38).

**Interfaces:**
- Consumes `Render` (Task 6) and `config.Paths` and `LogSources` (Task 5).
- Produces `func Readable(path string) error`, for `RenderInput.Readable` and for plan 04's discovery (D39).
  - It calls `os.Lstat` and accepts a regular file only. A FIFO, a socket, a device or a symlink gives "not a regular file", which `Render` reports as `NOT_READABLE`. `Render` passes the path `CheckAllowed` resolved, so a symlink here is one that appeared after the check.
  - It opens the file with `O_RDONLY|O_NONBLOCK|O_NOFOLLOW`, checks with `Fstat` that what it opened is still a regular file, and closes it. For a pattern it does the same for the pattern's directory, which must be a directory; a pattern that matches no file yet gives nil.
  - pmm-agent and the collector share a user, so the answer is what the collector can read. A missing file gives an error that wraps `fs.ErrNotExist`.
  - It never runs under the supervisor's lock: only the render worker calls it.
- **Supervisor contract (D40).** The collector doesn't go through `filter` (:697-730), which compares only the server's parameters, or through `tryStartProcess` (:745-780), which treats "nothing to run" as a failed start and retries it.
  - **State.** `Supervisor.otel`, guarded by `s.rw`, nil while the server sends no collector: `{ agentID string; params *agentv1.SetStateRequest_AgentProcess; port uint16; config []byte }`. `config` is the YAML last written; `port` is the telemetry port, reserved from the ports registry once and kept across restarts, so the rendered config is stable. The last render's statuses are kept apart (Task 7b).
  - **`setAgentProcesses`.** An entry of type `AGENT_TYPE_OTEL_COLLECTOR` is taken out of the server's map before `filter` runs, and out of the existing one when the id is the same, so `filter` neither starts nor restarts it. An id that is not a canonical UUID, by Task 6's rule, is ignored with an Error log.
    - Present: the supervisor stores a clone of it in `otel.params` and wakes the render worker. It renders nothing itself, so `SetState` (:279-307) never waits on a render.
    - Absent, or present under another id: a running collector process is in `toStop` like any other agent. Afterwards the supervisor removes the collector's temp directory, whose `config.yaml` holds the Basic credential in plain text even when `pmm-agent.yaml` is encrypted, with `releaseAgentResources` as for any agent (:423-462), and clears `otel`. The data directory stays, so checkpoints and the queue survive OTEL being turned off and on (D15), and the queue survives a new collector id after the node is registered again (D60). The checkpoints of a source don't survive a new source id: each receiver's storage file is named after it.
  - **Render worker.** One goroutine, started by `Run` and ended by its context. It holds one count in `s.forwarders` (:113) for as long as it lives, and `Run` waits for it, `agentsStopTimeout` at most, before `stopAll`. So `stopAll` closes `s.changes` only when the worker can no longer send, and leaves it open for a worker stuck on a hung mount (:1290-1297). It wakes on a signal (a channel of size 1, so signals coalesce) and, while the last render failed or left any source unaccepted, on a one-minute ticker. One pass:
    1. Under `s.rw` for writing: reserve the port if there is none; copy `agentID`, `params` and `port`. No collector: done.
    2. Off the lock: build `RenderInput` in one function, `otelRenderInput()`, from `s.cfg.Get()` and `exec.LookPath("journalctl")` with the collector's `PATH`, and call `otelcollector.Render`. `CheckAllowed`, `Readable` and `Validate` touch the filesystem here, so a hung mount blocks this goroutine and nothing else: `SetState`, `AgentsList` (:174) and `pmm-admin status` keep working.
       - `Validate` runs `otelcol validate --config=` on the YAML, written to a 0600 file in the collector's temp directory, with the collector's `Env` and a 10 s timeout. It remembers the last YAML that passed, so an unchanged config runs nothing.
       - A `Render` error ends the pass: it is logged, and the process, `config.yaml` and the reported statuses stay.
    3. Under `s.rw` for writing: if `otel` is nil or holds other params, drop the result and run another pass. Otherwise compare the rendered YAML with `otel.config`:
       - **equal:** nothing is restarted;
       - **different, not empty:** stop the running process, if any (cancel, then `waitAgentStopped`, as `setAgentProcesses` does), write `config.yaml` through a temp file and a rename, and start it with `startProcess(agentID, params, port, true)` (:785-879). On `process.ErrPortInUse`, release the port, reserve another and run another pass, `processRetryCount` times at most;
       - **different, empty:** stop the running process, if any, and remove `config.yaml`. Nothing is started. This is not a failed start: no retry, and nothing is logged above Info.

       Then store `config`.
    4. Off the lock: Task 7b stores the statuses, and reports them if they differ from the last render's.
  - **`func (s *Supervisor) RerenderOtelCollector()`** wakes the worker and returns at once. It never blocks and takes no lock, so any goroutine may call it; `setAgentProcesses`, `RestartAgents` and the ticker do. Before the first `SetState`, and whenever the server sends no collector, it does nothing: the pass finds no parameters and ends.
  - **`processParams`.** The collector's case returns before the template code (:1162-1201), which would overwrite `Args`. It returns `Path = cfg.Paths.OtelCollector`, `Args = ["--config=<paths.tempdir>/otel_collector/<agent id>/config.yaml", "--feature-gates=stanza.synchronousLogEmitter"]` and `Env = ["PATH=/usr/bin:/bin", "GOMEMLIMIT=160MiB"]`, and an error when the file is missing. After it starts, the supervisor writes 500 to `/proc/<pid>/oom_score_adj`, so under memory pressure the kernel kills the collector, which resumes from its checkpoints, before the database on the same host (D61) [I: allowed for a child of the same user]. `GOMEMLIMIT` sits above `memory_limiter`'s 128 MiB. It renders nothing.
  - **`RestartAgents`** (:310-359) stops the collector with the other agents, but `tryStartProcess` (:745-780) could move it off the port in `config.yaml`. So it clears `otel.config` and wakes the worker, whose pass starts it.
  - **`AgentsList`** (:174-204) adds the collector with `AGENT_STATUS_DONE` when `otel` is set and no process is tracked, for `pmm-admin status` and `SendActualStatuses` (Task 7b).
  - **Files.** `config.yaml` has mode 0600 and lives in the collector's temp directory, `<paths.tempdir>/otel_collector/<agent id>`, mode 0700, the path every agent's temp directory has (`supervisor.go:1166`). pmm-agent wipes `paths.tempdir` at every start (`agent/commands/run.go:109`), so the credential doesn't outlive the process that wrote it; the first pass after a start writes the file again, because `otel.config` starts empty. `<OtelCollectorDataDir>` has mode 0700 and holds `storage` only; it is the render's `DataDir` (D77). There is one collector per pmm-agent, so the directory is not keyed by the collector's id, which changes when the node is registered again (D60). Like `NomadDataDir` it is per `paths_base`: two pmm-agents with one `paths_base` would share it, as they already share Nomad's. The process runs under pmm-agent's own user, as the exporters do (D35, ADR-26): no credential switch.
  - The telemetry port is reported as the agent's `listen_port` (Task 9 scrapes it).

- [ ] **Step 1: Write the failing tests.**
  - `TestReadable`: a readable file gives nil; a missing file wraps `fs.ErrNotExist`; a file with mode 0000 gives an error (skipped when the test runs as root); a pattern whose directory exists gives nil; a symlink and a directory at a file path give "not a regular file"; a FIFO with no writer gives "not a regular file" within one second, so the test fails if the open blocks.
  - In `otel_collector_test.go`, with the worker's pass called directly. A helper, `stubCollector(t) string`, writes a shell script that sleeps into `t.TempDir()` and returns its path for `Paths.OtelCollector`.
    - `TestRerenderOtelCollectorBeforeSetState`: on a new supervisor, `RerenderOtelCollector()` and one pass start nothing, send nothing and write no file.
    - `TestOtelCollectorStartsFromRenderedConfig`: a `SetState` with one accepted source, then one pass: `config.yaml` is in `<paths.tempdir>/otel_collector/<agent id>`, mode 0700, with mode 0600; `<OtelCollectorDataDir>` has mode 0700 and holds nothing but `storage`; the process runs with `--config=` pointing at the file, `Env` `["PATH=/usr/bin:/bin", "GOMEMLIMIT=160MiB"]` and `oom_score_adj` 500, and the config's telemetry endpoint uses the reserved port.
    - `TestOtelCollectorRestartsOnlyWhenConfigChanges`: a second pass with the same inputs keeps the same process (same PID). After `Readable` starts to fail for one of two sources, the next pass restarts it once, and the config has one pipeline. A `SetState` whose params differ only in a rejected source's preset restarts nothing.
    - `TestOtelCollectorNoAcceptedSource`: every source is outside the allow-list. No process is started, `config.yaml` doesn't exist, a second pass starts nothing either, `AgentsList()` holds the collector with `AGENT_STATUS_DONE`, and a logrus test hook sees no entry at Warn or above. When a source becomes accepted, the next pass starts the process.
    - `TestOtelCollectorKeepsConfigTheCollectorRejects`: with the collector running, `Validate` starts to fail for every config and a `SetState` changes a preset. After the pass the PID and `config.yaml` are unchanged.
    - `TestOtelCollectorIgnoresBadAgentID`: a `SetState` whose collector id is `../x` starts nothing and creates no directory.
    - `TestRestartAgentsRestartsOtelCollectorThroughWorker`: after `RestartAgents()` and one pass the collector runs under a new PID, on the port its `config.yaml` names.
    - `TestOtelCollectorRenderRunsOffTheLock`: `Readable` blocks on a channel; while the pass waits there, `AgentsList()` and a `SetState` for another agent both return within a second.
    - `TestRerenderOtelCollectorWakesWorker`: with the worker running, `RerenderOtelCollector()` leads to one pass; ten calls in a row lead to at most two.
    - `TestOtelCollectorTicker`: with the interval set to 10 ms (a field for tests, like `agentsStopTimeout`) and one source `NOT_FOUND`, passes keep coming; once every source is accepted they stop.
    - `TestOtelCollectorRemovedFromState`: a `SetState` without the collector stops the process, removes its temp directory with `config.yaml`, keeps `storage`, and releases the port. After a supervisor restart on the same `paths.tempdir`, wiped as `cleanupTmp` does, one pass writes `config.yaml` again. A `SetState` that replaces a running collector with one under a new id keeps `storage`, and the new process reads the same queue.
    - `TestProcessParamsOtelCollector`: the case returns the path, args and env above, and an error naming the file when `config.yaml` is missing.
    - `TestOtelRenderInputLocalReceiver`: `otelRenderInput()` sets `LocalReceiver` to true with `cfg.OtelLocalReceiver` true and to false with it false, so a node never sends to its own `127.0.0.1:4318` unless its own flag says so (D77).
- [ ] **Step 2: Run them.** `cd agent && go test ./agents/otelcollector/ ./agents/supervisor/`. Expected: FAIL.
- [ ] **Step 3: Implement** everything listed above, and the docs page.
- [ ] **Step 4: Run them again.** Same command with `-race`, then `make prepare-pr`. Expected: PASS. Then on a CHAOS VM with a Feature Build (`pmm-qa:chaos-docker-provisioning`):
  - `ps -o user= -C otelcol` prints the same user as `ps -o user= -C pmm-agent` (`root` on a packaged install).
  - `ss -ltnp | grep otelcol` shows only `127.0.0.1:<listen_port>`.
  - `stat -c '%a' <data dir> <tempdir>/otel_collector/<agent id>/config.yaml` prints `700` and `600`, and `ls <data dir>` prints `storage` only.
- [ ] **Step 5: Commit.**
  ```bash
  git add agent documentation
  git commit -s -m "PMM-15572 Run the collector under pmm-agent"
  ```

### Task 7b: Report a state for each log source

**Files:**
- Modify:
  - `agent/agents/supervisor/otel_collector.go` and `supervisor.go` (the status forwarder, :811-838): send `StateChangedRequest.LogSourceStatuses`, as the rules below say.
  - `agent/client/client.go` (`SendActualStatuses`, :348-372) and `agent/client/deps.go` (the `supervisor` interface, :50-62, gains `OtelLogSourceStatuses`; `make gen` regenerates its mock).
  - `managed/services/agents/handler.go`: `stateChanged` (:223-295) stores the statuses; `updateAgentStatus` (:371-424) returns the row it loaded, so the handler knows the agent's type without a second query.
  - `managed/services/agents/registry.go`: `authenticate` (:378-429) resets the states of the connecting pmm-agent's sources.
  - `managed/services/otel/log_sources_grpc.go`: `ListLogSources` reports the state of a disconnected pmm-agent's sources as unknown.
  - `managed/models/log_source_helpers.go` (`ResetLogSourceStates`)

**Interfaces:**
- Consumes `Render`'s statuses (Task 6), the supervisor's `otel` state (Task 7), the `log_sources` table (Task 3b) and `models.UpdateLogSourceStates` (Task 4).
- **What pmm-agent sends.** One `StateChangedRequest` for the collector's agent id, with the full list every time:
  - **The process is tracked:** its last status, port, path and version. An accepted source is `COLLECTING` only when that status is `AGENT_STATUS_RUNNING`. Otherwise it is `LOG_SOURCE_STATE_UNSPECIFIED` with the reason "the collector is not running (<status>)", so a collector that is starting or crash-looping never claims to collect. A source that wasn't accepted keeps its state and reason from the render.
  - **No process, because no source is accepted:** `Status: AGENT_STATUS_DONE`, `StatusMessage: "no log source is accepted on this node"`, port 0, and every source with its state and reason.
- **When it sends.**
  - With every status of the process: the collector's forwarder adds the list to the request it already sends.
  - After a pass of the render worker whose statuses differ from the last ones sent.
  - Once per connection: `SendActualStatuses` (`agent/client/client.go:348-372`) adds `OtelLogSourceStatuses(agent.AgentId, agent.Status)` to each request it already sends. The server needs the list again after its reset on connect.
  - Never for a `SetState` that changes nothing. Every `StateChangedRequest` makes pmm-managed send a full `SetStateRequest` a second later (`handler.go:285-293`, `state.go:153-165`), so that would never stop.
- **One sender.** The last render's list is kept under `s.arw`, next to `lastStatuses` (:101-102). The forwarder and the worker send under a mutex of their own, `s.otelSend`: each reads the process status and the list and puts the request on `s.changes` inside it, so a status and its list can't arrive out of order.
  - A sender never takes `s.rw`, and nothing waits for `s.otelSend` while holding `s.rw`: a stop waits for the forwarder with `s.rw` held (:594-596, :326-333, :1276-1282), and would otherwise stall for `agentsStopTimeout`.
  - `func (s *Supervisor) OtelLogSourceStatuses(agentID string, status inventoryv1.AgentStatus) []*agentv1.LogSourceStatus` gives the list for a request with that status, and nil for any id but the collector's. It takes only `s.arw`: a sender holds `s.otelSend` for as long as `s.changes` is full.
  - The worker can't send on a closed channel: `stopAll` runs after it has returned (Task 7).
- **What pmm-managed stores.**
  - `func ResetLogSourceStates(q *reform.Querier, collectorAgentID string) error`. It sets `state` to `LOG_SOURCE_STATE_UNSPECIFIED` and empties `state_reason` for that collector's sources, except those in `LOG_SOURCE_STATE_AGENT_TOO_OLD`, which pmm-managed owns (Task 4).
  - In `stateChanged`, for an agent of type `otel-collector`: when `req.Status` is not `AGENT_STATUS_RUNNING`, reset first; then apply the list. A `COLLECTING` entry is dropped unless `req.Status` is `AGENT_STATUS_RUNNING`. A request with an empty list and `AGENT_STATUS_RUNNING` changes nothing.
- **When `log_sources.state` is reset (D40).**
  - **The collector stops:** by the rule above, also when OTEL is turned off: Task 4 withholds the collector and pmm-agent stops it.
  - **The pmm-agent connects:** `authenticate` resets its collector's sources in the transaction it already runs, before the first `SetState` of the new connection. So nothing stale survives a pmm-agent restart, a pmm-managed restart, or OTEL being turned off while the agent was away.
  - **The pmm-agent is disconnected:** `ListLogSources` returns `LOG_SOURCE_STATE_UNSPECIFIED` with the reason "pmm-agent is not connected" for its sources, from `Registry.IsConnected` (`registry.go:196`), which also works in HA. The column is not written at disconnect: that write would race with a reconnect's first report, and it would not run at all when pmm-managed dies.

- [ ] **Step 1: Write the failing tests.**
  - In `agent/agents/supervisor`:
    - `TestOtelCollectorReportsCollectingOnlyWhenRunning`: the requests sent while the process is `STARTING` carry the accepted source as `UNSPECIFIED` with the reason; the one sent with `RUNNING` carries `COLLECTING`; after the script is killed, the one sent with `WAITING` carries `UNSPECIFIED` again.
    - `TestOtelCollectorReportsWithoutProcess`: one source outside the allow-list gives exactly one request, with `AGENT_STATUS_DONE`, the status message above and `NOT_ALLOWED` with its reason.
    - `TestOtelCollectorReportsOnlyOnChange`: a pass with unchanged statuses sends nothing; a pass after `Readable` starts failing sends the new list once; a repeated identical `SetState` and its pass put nothing on `Changes()`.
    - `TestOtelCollectorStopDoesNotStall`: with `agentsStopTimeout` at 10 s and the collector running, a `SetState` without it returns within 2 s; so does `Run` when its context ends, and `Changes()` is then closed.
  - In `agent/client`, `TestSendActualStatusesCarriesLogSourceStatuses`: the supervisor mock returns a collector and a `node_exporter` from `AgentsList`, and a list from `OtelLogSourceStatuses` for the collector's id and status (exact arguments, `.Once()` each). Only the collector's request carries the list.
  - In `managed/services/agents` (sqlmock, exact SQL and arguments, each expectation once):
    - `TestStateChangedStoresLogSourceStates`: `RUNNING` with two entries gives two UPDATEs on `log_sources` that set `state` and `state_reason` where `id` and `otel_collector_agent_id` match, and no reset.
    - `TestStateChangedResetsWhenCollectorNotRunning`: `WAITING` with a `COLLECTING` entry and a `NOT_ALLOWED` entry gives the reset UPDATE, then one UPDATE for the `NOT_ALLOWED` entry, and none for the `COLLECTING` one.
    - `TestStateChangedIgnoresListOfOtherAgentTypes`: a `node_exporter` request with a list writes nothing to `log_sources`.
    - `TestAuthenticateResetsLogSourceStates`: the connect transaction contains the reset UPDATE for that pmm-agent's collector.
  - In `managed/services/otel`: `TestListLogSourcesHidesStateOfDisconnectedAgent`: a stored `COLLECTING` comes back as `UNSPECIFIED` with "pmm-agent is not connected" when the registry mock says the agent is disconnected, and as `COLLECTING` when it says connected.
- [ ] **Step 2: Run them.** `make gen`, then `cd agent && go test ./agents/supervisor/ ./client/ -run 'OtelCollector(Reports|Stop)|SendActualStatuses'` and `cd managed && go test ./services/agents/ ./services/otel/ -run 'StateChanged|Authenticate|ListLogSources'`. Expected: FAIL.
- [ ] **Step 3: Implement** the sending, the conversion, the helpers, the reset on connect and the list rule.
- [ ] **Step 4: Run them again.** Same commands, then `make prepare-pr`. Expected: PASS. Then on the Task 7 VM, with OTEL on and no other source on that node:
  - `POST /v1/otel/log-sources` with the path `/var/log/syslog`, which is outside the default allow-list. `GET /v1/otel/log-sources` shows `LOG_SOURCE_STATE_NOT_ALLOWED` with a reason, `pgrep otelcol` finds nothing, and `pmm-agent`'s log has no `Failed to start Agent` line.
  - Add `/var/log/syslog` to `log-sources.allowed-paths` and restart pmm-agent. The source shows `LOG_SOURCE_STATE_COLLECTING` within a minute.
  - Stop pmm-agent. The source shows `LOG_SOURCE_STATE_UNSPECIFIED` with "pmm-agent is not connected".
- [ ] **Step 5: Commit.**
  ```bash
  git add agent managed
  git commit -s -m "PMM-15572 Report a state for each log source"
  ```

### Task 8: PMM Server's own logs

> D82: every source here is collected as soon as OTEL is on, after an upgrade too, `postgresql.log` included.

**Files:**
- Create:
  - `managed/services/otel/server_sources.go`
  - `managed/services/otel/server_sources_test.go`
  - `managed/models/server_log_source_seed_model.go`, its `_reform.go` file and its helpers in `managed/models/log_source_helpers.go`
- Modify:
  - `managed/models/database.go`: a migration with the next free number at merge time, creating `server_log_source_seeds (otel_collector_agent_id VARCHAR PRIMARY KEY REFERENCES agents (agent_id) ON DELETE CASCADE, files TEXT NOT NULL, updated_at TIMESTAMP NOT NULL)`, with no column `DEFAULT`s. `files` is a JSON array, stored like `agents.custom_labels`.
  - `managed/services/agents/registry.go`: in `authenticate` (:378-429), after `addNomadAgentToPMMAgent` (:412), call `ensureServerOtelCollector` for a pmm-agent whose node is a PMM Server node (`models.PMMServerNodeID`, or `Node.IsPMMServerNode` for an HA pod) on every connect, whatever the OTEL setting, as `addNomadAgentToPMMAgent` (:555-573) does for Nomad. Task 4's `IgnoreOtelCollector` withholds the collector while OTEL is off, so turning OTEL on at runtime only needs a state push, not a reconnect (D80).

**Interfaces:**
- Consumes `models.EnsureOtelCollector`, `UpsertLogSource` and `RemoveLogSources` (Task 3b), and the `--otel-local-receiver` flag on the server's pmm-agent (Task 5).
- Produces:
  - `type ServerSource struct { File, Preset, App, ServiceID string; When func(ServerEnv) bool }`
  - `type ServerEnv struct { BuiltinPostgres, BuiltinClickHouse, InternalVictoriaMetrics, NomadEnabled bool }`. It is read from `PMM_DISABLE_BUILTIN_POSTGRES` (`managed/cmd/pmm-managed-init/main.go:93`), `PMM_DISABLE_BUILTIN_CLICKHOUSE` (:64), `VMParams.ExternalVM()` and `settings.IsNomadEnabled()`.
  - `func DefaultServerSources(env ServerEnv) []ServerSource`. It covers **every** log file PMM Server writes to `/srv/logs`. There are 14; PMM-15575 lists 10:

    | File | Preset | `service.name` | Collected when |
    |---|---|---|---|
    | `nginx.log` | `nginx_error`, which drops access lines (PMM-15575) | `nginx` | always |
    | `grafana.log` | `grafana` | `grafana` | always |
    | `pmm-managed.log` | `pmm_managed` | `pmm-managed` | always |
    | `pmm-agent.log` | `pmm_agent` | `pmm-agent` | always |
    | `pmm-init.log` | `ansible` (new; it holds `ansible-playbook` output, `pmm_config.go:88`) | `pmm-init` | always |
    | `supervisord.log` | `supervisord` | `supervisord` | always |
    | `qan-api2.log` | `pmm_agent` | `qan-api2` | always |
    | `vmproxy.log` | same as `qan-api2.log` | `vmproxy` | always |
    | `vmalert.log` | `victoriametrics` (new) | `vmalert` | always |
    | `otel-collector.log` | `otel_collector` | `otel-collector` | always |
    | `postgresql.log` | `postgres` | — (bound to the `pmm-server-postgresql` service) | built-in PostgreSQL |
    | `clickhouse-server.log` | `clickhouse_server` | `clickhouse` | built-in ClickHouse |
    | `victoriametrics.log` | `victoriametrics` (new) | `victoriametrics` | internal VictoriaMetrics |
    | `nomad-server.log` | `hclog` (new) | `nomad` | Nomad enabled |

    The real file is `postgresql.log`. PostgreSQL 18 writes to stdout and supervisord stores it there (`pmm_config.go:106-128`), so PMM-15575's `postgresql14.log` is stale.
  - Each source's path is the plain file, `/srv/logs/<file>`. Task 6's `file_log` patterns own rotation for every file source: supervisord rotates by renaming `x.log` to `x.log.1`, which `path.*` matches, so the collector finishes lines written just before a rotation, and `file_storage` fingerprints stop it from reading a rotated copy twice.
  - New built-in presets in Task 2b:
    - `victoriametrics`: tab-separated, `2026-10-11T10:00:00.000Z<TAB>info<TAB>caller<TAB>message`;
    - `hclog`: `2026-10-11T10:00:00.000Z [INFO]  nomad: message`;
    - `ansible`: `recombine` on `PLAY [`, `TASK [` and `PLAY RECAP`; severity from `fatal:` / `failed:` (error), `changed:` / `ok:` (info).
  - `func (r *Registry) ensureServerOtelCollector(q *reform.Querier, pmmAgentID string, v *version.Parsed) error`. It seeds each default once, and leaves it alone for as long as its component runs, so an admin's changes stay:
    - It calls `EnsureOtelCollector`, and keeps the row's `push_metrics` in line with Task 3b's rule.
    - `server_log_source_seeds.files` records the defaults this collector was given.
    - A default whose `When` holds and whose file is not recorded is created, unless a source with that path already exists, and its file is recorded. This also gives an upgraded install a default that a new release adds.
    - A recorded default whose `When` holds is neither created nor changed. An admin who changed its preset keeps the change, and an admin who removed the source doesn't get it back.
    - A recorded default whose `When` no longer holds, for example after Nomad is turned off, has its source removed and its record dropped, so it is seeded again when the component returns.
  - To collect nginx access lines, an admin changes that source's preset to `nginx_access` through the API or the UI: `AddLogSource` for the same path updates the row (Task 3b).

- [ ] **Step 1: Write the failing tests.**
  - `TestServerSourcesCoverEveryShippedLog`. It collects every `stdout_logfile = /srv/logs/<name>.log`, and supervisord's own `logfile = /srv/logs/<name>.log`, from:
    - the templates in `managed/services/supervisord/pmm_config.go` and `supervisord.go`;
    - `build/ansible/roles/supervisord/files/*.ini`;

    and asserts each is in `DefaultServerSources` with every `ServerEnv` flag on, and that every listed file is shipped. A new program that logs to `/srv/logs` without a source then fails CI.
  - `TestServerSourcesFollowEnv`: with built-in PostgreSQL and ClickHouse off and external VictoriaMetrics (the HA case), the list has no `postgresql.log`, `clickhouse-server.log` or `victoriametrics.log`. Nomad off means no `nomad-server.log`.
  - `TestEnableOtelPushesServerCollectorWithoutReconnect`: the server's pmm-agent connects with OTEL off, so the collector and its sources exist but `sendSetStateRequest` leaves the collector out; after OTEL is turned on, the next state update for that pmm-agent includes the `otel-collector` process.
  - `TestEnsureServerOtelCollectorIdempotent` (`testdb`): calling it twice gives one collector and 13 sources (Nomad off), each with the plain path `/srv/logs/<file>`.
  - `TestEnsureServerOtelCollectorKeepsAdminChanges` (`testdb`): after the first call, change `nginx.log` to `nginx_access` and remove the `grafana.log` source. After the second call `nginx.log` still has `nginx_access`, and there is no `grafana.log` source.
  - `TestEnsureServerOtelCollectorFollowsComponents` (`testdb`): Nomad on adds `nomad-server.log`; Nomad off removes it; Nomad on again adds it back.
  - `TestEnsureServerOtelCollectorSeedsNewDefault` (`testdb`): with a recorded list that lacks one default, the call creates exactly that one.
- [ ] **Step 2: Run them.** `cd managed && go test ./models/ ./services/otel/ ./services/agents/ -run 'ServerSources|EnsureServerOtel|ServerLogSourceSeed'`. Expected: FAIL.
- [ ] **Step 3: Implement** the source list, the seed table and the ensure hook.
- [ ] **Step 4: Run them again.** Same command, then `make prepare-pr`. Expected: PASS. Then on a Feature Build, after 2 minutes:
  ```bash
  docker exec pmm-server clickhouse-client -q "SELECT ServiceName, count() FROM otel.logs WHERE Timestamp > now() - INTERVAL 10 MINUTE GROUP BY 1"
  ```
  Expect one row per component, no nginx access lines, and a `SeverityText` set on each row. Then change `nginx.log` to `nginx_access` through the API, run `supervisorctl restart pmm-agent`, and check that the preset is still `nginx_access` and access lines arrive.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed/models managed/services/otel managed/services/agents/registry.go
  git commit -s -m "PMM-15575 Collect PMM Server's own logs"
  ```

### Task 9: Collector self-metrics into VictoriaMetrics

**Files:**
- Modify:
  - `managed/services/victoriametrics/scrape_configs.go`: `scrapeConfigsForOtelCollector`, following `scrapeConfigsForNomadAgent` (:131-156): scheme `http`, path `/metrics`, target `net.JoinHostPort(s.host, <listen_port>)`, with `node_id`, `agent_id` and `agent_type` labels from `mergeLabels`. It returns nothing when the row's `listen_port` is 0, as pmm-agent reports it while no process runs (Task 7b). It does not look at the status: pmm-agent keeps the port across restarts (Task 7), so a restart or a crash loop leaves the scrape config, and so the node's vmagent, untouched.
  - `managed/services/victoriametrics/prometheus.go`: a `case models.OtelCollectorType` in the agent switch of `AddScrapeConfigs`, next to the Nomad case (:285-292), which skips the row while `!settings.IsOtelCollectorEnabled()`; `AddScrapeConfigs` reads the settings once with `models.GetSettings(q)`. With OTEL off pmm-agent no longer reports the collector, so the row keeps its last port, and pmm-agent may hand that port to an exporter. Turning OTEL on or off already re-sends state to every pmm-agent, which rebuilds its vmagent config
  - `managed/services/victoriametrics/victoriametrics.go`: a server scrape of `127.0.0.1:4319`, job `otel-collector-server`, added next to the Nomad server scrape (:431-433) when `settings.IsOtelCollectorEnabled()`, built by `scrapeConfigForOtelCollectorServer(interval, pmmServerNodeName)` in `scrape_configs.go`. Its static labels are `instance` and `node_name`, both PMM Server's node name, `pmmServerNodeName` (`victoriametrics.go:411-414`), which is the pod's node id in pmm-ha; the other internal jobs set `instance` the same way (`scrape_configs.go:89,120`). So each pmm-ha pod's series stay apart, and plan 03's panels and alerts, grouped `by (node_name)`, name the pod
  - `managed/services/victoriametrics/scrape_configs_test.go` and `victoriametrics_test.go`

**Interfaces:**
- Consumes `OtelCollector.listen_port`, which pmm-agent reserves from its port range in Task 7, and the collector row's `push_metrics` and `node_id` (Task 3b).
- **Who scrapes the collector.** Its telemetry endpoint listens on loopback only, so the scraper must be on the same host:
  - **`push_metrics` true** (every node that isn't a PMM Server node): the row lands in that node's own vmagent config (`FindAgentsForScrapeConfig`, `managed/models/agent_helpers.go:656-684`), where the host is `127.0.0.1` (`prometheus.go:131-132`).
  - **`push_metrics` false** (every PMM Server node, also in HA with an external VictoriaMetrics): PMM Server scrapes the pmm-agent's node address (:133-138), which is `127.0.0.1` for its own node. In HA the existing rule skips agents on other server pods (:152-159).
  - The target's host always comes from `s.host`; nothing hard-codes `127.0.0.1`.

- [ ] **Step 1: Write the failing tests.**
  - `TestScrapeConfigOtelCollector`: a collector row with `push_metrics` and port 42001 appears in the vmagent config built for its pmm-agent, with target `127.0.0.1:42001`, path `/metrics` and the three labels, and not in PMM Server's own config.
  - `TestScrapeConfigOtelCollectorOnServerNode`: a collector row without `push_metrics`, on the PMM Server node, appears in PMM Server's own config with target `127.0.0.1:<port>`; the same with an HA pod's pmm-agent that has a `vmagent` row.
  - `TestScrapeConfigOtelCollectorWithoutProcess`: a row with port 0 gives no scrape config, and a row with port 42001 gives none while OTEL is off. A row with port 42001 gives the same scrape config with status `RUNNING`, `STARTING` and `WAITING`, so a status change never changes vmagent's config.
  - `TestInternalScrapeOtelServer` asserts `127.0.0.1:4319`, with `instance` and `node_name` both `pmm-server`, when OTEL is enabled, and no such job when it is disabled. With HA on, two services whose HA node ids are `pmm-ha-0` and `pmm-ha-1` give that job with `instance` and `node_name` equal to their own id, so the two pods' series differ.
- [ ] **Step 2: Run them.** `cd managed && go test ./services/victoriametrics/ -run Otel`. Expected: FAIL.
- [ ] **Step 3: Implement** both scrape configs.
- [ ] **Step 4: Run them again.** Same command. Expected: PASS. On a Feature Build, `otelcol_receiver_accepted_log_records_total` is queryable in VictoriaMetrics for a client node's collector and for the server collector.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed/services/victoriametrics
  git commit -s -m "PMM-15593 Scrape OTEL collector self-metrics"
  ```

### Task 10: Inventory type in the PMM UI, and telemetry

**Files:**
- In percona/pmm, modify the Inventory code in `ui/apps/pmm`. The Agents tab is rendered there, not in the Grafana fork. The fork's `public/app/percona/inventory/Inventory.types.ts` keeps an `AgentType` enum only to pick out pmm-agents, so there is no fork PR.
  - `ui/apps/pmm/src/types/agent.types.ts` (`AgentType`, :20-42): `otelCollector = 'otel-collector'`
  - `ui/apps/pmm/src/pages/inventory/agents/Agents.messages.ts` (`agentTypes`, :16-40): `[AgentType.otelCollector]: 'OTEL collector'`. The map is `satisfies Record<AgentType, string>`, so `make check-types` fails until the name is there.
  - `ui/apps/pmm/src/pages/inventory/Inventory.utils.ts` (`isAgentFailed`, :36-38): an `otel-collector` in `done` is not failed. It has no accepted log source (Task 7b), and without this rule its node shows the monitoring status Failed.
  - `ui/apps/pmm/src/pages/inventory/agents/Agents.test.tsx` and `ui/apps/pmm/src/pages/inventory/Inventory.utils.test.ts`
- In percona/pmm, modify `managed/services/telemetry/config.default.yml`. Add metrics:
  - `otel_collector_enabled` (from settings);
  - `otel_log_sources_count` (`SELECT count(*) FROM log_sources`);
  - `otel_daily_ingested_bytes`, through the ClickHouse telemetry datasource: `SELECT sum(bytes_on_disk) FROM system.parts WHERE database = '{{otel_database}}' AND active AND partition = toString(yesterday())`. `managed/services/telemetry/datasource_qandb_select.go`, which runs a config's query as written, replaces `{{otel_database}}` with the name from `--clickhouse-otel-name` first: no query names the database (D46).

- [ ] **Step 1: Write the failing test** in `Agents.test.tsx`: the Agents tab renders an agent of type `otel-collector` as "OTEL collector". In `Inventory.utils.test.ts`: `getAgentsMonitoringStatus` is `ok` for a running `node_exporter` with an enabled `otel-collector` in `done`, and `failed` with it in `waiting`. Run them with `cd ui/apps/pmm && pnpm exec vitest run src/pages/inventory`. Expected: FAIL.
- [ ] **Step 2: Implement** the type, the name and the rule. Run the test again, then `cd ui && make test && make lint && make format-check && make check-types`. Expected: PASS. Commit with `git commit -s -m "PMM-15572 Show the OTEL collector in Inventory"`.
- [ ] **Step 3: Write the failing test** for telemetry: extend the telemetry config test in `managed/services/telemetry` so it asserts the three new metric names load, and that the query runs with the configured database name. Run it. Expected: FAIL.
- [ ] **Step 4: Implement** the config entries. Run `cd managed && go test ./services/telemetry/`. Expected: PASS.
- [ ] **Step 5: Commit.**
  ```bash
  git add managed/services/telemetry
  git commit -s -m "PMM-15571 Report OTEL usage in telemetry"
  ```

### Task 10b: A data volume in the pmm-client Docker image

**Files:**
- Modify:
  - `build/docker/client/Dockerfile.el9`. After the copy of `/usr/local/percona/pmm` (:85-86), create `/usr/local/percona/pmm/data` owned by the image's user (uid 1002) and group 0, mode 0775: `install -d -o pmm-agent -g 0 -m 0775 /usr/local/percona/pmm/data`. A new named volume mounted there takes that owner and mode, and an arbitrary UID in group 0, as OpenShift runs it, can write it. The image ships no `journalctl` (D72): files copied from the builder stage carry no RPM metadata, so Trivy can't see their CVEs.
  - `documentation/`, in this PR (D36): the `docker run` flags, which are a read-only mount of each database log directory and a named volume for the collector's checkpoints and disk queue, `-v pmm-client-data:/usr/local/percona/pmm/data`, next to the existing `pmm-client-config` volume (`documentation/docs/install-pmm/install-pmm-client/docker.md:81`, `:112`, `:204`). Without it, recreating the container, an image upgrade included, loses up to 1 GiB of queued records and every checkpoint: file sources then skip what was written while the container was down (D31). The page also says that journald collection needs the packaged pmm-client (RPM or DEB) on the host: in a pmm-client container a journald source reports that `journalctl` isn't available. Also list what each Percona operator's pmm-client sidecar must mount, this volume included (PMM-15577).

**Interfaces:**
- Consumes `AddLogSource` (Task 3b). In the container, a journald source takes Task 6's `JOURNALD_UNAVAILABLE` path, because `otelRenderInput()` (Task 7) finds no `journalctl`.

- [ ] **Step 1: Write the failing check.** Run `docker run --rm --entrypoint stat percona/pmm-client:<fb-tag> -c '%u %g %a' /usr/local/percona/pmm/data`. Expected: FAIL, the directory is missing.
- [ ] **Step 2: Implement** the Dockerfile change.
- [ ] **Step 3: Run the check again.** Expected: `1002 0 775`. Then:
  - `docker run --rm --user 12345:0 -v pmm-client-data-test:/usr/local/percona/pmm/data --entrypoint touch percona/pmm-client:<fb-tag> /usr/local/percona/pmm/data/x` on a new volume succeeds.
  - On a CHAOS VM, run the container with the documented mounts: a database's log directory, read-only, in `log-sources.allowed-paths`, and the `pmm-client-data` volume. Add a file source for that log through the API, because `pmm-admin add logs` belongs to plan 04, Task 1 and comes later: `POST /v1/otel/log-sources` with that pmm-agent's id, the file kind and the log's path. Expect `LOG_SOURCE_STATE_COLLECTING`, and rows in `otel.logs`, within 1 minute (PMM-15577 AC).
  - A journald source added the same way reports `LOG_SOURCE_STATE_JOURNALD_UNAVAILABLE`.
  - Stop ClickHouse, append lines to the log, and recreate the container with the same volumes: after ClickHouse starts, those lines are in `otel.logs` once each.
- [ ] **Step 4: Commit.**
  ```bash
  git add build/docker/client/Dockerfile.el9 documentation
  git commit -s -m "PMM-15577 Add a data dir to the pmm-client image"
  ```

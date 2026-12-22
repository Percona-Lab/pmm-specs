# Script runs in pmm-agent: roadmap and shared contract

- **Spec:** [spec.md](../spec.md), ADRs in [adr/](../adr/README.md). Read the spec before any plan; the plans argue from it and do not repeat its evidence.
- **Code base:** percona/pmm `main` at `122590fc6` and percona/pmm-extensions `main` at `285f3c96dc`. "Today" and line numbers without a commit refer to those.
- **Epic:** [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976).
- **Marks:** [V], [I] and [D] as defined at the top of [spec.md](../spec.md): verified, inferred, and designed here but not built.

**Goal:** PMM Extensions runs its tasks on PMM Client hosts through pmm-agent, each run at most once and with its true outcome on record, and Nomad is gone from PMM in the same release.

## How to execute these plans

- The plans are written for an AI coding agent using the superpowers skills (`writing-plans`, `executing-plans`, `subagent-driven-development`). Engineers can read them as checklists; steps use checkbox (`- [ ]`) syntax.
- A full-depth plan is executed task by task.
- A task-level plan is expanded into a full-depth plan before it starts. The expansion is a pmm-specs PR with one named reviewer. It merges on the reviewer's approval, or after two working days in which the reviewer asked for no change, and then the plan may start. For [plan 04](04-extensions-executor.md) the reviewer is a maintainer of percona/pmm-extensions.
- **Nothing starts before the ADRs it rests on are Accepted.** Each plan names them. [ADR-02](../adr/ADR-02-job-type-on-the-jobs-channel.md) to [ADR-14](../adr/ADR-14-mixed-versions-and-nomad-removal.md) were accepted on 2026-12-14, so [plan 01 Task 1](01-agent-run-script.md#task-1-the-protocol-the-shared-limits-and-a-tree-that-builds) may start.
- **The prototype is a reference, not a base.** Branch `PMM-15696-proto` shows one way that worked. Each task is written again on the integration branch, test first. Copy a piece only where this folder says it is kept ([spec §7](../spec.md#7-what-the-prototype-is-and-what-changes)).

## Terms

- **Plan 0N:** a plan in this folder, by its number. **Step:** only a "Step N" checkbox inside a full-depth plan.
- **Run:** one execution of one script on one host. **Host:** a PMM node with a pmm-agent on it.
- **The caller:** PMM Extensions.
- **pmm-agent**, never just "agent". **Replica:** one pmm-managed instance; a server without HA has one.
- **Final state:** a state that never changes again ([spec §6.2](../spec.md#62-what-a-run-is)).
- **The integration branch:** `PMM-15976-script-runs` in percona/pmm.
- **Feature Build:** Jenkins builds PMM Server and Client images from the branches, through a draft PR in Percona-Lab/pmm-submodules.
- **Full-depth plan:** every task has its files, interfaces and checkbox steps. **Task-level plan:** tasks only, expanded before it starts.

## Plans and order

| Plan | Ticket | Repo | Needs | Depth |
|---|---|---|---|---|
| [01 The `run_script` job in pmm-agent](01-agent-run-script.md) | [PMM-15977](https://perconadev.atlassian.net/browse/PMM-15977) | percona/pmm | [ADR-02](../adr/ADR-02-job-type-on-the-jobs-channel.md), 03, 04, 06, 07, 08, 11 | Full-depth |
| [02 Run records and the API in pmm-managed](02-managed-runs-api.md) | [PMM-15978](https://perconadev.atlassian.net/browse/PMM-15978) | percona/pmm | [plan 01 Task 1](01-agent-run-script.md#task-1-the-protocol-the-shared-limits-and-a-tree-that-builds) (the protocol); [ADR-03](../adr/ADR-03-at-most-once.md), 04, 05, 09, 10, 12, 13 | Full-depth |
| [03 Host-side controls](03-containment.md) | [PMM-15979](https://perconadev.atlassian.net/browse/PMM-15979) | percona/pmm | [plan 01](01-agent-run-script.md); [ADR-06](../adr/ADR-06-stop-and-containment.md), 09, 12 | Task-level |
| [04 The executor in PMM Extensions](04-extensions-executor.md) | [PMM-15980](https://perconadev.atlassian.net/browse/PMM-15980) | percona/pmm-extensions | [plan 02 Task 1](02-managed-runs-api.md#task-1-the-api-definition-scriptsv1beta1scriptsservice) (the API definition); [ADR-08](../adr/ADR-08-script-content-inline.md), 09, 10, 11 | Task-level |
| [05 Switch-over](05-switch-over.md) | [PMM-15981](https://perconadev.atlassian.net/browse/PMM-15981) | both, and the docs | [plans 01](01-agent-run-script.md) to [04](04-extensions-executor.md); [ADR-14](../adr/ADR-14-mixed-versions-and-nomad-removal.md). Its last task, the merge into `main`, waits for [plan 06](06-verification.md)'s gate | Task-level |
| [06 Verification and release gate](06-verification.md) | [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982) | percona/pmm-qa, Feature Builds | [plans 01](01-agent-run-script.md) to [05](05-switch-over.md) and [07](07-remove-nomad.md); [ADR-13](../adr/ADR-13-high-availability.md) | Task-level |
| [07 Remove Nomad](07-remove-nomad.md) | [PMM-15983](https://perconadev.atlassian.net/browse/PMM-15983) | both, and the docs | [plans 01](01-agent-run-script.md) to [04](04-extensions-executor.md); [ADR-14](../adr/ADR-14-mixed-versions-and-nomad-removal.md). Same release as the rest | Task-level |
| No plan of its own: the follow-up of 07 that deletes the two flags 3.14.0 still accepts, the two clean-ups it runs at every start, and PMM Extensions' acceptance of old Nomad settings | [PMM-15984](https://perconadev.atlassian.net/browse/PMM-15984) | percona/pmm, percona/pmm-extensions | 3.14.0 shipped | — |

Order:
- [Plan 01 Task 1](01-agent-run-script.md#task-1-the-protocol-the-shared-limits-and-a-tree-that-builds) (the protocol) first. [Plan 02 Task 1](02-managed-runs-api.md#task-1-the-api-definition-scriptsv1beta1scriptsservice) (the API definition) can be written beside it.
- Then [plans 01](01-agent-run-script.md) and [02](02-managed-runs-api.md) in parallel. [Plan 03](03-containment.md) follows [plan 01](01-agent-run-script.md), and [plan 04](04-extensions-executor.md) follows [plan 02 Task 1](02-managed-runs-api.md#task-1-the-api-definition-scriptsv1beta1scriptsservice): both can run while [plans 01](01-agent-run-script.md) and [02](02-managed-runs-api.md) finish.
- [Plans 05](05-switch-over.md) and [07](07-remove-nomad.md) after [plans 01](01-agent-run-script.md) to [04](04-extensions-executor.md), in parallel in percona/pmm. In percona/pmm-extensions plan 07's branch is stacked on plan 05's. There is no release between them: Nomad leaves in the release that ships script runs ([ADR-14](../adr/ADR-14-mixed-versions-and-nomad-removal.md)).
- [Plan 06](06-verification.md) after both, on a Feature Build that has no Nomad in it.

**Security design review.** It reads this folder before [plan 02 Task 4](02-managed-runs-api.md#task-4-who-may-call) (the checks on who may call) and before [plan 03](03-containment.md). [Plan 01](01-agent-run-script.md) builds the process-group stop and the confined file read before the review; the review can change them. It looks at least at: who can start a run ([ADR-09](../adr/ADR-09-who-may-start-a-run.md)), which user a run gets ([ADR-07](../adr/ADR-07-run-as-user.md)), the switch on the host ([ADR-09](../adr/ADR-09-who-may-start-a-run.md)), what a run may be told to do ([spec §6.2](../spec.md#62-what-a-run-is)), where secrets travel and rest ([spec §6.6](../spec.md#66-records-and-retention), [§9.1](../spec.md#91-who-can-start-a-run)), file reads ([spec §6.7](../spec.md#67-the-api)), and what a stop and the start-up sweep reach ([ADR-06](../adr/ADR-06-stop-and-containment.md)). **Implementation review:** [plan 06](06-verification.md), on the code.

## Branch and PR rules

**percona/pmm.**
- One integration branch, `PMM-15976-script-runs`, cut from `main`. [Plans 01](01-agent-run-script.md) to [03](03-containment.md) and the pmm parts of [plans 05](05-switch-over.md) and [07](07-remove-nomad.md) open their PRs into it. It merges into `main` once, for the release that ships script runs, after [plan 06](06-verification.md)'s gate.
- The reason: `main` is released every three to six weeks, and a half-built job type or API must not ship in between.
- Keep the branch current: merge `main` into it at least weekly. Generated files are regenerated, never hand-merged.
- Default: one plan = one branch `PMM-<ticket>-<short-name>` = one PR. Titles are `PMM-<ticket> Short summary`, at most 50 characters. Sign off every commit (`git commit -s`). Review fixes are new commits.
- After a protocol, model or mock change: `make gen`, then `make check`. Before a PR: what the "Verifying a change" section of percona/pmm's `AGENTS.md` asks for each area touched. The plans point at that section and do not carry their own copy of it.

**percona/pmm-extensions.**
- [Plan 04](04-extensions-executor.md) lands on `main`. It is safe there: a task runs on the backend its row names, and the four seeded kinds keep `nomad` until [plan 05](05-switch-over.md) changes the seed.
- The PMM Extensions parts of [plans 05](05-switch-over.md) and [07](07-remove-nomad.md) merge into `main` only for the release that ships script runs, in the same window as percona/pmm's integration branch does. Plan 07's branch is stacked on plan 05's. Until they merge, [plan 06](06-verification.md)'s Feature Build takes PMM Extensions from the head of plan 07's branch, and percona/pmm's generated UI types are dumped from that branch too.
- Follow that repository's own rules for branches, commits and changelog fragments.

**Docs.** In the same PRs as the code they describe. User docs under `documentation/docs/` are published from the release branch, so they stay private until the release.

## Shared contract

Names that more than one plan uses. A plan that needs to change one changes it here first, through a pmm-specs PR.

### Protocol (`api/agent/v1/agent.proto`), plan 01 Task 1

| Name | Kind | Purpose |
|---|---|---|
| `StartJobRequest.RunScript run_script` | new member of the `job` oneof | The request of [spec §6.2](../spec.md#62-what-a-run-is): `files`, `command`, `env`, `start_within`, `max_output_bytes`, `keep_files_for`. The run's time limit is the existing `StartJobRequest.timeout` |
| `JobResult.RunScript run_script` | new member of the `result` oneof | `outcome` (enum), `exit_code`, `reason`, `dropped_output_bytes`, `started_at`, `finished_at` |
| `JobProgress.RunScript run_script` | new member of the `result` oneof | `started` (the process is running) and `logs` (chunks with `chunk_id`, `stream`, `data`, `dropped_before`: the bytes dropped just before the chunk, and `read_at`: when pmm-agent read the chunk) |
| `JobMessagesRequest` / `JobMessagesResponse` | agent to server, acknowledged | A batch of `JobProgress` and `JobResult` for `run_script` jobs. The response answers each item: stored, or discarded |
| `ListRunsRequest` / `ListRunsResponse` | server to agent | Every run id pmm-agent knows, with its phase (`waiting`, `running`, `delivering`), and the host facts: `user` and `enabled`. Sent on every connect, repeated until answered, after any start that got no answer, and again once the deadline of a start it could not yet judge has passed |
| `ReadRunFileRequest` / `ReadRunFileResponse` | server to agent | List `out/`, or read one file by offset and length |

All are additions. Field and oneof numbers are the next free ones at the time; [plan 01 Task 1](01-agent-run-script.md#task-1-the-protocol-the-shared-limits-and-a-tree-that-builds) checks them against `main` and against `buf breaking`.

Fields that must not reach a log carry the `sensitive` option: the values of `env`, the content of `files`, a chunk's `data` and the `data` of a file read. Log redaction on both sides covers string fields that carry it (`utils/logger/protobuf.go:120-166`), and [plan 01 Task 1](01-agent-run-script.md#task-1-the-protocol-the-shared-limits-and-a-tree-that-builds) adds bytes fields. Its tests format a request, a chunk and a file read as both sides log whole messages, which is at debug level.

### States

`pending`, `running`; final: `succeeded`, `failed`, `stopped`, `expired`, `prepare_failed`, `not_started`, `lost`. Nine states, seven final. A run that waits for a slot is `pending` with `queued_at` set, and a run that passed its time limit is `failed` with the limit as its reason. The transitions are in [spec §6.2](../spec.md#62-what-a-run-is). The API enum is `RunState` with the prefix `RUN_STATE_`.

### pmm-agent settings, plans 01 and 03

| Flag | Environment variable | `pmm-agent.yaml` | Default |
|---|---|---|---|
| `--scripts-enabled` | `PMM_AGENT_SCRIPTS_ENABLED` | `scripts.enabled` | false |

The switch is the only setting. A host runs scripts only after its owner has set it ([ADR-09](../adr/ADR-09-who-may-start-a-run.md)). The two per-host limits are constants beside the protocol, not flags.

Set by pmm-agent for every run: `PMM_RUN_ID`, `PMM_RUN_AGENT_ID` (this pmm-agent's id when the run started; the kill at the end of a run matches on it), `PMM_RUN_DIR` (the working directory, where `files` are) and `PMM_RUN_OUTPUT_DIR` (`out/` inside it). A request may not set a name that starts with `PMM_RUN_` or `LD_`, nor `PATH`.

### pmm-managed, plan 02

| Name | Value |
|---|---|
| API package | `scripts.v1beta1`, service `ScriptsService`, REST under `/v1/scripts` |
| Tables | `script_runs`, `script_run_logs`. A stop not yet delivered is the `stop_requested_at` column of `script_runs` |
| Version gate | `ScriptRunsSupportVersion` in `version/features.go`, set to the release that ships [plan 01](01-agent-run-script.md). While the integration branch builds under another version, [plan 02](02-managed-runs-api.md) says where the gate is set |
| Host in `StartRun` | `pmm_agent_id`. `ListHosts` gives it for a node name |
| Hearing of a run's end | The caller asks: `GetRun`, or `ListRuns` with `run_ids`. No call waits, and there is no cursor |
| Auth rule | `/v1/scripts`: admin. `/scripts.v1beta1.` gets the same rule as a safeguard; nginx does not expose it |
| The run's id | Chosen by the caller (a UUID). `StartRun` with an id that exists returns that record and starts nothing |
| Reasons for `not_started`, in the order they are checked | "pmm-agent is not connected"; "pmm-agent is too old to run scripts"; "script runs are not enabled on this host"; then what pmm-agent itself answered |
| Second token | Header `X-PMM-Scripts-Token`. Value: HMAC-SHA256, hex, keyed with PMM Server's token, which the two already share, over the label `pmm-managed-scripts-token`. pmm-managed's side of it is what `ResolveExtensions` returns (`managed/services/om/extensions_connection.go:42-66`); PMM Extensions' is `settings.EXTENSIONS_PMM_SERVER_TOKEN`, which [PMM-15911](https://perconadev.atlassian.net/browse/PMM-15911) adds (percona/pmm-extensions `app/core/config.py:855-861` at `8fe6bd1153`), not `settings.EXTENSIONS_INTERNAL_TOKEN`. One rule, in the bundle and outside it |
| Retention | 3 days after pmm-managed stored a run's final state (`final_at`), by a leader service |

### PMM Extensions, plan 04

| Name | Value |
|---|---|
| Backend value | `pmm_agent` in `TaskBackendEnum` |
| Settings | `TASKS.PMM_AGENT` (its own model). There is no default-backend setting: a task row keeps its own backend, and the four seeded kinds and a new task get `pmm_agent` once [plan 05](05-switch-over.md) has changed the seed |
| Hearing of a run's end | The 30 s sweep, by run id, and a 1 s check of the runs that are finishing |
| Time limit | PMM Extensions sends one with every run: 7 days, from one setting. No limit per task in the first release |
| Environment for payloads | `PMM_EXTENSIONS_TASK_TARGET`, `PMM_EXTENSIONS_TASK_DIR`, `PMM_EXTENSIONS_TASK_CONFIG_FILE`. No configuration in the environment |
| Step names in stored logs | Unchanged: `prepare-env`, `run-script` |
| Exit codes of the wrapper | Unchanged: 78 for "cannot be launched" |

### Limits

| Limit | Value | Where enforced |
|---|---|---|
| Names and content of `files` in one request | 1 MiB together, text; at most 64 files | pmm-managed, and again in pmm-agent |
| `command` and `env` together | 64 KiB | pmm-managed, and again in pmm-agent |
| A whole start request, as one message to pmm-agent | 3 MiB, under the 4 MiB the stream takes | pmm-managed |
| A request from pmm-managed to pmm-agent | 10 s to answer | pmm-managed |
| Run time (`timeout`) | default 24 h, at most 7 days | pmm-managed sets the default; pmm-agent enforces |
| Wait for a slot (`start_within`) | default 1 h, at most 24 h | pmm-managed and pmm-agent |
| Runs at once on a host / waiting | 16 / 64, constants. A run holds its place until its result is acknowledged | pmm-agent |
| Output queue on the host | 4 MiB a run, 32 MiB a host; beside it, the kept end of each run pmm-agent knows | pmm-agent |
| Stored output of one run (`max_output_bytes`) | default 16 MiB, at most 100 MiB | pmm-agent counts; pmm-managed refuses more |
| Stored output of all runs | Held to 1 GiB: the oldest finished runs' output goes first. Open runs' output is never deleted ([spec §13](../spec.md#13-risks-and-open-questions), [O6](../spec.md#13-risks-and-open-questions)) | pmm-managed's cleaner |
| The end of a run's output that is always kept | 64 KiB, or half of `max_output_bytes` when that is less | pmm-agent |
| `oom_score_adj` of a run | 1000, set before the program starts | pmm-agent |
| One batch of messages | 256 KiB | pmm-agent |
| Stop grace period | 5 s | pmm-agent |
| Shutdown | runs killed at once; 5 s for acknowledgments | pmm-agent |
| A run ended by a SIGTERM pmm-agent did not send | held 1 s before its result is built, so that a shutdown is seen first; a shutdown ends every hold at once | pmm-agent |
| The start-up sweep | 15 s in all | pmm-agent |
| `out/` kept after the end (`keep_files_for`) | default 1 h, at most 24 h | pmm-managed and pmm-agent |
| One file read | 2 MiB | pmm-managed and pmm-agent |

These are first values ([spec §13](../spec.md#13-risks-and-open-questions), [O3](../spec.md#13-risks-and-open-questions)). Each is a named constant in one place: the values that pmm-agent and pmm-managed both check are defined once, beside the protocol, and pmm-managed keeps only its own.

## Release gate

The release that ships script runs needs all of these, checked in [plan 06](06-verification.md):

- The gate tests of [spec §11](../spec.md#11-tests) pass on a Feature Build: every test except T8, which is run once and recorded, and T18, T19 and T21, which belong to parts that left the first release.
- The implementation security review has no open finding.
- An upgrade with a run in flight (T9) passes. It was not tested in the spike.
- A change of leader in PMM HA (T8) has been run once, and its result is on the ticket.
- T5 meets its bar with `OOMPolicy=continue` alone. If it does not, the control groups per run come back before the release ([ADR-06](../adr/ADR-06-stop-and-containment.md)).
- Memory on a database host with no run in flight is within 2 MiB of the same build with script runs not enabled.
- The removal of Nomad and the upgrade steps are in the release notes, and `documentation/docs/reference/nomad.md` no longer says that Nomad will remain.

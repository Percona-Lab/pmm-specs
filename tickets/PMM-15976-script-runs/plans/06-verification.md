# Plan 06: Verification and release gate (task level)

> Execution: see [00](00-roadmap.md#how-to-execute-these-plans). This plan is expanded into a full-depth plan, through a pmm-specs PR, before it starts.

**Goal:** Every gate test of [spec §11](../spec.md#11-tests) passes on a Feature Build that has no Nomad in it, against the spec's bar, posted before the run; the cases that can be automated stay as tests; the implementation security review has no open finding; and the roadmap's release gate is checked.

**Architecture:** No product code. Two kinds of evidence:
- **Automated tests** that keep running after the release: API tests in percona/pmm `api-tests/`, extending [plan 02](02-managed-runs-api.md)'s, and end-to-end tests in percona/pmm-qa.
- **Measured runs**: a result per case and per test host, with the build, the date, the bar, the raw readings and the verdict, posted on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982). A measured run is repeated in full whenever a PR into the integration branch changes the code it covers.

**Tech Stack:** Go API tests with the generated Swagger clients (`api-tests/AGENTS.md`); percona/pmm-qa's end-to-end suites and Jenkins jobs; Feature Builds ([00](00-roadmap.md#terms)); `/proc/<pid>/smaps_rollup` for memory; the host's firewall for network cuts; PMM HA on Kubernetes for T8.

**Spec:** [spec §11](../spec.md#11-tests), [§4](../spec.md#4-what-the-spike-measured), [§4.5](../spec.md#45-what-the-spike-left-open-for-the-pmm-agent-job), [§9.2](../spec.md#92-high-availability), [§10.3](../spec.md#103-old-and-new-together), [ADR-03](../adr/ADR-03-at-most-once.md), [ADR-06](../adr/ADR-06-stop-and-containment.md), [ADR-09](../adr/ADR-09-who-may-start-a-run.md), [ADR-13](../adr/ADR-13-high-availability.md), [ADR-14](../adr/ADR-14-mixed-versions-and-nomad-removal.md). Ticket [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982).

## Global Constraints

- **Needs:** the percona/pmm PRs of [plans 01](01-agent-run-script.md) to [05](05-switch-over.md) and [07](07-remove-nomad.md) merged into the integration branch `PMM-15976-script-runs`; the percona/pmm-extensions PRs of plans 05 and 07 approved, not merged (One build under test, below); and [ADR-13](../adr/ADR-13-high-availability.md) Accepted ([00](00-roadmap.md)).
- **The gate** is every row of [spec §11](../spec.md#11-tests) except T8, which is run once and recorded, and T18, T19 and T21, which belong to parts that left the first release. Their numbers are kept so that references stay valid.
- **One build under test.** Every measured run names the Feature Build it used (PMM Server image, PMM Client packages and image, PMM Extensions image). The plans 05 and 07 PRs of percona/pmm-extensions are not merged before the gate ([00](00-roadmap.md#branch-and-pr-rules)). So the PMM Extensions image is built from the head of [plan 07 Task 15](07-remove-nomad.md#task-15-pmm-extensions)'s branch, which is stacked on plan 05's and carries both, and each result names that commit. The two PRs merge without a change after the gate, or the cases they touch run again. A later PR into the integration branch that touches the code a case covers voids that case's result until it is run again.
- **The bar is the spec's, as written** ([Task 1](#task-1-cases-bars-and-how-each-is-driven)). It is posted on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982) before the case's first run and never changed after a run. A bar found wrong changes [spec §11](../spec.md#11-tests) through a pmm-specs PR first, and the case runs again. Where this plan adds a number that the spec does not give (how long a cut lasts, how many runs are queued), [Task 1](#task-1-cases-bars-and-how-each-is-driven) marks it as chosen here and says why.
- **Two test hosts, for every case** unless the case says otherwise: one installed from the rpm, with SELinux enforcing, and one installed from the deb, each with the Feature Build's `pmm-client` package under systemd, and with `scripts.enabled: true` in `pmm-agent.yaml` unless the case says otherwise. Below they are the rpm host and the deb host.
- **The spike's method, unchanged**, so that figures compare ([spec §4](../spec.md#4-what-the-spike-measured)):
  - Memory: the sum, over the processes of the thing measured on that machine, of `Pss` plus `SwapPss`, read 30 minutes after a restart unless the case says otherwise. PMM Extensions' own processes are left out.
  - Timing: 20 calls one after another, from a fresh client process on another machine, to a script on the rpm host, with nothing else running. The median is the measure; the slowest is recorded beside it.
  - Timed and compared-memory runs use machines with dedicated CPUs and nothing else running. Other cases may use machines of the same shapes on shared CPUs, and say so.
- **Machine shapes** as in the spike's final round [V, [spec §2](../spec.md#2-sources)]: PMM Server on a 4-CPU machine; the rpm host with 2 CPUs and 7.5 GiB; the deb host with 1 CPU and 1.9 GiB; each database host runs Percona Server 8.4 under write load. Results never name a provider, a host name or an address.
- **Who starts a run.** PMM Extensions is the caller, except in the cases that test the API itself or need a script PMM Extensions does not send: T5, T8, T12 and T13 call `/v1/scripts` directly, with an Admin credential and the second token. The tester obtains the token through [plan 02](02-managed-runs-api.md)'s test helper, which derives it on the test server and passes it to the tests as `-pmm.scripts-token` ([plan 02 Task 11](02-managed-runs-api.md#task-11-api-tests-the-component-guides-and-the-pr)).
- **Public results.** The rules of pmm-specs `AGENTS.md:25` apply: a finding that is a security weakness goes to the security review's channel ([Task 9](#task-9-implementation-security-review)), not into a public result.

## Review Focus

- **A bar paraphrased instead of copied.** Expected: [Task 1](#task-1-cases-bars-and-how-each-is-driven)'s "Bar" column is [spec §11](../spec.md#11-tests)'s text, word for word, and every added number sits in its own column, marked as chosen here ([Task 1](#task-1-cases-bars-and-how-each-is-driven)).
- **T2 needs a script still running at the hour.** The spike's 75-minute cut ended with no script running at the hour [V, [spec §4.3](../spec.md#43-behavior)]. Expected: one script is still printing when the cut passes 60 minutes ([Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22)).
- **T5's takes include repeats within one pmm-agent lifetime.** In the spike every repeat stopped the unit (5 of 5) [V]. Expected: of each host's 16 takes, at least 4 with each user are repeats without a pmm-agent restart ([Task 4](#task-4-what-a-run-leaves-behind-and-memory-t4-t5)).
- **A check that cannot fail.** On a packaged host systemd ends everything left in the unit when pmm-agent exits, whatever pmm-agent does. Expected: T3's and T4's process checks run on PMM Server's own pmm-agent, which supervisord signals alone, and the result for a packaged host says what it proves there ([Tasks 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) and [4](#task-4-what-a-run-leaves-behind-and-memory-t4-t5)).
- **T8 with a demoted leader that is still alive** keeps its agents ([spec §9.2](../spec.md#92-high-availability)). Expected: the case runs with the leader killed and with the leader demoted, and the second records where each stop went ([Task 7](#task-7-ha-leader-change-t8)).
- **The memory gate measures what script runs add, not noise.** Expected: three readings per footing; the gate uses their medians ([Task 6](#task-6-memory-and-timing-against-the-spike-t15-t17-the-memory-gate)).
- **A green automated suite that ran no case.** Expected: each automated case has a test ID, and the job's report lists it as run ([Task 2](#task-2-automated-tests)).

---

### Task 1: Cases, bars and how each is driven

**Files:** none in a code repository. The table below, the environments and the cut method are posted on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982) before any run.

**Interfaces:** none.

**Steps:**
- Post one entry per case and per test host, with the spec's bar, how the case is driven, where it lives, the task that runs it, and any number chosen here:

  | # | Bar, as written in [spec §11](../spec.md#11-tests) | Driven by | Where | Chosen here, and why |
  |---|---|---|---|---|
  | T1 | Each ran once; every line stored; the record states the true outcome | PMM Extensions | measured, [Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) | Scripts of 900 and 2,400 lines, one ending inside the 20-minute cut and one after it: the spike's scripts, so that the result compares [V] |
  | T2 | The same | PMM Extensions | measured, [Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) | A cut of at least 75 minutes, with one script still printing at minute 60: the case the spike did not reach |
  | T3 | Every record is final and says lost; nothing ran twice. On PMM Server's own pmm-agent, which supervisord signals alone, no process of a run is left. On a packaged host systemd's clean-up of the unit removes them whatever pmm-agent does, and the result says so | PMM Extensions | measured, [Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) | none |
  | T4 | (a) No process that carries the run's mark is alive 10 s after pmm-agent is back. (b) The other agent's process is alive 10 s after the packaged pmm-agent is back through its unit, and the sweep's log names only this agent's run | PMM Extensions | measured, [Task 4](#task-4-what-a-run-leaves-behind-and-memory-t4-t5) | (a) on PMM Server's own pmm-agent; (b) on a packaged pmm-agent running as root, with a containerised PMM Client on the same machine that has one marked process of its own |
  | T5 | Only that run is killed: not the database, not pmm-agent. The unit, the exporters and the other runs go on. 16 takes on each test host, 8 with each user. If the bar is not met, the control groups per run return ([§6.5](../spec.md#65-containment)) | `/v1/scripts` | measured, [Task 4](#task-4-what-a-run-leaves-behind-and-memory-t4-t5) | A script that allocates until the kernel kills it, the spike's [V] |
  | T6 | The run ends stopped after the reconnect | PMM Extensions | measured, [Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) | A cut of at least 5 minutes: the spike's cuts lasted about 9 and 12 s [V], too short to cross a pmm-managed restart and a reconnect |
  | T7 | The script is stopped after the reconnect; new work starts | PMM Extensions | measured, [Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) | none |
  | T8 | No run is lost or repeated; output is complete; a new run starts within 60 s of the change. Run once and recorded; not a gate | `/v1/scripts`, with `PMM_EXTENSIONS_TOKEN` set to one value on every replica | measured, [Task 7](#task-7-ha-leader-change-t8) | Runs that print for at least 15 minutes, plus 40 waiting: long enough to cross the change and the reconnect |
  | T9 | No run is lost or repeated; output is complete; a new run starts within 60 s of pmm-managed answering the API again | PMM Extensions | measured, [Task 5](#task-5-upgrades-t9-t24-t25) | none |
  | T10 | The host list says too old; a run for it is `not_started` | PMM Extensions | percona/pmm-qa, [Tasks 2](#task-2-automated-tests) and [8](#task-8-mixed-versions-and-stored-nomad-tasks-t10-t25-t26) | PMM Client 3.13.0: the release before the gate |
  | T11 | The host list says so, and a run for it is `not_started` with that reason. After `scripts.enabled` is set and pmm-agent is restarted, a run works | PMM Extensions | percona/pmm-qa, [Task 2](#task-2-automated-tests) | none |
  | T12 | 403 | `/v1/scripts` | `api-tests/scripts/` ([plan 02](02-managed-runs-api.md)), [Task 2](#task-2-automated-tests) | none |
  | T13 | Not found in the record, the logs of either side, the process list, or PostgreSQL. The file is gone from the host's disk when the run has ended | `/v1/scripts` | percona/pmm-qa, [Task 2](#task-2-automated-tests) | none |
  | T14 | pmm-agent's memory grows by no more than the run's 4 MiB bound and 8 MiB beside it; the record says how much was dropped, and holds the start and the end of the output | PMM Extensions | measured, [Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) | A 20-minute cut, as T1 |
  | T15 | 500 runs: no more than 0.02 MiB a run on the host. 1,700 runs: no more than 0.05 MiB a run on each host, and pmm-managed grows by no more than 30 MiB over them. The prototype read 0.010 MiB, 0.023 MiB and 15.2 MiB, each once, so each bar is about twice its reading. pmm-managed's level 30 minutes after the last run is recorded; the prototype was not read idle | PMM Extensions | measured, [Task 6](#task-6-memory-and-timing-against-the-spike-t15-t17-the-memory-gate) | pmm-managed's level before and after both read 30 minutes after the last run, as the method's idle reading |
  | T16 | Succeeds, with the history, the steps and the files as under Nomad. The two Python kinds need Python's `venv` module on the host; on a host without it the run reads as not launchable, with the reason | PMM Extensions | percona/pmm-qa, [Task 2](#task-2-automated-tests) | none |
  | T17 | At most 1.5 s median. The prototype measured 1.0 s with a check every second; Nomad takes 2.1 to 2.9 s today | PMM Extensions, with its check of finishing runs every second | measured, [Task 6](#task-6-memory-and-timing-against-the-spike-t15-t17-the-memory-gate) | A fetched script, sent inline, on the rpm host: the spike's 1.0 s case [V] |
  | T18 | Not in the first release: the Docker image of PMM Client is not a target for tasks | | | |
  | T19 | Not in the first release: it needs a control group per run | | | |
  | T20 | PMM Extensions' history shows the 40 lines | PMM Extensions | percona/pmm-qa, [Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) | none |
  | T21 | Not in the first release: there is no `run_as` | | | |
  | T22 | The host list says not answering within 30 s | system action | measured, [Task 3](#task-3-delivery-at-most-once-and-the-host-list-t1-t2-t3-t6-t7-t14-t20-t22) | none |
  | T23 | A finished run and its output are gone 3 days after pmm-managed stored its final state, and not before. A run from a host whose clock is a week behind is kept as long | system action | measured, [Task 2](#task-2-automated-tests) | see [Task 2](#task-2-automated-tests) |
  | T24 | The unit has the new line; the exporters keep running; no metric has a gap longer than 30 s | system action | measured, [Task 5](#task-5-upgrades-t9-t24-t25) | none |
  | T25 | PMM Extensions closes the run as lost. A new task runs through pmm-agent once the client is upgraded and script runs are enabled on the host | PMM Extensions | measured, [Tasks 5](#task-5-upgrades-t9-t24-t25) and [8](#task-8-mixed-versions-and-stored-nomad-tasks-t10-t25-t26) | none |
  | T26 | Refused with the documented error | PMM Extensions | percona/pmm-qa, [Task 8](#task-8-mixed-versions-and-stored-nomad-tasks-t10-t25-t26) | none |

- Environments:
  - **Single-node:** the machine shapes of the Global Constraints, PMM Server and PMM Extensions from the Feature Build images.
  - **HA:** PMM HA with three replicas on Kubernetes from the Feature Build, `PMM_EXTENSIONS_TOKEN` set to one value on every replica ([spec §9.2](../spec.md#92-high-availability)), the two database hosts outside the cluster connecting through its load balancer.
  - **Container hosts:** 15 containers of the spike's derived image [V], with script runs enabled in each, for the 1,700-run half of T15. They are a test rig for load, not a supported target: PMM's own PMM Client image is not a host for tasks ([spec §14](../spec.md#14-not-in-scope)).
- **Network cut:** traffic between the host and PMM Server dropped at the host's firewall, in both directions, for the case's length; the exact commands are part of each result.

### Task 2: Automated tests

**Files:**
- Modify: `api-tests/scripts/scripts_test.go`, `api-tests/scripts/helpers_test.go` (created by [plan 02 Task 11](02-managed-runs-api.md#task-11-api-tests-the-component-guides-and-the-pr))
- Modify: `api-tests/AGENTS.md` (the test organization table, `:26-36`: a `scripts/` row)
- Create: a script-runs suite in percona/pmm-qa's end-to-end tests; its path, tag and job follow that repository's layout and are fixed in the expansion [I: percona/pmm-qa is not part of this plan's code base]

**Interfaces:**
- Consumes: [plan 02](02-managed-runs-api.md)'s `scriptsClient`, `waitFinal` and the `-pmm.scripts-token` flag [`PMM_SCRIPTS_TOKEN`] ([plan 02 Task 11](02-managed-runs-api.md#task-11-api-tests-the-component-guides-and-the-pr)).

**Steps:**
- **In `api-tests/scripts/`**, add only what [plan 02](02-managed-runs-api.md)'s tests lack. [Plan 02](02-managed-runs-api.md) already covers T12 (`TestScriptsTokenRequired`), the request limits (`TestRunValidation`, `TestRunFileModes`), `not_started` for a pmm-agent that is not connected (`TestRunNotConnected`), a stop on a final run (`TestStopRun`) and the absence of the API without `PMM_ENABLE_EXTENSIONS`. Add:
  - `TestRunStartWithinDefault`: a request without `start_within` reads back 1 h;
  - `TestRunUnreadableSecret`: on a server started with `PMM_ENABLE_EXTENSIONS` whose secret file cannot be read, every `/v1/scripts` route answers as an unknown path does, and pmm-managed's log has the error. The test skips unless a flag names such a server.
  - Read the result from `go test` or `make api-test`, not `make test`, which exits 0 on failure (`api-tests/AGENTS.md:66`) [V].
- **In percona/pmm-qa**, against a Feature Build with real database hosts:
  - **T10:** a host with PMM Client 3.13.0.
  - **T11:** a host whose `pmm-agent.yaml` has no `scripts.enabled`, which is the default; then `scripts.enabled: true` and a restart of pmm-agent, and a run succeeds. Also: the flag and the environment variable each enable it.
  - **T13:** a secret in a file of mode 0600; the record, both sides' logs, the process list during the run, and a dump of `script_runs` and `script_run_logs` are searched for it, and the host's disk under pmm-agent's `TempDir` after the run has ended.
  - **T16:** each of the four kinds on both hosts; on a host without Python's `venv` module the two Python kinds read as not launchable, with the reason, until the module is installed, and then succeed.
  - **T20:** a stop of a run that has written 40 lines; the history shows 40.
  - **T26:** a stored task that is a Nomad job: refused, with the documented error. The API refuses to create one on this build, so the test writes the row into the tasks database itself; [Task 8](#task-8-mixed-versions-and-stored-nomad-tasks-t10-t25-t26) runs the upgrade case.
- **T23, measured:** on a Feature Build, move `final_at` of one finished run back by 3 days plus one hour and of another by 3 days minus one hour, in PostgreSQL, and set the `finished_at` of a third, just finished, a week back, as a host with a wrong clock would report it; after the next cleaner pass the first run and its output are gone and the other two are kept. The cleaner's own rule is [plan 02](02-managed-runs-api.md)'s unit test.
- Run each automated case once as part of the measured campaign too, and post its result with the others.

### Task 3: Delivery, at most once, and the host list (T1, T2, T3, T6, T7, T14, T20, T22)

**Files:** none; results on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982).

**Interfaces:** none.

**Steps:**
- Run **T1**, then **T2**, on both hosts at once, with [Task 1](#task-1-cases-bars-and-how-each-is-driven)'s scripts.
- Run **T3**: `systemctl restart pmm-agent` with 16 running and 40 waiting. Record each record's final state and reason ("pmm-agent was stopped"; none may read `failed` with "killed by signal", [plan 01 Task 9](01-agent-run-script.md#task-9-shutdown-reload-and-temporary-files)), a process list at 10 s, a count of executions per run from the scripts' own marks, and how long the stop took: pmm-agent kills every run at once and waits at most 5 s for acknowledgments ([00](00-roadmap.md#limits)). During the spike its shutdown blocked for about 90 s with a run in flight [V, [spec §4.5](../spec.md#45-what-the-spike-left-open-for-the-pmm-agent-job)].
- Run T3 on PMM Server's own pmm-agent: `supervisorctl restart pmm-agent` with runs in flight on the server's node ends inside supervisord's `stopwaitsecs = 10` (`managed/services/supervisord/pmm_config.go:188`) [V], with no SIGKILL in `/srv/logs/pmm-agent.log`. Supervisord signals pmm-agent alone (no `stopasgroup`, `pmm_config.go:180-192`) [V], so this is where the process check means something: a process list at 10 s shows no process of a run. On the packaged hosts the same list is empty because systemd cleans the unit, and the result says so.
- Record, beside T3: a reload of pmm-agent's configuration with runs in flight ends none of them.
- Run **T6**: stop a run while its host is cut off; restart pmm-managed during the cut; end the cut.
- Run **T7**: snapshot PMM Server, start a run, restore the snapshot while the run is in flight; after the reconnect, start a new run and record that it succeeds. The spike did not try new work after a restore [V].
- Run **T14**: a script prints 1 GiB during a 20-minute cut. Read pmm-agent's memory every 30 s through the cut, and the record's dropped bytes and the first and last lines kept.
- Run **T20** as a measured run as well as in percona/pmm-qa: in the spike the product kept 0 of the 40 lines written before a stop ([spec §3.3](../spec.md#33-what-today-gets-wrong)) [V].
- Run **T22**: drop the host's traffic silently (no reset) and read the host list every 5 s.

### Task 4: What a run leaves behind, and memory (T4, T5)

**Files:** none; results on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982).

**Interfaces:** none.

**Steps:**
- Check per host first: `systemctl show pmm-agent -p OOMPolicy` reads `continue` on the packaged hosts ([plan 03](03-containment.md)). RHEL-compatible 8, whose systemd ignores the line, is not one of the two test hosts; its result is recorded beside the gate.
- Run **T4** in two halves:
  - **(a) What the sweep removes**, on PMM Server's own pmm-agent, which supervisord signals alone: start a run whose child leaves its session (`setsid`), and `kill -9` the server's pmm-agent. Process list at 10 s after it is back: no process with this pmm-agent's mark. Record what the sweep logged.
  - **(b) What the sweep leaves alone**, where the sweep can see the other agent's processes: a packaged pmm-agent running as root on a test host, with a run in flight so that the sweep has a run directory to act on, and beside it a containerised PMM Client with a marked process of its own. `kill -9` the packaged pmm-agent and let the unit bring it back. Process list at 10 s: the other agent's process alive. The sweep's log names only this agent's run. PMM Server's own pmm-agent cannot run this half: it is not root and has its own PID namespace, so it sees no process of another container.
- Record, beside T4, the accepted limit: the same with a child that also clears its environment (`env -i`) survives on PMM Server's own pmm-agent, and is ended by systemd on a packaged host ([spec §6.5](../spec.md#65-containment)).
- Run **T5**: 16 takes per test host through `/v1/scripts`, 8 with pmm-agent as root and 8 with its package user. Per take record: which processes the kernel killed; the run's `oom_score_adj` (1000, [00](00-roadmap.md#limits)); whether the unit's `MainPID` changed; how long any stop of the unit lasted; whether the database and the exporters kept answering; the state and reason of every other run in flight. `OOMPolicy=continue` without `Delegate=` was not one of the spike's takes [V, [spec §6.5](../spec.md#65-containment)], so every take here is new evidence. [Plan 03 Task 1](03-containment.md#task-1-the-unit-line-and-the-measurement-behind-it) ran the same takes before it was merged; this is the release run.
- **If T5's bar is not met,** the release does not ship as designed: the control groups per run come back through a pmm-specs PR ([ADR-06](../adr/ADR-06-stop-and-containment.md)).

### Task 5: Upgrades (T9, T24, T25)

**Files:** none; results on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982).

**Interfaces:** none.

**Steps:**
- Run **T9**: PMM Server upgraded from one Feature Build of the integration branch to a later one that adds a database migration, with a run in flight on each host. The spike tested a restart and a kill of pmm-managed, never an upgrade with a schema migration [V, [spec §4.5](../spec.md#45-what-the-spike-left-open-for-the-pmm-agent-job)].
- Run **T24**: upgrade the `pmm-client` package on the rpm host and on the deb host from 3.13.0 to the Feature Build, with exporters running. Read the unit's settings (`systemctl show pmm-agent`), the exporters' state, and the longest gap in each exporter's series in VictoriaMetrics, against the 30 s of the bar. Record that script runs are not enabled after the upgrade.
- Run **T25**: PMM Server 3.13.0 with PMM Extensions and Nomad as documented today, a task in flight through Nomad, then the upgrade to the Feature Build. PMM Extensions closes the run as lost at its first start, with the reason of [plan 05 Task 1](05-switch-over.md#task-1-pmm-extensions-runs-its-tasks-through-pmm-agent), and its stored output still reads. Then upgrade the client and enable script runs on the host: the next run of the same task goes through pmm-agent. Before the host is enabled, the task fails with the host's reason.

### Task 6: Memory and timing against the spike (T15, T17, the memory gate)

**Files:** none; results on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982).

**Interfaces:** none.

**Steps:**
- Compare against the spike's figures, all from its final round [V, [spec §4](../spec.md#4-what-the-spike-measured)]:

  | Measure | Spike figure for the pmm-agent job | Its footing |
  |---|---|---|
  | pmm-agent at rest, Rocky / Ubuntu | about 42 / 39 MiB | 30 minutes after a restart |
  | Each run in flight, Rocky / Ubuntu | 0.69 / 0.47 MiB | 5 runs at once on Rocky, 3 on Ubuntu; the run's shell and script counted; pmm-agent not root |
  | Growth over 500 runs on one host | 0.010 MiB a run: pmm-agent 41.0 → 46.0, 46.1 after 40 minutes; 500 of 500 in 125 s | the package's non-root user, 4 callers |
  | 1,700-run backlog over 15 container hosts | container hosts +0.023 MiB a run; pmm-managed 115.8 before, 131.0 at the end (+15.2 over 1,695 runs), not read idle afterward | 2 callers through PMM Extensions |
  | 12 hours, one script that never ends | pmm-agent 38.4 to 38.6 MiB on the idle host, 36.7 to 36.9 on the run host; pmm-managed 72.5 to 74.1 | shared CPUs |
  | One call through PMM Extensions | 1,004 ms median, 1,193 ms slowest | a fetched script; PMM Extensions checking once a second |
  | The same, with a check on each run | 316 ms median (182 to 460 ms) | a mechanism of about 25 lines that helps only a task sent in the API request itself; not built in the first release |
- Run **T15**: 500 runs on one host, then the 1,700-run backlog. Read pmm-managed idle before the backlog and 30 minutes after its last run.
- Run **T17** with the method of the Global Constraints: PMM Extensions as the caller, with its check of finishing runs every second in place ([plan 04](04-extensions-executor.md)). The measure is the median of 20; the bar is 1.5 s. Time the command kind beside it, as a recorded result: the spike's build did not carry it [V].
- Run the **memory gate** ([00](00-roadmap.md#release-gate)): pmm-agent on each database host, no run in flight, 30 minutes after a restart, with `scripts.enabled: true` and without it, on the same build and host. Three readings each; the medians differ by at most 2 MiB.
- Record **pmm-managed at rest** as a result, not a gate: the Feature Build and the `main` it was cut from, on one footing. The spike has no such pair ([spec §4.1](../spec.md#41-memory)) [V].
- Record **12 hours**: a script that prints a line a second for 12 hours on the deb host, with its daily automatic upgrade left on. Memory every 10 minutes and the run's outcome; a pmm-agent restart by the upgrade ends the run `lost`, with the output to that point kept.

### Task 7: HA leader change (T8)

**Files:** none; the result on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982). T8 is run once and recorded. It is not a release gate: PMM Extensions cannot be deployed on PMM HA today, so no supported set-up reaches this path, and it becomes a gate in [PMM-15287](https://perconadev.atlassian.net/browse/PMM-15287) ([ADR-13](../adr/ADR-13-high-availability.md)).

**Interfaces:** none.

**Steps:**
- Use [Task 1](#task-1-cases-bars-and-how-each-is-driven)'s HA environment; drive every call through `/v1/scripts` with the second token derived from the shared `PMM_EXTENSIONS_TOKEN`. Start runs on both hosts that print for at least 15 minutes, plus 40 waiting.
- Run it with the **leader killed**: delete the leader pod. Record how long the hosts took to reconnect, that the check of [spec §6.4](../spec.md#64-reconnect-and-lost-runs) ran on the new leader, and the time from the change to a new run that starts.
- Run it with the **leader demoted, still alive**: force a leader change without killing the pod. Agents may stay on the demoted replica (`managed/cmd/pmm-managed/main.go:1024-1029`, commented out) [V]. Record each call's answer while the agents are on the follower, and that a stop sent then is held and delivered later ([spec §9.2](../spec.md#92-high-availability)).
- Check that retention ran on one replica only: after the case, the leader's cleaner log shows a pass and the followers' show none.

### Task 8: Mixed versions and stored Nomad tasks (T10, T25, T26)

**Files:** the T10 and T26 tests of [Task 2](#task-2-automated-tests); otherwise results on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982).

**Interfaces:** none.

**Steps:**
- Run the rows of [spec §10.3](../spec.md#103-old-and-new-together) that mix versions; the spike tested no mix ([spec §4.5](../spec.md#45-what-the-spike-left-open-for-the-pmm-agent-job)) [V]. [Plan 07 Task 16](07-remove-nomad.md#task-16-acceptance-old-and-new-together) runs every row of that table on its own Feature Build; these are the release runs of the rows that touch tasks:

  | Server | Hosts | Expected |
  |---|---|---|
  | Feature Build | one host on the Feature Build with script runs enabled, one on PMM Client 3.13.0 | The new host runs tasks; the old one is "too old" in the host list and its runs are `not_started` (T10). Its Nomad client stops at the first state update (`agent/agents/supervisor/supervisor.go:574-611`) [V]; monitoring on both hosts is unaffected |
  | Feature Build | one host on the Feature Build where script runs are not enabled | "script runs are not enabled on this host" in the host list; its runs are `not_started` (T11) |
  | PMM Server 3.13.0 | one host on the Feature Build | Monitoring works. The server asks for a Nomad client that the new pmm-agent no longer has; the stub reports it done and logs why once, and nothing retries ([plan 07 Task 9](07-remove-nomad.md#task-9-pmm-agents-supervisor-the-nomad-case-becomes-a-stub)) |
- PMM's upgrade order is server first [I, [spec §10.3](../spec.md#103-old-and-new-together)]; the last row is the case where it was not followed.
- Run **T25**'s second half on the first row: a new task runs through pmm-agent once the client is upgraded and script runs are enabled on the host.
- Run **T26**: a stored task that is a Nomad job, created on PMM 3.13.0 before the upgrade (a `nomad` task cannot be created on this build, [plan 07 Task 15](07-remove-nomad.md#task-15-pmm-extensions)), is refused: 400 on the execute route, and a FAILED history with the message on a periodic run.

### Task 9: Implementation security review

**Files:** none in a code repository; findings through the review's own channel, with a closed or accepted state recorded on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982) by reference only.

**Interfaces:** none.

**Steps:**
- Run it on the integration branch after [plans 05](05-switch-over.md) and [07](07-remove-nomad.md) are merged into it, so it covers the side-car wiring and the code that ships.
- Cover at least the design review's list in [00](00-roadmap.md#plans-and-order), now against the code:
  - who can start a run: nginx's `auth_request` rule for `/v1/scripts`, and the rule for `/scripts.v1beta1.` that nginx does not expose; the second token, its derivation from PMM Server's token, its constant-time compare, the 403; the API with no token for PMM Extensions ([ADR-09](../adr/ADR-09-who-may-start-a-run.md));
  - which user a run gets: pmm-agent's own, with `HOME` from the host's user database, and no way for a request to name another ([ADR-07](../adr/ADR-07-run-as-user.md));
  - what a run may be told to do: the command list, the refused environment names (`PMM_RUN_*`, `LD_*`, `PATH`), file modes (owner bits only), and the limits and where each is enforced ([spec §6.2](../spec.md#62-what-a-run-is), [00](00-roadmap.md#limits));
  - where secrets travel and rest: `env` values and `files` content through pmm-managed's memory, the run directory's mode and the removal of its files at the end of a run, log redaction on both sides with whole messages logged at debug level, a run's output and file bytes hidden there too, and what `script_runs` stores ([spec §6.6](../spec.md#66-records-and-retention));
  - file reads and the listing: opened without following links, then checked on the open file to be a regular file with a link count of 1, in `out/` only ([spec §6.7](../spec.md#67-the-api));
  - acceptance of a message only from the pmm-agent a run was sent to ([spec §6.3](../spec.md#63-delivery-of-output-and-results));
  - what a stop and the sweep reach: the unit's line, `oom_score_adj`, the end-of-run kill by the mark, the start-up sweep and its limit to this pmm-agent's own runs (only after a life that left run directories, by their run ids, older processes only, the pidfd, the time budget), and the documented limit for a child that leaves its session and clears its environment ([ADR-06](../adr/ADR-06-stop-and-containment.md));
  - the host switch `scripts.enabled`: off by default, read only from the host's own flags, environment and file, never set by the server; and how pmm-managed sets it for PMM Server's own pmm-agent ([spec §9.1](../spec.md#91-who-can-start-a-run));
  - the side-car: where the service-account token and PMM Server's token come from, and that neither reaches a supervised program's environment ([plan 05 Task 3](05-switch-over.md#task-3-side-car-wiring-pmm-endpoint-token-and-the-second-token)).
- Close or accept every finding in writing before [Task 10](#task-10-release-gate). A code finding is fixed on its own branch from the integration branch, with a PR into it, and re-checked by the reviewer; a design finding first changes the spec or an ADR through a pmm-specs PR.

### Task 10: Release gate

**Files:** none; the gate's record on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982).

**Interfaces:** none.

**Steps:**
- Check each line of the roadmap's [release gate](00-roadmap.md#release-gate), with a link to its evidence:
  - The gate tests pass on the current Feature Build ([Tasks 2](#task-2-automated-tests) to [8](#task-8-mixed-versions-and-stored-nomad-tasks-t10-t25-t26)): every row of [spec §11](../spec.md#11-tests) except T8, T18, T19 and T21. A result older than the last PR that touched its code does not count.
  - The implementation security review has no open finding ([Task 9](#task-9-implementation-security-review)).
  - T9 passes ([Task 5](#task-5-upgrades-t9-t24-t25)).
  - T8 has been run once, and its result is on the ticket ([Task 7](#task-7-ha-leader-change-t8)).
  - T5 meets its bar with `OOMPolicy=continue` alone ([Task 4](#task-4-what-a-run-leaves-behind-and-memory-t4-t5)).
  - Memory on a database host with no run in flight is within 2 MiB of the same build with script runs not enabled ([Task 6](#task-6-memory-and-timing-against-the-spike-t15-t17-the-memory-gate)).
  - The removal of Nomad and the upgrade steps are in `documentation/docs/release-notes/next.md`, and `documentation/docs/reference/nomad.md` no longer says that Nomad will remain ([plan 05 Task 7](05-switch-over.md#task-7-release-notes-and-api-docs), [plan 07 Task 13](07-remove-nomad.md#task-13-docs-and-release-notes)).
- Post every recorded result that is not a gate (T8, pmm-managed at rest, the command kind's time, the 12-hour run, the reload, the accepted limit of T4), each with a sentence on what it means for the release.
- When every line is checked, tell the owner of [plan 05 Task 9](05-switch-over.md#task-9-merge-the-integration-branch-into-main) that the merge may go ahead.

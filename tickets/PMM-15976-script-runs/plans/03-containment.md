# Plan 03: Host-side controls (task level)

> Execution: see [00](00-roadmap.md#how-to-execute-these-plans). This plan is expanded into a full-depth plan, through a pmm-specs PR, before it starts.

**Goal:** A host runs scripts only after its owner has enabled them there. A memory kill of one run no longer stops the whole pmm-agent unit. pmm-agent ends what a run leaves behind when the run ends, clears the left-overs of its own previous life at start-up without touching another pmm-agent's runs, and reports the user it runs as and whether script runs are enabled in `ListRunsResponse`.

**Architecture:** One line in PMM Client's systemd unit, `OOMPolicy=continue`, keeps the unit running through a memory kill. pmm-agent's place in the control-group tree does not change, and no run gets a control group of its own in the first release ([ADR-06](../adr/ADR-06-stop-and-containment.md)). Every run carries the mark `PMM_RUN_ID` and this pmm-agent's id, `PMM_RUN_AGENT_ID`, in its environment ([plan 01](01-agent-run-script.md)). At the end of a run pmm-agent kills every process that still carries the run's mark. At start-up, before the first run, it stops the marked processes of its own previous life: only when that life left run directories, matched by their run ids, older than itself, held by a pidfd, within a budget of 15 s. `scripts.enabled` is a check in the `Manager` of [plan 01](01-agent-run-script.md) (`agent/runner/scripts`). `oom_score_adj` 1000 is set on every run by [plan 01 Task 4](01-agent-run-script.md#task-4-the-run-directory-the-process-and-the-stop); this plan does not repeat it. In PMM Server one thing changes: the command line of PMM Server's own pmm-agent, which `pmm-managed-init` writes, gets the switch where the scripts API is on, decided by the same function pmm-managed uses.

**Tech Stack:** Go 1.27, `golang.org/x/sys/unix` (`PidfdOpen`, `PidfdSendSignal`), `github.com/prometheus/procfs`, systemd unit settings, rpm and deb packaging.

**Spec:** [spec §6.5](../spec.md#65-containment), [§6.8](../spec.md#68-the-host-list) (`user`, `enabled`), [§9.1](../spec.md#91-who-can-start-a-run) (the host switch), [§11](../spec.md#11-tests) T3, T4, T5, T11, T24; [ADR-06](../adr/ADR-06-stop-and-containment.md), [ADR-09](../adr/ADR-09-who-may-start-a-run.md), [ADR-12](../adr/ADR-12-host-list.md). Ticket [PMM-15979](https://perconadev.atlassian.net/browse/PMM-15979).

## Global Constraints

- Starts after [plan 01](01-agent-run-script.md)'s second PR is merged into `PMM-15976-script-runs`. Branch `PMM-15979-host-controls` from it; one PR into it ([00](00-roadmap.md#branch-and-pr-rules)).
- The security design review reads this folder before this plan starts ([00](00-roadmap.md#plans-and-order)). [ADR-06](../adr/ADR-06-stop-and-containment.md), [ADR-09](../adr/ADR-09-who-may-start-a-run.md) and [ADR-12](../adr/ADR-12-host-list.md) are Accepted first.
- **No control group per run, no `Delegate=`, no `memory_max`, no `run_as`.** Each is additive and waits for a measurement or a caller ([spec §14](../spec.md#14-not-in-scope)). pmm-agent never writes to a control group.
- **A host that does not enable script runs runs as it does today.** The one thing that reaches every PMM Client host on upgrade is the unit line of [Task 1](#task-1-the-unit-line-and-the-measurement-behind-it).
- **The sweep touches only this pmm-agent's own runs.** Two pmm-agents on one machine do happen, and a root pmm-agent can read every process's environment ([spec §6.5](../spec.md#65-containment)).
- **What this plan promises.** It bounds accidents and ordinary children. A child that leaves its session and clears its environment survives a stop; on a packaged host systemd ends it with the unit. That is accepted for the first release ([ADR-06](../adr/ADR-06-stop-and-containment.md)).
- The names and settings come from the [shared contract](00-roadmap.md#shared-contract): `--scripts-enabled`, `PMM_AGENT_SCRIPTS_ENABLED`, `scripts.enabled`, default false; `PMM_RUN_ID` and `PMM_RUN_AGENT_ID` as the mark; the reasons of `not_started`, word for word; the host facts of `ListRunsResponse` as [plan 01 Task 1](01-agent-run-script.md#task-1-the-protocol-the-shared-limits-and-a-tree-that-builds) defines them.
- Tests that need root, or a second pmm-agent's processes, skip themselves when the environment does not offer them, and say why. They stay within the agent's 80 s per package (`agent/Makefile:64`).
- Every task ends with its own commit, `PMM-15979 Short summary` (at most 50 characters), signed off. `make gen` and `make check` after any generated change; before the PR, the checks of percona/pmm's `AGENTS.md`, "Verifying a change" ([00](00-roadmap.md#branch-and-pr-rules)). The sketches follow the repository's rules: no named results, no comment beside a line.

## Review Focus

- **A run fills the host's memory (T5: 16 takes per test host, 8 with a root pmm-agent and 8 with its package user).** Expected: the run is killed, and not the database or pmm-agent; the unit, the exporters and the other runs go on. `oom_score_adj` 1000 ([plan 01](01-agent-run-script.md)) makes the kernel pick the run first, and `OOMPolicy=continue` keeps the unit running. This was not measured in the spike; [Task 1](#task-1-the-unit-line-and-the-measurement-behind-it) measures it before the rest of this plan is built.
- **A marked process of another pmm-agent on the same machine.** Expected: the start-up sweep leaves it alone, also when this pmm-agent is root and the other one runs in a container.
- **A run whose child left its session (T4), after `kill -9` of pmm-agent.** Expected: no process that carries the run's mark is alive 10 s after pmm-agent is back.
- **A PID that was reused between the scan and the signal.** Expected: never signaled.
- **A stuck left-over.** Expected: start-up goes on after 15 s, and the log says what was left.
- **A host where script runs are not enabled, which is the default (T11).** Expected: every `StartJobRequest{run_script}` is refused with the reason; `ListRunsResponse.enabled` is false; no message from the server can change it; the sweep runs only if a previous life left a run directory.
- **A host that never ran a script.** Expected: the start-up sweep finds no run directory and reads no other process's `/proc/<pid>/environ`.
- **PMM Server's own pmm-agent.** Expected: script runs are enabled there exactly when pmm-managed has a token for PMM Extensions; `pmm-managed-init`, which writes the command line, and pmm-managed decide it with the same function ([Task 5](#task-5-the-host-switch)).
- **An upgrade from a 3.13 package (T24).** Expected: the new unit is in force after the package's own restart, and script runs are not enabled until the owner sets the switch.

---

### Task 1: The unit line, and the measurement behind it

**Files:**
- Modify: `build/packages/config/pmm-agent.service` (today `[Service]` holds `Type=simple`, `ExecStart`, `Restart=always`, `RestartSec=2s`) [V]
- Read, not changed: `build/packages/rpm/client/pmm-client.spec` (installed at :129, listed as `%config` at :213, `daemon-reload` and start on upgrade at :163-166), `build/packages/deb/rules` (`dh_systemd_start --restart-after-upgrade` at :75-76), `build/scripts/build-client-packages:374` (the deb copy of the unit)

**Interfaces:**

```
[Service]
OOMPolicy=continue
```

**Steps:**
- **Measure first.** `OOMPolicy=continue` without `Delegate=` was not one of the spike's takes ([spec §6.5](../spec.md#65-containment)). On a Feature Build of [plan 01](01-agent-run-script.md) with the line added as a drop-in, run T5 as [plan 06](06-verification.md#task-4-what-a-run-leaves-behind-and-memory-t4-t5) does: a run that fills the host's memory, 16 takes on each test host, 8 with pmm-agent as root and 8 with its package user, and of those at least 4 with each user are repeats without a pmm-agent restart, because that is where the spike's failures were (5 of 5 repeats) [V]. After each take record which processes the kernel killed, whether the unit's `MainPID` changed, whether the exporters and the database are alive, the state of every other run in flight, and how long any stop of the unit lasted. Post the numbers on [PMM-15979](https://perconadev.atlassian.net/browse/PMM-15979).
- **What decides is T5's bar** ([spec §11](../spec.md#11-tests)): only the run that filled the memory is killed, and the unit, the database, the exporters and the other runs go on.
- **If the bar is not met,** stop here and say so on the ticket: the control groups per run come back with that measurement behind them ([ADR-06](../adr/ADR-06-stop-and-containment.md)), and this plan is expanded again.
- The same takes answer the question of how long a whole-unit stop lasts. The spike's 92 s match systemd's 90 s stop timeout plus `RestartSec=2s` [I]; with the 5 s shutdown of [plan 01 Task 9](01-agent-run-script.md#task-9-shutdown-reload-and-temporary-files) it should be a restart after a few seconds.
- Add the line. `OOMPolicy=` needs systemd 243 or later [I]. On a Feature Build, for each distribution the packages support (`documentation/docs/install-pmm/install-pmm-client/package_manager.md:25-28`: RHEL-compatible 8, 9, 10; Debian 12, 13; Ubuntu 22.04, 24.04, 26.04; Amazon Linux 2023), record on [PMM-15979](https://perconadev.atlassian.net/browse/PMM-15979): `systemctl show pmm-agent -p OOMPolicy` and `systemctl --version`.
- Expected [I, not measured]: RHEL-compatible 8 has systemd 239. Its systemd logs a warning for the unknown `OOMPolicy=` line and ignores it, so a memory kill can still stop the unit there. The docs say so ([Task 6](#task-6-packaging-upgrade-notes-and-docs)).
- Check that both packages put the new unit in force on upgrade: rpm runs `daemon-reload` and starts the unit in `%post` (:163-166), deb restarts it after upgrade. A host whose owner edited the packaged unit: rpm treats it as `%config` (without `noreplace`), so the package's unit replaces it and the edited copy is kept as `.rpmsave` [I, rpm behavior]. Write that in the upgrade notes ([Task 6](#task-6-packaging-upgrade-notes-and-docs)).
- Commit `PMM-15979 Keep the unit up through a memory kill`.

### Task 2: The start-up sweep, of this pmm-agent's own runs

**Files:**
- Create: `agent/runner/scripts/sweep_linux.go`, `agent/runner/scripts/sweep_other.go` (`//go:build !linux`), test `agent/runner/scripts/sweep_linux_test.go`
- Read first: `agent/commands/leftover_vmagent_linux.go` on `main` of percona/pmm, the sweep pmm-agent already has for a left-over vmagent [V]. This task follows it.
- Modify: `agent/commands/run.go` (once per process, before `scripts.New`, which clears the run directories)

**Interfaces:**

```go
// leftRuns returns the names of the run directories under base (<TempDir>/run-script/) that a
// previous life left. A missing base is an empty set.
func leftRuns(base string) (map[string]struct{}, error)

// sweepMarked stops the processes that a previous life of this pmm-agent left: those whose
// environment carries a PMM_RUN_ID in runIDs, and that started before startedBefore. It returns how
// many it stopped and how many were still alive when the budget ended. With no runIDs it reads nothing.
func sweepMarked(ctx context.Context, procRoot string, runIDs map[string]struct{}, startedBefore uint64, l *logrus.Entry) (int, int)
```

**Steps:**
- **Only after a life that ran scripts.** `run.go` reads `leftRuns` before `scripts.New` clears the directory. When it is empty the sweep does not run, so a host that never ran a script never reads another process's environment ([Global Constraints](#global-constraints)). The kill at the end of a run comes before anything in its directory is removed ([Task 3](#task-3-the-end-of-a-run)), so a run that ended has no marked process left, even while its `out/` is kept until `keep_files_for` passes; its name in the set matches nothing.
- **Only its own.** A process matches when its `/proc/<pid>/environ` has a `PMM_RUN_ID=` entry whose value is one of those directory names. Run ids are UUIDs that the caller generates, so a marked process of another pmm-agent does not match. `PMM_RUN_AGENT_ID` is not used here: a run started before a forced `pmm-agent setup` changed the id is still this install's own, and is found. A process's working directory or the path in its environment is not used for the match: a packaged pmm-agent and a containerised one use the same path in two mount namespaces, while each reads the names from its own `TempDir`.
- **Only older processes.** A process is stopped only when its start time (field 22 of `/proc/<pid>/stat`) is before this pmm-agent's own, so a sweep that runs late cannot hit a run of the current life.
- **No PID reuse.** Each process is held by a pidfd from the moment it is matched, and signals go through the pidfd. Where `pidfd_open` is missing (Linux before 5.3), the start time is read again before every signal.
- **A time budget.** SIGTERM, then SIGKILL after the stop grace period, and the whole sweep ends after 15 s (`RunScriptSweepBudget`). What is still alive then is logged with its PID and run id, and start-up goes on.
- It runs before the first run, whether script runs are enabled or not: the previous life may have had them enabled, and the directories are the evidence, not the switch.
- A non-root pmm-agent can read only its own user's `environ`, so that is all it finds there.
- A `<TempDir>` that changed between the two lives hides the old directories, and their processes are left alone. That is accepted.
- Tests:
  - with run directories `A` and `B` left: a `sh -c 'exec sleep 300'` started with `PMM_RUN_ID=A` is gone whatever its `PMM_RUN_AGENT_ID`; one with `PMM_RUN_ID=C` is left alone; one without the mark is left alone;
  - with no run directory left, the sweep opens no `environ` file (a fake `procRoot` that fails the test on any read);
  - a matching process that started after `startedBefore` is left alone;
  - with a fake `pidfdOpen` that fails, the start-time check is used and a process whose start time changed is not signaled;
  - a process that ignores SIGTERM is killed; with the budget set to 1 s and a process that cannot be killed (a fake), the sweep returns and reports it.
- Commit `PMM-15979 Sweep this agent's left-over runs`.

### Task 3: The end of a run

**Files:**
- Modify: `agent/runner/scripts/process_linux.go`, `agent/runner/scripts/manager.go`
- Test: `agent/runner/scripts/process_linux_test.go`

**Interfaces:** none new.

**Steps:**
- **The end of a run, however it ends:** after [plan 01](01-agent-run-script.md)'s kill of the process group, pmm-agent kills every process whose environment still carries the run's `PMM_RUN_ID` and the `PMM_RUN_AGENT_ID` the run was started with, which the `Manager` keeps for each run, before the output readers' last 2 s. Nothing in the run directory is removed before this kill. This is what the prototype's `KillLeftovers` does (`agent/runner/jobs/run_script_job.go:347-373` on `PMM-15696-proto`) [V], with the agent's id added to the match and the pidfd rule of [Task 2](#task-2-the-start-up-sweep-of-this-pmm-agents-own-runs).
- A stop does the same after its grace period.
- A task that must leave a process running hands it to the service manager ([Task 6](#task-6-packaging-upgrade-notes-and-docs) documents it).
- Tests:
  - a stop reaches `setsid sleep 300 &`, and so does the end of a run that exits 0 with that child still running;
  - a marked process that carries another agent's id survives both;
  - a run started before `AgentID` changes is still reached by its stop and by its end;
  - `setsid sh -c 'exec env -i sleep 300' &` survives, and the test says that this is the accepted limit.
- Commit `PMM-15979 End what a run leaves behind`.

### Task 4: Report what the host can do

**Files:**
- Modify: `agent/runner/scripts/manager.go` (`ListRuns`), `agent/commands/run.go` (passes the user)
- Test: `agent/runner/scripts/manager_linux_test.go`

**Interfaces:** `ListRunsResponse.user` and `enabled` from [plan 01 Task 1](01-agent-run-script.md#task-1-the-protocol-the-shared-limits-and-a-tree-that-builds). [Plan 01](01-agent-run-script.md) reports `enabled` as true and leaves `user` empty.

**Steps:**
- `user`: the name of pmm-agent's effective user (`os/user.LookupId(strconv.Itoa(os.Geteuid()))`), or the number when it has no name. `ListHosts` shows it ([spec §6.8](../spec.md#68-the-host-list)).
- `enabled`: [Task 5](#task-5-the-host-switch).
- These travel in every answer to `ListRunsRequest`, which pmm-managed sends on every connect and repeats until answered ([spec §6.4](../spec.md#64-reconnect-and-lost-runs)); [plan 02](02-managed-runs-api.md) stores them.
- Test: the two fields after `New`, with and without `Enabled`.
- Commit `PMM-15979 Report host facts in ListRunsResponse`.

### Task 5: The host switch

**Files:**
- Modify: `agent/config/config.go` (a new `Scripts` struct with `Enabled bool \`yaml:"enabled,omitempty"\`` and its flag), `agent/runner/scripts/manager.go`, `agent/commands/run.go`, `documentation/docs/use/commands/pmm-agent.md` (the options table from :45)
- Modify: `managed/services/supervisord/pmm_config.go` (the command line of `[program:pmm-agent]`, :182), `managed/cmd/pmm-managed-init/main.go` (the parameters it passes to `supervisord.SavePMMConfig`, :73-89), `managed/services/om/extensions_connection.go` (the shared condition, below), `managed/cmd/pmm-managed/main.go` (the existing `ResolveExtensions` call, :1162)
- Modify: the golden files `managed/testdata/supervisord.d/pmm-db_disabled.ini` and `pmm-db_enabled.ini`, the two that hold `[program:pmm-agent]` [V]
- Test: `agent/config/config_test.go`, `agent/runner/scripts/manager_linux_test.go`, `managed/services/supervisord/pmm_config_test.go` (`TestSavePMMConfig`), `managed/services/om/extensions_connection_test.go`

**Interfaces:** `--scripts-enabled` / `PMM_AGENT_SCRIPTS_ENABLED` / `scripts.enabled`, a kingpin `Bool` without a default, so that `MergeFlags` keeps the file's value (`agent/config/config.go:403-425`) [V]. `scripts.Config` gains `Enabled bool`.

**Steps:**
- Until it is set, `Start` refuses every run with `script runs are not enabled on this host`, which pmm-managed records as `not_started` (T11). `ListRunsResponse.enabled` is false.
- This task also ends [plan 01](01-agent-run-script.md)'s interim rule: from here on pmm-agent reports the switch's real value, where [plan 01](01-agent-run-script.md) reports `enabled` as true so that the integration branch can run scripts between the two plans.
- The value is read when pmm-agent starts ([plan 01 Task 9](01-agent-run-script.md#task-9-shutdown-reload-and-temporary-files)); a change applies after a restart.
- The start-up sweep of [Task 2](#task-2-the-start-up-sweep-of-this-pmm-agents-own-runs) does not look at the switch: it runs where a previous life left a run directory.
- No message from pmm-managed changes it: the protocol has no field that sets it ([plan 01 Task 1](01-agent-run-script.md#task-1-the-protocol-the-shared-limits-and-a-tree-that-builds)), and pmm-agent reads it only from its flags, environment and `pmm-agent.yaml` ([spec §9.1](../spec.md#91-who-can-start-a-run)). The precedent is the allow-list of [PMM-15567 ADR-08](../../PMM-15567-otel/adr/ADR-08-file-read-trust.md).
- **PMM Server's own pmm-agent.** Its command line is in a template in pmm-managed's tree, but `pmm-managed-init` writes the file, once, at container start and before supervisord starts (`supervisord.SavePMMConfig`, called from `managed/cmd/pmm-managed-init/main.go:89`) [V]. PMM Server's token is resolved only in pmm-managed today (`om.ResolveExtensions`, `managed/cmd/pmm-managed/main.go:1162`) [V]. So the condition that turns the scripts API on ([plan 02 Task 4](02-managed-runs-api.md#task-4-who-may-call)) is evaluated in both binaries, by one function:
  - `om.ScriptsAPIEnabled(extensionsURL, token string, l *logrus.Entry) bool`, in `extensions_connection.go`: true when `ResolveExtensions` gives a URL and a non-empty token. pmm-managed calls it with its two flags, and builds the scripts service's `TokenSource` only when it is true. `pmm-managed-init` calls it with `PMM_EXTENSIONS_URL` and `PMM_EXTENSIONS_TOKEN`, which are those flags' only sources on PMM Server: the flags' `Envar` (`main.go:743-746`), and the `[program:pmm-managed]` command line sets neither (`pmm_config.go:163-168`) [V].
  - `pmm-managed-init` passes the result as the template parameter `ScriptsEnabled`, and the template adds `--scripts-enabled` to the pmm-agent command line when it is true.
  - The side-car's `SECRET_KEY` exists by then: the entrypoint runs `extensions-secrets` before `pmm-managed-init` (`build/docker/server/entrypoint.sh:268`, `:285`) [V].
  - Where the API is on, script runs are on for the server's own node; where it is off, the flag is absent. [Plan 02](02-managed-runs-api.md)'s `TestListHostsServerAgent` expects the server's node with `can_run`, and rests on this.
- **`pmm-admin config` does not pass the flag through** in the first release (`admin/commands/config.go:82-154` passes a fixed list) [V]. The YAML key, the flag of pmm-agent and the variable are the three ways to set it.
- Add the flag to the options table of `pmm-agent.md`.
- Tests:
  - the flag, the variable and the file each set it; a `pmm-agent setup` run through `MergeFlags` without the flag keeps `enabled: true` from the file; a refused start leaves no directory behind;
  - `TestScriptsAPIEnabled`, table-driven over the cases of [plan 02 Task 4](02-managed-runs-api.md#task-4-who-may-call): the side-car with a readable `SECRET_KEY`, and a URL with `PMM_EXTENSIONS_TOKEN`, are true; PMM Extensions not enabled, an unreadable `SECRET_KEY`, and a URL without a token are false. For each case the test also renders the config from the result and checks that `--scripts-enabled` is there exactly when the result is true, so the flag follows the API's condition and not only the template;
  - `TestSavePMMConfig` gains a case with `ScriptsEnabled` true, and the two golden files are updated.
- Commit `PMM-15979 Let a host's owner enable script runs`.

### Task 6: Packaging, upgrade notes and docs

**Files:**
- Modify: `documentation/docs/install-pmm/install-pmm-client/package_manager.md`, `documentation/docs/install-pmm/install-pmm-client/docker.md`, `documentation/docs/install-pmm/install-pmm-client/binary_package.md`, `documentation/docs/use/commands/pmm-agent.md`, `documentation/docs/release-notes/next.md`, `agent/AGENTS.md`

**Interfaces:** none.

**Steps:**
- **How to enable script runs on a host:** the YAML key `scripts.enabled` in `pmm-agent.yaml`, the flag `--scripts-enabled` and the variable `PMM_AGENT_SCRIPTS_ENABLED`; that a restart of pmm-agent applies it; that PMM Server cannot change it; and what enabling means: PMM Server can then run programs on the host as pmm-agent's user, which is root on a packaged install.
- **Upgrade:** an install that runs PMM Extensions tasks today enables the switch on each host once its client is upgraded. Tasks run there from then on, and the host list shows which hosts are left.
- **rpm and deb:** the unit gains one line; both packages reload and restart the unit on upgrade ([Task 1](#task-1-the-unit-line-and-the-measurement-behind-it)). Runs in flight at the upgrade end as lost ([ADR-03](../adr/ADR-03-at-most-once.md)). A host whose owner edited the unit: what rpm does with it ([Task 1](#task-1-the-unit-line-and-the-measurement-behind-it)), and that a drop-in under `/etc/systemd/system/pmm-agent.service.d/` survives upgrades. RHEL-compatible 8 ignores the line.
- **The binary tarball** (`build/scripts/install_tarball`) installs no unit [V]. The doc gives the line for a unit the owner writes.
- **The Docker image of PMM Client is not a supported target for tasks** ([spec §14](../spec.md#14-not-in-scope)). The image has no `python3` and no `sudo`, and runs as a non-root user (`build/docker/client/Dockerfile.el9`) [V]. The doc says so, and that script runs are not enabled there.
- **PMM Server's own pmm-agent** runs under supervisord (`managed/services/supervisord/pmm_config.go:180`) [V]; script runs are enabled there when PMM Extensions is ([Task 5](#task-5-the-host-switch)).
- **What a run may leave behind:** nothing that carries its mark. A task that must leave a process running hands it to the service manager; a task that restarts pmm-agent or upgrades PMM Client ends itself with it.
- **What the stop does not reach:** a process that leaves its session and clears its environment ([Task 3](#task-3-the-end-of-a-run)).
- **The release note:** one bullet under `## 📈 Improvements` in `next.md`, opening with the linked ticket key, as `documentation/AGENTS.md:173-197` asks: the unit line and why, and that script runs are off on a host until its owner enables them.
- **`agent/AGENTS.md`:** the package table entry of `runner/scripts` ([plan 01 Task 10](01-agent-run-script.md#task-10-the-guide-for-agents)) gains the sweep, the mark and the host switch.
- On a Feature Build, as [PMM-15979](https://perconadev.atlassian.net/browse/PMM-15979)'s own check before the PR (the release runs are [plan 06](06-verification.md)'s): an upgrade from the 3.13 package → the unit has the line and `enabled` is false; T5 as in [Task 1](#task-1-the-unit-line-and-the-measurement-behind-it); T4 in its two halves as [plan 06 Task 4](06-verification.md#task-4-what-a-run-leaves-behind-and-memory-t4-t5) runs them: (a) on PMM Server's own pmm-agent, (b) on a packaged pmm-agent running as root with a containerised PMM Client beside it; T11 before and after `scripts.enabled: true`. Record the numbers in the PR.
- Commit `PMM-15979 Document the host switch`. Then the PR `PMM-15979 Host-side controls for script runs` into the integration branch.

# ADR-06: Stop and containment: process group, mark and sweep

- Status: Accepted (2026-12-14), at the review of this design ([Percona-Lab/pmm-specs#25](https://github.com/Percona-Lab/pmm-specs/pull/25))
- Date: 2026-11-18
- Tickets: [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976)
- Planned in: [plans 01](../plans/01-agent-run-script.md) and [03](../plans/03-containment.md)

## Context

A stop has to end every process a run started, and one run's failure must not reach pmm-agent, the exporters or the other runs. pmm-agent is the monitoring agent: if it stops, the host's monitoring stops.

Jobs today end a process with SIGKILL to the direct child only [V]. The prototype does more: it starts the script in its own process group, kills the group on a stop (SIGTERM, 5 s, SIGKILL), kills the script when pmm-agent dies, and afterward kills every process that still carries the run's id in its environment. Tested [V]:

- An ordinary child, and a grandchild in its own session, are ended by a stop.
- A child that leaves its session **and** clears its environment survives: it was alive 30 s later with PID 1 as its parent.
- In the first round, in containers, children that left their session lived on after a hard kill of pmm-agent: 3 of 3 at 30 s. The prototype's code has no clean-up of processes at start.
- **A run that fills the host's memory.** The kernel always killed that run. In 9 of 15 takes that was all. In 6 of 15 the whole pmm-agent unit stopped, with every run in flight and the host's monitoring, for about 92 s: every repeat within one agent lifetime (5 of 5) and 1 of 10 first ones. The test ran pmm-agent as its non-root package user on the 2 GiB Ubuntu host; a root pmm-agent and the Rocky host were not taken. The packaged unit holds pmm-agent, the exporters and every run in one control group, and systemd's default is to stop a unit when the kernel kills something in it for memory.

The spike also tried the fix by hand, on Ubuntu 24.04 with systemd 255 and cgroup v2, as the non-root `pmm-agent` user [V]:
- As packaged, pmm-agent cannot create a control group, and a systemd scope asks for interactive authorization.
- With `Delegate=memory pids` in a drop-in, it can. systemd then reports `OOMPolicy=continue` for the unit. A run in a group of its own, killed by that group's 300 MiB limit, was killed alone in 2 of 2 takes; pmm-agent and the exporters kept running.
- With `OOMPolicy=stop` set beside it, the same kill stopped the whole unit, in one take.
- A run that fills the host's memory inside a group with no limit was not tried.

Nomad gives each run a control group on hosts where its client is root, and HTCondor has one per run [I].

## Options

1. **Process group and environment mark** (the prototype), with a sweep at start-up, a kill by the mark at the end of every run, and one unit line.
2. **A launcher on the host that reparents and tracks children**, as the spike's 110-line Python launcher does. Rejected: it needs Python 3.9 on every host, and it is one more process per run (6 to 8 MiB each in the spike).
3. **A transient systemd scope per run.** Rejected: it needs a privilege pmm-agent does not have when it is not root, and it ties the mechanism to systemd's D-Bus API.
4. **A control group per run, below pmm-agent's own, by delegation.** Not in the first release:
   - It changes every host. pmm-agent has never managed control groups. The packaged unit would delegate its group, and pmm-agent would move itself and the exporters into a child group at start-up, whether or not the host runs scripts.
   - The evidence is thin: 6 of 15 takes on a non-root pmm-agent on one 2 GiB host, the fix tried by hand in 2 takes, and no code.
   - Option 1 has to be built anyway, for PMM Server's own pmm-agent under supervisord, a tarball install, cgroup v1 and RHEL-compatible 8. With option 4 there would be two containment paths to write, test and document.
   - No caller needs a memory limit per run, which the groups partly exist to serve: PMM Extensions sends none.

## Decision

Option 1 for the first release. Option 4 returns if test T5 shows that it is needed.

**PMM Client's unit** gains one line:

```
OOMPolicy=continue
```

systemd's default is to stop a unit when the kernel kills something in it for memory; with this line the unit goes on. RHEL-compatible 8 ignores it.

**Every run:**
- starts in its own process group, with the mark `PMM_RUN_ID` and the pmm-agent's id, `PMM_RUN_AGENT_ID`, in its environment;
- gets `oom_score_adj` 1000: when the host itself runs out of memory, the kernel takes the run before the database or pmm-agent. A launcher sets it before the program's first instruction, so no child of a run is born without it;
- is stopped with SIGTERM to the process group, 5 s, then SIGKILL. A stop needs no free slot;
- when it ends, however it ends, has what is left of its process group killed, and every process that still carries its mark.

**At start-up** pmm-agent stops the marked processes that its previous life left, and only those. Two pmm-agents on one machine do happen (a database host that also runs PMM Server, a containerised PMM Client beside a packaged one, two tarball installs), and a root pmm-agent can read every process's environment. The sweep follows the one pmm-agent has for a left-over vmagent (`agent/commands/leftover_vmagent_linux.go` on `main` of percona/pmm; it is newer than the commit this folder pins) [V]:
- it runs only when this pmm-agent's `<TempDir>/run-script/` holds a run directory at start, so a host that never ran a script never reads another process's environment;
- it matches a process only when its `PMM_RUN_ID` names one of those directories. Run ids are UUIDs that the caller generates, so another pmm-agent's runs do not match, and a change of this pmm-agent's id does not hide its own;
- it stops only processes that started before this pmm-agent did;
- it holds each process by a pidfd, or checks its start time again before every signal;
- the whole sweep has a budget of 15 s.

## Consequences

- An ordinary child, and a grandchild in its own session, are ended by a stop, as the prototype showed.
- **Accepted:** a child that leaves its session and clears its environment survives a stop. On a packaged host it stays in the unit, and systemd ends it when pmm-agent exits or the unit stops. Test T19, which needs option 4, is not part of the first release.
- A task that must start a long-lived process hands it to the service manager.
- Leftovers of a pmm-agent that was killed are gone when it starts again, and another pmm-agent's runs on the same machine are not touched.
- **Not measured:** `OOMPolicy=continue` without `Delegate=` was not one of the spike's takes. Test T5 runs it, 16 takes on each test host, 8 with a root pmm-agent and 8 with its package user, of which at least 4 with each user are repeats without a pmm-agent restart, as the first task of [plan 03](../plans/03-containment.md), before the rest of that plan is built. If T5's bar is not met (anything other than the run itself is killed or stopped), option 4 comes back with that measurement behind it. It is additive then: a unit line, a host fact and an optional request field.
- **How long a whole-unit stop lasts [I].** The about 92 s of the 6 takes match systemd's 90 s stop timeout for a process that does not exit, plus the unit's `RestartSec=2s`. With the 5 s shutdown of [spec §6.3](../spec.md#63-delivery-of-output-and-results), a whole-unit stop becomes a restart after a few seconds, with the open runs recorded as `lost`. T5 measures it.
- PMM Client's unit changes by one line, for every install, on upgrade. pmm-agent's own place in the control-group tree does not change, so a host that does not enable script runs runs as it does today.
- There is no `memory_max` and no `contained` fact in the first release ([ADR-12](ADR-12-host-list.md)).
- Nothing here is a wall. A script that runs as pmm-agent's own user can do what that user can. The process group and the mark bound accidents and ordinary children.
- `OOMPolicy=` needs systemd 243 or later [I]. Rocky 9 and Ubuntu 24.04 have it; [plan 03](../plans/03-containment.md) lists what each supported distribution has.

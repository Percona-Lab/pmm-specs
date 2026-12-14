# ADR-07: Which OS user a script runs as

- Status: Accepted (2026-12-14), at the review of this design ([Percona-Lab/pmm-specs#25](https://github.com/Percona-Lab/pmm-specs/pull/25))
- Date: 2026-11-18
- Tickets: [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976)
- Planned in: [plan 01](../plans/01-agent-run-script.md), with [Task 7](../plans/01-agent-run-script.md#task-7-readrunfile-confined) for the file read

## Context

- Packaged pmm-agent runs as root: its systemd unit has no `User=` (`build/packages/config/pmm-agent.service`) [V]. The packages do create a `pmm-agent` user, which owns the files. In the Docker image of PMM Client, pmm-agent runs as uid 1002 [V].
- Under Nomad today a task runs as the Nomad client's user, which is pmm-agent's: root on a packaged install. Every step is started with an empty `User` [V, `app/tasks/db/seed.py` in percona/pmm-extensions].
- Tasks need it. A MySQL restore stops the server and rewrites its data directory. Setting up a MongoDB host installs packages. A task that needs root says so by putting `sudo` in front of its interpreter, and PMM Extensions warns when a host cannot elevate [V].
- pmm-agent starts no child as another user today [V]. The decision for PMM's OpenTelemetry collector is to start it as the `pmm-agent` user even when pmm-agent is root ([PMM-15567 ADR-08](../../PMM-15567-otel/adr/ADR-08-file-read-trust.md)).
- The spike ran the prototype mostly as a non-root pmm-agent, through a drop-in added for the test. Root work then went through a sudo rule that named a launcher. It also has a `run_as` field, about 30 lines, used in the first round on a root pmm-agent [V].

## Options

1. **Always pmm-agent's own user.** Parity with Nomad. On a packaged install every script is root, including the many that need less.
2. **Always the non-root `pmm-agent` user**, as the collector. Rejected: restores and installs stop working on every host until its owner adds sudo rules, and a sudo rule wide enough for those tasks gives little.
3. **pmm-agent's own user by default; a run may name another user.** Where this goes when a task needs less than root. Not in the first release: PMM Extensions would send no `run_as` when the release ships, so pmm-agent would look up users, hand over run directories and switch uid, gid and groups for a field that no task sets.
4. **A list of allowed users in `pmm-agent.yaml`.** Rejected for now: a root pmm-agent that may run a script as root gains nothing from being forbidden to run one as `mysql`. Naming a user is meant to lower a run's privileges.

## Decision

Option 1 for the first release. Option 3 comes with the first task that needs less than root; the field is additive.

- A script runs as the user pmm-agent runs as. A request cannot name another user.
- `HOME` is that user's home directory as the host's user database gives it. The packaged unit has no `User=`, and systemd sets `HOME` only for units that have one, so pmm-agent's own environment has none there.
- pmm-agent reports the user it runs as when it connects, and the host list shows it.
- The file read for a run opens files without following links and reads only regular files with a link count of 1 ([spec §6.7](../spec.md#67-the-api)).
- No launcher and no sudo rule ships with PMM Client. A host whose owner runs pmm-agent as another user gets scripts as that user; root work there is the owner's to allow.

## Consequences

- Tasks that need root keep working on packaged installs, with nothing to configure. This is today's behavior.
- A task cannot ask for less than root yet. Every task runs as it does today, and a task that does not ask for root is not moved to another user on its own, because it may depend on root today without saying so.
- On a packaged install, whoever can start a run can run a program as root on that host. [ADR-09](ADR-09-who-may-start-a-run.md) is what limits who that is, and a host runs scripts only after its owner has enabled them there.
- When option 3 is taken up, it needs: a root pmm-agent for such a run, a lookup of the user in the host's own user files, the run directory handed to that user, and a `not_started` reason for a pmm-agent that is not root. The spike's prototype has the field, in about 30 lines [V].
- A script is not sandboxed beyond its user and its process group: it sees the host's file system and network as that user does. [Spec §14](../spec.md#14-not-in-scope) lists this as out of scope.
- Open question [O2](../spec.md#13-risks-and-open-questions) of the spec asked whether the default should be the non-root user instead. The answer is no.

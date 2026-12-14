# ADR-14: Mixed versions, and the removal of Nomad in one release

- Status: Accepted (2026-12-14), at the review of this design ([Percona-Lab/pmm-specs#25](https://github.com/Percona-Lab/pmm-specs/pull/25))
- Date: 2026-11-18
- Tickets: [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976), [PMM-15696](https://perconadev.atlassian.net/browse/PMM-15696)
- Planned in: [plans 05](../plans/05-switch-over.md) and [07](../plans/07-remove-nomad.md), in one release

## Context

Nomad is in PMM since 3.2.0, and is named in 146 files of percona/pmm [V]. What is public about it:
- The environment variables `PMM_ENABLE_NOMAD` and five `PMM_NOMAD_GC_*`.
- The `/nomad/` endpoint, for admins, and RPC port 4647, which operators publish themselves.
- The agent type `AGENT_TYPE_NOMAD_AGENT`, the message `NomadAgent`, and their fields in the inventory API's list, get and change calls.
- A page of the documentation, which says that "Nomad will remain within PMM to provide infrastructure for upcoming enhancements" (`documentation/docs/reference/nomad.md:121`).

How PMM has retired things before [V]:
- Two features were removed with two minor releases of notice: VMware deployments, announced in 3.4.0 for 3.6.0, and upgrades from the UI, announced in 3.7.0 for 3.9.0.
- API fields are marked deprecated, or removed and their numbers reserved. No agent type has been retired in this repository's history, and `v1` packages take additions only.
- No general deprecation policy is written down.

What the code does at the edges [V]:
- PMM creates a `nomad-agent` row for every pmm-agent from 3.2.0 on, with no upper version.
- A server that stops sending the Nomad client's config makes an old pmm-agent stop its Nomad client. This is the path taken today when Nomad is disabled.
- An agent row of an unknown type makes the conversion to the API panic (`managed/services/converters.go:628-629`).
- The server's own pmm-agent is started with `--paths-nomad-data-dir`.
- Nothing deletes `/srv/nomad`, which holds Nomad's state and certificate material, or the data directory on each host.

Clients older than the release that ships the `run_script` job can run tasks only through Nomad.

## Options

1. **Remove Nomad in the release that ships script runs.**
2. **Keep both for good**, and let each install choose. Rejected: the license stays, and so does every cost of Nomad.
3. **Per host: Nomad for old clients, pmm-agent for new ones, in one install.** Rejected: two executors live at once in PMM Extensions, with two host lists to merge, for a state that lasts one release.
4. **Two releases: deprecate with a fallback for the whole install, then remove.** Rejected:
   - The fallback release is the hardest one to test, and the team is small. For that one release PMM would carry two executors side by side, a default-backend setting, the `PMM_ENABLE_NOMAD` half of the fallback, payloads that read two sets of names, and a rule for which executor finishes which run. The release after would carry shims for the fallback's own settings.
   - The fallback leads back to what [spec §3.3](../spec.md#33-what-today-gets-wrong) measured: scripts that run twice after a restart or a network cut, and the output before a stop lost. That is not a safe place to return to.
   - It gives no path per host. An install with one old client would either stay on Nomad as a whole or lose tasks on that host.

Also looked at, for PMM Extensions alone: **keeping the Nomad executor as an optional add-on** that is not installed by default. Not taken in this epic. PMM ships no Nomad from 3.14.0 on, and PMM Extensions is supported only as part of PMM, so no supported install could run the add-on and no test set-up would cover it. The license is not the reason: the executor is PMM Extensions' own code, and its client library is MIT.

## Decision

Option 1. The transition is manageable now: PMM Extensions is in Tech Preview, meant for testing and feedback, so adoption is low; Nomad is off by default; and eight release notes carry a Nomad CVE advisory whose standing advice is to keep it off ([spec §3.1](../spec.md#31-nomad-in-pmm-today)).

**The release that ships script runs (3.14.0) removes Nomad:**
- Nomad is removed from PMM Server, from PMM Client and from PMM Extensions. There is no default-backend setting and no fallback.
- A host whose client is below the version gate, or where script runs are not enabled, cannot run tasks, and the host list says why.
- A Nomad run that is in flight at the upgrade cannot finish under Nomad. PMM Extensions closes it as lost, and the upgrade notes say to let tasks finish first.
- pmm-managed deletes the `nomad-agent` rows at every start, and the type is hidden where agents are listed and converted for the API, so the conversion does not panic. The lookup of one agent by id still finds such a row, so the removal paths delete it like any other: a forced removal of a node walks every agent row of the node, and would fail on a row it cannot look up. One migration is not enough: in a rolling HA upgrade a replica still on the old version creates the rows again.
- In PMM Extensions `nomad` stays as a retired backend value: stored tasks that name it still load, list and delete, and running one is refused with a message. No row is rewritten.
- `AGENT_TYPE_NOMAD_AGENT`, `NomadAgent` and their fields stay in the API, marked deprecated, and are never returned.
- `PMM_ENABLE_NOMAD` and `PMM_NOMAD_GC_*` are read and ignored, with a warning at start-up.
- pmm-agent keeps a stub for the Nomad agent type: asked to start one, it reports it as done and logs why, so that a server older than the client does not make it retry.
- `/srv/nomad` is deleted by pmm-managed at start-up, and each host's Nomad data directory by the package scripts and the tarball installer.
- pmm-agent's two Nomad flags stay accepted, hidden and ignored. So the two places that pass them need not change in the same step.
- The release notes announce the removal, and the reference page is rewritten once. The upgrade steps: PMM Server with PMM Extensions, then the clients, then enable script runs on each host that should run tasks ([ADR-09](ADR-09-who-may-start-a-run.md)).

**The next release (3.15.0)** deletes the two hidden flags, and with them the two clean-ups that pmm-managed runs at every start: of the `nomad-agent` rows and of `/srv/nomad`. PMM Extensions stops accepting the Nomad settings of an older install, which it ignores with a warning in 3.14.0.

## Consequences

- No release of notice, where PMM's two precedents gave two. The only component of PMM that uses Nomad is PMM Extensions, and it gets the replacement in the same release. This closes open question [O4](../spec.md#13-risks-and-open-questions) of the spec.
- PMM never ships two executors, so there is one to test.
- **Given up:** a setting that routes around a defect in the new executor. The gate tests are the protection, and a defect found after the release is answered by a patch release, which a Tech Preview feature can afford.
- **Given up:** a Nomad run in flight at the upgrade is closed as lost.
- **Given up:** people who script against `/nomad/` lose it without a release of notice.
- A task needs a client at or above the gate, with script runs enabled on the host. An install that upgraded its server and not its clients loses tasks on those hosts, and sees the reason. Tasks work on a host as soon as its client is upgraded and scripts are enabled there.
- The inventory API keeps an agent type that no longer exists. That is the price of an API that only takes additions.

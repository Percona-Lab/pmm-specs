# Script runs in pmm-agent, and the removal of Nomad

- **Epic:** [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976). It follows the spike [PMM-15696](https://perconadev.atlassian.net/browse/PMM-15696), and belongs with [PMM-15254](https://perconadev.atlassian.net/browse/PMM-15254), "PMM Extensions (GA)".
- **Status:** design accepted on 2026-12-14. [ADR-01](adr/ADR-01-pmm-agent-replaces-nomad.md) to [ADR-14](adr/ADR-14-mixed-versions-and-nomad-removal.md) are accepted: pmm-agent replaces Nomad as the way PMM Extensions runs tasks on PMM Client hosts, and the design in this folder is how. The security design review is still to come ([roadmap](plans/00-roadmap.md#plans-and-order)). Nothing is implemented.
- **Changed after acceptance:** 2026-12-16, a chunk of output carries the time pmm-agent read it ([spec §6.3](spec.md#63-delivery-of-output-and-results)), and `script_run_logs` stores it ([ADR-05](adr/ADR-05-run-records-and-retention.md)). 2026-12-17, a run's output and the bytes of a file read are hidden in the message logs of both sides ([spec §9.1](spec.md#91-who-can-start-a-run)).
- **Target:** PMM 3.14.0, for script runs and for the removal of Nomad.
- **Prototype:** branch `PMM-15696-proto` in percona/pmm ([percona/pmm#6414](https://github.com/percona/pmm/pull/6414)). A reference only; it is not merged.
- **Repos touched:** percona/pmm (pmm-agent, pmm-managed, the API, packaging, documentation), percona/pmm-extensions, percona/pmm-qa.

| Plan | Ticket | Pull requests |
|---|---|---|
| [01 The `run_script` job in pmm-agent](plans/01-agent-run-script.md) | [PMM-15977](https://perconadev.atlassian.net/browse/PMM-15977) | — |
| [02 Run records and the API in pmm-managed](plans/02-managed-runs-api.md) | [PMM-15978](https://perconadev.atlassian.net/browse/PMM-15978) | — |
| [03 Host-side controls](plans/03-containment.md) | [PMM-15979](https://perconadev.atlassian.net/browse/PMM-15979) | — |
| [04 The executor in PMM Extensions](plans/04-extensions-executor.md) | [PMM-15980](https://perconadev.atlassian.net/browse/PMM-15980) | — |
| [05 Switch-over](plans/05-switch-over.md) | [PMM-15981](https://perconadev.atlassian.net/browse/PMM-15981) | — |
| [06 Verification and release gate](plans/06-verification.md) | [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982) | — |
| [07 Remove Nomad](plans/07-remove-nomad.md) | [PMM-15983](https://perconadev.atlassian.net/browse/PMM-15983) | — |
| Follow-up of [07](plans/07-remove-nomad.md), in 3.15.0: delete the two flags that 3.14.0 still accepts, the two clean-ups it runs at every start, and PMM Extensions' acceptance of old Nomad settings | [PMM-15984](https://perconadev.atlassian.net/browse/PMM-15984) | — |

| Path | Content |
|---|---|
| [spec.md](spec.md) | Analysis and design: why Nomad goes, what a replacement needs, what the spike measured for each option, the design in pmm-agent, pmm-managed and PMM Extensions, access and HA, the removal of Nomad, the tests, decisions, open questions |
| [adr/](adr/README.md) | [ADR-01](adr/ADR-01-pmm-agent-replaces-nomad.md) records the choice of pmm-agent. [ADR-02](adr/ADR-02-job-type-on-the-jobs-channel.md) to [ADR-14](adr/ADR-14-mixed-versions-and-nomad-removal.md) are the design decisions that follow |
| [plans/](plans/00-roadmap.md) | Roadmap, the shared contract and the release gate; [plans 01](plans/01-agent-run-script.md) and [02](plans/02-managed-runs-api.md) in full, [plans 03](plans/03-containment.md) to [07](plans/07-remove-nomad.md) at task level |

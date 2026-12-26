# Operations for MongoDB, as built on main

- **Epic:** [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299), "MongoDB Clusters Overview [Phase 1, MongoDB Operations MVP]". Phase 2 is [PMM-15350](https://perconadev.atlassian.net/browse/PMM-15350), open. The PMM Extensions side belongs with [PMM-15254](https://perconadev.atlassian.net/browse/PMM-15254), "PMM Extensions (GA)".
- **Status:** Describes Operations for MongoDB as merged on main at the two commits; the review checks it against the code, not the design. The commits are percona/pmm `22e4425987` and percona/pmm-extensions `32ba6094df`, both of 2026-12-17. It also describes the changes in the [map](#map-spec-items-tickets-and-pull-requests), which have not merged yet, at the head of the last pull request.
- **Shipped:** since PMM 3.10.0, whose release notes call it an early-access feature. The UI labels it a developer preview.
- **Repos touched:** percona/pmm (pmm-managed, the API, the UI, documentation), percona/pmm-extensions (the `om_inventory` and `om_bootstrap` apps, the side-car settings).

| Area | Tickets |
|---|---|
| First release: Fleet, Nodes, Automations, Settings, scans and installs | [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299) (pmm), [PMM-15326](https://perconadev.atlassian.net/browse/PMM-15326) (scans app), [PMM-15347](https://perconadev.atlassian.net/browse/PMM-15347) (install app), [PMM-15659](https://perconadev.atlassian.net/browse/PMM-15659) (the name Operations for MongoDB) |
| Install options | [PMM-15742](https://perconadev.atlassian.net/browse/PMM-15742) (administrator user), [PMM-15664](https://perconadev.atlassian.net/browse/PMM-15664) (bind address per member), [PMM-15764](https://perconadev.atlassian.net/browse/PMM-15764) (monitoring on the chosen port), [PMM-15713](https://perconadev.atlassian.net/browse/PMM-15713) (wait for mongod after a restart) |
| Install checks and supported releases | [PMM-15797](https://perconadev.atlassian.net/browse/PMM-15797), [PMM-15796](https://perconadev.atlassian.net/browse/PMM-15796) (pmm-extensions part), [PMM-15923](https://perconadev.atlassian.net/browse/PMM-15923) |
| Scans | [PMM-15665](https://perconadev.atlassian.net/browse/PMM-15665), [PMM-15687](https://perconadev.atlassian.net/browse/PMM-15687), [PMM-15775](https://perconadev.atlassian.net/browse/PMM-15775), [PMM-15860](https://perconadev.atlassian.net/browse/PMM-15860), [PMM-15880](https://perconadev.atlassian.net/browse/PMM-15880), [PMM-15974](https://perconadev.atlassian.net/browse/PMM-15974), [PMM-15683](https://perconadev.atlassian.net/browse/PMM-15683) |
| Fleet | [PMM-15712](https://perconadev.atlassian.net/browse/PMM-15712), [PMM-15767](https://perconadev.atlassian.net/browse/PMM-15767), [PMM-15801](https://perconadev.atlassian.net/browse/PMM-15801), [PMM-15805](https://perconadev.atlassian.net/browse/PMM-15805), [PMM-15806](https://perconadev.atlassian.net/browse/PMM-15806) |
| Access and the connection to PMM Extensions | [PMM-15698](https://perconadev.atlassian.net/browse/PMM-15698), [PMM-15699](https://perconadev.atlassian.net/browse/PMM-15699), [PMM-15825](https://perconadev.atlassian.net/browse/PMM-15825), [PMM-15861](https://perconadev.atlassian.net/browse/PMM-15861), [PMM-15772](https://perconadev.atlassian.net/browse/PMM-15772), [PMM-15671](https://perconadev.atlassian.net/browse/PMM-15671) |
| Texts | [PMM-15776](https://perconadev.atlassian.net/browse/PMM-15776) |
| Bugs found in the review of this folder, open | [PMM-16228](https://perconadev.atlassian.net/browse/PMM-16228) (pmm-extensions: a `..` segment in the data or log path), [PMM-16229](https://perconadev.atlassian.net/browse/PMM-16229) (pmm: registration picks an old inventory row) |

| Path | Content |
|---|---|
| [spec.md](spec.md) | What is on main: components and how they connect, the UI pages, the API and who may call it, the data on both sides, the flows (switch, topology, scans, install), how work reaches hosts, settings and limits, the support matrix, the tests, known limits, and pointers to work in flight |

## Map: spec items, tickets and pull requests

Changes to what this folder describes that have not merged yet. When a change merges, its ticket moves to the table of areas, and the **Code base** line of [spec.md](spec.md) moves to the merge commits.

| Spec item | Jira | percona/pmm | percona/pmm-extensions |
|---|---|---|---|
| Step scripts: the host's copy deletes itself before the step's commands run, and PMM Extensions removes expired copies on each dispatch and each read of a run ([§8](spec.md#8-how-work-runs-on-hosts), [§12](spec.md#12-tests)) | [PMM-16039](https://perconadev.atlassian.net/browse/PMM-16039) | none | [#1856](https://github.com/percona/pmm-extensions/pull/1856) open |
| Step scripts: PMM Extensions also removes expired copies on a timer ([§8](spec.md#8-how-work-runs-on-hosts), [§9](spec.md#9-settings-defaults-and-limits), [§12](spec.md#12-tests)) | [PMM-16241](https://perconadev.atlassian.net/browse/PMM-16241) | none | [#1882](https://github.com/percona/pmm-extensions/pull/1882) open |

The second pull request is stacked on the first:

| Pull request | Base branch |
|---|---|
| [percona/pmm-extensions#1856](https://github.com/percona/pmm-extensions/pull/1856) open | `main` |
| [percona/pmm-extensions#1882](https://github.com/percona/pmm-extensions/pull/1882) open | `PMM-16039-step-script-hygiene` |

**Keeping it current.** This folder covers PMM-15299 and the fixes and hardening of what is on main under PMM-15350. A change on main that changes behavior described here updates this folder through a pmm-specs pull request, in the same window as the code change. Move the commits in the **Code base** line of [spec.md](spec.md) to the new ones and re-check the line numbers it cites.

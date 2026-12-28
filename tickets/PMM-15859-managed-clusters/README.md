# MongoDB managed clusters

- **Epic:** [PMM-15859](https://perconadev.atlassian.net/browse/PMM-15859), "MongoDB Managed Clusters". It builds on Operations for MongoDB ([PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299), [the baseline](../PMM-15299-operations-for-mongodb/spec.md)).
- **Status:** In progress. Parts are built in open draft pull requests stacked on the feature branch `PMM-15859-managed-clusters`, and none is merged into it yet; the review of this folder is the design review of the epic, and the map below ties each spec item to its pull requests.
- **Target:** not set. The epic merges into `main` once, as one piece, after end-to-end tests that include the UI. Operations for MongoDB is a dev preview, so its API can change in one step.
- **Repos touched:** percona/pmm (pmm-managed, the `om` API, pmm-agent, the `om` UI plugin, developer docs), percona/pmm-extensions (`om_inventory`, `om_bootstrap`, `om_dbops`, `shared/om`, the tasks executor). No percona/pmm-qa change yet.

## Map: spec items, tickets and pull requests

Every pull request below is an **open draft**. None is merged into the feature branch or into `main`: the feature branch points at a commit of `main` in percona/pmm (`002d5d74b8`), and in percona/pmm-extensions at `c696f9d8a8`, `main`'s `c5fa98d869` plus one fix cherry-picked from `main`. The pull requests are stacked: each one targets the branch of the one below it, in the order of the [stack tables](#stack-order) after the map. The five pull requests of [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079) (percona/pmm#6510, percona/pmm#6537, percona/pmm#6575, percona/pmm-extensions#1855, percona/pmm-extensions#1867) land together.

| Spec item | Jira | percona/pmm | percona/pmm-extensions |
|---|---|---|---|
| Design inputs: member facts, control state, step guards, shard users, keyFile ([§2](spec.md#2-sources), D12 to D15) | [PMM-15896](https://perconadev.atlassian.net/browse/PMM-15896) (spike, done) | none | none |
| Data model ([§5](spec.md#5-data-model)) | [PMM-15960](https://perconadev.atlassian.net/browse/PMM-15960) | [#6500](https://github.com/percona/pmm/pull/6500) draft | none |
| Operation lifecycle, kinds, start gate, check sets, confirmation, locks, driver and fencing, history API, extension guide ([§6](spec.md#6-operations)) | [PMM-15961](https://perconadev.atlassian.net/browse/PMM-15961) | [#6501](https://github.com/percona/pmm/pull/6501) draft | none |
| Step contract, runs, dispatch receipts, executor adapter ([§7](spec.md#7-the-step-contract-between-pmm-managed-and-pmm-extensions), D4) | [PMM-15959](https://perconadev.atlassian.net/browse/PMM-15959) | none | [#1830](https://github.com/percona/pmm-extensions/pull/1830) draft; its first commit is also in [#1842](https://github.com/percona/pmm-extensions/pull/1842) draft |
| Locks and the external-writer seam ([§8](spec.md#8-locks-and-the-external-writer-seam)) | [PMM-15956](https://perconadev.atlassian.net/browse/PMM-15956) | the seam is in [#6501](https://github.com/percona/pmm/pull/6501) draft | none. [#1842](https://github.com/percona/pmm-extensions/pull/1842) draft carries this ticket in its title, but its diff is the step-contract commit of PMM-15959 (row above) |
| Scans, profiles, facts, classification, control state, capability probe ([§9](spec.md#9-scans-facts-and-classification)) | [PMM-15958](https://perconadev.atlassian.net/browse/PMM-15958) | [#6502](https://github.com/percona/pmm/pull/6502) draft | [#1839](https://github.com/percona/pmm-extensions/pull/1839) draft, [#1844](https://github.com/percona/pmm-extensions/pull/1844) draft |
| PBM state in scans and the Backup column ([§9.5](spec.md#95-pbm-state), D23) | [PMM-16145](https://perconadev.atlassian.net/browse/PMM-16145) | [#6529](https://github.com/percona/pmm/pull/6529) draft, [#6533](https://github.com/percona/pmm/pull/6533) draft (UI) | [#1858](https://github.com/percona/pmm-extensions/pull/1858) draft |
| Install as a managed cluster ([§4.1](spec.md#41-install)) | [PMM-15957](https://perconadev.atlassian.net/browse/PMM-15957) | [#6503](https://github.com/percona/pmm/pull/6503) draft, [#6534](https://github.com/percona/pmm/pull/6534) draft (UI) | [#1840](https://github.com/percona/pmm-extensions/pull/1840) draft, [#1841](https://github.com/percona/pmm-extensions/pull/1841) draft |
| Registration after an install covers only the run's own cluster, and only while it is not being uninstalled or removed ([§4.1](spec.md#41-install)) | [PMM-15957](https://perconadev.atlassian.net/browse/PMM-15957) | [#6689](https://github.com/percona/pmm/pull/6689) draft | none |
| A `..` segment in the install's data or log path changes or deletes another directory ([§4.1](spec.md#41-install)) | [PMM-16228](https://perconadev.atlassian.net/browse/PMM-16228) (not a child of the epic: a bug under [PMM-15350](https://perconadev.atlassian.net/browse/PMM-15350); the epic's install steps have the same path check) | none | none |
| Registration after an install can pick a node's old inventory row, so the member is never linked and the cluster gets no accepted state ([§4.1](spec.md#41-install)) | [PMM-16229](https://perconadev.atlassian.net/browse/PMM-16229) (not a child of the epic: a bug under [PMM-15350](https://perconadev.atlassian.net/browse/PMM-15350); the epic's stepper has the same lookup) | none | none |
| Import a replica set ([§4.2](spec.md#42-import), D16 to D18) | [PMM-16016](https://perconadev.atlassian.net/browse/PMM-16016) | [#6469](https://github.com/percona/pmm/pull/6469) draft | [#1846](https://github.com/percona/pmm-extensions/pull/1846) draft |
| Import adopts an unmonitored arbiter ([§4.2](spec.md#42-import)) | [PMM-16065](https://perconadev.atlassian.net/browse/PMM-16065) | [#6474](https://github.com/percona/pmm/pull/6474) draft | none |
| Arbiters added without a credential check, in pmm-agent ([§4.2](spec.md#42-import)) | [PMM-16072](https://perconadev.atlassian.net/browse/PMM-16072) | [#6480](https://github.com/percona/pmm/pull/6480) draft | none |
| Release (stop managing) ([§4.4](spec.md#44-release-stop-managing)) | [PMM-16017](https://perconadev.atlassian.net/browse/PMM-16017) | [#6471](https://github.com/percona/pmm/pull/6471) draft | [#1847](https://github.com/percona/pmm-extensions/pull/1847) draft |
| Import wizard and Release in the UI, cluster status in the inventory read ([§13](spec.md#13-the-ui)) | [PMM-16018](https://perconadev.atlassian.net/browse/PMM-16018) | [#6472](https://github.com/percona/pmm/pull/6472) draft, [#6535](https://github.com/percona/pmm/pull/6535) draft (UI) | none |
| Uninstall, backend ([§4.5](spec.md#45-uninstall)) | [PMM-16004](https://perconadev.atlassian.net/browse/PMM-16004) | [#6504](https://github.com/percona/pmm/pull/6504) draft | [#1843](https://github.com/percona/pmm-extensions/pull/1843) draft |
| Uninstall, UI ([§13](spec.md#13-the-ui)) | [PMM-16005](https://perconadev.atlassian.net/browse/PMM-16005) | [#6505](https://github.com/percona/pmm/pull/6505) draft | none |
| Release and uninstall answer not found for a cluster id that is not a UUID ([§4.4](spec.md#44-release-stop-managing), [§4.5](spec.md#45-uninstall)) | [PMM-16237](https://perconadev.atlassian.net/browse/PMM-16237) | [#6645](https://github.com/percona/pmm/pull/6645) draft | none |
| pmm-agent elevation gate on install, import and uninstall, Nodes view ([§10](spec.md#10-the-pmm-agent-elevation-gate), D20) | [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079) | [#6510](https://github.com/percona/pmm/pull/6510) draft, [#6537](https://github.com/percona/pmm/pull/6537) draft (UI) | [#1855](https://github.com/percona/pmm-extensions/pull/1855) draft |
| The `fix_elevation` operation ([§10.3](spec.md#103-the-fix_elevation-operation), D21) | [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079) | [#6575](https://github.com/percona/pmm/pull/6575) draft | [#1867](https://github.com/percona/pmm-extensions/pull/1867) draft; all five PMM-16079 pull requests land together |
| Fix-elevation dialog names the blocked member from the operation's own scan ([§10.3](spec.md#103-the-fix_elevation-operation)) | [PMM-16192](https://perconadev.atlassian.net/browse/PMM-16192) | none | none |
| Per-kind deadline ([§11.1](spec.md#111-deadlines), D22) | [PMM-16130](https://perconadev.atlassian.net/browse/PMM-16130) | [#6527](https://github.com/percona/pmm/pull/6527) draft | none |
| Resume and Abandon of a failed import or release, in the UI ([§11.2](spec.md#112-recovery)) | [PMM-16142](https://perconadev.atlassian.net/browse/PMM-16142) | [#6528](https://github.com/percona/pmm/pull/6528) draft | none |
| Resume clears the stored failure reason, whether the operation goes back to checking or to running ([§11.2](spec.md#112-recovery)) | [PMM-16238](https://perconadev.atlassian.net/browse/PMM-16238) | [#6646](https://github.com/percona/pmm/pull/6646) draft | none |
| A task stuck behind a log-capture hold ([§11.3](spec.md#113-pmm-extensions-task-liveness)) | [PMM-16076](https://perconadev.atlassian.net/browse/PMM-16076) | none | [#1848](https://github.com/percona/pmm-extensions/pull/1848) draft |
| Orphaned active task rows block the task queue ([§11.3](spec.md#113-pmm-extensions-task-liveness)) | [PMM-16163](https://perconadev.atlassian.net/browse/PMM-16163) | none | none |
| Managed scans leave run rows behind and stop refreshing ([§9.2](spec.md#92-scheduling-and-cadence)) | [PMM-16164](https://perconadev.atlassian.net/browse/PMM-16164) | none | none |
| Projects: data model, settings scope, projects API ([§12](spec.md#12-projects-and-settings), D6) | [PMM-15960](https://perconadev.atlassian.net/browse/PMM-15960) | [#6506](https://github.com/percona/pmm/pull/6506) draft, [#6507](https://github.com/percona/pmm/pull/6507) draft | none |
| Setting secrets: superseded values deleted, read as set only while stored, request values kept out of logs ([§12.2](spec.md#122-settings)) | [PMM-15960](https://perconadev.atlassian.net/browse/PMM-15960) | [#6629](https://github.com/percona/pmm/pull/6629) draft | none |
| Project of each managed cluster in the inventory and topology read ([§12](spec.md#12-projects-and-settings)) | [PMM-16147](https://perconadev.atlassian.net/browse/PMM-16147) | [#6532](https://github.com/percona/pmm/pull/6532) draft (titled PMM-15960) | none |
| Projects UI: install project picker, Projects page ([§13](spec.md#13-the-ui)) | [PMM-16024](https://perconadev.atlassian.net/browse/PMM-16024) | [#6475](https://github.com/percona/pmm/pull/6475) draft, [#6536](https://github.com/percona/pmm/pull/6536) draft (UI) | none |
| Projects: product questions ([§12](spec.md#12-projects-and-settings), O1) | [PMM-16023](https://perconadev.atlassian.net/browse/PMM-16023) (Clarification) | none | none |
| Fleet project filter, "Start managing" action, install node status ([§13](spec.md#13-the-ui)) | [PMM-16156](https://perconadev.atlassian.net/browse/PMM-16156) | none | none |
| om_dbops steps under a non-root pmm-agent ([§10.2](spec.md#102-which-operations-are-gated), O2) | [PMM-16189](https://perconadev.atlassian.net/browse/PMM-16189) (not a child of the epic) | none | none |

### Stack order

percona/pmm, one linear stack, bottom first, and one pull request on top of it that the commit the spec cites does not include:

| # | Pull request | Ticket | Base branch |
|---|---|---|---|
| 1 | [#6500](https://github.com/percona/pmm/pull/6500) | PMM-15960 | `PMM-15859-managed-clusters` (the feature branch) |
| 2 | [#6501](https://github.com/percona/pmm/pull/6501) | PMM-15961 | `PMM-15960-data-model` |
| 3 | [#6502](https://github.com/percona/pmm/pull/6502) | PMM-15958 | `PMM-15961-operation-lifecycle` |
| 4 | [#6503](https://github.com/percona/pmm/pull/6503) | PMM-15957 | `PMM-15958-scans` |
| 5 | [#6534](https://github.com/percona/pmm/pull/6534) | PMM-15957 | `PMM-15957-install` |
| 6 | [#6504](https://github.com/percona/pmm/pull/6504) | PMM-16004 | `PMM-15957-install-ui` |
| 7 | [#6505](https://github.com/percona/pmm/pull/6505) | PMM-16005 | `PMM-16004-uninstall` |
| 8 | [#6506](https://github.com/percona/pmm/pull/6506) | PMM-15960 | `PMM-16005-uninstall-ui` |
| 9 | [#6507](https://github.com/percona/pmm/pull/6507) | PMM-15960 | `PMM-15960-projects` |
| 10 | [#6469](https://github.com/percona/pmm/pull/6469) | PMM-16016 | `PMM-15960-projects-api` |
| 11 | [#6471](https://github.com/percona/pmm/pull/6471) | PMM-16017 | `PMM-16016-import` |
| 12 | [#6472](https://github.com/percona/pmm/pull/6472) | PMM-16018 | `PMM-16017-release` |
| 13 | [#6535](https://github.com/percona/pmm/pull/6535) | PMM-16018 | `PMM-16018-import-ui` |
| 14 | [#6474](https://github.com/percona/pmm/pull/6474) | PMM-16065 | `PMM-16018-import-ui-ui` |
| 15 | [#6475](https://github.com/percona/pmm/pull/6475) | PMM-16024 | `PMM-16065-import-arbiter` |
| 16 | [#6536](https://github.com/percona/pmm/pull/6536) | PMM-16024 | `PMM-16024-projects-ui` |
| 17 | [#6510](https://github.com/percona/pmm/pull/6510) | PMM-16079 | `PMM-16024-projects-ui-ui` |
| 18 | [#6537](https://github.com/percona/pmm/pull/6537) | PMM-16079 | `PMM-16079-agent-elevation` |
| 19 | [#6527](https://github.com/percona/pmm/pull/6527) | PMM-16130 | `PMM-16079-agent-elevation-ui` |
| 20 | [#6528](https://github.com/percona/pmm/pull/6528) | PMM-16142 | `PMM-16130-operation-deadline` |
| 21 | [#6529](https://github.com/percona/pmm/pull/6529) | PMM-16145 | `PMM-16142-failed-op-recovery` |
| 22 | [#6533](https://github.com/percona/pmm/pull/6533) | PMM-16145 | `PMM-16145-pbm-scan-facts` |
| 23 | [#6532](https://github.com/percona/pmm/pull/6532) | PMM-16147 (titled PMM-15960) | `PMM-16145-pbm-scan-ui` |
| 24 | [#6480](https://github.com/percona/pmm/pull/6480) | PMM-16072 | `PMM-15960-cluster-project-id` |
| 25 | [#6575](https://github.com/percona/pmm/pull/6575) | PMM-16079 | `PMM-16072-arbiter-add` |
| 26 | [#6629](https://github.com/percona/pmm/pull/6629) | PMM-15960 | `PMM-16079-fix-elevation` |
| 27 | [#6645](https://github.com/percona/pmm/pull/6645) | PMM-16237 | `PMM-15960-settings-security` |
| 28 | [#6646](https://github.com/percona/pmm/pull/6646) | PMM-16238 | `PMM-16237-release-uninstall-uuid-guard` |
| - | [#6689](https://github.com/percona/pmm/pull/6689) | PMM-15957 | `PMM-16238-resume-clear-error-code` |

percona/pmm-extensions, one stack with two tops, bottom first, and two pull requests on the feature branch alone:

| # | Pull request | Ticket | Base branch |
|---|---|---|---|
| 1 | [#1842](https://github.com/percona/pmm-extensions/pull/1842) | PMM-15956 by title; its one commit is the step contract of PMM-15959 | `PMM-15859-managed-clusters` (the feature branch) |
| 2 | [#1830](https://github.com/percona/pmm-extensions/pull/1830) | PMM-15959 | `PMM-15956-writers-respect-locks` |
| 3 | [#1839](https://github.com/percona/pmm-extensions/pull/1839) | PMM-15958 | `PMM-15959-run-contract` |
| 4 | [#1840](https://github.com/percona/pmm-extensions/pull/1840) | PMM-15957 | `PMM-15958-scans` |
| 5 | [#1843](https://github.com/percona/pmm-extensions/pull/1843) | PMM-16004 | `PMM-15957-install` |
| 6 | [#1844](https://github.com/percona/pmm-extensions/pull/1844) | PMM-15958 | `PMM-16004-uninstall` |
| 7 | [#1846](https://github.com/percona/pmm-extensions/pull/1846) | PMM-16016 | `PMM-15958-estate-reconcile` |
| 8 | [#1847](https://github.com/percona/pmm-extensions/pull/1847) | PMM-16017 | `PMM-16016-import` |
| 9 | [#1855](https://github.com/percona/pmm-extensions/pull/1855) | PMM-16079 | `PMM-16017-release` |
| 10 | [#1858](https://github.com/percona/pmm-extensions/pull/1858) | PMM-16145 | `PMM-16079-agent-elevation` |
| 11 | [#1867](https://github.com/percona/pmm-extensions/pull/1867) | PMM-16079 | `PMM-16079-agent-elevation` |
| - | [#1841](https://github.com/percona/pmm-extensions/pull/1841) | PMM-15957 | `PMM-15859-managed-clusters` (the feature branch) |
| - | [#1848](https://github.com/percona/pmm-extensions/pull/1848) | PMM-16076 | `PMM-15859-managed-clusters` (the feature branch) |

Operations pull requests that target `main` belong to other tickets, such as the install hardening of [PMM-15350](https://perconadev.atlassian.net/browse/PMM-15350), and are not listed here.

**Spec items with no pull request yet:**

- Drift detection on managed scans, and Sync from cluster ([§4.3](spec.md#43-scans-and-drift)): no ticket, no pull request.
- Revert of drift: a later epic ([§20](spec.md#20-not-in-scope)).
- Import of a sharded cluster ([§4.2](spec.md#42-import), D14): no ticket, no pull request.
- The core under PMM HA, and Operations on PMM HA ([§15](spec.md#15-ha-and-upgrade), O6): no ticket, no pull request.
- The product questions of the epic other than projects: earlier installs, uninstall scope, MongoDB Enterprise, PMM HA timing, connection security, PBM ownership (O3 to O8): no ticket, no pull request.
- The settings marker for values enacted on hosts ([§12.2](spec.md#122-settings), D19): no ticket, no pull request.
- The keyFile of an installed cluster in the Operations secret store ([§5.3](spec.md#53-users-and-secrets), O12): no ticket, no pull request.
- Cancelling an import whose administrator secret expired ([§11.1](spec.md#111-deadlines), O13): under [PMM-16016](https://perconadev.atlassian.net/browse/PMM-16016), not in [#6469](https://github.com/percona/pmm/pull/6469).
- Uninstall order, primary last ([§4.5](spec.md#45-uninstall), O14): under [PMM-16004](https://perconadev.atlassian.net/browse/PMM-16004), not in [#6504](https://github.com/percona/pmm/pull/6504) or [#1843](https://github.com/percona/pmm-extensions/pull/1843).
- The exchange of a secret reference for the secret on the host ([§7.4](spec.md#74-secrets-by-reference), O16): under [PMM-15959](https://perconadev.atlassian.net/browse/PMM-15959), not in [#1830](https://github.com/percona/pmm-extensions/pull/1830).
- Version negotiation between pmm-managed and PMM Extensions, and moving the install run model onto the shared step contract ([§7](spec.md#7-the-step-contract-between-pmm-managed-and-pmm-extensions)): under [PMM-15959](https://perconadev.atlassian.net/browse/PMM-15959), not in [#1830](https://github.com/percona/pmm-extensions/pull/1830).
- End-to-end tests in percona/pmm-qa for this epic ([§16](spec.md#16-tests)): none. The Operations tests of [PMM-16190](https://perconadev.atlassian.net/browse/PMM-16190) cover what is on `main` and leave this epic out.
- Recording the administrator user install creates as a handed-over owned item ([§4.1](spec.md#41-install)): no pull request.
- The import blocking rules the design lists and the code lacks ([§4.2](spec.md#42-import), O11): under [PMM-16016](https://perconadev.atlassian.net/browse/PMM-16016), not in [#6469](https://github.com/percona/pmm/pull/6469).
- Release that reverts or keeps each recorded change, drops the other automation items and proves the user gone ([§4.4](spec.md#44-release-stop-managing)): no pull request.
- Path policies, and owned items recorded as `planned` before a step acts ([§5.2](spec.md#52-accepted-state-and-owned-items)): no pull request.
- Re-driving `queued` operations ([§6.2](spec.md#62-states), O17): no ticket, no pull request.
- The API, reaper and stop guard of the external-writer seam ([§8](spec.md#8-locks-and-the-external-writer-seam)): under [PMM-15956](https://perconadev.atlassian.net/browse/PMM-15956), not in [#6501](https://github.com/percona/pmm/pull/6501).
- The unit facts `Restart=`, `Type` and stop timeout, and member control state on each member ([§9.3](spec.md#93-facts), [§9.4](spec.md#94-classification-and-control-state), O24): no ticket, no pull request.
- A list of failed operations on the Automations page ([§11.2](spec.md#112-recovery)): no pull request.
- Copying a kind's effective settings into an operation when it starts ([§12.2](spec.md#122-settings)): no pull request.
- The Management column on Fleet > Clusters ([§13](spec.md#13-the-ui)): no ticket, no pull request.
- `ListClusters`, `GetCluster` and `StartSync`, and a test that classifies every Operations call for access ([§14](spec.md#14-the-api)): no ticket, no pull request.
- When a kind's deadline starts and which states it covers ([§11.1](spec.md#111-deadlines), O18): no ticket; the deadline itself is [PMM-16130](https://perconadev.atlassian.net/browse/PMM-16130).
- An epoch check on every driver write and on the executor call ([§6.5](spec.md#65-the-driver-and-fencing), O19): no ticket, no pull request.
- Abandon of an operation whose step may still run, or whose uninstall stopped partway ([§11.2](spec.md#112-recovery), O20): no ticket, no pull request.
- What a confirmation binds, and whether the report is stored ([§6.3](spec.md#63-check-sets-and-reports), O21): no ticket, no pull request.
- Kind versions compared on resume, and operations of a kind the driver does not know ([§15](spec.md#15-ha-and-upgrade), O22): no ticket, no pull request.
- The Operations switch for the driver and the managed scans ([§15](spec.md#15-ha-and-upgrade), O23): no ticket, no pull request.
- The accepted state of an imported cluster ([§4.1](spec.md#41-install), O25): no ticket, no pull request.
- Contributor hooks, parent and child operations, and an owner kind on setting secrets, for later epics ([§19](spec.md#19-open-points), O26): no ticket, no pull request.
- Resume through the start gate ([§11.2](spec.md#112-recovery), O27): no ticket, no pull request.
- Post-commit effects that survive a crash ([§6.1](spec.md#61-kinds), O28): no ticket, no pull request.
- At most one open operation of a kind per cluster ([§4.4](spec.md#44-release-stop-managing), O29): no ticket, no pull request.

**Closed pull requests**, kept for their review history:

| Pull request | Why it was closed |
|---|---|
| percona/pmm [#6395](https://github.com/percona/pmm/pull/6395), [#6396](https://github.com/percona/pmm/pull/6396), [#6421](https://github.com/percona/pmm/pull/6421), [#6422](https://github.com/percona/pmm/pull/6422), [#6436](https://github.com/percona/pmm/pull/6436), [#6437](https://github.com/percona/pmm/pull/6437), [#6451](https://github.com/percona/pmm/pull/6451), [#6453](https://github.com/percona/pmm/pull/6453) | Opened from a fork. Replaced by the same branches opened from percona/pmm, rows 1 to 9 of the stack order except row 5, so that CI runs with write access and the stack's bases stay in step |
| percona/pmm [#6572](https://github.com/percona/pmm/pull/6572), [#6573](https://github.com/percona/pmm/pull/6573); percona/pmm-extensions [#1866](https://github.com/percona/pmm-extensions/pull/1866) | An elevation gate on Release. Withdrawn when Release was found to need no root; the `fix_elevation` operation replaced it (D21) |

## Contents

| Path | Content |
|---|---|
| [spec.md](spec.md) | Analysis and design: what "managed" means, the lifecycle of a managed cluster, the data model, operations and their states, the step contract with PMM Extensions, locks, scans and facts, the pmm-agent elevation gate, deadlines and recovery, projects and settings, the UI, the API, HA and upgrade, tests, where the built code differs from the earlier design, decisions D1 to D23, open points O1 to O29 |

# Backup for MongoDB in Operations for MongoDB

- **Epic:** [PMM-15383](https://perconadev.atlassian.net/browse/PMM-15383), "MO: Backup Management", under [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299). In Jira it is a New Feature, not an Epic, so the backup tickets need an epic before they are filed ([open point O12](spec.md#20-open-points-to-resolve)).
- **Status:** Draft for discussion. Nothing here is accepted. The open points in spec §20 are to be resolved in the review of this folder; the design is then split into plans.
- **Target:** not set for the design. Jira lists PMM 3.13.0 for PMM-15383. The release of each phase depends on the managed-clusters work and on [script runs](../PMM-15976-script-runs/README.md) (PMM 3.14.0); logical restore also waits for PBM 2.18.0. The release is [open point O15](spec.md#20-open-points-to-resolve).
- **Builds on:** [PMM-15859 managed clusters](../PMM-15859-managed-clusters/spec.md) and [PMM-15976 script runs](../PMM-15976-script-runs/spec.md). What ships on `main` today is in [PMM-15299](../PMM-15299-operations-for-mongodb/spec.md).
- **Repos touched:** percona/pmm (pmm-managed, the API, the Operations UI, the built-in backup's MongoDB side, documentation), percona/pmm-extensions (a new `om_backup` app, `shared/om`, the removal of `backup_mongo`), percona/pmm-qa.

| Ticket | Role here | Pull requests |
|---|---|---|
| [PMM-15383](https://perconadev.atlassian.net/browse/PMM-15383) | B2, first part: install and uninstall PBM (spec §9.2, §9.3, §10.1) | [percona/pmm#6623](https://github.com/percona/pmm/pull/6623), [percona/pmm-extensions#1877](https://github.com/percona/pmm-extensions/pull/1877), drafts |
| [PMM-15383](https://perconadev.atlassian.net/browse/PMM-15383) | B1, first part: the backup settings keys and a storage per cluster (spec §7.2, §7.3) | [percona/pmm#6627](https://github.com/percona/pmm/pull/6627), draft |
| [PMM-15383](https://perconadev.atlassian.net/browse/PMM-15383) | B3, first part: configure PBM on one cluster (spec §7.4, §7.6, §8.5, §9.1, §10.1, §11.1) | not open yet |
| [PMM-15383](https://perconadev.atlassian.net/browse/PMM-15383) | This design. Implementation starts on branch `PMM-15383-mongodb-backup` in percona/pmm and percona/pmm-extensions, cut from the top of the managed-clusters stack ([O11](spec.md#20-open-points-to-resolve)). No backup ticket is filed yet ([O12](spec.md#20-open-points-to-resolve)); the first slice ([spec §17.4](spec.md#174-first-slice-d)), is open under this ticket in two parts. Installing and uninstalling PBM (B2) is based on that branch. The backup settings (B1) are stacked on it: [§7.3](spec.md#73-settings-keys-d)'s `backup.enabled`, `backup.allowed`, `backup.storage` and `backup.storage.credentials`, the admin-only read (P18), `UpdateBackupStorage` and `GetAdminSettings`, with the provisional answers to [O7](spec.md#20-open-points-to-resolve), [O8](spec.md#20-open-points-to-resolve), [O23](spec.md#20-open-points-to-resolve), [O24](spec.md#20-open-points-to-resolve) and [O38](spec.md#20-open-points-to-resolve) | B2: [percona/pmm#6623](https://github.com/percona/pmm/pull/6623) draft, [percona/pmm-extensions#1877](https://github.com/percona/pmm-extensions/pull/1877) draft. B1: [percona/pmm#6627](https://github.com/percona/pmm/pull/6627) draft, on #6623 |
| [PMM-16145](https://perconadev.atlassian.net/browse/PMM-16145) | B0: PBM state in managed-cluster scans, the import report and Fleet. A child of PMM-15859 | [percona/pmm#6529](https://github.com/percona/pmm/pull/6529), [percona/pmm#6533](https://github.com/percona/pmm/pull/6533), [percona/pmm-extensions#1858](https://github.com/percona/pmm-extensions/pull/1858), drafts |
| [PMM-15859](https://perconadev.atlassian.net/browse/PMM-15859) | Managed clusters: the platform backup runs on (spec §6) | drafts |
| [PMM-15960](https://perconadev.atlassian.net/browse/PMM-15960) | Data model, projects and the settings registry | drafts |
| [PMM-15961](https://perconadev.atlassian.net/browse/PMM-15961) | Operation lifecycle, confirmation, locks, history | drafts |
| [PMM-15959](https://perconadev.atlassian.net/browse/PMM-15959) | Shared operation runs and the step contract in PMM Extensions | drafts |
| [PMM-15958](https://perconadev.atlassian.net/browse/PMM-15958) | Scans and facts of managed clusters | drafts |
| [PMM-15956](https://perconadev.atlassian.net/browse/PMM-15956) | The lock seam for writers outside the operation model; backup's kinds take a `pbm_op` lock of their own instead (spec §10.3) | drafts |
| [PMM-15957](https://perconadev.atlassian.net/browse/PMM-15957) | Install as a managed cluster; records the automation user | drafts |
| [PMM-16016](https://perconadev.atlassian.net/browse/PMM-16016), [PMM-16017](https://perconadev.atlassian.net/browse/PMM-16017), [PMM-16004](https://perconadev.atlassian.net/browse/PMM-16004) | Import, release, uninstall, where backup adds its part (spec §13) | drafts |
| [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079) | pmm-agent privilege eligibility and the check-only `fix_elevation` kind; installing PBM needs root, dropping users does not | drafts |
| [PMM-16065](https://perconadev.atlassian.net/browse/PMM-16065) | Arbiters without a service; PBM skips them | drafts |
| [PMM-16130](https://perconadev.atlassian.net/browse/PMM-16130) | Deadlines per operation kind | drafts |
| [PMM-16142](https://perconadev.atlassian.net/browse/PMM-16142) | Resume and Abandon of a failed import or release in the UI; backup's resumable kinds need the same | [percona/pmm#6528](https://github.com/percona/pmm/pull/6528) draft |
| [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976) | Script runs in pmm-agent, the executor of every PBM step from PMM 3.14.0 | - |
| [PMM-15814](https://perconadev.atlassian.net/browse/PMM-15814) | Point-in-time recovery on a physical base; linked from PMM-15383, covered by phase 2 (spec §17) | - |
| [PMM-15871](https://perconadev.atlassian.net/browse/PMM-15871) to [PMM-15877](https://perconadev.atlassian.net/browse/PMM-15877) | An earlier phase plan for PBM in PMM. Its fate is part of open point O12 | - |

| Path | Content |
|---|---|
| [spec.md](spec.md) | Analysis and design: requirements, what ships today, what PBM does on each release, the platform backup builds on, the data model, configuration ownership, change plans, users and credentials, operation kinds, scans and drift, restore, the install and import flows, the removal of the old MongoDB backups, phases, tests, decisions and the open points to resolve |

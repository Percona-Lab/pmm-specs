# Backup for MongoDB in Operations for MongoDB: analysis and design (PMM-15383)

- **Date:** 2026-12-17
- **Epic:** [PMM-15383](https://perconadev.atlassian.net/browse/PMM-15383), "MO: Backup Management", under [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299). A New Feature in Jira, not an Epic ([O12](#20-open-points-to-resolve)).
- **Code base:** percona/pmm `main` at `22e4425987` (2026-12-17) and percona/pmm-extensions `main` at `32ba6094df` (2026-12-17). Line numbers refer to those commits; re-check them before you edit, because both move. On that date the feature branch `PMM-15859-managed-clusters` holds no commit beyond `main` in either repository: the managed-clusters work this design builds on is in draft pull requests, and is described as such.
- **Builds on:** [PMM-15859 managed clusters](../PMM-15859-managed-clusters/spec.md) for the platform (settings, operations, locks, scans, import, release, uninstall) and [PMM-15976 script runs](../PMM-15976-script-runs/spec.md) for the executor. What ships on `main` is in [PMM-15299](../PMM-15299-operations-for-mongodb/spec.md). This document does not repeat them.
- **Plans:** none yet. The design is split into plans after the open points of [§20](#20-open-points-to-resolve) are resolved.

Marks used below:
- **[V]** means verified by reading the code at the pinned commits, or measured on the PBM releases named.
- **[I]** means inferred, or taken from upstream documentation, PBM's code or PBM's Jira, and not run.
- **[D]** means designed here. Parts are built in draft pull requests, which the [README](README.md) maps; nothing marked [D] is released.

Terms:
- **PBM** is Percona Backup for MongoDB: a `pbm-agent` beside every data-bearing `mongod`, the `pbm` command line, and PBM's control collections `admin.pbm*`. PBM has no scheduler.
- A **managed cluster** is a replica set that Operations for MongoDB installed or imported (PMM-15859).
- **Data-bearing member**: a member that holds data. Arbiters are not.
- The **owner** of a cluster's PBM is `none`, `external` (PBM found, PMM does not own it) or `operations` (PMM owns its configuration).
- A **policy** is a named set of backup rules plus a point-in-time section. A **rule** is a schedule plus what to take, where and for how long.
- A **change plan** is the reviewed set of changes to one or more clusters' PBM configuration, approved before any step changes a host. The storage is checked after the apply, by PBM itself ([O26](#20-open-points-to-resolve)).
- A **credential source** says where a storage's keys live: `pmm`, `cluster`, `host`, later `vault` ([§8.5](#85-credentials-pmm-does-not-hold-d)).
- **PITR** is point-in-time recovery: PBM's continuous oplog capture, and a restore to a chosen time.
- **A** is PMM's built-in backup, **B** is PMM Extensions' `backup_mongo` app ([§4](#4-what-ships-today)).

---

## 1. Summary

Operations for MongoDB gets backup and restore for managed clusters. PMM installs PBM, renders its configuration from PMM's settings, starts backups on PMM's schedules, and drives restores with a state for every member. Every PBM step is an Operations kind, run on the hosts through the one executor that the rest of Operations uses: Nomad on `main`, pmm-agent's script runs after [PMM-15976](../PMM-15976-script-runs/spec.md). Every PBM step lives in a new PMM Extensions app, `om_backup`.

**What gets built** [D]:
- **pmm-managed**: backup settings keys in the settings registry; policies with rules; storages with a credential source; backup, PITR and restore records; change plans; a cluster backup state; drift rows; the API and the Operations UI pages.
- **PMM Extensions**: the `om_backup` app with the steps for every kind of [§10](#10-operation-kinds), and a PBM output parser in `shared/om/pbm`, shared with scans, that handles every PBM release from 2.6.0 to 2.17.0 ([§10.5](#105-the-om_backup-app-d)).
- **Scans** read PBM's state on every member before and after import. That part is [PMM-16145](https://perconadev.atlassian.net/browse/PMM-16145), a child of PMM-15859, in review.

**What goes** [D]: PMM's built-in MongoDB backup and PMM Extensions' `backup_mongo`, by a ticket of this epic, after the new backup has shipped and backups found in a storage can be restored ([§16](#16-removing-the-old-mongodb-backups), [O3](#20-open-points-to-resolve)). Their backups stay restorable.

**Three rules carry the design** [D]:
- **PMM owns PBM's configuration** on every cluster it backs up. Changes made elsewhere are drift, reported and never reverted without a reviewed plan.
- **Every configuration change is a change plan**, approved by an admin before any step changes a host. Nothing tests the storage before approval: PBM checks it right after the apply ([O26](#20-open-points-to-resolve)).
- **A restore is checked, not trusted**: before it succeeds, PMM compares the restored namespaces with the backup's own list.

**First slice** ([§17.4](#174-first-slice-d)): on one managed replica set where PMM installs PBM, one S3-compatible storage at cluster scope, a logical backup on demand, and a logical restore into the same cluster.

**Status:** a draft. Three earlier decisions are open again after the product owner's answers of 2026-12-10: who owns an imported cluster's PBM at GA ([O1](#20-open-points-to-resolve)), the GA scope, and MongoDB 9.0 at GA ([O5](#20-open-points-to-resolve)).

---

## 2. Sources

- **`main` of percona/pmm** [V]: the built-in backup (pmm-managed's backup services and scheduler, pmm-agent's backup and restore jobs), the auth rules, the settings, the Operations service, the documentation.
- **`main` of percona/pmm-extensions** [V]: the `backup_mongo` app, `om_bootstrap` (install), `om_inventory` (scans), `shared/om`.
- **PBM's output on 13 releases** [V]: 25 commands recorded on every release from 2.6.0 to 2.17.0 (2.6.0, 2.7.0, 2.8.0, 2.9.0, 2.9.1, 2.10.0 to 2.17.0) on 2026-12-08 and 2026-12-09: status, config, list and the empty profile list at rest; a backup, a cancelled backup and a restore, each while running and after; delete, resync and logs; a backup with the storage unreachable. One-member replica set, Percona Server for MongoDB 7.0.48, an S3-compatible store. The recordings keep PBM's own `***` mask and hold no secret. Not recorded yet: physical, incremental, selective and external backups, configured profiles, PITR ranges, sharded clusters and `partlyDone`.
- **Live checks on PBM 2.17.0** [V]: Percona Server for MongoDB 7.0.48 under systemd 255, a one-member and a three-member replica set, 2026-12-08 and 2026-12-09.
- **Restore trials on PBM 2.18.0** [V]: full logical restores of a three-member replica set on MongoDB 7.0, 2026-12-25 to 2026-12-29, also with clients writing and with the restoring agent killed; with PMM's own steps also a cluster with an arbiter, Rocky Linux 9 members and 3 GB of data. Not tried: physical restores, logical PITR, selective backups, a backup of another cluster, and MongoDB 8.0.
- **Scheduled backups with PMM's own clock, PBM 2.18.0** [V], December 2026: an hourly rule that keeps 3, on a cluster with one member, for 24 hours: 24 of 24 backups on time and 21 of 21 deletions of the right backup. On other replica sets: late and missed starts, a pause, the hold after a restore, the confirmation of deletions, and the choice of a policy's clusters (all, selected ones, one taken off, and refused changes). Not tried: many clusters at once.
- **Storage keys typed into PMM, placed on the members, PBM 2.18.0** [V], December 2026: replica sets on Ubuntu 22.04, Rocky Linux 9 and Ubuntu 24.04 (systemd 249, 252 and 255), an S3-compatible store. A first and a second key, a wrong key, steps killed halfway and run again, a host lost during a key change, release with and without the key, uninstall. Not tried: AWS itself, and a host with SELinux enforcing.
- **PBM's documentation, PBM's code at the 2.17.0 tag, and PBM's public Jira** [I].
- **Product input**: a survey of product requirements, a list of backup requirements (R1 to R19, [§3](#3-requirements)), and the product owner's answers of 2026-12-10 to 14 questions.
- **An earlier prototype** of PBM management in PMM, never merged. Kept from it: a backup never rewrites PBM's configuration; one test vector per storage type and a catalogue of PBM's configuration keys, the seed of the renderer ([§8.2](#82-rendering-d)); the storage validation rules; the target rule by member role (arbiters skipped); a list of PBM quirks. Its code is not reused: it was built on the task model Operations is leaving.
- The product input, the earlier prototype and its list of quirks are not published; this spec carries what it takes from them.

---

## 3. Requirements

| R | Requirement | Where |
|---|---|---|
| R1 | A backup policy, in the sense the industry uses | §7.1 |
| R2 | A policy holds schedule, backup type, frequency, storage and storage profiles | §7.1, §7.2 |
| R3 | Policies at global, project and cluster level | §7.3 |
| R4 | A policy or its schedules can be stopped and resumed | §7.1 |
| R5 | Install and import are backup-aware; PBM can be installed later on any managed cluster | §13 |
| R6 | Backup can be switched off in the global settings | §14 |
| R7 | Scans detect PBM's state on database hosts before import | §11.1 |
| R8 | Drift covers backup once it is enabled | §11.3 |
| R9 | Member and cluster states while a restore runs | §12.3 |
| R10 | Credentials use install's delivery path until it is replaced | §9.4 |
| R11 | Import works on clusters where PBM already runs; the automation user creates a backup user; a command-line user separate from the agents' user. The separate user was considered and dropped (D7); whether the product accepts that is [O25](#20-open-points-to-resolve) | §8.4, §9.2 |
| R12 | pbm-agents are monitored | §11.2 |
| R13 | Point-in-time recovery, including restore | §7.1, §12 |
| R14 | PMM owns PBM's configuration; import warns about it | §8.1, §8.3 |
| R15 | Global, project and cluster settings overwrite PBM's configuration, with an option to keep a found configuration as the cluster's override | §8.4 |
| R16 | Changes are reviewable before any remote job starts | §9.1 |
| R17 | Settings are patches with variables such as the project and cluster ids | §7.2, §7.3 |
| R18 | Restore to a point in time or from a chosen backup; the type is deduced | §12.1 |
| R19 | Install can restore a chosen backup into the new cluster | §12.8 |

**Further product input** (the product survey and the product owner's answers):
- At least 50 replica sets per PMM Server. Concurrency is bounded by resources, not by a fixed number. The bounds that follow are [O34](#20-open-points-to-resolve).
- MongoDB 7.0, 8.0 and 8.3 at GA; 9.0 after PBM 2.19.0 brings it ([O5](#20-open-points-to-resolve)).
- No RPO or RTO goals in the product. No pinned backups. An on-demand backup falls under its rule's retention. Missed runs need no catch-up at GA.
- Backups are off by default, with no default policy.
- After a restore, schedules and PITR stay off until someone turns them on, so a restored cluster never overwrites older backups. PMM asks for no password: it brings its own users back itself (§12.6).
- Uninstall removes PBM and stops backups and PITR. Backups stay in the storage, and the confirmation says so.
- Backups already in a storage, including those of the older implementations, stay restorable.
- Backup status is shown for managed clusters only. Backup alerts are welcome; a link to PMM's existing PBM dashboard is enough at first.
- A PBM upgrade on managed clusters is wanted, offered with a warning when an imported cluster runs an older PBM.

---

## 4. What ships today

### 4.1 PMM's built-in backup (A)

- pmm-managed builds the backup service and a scheduler wired to it at start [V: `managed/cmd/pmm-managed/main.go:1164-1165`, `:1169`].
- It is shared with MySQL: the same service branches on the service type for both [V: `managed/services/backup/backup_service.go:113`, `:127`]. Removing its MongoDB side therefore means refusing and hiding the MongoDB paths; its tables and shared code go only when MySQL's built-in backup goes too [D].
- It is on by default [V: `managed/models/settings.go:33`, `:179-183`]. Its API is admin-only [V: `managed/services/grafana/auth_server.go:101`].
- **It replaces PBM's whole configuration before every backup**, with a document that holds only the storage and `pitr.enabled` [V: `agent/runner/jobs/mongodb_backup_job.go:117`, `:138`; `agent/runner/jobs/pbm_helpers.go:666`, `:675`, `:781-814`], **and before every restore, with PITR off and a forced resync** [V: `agent/runner/jobs/mongodb_restore_job.go:117`, `:135`, `:138`; `pbm_helpers.go:688`].
- **Each backup folder is its own PBM prefix**: the S3 prefix or the filesystem path is the folder [V: `pbm_helpers.go:796`, `:807`]. Importing its backups therefore means one binding per folder ([§16.1](#161-old-backups-d)).
- It is service-scoped and has no notion of a managed cluster. It takes no Operations lock: Operations on `main` has none [V: no operation lock in `managed/services/om/`].

### 4.2 PMM Extensions' `backup_mongo` (B)

- Payloads for logical, physical, incremental and snapshot backups, status, configuration and restore, run as Nomad tasks [V: `app/extensions/apps/backup_mongo/`].
- **The logical, physical and incremental payloads apply PBM's full configuration with `pbm config --file` before the backup** [V: `app/extensions/apps/backup_mongo/pbm_logical_payload:160`, `:404`; `pbm_physical_payload:384`; `pbm_incremental_payload:246`; `pbm_creds_common.py:156-163`, `:199`]. The snapshot payload runs an external script instead [V: `pbm_snapshot_payload:188-194`].
- Its payloads read Nomad's environment variables; PMM-15976 moves them to neutral names ([PMM-15976 §8.3](../PMM-15976-script-runs/spec.md#83-what-the-payloads-assume)).

Both A and B rewrite PBM's configuration on every backup run (B's snapshot backups aside), so neither can share a cluster with a PMM that owns that configuration. Nothing in this design depends on them.

### 4.3 Operations for MongoDB on `main`

- Operations does not run on PMM HA, on AMI, or with an external PostgreSQL [V: `documentation/docs/use/mongodb-operations.md:21`]. Backup inherits this.
- Install creates a monitoring user with `clusterMonitor` and `read` on `local` [V: `app/extensions/apps/om_bootstrap/strategies/packages.py:182-185`]. Its steps are `rs_initiate`, an optional administrator, the monitoring user [V: `packages.py:1144-1148`], then `enable_auth` [V: `packages.py:1300`]. There is no PBM user and no automation user on `main`.
- Scans read no PBM state: `om_inventory` has no PBM code [V: no match for `pbm` under `app/extensions/apps/om_inventory/`].
- `shared/om` holds only `config.py` and `task_failure.py` [V].
- Reads under `/v1/om` need the viewer role [V: `auth_server.go:129`]; its inventory and install writes need the admin role [V: `auth_server.go:173-182`].

### 4.4 PBM metrics in PMM

The MongoDB exporter in PMM Client reads PBM's control collections (`pbmConfig`, `pbmAgents`, `pbmBackups`, `pbmRestores`, `pbmPITRChunks`) and exports agent status and version, backups with type, status, size and times, failures since the last success, the newest PITR write per replica set, the recovery point and the last restores [I: the exporter's PBM collector]. The restore and PITR metrics need `find` on `admin.pbmRestores` and `admin.pbmPITRChunks`; without it they are missing and the exporter logs a warning [I: `documentation/docs/reference/dashboards/dashboard-mongodb-backup-details.md:160-162`]. Install's monitoring user (`clusterMonitor` and `read` on `local`, §4.3) has no grant on PBM's collections, so on clusters PMM installs those metrics are missing. What the other PBM metrics report without the grant is not checked [I].

---

## 5. What PBM does

### 5.1 Versions and editions [I]

- **PBM 2.18.0** (2026-12-21) is the latest release. This design was measured on releases up to 2.17.0 (2026-10-14). **2.19.0** brings MongoDB 9.0. PBM supports MongoDB 7.0, 8.0 and 8.3 today.
- Physical, incremental and external backups need Percona Server for MongoDB. On an imported MongoDB Community cluster, only logical backups and logical PITR are offered [D].
- The agents and the command line must run the same version, and PBM does not enforce it (PBM-667). Operations reads the versions from facts and refuses backups and restores on a cluster with mixed versions [D].
- **Minimum for Operations** [D]: 2.17.0 for backups, physical restores and configuration changes; before 2.18.0, with `backup.oplogSpanMin` set to 1440 minutes, above any backup shorter than a day (the workaround for PBM-1871 [I: PBM's Jira]; [O29](#20-open-points-to-resolve)). 2.18.0 for logical restores, on every data-bearing member and with no override. Scans and the import report show any version (D23).
- **What PMM installs** [D]: 2.18.0 by default, and nothing older, because the version PMM installs has to be one that logical restore supports. The first drafts still install 2.17.0; the one that adds the restore raises that to 2.18.0. An install recorded for an older release before PMM was upgraded fails with `pbm_version_too_old` before it changes another member, and is abandoned; one that has already installed every member finishes on its release.
- **From 2.17.x to 2.18.0** [D]: clusters on 2.17.x keep configuring and backing up. To restore, an admin uninstalls PBM, installs it again and configures it once more, all from PMM. The backup settings, the storage path and the list of backups are kept, and 2.18.0 restores a backup that 2.17.0 took (tested live). A storage key typed for the cluster has to be typed again. The cluster cannot be backed up in between. `pbm.upgrade` replaces this later ([O37](#20-open-points-to-resolve)).

### 5.2 Correctness issues that shape the design

| Issue | Effect | Consequence [D] |
|---|---|---|
| PBM-1871: 2.11.0 to 2.17.1, fixed in 2.18.0, which replays the chunks in order [I] | A logical restore can replay oplog chunks in the wrong order and still report `done`; it also hits the base of a logical PITR | On the affected releases the renderer sets the workaround, `backup.oplogSpanMin`: the length of the oplog chunks a logical backup saves, a key apart from PITR's `pitr.oplogSpanMin` [V: B's model of PBM's configuration, `app/extensions/apps/backup_mongo/models.py:469`, `:494-498`, `:576`]; logical restore needs 2.18.0 (§12.2) |
| PBM-1878: open, fix planned for 2.19.0 [I] | A logical backup that overlaps a drop, rename or collection swap reports `done` but cannot be restored | A check after a backup cannot prove it restorable; only a test restore can ([O4](#20-open-points-to-resolve)) |
| PBM-1670: changed in 2.18.0 [I: PBM's 2.18.0 release notes and code] | Before 2.18.0, a full logical restore on a replica set drops no database first: it replaces the collections the backup holds, and databases created after the backup stay. From 2.18.0 it first drops every database except `admin`, `config` and `local`, also those the backup does not have; a logical PITR does the same. A selective restore drops only the databases and collections selected by name | The restore confirmation names the databases that will be dropped (§12.2); restore into a new cluster is the safer default |
| PBM-1839, PBM-1843, PBM-1837 [I] | Index problems after a restore, no fix version | An index manifest is recorded with each backup and checked after a restore |
| PBM-1864 [I] | Agents cache the server version | Agents are restarted after a MongoDB upgrade |
| PBM-960 [I] | `admin.pbmConfig` holds storage keys when they are stored there | PMM keeps typed keys out of it (§8.5). Who may read PBM's collections is [O9](#20-open-points-to-resolve) |
| A logical restore without PBM's documented role [V: 2.17.0] | With `root`, `userAdminAnyDatabase` and `clusterAdmin` but without `pbmAnyAction`, it fails while restoring users and roles (`Unauthorized` on `system.roles`) | `om_pbm` gets PBM's documented role set (§9.2). A found PBM user without it backs up but cannot restore, one more reason adopt creates `om_pbm` |

Two design rules follow from PBM's documented connection form and from the last rows [D]: PMM writes the agents' connection string with no database in its path (`/?authSource=admin`), and scans flag any other form on any member; and a restore succeeds only after PMM has compared the restored namespaces with the backup's metadata ([§12.3](#123-states-while-it-runs-r9-d)).

### 5.3 Output across releases [V: recorded on 2.6.0 to 2.17.0]

Actions need 2.17.0, but scans and adopt read whatever release they find. So the parser in PMM Extensions handles every recorded release, and reports anything older as unsupported [D].

| What the output does | Releases | Consequence [D] |
|---|---|---|
| With `-o json`, errors come as `{"Error":"..."}` on stdout up to 2.8.0, and as `Error: ...` on stderr from 2.9.0, including the 2.17.0 backup with the storage unreachable. The draft parser of PMM-16145 also expects the JSON form on stdout for a connection failure on 2.17.0, which the recordings do not hold [I]. Exit 1 in both | 2.6.0 to 2.17.0 | A step returns its exit code, stdout and stderr; the parser takes the `Error` document when stdout carries one, otherwise the stderr line |
| `pbm backup -o json` returns `{"name","storage"}`, renamed to `{"name","storagePath"}` | rename at 2.13.0 | The start step needs only `name`; the storage field is read under either key |
| `describe-backup` of a cancelled backup fails (`get snapshot size: missed file`, exit 1) | 2.6.0 to 2.14.0; on 2.15.0 in one of two recordings, so it depends on timing; from 2.16.0 the record (`status: canceled`) | Within the 2.17.0 minimum the cancel observe step uses `describe-backup`; a reconcile on an older found release does not read this error as a missing backup |
| `describe-restore` right after `pbm restore` answers `get restore meta: not found` (exit 1) until PBM writes the record, well under a second in the recordings. In text mode the command line waits for the record itself, 15 s for a logical restore and 120 s for a physical one, then fails; with `-o json` it does not wait [I: `cmd/pbm/restore.go`, 2.17.0] | every release | The observe step waits as PBM does: not found means "not started yet" for 15 s after a logical start and 120 s after a physical one, and a lost start after that |
| Fields are only added, never removed: `describe-restore` `start`, `finish` (2.7.0); snapshot `printStatus`, uncompressed and per-replica-set sizes (2.10.0); `sel_user_and_roles`, `storage_type`, config `storage.s3.credentials` masked as `***` (2.13.0); `duration`, `describe-backup` `start`, `finish`, config `lifecycle.*` (2.16.0) | 2.6.0 to 2.17.0 | Every field added after 2.6.0 is optional in the parser; a fact that needs a newer field says "not reported by this release", not "not set" |
| `pbm restore` asks for confirmation from 2.14.0 and, with no terminal on stdin, stops with `no tty` unless `--yes` is given; 2.13.0 and earlier neither ask nor have the flag | 2.14.0 on | The restore step always passes `--yes`, which every release from the 2.17.0 minimum accepts |
| With the storage unreachable, `pbm status` still exits 0 and lists snapshots from PBM's metadata. Each node turns `ok: false` with a `storage: ...` error once its agent re-checks the storage, every 15 s on 2.17.0. `pbm backup` exits 1 with a text that varies by release | 2.6.0 to 2.17.0 | Reachability is read from each node's `ok` and `errors`, never from an exit code; a read right after a configuration change waits one check interval (15 s) or uses the plan's storage probe. PMM classifies only the failures it acts on, such as another operation running |
| Before any storage configuration exists, `pbm status` (every section) and `pbm list` exit 1 with `get config: ... no documents in result` | 2.17.0; not recorded on older releases | Install's verify reads PBM's agent records instead (§10.1); configure and the kinds after it read `pbm status` as before |
| Output size: about 190 bytes per snapshot in `status` and `list`; `pbm logs -t 100 -o json` is 24 to 33 KB; every other command stayed under 1.3 KB with two to four snapshots | 2.6.0 to 2.17.0 | Parsed output is read whole, not trimmed ([§10.6](#106-scripts-stay-thin-d)); observe steps use `describe-backup <name>` (about 800 bytes) instead of `status` or `list` |

### 5.4 Configuration and agents on PBM 2.17.0 [V: live]

- **`pbm config --file` replaces the whole document.** Credentials the file leaves out become empty strings, with no warning [I: `SetConfig` is a `ReplaceOne`, `pbm/config/config.go`].
- **`pbm config` prints credentials as `***`** (`-o json` as well). Feeding that output back with `--file` stores `***` as the key: every agent then fails its storage check, and PITR stalls while its status still reads on. Single values from `pbm config <key> -o json` are printed as stored, unmasked, in `value`.
- **A host-side merge works**: read the stored keys by name on the host, add them to a document without keys, and apply it with `--file` from stdin. The keys survive.
- **`--set` never bumps the configuration epoch.** `pitr.oplogSpanMin` is still re-read every 15 s, but `pitr.oplogOnly` and `pitr.priority` wait for a new epoch, which `--set pitr.enabled` or `--file` brings. On a map key `--set` writes null [I: the earlier prototype's quirk list]. It refuses when no configuration exists, writes one key per call, and cannot remove a key or write profiles [I].
- **An environment `PBM_MONGODB_URI` beats the agent's `-f` file.** `UnsetEnvironment=PBM_MONGODB_URI` in the unit fixes it. The packaged unit loads an environment file (`/etc/default/pbm-agent` or `/etc/sysconfig/pbm-agent`) that can set the variable.
- **The packaged unit runs as `User=mongod`**: a root-only file passed with `-f` is unreadable to the agent.
- **The command line with the agent's localhost string works on a secondary** of a three-member replica set, for status, backup and restore, after a change of primary too. It fails with `directConnection=true`, and when the host's own `mongod` is down.
- **systemd credentials (`LoadCredentialEncrypted=`) do not work inside the Docker containers** used for local tests, so the connection file forms of [§9.3](#93-the-agents-connection-file-d) need virtual machines to test. On such a host `pbm.install` is refused (§9.3).

---

## 6. The platform backup builds on

### 6.1 What PMM-15859 and PMM-15976 provide

None of this is on `main`. "Drafts" means the draft pull requests of [PMM-15859](../PMM-15859-managed-clusters/spec.md) as of 2026-12-17 [I: read from those pull requests, not at the pinned commits]. The rows on privilege eligibility, `fix_elevation` and Resume and Abandon were read on 2026-12-21 at the top of that stack, which backup's branch starts from ([O11](#20-open-points-to-resolve)).

| Piece | Ticket | State | What backup does with it [D] |
|---|---|---|---|
| Settings registry: scopes global, project and cluster, the most specific value wins as a whole; secret settings kept in `om_secrets` | PMM-15960 | drafts; ships with no keys | Registers the backup keys (§7.3) |
| Projects: immutable UUID ids, mutable names, no move between projects in the first version | PMM-15960 | drafts | Storage paths use ids |
| Operations: `om_operations` with an optional cluster, `parent_operation_id`, a `trigger` (user, schedule, policy), status `awaiting_confirmation`, locks and history | PMM-15961, PMM-15959 | drafts | New kinds (§10); change plans (§9.1) |
| A lock seam for writers outside the operation model (`external` holds) | PMM-15956 | drafts; no caller yet | Not used: backup's kinds are operations and take a lock resource of their own, `pbm_op:<cluster>` (§10.3). Who owns PBM on a managed cluster is the managed-clusters spec's O8; §8.1 is this design's answer |
| Scans and facts | PMM-15958 | drafts | PBM facts come from PMM-16145 (§11.1) |
| Import, release, uninstall | PMM-16016, PMM-16017, PMM-16004 | drafts | Backup adds its part through contributor hooks (§13) |
| `backup.owner` in the cluster's accepted state | PMM-16016 | drafts; in the model, never written | Written by backup kinds only |
| A durable automation user `pmm_automation` on installed and imported clusters, dropped at release, its record settled at uninstall | PMM-15957, PMM-16017, PMM-16004 | built in the drafts | Creates `om_pbm` (§9.2) |
| `om_dbops`: create and drop MongoDB users through the automation user, on the primary | PMM-16016 | drafts | Needs `createRole` for PBM's custom role (P2) |
| pmm-agent privilege eligibility: install and import refuse a node whose pmm-agent cannot become root. Release checks none: its drop of the automation user is a MongoDB call and needs no root [I: drafts, `managed/services/om/release_kind.go:92-94`] | PMM-16079 | drafts | `pbm.install` re-checks it at run time. Backup's user drops at release need no root either; removing PBM's packages and unit does (P17) |
| `fix_elevation`: a check-only kind with no steps. It shares the cluster and member locks, is exempt from attention, resumes on a re-check, and blocks while a data-bearing member's pmm-agent cannot become root. Install, import and `fix_elevation` share one elevation check [I: drafts, `managed/services/om/fix_elevation_kind.go:61-79,95-100`, `managed/services/om/elevation.go:35-50`] | PMM-16079 ([percona/pmm#6575](https://github.com/percona/pmm/pull/6575), [percona/pmm-extensions#1867](https://github.com/percona/pmm-extensions/pull/1867)) | drafts | `pbm.install`'s run-time re-check (P10) reuses that check |
| Resume and Abandon of a failed operation: Resume only for a resumable kind, Abandon for any [I: drafts, `managed/services/om/operation_api.go:125-136,152`]. The UI offers both on a failed import or release | PMM-15961; the UI is PMM-16142 ([percona/pmm#6528](https://github.com/percona/pmm/pull/6528)) | drafts | Backup's resumable kinds get both calls; backup's own views need the same buttons ([O20](#20-open-points-to-resolve)) |
| Arbiters without a service | PMM-16065 | drafts | Never a PBM target |
| A deadline per operation kind, which fails a running operation and keeps its locks; cancel of a running operation, which moves it to `cancelling` and dispatches no new step | PMM-16130 | drafts | Long work (§10.2); the cancel of a backup needs a step (P19) |
| A step may return `timed_out` with a run reference and is re-probed every 2 s | PMM-15959 | drafts | The observe half of long work |
| Re-driving `queued` operations when a lock frees; writing `parent_operation_id` | none | not built (P16) | Change plans over many clusters |
| A generic comparison of scans with the accepted state | none | not built (P13) | Backup drift rows (§11.3) |
| `om_secrets` allows a discriminator only for purpose `setting` | PMM-15960 | drafts | Storage profiles need it relaxed (P15) |
| Script runs in pmm-agent: at most once; a pmm-agent restart marks a run lost; a secret travels as a file of mode 0600, never on stdin; off by default on each host (`scripts.enabled`); Nomad removed in the same release | [PMM-15976](../PMM-15976-script-runs/spec.md) | design accepted 2026-12-14; target PMM 3.14.0 | Steps are written against the step contract, so the swap does not touch them |

What PMM-15976 means for backup [D]:
- A backup or restore is a start step plus observe steps, each safe to run again (§10.2).
- A secret reaches a host as a file of mode 0600 in the run's directory. A step feeds it to `pbm` from that file; it never travels as an argument or in the environment of the run.
- A member where script runs are not enabled cannot run PBM steps. Preflight reports it with the host list's reason, before anything starts.

### 6.2 Proposals to the managed-clusters work

Backup is the first feature that needs these. They are built generic, reviewed by the owners of the area, and land in the backup child named.

| # | Proposal | Why | State | Lands in |
|---|---|---|---|---|
| P1 | An import-side contributor hook: in the accept transaction, backup records its owned items and the `backup.owner` intent; the install or adopt of PBM runs as a child operation | Keeps PBM out of import's core, and import's success independent of a slow or failing PBM step | Accepted; prototyped, not in the drafts | B5 |
| P2 | `om_dbops` gains `createRole` for PBM's custom `pbmAnyAction`, and grants built-in roles from PBM's documented set only. One replica set first | PBM needs its user on every replica set it runs on | Accepted; the shard and config-server fan-out waits for managed sharded clusters | B2 |
| P3 | PBM facts, split by source: host facts always, cluster facts through the agents' connection string read on the host | Needed before import decisions | PMM-16145 | B0 |
| P4 | A merge mode for object settings | R17 | Dropped (D3) | - |
| P5 | A plan over many clusters: a parent operation without a cluster, one child operation per cluster, on `parent_operation_id`; a new kind, not the existing `settings_change` | R16 at project and global scope | Need accepted; backup writes the first, generic implementation; prototyped | B4 |
| P6 | A cluster maintenance overlay that scans, drift, health alerts and member-changing kinds respect | Restore (§12.3); upgrades need the same | The restore holds the cluster's exclusive lock, turns PMM's own monitoring of the cluster off while it runs, and shows the cluster as restoring. The rest of the overlay is not built | B7 |
| P7 | Start and observe steps with deadlines, safe to run again after a lost run | Runs happen at most once | Re-probe exists in the drafts | B4 |
| P8 | A policy clock: a scheduler, safe with one leader, that creates operations at due times, with pause | Backup schedules; maintenance windows later | Built for backup in pmm-managed, on the leader ([O16](#20-open-points-to-resolve)); not a general platform clock yet | B6 |
| P9 | Skip arbiters and members without a service through the same member iterator import and release use | No agent there | Accepted | every child |
| P10 | Privilege eligibility as a fact and a run-time precondition of `pbm.install` | Installing PBM needs root | PMM-16079 | B2 |
| P11 | `backup.owner` values `none`, `external`, `operations`, written only by backup kinds; import starts it at `none` | §7.5 | Accepted; the drafts' field documents `operations` or unset, so `external` comes with B5 | B5 |
| P12 | A date for managed sharded clusters | Sharded backup depends on it | A planning decision | B13 |
| P13 | A generic drift comparison: compare each scan with the accepted state and raise a drift attention | Backup drift builds on it | Not filed | B8 |
| P14 | A durable automation user on installed clusters, as import has | Nobody can create `om_pbm` after install otherwise | Built in PMM-15957, PMM-16017, PMM-16004 | B2 |
| P15 | `om_secrets` purpose `backup_storage`, with the profile name as discriminator; the CHECK relaxed to allow a discriminator for `setting` or `backup_storage`, `setting` still requiring one | Storage profiles are named by the user and unbounded | Accepted with conditions: the shared table's DDL is reviewed by its owners. Whether backup's storage secrets also carry an owner kind, so that release keeps them, is [O38](#20-open-points-to-resolve) | B11 |
| P16 | Operation framework: enforced deadlines, cancel of a running operation, re-driving of `queued` operations, `parent_operation_id` written for children | Backups, restores, install with restore | Deadlines (PMM-16130) and cancel are in the drafts, cancel without a step (P19); re-driving and parent ids are open. Schedules need no re-driving: the clock keeps a due backup in a record of its own until it can start (§7.1) | B4 |
| P17 | Install-, release- and uninstall-side contributor hooks: at install, backup queues `pbm.install` as a child of the install operation when the wizard asks for PBM (parent ids from P16); at release, backup removes PBM or leaves it running with owner `external`, and stops schedules; at uninstall, PITR goes off and PBM is removed. Every item `pbm.install` and `pbm.adopt` create (packages, the unit drop-in, the connection file, `om_pbm`, `pbmAnyAction`) is recorded as an owned item before its step, with a release policy. Release checks no elevation today, so removing PBM at release adds the elevation check to release's checks; dropping `om_pbm` needs none (§6.1) | The install kind has one bootstrap step and no hook [I: drafts, `managed/services/om/install_kind.go:85-107`]; release and uninstall settle what PMM created (§13; managed-clusters D9) | New; not prototyped | B2 |
| P18 | Setting values only admins read: a registry flag marks a key admin-read. `GetSettings`, which viewers call, withholds its value and flags it `admin_only`, still saying whether and where it is set; a new admin-only `GetAdminSettings` returns it. Neither returns a secret value | `backup.storage` holds the endpoint, bucket and prefix, which managed-clusters D23 keeps out of viewer reads. In PMM the route decides the caller's role, and Operations handlers do not see it, so one read cannot return a value to admins only [I: drafts, `managed/services/grafana/auth_server.go:73`, `managed/cmd/pmm-managed/main.go:397-403`] | New; being built | B1 |
| P19 | A cancel step: a kind declares steps that run when a running operation is cancelled or passes its deadline, before its locks are released. For `backup.run`: `pbm cancel-backup`, then observe that the backup stopped | Cancel moves a running operation to `cancelling` and dispatches no new step [I: drafts, `managed/services/om/operation_control.go:69-80`, `managed/services/om/operation_runner.go:312-330`], so nothing can tell PBM to stop | New | B6 |
| P20 | Release and cluster uninstall refuse while PBM work is open on the cluster: a `pbm.install`, `pbm.uninstall`, `pbm.configure`, `backup.run`, `backup.delete`, `restore.check` or `restore.run` that has not finished, or an operation that holds `pbm_op`. They check when triggered and again when confirmed, under a row lock on the cluster that the PBM triggers take too, so a PBM operation triggered while either awaits confirmation stops that confirm. Cluster uninstall also refuses while PMM's PBM is installed ("uninstall PBM first"); a released cluster is not refused, since its PBM was handed over. Release, cluster uninstall and `pbm.uninstall` get their whole deadline again when they start running, however long they awaited confirmation | PBM kinds take `pbm_op` and no cluster lock (D25), and release and uninstall check only the cluster lock [I: drafts, `managed/services/om/uninstall_trigger.go:216-228`], so either could start while PBM is being installed or a backup runs. Until uninstall's hook removes PBM (P17), an uninstall would mark PMM's PBM items removed and delete their secret while the agents still run. A failed PBM operation that keeps `pbm_op` holds both back until Resume or Abandon ([O20](#20-open-points-to-resolve)). A confirm held back can come after the operation's deadline, which starts when it is triggered (managed-clusters O18), so the confirmed operation would be swept as soon as it ran | New; prototyped | B2 |
| P21 | Three additions to the operation framework. An **approval window** per kind: an operation that waits for confirmation longer than its window is cancelled as expired. **Reopened steps**: a kind can name succeeded steps that Resume runs again, each as a new attempt, so the earlier attempt keeps its record. **Paced check scans**: a check asks for at most one scan every 30 s, under a new key once the scan recorded under the last key has ended | A proposal can hold typed keys, which must not wait forever (§9.1), and what a restore's confirmation shows ages, so its window is one hour. After a storage failure only a new apply makes PBM read the storage again (§10.1). A repeated request with the same key returns the scan already recorded, so a check whose scan ended partial would wait for its deadline | New; prototyped. The managed-clusters spec (§6.5) says a new attempt opens only for a step that failed, and has to allow the reopened one | B3 |

"Accepted" means agreed with the owners of the managed-clusters work while this design was drafted; the managed-clusters spec does not record them as accepted. Whether to accept them is [O10](#20-open-points-to-resolve).

---

## 7. Concepts and data model

### 7.1 Backup policy [D]

A policy is a set of rules, each a schedule plus what to take, where to put it and how long to keep it. Point-in-time capture is a separate section with its own window. A policy is assigned to clusters, not copied into them. Schedules can be paused. That is the common shape of backup policies in other solutions (R1).

```
BackupPolicy
  id, name (unique), description, version
  enabled                      # false pauses every rule of this policy wherever it applies
  rules[]                      # 1 to 20
    id, name, enabled          # pause one rule
    schedule: cron + time zone  # at most once an hour
    retention: keep_last N | keep_for D days
    start_limit                # how late a backup may start: 15 minutes to 24 hours, 4 hours by default
    type: logical              # later: physical | incremental(full_every N) | selective(namespaces, users and roles) | external
    storage                    # later: main | <profile name>
    options                    # later: compression, level; flags of pbm backup, nothing that is PBM configuration
  pitr                         # later
    enabled, oplog_span_min, compression
    window: D days             # how far back a point in time can be chosen
```

- **One effective policy per cluster, with several rules** (D4). A daily logical rule and a weekly physical rule are two rules of one policy. "What protects this cluster" is answered in one place.
- **Retention is per rule** (D18). PBM has no scheduler and its lifecycle is per storage, so PMM decides what each rule lets go and records a `backup.delete` for each such backup, on the policy clock. PITR chunks outside the window are trimmed with `pbm delete-pitr` once PITR ships, and a backup that a PITR range still needs as its base is never deleted. Whether PMM leaves PBM's own lifecycle unset is [O19](#20-open-points-to-resolve).
  - A backup goes only when enough newer **good** backups of the same rule exist: N for `keep_last N`; for `keep_for D days` one that is more than D days newer. So the days count from the newest good backup, and that one always stays, however long backups have failed. A failed or incomplete backup goes once the rule has a newer good one.
  - Good means finished, listed by PBM without an error, with a manifest and without a warning that something is wrong with it. A backup PMM cannot judge is kept.
  - Only backups that a rule of the cluster's present policy took are deleted. Those of a removed rule or a former policy stay until an admin deletes them.
  - **An admin confirms the first deletion** (D35). PMM shows how many backups would go and from which time, and deletes none of them until then: when a rule begins to apply to a cluster, also again after a pause or a hold; after its schedule or PBM's settings changed; and after a gap longer than the days it keeps. Backups that become too old later go without a question.
  - Nothing is deleted while a scheduled backup waits to start, or while the cluster is partly restored. A backup that was checked for a restore within the last hour stays.
  - A deletion that fails is tried again after an hour, and once a day after three failures. PMM says so in the Backup cell.
- **Incremental chains**: what `full_every N` counts, when a run takes a new base, and how retention keeps a base its increments need is [O36](#20-open-points-to-resolve).
- **Backups PMM did not take** are deleted by retention only when a setting allows it, off by default (D19).
- **On-demand backups** can name a rule of the cluster's policy, and then fall under that rule's retention. Without a rule, a backup stays until an admin deletes it ([O28](#20-open-points-to-resolve), provisional).
- **Options per rule are only what `pbm backup` takes as a flag** (compression and its level). Node priority and parallel collections are PBM configuration (`backup.priority`, `backup.numParallelCollections` [V: B's model, `app/extensions/apps/backup_mongo/models.py:457-505`]), so they are set per cluster through `backup.pbm.overrides` (§7.3), never per rule: a backup run never rewrites the configuration (§8.1).
- **Selective and external types** are in the model so that it does not change later; they ship in phase 4 (§17.1). A selective backup takes users and roles only when every namespace is a whole database (`db.*`) [I: B's validator, `app/extensions/apps/backup_mongo/models.py:124-151`]. External backup and restore need PBM's hand-off to a copy made outside PBM and its finish command, which this design does not cover yet; the type stays unavailable until phase 4 designs it.
- **Pause and resume** (R4):
  - per policy and per rule (`enabled`): in PMM only, at once, no remote job;
  - per cluster or scope: the `backup.schedules_paused` setting, with the same effect. No pause makes up for the due times that passed;
  - PITR is PBM configuration, so turning it on or off is a change plan (§9.1);
  - a restore puts the cluster's schedules **on hold**, and they stay so after it until they are resumed (§12.7). That is not a user setting.
**Which clusters use a policy** [D]. The assignment is the setting `backup.policy` (§7.3): a cluster's own choice wins over its project's, and that over the one for all clusters.
- An admin chooses it in the policy's dialog, for a new policy and for an edit: no clusters yet, all clusters, projects, or selected clusters. A cluster's own dialog can choose its policy too.
- The dialog names the policy that another one replaces, and what a cluster taken off the policy goes back to. Clusters and projects with a choice of their own keep it unless the admin switches them.
- The policy and its assignments are saved together. Each assignment names the choice it was based on, and nothing is saved when that is no longer the present one.
- When an edit would delete more backups, PMM first shows how many backups of which clusters, and from which time, and saving confirms them. A policy in use cannot be deleted.

**The policy clock** [D] runs in pmm-managed, on the leader, every 30 seconds ([O16](#20-open-points-to-resolve)).
- A due time leads to one backup at most, and PMM records what became of it: started, `skipped` or `missed`, with the reason. Records are kept for 90 days, and the newest one of each rule on a cluster for longer.
- A backup that cannot start, because other PBM work is open or PBM is not ready, waits until its start limit ends or the rule is due again, whichever comes first. Then it is `skipped`. One that PMM did not try in time, as when PMM was down, is `missed`. When several due times passed meanwhile, only the last can still start.
- When a scheduled backup's operation failed before the backup began, the clock tries again after 30 minutes, within the same limit.
- The clock starts at most five backups in one pass over all clusters. How many may run at once has no limit yet ([O34](#20-open-points-to-resolve)).
- **Clock changes**: a due time that the time zone skips comes right after the gap, and one that comes twice counts once. Hourly rules follow the elapsed time.

### 7.2 Storage [D]

```
BackupStorage (a setting value, §7.3)
  type: s3 | s3_compatible | filesystem | gcs | azure | oss | ...
  endpoint, region, bucket or container and path, provider options, server-side encryption options
  credential_source: pmm | cluster | host | vault (later)
  credentials: a secret reference (om_secrets), only for source pmm
  path_template: "{project_id}/{cluster_id}"      # R17
profiles[]: extra storages for some rules (PBM's external profiles)
```

- **Variables**: `{project_id}`, `{cluster_id}`, `{replset}`, `{cluster_name}`, `{project_name}`, `{env}`. No date variables: a prefix must be stable. Names are allowed but warned against, because a rename would split a cluster's backups across two prefixes. `{env}` is refused until a cluster attribute holds it: a prefix is fixed at the first backup, so a variable without a value must not be stored.
- **S3-compatible storage** renders as PBM's `s3` type with `endpointUrl` and `forcePathStyle` (B3), not as `minio`: scans keep the fields of `s3` and none of `minio` (§8.5, §11.3).
- **The rendered prefix is fixed when the first backup is taken**, and stored with the cluster's backup binding; until the binding exists (§7.5), `backup.run` writes it to the accepted state when its start succeeds. Every later render takes the fixed prefix instead of the template, so a rename of the cluster or project leaves it `applied`, another bucket keeps the path inside it, and an install after an uninstall of PBM finds the old backups again. A later template change applies to clusters without backups, or through an explicit "move to a new prefix" plan: PITR off, the new prefix applied, a full backup taken there, then PITR on again, since PBM needs a backup before it saves oplog [I: `documentation/docs/backup/mongodb-backup/create_PITR_mongo.md:18`]. The old prefix stays bound read-only (below).
- **Uniqueness**: two clusters never share a path. PMM refuses a configure when the cluster's path equals, contains or lies inside another cluster's in the same storage, with reason `storage_path_shared`: when it is triggered, at Confirm and at the apply. `backup.run` refuses on the same rule.
  - Every path another cluster ever had applied counts, a removed cluster's too, because the backups stay there. So does a path whose apply may have reached PBM. A path applied by mistake therefore stays reserved.
  - Buckets are compared by name, whatever the endpoint, since two addresses can lead to one store. Filesystem paths are compared as if every host had the same filesystem. Both can refuse two storages that are in fact separate.
- **Filesystem storage** must be one remote filesystem mounted at the same path on every data-bearing member and writable by the agents [I: PMM's documentation, `documentation/docs/backup/prepare_storage_location.md:11`]. PBM does not check that: with a separate local directory on each member, every agent reports its storage as good and a backup ends as done with its files on one member only. So `pbm.configure` checks it before the apply, by writing in the directory from every member (§10.1).
- **Read-only bindings**: a restore source (another cluster's storage, a storage found at import, an old built-in backup location) is bound read-only. No backups, no PITR and no cleanup there.
- **Profiles** need several secrets per cluster and purpose (P15).

### 7.3 Settings keys [D]

Backup registers its keys in the settings registry. Each key declares its scopes (all three here, except `backup.allowed`) and a validator, so every write is checked. The resolver takes the most specific value that is set, as a whole. Keys are independent: `backup.storage` and `backup.storage.credentials` are two keys, not a parent and a child. The one exception is how the credentials resolve: a cluster uses the keys set at the scope its `backup.storage` comes from, never keys from another scope. Otherwise keys typed for a global storage would pair with an endpoint set at a lower scope and reach a host nobody typed them for. What differs between levels gets its own key; that is how settings act as patches (R17), with no merge mode (D3).

| Key | Type | Default | Notes |
|---|---|---|---|
| `backup.enabled` | bool | false | Whether backup is on; the most specific value wins. The global switch is `backup.allowed` ([O24](#20-open-points-to-resolve)) |
| `backup.allowed` | bool | true | Global scope only. Backup is on for a cluster only when `backup.allowed` and the cluster's resolved `backup.enabled` are both true, so a global false switches it off in this PMM (R6; [O24](#20-open-points-to-resolve), provisional). `pbm.configure` is refused while it is false. A cluster's `backup.enabled` does not gate configure, so a storage can be set up and checked before backup is switched on |
| `backup.schedules_paused` | bool | false | Pause without touching PBM (§7.1) |
| `backup.policy` | policy id or `"none"` | none | No default policy. `"none"` at a cluster or a project means no policy there, whatever a wider scope has (§7.1) |
| `backup.storage` | object | none | One storage (§7.2). Read by admins only (P18) |
| `backup.storage.credentials` | secret | none | Kept in `om_secrets` at its scope, with no owner kind, so release and uninstall delete it at cluster scope (§13, [O38](#20-open-points-to-resolve)), together with the cluster's `backup.*` setting rows. The release or uninstall operation is the record of that deletion; no `settings_change` is written for it. A secret key reads as set only while its secret exists. Resolves only with the storage set at its own scope (above). Keys belong to the storage they were typed for: a request that moves a `pmm` storage to another type, endpoint, region or bucket, or switches a scope's source to `pmm`, must carry new keys, or `UpdateBackupStorage` refuses it; a moved storage is refused with "`<field>` changed; send new credentials for the new storage". The UI asks for new keys in both cases. Stored keys are deleted whenever their scope's storage stops using them: `inherit_storage`, a `host` source, a filesystem storage or `clear_credentials`, even while typed keys are switched off ([O8](#20-open-points-to-resolve)), and the scope's `settings_change` records each deletion. At cluster scope all of this happens at Confirm (§9.1). Written only through `UpdateBackupStorage`, whose key fields are marked sensitive so no log prints them; `UpdateSettings` refuses every secret key. Typed keys are closed by default and not released ([O8](#20-open-points-to-resolve)). PMM refers to each typed key by an id of its own. A key at project or global scope reaches the hosts of every cluster that uses it, so one key per cluster, limited at the provider to that cluster's path, is recommended ([O42](#20-open-points-to-resolve)). The settings API never returns the value, only whether it is set and where |
| `backup.storage_profiles` | list of objects | empty | Extra storages named by the user; no secret in the value; each profile points to its own secret (P15). Read by admins only (P18). Not built |
| `backup.pitr` | object | off | PITR settings, when the policy does not set them. Not built |
| `backup.pbm.version` | string | the version PMM installs by default (§5.1) | Target PBM version for installs and upgrades. Not built |
| `backup.pbm.overrides` | object | empty | Advanced: a fragment laid over the rendered PBM configuration; the most specific scope wins as a whole; variables allowed. Not built |

The first slice needs only `backup.enabled`, `backup.allowed`, `backup.storage` and `backup.storage.credentials`; schedules add `backup.policy` and `backup.schedules_paused`. The key list, whether the path template becomes its own key, and whether `backup.pbm.overrides` replaces or stacks are [O7](#20-open-points-to-resolve). "Global" means a default storage with a templated path, plus an optional default policy that projects and clusters inherit or replace (D28).

### 7.4 Desired configuration and its versions [D]

For each cluster whose PBM PMM owns, while `backup.allowed` is true and whether or not `backup.enabled` is, pmm-managed renders the **desired PBM configuration**: the effective settings, then the policy's PITR section, then `backup.pbm.overrides` with the variables filled in, then secret references. The result is a canonical document with secrets as references, and a **desired version**: a hash over the non-secret content plus the `om_secrets` version ids of the referenced secrets. Ids, never values: no secret is hashed, and a key rotation still changes the version.

Three versions matter: desired; last applied (by a `pbm.configure` that succeeded); last observed (from scans, non-secret part only). "Pending apply" is desired different from applied. "Drift" is observed different from applied.
- **The applied record** lives in the cluster's accepted state until the backup binding exists (§7.5): the version, the document without keys, the ids of the secrets, when it was applied and by which operation. It goes when PMM stops owning the cluster's PBM. With typed keys, a new key changes the desired version but not PBM's document, so when the storage stays the same, the members get the key and the configuration is not applied again (§9.1).
- **To compare with a scan**, the record also holds a digest of the keys PMM renders, with each secret key only as set or not set. A scan of the applied configuration gives the same digest, and keys that PBM fills with its own defaults do not count.

### 7.5 Records [D]

| Record | Purpose |
|---|---|
| Backup binding | Not in the first slice, which keeps the applied configuration in the accepted state (§7.4). One writable binding per cluster: owner (`none`, `external`, `operations`), storage location, fixed prefix, PBM version, `om_pbm` password generation. Read-only bindings beside it, one per source: an old prefix, a restore source, a storage found at import, each folder of an old built-in backup (§7.2, §16.1) |
| Policies and rules | `om_backup_policies`, `om_backup_policy_rules` (§7.1). A deleted one stays as a record, so its backups can still name it |
| Schedules | `om_backup_schedules`, one per rule and cluster it applies to; `om_backup_schedule_runs`, what became of the due times; `om_backup_holds`, the clusters whose schedules a restore put on hold; `om_backup_cleanup_stops`, why old backups of a cluster cannot be deleted now |
| Backup records | One per backup PBM knows on the bound storages, reconciled with each scan's list of backups (below) and, while PMM takes one, with `describe-backup`. PMM adds the origin (a rule, on demand, found in the storage, an old built-in backup), the operation that took it, and the checks after it (namespace list, index manifest). A record outlives its backup and the cluster's management |
| PITR ranges | Reconciled from `pbm status`; the restore picker reads them |
| Restore records | `om_restores`, one per restore operation: its state (§12.5), PBM's name for it, whether data was dropped, the monitoring agents turned off, and the comparison with the backup. It goes when the cluster is released or uninstalled. Per-member progress comes with physical restores |
| Restore checks | `om_restore_checks`, the report of a `restore.check` (§12.2). Only the newest finished report of a backup is kept. It goes when the backup is deleted or forgotten, and when the cluster is released or uninstalled |
| Restore commands | `om_restore_commands`: the restore commands in PBM that PMM knows to be settled (§12.5). Kept beyond the operation |
| Write blocks | `om_write_blocks`: a cluster whose writes PMM itself blocks (§12.2). Written before the block goes on; without a row, PMM never lifts a block |
| Change plans | §9.1 |

**Reconciling with a scan** (`om_backups`), once per new read of a managed cluster:
- A backup PMM did not take is recorded as found. One that a complete read no longer lists becomes `missing`. A list that was not read, was cut, or is being rebuilt by a resync marks nothing missing.
- A record that an open delete holds is left alone, and one that an open `backup.run` watches only gets the time it was seen. A deleted backup that is listed again is shown again.
- PBM shows a finished backup in error when it no longer fits the cluster, or cannot be read whole. The record stays done, with the warning `incompatible` or `pbm_error`.
- A backup whose delete was sent and did not succeed gets the warning `delete_sent`, because PMM does not know whether all of its files are there. It cannot be restored; deleting it again settles it.
- Found records are dropped after 30 days missing, and beyond the newest 2000 of a cluster. Records of backups PMM took are never dropped.

**The manifest** (`om_backup_manifests`) holds the namespaces the backup's files hold, or the cluster's own when PMM cannot read those files (§12.2), with facts of each collection's options and indexes: never a validator, a view's pipeline or the values in a filter. It also holds the names of the users and roles, read right after the backup ended, so one created in between is listed though the backup lacks it. Two counts say whether that can matter: the changes of collections, views, options and indexes, and those of users and roles, between the backup's last write and the reading. Only zero or not zero has a meaning, and a count can be not known. For a manifest from before they were recorded, the check says that they are not known. It also names the collections that may lack data because collections were renamed while the backup ran, and says when such a change may stop a restore, or that this is not known.

`ListBackups` returns a page of a cluster's records, newest first, to every role, with their status, origin and warnings and without a storage location. An operation's failure code is in its `failure_reason`, so a client need not read the text.

These are new records. The built-in backup's tables are not extended; they are read only to import old backups (§16.1). The managed-clusters spec leaves how backup records refer to a cluster to this epic ([O27](#20-open-points-to-resolve)).

### 7.6 Cluster backup state [D]

```mermaid
stateDiagram-v2
    [*] --> not_installed
    not_installed --> installing: pbm.install
    installing --> installed: agents up, no storage
    installing --> not_installed: failed, cluster kept with a warning
    installed --> configured: pbm.configure applied a storage
    configured --> protected: a policy applies and the last backup succeeded
    protected --> configured: policy removed
    not_installed --> external: PBM found at import, PMM does not own it
    external --> configured: pbm.adopt
```

Overlays on any state: `paused`, `on_hold`, `pending_apply`, `drifted`, `restoring`, `partly_restored`, `writes_blocked`, `degraded` (agents down, the last backup failed, PITR behind).

How far the settings are applied is reported beside the PBM state, in the cluster's backup summary (`PbmConfigureState`): a `state`, the operation it comes from, when PMM last applied, and a `reason` code with a `detail` text when there is something to say. Viewers read it too, so neither ever names the storage's location.

| `state` | Meaning |
|---|---|
| `none` | Nothing applied, and no storage set, or PMM does not own the cluster's PBM |
| `checking` | A configure is checking the members before it can be approved |
| `awaiting_approval` | A configure waits for an admin |
| `applying` | An approved configure is running |
| `applied` | PBM has the configuration the settings give |
| `pending_apply` | The settings give a complete configuration that is not the one last applied, and no configure is open: after a change at project or global scope, after a configure was abandoned once approved, or when an inherited storage was never applied. With the reason `config_unknown`, it means that PMM does not know which settings PBM has (below) |
| `cannot_apply` | The settings give no configuration PMM can apply, such as an incomplete storage; `reason` and `detail` say why |
| `failed` | The open configure failed; `reason` and `detail` say at what |

**When PBM's settings are not known** (`config_unknown`): a configure that may have reached PBM did not succeed and was abandoned, so PBM may hold its settings, even when the settings now give what PMM applied last. Showing `applied` then would send the next backup to the abandoned storage. So `backup.run` refuses, the review of the next configure shows the current values as not known, and only a configure that succeeds clears it. A failed configure of the very settings PMM applied last does not count, since PBM has those either way.

`checking` and `applied` can carry the reason `members_unread`, with the hosts in `detail`. It never changes what the operation does:
- **While checking**, PMM says from the first minute on what it waits for: it names the members that have no reading since the check began, or none from the last 5 minutes. While none of several members has answered, it says only that. The operation gives this text to every kind that checks the members, and keeps it as the reason when the check runs out of time.
- **When applied**, the members the configure succeeded without reading are named until a later scan reads them (§10.1). A member removed from the cluster is not named.

With typed keys (§8.5), the state can carry four more reasons:

| `reason` | State | Meaning |
|---|---|---|
| `storage_change_unfinished` | `pending_apply` | A member may hold another key than the applied one. Backups and restores are refused until the settings are applied again |
| `storage_key_replaced` | `pending_apply` | The key applied last is no longer in PMM, as after a new one was typed at a wider scope |
| `storage_key_missing` | `applied` | A member lacks the applied key, or has another one |
| `storage_key_not_running` | `applied` | The key is on the member, but pbm-agent does not run with it |

Fleet's Backup cell shows the state as a chip. A failed configure's chip says what failed:

| Chip | When |
|---|---|
| Check failed | A check before the apply: a member cannot become root, its pbm-agent is missing or at another release, its key file is too open, the agents did not verify, or the filesystem storage is not one directory all of them can use |
| Apply failed | PBM did not take the configuration, or PMM did not send it because the settings changed |
| Storage error | PBM took it, and the storage is unreachable or not initialized |
| Not verified | PBM took it, and PMM could not confirm the resync or read the result back |
| Config differs | PBM's configuration is not the one PMM applied |
| Restoring, Partly restored, Write block on | A restore works on the cluster, or left it so (§12.5) |
| Backups on hold, Backups paused, No scheduled backups | A restore put the schedules on hold; a pause is set; no rule of the cluster can run |
| Backups overdue; Scheduled backup failed, not good, skipped or missed | A rule got no good backup for two due times; what became of its last scheduled backup |
| Old backups not deleted | A deletion failed three times, or something has prevented deletions for an hour |
| Configure failed | Anything else, such as the apply blocked on a member whose pmm-agent is not connected or that has no `mongosh`: nothing is known to have been applied |

An `applied` cluster shows a chip, Not yet read, only while it has unread members.

---

## 8. PBM configuration ownership

### 8.1 The rule [D]

On a cluster whose owner is `operations`, **PMM's desired configuration is the truth** (D2). The apply step writes the whole document with `pbm config --file`. PBM refuses configuration changes while a backup or restore holds its lock, but allows them during PITR and deletes; the apply step therefore runs under `pbm_op`. It does not read PBM's lock first: when PBM refuses because another operation runs, the step fails with `pbm_busy`.

`--file` replaces everything, credentials included (§5.4). That is why credentials PMM does not hold are merged in on the host (§8.5) rather than left out. PBM's output is never fed back as configuration. Typed keys are not in the document at all (§8.5).

`--set` is not used, because it does not bump the epoch, writes null on a map key, refuses a first setup, writes one key per call with no atomicity, and cannot remove a key or write profiles (§5.4). One exception: `--set pitr.enabled` alone, which PBM handles with its own epoch bump. Profiles are written with `pbm profile add` and `pbm profile remove`. Nothing else in PMM writes PBM's configuration. A backup run never touches it.

### 8.2 Rendering [D]

The renderer is a pure function from the effective settings, the policy, the variables, the secret references and the target PBM version to PBM's document. It has one test vector per storage type: the form in, the expected document out. It refuses keys the target PBM version does not know.

### 8.3 What ownership means for users (R14) [D]

Shown before adopt, and in the documentation:
- PMM writes PBM's configuration from its settings. Changes made on the hosts or with `pbm config` are reported as drift, and can be put back by a change plan.
- PMM's schedules start backups. A cron job or another tool running `pbm backup` keeps working, and its backups show as "started outside PMM".
- PMM switches the agents to its own MongoDB user (§9.2).
- Storage keys kept on the hosts (source `host`) stay the admin's: PMM checks who can read the file that holds them, and never what is in it or whether pbm-agent loaded it (§8.5). Keys typed into PMM (source `pmm`) are PMM's: it places, replaces and removes them.
- Backups already in the storage stay and become visible through a resync. PMM deletes a backup it did not take only when retention covers it and the setting allows it (D19).

### 8.4 Keeping a found configuration (R15) [D]

At adopt the user chooses:
1. **Take PMM's settings**: the effective project or global settings for this cluster.
2. **Keep the found configuration as this cluster's override**: PMM converts the non-secret part of `admin.pbmConfig` into cluster-scope settings (storage, PITR, options). For the storage keys the user decides (D27):
   - keep them where they are (source `cluster`): PMM never reads them; the apply step merges them in on the host;
   - type new ones (source `pmm`), required when the storage itself changes;
   - have PMM read them once: offered only after a way exists to deposit a value read on a host into `om_secrets` without it passing through step output.

In both cases the first apply is a change plan, so the user sees the diff. It is empty when the found configuration is kept as it is. When adopt ships is [O1](#20-open-points-to-resolve).

### 8.5 Credentials PMM does not hold [D]

The core never assumes PMM holds the storage keys (D14). Each storage carries a credential source:

| Source | Where the keys live | What PMM renders | PBM 2.17.0 support [I] |
|---|---|---|---|
| `pmm` | `om_secrets`, typed by the user; on every data-bearing member, in a credential file that systemd gives to pbm-agent. Never in PBM's configuration | the document without keys | S3 through the AWS default chain. The members need systemd 247 or newer |
| `cluster` | PBM's own configuration in `admin.pbmConfig`, as found | the document without keys; inside one root step on one host, the step reads the current keys with `pbm config <key> -o json` and merges them in before `pbm config --file` (§5.4); a key changed on the cluster between the read and the write is lost ([O31](#20-open-points-to-resolve)) | every storage type |
| `host` | outside PBM's configuration: the agent's environment, a credentials file, an instance or workload role | the document without keys | S3 through the AWS default chain when the keys are empty, or a role with a token file; S3-compatible storage the same way only with PBM's `s3` type, since whether the `minio` type reads the chain is untested (below); GCS with workload identity; OCI instance principal; Azure without keys from 2.18.0 on, only with keys before. The environment variant needs the keys on every member |
| `vault` (later) | an external secret store | to be designed; PBM's S3 configuration has a `vault` block that 2.17.0 does not read | no |

- **Detecting keys without reading them**: `pbm config -o json` prints each credential field as `***` when set and empty when not, so scans report "set" or "not set" per field and never see a value.
- **What PMM stores for a `cluster` storage**: the source, the credential fields found set at adopt (by path, for example `storage.s3.credentials.secret-access-key`), and the adopt operation and time. Never a value, a hash or a fingerprint. The UI shows "keys kept in the cluster's PBM configuration, not known to PMM". Every scan compares set or not set per field, so a key that disappears becomes a drift row.
- **Changing a `cluster` storage in PMM**: when the bucket, endpoint or type changes, the kept keys may not fit. The check after the apply shows it (§10.1), and the user can switch that storage to `pmm` or `host`.
- **A key changed on the host** is invisible to PMM for `cluster` and `host`: PMM sees "set" and storage errors only (§11.3).
- **With `pmm`, `host` or keyless storage**, `admin.pbmConfig` holds no keys.
- **Keys kept on the hosts** go in `/etc/pbm-agent/storage.env` on every data-bearing member, as `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. The file is optional: with an instance role there is none. PMM's drop-in loads it when it exists (§9.3). PMM never writes, opens or removes it, and `pbm.uninstall` leaves it in place.
  - It must be a regular file, owned by root, with mode 0600, in a directory owned by root that only root can write. Neither may be a link. Scans report whether that holds (§11.1), and `pbm.configure` is refused on a member where it does not (§10.1).
  - pbm-agent reads it only when it starts, so after a change the admin restarts pbm-agent on that member. PMM cannot see whether that was done.
  - The storage form says all of this when the admin chooses keys on the hosts.
- **Keys typed into PMM** [D]. Built, not released, and closed by default ([O8](#20-open-points-to-resolve)): until they are opened, the UI does not offer them and the API refuses them.
  - PMM writes the key on each data-bearing member as a systemd credential of pbm-agent's unit, and points PBM at it with `AWS_SHARED_CREDENTIALS_FILE`. With systemd 250 or newer the file is encrypted at rest; with 247 to 249 it is plain and only root can read it. Below 247 PMM refuses the settings before it changes anything (`systemd_too_old`), and such hosts use source `host`.
  - The key is not in PBM's configuration, so not in the cluster's database or its backups. An administrator of the host and the operating system user that runs pbm-agent can read it.
  - pbm-agent reads the key when it starts, so placing one restarts pbm-agent on one member after the other. MongoDB is not restarted.
  - PMM's key wins over AWS keys in `storage.env`. That file stays, its other variables stay in effect, and PMM says that its keys are not used.

### 8.6 Why PMM-owned is simpler than running PBM as found

Running PBM as found means PMM must understand and keep working with any configuration anyone wrote: unknown profiles, PITR settings it did not choose, manual `--set` changes that skipped the epoch, storages without the cluster's prefix, several tools writing one document. Every feature (policies, retention, restore into another cluster, drift) then needs a branch for "configured by someone else", and none of it can be tested against a known shape. With PMM as the owner there is one shape, rendered from settings and tested by vectors, and anything else is drift with a reviewable plan. The one part of a found setup worth keeping, the credentials, is kept through the `cluster` source without PMM reading them.

---

## 9. Change plans, users and credentials

### 9.1 Change plans (R16) [D]

A change plan is created whenever something alters at least one cluster's desired PBM configuration or PBM installation: a settings change at any scope, a policy's PITR section, an adopt, a PBM version change, a storage key rotation. Schedule-only changes (a rule's cron, a pause) need no plan.

```
ChangePlan
  id, trigger (settings change, policy, adopt, upgrade), created_by, created_at, expires_at
  status: computing | ready | approved | applying | done | failed | cancelled | stale
  clusters[]
    cluster_id, desired_version, applied_version
    diff: non-secret keys (old -> new); secrets: "changed" or "unchanged"
    steps: e.g. pbm_install, apply_config, profile_add, pitr_on, agent_restart, resync
    validation: PBM version support, agents healthy, key file safe, locks free
    impact: "PITR stops for about N seconds", "existing backups under the old prefix stay"
    operation_id (once applying)
```

- Computing a plan changes no cluster and writes nothing to the storage. Validation reads host facts only. The storage is tested after approval ([O26](#20-open-points-to-resolve)). For a filesystem storage, PMM checks before the apply that the members share the directory, so a failure leaves PBM's configuration as it was. For S3, PMM has no probe of its own: after the apply, PBM resyncs and every agent checks the storage, and the operation succeeds only when that is clean (§10.1). A wrong bucket or key is therefore found once PBM already has the new configuration. The exception is a change of typed keys for the same storage, which each member proves first (below).
- **A change of typed keys** [D]: PMM places the key on each member, one after the other and the primary last. What each member then proves depends on the change:
  - **The storage stays the same, and PBM is known to have its configuration.** Each member proves the key against the storage before the next one gets it. PMM does not apply the configuration again, because an apply makes PBM read the storage again and clears its records of earlier restores. A member where the new key does not work gets back the typed key that worked there before, if it had one, and the change stops with the reason.
  - **Any other change**, such as the first configuration, another storage, or a PBM configuration PMM is not sure of. Each member proves only that pbm-agent runs with the key. PMM then applies the configuration, and the check after that shows whether the key works (§10.1). No former key comes back.
  - While a member may hold another key than the applied one, PMM starts no backup and no restore on that cluster.
  - The plan names the members that get the key. Applying an unchanged key places it again only where it is missing, and restarts pbm-agent only there. The configuration is then applied again too, and the plan says that it is the same one.
  - A member added later gets no typed key by itself. PMM shows `storage_key_missing` (§7.6) until the settings are applied again.
  - A key that was ever part of a configuration PMM sent to PBM is refused: the admin creates a new one at the storage provider.
- **Which old key can be revoked** [D]: for each key it placed, PMM tells admins "do not revoke yet", with the hosts that have it or may have it, or "you can revoke it", once every member is known to run with another key. An admin can also state that a key was replaced at the provider. PMM accepts that only when no managed cluster uses the key and no member that PMM can still configure may have it. `ConfigurePbm` can also only remove replaced keys that are left on hosts.
- **A host that is lost for good** [D] holds a change of the storage settings back while its member is in the replica set, because PMM cannot tell a dead host from one that still works with the old settings. The admin removes the member from the replica set, then its service from PMM, and applies the change. If the change failed already (`agents_not_ok`, §10.1), it is enough to remove the member and resume. PMM cannot uninstall PBM from a lost host, so it refuses to uninstall such a cluster; releasing it with the key kept is the way out (§13).
- **Over many clusters**: a plan is a parent operation of a new kind, `backup.plan`, with no cluster. While `ready` it waits in `awaiting_confirmation`. Approving it creates one child operation per cluster through `parent_operation_id`. The plan aggregates its children's progress and errors, and can be retried for the failed clusters only. How a partly failed plan reads is [O6](#20-open-points-to-resolve).
- **On one cluster** (the first slice): no parent. A plain `pbm.configure` operation waits in `awaiting_confirmation`.
- A plan goes `stale` when the settings it was computed from change again; the user recomputes it. On one cluster, a Confirm of a stale configure is refused and the operation keeps waiting; the admin cancels it and configures again.
- **When the facts, not the settings, are out of date** at Confirm, because a member changed or its reading is more than 5 minutes old, the operation goes back to `checking` and reads the members again. The UI then shows the check, and offers Approve only while the operation waits for approval at the version whose plan was read. An open dialog also follows an approval, a cancel, a resume or an abandon made elsewhere.
- **Approval window**: a proposal waits for approval for 24 hours. Then it is cancelled as expired and its pending keys are deleted. A configure that failed in its check is cancelled the same way 24 hours after it failed. The 30-minute deadline starts again at Confirm; with typed keys it has 10 minutes more for each member.
- **One configure at a time**: a storage change on a cluster with an open configure is refused, naming the open operation. It does not replace the first one. `ConfigurePbm`, which proposes no change of its own, returns the open configure instead. Any other open PBM work refuses both: an install or uninstall of PBM, a backup, a delete, a restore check or a restore (§10.3).
- Backup's keys that render into PBM's configuration are marked `converges_onto_hosts`, so the platform's `UpdateSettings` and `DeleteSettingOverride` refuse them (managed-clusters D19). The storage and its keys change through an admin call of their own, `UpdateBackupStorage`, which writes through one function. B1 has no host operation, so there it writes at once. From B3 on, a change at cluster scope is a proposal that `pbm.configure` carries and writes at Confirm; until then the stored settings do not change. A change at global or project scope is still written at once, and each cluster it reaches shows `pending_apply` until it is configured. Typed keys wait in a pending secret bound to the operation, so the proposal and its approval carry the secret's id, never the keys; the secret is promoted at Confirm, and deleted when the operation ends without one. This is [O23](#20-open-points-to-resolve)'s proposed answer, taken provisionally.
- **The calls**, admin only: `UpdateBackupStorage` returns the operation a cluster's change became; `ConfigurePbm` applies the settings as they stand; `GetBackupConfigurePlan` returns the change, computed when it is read: each non-secret key's old and new value, each storage key as `set`, `changed`, `unchanged` or `removed`, what applying does, and whether the plan is stale.
- Admins approve plans (D5).

```mermaid
sequenceDiagram
    participant U as Admin
    participant M as pmm-managed
    participant X as PMM Extensions (om_backup)
    participant H as Database host
    U->>M: change a backup setting
    M->>M: render desired configuration per affected cluster
    M->>X: check scan (host facts, no write)
    X->>H: read the members
    H-->>X: facts
    X-->>M: validation per cluster
    M-->>U: plan: diff, steps, impact (awaiting_confirmation)
    U->>M: approve
    M->>M: one pbm.configure per cluster (children of backup.plan)
    M->>X: apply steps under pbm_op
    X->>H: pbm config --file, then a resync
    H-->>X: result
    M->>X: scan until PBM settles on the storage
    X-->>M: applied configuration, agents, storage state
    M-->>U: plan done or failed per cluster
```

### 9.2 MongoDB users [D]

| User | Created by | Roles | Used by |
|---|---|---|---|
| `om_pbm`, one per cluster (one password on every replica set of a sharded cluster, as PBM requires) | the automation user through `om_dbops` | PBM's documented set: the custom role `pbmAnyAction` (any action on any resource), `readWrite` on `admin`, and the built-in roles `backup`, `restore` and `clusterMonitor` | every pbm-agent, and PMM's command-line steps on the hosts |

- `pbmAnyAction` is a custom role, so `om_dbops` gains `createRole` (P2).
- **Who creates it**: the automation user through `om_dbops`. Install and import both record a durable `pmm_automation` (P14), so PBM can be installed later on any managed cluster.
- **One user, not two** (D7; R11 asks for two, [O25](#20-open-points-to-resolve)). PBM's command line connects with any connection string, so a separate command-line user is possible. A second user needs the same privileges, so it adds a login to rotate and protect without reducing risk. PMM's steps run on a database host and read the string the agents use there, so the password does not travel for scheduled runs.
- **Imported clusters with PBM** (R11): adopt creates `om_pbm`, rewrites each member's connection file, restarts the agents one member at a time, and leaves the old user untouched for the customer to drop. If the automation user cannot create users, adopt stops with the reason.
- The password lives in `om_secrets`, and on the host in the agent's connection file (§9.3).
- **After a restore** that brings back users as they were at backup time, PMM must regain its own users: through `om_pbm` after a full logical restore (§12.6); after a logical PITR or a physical restore, how is [O18](#20-open-points-to-resolve).

### 9.3 The agent's connection file [D]

PMM follows PBM's documented method of keeping credentials with systemd [I: PBM documentation]: a pbm-agent YAML file that holds only `mongodb-uri`, read with `-f` (PBM 2.9.0 and later). The unit runs as `mongod` (§5.4). The host's systemd release picks the file's form. From systemd 247 a host that cannot load a unit's credentials is refused, not given a weaker form (below):

| systemd | Releases Operations installs onto [I] | Form | At rest |
|---|---|---|---|
| 250 or newer | Ubuntu 24.04 (255), Rocky 9 (252), Rocky 10 (257) | encrypted with `systemd-creds encrypt --name=pbm_connection.yaml` (host key, plus TPM2 where present); the drop-in sets `LoadCredentialEncrypted=`, `PrivateMounts=yes` and `ExecStart=/usr/bin/pbm-agent -f /run/credentials/pbm-agent.service/pbm_connection.yaml` | encrypted; plaintext only in the service's private in-memory folder while it runs |
| 247 to 249 | Ubuntu 22.04 (249) | a root file of mode 0600, handed to the agent with `LoadCredential=` and read from the same path | plaintext, root only |
| older | Rocky 8 (239) | a file of mode 0640, owner root, group of the user the agent's unit runs as (`mongod` in the packaged unit), passed with `-f` | plaintext, readable by that group, like mongod's own keyFile |

- **The credential is named by its path** [V: live, systemd 247, 249, 250 and 252 in containers]: the drop-in passes `/run/credentials/pbm-agent.service/pbm_connection.yaml`, never `%d`. systemd expands `%d` only from 251. On 247 to 250 it rejects a command line that uses it, and because the drop-in clears `ExecStart=` first, the agent is left with no command and does not start. The path works from 247, and the agent's own user, `mongod`, reads it.
- **Credentials must load**: where systemd supports credentials, the step first checks that this host can load them. A transient unit gets a fixed value that is not a secret with `SetCredential=`, and must read it back from `$CREDENTIALS_DIRECTORY`. systemd mounts credentials under `/run/credentials`, which fails where `/` is not a shared mount, as in Docker containers and some LXC setups (§5.4). After three failed tries the step ends blocked with `no_credentials`. It never falls back to the group file there, so a passing fault cannot leave a weaker form on a host that supports a stronger one; the group file is for systemd without credentials only.
- On Ubuntu 22.04 and Rocky 8 the password cannot be encrypted at rest. Backup is supported there, with a warning in the UI (D24).
- **No database in the path**: `mongodb://om_pbm:<password>@localhost:<port>/?authSource=admin`. The step refuses to write another form (§5.2).
- **No `directConnection=true`**: the command line uses the same string and must find the primary (§5.4).
- **A drop-in, never the packaged unit**: PMM writes under `/etc/systemd/system/pbm-agent.service.d/`, which a package upgrade does not replace. Scans see it as a unit drop-in.
- **The drop-in clears `PBM_MONGODB_URI`** with `UnsetEnvironment=PBM_MONGODB_URI`, because an environment value beats the `-f` file (§5.4). This applies to every install, not only to adopt.
- **The drop-in loads the admin's storage keys** with `EnvironmentFile=-/etc/pbm-agent/storage.env` (§8.5); the `-` lets the agent start without the file. systemd applies `UnsetEnvironment=` after every environment file, so a `PBM_MONGODB_URI` line in that file has no effect. For typed keys PMM adds a drop-in of its own, whose settings win (§8.5).
- **What it protects**: on systemd 250 or newer the password is never in plaintext on disk; in every form it is out of the process environment and out of the package's environment file. It does not protect against root on a running host, which PMM's own steps rely on (§10.4). Without TPM2 the key sits on the same disk.
- **Rotation**: the agent reads the credential only when it starts, so a new password means a new file on every member and an agent restart, one member at a time.
- Adopted clusters keep their found file until adopt rewrites it.

### 9.4 Credential delivery (R10) [D]

Backup uses the delivery path install uses, and moves with it when it is replaced (D8). Under [PMM-15976](../PMM-15976-script-runs/spec.md) a secret reaches the host as a file of mode 0600 in the run's directory.

| Secret | Origin | Needed by | Consumed on the host | Kept on the host |
|---|---|---|---|---|
| `om_pbm` password | generated, at least 24 random bytes | `om_dbops` on each replica set's primary; every member's agent at install, adopt, repair and rotation | user creation over the loopback address on the primary; piped into `systemd-creds encrypt` (or written as the file on older systemd) | the connection file (§9.3) |
| Storage keys typed into PMM | the user | every data-bearing member, one after the other | the key alone, as the secret of the step that places it | a credential file of pbm-agent's unit: encrypted with systemd 250 or newer, otherwise readable by root only (§8.5) |
| Storage keys found at adopt | the cluster | nobody, while they stay on the host | merged on the host (§8.5) | unchanged |
| PMM's command-line connection | the agent's connection file on that host | every command-line step, and the two `mongosh` reads (§10.6) | `PBM_MONGODB_URI`, set inside the step for each `pbm` process only, or a variable of its own for the one `mongosh` process, from `systemd-creds decrypt` (or the file on older systemd) | the same file; nothing travels |

Rules for backup's steps:
- A step gets a secret only through its own dispatch, filled from `om_secrets` by one named function per step kind, so moving to a new channel is one change per step.
- Never in step arguments, a command line, URLs, step output, results, logs or error messages. Facts and results say "set", "changed" or "not set", never a value or a hash.
- Host scripts use `set -euo pipefail`, never `set -x`. They keep temporary files in a private directory (0700, removed on exit) on a tmpfs: `/run` for root steps, `/dev/shm` for steps that run without root. Without a tmpfs a step fails closed (`no_tmpfs`), so no staged copy of a secret reaches a disk.
- Typed storage keys go to every data-bearing member, since each member's agent reads the storage itself, and never to an arbiter. Keyless storage (instance or workload roles) is offered first and needs no delivery. When typed keys ship is [O8](#20-open-points-to-resolve).
- No value read on a host comes back to PMM.
- At rest: `om_pbm` and typed storage keys stay in `om_secrets` while PMM owns the cluster's PBM, because a member that is repaired or configured again needs them. `pbm.uninstall` deletes `om_pbm` and a key typed for the cluster; a key typed for a project or for all clusters stays (§10.1).

---

## 10. Operation kinds

### 10.1 Catalogue [D]

| Kind | Steps (on database hosts unless noted) | Locks |
|---|---|---|
| `pbm.install` | privilege and script-run eligibility; refused when one host runs two data-bearing members, since a host has one agent unit; create `om_pbm` on the primary through `om_dbops` (once per cluster), so that no agent starts before its user exists; per data-bearing member: install the package (target version, 2.18.0 or newer, by default 2.18.0; §5.1), write the unit drop-in and the connection file, start the agent; verify the agents (below); refresh the backup state (below). Run again after a failure, it converges what the failed run left; only a successful install (owner `operations`) or open PBM work refuses it | `pbm_op` exclusive |
| `pbm.adopt` | read facts; create `om_pbm`; write connection files and drop-ins and restart agents member by member; optionally convert the found configuration (§8.4); resync; set owner `operations` | `pbm_op` exclusive |
| `pbm.configure` | refused unless PMM owns the cluster's PBM and `backup.allowed` is true, and while PBM work is open or `pbm_op` is held; the check blocks a member that cannot become root, has no running pbm-agent at the release PMM installed (`pbm_agent_missing`, `pbm_version_mismatch`), or has an unsafe key file (`pbm_key_file_too_open`: "on `<host>`, /etc/pbm-agent must be a directory (not a link) owned by root that only root can write, and the storage key file storage.env in it, if present, a regular file (not a link) owned by root with mode 0600"); after approval: verify the agents; for a filesystem storage, check that the members share the directory (below); with typed keys, place the key on each member (§9.1); apply through one member and resync (below), unless only the key changed; refresh the backup state until PBM settles on the storage (below); record the applied configuration. Later: profiles; PITR on or off; for a prefix move (§7.2), a full backup before PITR goes back on | `pbm_op` exclusive |
| `pbm.upgrade` | per member: upgrade the package, restart the agent, wait; refused while a backup or restore runs. Versions are mixed until the last member ([O37](#20-open-points-to-resolve)) | `pbm_op` exclusive |
| `pbm.repair` | reinstall or restart missing agents, rewrite connection files | `pbm_op` exclusive |
| `pbm.uninstall` | refused, naming the member, while a member that holds PMM's PBM items can no longer run a host step (it has no service any more); read whether PBM is at work, and refuse while it is; PITR off; stop agents; remove packages and files, purging the package on Debian-family hosts, where a plain remove leaves it in a state scans still read as installed; remove every storage and encryption key from PBM's records in the cluster's database, also keys a person put there, which the confirmation says so that an encryption key can be saved first; drop `om_pbm` if the cluster stays, which in the same step clears the cluster's backup owner and deletes the `om_pbm` secret, so an uninstall abandoned after it leaves PBM installable again; refresh the backup state (below). PBM's own collections in `admin` stay, without those keys (D38), and a key typed for the cluster is deleted from PMM, while one typed for a project or for all clusters stays | `pbm_op` exclusive |
| `backup.run` (scheduled or on demand) | refused unless backup is on, the settings are applied and PBM is idle with a storage it can use; read PBM again; start `pbm backup ... -o json` and record the name; observe until done; check it (namespace list, index manifest). Details below | `pbm_op` exclusive, from the start until the operation has ended |
| `backup.delete` | recorded by an admin, or by the policy clock for a backup its rule no longer keeps (§7.1); read PBM and check the backup; `pbm delete-backup --yes` (the recordings pass `--yes` on every release) on one member; read PBM until the backup is gone. Details below | `pbm_op` exclusive |
| `backup.cleanup` | PITR trim to the window; designed with PITR. Old backups go through `backup.delete` | `pbm_op` exclusive |
| Cancel of `backup.run` | not a kind: the cancel step of `backup.run` (P19), run when it is cancelled or passes its deadline: `pbm cancel-backup`, then observe that the backup stopped. PBM's command names no backup ([O30](#20-open-points-to-resolve)) | the `pbm_op` that `backup.run` holds |
| `backup.resync` | `pbm config --force-resync`; reconcile records | `pbm_op` exclusive |
| `restore.check` | reads PBM, the backup and the cluster, and reports what a restore would change; changes nothing on the cluster. Steps `restore_inventory`, `restore_write_block` (whether writes can be blocked), `restore_preflight` and `restore_compare`, 30 minutes; the cluster is read first, because PBM answers only through a primary. It ends early when a data-bearing member's pmm-agent stays away (§12.2). A failed check ends by itself as `abandoned`, so it keeps no lock and cannot be resumed. Details in §12.2 | `pbm_op` exclusive |
| `restore.run` | an admin confirms it by typing a phrase, within one hour, on a check at most one hour old. Steps: `restore_inventory`, `restore_preflight` and `restore_ready`, the check again on live readings; `restore_guard_on`, the write block on and PMM's monitoring off; `restore_start`; `restore_observe`; `restore_users`; `restore_verify`; `restore_guard_off`. 24 hours from the confirmation on (§10.2). Details in §12 | cluster exclusive and `pbm_op` exclusive |
| `cluster.allow_writes` | after an admin confirmed it, or without that when PMM lifts its own block after a restore that changed nothing or an abandon asks for it, lifts the write block that PMM left on after a failed restore (§12.5), as `om_pbm`, or as `pmm_automation` when that login fails. When it is allowed: §12.5 | none, because the failed restore keeps both; one per cluster at a time (provisional) |
| `cluster.mark_repaired` | a record only: an admin states, by typing a phrase, that a partly restored cluster was repaired in another way (§12.5) | none |
| `backup.plan` | parent of a change plan over many clusters; runs nothing on a host (§9.1) | none |

Install's verify [D]:
- PBM 2.17.0's command line lists no agents before a storage configuration exists (§5.3), so verify reads PBM's agent records instead. A root step on one member reads `admin.pbmAgents` with `mongosh`, through the agent's own connection string, set in the environment of that process only, with read preference `secondaryPreferred` (§10.6).
- It passes when this replica set has at least as many agents as the members the operation stepped, each with a heartbeat within 60 s of the cluster time, `pbms.ok` and `nodes.ok` true, at the installed version. Storage is not checked before configure. A record whose heartbeat is older than the operation's start is ignored, because `pbm.uninstall` leaves one record per former agent.
- A dispatch that a pmm-agent refuses because it is not connected blocks a step only once the refusals have lasted 3 minutes; verify tries the other members first.

Configure's check [D]:
- It reads host facts only, from a scan requested after the configure began, never the facts of an earlier check. So a key file fixed after a failed check is read again. At Confirm those facts may be at most 5 minutes old (§9.1).
- While a member has not been read, as when its pmm-agent is away and the scan ends partial, the check asks for another scan under a new key, at most one every 30 seconds, until every member is read, a rule blocks or the operation reaches its deadline.

Configure's shared-directory check [D] (`pbm_fs_check`), for a filesystem storage only, after approval and before the apply:
- **What it proves**: every data-bearing member's pbm-agent sees one directory, and each can write in what the others create there. PBM creates its directories writable by their owner alone, so agents that the storage sees as different users would pass a check of the directory itself and then fail backups. The check makes such directories and writes in them. It does not compare user ids, which a file server may map.
- **How**: one member, the writer, creates a marker and a directory of its own. Every other member looks for the marker, makes its own directory and writes in the writer's. Then the writer writes in each of theirs and removes what the check made. Both directions against one member cover every pair. A member repeats its look for about a minute, because an NFS client can show an old listing.
- The file work runs as pbm-agent's own user, groups and umask, never as root. The storage directory must exist: the check never creates it and never changes an owner or a mode.
- **Any failure fails the step** and leaves PBM's configuration as it was, naming each member and what to do there: the directory is missing, not writable, not shared, or owned by another user (`storage_owner_mismatch`), the storage does not answer, or the agent runs in a context the check cannot reproduce. It does not look at the directories already in the storage, so the text for another owner also says to give those to the user the agents then share.
- **Every agent must be reached.** A filesystem configure is refused while a monitored data-bearing member has no PBM installed by PMM. The verify step before the check fails when PBM lists an agent that is neither a member of the operation nor a known arbiter (`storage_agent_unmatched`). One gap is known: a data-bearing member that PMM does not monitor, on the same host as an arbiter, is taken for the arbiter's agent and not checked.
- **Repeats**: each attempt uses new names, so an earlier attempt can neither satisfy nor disturb it. An attempt that failed only because steps were lost, as when a pmm-agent stops, starts again for up to 3 minutes. A Resume before the apply has succeeded runs the verify and the check again; so does one that applies again.
- **Leftovers**: after a failure each member removes what it made. What it could not remove, a new attempt after a Resume tries once more, and a later check removes the check's own files once they are an hour old.

Configure's apply [D] (`pbm_config_apply`):
- It runs as root on one member, a secondary first and the primary last, and moves on to the next while a member's pmm-agent is not connected.
- **It stays on one member.** The member is recorded before each dispatch. Once a dispatch was accepted, or its outcome was lost, the apply never moves to another member, across Resume too, so PBM gets one configuration from one host. `pbm_busy` does not lift that: PBM may have taken the configuration and refused only the resync. If that member's pmm-agent stays disconnected, the step blocks and names the host: start it and resume, or abandon the operation and configure again.
- PMM renders the settings again just before sending, and fails with `settings_changed` when they no longer give the approved configuration. A document that holds PBM's mask `***` is refused (`masked_value`).
- **Every apply ends with a resync**, which writes PBM's init file to a storage that has none. PBM starts one itself only when the document changes the storage. So the step counts, with `mongosh` on the primary, the resync commands in `admin.pbmCmd` since it started, and runs `pbm config --force-resync` when there is none. Applying the same document again after the storage was fixed therefore still initializes it.
- It fails with `config_refused` or `pbm_busy`; with `resync_refused` or `resync_unknown` when PBM took the configuration but refused the resync, or `mongosh` could not read whether one started; and it is blocked with `no_mongosh` before anything is applied on a member without `mongosh`. Each member needs `mongosh`, as install's verify does.

Configure's refresh [D], in place of the rule below:
- The first scan starts 20 seconds after the apply, a little over the agents' 15-second storage check, and reads the cluster through the member that applied.
- **It succeeds** when a read collected since the scan started shows the configuration PMM applied, no resync running, every agent the read lists healthy with no storage error, at least one of them, and the storage initialized, and the applying member itself was read. An arbiter does not count: PBM lists it as an agent that is never ready. Another member that the ended scan could not read does not hold it back: the summary names it until a later scan reads it (§7.6).
- **A storage error** fails it with `storage_unreachable` only once reads have shown it for about a minute, because an agent can still report the storage it had before. `storage_not_initialized` (§11.1) counts as a storage error. When that fact is null, the read neither settles the refresh nor starts or clears an error.
- Another configuration than the applied one fails it at once (`config_not_applied`).
- It waits 10 minutes at most, then fails with `resync_not_finished` while a resync still runs, `agents_not_ok`, which names the hosts whose agent PBM lists as not ready, or `state_not_refreshed`. A member that is down holds the refresh back as long as it is in the replica set (§9.1); while it waits, PMM names those hosts.
- **Resume after `storage_unreachable`** applies the configuration again, as a new attempt on the same member, and then refreshes, so that PBM reads the fixed storage. The first apply keeps its record (P21).

Backup [D] (`backup.run`), a full logical backup on demand (`RunBackup`, admin only):
- **Refused** when backup is off for the cluster, the settings are not applied, the storage path is shared (§7.2), or a recent read shows PBM busy or without a usable storage. A second call while one is open returns the open operation. The check is configure's, on a fresh scan. The operation can be cancelled only until it runs.
- **Before the start** it reads PBM through one member, and starts nothing while PBM runs something, an agent other than an arbiter's is not ready, or the storage has an error.
- **The start** is one `pbm backup` at most, also when its answer is lost (§10.2).
- **The watch** reads `describe-backup`, every 15 seconds at first and every 5 minutes on a long backup. That goes on saying running after the agent taking the backup died, so the watch also reads `pbm status`, and fails with `backup_stalled` once at least three reads over 5 minutes have shown the backup stalled. Reads that fail say nothing of the backup: the watch goes on through other members and fails only after 10 minutes of them. A failure text never says that the backup failed unless PBM says so.
- **The check at the end** lists the namespaces the backup's files hold and records the manifest (§7.5). The operation fails with `namespaces_missing` when the backup lacks a namespace that existed when it ended; the backup is kept with that warning. A list that was cut proves nothing missing. A collection created while the backup ran does not count as missing; one dropped, renamed or changed meanwhile, its indexes included, gives a warning, not a failure.

**A stalled operation** [D]. PBM can go on naming an operation whose agent died. PMM then does not wait for it to end. It fails with `pbm_resync_stalled`, `pbm_delete_stalled`, `pbm_restore_stalled` or `pbm_operation_stalled` and names the way out: once nothing runs any more, apply the backup settings again. Two cases do not stop PMM: sending a delete again after its own stalled one, and a new restore check or restore after PMM's own dead restore, once every agent that may have run it was restarted.

Delete [D] (`backup.delete`), one backup (`DeleteBackup`, admin only):
- **Refused** for a backup that runs, one that is missing, one that no scan has listed since PBM was last configured, and an incremental one, because PBM deletes it together with every backup that builds on it. PBM itself refuses the base of point-in-time recovery (`pitr_base`). A backup PMM did not take is refused while the storage path overlaps another cluster's (`storage_path_shared`), as it may belong to that one.
- It works while backup is switched off for the cluster by `backup.enabled`, and is refused while `backup.allowed` is false.
- **PBM can return before a delete ended, or after it failed on the storage.** So the last step reads `pbm status` until the backup is no longer listed and PBM runs no delete. It fails with `delete_not_done` when the backup is still listed, after 5 minutes in which PBM ran nothing or after 10 minutes in any case; or with `delete_still_running` when it is gone from the list but PBM still reports a delete. The backup then carries the warning `delete_sent` (§7.5).
- **Resume** checks the backup again and sends the delete again. That is safe, since a backup PBM does not know counts as deleted.
- PBM goes on naming a backup as running after its agent died. Once status has shown it stalled for 5 minutes, it can be deleted. Other work that stalled follows the rule above.

Refresh of the backup state [D], the last step of `pbm.install` and `pbm.uninstall` (`refresh_backup_state`, once per replica set):
- It requests a managed scan of the cluster. A request that errors is retried as the same request, so PMM Extensions returns the scan it recorded instead of starting another; a scan that ends failed, skipped or partial without the readings it needs is followed by a new request, at most one every 30 seconds, so a fault that fails each scan at once does not fill PMM Extensions' scan history. After an install the scan also reads the cluster's PBM state, one read outside the 5-minute interval (§11.1).
- It completes once every member the operation stepped on has a reading collected at or after the scan started, and after an install the cluster's PBM read too. Fleet's Backup state is then current when the operation ends.
- It fails only when 5 minutes pass without a fresh reading, whatever the last cause, with reason `state_not_refreshed`: "PBM was installed and verified, but the backup state could not be refreshed", or "PBM was removed and its user dropped, but the backup state could not be refreshed". The operation fails with it and still holds the cluster's PBM work, so release and cluster uninstall stay refused until it is resumed or abandoned (P20). Resume runs only this step again, with a new request and a new 5 minutes.
- The Install PBM and Uninstall PBM dialogs show the operation's steps live, one column per host, as the cluster install does, and read the new state when the operation ends.

### 10.2 Long work [D]

Runs happen at most once and can be lost on a pmm-agent restart (PMM-15976). So `backup.run` and `restore.run` are a **start step** that records PBM's name for the run, and **observe steps** that poll `describe-backup` or `describe-restore` against a deadline. A PITR restore's start can return its point in time and no name: A then finds the name in `pbm list --restore` [V: `agent/runner/jobs/pbm_helpers.go:132-137`, `:602-628`], and the recordings hold no PITR restore yet (§2). A lost observe step is run again. Cancel is a step of `backup.run` that the platform does not run yet (P19).

**A lost start of a backup** is never sent again blindly, because PBM has no idempotent start and would take a second backup:
- PMM records that it sends the start before it sends it. A start whose outcome does not prove that PBM started nothing is looked for in PBM's own list.
- PMM takes a backup for its own when PBM named it for this start, or when it is the only full logical backup whose name falls in the time the host ran the command, by the host's clock. The record then says that it was adopted.
- Otherwise the operation fails with `start_ambiguous`, naming the candidates, or, about 4 minutes after the start was lost, with `backup_not_started`. Resume looks for the backup first, and starts a new one only when PBM shows none ([O30](#20-open-points-to-resolve)).

**A host step runs once** on the executor in use, Nomad, too. By default Nomad starts a job again when its host was away for a while. PMM Extensions tells it not to, and the first run leaves a claim on the host, so that a second one is refused before it acts; a host that cannot store the claim starts nothing. A run whose host stays away ends as lost after an hour by default, 6 days at most. Two gaps remain: a host that reboots and comes back within that time runs the interrupted step from its beginning, and a job sent before the upgrade to this version is not covered.

Deadlines: the platform fails a running operation at its deadline and keeps its locks; it sends nothing to PBM, which goes on running [I: managed-clusters §11.1]. What backup wants on top of that [D], and how long each deadline is, are [O21](#20-open-points-to-resolve):
- **Backup**: send `pbm cancel-backup`, observe that the backup stopped, and only then release `pbm_op`. That is `backup.run`'s cancel step (P19). Until P19 is built, a backup has 6 hours; past that the operation fails, saying that PBM may still run the backup, and Resume goes on watching it.
- **Restore**: PBM has no restore cancel, and a physical restore may still be replacing files. A logical restore has 24 hours from its confirmation (provisional). Past that the operation fails and keeps its locks; PBM may go on, and Resume goes on watching it.

### 10.3 Locks [D]

- `pbm_op:<cluster>` is a lock resource this design adds. The platform's lock resource kinds are free text, so it needs no migration [I: managed-clusters §8]. It is not the external-writer seam of PMM-15956, which holds locks for writers outside the operation model: backup's kinds are operations and take `pbm_op` through their lock sets.
- `pbm_op:<cluster>` is taken exclusively by every kind that changes PBM state, and held until the kind ends; `backup.run` holds it until the operation has ended.
- **One is open at a time.** An install, uninstall or configure of PBM, a backup, a delete, a restore check and a restore refuse each other from the trigger on, before any of them holds the lock. A failed one counts as open until it is resumed to its end or abandoned. So while a host is out of contact, no other backup of that cluster can start until the operation ends. A failed restore that can no longer run does not refuse a new check or restore (§12.5).
- Every kind except `restore.run` and `cluster.allow_writes` takes `pbm_op` only, never a cluster lock (D25). `cluster.allow_writes` takes no lock (§12.5). A failed operation can keep its locks until Resume or Abandon (below; `restore.check` never does, §10.1), and member-changing kinds take the cluster lock exclusively; a cluster lock on a failed PBM step would stop MongoDB operations on the cluster. Whether member-changing kinds take `pbm_op` too, so that none runs during a backup, is [O22](#20-open-points-to-resolve).
- Release and cluster uninstall refuse while PBM work is open on the cluster: a `pbm.install`, `pbm.uninstall`, `pbm.configure`, `backup.run`, `backup.delete`, `restore.check` or `restore.run` that has not finished, one that waits for approval included, or an operation that holds `pbm_op`. Cluster uninstall also refuses while PMM's PBM is installed, until `pbm.uninstall` has removed it (P20, §13). They refuse while PMM's write block is on, too (§12.2).
- `restore.run` also takes the cluster's exclusive lock, so no member-changing kind runs during a restore. A failed restore keeps blocking: the cluster's state is unknown until it is resolved.
- A scheduled start that finds `pbm_op` held, or PBM not ready, waits until its rule's start limit ends or the rule is due again, whichever comes first, and is then recorded as skipped, with the reason (§7.1).
- A failed PBM kind should not stop other work on the cluster. The platform, though, raises `operation_failed` on the cluster for any failed running operation; the backup kinds built so far are exempt from it. Its release rule keeps a failed operation's locks only when the kind is resumable, but its failure path keeps them in every case today [I: drafts, `managed/services/om/operation_locks.go:80-88`, `managed/services/om/operation_running.go:418-436`]. So a failed backup or delete holds `pbm_op` until Resume or Abandon. The policy clock abandons one by itself when it starts the next scheduled backup, and a failed delete of its own also before it goes on deleting old backups, but only when PBM was seen idle after what the failed one sent. It never ends any other failed operation. Which backup kinds are resumable, and how a PBM failure ends, is [O20](#20-open-points-to-resolve).
- A member added while PBM is installed is caught by drift (agent missing), and `pbm.repair` is offered.

### 10.4 Where the command line runs [D]

- On a data-bearing member with a healthy pbm-agent, preferring a secondary. Arbiters and members without a service are never targets (P9). On a sharded cluster the step runs on a config server member, so that the agent's localhost string reaches the config server replica set (§15).
- **Its connection string**: the `pbm` command line takes it only from `--mongodb-uri` or `PBM_MONGODB_URI`, and has no file option [I: PBM 2.17.0]. The step, as root, decrypts the agent's credential with `systemd-creds decrypt --name=pbm_connection.yaml` (or reads the file on older systemd) and sets `PBM_MONGODB_URI` for the `pbm` process only. The agent's localhost string serves the command line too, from a secondary and after a change of primary (§5.4).
- **Script runs must be enabled** on that member (PMM-15976). Preflight picks another eligible member, or reports that none is.
- **Reading the cluster** (`cluster_inventory`, a step of `restore.check`) uses `mongosh`, not `pbm`. It runs as root on a data-bearing member, finds the primary and reads there as `om_pbm`: the databases with their sizes, the namespaces with their options and indexes, the names of users and roles, the connected clients by application and user, the members, the feature compatibility version and the time of the last write. It returns names, never a value of a user, a filter or a validator. It fails when it cannot read one of the lists a comparison needs, so a failed read never looks like an empty cluster.

### 10.5 The `om_backup` app [D]

Every PBM step lives in a new PMM Extensions app, `om_backup` (D1): install, upgrade, repair and uninstall of PBM, configuration apply, backup, restore, delete, resync and the command-line reads. `om_bootstrap` stays about MongoDB.
- It follows `om_dbops`: the step contract, dispatch and executor adapter come from `shared/om`.
- The PBM output parser lives in `shared/om/pbm`, where the scans of PMM-16145 put it [I: draft pull requests]; `om_backup` extends it there.
- Backup adds the file serving to `shared/om` as new code, with backup as its first user: it writes a step's script, serves it to the executor, submits it through `exec-artifact` and removes it when the step ends. `om_bootstrap` and `om_dbops` keep their own copies for now, and move onto the shared code later.
- The package repository setup per OS that `pbm.install` needs goes into `shared/om` the same way. `om_bootstrap` keeps its copy until it moves onto the shared one, so that no app imports another's code.
- It has its own scratch folder and artifact type, so its secrets are cleaned up by its own rules.
- It is not named `om_pbm`, which is the MongoDB user.

### 10.6 Scripts stay thin [D]

A host step runs `pbm ... -o json` and returns PBM's output. Parsing, and every branch on the PBM version, live in PMM Extensions, tested with the recorded output of each release (§5.3). A change in PBM is then a server fix, and hosts need no `jq` or Python (D26).

A step whose stdout is parsed (`status`, `list`, `logs`) has its output read whole. Trimming to the last few KiB would cut a `status` or `list` beyond about 40 snapshots: 1,000 snapshots make about 190 KB (§5.3).

Two reads are not `pbm` commands, and both use `mongosh`:
- the agents' verify, in install and configure, reads PBM's agent records (§10.1), because PBM 2.17.0's command line lists no agents before a storage configuration exists (§5.3);
- configure's apply counts the resync commands PBM sent (§10.1). It reads the primary, so a secondary that has not replicated the command yet cannot hide it.

Each runs one fixed query. The agent's connection string goes in the environment of that `mongosh` process only, and `HOME` is the step's private directory, so nothing `mongosh` writes outlives the step. Both need `mongosh` on the member; without it the step is blocked (`no_mongosh`). Everything else reads `pbm`.

A host step's failure reaches PMM as a fixed reason code, such as `version_unavailable`, `downgrade`, `no_tmpfs`, `no_mongosh`, `no_credentials`, `pbm_busy`, `config_refused` or `no_outcome`. pmm-managed turns the code into its own text for the operation's error. Host output never reaches the API or Viewers; it stays in the task log, which only admins read (managed-clusters D23).

---

## 11. Scans, monitoring and drift

### 11.1 PBM facts (R7) [D]

Built in the draft pull requests of [PMM-16145](https://perconadev.atlassian.net/browse/PMM-16145) (B0), not on `main`:

| Group | Facts | Source | When |
|---|---|---|---|
| Host, per member | pbm-agent package and version; `pbm` version; unit present, enabled, active, restarts; systemd version; the connection file's form (encrypted credential, plain credential, group-readable file), path, owner and mode; whether the package's environment file sets `PBM_MONGODB_URI`; the state of the storage key file (below); the user name in the connection string (never the password) and whether it names a database in its path; drop-ins on the unit | pmm-agent on the host, as root | every scan, before and after import |
| Cluster | `pbm status -o json`: agents per node (version, health, errors), the running operation, whether PITR is configured and running, a summary of backups, storage reachability per node; `pbm config -o json` reduced to a listed set of non-secret keys plus "set" flags; from `pbm logs`, whether the newest resync could not initialize the storage (below) | `pbm` on one data-bearing member, with the agent's connection string read on the host | managed clusters, at most once per interval (5 minutes by default), and once more when a PBM install or configure ends (§10.1) |

- Each managed cluster's PBM state is one of five: read, not configured, could not read (with a reason), not installed, unknown (not enough fresh evidence yet). Not configured also covers PBM refusing to report status before any configuration exists, and a cluster reads not installed once every data-bearing member reports no agent, whatever an older read says (managed-clusters [§9.5](../PMM-15859-managed-clusters/spec.md#95-pbm-state)).
- The import report carries advisory lines that never block import: a member without an agent or with one not running, mixed agent versions, a PBM older than 2.18.0, a connection string that names a database or sits on the agent's command line.
- Fleet shows each managed cluster's PBM state: the state, the storage type, agents ok out of total, the running operation, PITR, and the last backup.
- No connection string and no storage credential value leaves the host. Config facts say set, not set, or not reported.
- **Backup adds three facts** to those drafts, and refines a fourth:
  - `pbm.cluster.snapshots`: the newest 1000 backups PBM lists, each with its name, type, PBM's status, size, restore time and PBM release, whether it is selective, and a code for why PBM shows it in error. `pbm.cluster.backups_truncated` is true when there are more. When the list was not read, or its read was cut, the fact is null, never an empty list, so no record is taken for missing.
  - `pbm.cluster.storage_not_initialized`: a missing bucket shows in no agent's status, only in PBM's log. The fact is read from `pbm logs` for resync events. It is true when the newest resync logged that it could not initialize the storage and never that it succeeded; false when it did not, or when no resync is logged; null when the log could not be read. Null means unknown, never initialized. PBM's message can quote the storage's location, so it is cut on the host to the fixed text the rule looks for.
  - `pbm.host.storage_key_file`, for `/etc/pbm-agent/storage.env` (§8.5): `absent` when the directory is missing, or is one owned by root that no group or other user can write and holds no such file; `ok` when that directory holds a regular file owned by root with no group or other permission bit; `too_open` for anything else, a link and a loose directory without the file included; null when a status could not be read. The probe reads the status of the directory and the file, and never opens the file. Null does not block a configure.
  - `pbm.host.env_file_sets_uri`, whether the package's environment file sets `PBM_MONGODB_URI`, is null when that file exists and could not be read. It is true on a stock install, whose file has a default line that PMM's drop-in unsets (§9.3), so it is not a sign of trouble there, and no rule reads it.
  - For a restore: whether the cluster blocks writes and enforces authentication, and whether the operation PBM names is stalled.
  - With typed keys: which of their files are on a host, the id they name and the id pbm-agent runs with. Ids only, never a key.
- Not in the drafts, and needed by drift and the restore picker: profiles, PITR lag and ranges, and the keys the reduction drops (§11.3).
- The drafts drop a PBM read longer than 256 KiB whole, and the summary does not show that it was cut, so there a large catalogue reads as none [I: drafts, `app/extensions/apps/om_inventory/payload/probe.py:137-140`, `:1791-1793`; `managed/services/om/pbm_summary.go:143-154`]. A cut read must show the catalogue as unknown, never as empty (bounds in [O34](#20-open-points-to-resolve)); `pbm.cluster.snapshots` does.

### 11.2 Monitoring the agents (R12) [D]

- Scans give the authoritative agent state per member, at scan frequency.
- Between scans the exporter's PBM metrics (§4.4) can feed alerts, once the monitoring user may read PBM's collections ([O9](#20-open-points-to-resolve)).
- Backup alerts: a missed or failed backup, PITR behind, an agent down, the storage unreachable.
- **Storage reachability** shows per node: each agent re-checks its storage every 15 s (§5.3). `pbm status` gives the node's `ok: false` with the error; the cluster page takes the reason from there for admins. Viewers see only that the storage is unreachable, because a storage error can quote the endpoint or bucket (managed-clusters D23).
- The cluster's backup page links to PMM's existing MongoDB Backup Details dashboard, as the product input asks (§3).
- **Reads come from metrics where they exist** (D16). The `pbm` command line is still needed for every action and for what metrics lack: the non-secret configuration for drift and plan diffs, exact restorable ranges for the restore picker, per-member restore progress, profiles.

### 11.3 Drift (R8) [D]

Backup drift needs the generic comparison first (P13), then adds its own rows. Compared on every scan, for clusters owned by `operations`. Drift is reported, never reverted automatically (D10).

| Drift | Detected by | Response |
|---|---|---|
| Configuration changed outside PMM | the observed non-secret configuration differs from the last applied one | reported; "re-apply" creates a change plan with the diff |
| Profiles added or removed | `pbm profile list` | same |
| PITR state differs | `pbm status` | same |
| Agent missing, stopped, wrong version, wrong user | host facts, `pbm status` | `pbm.repair` offered |
| `om_pbm` missing, or its roles changed | a database read | `pbm.repair` offered |
| Backups started outside PMM | catalogue entries no PMM operation started | listed as found in the storage, not an error |
| Storage unreachable or needs a resync | the agents' storage check | alert; `backup.resync` offered |
| A storage key kept in the cluster disappeared | set or not set per field | reported |

**Blind spots**, named as the drift rule asks: storage key values (only "set or not" and storage errors are visible); the agent's environment beyond the user name; what the admin's storage key file holds, and whether pbm-agent has loaded it since it last changed (§8.5); settings of the storage itself (bucket policies, lifecycle rules, object lock); PBM state on hosts PMM cannot reach at scan time.

Drift on the configuration needs the scan to keep every key the renderer writes. The drafts keep a listed set and drop the rest, such as `backup.priority`, `backup.numParallelCollections` and every field of the `minio` storage type [I: drafts, `app/extensions/apps/om_inventory/payload/probe.py:151-185`, `:1846-1880`]. The renderer's key catalogue (§8.2) becomes the scan's list, and a test checks that each rendered document survives the reduction (B8).

---

## 12. Restore

### 12.1 What the user picks (R18) [D]

Either **a backup**, or **a point in time** on a timeline built from backup records and PITR ranges. PMM deduces the rest:
- the backup type, from the record (logical, physical, incremental chain, selective, external);
- for a point in time, the base: the latest backup before that time that can carry PITR (full, not selective, not external, on the main storage, not a profile) and whose chain is complete; the user can pick another base;
- the flow, from the base type (§12.4);
- for a selective restore, the namespaces offered, from the backup's metadata.

### 12.2 Preflight and holds [D]

Before anything is stopped or wiped:
- compatibility: the same feature compatibility version, or PMM refuses: PBM itself restores a backup from another one and only marks it in its list [V: 2.18.0] (provisional: the first slice has no override, and an acknowledgement by an admin can come later); for physical restores the same Percona Server for MongoDB major and the same shard count (PMM's built-in backup asks for the exact MongoDB version recorded in the backup [I: `documentation/docs/backup/mongodb-backup/mongodb_limitations.md:21`]; whether the same major is enough is asked in O14); every backed-up replica set maps to one in the target, by name, or for a logical restore by a name mapping [I: `documentation/docs/backup/mongodb-backup/restore_MongoDB_backups.md:26-29`]; the PBM version supported: a logical restore needs 2.18.0 or newer on every data-bearing member, with no override;
- for a physical restore, no arbiter in the target: physical restores are not supported with arbiters [I: `documentation/docs/backup/mongodb-backup/mongodb_limitations.md:18`];
- the backup is complete and not listed with status `error`; a point in time lies inside a range;
- agents healthy and all on one version, the primary's checked right before the start: a restore sent while the primary's agent is dead returns a name and exit code 0, and never runs [V: 2.18.0]. So the returned name does not count as a start; PBM's own restore record does (§5.3); no PBM lock and no Operations lock held; script runs enabled on every member that runs a step;
- enough disk (PMM does not check this yet); the encryption key the backup needs is present on every node (where that key lives is [O32](#20-open-points-to-resolve));
- for a physical restore, every data-bearing member's agent is up: a missing one fails the restore after about 240 s, before any `mongod` stops [I: to confirm with the PBM team, O14];
- for a logical restore, every data-bearing member is up: with one down at the start, the restore waits for its indexes until the member is back [V: 2.18.0], so PMM refuses to start;
- no member's agent string names a database in its path;
- writers stopped by the customer, confirmed in the dialog (D29, below). PBM does not stop clients, and reports `done` even when they wrote during the restore [V: 2.18.0].

The confirmation states what PBM will do: a full logical restore first drops every database except `admin`, `config` and `local`, also those the backup does not have (PBM-1670, §5.2), and the confirmation names them; a physical restore stops every member, and the old data cannot always be put back. The admin types `RESTORE`, the cluster's name and the first eight characters of the operation's id. PMM asks for no password (§12.6), and asks what to do after the restore (§12.7).

**The check before a restore** [D] (`restore.check`). An admin can ask what a restore would change before starting one. `CheckRestore` takes a backup and records the operation; `GetRestoreCheck` returns its report. Both are for admins only, since the report names users, databases and clients. It works while backup is switched off (§14), but only where PMM installed PBM. A backup whose delete was sent and did not succeed is refused before a check begins (§7.5). The check is built and was run live.

What it finds is an answer, not a failure: the check fails only when it could not read. So a cluster without a primary gets a report that says so, and PBM is not asked. A data-bearing member whose pmm-agent is not connected for one minute ends the check, with `target_unavailable` and the member's name, or `no_agent_connected` when none is connected. PBM's releases are judged by what the check reads itself, not by the last scan, so a member that was just repaired is not refused.

Each finding either blocks a restore or warns:
- **Blocks**: PBM is not configured, busy, without its storage or older than 2.18.0; an agent is not ready, or runs an older release than the one installed; an agent's release is not known, or the data-bearing members run more than one (provisional, no override); PBM no longer lists the backup or cannot restore it here; the backup is not finished, not logical or selective; it holds no data of this replica set; there is no primary, or a data-bearing member is down; the feature compatibility version differs or is being changed (provisional, no override), or the major versions differ and one of the compatibility versions is not known; PBM uses another storage than the one PMM applied, since PBM restores from its own; PBM's operation is stalled (§10.1); the list of the cluster's databases was cut, since PMM could then not say what a restore drops; the cluster could not be read completely.
- **Warns**: another major version at the same feature compatibility version; versions, or the storage PBM uses, that PMM could not read lately; a backup during which collections, views or indexes were changed, or that lacks namespaces; changes right after the backup, of collections, views, options and indexes or of users and roles, or that PMM could not tell whether there were any; a backup without a manifest; a cluster that changed while it was read; nothing written since the time the backup restores to; connected clients, by application and user (D29); collections that may lack data because collections were renamed while the backup ran, or a change that may stop the restore; an earlier restore that was abandoned and may still write; writes that cannot be blocked, or not for every client; documents that expire (§12.4).

The comparison lists the databases a restore drops, and the namespaces, options, indexes, users and roles that differ from the backup. Its result is one of three:

| Result | Meaning |
|---|---|
| differs | something a restore changes differs |
| incomplete | nothing compared differs, but a part of the backup or the cluster was not known |
| matches in what was compared | nothing that PMM compares differs; the report names what it never compares |

No result says that everything matches. PMM names what it does not compare, such as the documents of validators, views and partial filters. **Of users and roles it compares only the names** (`account_details`, in every report): not passwords, the roles of a user or the privileges of a role, and a full logical restore brings back those of the backup. No result says anything about the documents in the collections. A backup without a manifest is compared by the names PBM lists only.

**A record that is later than the backup.** The manifest is read right after the backup ended, so a change in between can show in it though the backup does not hold it. The check then warns, and its result is never better than incomplete. When something differs, the report says that the difference may come from that change.

**A backup whose files PMM cannot read** [D]. When the storage keys are kept on the hosts only, the manifest has the names the cluster had after the backup, not those in the backup's files. They count as the backup's names (`names_from_cluster`) when all of this is known:
- no collection, view, option or index changed since the backup's last write, and none was dropped, renamed or changed while it ran;
- the backup is not selective, and the list of names was not cut.

The result can then be "matches in what was compared", and the report says that PMM did not read the names from the files and cannot tell whether the backup lacks any. A collection created while the backup ran does not count as a change: a restore replays what happened during the backup, so it comes back although the backup's files lack it [I]. Otherwise the report has `backup_not_read`, and the result is never better than incomplete.

The check does not cover the disk or waiting restore commands (§12.5). `restore.run` repeats the check on live readings and looks for waiting commands before it sends.

**Connected clients** [D] (D29). PMM lists the clients connected to the cluster in the check's report and again in the confirmation, by application name and user, with their numbers. Idle connections count, since an application can use one at any time. They do not block a restore, because an admin's own shell would then block every one. When clients are connected, the admin ticks a separate box: the applications are stopped, or what they write may be lost or stay in the cluster. PMM reads the clients again while the restore runs, and one seen then becomes a warning on the finished restore. A client that comes and goes between two reads is not seen. PMM leaves out PBM and its own monitoring, and, when its block held for the whole restore, clients without a user, which could not write.

**The write block** [D] (D30). For the time of the restore, PMM blocks application writes with MongoDB's `setUserWriteBlockMode`. In the trial on MongoDB 7.0, the restore gave the same result under the block, an application's writes were refused and its reads went on; the block stays on over a restart of `mongod` and a change of primary [V]. Who passes it:
- `om_pbm`, which restores the data and sets PMM's users again, and `pmm_automation`;
- every other user with the right to bypass it, such as one with the role `root` or `restore`. So the block does not replace stopping the applications, and the confirmation says so.

PMM lifts only its own block. Before it switches the block on, it reads the mode and records it with its intention; a block it finds on is left on afterwards, and the restore reports that (`write_block_not_ours`). PMM switches the block on before it sends the restore, and off as the last step of a restore that succeeded. When it knows that the restore did not start and nothing was changed (`restore_not_started`, §12.5), it lifts the block too; when it cannot tell, the block stays. If the block cannot be switched on although the cluster supports it, the restore does not start and nothing was changed. Where the cluster does not support it (feature compatibility version below 6.0) or PMM lacks the right, PMM warns in the confirmation that it cannot stop writes there, and the restore can go on (provisional). A cluster that does not enforce authentication does not hold back a client that logs in, and the check says so. A switch whose answer was lost may still have worked, so PMM keeps its record of the block for 20 minutes and lifts what it finds.

**Monitoring during a logical restore** [D]: PMM switches off everything of its own that logs in to the cluster's MongoDB (the exporters, Query Analytics and real-time analytics) before the restore and on again after the step that sets PMM's users (§12.6); pmm-agent keeps running, since it runs the steps. An exporter whose user was missing for a while stays logged out after the user is back, until its process restarts. In the trial, `mongodb_up` was back 16 s after the exporters were switched on [V: 2.18.0]. They are switched on again however the restore ends. Physical restores are open ([O17](#20-open-points-to-resolve)).

### 12.3 States while it runs (R9) [D]

The restore operation holds the cluster: scans keep running but mark it `restoring`; drift, health alerts and member-changing kinds are suppressed or refused (P6). For a logical restore PMM shows one state for the cluster (§12.5), since one agent does the work. For a physical restore, each member gets a **restore state** from PBM's per-node status in `describe-restore` (read through a storage-only configuration while `mongod` is down), not from whether `mongod` answers:

| Member restore state | Meaning |
|---|---|
| `waiting` | the restore started; this member not reached yet |
| `stopping` | PBM is shutting `mongod` down (physical) |
| `copying` | files or data being restored |
| `stopped_expected` | `mongod` is down on purpose (physical); unreachable is normal |
| `replaying` | oplog replay (PITR) |
| `starting` | Operations is starting `mongod` and the agent |
| `done`, `error` | the node's result |
| `unreachable` | no report and no contact past a threshold; the restore goes on while PBM does |

**The time before the send** [D, provisional]. Nothing has changed the data until PMM sends the restore, so a step that hangs must not hold the write block for long. Each step up to there has 10 minutes with its repeats; the two that read the whole cluster have 20. Before a step gives up, PMM looks once more for an answer. Then the restore fails with `not_ready_in_time`, nothing is restored, and the error names the member whose answer is overdue. While a step waits, PMM names that member too. No such limit holds from the send on.

**A second reading** [D]. Between the confirmation and the block, an application can still create a database, which the restore would drop unseen. So PMM reads the databases again once writes are blocked. One that was not in the confirmed list ends the restore with `databases_changed`, and the report names it; a list that is cut ends it with `cluster_databases_cut`. The list is about 20 minutes old at most when the host sends the restore.

**One send** [D]. The host refuses to send more than 5 minutes after its clock was read (`start_too_late`), so a step that was delayed cannot start a restore later. PMM then reads and sends anew, three times at most.

**A lost restore shows in the heartbeat, not in the status** [V: 2.18.0]. When the agent that runs a logical restore dies, PBM's record keeps saying `running` for good. So the observe step reads the restore's heartbeat too, against MongoDB's cluster time [D]. After 30 seconds without one the restore shows as silent. After 5 minutes, in three readings, PMM restarts the agent that ran it, so that it cannot go on writing under the next restore, and only then calls the restore lost (§12.5). When PMM cannot restart that agent, it says that the restore may go on, and Resume tries again. A restore whose record is gone from PBM ends the same way and counts as partly restored. In the trials, restoring the same backup again gave the right result.

**A restore is checked, not trusted** (D11). PBM's `done` is not enough. Before the operation succeeds, PMM compares the restored namespaces with the backup's own list: a logical backup stores a namespace list per replica set in its metadata (`meta.pbm`); a selective restore is compared with what was selected. PMM compares the namespaces, their options and indexes, and the names of users and roles. Any difference that the backup's record cannot explain (§12.5) fails the operation, with the list, even though PBM said `done`: something missing, something extra, or an option or index that differs. It does not prove document contents, passwords and privileges, or what a PITR replay applied; only a test restore with the application's own checks can ([O4](#20-open-points-to-resolve)).

### 12.4 The flows [D]

Each restore is one operation. Its follow-up steps run inside it, under its locks.

```mermaid
flowchart TD
    A["Preflight"] --> B["Quiesce: writers confirmed stopped, writes blocked (logical), PMM's monitoring off"]
    B --> C{"Base type"}
    C -->|logical| D["pbm restore NAME or --time T, --yes, -o json"]
    C -->|physical| E["Restart overrides on mongod and pbm-agent units, then pbm restore"]
    D --> F["Observe describe-restore until done or error"]
    E --> G["Observe describe-restore through a storage-only configuration"]
    G --> H["Start all members of each replica set together"]
    H --> I["Apply PMM's configuration with PITR off before any agent starts; restore PMM's users"]
    I --> J["Start every pbm-agent; resync"]
    F --> K["Apply configuration with PITR off; set PMM's users again, then monitoring on"]
    J --> L["Check: replica set health, namespaces, index manifest"]
    K --> L
    L --> N["Lift the write block, if PMM set one"]
    N --> M["Optional new full backup, then PITR and schedules as chosen before the restore"]
```

- **Logical snapshot and logical PITR**: `pbm restore NAME` or `pbm restore --time T [--base-snapshot B]`. During a logical PITR the oplog replay can change users up to time T; a login failure while PBM reports `running` means "retry", not failure.
- **Physical snapshot and physical PITR**: PBM releases its lock at once; every agent stops its `mongod`, replaces the files, leaves `mongod` stopped and exits. systemd must not restart them, so the units get a `Restart=` override for the restore as an owned change. Afterwards: every `mongod` first, then every `pbm-agent`, then a resync. Exporters on restored members are restarted.
- **Documents that expire**: a restore brings back documents of a collection with `expireAfterSeconds` as they were, and MongoDB deletes the ones that expired since the backup. Under the write block its TTL passes delete nothing; the first pass after the block does, within about a minute [V: MongoDB 7.0, PBM 2.18.0]. Without a block, and in `admin`, that can happen during the restore already [I: not tried]. PMM does not switch the TTL monitor. When the backup's record names such collections, the check, the confirmation and the result warn (`documents_expire`), and the documentation says how to keep the documents. The comparison does not count documents, so it does not show the loss ([O33](#20-open-points-to-resolve)).

### 12.5 How a restore ends [D]

**A logical restore** ends its operation as `succeeded` or `failed`; the restore's own record says more:

| Restore state | Meaning | What an admin can do after a failure |
|---|---|---|
| `planned`, `not_started` | Nothing was sent, or it surely did not start. Nothing was changed, and PMM lifts its block by itself | Check and restore again |
| `sending`, `unknown` | It may have been sent, or may still start | Resume, or abandon |
| `running`, `unfenced` | PBM works on it, or it went silent and may go on | Resume, or abandon |
| `failed`, `lost` | PBM ended it with an error, or it stopped for good | Restore again, allow writes, or abandon |
| `done` | PBM finished. A later step can still fail: the users, the comparison (a difference the backup's record cannot explain, §12.3), or lifting the block | Resume, which repeats only what comes after PBM's part; restore again; or abandon |

A failed restore keeps its locks until it is resumed to its end, abandoned or replaced by another restore.

**A physical restore** keeps this design:

| Outcome | Terminal state | Locks |
|---|---|---|
| `partlyDone` (each replica set has one restored node) | `succeeded_degraded` until the failed members are repaired | kept until repaired; how they are repaired while the restore holds the cluster lock is [O20](#20-open-points-to-resolve) |
| `error`, and PBM's fallback put the old data back | `failed_rolled_back` | released after the old data is checked |
| `error` otherwise, a lost restore, or the deadline | `failed_needs_recovery` | kept until an admin clears it; clearing first proves that every `pbm-agent` stopped and no restore runs |

These outcomes are kept on the restore record; how they map to the operation's status is [O20](#20-open-points-to-resolve).

**A difference that may come from the record** [D, provisional]. When something was changed right after the backup, or PMM cannot tell (§12.2), a difference of that kind between the restored cluster and the manifest does not by itself fail a restore. PMM reports it with that explanation. The restore then succeeds with a warning that counts these differences. A namespace that the record lists and the cluster lacks is explained this way only when PMM took the names from the cluster after the backup and cannot tell that they are the backup's.

**No backup of a half-restored cluster** [D]. PBM backs up a cluster whose restore failed halfway like any other [V: 2.18.0], and that backup would look good while data is missing. So PMM starts no backup, on demand or scheduled, after a restore that failed or was lost once PBM had begun to drop data, or whose record is gone from PBM, so that PMM cannot see how it ended. That holds until a restore has succeeded. A restore that failed before PBM dropped anything does not stop backups. An admin who clears the failed restore releases its locks, not this refusal. The way out without another restore is **Mark as repaired** (provisional): an admin types `REPAIRED`, the cluster's name and the first eight characters of the failed restore's id, and backups run again. It is refused while a restore is open. Abandoning a restore that may still run or start marks the cluster too, as one that may be partly restored.

**Writes stay blocked after a failed restore** [D] (D31). Once PBM may have begun to drop data, a restore that fails, is lost or does not pass its check leaves PMM's write block on (§12.2), because applications writing into incomplete data make it worse. The price is that applications cannot write until somebody acts, so PMM says so on the cluster and in the fleet list, with the time and the way out, for as long as its block is on and no restore runs. The block ends in one of these ways:
- another restore succeeds. It takes the block over as PMM's own, so that it lifts it at its end. A failed restore that can no longer run or start does not have to be ended first: the new one also takes over its locks and the monitoring it turned off, and the old one ends as abandoned. While the earlier one may still run, PMM refuses, and asks to resume or abandon it first;
- an admin confirms **Allow writes** on the failed restore or on the cluster, an operation of its own (`cluster.allow_writes`, §10.1);
- an admin who abandons the failed restore is asked whether to allow writes again. Yes is preselected only when the data surely did not change; otherwise PMM says why not: data may have changed, an earlier restore may still run, or the block was kept before. If lifting fails, the restore is abandoned all the same, and the notice stays until PMM reads that the block is off;
- by hand, as a user with the right: `db.adminCommand({ setUserWriteBlockMode: 1, global: false })`. PMM shows this command with the notice.

**When Allow writes is possible** [D, provisional]:
- It is refused while a restore is checking, waiting for confirmation or running. It is allowed when the restore has failed, and when no operation is open and PMM's block is still on.
- When PMM cannot tell whether the restore will still start, or has lost it without being sure that its agent stopped, it is allowed too, but the confirmation says that the restore may still be writing.
- While it is open, resuming or abandoning the failed restore and starting another one are refused. While one of those is under way, Allow writes is refused.

Allowing writes does not say that the data is whole: the cluster stays marked as partly restored, and PMM still takes no backup of it (above). Another restore started after that blocks writes again, as PMM's own block.

**A restore whose record never appears** [D]. PMM cannot take this as "nothing happened", because the command may still run later. A PBM agent that is started again skips commands older than its own start. One that was only frozen or cut off runs the command when it goes on, since PBM has no age limit for a command: in the trials it did so after 130 s and after 10 minutes, and restored the cluster with nobody expecting it [V: 2.18.0]. No waiting time makes "not started" safe. So when the record does not appear in time, PMM:

1. withdraws its command from PBM's command collection on the primary, and confirms that it is gone;
2. restarts the PBM agent on every data-bearing member. A command of its own that it could not withdraw is skipped by an agent that starts later. When another restore command waits, or PBM works on something, it restarts nothing and says so: a restarted agent would skip that command too, which would cancel somebody else's restore (provisional);
3. after 30 seconds, checks that there is no waiting restore command (defined below), no restore record and no PBM lock.

Only then does it report that the restore did not start and that nothing was changed. If it cannot reach a host for this, it says that it cannot tell, and keeps its locks. PMM waits two minutes for PBM's record before it does any of this.

**One restore command at a time** [D]. PBM accepts a second restore while the first is silent, queues it, and runs it right after the first, replacing its data [V: 2.18.0]. So PMM sends no command to PBM while a restore is silent. It looks for waiting commands before every restore it sends, and again after the restore has ended.

**When a command is waiting** [D, provisional]. PBM never removes a command that has run: they stay in `admin.pbmCmd`, a capped collection, until newer ones push them out. Each agent runs the commands dated from its own start on, and moves that time to now after each command it takes over [I: PBM's code at the 2.17.0 and 2.18.0 tags, `pbm/ctrl/recv.go`, `cmd/pbm-agent/setup.go`]. So a restore command is:
- **waiting** when `admin.pbmRestores` has no record with its name, and at least one data-bearing member's agent could still run it: the agent's process started no later than the command's time plus a margin, or its start time is not known;
- **settled** when a record with its name exists, or when every data-bearing member's agent process started later than the command's time plus the margin.

The rule compares the same two values as PBM's agent, the command's time and the agent's own start, so clocks that differ between hosts do not mislead it. That holds on one condition: the process start is the wall-clock time the agent's host recorded when the process started (systemd's start timestamp), not a time computed back from the uptime with today's clock. The margin, 60 seconds for now, covers whole seconds and small steps of a clock. Not covered, and accepted for the first slice: a host whose clock is set back by more than the margin after its agent started, where the agent can still run a command that PMM calls settled.

The rule is stricter than PBM: an agent that has taken over a later command no longer runs an older one, but PMM cannot see that and treats the older one as waiting. So a command sent outside PMM that never ran blocks PMM's restores until the agents are restarted. PMM names its time and its backup, and says that restarting PBM's agents discards it. PMM does not do that by itself.

**Whose command it is** [D, provisional]. PMM withdraws only a command it sent itself, recognised by the name it recorded. It never deletes a command from somebody else, and one it cannot attribute counts as somebody else's:
- before a send, PMM refuses to start and says that another restore, sent outside PMM, is waiting (`restore_waiting`);
- after the end, PMM does not report success while such a command waits. It says that another restore is about to run or is running, and reads the cluster again when that one has ended.

**When the answer to the send is lost** [D, provisional], PMM has no name to recognise its command by. It read the waiting commands right before the send and refused if there was any. So exactly one new restore command for the same backup, inside the time in which the host ran the step, counts as PMM's own: PMM records its name, follows it, and may withdraw it. With more than one, or one outside that time, PMM cannot tell (`start_ambiguous`): it deletes nothing and keeps its locks. The risk that stays is somebody restoring the same backup by hand in those same seconds; if PMM withdraws that command, they have to send it again, and no data is lost.

With **no new command and no record**, the step may still be on its way. The host refuses to send more than 5 minutes after its clock was read (§12.3), so PMM decides only on a reading that began ten minutes after that time. When it shows nothing new, the restore did not start (`restore_not_started`), and nothing was changed. If PMM cannot get such a reading, it says that it cannot tell, and keeps its locks.

A failed physical restore without fallback is not rolled back. The confirmation says so, and offers restore into a new cluster as the safer default.

### 12.6 PMM's own users after a restore [D]

After a **full logical restore**, `om_pbm` keeps its current password. Every other user and role is as it was at backup time, PMM's own too, or gone when the backup did not have it [V: 2.18.0]. PMM goes on working over connections that are already open and fails at the next new one, so a check over an open connection proves nothing.

Right after the restore, a step logs in as `om_pbm` and sets PMM's automation user again, with its current password and roles. A monitoring user is set again when its login worked before the restore and no longer does; one whose login did not work before is named in a warning. Such a restore therefore needs neither the cluster's keyFile nor older passwords. PMM sets no other user again. A user that somebody removed since the backup comes back with the restored data when the backup has it.

A logical PITR also replays user changes up to the chosen time, and was not tried. A physical restore replaces every user, `om_pbm` included; how PMM logs in again after one is [O18](#20-open-points-to-resolve).

### 12.7 After the restore [D]

What happens to schedules is asked once, **before** the restore starts (D21): whether scheduled backups go on after it. The default is no. Schedules and their deletions are on hold from the start of the restore. They go on when the restore succeeds and that was chosen, and otherwise when an admin resumes them on the cluster, which PMM refuses while a restore runs or the cluster is partly restored. Due times that passed are not made up for. On a cluster without a policy, the hold ends by itself after a successful restore.

With PITR, two questions join it: turn PITR back on, and take a full backup first. A restore forks the oplog timeline, so PITR resumes only after a new full backup.

### 12.8 Into a new cluster (R19) and into another cluster [D]

- **Install, then restore**: the install wizard gets "restore a backup into this cluster". The user picks a source (a managed cluster's backup or point in time, or a storage plus a backup found there). Install builds a topology that fits (the same replica set names, or a name mapping for a logical restore, §12.2; for physical, the same major version and shard count). Then `restore.run` runs inside the same parent operation, with the source bound read-only (§7.2). The new cluster's own backups get their own prefix.
- **Into another existing cluster**: the same, with an existing target.
- PBM reads another cluster's backups in two ways: point the target's main storage at the source's path for the restore (needed for PITR, whose chunks live only on the main storage), or add the source as a profile (snapshot restores only). Either way the target switches back to its own path afterwards, as a finalizer that is retried until it succeeds. Until then the target must not back up. What the target's agents can write into the source's prefix meanwhile is [O35](#20-open-points-to-resolve).

---

## 13. Install, import, later, release, uninstall [D]

| Flow | Backup's part |
|---|---|
| Install (R5) | A wizard option: no backups (the default), install PBM, install PBM and apply settings and a policy, restore a backup after install. Through the install contributor hook (P17), `pbm.install` is a child of the install operation. If it fails, the cluster is kept, marked with a warning, and PBM is set up later (D20) |
| Import (R5, R11) | Facts show PBM's state (§11.1). Choices: install PBM (absent); adopt (present; the warning of §8.3 and the choice of §8.4); leave it as `external` (status shown, nothing changes). Through the import contributor hook (P1), backup records its owned items and the `backup.owner` intent in the accept transaction, then queues `pbm.install` or `pbm.adopt` as a child operation. Import reaches `managed` whatever the child's outcome. Which choices exist at GA is [O1](#20-open-points-to-resolve) |
| Later (R5) | `pbm.install` or `pbm.adopt` on any managed cluster |
| Release (stop managing, keep the cluster) | Through the release contributor hook (P17): the user leaves PBM running as it is (owner becomes `external`). Removing it at release comes later, with the elevation check it needs; the first slice only leaves it. Backups stay. Schedules stop. Release deletes the cluster's secrets that carry no owner kind, so a storage key set at cluster scope is gone from PMM ([O38](#20-open-points-to-resolve)). With typed keys (§8.5), release also removes the key from the hosts by default, and pbm-agent restarts there; backups the user then runs fail until the hosts get a key of their own. The admin can choose to keep the key when starting the release; it is then theirs to replace at the provider. A release that removes the key stops when it cannot reach a host that has it, or when such a host is no member any more; keeping the key is the way out. PMM tells admins which hosts it cleaned, which it could not, and which have not answered; what everybody can read names no host. A release that ended in its check says that nothing was tried |
| Uninstall | Through the uninstall contributor hook (P17): PITR off, agents stopped, packages removed. Until that hook ships, cluster uninstall refuses while PMM's PBM is installed and asks for `pbm.uninstall` first (P20). Backups stay, and stay listed with their location. Uninstall deletes the cluster's secrets that carry no owner kind, so a storage key set at cluster scope is gone, while keys set at project or global scope stay. With typed keys, uninstall is refused while one may still be on a host, until an admin states that it was replaced at the provider. Restoring the listed backups asks for the key again (D17, [O38](#20-open-points-to-resolve)) |

---

## 14. The off switch (R6) [D]

Backup is off for a cluster when its resolved `backup.enabled` is false or the global `backup.allowed` is false (D22; [O24](#20-open-points-to-resolve), provisional):
- No scheduled or on-demand backup starts there. PMM deletes no old backup there by itself either, and due times are not made up for later.
- Restores from existing backups stay possible for admins. An admin can also delete a backup, except while `backup.allowed` is false.
- A backup or restore already running when the switch flips finishes. The switch cancels nothing.
- PBM is not removed, and PITR is not stopped silently: switching off creates a change plan that turns PITR off on the affected clusters, which the admin approves or discards. `pbm.configure` is refused while `backup.allowed` is false (§7.3), so for the global switch this needs an exception once PITR ships ([O40](#20-open-points-to-resolve)).
- The UI shows backup as off.

The Operations switch ([PMM-15299 §7.1](../PMM-15299-operations-for-mongodb/spec.md#71-the-switch)) does not stop the managed-clusters driver (managed-clusters O23), so backup's own scheduler honours `backup.enabled` itself.

---

## 15. Sharded clusters [D]

Sharded clusters ship after GA (D15), when managed sharded clusters exist: install builds replica sets only, and sharded import is a later phase of PMM-15859. The data model, the operation kinds and the settings keep the shard and config-server cases from the start, so nothing has to be redesigned. Every kind works on sharded clusters with these additions: agents on every shard and config server member; the command line runs on a config server member (§10.4); restores stop the balancer and `mongos`, and start them again afterwards; one `om_pbm` password for every replica set; `om_dbops` creates the user on every replica set (P2).

---

## 16. Removing the old MongoDB backups

### 16.1 Old backups [D]

Backups of the built-in backup (A) stay restorable. A's tables are the import source, so they are dropped last. For each managed cluster:
- read A's records: the main location and folder per cluster label, the keys (decrypted in-process), PBM backup names, older artifacts whose prefix is the artifact name, the PITR schedule;
- create an Operations storage with the keys moved into `om_secrets`, and bind the prefix to the folder (§4.1);
- resync; the backups appear with origin "old backup".

**Trap** [I]: removing or disabling A's PITR schedule through A's API turns PITR off in PBM for the whole cluster. The import takes PITR over and deletes A's records directly. A test on a lab cluster must confirm it.

### 16.2 Order [D]

| Step | When | What |
|---|---|---|
| 1. Guard | with phase 1 | A refuses backup, schedule and restore for services on a managed cluster, and its scheduler skips them; a MongoDB deprecation notice in the documentation; the user base sized from A's telemetry |
| 2. Import | with restoring found backups (phase 2) | §16.1 |
| 3. MongoDB switch-off | a release N | A's MongoDB writes and restores return an error pointing to Operations; listing stays for history; the UI hides MongoDB; the scheduler stops loading MongoDB tasks (it must first stop aborting on one bad task [V: `managed/services/scheduler/scheduler.go:195-199`]); the documentation becomes a "moved to Operations" page with a PBM command-line restore recipe |
| 4. Delete MongoDB-only code | release N+1 | pmm-agent's MongoDB backup and restore jobs and PBM helpers, the PITR time range service, the MongoDB branches in shared files; the agent protocol's field numbers stay reserved |
| 5. Data cleanup | after the import or an announced end | MongoDB rows in A's tables |
| 6. Drop A entirely | with MySQL's built-in backup | tables, scheduler, API, UI, setting |
| B | any time | a pmm-extensions change that removes `backup_mongo`, plus regenerating PMM Extensions' API client in pmm |

The places where inventory changes reach A's records are rewired at step 3 [I: found by an earlier analysis; re-check them at the commit the removal starts from]. When the removal may start is [O3](#20-open-points-to-resolve).

### 16.3 Reuse and corner cases [D]

A's code is Go inside pmm-agent; Operations steps are scripts run by the executor. So knowledge is reused, not code (D26):
- From A's PBM helpers [V: `agent/runner/jobs/pbm_helpers.go`]: status polling with grace periods for transient describe errors (`:299`, `:465`, `:482`); waiting until no PBM operation runs (`:235`); `partlyDone` with per-node errors (`:54`, `:816-832`); restore status (`:644`); finding the name of a PITR restore (`:602`); retrying "another operation in progress" after a resync.
- From B: the incremental-chain check that refuses on any `pbm list` error.
- **Not reused**: A's configuration writing, data model, scheduler and restart mechanism; B's task model. Secrets follow §9.4.

Corner cases the new kinds handle:
- PBM needs a replica set connection, not a direct one; TLS files must exist for the whole call.
- After a physical restore: every `mongod` first, then every `pbm-agent`, then a resync. Exporters on restored members need a restart.
- A snapshot listed with status `error` is never restored. Empty lists and "another operation in progress" right after a resync are normal.
- Versioned buckets: skip delete markers. The PITR range starts one second after PBM's first chunk.
- One prefix per cluster, matched with a trailing slash. Two locations can still alias one bucket.
- A folder input is canonical and relative, with no traversal.

---

## 17. Phases

### 17.1 Delivery order [D]

This is the order of delivery, not GA scope (§17.3). Each phase names what it needs from [PMM-15859](../PMM-15859-managed-clusters/spec.md), [PMM-15976](../PMM-15976-script-runs/spec.md) and PBM.

| Phase | Content | Depends on |
|---|---|---|
| 0. Fix first | B0 = PMM-16145: PBM scan facts read with the agents' connection string and parsed from PBM's real JSON, tested with the recorded output of 2.6.0 to 2.17.0; host facts per member; import report lines; Fleet column | PMM-16016 (import) and PMM-16079 (privilege), which its pull requests build on |
| 0. Platform | The proposals of §6.2: backup keys in the registry (PMM-15960); `om_dbops` `createRole` (P2); automation user on installed clusters (P14, built in PMM-15957, PMM-16017, PMM-16004); drift comparison (P13); re-driving queued operations and writing parent ids (P16); a cancel step (P19); policy clock (P8); plan over many clusters (P5); restore overlay (P6); privilege eligibility (P10, PMM-16079); credential delivery as install has it (PMM-15959) | PMM-15859 children |
| 1. Replica sets, logical first | Kinds `pbm.install`, `pbm.adopt`, `pbm.configure`, `pbm.upgrade`, `pbm.repair`, `pbm.uninstall`; `om_pbm`; S3, S3-compatible and filesystem storages with path templates; credential sources `host`, `cluster`, keyless first, `pmm` per [O8](#20-open-points-to-resolve); change plans; drift rows; policies with rules (logical and physical backups), schedules, pause, on demand; retention and PITR trim; PITR on; restore of logical backups and logical PITR into the same cluster, with the question before it; backup records with checks and index manifest; the off switch; the install option "install PBM", keeping the cluster on failure; import choices; the guard in A (§16.2 step 1) | Phase 0; PBM 2.18.0 for logical restore; the executor in use at the time (Nomad, or PMM-15976 from 3.14.0) |
| 2. Physical restore and other targets | Physical restore and PITR on a physical base (PMM-15814); incremental physical; restore into another existing cluster; resync of backups found in a storage; import of old built-in backups (§16.1); several storages (profiles); a new cluster from a backup at install; cancel a backup; alerts; server-side encryption options | Phase 1; MongoDB restart steps (a later Operations epic); P15 for profiles; P19 for cancel |
| 3. Sharded clusters and more storages | Sharded clusters for every kind; GCS, Azure, OCI and Alibaba OSS storages; a backup window; fleet PBM upgrade; the `vault` source | Managed sharded clusters (P12) |
| 4. Later | Selective backup and restore, selective PITR, external snapshots, scheduled test restores, browsing a backup without restoring it, an audit trail, a public API, retention tiers per rule | - |
| Separate | Remove the old implementations (§16) | B10; [O3](#20-open-points-to-resolve) |

The phases are redrawn once the GA scope is accepted ([O5](#20-open-points-to-resolve)). Until then they disagree with it: §17.3 moves the storages of phase 3 and the cancel of phase 2 into GA, and several items of phase 2 after it.

### 17.2 Children [D]

Not filed: the backup tickets need an epic first ([O12](#20-open-points-to-resolve)).

| Child | What | Phase | Depends on | GA scope proposed by the product owner |
|---|---|---|---|---|
| B0 | PBM cluster and host facts in scans: PMM-16145, a child of PMM-15859 | 0 | PMM-16016 | Foundation |
| B1 | Data model and settings: keys with validators, policies with rules and PITR, storages with credential sources, backup records, cluster backup state | 1 | PMM-15960 | Foundation |
| B2 | Install, upgrade, repair, uninstall PBM: the `om_backup` app, `om_pbm` through `om_dbops`, the install option, install later on any managed cluster | 1 | P2, P14, PMM-16079; P16 (parent ids) for the install option | Foundation; repair after GA |
| B3 | PBM configuration: the renderer with test vectors per storage, aware of the PBM version; apply with `--file`; PITR on and off | 1 | B1 | Foundation |
| B4 | Change plans over many clusters: compute, review, approve, apply as parent and child operations; stale plans recomputed | 1 | P5, P7, P16 | Foundation |
| B5 | Adopt PBM at import: the import hook queues a child operation; the ownership warning; keep the found configuration as the cluster's override | 1 | P1, P11, B3 | After GA ([O1](#20-open-points-to-resolve)) |
| B6 | Backups and retention: the policy clock, scheduled and on-demand runs, pause and resume, the off switch, retention and PITR trim, cancel (phase 2) | 1 | P8, B3; P19 for cancel | GA |
| B7 | Logical restore and logical PITR: picker and deduction, preflight, member and cluster states, the question before the restore | 1 | P6, PBM 2.18.0 | GA |
| B8 | PBM drift, monitoring, alerts | 1; alerts 2 | P13, [O9](#20-open-points-to-resolve) | GA |
| B9 | Physical restore and PITR on a physical base; incremental chains | 2 | B7, restart steps | Physical at GA; incremental after GA |
| B10 | Restore into another cluster; backups found in a storage; old built-in backups made restorable | 2 | B7 | After GA |
| B11 | Several storages per cluster (profiles) | 2 | P15 | Later |
| B12 | A new cluster from a backup at install | 2 | B9, B10 | After GA |
| B13 | Sharded clusters | 3 | P12 | After GA |
| B14 | GCS, Azure, OCI, Alibaba OSS; the `vault` source; fleet PBM upgrade | 3 | B1 | Storages at GA; the rest after GA |
| BX | Remove the old MongoDB backups (A's MongoDB side, `backup_mongo`) | after B10 | B10 | After restoring found backups ships ([O3](#20-open-points-to-resolve)) |

### 17.3 The GA scope proposed by the product owner (2026-12-10)

Pending [O2](#20-open-points-to-resolve) and [O5](#20-open-points-to-resolve):
- **After GA**: incremental physical backups, restore into another existing cluster, restoring backups found in a storage, a new cluster from a backup, adopt, repair, selective backup and restore.
- **Into GA**: Google Cloud Storage, Azure, Oracle Cloud and Alibaba OSS storages; cancel a running backup.
- **Later**: offline install of PBM; several storages per cluster.
- **MongoDB**: GA ships with 7.0, 8.0 and 8.3; 9.0 follows PBM 2.19.0. GA then needs PBM 2.18.0 only.

### 17.4 First slice [D]

The smallest part of GA that works end to end. It holds under every answer to the open points, because each answer changes only work that comes after it, except the points listed below as needed before its backup and restore ship.
- A managed replica set where PMM installs PBM itself (`pbm.install`): an imported cluster without PBM, or an installed one. A cluster where a pbm-agent is found is refused, which every answer to O1 allows.
- One S3-compatible storage set at cluster scope (`backup.enabled`, `backup.storage`, `backup.storage.credentials`), applied by a plain `pbm.configure` operation that waits in `awaiting_confirmation` for an admin, at most 24 hours (§9.1). No plans over many clusters. A filesystem storage works too, with the check of §10.1.
- Where it is set: the cluster's backup settings open from the Backup cell of Fleet's Clusters tab for every role, and admins edit them there. The storage is editable only where PMM installed PBM (`backup_owner = operations`). Global and project values are set through the API only. B1 refuses the `cluster` and `vault` credential sources, keys with a session token, and a storage for a cluster that is unknown, removed or not managed.
- A logical backup on demand (`backup.run`), listed with its checks, and the delete of one backup (`backup.delete`). Both start from the Backup cell; every role sees the list.
- A check of what a restore would change (`restore.check`, §12.2).
- A logical restore into the same cluster (`restore.run`), checked against the backup's namespace list, with the cluster marked as under maintenance while it runs. That marking is platform work the first slice builds (P6).

It takes B1 (storage keys only), B2, B3 (one cluster), B6 (on demand only) and B7 (logical, no PITR). Schedules and retention (B6, P8) are built on top of it. Storage keys typed into PMM are built too and stay closed ([O8](#20-open-points-to-resolve)). Next: PITR, PBM at install and import, drift, the off switch, project and global scopes with plans over many clusters (B4).

Needed before its first commit: the three storage keys ([O7](#20-open-points-to-resolve)) and the first credential source ([O8](#20-open-points-to-resolve)). The branch model is answered ([O11](#20-open-points-to-resolve)): the work starts on `PMM-15383-mongodb-backup`.

Needed before its backup and restore ship: how they end and how long they may run on the platform ([O20](#20-open-points-to-resolve), [O21](#20-open-points-to-resolve)); the retention of an on-demand backup with no policy ([O28](#20-open-points-to-resolve)); all three have provisional answers, for the backup and for the logical restore. How PMM regains its own users after a full logical restore is answered: through `om_pbm`, which keeps its password (§12.6). A logical PITR still has to be tried. The first slice has no cancel, so a backup past its deadline cannot be stopped from PMM ([O21](#20-open-points-to-resolve), P19).

Limits that are not questions: it builds on the top of the PMM-15859 drafts ([O11](#20-open-points-to-resolve)); installing PBM needs root (PMM-16079); release leaves PBM running, and cluster uninstall asks for `pbm.uninstall` first (§13); logical restore needs PBM 2.18.0 or newer (§12.2), so a cluster on 2.17.x backs up but cannot be restored until PBM is uninstalled, installed and configured again, with a key typed for the cluster typed again (§5.1). Replica sets only, full logical backups only, into the same cluster only.

---

## 18. Tests [D]

| # | What | Pass bar |
|---|---|---|
| T1 | Renderer, one vector per storage type | The document matches the vector; keys the target version does not know are refused; `backup.oplogSpanMin` is set on every release that PBM-1871 affects |
| T2 | Parser, on the recorded output of every release from 2.6.0 to 2.17.0 | Errors read from the channel each release uses; `storage` and `storagePath` both read; a cancelled backup's describe error on 2.6.0 to 2.14.0 not read as a missing backup; `describe-restore` not found inside the 15 s or 120 s window read as "not started yet"; every newer field optional |
| T3 | No secret leaves its place | After install, configure, backup, restore and adopt, the `om_pbm` password and the storage keys appear in none of: process list during a run, step output, results, task logs, facts, operation history, PMM's database outside `om_secrets` |
| T4 | Source `cluster` | A change plan applied with the keys kept in the cluster; after one storage check interval every node reads `ok` |
| T5 | PBM's masked output never fed back | A unit test feeds `***` into the apply path and the step refuses it |
| T6 | Package environment file set | With `PBM_MONGODB_URI` in the package's environment file, after `pbm.install` the agent connects as `om_pbm` from the connection file |
| T7 | Connection file per systemd version, on virtual machines | Ubuntu 24.04, Rocky 9 and Rocky 10 encrypted; Ubuntu 22.04 root file through `LoadCredential=`; Rocky 8 group file. The agent connects; on systemd 250 or newer no unencrypted password on disk. In a test container where credentials do not load, the step ends blocked with `no_credentials` |
| T8 | The command line on a secondary | Status, backup and restore through the agent's string on a secondary, and after a change of primary |
| T9 | Logical backup and restore into the same cluster | The restore succeeds and the namespace check passes; a unit test with one namespace missing from the restored set fails the operation with the list |
| T10 | Lost runs | pmm-agent restarted during an observe step: the step runs again and the operation finishes. During a start step: the run is found by name in the time the host ran the command, and no second backup is started |
| T11 | Lock held at a scheduled start | The run waits until its start limit or the next due time, then is recorded as skipped, with the reason |
| T12 | Storage unreachable | Within one check interval each node reads `ok: false` with the error; a backup start fails with PBM's text; the alert fires |
| T13 | Physical restore preflight | Refused when one member's agent is down, before any `mongod` stops |
| T14 | Change plan on one cluster | Waits in `awaiting_confirmation`; the diff shows secrets only as changed or unchanged; another settings change makes it `stale` |
| T15 | Install with PBM, PBM part failing | The cluster is kept, with a warning; `pbm.install` later succeeds |
| T16 | Off switch | No new backup starts; a running backup finishes; a plan turns PITR off; an admin can still restore |
| T17 | Uninstall | PBM removed; backups stay listed; a cluster-scoped key is gone and a restore asks for it; PBM's records hold no storage or encryption key |
| T18 | Script runs not enabled on a member (PMM-15976) | Preflight reports it with the host list's reason; nothing starts |
| T19 | Restore states | Every member state of §12.3 is reached in a physical restore on a three-member replica set, and the cluster reads `restoring` throughout |
| T20 | Install's verify before any storage configuration | `pbm.install` succeeds on the agent records; a record left by an earlier agent is ignored; a member without `mongosh` blocks with `no_mongosh` |
| T21 | Configure with a missing bucket | The operation fails with `storage_unreachable` although every agent reads ok; once the bucket exists, Resume applies again on the same member and succeeds, and the first apply step keeps its record |
| T22 | Configure the same document twice | The second apply finds no resync of PBM's own and forces one |
| T23 | Storage key file | A link, a file not owned by root, a file open to its group or others, and a loose directory without a file each block configure with `pbm_key_file_too_open`, naming the host; a missing directory passes; uninstall leaves the file |
| T24 | The apply's outcome is lost, or its member disconnects after accepting it | The configuration goes to no other member, across Resume too |
| T25 | Approval | A proposal past 24 hours is cancelled as expired and its pending keys are gone; a second storage change while one is open is refused; a Confirm on facts that changed returns to checking |
| T26 | One member's pmm-agent down | While checking, the member is named and a new scan is asked for at most every 30 s; down only after the apply, on another member than the one that applied, the configure succeeds and names it until a scan reads it |
| T27 | Filesystem storage | One NFS directory passes, with `all_squash` and different user ids too. Separate local directories, and `root_squash` with different user ids, fail before the apply, naming the members and leaving PBM's configuration as it was. An NFS server that does not answer ends in a clear failure, and Resume passes once it is back. No file of the check stays behind |
| T28 | The start's answer is lost, with pmm-managed or PMM Extensions stopped at each step, or the host away | PBM holds one backup, and the operation names it or says why it cannot tell; the script started once |
| T29 | The agent taking the backup is killed or frozen | The operation fails with `backup_stalled` after 5 minutes, the list shows Stalled, and after Abandon the backup can be deleted |
| T30 | Deletes | A running, a missing and an incremental backup are refused; a delete with the storage lost ends in `delete_not_done`, and Resume deletes the backup once the storage is back |
| T31 | Records | A backup taken with the `pbm` command shows as found after the next scan; a cut or failed read marks nothing missing |
| T32 | Two clusters whose paths are equal or nested | The second configure is refused, also when the first cluster is no longer managed |
| T33 | A configure reaches PBM, fails and is abandoned, then the earlier settings are set again | The state is `pending_apply` with `config_unknown` and a backup is refused, until a configure succeeds |
| T34 | From 2.17.0 to 2.18.0 by uninstall, install and configure | Settings, path and the list of backups are kept; a storage key typed for the cluster is typed again; a backup taken by 2.17.0 restores |
| T35 | A full logical restore of a backup taken before PMM's users existed, or with their older passwords | PMM's users are set again through `om_pbm`; new connections log in, and the exporters report again |
| T36 | The agent that runs a logical restore is killed | The restore is reported as lost from its heartbeat, after its agent was restarted, while PBM's record says `running`; restoring again succeeds |
| T37 | A backup from another feature compatibility version | Preflight refuses it |
| T38 | A restore is sent while the primary's agent is dead | Preflight refuses it; when the agent dies after the check, the command is withdrawn and the agents are restarted before PMM reports that the restore did not start (§12.5) |
| T39 | A backup is asked for after a restore failed halfway | It is refused, also after the failed restore was cleared, until a restore has succeeded or an admin has marked the cluster as repaired |
| T40 | The primary's agent is frozen, a restore is sent, PMM gives up on it, and the agent goes on | Nothing is restored. With a host out of reach, PMM says that it cannot tell and keeps its locks |
| T41 | A logical restore is asked for while a data-bearing member is down | Preflight refuses it |
| T42 | A restore is asked for while another one is silent, or while a command waits in PBM's command collection | PMM sends nothing. A command sent outside PMM, or one PMM cannot attribute, is never deleted: before a send PMM refuses and names it as the reason, and after the end it reports no success until that restore has ended and the cluster was read again |
| T43 | The answer to a restore's send is lost, and one new restore command for the same backup is there from the time of the step | PMM records its name and follows it |
| T44 | The same, with two such commands | `start_ambiguous`: nothing is deleted, and the locks are kept |
| T45 | A restore sent outside PMM waits while PMM withdraws its own command | No agent is restarted; PMM says that it cannot tell and keeps its locks |
| T46 | PBM's command collection holds the command of an earlier restore that has ended | It does not count as waiting, and a new restore can start |
| T47 | A restore command sent outside PMM was skipped by a dead agent | It counts as waiting, and PMM refuses a restore, until the agents of all data-bearing members have restarted |
| T48 | The answer to a restore's send is lost, the host's step has ended, and there is no new command and no record | `restore_not_started` |
| T49 | The same, with the host away | PMM says that it cannot tell and keeps its locks |
| T50 | `restore.check` on a cluster that has not changed since the backup, then after a collection, an index, a user and a database were added and a collection was dropped | First no difference; then `differs`, with each of them named. Nothing on the cluster changes |
| T51 | `restore.check` where a restore must not start: a member down, another feature compatibility version, two PBM releases on the data-bearing members, another storage set in PBM by hand | The check succeeds, and its report blocks the restore with the reason |
| T52 | `restore.check` cannot read the cluster | The check ends as `abandoned` with its reason, for a pmm-agent that is away after about a minute; it leaves no report and no lock, and a new check can start |
| T53 | A cluster with a validator and a view that equal the backup's | The result is "matches in what was compared", and both are named as not compared |
| T54 | A backup without a manifest, and one whose manifest has no users and roles | The first is compared by names only; the second is `incomplete` when nothing else differs |
| T55 | A viewer or an editor calls `CheckRestore` or `GetRestoreCheck` | Refused. The operation's step results, which viewers can read, name nothing of the cluster |
| T56 | A backup is checked twice, then deleted; another cluster with a report is released | One finished report per backup; none is left after the delete and the release |
| T57 | `restore.check` while `backup.allowed` or `backup.enabled` is false, and on a cluster whose PBM PMM did not install | It runs in the first case and is refused in the second |
| T58 | An index is created, or a user is added, between the backup's last write and the reading of its manifest | The check warns and says that a difference of that kind may come from it; the result is never better than `incomplete` |
| T59 | A restore whose only difference from the manifest may come from such a change | The restore does not fail for it, and the difference is reported |
| T60 | A restore is started while an application and a shell are connected | Both are named in the confirmation, by application and user. The restore starts only after the separate confirmation; a client seen while it runs is a warning on the finished restore |
| T61 | An application writes all through a logical restore | Its writes are refused and its reads answered; the restored data equals the backup's; writes work again after the restore |
| T62 | Writes were already blocked by somebody else before the restore | PMM leaves the block on afterwards and reports it |
| T63 | A restore fails after PBM began to drop data | Writes stay blocked, also over a restart and a change of primary; the cluster and the fleet list say so. **Allow writes** lifts the block, and backups are still refused |
| T64 | After such a failure, another restore succeeds | It lifts the block of the failed one |
| T65 | The write block cannot be switched on, on a cluster that supports it | The restore does not start, and nothing on the cluster is changed |
| T66 | **Allow writes** while a restore runs; then, after a failed one, Resume, Abandon or another restore while Allow writes is open | Each is refused |
| T67 | `restore.check` after only a user's password, a user's roles or a role's privileges changed | The result is "matches in what was compared", and the report names account details as not compared |
| T68 | `restore.check` of a backup in a storage whose keys only the hosts have, on an unchanged cluster; then of one with an index created right after it | First "matches in what was compared", with `names_from_cluster`; then `backup_not_read`, never better than `incomplete` |
| T69 | `restore.check` on a cluster without a primary | The report says that there is no primary and blocks the restore; PBM is not asked |
| T70 | `restore.check` right after a member's PBM was brought to a release that can restore, before the next scan | It is not refused for the older release the last scan read |
| T71 | A member stops answering before a restore is sent | The restore fails with `not_ready_in_time` and the member's name; nothing is restored, and PMM lifts its block |
| T72 | A database is created between the confirmation and the write block | `databases_changed`; nothing is sent; the report names it |
| T73 | A write block that PMM did not set is on before a restore | It is on afterwards; the restore warns |
| T74 | Another restore after a failed one; then while the earlier one may still run | The new one takes over the block and the monitoring; the second case is refused |
| T75 | Abandon a restore that may still run | The cluster counts as maybe partly restored; writes stay blocked unless the admin allows them |
| T76 | A restore of a collection with a TTL index whose documents expired since the backup | They are there under the write block; the check, the confirmation and the result name the collection |
| T77 | PMM is down over several due times | One backup when it is back within the limit, otherwise `missed`; never one per due time |
| T78 | A rule that keeps 3 has more good backups; then backups fail | The oldest goes each time; while backups fail, the last good ones stay |
| T79 | A shorter retention; a rule that begins to apply to a cluster with older backups of it | Nothing is deleted before an admin confirmed it |
| T80 | A clock change in both directions, for a daily and an hourly rule | One backup for the skipped and for the doubled time; the hourly rule follows the elapsed time |
| T81 | A policy is given to clusters while another admin changes one of them | Nothing is saved |
| T82 | A restore succeeds, with and without "scheduled backups go on"; a pause ends | They go on, or stay on hold until resumed; no backup is made up for |
| T83 | Typed keys: a first key, a second one, a wrong one | No key in PBM's configuration; one pbm-agent restart per member; with a wrong one for the same storage, the former key is back and the change has failed |
| T84 | Typed keys on a member with systemd older than 247 | Refused before anything is changed |
| T85 | A host is lost while a typed key changes | No "you can revoke it" for the old key; the change fails and names the host; after the member left the replica set, a resume succeeds |
| T86 | Release with the key removed, with it kept, and with a host away | Gone from every host; kept, and listed for admins; stopped, with the host named to admins |

---

## 19. Decisions

None of these is accepted until the review of this folder. A record that says "decided" was settled while the design was drafted; one that names the product owner is a product answer.

| # | Decision | Record |
|---|---|---|
| D1 | Backup is a set of Operations kinds on managed clusters, run through the one executor; every PBM step lives in a new PMM Extensions app, `om_backup`. No new pmm-agent actions, no SSH, no second state store | §10; decided 2026-12-07 |
| D2 | PMM owns PBM's configuration on every cluster it backs up. Whether imported clusters with their own PBM are backed up at GA is open | §8.1; R14, R15; [O1](#20-open-points-to-resolve) |
| D3 | Settings and policies use the settings registry (global, project, cluster; the most specific wins), with fine-grained keys and no merge mode | §7.3; decided 2026-12-07. Whether a global `backup.enabled` false can be overridden below it waits for [O24](#20-open-points-to-resolve) |
| D4 | One effective policy per cluster, with several rules; pause per policy, per rule and per cluster | §7.1; confirmed by the product owner 2026-12-10 |
| D5 | Every change to a cluster's PBM configuration or installation is a change plan, approved by an admin before any step changes a cluster. Reading the members for the check needs no approval | §9.1; R16. The storage is tested only after approval ([O26](#20-open-points-to-resolve)) |
| D6 | Storage paths are templates; the default is `{project_id}/{cluster_id}`, ids not names; the prefix is fixed at the first backup | §7.2; R17 |
| D7 | One PMM-owned MongoDB user per cluster, `om_pbm`, for the agents and PMM's command-line steps; no separate command-line user | §9.2; decided 2026-12-07. R11 asks for a separate user; accepting the difference waits for [O25](#20-open-points-to-resolve) |
| D8 | Credentials use the delivery path install uses, and move with it; under PMM-15976 a secret is a file of mode 0600 in the run's directory | §9.4; R10 |
| D9 | Scans carry PBM host and cluster facts on every member, before and after import | §11.1; PMM-16145 |
| D10 | Drift covers PBM, is reported and never reverted automatically; no secret is hashed; blind spots are listed | §11.3; R8 |
| D11 | A restore is one operation with member and cluster states; type and base are deduced; it succeeds only after the namespace check | §12; R9, R18 |
| D12 | Install can set up PBM, apply a policy and restore a backup into the new cluster; import can install or adopt PBM; PBM can be installed later on any managed cluster | §13; R5, R19. Adopt waits for [O1](#20-open-points-to-resolve), restore at install for [O2](#20-open-points-to-resolve) |
| D13 | The older MongoDB backups are removed by a ticket of this epic after the new backup ships; their backups stay restorable through a resync | §16; confirmed by the product owner 2026-12-10; timing [O3](#20-open-points-to-resolve) |
| D14 | Every storage has a credential source: `pmm`, `cluster`, `host`, later `vault`. PMM renders no key: with `pmm` it places the keys on the members (D36) | §8.5 |
| D15 | Sharded clusters are designed for, and ship after GA | §15; confirmed by the product owner 2026-12-10 |
| D16 | Reads come from the exporter's metrics where they exist; the command line serves actions and the reads metrics lack | §11.2 |
| D17 | Uninstall deletes a storage key set at cluster scope with the cluster; restoring the backups that stay listed asks for the key again | §13; decided 2026-12-07 |
| D18 | Retention is per rule, computed by PMM | §7.1; product owner 2026-12-10 |
| D19 | Retention deletes backups PMM did not take only when a setting allows it, off by default | §7.1; product owner 2026-12-10 |
| D20 | If the PBM part of an install fails, the cluster is kept, marked with a warning, and PBM is set up later | §13; product owner 2026-12-10 |
| D21 | What happens to schedules and PITR after a restore is asked once, before it starts; the default keeps them off. Until PITR ships, the question is about schedules only | §12.7; product owner 2026-12-10 |
| D22 | The off switch works at every scope; restores stay allowed for admins; PITR is stopped through a change plan, not silently | §14; product owner 2026-12-10. Whether a value below a global false can turn backup back on waits for [O24](#20-open-points-to-resolve) |
| D23 | Any PBM version is shown; backups, restores and configuration changes need 2.17.0 or newer, and logical restores 2.18.0 or newer, with no override; PMM installs 2.18.0 by default and nothing older; an older found version is upgraded first, offered with a warning | §5.1; product owner 2026-12-10; the 2.18.0 minimum and default decided 2026-12-25. When the upgrade offer ships waits for [O1](#20-open-points-to-resolve) |
| D24 | Hosts where the PBM password cannot be encrypted at rest (Ubuntu 22.04, Rocky 8) are supported, with a warning in the UI | §9.3; product owner 2026-12-10 |
| D25 | Every PBM kind takes `pbm_op` only; `restore.run` also takes the cluster's exclusive lock, and `cluster.allow_writes` takes none | §10.3; agreed with the managed-clusters work 2026-12-11. `pbm_op` is a lock resource this design adds, not the external-writer seam; whether member-changing kinds take it too waits for [O22](#20-open-points-to-resolve) |
| D26 | Host scripts stay thin; parsing and version branches live in PMM Extensions, tested with recorded output; the older Go helpers are reused as knowledge, not code. Two host reads are not `pbm` commands and use `mongosh`: PBM's agent records, and whether an apply started a resync | §10.6, §16.3; decided 2026-12-07 |
| D27 | At adopt the user keeps the found keys (source `cluster`) or types new ones; reading them into PMM waits for a deposit path | §8.4 |
| D28 | "Global" means a default storage with a templated path plus an optional default policy; project and cluster values take priority | §7.3; product owner 2026-12-10 |
| D29 | Clients connected at the start of a restore are listed and confirmed by the admin; they do not block it | §12.2; decided 2026-12-26 |
| D30 | Application writes are blocked during a logical restore with MongoDB's `setUserWriteBlockMode`; PMM lifts only a block it set itself | §12.2; decided 2026-12-26. What happens where the block is not available is provisional |
| D31 | After a restore that failed once PBM may have begun to drop data, writes stay blocked until another restore succeeds or somebody allows them; PMM lifts its block by itself only when the data surely did not change | §12.5; decided 2026-12-26 |
| D32 | A restore that could not be sent in time ends without a change; no such limit holds after the send | §12.3; provisional |
| D33 | The policy clock runs in pmm-managed, on the leader | §7.1; decided 2026-12-27; answers [O16](#20-open-points-to-resolve) |
| D34 | Policies have names and are shared by clusters; which clusters use one is chosen in the policy's dialog or on the cluster | §7.1; decided 2026-12-28 |
| D35 | Retention deletes only backups of the cluster's present rules, never a rule's last good one, and asks an admin before the first deletion | §7.1; provisional |
| D36 | Keys typed into PMM are placed on every data-bearing member and never in PBM's configuration | §8.5; decided 2026-12-28; not released ([O8](#20-open-points-to-resolve)) |
| D37 | Release removes typed keys from the hosts by default; the admin can keep them | §13; decided 2026-12-28 |
| D38 | An uninstall of PBM removes every storage and encryption key from PBM's records and keeps the records | §10.1; provisional; answers [O39](#20-open-points-to-resolve) |

---

## 20. Open points to resolve

To be answered in the review of this folder. New points get the next free number at the end of the table.

| # | Question | Why it matters / what it blocks | Proposed answer | Who decides |
|---|---|---|---|---|
| O1 | Imported clusters that already run PBM, at GA: (A) leave their PBM alone until adopt ships; (B) adopt at GA; (C) run PBM as found, with PMM writing no configuration | Adopt timing (B5), the import choices (§13), when the PBM upgrade offer ships (D23), and D2 for imported clusters | A: at GA PMM backs up only clusters where it installs PBM; adopt and the upgrade offer come after GA. It keeps D2 for every cluster PMM backs up and costs nothing extra | Product owner |
| O2 | Are the four requirements moved after GA final: incremental physical backups, restore into another existing cluster, restoring backups found in a storage, a new cluster from a backup at install (R19)? | B9 (incremental), B10, B12, the GA date | Final | Product owner |
| O3 | The older MongoDB backups through GA: (A) keep them until restoring backups found in a storage ships; (B) move that feature into GA; (C) remove them at GA anyway | BX, and the guard that makes the built-in backup refuse managed clusters (§16.2) | A | Product owner |
| O4 | PBM-1878 at GA: (A) checks of the backup's metadata only, documented; (B) scheduled test restores at GA; (C) GA waits for PBM 2.19.0 | The checks after a backup in B6, the GA date | A | Product owner |
| O5 | Accept the GA scope of §17.3, and MongoDB 9.0 after GA | The phase redraw (§17.1), the GA date | Accept, once O2 is answered | PMM architects, after the product owner |
| O6 | A change plan over many clusters that partly fails: `failed` with counts of children, or a new `partially_succeeded` status? | B4, and the managed-clusters platform's parent operations. `partially_succeeded` is not a platform status ([O20](#20-open-points-to-resolve)) | `failed`, with child counts | PMM architects |
| O7 | The backup settings keys, scopes and defaults of §7.3, including whether the path template becomes its own key, and whether `backup.pbm.overrides` replaces or stacks across scopes | B1. The first slice needs only `backup.enabled`, `backup.storage` and `backup.storage.credentials` | As §7.3 stands: the path template inside `backup.storage`; overrides replace as a whole. Taken provisionally in B1. B6 adds `backup.policy`, with `"none"` as a value, and `backup.schedules_paused` | PMM architects |
| O8 | Storage keys typed into PMM (source `pmm`): build now, and open them when? | The `pmm` source in B1 and B3. Keyless, host-held and found-in-cluster keys do not wait | Build now, closed by default; open them once the platform's install hardening covers step scripts that carry a secret, or once PMM-15976's script runs carry them. Taken provisionally in B1. Built with the keys on the members, not in PBM's configuration (§8.5). When they are opened stays open | PMM architects, security review |
| O9 | May the monitoring user read PBM's collections? The exporter's PBM collector needs all of them, and PBM's configuration holds storage keys when keys are stored there (PBM-960) | B8: metric-based monitoring and alerts | A custom role, granted only while no storage keys sit in PBM's configuration, revoked by the change plan that adds one. Only source `cluster` puts keys there now | PMM architects, security review |
| O10 | Accept the platform proposals P1 to P21 (§6.2)? | Each backup child. The first slice needs P2, P6 (built in B7), P7 and P21 | Accept. P14 is built; P1, P5 and P6 are prototyped outside the managed-clusters pull requests; P17 to P21 are new. P6 is built for the restore only, P8 for backup only. | PMM architects |
| O11 | The branch model | The first commit | Answered 2026-12-21. Backup's base branch is `PMM-15383-mongodb-backup` in percona/pmm and percona/pmm-extensions, cut from the top of the managed-clusters stack, not from `PMM-15859-managed-clusters`: in percona/pmm from `PMM-16079-fix-elevation`, which contains PMM-16145; in percona/pmm-extensions from `PMM-16145-pbm-scan-facts`, where the stack forks, because the sibling `PMM-16079-fix-elevation-check` is not needed by backup. While the stack is rewritten as drafts, backup's own commits are rebased onto its new top. Once PMM-15859 has landed on its feature branch, that branch is merged forward instead | PMM architects |
| O12 | The epic structure: PMM-15383 is a New Feature in Jira, not an Epic | Filing any child except B0, which is PMM-16145 under PMM-15859 | Create an Epic for backup in Operations for MongoDB and file B1 to BX under it; review the earlier phase epics PMM-15871 to PMM-15877 and close or link them | Product owner |
| O13 | PBM release dates: 2.18.0 (PBM-1871, PBM-1670; logical restore at GA needs it) and 2.19.0 (PBM-1878, MongoDB 9.0) | The GA date, MongoDB 9.0 support | 2.18.0 is answered: released 2026-12-21. Decided 2026-12-25: `restore.run` needs 2.18.0 or newer on every data-bearing member, with no override, and PMM installs 2.18.0 by default (§5.1). The date of 2.19.0 stays open | PBM team |
| O14 | Requests and questions to the PBM team. Requests for later releases, where §5.4 records what 2.17.0 does: a `--file` mode that keeps credentials the document leaves out, and `--set` that bumps the configuration epoch. Questions: Is an S3 `vault` block planned? Does a physical restore work with one member's agent down? Does `--file` leave profiles in place, or does a `pbm.configure` stopped between `--file` and `pbm profile add` lose them until it is resumed? Which MongoDB versions may a physical restore target: the same major, or only the version recorded in the backup? | The `vault` source (later), the repair and restore preflight, profiles (B11), the physical restore preflight (B9) | The design works around today's behavior (§8.1) and assumes "no" to each yes-or-no question (§12.2); for the version, it assumes the same major until the PBM team answers | PBM team |
| O15 | The release of each phase. Jira lists PMM 3.13.0 for PMM-15383; the platform is in draft review; PMM-15976 targets PMM 3.14.0 | Release planning, the documentation, the label shown in the UI | The first slice in the first release after the managed-clusters work lands on `main`; the planned version in Jira updated then | Product owner |
| O16 | Where the policy clock runs (P8). pmm-managed's scheduler runs on the leader only but is tied to the built-in backup's task types; PMM Extensions runs one scheduler per instance, without HA | B6: schedules and retention; maintenance windows later. pmm-managed holds the policies and owns operations, their locks and history (managed-clusters §7), so a clock in PMM Extensions has to read the one and create the other through pmm-managed | Answered 2026-12-27: pmm-managed, on the leader. It holds the policies and owns the operations, their locks and the history, so a clock elsewhere would read and write all of them through it. A due time leads to one backup at most per rule and cluster (§7.1) | PMM architects |
| O17 | PBM's documentation asks to stop pmm-agent and other clients during a restore, and pmm-agent runs the steps (PMM-15976). What must be stopped? | The quiesce step of B7 and B9 | For logical restores, taken provisionally: everything of PMM's that logs in to the cluster's MongoDB is off during the restore, Query Analytics and real-time analytics included; pmm-agent keeps running (§12.2). Open: physical restores | PBM team, PMM architects |
| O18 | How PMM regains its own MongoDB users after a restore brings back users from backup time: with the cluster's keyFile where PMM holds it, or by keeping the `om_pbm` password generations a restorable backup needs. Keeping generations conflicts with deleting superseded secrets at promotion | B7, B9; the retention rule of `om_secrets` | For full logical restores, taken provisionally from trials on 2.18.0: `om_pbm` keeps its password and sets PMM's users again, with no keyFile and no older passwords (§12.6). Open: logical PITR, and physical restores, for which the proposal stays: the keyFile on clusters PMM installed, with no generations kept; on other clusters, keep the `om_pbm` generations while a restorable backup or PITR range needs them. The platform does not keep installed clusters' keyFiles yet (managed-clusters O12), and disables recovering PMM's users on imported clusters until a keyFile can be deposited (managed-clusters D15). | PMM architects, security review |
| O19 | With retention per rule (D18), does PMM leave PBM's own lifecycle unset on storages it owns, and what happens to a lifecycle found at adopt? | B6 retention, B5 adopt | Leave it unset, as built; a found lifecycle shows in the adopt diff, and the first plan removes it | PMM architects |
| O20 | How PBM outcomes end on the platform. The restore outcomes of §12.5 (`failed_check`, `succeeded_degraded`, `failed_rolled_back`, `failed_needs_recovery`) and O6's `partially_succeeded` are not in the `om_operations` status CHECK, which only the platform changes. By the platform's release rule a failed operation keeps its locks only when its kind is resumable, though its failure path keeps them in every case today (§10.3); which backup kinds are resumable is part of this point. A `backup.run` that PBM ends in `error` sits in `failed`, raising `operation_failed` on the cluster until Resume or Abandon. A `partlyDone` restore holds the cluster lock that repairing its failed members needs (§12.5). Resume applies only to a resumable kind, Abandon to any failed operation, and the UI offers both on import and release only (§6.1) | B4, B6, B7; the managed-clusters spec asks the same | Keep the outcome on the backup or restore record and use the platform's statuses: `failed` for a difference the backup's record cannot explain, a missing index included (D11, §12.3), for `partlyDone` and for a restore that needs recovery; `rolled_back` for PBM's fallback. Resumable, so a failure keeps their locks: `restore.run` and the `pbm.*` kinds, whose failure can leave hosts half-changed. Not resumable, once the failure path follows the release rule: `backup.run`, `backup.delete`, `backup.cleanup` and `backup.resync`, whose failure releases `pbm_op` with the record in `error`; PBM's own lock still refuses a second backup or a configuration change while one runs (§8.1). A `partlyDone` restore repairs its failed members in follow-up steps, under its own locks. Taken provisionally in B6, and different for `backup.run` and `backup.delete`: both are resumable, because PBM can go on with work PMM lost sight of and only a resume settles what became of it. A failure keeps `pbm_op` until Resume or Abandon and raises no `operation_failed`. For a logical restore, taken provisionally in B7: `succeeded` or `failed`, with the detail on the restore record (§12.5) | PMM architects |
| O21 | Deadlines of `backup.run`, `restore.run` and the kinds that wait for approval. A deadline fails a running operation and keeps its locks; it sends nothing to PBM, which goes on running. The built kinds use 30 minutes, and a large cluster's backup or restore can take hours. The clock starts when the operation is created, so time in `awaiting_confirmation` counts, and a `pbm.configure` approved after its deadline fails on the next tick (managed-clusters §11.1, O18) | B3, B6, B7 | A deadline per kind, set from the cluster's past runs with a floor; past it, a backup is stopped by `backup.run`'s cancel step (P19, O30), and a restore stays `failed` with its locks (§12.5). Until P19 is built, as in the first slice, a backup past its deadline fails while PBM goes on. A kind that waits for approval counts its deadline from the approval. Taken provisionally in B3 for `pbm.configure`: 30 minutes from Confirm, after an approval window of 24 hours (§9.1). In B6: 6 hours for `backup.run`, with a stalled backup failed much sooner (§10.1), and 30 minutes for `backup.delete`. In B7: 24 hours from the confirmation for a logical `restore.run` | PMM architects |
| O22 | Member-changing kinds take the cluster lock, not `pbm_op` (§10.3), so a reconfigure or a restart can run while a backup runs. Should they take `pbm_op` shared, or rely on the platform's designed guard on steps that stop `mongod` (managed-clusters §8)? | Every member-changing kind on a cluster with PBM | Take `pbm_op` shared, once O20 keeps a failed backup from holding it | PMM architects |
| O23 | Backup's keys and the platform's `converges_onto_hosts` marker: keys that render into PBM's configuration are enacted on hosts, and the platform refuses a direct write to such a key, while §9.1 saves them at once and shows `pending_apply` | B1, B3, B4 | Mark them. The change plan carries the proposed values and writes them when it is approved; typed keys wait in a pending secret, and the plan carries its id, never the keys. `pending_apply` then means approved and not yet applied on every cluster. Taken provisionally: B1 writes at once, B3 moves a cluster's write to Confirm (§9.1) | PMM architects |
| O24 | `backup.enabled` across scopes: R6 wants a global false to switch backup off, with project and cluster values only narrowing it; the resolver takes the most specific value (D3), so a cluster true would win | B1, the off switch (§14) | A global false wins: a second key, global scope only, beside `backup.enabled`. Taken provisionally: `backup.allowed`, bool, default true; backup is on for a cluster when it and the cluster's resolved `backup.enabled` are both true (§7.3) | Product owner, PMM architects |
| O25 | R11 asks for a command-line user separate from the agents' user; this design uses one user, `om_pbm` (D7, §9.2) | B2, B5 | Accept one user, for the reasons in §9.2 | Product owner, security review |
| O26 | The storage probe runs on a host and writes a test object with the new keys while the plan is computed, before approval (§9.1); D5 says no remote step runs before approval | B3, B4 | Allow probes that change no cluster before approval, and word D5 as "before any step that changes a cluster"; or run the probe as the first step of `pbm.configure`, after approval. Taken provisionally in B3: the second, for a filesystem storage only. PBM's own check does not catch a separate local directory on each member (§7.2), so a step of `pbm.configure` tests the directory after approval and before the apply (§10.1). For S3 the check stays PBM's own, after the apply: a wrong storage is then found with the new configuration already in PBM, and Resume applies again once it is fixed | PMM architects, security review |
| O27 | How backup records refer to a cluster, which the managed-clusters spec leaves to this epic (its §5). This design leaves PMM's backup tables as they are, keeps its own records (§7.5), reads the old tables only to import their backups (§16.1), and takes `pbm_op` instead of the external-writer seam (§10.3), which the managed-clusters spec now says has no caller (its §8) | B1; the managed-clusters data model | Own records, as §7.5 has them: each refers to the managed cluster by its id. Taken provisionally in B6 | PMM architects |
| O28 | Retention of an on-demand backup on a cluster with no policy, as in the first slice (§17.4); §7.1 puts an on-demand backup under a rule's retention | B6, the first slice | Kept until an admin deletes it, and documented as such. Taken provisionally in B6. One taken for a rule falls under that rule (§7.1) | Product owner |
| O29 | The value of `backup.oplogSpanMin` for the PBM-1871 workaround: "above the longest backup" is unknown before the first backup, and a backup that outlasts it is cut into several oplog chunks again | B3, B6, on clusters with a PBM older than 2.18.0 | A fixed value per cluster, raised from past backup durations; a backup that outlasts it is marked as not safe for a logical restore. Taken provisionally in B3: 1440 minutes on every cluster, on the releases PBM-1871 affects | PMM architects, PBM team |
| O30 | `pbm cancel-backup` names no backup: it stops whatever backup runs. After a lost start step, or at a deadline, PMM could cancel a backup started outside PMM. Backup names are start times, so a lost start resolved by the dispatch window (§10.2) can likewise take a backup started outside PMM for its own | Cancel (B6), O21, lost starts (B6) | Cancel only after `pbm status` shows that the running backup is the one PMM started; the short race between the two calls is accepted and documented. A lost start takes a backup from the window only when exactly one is there; otherwise the operation fails with the candidates listed. The lost start is taken provisionally in B6, with the window narrowed to the time the host ran the command, by its own clock (§10.2) | PMM architects, PBM team |
| O31 | For a `cluster` storage the apply step reads the keys and then replaces the whole document (§8.5). A key changed on the cluster between the two is overwritten with the old one | B3, B5 | Accept the window, one step long on one host, and document it; a lost key shows as storage errors (§11.3) | PMM architects, PBM team |
| O32 | Where the keys for encrypted backups and data live. Preflight asks for "the encryption key the backup needs" on every node (§12.2), but no setting or secret holds a data-at-rest key for a physical restore or a customer-provided key for S3 server-side encryption | B9, B14 | Into the same cluster, compare the members' encryption settings with the backup's metadata; other targets and customer-provided S3 keys are designed with B10 and the `vault` source | PMM architects, security review |
| O33 | What PMM does about documents that expire (§12.4). Switching the TTL monitor off could leave it off when the last step is lost; leaving it on lets MongoDB delete restored documents that expired since the backup | B7 | For a logical restore, taken provisionally: PMM leaves the TTL monitor alone and warns (§12.4), so nothing can be left off. The backup's record holds the collection options and indexes. Open: logical PITR | PMM architects |
| O34 | Scale for 50 replica sets and more (§3): no bound yet on the snapshots read in one `pbm status` or `pbm list` (about 190 bytes each; a script run keeps 16 MiB of output by default, and the scans' drafts drop a read over 256 KiB, §11.1), on the namespace and index checks of clusters with many collections, on concurrent backups per PMM Server, or on the disk a physical restore needs | B0, B6, B7, B9 | Bounds measured on a large lab cluster before GA, and recorded in the plans. B6 starts with the newest 1000 backups of a scan (§11.1) and 2000 found records per cluster (§7.5). The policy clock starts at most five backups in a pass (§7.1); nothing bounds how many run at once | PMM architects |
| O35 | Restoring another cluster's PITR points the target's main storage at the source's prefix (§12.8). Meanwhile the target's agents can write there (PITR chunks if PITR is on, restore metadata), and a finalizer that never succeeds leaves it so | B10 | PITR and schedules stay held on the target until the finalizer has succeeded; the source prefix is checked for new objects afterwards | PMM architects, PBM team |
| O36 | Incremental chains (`incremental(full_every N)`, §7.1): what N counts, when a run starts a new base with `--base`, and how retention treats a base and the increments that need it. B's payload adds `--base` when the cluster has no base [V: `app/extensions/apps/backup_mongo/pbm_incremental_payload:197-249`] | B9 | N counts the successful increments since the rule's last base; the run after N, or after a failed increment, takes a new base; retention deletes a chain only whole, once its newest increment has expired | PMM architects |
| O37 | `pbm.upgrade` goes one member at a time, so agents and the command line run mixed versions until it ends, which §5.1 does not allow for backups and restores, and a failed upgrade leaves them mixed. It does not stop PITR (§10.1). | B2, the upgrade offer (D23). The first slice does not wait for it: a cluster on 2.17.x gets to 2.18.0 by an uninstall, an install and a configure (§5.1) | Turn PITR off for the upgrade and back on at the end; hold `pbm_op` throughout, so no backup or restore sees mixed versions; a failed upgrade keeps `pbm_op` until it is resumed or the versions match | PMM architects, PBM team |
| O38 | A storage key set at cluster scope when the cluster is released. The registry stores setting secrets without an owner kind, and release, like uninstall, deletes a cluster's secrets that have none [I: drafts, `managed/models/om_settings_helpers.go:280-283`, `managed/services/om/release_hooks.go:54-61`, `managed/services/om/uninstall_hooks.go:127-141`]. The managed-clusters spec lists an owner kind for secrets that survive release as a need of later epics (its O26), which no code provides yet | B1, P15, release (§13) | Release deletes it, as uninstall does (D17): PMM does not show a released cluster's backups (§21), and restoring them later as backups found in a storage (B10) asks for the key. Backup's storage secrets carry no owner kind. Taken provisionally in B1, which also deletes the cluster's `backup.*` setting rows in the same transaction. The copy on the hosts is a second place: release removes it by default (D37) | PMM architects, security review |
| O39 | What `pbm.uninstall` does with PBM's own collections in `admin`. It removes PMM's items, but PBM's `pbm*` collections stay (11 on 2.17.0), `pbmConfig` among them, which holds the storage keys once PMM configures storage (PBM-960). An uninstall that leaves it leaves storage credentials in the cluster | B2, uninstall (§13), [O9](#20-open-points-to-resolve) | Taken provisionally: the collections stay, and `pbm.uninstall` removes every storage and encryption key from them (D38) | PMM architects, PBM team, security review |
| O40 | Turning PITR off when the global switch goes off. §14 does it with a change plan, but `pbm.configure` is refused while `backup.allowed` is false (§7.3) | B6, the off switch (§14). The first slice has no PITR, so it does not wait for this | Allow a configure whose only change turns PITR off while `backup.allowed` is false | PMM architects |
| O41 | A restore is refused when the feature compatibility version differs, with no override (§12.2) | B7 | No override in the first release | Product owner |
| O42 | Typed keys for a project or for all clusters can be set through the API only (§7.3) | B1 | API only at first | Product owner |

---

## 21. Not in scope

- Backup of anything but MongoDB. MySQL's built-in backup stays as it is.
- Backups of clusters Operations does not manage. Their status is not shown either.
- RPO and RTO goals, pinned backups, catch-up of missed runs.
- Browsing a backup without restoring it, a public API, an audit trail (phase 4).
- Oplog-only slicing and `oplog-replay` as user features.
- A second state store, SSH, Ansible, or new pmm-agent actions.
- Operations on PMM HA, on AMI, or with an external PostgreSQL (§4.3).
- Managed sharded clusters themselves: that is PMM-15859's (§15).
- The replacement of the credential delivery path: backup follows it (§9.4).

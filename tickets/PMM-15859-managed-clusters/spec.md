# MongoDB managed clusters: analysis and design (PMM-15859)

- **Date:** 2026-12-17
- **Epic:** [PMM-15859](https://perconadev.atlassian.net/browse/PMM-15859), "MongoDB Managed Clusters". It changes [the baseline](../PMM-15299-operations-for-mongodb/spec.md), Operations for MongoDB as it is on `main`.
- **Code base:**
  - `main`: percona/pmm at `22e4425987` and percona/pmm-extensions at `32ba6094df` (2026-12-17).
  - The feature branch `PMM-15859-managed-clusters` points at `002d5d74b8` in percona/pmm, a commit of `main`, and at `c696f9d8a8` in percona/pmm-extensions: `main`'s `c5fa98d869` plus one fix cherry-picked from `main`. Nothing of this epic is merged into the feature branch yet.
  - The built code is in open draft pull requests stacked on the feature branch ([README](README.md#map-spec-items-tickets-and-pull-requests)). In percona/pmm, the top of the stack is [#6646](https://github.com/percona/pmm/pull/6646) at `b931f6f883`: 137 commits over `002d5d74b8` that hold all 28 pull requests. In percona/pmm-extensions, the top is [#1858](https://github.com/percona/pmm-extensions/pull/1858) at `1c4210ee57`: 47 commits over `c696f9d8a8`. Beside it are [#1867](https://github.com/percona/pmm-extensions/pull/1867) at `6f37e74edb`, [#1841](https://github.com/percona/pmm-extensions/pull/1841) at `e58914ea37` and [#1848](https://github.com/percona/pmm-extensions/pull/1848) at `0c325c559d`.
  - A path without a repository is in percona/pmm at `b931f6f883`. A path under `app/` is in percona/pmm-extensions at `1c4210ee57`, unless another commit is named. Line numbers refer to those commits; re-check them before you edit, because the stack is rebased.
- **What implements it:** the pull requests in the [README](README.md) map. The epic merges into `main` once, as one piece.

Marks used below:
- **[V]** means verified by reading the code at the pinned commits, with a `path:line` citation. "Built" in this folder means built in an open draft pull request; nothing is merged.
- **[I]** means inferred, or taken from a ticket, a pull request description or a test report, and not read again in the code.
- **[D]** means designed here and not built.

Terms:
- A **managed cluster** is a MongoDB cluster with a record in pmm-managed that Operations can act on. A **monitored cluster** is one PMM only monitors: a row of Fleet > Clusters computed from labels, with no record.
- An **operation** is one action on a cluster (install, import, release, uninstall, fix elevation), with a row in `om_operations`. Its **kind** is the code that declares how it behaves. A **step** is one dispatch of work to PMM Extensions for one target.
- A **check set** is a kind's list of facts and blocking rules. A **fact** is one value a scan collected about a host, a member or a cluster. A **scan profile** names which facts a scan collects and with which credentials.
- The **accepted state** is the configuration PMM accepted for a cluster, versioned and append-only. An **owned item** is anything PMM created, adopted or changed on a cluster.
- **The driver** is the loop in pmm-managed that moves operations. Its **epoch** is a counter that a new leader increases, so that a deposed leader's writes and dispatches can be refused ([§6.5](#65-the-driver-and-fencing) says which are).
- The design documents name work items **E0-T1** to **E0-T5** and **E0-S1** to **E0-S8**, and code comments use those names: E0-T1 is [PMM-15960](https://perconadev.atlassian.net/browse/PMM-15960), E0-T2 [PMM-15961](https://perconadev.atlassian.net/browse/PMM-15961), E0-T3 [PMM-15959](https://perconadev.atlassian.net/browse/PMM-15959), E0-T4 [PMM-15958](https://perconadev.atlassian.net/browse/PMM-15958), E0-T5 [PMM-15956](https://perconadev.atlassian.net/browse/PMM-15956), E0-S1 [PMM-15957](https://perconadev.atlassian.net/browse/PMM-15957), E0-S3 [PMM-16016](https://perconadev.atlassian.net/browse/PMM-16016), E0-S5 [PMM-16017](https://perconadev.atlassian.net/browse/PMM-16017), E0-S6 [PMM-16004](https://perconadev.atlassian.net/browse/PMM-16004) and [PMM-16005](https://perconadev.atlassian.net/browse/PMM-16005), E0-SP1 [PMM-15896](https://perconadev.atlassian.net/browse/PMM-15896). E0-S4 (drift and Sync), E0-S7 (PMM HA) and E0-S8 (sharded import) have no ticket.

---

## 1. Summary

Operations for MongoDB is about to act on clusters: restart, resync, backup, upgrade, configuration and user changes. On `main` there is no cluster to act on. A Fleet > Clusters row is computed on every refresh from the services' labels, and its id is a hash that is never stored (`managed/services/om/projection.go:152-156` on `main`) [V].

This epic adds that cluster. **What gets built:**
- **A cluster record** in pmm-managed, with its replica sets and members, an append-only accepted state, the items PMM owns on it, the secrets PMM holds for it, its project, and the history of every operation on it ([§5](#5-data-model)).
- **An operation model** that every later feature uses: kinds that declare their behavior, a state machine, check sets over scan facts, confirmation bound to a report's digest, shared and exclusive locks, a driver on the HA leader that gives each step one effect even when it sends it again, and resume and abandon of a failed operation ([§6](#6-operations)).
- **A step contract** with PMM Extensions: each step declares its privilege, target and proof of effect, and each dispatch is recorded before it is sent ([§7](#7-the-step-contract-between-pmm-managed-and-pmm-extensions)).
- **Scans per profile**, whose facts are classified so that no secret leaves the host, including what pmm-agent may do on the host and the state of PBM ([§9](#9-scans-facts-and-classification), [§10](#10-the-pmm-agent-elevation-gate)).
- **Five operation kinds:** install as a managed cluster, import of a monitored replica set, release (stop managing), uninstall of a cluster PMM installed, and fix elevation ([§4](#4-managed-clusters-and-their-lifecycle)).
- **Projects**, which group clusters for settings ([§12](#12-projects-and-settings)), and the UI to drive all of it ([§13](#13-the-ui)).

**What is built and what is not.** Everything in the list above is built in open draft pull requests, with the gaps marked [D] in each section. Drift detection and Sync from cluster, sharded import, and Operations on PMM HA are designed and not built, and have no ticket ([README](README.md#map-spec-items-tickets-and-pull-requests)). [§17](#17-built-and-designed-where-they-differ) lists where the built code differs from the earlier design, and which one this spec follows; parts not built at all are marked [D] where they are described.

**What changes for people who run PMM.** A cluster that Install MongoDB creates is managed from the start. A cluster PMM only monitors can be imported, and released again, with no restart of any member. A managed cluster that PMM installed can be uninstalled after a report of what goes. PMM creates its own MongoDB user to act on a managed cluster and keeps its password encrypted.

**Decisions:** [§18](#18-decisions). **Open points:** [§19](#19-open-points).

---

## 2. Sources

- **The epic** [PMM-15859](https://perconadev.atlassian.net/browse/PMM-15859): problem, goals, eleven core decisions and fourteen questions. Its child work items carry the detail of each piece. The epic was revised after three reviews before it was filed.
- **The spike** [PMM-15896](https://perconadev.atlassian.net/browse/PMM-15896), done: member facts and how each is found, member control states, step guards tried on a stop and a start, the roles of PMM's users, users per shard, and the keyFile. It answered four of the epic's questions (D12 to D15).
- **Design notes per story**, not published: install, import (revised 2026-11-30), release, uninstall, the elevation gate, the change-set note (D19), and the projects design and its product questions ([PMM-16023](https://perconadev.atlassian.net/browse/PMM-16023)). This spec carries their decisions.
- **The tickets** in the [README](README.md) map, and their pull request descriptions, which record what each change was tested against [I].
- **The code** of both stacks at the pinned commits [V].
- **What is not used:** demo and integration branches that have no pull request.

---

## 3. What the baseline lacks

| Gap on `main` | What this epic adds |
|---|---|
| A cluster is a label grouping, not a record. Its id is a hash of labels (`managed/services/om/projection.go:152-156` on `main`) [V] | `om_clusters`, with a stable id ([§5](#5-data-model)) |
| Install MongoDB keeps no link from a cluster to its members. PMM Extensions keeps the run's hosts; pmm-managed keeps the run id and labels [I] | Members by MongoDB identity, linked to PMM's nodes, services and exporter agents |
| No stored credential can operate a cluster. The users install creates are PMM's monitoring user and, on request, an administrator for the customer [I] | An automation user per cluster, used only inside steps (D2) |
| Nothing prevents overlapping actions | Locks per cluster, member and node ([§8](#8-locks-and-the-external-writer-seam)) |
| Settings have no home | A settings registry, global, per project and per cluster ([§12](#12-projects-and-settings)) |
| Scans do not collect what operations need, and keep one overwritten document per entity [I] | Profiles, dated facts per subject, classification ([§9](#9-scans-facts-and-classification)) |

---

## 4. Managed clusters and their lifecycle

A cluster becomes managed in one of two ways: Install MongoDB creates it managed, or import makes a monitored replica set managed. A managed cluster leaves management by release, which keeps MongoDB running, or by uninstall, which removes what PMM installed.

| Operation | From | To | Confirms | Changes MongoDB | Built |
|---|---|---|---|---|---|
| Install | no record | managed, origin installed | no | installs packages, creates users | [V] |
| Import | monitored (no record, or an installed record released earlier) | managed | yes | creates PMM's automation user only | [V] |
| Release | managed | monitored | yes | drops PMM's automation user | [V] |
| Uninstall | managed or monitored, origin installed | removed | yes, with a typed phrase | removes MongoDB from the hosts | [V] |
| Fix elevation | managed | managed | no | nothing: a check only | [V] |
| Sync from cluster | managed | managed | yes | nothing: writes a new accepted state | [D] |

Cluster status [V for the values, `managed/models/database.go:1387-1400`; transitions as designed]:

```mermaid
stateDiagram-v2
    [*] --> installing: install enters running
    installing --> managed: install succeeded
    installing --> removed: install rolled back
    [*] --> importing: import confirmed
    importing --> managed: import succeeded
    monitored --> managed: import of an installed cluster
    managed --> monitored: release, origin installed
    managed --> removed: release, origin imported (tombstone)
    managed --> removing: uninstall
    monitored --> removing: uninstall, origin installed
    removing --> removed: uninstall succeeded
```

`origin` is set once, by a trigger (`managed/models/database.go:1403-1411`) [V]. A removed row stays as a tombstone. A cluster PMM only monitors has no row: the Fleet view keeps computing it from labels, and import creates the row when it is confirmed [I].

### 4.1 Install

`TriggerHostBootstrap` creates an install operation in `checking` instead of starting a run (`managed/services/om/inventory.go:668-750`) [V]; the comment on the RPC still describes the earlier proxy (`api/om/v1/om.proto:2016-2025`). The kind is cluster-less until it runs, resumable, does not confirm, and locks each target node exclusively (`managed/services/om/install_kind.go:86-108`) [V].

- **Readiness check set:** repository reachable, a package manager present, no mongod running, free space, and the pmm-agent elevation of each target node (`managed/services/om/install_kind.go:120-152`) [V]. Facts older than 5 minutes count as missing (`:42`) [V]. Install's own pre-check step stays on the host as the last guard, because a host can change between its scan and the install [I].
- **When the check passes**, one transaction creates the cluster with status `installing` and origin `installed`, takes the node locks and moves the operation to `running` [I]. A failed check leaves no record.
- **Steps:** one run-level step drives an install run in PMM Extensions (`managed/services/om/install_kind.go:99-102`) [V]. The run creates the automation user `pmm_automation` beside the monitoring user (`app/extensions/apps/om_bootstrap/strategies/packages.py:211-213`, `:1196-1201`) [V]. A re-probe of an in-flight step re-sends the trigger with the same idempotency key, and PMM Extensions returns the run it already created ([#1841](https://github.com/percona/pmm-extensions/pull/1841), `app/extensions/apps/om_bootstrap/api_routes.py:480-483` and `models.py:231` at `e58914ea37`) [V].
- **On success:** the step records the install manifest (repository, packages, unit) on the operation (`managed/services/om/install_execution.go:178-198`) [V]. One transaction then records the members without their node and service links, makes the status `managed`, copies the automation user's password into `om_secrets`, records the user and the install marker as owned items (`managed/services/om/install_hooks.go:71-146`) [V].
- **After success:** the stepper links each member to its node, service and exporter agent when it registers them (`managed/services/om/stepper.go:243-252`) [V], and the scan scheduler writes accepted state version 1 once every data member is linked and scanned and its exporter's metrics report FCV and the replica set's config version and term (`managed/services/om/accepted_state.go:38-150`) [V]. Until then a managed cluster has no accepted state ([§17](#17-built-and-designed-where-they-differ), O25).
- **Registering the hosts:** The stepper registers the hosts of a finished run once its install operation is no longer in progress. After a successful install it links the members in the same transaction, and registers a host only while the cluster is not being uninstalled or removed; that transaction locks the cluster row, so an uninstall that starts meanwhile waits for it. When the operation failed or was given up although the run finished, the hosts are still registered, without a cluster; if a failed operation is resumed and succeeds, the members are linked then ([#6689](https://github.com/percona/pmm/pull/6689), `managed/services/om/stepper.go:223-305`, `bootstrap_register.go:56-102` and `install_hooks.go:102-106` at `68f870c79e`) [V].
- **On rollback:** the records are rolled back and the status becomes `removed` [I].
- **Projects:** the request takes a `project_id`; an unknown or removed project is refused, and an empty one means the Default project [I, [#6475](https://github.com/percona/pmm/pull/6475)].
- **Administrator user** [D]: until PMM has user management, the administrator user install creates for the customer is recorded as an owned item with action `handed_over`. The action exists in the schema (`managed/models/database.go:1560`) [V]; no code records it yet.
- **Installs made before this epic** get no record (O3) [D].

### 4.2 Import

Import makes a monitored replica set managed without restarting any member (D1). `TriggerImport` takes a seed service, an administrator user and password (left empty for the shown-command route), the auth source and mechanism, optional TLS values, and a project (`api/om/v1/om.proto:1061-1079`, `managed/services/om/import_trigger.go:50-53`) [V].

**The seed.** A seed in a managed cluster is refused. A seed in a monitored cluster that PMM installed reuses that record and keeps origin `installed`: the plan takes the ids of the record's members and replica set, matching a member by its service, or by its host when the record names no service, and a member the record does not hold refuses the import (`managed/services/om/import_trigger.go:86-94`, `:327-366`) [V]. A seed with no live record gives a new record with origin `imported`; a seed in a record in any other state is refused (`managed/services/om/import_trigger.go:209-245`) [V].

**Members.** As built, the trigger lists the members from PMM's inventory: every MongoDB service with the seed's `cluster` and replication-set labels, each with a new member id and a member `_id` taken from the inventory order, not MongoDB's (`managed/services/om/import_trigger.go:288-325`) [V]. A reused record gives the member id instead, and the `_id` when it holds one (`managed/services/om/import_trigger.go:360-363`) [V]. An arbiter that PMM does not monitor is found from the exporter's replica set configuration series in VictoriaMetrics and added as a member with no service [I, [#6474](https://github.com/percona/pmm/pull/6474)]. A second path expands the plan from the seed's `replSetGetConfig` facts when the plan has no members (`managed/services/om/import_sealplan.go:28-67`) [V]; the trigger always seals members or refuses (`import_trigger.go:320-323`) [V], so that path does not run for an import the API creates. The design resolves every member from MongoDB itself and matches each host to a PMM node; this spec follows the design, and O9 holds the difference.

**Two credential routes** (D17) [V, `managed/services/om/import_kind.go:40`]:
- **Administrator credential.** The operator gives an administrator user and password. PMM stores the password as an operation-scoped secret that expires after one hour (`managed/services/om/import_kind.go:62-64`, `managed/services/om/import_trigger.go:400`) [V], and a step creates the automation user with it.
- **Shown command.** The `createUser` command carries a password PMM generated and is served to an admin only, through `RevealImportCommand` (`POST /v1/om/operations/{id}:revealImportCommand`), while the operation waits in `verify_pending`; the viewer-readable import report carries neither the command nor the password (`managed/services/om/import_report.go:76`, `api/om/v1/om.proto:2318`) [V]. The operator runs the command, and PMM verifies that the user logs in before the import can be confirmed (`managed/models/database.go:1981-1988`) [V]. A show-command import that ends without becoming managed carries in its report the command to drop the automation user the operator created by hand, since PMM holds no administrator credential on this route to drop it itself (`managed/services/om/import_report.go:61-63`) [V].

**Check set.** Built: when the plan has no members yet, a replica set configuration the seed reports must parse (an absent one does not block); a plan that already has its members never reads it (`managed/services/om/import_kind.go:221-241`) [V]. Every data-bearing member's pmm-agent must be able to become root (`managed/services/om/import_kind.go:166-196`) [V]. The report digest covers only the elevation and arbiter facts (`:168-174`) [V]. Facts older than 5 minutes count as missing (`:55-57`) [V]. A member already in a managed cluster is refused by the trigger and by a unique index ([§5](#5-data-model)). The design's other blocking rules are [D] (O11): every member resolved from MongoDB, each host matched to a PMM node, the administrator can create users and the cluster accepts PMM's mechanism, the replica set is healthy, and no other PMM's users exist. Per-member findings that never block but set capabilities (pmm-agent present, control state, installed from packages, monitored, PBM) are partly built: elevation and PBM advisories reach the report [I, [#6510](https://github.com/percona/pmm/pull/6510), [#6529](https://github.com/percona/pmm/pull/6529)].

**Confirmation.** In one transaction: the report's digest still holds, the member locks are taken, the blocking rules run again, and the record is created as `importing` with its replica set and members ([§6.4](#64-the-start-gate-and-confirmation); `managed/services/om/operation_startgate.go:66-102`, `managed/services/om/import_hooks.go:55-74`, `:186-215`) [V]. An installed cluster released earlier keeps its row, which stays `monitored` until the import succeeds (`import_hooks.go:62-66`, `:238-242`) [V].

**The step.** `om_dbops` connects directly to the member pmm-managed targets, checks `hello().isWritablePrimary` before it authenticates, and creates or re-asserts the automation user (`app/extensions/apps/om_dbops/create_user.py:18-28`, `:252-267`) [V]. It returns `created`, `updated`, `not_primary` or `unauthorized` (`:76-96`) [V], so pmm-managed tries the next member when the target is not the primary and blocks on a missing privilege (`managed/services/om/import_execution.go:77-119`) [V]. The administrator secret is deleted when the import ends [I].

**Arbiters.** An arbiter holds no users, so it never receives credentials. Its role is recorded on the member (`managed/models/database.go:1970-1975`) [V]. pmm-agent adds an arbiter service without a credential check: when the authenticated ping fails, it reads `hello` without credentials and accepts a reachable arbiter [I, [#6480](https://github.com/percona/pmm/pull/6480)].

**Sharded clusters** are the next phase: users on each shard are created with the administrator, or as `__system` with the keyFile as a bootstrap step only (D14) [D].

### 4.3 Scans and drift

A managed cluster is scanned on a schedule with the `managed` profile ([§9](#9-scans-facts-and-classification)) [V]. The rest of this section is [D]; it has no ticket.

- **Drift check.** When a managed scan of a member completes, its facts are compared with the accepted state on every path whose policy is enforced or recorded. Each difference is an `om_attention` row with reason `drift`, the member and the path. A result older than the stored one is ignored. Resources a running operation holds are not checked.
- **Each difference** carries the path, the member, the accepted and the live value, what it blocks, and the operation that would restore it.
- **Identity.** A different `replicaSetId` or sharded cluster id sets `identity_mismatch`, which blocks every operation.
- **Sync from cluster** scans, reports the differences and PBM's state as import does, and on confirmation writes a new accepted state version. It never accepts the loss or change of PMM's own users: that sets `credentials_invalid`.
- **Revert** starts from the same list in a later epic.

The attention table and its reasons exist (`managed/models/database.go:1786-1797`, `managed/services/om/operation_attention.go:28-31`) [V]; nothing raises `drift`, `identity_mismatch` or `credentials_invalid` yet. Config drift compares a hash over a non-secret, allowlisted projection of the config (`app/extensions/apps/shared/om/classification.py:107`) [V]. A secret's value is never hashed, so a secret changed outside PMM is not seen as drift; it shows when the next operation that uses it fails.

### 4.4 Release (stop managing)

`TriggerRelease` (`api/om/v1/om.proto:2351`) [V]. The kind confirms, is resumable, and locks the cluster and its members exclusively. Its report is built from PMM's own records, so it needs no scan, and its check set is empty (`managed/services/om/release_kind.go:71-97`) [V]. A repeated trigger returns the open release (`managed/services/om/release_trigger.go:46-53`) [V]; two at the same time can each create one (O29). An id that is not a UUID is answered as not found, as an unknown cluster is (`managed/services/om/release_trigger.go:91-102`) [V].

- **Step:** one step per replica set drops the automation user, authenticated as that user (`managed/services/om/release_kind.go:99-112`) [V]. An already-absent user reads as success [I, [#1847](https://github.com/percona/pmm-extensions/pull/1847)]. Release needs no root on the host (D21).
- **On success:** owned items whose policy is remove or revert are settled, every secret held for the cluster without an owner kind is deleted, a cluster-scoped setting value included (the keyFile on the hosts stays, because mongod needs it), and the cluster goes back to monitored: an imported cluster becomes a tombstone, an installed one keeps its rows with status `monitored` (`managed/services/om/release_hooks.go:24-64`) [V].
- **Designed and not built** [D]: revert or keep each recorded change as its kind declares; drop the other automation items with the automation user before it drops itself; and prove the user gone by a failed login.

Monitoring users, handed-over users and application users stay.

### 4.5 Uninstall

`TriggerUninstall` (`api/om/v1/om.proto:2275`) [V]. Only for a cluster whose origin is `installed`, managed or monitored. It needs pmm-agent on each host and no MongoDB credential. A repeated trigger returns the open uninstall (`managed/services/om/uninstall_trigger.go:50-57`) [V]; two at the same time can each create one (O29). An id that is not a UUID is answered as not found, as an unknown cluster is (`managed/services/om/uninstall_trigger.go:170-181`) [V].

- **Readiness:** every host must still carry the install marker with the run id, and the packages the install owns. A reason code names each refusal: `marker_absent`, `marker_mismatch`, `host_unreachable`, `cannot_elevate`, `drift` (`managed/services/om/uninstall_kind.go:42-50`) [V]. A package set that is a superset of what was installed is not drift (`:208-223`) [V]. A `drift` refusal can be lifted: `ConfirmUninstallLivePlan` re-seals the plan to the packages each host owns now, bumps the plan revision and returns the operation to `checking`, and the operator still confirms; the dialog offers it as "Adopt live packages" (`managed/services/om/uninstall_trigger.go:97-150`, `ui/packages/plugins/om/src/components/UninstallDialog.tsx:337-349`) [V].
- **Report:** per host, what will be removed, with sizes, and that there is no backup first [I].
- **Confirmation** needs a phrase the server checks: a verb, the cluster name and a short operation id (`managed/services/om/uninstall_kind.go:109-121`) [V].
- **Steps:** for each member, stop, remove (packages, data, config, keyFile, logs, marker) and forget the service from the estate (`managed/services/om/uninstall_kind.go:143-154`) [V]. The host steps go through the shared dispatch of [§7](#7-the-step-contract-between-pmm-managed-and-pmm-extensions) (`app/extensions/apps/om_bootstrap/api_routes.py:1318`) [V]. The data directory itself is removed, after a check that refuses a symlink, the filesystem root or a mount point (`app/extensions/apps/om_bootstrap/strategies/packages.py:1592-1616`) [V].
- **Order** [D]: secondaries and arbiters first, the primary last, with the primary re-read on the host at step time so that a failover during the run is respected. Built: the members run in the order of the sealed plan (O14).
- **Each step is a checkpoint:** a resumed run skips the steps that succeeded and runs the failed one again as a new attempt (`managed/services/om/operation_running.go:96-113`, `:147-157`) [V].
- **At the end:** the nodes are released, the secrets deleted, and the cluster marked removed [I]. An abandoned uninstall that had started records each host's residual state, marks the cluster `cleanup_abandoned`, then settles its records, deregisters its services and tombstones it, even where a member still runs (`managed/services/om/uninstall_hooks.go:70-101`) [V] (O20).

### 4.6 Recovery

A failed install, import, release, uninstall or fix elevation waits for Resume or Abandon ([§11](#11-deadlines-and-recovery)).

---

## 5. Data model

The model references what PMM and PMM Extensions already hold and copies none of it:

| Data | Owner | This epic |
|---|---|---|
| Nodes, services, addresses, ports, labels | PMM inventory | Members point at them. The links are cleared, never cascaded, when PMM removes or re-registers them |
| Monitoring credentials and TLS | The service's exporter agent | No copy. Managed scans are designed to use the agent's credentials; as built they use none ([§9.1](#91-profiles)) |
| Facts from scans | PMM Extensions, per subject and profile | Check sets read them through its API; a report keeps only the values it judged |
| Execution detail and logs | PMM Extensions runs and task history | A dispatch receipt per step; the status lives in pmm-managed |
| Backup storage, artifacts, schedules | PMM's backup tables | Not touched; how backup records refer to a cluster is the backup epic's ([backup spec](https://github.com/Percona-Lab/pmm-specs/pull/34) O27) |

### 5.1 Tables

Migrations 132 to 142 of pmm-managed (`managed/models/database.go:1385-1988`) [V]. Migration 132 holds the core; the later ones are additive.

| Table | Holds | Source |
|---|---|---|
| `om_clusters` | Name, kind (`replica_set`, `sharded`), origin (set once), status, MongoDB's sharded cluster id, current accepted state version, project. Removed rows stay | `:1387-1411`, `:1942-1948` [V] |
| `om_replica_sets` | Each replica set of a cluster (the set, a shard, the config servers) with MongoDB's `replicaSetId`, unique among live rows. Also the authentication domain of users and secrets | `:1412-1424` [V] |
| `om_cluster_members` | Members by host string and member `_id`, designed to be MongoDB's (built import takes the `_id` from the inventory order, O9), with nullable links to PMM's node, service and exporter agent, set to null when PMM deletes them. A live PMM service belongs to one member | `:1500-1523`, `:1970-1975` [V] |
| `om_cluster_states` | The accepted state, append-only by trigger; the cluster's pointer moves in the same transaction | `:1479-1499` [V] |
| `om_owned_items` | Users, roles, files and changes PMM created, adopted, changed or handed over, each with its purpose, its release policy (`remove`, `revert`, `keep`, `ask`) and the earlier value of a change | `:1553-1597` [V] |
| `om_attention` | Reasons a cluster needs attention, one row per reason, subject and path; an upsert keeps the newer observation | `:1786-1840` [V] |
| `om_secrets` | Credentials only PMM holds, encrypted, with a generation (`current`, `pending`, `retired`); an administrator secret is operation-scoped and expires | `:1524-1552`, `:1958-1969` [V] |
| `om_settings` | Policy values, global, per project or per cluster | `:1701-1710`, `:1949-1957` [V] |
| `om_projects` | Projects, with an always-present Default project | `:1926-1941` [V] |
| `om_operations` | Kind and version, status, row version, plan revision, trigger and principal, parameters, report and its digest, error, deadline, confirmation phrase | `:1425-1478`, `:1913-1918`, `:1976-1988` [V] |
| `om_operation_steps` | Each dispatch and its only status, written before it is sent, with its idempotency key and the driver's epoch | `:1730-1785` [V] |
| `om_lock_resources`, `om_locks` | Lock holders, shared or exclusive, checked by a trigger that serializes on one row per resource | `:1841-1907` [V] |
| `om_leader_lease` | The driver's epoch | `:1711-1729` [V] |

Lists that later epics extend (secret purposes, owned item kinds, attention reasons, lock resource kinds, operation kinds) are free text with no `CHECK`, so a new value needs no migration [V, for example `:1841-1846`]; no code validates them, except that the driver skips an operation whose kind is not registered. Values this epic fixes (statuses, origin, generation, lock mode) have a `CHECK` [V, for example `:1390-1392`].

PMM Extensions gains the run and dispatch-receipt tables of [§7](#7-the-step-contract-between-pmm-managed-and-pmm-extensions), the observation table and profile of [§9](#9-scans-facts-and-classification), and the `om_dbops` run table (`app/extensions/apps/shared/migrations/versions/2026_11_23_1930-a1b2c3d4e5f6_create_om_run_and_dispatch_receipt.py`, `app/extensions/apps/om_inventory/migrations/versions/2026_11_23_2200-b4a80b222f57_add_om_observation_and_scan_profile.py`, `app/extensions/apps/om_dbops/migrations/versions/2026_12_02_1200-c7a2e4f9b831_create_dbops_run.py`) [V, by name]. No foreign key reaches PMM Extensions, which has its own database: scan and task ids are plain references.

### 5.2 Accepted state and owned items

- **The accepted state** holds per member and per replica set the configuration PMM accepted: votes, priority, hidden, delay, tags, binary version, how the member is controlled and installed, the config file with secrets as references, and paths. FCV, the authentication mode and the owner of backup (written by no code yet) are cluster values. It holds no node, service or agent ids (they change when PMM re-registers), no owned items (their own table) and no live readings (facts). Version 1 is typed and validated (`managed/models/om_accepted_state.go`) [V, by name].
- **Path policies** [D]: a registry in code gives each path a policy (enforced, recorded or observed) and the operation that restores it. Later epics register their paths.
- **Owned items** record, before a step creates anything, what it will create, as `planned` [D]. A changed value keeps its earlier value inline or as a secret, which cannot be deleted until the change is reverted or kept (`managed/models/database.go:1553-1597`) [V]. As built, install and import record the automation user as `present` after success (`managed/services/om/install_hooks.go:139-145`, `managed/services/om/import_hooks.go:273-279`) [V].
- **An installed cluster's owned items** are also the manifest uninstall checks: the marker's run id and the packages the install owns [I].

### 5.3 Users and secrets

| User or secret | Roles | Used by | Kept |
|---|---|---|---|
| Monitoring user | `clusterMonitor`, `read` on `local`; later PBM reads | Scans and exporters | In PMM's exporter agent, as on `main` |
| Automation user `pmm_automation`, per replica set | Designed: `clusterAdmin` and `userAdminAnyDatabase`, equivalent to root (D12). Built: `root` (`managed/services/om/import_execution.go:43-52`, `app/extensions/apps/om_bootstrap/strategies/packages.py:211-213`) [V] (O10) | Operation steps only: step down, reconfigure, shut down, FCV, the balancer, creating users such as backup's PBM user | In `om_secrets` while the cluster is managed. A new password is a pending generation until a step proves it |
| Administrator | The customer's | Import, administrator route: the check and creating PMM's user | Operation-scoped, one hour at most (D2) |
| keyFile | `__system` | Adding a member; recovering PMM's users after a restore | Designed: installed clusters only, in `om_secrets`; imported clusters hold none (D15). Built: not copied into `om_secrets` (O12) |

- The automation user is never given to the exporter: putting it there would put administrator credentials in every host's exporter.
- The monitoring user gets no right to read users. Reads of users and roles, and user drift, belong to the user-management epic.
- A password a step sets is written ahead to a `pending` secret, never into `params`, a report, a step result or a log (`dev/docs/managed/operation-kinds.md:181-191`) [V].
- Designed: secrets reach a step by reference. What is built differs by step ([§7.4](#74-secrets-by-reference)).

---

## 6. Operations

### 6.1 Kinds

A kind declares the knobs the driver reads instead of carrying kind-specific code (`managed/services/om/operation_kind.go:61-85`) [V]:

| Knob | Meaning |
|---|---|
| `ClusterLess` | The operation has no cluster until it runs (install) or is confirmed (import) |
| `ConfirmsFor` | Whether it waits for confirmation, per trigger (user, schedule, policy) |
| `ConfirmPhrase` | A phrase the server checks at confirmation |
| `CancellableWhileRunning`, `Resumable`, `NonInterruptibleSteps` | What may stop it, and whether a failed one can resume. No code reads `NonInterruptibleSteps` |
| `LockSet` | Resources and modes, from the sealed plan |
| `Steps` | The step catalogue for this operation |
| `CheckSet`, `Subjects` | Facts and blocking rules, and the subjects the facts are read for |
| `RequiresVerify` | A prerequisite outside PMM that must be confirmed before confirmation (the shown command of import) |
| `SealPlan` | Rewrites the sealed plan from facts during checking, to a fixpoint |
| `Deadline` | How long the operation may stay in checking or running. Built: a duration from the operation's creation ([§11.1](#111-deadlines), O18) |
| `Attention` | Which attention reasons block it from running |
| Hooks | `OnVerifyPending`, `OnEnterRunning`, `OnSucceeded`, `OnTerminal` inside a driver transaction; `AfterSucceeded` after the commit, for effects on pmm-agent and the inventory. `AfterSucceeded` is best effort: it runs once, on the leader that saw the success, and a crash before it runs skips it (`operation_kind.go:32-34`, `operation_runner.go:266-269`) [V] (O28) |

The five built kinds:

| Kind | Cluster-less | Confirms | Resumable | Locks | Deadline | Source |
|---|---|---|---|---|---|---|
| `install` | yes | no | yes | each node, exclusive | 30 min | `install_kind.go:48`, `:86-108` [V] |
| `import` | yes | yes | yes | each member, exclusive | 30 min | `import_kind.go:59`, `:112-135` [V] |
| `release` | no | yes | yes | cluster and members, exclusive | 30 min | `release_kind.go:36`, `:73-96` [V] |
| `uninstall` | no | yes, with a phrase | yes | cluster and members, exclusive | 30 min | `uninstall_kind.go:56`, `:125-158` [V] |
| `fix_elevation` | no | no | yes | cluster and members, shared | 30 min | `fix_elevation_kind.go:29`, `:65-80` [V] |

All five exempt themselves from attention reasons. The paths are under `managed/services/om/`.

### 6.2 States

The state machine (`managed/services/om/operation_state.go:27-58`) [V]:

```mermaid
stateDiagram-v2
    [*] --> checking
    [*] --> external: external-writer hold
    checking --> checking: re-check
    checking --> verify_pending
    checking --> awaiting_confirmation
    checking --> queued
    checking --> running
    checking --> failed
    checking --> cancelled
    verify_pending --> awaiting_confirmation
    verify_pending --> checking
    verify_pending --> failed
    verify_pending --> cancelled
    awaiting_confirmation --> running
    awaiting_confirmation --> checking: report stale
    awaiting_confirmation --> queued
    awaiting_confirmation --> cancelled
    queued --> running
    queued --> checking
    queued --> failed
    queued --> cancelled
    running --> cancelling
    running --> succeeded
    running --> failed
    running --> cancelled
    running --> rolled_back
    cancelling --> cancelled
    cancelling --> rolled_back
    cancelling --> failed
    failed --> running: resume, locks held
    failed --> checking: resume, no locks held
    failed --> abandoned
    failed --> cancelled
    external --> cancelled: released
```

| Status | Meaning |
|---|---|
| `checking` | Facts are gathered and the check set runs. A row is created only in `checking` or `external` (`operation_state.go:20-25`) [V] |
| `verify_pending` | An import on the shown-command route waits until PMM verifies the user the operator created |
| `awaiting_confirmation` | The report's digest is stored and the operation waits for a person ([§6.3](#63-check-sets-and-reports)) |
| `queued` | The check passed and the operation waits for a lock or `not_before`. Built: the start gate queues an operation after a lock conflict, but nothing drives a `queued` operation again and nothing reads `not_before` (`operation_startgate.go:104-112`, `operation_runner.go:117-132`) [V] (O17) |
| `running`, `cancelling` | Steps are dispatched. Designed: a cancel runs compensation. Built: Cancel moves a running operation to `cancelling` only when its kind sets `CancellableWhileRunning`, which none of the five does; the driver then waits for the steps in flight and marks it `cancelled`, with no compensation and no cancel sent to the executor (`operation_control.go:74-80`, `operation_running.go:354-393`) [V] |
| `succeeded`, `cancelled`, `rolled_back`, `abandoned` | Final: the driver never claims them again (`:60-65`) [V] |
| `failed` | Not final: it waits for Resume or Abandon, and a resumable operation keeps its locks. Built: a failed running operation keeps its locks whatever its kind declares; the rule that would free a non-resumable kind's locks has no caller (`operation_locks.go:80-92`, `operation_running.go:418-436`) [V]. All five built kinds are resumable |
| `external` | A lock hold of a writer outside the operation model ([§8](#8-locks-and-the-external-writer-seam)) |

### 6.3 Check sets and reports

- A **check set** declares the facts it depends on, each with a maximum age, and a list of blocking rules. A rule sees the member and cluster facts, the subjects' facts, the accepted state, the effective settings, the locks held and named metrics, and passes or names what it blocks and why [V for facts and subject facts, `managed/services/om/import_kind.go:168-196`; I for the rest].
- **Missing or old facts** keep the operation in `checking` and ask for a scan of the subjects; a rule fails closed on a fact it cannot read [V, `managed/services/om/operation_drive.go:65-67`, `:124-137`; `managed/services/om/import_kind.go:186-196`].
- **The report digest** is built by pmm-managed from exactly the declared facts and refuses secret facts [I, [#6501](https://github.com/percona/pmm/pull/6501)]. Only the digest is stored. The import and uninstall reports are rebuilt from the plan and current facts each time they are read (`managed/services/om/operation_drive.go:251-269`, `managed/services/om/import_report.go:28-66`, `managed/services/om/uninstall_report.go:36-70`) [V] (O21).
- **Stale reports.** Confirmation needs the same digest within the age limit; otherwise the operation returns to `checking`, scans again and checks again.
- **The plan is not the report.** A kind's plan lives in `params`, bound to a plan revision; a stale re-check rebuilds the report and leaves the plan alone (`dev/docs/managed/operation-kinds.md:181-191`) [V].

### 6.4 The start gate and confirmation

Every edge into `running` except Resume goes through one gate (`managed/services/om/operation_startgate.go:56-57`) [V]. Resume of a failure that still holds its locks moves it straight to `running`, with no attention gate and no recheck ([§11.2](#112-recovery), O27). The gate:

1. **Opening compare-and-set** on the row version, so a second writer with the same seen version is fenced (`:118-119`).
2. **Acquire the locks** of the kind's lock set ([§8](#8-locks-and-the-external-writer-seam)).
3. **Attention gate:** a reason the kind does not exempt blocks it.
4. **Recheck under the locks:** re-read base state and re-run the blocking rules (`:52-53`).
5. **Enter running**, keeping the locks (`:161`); or reject, return to `checking` and bump the plan revision so a stale confirmation cannot be replayed (`:143-144`), or go to `queued` after a lock conflict (`:172-173`), where it stays (O17).

A confirmation binds the row version, the report digest and the plan revision the operator reviewed (`:29-30`, `:127-131`) [V].

### 6.5 The driver and fencing

- **One loop** in pmm-managed, every 2 seconds, under a lease of 30 seconds (`managed/services/om/operation_runner.go:30-35`) [V]. It runs only on the HA leader: the runner is built with the leader check and its tick returns on any other node (`managed/services/om/service.go:253-256`, `operation_runner.go:120-122`) [V].
- **Each tick** renews the lease, fails operations past their deadline, drives `checking` and `verify_pending` operations one phase each, drives each `running` operation through as many steps as succeed at once, and re-probes the steps in flight of each `cancelling` one until it can mark it `cancelled` (`operation_runner.go:117-132`, `:189-204`, `:242-336`) [V]. It drives no `queued` operation (O17).
- **The epoch** comes from a lease row in PostgreSQL. A renewal by the live holder keeps it; a takeover, or a reacquire after the lease expired, increases it (`managed/models/database.go:1711-1729`) [V]. A step's dispatch row is written, and a running operation is failed, only while the driver's epoch is current, so a deposed leader opens no step and fails nothing (`operation_driver.go:45-73`, `operation_running.go:418-436`, `operation_runner.go:167-170`) [V]. The executor is called after the dispatch row commits, and a re-probe calls it with no epoch check, so a leader deposed in between can still reach PMM Extensions (`operation_running.go:172-186`, `:250-261`) [V]; PMM Extensions refuses only an epoch lower than the highest its run has seen, and only on the shared dispatch ([§7.2](#72-runs-dispatch-receipts-and-epochs)). Recording a step's result, success, cancellation, rollback and the timeout of a `checking` operation check only the row version or the status (`operation_step.go:67-85`, `operation_running.go:333-416`, `operation_drive.go:236-249`) [V] (O19).
- **One effect per step.** A step's row, with its idempotency key and the epoch, is committed before the dispatch. A key is (operation, target kind, target, phase, step, attempt) (`managed/services/om/operation_running.go:39-40`) [V]. A step whose outcome is unknown is probed again under the same key, never sent again as a new attempt (`:159-173`) [V]; a new attempt opens only when a resumed run re-dispatches a step that failed (`:147-148`) [V]. A probe calls the executor again, so the guarantee is at least once with one effect, not a single call (`dev/docs/managed/operation-kinds.md:213-217`) [V].
- **API calls only write rows.** The driver creates the PMM Extensions run, keyed by the operation id [I].

### 6.6 Steps

Step statuses: `planned`, `dispatching`, `running`, `succeeded`, `failed`, `unknown` (`managed/models/database.go:1730-1745`) [V]. A typed result from PMM Extensions (`ok`, `blocked`, `failed`, `timed_out`, `unknown`) maps onto a step status: `ok` succeeds, `failed` and `blocked` fail the step, the inconclusive results become `unknown` for a probe to resolve (`managed/services/om/operation_step.go:54-55`) [V]. A late result for a step that already moved is ignored (`:67-68`) [V]. A step failure fails its operation in the same transaction (`operation_running.go:296-297`) [V].

### 6.7 History and control

`ListOperations`, `GetOperation` (the operation and its steps), `ConfirmOperation`, `CancelOperation`, `ResumeOperation`, `AbandonOperation` (`api/om/v1/om.proto:2209-2263`) [V]. No history call returns the report or the parameters; the operation carries the report's digest (`api/om/v1/om.proto:1695-1725`, `:1813-1819`) [V]. The import and uninstall reports have their own reads, `GetImportReport` and `GetUninstallReport`; a show-a-command import's `createUser` command is read separately and admin-only through `RevealImportCommand`, so it never travels in the viewer report. The control calls carry the row version they act on, so a stale request is refused [I]. Every change of a setting is recorded as a `settings_change` operation [I, [#6500](https://github.com/percona/pmm/pull/6500)].

### 6.8 Extension guide

A later epic adds a kind by following `dev/docs/managed/operation-kinds.md` [V]: register a kind, the driver's seams, check sets and stale reports, the start gate, locks, confirmation and sealed plans, hooks, the contracts the schema does not enforce, step result mapping, fencing, auth, secrets, step guards, and a worked example. The core is done when another epic can, through these extension points, register a kind, take locks, read members and their facts, log in with the right PMM user per domain, register a settings section, a secret purpose, an owned item kind and its accepted state paths, start operations as a user or a policy, and find them in the history [D for the settings sections, secret purposes and path registries].

---

## 7. The step contract between pmm-managed and PMM Extensions

pmm-managed owns clusters, settings, secrets, locks, decisions, and the only status of an operation and of each step. PMM Extensions owns scans, step catalogues, execution and dispatch (D4).

### 7.1 The step contract

Each step declares, before it is dispatched (`app/extensions/apps/shared/om/step_contract.py`) [V]:

| Field | Values | Source |
|---|---|---|
| Privilege | `root` or `none`. A `root` step uses an elevated interpreter only when a capability fact says the host grants it; otherwise the dispatch is refused before it is submitted | `:52-65` |
| Target | `member`, `replica_set` (one authentication domain), `node`, `run` | `:114-130` |
| Result | `ok`, `blocked`, `failed`, `timed_out`, `unknown`, with no status of its own | `:93-111` |
| Behavior | Whether sending it again could change the effect (a non-idempotent step returns already-done when its effect is present); whether a stop is destroy-intent, proven by "mongod is down" alone, or must exit cleanly; whether it is long-running and observed after it starts, and whether it can be cancelled | `:133-164` |

A step checks its precondition on the host just before it acts and waits for its postcondition [D for every kind; the uninstall host steps carry it].

### 7.2 Runs, dispatch receipts and epochs

- **A run** in PMM Extensions is keyed by the operation id (`app/extensions/apps/shared/om/dispatch.py:128-151`) [V].
- **A dispatch receipt** is committed before the executor is called. The `om_record_dispatch` function refuses an epoch lower than the highest one its run has seen, with no row written, and on a repeated idempotency key returns the stored executor token, so the caller sends the same token again rather than a new one (`app/extensions/apps/shared/om/dispatch.py:18-25`; `app/extensions/apps/shared/migrations/versions/2026_11_23_1930-a1b2c3d4e5f6_create_om_run_and_dispatch_receipt.py:147-193`) [V].
- **A repeated key must match** a fingerprint of the catalogue version, the declared privilege and target, the non-secret parameters, and the secret's reference, never its bytes (`:27-30`, `:94-120`) [V].
- **The receipt has no status**: the status lives only in `om_operation_steps`.
- **Built use:** the uninstall host steps go through `dispatch_host_step` (`app/extensions/apps/om_bootstrap/api_routes.py:1318`) [V], and only they carry the epoch to PMM Extensions (`managed/services/om/uninstall_execution.go:96`, `managed/services/om/dbops_client.go:44-67`) [V]. Install keeps its own run and step model; moving it onto the shared contract is [D]. So is the exchange between pmm-managed and PMM Extensions of the kinds, catalogue versions and fact kinds each supports, so that mismatched versions fail clearly [D].

### 7.3 The executor adapter

One boundary to the executor: submit by token (idempotent), observe, cancel, and the workload identity, with no status of its own (`app/extensions/apps/shared/om/executor_adapter.py`) [V, by name]. The executor is Nomad, as on `main`. Executor-specific code stays behind the adapter, so the change of executor in [PMM-15976](../PMM-15976-script-runs/spec.md) replaces one layer.

### 7.4 Secrets by reference

- The extension guide forbids a secret's value in operation parameters, report digests, step results, errors, attention rows, history responses and logs (`dev/docs/managed/operation-kinds.md:238-244`) [V].
- A shared dispatch ([§7.2](#72-runs-dispatch-receipts-and-epochs)) carries a secret's reference, `secret_id`, never its bytes (`app/extensions/apps/shared/om/dispatch.py:27-30`) [V].
- **Designed** [D]: a step receives a one-time token and exchanges it with PMM Extensions for its secret on the host.
- **Built:** the import and release steps receive the automation and administrator credentials through the same mechanism install uses, behind one seam, so that one change replaces it for all of them [I]. A security review item about credential delivery is tracked separately (O16).

---

## 8. Locks and the external-writer seam

**Locks.** A kind locks the cluster, members and nodes it touches, shared or exclusive. The lock set is taken in one transaction, in a fixed sorted order (`managed/models/database.go:1900-1907`) [V]. A trigger on `om_locks` updates the resource row first and then checks the holders, so the check holds at every isolation level; pmm-managed's backup code uses `SERIALIZABLE` [V, `:1856-1872` for the trigger, `managed/services/backup/backup_service.go:93` for the isolation; I for the reason]. An exclusive holder conflicts with every other holder, a shared one only with an exclusive one. A conflict names the holder's operation and mode (`:1866-1868`) [V]. A failed operation that can resume keeps its locks until it is resumed or abandoned. Lock resource kinds are free text (`om_lock_resources.resource_kind`, `:1841-1846`) [V], so a later epic adds one with no migration; the backup design adds `pbm_op:<cluster>` ([backup spec](https://github.com/Percona-Lab/pmm-specs/pull/34) §10.3 and D25), which is not built.

**Why a seam.** A writer outside the operation model, such as a PBM writer that can stop mongod or rewrite PBM's configuration, must take Operations' locks before it acts on a managed cluster. The seam lets it hold them without being an operation. PMM's built-in MongoDB backup and PMM Extensions' backup app are being replaced by the backup epic ([PMM-15383](https://github.com/Percona-Lab/pmm-specs/pull/34)), so this epic does not wire them. The new backup does not use the seam: its kinds are operations and take `pbm_op:<cluster>` through their lock sets ([backup spec](https://github.com/Percona-Lab/pmm-specs/pull/34) §10.3).

**Built** (`managed/services/om/operation_external.go:27-88`) [V]:
- `AcquireExternalHold` records an operation in status `external`, keyed by the writer's job id, and takes its locks. A second call with the same job id reuses the hold and takes only the resources it names that the hold does not have yet; a real conflict raises. A call with a job id already released takes the locks again under the cancelled row (`:44-59`, `:81-83`), so a writer must not reuse a job id.
- `HeartbeatExternalHold` extends the hold's deadline.
- `ReleaseExternalHold` drops the locks and moves the hold to `cancelled`.

**Designed and not built** [D]: an API over these functions for a caller outside pmm-managed; a reaper that frees a hold whose lease passed, and fails closed while a fresh `pbm status` shows a PBM operation running; and a guard that blocks a step stopping mongod while a PBM operation runs. The seam has no caller yet; it remains for writers outside the operation model. Who owns PBM on a managed cluster is O8.

---

## 9. Scans, facts and classification

### 9.1 Profiles

| Profile | Credentials, as designed | Runs for | Source |
|---|---|---|---|
| `monitored` | None, as on `main` | The estate sweep of [the baseline](../PMM-15299-operations-for-mongodb/spec.md), unchanged | `app/extensions/apps/om_inventory/models.py:206` [V] |
| `import_check` | The administrator, or none on the shown-command route | Each import | `:207` [V] |
| `managed` | The monitoring user, from the service's exporter agent | Each managed cluster, on a schedule | `:208` [V] |
| `install_check` | None: host facts only | Each install's target nodes | `:209` [V] |
| `uninstall_check` | None: host facts only | Each uninstall | `:210` [V] |
| `fix_elevation_check` | None: host facts only, so a stopped mongod still reports | Each fix-elevation operation | `models.py:211` at `6f37e74edb` [V] |

As built, no profile uses a credential: the scan payload offers none (`app/extensions/apps/om_inventory/payload/probe.py:25-29`, `app/extensions/apps/om_inventory/models.py:174-176`) [V], and the accepted state reads FCV and the replica set's config version and term from the exporter's metrics (`managed/services/om/scan_scheduler.go:38-42`) [V].

The capability probe of [§10](#10-the-pmm-agent-elevation-gate) runs on every profile except `monitored` (`app/extensions/apps/om_inventory/service.py:133-143`; `:134` at `6f37e74edb`) [V]. Arbiters hold no users, so they get host facts and a `hello` without credentials only.

### 9.2 Scheduling and cadence

- **pmm-managed schedules** a `managed` scan of each managed cluster every 30 seconds, on the leader only, with a subject per member that carries the member's port (`managed/services/om/scan_scheduler.go:30-31`, `managed/services/om/scan_requester.go:198-215`, `managed/services/om/service.go:175-176`) [V]. An operation asks for a scan of its subjects when its facts are missing or old.
- **Facts stay in PMM Extensions**, in one current observation per subject and profile, with the time it was collected and the scan run. An older result never replaces a newer one, and an incomplete one never replaces a complete one [I, [#1839](https://github.com/percona/pmm-extensions/pull/1839)]. pmm-managed reads facts through PMM Extensions' API and keeps no fact table [I].
- **A managed scan does not block the estate sweep:** the conflict check between runs is per profile [I, [#1839](https://github.com/percona/pmm-extensions/pull/1839)]. The sweep drops a service that PMM no longer registers, so a removed member does not linger [I, [#1844](https://github.com/percona/pmm-extensions/pull/1844)].
- **Not built** [D, [PMM-16164](https://perconadev.atlassian.net/browse/PMM-16164)]: at most one managed scan in flight per cluster, a reaper for a run that makes no progress, and a request rate that backs off while scans do not complete. Without them a slow probe makes run rows pile up and observations stop refreshing (O15).

### 9.3 Facts

New facts beyond [the baseline](../PMM-15299-operations-for-mongodb/spec.md)'s [I unless marked]:
- the full replica set configuration with `replicaSetId`, config version and term;
- the systemd units of mongod and pbm-agent (`app/extensions/apps/om_inventory/service.py:130`) [V]: built, `ActiveState`, `SubState`, `UnitFileState` and `LoadState` (`app/extensions/apps/om_inventory/payload/probe.py:116-119`, `app/extensions/apps/om_inventory/scan_facts.py:58-59`) [V]; `Restart=`, `Type` and the stop timeout [D] (O24);
- the owning packages and repository; the install marker; for uninstall, the marker's run id, the owned packages and removal sizes;
- the config file with secrets replaced, the TLS mode, the keyFile path, and `config_sha256` over the non-secret projection;
- the OS user, and what the host lets pmm-agent do ([§10](#10-the-pmm-agent-elevation-gate));
- PBM ([§9.5](#95-pbm-state));
- with the administrator credential, whether it can create users, and the cluster's `authenticationMechanisms` [D];
- cluster facts: FCV, balancer state, sharded cluster id [D].

### 9.4 Classification and control state

- **Every fact has a class** (`app/extensions/apps/shared/om/classification.py:44-58`) [V]: `public` (readable by any caller who may read the host), `sensitive` (stored, admin-only on read) or `secret` (never stored; dropped on the host). A fact with no declared class is treated as secret and dropped, so a new fact is never stored by omission (`:61-78`) [V].
- **Raw command output** is never returned to viewers [I]. A viewer's view of a report is redacted [D].
- **Member control state**, derived from the unit facts as the spike defined it [D]. The states exist (`app/extensions/apps/shared/om/control_state.py:40-55`) [V]; the function that derives them has no caller and maps `Restart=always` and `on-success` to `supervised` and `on-failure` to `shutdown_only` (`:31-37`, `:74-93`) [V], unlike the table below (O24):

| State | What PMM can do on the member |
|---|---|
| `systemd` | pmm-agent can control the unit, whatever its `Restart=` says: stop, start and restart, each ending with a readiness check |
| `shutdown_only` | Stop through MongoDB's `shutdown`, but not start: restart, resync and upgrade are disabled |
| `supervised` | No unit pmm-agent may control, but a supervisor that starts mongod after a clean exit: restart through `shutdown` if host management allows it (D13) |
| `unknown` | Nothing that stops the process |

### 9.5 PBM state

[PMM-16145](https://perconadev.atlassian.net/browse/PMM-16145). This epic reads PBM; it sets nothing up.

- **On the host** [I, [#1858](https://github.com/percona/pmm-extensions/pull/1858)]: each member's pbm-agent package and CLI version, unit state, and the shape of its connection string: where it comes from, its owner and mode, whether it names a database, whether it is on the command line. A unit systemd cannot find, or a Debian package removed with its configuration kept, reads as not installed (`app/extensions/apps/om_inventory/payload/probe.py:1341-1342`, `:1373-1375`) [V]. No credential is read. A reader host runs `pbm version`, `pbm status` and `pbm config` for the cluster, with the connection string in the environment of the `pbm` process only.
- **Parser:** a tolerant read of `pbm version`, `pbm status` and `pbm config` output from PBM 2.6.0 to 2.17.0. The one release difference it encodes is the error channel, which moved from stdout to stderr at 2.9.0 (`app/extensions/apps/shared/om/pbm/parse.py:16-23`) [V]. Output that is not the promised JSON becomes a `bad_output` error, never an exception (`:284-314`) [V]; the scan records a cluster read it cannot use as `unreadable` with a reason (`app/extensions/apps/om_inventory/scan_facts.py:61-65`) [V]. A cluster with no PBM configuration reads `not_configured`, also when `pbm status` refuses to report before any configuration exists, as PBM 2.17.0 does with `get config: ... no documents in result` (`app/extensions/apps/shared/om/pbm/parse.py:64-68`, `:386-391`; `app/extensions/apps/om_inventory/scan_facts.py:156-162`) [V].
- **Classes:** the storage location, the reduced PBM configuration and the connection string's path are sensitive. PBM's raw error text is withheld from the public fact, because a storage error can quote the endpoint or bucket: only a `storage_error` boolean is kept (D23).
- **pmm-managed** reads the cluster's PBM state at most every 5 minutes (`managed/services/om/pbm_summary.go:37`) [V]. A cluster reads `not_installed` whenever every data-bearing member's host facts report no agent, whatever an older read says, since no read is current without an agent; a member that has not reported keeps the read (`:125-130`, `:177-180`) [V]. The time of the last read is kept in the leader's memory, not stored, so a restart or a new leader reads again at once (`managed/services/om/scan_scheduler.go:55-58`, `:139-157`) [V]. `ListClusterPbmSummaries` returns each managed cluster's public posture: state, agent installed and running, versions, storage type, flags (`api/om/v1/om.proto:2330`) [V]. The import report carries PBM advisories: agent missing or inactive, version skew, a connection string that names a database or is on the command line [I].

---

## 10. The pmm-agent elevation gate

Steps that install packages or control mongod need root on the host. Packaged pmm-agent runs as root today; [PMM-12362](https://perconadev.atlassian.net/browse/PMM-12362) moves it off root. A step declares the privilege it needs (D7), and what the host lets pmm-agent do is a scan fact.

### 10.1 Measurement and classes

A shell capability probe measures what pmm-agent can do. The Python payload is not used for it, because the default rules of an application allowlisting daemon stop the payload while shell scripts run (`app/extensions/apps/shared/om/step_contract.py:68-74`) [V]. It reads the effective user first: a pmm-agent running as root controls the host even under `NoNewPrivileges` (`app/extensions/apps/shared/om/capability.py:171-179`) [V].

| Class | Meaning | Manages a member |
|---|---|---|
| `root` | pmm-agent runs as root | yes |
| `sudo_all` | pmm-agent may run any command as root through sudo without a password | yes |
| `sudo_limited` | sudo only for some commands | no |
| `blocked_no_new_privileges` | The unit runs with `NoNewPrivileges`, so nothing elevates | no |
| `none` | No path to root | no |

Only `root` and `sudo_all` manage a member (D20); pmm-managed's gates enforce it, for example install and import through one predicate (`managed/services/om/uninstall_execution.go:54-58`, `managed/services/om/install_kind.go:142-152`, `managed/services/om/import_kind.go:186-196`) [V]. A missing, old or unknown value fails closed (`managed/services/om/elevation.go:33-61`) [V]. The user pmm-agent runs as is a separate fact, restricted to one valid user name, because the UI builds a sudoers line from it [I, [#1855](https://github.com/percona/pmm-extensions/pull/1855)]. The inventory read carries each host's class and user (`api/om/v1/om.proto:547-555`, `:642-647`) [V]; the Nodes view shows the sudoers fix on a host that cannot elevate (`ui/packages/plugins/om/src/NodesPage.tsx:712-724`) [V].

### 10.2 Which operations are gated

| Operation | Gated | Why | Source |
|---|---|---|---|
| Install | yes, each target node | It installs packages and controls mongod | `install_kind.go:142-152` [V] |
| Import | yes, each data-bearing member; arbiters skipped | Later operations must manage the members | `import_kind.go:186-196` [V] |
| Uninstall | yes, reason `cannot_elevate` | It stops mongod and removes packages | `uninstall_kind.go:48` [V] |
| Release | no | Its one step runs `mongosh` as the automation user, with no privilege on the host (D21) | `release_kind.go:94` [V] |
| Fix elevation | it is the check | | [§10.3](#103-the-fix_elevation-operation) |

A blocked install or import stores the reason of the first blocked member (`agent_cannot_elevate`, `agent_sudo_limited`, `agent_no_new_privileges`; `elevation.go:18-24`) [V], but not which member it is (`operation_drive.go:236-249`) [V]. The wizard shows a sudoers drop-in that lets the pmm-agent user run any command as root without a password, the command to install it with the right owner and mode, and a re-check that resumes the operation [I, [#6537](https://github.com/percona/pmm/pull/6537)].

A release step failed on a test cluster whose pmm-agents ran as a non-root user, and passed once they ran as root. The cause is not confirmed; [PMM-16189](https://perconadev.atlassian.net/browse/PMM-16189) tracks it (O2) [I].

### 10.3 The `fix_elevation` operation

A check-only kind that an operator starts on a managed cluster from the Nodes page (`managed/services/om/fix_elevation_kind.go:65-80`, `api/om/v1/om.proto:2363`) [V]. It runs no step. It scans each data member with the `fix_elevation_check` profile, which logs in to nothing, so a member whose mongod is stopped still reports. It succeeds when every member can elevate, or fails, resumable, with the blocking member's reason; the operator applies the fix and resumes. Facts younger than 5 minutes are reused (`fix_elevation_kind.go:32`) [V]. It takes shared locks, so it runs beside other readers. The two pull requests, [#6575](https://github.com/percona/pmm/pull/6575) and [#1867](https://github.com/percona/pmm-extensions/pull/1867), merge together: the profile name must match on both sides.

It is the shared remediation for later day-2 operations (restart, PBM install, service control), which declare the privilege they need and gate on the same fact.

**Known gap** [D, [PMM-16192](https://perconadev.atlassian.net/browse/PMM-16192)]: the dialog names the blocked member from the inventory read, which refreshes on the estate sweep, while the operation blocks on its own fresher scan. For one to three minutes the dialog can show a generic message instead of the member's sudoers fix. The operation will carry the blocked members in its result.

---

## 11. Deadlines and recovery

### 11.1 Deadlines

Each kind declares a deadline, 30 minutes for the five built kinds, and the trigger stores `deadline_at` when it creates the operation (`managed/services/om/operation_kind.go:95-103`, for example `managed/services/om/import_trigger.go:120`) [V]. The first thing each driver tick does is fail every `checking` or `running` operation past its deadline, with error code `operation_timed_out` (`managed/services/om/operation_runner.go:134-176`) [V]:

- a `checking` operation fails like a blocking rule, holding no locks;
- a `running` operation fails like a failed step: it keeps its locks and raises `operation_failed` on its cluster, so it can be resumed or abandoned. Nothing stops a step still in flight (O20).

Because the clock starts at creation, time spent in `verify_pending`, `awaiting_confirmation` or `queued` counts against the deadline, and a confirmation after it passed enters `running` only to fail on the next tick. Resume stamps a new deadline (`managed/services/om/operation_transitions.go:75-81`) [V] (O18).

**Not covered** [D] (O13, O17): an operation in `verify_pending`, `awaiting_confirmation` or `queued` is not reaped (`operation_runner.go:138`) [V]. The import's administrator secret carries an expiry of one hour, but nothing cancels the import or deletes the secret when it passes (D2).

### 11.2 Recovery

A `failed` operation is not final. **Resume** chooses by the locks the operation holds (`managed/services/om/operation_transitions.go:56-67`) [V]. A failure that holds none, because it failed before the start gate, goes back to `checking` with a fresh scan requested; the time of that request is stored, so the driver judges a member only on a reading taken after it (`managed/models/database.go:1976-1980`, `operation_transitions.go:85-93`) [V]. A failure that holds its locks, because it failed while running, goes straight back to `running`, with no attention gate and no recheck under the locks (O27). Either way, Resume clears the stored failure reason, so the operation shows one only if it fails again (`managed/services/om/operation_transitions.go:82-93`) [V]. Resume does not compare the operation's kind version with the running code, although the API says it refuses a different one (`managed/services/om/operation_transitions.go:51-100`, `api/om/v1/om.proto:1707`) [V] (O22). **Abandon** releases the locks at once and clears `operation_failed` when no other failed operation holds the cluster (`managed/services/om/operation_transitions.go:102-131`) [V] (O20); an abandoned import frees its seed for a new import [I]. Both are admin calls that carry the row version.

The import and release dialogs offer Resume and Abandon on a failed operation; Abandon asks twice [I, [#6528](https://github.com/percona/pmm/pull/6528)]. A list of failed operations on the Automations page is [D].

### 11.3 PMM Extensions task liveness

An operation's step is a PMM Extensions task, so a task that never reaches a final state wedges the operation until its deadline.

- **A finished task behind a log-capture hold** stayed `RUNNING` when Nomad never marked its finished step dead. A sweep now finalizes such a task from its steps' own outcomes once they have all finished and the allocation has been quiet for `TASKS.CAPTURE_HOLD_STALL_TIMEOUT_SECONDS`, 300 by default (`app/tasks/execution/executors/nomad/models.py:2439-2480` and `app/tasks/config.py:239` at `0c325c559d`) [V], [PMM-16076](https://perconadev.atlassian.net/browse/PMM-16076). It is Nomad executor code, which [PMM-15976](../PMM-15976-script-runs/spec.md) removes.
- **An active task row that never ends** blocks every identical dispatch with a 409, and nothing reaps it [I]. The defect is on `main`; [PMM-16163](https://perconadev.atlassian.net/browse/PMM-16163) adds a reaper with an age bound (O15).

---

## 12. Projects and settings

### 12.1 Projects

The epic first left projects out (epic decision 6). On 2026-11-30 that was reversed: projects are in this epic (D6).

- **A project groups clusters for configuration**, and later MongoDB users. It is not an access boundary: access per project is a later epic.
- **Built** [V]: `om_projects` with a seeded Default project and unique live names (`managed/models/database.go:1926-1941`); the Default project cannot be deleted (`managed/models/om_project_helpers.go:134-151`). Every cluster belongs to exactly one project; existing rows were backfilled to Default (`:1942-1948`). One function creates clusters and defaults a blank project to Default; an unknown or removed project is refused [I, [#6506](https://github.com/percona/pmm/pull/6506)].
- **A project can be deleted only when it has no live cluster.** A released cluster keeps its `project_id` and is designed not to hold the project open. Built: the count is of rows that are not tombstoned, so a released imported cluster does not hold it, and a released installed cluster, which stays `monitored`, does (`managed/models/om_project_helpers.go:70-79`, `managed/services/om/release_hooks.go:63-73`) [V].
- **API:** `ListProjects`, `GetProject`, `CreateProject`, `UpdateProject` (rename), `DeleteProject` (`api/om/v1/om.proto:2158-2200`) [V]; each project carries its live cluster count.
- **Install and import** take a `project_id`. The topology `Cluster` and `InventoryService` carry the owning cluster's project, empty for a monitored cluster (`api/om/v1/om.proto:211-213`, `:531-541`) [V], [PMM-16147](https://perconadev.atlassian.net/browse/PMM-16147).
- **Not built:** moving a cluster between projects. The design makes it an operation, refused while the cluster is locked, that records which inherited settings change [D]. Whether it is needed at all is a product question (O1).

### 12.2 Settings

- **A registry in code** declares each key: type, default, the scopes it may be set at (global, project, cluster), whether it is secret (`managed/models/om_settings_registry.go:46-59`) [V]. Unknown keys and invalid values are refused.
- **Effective value:** the cluster's, else the project's, else the global one, else the default, consulting a scope only where the key allows it [I, [#6506](https://github.com/percona/pmm/pull/6506)].
- **Secret keys** are stored in `om_secrets`; a read says only whether a value is set, and a key reads as set only while its secret is stored. Writing a secret key deletes its earlier secret at that scope, every generation, unless an operation holds it, and deleting a project deletes its setting secrets, so no superseded value stays stored. `UpdateSettings` marks its values sensitive, so logs do not print them [I, [#6629](https://github.com/percona/pmm/pull/6629)].
- **An operation copies** the effective values its kind declares into its parameters when it starts, so a change during the operation does not retarget it [D].
- **No product keys** are registered: later epics add backup, maintenance and rolling-operation sections [V: no registration outside tests].
- **Values enacted on hosts** [D] (D19): a key marked `converges_onto_hosts` cannot be written by `UpdateSettings` or `DeleteSettingOverride`; it changes only through its operation. This epic registers no such key; the marker and the refusal are the contract for the first epic that does.
- **API:** `GetSettings`, `UpdateSettings`, `DeleteSettingOverride`, each with an optional cluster or project (`api/om/v1/om.proto:2128-2149`) [V].

---

## 13. The UI

Backend first: the UI is what is needed to use and test the epic by hand. All of it is in the `om` plugin of percona/pmm (`ui/packages/plugins/om/`), under the Operations menu, marked Preview [V, `ui/apps/pmm/src/contexts/navigation/navigation.utils.tsx:384-401`].

| Where | What | Ticket | Built |
|---|---|---|---|
| Install MongoDB | Installs a managed cluster; a project picker | [PMM-15957](https://perconadev.atlassian.net/browse/PMM-15957), [PMM-16024](https://perconadev.atlassian.net/browse/PMM-16024) | [V] |
| Install MongoDB node picker | Every candidate node with a status (Ready, Blocked, Not a target) and the reason | [PMM-16156](https://perconadev.atlassian.net/browse/PMM-16156) | [D] |
| Nodes, row menu | "Import \<replica set\>" on a monitored replica set, "Stop managing \<cluster\>", "Uninstall \<cluster\>", "Fix agent elevation \<cluster\>", with "Resume" when an operation holds the cluster (`ui/packages/plugins/om/src/NodesPage.tsx:1239`, `:1271`, `:1298`, `:1318`) [V] | [PMM-16018](https://perconadev.atlassian.net/browse/PMM-16018), [PMM-16005](https://perconadev.atlassian.net/browse/PMM-16005), [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079) | [V] |
| Nodes | A managed node reads Managed; a host whose pmm-agent cannot elevate shows the sudoers fix | [PMM-16005](https://perconadev.atlassian.net/browse/PMM-16005), [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079) | [I] |
| Import wizard | Credentials or the shown command, members, checks with the elevation fix and a re-check, then Confirm or Cancel; Resume and Abandon on failure | [PMM-16018](https://perconadev.atlassian.net/browse/PMM-16018), [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079), [PMM-16142](https://perconadev.atlassian.net/browse/PMM-16142) | [I] |
| Release dialog | What will be removed, then Confirm; Resume and Abandon on failure | [PMM-16018](https://perconadev.atlassian.net/browse/PMM-16018), [PMM-16142](https://perconadev.atlassian.net/browse/PMM-16142) | [I] |
| Uninstall dialog | The readiness report, what will be deleted and that there is no backup, the typed phrase; progress per member and step | [PMM-16005](https://perconadev.atlassian.net/browse/PMM-16005) | [I] |
| Fix elevation dialog | Each blocked member's sudoers fix and a re-check | [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079), [PMM-16192](https://perconadev.atlassian.net/browse/PMM-16192) | [I] |
| Fleet > Clusters and Services | A Backup column with a state per managed cluster, filterable and sortable; "Not managed" on a monitored one | [PMM-16145](https://perconadev.atlassian.net/browse/PMM-16145) | [I] |
| Fleet > Clusters | A project filter ("All projects" by default); the import action reads "Start managing" | [PMM-16156](https://perconadev.atlassian.net/browse/PMM-16156) | [D] |
| Fleet > Clusters | A Management column with attention reasons, and capabilities per member | none | [D] |
| Projects | List, create, rename and delete projects (`ui/packages/plugins/om/src/ProjectsPage.tsx:66-130`) [V] | [PMM-16024](https://perconadev.atlassian.net/browse/PMM-16024) | [V] |
| Automations | Install and uninstall runs, operation progress | [PMM-15957](https://perconadev.atlassian.net/browse/PMM-15957), [PMM-16005](https://perconadev.atlassian.net/browse/PMM-16005) | [I] |

Import starts from the node menu, not the Clusters view, for the first delivery (D16). The settings registry of [§12.2](#122-settings) has no form: it is API only. The Settings page of [the baseline](../PMM-15299-operations-for-mongodb/spec.md) still edits the scan configuration (`ui/packages/plugins/om/src/SettingsPage.tsx:43-60`) [V].

---

## 14. The API

All new calls are on `om.v1.OmService`, REST under `/v1/om` (`api/om/v1/om.proto:2128-2363`) [V]:

| Area | Calls |
|---|---|
| Install | `TriggerHostBootstrap` creates an install operation and returns its id; gains `project_id` |
| Import | `TriggerImport` (`POST /v1/om/clusters:import`), `GetImportReport` |
| Release | `TriggerRelease` (`POST /v1/om/clusters/{cluster_id}:release`) |
| Uninstall | `TriggerUninstall` (`POST /v1/om/clusters/{cluster_id}:uninstall`), `GetUninstallReport`, `ConfirmUninstallLivePlan` |
| Fix elevation | `TriggerElevationFix` (`POST /v1/om/clusters/{cluster_id}:fixElevation`) |
| Operations | `ListOperations`, `GetOperation`, `ConfirmOperation`, `CancelOperation`, `ResumeOperation`, `AbandonOperation` |
| PBM | `ListClusterPbmSummaries` (`GET /v1/om/clusters/pbmSummaries`) |
| Settings | `GetSettings`, `UpdateSettings`, `DeleteSettingOverride` |
| Projects | `ListProjects`, `GetProject`, `CreateProject`, `UpdateProject`, `DeleteProject` |
| Reads | The topology `Cluster` gains `om_cluster_id` and `project_id`; `InventoryService` gains the owning cluster's id, origin, kind, status and project; `InventoryHost` gains `agent_elevation` and the agent user |

**Designed and not built** [D]: `ListClusters` and `GetCluster` with the accepted state, attention reasons, capabilities and member control state; `StartSync`. Until they exist, the topology and inventory reads carry what the UI needs.

**Access.** The design makes every mutation admin-only and every read viewer, except `RevealImportCommand`, a read made admin-only because it returns a generated credential (`managed/services/grafana/auth_server.go:93`) [V]. As built, the existing viewer prefixes for `/om.` and `/v1/om` stay, and the HTTP method rules make each mutation's REST path admin-only (`managed/services/grafana/auth_server.go:73`, `:144`, `:188-214`) [V]; `RevealImportCommand` is a colon verb, so its POST path is admin by the same rules. A test enumerates every mutating Operations call and fails if one does not resolve to admin, so a new mutation cannot be added as viewer by omission; reads follow the resolver's own rules, and `TriggerTopologyCollection` is a deliberate viewer (`managed/services/grafana/auth_server_test.go:87-113`) [V]. Operations for MongoDB is a dev preview, so these calls can change in one step, with no transition.

---

## 15. HA and upgrade

**PMM HA.** Operations does not run on PMM HA: PMM Extensions runs only next to one PMM Server, and each PMM Server has its own single-node Nomad [I]. The core follows HA rules from the start:
- all state in PostgreSQL, except that a pending `AfterSucceeded` effect lives only in the leader's memory (O28); timers as stored timestamps; settings read from the database;
- API calls only write rows ([§6.5](#65-the-driver-and-fencing));
- one driver and one scan scheduler, on the leader (`managed/services/om/service.go:175-176`, `:253-256`) [V];
- the epoch from a lease row in PostgreSQL, checked by pmm-managed when it writes a dispatch row and when it fails a running operation, and by PMM Extensions on a shared dispatch; the executor call and a re-probe check no epoch, and the other driver writes check only the row version or the status ([§6.5](#65-the-driver-and-fencing), [§7.2](#72-runs-dispatch-receipts-and-epochs)) [V] (O19);
- locks from constraints and a trigger ([§8](#8-locks-and-the-external-writer-seam)) [V].

A test with two drivers on one database proves the epoch fence on the dispatch row [I, [#6501](https://github.com/percona/pmm/pull/6501)]. **Designed and not built** [D], with no ticket: on the HA chart, with a stub in place of PMM Extensions if needed, kill the leader before a dispatch, after it, after its effect and before its result is stored, and check that the new leader resumes under a higher epoch, that the old leader's dispatches are refused, that no step takes effect twice and that locks hold; check that every replica has the same encryption key, so a secret written on one can be read on the leader. Running Operations on PMM HA needs PMM Extensions on Kubernetes and an executor that survives a failover, both outside this epic (O6).

Mutations on a follower only write rows, and the leader's driver acts on them [D: not tested on a follower].

**The Operations switch** of [the baseline](../PMM-15299-operations-for-mongodb/spec.md) stops the stepper, but not the driver or the managed-scan scheduler: both start with pmm-managed and never read it (`managed/services/om/service.go:166-187`, `:215-269`, `managed/services/om/stepper.go:77`) [V] (O23).

**Upgrade.** Migrations 132 to 142 are additive. The epic merges into `main` as one piece, so no release carries part of it. Installs made before this epic stay monitored, with no record, until O3 is answered. An operation in flight across an upgrade keeps its kind version, which nothing compares yet, and a driver that does not know an operation's kind skips it (O22). Two items move between the install run and the records: install still writes the automation credential into its run's secret table and copies it into `om_secrets` on success (`managed/models/database.go:1919-1925`, `managed/services/om/install_hooks.go:109-138`) [V]; the design stops writing the run's secret table once `om_secrets` holds everything [D].

---

## 16. Tests

Each pull request carries unit tests for its own code, run against a real PostgreSQL where it touches the schema, and records what was verified by hand on a dev stack [I]. The end-to-end tests below are the bar before the epic merges into `main`.

| # | Case | Bar | State |
|---|---|---|---|
| T1 | Install a replica set as managed | Record created when the check passes; members recorded, then linked by the stepper; accepted state 1 once scans and metrics are in; automation user in `om_secrets`; status managed | Unit and by hand [I] |
| T2 | Install with a target node whose pmm-agent cannot elevate | Blocked with the reason; nothing installed | Unit [I] |
| T3 | Import, administrator route, on a replica set with an arbiter, including one PMM does not monitor | Every member recorded; arbiter flagged; automation user created; administrator secret gone | Unit and by hand [I] |
| T4 | Import, shown-command route | Waits in `verify_pending`; confirms only after the user logs in | Unit and by hand [I] |
| T5 | Import with a member whose pmm-agent cannot elevate | Blocked with the first blocked member's reason; fix applied; re-check passes | Unit and by hand [I] |
| T6 | Release, then import again | Automation user dropped; cluster monitored; re-import clean | By hand [I] |
| T7 | Uninstall, then install again on the same hosts | Every owned item removed; hosts installable at once | By hand [I] |
| T8 | Uninstall with a host whose marker is gone or changed | Refused; nothing changes on any host | Unit [I] |
| T9 | An operation past its deadline in `checking` and in `running` | `failed`, `operation_timed_out`; running keeps its locks | Unit and by hand [I] |
| T10 | Resume and Abandon of a failed import | Resume of a failed check re-enters checking with a fresh scan, of a failed step re-enters running; Abandon frees the seed | By hand [I] |
| T11 | Two drivers on one database | The deposed driver changes nothing and dispatches nothing | Unit for the dispatch row [I]; the executor call and the other writes [D] (O19) |
| T12 | A stale confirmation, after a re-check changed the plan | Refused; the operation returns to checking | Unit [I] |
| T13 | PBM read on a managed cluster | No storage location, configuration, connection string or credential in any viewer read | Unit and by hand [I] |
| T14 | Every mutating Operations call resolves to admin | The test fails on a mutation that is not admin | Built for mutations; reads follow the resolver's rules [V, `managed/services/grafana/auth_server_test.go:87-113`] |
| T15 | Crash points on the HA chart: before dispatch, after dispatch, after effect, before result | New leader resumes; each step takes effect once, even when sent again; locks hold | [D] |
| T16 | A managed scan that never finishes | At most one in flight per cluster; the run reaches a final state; requests back off | [D], [PMM-16164](https://perconadev.atlassian.net/browse/PMM-16164) |
| T17 | An orphaned active task row | Reaped within the bound; an identical dispatch succeeds | [D], [PMM-16163](https://perconadev.atlassian.net/browse/PMM-16163) |
| T18 | Drift on a managed member, then Sync from cluster | An attention row per difference; Sync writes a new accepted state | [D] |
| T19 | End to end in percona/pmm-qa: install, import, release, uninstall, fix elevation, projects | Each flow through the UI on a Feature Build | [D]; no pull request |

---

## 17. Built and designed: where they differ

| Area | Earlier design | Built | This spec follows | Why |
|---|---|---|---|---|
| Projects | None in this epic; one table and two columns later | Full projects, a Default project, settings per project ([§12](#12-projects-and-settings)) | Built | Reversed on 2026-11-30 (D6) |
| Import credential | The administrator entered once | Two routes: administrator, or a shown command PMM verifies ([§4.2](#42-import)) | Built | No administrator credential has to be handed to PMM (D17) |
| Verification before confirmation | Checks only | A `verify_pending` status for the shown command | Built | A verification is a re-runnable check, not a step (D18) |
| Elevation | Each step declares its privilege; a dispatch is refused if the host does not grant it | A gate on install, import and uninstall, and the `fix_elevation` kind ([§10](#10-the-pmm-agent-elevation-gate)); a declared privilege only on the uninstall host steps, which use the shared dispatch | Both: the gates as built, a privilege on every step as designed | A non-root pmm-agent is found before an operation, not by a failed step (D20, D21) |
| Elevation on release | None | Added and then withdrawn | Built: no gate | Release needs no root (D21) |
| Leader epoch | The Raft term, or a lease in PostgreSQL | A lease in PostgreSQL | Built | It works with or without PMM HA, and a test can run two drivers on one database |
| Epoch checks | Every driver write and every dispatch | The dispatch row and the failing of a running operation; not the executor call after the row commits, nor a re-probe; PMM Extensions checks it on the shared dispatch only | Design | A deposed leader must change nothing (O19) |
| Post-commit effects | All state in PostgreSQL | `AfterSucceeded` runs once from the leader's memory; a crash skips it | Open | O28 |
| Queued operations | Wait for a lock or `not_before`, then run | Nothing drives `queued` or reads `not_before`; Cancel is the only way out | Design | A lock conflict must not park an operation for good (O17) |
| Deadline | Time spent in checking or running | Stamped at creation, so it counts `verify_pending`, `awaiting_confirmation` and `queued`; only `checking` and `running` are swept | Design | O18 |
| Resume | Through the start gate, like every edge into `running` | Straight to `running` when the failure holds its locks: no attention gate, no recheck | Open | O27 |
| Cancel while running | Compensation per kind; non-interruptible steps run to their end | Waits for the steps in flight, then `cancelled`; no compensation, no cancel to the executor; no built kind allows it | Design | A cancel must stop or undo what the steps started |
| Abandon | Releases the locks of a failed operation | Releases them at once, with a step possibly in flight; an abandoned uninstall tombstones the cluster even where a member runs | Open | O20 |
| Report | Stored with the operation; `GetOperation` returns it | Only the digest is stored; the import and uninstall reports are rebuilt from the plan and current facts; `GetOperation` returns none | Open | O21 |
| Kind version | A resume refuses a different kind version | Recorded, never compared; kinds are registered by name | Design | O22 |
| Operations switch | Off stops scheduled collection and the stepper ([the baseline](../PMM-15299-operations-for-mongodb/spec.md)) | The driver and the managed-scan scheduler run whatever it says | Open | O23 |
| Access | Admin by default | Viewer prefixes stay; the HTTP method rules make each mutation's REST path admin; the default-deny test covers the settings calls only | Built for the rules; design for a test over every call | A new mutation must not become a viewer call by omission |
| Import members | Resolved from MongoDB's replica set configuration; hosts matched to PMM nodes; never matched by labels | PMM inventory labels, plus arbiters from metrics; a new member id and a member `_id` from the inventory order, or both from the record a re-import reuses, no `replicaSetId`. The configuration path runs only for a plan with no members, which the trigger never seals | Design | Labels are free text and can disagree with MongoDB (O9) |
| Import blocking rules | Members resolved, hosts matched, create-user rights, mechanism, health, other PMM's users | A seed configuration that does not parse, elevation | Design | Each missing rule is a way to start an import that fails later (O11) |
| Import connection | Auth source, mechanism and TLS used by the step | Stored; the step uses none of them | Design | O7 |
| Scan credentials | Per profile ([§9.1](#91-profiles)) | None in any profile | Design | Facts that need a login, such as create-user rights, have no other source |
| Unit facts and control state | `Restart=`, `Type`, stop timeout; control state as in [§9.4](#94-classification-and-control-state) | The four state properties only; a derivation with no caller and another mapping | Design | O24 |
| Accepted state | Written when a cluster becomes managed, from what PMM accepted | Written later by the scan scheduler, for every managed cluster from install's parameters, with `systemd` and packages; arbiters left out | Design | An imported cluster keeps its own unit and packages (D1, O25) |
| Owned items | Recorded `planned` before a step creates them | The automation user recorded `present` after success | Design | A partial failure must leave a record of what a step may have created |
| Project deletion | A released cluster does not hold its project | A released installed cluster, `monitored`, does | Design | Release hands the cluster back, and its project should be free |
| Automation user | A name that carries the PMM server id; `clusterAdmin` and `userAdminAnyDatabase` | `pmm_automation`; `root` | Open | O10 |
| keyFile of an installed cluster | Kept in `om_secrets` | Not copied | Design | Adding a member and recovering after a restore need it (O12) |
| Administrator secret | Import cancelled and the secret deleted after one hour | Expiry stored, not enforced | Design | The secret must not outlive its purpose (O13) |
| Uninstall order | Primary last, re-read at step time | Plan order | Design | Stopping the primary first forces elections during the teardown (O14) |
| Secrets to steps | A one-time token exchanged for the secret | A reference in the shared dispatch; import and release get credentials through install's mechanism | Design | O16 |
| Release | Revert or keep recorded changes; drop every automation item; prove the user gone by a failed login | Drops the automation user; settles items and secrets | Design | Later epics add items to release |
| Lock seam | An API, a heartbeat, a reaper, a guard on mongod stops | In-process functions, no caller | Design | For writers outside the operation model; the backup epic's kinds take their own lock instead ([§8](#8-locks-and-the-external-writer-seam)) |
| Install records | `om_secrets` only | The run's secret table, copied to `om_secrets` | Design, after a transition | One store for secrets |
| Cluster reads | `ListClusters`, `GetCluster` | Fields on the topology and inventory reads | Both: built reads now, the calls with drift | The UI needs no more until drift lands |

---

## 18. Decisions

Epic decisions 1 to 11 are the "Decided" list of the epic. Epic questions are the epic's D-numbered questions. The import design note and the change-set note are among the unpublished notes of [§2](#2-sources). Where a later row or an open point changes a decision, the decision's record says which one holds.

| # | Decision | Record |
|---|---|---|
| D1 | **Adopt in place.** Import keeps the customer's systemd unit, packages and config file and operates them through pmm-agent. A member PMM cannot fully operate is imported with the affected operations disabled and the reason shown. Import restarts nothing | Epic decision 1, decided. The partial-import clause does not apply to elevation: D20 refuses the import instead |
| D2 | **One automation user, used only inside steps.** The administrator credential is kept only until the import ends, one hour at most. Scans use the monitoring user. Install creates the same user | Epic decision 2 and epic question D9, decided. The one-hour bound is not enforced yet (O13); as built, scans use no credential ([§17](#17-built-and-designed-where-they-differ)) |
| D3 | **Accepted state plus operations, no reconciler.** PMM changes a cluster only through operations a user starts and confirms; drift is reported, and Sync or a later Revert acts on it | Epic decision 3, decided |
| D4 | **Keep the split.** pmm-managed owns clusters, settings, secrets, locks, decisions and the only status of operations and steps. PMM Extensions owns scans, step catalogues, execution and dispatch | Epic decision 4, decided |
| D5 | **Install creates a managed cluster.** No monitored-only install now; origin and status already allow one later with no model change | Epic decision 5, decided |
| D6 | **Projects are in this epic.** A cluster belongs to one project; a Default project always exists; settings resolve cluster, then project, then global | Supersedes epic decision 6 ("No projects yet"), 2026-11-30. Product semantics open in [PMM-16023](https://perconadev.atlassian.net/browse/PMM-16023) (O1) |
| D7 | **Not tied to root.** Each step declares the privilege it needs; what a host lets pmm-agent do is a scan fact | Epic decision 7, decided |
| D8 | **Facts come from scans; steps carry guards.** Checks, reports, capabilities and drift read scan facts; a step checks its precondition on the host and waits for its postcondition | Epic decision 8, decided. The decision stands; step guards are built only on the uninstall host steps ([§7.1](#71-the-step-contract)) |
| D9 | **Release removes what PMM created to manage the cluster.** Every item PMM creates, adopts or changes is recorded with its ownership, purpose and release policy | Epic decision 9, decided. As built, an item is recorded when its operation succeeds, not before its step ([§17](#17-built-and-designed-where-they-differ)) |
| D10 | **Check, then confirm.** Import, sync, release and uninstall wait until a person confirms the report they were shown; install and fix elevation do not. Uninstall also needs a typed phrase | Epic decision 10, decided; the phrase added with [PMM-16004](https://perconadev.atlassian.net/browse/PMM-16004). As built, only the report's digest is stored ([§6.3](#63-check-sets-and-reports), O21) |
| D11 | **Scope.** Replica sets first, then sharded clusters; release; drift and sync; uninstall of installed clusters | Epic decision 11, decided |
| D12 | **Roles.** The automation user gets `clusterAdmin` and `userAdminAnyDatabase`, documented as equivalent to root; later epics grant it what they need through a step. The monitoring user keeps `clusterMonitor` and `read` on `local`, and gets no right to read users | Epic question D6, resolved by the spike [PMM-15896](https://perconadev.atlassian.net/browse/PMM-15896). O10 reopened the automation user's roles and holds them until it is answered; the built role is `root` |
| D13 | **Restart without a controllable unit** goes through MongoDB's `shutdown` only when a supervisor restarts mongod (`supervised`); the policy belongs to host management | Epic question D7, resolved by the spike |
| D14 | **Users on each shard** are created at import with the administrator, or as `__system` with the keyFile as a bootstrap step only, never for routine work | Epic question D8, resolved by the spike; sharded import not built |
| D15 | **No keyFile is read at import.** Adding a member and recovering PMM's users after a restore are disabled, with the reason, on imported clusters until a secure way to deposit a keyFile exists. An installed cluster keeps its keyFile | Epic question D14, resolved 2026-11-23 (deferred). Installed-cluster custody not built (O12) |
| D16 | **Import starts from the node menu**; a Clusters-view action ("Start managing") comes later | Import design note, revised 2026-11-30; the later action is [PMM-16156](https://perconadev.atlassian.net/browse/PMM-16156) |
| D17 | **Two credential routes for import:** an administrator credential, or a `createUser` command PMM shows and then verifies. Both end with the same automation user | Import design note, revised 2026-11-30, built |
| D18 | **Verification before confirmation is a check, not a step.** The shown-command loop re-runs checks in `verify_pending`; only actions after confirmation are steps | Import design note, revised 2026-11-30, built |
| D19 | **No change-set machinery in this epic.** A settings-registry marker, `converges_onto_hosts`, closes the direct write path for values enacted on hosts; the contracts for batches are in the extension guide | Change-set note, 2026-11-19. Contracts written; the marker not built |
| D20 | **Only `root` and `sudo_all` manage a member.** `sudo_limited`, `NoNewPrivileges` and `none` are blocked; a missing or unknown value fails closed | [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079), following the full-sudo model of [PMM-15843](https://perconadev.atlassian.net/browse/PMM-15843); built in pmm-managed's gates, for example install and import (`managed/services/om/install_kind.go:142-152`, `managed/services/om/import_kind.go:186-196`) |
| D21 | **Release is not gated on elevation**; a standalone `fix_elevation` operation is the remediation for managed clusters | [PMM-16079](https://perconadev.atlassian.net/browse/PMM-16079), 2026-12-15, reversing an earlier release gate; built |
| D22 | **A per-kind deadline is enforced**, 30 minutes for the built kinds; a failed operation waits for Resume or Abandon and is never final on its own | [PMM-16130](https://perconadev.atlassian.net/browse/PMM-16130), built. When the deadline starts, and which states it covers: O18 |
| D23 | **PBM state reaches viewers only as public posture:** state, versions, storage type, flags. The storage location, configuration, connection string and raw error text never do | [PMM-16145](https://perconadev.atlassian.net/browse/PMM-16145), built |

---

## 19. Open points

| # | Question | Answer |
|---|---|---|
| O1 | Projects, product semantics ([PMM-16023](https://perconadev.atlassian.net/browse/PMM-16023)): is "project" the right term; which settings take which scopes; can a cluster move between projects, and what happens to its settings and backups; which clusters can belong to one; how a project is deleted; what a project will own later | Open. Already decided: full project support, a visible UI, an import that is project-aware, scopes per setting |
| O2 | Elevation on managed-cluster operations. Release needs none (D21). Does every later kind that drives pmm-agent read the managed scan's elevation fact in its check set, with what maximum age? And why did a release step fail under a non-root pmm-agent ([PMM-16189](https://perconadev.atlassian.net/browse/PMM-16189))? | Open. Proposal: each kind that declares a `root` step adds the elevation rule of install and import, reading the managed fact within two or three scan intervals and scanning on demand when it is missing |
| O3 | Migrate install runs made before this epic into records? | Open (epic question D2). Proposal: yes, with origin installed and status monitored, matched by the marker on each host, never by labels |
| O4 | Uninstall: what it deletes, and in which order | Open (epic question D3): what is built does not answer it. Built: packages, the data directory, config, keyFile, logs and marker, no backup first. Order: O14 |
| O5 | Import of MongoDB Enterprise | Open (epic question D4). Proposal: allow it, with capabilities limited to what PMM can do on Enterprise packages |
| O6 | When must Operations support PMM HA? | Open (epic question D5). The core follows HA rules ([§15](#15-ha-and-upgrade)), except the epoch checks of O19 and the post-commit effects of O28 |
| O7 | Which connection security does import support? | Open (epic question D12). Proposal: SCRAM with optional TLS, the CA and client certificate stored as secrets; x.509 membership, LDAP and Kerberos later and reported as not supported. The import parameters already carry TLS references [I]; the import step does not use them, nor the auth source and mechanism, yet ([§17](#17-built-and-designed-where-they-differ)) |
| O8 | Who owns PBM on a managed cluster? | Open (epic question D13). Proposal: Operations, once its backup exists. The backup design answers it with kinds that are operations and take their own `pbm_op` lock ([backup spec](https://github.com/Percona-Lab/pmm-specs/pull/34) §8.1, §10.3). The seam of [§8](#8-locks-and-the-external-writer-seam) stays for a writer outside the operation model and has no caller. Belongs with [the backup epic](https://github.com/Percona-Lab/pmm-specs/pull/34) |
| O9 | Import members from PMM's inventory labels, as built, or from MongoDB's replica set configuration, as designed? | Open. This spec follows the design. The built path cannot see a member PMM does not monitor except an arbiter, and trusts labels. It records neither MongoDB's member `_id` nor its `replicaSetId`, and the confirmation binds the plan from labels, not MongoDB's configuration |
| O10 | The automation user: a fixed name `pmm_automation` with `root`, as built, or a name that carries the PMM server id with `clusterAdmin` and `userAdminAnyDatabase`, as designed? | Open. A fixed name cannot tell a second PMM's user from this one's; the design's roles are as strong as root but name what each later epic needs |
| O11 | The import blocking rules the design lists and the code does not have | Open: to be built under [PMM-16016](https://perconadev.atlassian.net/browse/PMM-16016) or a follow-up |
| O12 | The keyFile of an installed cluster is not kept in `om_secrets` | Open: no ticket. Needed before add-member or recovery after a restore |
| O13 | An import's administrator secret outlives its one-hour expiry; operations in `verify_pending` or `awaiting_confirmation` are not reaped | Open: under [PMM-16016](https://perconadev.atlassian.net/browse/PMM-16016) and [PMM-16130](https://perconadev.atlassian.net/browse/PMM-16130) |
| O14 | Uninstall stops members in plan order, not primary last | Open: under [PMM-16004](https://perconadev.atlassian.net/browse/PMM-16004) |
| O15 | Managed scans and the task queue: single flight, a stale-run reaper and back-off for managed scans; a reaper for orphaned active task rows | Open: [PMM-16164](https://perconadev.atlassian.net/browse/PMM-16164), [PMM-16163](https://perconadev.atlassian.net/browse/PMM-16163) |
| O16 | Delivery of secrets to steps by reference, exchanged on the host | Open: under [PMM-15959](https://perconadev.atlassian.net/browse/PMM-15959). A security review item about credential delivery is tracked separately |
| O17 | A lock conflict leaves an operation in `queued`, where nothing drives it again, `not_before` is not read and the deadline sweep does not look ([§6.2](#62-states)) | Open: no ticket. The backup design needs the same ([backup spec](https://github.com/Percona-Lab/pmm-specs/pull/34) P16) |
| O18 | When does a kind's deadline start, and which states does it cover? Built: it starts at creation, counts `verify_pending`, `awaiting_confirmation` and `queued`, and only `checking` and `running` are swept ([§11.1](#111-deadlines)) | Open: no ticket; the deadline is [PMM-16130](https://perconadev.atlassian.net/browse/PMM-16130). O13 holds the states that are not reaped |
| O19 | Should every driver write check the epoch? Built: the executor call after the dispatch row and every re-probe check none; recording a step's result, success, cancellation, rollback and a `checking` timeout check only the row version or the status, and install, import and release carry no epoch to PMM Extensions ([§6.5](#65-the-driver-and-fencing)) | Open: no ticket. T11 and T15 depend on it |
| O20 | Abandon of an operation whose step may still run, or whose uninstall stopped partway. Built: Abandon releases the locks at once, and an abandoned uninstall deregisters and tombstones every member, even one still running ([§4.5](#45-uninstall), [§11.2](#112-recovery)) | Open: no ticket |
| O21 | What does a confirmation bind? Built: the digest of the declared facts and the plan revision; the report is not stored, and the import and uninstall reports are rebuilt from current facts ([§6.3](#63-check-sets-and-reports)) | Open: no ticket. O9 holds the import plan's link to MongoDB's configuration |
| O22 | An operation across an upgrade: the kind version is recorded but not compared on resume, and kinds are registered by name only ([§11.2](#112-recovery)). A driver that does not know an operation's kind skips it, as an older leader would for a kind a newer replica created; only the deadline sweep, on `checking` and `running`, and Abandon, on `failed`, still act on it; Confirm, Cancel and Resume refuse it (`managed/services/om/operation_runner.go:136-138`, `:207-213`, `managed/services/om/operation_api.go:161`, `:186-192`) [V] | Open: no ticket. The exchange of supported kinds with PMM Extensions is [D] in [§7.2](#72-runs-dispatch-receipts-and-epochs) |
| O23 | Does the Operations switch stop the driver and the managed scans? Built: they run whatever it says, while the stepper of [the baseline](../PMM-15299-operations-for-mongodb/spec.md) stops | Open: no ticket. The backup design assumes they keep running ([backup spec](https://github.com/Percona-Lab/pmm-specs/pull/34) §14) |
| O24 | Member control state: the scan reads no `Restart=`, `Type` or stop timeout, and the derivation has no caller and maps `Restart=` differently from the spike ([§9.4](#94-classification-and-control-state)) | Open: no ticket. Needed before restart, resync or service control (D13) |
| O25 | The accepted state of an imported cluster. Built: written later by the scan scheduler from install's parameters, as `systemd` and packages, with no arbiters ([§4.1](#41-install)) | Open: no ticket |
| O26 | What later epics need from the operation model that this spec does not provide. The backup design relies on the first two ([backup spec](https://github.com/Percona-Lab/pmm-specs/pull/34) §6.1, §6.2, §13, O20): contributor hooks in the install, import, release and uninstall transactions. Parent and child operations through `parent_operation_id`: the column and its cluster check exist, and no code writes or aggregates children (`managed/models/database.go:1430`, `:1649-1662`) [V]. An owner kind on a cluster-scoped setting secret, so that it survives release, needed only if the backup spec's O38 keeps a storage key across release: release keeps only secrets that have one, and no code sets one (`managed/models/om_settings_helpers.go:280-283`, `managed/services/om/release_hooks.go:54-61`) [V]. Perhaps a final status for a backup that PBM ends in `error`; the backup design keeps its restore endings on its own record and maps them to the built statuses | Open: no ticket. The platform decides whether a backup error needs a new status |
| O27 | Should Resume pass the start gate? Built: a failure that holds its locks goes straight to `running`, with no attention gate and no recheck, however long it waited ([§11.2](#112-recovery)) | Open: no ticket |
| O28 | Should post-commit effects be recorded and retried? Built: `AfterSucceeded` runs once, from the leader's memory, and a crash after the commit skips it; uninstall uses it to refresh the freed nodes' pmm-agents and the inventory (`managed/services/om/uninstall_hooks.go:55-68`) [V] | Open: no ticket. T15 has no crash point after a success commits |
| O29 | Should one cluster hold at most one open operation of a kind? Built: Release and Uninstall look for an open one with no row lock and no unique index, so two triggers at the same time can each create one (`managed/services/om/release_trigger.go:41-82`, `managed/services/om/uninstall_trigger.go:45-86`) [V] | Open: no ticket |

---

## 20. Not in scope

- **Backup and restore.** Its own folder, [PMM-15383-backup](https://github.com/Percona-Lab/pmm-specs/pull/34). This epic gives it the operation model and its locks ([§6](#6-operations), [§8](#8-locks-and-the-external-writer-seam)), the PBM facts ([§9.5](#95-pbm-state)) and the automation user that can create the PBM user. What else backup needs from the platform is O26.
- **The executor.** Script runs in pmm-agent replace Nomad in [PMM-15976-script-runs](../PMM-15976-script-runs/). This epic keeps executor-specific code behind one adapter ([§7.3](#73-the-executor-adapter)).
- **Setting up PBM.** This epic only reports its state.
- Standalone mongod; MongoDB in containers or on Kubernetes.
- Installing pmm-agent on hosts. A data-bearing member without it has no elevation fact, so import does not pass its elevation gate (D20).
- Adding or removing members, Revert, and a reconciler that puts drifted values back by itself. The accepted state, path policies and owned items leave room for them.
- User management, user and role drift, and a check that PMM's own credentials still work.
- Access per project, and filtering Operations reads by PMM's label-based access.
- A review page for drift; the API returns differences structured.
- Moving pmm-agent off root ([PMM-12362](https://perconadev.atlassian.net/browse/PMM-12362)); this epic measures what a host allows and gates on it.
- PMM Extensions on Kubernetes, and an executor that survives a failover.

# Operations for MongoDB on main: as built (PMM-15299)

- **Date:** 2026-12-17
- **Epic:** [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299), "MongoDB Clusters Overview [Phase 1, MongoDB Operations MVP]". Phase 2 is [PMM-15350](https://perconadev.atlassian.net/browse/PMM-15350). The PMM Extensions side belongs with [PMM-15254](https://perconadev.atlassian.net/browse/PMM-15254).
- **Code base:** percona/pmm `main` at `22e4425987` (2026-12-17) and percona/pmm-extensions `main` at `32ba6094df` (2026-12-17). Line numbers refer to those commits; re-check them before you edit, because both move. Paths that start with `api/`, `managed/`, `ui/`, `build/` or `documentation/` are in percona/pmm. Paths that start with `app/`, `tests/`, `sidecar/`, `settings.yaml` or `CHANGELOG.md` are in percona/pmm-extensions. Text that [PMM-16041](https://perconadev.atlassian.net/browse/PMM-16041) changed describes percona/pmm pull request 6525 at `efa4efabbd`.
- **Implemented by:** the tickets listed in [README.md](README.md). This document records what they built. It proposes nothing.

Marks used below:
- **[V]** means verified by reading the code at the pinned commits. The citation names the lines read.
- **[I]** means inferred, or taken from the PMM documentation or a changelog on `main`, and not checked in code.
- **[D]** appears only in [§15](#15-work-in-flight), which points at designs in other folders. Nothing marked [D] is on `main`.

Terms:
- **Operations for MongoDB** is the feature. The UI calls it so, and its menu entry is **MongoDB > Operations**. The code calls it `om`.
- **PMM Extensions** is the side-car service beside PMM Server. Two of its apps belong to this feature: `om_inventory` (scans) and `om_bootstrap` (installs).
- **The switch** is PMM's setting that turns the feature on or off.
- A **node** is a PMM inventory node. A **host** is the same machine as PMM Extensions' `om_inventory` app records it.
- An **executor host** is the name under which the host's Nomad client is known. Work for a host is dispatched to its executor host.
- A **service** is a PMM MongoDB service: one `mongod` or `mongos`.
- A **cluster** is a group of services with the same environment and cluster label, or the same replication set when there is no cluster label. Services with neither share one cluster with no name ([§7.2](#72-topology-and-fleet)).
- The **topology** is the document pmm-managed builds of every MongoDB service PMM monitors. A **collection run** builds it once.
- A **scan** is one sweep of `om_inventory` over some or all hosts. The API calls it an inventory refresh, the code a probe run.
- An **install** is one run of `om_bootstrap` that installs MongoDB on one or three hosts and joins them into one replica set. The code and the API call it a bootstrap run.
- A **step** is one unit of an install: a host step, a run step, a finalize step or a rollback step ([§7.5](#75-install)).
- The **stepper** is the loop in pmm-managed that drives every install forward.
- The **shared token** is the bearer that pmm-managed uses for its own calls to PMM Extensions. PMM Extensions accepts it as its **service principal**.

---

## 1. Summary

Operations for MongoDB shows every MongoDB service PMM monitors, grouped into clusters, and installs Percona Server for MongoDB replica sets on nodes that run PMM Client and no MongoDB, among other conditions ([§7.4](#74-install-eligibility)).

**What a user can do on main.**
- See every monitored MongoDB service by environment and cluster, with its state, versions, replication lag, oplog window, CPU and free connections (**Fleet**) [V].
- See every node that a scan has recorded, that is, every node in PMM Extensions' copy of PMM's inventory with a MongoDB service or an executor host: what the latest scan found on it, and whether an install can target it (**Nodes**). Before the first scan the list is empty, and a node stays listed after it leaves PMM's inventory until someone forgets it ([§7.6](#76-forget)) (`app/extensions/apps/om_inventory/enumeration.py:160-215`, `app/extensions/apps/om_inventory/service.py:1093-1135`, `app/extensions/apps/om_inventory/crud.py:450-480`) [V].
- Scan one node or all nodes now, or let scans run on a schedule [V].
- Install a replica set of one or three members, MongoDB 7.0 or 8.0, from Percona's packages, on supported Ubuntu and Rocky Linux releases (on Rocky Linux 10, 8.0 only; [§11](#11-support-matrix)). PMM then monitors it [V].
- Abort an install. An aborted install, and one with a step that has used up its attempts, is rolled back on every host. A rollback step that uses up its attempts stops the rollback, and the install stays `running` ([§7.5](#75-install)) [V].
- Read the history of installs and scans (**Automations**), and change the scan settings (**Settings**) [V].

**Release status.** A developer preview. It first shipped in PMM 3.10.0, whose release notes call it an early-access feature (`documentation/docs/release-notes/3.10.0.md:130`) [I]. The page shows a banner that cannot be dismissed: "Developer preview: Operations for MongoDB is still under development and not recommended for production environments" (`ui/apps/pmm/src/om/OmPage.messages.ts:1-7`, `ui/apps/pmm/src/om/OmPage.tsx:30-88`) [V]. The menu entry carries a "Preview" badge (`ui/apps/pmm/src/contexts/navigation/navigation.utils.tsx:383-400`) [V].

**How it is switched on.** The switch is off by default (`managed/models/settings.go:39`) [V]. An admin turns it on under **Configuration > Settings > Advanced Settings**, "Operations for MongoDB" (`ui/apps/pmm/src/pages/settings/Settings.messages.ts:45-54`) [V], or PMM Server starts with `PMM_ENABLE_OM=1` (`managed/utils/envvars/parser.go:230-236`) [V]. In Settings it turns on only when pmm-managed can reach PMM Extensions; `PMM_ENABLE_OM=1` sets it at start without that check ([§7.1](#71-the-switch)). While it is off, the Settings switch is disabled unless `PMM_ENABLE_EXTENSIONS` is `1` or `true`, even when `PMM_EXTENSIONS_URL` names a PMM Extensions that answers (`ui/apps/pmm/src/pages/settings/components/advanced/AdvancedSettingsForm.tsx:71,444-462`, `managed/services/server/server.go:463,489`, `managed/utils/env/env.go:98-101`) [V]. Until then the menu entry is hidden (`ui/apps/pmm/src/contexts/navigation/navigation.provider.tsx:74-76`) [V].

**The split.** pmm-managed holds the API, builds the topology, and drives every install. PMM Extensions runs the scans and the install steps on hosts through Nomad, and keeps what scans find and where each install stands ([§3](#3-components-and-how-they-connect)).

---

## 2. Sources

- **`main` of percona/pmm** [V]:
  - the API: `api/om/v1/om.proto`;
  - pmm-managed: `managed/services/om/`, the models and migrations it uses, the settings path in `managed/services/server/server.go`, the access rules in `managed/services/grafana/auth_server.go`, and the wiring in `managed/cmd/pmm-managed/main.go`;
  - the UI: `ui/packages/plugins/om/` and its mount point in `ui/apps/pmm/`.
- **`main` of percona/pmm-extensions** [V]: `app/extensions/apps/om_inventory/`, `app/extensions/apps/om_bootstrap/`, `app/extensions/apps/shared/om/`, `settings.yaml` and `sidecar/settings.yaml`.
- **Documentation on `main` of percona/pmm** [I]: `documentation/docs/use/mongodb-operations.md`, `documentation/docs/configure-pmm/advanced_settings.md:93-102`, `documentation/docs/admin/security/data_encryption.md:27`, and the release notes of 3.10.0, 3.11.0 and 3.12.0.
- **`CHANGELOG.md` of percona/pmm-extensions** [I].
- The Nomad path that PMM Extensions uses to reach hosts is described in [PMM-15976 §3.1](../PMM-15976-script-runs/spec.md#31-nomad-in-pmm-today) and [§8](../PMM-15976-script-runs/spec.md#8-pmm-extensions). This document does not repeat it.

---

## 3. Components and how they connect

```mermaid
flowchart LR
  UI["PMM UI<br/>MongoDB > Operations"] -->|"/v1/om"| PM["pmm-managed<br/>om service"]
  PM -->|"queries"| VM[("VictoriaMetrics")]
  PM -->|"inventory, settings,<br/>runs, secrets"| DB[("PMM database")]
  PM -->|"HTTP: api/apps/om_inventory,<br/>api/apps/om_bootstrap,<br/>admin settings"| EXT["PMM Extensions<br/>om_inventory, om_bootstrap"]
  EXT --> EDB[("extensions database,<br/>schema om")]
  EXT -->|"Nomad jobs"| HOST["Host: Nomad client<br/>beside pmm-agent"]
  PM -->|"adds service and<br/>mongodb_exporter"| AG["pmm-agent on the host"]
```

| Component | What it does here | Source |
|---|---|---|
| UI package `@pmm/plugins-om` | The five pages of [§4](#4-ui-pages-and-routes). Calls only `/v1/om` | `ui/packages/plugins/om/src/api.ts:44,71`, `ui/apps/pmm/src/router.tsx:237-255` [V] |
| pmm-managed, `om` service | Serves `om.v1.OmService`. Builds the topology every 30 s while the switch is on. Proxies scans, host data and settings to `om_inventory`. Plans installs in `om_bootstrap` and drives them | `managed/services/om/service.go:41-47,311-340`, `managed/cmd/pmm-managed/main.go:1320-1332` [V] |
| pmm-managed, stepper | Advances every running install every 15 s while the switch is on, and registers the services of a finished one | `managed/services/om/stepper.go:29,58-160,217-271` [V] |
| PMM Extensions, `om_inventory` | Scans hosts on request, and on a schedule while `ENABLED` and `AUTO_SCAN` are on and `SCHEDULE` is set; stores hosts, services and scan runs | `app/extensions/apps/om_inventory/app.py:40-84`, `app/extensions/apps/om_inventory/service.py:716-824` [V] |
| PMM Extensions, `om_bootstrap` | Plans an install's steps and marks which of them may be retried, dispatches each one when pmm-managed asks, records each step's result, and marks the run succeeded once every step has. It does not decide which step runs next, whether to retry a step, or when to roll back | `app/extensions/apps/om_bootstrap/api_routes.py:529-544`, `app/extensions/apps/om_bootstrap/reconcile.py:284-291` [V] |
| Hosts | Run scan payloads through the `run-python` task, and install steps through the `exec-artifact` task as `sudo bash`, as Nomad jobs ([§8](#8-how-work-runs-on-hosts)) | `app/extensions/apps/om_inventory/dispatch.py:629-641`, `app/extensions/apps/om_bootstrap/dispatch.py:88-93` [V] |

Both apps are activated in the shipped side-car (`sidecar/settings.yaml:283-295`) [V]. Each can also be disabled on its own in PMM Extensions; its routes then answer 503, which pmm-managed reports as `Unavailable` (`app/extensions/api/router.py:76-90`, `app/extensions/deps.py:324,342-372`) [V]. Their tables live in the schema `om` of PMM Extensions' database (`sidecar/settings.yaml:158-162`, `settings.yaml:393-397`, `app/extensions/apps/shared/om/config.py:16-38`) [V].

The topology collection and the stepper run only on the HA leader, each as its own leader service (`managed/cmd/pmm-managed/main.go:1320-1332`) [V]. A request to collect on another node is refused with `FailedPrecondition` (`managed/services/om/service.go:283-291`) [V].

### 3.1 The connection to PMM Extensions

- **Address.** `--extensions-url` or `PMM_EXTENSIONS_URL` (`managed/cmd/pmm-managed/main.go:749-754`) [V]. When unset and `PMM_ENABLE_EXTENSIONS` is `1` or `true`, pmm-managed uses the side-car's address, `http://` and `PMM_EXTENSIONS_ADDRESS`, by default `pmm-extensions:9000`. With neither, PMM Extensions is not configured (`managed/services/om/extensions_connection.go:33-38,42-58`, `managed/utils/env/env.go:98-101`) [V].
- **Path.** Each app is called under `api/apps/<module>/`. Settings writes go to `api/extensions/admin/settings` (`managed/services/om/extensions_client.go:44-51`) [V].
- **Transport.** The client uses no proxy and follows no redirects (`managed/services/om/extensions_client.go:53-81`) [V]. The client cuts off every request at 10 s (`managed/services/om/extensions_client.go:57-60`, `managed/services/om/probe_source.go:62`) [V]. Each call to `om_inventory` and `om_bootstrap` also has a 15 s deadline; no single request in it runs past 10 s (`managed/services/om/inventory_client.go:34,166-168`, `managed/services/om/bootstrap_client.go:29`) [V]. A list of hosts or services is read page by page, each page its own call, with no bound on the whole list; the topology's read of every page shares one 10 s deadline (`managed/services/om/inventory_client.go:143-157`, `managed/services/om/probe_source.go:195-199`) [V].

### 3.2 Authentication

Mechanism only.

- **pmm-managed's own work** uses the shared token: the switch sync, the availability check, the topology collection and the stepper (`managed/services/om/caller_credential.go:40-43,57-60`, `managed/services/om/service.go:154,173,312,361`, `managed/services/om/stepper.go:59`) [V]. The token is `--extensions-token` or `PMM_EXTENSIONS_TOKEN`. When it is unset and pmm-managed uses the side-car's address above, pmm-managed derives it from a secret of the side-car. With `PMM_EXTENSIONS_URL` set, an unset token stays empty (`managed/services/om/extensions_connection.go:33-38,42-81`) [V]. A secret that is missing, unreadable or empty only logs a warning and leaves the token empty (`managed/services/om/extensions_connection.go:59-64,74-77`) [V]. This fails closed: pmm-managed then sends no token, PMM Extensions answers 401, and pmm-managed reports an internal error that names `PMM_EXTENSIONS_TOKEN` (`managed/services/om/inventory_client.go:223-230`) [V]. The availability check fails the same way, so Settings refuses to turn the switch on (`managed/services/om/service.go:147-158`) [V].
- **A user's request** is forwarded with that user's own credential. When the request has an Authorization header, the cookie is not used; any other scheme, and a request with neither, is refused (`managed/services/om/caller_credential.go:58-90`) [V]:
  - a bearer token, such as a service account token, is passed on as it is;
  - a Basic header that holds `api_key:<token>` or `service_token:<token>` is passed on as a bearer of that token (`managed/utils/auth/token.go:32-48`) [V];
  - a PMM session cookie (`pmm_session`) is exchanged at PMM Extensions' `api/oauth/session/exchange` for a bearer, which is cached and renewed after 80% of its lifetime (`managed/services/om/caller_credential.go:33-36,117-166`) [V];
  - a username and password (Basic) are refused, with a message that asks for a service account token (`managed/services/om/caller_credential.go:73-75`) [V].
  - PMM Extensions accepts as a bearer only a Grafana service account token (`glsa_`), which it checks with Grafana, its own signed assertions, and the shared token. Any other bearer, such as a legacy API key passed on above, gets 401 (`app/core/auth/providers/grafana/models.py:638-681`, `app/api/deps.py:110-119`) [V].
- **PMM Extensions** guards every route under `/api` at the mount: every request needs a Bearer credential of an authenticated user, and a write also needs a minimum role, admin unless the route registers a lower one. Reads need only authentication (`app/extensions/api/router.py:94-101`, `app/extensions/deps.py:95-121`, `app/api/deps.py:296,393-440`, [§10](#10-access)) [V].

---

## 4. UI pages and routes

The pages are mounted at `${PMM_NEW_NAV_PATH}/operations` (`ui/apps/pmm/src/lib/constants.ts:63`) [V]. The page loads only while the switch is on, and turns away anonymous visitors (`ui/apps/pmm/src/om/OmPage.tsx:58-82`) [V]. Routes are in `ui/packages/plugins/om/src/OmApp.tsx:56-81` and `ui/packages/plugins/om/src/constants.ts:42-49` [V].

| Route | Page | What it shows and does | API behind it [V] |
|---|---|---|---|
| (index) | Fleet | Tabs **Clusters** and **Services**. A summary, search and filters, grouping, columns that can be hidden. **Refresh** starts a collection run | `GET /v1/om/topology` (`topologyHooks.ts:74`), `GET /v1/om/inventory/services` (`inventoryHooks.ts:174`), `GET /v1/om/topology/runs` and `POST /v1/om/topology/runs:collect` from the Refresh button (`topologyHooks.ts:102-103,138`) |
| `nodes` | Nodes | Every host, with the filters Not monitored, Monitored and All (the default), and a Failing filter reached from its count chip or `?filter=failing`; whether its executor host answers and can run jobs; why an install is blocked. Per row: **Scan**, **Install MongoDB**, and **Remove duplicate entry** (forget, [§7.6](#76-forget)) in the row's menu. For the page or the selected rows: **Scan all**, **Scan selected**, **Install MongoDB**, **Remove duplicate entries**. PMM Server's own node can be scanned; it has no row menu and cannot be selected | `GET /v1/om/inventory/hosts` (`inventoryHooks.ts:141`), `POST /v1/om/inventory/runs:trigger` (`:399`), `DELETE /v1/om/inventory/hosts/{node_id}` (`:434`), `GET /v1/om/inventory/bootstrap-runs` (`:587`) |
| `nodes/install` | Install | A wizard of three steps: Nodes, Configure, Review. Shown only to an admin; others see a read-only notice | `POST /v1/om/inventory/hosts:bootstrap` (`inventoryHooks.ts:488`), `GET /v1/om/inventory/hosts`, `GET /v1/om/topology` |
| `automations` | Automations | Tabs **Installs**, the newest 100, and **Scans**, filtered by period. An install expands to its steps per host, with **Abort**. **Scan all nodes** on the Scans tab starts a scan of every host. **Install MongoDB** in the header opens Nodes filtered to unmonitored nodes. Both are admin only (`AutomationsScansTab.tsx:308-335`, `AutomationsPage.tsx:265-277`) | `GET /v1/om/inventory/bootstrap-runs` (`inventoryHooks.ts:587`), `POST .../bootstrap-runs/{run_id}:cancel` (`:531`), `GET /v1/om/inventory/runs` (`:233`), `GET /v1/om/inventory/runs/{run_id}` (`:643`), `POST /v1/om/inventory/runs:trigger` (`:399`), `GET /v1/om/inventory/hosts` for the node names of an install's steps (`components/RunProgress.tsx:135`) |
| `settings` | Settings | Tabs General, Scanning and Advanced over the `om_inventory` settings that apply without a restart (`components/ConfigForm.tsx:276-279`). **Save** sends every changed setting, on all tabs, in one request; reset is per setting | `GET /v1/om/inventory/config` (`inventoryHooks.ts:666`), `PUT /v1/om/inventory/config` (`:699`), `DELETE /v1/om/inventory/config/overrides/{key}` (`:717`) |

Hook files are under `ui/packages/plugins/om/src/`. Page sources: `FleetPage.tsx:27-106`, `NodesPage.tsx:117-131,949-952,1012-1083,1134-1160,1239-1261`, `BootstrapPage.tsx:82-115`, `AutomationsPage.tsx:60,164,225,252-303`, `AutomationsScansTab.tsx:504`, `SettingsPage.tsx:29-85`, `components/ConfigForm.tsx:315-337,349-358` [V].

- The routes `services`, `hosts`, `hosts/bootstrap` and `inventory` redirect to the pages above (`ui/packages/plugins/om/src/constants.ts:58-63`) [V].
- Every write control except Fleet's **Refresh** works only for a user for whom `canMutate` is true, which is the admin flag (`ui/packages/extensions/api/src/auth-context.ts:57,67-69`) [V]. Others see most write controls disabled, with the tooltip "Admin role required", and some not at all (`ui/packages/plugins/om/src/components/AdminAction.tsx:35-75`) [V]. **Refresh** works for every role (`ui/packages/plugins/om/src/components/SyncButton.tsx:78-95`) [V].
- Fleet and Nodes also read `GET /v1/om/inventory/runs`, to show whether a scan is running and when the last one finished (`inventoryHooks.ts:309-310,356-357`) [V].
- `DELETE /v1/om/inventory/services/{service_id}` and `GET /v1/om/inventory/bootstrap-runs/{run_id}` have hooks that no page uses (`inventoryHooks.ts:547-556,617-621`) [V]. `GetTopologyRun`, `GetInventoryHost` and `GetInventoryService` have no caller in the UI [V].

**Install form defaults** (`ui/packages/plugins/om/src/BootstrapPage.tsx:82-115`, `ui/packages/plugins/om/src/constants.ts:525,534,542`, `ui/packages/plugins/om/src/installForm.ts:58-73`) [V]:

| Field | Default |
|---|---|
| Replica set name | none; it is required |
| MongoDB version | 7.0 when every selected node supports it, otherwise the newest version they all support |
| Data path | `/var/lib/mongo` |
| Log path | `/var/log/mongodb/mongod.log` |
| Port | 27017 |
| Cluster | the replica set name, when left blank (`BootstrapPage.tsx:465-468,591`) |
| Listen on | `own`: each member binds to its own address. The other choices are all interfaces (`0.0.0.0`) and a custom value. The install adds `127.0.0.1` when the value does not cover it ([§7.5](#75-install)) |
| Administrator user | `admin`, with a generated password; a typed password is 8 to 128 characters, and the user name may not be `pmm` |
| Free space | the form warns below 5 GiB free, only while the data path is the default one, which is where scans measure (`BootstrapPage.tsx:320-330,746-754`) |

---

## 5. The API

`om.v1.OmService` in `api/om/v1/om.proto:1172-1413`, served over REST under `/v1/om` [V]. Both `api/swagger/swagger.json` (from `:34977`) and `api/swagger/swagger-dev.json` (from `:35950`) carry it [V]. Roles come from `managed/services/grafana/auth_server.go:73-80,129,173-182` [V]. While the switch is off, every RPC below is refused with `FailedPrecondition` ([§7.1](#71-the-switch)) [V].

| RPC | REST | Role | What it does | Proto [V] |
|---|---|---|---|---|
| GetTopology | `GET /v1/om/topology` | viewer | The latest topology document. Never collects | `:1175` |
| ListTopologyRuns | `GET /v1/om/topology/runs` | viewer | Collection runs, newest first. `limit` default 25, at most 100 | `:1184`, `:347-351` |
| GetTopologyRun | `GET /v1/om/topology/runs/{run_id}` | viewer | One collection run | `:1193` |
| TriggerTopologyCollection | `POST /v1/om/topology/runs:collect` | viewer | Collects now. 409 when one is in flight | `:1206` |
| ListInventoryHosts | `GET /v1/om/inventory/hosts` | viewer | Every host, with eligibility for an install | `:1217`, `:734-748` |
| GetInventoryHost | `GET /v1/om/inventory/hosts/{node_id}` | viewer | One host | `:1226` |
| DeleteInventoryHost | `DELETE /v1/om/inventory/hosts/{node_id}` | admin | Forgets a host row in `om_inventory` | `:1235` |
| ListInventoryServices | `GET /v1/om/inventory/services` | viewer | What scans found per service | `:1244` |
| GetInventoryService | `GET /v1/om/inventory/services/{service_id}` | viewer | One service | `:1253` |
| DeleteInventoryService | `DELETE /v1/om/inventory/services/{service_id}` | admin | Forgets a service row in `om_inventory` | `:1262` |
| ListInventoryRuns | `GET /v1/om/inventory/runs` | viewer | Scans. `limit` default 20, at most 100; `since` and `until` | `:1271`, `:813-826` |
| GetInventoryRun | `GET /v1/om/inventory/runs/{run_id}` | viewer | One scan, with its hosts and services | `:1280` |
| TriggerInventoryRefresh | `POST /v1/om/inventory/runs:trigger` | admin | Starts a scan of the given nodes, at most 1000, or of all | `:1294`, `:864-869` |
| TriggerHostBootstrap | `POST /v1/om/inventory/hosts:bootstrap` | admin | Plans an install ([§7.5](#75-install)) | `:1320`, `:889-952` |
| GetBootstrapRun | `GET /v1/om/inventory/bootstrap-runs/{run_id}` | viewer | One install with its steps | `:1335` |
| ListBootstrapRuns | `GET /v1/om/inventory/bootstrap-runs` | viewer | Installs. `limit` default 20, at most 100 | `:1344`, `:1103-1109` |
| CancelBootstrapRun | `POST /v1/om/inventory/bootstrap-runs/{run_id}:cancel` | admin | Aborts an install | `:1365` |
| GetInventoryConfig | `GET /v1/om/inventory/config` | viewer | Every `om_inventory` setting with its value, default and type, whether it reloads at runtime, and whether an override is in effect | `:1374`, `:720-741` |
| UpdateInventoryConfig | `PUT /v1/om/inventory/config` | admin | Saves settings. The body is the map of changes itself; the answer is the whole configuration read back, or only the changed keys when that read fails | `:1384-1385` |
| DeleteInventoryConfigOverride | `DELETE /v1/om/inventory/config/overrides/{key}` | admin | Resets one setting | `:1407` |

The RPC TriggerHostBootstrap is labelled a proof of concept in the proto's summary and comments (`api/om/v1/om.proto:1303-1326`) [V].

**Errors from PMM Extensions** map to gRPC codes: 404 to `NotFound`, 409 to `Aborted`, 400 and 422 to `InvalidArgument`, 503 to `Unavailable`; a 401 or 403 that answers the caller's own credential is passed through. Any other status, and a 401 or 403 on pmm-managed's own token, becomes `Internal`. A connection that fails or times out becomes `Unavailable` (`managed/services/om/inventory_client.go:177-188,210-239`) [V]. The error's message carries PMM Extensions' `detail`. A text is kept as it is. A list of validation entries keeps each entry's location and message and drops its other keys, the input among them; an entry under a step dispatch's `params` keeps only its location. Any other `detail`, or a list with no entry that has a location or a message, gives the HTTP status instead (`managed/services/om/inventory_client.go:241-278`) [V]. With no PMM Extensions configured, the calls that need it answer `FailedPrecondition` (`managed/services/om/inventory.go:52-57`) [V].

### 5.1 PMM Extensions endpoints that pmm-managed calls

| App | Method and path, under `api/apps/<app>/` unless the row says otherwise | Called by | Source [V] |
|---|---|---|---|
| `om_inventory` | `GET hosts`, `GET hosts/{node_id}`, `DELETE hosts/{node_id}` | Nodes, install checks, stepper | `managed/services/om/inventory.go:60-192`, `app/extensions/apps/om_inventory/api_routes.py:280,367,441-468` |
| `om_inventory` | `GET services`, `GET services/{id}`, `DELETE services/{id}` | Fleet, topology probe source, the switch's availability check | `managed/services/om/inventory.go:195-259`, `managed/services/om/probe_source.go:40-42`, `api_routes.py:382,426,471-486` |
| `om_inventory` | `GET runs`, `GET runs/{id}`, `POST runs` | Automations, Fleet, Nodes, scan triggers, the stepper after an install | `managed/services/om/inventory.go:262-359`, `api_routes.py:489-608` |
| `om_inventory` | `GET config`, `PUT enabled` | Settings, switch | `managed/services/om/extensions_client.go:137-160`, `managed/services/om/inventory.go:1075-1088`, `api_routes.py:634-715` |
| PMM Extensions settings | Under `api/extensions/admin/settings/`: `PATCH OmInventorySettings` to save, `DELETE OmInventorySettings/{key}` to reset | Settings | `managed/services/om/inventory.go:1065,1138-1186` |
| `inventory` | `POST sync/`, for PMM's own syncer only; when PMM Extensions answers that it does not know that syncer, again for every syncer. At most once per 45 s | After an install | `managed/services/om/inventory.go:762-826` |
| PMM Extensions sign-in | `POST api/oauth/session/exchange` | A user's request with a session cookie ([§3.2](#32-authentication)) | `managed/services/om/caller_credential.go:117-125` |
| `om_bootstrap` | `GET supported-releases` | Eligibility, install checks | `managed/services/om/bootstrap_client.go:174-185` |
| `om_bootstrap` | `POST runs`, `GET runs`, `GET runs/{id}` | Install, Automations, stepper | `bootstrap_client.go:139-198` |
| `om_bootstrap` | `POST runs/{id}/hosts/{host}/steps/{step}:dispatch`, `.../finalize/{step}:dispatch`, `runs/{id}/run-steps/{step}:dispatch`, `.../rollback/{step}:dispatch` | Stepper | `bootstrap_client.go:200-266` |
| `om_bootstrap` | `POST runs/{id}:cancel`, `POST runs/{id}:finish` | Abort, stepper | `bootstrap_client.go:269-301` |

Host and service lists from `om_inventory` are read page by page, 200 items a page (`managed/services/om/inventory_client.go:141-157`, `managed/services/om/inventory.go:77,209`) [V]. Scan lists are read in one request with the caller's limit (`managed/services/om/inventory.go:262-290`) [V].

---

## 6. Data model

### 6.1 pmm-managed

| Table or field | Holds | Source [V] |
|---|---|---|
| Settings, `om.enabled` | The switch. Absent means off | `managed/models/settings.go:39,217-222`, `managed/models/settings_helpers.go:105-106,233-234` |
| `om_topology_runs` | One row per collection run, written after the run's document is already served; a run whose write fails is served but has no row (`managed/services/om/service.go:396-403`): status `success`, `partial` or `failed` (`failed` does not occur on main, [§7.2](#72-topology-and-fleet)), sources and errors | migration 122, `managed/models/database.go:1218-1246`; `managed/models/om_model.go:32-39,78-95` |
| `om_topology_snapshots` | The topology document of each kept run, deleted with its run | migration 122, `managed/models/database.go:1236-1244`; `managed/models/om_model.go:120-131`, `managed/models/om_helpers.go:25-39,86-99` |
| `om_bootstrap_secrets` | Per install: the monitoring user's name and password, the keyFile, and the optional administrator's name and password. Encrypted at rest. The keyFile is blanked once the install succeeds. The row is deleted once the install is registered, has failed, has rolled back or has started rolling back, or after PMM Extensions has not known it for 24 hours (below). The row of an install that stays `running` or `succeeded` without being registered is kept (`managed/models/om_bootstrap_secret_helpers.go:25-99`) | migrations 123 and 125, `managed/models/database.go:1247-1255,1265-1269`; `managed/models/secret_types.go:30-43,158-266` |
| `om_bootstrap_run_configs` | Environment, cluster, created_at and registered_at. A row is created when an install is planned with an environment or a cluster, otherwise only when PMM registers the install, so an unlabelled install that does not succeed has none ([§7.5](#75-install)). Rows are never deleted | migration 124, `managed/models/database.go:1256-1264`; `managed/services/om/inventory.go:723-730`, `managed/models/om_bootstrap_run_config_helpers.go:50-61` |

- Collection runs are pruned to the newest 100 (`managed/services/om/service.go:44`, `managed/services/om/store.go:38-92`) [V]. The first `GetTopology` after a start loads the newest stored snapshot (`managed/services/om/store.go:96-119`, `managed/services/om/service.go:243-249,423-441`) [V].
- An install's row in `om_bootstrap_secrets` is written when the install is accepted only if an administrator is asked for (`managed/services/om/inventory.go:713-720`) [V]. Otherwise it is written when the first step that needs a secret is due, provided no step that takes the keyFile or the monitoring password (`distribute_keyfile`, `create_pmm_monitoring_user`) has been dispatched yet. Once one has, a new keyFile or password would not match the ones the hosts hold, so pmm-managed cancels the install instead ([§7.5](#75-install)) (`managed/services/om/stepper.go:56-57,264-269,300-306,390-450`, `managed/services/om/bootstrap_decision.go:268-279`) [V].
- The administrator's password is blanked once `create_admin_user` has succeeded or been skipped, or once the install has succeeded. This happens only while the stepper still lists the run ([§7.5](#75-install)) (`managed/services/om/stepper.go:198-213`, `managed/services/om/bootstrap_decision.go:255-266,281-291`) [V].
- The keyFile is blanked on the first tick that sees the install `succeeded`, before the registration, which needs only the monitoring user. A failure to blank it is logged, and the registration goes on (`managed/services/om/stepper.go:326-337`) [V].
- The row is deleted once pmm-managed records the install as registered, or once the install has `failed`, has `rolled_back` or has started rolling back (`managed/services/om/stepper.go:191-213,381-387`, `managed/services/om/bootstrap_decision.go:255-266`) [V]. The stepper checks the installs it lists on every tick ([§7.5](#75-install)). On a tick where both lists succeeded, it also checks every other row: it deletes the row of an install already registered, and fetches each remaining install to delete its row in the states above (`managed/services/om/stepper.go:103-189`) [V]. The same check covers rows written before this change. Nothing is blanked or deleted on a tick the stepper skips ([§7.1](#71-the-switch)) (`managed/services/om/stepper.go:95-99`) [V].
- When PMM Extensions answers 404 for a row's install, the row is kept for 24 hours from that first 404, and deleted at the first check after that which gets a 404 again. A check that finds the install, or a tick that lists it, starts the wait over; a check that fails for another reason keeps it. The wait is held in memory, so it starts over whenever the stepper starts: at every start of pmm-managed and every time a replica becomes the HA leader. A delete that fails is tried again at the next check (`managed/services/om/stepper.go:46-47,77-80,127-130,155-188`) [V].
- The PMM documentation lists the table and its columns among encrypted data (`documentation/docs/admin/security/data_encryption.md:27`) [I].

### 6.2 PMM Extensions

All in the schema `om` ([§3](#3-components-and-how-they-connect)).

| Table | Holds | Source [V] |
|---|---|---|
| `om_host` | One row per node that a scan found with an executor host or a MongoDB service (`app/extensions/apps/om_inventory/enumeration.py:186-194`). Rows are not pruned ([§7.6](#76-forget)). Columns: `node_id`, name, address, `executor_host`, the latest `observed` document and freshness columns | `app/extensions/apps/om_inventory/models.py:186-336` |
| `om_service` | One row per service: `service_id`, `node_id`, name, port, role, `observed` and freshness columns. Rows are not pruned ([§7.6](#76-forget)) | `models.py:339-392` |
| `om_inventory_run` | One row per scan: status, counts, `hosts_finished`, the nodes it covered, scope, error | `models.py:395-514` |
| `bootstrap_run` | One row per install: status, install method, OS, MongoDB version, replica set name, data and log path, port, bind IP, `cancel_requested`, the hosts with their steps, the run steps, member settings, error. Rows are never deleted | `app/extensions/apps/om_bootstrap/models.py:102-226` |

- The freshness columns of a host or service are `first_seen_at`, `last_attempt_at`, `last_success_at`, `failing_since`, `consecutive_failures`, `last_error`, `last_error_code` and `last_run_id`, beside `updated_at` (`app/extensions/apps/om_inventory/models.py:186-277`) [V].
- Scan statuses are `running`, `success`, `partial`, `failed` and `skipped` (`models.py:96-119`) [V].
- Install statuses are `running`, `succeeded`, `failed` and `rolled_back` (`app/extensions/apps/om_bootstrap/models.py:78-99`) [V]. `failed` is set only through `POST runs/{id}:finish`, and pmm-managed finishes a run only as `rolled_back`, so on main `failed` occurs only when someone calls PMM Extensions directly (`app/extensions/apps/om_bootstrap/api_routes.py:957-968`, `managed/services/om/stepper.go:131`) [V]. Step statuses are `pending`, `running`, `succeeded`, `failed` and `skipped` (`app/extensions/apps/om_bootstrap/strategy.py:62-69`) [V].
- Scans are pruned to the newest `RUN_RETENTION` ([§9](#9-settings-defaults-and-limits)) after each scan that completes. A running scan is never pruned. A scan that is skipped, lost, or stops on an exception prunes nothing; one that ends `failed` because no host answered has completed, and prunes (`app/extensions/apps/om_inventory/service.py:1353-1411`, `app/extensions/apps/om_inventory/crud.py:562-591`) [V].
- Migrations: three for `om_inventory`, five for `om_bootstrap`, under each app's `migrations/versions/` [V].
- The settings of `om_inventory`, `ENABLED` included, are kept as overrides in PMM Extensions' own settings table, outside schema `om` (`app/extensions/apps/om_inventory/api_routes.py:697-705`) [V].

---

## 7. Flows

### 7.1 The switch

```mermaid
sequenceDiagram
  participant A as Admin
  participant PM as pmm-managed
  participant INV as om_inventory
  A->>PM: Settings: Operations for MongoDB on
  PM->>INV: availability check (shared token)
  INV-->>PM: answers
  PM->>PM: store om.enabled = true
  PM->>INV: PUT enabled {enabled: true, scan: true}
  INV->>INV: queue a scan if AUTO_SCAN is on and none is in flight
  PM->>PM: collect the topology
```

- **Turning it on.** pmm-managed refuses a change in Settings when `PMM_ENABLE_OM` sets the other value, and refuses to enable when PMM Extensions is not configured or does not answer (`managed/services/server/server.go:612-638`, `managed/services/om/service.go:148-159`) [V]. `PMM_ENABLE_OM` itself is written at start without that check (`managed/services/server/server.go:140-164`) [V]. After a change in Settings it syncs `om_inventory` in the background and, when enabling, asks for a collection run. Failures there are only logged, and on an HA node that is not the leader the collection is refused; the leader's next tick collects instead (`managed/services/server/server.go:794-816`, `managed/services/om/service.go:284-296`) [V].
- **Keeping it in step.** The collection loop is a leader-only service, so it starts each time this node becomes the HA leader, which includes every start of pmm-managed (`managed/cmd/pmm-managed/main.go:1320-1325`) [V]. It then writes the switch to `om_inventory`, retrying on every tick until the write lands. The write sets `scan` only when the switch is on, so with the switch on every restart and every leader change asks for a scan of every host. After that, on every 30 s tick it writes the switch again if `om_inventory` differs, without `scan` (`managed/services/om/service.go:163-210,311-340`) [V].
- **In PMM Extensions.** `PUT enabled` is open only to the service principal. It sets `ENABLED`. With `scan` and `true`, it queues a scan of every host, unless `AUTO_SCAN` is off or a scan is in flight (`app/extensions/apps/om_inventory/api_routes.py:661-715`) [V]. `ENABLED` cannot be set through the settings API of pmm-managed (`managed/services/om/inventory.go:1068-1072,1097-1102,1176-1178`) [V].
- **While off.** pmm-managed refuses every call of `om.v1.OmService` with `FailedPrecondition` before it reaches the handler: the gRPC server checks the service's `Enabled`, which reads the stored switch, and the REST gateway goes through the same server (`managed/utils/interceptors/service.go:34-40`, `managed/cmd/pmm-managed/main.go:280-284,357,437,471`, `managed/services/om/service.go:129-136`) [V]. A failed read of the settings counts as off. No scheduled collection runs (`managed/services/om/service.go:331-333`) [V], and the stepper skips its tick (`managed/services/om/stepper.go:74-79`) [V]. An install that was running when the switch went off stays `running`: it neither advances nor, once succeeded, is registered until the switch is on again (`managed/services/om/stepper.go:74-100`) [V]. `om_inventory` answers `POST runs` with 503 while its own `ENABLED` is off (`app/extensions/apps/om_inventory/api_routes.py:580-581`) [V]; through pmm-managed that happens only before a switch-on has reached it.

### 7.2 Topology and Fleet

```mermaid
stateDiagram-v2
  [*] --> collecting: tick every 30 s on the leader, switch on in Settings, or Refresh
  collecting --> success: no source failed or reported an error
  collecting --> partial: a source failed or reported an error
  success --> [*]
  partial --> [*]
```

A collection run reads three sources and merges them per field (`managed/services/om/service.go:359-421,529-583`) [V]. A source that covers only some services reports itself partial without an error, and the run stays `success` (`managed/services/om/sources.go:176-181`, `managed/services/om/probe_source.go:145-147`) [V]. The status `failed`, every source failed, does not occur on main: the inventory source always reports ok, and a failure to read PMM's inventory ends the run before it is recorded (`managed/services/om/service.go:365-368,576-581`, `managed/services/om/sources.go:48-49`) [V]. The probe source reads every page of `GET services` within one 10 s budget; a timeout or any other error fails the source, and the run is `partial` (`managed/services/om/probe_source.go:62,76-85,195-232`) [V].

| Source | Reads | Fields it may set | Source [V] |
|---|---|---|---|
| Inventory | PMM's own inventory of MongoDB services and nodes | service type, environment, cluster, replication set, host, endpoint | `managed/services/om/sources.go:41-90`, `managed/services/om/service.go:488-527` |
| Metrics | VictoriaMetrics, over the last 24 h, 50 services a query, only from PMM's high-resolution scrape job (job names ending in `_hr`) | version, vendor, edition, state, up, last up, CPU, free connections, replication lag, oplog head and tail, role; also host, service type, environment, cluster, replication set and endpoint, from the exporter's labels | `managed/services/om/sources.go:92-101,116-145`, `managed/services/om/catalog.go:24-69` |
| Probe | `om_inventory`'s `GET services` | installed version, config path and argv; the running version when metrics have none; the replication set when neither metrics nor PMM's inventory has one. Never state: what `om_inventory` keeps for a service has no state (`app/extensions/apps/om_inventory/service.py:339-358`) | `managed/services/om/probe_source.go:33-62,118-130`, `managed/services/om/facts.go:92-117` |

- **Precedence.** Metrics first, then inventory, then probe, unless a field lists its own sources (`managed/services/om/facts.go:92-117`) [V]. A source that is not configured is left out (`managed/services/om/service.go:114-127,412-421`) [V].
- **Up.** A service is UP when its exporter reports `mongodb_up` as 1, and every service is either UP or DOWN. A service that is down, or that has no reading, shows -1 for CPU and free connections (`managed/services/om/projection.go:101,121-122,200-207,240-245`, `managed/services/om/catalog.go:137-138`) [V]. CPU is read over the last 30 s only, not the 24 h window (`managed/services/om/catalog.go:45-46`) [V].
- **Volatile values** are the ones that describe the present: state, up, cluster role, whether the process is a mongos, CPU, free connections, replication lag, and oplog head and tail. They count as current for four of PMM's high-resolution scrape intervals, at least 30 s, and an older one is dropped (`managed/services/om/catalog.go:65-69,112-124`, `managed/services/om/facts.go:209-222`, `managed/services/om/service.go:508`) [V]. CPU and free connections are dated to the start of the run that read them, not to their samples, so this rule never drops them. Free connections is the last value within 24 h (`managed/services/om/sources.go:291-308`, `managed/services/om/catalog.go:45-49`) [V]. For a service that is not up, both show -1 (see **Up** above).
- **Clusters.** Services are grouped by environment, then by cluster label, falling back to the replication set (`managed/services/om/projection.go:179-185`) [V]. Services with neither a cluster label nor a replication set share one cluster per environment, and services with no environment label share one environment. The document gives that cluster or environment no name (`projection.go:247-252`, `managed/services/om/catalog.go:140-141`) [V]. A cluster's id is derived from those two keys, so it stays the same between runs (`projection.go:152-156`) [V]. The cluster label and the replication set share one key, so a cluster label that equals another service's replication set puts them in one cluster (`projection.go:179-185`) [V]. For a service registered without a replication set, the replication set the probe reads from the database counts toward the cluster's type, and, when the service has no cluster label either, decides its cluster (`projection.go:158-177,179-185`) [V]. When PMM Extensions cannot be reached, the probe source fails and such services lose that replication set: those without a cluster label move into the cluster with no name, and their cluster id changes (`managed/services/om/probe_source.go:76-85`) [V].
- **Cluster type.** SHARDED when a mongos is present or more than one replication set is; REPLICA_SET when exactly one is; STANDALONE otherwise (`projection.go:158-177`) [V].
- **Process role.** MONGOS, ARBITER, CONFIGSVR, SHARDSVR or MONGOD (`projection.go:187-198`, `api/om/v1/om.proto:29-41`) [V]. A running arbiter with no state of its own shows state `ARBITER` (`projection.go:104-107`) [V]. The mongos flag and the cluster role are volatile, and the node type, which marks only arbiters, is not. So once a stopped mongos, config server or shard member's values age out, about 30 s after it stops, it shows as MONGOD, while a stopped arbiter keeps ARBITER (`managed/services/om/catalog.go:116,120`, `projection.go:187-198`) [V].
- **Health.** Not computed by pmm-managed. `ClusterHealth` has only `UNSPECIFIED`, and the health stage returns the document unchanged (`api/om/v1/om.proto:182-184,205-206`, `projection.go:86-89`) [V]. The Fleet page computes its own from the members' status: healthy when all are up, down when all are down, degraded when some are down (`ui/packages/plugins/om/src/topology.ts:79-100,285`, `ui/packages/plugins/om/src/FleetClustersTab.tsx:305-316`) [V]. Its fourth value, unknown, does not occur, because every cluster has a member and every member is up or down (`projection.go:240-245`) [V].
- **Staleness.** A document is served with `stale` set when its newest observation is more than 5 min old, checked again on every read. The newest observation is the newest across every field of every service (`projection.go:51-55`) [V]. Free connections is dated to the start of the run (see **Volatile values** above), so while any service has reported connections in the last 24 h, `stale` means that no collection has run in the last 5 min, not that the data is old. A document with no dated observation is not stale. Before anything is collected, an empty document is served with `stale` set (`managed/services/om/service.go:43,451-484,613-618`, `managed/services/om/store.go:184-189`, `api/om/v1/om.proto:234-249`) [V]. `GetTopology` never collects (`managed/services/om/service.go:243-249`) [V]. Only a collection updates the document a node serves; a node that does not collect serves the stored snapshot it read on its first `GetTopology`, and never reads it again (`managed/services/om/service.go:84,396-398,423-441`) [V].
- **Refresh.** `POST /v1/om/topology/runs:collect` runs a collection now. It is refused with 409 when one is in flight, and with `FailedPrecondition` on a node that is not the HA leader or while the switch is off (`managed/services/om/service.go:283-308`, **While off** in [§7.1](#71-the-switch)) [V]. A failure to read PMM's inventory returns an error and records no run (`managed/services/om/service.go:299-302,365-368`) [V].

### 7.3 Scans

**What starts a scan** [V]:

| Trigger | Scope | Source |
|---|---|---|
| Schedule, every `SCHEDULE`, while `ENABLED` and `AUTO_SCAN` are on | every host | `app/extensions/apps/om_inventory/app.py:40-70` |
| The switch turned on, or pmm-managed started or became the HA leader with the switch on | every host | [§7.1](#71-the-switch) |
| **Scan**, **Scan selected** or **Scan all** on Nodes, **Scan all nodes** on Automations, or `POST /v1/om/inventory/runs:trigger` | the nodes given, or every host | `managed/services/om/inventory.go:323-359`, `app/extensions/apps/om_inventory/api_routes.py:544-608` |
| A succeeded install, for the hosts pmm-managed added to PMM that `om_inventory` still shows with no service; at most once every 30 s per host ([§7.5](#75-install), **After success**) | those hosts | `managed/services/om/inventory.go:830-847`, `managed/services/om/stepper.go:240-266` |

`AUTO_SCAN` off stops only the scheduled scan and the scan of every host that the switch asks for. A scan that a user starts, and the scan pmm-managed starts after an install, go through the same trigger and still run: the sweep checks `AUTO_SCAN` only for a scan it marks automatic (`app/extensions/apps/om_inventory/service.py:1267-1280,1353`, `app/extensions/apps/om_inventory/api_routes.py:626,710`) [V]. A scan of given nodes is refused with 404 when `om_inventory` has no row for one of them (`app/extensions/apps/om_inventory/api_routes.py:583-590`) [V].

**What a scan does** (`app/extensions/apps/om_inventory/service.py:716-824,1283-1422`) [V]:
1. Creates a run row, or takes the one the trigger created.
2. Lists nodes and services from PMM Extensions' own copy of PMM's inventory (`service.py:573-616`).
3. Maps each service to a usable executor host, one that answers and can run jobs: by node name, then by node address. A service with no usable executor host is ORPHANED and not scanned (`app/extensions/apps/om_inventory/mapping.py:88-94,146-180`, `service.py:754`).
4. Dispatches one `run-python` job per executor host, with at most `MAX_CONCURRENT_PROBES` in flight. It polls each job until it ends or until it has slept `TASK_TIMEOUT` between polls, then stops the job and records `not_started` or `timed_out` (`app/extensions/apps/om_inventory/dispatch.py:434-450,696-710,762-783`, `config.py:210,212`).
5. Writes a row for every host and service it enumerated that has a PMM id, and for a service only when its node was enumerated too, from the payload's output where there is one. Only the ones it dispatched to have their freshness columns moved (`service.py:991-1007,1093-1153`, `enumeration.py:196-204`).
6. Ends the run with its status, and prunes old runs.

**What the payload collects** on the host (`app/extensions/apps/om_inventory/payload/probe.py:894-1012`) [V]:
- the OS, its release and the kernel;
- whether the host reaches Percona's repository (`REPO_URL`);
- install readiness: the package manager, and the free space at the default data path `/var/lib/mongo`, or its nearest existing parent, whatever data path an install will ask for (`payload/probe.py:86,909`);
- each `mongod` or `mongos` process, its argv and config path, and the installed version;
- `mongod` and `mongos` processes that PMM has no service for (`payload/probe.py:173`);
- with `PROBE_DATABASE` on, the replica set name and whether the member is an arbiter from `hello`, and the running version from `buildInfo`; no member state is stored (`payload/probe.py:679-689`, `app/extensions/apps/om_inventory/service.py:351-358`). Both run without credentials and without TLS, against the node's PMM name, or its address, and the service port: the connection string carries only `directConnection` and the timeouts (`payload/probe.py:513-533`, `app/extensions/apps/om_inventory/dispatch.py:368`). A `mongod` that requires TLS therefore gives neither, and its record fails as `database_unreachable` or `database_error`. Each command runs on its own: a refused `buildInfo` is recorded, the running version stays unset, and the record stays ok (`payload/probe.py:591-601`). A server from 8.1 with authorization refuses `buildInfo` [I: the payload's comments, `payload/probe.py:26-28,539-542`].

**Concurrency.** One scan of a host at a time. A request that overlaps a running scan gets 409 (`app/extensions/apps/om_inventory/api_routes.py:544-608`) [V]. Two requests that arrive together can both be accepted; then one of them runs and the other ends `skipped` (`app/extensions/apps/om_inventory/crud.py:723-748`, `service.py:1371-1381`) [V]. A running scan renews a lease every 30 s. A scan no longer blocks a new one once it has not renewed its lease for 2 min, once it has waited 15 min for a worker to start it, or once it has run longer than `STALE_RUN_AFTER`; it is then set to `failed` (`app/extensions/apps/om_inventory/crud.py:46-51,628-655,707-724`, `service.py:112`, `config.py:214-216`) [V]. That happens only when a trigger, a switch-on or a starting scan checks for conflicts (`api_routes.py:594,706`, `service.py:1371`) [V]. Until then the scan reads `running`, and the scan buttons on Nodes and Automations stay disabled while any listed scan is running (`ui/packages/plugins/om/src/inventoryHooks.ts:309-312`) [V].

**Failure codes** for a host or service: `dispatch_rejected`, `not_started`, `timed_out`, `blocked`, `environment_setup_failed`, `scan_crashed`, `scan_lost`, `no_output`, `database_unreachable`, `database_auth_failed`, `database_error`, `unknown` (`app/extensions/apps/om_inventory/models.py:172-183`, `api/om/v1/om.proto:451-476`) [V]. `database_auth_failed` is no longer produced: scans offer no credentials, and the code stays only because stored rows may hold it (`app/extensions/apps/om_inventory/models.py:164-166`, `app/extensions/apps/om_inventory/service.py:241-255`) [V].

### 7.4 Install eligibility

`ListInventoryHosts` adds to each host what pmm-managed knows: whether its pmm-agent is connected, whether it is PMM Server's node, the MongoDB versions it supports, and whether an install can target it (`managed/services/om/inventory.go:60-147,1188-1214`, `api/om/v1/om.proto:529-601`) [V].

A host is not eligible when any of these holds (`managed/services/om/inventory.go:1216-1273`) [V]:

| Reason | Kind |
|---|---|
| It is the node PMM Server runs on | by design |
| `om_inventory` holds a MongoDB service row for it (`inventory.go:1224`). The row goes only when someone forgets it ([§7.6](#76-forget)), so a host stays blocked after its service is removed from PMM | by design |
| A scan found a `mongod` or `mongos` that PMM has no service for (`payload/probe.py:173`, `inventory.go:1227-1228,1275-1281`) | by design |
| A scan found MongoDB installed | by design |
| PMM Client is not installed or not connected | fault |
| Its executor host does not answer, or cannot run jobs | fault |
| Its OS release is not reported or not supported, or PMM cannot read the supported releases ([§11](#11-support-matrix)) | by design only when unsupported |
| PMM has no address for it | fault |

`automation_eligible` is advisory. `TriggerHostBootstrap` checks most of these rules again ([§7.5](#75-install)), but not whether PMM Client is connected or PMM has an address for the node (`managed/services/om/inventory.go:565-580,649-666`) [V].

### 7.5 Install

**Accepting the request.** `TriggerHostBootstrap` checks, in this order (`managed/services/om/inventory.go:614-733`) [V]:
1. PMM Extensions and `om_bootstrap` are configured, otherwise `FailedPrecondition` (`:615-621`). Exactly one or three nodes (`:622-626`). The proto also requires them to be unique (`api/om/v1/om.proto:894-898`).
2. Member settings: every key must be one of the nodes; a delayed member needs priority 0 and no vote; a hidden member needs priority 0; at least one member votes and at least one can become primary (`managed/services/om/inventory.go:363-417`).
3. The administrator: a password needs a username; the username `pmm` is reserved; an empty password is generated; MongoDB must accept the password (`inventory.go:473-505`).
4. Each host is read from `om_inventory`.
5. No host may be one that is never a target ([§7.4](#74-install-eligibility)) (`inventory.go:589-611`).
6. The supported releases are read from `om_bootstrap` (`managed/services/om/install_support.go:55-77`).
7. Each host must have an executor host that is not reported unreachable or unhealthy, and a reported and supported OS release. All hosts must run the same distribution (`os_id`); their releases may differ (`inventory.go:505-579`).
8. The MongoDB version must be supported on every host. Only its major and minor count, here and in what is installed: a patch version is accepted and shown, but the host gets the newest package of that series (`install_support.go:136-163`, `app/extensions/apps/om_bootstrap/strategies/packages.py:213-231,966-978`).
9. pmm-managed creates the run in `om_bootstrap` with install method `packages` (`inventory.go:686-702`). `om_bootstrap` checks the request again and refuses more: a data or log path that is not absolute with at least two segments or that holds whitespace, a bind address with whitespace or control characters, an executor host name outside `^[A-Za-z0-9][A-Za-z0-9._-]{0,252}$`, and a non-voting member whose priority is not 0 (`app/extensions/apps/om_bootstrap/api_routes.py:124-126,135,178-183`, `app/extensions/apps/om_bootstrap/strategy.py:99,133,135-156`).
10. If `om_bootstrap` did not apply a requested setting, the run is cancelled and the request fails (`inventory.go:704-711`). The cancel is best effort: when it fails, only a log line says so, and the run goes on (`inventory.go:464-470`).
11. When an administrator is asked for, the run's credentials are stored, and a failure cancels the run. Otherwise the monitoring password and the keyFile are generated when the first step needs them ([§6.1](#61-pmm-managed)) (`managed/services/om/stepper.go:390-450`). When `environment` or `cluster` is set, the labels are stored; a failure there is only logged ([§6.1](#61-pmm-managed)) (`inventory.go:713-730`).

Neither pmm-managed nor `om_bootstrap` checks whether another running install uses a host, or whether the replica set name is already in use. A second install's `pre_check` refuses the host only once the first has installed `mongod` or written its configuration (`strategies/packages.py:284-304,887-895`). Only the Nodes page marks such a host busy (`inventory.go:614-702`, `app/extensions/apps/om_bootstrap/api_routes.py:464-561`, `ui/packages/plugins/om/src/NodesPage.tsx:249,859-879`) [V]. It reads the installs without a limit, so it gets the default 20, and an older running install does not mark its hosts busy (`NodesPage.tsx:859`, `ui/packages/plugins/om/src/inventoryHooks.ts:581-589`, `managed/services/om/inventory.go:905`) [V]. It also marks busy the hosts of a succeeded install whose `confirm_monitoring` has not succeeded (`ui/packages/plugins/om/src/api.ts:141-167`) [V].

The response carries the run id, and the generated administrator password, which is returned only here (`api/om/v1/om.proto:990-996`, `managed/services/om/inventory.go:732`) [V]. When the password was generated, the UI shows it in a dialog and opens Automations once the user confirms; otherwise it opens Automations at once (`ui/packages/plugins/om/src/BootstrapPage.tsx:527-537,617-620`) [V].

**The request** (`api/om/v1/om.proto:889-987`) [V]:

| Field | Rule |
|---|---|
| `node_ids` | 1 to 3, unique; the service accepts 1 or 3 |
| `replica_set_name` | 1 to 64 characters, `^[A-Za-z0-9_-]+$` |
| `mongodb_version` | required; a version the hosts support, of which only major and minor count |
| `environment`, `cluster` | optional labels for PMM |
| `data_path`, `log_path`, `port` (1 to 65535), `bind_ip` | required; the strings must not be empty. `om_bootstrap` also requires an absolute path of at least two segments, and accepts `..` segments (`app/extensions/apps/om_bootstrap/api_routes.py:135`) |
| `member_configs` | per node, keyed by node id: priority (up to 1000), votes, hidden, delay in seconds, bind IP |
| `admin_username` | at most 64 characters, `^[A-Za-z0-9._@-]*$` |
| `admin_password` | 8 to 128 characters, marked sensitive |

**Steps.** `om_bootstrap` plans every step when the run is created, and marks every step but `pre_check` as one that may be retried (`app/extensions/apps/om_bootstrap/api_routes.py:529-544`) [V]. The packages strategy plans (`app/extensions/apps/om_bootstrap/strategies/packages.py:742-760,1134-1148,1294-1300,1369-1391`) [V]:

| Phase | Steps, in order | Where |
|---|---|---|
| Host steps | `pre_check`, `configure_repository`, `install_package`, `distribute_keyfile`, `configure_mongod`, `start_service`, `verify` | each host |
| Run steps | `rs_initiate`, `create_admin_user` (when an administrator is asked for), `create_pmm_monitoring_user` | once, on the run's first host, after every host succeeded (`app/extensions/apps/om_bootstrap/api_routes.py:859-877`) |
| Finalize steps | `enable_auth` | each host, after every run step succeeded |
| Rollback steps | `stop_service`, `remove_config`, `remove_keyfile`, `purge_package`, `remove_data` | each host; recorded `skipped` without being dispatched on a host where a step before `install_package` has not succeeded (`app/extensions/apps/om_bootstrap/api_routes.py:934-944`, `strategies/packages.py:1438-1461`) |

pmm-managed adds one more finalize step of its own, `confirm_monitoring`, shown per host. It is computed on each read and never stored: pending until the install has succeeded, then running until the host's `om_inventory` row has a service, then succeeded. It stays pending on an install that did not succeed, and reads running again if the service leaves `om_inventory`, or whenever PMM cannot read `om_inventory` (`managed/services/om/inventory.go:994-1020`) [V].

**`pre_check`** refuses a host when (`strategies/packages.py:838-915`) [V]:
- its OS release is not supported for the version;
- the package manager is missing, or `curl` on Ubuntu;
- a `mongod` is on `PATH`, in `/usr/local/bin` or in `/opt/*/bin`;
- `/etc/mongod.conf` exists, or the data directory is not empty;
- less than 5 GiB is free where the data directory will be;
- something listens on the port;
- the host cannot resolve the name of every member.

**What an install sets up** [V]:
- Members authenticate to each other with a keyFile at `/etc/mongod.key` (`strategies/packages.py:71-75`), from the finalize step on. `distribute_keyfile` writes the file, but `configure_mongod` writes `mongod.conf` without a `security` block, so `mongod` uses neither the keyFile nor authorization yet (`strategies/packages.py:548-562,1060`).
- `mongod` always listens on `127.0.0.1` as well, unless the bind value already reaches it (`strategies/packages.py:262-271,554`).
- From `start_service` until `enable_auth`, the members run with no client authentication and no authentication between members, on the bind address and `127.0.0.1`. `rs_initiate` and the user steps connect without credentials (`strategies/packages.py:671-677`).
- Authorization and the keyFile are turned on in the finalize step `enable_auth`, after the users exist: it rewrites `mongod.conf` with the `security` block and restarts `mongod` (`strategies/packages.py:1294-1300,1329-1367`).
- That window has no end while the stepper does not advance the install: when the switch is off ([§7.1](#71-the-switch)), when the install is outside the newest 100 running ones, or when a rollback step has used up its attempts (Driving it, below). The PMM documentation describes this window and how to reduce exposure (`documentation/docs/use/mongodb-operations.md:170-178`) [I].
- PMM's monitoring user is `pmm`, with `clusterMonitor` and `read` on `local`. The administrator gets `root` (`strategies/packages.py:177-189`, `managed/services/om/stepper.go:43-46`).
- No TLS and no encryption at rest: `mongod.conf` holds only network, storage, security, replication, process and log settings (`strategies/packages.py:548-562`).
- Rollback leaves Percona's repository in place, and does not remove the log directory (`strategies/packages.py:1385-1391,1463-1543`).
- `install_package` writes the run's id to `/etc/mongod.om-bootstrap`. Every rollback step first checks that the marker holds this run's id, and does nothing when it does not, or when the marker is missing (`strategies/packages.py:726-736,977-978`).
- The marker is the only guard, and it does not cover every case:
  - Two installs on one host that both pass `pre_check` before either has installed anything write the marker in turn, the last one winning, and share `/etc/mongod.conf`, the keyFile, the data directory and the service. If the install whose id the marker holds rolls back, it can stop and remove the other install's member too, even after PMM has added it as a service (`strategies/packages.py:977-978`).
  - `pre_check` accepts an existing empty data directory, and `remove_data` deletes it (`strategies/packages.py:892-895,1542`).
  - The data path may contain `..` segments (see **The request**). `configure_mongod` creates the path and sets its owner to `mongod`, and `remove_data` deletes it, both as the operating system resolves it, which can be an existing directory elsewhere on the host (`strategies/packages.py:892-895,1063-1065,1542`).

**Driving it.** Every 15 s the stepper lists the newest 100 running and the newest 100 succeeded installs, skips those already registered, and advances each. An install outside those 100 is not advanced (`managed/services/om/stepper.go:29,82-126`, `managed/services/om/bootstrap_client.go:138-150`, `app/extensions/apps/om_bootstrap/api_routes.py:580-588`) [V]:
- It dispatches the next host step of each host, the next run step once every host has succeeded, and the finalize steps once every run step has succeeded (`stepper.go:128-160`, `managed/services/om/bootstrap_decision.go:42-116`). So each step takes at least one tick.
- Each step has a time limit on the host. A run has no deadline: a step whose task never ends keeps the run `running` (`app/extensions/apps/om_bootstrap/dispatch.py:176-183`, `app/extensions/apps/om_bootstrap/reconcile.py:160-178`).
- A failed step is dispatched again once, on the next tick. `pre_check` is not retried (`bootstrap_decision.go:24-32`, `strategies/packages.py:1427-1436`).
- When a step has used up its attempts, or an abort was requested, every host rolls back (`bootstrap_decision.go:205-213`).
- When every host's rollback is done, pmm-managed finishes the run as `rolled_back` (`stepper.go:129-133`).
- A rollback step that has used up its attempts is not dispatched again, and the later rollback steps of that host, `remove_data` included, never run. The run then stays `running`, and nothing in the API resumes or finishes it (`bootstrap_decision.go:76-93`, `stepper.go:129-142`).
- A dispatch that PMM Extensions cannot hand to the executor counts as a failed attempt (`app/extensions/apps/om_bootstrap/api_routes.py:431-447`). So two refused dispatches, one tick apart, use up a step's attempts in about 15 s, a forward step's as well as a rollback step's.
- The stepper logs that an operator must intervene on every tick while a host's rollback has started and is not done, also while a rollback step is simply running (`stepper.go:137-140`).
- The rollback does not wait for forward steps that are still running on other hosts. When it starts because a step used up its attempts, nothing tries to stop them either; only an abort asks PMM Extensions to stop the steps in flight (`managed/services/om/bootstrap_decision.go:205-213`, `managed/services/om/inventory.go:933`). On both distributions, `purge_package` ignores a failed removal (`|| true`), so a removal that fails while `install_package` still runs is not reported. `remove_data` then removes the marker, and the run can end `rolled_back` with Percona Server for MongoDB installed (`strategies/packages.py:1517-1533`).
- When the run is read, `om_bootstrap` marks it `succeeded` once every host, run and finalize step has succeeded or been skipped, unless an abort was requested (`app/extensions/apps/om_bootstrap/reconcile.py:284-291,353-387`).

**After success** (`managed/services/om/stepper.go:219-271`, `managed/services/om/bootstrap_register.go:36-109`) [V]:
- On every tick, pmm-managed first blanks the run's keyFile while one is stored ([§6.1](#61-pmm-managed)) (`managed/services/om/stepper.go:326-337`).
- pmm-managed adds each member to PMM as service `<executor host>-mongod`, at the PMM node's address and the run's port, without checking the connection, with the labels environment, cluster and replication set, and a `mongodb_exporter` that pushes metrics, using the monitoring user. A node that already has a MongoDB service in PMM gets nothing new and counts as added (`bootstrap_register.go:53-92`).
- It finds the node by executor host in `om_inventory`, not by the node id the request gave. When two rows share an executor host, such as a node that PMM registered again ([§7.6](#76-forget)), the last in name and node id order wins, and an old row makes the registration fail on every tick (`managed/services/om/inventory.go:746-758`, `stepper.go:236-246`, `bootstrap_register.go:44-50`).
- In the same tick, it asks PMM Extensions to sync PMM's inventory and scans the hosts that show no service yet; the sync runs in the background, so the scan can miss the service. At most one sync every 45 s and one scan of a host every 30 s. It retries this for up to 5 min after the run finished, and for longer while a host cannot be added (`stepper.go:33-41,253-266`, `managed/services/om/inventory.go:770-774,830-847`).
- Once every host is added to PMM, and either each shows a service in `om_inventory` or those 5 min have passed, it records the run as registered, deletes the run's stored secrets and stops looking at it. A delete that fails is retried by a later tick's check of the other rows ([§6.1](#61-pmm-managed)) (`managed/services/om/stepper.go:381-387`). A host that cannot be added is retried on every tick while the install is among the newest 100 succeeded ones (`managed/services/om/stepper.go:103-126,349-375`).

```mermaid
stateDiagram-v2
  [*] --> running: POST runs (planned)
  running --> succeeded: every step succeeded
  succeeded --> registered: pmm-managed added the services
  running --> rolling_back: a step used up its attempts, or abort
  rolling_back --> rolled_back: every host rolled back
  registered --> [*]
  rolled_back --> [*]
```

`rolling_back` is not a stored status: the run stays `running` while rollback steps run. `registered` is `registered_at` in pmm-managed's `om_bootstrap_run_configs`, whose row is created then if the install had no labels (`managed/models/om_bootstrap_run_config_helpers.go:52-66`) [V]. The API does not show `registered`: such a run reads `succeeded` (`managed/services/om/inventory.go:1022-1049`) [V]. `failed` exists in the API, and the stepper on main does not set it (`managed/services/om/stepper.go:131,210-211`) [V].

**Abort.** `POST .../bootstrap-runs/{run_id}:cancel` records `cancel_requested` and tries to stop the steps in flight. It is idempotent while the run runs, and steps are stopped only on the first request. A run that is no longer running cannot be aborted: the request gets 409. The rollback itself is the stepper's decision (`app/extensions/apps/om_bootstrap/api_routes.py:1050-1099`) [V]. The dispatch routes do not check `cancel_requested`, so a step dispatched just after an abort runs on (`app/extensions/apps/om_bootstrap/api_routes.py:744-954`) [V]. pmm-managed also aborts a run itself when a step's stored secret is gone: the administrator password when `create_admin_user` is due, or the keyFile and the monitoring password when `distribute_keyfile` or `create_pmm_monitoring_user` is due after one of them has been dispatched ([§6.1](#61-pmm-managed)). It then dispatches nothing more for the run on that tick, and a cancel that fails is asked for again on the next tick. Such a run, like one aborted by an operator, ends `rolled_back` with the reason that an operator requested cancellation (`managed/services/om/stepper.go:241-260,264-279,300-315,390-433`, `managed/services/om/inventory.go:464-470`, `managed/services/om/bootstrap_decision.go:147-149`) [V]. The stepper starts the rollback on its next tick and does not wait for a step that is still running, such as one that could not be stopped (`app/extensions/apps/om_bootstrap/api_routes.py:1002-1047`, `managed/services/om/bootstrap_decision.go:76-93,205-208`, `managed/services/om/stepper.go:225-238`) [V].

### 7.6 Forget

**Remove duplicate entry** on Nodes forgets a host: it deletes the host's row in `om_inventory`, and with it the rows of its services. `DELETE .../services/{id}` deletes one service's row and leaves its host; no UI control calls it (`ui/packages/plugins/om/src/inventoryHooks.ts:617`). Neither changes PMM's inventory (`app/extensions/apps/om_inventory/api_routes.py:441-486`, `app/extensions/apps/om_inventory/crud.py:450-480`) [V]. Nodes does not offer the action on PMM Server's node, nor while the host is in an install in flight; the API checks neither (`ui/packages/plugins/om/src/NodesPage.tsx:949-952,1057,1070`) [V]. A host that is still in PMM's inventory, with an executor host or a MongoDB service, comes back with the next scan of every host; a scan of that node alone is refused with 404 until then (`app/extensions/apps/om_inventory/enumeration.py:186-194`, `app/extensions/apps/om_inventory/service.py:758-762`, `api_routes.py:586-590`) [V]. Nothing removes a row by itself. A node that PMM registers again under a new id gets a second row, and the old one stays until it is forgotten (`app/extensions/apps/om_inventory/crud.py:311-317,450-480`) [V].

---

## 8. How work runs on hosts

Both apps send their work to hosts as Nomad jobs, through PMM Extensions' task service. That path is described in [PMM-15976 §3.1](../PMM-15976-script-runs/spec.md#31-nomad-in-pmm-today) and [§8](../PMM-15976-script-runs/spec.md#8-pmm-extensions).

| App | Task kind | How | Source [V] |
|---|---|---|---|
| `om_inventory` | `run-python` | One job per executor host. Its prestart task creates a venv and installs `pymongo>=4.6,<5` from PyPI on every scan. The payload is a Python script that reads its config from Nomad meta and writes one JSON line per record | `app/extensions/apps/om_inventory/dispatch.py:629-641,762-784`, `app/tasks/db/seed.py:474-509`, `payload/probe.py:943-1012` |
| `om_bootstrap` | `exec-artifact` | One job per step and host, run as `sudo bash`. PMM Extensions writes each step's script and the host downloads it. The script runs with `set -eu` under coreutils `timeout`, with a limit per step | `app/extensions/apps/om_bootstrap/dispatch.py:88-93,176-183,294-331`, `app/tasks/db/seed.py:552-624` |

- Steps that need a secret (`distribute_keyfile`, `create_pmm_monitoring_user`, `create_admin_user`) receive it from pmm-managed with the dispatch (`managed/services/om/stepper.go:273-302`) [V].
- Dispatch is fire and forget. `om_bootstrap` learns a step's result only when one run is read, as the stepper does every 15 s, by reading the task's history; listing runs does not do this (`app/extensions/apps/om_bootstrap/dispatch.py:294-300`, `app/extensions/apps/om_bootstrap/api_routes.py:605-610,631-636`) [V]. A task history it cannot read leaves the step `running` (`app/extensions/apps/om_bootstrap/reconcile.py:160-178`) [V].
- The PMM documentation lists what a host needs for scans and installs: PMM Client 3.2.0 or later from a package, pmm-agent as root, writable cgroups, the `iproute` package, `python3` with `venv`, access to PyPI, outbound port 4647 to PMM Server, HTTPS to `/extensions` on PMM Server for installs, and HTTPS to Percona's repository and the OS package mirrors (`documentation/docs/use/mongodb-operations.md:61-77`) [I]. The code also needs `ps` and `gzip` on the host, coreutils `timeout` and GNU `xargs` for installs, and, with `PROBE_DATABASE` on, the node's PMM name or address must reach the service port from the host itself (`payload/probe.py:364`, `app/tasks/db/seed.py:508,597`, `app/extensions/apps/om_bootstrap/dispatch.py:176-183`, `app/extensions/apps/om_inventory/dispatch.py:368`) [V].

---

## 9. Settings, defaults and limits

**`om_inventory` settings**, class `OmInventorySettings`, under `EXTENSIONS.OM_INVENTORY` (`app/extensions/apps/om_inventory/config.py:93-216`) [V]:

| Setting | Default | Range | Line |
|---|---|---|---|
| `ENABLED` | false; follows the switch | - | `:199` |
| `AUTO_SCAN` | true | - | `:200` |
| `SCHEDULE` | 10 min | 10 min to 1 day, in minutes, hours or days, or none for no scheduled scan (`app/extensions/apps/om_inventory/app.py:58-63`) | `:201-203`, `:46-66` |
| `PROBE_DATABASE` | true | - | `:204` |
| `REPO_URL` | Percona's packaging key on `repo.percona.com` | an HTTP or HTTPS URL | `:205-207` |
| `REPO_TIMEOUT` | 8 s | 2 to 30 | `:208` |
| `CONNECT_TIMEOUT` | 5 s | 1 to 30 | `:209` |
| `TASK_TIMEOUT` | 180 s | 60 to 300 | `:210` |
| `POLL_INTERVAL` | 3 s | 1 to 30 | `:211` |
| `MAX_CONCURRENT_PROBES` | 4 | 1 to 8 | `:212` |
| `RUN_RETENTION` | 50 runs, pruned after each completed scan; a running scan is never pruned | 10 to 1000 | `:213` |
| `STALE_RUN_AFTER` | 4 h | above 0, up to 1 day | `:214-216` |

- Two cross-field rules: twice the sum of `REPO_TIMEOUT` and `CONNECT_TIMEOUT` must not exceed `TASK_TIMEOUT`, and `STALE_RUN_AFTER` must exceed `TASK_TIMEOUT` (`config.py:186-197`) [V].
- A change to `ENABLED`, `AUTO_SCAN` or `SCHEDULE` reseeds the schedule (`app/extensions/apps/om_inventory/app_owned_settings.py:30-38`) [V].
- pmm-managed accepts at most 100 fields and 10 levels of nesting in one save (`managed/services/om/inventory.go:1092-1116`) [V].

**Fixed values** [V]:

| Value | Where enforced | Source |
|---|---|---|
| Topology collection every 30 s; stale after 5 min; 100 runs kept | pmm-managed | `managed/services/om/service.go:41-47` |
| Topology run list: default 25, at most 100 | pmm-managed | `service.go:45-46`, `api/om/v1/om.proto:347-351` |
| Metrics window 24 h | pmm-managed | `managed/services/om/catalog.go:57-59` |
| Scan and install lists: default 20, at most 100 | pmm-managed | `managed/services/om/inventory.go:45-47,903-906`, `api/om/v1/om.proto:813-826,1103-1109` |
| Nodes per scan request: at most 1000 | API | `api/om/v1/om.proto:864-869` |
| Stepper tick 15 s; after an install, scans for its services for 5 min from the run's finish | pmm-managed | `managed/services/om/stepper.go:29,33` |
| Attempts per step: 2; `pre_check`: 1 | pmm-managed | `managed/services/om/bootstrap_decision.go:24-32` |
| Inventory sync debounce 45 s; scoped scan debounce 30 s | pmm-managed | `managed/services/om/inventory.go:770,774` |
| Members per install: 1 or 3 | pmm-managed and `om_bootstrap` | `inventory.go:622-626`, `app/extensions/apps/om_bootstrap/api_routes.py:117-119,489-493` |
| Member priority 0 to 1000 | API and `om_bootstrap` | `api/om/v1/om.proto:956-987`, `app/extensions/apps/om_bootstrap/strategy.py:129` |
| Free space for data: 5 GiB | `om_bootstrap` `pre_check` | `strategies/packages.py:172` |
| Wait for `mongod` to answer: 60 s; one ping 10 s | `om_bootstrap` | `strategies/packages.py:158-163` |
| Wait for a primary before creating the administrator or the monitoring user: 30 s | `om_bootstrap` | `strategies/packages.py:201,657-678` |
| Time limit of a step on the host: each step sets its own, from 30 s, the default and `pre_check`'s, to 300 s for `install_package`; the steps that start or query `mongod` allow 60 s or more | `om_bootstrap` | `strategies/packages.py:234,654,710,949,979,1099,1118,1366,1471,1533,1543` |
| Generated monitoring password 24 bytes, keyFile 756 bytes, base64; a generated administrator password comes from Go's `crypto/rand.Text` | pmm-managed | `managed/services/om/stepper.go:51-54`, `managed/services/om/inventory.go:485-488` |
| Scan run lease 2 min, renewed every 30 s; a scan that has not renewed it, or that no worker started within 15 min, is failed when the next scan request checks for conflicts ([§7.3](#73-scans)) | `om_inventory` | `app/extensions/apps/om_inventory/crud.py:46-51,628-655,707-724`, `service.py:112` |
| Payload command timeout 15 s | scan payload | `payload/probe.py:92` |

---

## 10. Access

**In PMM** (`managed/services/grafana/auth_server.go:73-80,129,173-182`) [V]:
- Every path under `/v1/om` needs at least the viewer role.
- These need admin: starting a scan, forgetting a host or service, saving or resetting settings, starting and aborting an install. The rule's comment gives the reason: an install runs root commands on hosts and creates a root database user (`auth_server.go:180`). The root user is created only when the request names an administrator ([§7.5](#75-install)).
- The Fleet **Refresh**, `POST /v1/om/topology/runs:collect`, needs the viewer role, like the reads.
- The menu entry shows for any signed-in user while the switch is on. Anonymous visitors are turned away ([§4](#4-ui-pages-and-routes)).

**In PMM Extensions** [V]:
- `om_inventory`: reads are open to any authenticated user; writes need admin. `PUT enabled` is open to the service principal only. `POST runs` admits an admin or the service principal (`app/extensions/apps/om_inventory/api_routes.py:441-442,471-472,544-608,661-715`, `app/extensions/api/router.py:94-101`).
- Saving or resetting a setting goes through PMM Extensions' own settings API, which needs admin (`app/extensions/api/routes/settings.py:98-103`).
- `om_bootstrap`: reads are open to any authenticated user. `POST runs` needs admin. Every dispatch, `:cancel` and `:finish` route needs admin and also admits the service principal (`app/extensions/apps/om_bootstrap/api_routes.py:464-466,704-709,763-768,821-826,884-889,957-959,1050-1052`).

Since a user's call carries the user's own credential ([§3.2](#32-authentication)), the rules of PMM Extensions above apply to it as well.

---

## 11. Support matrix

`om_bootstrap` holds the table, and serves it at `GET supported-releases` (`app/extensions/apps/om_bootstrap/releases.py:108-128`, `api_routes.py:567-577`) [V]:

| OS | Release match | Release | MongoDB 7.0 | MongoDB 8.0 |
|---|---|---|---|---|
| Ubuntu | exact `VERSION_ID` | 22.04 | yes | yes |
| Ubuntu | exact `VERSION_ID` | 24.04 | yes | yes |
| Rocky Linux | major version | 8 | yes | yes |
| Rocky Linux | major version | 9 | yes | yes |
| Rocky Linux | major version | 10 | no | yes |

- The OS comes from `ID` and `VERSION_ID` of `/etc/os-release`, as the scan reads it for eligibility and as `pre_check` reads it again on the host (`app/extensions/apps/om_inventory/payload/probe.py:150-163`, `managed/services/om/install_support.go:79-101`, `strategies/packages.py:339-345`) [V]. Only Ubuntu and Rocky Linux exist as targets (`app/extensions/apps/om_bootstrap/strategy.py:87-91`) [V].
- Only the `packages` install method is implemented. `docker` and `podman` are named and refused (`strategy.py:72-84`, `app/extensions/apps/om_bootstrap/strategies/__init__.py:30-50`) [V]. pmm-managed always asks for `packages` (`managed/services/om/inventory.go:686-702`) [V].
- pmm-managed reads the table for eligibility and for the versions it offers (`managed/services/om/install_support.go:31-163`) [V]. When it cannot read the table, it blocks installs onto every node and says why (`install_support.go:55-77,106-120`) [V].
- The table is fixed in the code, and `pre_check` refuses a release it does not list, even when the repository serves builds for it (`releases.py:108-128`, `strategies/packages.py:308-356`) [V]. Its comment says it follows Percona's release lifecycle for MongoDB [I: `releases.py:16-22`].
- MongoDB versions are matched on major and minor (`releases.py:144-150`, `install_support.go:156-163`) [V]. A patch version is accepted, and the install takes the newest build of that major and minor ([§7.5](#75-install)) [V].
- The table has no CPU architecture. Scans record it, and neither eligibility nor `pre_check` reads it [V].

---

## 12. Tests

Counted at the pinned commits [V].

| Area | Where | Count |
|---|---|---|
| pmm-managed `om` service | `managed/services/om/*_test.go`: `inventory_test.go` (24), `service_test.go` (19), `bootstrap_decision_test.go` (13), `caller_credential_test.go`, `extensions_client_test.go`, `sources_test.go` (5 each), `stepper_test.go`, `store_test.go` (4 each), `extensions_connection_test.go`, `install_support_test.go`, `projection_test.go` (3 each), `facts_test.go`, `inventory_client_test.go`, `probe_source_test.go`, `stepper_secrets_test.go` (2 each), `bootstrap_register_test.go` (1) | 97 `Test` functions |
| The switch in settings | `managed/services/server/server_test.go`, with `mock_om_service_test.go` | - |
| Access rules | `managed/services/grafana/auth_server_test.go` | - |
| pmm-managed models | `managed/models/om_helpers_test.go`, `managed/models/om_bootstrap_secret_helpers_test.go`, and `TestMigrateEncryptionOmBootstrapSecrets` and `TestMigrateEncryptionOmBootstrapSecretsWrongKey` in `managed/models/encryption_migration_test.go:673,739` | - |
| UI outside the plugin | `ui/apps/pmm/src/om/OmPage.test.tsx`, `ui/apps/pmm/src/pages/settings/components/advanced/AdvancedSettingsForm.openManager.test.tsx`, and the Operations block of `ui/apps/pmm/src/contexts/navigation/navigation.provider.test.tsx` | - |
| UI | `ui/packages/plugins/om/tests/`: pages, Fleet tabs, the install form, the election plan, scan progress, run summaries, the API client, accessibility of tabs | 38 files, 485 `it` and `it.each` calls |
| API tests | `api-tests/` in percona/pmm | none for `/v1/om` |
| `om_inventory` | `tests/app/extensions/apps/om_inventory/`: config and config API, dispatch, enumeration, estate API and upserts, host and database probe, install readiness, interrupted runs, mapping, release, repository reachability, scoped refresh, switch gate, unregistered mongods, a migration test, a contract test | 414 `test_` functions |
| `om_bootstrap` | `tests/app/extensions/apps/om_bootstrap/`: API routes, contract, dispatch, persistence, reconcile, releases, strategy, the packages strategy | 252 `test_` functions |
| `shared/om` | `tests/app/extensions/apps/shared/test_om_task_failure.py`, which covers `app/extensions/apps/shared/om/` | 9 `test_` functions |
| Role gate | `tests/app/api/test_role_gate.py`, whose table of routes includes those of `om_inventory` and `om_bootstrap` | - |
| Snapshots | `tests/app/extensions/snapshots/openapi/om_*.json`, `tests/app/extensions/snapshots/schema/om_*.json` | 4 files |

End-to-end tests are in percona/pmm-qa, outside the two repositories this document reads.

---

## 13. Decisions

As built. Each row records a choice the code makes and the ticket that made it.

| # | Decision | Record |
|---|---|---|
| D1 | Off by default, behind one switch, which gates pmm-managed's API, the collection, the stepper and `om_inventory`'s scans; `om_bootstrap` does not read it. Settings turns it on only when `om_inventory` answers; `PMM_ENABLE_OM` sets it without that check | `managed/models/settings.go:39`, `managed/services/server/server.go:140-164,612-638`; [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299) |
| D2 | pmm-managed builds the topology from its own inventory and metrics. Scans add on-host facts, and fill in the running version and the replication set, read from the database, when those sources have none | `managed/services/om/facts.go:92-117`; [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299), [PMM-15326](https://perconadev.atlassian.net/browse/PMM-15326) |
| D3 | pmm-managed drives every install; `om_bootstrap` plans, dispatches and records step results, marks a run succeeded, and skips the rollback of a host its run did not install on; it decides no next step, retry or rollback | `app/extensions/apps/om_bootstrap/api_routes.py:529-544,934-944`, `reconcile.py:284-291`; [PMM-15347](https://perconadev.atlassian.net/browse/PMM-15347) |
| D4 | Replica sets of one or three members, from packages, on Ubuntu and Rocky Linux, keyFile between members from the finalize step on, no TLS | `managed/services/om/inventory.go:622-626`, `strategies/packages.py:548-562,1329-1367`; [PMM-15347](https://perconadev.atlassian.net/browse/PMM-15347) |
| D5 | A failed step is retried once, except `pre_check`; then every host rolls back; rollback acts only on hosts whose marker holds the run's id, which does not cover every case ([§7.5](#75-install)) | `bootstrap_decision.go:24-32`, `strategies/packages.py:726-736,1427-1437`; [PMM-15347](https://perconadev.atlassian.net/browse/PMM-15347) |
| D6 | Viewers, editors and admins may view and start a collection run; every other change needs admin | `auth_server.go:73-80,129,173-182`; [PMM-15825](https://perconadev.atlassian.net/browse/PMM-15825) |
| D7 | A user's call carries the user's own credential, and Basic sign-in is refused; pmm-managed's own work, a collection started by **Refresh** included, uses the shared token | `caller_credential.go:40-90`; [PMM-15699](https://perconadev.atlassian.net/browse/PMM-15699), [PMM-15861](https://perconadev.atlassian.net/browse/PMM-15861) |
| D8 | Install only onto OS releases Percona supports for the version, read from one table in `om_bootstrap` | `releases.py:108-128`, `strategies/packages.py:308-356`; [PMM-15797](https://perconadev.atlassian.net/browse/PMM-15797) |
| D9 | Scans connect to MongoDB without credentials and without TLS | `payload/probe.py:513-533`; [PMM-15974](https://perconadev.atlassian.net/browse/PMM-15974) |
| D10 | `AUTO_SCAN` pauses only the scheduled scan and the scan the switch asks for | `app/extensions/apps/om_inventory/service.py:1267-1280`, `app/extensions/apps/om_inventory/app.py:40-70`; [PMM-15860](https://perconadev.atlassian.net/browse/PMM-15860) |

There are no open points. This folder records what is built.

---

## 14. Known limits

Functional limits of what is on main.

- **Installs.** One or three members only. No sharded cluster, no standalone, no arbiter, no mix of distributions in one install, no choice of patch version ([§7.5](#75-install)) [V]. PMM accepts a second install on a host while the first still runs; only the Nodes page's busy mark refuses it beforehand. The second install's `pre_check` refuses the host once the first has installed `mongod` or written its configuration, so two installs run together only when both pass `pre_check` first (`strategies/packages.py:284-304,887-895`) [V]. Nothing checks for a replica set name already in use [V]. A run has no deadline, and install runs are never deleted ([§6.2](#62-pmm-extensions)) [V].
- **Security options.** No TLS and no encryption at rest ([§7.5](#75-install)) [V]. The documentation lists steps to reduce exposure while an install runs (`documentation/docs/use/mongodb-operations.md:170-178`) [I].
- **Lifecycle.** No uninstall, upgrade, restart, stop, scaling or reconfiguration of an installed replica set. No backup. The API has none of these (`api/om/v1/om.proto:1172-1413`) [V].
- **Health.** The API gives no health verdict: `ClusterHealth` is always unspecified. The Fleet page derives one from the members' status ([§7.2](#72-topology-and-fleet)) [V].
- **Fleet scope.** Fleet shows only services registered in PMM. A `mongod` without a PMM service shows only on Nodes, as unregistered ([§7.3](#73-scans)) [V].
- **Database facts.** Scans read nothing from the database of a `mongod` that requires TLS ([§7.3](#73-scans)) [V]. They do not read the running version of MongoDB 8.1 or later with authorization ([§7.3](#73-scans)) [I].
- **Member reachability.** Before `rs_initiate`, nothing checks that members reach each other on the MongoDB port. `pre_check` checks only that each host resolves every member's name to an IPv4 address, so a host that resolves a member only to IPv6 fails it (`strategies/packages.py:438-470,912`) [V]; the documentation says the rest (`documentation/docs/use/mongodb-operations.md:153-156`) [I].
- **The `failed` install status** is never set by the stepper on main ([§7.5](#75-install)) [V].
- **Rollback.** The host's marker is the only guard of a rollback, and it does not cover two installs on one host, an existing empty data directory, or a data path with `..` segments. A rollback step that uses up its attempts stops its host's rollback for good, and nothing resumes it ([§7.5](#75-install)) [V].
- **Deployments.** The documentation says Operations for MongoDB is not supported on AMI, PMM HA, or with an external PostgreSQL (`documentation/docs/use/mongodb-operations.md:21`) [I]. The topology collection and the stepper run only on the HA leader ([§3](#3-components-and-how-they-connect)) [V].
- **Hosts.** Work reaches hosts only through Nomad: Nomad must be enabled in PMM Server and port 4647 published (`documentation/docs/use/mongodb-operations.md:26-27`) [I].
- **The install API** is labelled a proof of concept in the proto ([§5](#5-the-api)) [V].

---

## 15. Work in flight

Designs that will change what this document describes. They are not on main. [D]

- **Managed clusters**, [PMM-15859](https://perconadev.atlassian.net/browse/PMM-15859): proposed in [Percona-Lab/pmm-specs pull request 33](https://github.com/Percona-Lab/pmm-specs/pull/33), folder `PMM-15859-managed-clusters/`.
- **MongoDB backup**, [PMM-15383](https://perconadev.atlassian.net/browse/PMM-15383): proposed in [Percona-Lab/pmm-specs pull request 34](https://github.com/Percona-Lab/pmm-specs/pull/34), folder `PMM-15383-backup/`.
- **Script runs in pmm-agent, and the removal of Nomad**, [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976): [`../PMM-15976-script-runs/`](../PMM-15976-script-runs/README.md). It replaces the Nomad path of [§8](#8-how-work-runs-on-hosts).
- **Stored install secrets**, [PMM-16041](https://perconadev.atlassian.net/browse/PMM-16041): percona/pmm pull request 6525, not merged. [§5](#5-the-api), [§6.1](#61-pmm-managed), [§7.5](#75-install) and [§12](#12-tests) already describe it at its head, as the **Code base** line says, and the [README](README.md) maps it.

When one of them merges, this folder is updated in the same window ([README.md](README.md)).

---

## 16. Not in scope

- The design of PMM Extensions itself: its task service, its executors, its settings framework, its own inventory sync.
- PMM's Nomad server and clients. [PMM-15976](../PMM-15976-script-runs/spec.md#31-nomad-in-pmm-today) describes them.
- PMM's general authentication and role model, beyond the rules for `/v1/om`.
- The MongoDB monitoring that PMM has without this feature: `mongodb_exporter`, its dashboards, Query Analytics.
- End-to-end tests in percona/pmm-qa.
- Branches other than `main`, including `PMM-15859-managed-clusters`, apart from the pull request heads that the **Code base** line names.

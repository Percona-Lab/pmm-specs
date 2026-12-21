# Operations for MongoDB on main: as built (PMM-15299)

- **Date:** 2026-12-17
- **Epic:** [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299), "MongoDB Clusters Overview [Phase 1, MongoDB Operations MVP]". Phase 2 is [PMM-15350](https://perconadev.atlassian.net/browse/PMM-15350). The PMM Extensions side belongs with [PMM-15254](https://perconadev.atlassian.net/browse/PMM-15254).
- **Code base:** percona/pmm `main` at `22e4425987` (2026-12-17) and percona/pmm-extensions `main` at `32ba6094df` (2026-12-17). Line numbers refer to those commits; re-check them before you edit, because both move. Paths that start with `api/`, `managed/`, `ui/`, `build/` or `documentation/` are in percona/pmm. Paths that start with `app/`, `tests/`, `sidecar/`, `settings.yaml` or `CHANGELOG.md` are in percona/pmm-extensions.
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

Operations for MongoDB shows every MongoDB service PMM monitors, grouped into clusters, and installs Percona Server for MongoDB replica sets on nodes that run PMM Client and no MongoDB.

**What a user can do on main.**
- See every monitored MongoDB service by environment and cluster, with its state, versions, replication lag, oplog window, CPU and free connections (**Fleet**) [V].
- See every PMM node that has a MongoDB service or an executor host, what the latest scan found on it, and whether an install can target it (**Nodes**) [V].
- Scan one node or all nodes now, or let scans run on a schedule [V].
- Install a replica set of one or three members, MongoDB 7.0 or 8.0, from Percona's packages, on supported Ubuntu and Rocky Linux releases. PMM then monitors it [V].
- Abort an install. An aborted install, and one with a step that has used up its attempts, is rolled back on every host. A rollback step that uses up its attempts stops the rollback, and the install stays `running` ([§7.5](#75-install)) [V].
- Read the history of installs and scans (**Automations**), and change the scan settings (**Settings**) [V].

**Release status.** A developer preview. It first shipped in PMM 3.10.0, whose release notes call it an early-access feature (`documentation/docs/release-notes/3.10.0.md:130`) [I]. The page shows a banner that cannot be dismissed: "Developer preview: Operations for MongoDB is still under development and not recommended for production environments" (`ui/apps/pmm/src/om/OmPage.messages.ts:1-7`, `ui/apps/pmm/src/om/OmPage.tsx:30-88`) [V]. The menu entry carries a "Preview" badge (`ui/apps/pmm/src/contexts/navigation/navigation.utils.tsx:384-400`) [V].

**How it is switched on.** The switch is off by default (`managed/models/settings.go:39`) [V]. An admin turns it on under **Configuration > Settings > Advanced Settings**, "Operations for MongoDB" (`ui/apps/pmm/src/pages/settings/Settings.messages.ts:45-54`) [V], or PMM Server starts with `PMM_ENABLE_OM=1` (`managed/utils/envvars/parser.go:230-236`) [V]. In Settings it turns on only when pmm-managed can reach PMM Extensions; `PMM_ENABLE_OM=1` sets it at start without that check ([§7.1](#71-the-switch)). Until then the menu entry is hidden (`ui/apps/pmm/src/contexts/navigation/navigation.provider.tsx:74-76`) [V].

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
| pmm-managed, stepper | Advances every running install every 15 s, and registers the services of a finished one | `managed/services/om/stepper.go:29,58-160,217-271` [V] |
| PMM Extensions, `om_inventory` | Scans hosts on a schedule or on request, and stores hosts, services and scan runs | `app/extensions/apps/om_inventory/app.py:16-85`, `app/extensions/apps/om_inventory/service.py:16-31` [V] |
| PMM Extensions, `om_bootstrap` | Plans an install's steps, dispatches each one when pmm-managed asks, and records each step's result. It does not decide which step runs next, whether to retry, or when to roll back | `app/extensions/apps/om_bootstrap/api_routes.py:16-40`, `app/extensions/apps/om_bootstrap/reconcile.py:16-37` [V] |
| Hosts | Run scan payloads and install steps as Nomad jobs | `app/extensions/apps/om_inventory/dispatch.py:16-29`, `app/extensions/apps/om_bootstrap/dispatch.py:16-27` [V] |

Both apps are activated in the shipped side-car (`sidecar/settings.yaml:283-295`) [V]. Their tables live in the schema `om` of PMM Extensions' database (`sidecar/settings.yaml:158-162`, `settings.yaml:393-397`, `app/extensions/apps/shared/om/config.py:16-38`) [V].

The topology collection and the stepper run only on the HA leader, each as its own leader service (`managed/cmd/pmm-managed/main.go:1320-1332`) [V]. A request to collect on another node is refused with `FailedPrecondition` (`managed/services/om/service.go:283-291`) [V].

### 3.1 The connection to PMM Extensions

- **Address.** `--extensions-url` or `PMM_EXTENSIONS_URL` (`managed/cmd/pmm-managed/main.go:749-754`) [V]. When unset and `PMM_ENABLE_EXTENSIONS` is `1` or `true`, pmm-managed uses the side-car's address, `http://` and `PMM_EXTENSIONS_ADDRESS`, by default `pmm-extensions:9000`. With neither, PMM Extensions is not configured (`managed/services/om/extensions_connection.go:33-38,42-58`, `managed/utils/env/env.go:98-101`) [V].
- **Path.** Each app is called under `api/apps/<module>/`. Settings writes go to `api/extensions/admin/settings` (`managed/services/om/extensions_client.go:44-51`) [V].
- **Transport.** The client uses no proxy and follows no redirects (`managed/services/om/extensions_client.go:53-81`) [V]. The client cuts off every request at 10 s (`managed/services/om/extensions_client.go:57-60`, `managed/services/om/probe_source.go:62`) [V]. Each call to `om_inventory` and `om_bootstrap` also has a 15 s deadline; no single request in it runs past 10 s (`managed/services/om/inventory_client.go:34,166-168`, `managed/services/om/bootstrap_client.go:29`) [V].

### 3.2 Authentication

Mechanism only.

- **pmm-managed's own work** uses the shared token: the switch sync, the availability check, the topology collection and the stepper (`managed/services/om/caller_credential.go:40-43,57-60`, `managed/services/om/service.go:154,173,312,361`, `managed/services/om/stepper.go:59`) [V]. The token is `--extensions-token` or `PMM_EXTENSIONS_TOKEN`. When it is unset and pmm-managed uses the side-car's address above, pmm-managed derives it from a secret of the side-car. With `PMM_EXTENSIONS_URL` set, an unset token stays empty (`managed/services/om/extensions_connection.go:33-38,42-81`) [V]. A secret that is missing, unreadable or empty only logs a warning and leaves the token empty (`managed/services/om/extensions_connection.go:59-64,74-77`) [V]. This fails closed: pmm-managed then sends no token, PMM Extensions answers 401, and pmm-managed reports an internal error that names `PMM_EXTENSIONS_TOKEN` (`managed/services/om/inventory_client.go:223-230`) [V]. The availability check fails the same way, so Settings refuses to turn the switch on (`managed/services/om/service.go:147-158`) [V].
- **A user's request** is forwarded with that user's own credential (`managed/services/om/caller_credential.go:58-90`) [V]:
  - a bearer token, such as a service account token, is passed on as it is;
  - a Basic header that holds `api_key:<token>` or `service_token:<token>` is passed on as a bearer of that token (`managed/utils/auth/token.go:32-48`) [V];
  - a PMM session cookie (`pmm_session`) is exchanged at PMM Extensions' `api/oauth/session/exchange` for a bearer, which is cached and renewed after 80% of its lifetime (`managed/services/om/caller_credential.go:33-36,117-166`) [V];
  - a username and password (Basic) are refused, with a message that asks for a service account token (`managed/services/om/caller_credential.go:73-75`) [V].
- **PMM Extensions** guards every app route with an authenticated-user check at the mount. On top, it checks a minimum role per route for writes only; reads need only authentication (`app/api/deps.py:393-440`, [§10](#10-access)) [V].

---

## 4. UI pages and routes

The pages are mounted at `${PMM_NEW_NAV_PATH}/operations` (`ui/apps/pmm/src/lib/constants.ts:63`) [V]. The page loads only while the switch is on, and turns away anonymous visitors (`ui/apps/pmm/src/om/OmPage.tsx:58-82`) [V]. Routes are in `ui/packages/plugins/om/src/OmApp.tsx:56-81` and `ui/packages/plugins/om/src/constants.ts:42-49` [V].

| Route | Page | What it shows and does | API behind it [V] |
|---|---|---|---|
| (index) | Fleet | Tabs **Clusters** and **Services**. A summary, search and filters, grouping, columns that can be hidden. **Refresh** starts a collection run | `GET /v1/om/topology` (`topologyHooks.ts:74`), `GET /v1/om/inventory/services` (`inventoryHooks.ts:174`), `GET /v1/om/topology/runs` and `POST /v1/om/topology/runs:collect` from the Refresh button (`topologyHooks.ts:102-103,138`) |
| `nodes` | Nodes | Every host, with filters for unmonitored, monitored, failing and all; whether its executor host answers and can run jobs; why an install is blocked. Per row: **Scan**, **Install MongoDB**, and **Remove duplicate entry** (forget, [§7.6](#76-forget)) in the row's menu. For the page or the selected rows: **Scan all**, **Scan selected**, **Install MongoDB**, **Remove duplicate entries**. PMM Server's own node can be scanned; it has no row menu and cannot be selected | `GET /v1/om/inventory/hosts` (`inventoryHooks.ts:141`), `POST /v1/om/inventory/runs:trigger` (`:399`), `DELETE /v1/om/inventory/hosts/{node_id}` (`:434`), `GET /v1/om/inventory/bootstrap-runs` (`:587`) |
| `nodes/install` | Install | A wizard of three steps: Nodes, Configure, Review. Shown only to an admin; others see a read-only notice | `POST /v1/om/inventory/hosts:bootstrap` (`inventoryHooks.ts:488`), `GET /v1/om/inventory/hosts`, `GET /v1/om/topology` |
| `automations` | Automations | Tabs **Installs**, the newest 100, and **Scans**, filtered by period. An install expands to its steps per host, with **Abort**. **Scan all nodes** on the Scans tab starts a scan of every host. **Install MongoDB** in the header opens Nodes filtered to unmonitored nodes. Both are admin only (`AutomationsScansTab.tsx:308-335`, `AutomationsPage.tsx:265-277`) | `GET /v1/om/inventory/bootstrap-runs` (`inventoryHooks.ts:587`), `POST .../bootstrap-runs/{run_id}:cancel` (`:531`), `GET /v1/om/inventory/runs` (`:233`), `GET /v1/om/inventory/runs/{run_id}` (`:643`), `POST /v1/om/inventory/runs:trigger` (`:399`), `GET /v1/om/inventory/hosts` for the node names of an install's steps (`components/RunProgress.tsx:135`) |
| `settings` | Settings | Tabs General, Scanning and Advanced over the `om_inventory` settings. **Save** sends every changed setting, on all tabs, in one request; reset is per setting | `GET /v1/om/inventory/config` (`inventoryHooks.ts:666`), `PUT /v1/om/inventory/config` (`:699`), `DELETE /v1/om/inventory/config/overrides/{key}` (`:717`) |

Hook files are under `ui/packages/plugins/om/src/`. Page sources: `FleetPage.tsx:27-106`, `NodesPage.tsx:117-131,949-952,1012-1083,1134-1160,1239-1261`, `BootstrapPage.tsx:82-115`, `AutomationsPage.tsx:60,164,225,252-303`, `AutomationsScansTab.tsx:504`, `SettingsPage.tsx:29-85`, `components/ConfigForm.tsx:315-337,349-358` [V].

- The routes `services`, `hosts`, `hosts/bootstrap` and `inventory` redirect to the pages above (`ui/packages/plugins/om/src/constants.ts:58-63`) [V].
- Every write control except Fleet's **Refresh** works only for a user for whom `canMutate` is true, which is the admin flag (`ui/packages/extensions/api/src/auth-context.ts:57,67-69`) [V]. Others see most write controls disabled, with the tooltip "Admin role required", and some not at all (`ui/packages/plugins/om/src/components/AdminAction.tsx:35-75`) [V]. **Refresh** works for every role (`ui/packages/plugins/om/src/components/SyncButton.tsx:78-95`) [V].
- Fleet and Nodes also read `GET /v1/om/inventory/runs`, to show whether a scan is running and when the last one finished (`inventoryHooks.ts:309-310,356-357`) [V].
- `DELETE /v1/om/inventory/services/{service_id}` and `GET /v1/om/inventory/bootstrap-runs/{run_id}` have hooks that no page uses (`inventoryHooks.ts:547-556,617-621`) [V]. `GetTopologyRun`, `GetInventoryHost` and `GetInventoryService` have no caller in the UI [V].

**Install form defaults** (`ui/packages/plugins/om/src/BootstrapPage.tsx:82-115`, `ui/packages/plugins/om/src/constants.ts:525,534,542`, `ui/packages/plugins/om/src/installForm.ts:58-73`) [V]:

| Field | Default |
|---|---|
| MongoDB version | 7.0 when every selected node supports it, otherwise the newest version they all support |
| Data path | `/var/lib/mongo` |
| Log path | `/var/log/mongodb/mongod.log` |
| Port | 27017 |
| Cluster | the replica set name, when left blank (`BootstrapPage.tsx:465-468,591`) |
| Listen on | `own`: each member binds to its own address. The other choices are all interfaces (`0.0.0.0`) and a custom value |
| Administrator user | `admin`; the password is at least 8 characters, or generated |
| Free space | the form warns below 5 GiB free, only while the data path is the default one, which is where scans measure (`BootstrapPage.tsx:320-330,746-754`) |

---

## 5. The API

`om.v1.OmService` in `api/om/v1/om.proto:1172-1413`, served over REST under `/v1/om` [V]. Both `api/swagger/swagger.json` (`:38241`) and `api/swagger/swagger-dev.json` (`:39214`) carry it [V]. Roles come from `managed/services/grafana/auth_server.go:73-80,129,173-182` [V].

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
| GetInventoryConfig | `GET /v1/om/inventory/config` | viewer | The `om_inventory` settings with their sources | `:1374` |
| UpdateInventoryConfig | `PUT /v1/om/inventory/config` | admin | Saves settings, body `values` | `:1384-1385` |
| DeleteInventoryConfigOverride | `DELETE /v1/om/inventory/config/overrides/{key}` | admin | Resets one setting | `:1407` |

The RPC TriggerHostBootstrap is labelled a proof of concept in the proto's summary and comments (`api/om/v1/om.proto:1303-1326`) [V].

**Errors from PMM Extensions** map to gRPC codes: 404 to `NotFound`, 409 to `Aborted`, 400 and 422 to `InvalidArgument`, 503 to `Unavailable`; a 401 or 403 that answers the caller's own credential is passed through (`managed/services/om/inventory_client.go:210-239`) [V].

### 5.1 PMM Extensions endpoints that pmm-managed calls

| App | Method and path under `api/apps/<app>/` | Called by | Source [V] |
|---|---|---|---|
| `om_inventory` | `GET hosts`, `GET hosts/{node_id}`, `DELETE hosts/{node_id}` | Nodes, install checks, stepper | `managed/services/om/inventory.go:60-192`, `app/extensions/apps/om_inventory/api_routes.py:280,367,441-468` |
| `om_inventory` | `GET services`, `GET services/{id}`, `DELETE services/{id}` | Fleet, topology probe source | `managed/services/om/inventory.go:195-259`, `managed/services/om/probe_source.go:40-42`, `api_routes.py:382,426,471-486` |
| `om_inventory` | `GET runs`, `GET runs/{id}`, `POST runs` | Automations, scan triggers | `managed/services/om/inventory.go:262-359`, `api_routes.py:489-608` |
| `om_inventory` | `GET config`, `PUT enabled` | Settings, switch | `managed/services/om/extensions_client.go:137-160`, `api_routes.py:634-715` |
| PMM Extensions settings | `api/extensions/admin/settings`, class `OmInventorySettings`: save and reset | Settings | `managed/services/om/inventory.go:1065,1138-1186` |
| PMM Extensions inventory | `inventory/sync/` | After an install | `managed/services/om/inventory.go:763-826` |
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
| `om_topology_runs` | One row per collection run: status `success`, `partial` or `failed` (`failed` does not occur on main, [§7.2](#72-topology-and-fleet)), sources and errors | migration 122, `managed/models/database.go:1218-1246`; `managed/models/om_model.go:32-39,78-95` |
| `om_topology_snapshots` | The topology document of each kept run, deleted with its run | migration 122, `managed/models/database.go:1236-1244`; `managed/models/om_model.go:120-131`, `managed/models/om_helpers.go:25-39,86-99` |
| `om_bootstrap_secrets` | Per install: the monitoring user's name and password, the keyFile, and the optional administrator's name and password. Encrypted at rest. Rows are never deleted, rolled-back installs included: the helpers create, read and blank the administrator's password only (`managed/models/om_bootstrap_secret_helpers.go:25-57`) | migrations 123 and 125, `managed/models/database.go:1247-1255,1265-1269`; `managed/models/secret_types.go:30-43,158-266` |
| `om_bootstrap_run_configs` | Per install: environment, cluster, created_at, registered_at | migration 124, `managed/models/database.go:1256-1264` |

- Collection runs are pruned to the newest 100 (`managed/services/om/service.go:44`, `managed/services/om/store.go:38-92`) [V]. The first `GetTopology` after a start loads the newest stored snapshot (`managed/services/om/store.go:96-119`, `managed/services/om/service.go:243-249,423-441`) [V].
- An install's row in `om_bootstrap_secrets` is written when the install is accepted only if an administrator is asked for (`managed/services/om/inventory.go:713-720`) [V]. Otherwise it is written when the first step that needs a secret is dispatched (`managed/services/om/stepper.go:273-329`) [V].
- The administrator's password is blanked once `create_admin_user` has succeeded or been skipped, or once the run has left `running` or started rolling back. This happens only while the stepper still lists the run ([§7.5](#75-install)) (`managed/services/om/stepper.go:111-116`, `managed/services/om/bootstrap_decision.go:254-265`) [V].
- The PMM documentation lists the table and its columns among encrypted data (`documentation/docs/admin/security/data_encryption.md:27`) [I].

### 6.2 PMM Extensions

All in the schema `om` ([§3](#3-components-and-how-they-connect)).

| Table | Holds | Source [V] |
|---|---|---|
| `om_host` | One row per node that a scan found with an executor host or a MongoDB service (`app/extensions/apps/om_inventory/enumeration.py:186-194`). Rows are not pruned ([§7.6](#76-forget)). Columns: `node_id`, name, address, `executor_host`, the latest `observed` document and freshness columns | `app/extensions/apps/om_inventory/models.py:186-336` |
| `om_service` | One row per service: `service_id`, `node_id`, name, port, role, `observed` and freshness columns | `models.py:339-392` |
| `om_inventory_run` | One row per scan: status, counts, `hosts_finished`, the nodes it covered, scope, error | `models.py:395-514` |
| `bootstrap_run` | One row per install: status, install method, OS, MongoDB version, replica set name, data and log path, port, bind IP, `cancel_requested`, the hosts with their steps, the run steps, member settings, error | `app/extensions/apps/om_bootstrap/models.py:102-226` |

- The freshness columns of a host or service are `first_seen_at`, `last_attempt_at`, `last_success_at`, `failing_since`, `consecutive_failures`, `last_error`, `last_error_code` and `last_run_id` (`app/extensions/apps/om_inventory/models.py:186-277`) [V].
- Scan statuses are `running`, `success`, `partial`, `failed` and `skipped` (`models.py:96-119`) [V].
- Install statuses are `running`, `succeeded`, `failed` and `rolled_back` (`app/extensions/apps/om_bootstrap/models.py:78-99`) [V]. `failed` is set only through `POST runs/{id}:finish`, and pmm-managed finishes a run only as `rolled_back`, so on main `failed` occurs only when someone calls PMM Extensions directly (`app/extensions/apps/om_bootstrap/api_routes.py:957-968`, `managed/services/om/stepper.go:131`) [V]. Step statuses are `pending`, `running`, `succeeded`, `failed` and `skipped` (`app/extensions/apps/om_bootstrap/strategy.py:62-69`) [V].
- Scans are pruned to the newest `RUN_RETENTION` ([§9](#9-settings-defaults-and-limits)) after each scan that completes. A running scan is never pruned, and a scan that is skipped or stops on an error prunes nothing (`app/extensions/apps/om_inventory/service.py:1353-1411`, `app/extensions/apps/om_inventory/crud.py:562-591`) [V].
- Migrations: three for `om_inventory`, five for `om_bootstrap`, under each app's `migrations/versions/` [V].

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

- **Turning it on.** pmm-managed refuses a change in Settings when `PMM_ENABLE_OM` sets the other value, and refuses to enable when PMM Extensions is not configured or does not answer (`managed/services/server/server.go:612-638`, `managed/services/om/service.go:148-159`) [V]. `PMM_ENABLE_OM` itself is written at start without that check (`managed/services/server/server.go:140-164`) [V]. After a change in Settings it syncs `om_inventory` and, when enabling, starts a collection run (`managed/services/server/server.go:796-816`) [V].
- **Keeping it in step.** The collection loop is a leader-only service, so it starts each time this node becomes the HA leader, which includes every start of pmm-managed (`managed/cmd/pmm-managed/main.go:1320-1325`) [V]. It then writes the switch to `om_inventory`, retrying on every tick until the write lands. The write sets `scan` only when the switch is on, so with the switch on every restart and every leader change asks for a scan of every host. After that, on every 30 s tick it writes the switch again if `om_inventory` differs, without `scan` (`managed/services/om/service.go:163-210,311-340`) [V].
- **In PMM Extensions.** `PUT enabled` is open only to the service principal. It sets `ENABLED`. With `scan` and `true`, it queues a scan of every host, unless `AUTO_SCAN` is off or a scan is in flight (`app/extensions/apps/om_inventory/api_routes.py:661-715`) [V]. `ENABLED` cannot be set through the settings API of pmm-managed (`managed/services/om/inventory.go:1068-1072`) [V].
- **While off.** No scheduled collection runs (`managed/services/om/service.go:331-333`) [V]. `POST /v1/om/topology/runs:collect` still collects (`managed/services/om/service.go:283-308`) [V]. The stepper skips its tick (`managed/services/om/stepper.go:74-79`) [V]. `TriggerHostBootstrap` does not check the switch: an install created while it is off stays `running` and does not advance until it is on again (`managed/services/om/inventory.go:614-702`) [V]. `om_inventory` answers `POST runs` with 503 (`app/extensions/apps/om_inventory/api_routes.py:544-608`) [V].

### 7.2 Topology and Fleet

```mermaid
stateDiagram-v2
  [*] --> collecting: tick every 30 s, switch on, or Refresh
  collecting --> success: no source failed or reported an error
  collecting --> partial: a source failed or reported an error
  success --> [*]
  partial --> [*]
```

A collection run reads three sources and merges them per field (`managed/services/om/service.go:359-421,529-583`) [V]. A source that covers only some services reports itself partial without an error, and the run stays `success` (`managed/services/om/sources.go:176-181`, `managed/services/om/probe_source.go:145-147`) [V]. The status `failed`, every source failed, does not occur on main: the inventory source always reports ok, and a failure to read PMM's inventory ends the run before it is recorded (`managed/services/om/service.go:365-368,576-581`, `managed/services/om/sources.go:48-49`) [V].

| Source | Reads | Fields it may set | Source [V] |
|---|---|---|---|
| Inventory | PMM's own inventory of MongoDB services and nodes | service type, environment, cluster, replication set, host, endpoint | `managed/services/om/sources.go:41-90`, `managed/services/om/service.go:488-527` |
| Metrics | VictoriaMetrics, over the last 24 h, 50 services a query, only from PMM's high-resolution scrape job (job names ending in `_hr`) | version, vendor, edition, state, up, last up, CPU, free connections, replication lag, oplog head and tail, role; also host, service type, environment, cluster, replication set and endpoint, from the exporter's labels | `managed/services/om/sources.go:92-101,116-139`, `managed/services/om/catalog.go:24-69` |
| Probe | `om_inventory`'s `GET services` | installed version, config path and argv; the running version when metrics have none; the replication set when neither metrics nor PMM's inventory has one. Never state: what `om_inventory` keeps for a service has no state (`app/extensions/apps/om_inventory/service.py:339-358`) | `managed/services/om/probe_source.go:33-62,118-130`, `managed/services/om/facts.go:92-117` |

- **Precedence.** Metrics first, then inventory, then probe, unless a field lists its own sources (`managed/services/om/facts.go:92-117`) [V]. A source that is not configured is left out (`managed/services/om/service.go:114-127,412-421`) [V].
- **Up.** A service is UP when its exporter reports `mongodb_up` as 1. A down service shows -1 for CPU and free connections (`managed/services/om/projection.go:101,121-122,200-207,240-245`, `managed/services/om/catalog.go:30-31,137-138`) [V].
- **Volatile values** are the ones that describe the present: state, up, cluster role, whether the process is a mongos, CPU, free connections, replication lag, and oplog head and tail. They count as current for four of PMM's high-resolution scrape intervals, at least 30 s, and an older one is dropped (`managed/services/om/catalog.go:65-69,112-124`, `managed/services/om/facts.go:209-222`, `managed/services/om/service.go:508`) [V]. CPU and free connections are dated to the start of the run that read them, not to their samples, so this rule never drops them. Free connections is the last value within 24 h (`managed/services/om/sources.go:291-308`, `managed/services/om/catalog.go:45-49`) [V]. For a service that is not up, both show -1 (see **Up** above).
- **Clusters.** Services are grouped by environment, then by cluster label, falling back to the replication set (`managed/services/om/projection.go:179-185`) [V]. Services with neither a cluster label nor a replication set share one cluster per environment, and services with no environment label share one environment. The document gives that cluster or environment no name (`projection.go:247-252`, `managed/services/om/catalog.go:140-141`) [V]. A cluster's id is derived from those two keys, so it stays the same between runs (`projection.go:152-156`) [V]. For a service registered without a replication set, the replication set the probe reads from the database decides its cluster and the cluster's type (`projection.go:165,181-184`) [V]. When PMM Extensions cannot be reached, the probe source fails, so such services move into the cluster with no name, and their cluster id changes (`managed/services/om/probe_source.go:76-85`) [V].
- **Cluster type.** SHARDED when a mongos is present or more than one replication set is; REPLICA_SET when exactly one is; STANDALONE otherwise (`projection.go:158-177`) [V].
- **Process role.** MONGOS, ARBITER, CONFIGSVR, SHARDSVR or MONGOD (`projection.go:187-198`, `api/om/v1/om.proto:29-41`) [V]. A running arbiter with no state of its own shows state `ARBITER` (`projection.go:104-107`) [V]. The mongos flag and the cluster role are volatile, and the node type, which marks only arbiters, is not. So once a stopped mongos, config server or shard member's values age out, about 30 s after it stops, it shows as MONGOD, while a stopped arbiter keeps ARBITER (`managed/services/om/catalog.go:116,120`, `projection.go:187-198`) [V].
- **Health.** Not computed by pmm-managed. `ClusterHealth` has only `UNSPECIFIED`, and the health stage returns the document unchanged (`api/om/v1/om.proto:182-184,205-206`, `projection.go:86-89`) [V]. The Fleet page computes its own from the members' status: healthy when all are up, down when all are down, degraded when some are down, unknown otherwise (`ui/packages/plugins/om/src/topology.ts:79-100,285`, `ui/packages/plugins/om/src/FleetClustersTab.tsx:305-316`) [V].
- **Staleness.** A document is served with `stale` set when its newest observation is more than 5 min old, checked again on every read. The newest observation is the newest across every field of every service (`projection.go:51-55`) [V]. Free connections is dated to the start of the run (see **Volatile values** above), so while any service has reported connections in the last 24 h, `stale` means that no collection has run in the last 5 min, not that the data is old. A document with no dated observation is not stale. Before anything is collected, an empty document is served with `stale` set (`managed/services/om/service.go:43,451-484,613-618`, `managed/services/om/store.go:184-189`, `api/om/v1/om.proto:234-249`) [V]. `GetTopology` never collects (`managed/services/om/service.go:243-249`) [V].
- **Refresh.** `POST /v1/om/topology/runs:collect` runs a collection now, or returns 409 when one is in flight (`managed/services/om/service.go:283-308`) [V].

### 7.3 Scans

**What starts a scan** [V]:

| Trigger | Scope | Source |
|---|---|---|
| Schedule, every `SCHEDULE`, while `ENABLED` and `AUTO_SCAN` are on | every host | `app/extensions/apps/om_inventory/app.py:40-70` |
| The switch turned on, or pmm-managed started or became the HA leader with the switch on | every host | [§7.1](#71-the-switch) |
| **Scan** or **Scan all** on Nodes, or `POST /v1/om/inventory/runs:trigger` | the nodes given, or every host | `managed/services/om/inventory.go:323-359`, `app/extensions/apps/om_inventory/api_routes.py:544-608` |
| A finished install whose hosts show no service yet | those hosts | `managed/services/om/inventory.go:830-847`, `managed/services/om/stepper.go:253-266` |

`AUTO_SCAN` off stops only the scheduled scan and the scan of every host that the switch asks for. A scan that a user starts, and the scan pmm-managed starts after an install, go through the same trigger and still run: the sweep checks `AUTO_SCAN` only for a scan it marks automatic (`app/extensions/apps/om_inventory/service.py:1267-1280,1353`, `app/extensions/apps/om_inventory/api_routes.py:626,710`) [V]. A scan of given nodes is refused with 404 when `om_inventory` has no row for one of them (`app/extensions/apps/om_inventory/api_routes.py:583-590`) [V].

**What a scan does** (`app/extensions/apps/om_inventory/service.py:716-824,1283-1422`) [V]:
1. Creates a run row, or takes the one the trigger created.
2. Lists nodes and services from PMM Extensions' own copy of PMM's inventory (`service.py:573-616`).
3. Maps each service to an executor host: by node name, then by node address. A service with no executor is ORPHANED and not scanned (`app/extensions/apps/om_inventory/mapping.py:16-36`).
4. Dispatches one `run-python` job per executor host, with at most `MAX_CONCURRENT_PROBES` in flight, and waits for each up to `TASK_TIMEOUT` (`app/extensions/apps/om_inventory/dispatch.py:16-29,75-77`, `config.py:141,153`).
5. Writes a row for every host and service it enumerated, from the payload's output where there is one. Only the ones it dispatched to have their freshness columns moved (`service.py:1093-1153`).
6. Ends the run with its status, and prunes old runs.

**What the payload collects** on the host (`app/extensions/apps/om_inventory/payload/probe.py:16-65,894-985`) [V]:
- the OS, its release and the kernel;
- whether the host reaches Percona's repository (`REPO_URL`);
- install readiness: the package manager and the free space where the data directory would be;
- each `mongod` or `mongos` process, its argv and config path, and the installed version;
- `mongod` and `mongos` processes that PMM has no service for (`payload/probe.py:173`);
- with `PROBE_DATABASE` on, the replica set state from `hello` and the running version from `buildInfo`, both without credentials and without TLS: the connection string carries only `directConnection` and the timeouts (`payload/probe.py:513-533`). A `mongod` that requires TLS therefore gives neither, and its record fails as `database_unreachable` or `database_error`. Each command runs on its own: a refused `buildInfo` is recorded, the running version stays unset, and the record stays ok (`payload/probe.py:591-601`). A server from 8.1 with authorization refuses `buildInfo` [I: the payload's comments, `payload/probe.py:26-28,539-542`].

**Concurrency.** One scan of a host at a time. A request that overlaps a running scan gets 409 (`app/extensions/apps/om_inventory/api_routes.py:544-608`) [V]. Two requests that arrive together can both be accepted; then one of them runs and the other ends `skipped` (`app/extensions/apps/om_inventory/crud.py:686-699`) [V]. A running scan renews a lease every 30 s. A scan no longer blocks a new one once it has not renewed its lease for 2 min, once it has waited 15 min for a worker to start it, or once it has run longer than `STALE_RUN_AFTER` (`app/extensions/apps/om_inventory/crud.py:46-51,628-655,707-724`, `service.py:112`, `config.py:165-181`) [V].

**Failure codes** for a host or service: `dispatch_rejected`, `not_started`, `timed_out`, `blocked`, `environment_setup_failed`, `scan_crashed`, `scan_lost`, `no_output`, `database_unreachable`, `database_auth_failed`, `database_error`, `unknown` (`api/om/v1/om.proto:451-476`) [V]. `database_auth_failed` is no longer produced: scans offer no credentials, and the code stays only because stored rows may hold it (`app/extensions/apps/om_inventory/models.py:164-166`, `app/extensions/apps/om_inventory/service.py:241-255`) [V].

### 7.4 Install eligibility

`ListInventoryHosts` adds to each host what pmm-managed knows: whether its pmm-agent is connected, whether it is PMM Server's node, the MongoDB versions it supports, and whether an install can target it (`managed/services/om/inventory.go:60-147,1188-1214`, `api/om/v1/om.proto:529-601`) [V].

A host is not eligible when any of these holds (`managed/services/om/inventory.go:1216-1273`) [V]:

| Reason | Kind |
|---|---|
| It is the node PMM Server runs on | by design |
| `om_inventory` holds a MongoDB service row for it (`inventory.go:1224`). The row goes only when someone forgets it ([§7.6](#76-forget)), so a host stays blocked after its service is removed from PMM | by design |
| A scan found a `mongod` that PMM has no service for | by design |
| A scan found MongoDB installed | by design |
| PMM Client is not installed or not connected | fault |
| Its executor host does not answer, or cannot run jobs | fault |
| Its OS release is not reported or not supported, or PMM cannot read the supported releases ([§11](#11-support-matrix)) | by design only when unsupported |
| PMM has no address for it | fault |

`automation_eligible` is advisory. `TriggerHostBootstrap` checks most of these rules again ([§7.5](#75-install)), but not whether PMM Client is connected or PMM has an address for the node (`managed/services/om/inventory.go:565-580,649-666`) [V].

### 7.5 Install

**Accepting the request.** `TriggerHostBootstrap` checks, in this order (`managed/services/om/inventory.go:614-733`) [V]:
1. Exactly one or three nodes (`:622-626`). The proto also requires them to be unique (`api/om/v1/om.proto:894-898`).
2. Member settings: a delayed member needs priority 0 and no vote; a hidden member needs priority 0; at least one member votes and at least one can become primary (`managed/services/om/inventory.go:363-417`).
3. The administrator: a password needs a username; the username `pmm` is reserved; an empty password is generated; MongoDB must accept the password (`inventory.go:472-503`).
4. Each host is read from `om_inventory`.
5. No host may be one that is never a target ([§7.4](#74-install-eligibility)) (`inventory.go:588-610`).
6. The supported releases are read from `om_bootstrap` (`managed/services/om/install_support.go:55-77`).
7. Each host must have an executor host that is not reported unreachable or unhealthy, and a reported and supported OS release. All hosts must run the same OS (`inventory.go:505-579`).
8. The MongoDB version must be supported on every host (`install_support.go:136-153`).
9. pmm-managed creates the run in `om_bootstrap` with install method `packages` (`inventory.go:686-702`). `om_bootstrap` checks the request again and refuses more: a data or log path that is not absolute with at least two segments, and a non-voting member whose priority is not 0 (`app/extensions/apps/om_bootstrap/api_routes.py:135,178-181`, `app/extensions/apps/om_bootstrap/strategy.py:135-156`).
10. If `om_bootstrap` did not apply a requested setting, the run is cancelled and the request fails (`inventory.go:704-711`).
11. When an administrator is asked for, the run's credentials are stored, and a failure cancels the run. Otherwise the monitoring password and the keyFile are generated when the first step needs them (`managed/services/om/stepper.go:273-329`). When `environment` or `cluster` is set, the labels are stored; a failure there is only logged ([§6.1](#61-pmm-managed)) (`inventory.go:713-730`).

Neither pmm-managed nor `om_bootstrap` checks whether another running install uses a host. Only the Nodes page marks such a host busy (`inventory.go:614-702`, `app/extensions/apps/om_bootstrap/api_routes.py:464-561`, `ui/packages/plugins/om/src/NodesPage.tsx:249,859-879`) [V]. It reads the installs without a limit, so it gets the default 20, and an older running install does not mark its hosts busy (`NodesPage.tsx:859`, `ui/packages/plugins/om/src/inventoryHooks.ts:581-589`, `managed/services/om/inventory.go:905`) [V].

The response carries the run id, and the generated administrator password, which is returned only here (`api/om/v1/om.proto:990-996`) [V]. The UI then opens Automations.

**The request** (`api/om/v1/om.proto:889-987`) [V]:

| Field | Rule |
|---|---|
| `node_ids` | 1 to 3, unique; the service accepts 1 or 3 |
| `replica_set_name` | 1 to 64 characters, `^[A-Za-z0-9_-]+$` |
| `mongodb_version` | required; a version the hosts support |
| `environment`, `cluster` | optional labels for PMM |
| `data_path`, `log_path`, `port` (1 to 65535), `bind_ip` | required; the strings must not be empty. `om_bootstrap` also requires an absolute path of at least two segments, and accepts `..` segments (`app/extensions/apps/om_bootstrap/api_routes.py:135`) |
| `member_configs` | per node: priority (up to 1000), votes, hidden, delay in seconds, bind IP |
| `admin_username` | at most 64 characters, `^[A-Za-z0-9._@-]*$` |
| `admin_password` | 8 to 128 characters, marked sensitive |

**Steps.** `om_bootstrap` plans every step when the run is created (`app/extensions/apps/om_bootstrap/api_routes.py:464-480`) [V]. The packages strategy plans (`app/extensions/apps/om_bootstrap/strategies/packages.py:742-760,1134-1148,1294-1300,1369-1391`) [V]:

| Phase | Steps, in order | Where |
|---|---|---|
| Host steps | `pre_check`, `configure_repository`, `install_package`, `distribute_keyfile`, `configure_mongod`, `start_service`, `verify` | each host |
| Run steps | `rs_initiate`, `create_admin_user` (when an administrator is asked for), `create_pmm_monitoring_user` | once, after every host succeeded |
| Finalize steps | `enable_auth` | each host, after every run step succeeded |
| Rollback steps | `stop_service`, `remove_config`, `remove_keyfile`, `purge_package`, `remove_data` | each host |

pmm-managed adds one more finalize step of its own, `confirm_monitoring`, shown per host. It reads pending until the install has succeeded, then running until the host's `om_inventory` row has a service, then succeeded (`managed/services/om/inventory.go:1009-1020`) [V].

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
- `mongod` always listens on `127.0.0.1` as well, unless the bind value already reaches it (`strategies/packages.py:203-210`, `app/extensions/apps/om_bootstrap/strategy.py:116-121`).
- From `start_service` until `enable_auth`, the members run with no client authentication and no authentication between members, on the bind address and `127.0.0.1`. `rs_initiate` and the user steps connect without credentials (`strategies/packages.py:671-677`).
- Authorization and the keyFile are turned on in the finalize step `enable_auth`, after the users exist: it rewrites `mongod.conf` with the `security` block and restarts `mongod` (`strategies/packages.py:1294-1300,1329-1367`).
- That window has no end while the stepper does not advance the install: when the switch is off ([§7.1](#71-the-switch)), when the install is outside the newest 100 running ones, or when a rollback step has used up its attempts (Driving it, below). The PMM documentation describes this window and how to reduce exposure (`documentation/docs/use/mongodb-operations.md:170-178`) [I].
- PMM's monitoring user is `pmm`, with `clusterMonitor` and `read` on `local`. The administrator gets `root` (`strategies/packages.py:177-189`, `managed/services/om/stepper.go:43-46`).
- No TLS and no encryption at rest (`strategies/packages.py:29-34`).
- `install_package` writes the run's id to `/etc/mongod.om-bootstrap`. Every rollback step first checks that the marker holds this run's id, and does nothing when it does not, or when the marker is missing (`strategies/packages.py:36-43,81-86,726-736`).
- The marker is the only guard, and it does not cover every case:
  - Two installs on one host write the marker in turn, the last one winning, and share `/etc/mongod.conf`, the keyFile, the data directory and the service. If the install whose id the marker holds rolls back, it can stop and remove the other install's member too, even after PMM has added it as a service (`strategies/packages.py:977-978`).
  - `pre_check` accepts an existing empty data directory, and `remove_data` deletes it (`strategies/packages.py:892-895,1542`).
  - The data path may contain `..` segments (see **The request**). `configure_mongod` creates the path and sets its owner to `mongod`, and `remove_data` deletes it, both as the operating system resolves it, which can be an existing directory elsewhere on the host (`strategies/packages.py:892-895,1063-1065,1542`).

**Driving it.** Every 15 s the stepper lists the newest 100 running and the newest 100 succeeded installs, skips those already registered, and advances each. An install outside those 100 is not advanced (`managed/services/om/stepper.go:29,82-126`, `managed/services/om/bootstrap_client.go:138-150`, `app/extensions/apps/om_bootstrap/api_routes.py:580-588`) [V]:
- It dispatches the next host step of each host, the next run step once every host has succeeded, and the finalize steps once every run step has succeeded (`stepper.go:128-160`, `managed/services/om/bootstrap_decision.go:42-116`).
- A failed step is dispatched again once. `pre_check` is not retried (`bootstrap_decision.go:24-32`, `strategies/packages.py:1427-1436`).
- When a step has used up its attempts, or an abort was requested, every host rolls back (`bootstrap_decision.go:205-213`).
- When every host's rollback is done, pmm-managed finishes the run as `rolled_back` (`stepper.go:129-133`).
- A rollback step that has used up its attempts is not dispatched again, and the later rollback steps of that host, `remove_data` included, never run. The run then stays `running`, and nothing in the API resumes or finishes it (`bootstrap_decision.go:76-93`, `stepper.go:129-142`).
- A dispatch that PMM Extensions cannot hand to the executor counts as a failed attempt (`app/extensions/apps/om_bootstrap/api_routes.py:431-447`). So two refused dispatches, one tick apart, use up a rollback step's attempts in about 15 s.
- The stepper logs that an operator must intervene on every tick while a host's rollback has started and is not done, also while a rollback step is simply running (`stepper.go:137-140`).
- The rollback does not wait for forward steps that are still running on other hosts. On Ubuntu, `purge_package` ignores a failed removal (`|| true`), so a removal that fails while `install_package` still runs is not reported. `remove_data` then removes the marker, and the run can end `rolled_back` with Percona Server for MongoDB installed (`strategies/packages.py:1519-1525`).
- `om_bootstrap` marks the run `succeeded` once every step has succeeded (`app/extensions/apps/om_bootstrap/reconcile.py:27-37`).

**After success** (`managed/services/om/stepper.go:219-271`, `managed/services/om/bootstrap_register.go:36-109`) [V]:
- pmm-managed adds each member to PMM as service `<host>-mongod`, with the labels environment, cluster and replication set, and a `mongodb_exporter` that pushes metrics, using the monitoring user.
- It asks PMM Extensions to sync PMM's inventory, then scans the hosts that show no service yet. It retries this for up to 5 min after the run finished (`stepper.go:33-41`, `managed/services/om/inventory.go:770-774`).
- Once every host is added to PMM, and either each shows a service in `om_inventory` or those 5 min have passed, it records the run as registered and stops looking at it. A host that cannot be added is retried on every tick while the install is among the newest 100 succeeded ones (`stepper.go:82-100,233-270`).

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

`rolling_back` is not a stored status: the run stays `running` while rollback steps run. `registered` is `registered_at` in pmm-managed's `om_bootstrap_run_configs`, whose row is created then if the install had no labels (`managed/models/om_bootstrap_run_config_helpers.go:52-66`) [V]. `failed` exists in the API, and the stepper on main does not set it (`managed/services/om/stepper.go:131,210-211`) [V].

**Abort.** `POST .../bootstrap-runs/{run_id}:cancel` records `cancel_requested` and tries to stop the steps in flight. It is idempotent while the run runs. The rollback itself is the stepper's decision (`app/extensions/apps/om_bootstrap/api_routes.py:1050-1070`) [V]. The stepper starts the rollback on its next tick and does not wait for a step that is still running, such as one that could not be stopped (`app/extensions/apps/om_bootstrap/api_routes.py:1002-1047`, `managed/services/om/bootstrap_decision.go:76-93,205-208`, `managed/services/om/stepper.go:128-142`) [V].

### 7.6 Forget

**Remove duplicate entry** on Nodes forgets a host: it deletes the host's row in `om_inventory`, and with it the rows of its services. `DELETE .../services/{id}` deletes one service's row and leaves its host. Neither changes PMM's inventory (`app/extensions/apps/om_inventory/api_routes.py:441-486`) [V]. A host that is still in PMM's inventory, with an executor host or a MongoDB service, comes back with the next scan of every host (`app/extensions/apps/om_inventory/enumeration.py:186-194`, `app/extensions/apps/om_inventory/service.py:758-762`) [V]. Nothing removes a row by itself. A node that PMM registers again under a new id gets a second row, and the old one stays until it is forgotten (`app/extensions/apps/om_inventory/models.py:295-297`, `api_routes.py:446-449`) [V].

---

## 8. How work runs on hosts

Both apps send their work to hosts as Nomad jobs, through PMM Extensions' task service. That path is described in [PMM-15976 §3.1](../PMM-15976-script-runs/spec.md#31-nomad-in-pmm-today) and [§8](../PMM-15976-script-runs/spec.md#8-pmm-extensions).

| App | Task kind | How | Source [V] |
|---|---|---|---|
| `om_inventory` | `run-python` | One job per executor host. The payload is a Python script that installs `pymongo>=4.6,<5` and writes one JSON line per record. Its config arrives in Nomad meta | `app/extensions/apps/om_inventory/dispatch.py:16-29,75-77`, `payload/probe.py:16-65` |
| `om_bootstrap` | `exec-artifact` | One job per step and host, run as `sudo bash`. PMM Extensions writes each step's script and the host downloads it | `app/extensions/apps/om_bootstrap/dispatch.py:16-41` |

- Steps that need a secret (`distribute_keyfile`, `create_pmm_monitoring_user`, `create_admin_user`) receive it from pmm-managed with the dispatch (`managed/services/om/stepper.go:273-302`) [V].
- Dispatch is fire and forget. `om_bootstrap` learns a step's result when a run is read, by reading the task's history (`app/extensions/apps/om_bootstrap/dispatch.py:52-58`, `app/extensions/apps/om_bootstrap/api_routes.py:614-620`) [V].
- The PMM documentation lists what a host needs for scans and installs: PMM Client 3.2.0 or later from a package, pmm-agent as root, writable cgroups, the `iproute` package, `python3` with `venv`, access to PyPI, outbound port 4647 to PMM Server, HTTPS to `/extensions` on PMM Server for installs, and HTTPS to Percona's repository and the OS package mirrors (`documentation/docs/use/mongodb-operations.md:61-77`) [I].

---

## 9. Settings, defaults and limits

**`om_inventory` settings**, class `OmInventorySettings`, under `EXTENSIONS.OM_INVENTORY` (`app/extensions/apps/om_inventory/config.py:93-216`) [V]:

| Setting | Default | Range | Line |
|---|---|---|---|
| `ENABLED` | false; follows the switch | - | `:199` |
| `AUTO_SCAN` | true | - | `:200` |
| `SCHEDULE` | 10 min | 10 min to 1 day, or none for no scheduled scan (`app/extensions/apps/om_inventory/app.py:58-63`) | `:201-203`, `:46-66` |
| `PROBE_DATABASE` | true | - | `:204` |
| `REPO_URL` | Percona's packaging key on `repo.percona.com` | an HTTP or HTTPS URL | `:205-207`, `:129-133` |
| `REPO_TIMEOUT` | 8 s | 2 to 30 | `:208` |
| `CONNECT_TIMEOUT` | 5 s | 1 to 30 | `:209` |
| `TASK_TIMEOUT` | 180 s | 60 to 300 | `:210` |
| `POLL_INTERVAL` | 3 s | 1 to 30 | `:211` |
| `MAX_CONCURRENT_PROBES` | 4 | 1 to 8 | `:212` |
| `RUN_RETENTION` | 50 runs | 10 to 1000 | `:213` |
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
| Scan and install lists: default 20, at most 100 | pmm-managed | `managed/services/om/inventory.go:45-50`, `api/om/v1/om.proto:813-826,1103-1109` |
| Nodes per scan request: at most 1000 | API | `api/om/v1/om.proto:864-869` |
| Stepper tick 15 s; retry window after an install 5 min | pmm-managed | `managed/services/om/stepper.go:29,33` |
| Attempts per step: 2; `pre_check`: 1 | pmm-managed | `managed/services/om/bootstrap_decision.go:24-32` |
| Inventory sync debounce 45 s; scoped scan debounce 30 s | pmm-managed | `managed/services/om/inventory.go:770,774` |
| Members per install: 1 or 3 | pmm-managed and `om_bootstrap` | `inventory.go:622-626`, `app/extensions/apps/om_bootstrap/api_routes.py:476-478` |
| Member priority 0 to 1000 | API and `om_bootstrap` | `api/om/v1/om.proto:956-987`, `app/extensions/apps/om_bootstrap/strategy.py:129` |
| Free space for data: 5 GiB | `om_bootstrap` `pre_check` | `strategies/packages.py:172` |
| Wait for `mongod` to answer: 60 s; one ping 10 s | `om_bootstrap` | `strategies/packages.py:158-163` |
| Wait for a primary before creating the monitoring user: 30 s | `om_bootstrap` | `strategies/packages.py:201` |
| Generated monitoring password 24 bytes, keyFile 756 bytes, base64 | pmm-managed | `managed/services/om/stepper.go:51-54` |
| Scan run lease 2 min, renewed every 30 s; a scan waits at most 15 min for a worker | `om_inventory` | `app/extensions/apps/om_inventory/crud.py:46-51`, `service.py:112` |
| Payload command timeout 15 s | scan payload | `payload/probe.py:92` |

---

## 10. Access

**In PMM** (`managed/services/grafana/auth_server.go:73-80,129,173-182`) [V]:
- Every path under `/v1/om` needs at least the viewer role.
- These need admin: starting a scan, forgetting a host or service, saving or resetting settings, starting and aborting an install. The rule's comment gives the reason: an install runs root commands on hosts and creates a root database user (`auth_server.go:180`).
- The Fleet **Refresh**, `POST /v1/om/topology/runs:collect`, needs the viewer role, like the reads.
- The menu entry shows for any signed-in user while the switch is on. Anonymous visitors are turned away ([§4](#4-ui-pages-and-routes)).

**In PMM Extensions** [V]:
- `om_inventory`: reads are open to any authenticated user; writes need admin. `PUT enabled` is open to the service principal only. `POST runs` admits an admin or the service principal (`app/extensions/apps/om_inventory/api_routes.py:16-46,544-608,661-715`).
- `om_bootstrap`: reads are open to any authenticated user. `POST runs` needs admin. Every dispatch, `:cancel` and `:finish` route needs admin and also admits the service principal (`app/extensions/apps/om_bootstrap/api_routes.py:26-31,464-466,704-709,763-768,821-826,884-889,957-959,1050-1052`).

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

- The OS comes from `ID` and `VERSION_ID` of `/etc/os-release` (`releases.py:41-50`, `strategies/packages.py:112-113`) [V]. Only Ubuntu and Rocky Linux exist as targets (`app/extensions/apps/om_bootstrap/strategy.py:87-91`) [V].
- Only the `packages` install method is implemented. `docker` and `podman` are named and refused (`strategy.py:72-84`) [V].
- pmm-managed reads the table for eligibility and for the versions it offers (`managed/services/om/install_support.go:31-163`) [V]. When it cannot read the table, it blocks installs onto every node and says why (`install_support.go:55-77,106-120`) [V].
- The table follows Percona's release lifecycle for MongoDB, not what the repositories serve (`releases.py:16-22`) [V].
- MongoDB versions are matched on major and minor (`releases.py:144-150`, `install_support.go:156-163`) [V].

---

## 12. Tests

Counted at the pinned commits [V].

| Area | Where | Count |
|---|---|---|
| pmm-managed `om` service | `managed/services/om/*_test.go`: `inventory_test.go` (24), `service_test.go` (19), `bootstrap_decision_test.go` (11), `caller_credential_test.go`, `extensions_client_test.go`, `sources_test.go` (5 each), `stepper_test.go`, `store_test.go` (4 each), `extensions_connection_test.go`, `install_support_test.go`, `projection_test.go` (3 each), `facts_test.go`, `probe_source_test.go` (2 each), `bootstrap_register_test.go` (1) | 91 `Test` functions |
| The switch in settings | `managed/services/server/server_test.go`, with `mock_om_service_test.go` | - |
| Access rules | `managed/services/grafana/auth_server_test.go` | - |
| pmm-managed models | `managed/models/om_helpers_test.go`, `managed/models/om_bootstrap_secret_helpers_test.go`, and `TestMigrateEncryptionOmBootstrapSecrets` and `TestMigrateEncryptionOmBootstrapSecretsWrongKey` in `managed/models/encryption_migration_test.go:673,739` | - |
| UI outside the plugin | `ui/apps/pmm/src/om/OmPage.test.tsx`, `ui/apps/pmm/src/pages/settings/components/advanced/AdvancedSettingsForm.openManager.test.tsx` | - |
| UI | `ui/packages/plugins/om/tests/`: pages, Fleet tabs, the install form, the election plan, scan progress, run summaries, the API client, accessibility of tabs | 38 files, 485 `it` and `it.each` calls |
| API tests | `api-tests/` in percona/pmm | none for `/v1/om` |
| `om_inventory` | `tests/app/extensions/apps/om_inventory/`: config and config API, dispatch, enumeration, estate API and upserts, host and database probe, install readiness, interrupted runs, mapping, release, repository reachability, scoped refresh, switch gate, unregistered mongods, a migration test, a contract test | 414 `test_` functions |
| `om_bootstrap` | `tests/app/extensions/apps/om_bootstrap/`: API routes, contract, dispatch, persistence, reconcile, releases, strategy, the packages strategy | 252 `test_` functions |
| `shared/om` | `tests/app/extensions/apps/shared/test_om_task_failure.py`, which covers `app/extensions/apps/shared/om/` | 9 `test_` functions |
| Snapshots | `tests/app/extensions/snapshots/openapi/om_*.json`, `tests/app/extensions/snapshots/schema/om_*.json` | 4 files |

End-to-end tests are in percona/pmm-qa, outside the two repositories this document reads.

---

## 13. Decisions

As built. Each row records a choice the code makes and the ticket that made it.

| # | Decision | Record |
|---|---|---|
| D1 | Off by default, behind one switch. Settings turns it on only when PMM Extensions answers; `PMM_ENABLE_OM` sets it without that check | `managed/models/settings.go:39`, `managed/services/server/server.go:140-164,612-638`; [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299) |
| D2 | pmm-managed builds the topology from its own inventory and metrics. Scans add on-host facts, and fill in the running version and the replication set, read from the database, when those sources have none | `managed/services/om/facts.go:92-117`; [PMM-15299](https://perconadev.atlassian.net/browse/PMM-15299), [PMM-15326](https://perconadev.atlassian.net/browse/PMM-15326) |
| D3 | pmm-managed drives every install; `om_bootstrap` plans, dispatches and records step results, and decides no next step, retry or rollback | `app/extensions/apps/om_bootstrap/api_routes.py:16-24`, `reconcile.py:16-37`; [PMM-15347](https://perconadev.atlassian.net/browse/PMM-15347) |
| D4 | Replica sets of one or three members, from packages, on Ubuntu and Rocky Linux, keyFile between members from the finalize step on, no TLS | `managed/services/om/inventory.go:622-626`, `strategies/packages.py:16-34`; [PMM-15347](https://perconadev.atlassian.net/browse/PMM-15347) |
| D5 | A failed step is retried once, except `pre_check`; then every host rolls back; rollback acts only on hosts whose marker holds the run's id, which does not cover every case ([§7.5](#75-install)) | `bootstrap_decision.go:24-32`, `strategies/packages.py:36-43,726-736`; [PMM-15347](https://perconadev.atlassian.net/browse/PMM-15347) |
| D6 | Every role may view and start a collection run; every other change needs admin | `auth_server.go:73-80,129,173-182`; [PMM-15825](https://perconadev.atlassian.net/browse/PMM-15825) |
| D7 | Calls carry the user's own credential; pmm-managed's own work uses the shared token | `caller_credential.go:40-90`; [PMM-15699](https://perconadev.atlassian.net/browse/PMM-15699), [PMM-15861](https://perconadev.atlassian.net/browse/PMM-15861) |
| D8 | Install only onto OS releases Percona supports for the version, read from one table in `om_bootstrap` | `releases.py:16-22,108-128`; [PMM-15797](https://perconadev.atlassian.net/browse/PMM-15797) |
| D9 | Scans connect to MongoDB without credentials and without TLS | `payload/probe.py:16-65`; [PMM-15974](https://perconadev.atlassian.net/browse/PMM-15974) |
| D10 | `AUTO_SCAN` pauses only the scheduled scan and the scan the switch asks for | `app/extensions/apps/om_inventory/service.py:1267-1280`, `app/extensions/apps/om_inventory/app.py:40-70`; [PMM-15860](https://perconadev.atlassian.net/browse/PMM-15860) |

There are no open points. This folder records what is built.

---

## 14. Known limits

Functional limits of what is on main.

- **Installs.** One or three members only. No sharded cluster, no standalone, no arbiter, no mixed OS in one install ([§7.5](#75-install)) [V].
- **Security options.** No TLS and no encryption at rest ([§7.5](#75-install)) [V]. The documentation lists steps to reduce exposure while an install runs (`documentation/docs/use/mongodb-operations.md:170-178`) [I].
- **Lifecycle.** No uninstall, upgrade, restart, stop, scaling or reconfiguration of an installed replica set. No backup. The API has none of these (`api/om/v1/om.proto:1172-1413`) [V].
- **Health.** The API gives no health verdict: `ClusterHealth` is always unspecified. The Fleet page derives one from the members' status ([§7.2](#72-topology-and-fleet)) [V].
- **Fleet scope.** Fleet shows only services registered in PMM. A `mongod` without a PMM service shows only on Nodes, as unregistered ([§7.3](#73-scans)) [V].
- **Database facts.** Scans read nothing from the database of a `mongod` that requires TLS ([§7.3](#73-scans)) [V]. They do not read the running version of MongoDB 8.1 or later with authorization ([§7.3](#73-scans)) [I].
- **Member reachability.** Before `rs_initiate`, nothing checks that members reach each other on the MongoDB port. `pre_check` checks only that each host resolves every member's name (`strategies/packages.py:864-865`) [V]; the documentation says the rest (`documentation/docs/use/mongodb-operations.md:153-156`) [I].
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

When one of them merges, this folder is updated in the same window ([README.md](README.md)).

---

## 16. Not in scope

- The design of PMM Extensions itself: its task service, its executors, its settings framework, its own inventory sync.
- PMM's Nomad server and clients. [PMM-15976](../PMM-15976-script-runs/spec.md#31-nomad-in-pmm-today) describes them.
- PMM's general authentication and role model, beyond the rules for `/v1/om`.
- The MongoDB monitoring that PMM has without this feature: `mongodb_exporter`, its dashboards, Query Analytics.
- End-to-end tests in percona/pmm-qa.
- Branches other than `main`, including `PMM-15859-managed-clusters`.

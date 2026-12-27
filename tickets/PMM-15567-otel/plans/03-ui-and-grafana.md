# OTel 03: Settings → OTEL UI and Collector Health Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Admins turn OTEL on and manage its settings, parser presets and log sources in Settings → OTEL. They see collector health and get alerts when records are dropped. It ships in 3.14.0 (D36). Logs are read in the native explorer (plan 08); there is no Grafana OTEL datasource or Logs dashboard (ADR-23), so this plan has no Task 5 or 6.

**Architecture:**
- **PMM UI** (`ui/apps/pmm`): a new Settings tab built on TanStack Query hooks over `/v1/otel/*` and `/v1/server/settings`.
- **Grafana:** a collector-health dashboard on the Metrics datasource, in `dashboards/dashboards/OTel/`, and alert templates.

**Tech Stack:** React, MUI, `@percona/peak-ui`, react-hook-form with zod, TanStack Query, Vitest; Grafana dashboards JSON; Go (pmm-managed alert templates).

**Spec:**
- [analysis](../spec.md): §6.4, decisions D7, D26, D36, D69 and D70;
- ADR-23 and ADR-29;
- PMM-15574 (UI), PMM-15593 (dashboard, alerts);
- the [roadmap](00-roadmap.md) for the shared names.

**Depends on:**
- plan 01 (settings, status, purge);
- plan 02 (preset and source API, statuses, self-metrics);
- Tasks 4b and 4c only: plan 04, Task 3 (`collection_requests` in `ListLogSourcesResponse`, `CollectDefaultLogs` and `DiscoverLogSources`).

**Code base:** re-checked against percona/pmm `main` at `5be40ed6d3`. Line numbers in references this check did not touch may still be off.

## Global Constraints

The roadmap's **Shared contract** and **Global constraints** apply, together with `ui/AGENTS.md` and `dashboards/dashboards/AGENTS.md`. In addition:
- **The UI doesn't edit custom labels in this plan.** `axios-case-converter` rewrites map keys; custom labels remain a pmm-admin feature. The UI types leave `custom_labels` out and no request sends it, so the API keeps the stored labels.
- **Tables** are peak-ui `Table`, each with its own `tableName` and its own `paramPrefix` through `useTableUrlState` (`ui/AGENTS.md`, Tables): `presets` and `sources`, which keeps the URL state of the page's two tables apart.
- **Wire format.** grpc-gateway sends `uint64` as a JSON string, so `disk_bytes` arrives as `"10737418240"`. Its type is `string`, and only the status card turns it into a number, to format it. Enum values are their names, both ways (`LOG_SOURCE_STATE_NOT_ALLOWED`, `LOG_SOURCE_KIND_FILE`).
- **UI commands.** Run `cd ui && make setup` once. Each UI task gives its `vitest` command, and ends with `cd ui && make format-check lint check-types test`, as CI does (`.github/workflows/ui.yml`).

## Review Focus

1. **An upgraded install, where OTEL is on (D80).** Expected: the tab opens with the switch on and the collector running. On an external ClickHouse without OTEL passwords the switch is off and a notice says why and how to set them (D86). Turning the switch on and pressing Apply sends `{ otel: { collectorEnabled: true } }`, and the card shows the collector running with no page reload. Test in Task 2.
2. **`PMM_ENABLE_OTEL` set in the environment while an Admin flips the switch.** Expected: the API returns `FailedPrecondition`, the UI shows that message in one error toast, and the switch goes back to the stored value. Test in Task 2.
3. **A preset name that is valid YAML but a duplicate, or a built-in name.** Expected: the server error text is shown in the dialog, and the dialog stays open with the input kept. Test in Task 3.
4. **A log source whose state is `NOT_READABLE` or `NOT_ALLOWED`.** Expected: the row shows the state and the agent's reason. Test in Task 4.
5. **A log source whose path contains spaces or non-ASCII characters.** Expected: it is shown as stored, and changing its preset sends the same path, character for character, so the server updates that source instead of adding one. Test in Task 4.
6. **Purge while the collector is running.** Expected: a confirmation dialog, then status `disk_bytes` drops. Test in Task 2.

---

### Task 1: API module and TanStack hooks

**Files:**
- Create, under `ui/apps/pmm/src/`: `api/otel.ts`, `api/otel.wire.test.tsx`, `api/__mocks__/otel.ts`, `hooks/api/useOtel.ts`, `hooks/api/useOtel.test.tsx` and `types/otel.types.ts`
- Modify:
  - `ui/apps/pmm/src/types/settings.types.ts`: `otel: OtelSettings` in `Settings`, and `otel?: Partial<OtelSettings>` in `UpdateSettingsPayload`

**Interfaces:**
- Produces:
  - API functions:
    - `getOtelStatus(): Promise<OtelStatus>` and `purgeOtel(): Promise<void>`
    - `listLogParserPresets(): Promise<LogParserPreset[]>`
    - `addLogParserPreset(p: LogParserPresetInput)`, `changeLogParserPreset(id: string, p: LogParserPresetInput)` and `removeLogParserPreset(id: string)`. The add and change calls pass `disableNotifications: true` (as `api/advisors.ts:106`): Task 3's dialog shows their errors.
    - `listLogSources(f?: { nodeId?: string; serviceId?: string }): Promise<LogSourcesList>`, with `LogSourcesList = { logSources: LogSource[]; collectionRequests: LogCollectionRequest[] }`.
    - `addLogSource(p: LogSourceInput)`. The API adds a source, or updates the one with the same collector, kind and path or units (plan 02, Task 3b). `LogSourceInput` has `nodeId` to add a source, or `pmmAgentId` to change a preset (Task 4), never both.
    - `removeLogSources(p: { logSourceIds: string[] })`
  - Hooks: `useOtelStatus`, `usePurgeOtel`, `useLogParserPresets`, `useAddLogParserPreset`, `useChangeLogParserPreset`, `useRemoveLogParserPreset`, `useLogSources`, `useAddLogSource` and `useRemoveLogSources`.
  - Query keys follow `['domain:action', params]`: `['otel:status']`, `['otel:presets']` and `['otel:sources', params]`. Each mutation invalidates the keys it changes; a preset change also invalidates the sources key, because the preset name appears in the source rows.
  - Types mirror the roadmap's `otel.v1` messages in camelCase, with two exceptions: `OtelStatus.diskBytes` is a `string` (Global Constraints, Wire format), and no type has `customLabels`.

- [ ] **Step 1: Write the failing tests.**
  - In `useOtel.test.tsx`, following `useUpdates.test.tsx`: `useLogParserPresets` returns the mocked list, and `useRemoveLogParserPreset` calls `removeLogParserPreset('id1')` and invalidates `['otel:presets']` and `['otel:sources']`.
  - In `otel.wire.test.tsx`, following `pages/rta/overview/export/exportRtaQueriesToCsv.wire.test.tsx:64-73`: it sets `api.defaults.adapter` to return what the gateway puts on the wire, and reads through the hooks.
    - `reads status as sent`: `{"collector_enabled": true, "disk_bytes": "10737418240", "last_error": ""}` gives `collectorEnabled === true` and `diskBytes === '10737418240'`, a string.
    - `reads source states by name`: `"state": "LOG_SOURCE_STATE_NOT_ALLOWED"` and `"state_reason"` arrive as `state` and `stateReason`.
    - `lists sources without collection requests`: a response with `log_sources` and no `collection_requests` gives `logSources`, and `collectionRequests` equal to `[]`.
    - `sends a source as the API names it`: `addLogSource({ nodeId: 'n1', kind: 'LOG_SOURCE_KIND_FILE', path: '/var/log/my app/журнал.log', presetName: 'json' })` puts `node_id`, `preset_name` and the path, character for character, in the body the adapter receives; `removeLogSources({ logSourceIds: ['id1'] })` sends `log_source_ids`; and `addLogParserPreset` reaches the adapter with `disableNotifications: true`.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/hooks/api/useOtel.test.tsx src/api/otel.wire.test.tsx`. Expected: FAIL.
- [ ] **Step 3: Implement** the API module, the types, the hooks and the mocks, following `api/rta.ts` and `hooks/api/useRealtime.ts`.
- [ ] **Step 4: Run them again.** Same command, then `cd ui && make format-check lint check-types test`. Expected: PASS.
- [ ] **Step 5: Commit.** `git add ui/apps/pmm/src`, then `git commit -s -m "PMM-15574 Add OTEL API hooks to PMM UI"`.

### Task 2: Settings → OTEL tab: the switch, settings, status, purge

> D83, D84, D86. This task also adds:
> - the size cap field with its default of 100, easy to find next to retention;
> - a switch "Pause log ingest when the disk is 80% full" (`diskPauseEnabled`, on by default);
> - while ingest is paused, a warning on this tab and on the Logs page: "Log collection is paused because the disk is N% full", with what to do (free space, raise the volume, or turn the switch off). `GET /v1/otel/status` carries `ingestPaused` and the reason;
> - the D86 notice when the passwords are unusable.
>
> While ingest is paused because the Grafana datasource user can read the logs (D89), the warning says so and links to the grant instructions. The pause and its reason come from `ingestPaused`, `ingestPauseReason` and `diskUsedPercent` of `GET /v1/otel/status`. While paused for the disk, the warning also says that the oldest logs are deleted when logs are what fills it (D101).
>
> Where a node's collector runs without the Landlock restriction (D92), the sources table says so.
>
> Tests: `shows the datasource pause reason`, `shows the paused warning`, `saves the disk pause switch`, `shows the missing passwords notice`.

**Files:**
- Create, under `ui/apps/pmm/src/pages/settings/components/otel/`: `OtelTab.tsx`, `OtelSettingsForm.tsx`, `OtelSettingsForm.schema.ts`, `OtelSettingsForm.utils.ts`, `OtelStatusCard.tsx`, `OtelTab.messages.ts`, `OtelTab.test.tsx` and `OtelSettingsForm.wire.test.tsx`
- Modify:
  - `ui/apps/pmm/src/pages/settings/Settings.types.ts` (add `'otel'` to `TabValue`)
  - `ui/apps/pmm/src/pages/settings/Settings.tsx` (a `<Tab data-testid="settings-tab-otel" value="otel">` whose label holds the text and `<PreviewChip level="tech" />`, with the other tabs at :71-99, and the content switch at :103-111)
  - `ui/apps/pmm/src/pages/settings/Settings.messages.ts`

**Interfaces:**
- Consumes `useSettings` and `useUpdateSettings` (`hooks/api/useSettings.ts`), and `useOtelStatus` and `usePurgeOtel` (Task 1).
- **The switch.** OTEL is on by default (D80); this is how it is turned off and on again, so it is the first field of the form:
  - peak-ui `SwitchInput` with `name="collectorEnabled"`, the label "Collect logs with OpenTelemetry", and a caption that says it starts a collector on PMM Server and on every node that has log sources;
  - it is a form field like the others: it is saved with the form's Apply button (`SettingsSubmitButton`), as `AdvancedSettingsForm.tsx` saves its switches (`onSubmit` at :88-123);
  - on success the form resets to the saved values and `['otel:status']` is invalidated, so the status card shows the collector starting;
  - on an error the form adds no toast: the axios interceptor already shows the response body's `message` (`api/api.interceptors.ts:49-68`). That is also how a setting locked by its environment variable reads (`PMM_ENABLE_OTEL` and the two `PMM_OTEL_*` of D67), for example in pmm-ha, where the chart sets them. The form resets to the stored settings (`reset(toFormValues(settings))`), which puts the switch back;
  - the other fields stay editable while the switch is off.
- The zod schema: `collectorEnabled` is a boolean, `logsRetentionDays` and `tracesRetentionDays` are integers 1–365, and `maxDiskGb` is an integer ≥ 1.

  Submit sends only the changed fields under `otel`, so the partial update keeps everything else. `toFormValues` and `toPayload` live in `OtelSettingsForm.utils.ts`.
- The status card reads `useOtelStatus` with a 10 s `refetchInterval` and shows whether OTEL is on (`collectorEnabled`) and whether the server collector runs (`collectorRunning`), `diskBytes` formatted from `Number(diskBytes)` against `maxDiskGb`, an error `Alert` with `lastError` when it is set, and the top senders of the last hour (`topSenders`: node name and record count), so an Admin sees which node fills the cap (D63). When `datasourceReadsLogs` is true, a warning `Alert` says that the Grafana ClickHouse datasource can read the logs and links to the grant list in the external ClickHouse docs (D64).

  Purge asks for confirmation (copy `ServiceNowDisconnect.tsx:71-97`) before calling `usePurgeOtel`.

- [ ] **Step 1: Write the failing tests.**
  - `renders Technical Preview label`.
  - `turns OTEL on`: with `collectorEnabled: false` in the settings, switch it on and apply; assert that `updateSettings` was called with `{ otel: { collectorEnabled: true } }` and that `['otel:status']` was refetched.
  - `submits only changed retention`: change logs retention to 3 and assert that `updateSettings` was called with `{ otel: { logsRetentionDays: 3 } }`.
  - `rejects retention 0`.
  - `shows env lock error and reverts`, in `OtelSettingsForm.wire.test.tsx`, which doesn't mock `api/settings`. As in `contexts/updates/updates.provider.test.tsx:14-19,66-72`, it imports `api/api.interceptors`, mocks `notistack`, and its adapter throws an `AxiosError` for the `PUT` (status 400, message "OTEL is configured via PMM_ENABLE_OTEL environment variable."). Switching the stored `true` off and applying calls `enqueueSnackbar` once, with that message, and the switch is on again.
  - `formats disk bytes from a string`: `diskBytes: '10737418240'` shows as 10 GiB.
  - `purge requires confirmation`.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/pages/settings/components/otel`. Expected: FAIL.
- [ ] **Step 3: Implement** the tab, the form, the status card and the messages, following `SshKeyForm.tsx` and `AdvancedSettingsForm.tsx`.
- [ ] **Step 4: Run them again.** Same command, plus `pnpm exec vitest run src/pages/settings`, then `cd ui && make format-check lint check-types test`. Expected: PASS.
- [ ] **Step 5: Commit.** `git add ui/apps/pmm/src/pages/settings`, then `git commit -s -m "PMM-15574 Add Settings → OTEL tab"`.

### Task 3: Parser presets section

**Files:**
- Create, under `ui/apps/pmm/src/pages/settings/components/otel/presets/`: `PresetsSection.tsx`, `PresetsSection.constants.tsx`, `PresetDialog.tsx`, `PresetDialog.schema.ts` and `PresetsSection.test.tsx`

**Interfaces:**
- Consumes the preset hooks (Task 1).
- The table is a peak-ui `Table` with `tableName="otel-presets"` and `{...tableProps}` from `useTableUrlState({ paramPrefix: 'presets' })`. Its columns are name, description, a "Built-in" badge (a `select` column filter with `filterFn: 'equals'`) and usage count. The row actions:
  - **Built-ins:** Clone, unless `cloneable` is false (a built-in that uses `filter` or `router`, D54). It opens `PresetDialog` with the name `<name>_copy` and the same operators.
  - **Custom presets:** Edit and Delete. Delete is disabled, with a tooltip, when `usageCount > 0`.
- Dialog fields: `name` (`^[a-z][a-z0-9_]*$`, at most 64 characters), `description`, and `operatorsYaml` (a multiline `TextInput` with 16 rows and a monospace font).

  On an error the dialog shows `error.response?.data?.message` whole, above the form. The preset calls turn the interceptor's toast off (Task 1), which would cut it at 120 characters.

- [ ] **Step 1: Write the failing tests.**
  - `clone prefills name and operators`.
  - `built-in has no edit or delete`, and `no clone unless cloneable`.
  - `delete disabled when in use`.
  - `keeps dialog open on server validation error`: the mocked add rejects with an `AxiosError` whose `response.data.message` is a 200-character operator error; assert that the whole message is shown and the YAML is still in the field.
  - `keeps its filter under the presets prefix`: filtering on "Built-in" writes `presets.f.builtIn` to the URL and no `sources.` parameter.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/pages/settings/components/otel/presets`. Expected: FAIL.
- [ ] **Step 3: Implement** the section and the dialog.
- [ ] **Step 4: Run them again.** Same command, then `cd ui && make format-check lint check-types test`. Expected: PASS.
- [ ] **Step 5: Commit.** `git add ui/apps/pmm/src/pages/settings/components/otel/presets`, then `git commit -s -m "PMM-15574 Manage log parser presets in the UI"`.

### Task 4: Log sources section (D7)

The UI adds and removes sources, and changes a source's preset through `AddLogSource` (Task 1). A source's path, kind and owner are its identity; to change one of them, remove the source and add it again.

**Files:**
- Create, under `ui/apps/pmm/src/pages/settings/components/otel/sources/`: `LogSourcesSection.tsx`, `LogSourcesSection.constants.tsx`, `LogSourceDialog.tsx`, `LogSourceDialog.schema.ts` and `LogSourcesSection.test.tsx`

**Interfaces:**
- Consumes `useLogSources`, `useAddLogSource`, `useRemoveLogSources` and `useLogParserPresets` (Task 1), and `useNodes` (`hooks/api/useNodes.ts:16`). A `ManagedNode` carries its `agents` and its `services`, so the dialog's node list is the nodes that have a pmm-agent, and its service list is the chosen node's `services`.
- The table is a peak-ui `Table` with `tableName="otel-log-sources"` and `{...tableProps}` from `useTableUrlState({ paramPrefix: 'sources', defaults })`. It is sorted by node by default. Its columns: node, with a `multi-select` column filter and an exact-match `filterFn` (`ui/AGENTS.md`, Tables: the default matches substrings); kind; path, or the journald units; preset; owner ("Node", "Service: <name>" or "App: <name>"); and state, as a coloured `Chip` with the reason as text.
- Row actions: Change preset (file sources only) and Remove, which asks for confirmation. For a discovered source (`discovered`) the confirmation says that removing it also stops log collection for that service and kind, and that `pmm-admin update … --collect-logs` turns it back on. Discovery keeps both changes: a removed source is not created again, and a chosen preset stays (plan 04, Task 3).
- Dialog fields, when adding:
  - node, and kind (file or journald);
  - for a file: the path, with help text "Must be under an allowed path in pmm-agent.yaml on that node. By default those are the database packages' log directories; add other directories there first" (D38);
  - for journald: the units, as a comma list;
  - preset: only selectable presets, and only for files;
  - owner: node, service or app. The service list is filtered to the chosen node, and the app name is free text;
  - time zone: optional, for file sources, an IANA name from `Intl.supportedValuesOf('timeZone')`; empty reads a time with no zone in the collector's zone (D62).

  Submit calls `addLogSource({ nodeId, … })`.
- **Change preset** opens the same dialog with node, kind, path and owner shown read-only and the preset and time zone editable. Submit calls `addLogSource` with the row's `pmmAgentId`, `kind`, `path`, owner, the new `presetName` and `timeZone`, which is sent even when empty, so clearing the field clears the zone.

- [ ] **Step 1: Write the failing tests.**
  - `renders source state reason`: a row with state `LOG_SOURCE_STATE_NOT_ALLOWED` and the reason "path /opt/x is not under an allowed path" shows both.
  - `service list filtered by node`.
  - `submits node-bound app source`: assert the payload `{ nodeId: 'n1', kind: 'LOG_SOURCE_KIND_FILE', path: '/var/log/app.log', presetName: 'json', appName: 'billing' }`.
  - `remove asks for confirmation`.
  - `changes a preset with the path unchanged`: a source with path `/var/log/my app/журнал.log` shows that path; Change preset opens the dialog with it read-only; picking `json` calls `addLogSource` with exactly that path, the row's `pmmAgentId`, kind and owner, and `presetName: 'json'`.
  - `removing a discovered source says collection stops`: the confirmation for a row with `discovered` names the service and the `pmm-admin update` command; confirming calls `removeLogSources` with `{ logSourceIds: [<the row's id>] }`.
  - `journald source has no change preset`.
  - `keeps its filter under the sources prefix`: filtering on a node writes `sources.f.nodeName` to the URL and no `presets.` parameter.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/pages/settings/components/otel/sources`. Expected: FAIL.
- [ ] **Step 3: Implement** the section and the dialog.
- [ ] **Step 4: Run them again.** Same command, then `cd ui && make format-check lint check-types test`. Expected: PASS. Then on a Feature Build: change the preset of a source added by hand, and check with `GET /v1/otel/log-sources` that the node still has one source for that path, with the new preset.
- [ ] **Step 5: Commit.** `git add ui/apps/pmm/src/pages/settings/components/otel/sources`, then `git commit -s -m "PMM-15574 Manage log sources in the UI"`.

### Task 4b: Pending log discovery in the sources table

Only this task needs plan 04, Task 3 (`collection_requests`).

**Files:**
- Modify:
  - `ui/apps/pmm/src/pages/settings/components/otel/sources/LogSourcesSection.tsx`, `LogSourcesSection.constants.tsx` and `LogSourcesSection.test.tsx`
  - `ui/apps/pmm/src/hooks/api/useOtel.ts` and `useOtel.test.tsx`

**Interfaces:**
- Consumes `collectionRequests` from `useLogSources` (Task 1): `serviceId`, `kind` (the requested log, such as `slow`), `state` (an enum name), `reason`, `nextAttemptAt` and `updatedAt`.
- A request is a row of its own only when its service has no discovered source in the list: the service's node, the owner "Service: <name>", the requested log in the path column, the state, and the reason as the server sent it. It has no preset and no actions.
- Otherwise it is shown with its source, which plan 04 keeps through a `FAILED` or `NOT_LOCAL` answer (Task 3): a `LOG_COLLECTION_STATE_CONFIGURED` request adds nothing, and any other adds its kind, state and reason to its service's discovered rows (a request carries no source id).
- While a request is `PENDING` or `FAILED`, `useLogSources` refetches every 30 s (`refetchInterval` as a function, as `pages/advisors/runs/AdvisorRuns.tsx:132`).

- [ ] **Step 1: Write the failing tests.**
  - `shows pending discovery`: a `LOG_COLLECTION_STATE_FAILED` entry with the reason "/opt/db/log is not under an allowed path; add it to log-sources.allowed-paths", for a service with no source, is a row with the state and the whole reason.
  - `shows a failed request on its source's row`: the same entry for a service with a discovered source adds no row; that row shows the reason.
  - `hides configured requests`: a `LOG_COLLECTION_STATE_CONFIGURED` entry changes nothing.
  - `refetches while a request is pending` (`useOtel.test.tsx`): the list is fetched again after 30 s of fake time with a `PENDING` entry, and not with only `CONFIGURED` ones.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/pages/settings/components/otel/sources src/hooks/api/useOtel.test.tsx`. Expected: FAIL.
- [ ] **Step 3: Implement** the rows.
- [ ] **Step 4: Run them again.** Same command, then `cd ui && make format-check lint check-types test`. Expected: PASS. Then on a Feature Build: add a MySQL service while its database is stopped, and see the request in the table with its reason; start the database, and within one retry interval the row becomes a source.
- [ ] **Step 5: Commit.** `git add ui/apps/pmm/src/pages/settings/components/otel/sources ui/apps/pmm/src/hooks/api`, then `git commit -s -m "PMM-15574 Show pending log discovery in the UI"`.

### Task 4c: Offer log collection to existing services (D2)

Needs plan 04, Task 3 (`CollectDefaultLogs`, `DiscoverLogSources`).

**Files:**
- Create: `ui/apps/pmm/src/pages/settings/components/otel/CollectDefaultLogsDialog.tsx` and its test
- Modify:
  - `ui/apps/pmm/src/api/otel.ts`, `ui/apps/pmm/src/hooks/api/useOtel.ts` and `useOtel.test.tsx`: `collectDefaultLogs({ dryRun, decline })` and `useCollectDefaultLogs`, and `discoverLogSources({ serviceId, kinds })` and `useDiscoverLogSources`
  - `ui/apps/pmm/src/pages/settings/components/otel/OtelSettingsForm.tsx` (Task 2) and its test
  - `ui/apps/pmm/src/pages/inventory/services/Services.tsx` (`renderRowActionMenuItems`) and its test

**Interfaces:**
- **The offer.** Whenever the tab loads with OTEL on, and after an Apply that turns `collectorEnabled` on succeeds, the form calls `collectDefaultLogs({ dryRun: true })`, so the offer also appears when OTEL was turned on with `PMM_ENABLE_OTEL` or the Helm value `otel.enabled`. When `serviceIds` isn't empty, `CollectDefaultLogsDialog` asks "Collect the error logs of N existing database services?", lists their names (from the inventory hook), and says that slow and general logs stay off and that `pmm-admin update … --collect-logs=none` stops a service later. When `skippedServiceIds` isn't empty, it names those services too, and says that their pmm-agent is older than 3.14.0 and that the Inventory action collects their logs once it is upgraded. "Collect" calls `collectDefaultLogs({})`, "Not now" calls `collectDefaultLogs({ decline: true })`. The answer is per service (D93), so the dialog doesn't return for these, and returns for services that become eligible later. While a dry run returns services, the Logs and Inventory pages show a banner that opens the dialog. Closing it without a choice asks again the next time the tab loads.
- **The per-service action.** For a MySQL, PostgreSQL or MongoDB service, the Inventory row menu has "Collect logs", which calls `discoverLogSources({ serviceId, kinds })` with D2's default kinds (MySQL `error`, the others `log`) and shows the returned request's state and reason in a toast. It is hidden while OTEL is off.

- [ ] **Step 1: Write the failing tests.**
  - `offers default logs once`: turning OTEL on with a dry run that returns two services shows the dialog with both names; "Collect" sends `{}`; a dry run with no `serviceIds` opens none.
  - `declines the offer`: "Not now" sends `{ decline: true }` and closes the dialog.
  - `offers when OTEL was turned on elsewhere`: loading the tab with `collectorEnabled` already true and a non-empty dry run opens the dialog with no Apply.
  - `shows the pending offer banner` (D93): the Logs and Inventory pages show it while a dry run returns services, and not after an answer.
  - `names skipped services`: a dry run with one skipped service shows its name and the pmm-agent message.
  - `collects one service's logs` (`Services.test.tsx`): the action on a MySQL row sends `kinds: ['error']`, on a PostgreSQL row `['log']`; it isn't offered on a ProxySQL row, nor while OTEL is off.
- [ ] **Step 2: Run them.** `cd ui/apps/pmm && pnpm exec vitest run src/pages/settings/components/otel src/pages/inventory src/hooks/api/useOtel.test.tsx`. Expected: FAIL.
- [ ] **Step 3: Implement** the dialog, the hooks and the row action.
- [ ] **Step 4: Run them again.** Same command, then `cd ui && make format-check lint check-types test`. Expected: PASS. Then plan 04, Task 4's upgrade check on a Feature Build.
- [ ] **Step 5: Commit.** `git add ui/apps/pmm/src`, then `git commit -s -m "PMM-15574 Offer log collection to existing services"`.

### Task 7: Collector health dashboard and alert templates

**Files:**
- Create:
  - `dashboards/dashboards/OTel/OTel_Collectors.json` (uid `pmm-otel-collectors`, Metrics datasource)
  - in `managed/data/alerting-templates/`: `otel_collector_dropping_records.yml`, `otel_collector_queue_full.yml`, `otel_logs_over_cap.yml` and `otel_logs_dropped_for_cap.yml`
- Modify:
  - `dashboards/pmm-app/src/plugin.json` (the dashboard in its `includes` array)
  - `managed/services/alerting/provisioning_render_test.go`: its test of the shipped templates loads `managed/data/alerting-templates` with `loadBuiltinTemplatesFromDir` (:53; the loader is at `managed/services/alerting/service.go:196-254`)

**Interfaces:**
- **Panels**, per `node_name`:
  - accepted log records: `rate(otelcol_receiver_accepted_log_records_total[$__rate_interval])`;
  - refused records: `otelcol_receiver_refused_log_records_total`;
  - failed sends: `otelcol_exporter_send_failed_log_records_total`, the batches a node dropped (see the dropping-records template below);
  - queue size against capacity: `otelcol_exporter_queue_size / otelcol_exporter_queue_capacity`;
  - memory limiter refusals: `otelcol_processor_refused_log_records_total`;
  - the server collector's queue: the `job="otel-collector-server"` series of the queue size against its capacity, on a panel of its own, because a batch ClickHouse refuses shows only as this queue growing (D70);
  - `pmm_managed_otel_over_cap`, and `pmm_managed_otel_dropped_partitions_total` by `reason`.

  Check each metric name against the pinned collector's `/metrics` on a Feature Build before you commit. The server collector's job, `otel-collector-server`, carries `node_name`: PMM Server's node name, which in pmm-ha is the pod's (plan 02, Task 9). So the panels and the templates group it `by (node_name)` like every node's collector, with no `label_replace`, and each pmm-ha pod's server collector is a series of its own.
- **Templates**, each named `pmm_<file name without .yml>`, with exactly the annotations `summary` and `description` (the loader's rule, `service.go:233-241`):
  - dropping records: `sum by (node_name)(increase(otelcol_exporter_send_failed_log_records_total{job!="otel-collector-server"}[10m])) > 0`, severity warning. The metric counts only batches the exporter gave up on (plan 01, Task 1, Step 1, point 7). A node's `otlp_http` retries 429, 502, 503 and 504 without a time limit and drops a batch on any other answer, so this fires when the server refused a node's batch for good: a definitive 401 or 403 for its credential, or 400 or 413 for its size (plan 01, Task 7). The server collector never gives up a batch (D70), so its series is left out; a batch ClickHouse refuses shows in the queue-full alert and `GetStatus`'s refused inserts, and the description says so;
  - queue full: `max by (node_name)(otelcol_exporter_queue_size / otelcol_exporter_queue_capacity) > 0.9 for 5m`, severity warning;
  - logs over the cap (D69): `max(pmm_managed_otel_over_cap) == 1 for 10m`, severity warning; its description says that today's logs alone exceed `max_disk_gb`, that ingest goes on until the disk watermark pauses it, and to raise `max_disk_gb` within the volume or find the noisy node in the status card's top senders;
  - ingest paused (D84): `max(pmm_managed_otel_ingest_paused) == 1 for 5m`, severity warning; its description says that log collection has stopped, because the disk is nearly full or the Grafana datasource user can read the logs (D89), and points to Settings → OTEL.
  - logs dropped before their retention for the cap (D69): `sum(increase(pmm_managed_otel_dropped_partitions_total{reason="cap"}[1h])) > 0` (plan 01, Task 10), severity warning.

- [ ] **Step 1: Write the failing test.** Extend the shipped-templates test so it asserts that the four new template names load and that each expression parses (`parser.ParseExpr`, from `github.com/prometheus/prometheus/promql/parser`). Run `cd managed && go test ./services/alerting/`. Expected: FAIL.
- [ ] **Step 2: Implement** the templates and the dashboard. Run `cleanup-dash.py` on the dashboard.
- [ ] **Step 3: Run the checks.** The same Go test, and `cleanup-dash.py --check-only`. Expected: PASS. Then, on a Feature Build, stop ClickHouse on the server (`supervisorctl stop clickhouse`) while clients send logs; within 1 minute the server queue's panel grows, and it drains after ClickHouse is started again (PMM-15593 AC). Don't stop `otel-collector` for this: pmm-managed restarts a stopped program within 30 s (plan 01, Task 6b).
- [ ] **Step 4: Commit.** `git add dashboards managed/data/alerting-templates managed/services/alerting`, then `git commit -s -m "PMM-15593 Add collector health dashboard and alerts"`.

### Task 8: Documentation and release notes

These land in the same PRs as the code they describe (D36): the PR of Tasks 2–4 adds the Settings part, and the PR of Task 7 the dashboard and alerts part.

**Files:**
- Create: `documentation/docs/configure-pmm/otel.md`, linked from the "Logs & traces (OpenTelemetry)" section and marked Technical Preview
- Modify: `documentation/mkdocs-base.yml` (nav), `documentation/docs/release-notes/next.md`

**Interfaces:**
- The page covers, following `documentation/AGENTS.md`:
  - turning OTEL off and on in Settings → OTEL: on by default (D80), and what the switch does when `PMM_ENABLE_OTEL` is set;
  - the retention and size-cap fields, the status card and Purge; ingest pauses when the disk is 80% full unless the switch is off (D84), and `max_disk_gb` is sized to the volume (D69);
  - parser presets: cloning a built-in, the validation errors;
  - log sources: adding and removing one, changing its preset, the states and their reasons, the node's allow-list and its default (D38), and what removing a discovered source does;
  - the collector health dashboard and the four alert templates.
- `next.md` gets one entry each under `## 📈 Improvements`, for PMM-15574 and PMM-15593, each opening with the linked ticket key and linking to `../configure-pmm/otel.md`.

- [ ] **Step 1: Write the page and the entries** with the PR whose behaviour they describe.
- [ ] **Step 2: Build the preview** with `make doc-build-preview` and read the rendered page. CI runs `linkspector` on it.
- [ ] **Step 3: Commit** with that PR: `git commit -s -m "PMM-15574 Document Settings → OTEL"`.

# Plan 05: Switch-over (task level)

> Execution: see [00](00-roadmap.md#how-to-execute-these-plans). This plan is expanded into a full-depth plan, through a pmm-specs PR, before it starts.

**Goal:** PMM Extensions runs its tasks through pmm-agent and through nothing else: the four seeded kinds and every new task use the new executor, the payloads read names that mention no executor, every text that tells a user to enable Nomad says what is true in 3.14.0, the release notes give the upgrade steps, and, once [plan 06](06-verification.md)'s gate has passed, the integration branch merges into `main`.

**Architecture:** No new mechanism, and no setting. This plan changes the one constant that [plan 04](04-extensions-executor.md) left at `nomad`, moves the payloads to the neutral names in the same step, wires the side-car to the credentials [plan 02](02-managed-runs-api.md) checks, and changes texts. There is no fallback to Nomad ([spec §10.2](../spec.md#102-one-release), [ADR-14](../adr/ADR-14-mixed-versions-and-nomad-removal.md)): [plan 07](07-remove-nomad.md) removes Nomad in the same release.

**Tech Stack:** Python and the side-car's shell entrypoint in percona/pmm-extensions; Go and protobuf comments in percona/pmm (`make gen`); React and TypeScript in `ui/` (pnpm workspace); MkDocs Markdown in `documentation/docs/` and readme.io Markdown in `documentation/api/`.

**Spec:** [spec §10.2, §10.3](../spec.md#102-one-release), [§8.1](../spec.md#81-a-new-executor), [§8.2](../spec.md#82-the-four-task-kinds), [§8.3](../spec.md#83-what-the-payloads-assume), [§8.5](../spec.md#85-hosts-logs-files-stop), [§9.1](../spec.md#91-who-can-start-a-run), [ADR-14](../adr/ADR-14-mixed-versions-and-nomad-removal.md), [ADR-09](../adr/ADR-09-who-may-start-a-run.md), [ADR-01](../adr/ADR-01-pmm-agent-replaces-nomad.md). Ticket [PMM-15981](https://perconadev.atlassian.net/browse/PMM-15981).

## Global Constraints

- **Needs:** [plans 01](01-agent-run-script.md) to [04](04-extensions-executor.md) merged, and [ADR-14](../adr/ADR-14-mixed-versions-and-nomad-removal.md) Accepted ([00](00-roadmap.md)). It runs beside [plan 07](07-remove-nomad.md). [Task 9](#task-9-merge-the-integration-branch-into-main), the merge into `main`, waits for [plan 06](06-verification.md)'s gate ([plan 06 Task 10](06-verification.md#task-10-release-gate)); it is not part of this plan's PR.
- **Code base:** percona/pmm `main` at `122590fc6` and percona/pmm-extensions `main` at `285f3c96dc`. Line numbers refer to those; re-check before editing.
- **Paths:** a bare path is in percona/pmm. A path in percona/pmm-extensions carries the prefix "percona/pmm-extensions".
- **Branches** ([00](00-roadmap.md#branch-and-pr-rules)):
  - percona/pmm: `PMM-15981-switch-over`, cut from the integration branch `PMM-15976-script-runs`, one PR into it.
  - percona/pmm-extensions: that repository's own rules, with a changelog fragment (`make changelog-add TICKET=PMM-15981 SECTION=changed …`, percona/pmm-extensions `changelog.d/README.md`). Its PR merges into `main` only for the release that ships script runs: from that merge on, `main` runs tasks through pmm-agent only.
- **Nothing is removed in this plan.** Nomad's server, client, binary, settings, `/nomad/`, the `nomad-agent` type and PMM Extensions' Nomad executor are removed by [plan 07](07-remove-nomad.md), in the same release.
- **There is no fallback and no setting that chooses an executor.** A task row keeps its own `backend`; `DEFAULT_TASK_BACKEND`, a constant in the code ([plan 04](04-extensions-executor.md)), names the backend of the four seeded kinds and of a task written without one. A stored task whose backend is `nomad` is refused, with a message ([plan 04 Task 10](04-extensions-executor.md#task-10-stored-nomad-tasks-and-stored-data)).
- **A host runs tasks only when its client is at or above the version gate and its owner has enabled script runs there** ([ADR-09](../adr/ADR-09-who-may-start-a-run.md), [plan 03](03-containment.md)). Every text of this plan that says how to run tasks says both.
- **The connection to PMM is unchanged.** No setting for a certificate authority is added: PMM Extensions and PMM Server share a host in this release ([spec §9.1](../spec.md#91-who-can-start-a-run)).
- **Release numbers in shipped text.** Shipped strings name the release, 3.14.0, as PMM's notices do (`documentation/docs/release-notes/3.4.0.md:72-76`) [V]. If the release moves, every row below changes together:

  | # | Shipped text | Task |
  |---|---|---|
  | 1 | The upgrade note in `documentation/docs/apps/deploy-pmm-extensions.md` | 6 |
  | 2 | The improvement entry and the highlight draft in `documentation/docs/release-notes/next.md` | 7 |
  | 3 | `documentation/api/release-notes/3.14.0.md`, its name and its text | 7 |
  | 4 | percona/pmm-extensions `changelog.d/PMM-15981.changed.md` | 1 |
  | 5 | The message that refuses a `nomad` task, if [plan 04](04-extensions-executor.md)'s text names a release | 1 (check only) |
- **Docs ride with the code** ([00](00-roadmap.md#branch-and-pr-rules)):
  - `documentation/docs/` is published from the release branch of the latest GA version, so pages changed here stay private until 3.14.0 ships (`AGENTS.md:246`) [V].
  - `documentation/api/` and the Swagger spec are uploaded from `main` on push (`.github/workflows/api-docs.yml:33-41`) [V]. [Task 7](#task-7-release-notes-and-api-docs)'s API pages go public at the merge in [Task 9](#task-9-merge-the-integration-branch-into-main), not at the release.
- **Release-note rules** are those of `documentation/AGENTS.md:173-197` [V]: entries in `documentation/docs/release-notes/next.md`, one bullet per ticket under `## 📈 Improvements`; the doc team writes the highlights.
- **Checks before a PR in percona/pmm:** what the "Verifying a change" section of its `AGENTS.md` asks for the areas touched ([00](00-roadmap.md#branch-and-pr-rules)).

## Review Focus

- **An upgraded install whose hosts have not enabled script runs.** Expected: no task runs on such a host; the task fails with "script runs are not enabled on this host"; the host list shows which hosts are left; the release notes and the deployment page give the steps ([Tasks 1](#task-1-pmm-extensions-runs-its-tasks-through-pmm-agent), [6](#task-6-user-documentation), [7](#task-7-release-notes-and-api-docs)).
- **A host below the version gate.** Expected: the host list says "too old", and a run for it is `not_started` ([Task 6](#task-6-user-documentation)).
- **A Nomad run in flight at the upgrade.** Expected: it is closed as lost at the first start, with a reason that says why, and its stored output stays readable; nothing follows it and nothing retries it ([Task 1](#task-1-pmm-extensions-runs-its-tasks-through-pmm-agent)).
- **A stored task that is a Nomad job.** Expected: its dispatch is refused with the message, a 400 on the API and a FAILED history on the periodic path (T26) ([Task 1](#task-1-pmm-extensions-runs-its-tasks-through-pmm-agent)).
- **A payload that still reads a `NOMAD_*` name.** Expected: none; the payloads move in one step, and no payload reads two sets of names ([Task 2](#task-2-the-payloads-read-the-neutral-names)).
- **The side-car calling `/v1/scripts` without the second token** gets 403 ([plan 02](02-managed-runs-api.md)). Expected: the bundled side-car always sends it, keyed with PMM Server's token, which it shares with pmm-managed ([Task 3](#task-3-side-car-wiring-pmm-endpoint-token-and-the-second-token)).
- **A release number in a shipped string that the table above does not list.** Expected: none; the expansion greps the diff for `3.14` (Global Constraints).

---

### Task 1: PMM Extensions runs its tasks through pmm-agent

**Files:**
- Modify: percona/pmm-extensions `app/tasks/models/enums.py` (`DEFAULT_TASK_BACKEND`, which [plan 04](04-extensions-executor.md) adds)
- Modify: percona/pmm-extensions `sidecar/settings.yaml` (the `TASKS:` block at `:324-337`: the `NOMAD:` block goes, so `TASKS.NOMAD` is unset in the bundle)
- Modify: percona/pmm-extensions `app/tasks/main.py` (the lifespan: close the Nomad histories that are still open)
- Modify: percona/pmm-extensions `sidecar/README.md` (the settings tables at `:66-67`, `:188-190`)
- Create: percona/pmm-extensions `changelog.d/PMM-15981.changed.md`
- Test: percona/pmm-extensions `tests/sidecar/test_embedded_settings.py`, `tests/app/tasks/test_main.py`, `tests/app/tasks/db/test_seed.py`, `tests/app/tasks/test_celery.py`, `tests/app/tasks/test_routes.py`

**Interfaces:**
- `DEFAULT_TASK_BACKEND = TaskBackendEnum.PMM_AGENT`. The four seeded kinds are reseeded at the next start with the neutral definition, because seeding updates a row whose fields changed ([plan 04 Task 4](04-extensions-executor.md#task-4-neutral-task-definitions-and-one-wrapper-per-kind)). A task written without a backend gets `pmm_agent`.
- **A Nomad run in flight at the upgrade** cannot finish: PMM Server runs no Nomad server any more ([plan 07](07-remove-nomad.md)). When `TASKS.NOMAD` is unset, the tasks service closes at start-up, after seeding, every RUNNING history that Nomad dispatched: status LOST, with the reason "PMM was upgraded while this task was running. Nomad is no longer part of PMM, so the outcome of this run is not known." A Nomad history is one whose `tracking.backend` is `nomad`, or one without that field whose root task is not Celery ([plan 04 Task 2](04-extensions-executor.md#task-2-the-pmm_agent-backend-its-settings-and-every-place-that-assumes-nomad)). Its stored output stays readable. The upgrade notes say to let tasks finish first ([Task 7](#task-7-release-notes-and-api-docs)). The condition on `TASKS.NOMAD` holds only while the Nomad executor still exists: [plan 07 Task 15](07-remove-nomad.md#task-15-pmm-extensions), in the same release, closes these histories whatever `TASKS.NOMAD` holds.
- With `TASKS.NOMAD` unset, the Nomad machinery does not start, and a stored task whose backend is `nomad` is refused ([plan 04](04-extensions-executor.md)).

**Steps:**
- Write the failing tests with the embedded profile:
  - `DEFAULT_TASK_BACKEND` is `pmm_agent`, and the four seeded kinds are seeded with it; a row that was seeded for Nomad is reseeded at start.
  - `TASKS.NOMAD` is unset: no certificate-expiry beat entry, no finishing probe, no Nomad lifecycle.
  - A RUNNING Nomad history at start → LOST with the reason; its stored output still reads; a second start changes nothing. A RUNNING `pmm_agent` history and a Celery one are untouched.
  - A task whose `data` is a Nomad job (stored through `POST /`, percona/pmm-extensions `app/tasks/routes.py:174`) [V]: the execute route answers 400 with the message, and a periodic run saves a FAILED history with it (T26).
- Change the constant; remove the `NOMAD:` block from the bundle's profile; add the start-up step.
- Check that [plan 04](04-extensions-executor.md)'s refusal message names no release, or add it to row 5 of the Global Constraints table.
- Document in `sidecar/README.md`: tasks run through pmm-agent; what a host needs; that nothing selects an executor.
- Write the changelog fragment: PMM Extensions runs tasks through pmm-agent; a host needs a client at or above the version gate with script runs enabled; a stored Nomad task is refused; a Nomad run in flight at the upgrade is closed as lost.

### Task 2: The payloads read the neutral names

Twelve payload files and the module they share read Nomad's environment variables directly ([spec §8.3](../spec.md#83-what-the-payloads-assume)). They move to names that mention no executor in one step, in the same PR as [Task 1](#task-1-pmm-extensions-runs-its-tasks-through-pmm-agent). No payload ever reads two sets of names.

All paths in this task are in percona/pmm-extensions.

**Files:**
- Modify: `app/extensions/apps/backup_mongo/pbm_creds_common.py` (`:73-95`, `:185-195`, `:315-322`, `:344`), then `make regen-pbm-payloads`
- Modify, by hand, the seven payloads that read the variables outside the generated regions: `app/extensions/apps/backup_mongo/pbm_config_payload` (`:163`), `pbm_incremental_payload` (`:100`), `pbm_logical_payload` (`:106`), `pbm_physical_payload` (`:106`), `restore/pbm_logical_restore_payload` (`:136`), `restore/pbm_physical_restore_payload` (`:136`), `restore/pbm_restore_config_payload` (`:96`)
- Modify: `app/extensions/apps/om_inventory/payload/probe.py` (`:40`, `:102-113`), `app/extensions/apps/backup_mongo/README.md` (`:102`), the docstrings of `app/tasks/connectivity/payload.py` (`:18`, `:150-153`)
- Test: `tests/app/extensions/apps/backup_mongo/test_pbm_payload_preamble.py`, `test_pbm_incremental_payload.py`, `test_pbm_storage_apply.py`, `test_pbm_compression_flags.py`, `test_pbm_textfile_collector.py`, `restore/test_payload.py`, `restore/test_pbm_restore_payload_config_normalization.py`; `tests/app/tasks/connectivity/test_payload.py`; `tests/app/host_payloads.py` (`:465-466`)

**Interfaces:**
- **What reads Nomad's environment today** [V, from a search of `app/` for `NOMAD_META_`, `NOMAD_TASK_DIR` and `NOMAD_ALLOC_DIR` outside the Nomad executor and `seed.py`]:
  - the shared module `app/extensions/apps/backup_mongo/pbm_creds_common.py`, the source of the generated regions: `NOMAD_META_CONFIG` (`:79`), `NOMAD_TASK_DIR` (`:189`), `NOMAD_META_TARGET` (`:322`);
  - the eleven MongoDB backup payloads in `app/extensions/apps/backup_mongo/`: `pbm_config_payload`, `pbm_incremental_payload`, `pbm_logical_payload`, `pbm_physical_payload`, `pbm_snapshot_payload`, `pbm_status_payload`, and under `restore/`: `pbm_force_resync_payload`, `pbm_list_payload`, `pbm_logical_restore_payload`, `pbm_physical_restore_payload`, `pbm_restore_config_payload`. Their generated regions come from the shared module; seven of them also read the variables in hand-written code, at the lines listed under Files;
  - `app/extensions/apps/om_inventory/payload/probe.py`: `NOMAD_META_CONFIG` (`:106`).
  - Besides those, `app/extensions/apps/backup_mongo/README.md` documents `NOMAD_META_CONFIG` (`:102`). `app/tasks/connectivity/payload.py` reads no environment variable: it takes `--config` from a file (`:149-160`) and names Nomad only in its docstrings. The MySQL backup payloads read none.
- **The names** ([00](00-roadmap.md#pmm-extensions-plan-04)):

  | Today | From this task on |
  |---|---|
  | `NOMAD_META_CONFIG`, the configuration as a value in the environment | `PMM_EXTENSIONS_TASK_CONFIG_FILE`, the path of a file of mode 0600 that holds it |
  | `NOMAD_META_TARGET` | `PMM_EXTENSIONS_TASK_TARGET` |
  | `NOMAD_TASK_DIR` | `PMM_EXTENSIONS_TASK_DIR` |

**Steps:**
- Write failing tests: each payload test runs with only the neutral names set; `tests/app/host_payloads.py` sets the neutral set; a search of `app/` for `NOMAD_META_`, `NOMAD_TASK_DIR` and `NOMAD_ALLOC_DIR` finds nothing outside the Nomad executor and the Nomad job specs of `seed.py`, which [plan 07](07-remove-nomad.md) deletes.
- Change `pbm_creds_common.py` and run `make regen-pbm-payloads`; change the seven hand-written reads; `make regen-pbm-payloads-check` passes.
- Change `probe.py`, the README and the connectivity payload's docstrings.

### Task 3: Side-car wiring: PMM endpoint, token and the second token

**Files:**
- Modify: percona/pmm-extensions `sidecar/settings.yaml` (the `TASKS.PMM_AGENT` block [plan 04](04-extensions-executor.md) adds)
- Modify: percona/pmm-extensions `sidecar/settings-env.sh` (only if [plan 04](04-extensions-executor.md)'s settings need a canonical name in `blank_cleared_names`, `:121-129`)
- Modify: percona/pmm-extensions `sidecar/README.md` (the `BASE_URL` row, `:233`)
- Modify: `.env.example` (the `PMM_EXTENSIONS_BASE_URL` comment, `:76-79`), `docker-compose.yml` (the `BASE_URL` comment, `:190`)
- Test: percona/pmm-extensions `tests/sidecar/test_settings_env.py`, `tests/sidecar/test_entrypoint.py`

**Interfaces:**
- Where each input comes from in the bundle:

  | Input | Source |
  |---|---|
  | PMM endpoint | `PMM.ENDPOINT: https://pmm-server:8443` (percona/pmm-extensions `sidecar/settings.yaml:81`) [V], or `EXTENSIONS_PMM_ENDPOINT` → `PMM__ENDPOINT` (percona/pmm-extensions `sidecar/settings-env.sh:158-163`) [V] |
  | Service-account token | Minted by percona/pmm-extensions `sidecar/grafana_service_account.py` and fanned out to `PMM__API_KEY` by `export_grafana_token` (percona/pmm-extensions `sidecar/entrypoint.sh:70-73`, `sidecar/settings-env.sh:148-152`) [V], or given as `EXTENSIONS_GRAFANA_TOKEN` |
  | PMM Server's token | PMM Extensions' `settings.EXTENSIONS_PMM_SERVER_TOKEN`, derived from the side-car's `SECRET_KEY` under the label `extensions-pmm-server-token` unless set explicitly (percona/pmm-extensions `app/core/config.py:480`, `:855-861`, `:939-968` at `8fe6bd1153`, [PMM-15911](https://perconadev.atlassian.net/browse/PMM-15911)) [V]; not `EXTENSIONS_INTERNAL_TOKEN`, which is PMM Extensions' own. On a single PMM Server with the built-in PostgreSQL, pmm-managed derives the same token from the same secret under the same label (percona/pmm `managed/services/om/extensions_connection.go:37`, `:59-81` at `2bd7372837`) [V]. In PMM HA and with an external PostgreSQL the secret is not shared (`build/ansible/roles/extensions/files/extensions-secrets:146-149`) [V], and PMM Server's token is `PMM_EXTENSIONS_TOKEN` on pmm-managed's side, the same value on every replica |
- The second token: header `X-PMM-Scripts-Token`, HMAC-SHA256, hex, keyed with PMM Server's token, over the label `pmm-managed-scripts-token` ([00](00-roadmap.md#pmm-managed-plan-02)). One rule in the bundle and outside it; it is never a setting of its own ([plan 04 Task 3](04-extensions-executor.md#task-3-the-client-for-scriptsservice-and-its-test-stub)).
- `BASE_URL` builds the artifact address that a Nomad host downloads a snippet from today (percona/pmm-extensions `app/extensions/apps/framework/script_helpers.py:143-168`) [V]; it has no other reader in percona/pmm-extensions (`get_base_url`, `app/extensions/deps.py:82-91`) [V]. From this plan on the tasks service reads artifacts from PMM Extensions' internal address ([plan 04](04-extensions-executor.md)), and the host fetches nothing ([spec §8.2](../spec.md#82-the-four-task-kinds)). So no host has to reach `BASE_URL` any more. The setting stays: the signed artifact address is still built from it, and only its token is read.

**Steps:**
- Write the failing tests: with the embedded profile and a `SECRET_KEY` file under `SECRETS_DIR`, the executor's requests carry `Authorization: Bearer <PMM__API_KEY>` and the `X-PMM-Scripts-Token` that [plan 02](02-managed-runs-api.md)'s fixed test vector gives for the same token; the same with `EXTENSIONS_PMM_SERVER_TOKEN` set explicitly; no new secret reaches the environment of a supervised program (the rule at percona/pmm-extensions `sidecar/entrypoint.sh:25-30`).
- Wire `TASKS.PMM_AGENT` to `settings.PMM`: no second endpoint and no second token variable.
- Rewrite the `BASE_URL` texts in `sidecar/README.md:233`, `.env.example` and `docker-compose.yml`: tasks no longer need hosts to reach it.

### Task 4: Texts in pmm-managed's `om` service and its API that say "Nomad"

**Files:**
- Modify: `api/om/v1/om.proto` (`executor_host` at `:536-537`; `:856`; `:870`; the OpenAPI description of the bootstrap call at `:1320`; `:1351`)
- Modify: `managed/services/om/bootstrap_client.go` (`:28`), `managed/services/om/inventory.go` (`:627`)
- Regenerate: `make gen`

**Interfaces:** no field, number or behavior changes. `executor_host` keeps its meaning: the executor's name for the host, which is the PMM node name (`managed/services/agents/nomad.go:35`; [spec §8.5](../spec.md#85-hosts-logs-files-stop)) [V].

**Steps:**
- Rewrite each text that says Nomad in terms of "task execution", naming no executor: for example "the task execution host that serves it" for `executor_host`, "a refresh starts one task per host", "installs MongoDB through task execution on the host".
- Run `make gen`; `buf breaking` passes inside it (`api/Makefile:6`) [V].
- Leave `managed/services/om/inventory_test.go` as it is: its four Nomad mentions (`:578`, `:918`, `:941`, `:964`) assert that a message does not mention Nomad [V], which is what this task keeps true.

### Task 5: The PMM UI

**Files:**
- Modify: `ui/packages/plugins/om/src/components/NotOnboardedDialog.tsx` (`:28`, the checklist at `:84-112`, the link at `:122`), `ui/packages/plugins/om/src/constants.ts` (`NOMAD_DOC_URL` at `:509-510`; `PMM_AGENT_AUTOMATION_MIN_VERSION` and its comment at `:516-522`)
- Modify: `ui/packages/plugins/om/src/inventoryHooks.ts` (`:29`, `:445`), `ui/packages/plugins/om/src/topologyHooks.ts` (`:29`), `ui/packages/plugins/om/src/NodesPage.tsx` (`:861`)
- Modify: `ui/packages/extensions/framework/src/components/HostSelector/isHostMismatch.ts` (`:22`), `ui/packages/extensions/framework/src/components/HostSelector/resolveExecutorHostForService.ts` (`:30`), `ui/packages/extensions/framework/src/hooks/useTaskHistoryFiles.ts` (`:32`)
- Modify: `ui/packages/extensions/api/specs/*.json` and `ui/packages/extensions/api/src/generated/*`, regenerated after [plan 04](04-extensions-executor.md)'s PR is merged
- Test: `ui/packages/plugins/om/tests/NotOnboardedDialog.test.tsx`, `ui/packages/plugins/om/tests/NodesPage.test.tsx`

**Interfaces:** none.

**Steps:**
- Write the failing test for the dialog's new checklist: PMM Client connected and at or above the version gate, script runs enabled on the host by its owner, task execution enabled for the install, and the reason PMM Extensions' host list gives for the node. Today it lists Nomad's needs: `iproute`, writable cgroups, pmm-agent 3.2.0, a server flag with a public address (`NotOnboardedDialog.tsx:84-112`) [V]; those go.
- Rewrite every UI text that says Nomad in terms of "task execution".
- Make `PMM_AGENT_AUTOMATION_MIN_VERSION` mirror `ScriptRunsSupportVersion` ([00](00-roadmap.md#pmm-managed-plan-02)), the version gate, and say so in its comment. Point the link at the page that covers task execution ([Task 6](#task-6-user-documentation)), not at `reference/nomad.md`.
- Leave the inventory's "Nomad agent" label (`ui/apps/pmm/src/pages/inventory/agents/Agents.messages.ts:35`) and type (`ui/apps/pmm/src/types/agent.types.ts:37`): [plan 07](07-remove-nomad.md) removes them.
- Once [plan 04](04-extensions-executor.md)'s PR is merged, regenerate the extensions API types in two steps (`ui/packages/extensions/api/README.md:144-153`) [V]: in percona/pmm-extensions, `python scripts/dump_openapi.py`; copy the four `specs/*.json` into `ui/packages/extensions/api/specs/`; then `pnpm --filter @pmm-extensions/api codegen` and `pnpm --filter @pmm-extensions/api exec oxfmt --write src/generated`.
- Run `pnpm --filter @pmm/plugins-om lint` and `pnpm --filter @pmm/plugins-om test` (`ui/packages/plugins/om/package.json:2`, `:11`, `:13`) [V].

### Task 6: User documentation

The pages about Nomad itself (`reference/nomad.md`, the GC section of `env_var.md`, `reference/index.md`, `pmm_components_and_versions.md`) are [plan 07](07-remove-nomad.md)'s. The pages about the host switch in PMM Client's own docs are [plan 03](03-containment.md)'s. This task covers how PMM Extensions is deployed and used.

**Files:**
- Modify: `documentation/docs/apps/deploy-pmm-extensions.md` (`:38-44`, `:71`, `:74`, `:90`, `:143`, `:145`, `:163`, `:176`, `:194`, `:197`, `:213`)
- Modify: `documentation/docs/apps/mysql-backup.md` (`:45`, `:263`), `documentation/docs/use/mongodb-operations.md` (`:17-18`, `:64`)
- Modify: percona/pmm-extensions `README.md`, `docs/customer/pmm-extensions-user-guide/README.md`

**Interfaces:** none.

**Steps:**
- Rewrite `deploy-pmm-extensions.md`:
  - drop `PMM_ENABLE_NOMAD=1`, `PMM_PUBLIC_ADDRESS` as a requirement, and `-p 4647:4647` from the three install forms, and the warning at `:176` that tasks fail without the public address;
  - drop `BASE_URL` from the three install forms (`:90`, `:163`, `:213`) ([Task 3](#task-3-side-car-wiring-pmm-endpoint-token-and-the-second-token));
  - add what a host needs to run tasks: PMM Client at or above the version gate; script runs enabled on the host by its owner, with the three ways to set it and a link to PMM Client's page ([plan 03](03-containment.md)); Python's `venv` module on hosts that run the two Python kinds, without which a run reads as not launchable, with the reason;
  - add what enabling means, in one sentence: PMM Server can then run programs on that host as pmm-agent's user, which is root on a packaged install;
  - add the upgrade note for 3.14.0: upgrade PMM Server with PMM Extensions, then the clients, then enable script runs on each host that should run tasks; let tasks finish before the upgrade; the host list shows which hosts are left;
  - keep the limitations as they are: a separate host and PMM HA are not supported (`:13`, `:15`) [V]. Add that the Docker image of PMM Client is not a supported host for tasks ([spec §14](../spec.md#14-not-in-scope)).
- Rewrite `mysql-backup.md`: at `:45`, the execution host needs PMM Client at or above the gate with script runs enabled, not "Nomad enabled"; at `:263`, output files follow `keep_files_for` on the host and PMM Extensions' own retention ([spec §6.2](../spec.md#62-what-a-run-is)).
- Drop the port 4647 step (`:18`) and table row (`:64`) from `mongodb-operations.md`.
- Preview with `make doc-build-preview` (`documentation/AGENTS.md`, "Adding a page").

### Task 7: Release notes and API docs

**Files:**
- Modify: `documentation/docs/release-notes/next.md` (`## 📈 Improvements`; a draft highlight for the doc team; `## 🧩 API changes`, as at `next.md:65`)
- Create: `documentation/api/release-notes/3.14.0.md`, in the form of `documentation/api/release-notes/3.11.0.md`. [Plan 07](07-remove-nomad.md) adds the removals to it
- Modify: `documentation/api/extensions-tasks/connectivity-check.md` (the target list at `:21`, the table at `:36`, the examples at `:46`, `:58`)

**Interfaces:**
- Connectivity targets ([plan 04](04-extensions-executor.md)): `task_execution` is the existing shared `/hosts/` probe. The `nomad` target is removed by [plan 07](07-remove-nomad.md).

**Steps:**
- Write the improvement entry, one bullet with the epic's link: PMM Extensions runs tasks through pmm-agent; no public address, port 4647 or Nomad client on hosts is needed; each run at most once, with its true outcome; script runs are off on a host until its owner enables them. Link `../apps/deploy-pmm-extensions.md`.
- Draft the upgrade highlight for the doc team: the three steps of [Task 6](#task-6-user-documentation)'s upgrade note, and that a task running under Nomad at the upgrade is closed as lost. The removal of Nomad itself is [plan 07](07-remove-nomad.md)'s highlight; the two are one section of the notes.
- Write the API changes: the `task_execution` connectivity target. No entry for `/v1/scripts`: only PMM Extensions can call it ([spec §9.1](../spec.md#91-who-can-start-a-run)), and it has no public reference.
- Rewrite `connectivity-check.md` for the `task_execution` target.

### Task 8: Feature Build and PR

**Files:** none beyond [Tasks 1](#task-1-pmm-extensions-runs-its-tasks-through-pmm-agent) to [7](#task-7-release-notes-and-api-docs).

**Interfaces:** none.

**Steps:**
- Merge `origin/PMM-15976-script-runs` into `PMM-15981-switch-over`; run `make gen` and the checks of Global Constraints.
- Build a Feature Build with this branch and the percona/pmm-extensions commit of [Tasks 1](#task-1-pmm-extensions-runs-its-tasks-through-pmm-agent) to [3](#task-3-side-car-wiring-pmm-endpoint-token-and-the-second-token). On it, check live, on a fresh install with only `PMM_ENABLE_EXTENSIONS` set: a task for a host where script runs are not enabled fails with that reason; after `scripts.enabled` is set there and pmm-agent is restarted, the same task runs through pmm-agent; a task for PMM Server's own node runs without any step on the host.
- Grep the two diffs for `3.14`; every hit is a row of the Global Constraints table.
- Open the PR `PMM-15981 Run tasks through pmm-agent` into the integration branch, with the Feature Build link.

### Task 9: Merge the integration branch into `main`

**Files:** none; the merge of `PMM-15976-script-runs` into `main`.

**Interfaces:** none.

**Preconditions:**
- [Plan 07](07-remove-nomad.md)'s percona/pmm PR is merged into the integration branch: the release has no Nomad in it. Its percona/pmm-extensions PR, stacked on this plan's, is approved and merges into that repository's `main` in the same window (Timing).
- [Plan 06](06-verification.md)'s release gate passed ([plan 06 Task 10](06-verification.md#task-10-release-gate)), with its evidence on [PMM-15982](https://perconadev.atlassian.net/browse/PMM-15982) ([00](00-roadmap.md#release-gate)).
- Every finding of the implementation security review closed or accepted in writing ([plan 06 Task 9](06-verification.md#task-9-implementation-security-review)).
- Every PR into the integration branch after [plan 06](06-verification.md)'s runs has been re-checked against the cases it touches.
- The docs rules re-checked on the `main` being merged into: `documentation/docs/` still published from the release branch (`AGENTS.md:246`, `.github/workflows/documentation.yml`), `documentation/api/` still uploaded on push (`.github/workflows/api-docs.yml`).

**Timing:** agreed with the PMM release manager. The release-candidate job cuts `pmm-3.14.0` from `main` and turns `next.md` into `3.14.0.md` (`documentation/AGENTS.md:193`) [V], so the merge lands shortly before that cut. [Task 7](#task-7-release-notes-and-api-docs)'s `documentation/api/` pages go public at the merge. The percona/pmm-extensions PRs of this plan and of [plan 07](07-remove-nomad.md) merge into that repository's `main` in the same window.

**Steps:**
- Merge `main` into the integration branch; regenerate, never hand-merge, generated files; get CI and a Feature Build green; check that `git rev-list --count origin/PMM-15976-script-runs..origin/main` is `0`.
- Open the PR into `main`, titled `PMM-15976 Run PMM Extensions tasks in pmm-agent` (at most 50 characters), listing every PR merged into the integration branch. Merge with **Squash and merge** (`dev/docs/process/GIT_AND_GITHUB.md:54`) [V]. Delete the branch.
- Run the regression on a `main` build: [Task 8](#task-8-feature-build-and-pr)'s checks again, and `GET /v1/scripts/hosts` answering as an unknown path does on a server without `PMM_ENABLE_EXTENSIONS` ([plan 02](02-managed-runs-api.md)).
- Release the percona/pmm-extensions version that pairs with 3.14.0, carrying this plan's and [plan 07](07-remove-nomad.md)'s changes; keep the two images on the same version (`.env.example`'s note on mismatched images) [V].

# Sidebar Starred section (PMM-16064)

- **Ticket:** [PMM-16064](https://perconadev.atlassian.net/browse/PMM-16064), under epic [PMM-13652](https://perconadev.atlassian.net/browse/PMM-13652).
- **Code base:** percona/pmm `main` at `1d35cf547`, Grafana 12.4.5. Line numbers refer to that commit; re-check them before you edit. The sidebar comes from [PMM-15909](https://perconadev.atlassian.net/browse/PMM-15909) ([percona/pmm#6361](https://github.com/percona/pmm/pull/6361)), not yet on `main`.

Marks used below:
- **[V]** verified in the code or on a running PMM Server.
- **[I]** inferred, or taken from upstream documentation, and not run.

---

## 1. Summary

PMM 2 listed the dashboards a user starred in Grafana; PMM 3's menu does not, so starring a dashboard has no visible effect in PMM 3. This adds a **Starred** section at the top of the sidebar that lists the signed-in user's starred dashboards in an order the user chooses, lets the user unstar them from there, and keeps that order on the PMM Server so it follows the user to any browser.

**What gets built:**

1. **The starred list comes from Grafana** and updates as soon as a dashboard is starred or unstarred anywhere in Grafana.
2. **A Starred section** above Monitor, with an empty state, a collapsed-rail form, and an edit mode that reorders entries by pointer, keyboard or menu and unstars them with a remove button.
3. **The order is saved per user in pmm-managed**, as a list of dashboard UIDs on the user's existing `user_flags` row, read and written through `/v1/users/me`.

Grafana stays the only record of *which* dashboards are starred; PMM stores only their *order*.

**Decisions:** [§7](#7-decisions).

---

## 2. Current state

- Grafana keeps stars per user and per dashboard, with no order [V]. `GET /graph/api/search?starred=true&type=dash-db` lists them, sorted by title [V]. The search lists only the stars of one organization: the user's current one, unless `X-Grafana-Org-Id` names another [V]. PMM supports only the main organization (ID 1), and pmm-managed checks roles there only [V]. The search API returns at most 1000 results unless asked for more [I].
- Grafana 12.4.5 fires no event when a dashboard is starred or unstarred. Its star button saves with `POST` or `DELETE /graph/api/user/stars/dashboard/uid/<uid>` [V]. The same API also takes the numeric dashboard id, and Grafana saves through the `collections.grafana.app` stars API when a feature flag turns that on [I].
- Grafana rejects a dashboard UID longer than 40 characters (`uid too long, max 40 characters` in the 12.4.5 binary) [V].
- pmm-managed already keeps per-user UI state, the product tour flags and the update snooze, in the `user_flags` table, one row per Grafana user ID (`managed/models/user_flags_model.go:29`) [V]. `GET /v1/users/me` creates the row on first use and `PUT /v1/users/me` updates only the fields sent (`managed/services/user/user.go:61`, `managed/services/user/user.go:88`) [V].
- pmm-managed finds the user by calling Grafana's `/api/user` with the caller's own session, so a user can only read and write their own row; users who share a login share it [V].
- `/v1/users` needs the Viewer role (`managed/services/grafana/auth_server.go:110`) [V].
- The UI's axios interceptor shows an error snackbar for failed PMM API requests, but not for Grafana API requests (`ui/apps/pmm/src/api/api.interceptors.ts`) [V].
- The UI loads `/v1/users/me` at sign-in, with the rest of the user data the navigation is built from (`ui/apps/pmm/src/contexts/user/user.provider.tsx`) [V]. It does not refetch queries on window focus (`ui/apps/pmm/src/App.tsx:20`) [V].
- For update requests, the PMM API tells "not sent" apart from "empty list" with the `common.StringArray` wrapper (`api/common/common.proto`, used by `environment_variable_names` in `api/inventory/v1/agents.proto:1235`) [V]. List columns are `VARCHAR[]` mapped to `pq.StringArray` (`managed/models/advisor_run_model.go:55`) [V].

---

## 3. Design

### 3.1 The starred list

- **Grafana** (percona/grafana) publishes `DashboardStarsChangedEvent` after it saves a star. Every star button goes through `useStarItem` or `DashboardSrv.starDashboard`: the dashboard header, the legacy dashboard nav and the Dashboard list panel. **pmm-compat** forwards the event to the PMM UI as `DASHBOARD_STARS_CHANGED` (`ui/apps/pmm-compat/src/compat/stars.ts`, new). A star from the dashboard header reaches the section on 12.4.5 [V].
- **PMM UI** fetches the list with TanStack Query (`ui/apps/pmm/src/hooks/api/useStarredDashboards.ts`, new) for signed-in users only, and invalidates it on that message (`ui/apps/pmm/src/contexts/grafana/grafana.provider.tsx`).
- **Unstarring from the section** calls the same Grafana API from the PMM UI, outside the Grafana frame, so Grafana publishes nothing; the UI reloads the list itself (§3.5). It then posts `REFRESH_DASHBOARD_STARS` to the Grafana frame, where pmm-compat publishes `DashboardStarsRefreshEvent` and Grafana refetches its stars, so the open dashboard's star empties [V]. Each direction has its own message type: where Grafana runs as the top window (the paths exempt from the redirect), the messenger posts to Grafana itself, so one type for both would echo back.

### 3.2 The section

- **Placement:** first section of the sidebar, above Monitor, each entry with the dashboard's title and a dashboard icon. An entry opens its dashboard and keeps the current time range, like the other dashboard entries.
- **Highlight:** the sidebar looks for the current page in Starred first, so a starred dashboard is highlighted there and not also in its own menu, whatever the URL's slug or query.
- **Empty:** a short note on how to star a dashboard. In the collapsed rail an empty section folds away, since its heading would be a second divider.
- **Rail:** entries stay reachable with their name in a tooltip, and the section reads as a divider like the others.
- **Edit mode:** with one or more entries, an **Edit starred dashboards** button on the heading turns the entries into rows; **Done editing** turns them back, and so does collapsing the sidebar or removing the last entry. Links are disabled while editing.
- **Reordering:** with two or more entries, each row has a handle. A row moves by drag, from the keyboard (dnd-kit's `KeyboardSensor`: Space on its handle picks it up, the arrow keys move it, Space drops it), or through the handle's menu (**Move up**, **Move down**). Only Space picks a row up, so Enter keeps opening the menu. Escape cancels a drag, or else leaves edit mode and returns focus to the button. The pick-up, each move, the drop and a cancel are announced to screen readers.
- **Removing:** each row has a remove button (a trash icon, labelled **Remove from Starred**) after the handle. It unstars the dashboard (§3.5); no confirmation, since starring it again is one click. Focus moves to the next row's remove button, or the previous one at the end of the list, and the removal is announced to screen readers.

### 3.3 The order on the server

**API** (`api/user/v1/user.proto`), new fields only:

```
GET /v1/users/me
{ "user_id": 1, ..., "starred_dashboards_order": ["mysql-instance-overview", "pmm-home"] }

PUT /v1/users/me
{ "starred_dashboards_order": { "values": ["pmm-home", "mysql-instance-overview"] } }
```

- `GetUserResponse` and `UpdateUserResponse` gain `repeated string starred_dashboards_order`. The response matters: the UI replaces its cached user with the `PUT` response, so leaving the field out there would drop the order from the cache after any tour or snooze update.
- `UpdateUserRequest` gains `optional common.StringArray starred_dashboards_order`. Not sent leaves the order unchanged; an empty `values` clears it.

**Storage:** a nullable `starred_dashboards_order VARCHAR[]` column on `user_flags`. Nullable needs no backfill and no column `DEFAULT`; NULL is returned as `[]`.

**Validation** in the service, answered with `InvalidArgument`: at most 1000 UIDs, each 1 to 40 characters, no duplicates. The server does not check that the dashboards exist: the UI shows only UIDs that Grafana returns as starred, so a stray UID is inert.

### 3.4 Keeping the saved order in step

**Rule: the saved list always equals the list the sidebar shows.**

The UI shows the saved UIDs that are still starred, in their saved order, followed by any starred dashboard the list lacks, in Grafana's order. Whenever that differs from what is saved, the UI saves it. This one rule gives every behaviour the ticket asks for:

| Event | Shown | Saved |
|---|---|---|
| User reorders | new order | new order |
| Dashboard starred | appended last | list with it last |
| Dashboard unstarred | removed | list without it, so starring it again puts it last |
| First visit with stars and nothing saved | Grafana's order | that order, so later stars go last instead of falling in by title |
| Nothing changed | saved order | no request |

Guards, so a save never uses stale data or loops:

- `DASHBOARD_STARS_CHANGED` invalidates both the starred list and `/v1/users/me`. Without the second, a tab opened earlier would merge a new star into its old copy of the order and overwrite a reorder made in another tab.
- No save while either list is loading, refetching or failed.
- The same list is never sent twice in a row, so a failing request does not repeat.
- Every `/v1/users/me` save, the order's and others such as the tour's, runs one after another (one TanStack mutation `scope`), so quick menu moves reach the server in order and an older answer never lands after a newer one.
- A save cancels the `/v1/users/me` reloads still in flight before it stores its answer: a reload the server answered before the save could otherwise land after it and bring the old order back.
- The list and the unstar ask Grafana for the main organization (`X-Grafana-Org-Id: 1`). The order is one list per user, so a user who switched to another organization would otherwise save that organization's stars over it.
- A starred entry links to its dashboard with `orgId=1`, so opening it in a new tab or reloading it switches Grafana back to the main organization. An in-app click from another organization does not move the Grafana frame, since pmm-compat is enabled only in the main organization; that holds for every menu link.
- No save while an unstar from the section is pending, so a failed unstar leaves the saved order as it was.

**Moves stay instant.** The drag code reorders the rows synchronously when a row is dropped, so the section keeps the order in local state, updates it at once and saves in the background. When the saved order changes, for example from another tab, the section takes it.

**Failure:** a failed save shows an error snackbar and the section falls back to the order on the server.

### 3.5 Unstarring from the section

- The UI sends `DELETE /graph/api/user/stars/dashboard/uid/<uid>` through a TanStack mutation in `ui/apps/pmm/src/hooks/api/useStarredDashboards.ts`.
- The entry is hidden as soon as the request starts, and stays hidden until Grafana confirms and the starred list without it is back, so it never flashes back in. On success the UI reloads the starred list and `/v1/users/me` together, as for `DASHBOARD_STARS_CHANGED` (§3.4), and the rule in §3.4 then saves the order without it.
- **Failure:** the entry returns in its place, the saved order is untouched, and an error snackbar says **Failed to remove the dashboard from Starred**. The section shows that snackbar itself, since the interceptor covers only PMM API requests (§2).

---

## 4. Acceptance criteria

| AC | Covered by |
|---|---|
| 1. Starred above Monitor, title and icon | §3.2 |
| 2. Star or unstar anywhere updates the section without a reload | §3.1 |
| 3. Opens with the time range; only highlighted entry | §3.2 |
| 4. Empty note | §3.2 |
| 5. Edit starred dashboards, Done editing, collapse ends it | §3.2 |
| 6. Drag, keyboard, menu, Escape, announcements | §3.2 |
| 7. Order survives a reload; new star last; unstarred leaves | §3.3, §3.4 |
| 8. Rail tooltips and divider | §3.2 |
| 9. 900px height never hides the heading or its button | §3.2 |
| 10. Unit tests and pmm-qa e2e | §5 |
| 11. Unstar a dashboard from the section in edit mode | §3.2, §3.5 |

---

## 5. Tests

- **T1, pmm-managed unit** (`managed/services/user/user_test.go`): default `[]`; set; a tour or snooze update leaves the order; empty clears it; each validation error with its exact message. The file already uses `testdb`, and the column's round trip through the migration is what these tests check.
- **T2, API** (`api-tests/user/`): with throwaway Grafana users, as `api-tests/user/snooze_test.go` does, a Viewer saves and reads back an order, and two users do not see each other's.
- **T3, pmm-compat and percona/grafana unit:** Grafana's star event reaches the PMM UI, and the PMM UI's message makes Grafana reload its stars without being sent back; Grafana publishes the event once a star is saved, and the refresh event invalidates both of its star caches.
- **T4, UI unit:** the merge; a save on reorder, new star and unstar; no save while loading or after a failure for the same list; revert on failure; an unstarred entry hidden until the list without it is back, then saved without it; a failed unstar that puts the entry back unsaved; the section's interactions (§3.2), including removing a lone entry and where the focus goes.
- **T5, pmm-qa e2e:** star a dashboard from its header and see it in Starred; reorder, reload, and see the order kept; remove an entry, reload, and see it gone.
- **T6, manual on a live server:** the order follows the user to a second browser; a pmm-managed restart keeps it; two users keep separate orders.

---

## 6. Risks and compatibility

- **API:** new fields only; `buf breaking` passes. Older clients ignore them.
- **Schema:** one forward-only migration adding a nullable column, cheap on any table size.
- **Upgrade:** existing users have no saved order; their first visit saves the current one (§3.4).
- **Load:** one small `PUT` per reorder or star change, plus one per user with stars on the first visit after upgrade.
- **Security:** a user writes only their own row; the input is at most about 40 KB; no LBAC impact, since the list holds UIDs and reveals no dashboard.
- **HA:** works unchanged on the shared PostgreSQL.
- **Changes outside the PMM UI:** stars changed through Grafana's API, or in Grafana opened on its own, are reconciled on the next PMM UI load. A dashboard unstarred and starred again while no PMM UI was open keeps its old place.
- **Grafana fork:** the two events need percona/grafana#948, which merges before percona/pmm#6520. See D11.

---

## 7. Decisions

| # | Decision | Rejected alternatives |
|---|---|---|
| D1 | Grafana's stars stay the only record of which dashboards are starred; PMM stores only the order. | A copy of the stars in PMM, which would need a two-way sync with Grafana's star button. |
| D2 | The order lives in pmm-managed, on the user's `user_flags` row. | Browser local storage (the prototype), which does not follow the user. Grafana's `userstorage.grafana.app`, which works on 12.4.5 [V] but is `v0alpha1`, with no compatibility promise across Grafana upgrades, and sits outside PMM's API, tests and docs. Grafana preferences `navbar.bookmarkUrls`, which belongs to Grafana's bookmarks feature and holds URLs. The collections stars API, which is alpha, behind a flag, and has no order. |
| D3 | A field on `/v1/users/me`, not a new endpoint. | A dedicated `/v1/users/me/starredDashboardsOrder`: a plainer body, but a second request and loading state at sign-in; `/v1/users/me` is already loaded then, with the rest of the user. |
| D4 | `common.StringArray` in the update request; a nullable `VARCHAR[]` column. | A table with one row per star and a position, where every reorder rewrites many rows. JSONB, which gains nothing here. |
| D5 | The saved list equals the shown list, and the UI writes it back when they differ (§3.4). | Saving only on reorder, which breaks "a new star goes last" after a reload and lets an unstarred dashboard come back in its old place. pmm-managed resolving the list by calling Grafana, an extra call per load for data the UI already has. |
| D6 | Saves use fresh data only, and a star change refetches the order too (§3.4). | Versioned writes with a conflict check: more machinery than a sidebar order needs. |
| D7 | Last write wins across tabs and browsers. | See D6. |
| D8 | At most 1000 UIDs of 1 to 40 characters, no duplicates; no existence or character check. | Checking each UID against Grafana, which costs a call per save and protects nothing. |
| D9 | The server work ships in the same ticket and pull request as the section. | A separate backend ticket and pull request. |
| D10 | The section unstars through Grafana's star API, with no confirmation, and hides the entry until the list without it is back (§3.5). | A confirmation dialog, friction for a step undone with one click. An undo snackbar, more machinery than the step needs. Hiding the entry only until Grafana confirms, which lets it flash back in until the list reloads. |
| D11 | Grafana and the PMM UI tell each other about star changes through two events added to percona/grafana (§3.1). | pmm-compat wrapping `window.fetch` to spot star requests, which ties it to Grafana's URLs and leaves Grafana's star stale after an unstar from the section. pmm-compat setting the star through `window.__grafanaSceneContext`, a debugging hook with no compatibility promise across Grafana upgrades. Reloading the dashboard, which re-runs every panel to fix one icon. One event both ways, which echoes back and cancels the PMM UI's own refetch. |
| D12 | The saved list holds dashboard UIDs only, in a field named for starred dashboards. Once it ships, the field and its column stay: proto changes are additive and migrations forward-only. | A generic list of starred items (dashboards, PMM pages and apps) owned by PMM, to depend less on Grafana. Nothing but dashboards can be starred until PMM pages can ([percona/pmm#6216](https://github.com/percona/pmm/pull/6216), §8), and while Grafana's star buttons record the stars, a PMM copy of the set would drift from them (D1). That work brings its own list. |

---

## 8. Out of scope

- Starring PMM pages and apps ([percona/pmm#6216](https://github.com/percona/pmm/pull/6216)).
- Ordering other sidebar sections, or hiding sections per user ([PMM-14629](https://perconadev.atlassian.net/browse/PMM-14629)).
- A shared order per team or organization.
- Anonymous visitors, who cannot star.

# Plan 01: save the Starred order per user (percona/pmm)

Implements [spec.md §3.3 and §3.4](../spec.md#33-the-order-on-the-server). Line numbers refer to percona/pmm `main` at `1d35cf547`.

The work goes on the PMM-16064 branch, after the commits that build the section, and ships in the same pull request (D9). That branch is stacked on [percona/pmm#6361](https://github.com/percona/pmm/pull/6361), so the pull request merges after it.

## Server

1. **API** (`api/user/v1/user.proto`):
   - import `common/common.proto`;
   - `GetUserResponse` (line 15) and `UpdateUserResponse` (line 41): `repeated string starred_dashboards_order = 8`, commented as the UIDs of the user's starred dashboards in the order the sidebar lists them;
   - `UpdateUserRequest` (line 31): `optional common.StringArray starred_dashboards_order = 6`, commented with the replace semantics (not sent leaves it, empty clears it).
2. **Generated code:** `make gen` rewrites `api/user/v1/user.pb.go`, `api/user/v1/user.pb.gw.go`, `api/user/v1/user.pb.validate.go`, the user swagger JSON, `api/swagger/` and `api/user/v1/json/client/`. Run `make check` (buf lint).
3. **Migration** (`managed/models/database.go`, after `131` at line 1382; take the next free number at merge time):
   ```sql
   ALTER TABLE user_flags ADD COLUMN starred_dashboards_order VARCHAR[]
   ```
4. **Model** (`managed/models/user_flags_model.go:29`): `StarredDashboardsOrder pq.StringArray` with `reform:"starred_dashboards_order"`; `make gen` rewrites `managed/models/user_flags_model_reform.go`.
5. **Helpers** (`managed/models/user_flags_helpers.go`): `StarredDashboardsOrder *[]string` in `UpdateUserParams` (line 34), applied in `UpdateUser` (line 98) when not nil.
6. **Service** (`managed/services/user/user.go`):
   - `UpdateUser` (line 88): when `req.GetStarredDashboardsOrder()` is not nil, validate its values before the transaction (at most 1000, each 1 to 40 characters, no duplicates; `status.Error(codes.InvalidArgument, …)`, values quoted as `'%s'`) and pass them to the helper;
   - `GetUser` (line 61) and `UpdateUser`: return the field, NULL as an empty list.
7. **Unit tests** (`managed/services/user/user_test.go`), spec T1.
8. **API tests** (`api-tests/user/starred_dashboards_order_test.go`, new), spec T2. Needs the license header (`make check-license`).

Checks: `go test ./managed/services/user/... ./managed/models/...`, `bin/golangci-lint run --new-from-rev=$(git merge-base origin/main HEAD)` on the changed packages, `go tool go-sumtype ./...`, `make format`, then `make env-up`, `make env-root TARGET=run-managed-ci` and `make api-test` for T2.

## UI

9. **Types** (`ui/apps/pmm/src/types/user.types.ts`): `starredDashboardsOrder: string[]` in `UserInfo` (line 62); in `UpdateUserInfoPayload` (line 71), leave that field out and add `starredDashboardsOrder?: { values: string[] }`.
10. **Mutation** (`ui/apps/pmm/src/hooks/api/useUser.ts`): reuse `useUpdateUserInfo` (line 44), which already writes the response to `['user:me']`, sending only that field with `scope: { id: 'starred-dashboards-order' }`.
11. **Refetch on star change** (`ui/apps/pmm/src/contexts/grafana/grafana.provider.tsx`): `DASHBOARD_STARS_CHANGED` also invalidates `['user:me']`.
12. **Order and saving** (next to `ui/apps/pmm/src/hooks/api/useStarredDashboards.ts`): a hook that returns the starred dashboards in the saved order and saves the shown list when it differs, with the guards of spec §3.4. The navigation provider (`ui/apps/pmm/src/contexts/navigation/navigation.provider.tsx`) uses it in place of the plain starred list.
13. **Section** (`ui/apps/pmm/src/components/sidebar/starred-section/useStarredOrder.ts`): keeps local state for instant moves, calls the save on each move, takes the incoming order when it changes; on a failed save, the API error snackbar every request already gets (`ui/apps/pmm/src/api/api.interceptors.ts`) and the server's order.
14. **Tests:** spec T4, next to each changed file.

Checks: `cd ui && make test && make lint && make format-check && make check-types`, then spec T6 on a live server.

## pmm-qa

15. Spec T5 in percona/pmm-qa, once the feature build carries both parts.

## Commits

| # | Commit message | Content |
|---|---|---|
| 1 | `feat: add starred dashboards order to the user API` | step 1 |
| 2 | `chore: regenerate the user API` | step 2 |
| 3 | `feat: save the starred dashboards order per user` | steps 3 to 8 |
| 4 | `feat: keep the starred order on the server` | steps 9 to 14 |

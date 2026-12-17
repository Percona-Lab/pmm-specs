# ADR-05: Run records in their own tables, with retention

- Status: Accepted (2026-12-14), at the review of this design ([Percona-Lab/pmm-specs#25](https://github.com/Percona-Lab/pmm-specs/pull/25))
- Date: 2026-11-18
- Tickets: [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976)
- Planned in: [plan 02](../plans/02-managed-runs-api.md)

## Context

A run needs a record on PMM Server: its state, its reason, its output until the caller has copied it, and stops that are not yet delivered.

pmm-managed has `jobs` and `job_logs` for backups [V]:
- `jobs` has one JSON column for the request and one for the result, a `done` flag and an `error` text, plus `retries` and `interval` for retried backups. It has no state, and no link from a job to its agent that is enforced (`managed/models/database.go:521-534`, `:652-664`).
- `job_logs` is keyed by `(job_id, chunk_id)` and has no column for the stream.
- Neither is ever cleaned: `CleanupOldJobs` exists and has no caller (`managed/models/job_helpers.go:156-160`).

The prototype stores runs in those tables. To do so it adds a column to `job_logs` when pmm-managed starts, outside the migration list, and changes how every job type's log chunk is inserted [V].

PMM Extensions is the system of record for task history. It keeps its own rows without limit, and its own copy of the output for 90 days (`app/tasks/config.py:234-236`, `app/tasks/celery.py:574-582` in percona/pmm-extensions) [V]. The spike's first round measured 2,449 kept runs at 3.4 MB of tables, and a line of output a second at 4.2 MB an hour [V].

## Options

1. **Reuse `jobs` and `job_logs`** (the prototype). Rejected: retention would have to delete from tables that hold backup history; a run needs fields those tables lack; and the change of the shared insert touches backups.
2. **Own tables.**
3. **No record in pmm-managed; relay everything to the caller as it arrives.** Rejected: delivery would then depend on PMM Extensions being up at every moment, and a held stop needs a home in any case.

## Decision

Option 2, through one entry at the end of the migration list in `managed/models/database.go`.

- `script_runs`: one row per run. It holds the state and its reason, the exit code, the times of each state, bytes stored and dropped, the time a stop was asked for, and the request without its secrets: file names with their sizes and modes, the command, the names of the environment variables, the limits.
- `script_run_logs`: `(run_id, chunk_id)` as the key, the stream, the data, and the time pmm-agent read the chunk, by the host's clock. Rows go when the run goes.
- A stop that is not yet delivered is the `stop_requested_at` column of the run's row: the stop is sent again at each check while the column is set and the run is open. A table of its own would repeat the run's id and its pmm-agent, with at most one row per run.
- **Never stored:** the content of `files` and the values of `env`. No hash of a file is stored either: nothing reads one, the caller has the content it sent, and the hash of a short secret can be guessed.
- **Retention:** a finished run and its output are deleted 3 days after pmm-managed stored its final state, by a leader service, as the existing cleaner does for Action results (`managed/cmd/pmm-managed/main.go:1366`).
- One run's stored output is capped by `max_output_bytes`: 16 MiB by default, 100 MiB at most.
- All stored output together is held to 1 GiB: beyond that the cleaner deletes the output of the oldest finished runs first. The output of open runs is never deleted, so the total can pass 1 GiB for as long as open runs alone hold more than that (open question [O6](../spec.md#13-risks-and-open-questions) of the spec).
- **The cleaner counts on the server's clock.** It deletes by `final_at`, the moment pmm-managed stored the final state. The `finished_at` that pmm-agent reports is kept for display only: a host whose clock is behind by more than the retention would otherwise get its run deleted at the next pass, possibly before the caller has read the final state.
- **Why 3 days.** The copy is a relay, and the retention is the time PMM Extensions may be down or behind before it misses a run's output. A day covers a restart; 3 days cover a weekend. The total cap, not the retention, is what protects the disk.

## Consequences

- Backup tables and backup code are not touched.
- PostgreSQL's growth is bounded by 3 days of runs, by the total cap, and by each open run's own cap while it runs. An install that runs one task a minute with 10 KiB of output holds about 45 MiB. The cap matters most in PMM HA, where PostgreSQL's volume is 10 GB by default.
- A caller that reads a run later than 3 days after its end gets "not found". PMM Extensions has its own copy by then.
- The command and the file names of a run are stored in clear. A caller must not put a secret in an argument or a file name; secrets go in a file's content.
- One more migration on a list that grows quickly: ten were added in the six weeks before this was written. The number is chosen when the PR is opened.

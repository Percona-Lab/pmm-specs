# ADR-26: The collector's user

- Status: Proposed. Supersedes ADR-08 once accepted: it changes ADR-08's choice of user and keeps its allow-list rules.
- Date: 2026-11-17, revised 2026-12-13 (D38, D39), 2026-12-14 (D47) and 2026-12-20 (D71)
- Tickets: PMM-15567, PMM-15572, PMM-15577, PMM-15591

## Context

- ADR-08 runs the collector as the non-root `pmm-agent` user when pmm-agent runs as root, and checks paths against an allow-list on the node.
- The client packages give that user the whole install tree: `build/packages/deb/postinst:12` and `build/packages/rpm/client/pmm-client.spec:66,215` run `chown -R pmm-agent:pmm-agent /usr/local/percona/pmm`. `pmm-agent.service` has no `User=`, so root runs `pmm-agent` and the exporters from a tree that `pmm-agent` can write. A compromised collector running as `pmm-agent` could replace `bin/pmm-agent` and get root on the next restart (review of 2026-11-13 on Percona-Lab/pmm-specs#9).
- PMM is moving pmm-agent itself to a non-root user.

## Options

1. Keep ADR-08, and make `bin/`, `exporters/`, `tools/` and `config/` root-owned in the packages.
2. Run the collector as a dedicated user that owns only its data directory.
3. Run the collector under pmm-agent's own user, as the exporters run.

## Decision

Option 3 (D35).

- The collector runs under pmm-agent's user, with no credential switch: root in today's packages, uid 1002 in the Docker image, and the non-root user pmm-agent moves to later.
- ADR-08's rules on what the collector may read stay as they are:
  - `pmm-agent.yaml` holds the allow-lists, `log-sources.allowed-paths` and `log-sources.allowed-journald-units`. The server can't change them.
  - Symlinks are resolved before the check, and paths containing `..` are rejected.
- Three rules change, because the reader is now root:
  - **The defaults** are the database packages' log locations (`/var/log/mysql`, `/var/log/mysqld.log`, `/var/log/mariadb`, `/var/log/postgresql`, `/var/log/mongodb`, `/var/log/mongo`, `/var/log/valkey`, `/var/log/redis`, `/var/lib/pgsql/data/log` (D96), and `/var/lib/pgsql/*/data/log`, where `*` is one path segment) and the database units for journald [I], not all of `/var/log`. ADR-08 chose `/var/log` for a reader that file permissions still limited; a root reader would hand `/var/log/secure` or the audit log to any PMM Admin, and every node's token is an Admin. The node's admin adds directories for OS and application logs (D38, D47).
  - **A discovered path bypasses nothing** (D47). ADR-08 accepted paths that pmm-agent discovered from the database outside the allow-list. That needs proof that the endpoint pmm-agent talks to is the instance that owns the file, and every value pmm-agent could compare comes from the endpoint itself. So a discovered path or unit is checked against the allow-lists like a hand-typed one. The marker-file check stays, to file a log under the right service; it is not a security boundary.
  - **Operators** are checked on the node, not only on the server: allowed types only, none that writes files, no field rooted at `resource`, and no write to `file_log`'s `log.file.*` attributes (D39).
- Files the collector opens later, through a glob or a rotation pattern, are checked when read: pmm-agent's own `filter` operator, first in every file source, drops every line from a file that resolves outside the source's directory or the allow-list, and a line without a resolved path (D71; plan 02, Task 6). It runs before any preset operator, so no preset can change what it reads. The guard is best-effort against a local user who can write in an allowed directory, and a hard link from an allowed directory passes unless the host sets `fs.protected_hardlinks=1`.
- Where the kernel supports Landlock, pmm-agent also applies it to the collector, without changing its user (D92).
- The packages don't add the `pmm-agent` user to `systemd-journal` or `adm`: nothing runs as that user today. The docs give the commands for when pmm-agent runs as a non-root user.

## Consequences

- While pmm-agent runs as root, the collector runs as root. It parses log content that database users can influence, with full privileges. The allow-list, checked when the config is rendered, and the read-time guard are the only limits on what it reads and ships. The threat model (PMM-15591) records this.
- A compromised collector has pmm-agent's privileges: its binaries, its configuration, and the exporter processes, with the database credentials they hold [I]. A compromised exporter has the same today.
- Running as root, the collector reads every database log that lies in the allow-list, on every OS, so packaged installs with default layouts need no permission step. A database that logs to another directory needs that directory added to the allow-list, and the collection request's reason says so. When pmm-agent runs as a non-root user, a log its groups can't read needs one documented command per database and OS (D30).
- The supervisor starts the collector as it starts an exporter: no per-process credential code.
- PMM-15572's acceptance criterion "never as root" no longer holds, and the ticket is updated.
- `pmm-admin add logs --path /var/log/syslog` is refused on a default install until the node's admin allows the path. That is the price of not letting the server choose what a root process reads.

# PMM specs

Specs, implementation plans and architecture decision records (ADRs) for [Percona Monitoring and Management](https://github.com/percona/pmm). Code stays in the component repos; the design behind it lives here.

Layout and rules: [AGENTS.md](AGENTS.md).

## Index

| Folder | Topic | Status |
|---|---|---|
| [PMM-14247-mcp](tickets/PMM-14247-mcp/) | MCP endpoint in PMM Server | Phases 0–1 merged into `PMM-MCP-GA`; design for phases 2–5; ADR-05, 10, 17 and 18 proposed, ADR-16 deferred, the rest accepted |
| [PMM-15299-operations-for-mongodb](tickets/PMM-15299-operations-for-mongodb/) | Operations for MongoDB as built on `main`: the baseline that later Operations epics change | Describes `main`; its review checks it against the code |
| [PMM-15383-backup](tickets/PMM-15383-backup/) | Backup and restore for managed clusters in Operations for MongoDB, built on Percona Backup for MongoDB | Draft for discussion; open points in spec §20; nothing accepted |
| [PMM-15567-otel](tickets/PMM-15567-otel/) | OpenTelemetry logs and traces | Design; refresh for 3.12.0 in review; ADRs partly accepted |
| [PMM-15785-qan-clickhouse-db](tickets/PMM-15785-qan-clickhouse-db/) | QAN database consistency across ClickHouse replicas (PMM HA) | Design, in review |
| [PMM-15859-managed-clusters](tickets/PMM-15859-managed-clusters/) | MongoDB managed clusters in Operations for MongoDB: cluster records, operations, import, release, uninstall, projects | In progress; built in draft pull requests on `PMM-15859-managed-clusters`; this folder is the epic's design review, with a map from each spec item to its pull requests |
| [PMM-15976-script-runs](tickets/PMM-15976-script-runs/) | Script runs in pmm-agent for PMM Extensions tasks, and the removal of Nomad | Design, in review; ADR-01 accepted, ADR-02 to ADR-14 proposed |

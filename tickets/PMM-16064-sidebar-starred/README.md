# Sidebar Starred section

- **Ticket:** [PMM-16064](https://perconadev.atlassian.net/browse/PMM-16064), under epic [PMM-13652](https://perconadev.atlassian.net/browse/PMM-13652).
- **Status:** spec in review. The sidebar section, unstarring from it and the order saved on the server are in review in [percona/pmm#6520](https://github.com/percona/pmm/pull/6520), stacked on [percona/pmm#6361](https://github.com/percona/pmm/pull/6361).
- **Related:** [PMM-15909](https://perconadev.atlassian.net/browse/PMM-15909) (the new sidebar this builds on, [percona/pmm#6361](https://github.com/percona/pmm/pull/6361)), [PMM-15353](https://perconadev.atlassian.net/browse/PMM-15353) (design and prototype, [percona/pmm#6090](https://github.com/percona/pmm/pull/6090)), [PMM-15162](https://perconadev.atlassian.net/browse/PMM-15162) (starred dashboards missing from the PMM 3 menu).
- **Repos touched:** percona/pmm (API, pmm-managed, UI, pmm-compat), percona/pmm-qa (e2e tests).

| Path | Content |
|---|---|
| [spec.md](spec.md) | What gets built and why: the starred list from Grafana, the section with its reordering and unstarring, the order saved per user in pmm-managed, how the saved order stays in step, tests, decisions D1 to D12 |
| [plans/01-server-order.md](plans/01-server-order.md) | Saving the order: API, migration, model, service, API tests, then the UI wiring (percona/pmm) |

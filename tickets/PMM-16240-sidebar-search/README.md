# Sidebar search

- **Ticket:** [PMM-16240](https://perconadev.atlassian.net/browse/PMM-16240), under epic [PMM-13652](https://perconadev.atlassian.net/browse/PMM-13652). Target 3.15.0.
- **Status:** spec in review. Implementation starts from [percona/pmm#6520](https://github.com/percona/pmm/pull/6520) (Starred), stacked on [percona/pmm#6361](https://github.com/percona/pmm/pull/6361) (the new sidebar).
- **Related:**
    * [PMM-15353](https://perconadev.atlassian.net/browse/PMM-15353): design and prototype, [percona/pmm#6164](https://github.com/percona/pmm/pull/6164), [percona/pmm#6175](https://github.com/percona/pmm/pull/6175), [percona/peak-ui#71](https://github.com/percona/peak-ui/pull/71).
    * [PMM-15909](https://perconadev.atlassian.net/browse/PMM-15909): the sidebar.
    * [PMM-16064](https://perconadev.atlassian.net/browse/PMM-16064): Starred.
    * [PMM-15162](https://perconadev.atlassian.net/browse/PMM-15162): PMM 3 menu usability.
- **Repos touched:** percona/pmm (UI, Peak UI, pmm-compat, API, pmm-managed, nginx config, dashboards build, docs), percona/pmm-qa (e2e tests).

| Path | Content |
|---|---|
| [spec.md](spec.md) | What gets built and why: entry points, the index and its sources, panel search with its index file and places step, the Viewer inventory endpoint with LBAC, settings field anchors, actions, Recent, loading, tests, decisions D1 to D16, and the ticket's tables |

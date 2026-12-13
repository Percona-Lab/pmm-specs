# OTel 07: Access Hardening of Existing Surfaces Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. The steps, files and test cases of each open task are in its private Jira ticket, not in this file.

**Goal:** Close the access-control gaps on existing surfaces that the research for this epic found. Two are closed in 3.11.0. Two changes are open; for each, this plan names the component and the property the change must establish.

**Architecture:** Independent changes, one ticket and one PR each:
1. percona/grafana, the plugin client middleware (open);
2. pmm-managed's auth server and qan-api2 (done in 3.11.0);
3. service-account and anonymous credentials (covered by 3.11.0);
4. pmm-managed's Query Analytics ingest (open).

**Tech Stack:** Go (pmm-managed, the Grafana fork).

**Spec:** analysis §7.1 and §10, and decisions D17 and D44. The open changes are filed in the PMM Jira project per [`SECURITY.md`](https://github.com/percona/pmm/blob/main/SECURITY.md), so that Percona's fix timelines apply. This repository is public, so this file holds no detail of an issue that is not fixed yet. Keep such detail out of branch names, commit messages and PR descriptions as well.

## Global Constraints

The roadmap's global constraints apply. In addition:
- **Fail closed.** A restricted request that can't be filtered is refused, never served unfiltered.
- **Full-access users see no change:** users with the default "Full access" role, and every user while access control is disabled.
- **Each task merges on its own:** one ticket and one PR. Task 1 goes first, then Task 4.
- **`<KEY>`** is the Jira key filed per `SECURITY.md` before the task starts; the branch is `<KEY>-<words>`.
- **Tests:** each open task is done when the test cases in its ticket pass, as unit tests in the changed package and on a Feature Build, with access control on and off.

## Review Focus

The concrete cases for each item are in the tickets.

1. **Access control disabled.** Expected: no change for anyone, on every path touched here.
2. **A user with full access:** a role with an empty filter, alone or next to roles with filters (`managed/services/grafana/auth_server.go:578-584`). Expected: no change.
3. **A restricted user on a path that can't apply the user's filters.** Expected: the request is refused with a message that says why.

---

### Task 1: Data sources and access roles (open)

- **Component:** percona/grafana, the plugin client middleware chain (`pkg/services/pluginsintegration/clientmiddleware/`, registered in `pkg/services/pluginsintegration/pluginsintegration.go:222-223`).
- **Property:** when a request carries a user's access-role filters, a data source either applies them or refuses the request. No data source type serves such a user unfiltered.
- **Tests:** the test cases are in the private Jira ticket for this task.

### Tasks 2 and 3: done in 3.11.0

- **Task 2, access roles on Query Analytics query details:** PMM-15697 (`a98506570a`).
- **Task 3, service-account and anonymous credentials:** 3.11.0 covers it. With access control on, they are refused on every path that access roles filter (PMM-15339, `9663fd6813`).

### Task 4: Labels that access roles match on (open)

- **Component:** pmm-managed's Query Analytics ingest (`managed/services/qan/client.go`), which builds the labels stored with each Query Analytics row.
- **Property:** the labels that access roles match on are the ones PMM inventory holds for the row's service, node and agent. No other input to that code can set or replace them.
- One design decision is left to the security reviewer named in PMM-15591. The ticket describes it; record the outcome there.
- **Tests:** the test cases are in the private Jira ticket for this task.

# ADR-09: Who may start a run, and the default state

- Status: Accepted (2026-12-14), at the review of this design ([Percona-Lab/pmm-specs#25](https://github.com/Percona-Lab/pmm-specs/pull/25))
- Date: 2026-11-18
- Tickets: [PMM-15976](https://perconadev.atlassian.net/browse/PMM-15976)
- Planned in: [plan 02](../plans/02-managed-runs-api.md); [plan 03](../plans/03-containment.md) for the host switch; [plan 04](../plans/04-extensions-executor.md) for PMM Extensions

## Context

Starting a run executes a program on a database host, as root where pmm-agent is root ([ADR-07](ADR-07-run-as-user.md)). Who may do that is the most sensitive decision in this epic.

What PMM offers [V]:
- Authorization is by Grafana role, by URL prefix and for some paths by HTTP method, in two tables (`managed/services/grafana/auth_server.go:54-149`, `:153-177`). A path with no rule needs the Grafana server admin.
- There is no permission for a single feature. Access Roles filter what a user can see by label; they do not grant actions.
- PMM Extensions calls PMM with a service-account token.
- On a single PMM Server with the built-in PostgreSQL, pmm-managed and the PMM Extensions side-car share the side-car's `SECRET_KEY`. pmm-managed derives from it the internal token it presents when it calls PMM Extensions as itself (`managed/services/om/extensions_connection.go:33-81`).
- In PMM HA, and with an external PostgreSQL, that secret is not shared (`build/ansible/roles/extensions/files/extensions-secrets:146-149`). The internal token then comes from `PMM_EXTENSIONS_TOKEN`.
- PMM Extensions is enabled by `PMM_ENABLE_EXTENSIONS`, which is read at start-up and is not a stored setting.
- No feature of pmm-agent can be switched off on the host in a way the server cannot override. The closest precedent is the allow-list of [PMM-15567 ADR-08](../../PMM-15567-otel/adr/ADR-08-file-read-trust.md), which lives in `pmm-agent.yaml`.

PMM Extensions decides which person may run which task, and does so today.

The prototype's rule is `/v1/scripts`: Admin, and nothing else.

## Options

1. **The Admin role alone.** Rejected: a role is not an identity. Running programs on database hosts should need proof of which service is calling, and not only a role.
2. **A new permission in PMM**, such as an Access Role that grants "may run scripts". Rejected for now: PMM has no permission model to add it to. [PMM-15791](https://perconadev.atlassian.net/browse/PMM-15791) plans one for another feature; this decision can move onto it when it exists. Option 4's second token is the stopgap until then.
3. **An endpoint that is not reachable from outside PMM Server**: its own port, outside nginx. Rejected: PMM Extensions runs in its own container, so the port would have to be reachable from it anyway, with its own credential, and it would be a second way into pmm-managed beside nginx.
4. **The Admin role, and proof that the caller is PMM Extensions.**

## Decision

Option 4.

**On the server:**
- `/v1/scripts` needs the Admin role at nginx's `auth_request`. The service's gRPC name is not reachable through nginx; it gets the same rule as a safeguard.
- Every call must also carry a second token in a header. It is derived under a label of its own from the internal token the two already share: the one pmm-managed presents when it calls PMM Extensions as itself. pmm-managed gets that token from the side-car's `SECRET_KEY`, or from `PMM_EXTENSIONS_TOKEN` where the secret is not shared; PMM Extensions knows it as `EXTENSIONS_INTERNAL_TOKEN`. pmm-managed compares the header in constant time and answers 403 without it.
- Where pmm-managed has no internal token (PMM Extensions is not enabled, its secret cannot be read, or its address is configured without a token), the API answers an authenticated caller as an unknown path does. An empty token never becomes a key.
- There is no other switch. Script runs are **off** on an install without PMM Extensions and **on** with it.
- Which person may run which task stays in PMM Extensions.

**On the host:**
- Script runs are **off** on a host until its owner enables them. `pmm-agent.yaml` gains `scripts.enabled`, with the flag `--scripts-enabled` and the variable `PMM_AGENT_SCRIPTS_ENABLED`, false by default. Until it is set, pmm-agent refuses every run and reports it; the host list shows the reason. The server cannot change it.
- Why opt-in. Once the server enables PMM Extensions, every host at the version gate would otherwise execute scripts, as root on a packaged install, unless its owner opted out. Database hosts usually belong to another team than PMM Server, and that team's consent has to be explicit. PMM Extensions is in Tech Preview with few installs, so opt-in costs little now; going from opt-out to opt-in after a release would be a breaking change, and the other direction is not.
- PMM Server's own pmm-agent gets its command line from `pmm-managed-init`, which writes it at container start. It sets the flag there when the condition that turns the API on holds, and pmm-managed decides the API with the same function: where the API is on, script runs are on for the server's own node.

**In the protocol:**
- pmm-managed sends a run only to an agent at or above the version gate, and accepts a run's messages only from that agent ([ADR-04](ADR-04-acknowledged-delivery.md)).

## Consequences

- The Admin role alone cannot start a run.
- Whoever holds the internal token can. It travels on every call pmm-managed makes to PMM Extensions, so that connection has to be private or encrypted. This is why the two must share a host in this release: traffic between the two containers is not encrypted, and PMM's deployment page lists a separate host under its limitations (`documentation/docs/apps/deploy-pmm-extensions.md:13` in percona/pmm) [V]. The trust is the one PMM Extensions already has: it holds the tasks, their inputs and the credentials they use.
- In PMM HA the same `PMM_EXTENSIONS_TOKEN` has to be set on every replica.
- This decision does not change PMM's agent authentication or PMM Extensions' own access control.
- No public address and no extra port is needed for tasks, which removes one of the costs of Nomad ([spec §3.1](../spec.md#31-nomad-in-pmm-today)). There is a second switch, on the host: it is one line of configuration, and it is the host owner's consent.
- An operator who wants tasks on a host enables script runs there. An install that runs tasks through Nomad today does so on each host once its client is upgraded; the release notes say so, and the host list shows which hosts are left.
- `pmm-admin config` does not pass the flag through in the first release.
- The API is PMM Extensions' only. A person with the Admin role cannot call it with `curl`, by design. A user interface or a public API for running scripts would need its own decision.
- The second token changes when the secret does. Both sides derive it at start-up, so a rotation needs a restart of both.
- No setting for a certificate authority is added to PMM Extensions' connection to PMM. Verifying PMM Server's certificate there would protect nothing yet: the other direction is plain HTTP in the bundled set-up (`managed/services/om/extensions_connection.go:54-55` in percona/pmm) [V], and whoever reads that traffic can compute the second token. The setting comes with support for a separate host, when both directions are encrypted together and the bundle has a certificate to ship. This closes open question [O5](../spec.md#13-risks-and-open-questions) of the spec.
- **The second gate is recorded where people look for access rules:** in `managed/AGENTS.md`, and in a comment at the `/v1/scripts` rule in `managed/services/grafana/auth_server.go`, so that someone who reads the role table learns that it is not the whole check.
- **The end state.** The second token is a stopgap until PMM has its own permissions (option 2). The API carries no acting user today, so that move needs three things: the person passed in `StartRun` and stored on the record; a decision on whether PMM Extensions or PMM is the authority for who may run what; and label filtering for `ListHosts`. All three are additive, and none is built now.
- This decision waits for the security design review before [plan 02](../plans/02-managed-runs-api.md) builds it ([roadmap](../plans/00-roadmap.md#plans-and-order)).

## Note, 2026-12-21: the key is PMM Server's own token

[PMM-15911](https://perconadev.atlassian.net/browse/PMM-15911) gives pmm-managed a token of its own for PMM Extensions. The internal token of this decision is the one pmm-managed presents when it calls PMM Extensions as itself, and with PMM-15911 that is no longer PMM Extensions' `EXTENSIONS_INTERNAL_TOKEN`:

- pmm-managed derives it from the side-car's `SECRET_KEY` under the label `extensions-pmm-server-token`, or takes it from `PMM_EXTENSIONS_TOKEN` (`managed/services/om/extensions_connection.go:37`, `:42-81` at percona/pmm `2bd7372837`) [V].
- PMM Extensions knows it as `EXTENSIONS_PMM_SERVER_TOKEN`, derived under the same label unless set, and refuses to start when it equals `EXTENSIONS_INTERNAL_TOKEN` (`app/core/config.py:855-861`, `:939-968` at percona/pmm-extensions `8fe6bd1153`) [V].
- `EXTENSIONS_INTERNAL_TOKEN` stays PMM Extensions' own token, and PMM Extensions refuses it on the routes PMM Server calls (`app/api/deps.py:80-85`, `:197-200` at `8fe6bd1153`) [V].

So the second token is keyed with `EXTENSIONS_PMM_SERVER_TOKEN` on PMM Extensions' side, and with what `ResolveExtensions` returns on pmm-managed's side, as before. The decision does not change: the header, its label `pmm-managed-scripts-token`, the HMAC, and what the second token protects stay as above. The spec and the plans call this token PMM Server's token.

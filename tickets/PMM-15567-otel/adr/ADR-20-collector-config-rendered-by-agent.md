# ADR-20: Node collector config rendered by pmm-agent

- Status: Proposed. This changes the wording of PMM-15572 ("pmm-managed generates the collector config and pushes it").
- Date: 2026-10-10, revised 2026-12-13 (D39, D40), 2026-12-14, 2026-12-18 and 2026-12-20 (D77)
- Tickets: PMM-15567, PMM-15572, PMM-15574

## Context

pmm-managed normally sends exporters their config as text files, which pmm-agent renders with Go `text/template`, with the server credentials in scope. For the collector, that config would contain user-supplied preset text and file paths. Two problems follow:
- Any template syntax in that text could expand the credentials into the config, and from there into stored records.
- pmm-agent can't apply its allow-list (ADR-08) to opaque YAML without parsing it.

## Options

1. pmm-managed renders the full YAML, with template delimiters chosen per config so they can't collide with user text.
2. pmm-managed sends typed parameters, and pmm-agent renders the YAML.

## Decision

Option 2.

**pmm-managed sends** an `OtelCollectorParams` message in `SetStateRequest`:
- the sources, with ids, paths or units, preset operator lists and identity attributes;
- the node identity;
- the queue size;
- and later, the traces receiver.

**pmm-agent:**
- checks each source against its allow-list and for readability, and reports a state for each source, also when no source is accepted and the collector isn't started;
- checks each operator list against the operator allow-list itself, and doesn't rely on the server's validation; a source that fails is dropped with the state `PRESET_REJECTED` (D39);
- accepts an agent id and source ids only when they are canonical UUIDs, since they become paths and component names, and rejects preset YAML with anchors, aliases, merge keys or tags;
- validates a new config with its own collector before swapping it in, and keeps the running one when the new one is refused;
- re-renders when a node-local input changes, such as a file that appears, and restarts the collector only when the rendered config changed (D40);
- builds the collector YAML from typed structs, with no templates;
- fills in the server endpoint and credentials from its own config, and sends to PMM Server's local receiver only when its own flag says so, which only PMM Server's pmm-agent sets (D77);
- escapes `$` in user strings as `$$`, so the collector's `${…}` expansion can't run;
- writes the config with mode 0600 into its temp directory, which it wipes at every start, and keeps only the checkpoints and the queue in its data directory (D77).

## Consequences

- No user text passes through a template, so this class of credential leak is gone.
- The allow-list is enforced per source, and each source reports why it is or isn't collecting.
- The node trusts the server for neither paths nor operators: a compromised server can't make a root collector write files or strip the read-time guard.
- New collector features need a pmm-agent release, as new exporter flags already do. The server decides what to send by agent version.

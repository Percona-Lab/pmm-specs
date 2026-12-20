# ADR-28: Amendments to accepted records

- Status: Proposed. Amends ADR-01, ADR-03, ADR-06, ADR-09, ADR-11, ADR-12 and ADR-13 in the six points below; the rest of each record stays in force. Revised on 2026-12-18: the `filter` and `redaction` processors join the build (D55, D57). Revised on 2026-12-20: point 6, no disk watermark (D69); point 3, the module versions and the component names (D73).
- Date: 2026-12-14
- Tickets: PMM-15567, PMM-15590

## Context

Planning and review found six places where an Accepted record can't be followed as written. An accepted record is never rewritten to change its decision, so the changes are recorded here, each with its reason.

## Options

1. Follow the accepted wording and accept the problem each point describes.
2. Supersede each of those records with a full new record.
3. One record that amends the points and leaves the rest of each record in force.

## Decision

Option 3.

1. **ADR-03, "the node's only OTEL collector".** A collector belongs to a pmm-agent, not to a node: pmm-agent runs it, and PMM allows more than one pmm-agent on a node. There is one collector per pmm-agent. A node normally has one pmm-agent, so it normally has one collector; with more, a log source names the pmm-agent.
2. **ADR-06, "binds `127.0.0.1` by default" and "unless an admin sets one".** The node's trace receiver binds loopback only, with no option to change it, until the receiver can authenticate senders. An open port would relay any peer's spans to PMM Server under the node's identity.
3. **ADR-09, the component list.** The `batch` processor is left out of the build unless plan 01's spike shows the exporter can't batch after its disk queue (D41). The only config provider is `file` (D73). The build may hold fewer components than ADR-09 lists, and no others except the `filter` processor, which drops records older than the retention (D55), and the `redaction` processor, which masks secrets by key name (D57). The modules aren't all at one release: at v0.167.0 `transformprocessor` is v1.6.0, `otlpreceiver` and the `file` provider v1.73.0, and the rest v0.167.0, so the manifest pins each module at the version its release pairs it with. The build names `filelog` and `otlphttp` `file_log` and `otlp_http`, as v0.167.0 prints them; the old names are deprecated aliases (D73).
4. **ADR-11, "built-ins can be cloned".** A built-in preset that uses `filter` or `router` can't be cloned: both take expressions, which custom presets may not use. The API marks such a preset with `cloneable = false`.
5. **ADR-12, "downgrade leaves the `otel` database and the new tables unused".** It doesn't: every install has the collector's agent row (ADR-25), which an older pmm-managed can't send state for or list. A downgrade means restoring a backup made before the upgrade, as for any PMM release.
6. **ADR-01, "a disk watermark is required", and ADR-13, "paused ingest".** The first release has no disk watermark and never pauses ingest (D69). Retention and the size cap bound the logs, and an alert fires when today's logs alone exceed the cap. So the collectors' health alerts cover dropped records, full queues and logs over the cap, not paused ingest.

## Consequences

- The plans can be followed without contradicting an accepted record.
- Collecting traces from another host waits for receiver authentication.
- A user who wants a variant of a non-cloneable built-in writes a custom preset without expression operators, or asks for a new built-in.
- A disk filled by other data doesn't stop log ingest, as it doesn't stop QAN or VictoriaMetrics; `max_disk_gb` is sized to the volume.
- ADR-02 needs no amendment: a source's custom labels are not copied onto records (D52).

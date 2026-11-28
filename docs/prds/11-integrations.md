# SS-11 — Standalone clients, NeonLink, portability and remotes
Status: proposed | Owner: platform | M0–M7+

INT-01 Local service single source of truth for graph, object store, device adapters and reconciliation. Native macOS Swift/CoreMIDI client and CLI share versioned authenticated IPC with plugin. Linux/headless/mobile later; no mandatory cloud.
INT-02 NeonLink optional reference capture node: capability negotiation, device/patch/firmware identity, MIDI routes, tempo, song/part/project references and permitted backups. Adapter exposes only observed fields; reconnect/idempotency and clock ownership explicit. No duplicate hardware writes or MIDI playback. Firmware tools stay separate from normal recall.
INT-03 Portable studio.lock plus permitted content-addressed assets, dependency report and acquisition instructions. Imported lockfile is desired state only; no implicit installation. Support project/album/live-set tags, sharing and forking as future workflow.
INT-04 Optional remotes: authenticated object/ref sync, verify digest, preserve divergent branches, explicit merge, scoped access and encryption; no mandatory upload, secrets excluded. Large asset quotas and retention policy. Remote never directly writes instruments.
INT-05 Future package/firmware integration with NeonLink registry: exact compatibility, provenance, original package formats, approved adapter and separate recovery gate. No claims that all vendors are open source.
## Acceptance
Offline CLI/desktop/plugin same snapshot; missing service safe; node disconnect/reconnect no duplicate events; portable export/import with missing/restricted assets; remote conflict preserves both refs; no unintended upload; imported manifest cannot execute hardware writes. 

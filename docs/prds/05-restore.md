# SS-05 — Selective recall and reconciliation
Status: proposed | Owner: core/integrations | M4–M5

## Workflow
Read current available state -> select desired checkpoint and categories -> generate dry-run plan -> approve exact plan -> revalidate preconditions -> optional backup -> apply supported operations in dependency order -> read back -> report. Compare before playback on project open; never automatically apply.

## Requirements
RES-01 MUST classify planned actions: matched, automatic, manual, blocked, disconnected, unknown, destructive. Include target identity, preconditions, dependencies, expected effect, verify strategy, plan hash and expiry.
RES-02 MUST support restoring only selected patches, mixer/effects, MIDI routing, tempo, sample refs or other supported fields; leave today's arrangement unchanged unless explicitly selected and supported. No whole-project overwrite by default.
RES-03 MUST require user approval, fresh identity and current-state precondition. Use per-device write lease, idempotent command IDs, journal and bounded retry only where safe. Stop on uncertain outcome; no promise of global atomicity.
RES-04 MUST report verified, transferred-unverified, manual pending, blocked, failed and partial results. Readback compare where supported; backups and rollback only where actually supported. No success based solely on transfer.
RES-05 Firmware excluded from MVP recall. Future workflow separate explicit approval, compatible hardware revision, signed/trusted provenance, hash, stable power, known recovery, verified result. Never silently downgrade.
RES-06 Performance lock blocks writes during live use; no writes on load, undo, automation, bounce, state serialization or branch navigation. A/B recall is explicit apply, not timeline scrubbing.
## Acceptance
Dry run sends zero write traffic; disconnect and stale plan block; unsupported/unknown cannot mark verified; partial failure preserves exact journal; duplicate command not repeated; manual checklist remains pending until confirmed; firmware difference is warning only. [Restore chart](../diagrams/restore.svg).

# PRD-003 — Capture, diff and reconciliation
Status: proposed | Version 0.1

![Semantic diff](diagrams/diff.svg)
![Restoration plan](diagrams/restore.svg)

## Evidence model
Each captured field is observed, inferred, user-supplied or unavailable; include source, adapter version and time. Confidence is distinct from restore capability. Opaque SysEx and files are hashed; semantic decoding never invents values. Passive observation of CC does not prove device state.

## Plan and apply
1. Select desired snapshot; identify current physical targets.
2. Capture available current state, compare, and resolve dependencies.
3. Generate read-only plan: unchanged, automatic, manual, blocked, disconnected, unknown or destructive. Include exact target, preconditions, expected changes and verification strategy.
4. Approve specific plan; recheck target and freshness; backup where supported.
5. Apply bounded operations in dependency order; journal progress; stop safely on uncertainty.
6. Read back where supported; report verified, transferred-unverified, manual-pending or failed. Never promise atomic restoration across devices.

Firmware changes are excluded from MVP; later require separate approval, exact revision and recovery path. No rollback promise for unsupported instruments. Never transmit arbitrary imported SysEx without adapter validation/explicit review. Protect active performance from configuration writes. Analog settings are manual tasks, not automatic success.

## Acceptance
Dry run emits no write traffic; duplicate devices cannot be confused; unplugging aborts dependent writes; stale plan rejected; partial restore reports exact outcomes; missing assets block dependent action; invalid hash rejected; verified readback compared to target; unsupported state never marked restored.

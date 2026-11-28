# SS-13 — Security, privacy and reliability
Status: proposed | Owner: security/QA | All milestones

Threats: malicious lockfile/blob/SysEx, wrong target, duplicate plugin instances, stale plan, local IPC impersonation, unsafe host callback, accidental recording/upload, corruption, storage exhaustion, plugin scanner crashes, firmware supply chain.

SEC-01 Strict versioned bounded parsers, path traversal and archive bomb rejection, hash verification, no arbitrary scripts or executable commands from metadata. Adapter allowlist/review and versioned capabilities.
SEC-02 Authenticated local IPC using OS identity/permissions and scoped tokens where needed; no public listener by default; secrets in OS credential store, never in project or logs. Rate limits and idempotency.
SEC-03 Capture consent, path/device scope, transparent background activity, pause, delete/export controls; audio separately opt-in. No cloud by default; future remote opt-in. No proprietary binary distribution without rights.
SEC-04 Hard separation realtime callback and service; no blocking, device I/O or filesystem in audio callback. Serialization bounded cached data. Service loss pass-through, explicit stale state; no hardware writes on load/save/automation/bounce.
SEC-05 Per-endpoint write lease, explicit apply plan, stale/identity recheck, verified readback and journal. Performance lock. Firmware isolated and separately approved after compatibility/power/recovery proof.
SEC-06 Crash-consistent repository, quotas, retention roots, backup/export, integrity scrub. Preserve last valid snapshot and embedded references; no false save confirmation or success.
## Acceptance
Fuzz parsers, malicious imports, local unauthorized IPC, stale/replayed command, wrong target, corrupt/torn writes, full disk, service crash, concurrent instances, callback stress, offline bounce, audio consent/overflow, export redaction. Independent review before real hardware writes and before optional remotes. Record unresolved risks and evidence; no mocked-only production claims.

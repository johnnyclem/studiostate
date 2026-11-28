# SS-10 — Analog recall, audio references and sound bookmarks
Status: proposed | Owner: capture/UX | M3 manual; M7+ enhancements

ANA-01 Manual equipment inventory: analog mixer, modular rack, pedals, knob positions, patch-cable and signal routing photographs, annotations and checklist. Store original photo hash, timestamp, equipment identifier and user-supplied confidence.
ANA-02 Restore presents ordered manual tasks; never represents physical settings as automatically restored. User can confirm individual steps, attach new reference and preserve uncertainty. Future vision estimates of knob/cable state must be reviewed, not treated as verified.
AUD-01 Optional audio references attach short clips to checkpoints or sound bookmarks. Explicit separate opt-in, visible recording indicator, configurable duration/size/retention, no recording by default. Capture only audio available to authorized plugin/adapter; no assumption of whole studio mix.
AUD-02 Audio callback copies into bounded preallocated buffer when enabled; background encoding/storage; dropped frames flagged. No realtime I/O. Audition isolated from original project playback, safe output level and explicit action.
AUD-03 References are evidence of audible result, not reconstructable audio undo. Session archaeology correlates timestamps and capture scope, no ungrounded attribution. Export only permitted recordings.
## Acceptance
Manual checklist remains pending until confirmation; image missing/corrupt reported; audio off by default; bounded capture, overflow and retention tests; no recording on offline bounce unless explicitly specified and tested; audition does not change gear. 

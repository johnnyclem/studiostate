# SS-08 — Host integrations and cross-DAW matrix
Status: proposed | Owner: integrations | M2/M4

Generic plugin serialization is baseline where host supports it; richer capture and lifecycle evidence are host-specific. No universal private plugin state access.

| Host | Candidate path | Status |
|---|---|---|
| Ableton Live | VST3 + Max for Live Live Object Model + authorized project watch | research |
| Logic Pro | AU + authorized project watch | research |
| REAPER | VST3 + ReaScript/native extension | research |
| Bitwig | VST3 + extension API | research |
| Cubase / Studio One / FL Studio | VST3 + project watch, optional supported API | research |
| Pro Tools | AAX later | deferred |

DAW-01 MUST document per-host/version capability: save evidence, identity, transport, tracks, clips, mixer, parameters, automation, routing, project files, readback and safe writes. Unsupported fields explicit.
DAW-02 Bridge uses authenticated local IPC, stable IDs and rebinding on project changes; no duplicate MIDI or writes. Enumerate only authorized/exposed parameters. No undocumented private APIs required.
DAW-03 Project monitoring reads only consented paths; host-specific save event is confirmed only if semantics verified. Separate autosave and Save As where distinguishable.
DAW-04 Validate real host matrix before advertising support; project open, save/reopen, duplicate, undo, offline bounce, plugin missing, host caching and bridge disconnect. Record version/OS/format.
References for feasibility: https://help.ableton.com/hc/en-us/articles/5402681764242-Controlling-Live-using-Max-for-Live and https://docs.juce.com/develop/classjuce_1_1AudioProcessor.html . No compatibility certification yet.

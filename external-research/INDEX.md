# Research index

**Last `/gr` pass: 2026-12-23 — CHECK-IN.** Inbox empty. **NEW: scubasteve2365's Death Stranding VR** (Director's Cut, MIT, v1.1 of 2026-12-22): both eyes from the same moment, DLSS in both, first or third person, gamepad, **no motion controls**. One topic (its cheaper second eye and a memory limit it hit) and a watch-list drop; this project was already parked.

_Previous: **Last `/gr` pass: 2026-11-14 (check-ins beside the Keeper's sweep of the same day) — CHECK-IN.** Inbox empty; watch check only: no Death Stranding VR mod with tracked hands found. Nothing new._

_Previous: **Last `/gr` pass: 2026-11-07 (estate sweep) — CHECK-IN.** Inbox empty; watch check only: no Director's Cut VR mod beyond the old vorpX work-in-progress and fan demos; the Minecraft passthrough mod has no commits since 2026-10-05. Nothing new._

_Previous: **Last `/gr` pass: 2026-10-26 — CHECK-IN.** Inbox empty; board unchanged since 10-16. The Minecraft passthrough mod had two more commits (2026-10-05): the game draws its whole UI into one full-screen target in a single pass, and the clip planes are read each frame; added to its 2026-10-04 topic. Camera path unchanged._

_Previous: **Last `/gr` pass: 2026-10-16 (estate sweep) — CHECK-IN.** Inbox empty. First live session happened today. One search for a film-grain / chromatic-aberration switch found none for the Director's Cut (a ReShade preset, and a Death Stranding 2 fix that only covers depth of field); a negative from one search._

_Previous: **Last `/gr` pass: 2026-10-04 (estate sweep) — CHECK-IN.** Inbox empty. A Minecraft passthrough mod (MIT) maps the camera on our exact exe and names a built-in first-person switch; Bridger and Cauldron read Decima types by name. One topic, pointer sent to the dossier._

_Previous: **Last `/gr` pass: 2026-09-29 (estate sweep) — CHECK-IN.** Inbox empty. Watch check: PCVR Central still lists R.E.A.L. VR support for Death Stranding Director's Cut (it labels it paid, while the board says the suite went free in March 2026; the catalogue text may be stale); no change._

_Previous: **Last `/gr` pass: 2026-09-23 (estate sweep) — CHECK-IN.** Checked phunkaeg's *VR Modding Playbook*: only Luke Ross's R.E.A.L. (which covers Horizon Zero Dawn, also Decima), already tracked; nothing new._

_Previous: **Last `/gr` pass: 2026-09-17 (estate sweep) — CHECK-IN.** First pass: folder bootstrapped; one topic on prior art (Luke Ross's RealVR supports the Director's Cut) and the Decima and camera tools._

Every research topic gathered for this project, newest first. Each row links to a self-contained
write-up in `topics/`. Status tags:

- 🆕 **new** — found, not yet acted on by the modding side.
- 👀 **looked at** — the modding side has read it; no verdict yet.
- ✅ **used / confirmed** — acted on, and it held.
- ❌ **dead end** — tried, and it did not work (kept so it is not re-proposed).

| Date | Topic | Status | Why it matters |
| --- | --- | --- | --- |
| 2026-12-23 | [scubasteve2365's Death Stranding VR: both eyes from one moment, a cheaper rebuilt eye, and a memory limit two eyes run into](topics/2026-12-23-scubasteve2365-death-stranding-vr-both-eyes-one-moment.md) | 🆕 | Somebody else's released mod for our exact game version; no hands or body, which is the reason ours exists. Two technical lessons that carry over to any Direct3D 12 game. |
| 2026-10-04 | [A Minecraft passthrough mod maps Death Stranding's camera on our exact build, and finds a first-person switch](topics/2026-10-04-minecraft-in-ds-maps-the-camera-on-our-exact-build.md) | 🆕 | Same `ds.exe` (linked 2024-01-28): camera node path and field offsets, axis conventions, FOV 45.75° vertical, the game's own first-person switch (`SetEnableForceSubjectiveCameraMode`), and the FOV-flicker trap. Bridger (original-release build only) and Cauldron read Decima types by name. |
| 2026-09-17 | [Luke Ross's RealVR already runs Death Stranding Director's Cut; Decima Workshop and camera tools exist](topics/2026-09-17-realvr-supports-directors-cut-and-decima-tools.md) | 🆕 | Working VR prior art exists, and it only covers the Director's Cut |

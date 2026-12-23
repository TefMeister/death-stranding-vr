# scubasteve2365's Death Stranding VR: both eyes from one moment, a cheaper rebuilt eye, and a memory limit two eyes run into

**Status:** 🆕 new · **Priority:** medium: this project is parked (2026-11-04), so it is a record for the day it opens again.

Read online on 2026-12-23: README, settings and releases of <https://github.com/scubasteve2365/DeathStrandingVR> (MIT). Nothing downloaded, nothing
copied. All `[reported 2026-12-23]`.

- **v1.0 2026-12-13, v1.1 2026-12-22.** Director's Cut, Steam version 1.0.0.4 only; loads as `winhttp.dll`. Tested by its maker with a Quest 3 and
  Virtual Desktop.
- **Both eyes come from the same moment of the game**, with DLSS running for each eye. Third person or first person, gamepad, seated.
- **No motion controls, no hands, no body.** Tefa's reason for our own project (hands in full freedom and a body) is not met by it.

## Two lessons that carry over

1. **"Rebuilt Stereo", an option:** one eye is really drawn; the other is made from **its own last picture** plus the depth, moved to the new
   head position. About 3 ms cheaper per frame. Using the eye's own last picture fills the gaps that rebuilding from the other eye cannot see.
2. **Two eyes can run a game out of its per-frame upload memory.** v1.1 cured a crash by raising that budget to 256 MB: the game had sized it for one
   picture a frame. A crash that only comes with two eyes, in a busy scene, is worth checking against such a limit first.

## Next step it unlocks

None while parked. If it opens again: start from the question whether hands and a body could sit **on top of** this mod (its licence allows it) before
building a second one.

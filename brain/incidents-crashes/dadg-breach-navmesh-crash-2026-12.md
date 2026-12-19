---
name: dadg-breach-navmesh-crash-2026-12
description: DADG sieges crash natively (TaleWorlds.Native +0x503e90) after a wall is breached on Eilan Donan, Corfe, Dartmouth and London (main repo; 28 settlements), because their rubble navmesh makes the engine's breach Merge/Separate leave a broken face; fixed in .Siege Eilan/Piel by setting the WallSegments' properGround ids to -1.
type: incident
topic: incidents-crashes
tags: [siege, navmesh, wallsegment, breach, native-crash, eilan, piel, corfe, dartmouth, london]
sources: [crash dumps 42084/32528/34232/12192 (2026-12-08/09), side-session notes breach-crash-and-freeze-notes.md + playtest_BA1.feature.md, Discord threads 1576704959259611340 and 1577299619556237426]
updated: 2026-12-11
---

# Breached-wall navmesh crash (2026-12)

**Symptom.** In a siege where a wall is breached, the game dies with an access violation in
`TaleWorlds.Native.dll+0x503e90` (sometimes `+0x5009ee`), usually minutes in, when the inner gate falls and
the attackers re-path to charge. Players see a CTD "the moment troops step into the breach". Discord:
"Breached Walls in Sieges cause crashes every time" (11-29) and "crash in siege battle at swansea" (12-01).

**Cause.** The generic mechanism is in [[siege-breach-merge-separate-stale-edge-crash]]. DADG's breach
rubble groups are small (1-9 faces) and share edges directly with the properGround groups, unlike vanilla.
So `WallSegment.OnChooseUsedWallSegment(true)`'s Merge/Separate leaves an enabled face with a null edge,
and the path finder crashes when a path's goal lands on it.

**Affected scenes** (offline replay with each scene's siege bit, 2026-12-11):
- Main `DellarteDellaGuerraScenes` (develop), as shipped:
  - Eilan_donan_castle, 3 faces: Dunstanburgh plus 6 Scottish castles.
  - Corfe_castle, 1 face: Ludlow, Denbigh, Skipton, Warwick, Hertford, Skelton.
  - Dartmouth_castle, 2 faces: 14 castles, including Swansea, Bamburgh, Scarborough and Dunnottar.
  - London, 1 face: town_V6.
- `.Siege` (`fix/siege-scenes`): its breach-join edits cleaned Corfe, Dartmouth and London, but left
  Eilan (face 1468 / runtime 822) and introduced Piel (2 faces). Both are now fixed.

**Fix (.Siege, 2026-12-09/11, uncommitted).** `_properGroundOutsideNavmeshID` and
`_properGroundInsideNavmeshID` were set to -1 on both breach WallSegments:
- Eilan: xscene lines 403-404 and 5473-5474.
- Piel: lines 30417-30418 and 43655-43656.
The .Siege breach joins already weld ground to rubble, so Merge is redundant there. Not usable on the
main-repo scenes: their rubble is not welded, so -1 alone would make the breaches unwalkable. The
main-repo fix is to bring over the `.Siege` versions of those four scenes (breach joins, plus Eilan -1).

**Verification.**
- Unfixed Eilan, walls 0/0, no ram: crashed at +0x503e90 about 285 s after Ready (dump 12192).
- Fixed Eilan:
  - No crash to 460 s after Ready, with the gate open and 464 attackers inside.
  - Both breaches crossed. Inside within 15 m of the breach, left/right: 23/298 at +70 s, 43/156 at +369 s.
  - The inner rubble (group 381) reads `% 10 == 1`.
- Fixed Eilan, second sample: no crash to 480 s after Ready.
- Fixed Piel:
  - No crash to 365 s after Ready; the attackers won at +308 s.
  - Both breaches crossed.
  - The inner rubble (381 and 281) reads inside.
  - About 12 men held the formerly broken face (group 328) for 100 s with no crash.
  - Piel was never crashed before the fix; its broken faces come from the offline replay only.

**Lessons.**
- Scripted single-agent repros never fired. Only the natural mass re-path after the gate fell did. A
  post-fix pass needs long walls-down runs (Ready + 450 s or more) with the gate down.
- Replay every breached WallSegment over the siege-level navmesh as part of the siege-scene audit
  (`scanall_lvl.py` in the notes' evidence/tools).
- The outer rubble (371/271) also reads "inside" (`% 10 == 1`), because no Merge relabels it. That was
  already true before the fix.

Related: [[siege-breach-merge-separate-stale-edge-crash]], [[dadg-siege-scene-ai-facts]], [[dadg-coventry-navmesh-crash-misdiagnosis]]

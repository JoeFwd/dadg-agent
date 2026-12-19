---
name: dadg-framlingham-r313-door-barrier-2026-12
description: Framlingham siege 2026-12-17. Hand barrier dadg_hand_barrier_16 shut the door from the R313 wall walk into the west gate tower's upper room for runs 103-107, and a collision slot at that door's outer corner drops 20-37 attackers a battle. A navmesh patch alone made it worse
type: incident
topic: scenes-navmesh
tags: [framlingham, siege, barrier, doorway, collision-hole, navmesh, r313, falls]
sources: [Framlingham runs 102-107 logs and playtest notes 2026-12-17, JoeFwd editor screenshot 2026-12-17]
updated: 2026-12-17
---

# Framlingham: a barrier in the R313 door, and the slot at its corner

**Where:** the R313 ladder lands on the broken curtain wall's walk (`european_castle_wall_d_l3_broken`, walk collision `bo_european_castle_wall_d_l3` at z 33.9). From there a door, about 1 m wide, leads through the wall of the west gate tower (`european_castle_corner_c_l3`, top-level #337) into its upper room, floor z about 34.1.

In the navmesh the door is face 3037. Its inner end, (347.49, 401.43)–(348.30, 402.05), is shared with room face 3842. Its outer end, (346.60, 402.45)–(347.27, 403.12), is shared with walk face 4753.

**The slot:** a wedge-shaped hole at the door's outer south-west corner, between the walk's collision and the tower's.
- It closes at about (347.1, 402.75) and is about 0.45 m wide at (346.5–346.8, 402.45), where it opens into the pit.
- The visual mesh shows a surface 1.5 m down; the collision has no floor until z 28.5.
- Agents step in at about (346.7–346.9, 402.6–402.75), sink onto a ledge at (346.50, 402.44, 33.37) and fall. The fall logger misses them: count them from the ladder-top trace (x 345–348, y 401–403.2, z < 32.5).
- Pit drops per battle: 26 in run 102, then 24, 33, 32, 20, 37.

**The mistake:**
- **The run 102 fall:** one fall was logged at the slot. Hand barriers `_13` and `_4` run flat along the tower room's inner wall on either side of the door, and the 1.2 m between them looked like a ledge gap.
- **`_16`:** a 1.42 m panel at (347.825, 401.815, 33.762), yaw 0.695, put across the door's inner end, which shut the door.
- **Runs 103–107 are skewed:** men off R313 piled up in the door face, so there was more crowding and pushing at the slot, and the gate-tower fight played out differently. The "crossings into the roof route" numbers only counted arrivals at the door face.
- **Found by:** JoeFwd's editor screenshot, 2026-12-17.

**The other fixes tried:**
- Panels `_18`, `_19` and `_25` cut the drops to 20 but could not stop them: once a man sinks, nothing steers him.
- Run 107 patched the navmesh off the slot (vertex 6362 moved, new triangle) with `_25` removed: drops rose to 37. The navmesh patch was reverted to the committed file.

**Status (2026-12-17):**
- JoeFwd removed `_16`, `_13` and `_4` in the editor.
- Run 108 (door open, slot open): 40 agents fell into the slot (27 defenders, 13 attackers), the most of any run. The open door lets defenders spill onto the ladder top.
- Slot plug added 2026-12-17: `dadg_r313_gap_slab`, a `primitive_cube`-style entity (`bo_editor_cube` collision, `editor_cube` mesh, `castle_floor_a`) at (346.606, 402.394), yaw 0.638, 1.70 x 0.80 m, top z 33.88 (2 cm under the walk), 1.5 m thick. It covers all 150 collision-hole cells of the gap.
- Run 109 (slab in, door open): 0 agents below the walk in the gap box and 0 on the old ledge (run 108: 40 and 67), 123 agents crossed the slab at walk height, no snagging; R313 max stuck 12 (run 108: 33). Someone else pressed Ready and used fast-forward, and GABS stopped answering mid-run, so crowding snapshots are missing. One new walk-off from the Left#213 parapet (380.0, 386.0, 35.3), seen once, unchecked.

Generic lesson: [[fall-fixes-check-scene-geometry-first]]. Related: [[ai-barrier-use-stock-prefab]], [[dadg-dungeon-b-doorway-floor-gap]]

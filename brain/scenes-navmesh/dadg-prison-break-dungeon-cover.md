---
name: dadg-prison-break-dungeon-cover
description: dadg_dungeon_a/b prison_break layout - routes, guard sight lines, and the crate/barrel cover clusters added 2026-12-08 (not yet playtested); dungeon_b's stair corridor holds too many guards for decor to fix.
type: incident
topic: scenes-navmesh
tags: [prison-break, stealth, dadg_dungeon_a, dadg_dungeon_b, cover]
sources: [DellarteDellaGuerraScenes working copy 2026-12-08, offline navmesh plans]
updated: 2026-12-08
---

# DADG prison break dungeon cover

All town prisons use `dadg_dungeon_a`, and all castle prisons use `dadg_dungeon_b`. Warkworth's
`scene_name="a"` was the only broken entry. Each scene has 10 `stealth_agent` patrol points, and vanilla
fills 8 of them.

**dungeon_a.** The player spawns at (184, 225.2). The route runs west along an open-air yard
(y 224.5-227.5) to a 0.7 m door at (170.6, 228), then into the left cell, where the prisoner is at
(168.1, 231.8).
- A patrol between (182.9, 214) and (181.3, 220.3) faces north while walking, toward the spawn.
- A guard at (172.8, 230.2) faces west-northwest, toward the prisoner and the door.

Cover A1-A5 (crate walls and barrels) runs across the yard at y 222.8-224.4. A6 (a crate stack at
(170.0, 230.8)) sits between the cell guard and the prisoner.

**dungeon_b.** The player spawns at (170.5, 254.9) in a 2.5 m east-west corridor. A 2.6 m stair
corridor (x 178.5-181, y 242.6-254) leads down to the cell room, where the prisoner is in the west
alcove at (173.4, 236.9).
- Cover: B1 and B2 are staggered in the entry corridor, B3 sits on the cell room's north wall, and B4
  is in the prisoner's alcove.
- Four `stealth_agent` points line the stair corridor, so cover cannot help there. The player has to
  stealth-kill them, or the points need thinning.

All cover entities are gated to the `prison_break` level and sit about 0.14 m below navmesh height.
They were placed by scratch script, with the navmesh footprint and patrol-point clearance checked. They
had not been playtested in game as of this note.

Related: [[stealth-prison-break-guard-vision-and-cover]]

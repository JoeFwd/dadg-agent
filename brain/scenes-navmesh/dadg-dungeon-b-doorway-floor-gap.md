---
name: dadg-dungeon-b-doorway-floor-gap
description: dadg_dungeon_b's cell-room doorway at the top of the stairs has no floor collision under its 0.37 m threshold and no terrain below the interior, so an agent knocked into the fall state there (a hit guard, the walking player) drops out of the dungeon; invisible floor slab added 2026-12-12, not playtested
type: incident
topic: scenes-navmesh
tags: [prison-break, dadg_dungeon_b, doorway, collision, fall, stair]
sources: [DellarteDellaGuerraScenes/SceneObj/dadg_dungeon_b scene.xscene + navmesh.bin, SandBox/SceneObj/vlandia_dungeon_a, Native/Prefabs/archhitecture_vlandia.xml, playtest report 2026-12-12]
updated: 2026-12-12
---

# dadg_dungeon_b doorway floor gap

**Fact.** In `dadg_dungeon_b`, the doorway from the cell room to the stair corridor (x 178.9-180.2, y 242.0-242.4,
floor z ≈ 11.35) has nothing to stand on under its threshold. The terrain is one 20 m node at the scene origin, so
nothing is below the interior either. An agent pushed into the fall state there keeps falling.
- 2026-12-12: a prison-break guard hit while standing in the door frame "fell off the dungeon".
- 2026-12-11: the player was thrown out at the same doorway ([[disabled-terrain-agent-fall-throws-to-z1000]]). Restoring the
  terrain stopped the z=1000 teleport, but the gap that starts the fall is still there.

**Evidence (offline, from scene data; not checked in the editor).**
- The room floor is `aserai_grandbazaar_floor_a` tiles. The north row (y 240.34, y-scale 0.46, ≈7.3 m native) ends at
  y ≈ 242.02, the inner face of the doorway wall.
- The doorway is two back-to-back `dadg_wooden_fancy_interior_wall` layers at y 242.03 and 242.40.
- `vlandia_dungeon_stair_a` (rot 180°, scale 1.10/0.90/0.92) has its origin, the stair top, at (179.57, 242.39, 11.16).
  It descends toward +y. In vanilla `vlandia_dungeon_a` the stair's navmesh also starts just past the origin, so the stair
  does not reach back under the wall.
- Vanilla bridges this seam with a `vlandia_dungeon_door_a_empty` frame at stair-top height, 0.25 m before the stair origin.
  DADG instead uses a `vlandia_grandbazaar_gate` scaled (0.51, 0.30, 0.57) at z 11.83, 0.67 m above the floor. The
  `dadg_english_wooden_door` leaf at y 242.17 has no physics.
- The navmesh face (#18) runs straight across the gap, so agents path through and stand there.

**Fix (applied 2026-12-12, not yet playtested).** `dadg_doorway_floor_collider`, a top-level entity right after the stair
in `scene.xscene`, is a `bo_editor_cube` slab spanning x 178.70-180.40, y 241.85-242.60, z 10.86-11.16. Its top is level with
the stair top, so a fall is caught after at most about 0.27 m and there is no bump. It copies vanilla's editor-barrier
idiom: `editor_cube` mesh plus the `visible_only_when_editing` visibility mask, so it is solid in game but drawn only in
the editor. It has no `<levels>`, so it is on every level. To verify, hit a guard standing in that doorway.
`dadg_dungeon_a`'s cell door doesn't need it: flat terrain at z ≈ 0 sits right under that floor (0.2-0.6).

Related: [[dadg-prison-break-dungeon-cover]], [[dadg-prison-break-dungeon-scenes]], [[ws-ship-deck-stairs-need-collision]]

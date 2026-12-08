---
name: dadg-prison-break-dungeon-scenes
description: Prison break broken on 1.5.7 because dadg_dungeon_a/b had no stealth patrol areas and their prison-break spawns floated outside the geometry; scenes patched 2026-12-01, live check pending
type: incident
topic: incidents-crashes
tags: [prison-break, stealth, dungeon, scenes, warkworth]
sources: [DellarteDellaGuerraScenes/SceneObj/dadg_dungeon_a, DellarteDellaGuerraScenes/SceneObj/dadg_dungeon_b, DellarteDellaGuerraMap/ModuleData/settlements.xml]
updated: 2026-12-01
---

# Prison break on DADG dungeon scenes

All DADG town prisons use `dadg_dungeon_a` (43 towns) and all castle prisons use `dadg_dungeon_b` (94 castles). Both
scenes predate the 1.5 stealth prison break ([[prison-break-stealth-scene-requirements]]). They had no
`DynamicPatrolAreaParent`/`PatrolPoint` entities. Their `sp_prison_break`, `sp_prison_break_prisoner` and
prison_break-level `sp_guard` entities sat at roughly (170–206, 150–170), about 60 m from any geometry or navmesh. That
layer looks copied from a vanilla scene and never moved.

Fix (2026-12-01, `DellarteDellaGuerraScenes`):
- `sp_prison_break` now sits on the existing entrance `sp_player`, and `sp_prison_break_prisoner` sits in a far cell.
- Each scene gained 10 `stealth_agent` areas (static and 2-point patrols) and 10 `prison_break_reinforcement_point`
  areas on the `prison_break` level.
- Every point is a navmesh face centroid from the scene's `navmesh.bin`.
- The edit was scripted at text level. No editor save was involved, so `terrain.bin` is untouched.

Also fixed: `Warkworth_town` had `<Location id="prison" scene_name="a" />`. It now uses `dadg_dungeon_a`.

The other hard dependencies are present in DADG data:
- `battania_mace_1_t2` is cloned in `items/dadg_hardcoded_weapons.xslt`.
- Civilian one-handed crafted swords use pieces flagged `Civilian` (e.g. `baselard_blade`).
- The basic troop trees have tier 2–3 troops.

Untracked duplicates of both scenes also exist under `DellarteDellaGuerra/SceneObj/`. They were left unchanged, and
`DellarteDellaGuerraScenes` loads after `DellarteDellaGuerra`.

Status: scenes patched, in-game prison break check pending.

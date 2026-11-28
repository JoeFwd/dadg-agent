---
name: dadg-stalbans-raid-attacker-spawn-outside-walk-area
description: Raiding Cambridge NRE'd on first spawn because dadg_village_stalbans' attacker battle-set markers sat ~22 m outside walk_area; markers moved inside, live-verified fixed.
type: incident
topic: incidents-crashes
tags: [raid, village, deployment, sp_battle_set, walk-area, scene, nre]
sources: [Rider live exception 2026-11-29, DellarteDellaGuerraScenes/SceneObj/dadg_village_stalbans/scene.xscene lines 15772-15824, DellarteDellaGuerra2/ModuleData/settlements.xml]
updated: 2026-11-29
---

Raiding Cambridge on 2026-11-29 crashed during `DeploymentMissionController.SetupTeams` with an NRE in `MBMath.IntersectRayWithPolygon`. This is the engine trap described in [[field-battle-spawn-outside-walk-area-deployment-nre]]. Village raids use the settlement's `village_center` scene. Cambridge's is `dadg_village_stalbans`, which is shared by 20+ villages in `DellarteDellaGuerra2/ModuleData/settlements.xml`, so all of them were affected.

Evidence: the scene has no `spawn_path_XX` paths, so spawns come from its `sp_battle_set` (parent at 487.785, 741.827, 15.009, rotation 0; present since Scenes commit fefd7fa, 2026-02-16).
- Live walk area: (382.5,385.5), (695.1,218.2), (864.6,783.3), (484.0,876.9).
- The attacker markers were at about (429.7,723.8), about 22 m west of the walk-area edge (x≈452 at that y). The defender markers at (679.9,697.3) were inside.
- The point (478,726) was checked inside the boundary, on the navmesh, terrain height 14.08.

Fix (2026-11-29): the attacker children (`_index_` 0-3 and 8-11) were moved +50 m in local X, and local z changed from -4.059 to -0.932. This was done in both `DellarteDellaGuerraScenes/SceneObj/dadg_village_stalbans/scene.xscene` and the identical copy in `DellarteDellaGuerra2/SceneObj/`. The defenders are unchanged. Status: live-verified 2026-11-29 (raid on Cambridge no longer crashes); committed as Scenes 8eaf18d on develop.

Audit (2026-11-29): an offline check worked out each `sp_battle_set` child's world position, using the prefab defaults from `Native/Prefabs/editor_spawnpoints.xml` where a child isn't overridden. It tested every village_center scene in the settlements files against the convex hull of the top-level `border_soft` entities. The check flags the old St Albans layout (8 markers about 25 m outside).
- Every other DADG and vanilla village scene has all main markers inside, at least 12 m from the edge.
- Exception: in the DADG copy of `battania_village_i`, `sp_defender_cavalry_reinforcement` is 3.8 m outside. Only main markers have been seen to crash.
- `dadg_village_coastal_a_navalraid`, `dadg_village_southwark_navalraid` and the DADG `battania_village_h` have concave borders whose scene order self-intersects. The engine must reorder them; sorted by angle, all markers are inside.
- Fortingall was already fixed on Scenes `develop` (eb4f05d, 2026-11-27, adds its battle set). Only the stale, non-git copy in `DellarteDellaGuerra2/SceneObj/` still lacks it.

Related: [[field-battle-spawn-outside-walk-area-deployment-nre]]

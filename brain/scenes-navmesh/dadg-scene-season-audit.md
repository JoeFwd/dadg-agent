---
name: dadg-scene-season-audit
description: 2026-11-28 audit of season support in production DADG scenes - 8 have no seasonal entities, 17 are partial (mostly no winter variant), southwark_navalraid hides everything in autumn/winter; terrain is seasonal everywhere except tournaments
type: reference
topic: scenes-navmesh
tags: [seasons, season_mask, xscene, audit, terrain]
sources: [DellarteDellaGuerraScenes/SceneObj/*/scene.xscene, scratchpad season_audit.py (2026-11-28)]
updated: 2026-11-28
---

# DADG scene season audit (2026-11-28)

Scope: every `SceneObj/*/scene.xscene` referenced by DADG / Map / Scenes / Spawns ModuleData or by C# code.

## How season support was measured

- **Entities.** `season_mask` on a `<game_entity>`: the low 4 bits are summer=1, autumn=2, winter=4, spring=8; the upper bits (240) are ignored. This order is inferred from the `_fall`=242 and `_summer`=249 hills, and from vanilla puddles=11.
- **Trees.** The `mesh_seasonal_material` script (Summer/Fall/Winter/SpringMaterial) swaps the material per season.
- **Terrain.** Each layer in `<terrain>` has `<summer>/<fall>/<winter>/<spring>` children. The winter layers use the `snow_*` textures.

**Caveat.** The audit did not expand `prefab="..."` instances, so seasonality that lives inside a prefab was missed. For example, the `tree_far_forest` prefab in `Scenes/Prefabs/cabbage.xml` already has `mesh_seasonal_material` on its 14 trees. The seasonal-tree counts below are therefore lower bounds.

**Probe, 2026-11-28 (verified in the editor, not in game).** `dadg_hills_01` got field_03's backdrop of 17 hill spots × 3 seasons as `dadg_rollin_hills_*` prefab instances:
- Positions remapped by the 900/700 terrain ratio.
- z re-based on edge heights read from terrain.bin.
- The user checked the seasons in the Modding Tools editor on 2026-11-29, and they look right.
- The in-game check is blocked: on 1.5.7, DADG + Custom Battle crashes natively ("Null object reference found with ID: sturgia").
- Committed as Scenes `1077a7a`.

**Rollout, 2026-11-29 (not yet checked in the editor).** The remaining no-season scenes were fixed as follows:
- **Hills backdrop.** Same remap as hills_01, with positions scaled per axis. A spot is skipped when its clamped edge ground is ≤ 1 m, because that means sea or river.
  - Dartmouth: 11 spots, 6 skipped at sea.
  - Stokesay: 17 spots.
  - Hideout_pirate_camp: 13 spots, 4 skipped.
  - dadg_village_smithfield: 17 spots.
- **Winter snow on the terrain.** dadg_tournament_a, dadg_joust_v3 (13 layers each) and dadg_tournament_c (2 layers) got winter `<textures>` overrides, copied from field_01/03:
  - grass and detail layers use `snow_a`;
  - soil, field and rocky layers use `snow_a_footprint`;
  - forest uses `snow_b`;
  - mud is left as it is.
- These scenes have no backdrop to make seasonal, so terrain snow was the only gap.

## Winter checkerboard = `snow_b` on natural ground (fixed on Dartmouth 2026-11-30)

**Symptom.** In winter, Dartmouth_castle's ground showed a regular grid of white squares on dark ground in the editor.

**Cause.** Its winter terrain layers used the `snow_b_d/_n/_h` texture set, and `1_base_layer` and `2_open_ground` also overrode the winter areamap with `""`. Most likely `snow_b` is the snowy paving texture made for towns, but this was not confirmed.

**Fix.** Use the `snow_a_*` set and remove the empty winter areamap overrides. The user confirmed in the editor that this fixed it. Natural ground should use `snow_a` or `snow_a_footprint`, as hills_01 and field_03 do.

**Other scenes may be affected.** These DADG scenes also use `snow_b` in winter and have not been checked: Corfe, Piel, Stokesay, York, Coventry, Skipton, Brough, Brougham, Caister, dadg_village_a, the coastal village, and dadg_field_01 (forest layer).

## Update 2026-12-05: dadg_tournament_a trees

`dadg_tournament_a` lost all its trees outside summer. Every terrain-layer flora list sat under `<summer>` only, and the other seasons were `<meshes/>`. The meshes were copied into fall, winter and spring following the field_03 convention ([[terrain-layer-flora-is-per-season]]). Its winter terrain layers already use `snow_a`, so the "no snow textures" remark below is out of date for this scene. Not yet checked in game.

The same gap was found in every other tournament and joust scene. `dadg_tournament_b`, `_c` and `_d` got the same fix on 2026-12-05 (`tree_high__mix` is kept in winter and left untinted in fall). `dadg_joust_v2` and `dadg_joust_v3` got it the same day. Winter snow textures were added the same day, because b, d and v2 had none. A, c and v3 already had most of them, and c was only missing two layers. The mud layers stay snowless, as in field_03. The `7_forest_flora` winter layer in `dadg_tournament_a` and `dadg_joust_v3` moved from `snow_b` to `snow_a_footprint`. The "terrain is seasonal everywhere except tournaments" line below is out of date.

## Update 2026-12-05 (later): scene-side snow swap reverted

The real cause is DADG's re-import of vanilla terrain textures without the `for_terrain` flag ([[reimported-vanilla-texture-loses-for-terrain-flag]]). The twelve-scene swap below and the Eilan_donan_castle winter tint edits were reverted, uncommitted, to keep each scene's original winter look. The fix belongs on the eight re-imported textures instead. The `snow_a_s` removals in the tournament and joust scenes, and the dadg_village_coastal_a season fix, stay committed.

## Update 2026-12-05: snow_b removed from the audit's twelve scenes (REVERTED, see above)

`snow_b_n` and `snow_b_h` lack the engine's `for_terrain` flag (editor warning), and `snow_a_s` crashed the editor on `dadg_joust_v3`. In the winter layers of Corfe, Piel, Stokesay, York, Coventry, Skipton, Brough, Brougham, Caister, dadg_village_a, dadg_village_coastal_a and dadg_field_01, all three were replaced or removed:
- `snow_b` became `snow_a` on grass, bush and flower layers, and `snow_a_footprint` on forest floor, soil, mud, field, crop and pebble layers.
- Every `snow_a_s` line and every empty winter `areamap` was dropped.
- A layer whose winter ground texture is plain `snow` keeps it, with `snow_a` normals.

The edit was scripted and touched only `<texture>` lines. Not checked in the editor yet.

Still using `snow_b` or `snow_a_s` after this: Bristol, Framlingham, Lancaster, Lincoln, Newcastle, Norwich, Clun, dadg_field_02, dadg_field_caramel, and most other scenes with 2 to 4 references. Eilan_donan_castle is being fixed separately.

## Terrain

- Every production scene has all 4 terrain season blocks on every layer.
- The exceptions are `dadg_tournament_a`, `dadg_tournament_c` and `dadg_joust_v3`: their winter blocks have no snow textures.
- So the missing seasons below are entity and tree problems, not terrain problems.

## No seasonal entities at all (8)

These scenes look the same in every season apart from the terrain:

- Dartmouth_castle
- Stokesay_castle
- Hideout_pirate_camp
- dadg_hills_01 (only sp_battle_set carries a mask, 240)
- dadg_village_smithfield
- dadg_tournament_a
- dadg_tournament_c
- dadg_joust_v3

## Partial (17)

**No winter variant at all.** Ivy, flora and props are only hidden in winter, and nothing snowy replaces them:

- Carisbrooke_castle
- Clun_castle
- Corfe_castle
- Eilan_donan_castle (169 `ground_plane` set to summer/autumn/spring only)
- Piel_castle
- Hideout_pele_tower
- dadg_village_b_wharram_percy
- dadg_village_c_appleton
- dadg_village_coastal_a
- dadg_village_coastal_a_navalraid
- dadg_village_d_combe
- dadg_village_f_lacock
- dadg_village_fortingall

**All 4 seasons covered, but no seasonal tree materials:**

- Brougham_castle
- Caister_castle (114 `flora_green_j` also vanish in autumn)
- Hideout_bluebell_forest

**Likely bug:** `dadg_village_southwark_navalraid`.

- All 1136 entities are `season_mask="249"`, which is summer and spring only.
- So fences, props and sickles disappear in autumn and winter.
- The unused `dadg_village_southwark` has the same problem.

## Fully seasonal (19)

- Bristol
- Brough_castle (only 2 tree scripts)
- Coventry
- Framlingham_castle
- Lancaster
- Lincoln
- London
- Newcastle
- Norwich
- Skipton
- York
- dadg_field_01, dadg_field_02, dadg_field_03, dadg_field_04
- dadg_village_a
- dadg_village_e_grenstein
- dadg_village_stalbans

## Not relevant

Interiors have no season content and don't need any: castle_hall_*, cathedral_interior_a, dadg_dungeon_*, dadg_inn_a, main_menu_a.

## Reference pattern for adding seasons

Use `dadg_field_03` as the template (Scenes commit 63da299, "seasons to some fields"):

- **Hills backdrop.** Three `rollin_hills` entities, `dadg_rollin_hills_summer`, `_fall` and `_winter`, each carrying its own season_mask.
- **Trees.** Each `tree_far_a` gets a `mesh_seasonal_material` script (tree_far / _fall / _winter / _spring).
- **Masks.** Season masks follow these conventions:
  - 9 for crops and green flora
  - 11 for ivy and benches (hidden in winter)
  - 3 for harvest fields
  - 4 for snowy roads and water planes
  - 7 for hay and wagons

Related: [[dadg-editor-material-warning-audit]], [[scene-water-audit-stokesay-moat]]

---
name: dadg-wattlefence-lod5-skinned-material-editor-crash
description: dadg_village_d and dadg_abbey_a crashed the 1.5.7 editor on load (Native+0x11dc5d) because bent hedge wattlefences used plank_e_skinned on wattlefence.lod5. FIXED 2026-12-06 by swapping to plank_e (uncommitted in DellarteDellaGuerraScenes).
type: incident
topic: incidents-crashes
tags: [editor, crash, scene, mesh_bender, material, wattlefence, village_d, abbey_a]
sources: [cdb full dump D:\cdb_dumps\village_d_crash_full.dmp 2026-12-06, Event Log 1000 x6, rgl_log_35416/30016]
updated: 2026-12-06
---

# dadg_village_d / dadg_abbey_a editor crash: skinned wattlefence LOD

**Status.** FIXED 2026-12-06. Both scenes open in the editor after the swap, and village_d loaded twice in a row. The changes sit **uncommitted** in `DellarteDellaGuerraScenes`:
- `dadg_village_d/scene.xscene`: 2 lines
- `dadg_abbey_a/scene.xscene`: 41 lines

**Symptom.** Loading the scene in the 1.5.7 Modding Tools editor killed it about 6 s into the first render, with no CLR exception. Windows Event Log 1000 showed `TaleWorlds.Native.dll+0x11dc5d` every time (six crashes).

**Cause.** Broken-out `dadg_english_hedges_a/b` groups carry a `mesh_bender` script. Their `wattlefence` child overrides each LOD's material: `wattlefence`, `.lod3` and `.lod4` use `plank_e`, but `.lod5` used `plank_e_skinned`. A cdb full dump named the record being drawn: `rglMesh` "wattlefence.lod5", bone-frame offset -1. `plank_e_skinned` appeared in no other DADG scene. Lancaster has 6 bent wattlefences with plain `plank_e` on lod5 and is unaffected (not opened during this fix).

**Fix.** On `wattlefence.lod5`, `material="plank_e_skinned"` became `material="plank_e"` everywhere. Removing the lod5 line also worked, but costs the far LOD.

**Ruled out (each tested in the editor, each still crashed).**
- crow `season_mask="251"`
- `season_mask="249"` on shrubs under the bender
- the shrubs' capsule `<physics>`; the editor warning "Mesh bender does not support capsule physics bodies (shrub_a)" was a red herring
- the `adam_0` mannequin inside `dadg_bandit_camp`, and the scarecrow's `crowd_man_b` (both are used by scenes that load)

**Machine note.** `bin\Win64_Shipping_wEditor` has both `Watchdog` (dated 2026-11-11) and `Watchdog_disabled`. The rename that disabled the watchdog was undone, probably by a game update. The live watchdog blocks cdb attaches.

Generic rule and capture method: [[skinned-material-on-bent-mesh-render-assert]].

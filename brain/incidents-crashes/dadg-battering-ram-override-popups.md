---
name: dadg-battering-ram-override-popups
description: The DADG ram's ~27 editor material popups and the can_module_override assert came from replacing vanilla ram meshes and skeleton; FIXED on DellarteDellaGuerra develop (e37aaec6, 2bbeb6fd, re-import 37831875), live siege verified 2026-12-07.
type: incident
topic: incidents-crashes
tags: [siege, battering-ram, editor, materials, prefab]
sources: [session 2026-12-06/07]
updated: 2026-12-08
---

# Battering ram override popups

Known since 2025-08 (`0058279a` "Maybe just due to the override?"). Earlier attempts only renamed
FBX materials and never touched the compiled meshes, so the popups stayed.

Fix: meshes and armature renamed to `dadg_batteringram_*` in the three ram FBX files, and
`Prefabs/dadg_batteringram.xml` redefines vanilla `batteringram_a` and `batteringram_a_mapicon`
with them. The vanilla `batteringram_skeleton` is kept (our skeleton only added two unused end
bones). Four FBX materials were renamed to what the parts showed through stale editor overrides
(roof `plank_d_skinned` -> `planks_siege_skinned`, among others).

Same cause, same fix (2026-12-07, re-imported and verified 2026-12-08): `arrow` -> `dadg_arrow`
and `kettle_hat` -> `dadg_kettle_hat` (DellarteDellaGuerra 7fb1c1e5, items point at them),
`bd_chair_b` -> `dadg_bd_chair_b` (Scenes dc99d57, scenes and prefabs point at it). The kettle
FBX material had to be renamed from `open_sallet_01.004` to `open_sallet_01`, or the new mesh got
no material. `spear_banner_12`, `spear_blade_8` and `spear_handle_25` replaced meshes of vanilla
crafting pieces that `dadg_pre_crafting_pieces.xslt` strips anyway: their package, FBX and `.rdc`
were deleted.

Other popups of the same pass:

- `new_tree_a2` (Scenes): its texture sorted after it, see
  [[override-material-texture-name-order]]. Texture renamed to `dadg_new_tree_a2_d` (Scenes 50e43f3).
- English boat (Map): two unused meshes bound Scenes materials ("material from later module").
  Removed from `dadg_ws_english_boat_b.fbx` and re-imported (483a42d).
- Not ours: `decal_b_*` (Native Em packages), the falconet cannon (excluded),
  `naval_worldmap_river` (only without War Sails loaded).

All on local `develop` in each repo (not pushed). The content and Scenes commits must ship together,
because the ram's materials moved from Scenes to DellarteDellaGuerra.

Related: [[override-mesh-module-material-warning]]

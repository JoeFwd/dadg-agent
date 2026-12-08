---
name: dadg-campaign-siege-layout-fix
description: 2026-12-06 - campaign-map siege slots fixed offline on Map branch fix/campaign-siege-layout (attackers off the sea and onto terrain, defenders onto wall walkways); Map commit db57590, not verified in game.
type: incident
topic: map-settlements
tags: [siege, campaign-map, main-map, kirkwall, defender-slots, attacker-slots, worktree]
sources: [Core tools/campaign_siege_layout (fix_siege_layout.py, report_applied.json, previews)]
updated: 2026-12-07
---

# Campaign-map siege layout fix (2026-12-06)

Report: at Kirkwall (`dadg_sco_kirkevaag_village`) and other fortifications no ram or cannon
could be chosen in the siege screen; defender cannons did not stand on the walls.

Offline audit of `DellarteDellaGuerraMap/SceneObj/Main_map/scene.xscene` (139 fortifications,
all with the full slot set and collider children):

- 37 attacker slots in 13 fortifications sat over water (terrain < 10.0): Kirkwall, Kisimul,
  Finlaggan, Dunscaith, Dunvegan, Eilean Donan, Foulis, Tioram, Inverlochy, Beaumaris, Skipton,
  Nottingham, Chirk. The Scottish ones share one siege template stamped at a fixed offset.
- 446 attacker slots were more than 0.1 above or below the terrain (Scottish slots all carry
  the root Z; Caerphilly and Skelton were buried up to 1 unit).
- Defender slots were off the wall centre line in 97 fortifications and 0.2-0.55 above the
  walkway in the English town template.

Fix (Map commit db57590, worktree `Modules/DellarteDellaGuerraMap.SiegeLayout`, branch `fix/campaign-siege-layout`,
2,829 `<transform>` lines, byte-span edits, nothing else changed):

- Camp and attacker slots of 15 fortifications rotated about the settlement onto dry land
  (Kirkwall 30 degrees); every attacker slot and camp piece set to terrain height.
- All 1,668 defender slots snapped to the centre line of a `dadg_worldmap_wall` piece visible at
  their level, at walkway height.

Revision 2 (2026-12-07, after the first in-game look at Foulis; applied in the worktree):

- The first fix turned whole camps away from the gate to reach dry land (Foulis 40 degrees), which
  left the camp squeezed against the shore beside the fort. In the untouched scene 137 of 139
  camps sit within 20 degrees of the gate direction (`gate_posX/Y` in `settlements.xml`), so the
  gate direction is the convention. Now a wet slot is first nudged to the nearest dry spot or
  the camp is slid in or out along its axis; turning away from the gate costs most. Result:
  Foulis 0 degrees, Kirkwall 30 (19 off the gate), only Kisimul and Dunscaith more than 35 off.
- The first fix moved only tagged pieces. The untagged tents and barrels of the siege group
  stayed behind at the old camp site. Every non-defender child of the siege group now moves
  with the camp.
- The Scottish siege templates (42 forts) have the palisades (`siege_preparation` pieces
  `map_icon_siege_camp_1/4/5`) turned 90 degrees to the engine row, partly behind it and shifted
  about 1.5 units sideways, and tents in front of the engines. The English templates have one
  palisade row 0.3-0.75 in front of the engines, facing the fort. The Scottish palisades are now
  re-laid as one row 0.65 in front of the engine row (fences in the middle, level rotation), and
  the tents go behind the ram row or on the flanks, on the camp's own shore.
- Fence meshes `map_icon_siege_camp_4/5` run across their facing axis: a yaw pointing at the
  fort gives a fence parallel to the walls.
- The besieging party stood against the wall corner: the Scottish `map_camp_area_1/2` rectangles
  lie between the engines and the walls (the English ones lie behind the engine row). They are
  re-laid behind the ram row, or on a dry flank at coastal forts (9 of 42). Seen in game at
  Foulis after a fresh besiege: the party stands on the flank beside the tents.
- The two siege tower slots of every fort are retired: tag `map_siege_tower` renamed to
  `dadg_unused_siege_tower_slot` (278 tags). The game matches the tower tag exactly, so no tower
  marker is drawn; seen in game at Foulis (4 engine markers and the ram marker remain). The
  entities and colliders stay. `Prefabs/dadg_map_prefabs.xml` still carries the old tag, so a
  newly stamped fort brings tower slots back. See [[campaign-map-siege-slot-picking]] for the one
  crash path (an active siege tower in a running siege).
- The palisade row keeps 1.0 unit from the gate point so it stays clear of the gatehouse towers.
- Pieces in the water or across a river from the camp (15, mostly English river castles) are
  brought back to the camp's shore.

Method (the scripts are local only, in the git-ignored Core `tools/campaign_siege_layout/`):

- Parse the scene with Expat, keep the byte span of each `<transform>`, compose world frames
  down the hierarchy, and rewrite only the spans of entities that move.
- Terrain height comes from the scene studio's `sample_height`; land means height >= 10.12.
- Camp rotation: try every 5 degrees and radial factors 0.8-1.35 about the settlement root,
  score dry attacker slots first, then dry camp pieces, then the smallest turn. Slots must stay
  3.5 units from other fortifications and 1.5 from villages.
- Defenders: project each slot onto the nearest wall piece of its level (breach wrappers and
  `looted` pieces excluded), clamped to 80% of the half length. A slot more than 1 unit from any
  wall, or closer than 1.2 half lengths to an already placed slot, goes to the free wall point
  nearest the attacker cannon slot with the same index.

Mesh facts used: `dadg_worldmap_wall` runs along local X, half length 2.001, half thickness 0.40,
walkway at 2.26 and merlon top at 2.777, all times the entity scale (source
`DellarteDellaGuerraScenes/AssetSources/worldmap/worldmap_stuffs_normanesque.fbx`).

Open:

- In game (2026-12-07, `.SiegeLayout` set): slots at Kirkwall, Foulis and Wick could be selected
  and engines queued through view-model calls only; a real mouse click on a slot is untested.
  A party's siege position is saved, so an old siege save keeps the old party spot.
- Hereford, King's Lynn and Shrewsbury have `town_main` (houses and walls) 4-5 units away from
  the settlement root, and their `town_wall_l*` breach groups moved the other way. The camp was
  left at the root; only defenders moved to the visible walls. Hereford's wall crosses the river.
- Kisimul (islet castle) keeps one camp piece over water and an untidy palisade row.

Generic rule: [[campaign-map-siege-slot-picking]]

Related: [[scottish-prefab-library-rollout-and-compaction]], [[xscene-byte-preserving-span-edits]]

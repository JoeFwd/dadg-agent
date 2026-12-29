---
name: scotland-campaign-landscape-2026-12-22
description: Scotland's campaign-map look (vista colour map, terrain paint, flora) generated from CORINE 2018 land cover read for 1471, on DellarteDellaGuerraMap branch agent/scotland-landscape; uncommitted, playtested five times (green-moor pass accepted 2026-12-23)
type: incident
topic: scotland
tags: [scotland, campaign-map, flora, terrain, colourmap, corine]
sources: [DellarteDellaGuerraMap.Scotland Tools/ScotlandLandscape (git-ignored), playtest screenshots 2026-12-22]
updated: 2026-12-23
---

# Scotland campaign landscape

**Before:** Scotland had no `flora.bin` records. England had all 10,362. It had no
forest, field, grass_detail or river paint, and the `DDG_colourmap` vista texture was a flat
khaki wash there, while England had painted woods and fields.

**Generator:** `DellarteDellaGuerraMap.Scotland/Tools/ScotlandLandscape/generate.py`
(`classes flora terrain colourmap cache`; git-ignored, see its README).
- Source: CORINE Land Cover 2018 from the EEA MapServer, projected with the Scotland
  settlement calibration. It matches 92% of Scottish land.
- Read for 1471: modern conifer becomes moor, or native birch/oak in patches. Scots pine
  only in the Caledonian pinewood zones. Arable is thinned. Historic woods are added:
  Ettrick, Darnaway, the Atlantic oakwoods.
- Outputs:
  - `flora.bin`: England verbatim, Scottish pine, birch, oak, heather, reeds and rocks
    appended.
  - Terrain: WGHT layers gain weight, except ROCK/ROCKFLOW, which are thinned on moor and bog
    (less on steep slopes). `terrain_ed.bin` and the xscene node masks are
    kept in step.
  - `DDG_colourmap`: the source TGA is rebuilt from the cache, then the RDC is patched in
    place ([[rdc-texture-mip-layout]]). JoeFwd chose this over an editor reimport.
- Credits: CREDITS.md carries the Copernicus attribution.

**Playtest 1** found Inverness and Cawdor buried in forest-layer trees. Fixed by clearing
woods around settlements ([[terrain-forest-layer-trees-bury-settlements]]).

**Playtest 2:**
- Clean: no floating trees, no missing textures, no seams, 69-122 fps.
- Pinewoods read as scattered lime dots and the heather looked lavender. A tuning pass
  followed: forest layer under the pines, darker tighter pines, fewer lone trees, browner
  heather.
- Seen but not caused by this work: Scottish settlements look translucent at mid zoom, and
  the Clyde and Tweed river bands end bluntly.

**Moor colour (2026-12-23):**
- The grey-lavender Highland look came from the untinted ROCK layer (`main_map_mountains_d`,
  slot 6), which renders over FLOW. Adding weight alone could never hide it; the peat pass
  thins ROCK/ROCKFLOW on moor and bog, keeping more on steep ground.
- First try (russet heather, dark bog, strong FLOW) read near-black up close at Dingwall.
  JoeFwd: no "Mordor". Kept as `out/*.peat_v1.py`.
- Accepted: grass layer over moor with noise-driven heather/soil patches, olive/bracken
  colour-map palette at 0.75 strength. Reads green-olive with brown patches and grey summits;
  England unchanged. Screenshots 20261223_144833-151507 (GABS folder).

**Satellite pass (2026-12-23):**
- Compared the colour map with Sentinel-2 cloudless 2020 (EOX WMS, `s2cloudless-2020`,
  EPSG:4326), warped onto the map grid with the Scotland affine. Compare per class, as colour
  ratios (r/g, b/g) and luminance relative to northern-England land: S2 absolute values are
  dark, and the stylised coastline never overlays exactly.
- Before, the Highlands were too green and too even, bog too dark, and summits lilac. Now:
  moor r/g +0.07 (real +0.11), bog +0.11 (real +0.24, now as bright as real), rock +0.10
  (real +0.26) and warm grey via the de-pink step. Deliberately only partway to real browns:
  darkness, not hue, was what read as "Mordor".
- New classes: green glens/straths (valley-floor and flat low moor/bog turned to pasture),
  BRACKEN (moor next to farmland on slopes) and MACHAIR (west-facing Hebridean shores).
- New flora: `flora_fern_a/b` for bracken, and seasonal `shrub_b/c/d` (hazel, hawthorn,
  gorse/juniper). These had never been used on the campaign map; the playtest showed them
  grounded and textured. `fern_a` above about scale 0.7 reads as giant fronds next to bushes;
  about 400 shrubs added nothing at normal zoom, so the density went up about 4× (1,554).
- Machair reads only as a faint pale band, and glens are subtle at vista zoom.
- Screenshots 20261223_165108-173502. Pre-pass scripts are in `out/pre_sat/`.

Related: [[scotland-population-project]], [[dadg-main-map-geometry-and-protected-england-faces]]

---
name: dadg-siege-scene-ai-facts
description: Per-scene siege facts DADG AI work relies on - Brough (dadg_Peveril_castle) gate ids 1000/511, inner-ward wait frames, ladder and wall-middle positions; Eilan Donan (dadg_Dunstanburgh_castle) bailey only through inner gate 511; Framlingham ladder positions; 2026-12 scene fixes on fix/siege-scenes
type: reference
topic: scenes-navmesh
tags: [siege, scenes, navmesh, ladder, gate, brough, eilan, framlingham]
sources: [offline navmesh region BFS (bannerlord-navmesh-studio blnav), DADG siege playtests runs 8-14 2026-12-07/08]
updated: 2026-12-21
---

# DADG siege scene facts for the AI

Scene folder -> campaign settlement:
- Brough_castle -> `dadg_Peveril_castle`
- Eilan_donan_castle -> `dadg_Dunstanburgh_castle`
- Framlingham_castle -> `dadg_Framlingham_castle`

The scenes live in `DellarteDellaGuerraScenes.Siege/SceneObj/` (branch `fix/siege-scenes`).

**Brough_castle**
- **Gates:** the outer gate uses the default navmesh id 1000 and the inner gate uses 511 ([[siege-dynamic-navmesh-id-convention]]).
- **Navmesh regions, with both gates blocked:**
  - the wall walk plus the outer bailey: 316 faces, reachable by the ladders;
  - the inner ward: 1168 faces, reachable only through gate 511.
- **Both ladder walls' DefenseWaitFrames are in the inner ward:** left (279.5,253.3,16.9) and right (284.7,261.5,16.9). Attackers on ladders cannot reach them.
- **Ladders (entity = base):**
  - Left: L212 (259,242) and L213 (257,249). Both lead to the left wall middle (267.1,250.8,z23.2). Their bases stand about 10.7 m out.
  - Right: R302 (278,278) and R303 (284,279). R302's wall middle is (284.6,275.5,z23.2), 7.6 m along the wall from it.
  - The feet are on a slope at z 8-16.
- **Scene fix 2026-12:** `merlon_right_b` tag added to the intact `european_castle_wall_a_l3/merlon_6`.

**Eilan_donan_castle (dadg_Dunstanburgh_castle)**
- **Gates:** outer gate navmesh id 501, inner gate 511.
- **Both breaches lead to the outer ward** (the court plus an 86-face id-1 area). The bailey (559 faces, id 1, x 689-870, y 457-619) is reachable only through the inner gate, so with walls down and no ram the inner gate must be broken.
- The point 4 m outside the inner gate is a no-path patch; probe 2 m and 10 m out.

**Framlingham_castle**
- **Ladders:** L203 (372,380), L213 (378,377), R303 (340,407) and R313 (342,403).
- **A 3-4 s initial storm flap** at battle start is known and cosmetic.
- **Fixture:** the campaign settlement often has damaged walls (0.264,0) and a small garrison (62). Reset with an eval before an intact-wall test (see the dadg-worktree-playtest siege fixture).

**Other 2026-12 scene work on fix/siege-scenes** (uncommitted, 20 scenes): breach joins, WS-08 positions, SPN-08 deployment areas (the deployment area is a convex hull: [[siege-scene-hard-requirements]]), and two Lancaster attacker_boundry corners moved. The audit tool is `Scripts.SiegeAudit` (`siege_scene_audit/`); its SPN-08 uses the engine's hull.

**Attacker deployment zones (policy since 2026-12-21).** ada8ee8's SPN-08 fix pulled 14 zones back to about 41 m from every ladder. That was too much: it lost up to 85% of the ground and left archer markers outside, which made the archers shuffle. The zones now cover the old ground and stay at least 20 m from every ladder and gate. Initial spawns stay inside. Archer markers have no depth rule: vanilla keeps most of them outside the zone, as forward battle positions. Gates 20-29 m away show as minor SPN-08 findings in the audit, which is expected. Details: [[dadg-lancaster-archer-shuffle-2026-12]].

Related: [[dadg-siege-ai-overhaul]], [[framlingham-navmesh-hole]], [[dadg-siege-scene-reference-castles]]

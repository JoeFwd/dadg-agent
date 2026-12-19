---
name: dadg-deployment-point-civilian-crash-2026-12
description: Walking around Arundel castle (Carisbrooke_castle scene) crashed at load with an NRE in DeploymentPoint.SetBreachSideDeploymentPoint, because two defender deployment points were tagged civilian instead of siege; Caister_castle had one more. Fixed in DellarteDellaGuerraScenes 2026-12-12.
type: incident
topic: incidents-crashes
tags: [scene, carisbrooke, arundel, caister, deployment-point, civilian, crash]
sources: [Rider first-chance NRE 2026-12-12 (scene mask 19, entity mask 58 at 358.549,408.706,54.207)]
updated: 2026-12-12
---

Entering Arundel on foot loads `Carisbrooke_castle` with base + civilian + level_2. Two top-level
`siege_deployment_placeholder_part_b` entities had levels `civilian, level_1, level_2, level_3` instead of
`siege, level_1..3`. They were at (358.549, 408.706, 54.207) and (397.168, 365.457, 51.999), and so loaded in the
visit with no siege weapon under them. Caister_castle had a third one, at file line ~32657.

Fix: in `DellarteDellaGuerraScenes`, `civilian` was changed to `siege` on those three entities only. An audit of
every scene in that module now finds no deployment point outside the siege level. The `.Siege` worktree's
Carisbrooke still had both defects on 2026-12-12.

Follow-up, same day (open): attacker points holding only cannons were added in Carisbrooke (4, around its 7
loose attacker cannons) and in Caister (4, around its 6), as the user asked. The same additions in Brough,
Brougham, Lincoln and London were reverted. The user's rule is that every ranged
point offers every buildable kind for its side: attacker trebuchet + falconet + veuglaire, defender veuglaire. The
Carisbrooke and Caister points break that rule and await a runtime check. The offline radius audit also calls defender point
(382.5, 383.4) empty, which by the code would throw the same NRE in every siege. Carisbrooke sieges ran in the
.Siege tests, so that offline model is incomplete.

Related: [[deployment-point-on-civilian-level-crashes-visit]], [[siege-spawner-scene-requirements]]

---
name: dadg-siege-ladder-acceptance-criteria
description: The maintainer's acceptance criteria for siege ladders (no stuck agents, no milling at the feet, no defenders coming down, non-stop climbing, nobody blocked at the merlons) and how a playtest measures each one
type: decision
topic: feature-other
tags: [siege, ladder, acceptance, playtest]
sources: [maintainer instruction 2026-12-07, SiegeLadderDiagnosticsMissionLogic]
updated: 2026-12-08
---

# Siege ladder acceptance criteria

The maintainer's words: ladders must be fluid, with "no stuck agent and no agents wandering back and forth at the bottom of the ladder, nor defender using the ladders to come down, clean attackers going up non stop and not blocked when passing through the merlons".

How a playtest measures each criterion, from the per-ladder 5 s reports of SiegeLadderDiagnosticsMissionLogic:
1. **No stuck agents** at a foot, on a ladder or at a top: `stuck` counts men within 8 m who have not moved 0.5 m in 10 s.
2. **No milling at a foot:** `milling` counts men near a ladder for 20 s without climbing.
3. **No defender on a ladder:** `defOn`.
4. **Non-stop climbing:** `climbs` per report, and the share of reports with zero climbs.
5. **No idle cluster at a top, and nobody blocked by merlons:** an eval of the attackers above the wall-walk height, each with the nearest reachable enemy within 10 m.

Also check that each lane formation uses its own ladders (formation medians over time). Waiting men parked outside the 8 m "near" radius are acceptable.

Related: [[dadg-siege-ai-overhaul]], [[siege-ladder-geometry-and-throughput]]

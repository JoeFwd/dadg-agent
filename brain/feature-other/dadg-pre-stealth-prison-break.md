---
name: dadg-pre-stealth-prison-break
description: DADG replaces the 1.3+ stealth prison break with a port of the 1.2.12 mission (stand guards on sp_guard, prisoner waits in the cell, no patrol points or fail counter) by wrapping Campaign.CampaignMissionManager; needs dungeon scene fixes before it plays right
type: decision
topic: feature-other
tags: [prison-break, stealth, mission-manager, dungeon, sp_guard]
sources: [DellarteDellaGuerra/PrisonBreak, 1.2.12 and 1.5.7 PrisonBreakMissionController, 1.5.7 SandBoxSubModule.OnGameInitializationFinished, Rider CLR exception 2026-12-10, DellarteDellaGuerraScenes develop and feat/add-prison-break dungeon xscenes]
updated: 2026-12-10
---

# DADG runs the 1.2.12 prison break

Decision (2026-12-10, by the maintainer): the prison break plays as it did in 1.2.12. The DADG dungeons are not
built for stealth patrols, so nothing stealth-related runs: no patrol points, no fail counter.
- The player enters in civilian clothes.
- The prisoner waits crouched in the cell until told to follow (use key).
- Guards stand guard and walk to the dungeon's `area_marker`s.
- The way out is locked while any guard is alarmed.
- Guards number `2 + wall level`, minus 1 below 40 security and plus 1 above 70 (`PrisonBreakGuardCount`).

How it hooks in, without Harmony:
- `Campaign.CampaignMissionManager` has a public setter. SandBox sets it in `OnGameInitializationFinished`,
  and DADG's `SubModule` wraps it in the same callback with `PrisonBreakCampaignMissionManager`. Only
  `OpenPrisonBreakMission` changes.
- `PrisonBreakMissionOpener` keeps the mission name `PrisonBreak`, so vanilla's screen applies. It keeps
  `MissionObjectiveLogic`, because the objective view asserts without it. The fail counter view is
  null-safe when its logic is absent.
- Vanilla `PrisonBreakCampaignBehavior` still queues its 8 `stealth_agent` guards. As each one spawns,
  `PrisonBreakStandGuardConverter` (on `LocationCharacterAgentSpawnedMissionEvent`) swaps
  `PatrolAgentBehavior` for `StandGuardBehavior`, drops `CautiousBehavior` and sets
  `DisableCalmDown`. This happens before the agent is first simulated. After spawning, the controller fades
  out the guards beyond the count, as 1.2's `ArrangeGuardCount` did.
- Swapping the guards in `LocationCharactersAreReadyToSpawnEvent` did not work: the mission listener ran
  before vanilla's ([[mbevent-listeners-run-newest-first]]). The guards kept `PatrolAgentBehavior`,
  and `PatrolAgentBehavior.OnActivate` threw a `NullReferenceException` during `SimulateAgent`.
- Vanilla still owns the menus, bribe, cooldown and save data.

## Why not keep the patrol logic

A first version kept `StealthPatrolPointMissionLogic`. On a scene without `stealth_agent` points, a guard
fell back to a bench (`dadg_bench_b_sit`). The logic then read that bench's parent as a patrol area, and
`PatrolAgentBehavior.SetDynamicPatrolArea` died with a native `AccessViolationException` in
`GameEntity.GetChild`. Vanilla's own stealth prison break fails the same way on such scenes.

## Scene state

Fixed 2026-12-11 in the `develop` working copy (uncommitted), by a text-level edit with no editor save.
`sp_prison_break` and `sp_prison_break_prisoner` got the feature branch's transforms. The 5 outside
`sp_guard` entities (y < 190) were deleted from both dungeons. Before the fix, the player fell out of the
world on entry, and the guards knocked out the prisoner in the void. The finding before the fix:

- **`develop` (DellarteDellaGuerraScenes):** in both dungeons, `sp_prison_break` (206.4, 158.1) and
  `sp_prison_break_prisoner` (203.0, 161.0) sit about 80 m from any prop.
- **`feat/add-prison-break` (9e29bd3):** moves both spawns into the dungeons. dungeon_a: (184.0, 225.2) and
  (168.1, 231.8). dungeon_b: (170.5, 254.9) and (173.4, 236.9). It also adds patrol points, which are now
  unused and harmless.
- **Both branches:** 5 of the 8 `sp_guard` points in each dungeon are on level `base` and lie at
  y ≈ 150-170, with no props within 15 m. Guards spawning there land outside the dungeon. Only 3 per
  scene are inside.

## Guard posts (2026-12-12)

Playtests on `dadg_dungeon_a`: every guard stood in the same indoor room. Vanilla 1.5.7 `MissionAgentHandler` explains why:
- **Spawn chain.** The guards' spawn tag is `stealth_agent`, and no dungeon has those points. `SpawnWanderingAgent`
  falls back to `npc_common_limited`, then `npc_common`, each point used once (`_usedSpawnPoints`). After that it
  takes the first usable point in `_usablePoints`, with no used-once check, so every remaining guard lands on the
  same machine. dungeon_a's `npc_common` spots sit inside `sp_npc_argue_set`s on level `civilian` only, so in the
  prison break all the guards stacked on one point. dungeon_b spreads its guards because two of its `npc_common`
  spots (the corridor `dadg_bench_b_sit` and an `empty_object` in the cell room) have no level gate.
- **Area markers don't post guards here.** `StandGuardBehavior` wants a free point tagged `area_marker_<AreaIndex>`. That
  pool only exists in towns and villages and only holds usable machines within `AreaRadius` (default 3 m), and an
  area marker also takes those machines out of every other tag list, spawn tags included. A first fix put
  8 `sp_guard` posts inside the marker radii with distinct `AreaIndex`es. The guards still stood in one room, so it
  was reverted; why posting failed was not found.
- **Fix (scene, applied 2026-12-12, not playtested).** As in dungeon_b, the guards spawn on their own points: 8
  `sp_prison_break_guard` `UsablePlace` entities, copied from `sp_npc_wait`. They are tagged `npc_common_limited`,
  on level `prison_break` only, with `visible_only_when_editing`. They sit on the yard navmesh, each outside every
  marker's radius. Vanilla's townsfolk spawners that count `npc_common_limited` only add people to `center` /
  `village_center`, so the prison gets no extras.
- **dungeon_a layout v3 (2026-12-12, per JoeFwd's screenshots, not playtested).** The prisoner sits on the bench
  against the east room's east wall (182.40, 235.64), on a full `sp_prison_break_prisoner` UsablePlace also tagged
  `sp_prison_break_prisoner_seat`, whose AnimationPoint loops `act_sit_1`. `PrisonBreakPrisonerAgent.SitDown` makes
  the prisoner use the seat's point directly (`Agent.UseGameObject`) after spawn; `SetFollowing` stops using it, so freeing
  or ordering them makes them stand. Guard spawn points, in keep order: east room (180.0, 233.4) facing the arched
  door (175.1, 231.75); arched-door room (174.0, 233.3) facing the west entry; outside the barn door (170.6, 226.6)
  facing south; old prisoner room (170.0, 230.3) facing the barn door. Then two yard patrols, vanilla
  `DynamicPatrolAreaParent` areas (`dadg_prison_break_patrol_well`, `_wagon`) of two points each (wait 3 s, +/- 1).
  The first point's PatrolPoint carries `SpawnGroupTag=npc_common_limited`; vanilla `GetAllProps` appends those
  after the tagged points, so patrol guards spawn last and are the first faded when the castle has fewer guards.
  `PrisonBreakStandGuardConverter` keeps `PatrolAgentBehavior` (and calls `SetDynamicPatrolArea`) for a guard whose
  spawn entity's parent is a patrol area. Lines were cast from the screenshot by a camera fit (3.6 px, only 3
  landmarks, so 1 to 2 m off): wagon line (183.5, 221.7) to (177.0, 219.4), well line (186.9, 218.05) to
  (180.9, 212.7). Both run toward the player spawn (184.0, 225.2); the wagon line's far end is 3.5 m from it, so each
  patroller spawns at its spawn-side end facing away and walks away first.
  First playtest (2026-12-13): the prisoner did not sit and spawned on guard post 1. The seat at the bench was off the
  navmesh (the mesh stopped 0.7 m short), so `DisableUnavailableWaypoints` deactivated it and the prisoner fell through
  to `npc_common_limited`, pushing every guard one post down (see
  [[usable-place-off-navmesh-is-disabled]]). Fix: one quad face appended under the bench (navmesh.bin 77 to 78 faces,
  2 vertices and 3 edges appended, shared boundary edge 164, no existing record changed) and the seat raised to z 0.52.
  Second run crashed at load: NullReferenceException in `UsableMachine.IDetachment.AddAgent` (reads `agent.Team.Side`)
  from `AgentNavigator.SetTarget(seat)`, because the prisoner is set team-less first. `SitDown` now calls
  `UseGameObject` on the seat point, which never touches the team. Temporary seat log lines (`Prison break seat ...`)
  are still in.
  Third run: the prisoner sat, but about 0.2 m above the bench. This room's navmesh lies at z 0.62 while the floor and
  bench base are at 0.38 to 0.48. The two appended bench vertices were lowered to z 0.38 (the face now slopes down from
  the room's edge), and the seat point to z 0.38.
  Fourth run: the same height. The log showed the seated prisoner at z 0.877 in every run, whatever the point or
  navmesh height: the agent stood on the bench's collision, on its seat top. Like vanilla's bench front points
  (`vlandia_bench_a/b` `chair_sit_position_front_*`, 0.53 m in front of centre), the seat point is now on the floor
  0.53 m in front of the bench, at (181.92, 235.64, 0.40), facing west. It uses ArriveAction `act_sit_down_from_front`,
  LoopStartAction `act_sit_1` and LeaveAction `act_stand_up_to_front`.
- **dungeon_b (applied 2026-12-12, not playtested).** JoeFwd wants exactly one guard in the stair corridor, out of sight
  from the entrance. It got 6 `sp_prison_break_guard` points. The first in file order is in the corridor past the turn at
  (180.1, 251.0, z 7.73), facing north toward the corner (yaw 0, per JoeFwd); the corridor's west wall hides it from `sp_prison_break`
  (170.5, 254.9). The other 5 are in the cell room, at spots JoeFwd circled on a screenshot, in this order:
  front of the window bay (176.05, 235.25, bay floor z 11.48), in front of the dresser past the bench (176.3, 240.6), beside
  the stool (180.1, 236.9), just inside the stair door (181.0, 240.5), and a spare in the room centre (178.4, 238.6). The
  spare is only kept with 6 guards; without it the 6th would fall back to the corridor bench. They all face the
  prisoner's alcove. The screenshot was mapped by fitting a pinhole camera to 9 known props (13 px RMS) and casting the
  circles onto the floor. Real floor z is about 11.13, with the navmesh 0.2 m above it; props sit at 11.13.
  Each guard takes the next point in list order, and the controller fades guards past the count (`Skip(wanted)`), so the
  corridor guard is always kept and the room gets count-1. Guards 7-8 fall back to the `npc_common` bench/stool and are
  always faded (the count is at most 6).
  **Caveat:** spawn order follows entity order in `scene.xscene`. An editor re-save reorders entities (one did at 20:46
  on 2026-12-12), so check that the corridor point is still first after any editor save.

## Thrown noise reaches two guards (2026-12-12)

A stone has a loudness of 13.1. It turns a guard cautious once the alarm factor 13.1² / (20 + d²) reaches 1, that is
within about 12.3 m in 3D, and it carries no alarm past 15 m. Walls don't block it. A stone at the foot of dungeon_b's
stairs reached the corridor guard and 3 of the 5 room guards, so JoeFwd asked that a stone alert 2. The room has no
spread-out layout out of that range: only a 3.6 m × 1.2 m strip along the south wall is out of reach. So the cap is a rule:
`ThrownNoise.Listeners` keeps only the two nearest guards in earshot, and `PrisonBreakThrownNoiseListener` adds alarm to
those alone. It is unit-tested in `ThrownNoiseTests`. Not yet built into the game or playtested.

Status: builds; the guard-count rule is unit-tested. Not playtested since the switch to stand guards.

Related: [[prison-break-stealth-scene-requirements]], [[dadg-prison-break-dungeon-scenes]], [[dadg-prison-break-dungeon-cover]]

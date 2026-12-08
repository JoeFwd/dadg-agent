---
name: dadg-private-war-capture-garrison-eviction
description: A private-war siege capture evicted the capturer's new garrison (then NRE in IsGarrisonStarving) because the MapEvent.Update "kingdom at war with itself" scope leaked into the inline capture path
type: incident
topic: feature-private-wars
tags: [private-wars, siege, garrison, crash, harmony-scope]
sources: [PrivateWars MapEventUpdatePrivateWarScopePatch.cs, vanilla 1.4.8 PartyDiplomaticHandlerCampaignBehavior, MapEvent.Update/FinishBattle, vanilla 1.5.7 MapEvent.FinalizeEvent/MapEventSide.RemovePartyInternal]
updated: 2026-12-06
---
A scope opened around `MapEvent.Update` covers more than the battle: Update finishes a won battle inline
(`FinishBattle -> FinalizeEventAux -> SiegeCompleted -> ChangeOwnerOfSettlementAction.ApplyBySiege`), so
every `OnSettlementOwnerChanged` handler ran while `Kingdom.IsAtWarWith(itself)` answered true. Vanilla
`PartyDiplomaticHandlerCampaignBehavior.CheckSettlementSuitabilityForParties` then saw the capturer's fresh
garrison "at war" with its own castle and `LeaveSettlementAction`ed it. Next hourly `Clan.UpdateCurrentStrength`
-> morale model -> `SettlementHelper.IsGarrisonStarving(null)` = unhandled NRE, game dies.

Fix: `MapEventFinishBattleExitPrivateWarScopePatch` (prefix on private `MapEvent.FinishBattle`) closes the scope.
Verified 2026-10-27 from audit.sav: York took Conisbrough, garrison stayed, no crash over 7 days.

Recurrence 2026-12-02 (1.5.7, save "Starving Crash"): Parr took Painscastle from West and the same NRE
followed on the next hourly tick. `FinishBattle` is not the only way `Update` reaches `FinalizeEventAux`:
the simulation can also go `MapEventSide.RemovePartyInternal` -> public `MapEvent.FinalizeEvent()`, which
skipped the FinishBattle prefix and left the scope open. Fix: `MapEventFinalizeExitPrivateWarScopePatch`
now prefixes the private `FinalizeEventAux`, which every finalize path goes through. Verified across 3
reloads of the save: same capture each time, garrison stayed inside, 0 garrisons with no CurrentSettlement.

Lesson: any "pretend X" scope around `MapEvent.Update` must close at `FinalizeEventAux`, the single
choke point, not at one of its callers.

Correction (2026-12-06): the 2026-10-27 `FinishBattle` fix never worked in a normal game. Harmony compiles the
`MapEvent.Update` replacement before `FinishBattle` is patched, and the JIT inlines the 15-byte `FinishBattle` into
it. The prefix ran only under a debugger, which is why the 10-27 check passed and staff could not reproduce the bug.
Every 0.1.x/0.2.0 player was exposed; none of the 13 garrison-cluster crash reports on Discord came from a build with the fix. The real fix is
PrivateWars `a7a2729` (`MapEventFinalizeExitPrivateWarScopePatch`, `MapEventUpdatePrivateWarScopePatch.cs:71-81`),
bumped into Core by `5240e967`. It is in develop and, very likely, in 0.2.1. Generic rule:
[[harmony-prefix-hidden-by-jit-inlining]]. Saves already damaged by the old bug: [[dadg-orphaned-garrison-old-saves]].

Related: [[dadg-private-war-same-kingdom-battles]]

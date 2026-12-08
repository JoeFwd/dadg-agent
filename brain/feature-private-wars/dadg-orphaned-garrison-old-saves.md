---
name: dadg-orphaned-garrison-old-saves
description: Saves damaged by the old private-war capture eviction hold a garrison outside its settlement that crashes IsGarrisonStarving (issue #29); cause fixed in develop/0.2.1, so #29 was closed as not planned and the verified hardening branch fix/orphaned-garrison-29 (5c802680) stays unmerged and unpushed
type: incident
topic: feature-private-wars
tags: [garrison, saves, isgarrisonstarving, private-wars, hardening, not-planned]
sources: [GitHub issue #29, Core 5c802680 (branch fix/orphaned-garrison-29), Discord threads 1577296519529365594 1577746602536210584 1577920387881242624 1578549061814976583, runtime-evidence/2026-12-06 fix29 verification]
updated: 2026-12-06
---

# Orphaned garrison in old saves crashes IsGarrisonStarving

A garrison `MobileParty` saved with `CurrentSettlement == null` crashes every morale read:
`SettlementHelper.IsGarrisonStarving(null)` < `DefaultPartyMoraleModel.GetEffectivePartyMorale`. The crash comes on
the hourly tick, or already in `Clan.AfterLoad` while loading. The state comes from the old private-war capture
eviction ([[dadg-private-war-capture-garrison-eviction]]). That cause is fixed in develop and 0.2.1, so only saves
damaged by 0.1.x/0.2.0 carry it, mostly after BEW "Attempt to continue".

Build the state artificially with GABS `party/leave_settlement <garrison party id>`. The party then reports
`isGarrison` true and `currentSettlement` null.

Hardening (Core `5c802680`, branch `fix/orphaned-garrison-29`): `DadgPartyMoraleModel` wraps the last morale model and
returns base morale for a garrison outside its settlement. It is a model because the load crash runs before campaign
behaviours. `OrphanedGarrisonCampaignBehavior` puts such garrisons back with `EnterSettlementAction` on load and every
hour. Verified 2026-12-06: the Bristol garrison returned within two hourly ticks, and a save with an orphaned
Colchester garrison loaded with it back inside.

Outcome (2026-12-06): the user closed #29 as not planned. The branch is not merged and stays unpushed as optional
save-compatibility hardening.

Related: [[dadg-private-war-capture-garrison-eviction]], [[harmony-prefix-hidden-by-jit-inlining]]

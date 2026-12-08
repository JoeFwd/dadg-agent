---
name: dadg-french-patrol-templates-missing
description: A French-owned town with a Guard House crashed the daily tick in PatrolPartiesCampaignBehavior.SpawnPatrolParty (issue #28) because the vlandia culture had no settlement_patrol_template_level_1/2/3; fixed in Map 51dba5b7 on fix/patrol-templates-28, verified 2026-12-06
type: incident
topic: incidents-crashes
tags: [patrol, culture, vlandia, french, guard-house, daily-tick, nre]
sources: [GitHub issue #28, DellarteDellaGuerraMap 51dba5b7 (branch fix/patrol-templates-28), Discord thread 1577730694652887060, runtime-evidence/2026-12-06 repro on develop and fix28 verification]
updated: 2026-12-06
---

# French culture lacked land patrol templates

The vlandia (French) `<Culture>` in `DellarteDellaGuerraMap/ModuleData/culture/dadg_cultures.xml` defined only
`settlement_patrol_template_coastal`, with no `settlement_patrol_template_level_1/2/3`. Every other culture used by a
clan or kingdom has all three. Vanilla `DefaultSettlementPatrolModel` takes the template from the OWNER CLAN's culture
once a town has a Guard House of level 1 or more. `SpawnPatrolParty` then dereferences the null template on the daily
tick. Only towns spawn patrols, so the crash needs a French player's clan, or a French minor clan, owning a town.

Reproduced on develop 2026-12-06 with a French player and cheat mode:
1. `campaign.give_settlement_to_player Lincoln_town`
2. `campaign.add_building_level Lincoln_town | building_settlement_guard_house`
3. Let one daily tick pass. NRE in `PatrolPartiesCampaignBehavior.SpawnPatrolParty` < `DailyTickSettlement`.

Fix (Map `51dba5b7`, local branch `fix/patrol-templates-28`): adds `dadg_french_patrol_template_level_1/2/3`, built from
the French troop tree (`dadg_fr_*`) in the new `ModuleData/dadg_french_party_templates.xml` (registered in
`SubModule.xml`), and adds the three culture attributes. Verified 2026-12-06 with the same steps: no crash after the
daily tick, and "Lincoln Patrol" spawned with 14 French troops (T2/T3).

Generic rule: [[reused-culture-needs-complete-data]]. Same culture gap family: [[dadg-child-equipment-rosters-missing]].

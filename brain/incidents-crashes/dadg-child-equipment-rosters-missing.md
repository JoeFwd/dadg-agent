---
name: dadg-child-equipment-rosters-missing
description: Births crashed for French, Anglo-Irish and Burgundian babies (issue #30) because only empire/battania/khuzait had noble child rosters; each failed delivery left a ghost child ("110 babies"); fixed in Map 9e1b7607 on fix/child-equipment-30, verified 2026-12-06
type: incident
topic: incidents-crashes
tags: [offspring, birth, equipmentroster, culture, vlandia, aserai, vakken, nord, ghost-children]
sources: [GitHub issue #30, DellarteDellaGuerraMap 9e1b7607 (branch fix/child-equipment-30), Discord threads 1577128312374042725 1577712368660643981 1578971490961850430 1578948784363151400 1577777334495350995 1578769844545781811, runtime-evidence/2026-12-06 fix30 verification]
updated: 2026-12-06
---

# Child equipment rosters missing for French, Anglo-Irish, Burgundian and Swiss births

`DellarteDellaGuerraMap/ModuleData/equipment/dadg_pre_equipment_sets.xslt` deletes every vanilla `EquipmentRoster`.
`dadg_equipment_sets.xml` restored noble child rosters only for empire, battania and khuzait
([[offspring-child-roster-per-culture]]). Vanilla `HeroCreator.DeliverOffSpring` needs a roster whose culture equals
the baby's culture, with flags exactly `IsLordTemplate|IsChildEquipmentTemplate` (+`IsFemaleTemplate`)
([[offspring-needs-child-equipment-roster-per-culture]]). A player's baby always takes the PLAYER's culture, so every
birth crashed for a French (vlandia) or Anglo-Irish (aserai) player, even married to an English lady. NPC births with
a vlandia, aserai or vakken (Burgundian) parent crashed half the time. nord (Swiss) had no heroes, so its crash was latent.

The crash is an NRE in `EquipmentHelper.AssignHeroEquipmentFromEquipment` on the due-date daily tick. Each failed
delivery has already created and registered the child, but the pregnancy is not cleared. Every "Attempt to continue"
adds one more half-built child per day until a 1% stillbirth roll ends the loop. That explains the "110 babies" report.

Fix (Map `9e1b7607`, local branch `fix/child-equipment-30`):
- Adds `child_template_{vlandia,aserai,vakken,nord}_noble_{male,female}`.
- Repoints the English (empire) child rosters at DADG clothes. They used four vanilla items (`tunic_with_rolled_cloth`,
  `fine_town_tunic`, `empire_dress`, `ladys_shoe`) that `dadg_pre_native_items.xslt` strips.

Verified 2026-12-06 in game. A French player's pregnant wife delivered on Summer 21 1471 (vanilla twins) with no NRE,
and the clan count rose from 2 to 4 and stayed there. Before the fix the same save crashed every day and left one ghost
child per continue. The children's equipment was not inspected, and the Anglo-Irish repeat was skipped. Saves that
already hold ghost children keep them.

Related: [[reused-culture-needs-complete-data]], [[dadg-french-patrol-templates-missing]]

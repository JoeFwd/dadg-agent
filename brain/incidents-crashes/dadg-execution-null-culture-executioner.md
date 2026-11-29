---
name: dadg-execution-null-culture-executioner
description: Executing any hero crashed (NRE in HeroExecutionSceneNotificationData) because DADG's replacement cultures had no executioner attribute; fixed 2026-11-29 in dadg_cultures.xml, not yet live-verified
type: incident
topic: incidents-crashes
tags: [crash, execution, culture, xml, nre]
sources: [Rider paused session 2026-11-29, 1.5.7 HeroExecutionSceneNotificationData.cs:70, CultureObject.cs:341]
updated: 2026-11-29
---

# Execution crash: null Culture.Executioner

Every hero execution crashed with a NullReferenceException in vanilla
`HeroExecutionSceneNotificationData.GetSceneNotificationCharacters()`. Vanilla reads
`Executer.Culture.Executioner.FirstBattleEquipment` **unconditionally** (1.5.7 line 70), not only
when `_useExecutioner` is set. This covers player executions (party screen, dialogue) and the
"lord executed" map notifications.

Cause: `dadg_pre_cultures.xslt` strips all vanilla `<Culture>` nodes (see
[[dadg-vanilla-override-pattern]]), and DADG's `dadg_cultures.xml` never set `executioner=`.
`CultureObject` reads it via `ReadObjectReferenceFromXml("executioner")`, so it was null for every
culture. Seen live: executer Edward (`empire`), victim Anthony Woodville, `execution_axe` resolved fine.

Fix (DellarteDellaGuerraMap, 2026-11-29): `executioner="NPCCharacter.vlandian_sergeant"` on
empire, vlandia, aserai, nord, vakken; `NPCCharacter.dadg_lowland_lance` on khuzait, battania.
Bandit and neutral cultures are left unset, as in vanilla. NavalDLC's SPCultures XSLT also sets nord's
executioner to `nord_huscarl`; check that it resolves when War Sails is on.

Rule: any culture whose heroes can execute or be shown executing must reference a troop with a
battle equipment set.

Related: [[dadg-vanilla-override-pattern]]

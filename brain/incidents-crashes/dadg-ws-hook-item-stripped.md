---
name: dadg-ws-hook-item-stripped
description: FIXED 2026-10-25 + 2026-12-13 - dadg_pre_native_items.xslt stripped NavalDLC items code looks up by id - "hook" (FMOD sea-battle hang) and the ship ballista/mangonel ammo (NRE in ShipBallista.OnInit, sea battle crash on load); all whitelisted
type: incident
topic: incidents-crashes
tags: [war-sails, fmod, hang, xslt, item-stripping, ballista, mangonel, crash, fixed]
sources: [memory/ws-fmod-sail-sound-hang.md]
updated: 2026-12-13
---

# DADG stripped the War Sails hook item (FIXED 2026-10-25)

`DellarteDellaGuerra/ModuleData/items/dadg_pre_native_items.xslt` drops every Item not on its allow-list. NavalDLC loads before DADG, so its `hook` item was removed, which caused the sea-battle FMOD hang described in [[ws-fmod-sail-sound-hang]].

Fix: `hook` added to the allow-list. Verified in 2 sea battles on 2026-10-25. The same pass also whitelisted `burning_arrows` and `burning_bolts` (swapped onto the crew of ships with the brazier upgrade) and the ship ballista/mangonel grapeshot ids. Still stripped on purpose: the NavalDLC storyline items and the tournament axes.

## Follow-up: ship ballista/mangonel ammo (2026-12-13)

The 2026-10-25 pass only whitelisted the grapeshot ammo. The plain/fire/stone/iron/pot ship ballista bolts (`ballista_c_projectile`, `_burning`, `_stone`, `_iron`, `_pot`) and the ship mangonel ammo (`mangonel_c_boulder`, `mangonel_c_pot` and their `_projectile` variants) were still stripped. Any ship with one of those upgrades crashed the sea battle on load: `RangedSiegeWeapon.OnLoadedMissileItemChanged` NRE from `ShipBallista.OnInit`, because the prefab's `MissileItemID` item no longer existed (JonnyLFM's Discord report, 0.2.1). All nine ids were added to `hardcoded-warsails-ids`. Checked offline by applying the XSLT to `NavalDLC/ModuleData/items.xml` with lxml (swap `msxsl:node-set` for `ext:node-set` first): every ammo id referenced by `NavalDLC/AssetPackages/nested_prefabs_packed.xml` is now kept, except `ballista_c_projectile_pot_storyline` (storyline, stripped on purpose). Not yet verified in game.

**How to apply:** when whitelisting NavalDLC items, take the ammo list from the prefabs' `MissileItemID`s, not from crash reports one at a time.

Leftover low fps in sea battles is a separate issue (see [[dadg-warsails-campaign-perf-2026-10-04]]).

Same class of bug: [[dadg-caravan-camel-alias]]. See [[dadg-vanilla-override-pattern]].

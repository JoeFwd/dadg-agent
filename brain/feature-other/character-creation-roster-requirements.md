---
name: character-creation-roster-requirements
description: DADG character-creation rosters need Horse and HorseHarness, and must re-add the War Sails backgrounds the equipment XSLT strips.
type: reference
topic: feature-other
tags: [character-creation, roster]
sources: [runtime-evidence/character-creation-mount-rosters (2026-07-21), runtime-evidence/character-creation-all-cultures-20261129]
updated: 2026-11-29
---

# Character creation rosters

All active DADG role battle sets have both `Horse` and `HorseHarness`, and there is a single `player_char_creation_default` roster for Empire. Related intermittent vanilla crash: [[banner-editor-shield-texture-nre]].

2026-11-29: `dadg_pre_equipment_sets.xslt` strips every vanilla roster, so War Sails backgrounds were broken for every culture. `seafarer`/`shipmaster` rosters were added to `dadg_sandbox_equipment_sets.xml` for vlandia, aserai, khuzait, battania and empire, cloned from farmer and merchant/artisan (parents, ages) and skirmisher/retainer (player). The French `retainer_f`/`mercenary_f` rosters (stripped items) and `_none_vlandia` parents were fixed too, and verified in game (English in a second full walk the same day).

Generic rule: [[character-creation-roster-needs-horse]].

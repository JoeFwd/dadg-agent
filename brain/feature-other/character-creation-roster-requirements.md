---
name: character-creation-roster-requirements
description: DADG character-creation rosters need Horse and HorseHarness, and must re-add the War Sails backgrounds the equipment XSLT strips.
type: reference
topic: feature-other
tags: [character-creation, roster]
sources: [runtime-evidence/character-creation-mount-rosters (2026-07-21), runtime-evidence/character-creation-all-cultures-20261129]
updated: 2026-12-12
---

# Character creation rosters

All active DADG role battle sets have both `Horse` and `HorseHarness`, and there is a single `player_char_creation_default` roster for Empire. Related intermittent vanilla crash: [[banner-editor-shield-texture-nre]].

2026-11-29: `dadg_pre_equipment_sets.xslt` strips every vanilla roster, so War Sails backgrounds were broken for every culture. `seafarer`/`shipmaster` rosters were added to `dadg_sandbox_equipment_sets.xml` for vlandia, aserai, khuzait, battania and empire, cloned from farmer and merchant/artisan (parents, ages) and skirmisher/retainer (player). The French `retainer_f`/`mercenary_f` rosters (stripped items) and `_none_vlandia` parents were fixed too, and verified in game (English in a second full walk the same day).

2026-12-12: those `seafarer`/`shipmaster` rosters were no longer on Map `develop` (nor any branch), so War Sails backgrounds were naked again. They are re-added at the end of `dadg_sandbox_equipment_sets.xml`, loaded with or without War Sails (unused rosters are harmless). That gives 70 rosters, 14 per main culture: `mother/father_char_creation_{seafarer|shipmaster}_{culture}`, `player_char_creation_{childhood|education}_age_{culture}_{seafarer|shipmaster}_{m|f}` and the youth `player_char_creation_{culture}_seafarer_{m|f}`. They are cloned from farmer (seafarer), merchant, or artisan for aserai/battania (shipmaster), and skirmisher (youth). Not yet checked in game.

Generic rule: [[character-creation-roster-needs-horse]].

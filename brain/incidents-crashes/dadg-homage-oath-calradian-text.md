---
name: dadg-homage-oath-calradian-text
description: English rulers swore the player in with vanilla's Senate/archon oath because the DADG catalogue cannot override C# literals in English; a postfix fix (Core 16703f36) was proven in game but JoeFwd removed it from develop on 2026-12-26 to fix it differently later; still OPEN. Other catalogue sections are still unhandled.
type: incident
topic: incidents-crashes
tags: [dialogue, localization, english, homage, vassal, harmony]
sources: [release playtest 2026-12-26 relvassal + reloath, Core commit 16703f36, DellarteDellaGuerraMap std_dadg_module_strings_xml.xml "Dialogue source catalogue"]
updated: 2026-12-26
---

Swearing fealty to Edward IV showed vanilla's Empire oath ("executor of the will of the Senate and people", "army of Calradia, at the rank of archon", "citizen of the Empire, of the rank of Senator"). DADG English is culture `empire`, and vanilla picks the oath by culture id. The Map module's `std_dadg_module_strings_xml.xml` already held DADG wording under the same ids, but English never reads it ([[english-localization-uses-inline-source]]); the file's own comment says these literals "need runtime handling".

Attempted fix (Core 16703f36, proven in game 2026-12-26, kept only on branch `fix/homage-oath-text`; JoeFwd dropped it from develop the same day and will fix it another way, so do not re-land it): Domain `HomageOath` mirrors vanilla's per-culture choice and returns DADG wording under vanilla's ids; postfixes on `LordConversationsCampaignBehavior.conversation_set_oath_phrases_on_condition`, `VassalAndMercenaryOfferCampaignBehavior.conversation_set_oath_phrases_on_condition` (a private copy) and `LordConversationsCampaignBehavior.conversation_liege_states_obligations_to_vassal_on_condition` rewrite `OATH_LINE_1..4` and `PLAYER_ACCEPTED_AS_VASSAL`. A dialogue-line override was rejected because the acceptance line carries vanilla's join consequence.

Still unhandled in English: the catalogue's other C#-literal sections (clergy and farewells, children's rhymes, diplomacy). Expect vanilla wording there until each gets the same treatment. Seen outside the catalogue too (2026-12-26 release playtest): the mercenary-contract player reply `{=O3BqrO85}So long as the denars keep flowing...` (`player_joined_3`) has no DADG text at all.

Related: [[dadg-companion-introduction-missing-capital]]

---
name: capture-lord-cheat-army-member-crash
description: campaign.capture_lord on a lord whose party is in an army leaves a leaderless party in that army; vanilla Army.HourlyTick then crashes natively up to several game days later.
type: incident
topic: incidents-crashes
tags: [cheats, private-wars, army, native-crash, playtest]
sources: [runtime-evidence/affinities (runs 6 and 8, 2026-11-29), rgl_log_28744, rgl_log_2468]
updated: 2026-11-29
---

# capture_lord on an army member crashes the game later

`campaign.capture_lord <captiveClan> <captorClan>` (PrivateWars `PrivateWarDebugCommands`)
calls `TakePrisonerAction.Apply` on the first free lord of the clan. If that lord leads a party
that is in an army, the party stays in the army with no leader. Vanilla then crashes natively
(0xC0000005) in the army's hourly tick: `Army.HourlyTick` -> `ThinkAboutCohesionBoost` ->
`CalculatePartyInfluenceCost` reads `party.LeaderHero` for a relation and dereferences null.

Evidence:

- Run 6: two captures by cheat at 13:02 and 13:03, crash at 13:05. Run 8: John Talbot captured
  while in Henry VI's army, crash about 66 game hours later. Both stacks are identical in every
  method token and IL offset (first CampaignSystem frames 100669505:24, 100669504:12,
  100669132:0, 100669135:52, 100669134:9).
- Control in run 8: a lord in no army captured the same way, 3 game days, no crash.
- The crash is not in any DADG or Affinities code and the mod log shows nothing before it.

How to apply:

- Before using the cheat, check the lord's party is in no army, or pick a clan whose lords are
  in a settlement.
- The cheat picks the hero itself (first free living lord), so read its answer to see who was
  taken.
- A later native crash with these tokens after a capture by cheat is this, not the feature
  under test.

Related: [[affinities-module-overview]]

---
name: affinities-module-overview
description: Overview of Bannerlord.Affinities (2026-11-29), the bastard-feudalism progression module - ladder, favour, indentures, manors, offices, shire power, and how DADG feeds it.
type: reference
topic: feature-feudal-titles
tags: [feudal, affinities, player, progression, private-wars, palatinate]
sources: [doc/affinities-system.md, doc/features/affinities-standing-and-service.feature, src/submodules/Affinities]
updated: 2026-11-29
---

# Affinities module overview

`Bannerlord.Affinities` (`src/submodules/Affinities/`, on the PrivateWars submodule pattern: Domain, game project, API, Tests) implements the [[feudal-player-entry-brainstorm]]: Commoner -> Gentleman -> Esquire -> Knight -> Baron by service and patronage. It has no DADG or PrivateWars reference; DADG feeds it through `IAffinitiesApi` from `DellarteDellaGuerra.Integration/Affinities/`.

Facts that are easy to get wrong:

- **Rents are zero-sum.** A manor's rent is paid out of the village lord's income (`EstateAccounts`), demesne and church manors pay nothing. No gold is minted, so AI income is not inflated. A resale is paid by the lord's head too (`SaleResult.LordCannotPay`).
- **Gold moves through the clan finance model**, not through daily `GiveGold` calls: `CloseDayUseCase` draws up an `AccountBook` once a day and `AffinitiesClanFinanceModel` (a `BaseModel` decorator) adds its lines. A purchase therefore shows in the income tooltip the next day.
- **A shire** is the nearest seatless group above a seated title in `titles.config.xml` (`ShireLayout`). Government kind and marches come from `technical-config/jurisdictions.config.xml`; Durham is ecclesiastical (`see_durham`, a non-clan patron id with its own treasury), Lancaster and Chester palatine.
- **Patron ids are clan ids or see ids.** Favour, deeds and office patrons all key on that string.
- **Retainers follow their lord into private wars** through `AffinitySuzerainProvider`, which decorates the feudal hierarchy with `feudal liege ?? lord by indenture`, cut at the realm border. `DadgOverlords` must read the undecorated hierarchy or the seed would feed on itself.
- **`ClaimOrigin.Promise`** is the claim a broken promise leaves. Never store such a claim as `Inheritance`: those are rebuilt and deleted by the blood-claim generator ([[feudal-blood-claims-decay]]).
- **A kept promise** gifts the barony's seat (`ChangeOwnerOfSettlementAction.ApplyByGift`), so the dignity follows through the normal seat-transfer path ([[feudal-title-transfer-decision]]), after swearing the hero's clan into the realm.
- **Save data** is thirteen `SyncData` string lists keyed `Affinities*`, pipe-delimited by `SaveLine`; no SaveableTypeDefiner.
- **Do not name a namespace `Bannerlord.Affinities.Campaign`**: it shadows `TaleWorlds.CampaignSystem.Campaign` in the whole module. Behaviours live in `Behaviours/`.
- **Testing surface**: `affinities.page <name>` and `affinities.press <page> <row>` run the same `ILedgerPage` code as the Gauntlet ledger screen, so the UI's content and actions can be verified from the console. `affinities.lord attendance` prints what the daily attendance test sees; `affinities.set_good_lordship <clan> <score>` forces the spread that makes houses change lords.
- **The ledger is a pushed screen, not a game state**, so it stops the campaign clock itself and the `O` key is polled from `OnApplicationTick` on the bare map only ([[custom-screen-over-campaign-map-pitfalls]]).
- **A lord with no party "keeps no company"** (`IAttendance.KeepsCompany`): he takes no soldier, and a term under a lord who loses his party waits (no pay, no away days, no desertion, leave without blame). DADG lords are often partyless (prisoners, fugitives, governors), so every soldiering rule must allow for it.
- **The AI keeps moving after the seed** only through two rules: unretained houses seal with the best-named greater lord, and retained houses leave for a lord whose good lordship is 10 or more above their own lord's (15 gave three changes in eight quiet weeks in live run 6), three houses a week at most. A patron never appoints a house of greater degree than his own.
- **A realm's ruling clan is always degree King** (`SovereignPeerage` in the domain, wrapping the host's titles; `ISovereigns` reads `Kingdom.RulingClan`). DADG gives the York ruler no kingdom-rank title, so by titles alone his house fell to Earl when the duchy of York changed hands, and his own duke retained him.
- **The weekly "Affinities week:" log lines are Info level.** A Release build deploys `nlog.prod.config` (Warn and above, other file), so they only appear with the dev log config.

Related: [[feudal-titles-overview]], [[feudal-hero-holders-decision]]

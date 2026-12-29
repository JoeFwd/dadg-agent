---
name: coop-compat-project
description: DADG <-> BannerlordCoop compatibility effort (started 2026-10-11) - solo-first with a coop adapter submodule; reading Coop source for interop is authorised, copying is not
type: decision
topic: feature-coop
tags: [coop, compatibility, harmony, tournaments, cannons]
sources: [memory/coop-compat-project.md, doc/coop-compatibility-analysis.md]
updated: 2026-10-18
---

# Coop compatibility project

Started 2026-10-11: make DADG (develop, without Titles/PrivateWars) compatible with BannerlordCoop. Agreed direction: **solo-first, coop as an optional adapter module; PrivateWars deferred.** Tournaments/jousting were DROPPED from coop scope by the user on 2026-10-11 - do not raise them unless asked.

## State (all local, unpushed, live-untested as of 2026-10-11)
- Jousting pairing + equipment rolls moved behind `IRandomProvider`: commit c20aff7 on local `develop`.
- Branch `feature/coop-compat` in a DADG worktree (945469e, off c20aff7), plus Cannons (1b77cf8 priority, 4c5cde6 `ArtilleryAuthority` + `PlayShotEffects`) and ExpandedTemplate (f1f2195 `SkipEquipmentOverride`). Adapter = `src/DellarteDellaGuerra.Coop`, a SubModule inside Core (no new Bannerlord module); it finds Coop by type name via `AccessTools` and postfixes `Missions.Battles.SiegeWeaponFireReplicator.PlayFireAnimation` (private static). Ammo handoff not done.
- Pre-existing test breakage, not ours: `Cannons.Tests` does not compile (`Bannerlord.Cannons.Api` ref); ExpandedTemplate Integration.Tests has 8 slot-mapper failures at a9e1588.
- Coop supports tournaments, sieges and siege engines. DADG's `BaseFieldSiegeWeapon : RangedSiegeWeapon` and `JoustTournament : FightTournamentGame`, so both may ride vanilla sync.

## Licence / permission
Coop's AGENTS.md has an anti-agent clause restricting analysis outside its repo; the user explicitly overrode it. The licence allows viewing and forbids copying/redistribution/competing derivatives. **Read Coop source freely for compatibility analysis; never paste or port Coop code into DADG.**

## Key non-obvious findings (analysis in `doc/coop-compatibility-analysis.md`, untracked)
- Coop accepts tournaments only on exact type `FightTournamentGame`; DADG always creates subclasses, so every DADG tournament is greyed out in Coop.
- Cannon shot replication depends on Harmony prefix order on `ShootProjectileAux` (both default priority); fix = `HarmonyPriority(Low)` on the DADG prefix.
- DADG cannon `OnTick` (AIFormationManager, ammo handlers) is not authority-gated; Coop's gates cover only vanilla paths.
- ExpandedTemplate's `SpawnAgent` prefix re-rolls Coop puppet equipment when it exactly matches an XML loadout (always for heroes).

- Also found: cannon crew AI/reload in `ArtilleryRangedSiegeWeapon.OnTick` is not authority-gated; fire effects need a public `PlayShotEffects()`; ammo and `IsSpent` do not hand off; `BattleSpawnGate.SuppressCapture` is the skip predicate wired for puppet equipment.
- Planned order (docs analysis): priority attribute, authority hook plus effects seam, equipment skip, adapter module, then a live check of client-side behaviours (`PocColorCampaignBehavior`, `JoustTournamentCampaignBehavior`, `DadgTournamentModel`). Tournament options considered (superseded by the 2026-10-11 drop): disable joust and return plain `FightTournamentGame` with a prize postfix, or write a multiplayer joust mission.

## 2026-12-23 re-check (`doc/coop-compatibility-analysis-v0.1.9.md`, untracked)
- Against Coop v0.1.9 (`67048ac`) and DADG develop. None of the October findings is fixed, because the seam commits never reached develop.
- Coop's addon API (`Coop.Api`, `<Name>.CoopAddon.dll`, not listed in SubModule.xml) merged into Coop `development` on 2026-12-19 (PR #5140). It is **not in v0.1.9**.
  - It is campaign-only.
  - Addon Harmony patches apply only once a co-op session starts. The plan is now an addon that patches DADG's own code, replacing the adapter submodule.
  - Battle gates (`SiegeMissionAuthorityGate`, `BattleSpawnGate`) are still `GameInterface.dll` internals.
- New problems:
  - The 11 siege AI MissionLogics run on every peer.
  - PrivateWars' `DadgSallyOutCampaignBehavior` removes the vanilla behaviour Coop gates and dereferences `Hero.MainHero`.
  - The private-war besiege menu starts a siege only on the client.
  - Clients tick third-party campaign behaviours, because they keep their own clock.
- Rescued 2026-12-23: the seam commits are now branch `feature/coop-compat` in the real Cannons (`4c5cde6`) and ExpandedTemplate (`f1f2195`) clones, local only and not pushed. The agent worktree `Modules/DellarteDellaGuerra.Core.CoopCompat` (branch `agent/coop-compat` = `945469e`) has them checked out.

- Full per-item inventory, about 320 rows, is in `doc/coop-inventory/` (README has the work packages WP0-WP5).
  - Goal "co-op clean": every feature works or is switched off in a session.
  - Key extra findings:
    - DADG settings are never compared between peers.
    - There are no `Win64_Shipping_Server` binaries.
    - The ExpandedTemplate puppet re-roll also corrupts armour in damage, because Coop resolves blows on the attacker with the victim puppet's armour.
    - Coop hooks the vanilla `PrisonBreakMissionController` type, not DADG's class of the same name.

Related: [[coop-server-docker-logs]], [[coop-two-prefixes-on-one-method-ordering]], [[coop-replication-gotchas-for-content-mods]]

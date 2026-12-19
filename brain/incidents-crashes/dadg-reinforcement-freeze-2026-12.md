---
name: dadg-reinforcement-freeze-2026-12
description: Players report DADG freezing (audio keeps playing) when reinforcement waves arrive in 1000+ battles; not reproduced on a 32 GB PC in two 25-min field battles at size 1000 with corpses/ragdolls Unlimited or 25/3; measured a ~10 GB process and 7 fps spikes when two waves land together; most likely resource-bound on smaller PCs.
type: incident
topic: incidents-crashes
tags: [freeze, hang, reinforcements, corpses, ragdolls, performance, battle-size, discord]
sources: [Discord threads 1578525669283991722 / 1578882156279635998 / 1575396327997706340 / 1575760188131246130 / 1576906568413220874 / 1577734647951917146, side-session notes breach-crash-and-freeze-notes.md, playtest_BB1.feature.md]
updated: 2026-12-11
---

# Reinforcement-wave freeze (2026-12), not reproduced

**Reports** (v0.2.0/0.2.1 on 1.5.7, 2026-11-26 to 12-07):
- The game freezes with audio still playing, mostly in field battles of 1000+ a side, often at a late or last wave.
- Some players froze at 1500-4000 battle sizes.
- Lowering ragdolls (3-10) and corpses (0-250) helped some players, but others froze with 0 ragdolls.
- The fix players cite most is the third-party "Limitless" mod, which is unidentified.
- One player saw helmets and hair vanish just before the freeze.
- No player hang dump exists.

**Test** (BB-1, 2026-12-11; 32 GB PC; .Siege module set; field battle of about 2500 a side, battle size 1000,
unlimited waves; settings changed in memory only):

| Run | Corpses / ragdolls | Peak AllAgents / active | FPS | Private memory | Freeze |
|---|---|---|---|---|---|
| A | Unlimited / Unlimited | 1464 / 1198 | 27-50, no dip at the last wave | 9.3 -> 9.8 GB | none (battle ended, t 1010) |
| B | 25 / 3 | 1489 / 1225 | 7.1 right after two waves landed together | 9.6 -> 10.1 GB | none (25-min cap) |

Dead agents in `AllAgents` peaked at about 265 in both runs. Whether the in-memory corpse change reached the
native cap is unverified.

**Ruled out or weak:**
- The cannonball FMOD 74 / DELETE RIGID BODY cycle: no leak; the rigid-body pool recycles.
- `BannerSurcoatMissionLogic`: it makes one material copy per tableau armour mesh per agent, the same as
  vanilla does for banner armour, and the banner texture is cached per clan.
- Corpses and ragdolls hold reinforcements back rather than overflowing anything.

**Verdict.** Not reproduced. The likely cause is machine resources: a 10 GB process plus spawn-time stalls
when waves arrive, on PCs with 16 GB of RAM or less, or with less VRAM (the vanishing helmets and hair fit
texture starvation), and in battles larger than 1000. It is not shown to be a DADG code hang.

**Player-facing workaround:**
- On 16 GB of RAM or less, use battle size 600-800.
- Keep corpses at 250 or fewer and ragdolls at 10 or fewer.
- Close background apps.
- If it still freezes, make a dump from Task Manager (Details, right-click Bannerlord.exe, "Create dump file")
  while frozen, and send it with the battle size and RAM/VRAM.

**Follow-up worth doing:**
- Compare memory per agent against a vanilla custom battle of the same size.
- Get a real player hang dump.

Related: [[dadg-breach-navmesh-crash-2026-12]], [[dadg-warsails-campaign-perf-2026-10-04]], [[gabp-bridge-stall-while-game-runs]]

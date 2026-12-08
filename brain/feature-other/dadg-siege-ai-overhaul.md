---
name: dadg-siege-ai-overhaul
description: DADG siege assault AI on top of vanilla (2026-12 .Siege worktree, uncommitted) - ladder storm with per-man own-ladder steering and a feed queue, inner-gate breaking by reachability, unmanned open gate lane; what each playtest run measured and the dead ends not to retry
type: decision
topic: feature-other
tags: [siege, ai, ladder, gate, formation, playtest]
sources: [playtest evidence runs 7-15 in the 2026-12-07/08 session scratchpad, DellarteDellaGuerra.Core.Siege src]
updated: 2026-12-08
---

# DADG siege assault AI

**Where it lives:** the `.Siege` Core worktree, under `Integration/SiegeTactics/Mission/` and `Domain/SiegeTactics/`. It is UNCOMMITTED as of 2026-12-08, and the user's goal is "all siege scenes have no defect and the AI works".

**What it adds to vanilla** (vanilla's own behaviour: [[siege-assault-walls-vanilla-behaviour]]):
- **CapacityWeightedBreachWallsTactic plus UnmannedOpenLaneRule.** Men pour in through a gate destroyed or opened without a ram, for example by cannons.
- **BehaviorBreakInnerGate plus GateCourtRule (weight 10).** A breach or gate formation attacks the shut inner gate when it can walk to the gate's outer side and cannot walk to its inner side. Once it starts, it keeps at it until another way opens.
  - Paths start from the soldier nearest the gate and probe 2/6/10 m either side ([[path-distance-start-from-agent-not-median]]).
  - The weight has to beat BehaviorCharge: at weight 1 the formation stood at Eilan's gate for 260 s.
  - Log lines: `[siege-ai] inner gate court entered|left`.
- **BehaviorStormLadders plus LadderStormRule, OwnLadderClimbers and LadderApproach.**
  - **When it storms:** once a ladder of an intact-wall lane is up. It stops after the lane has been undefended for 10 s, or when the outer gate is open.
  - **What it orders:** the formation gets ChargeToTarget on the enemy formation nearest its own ladders.
  - **Per man:** each man still outside is steered by scripted position ([[agent-scripted-position-steering]]). 6 per raised ladder climb to the wall walk at that ladder's top; the rest wait in rows 8 m or more beyond the ladder base, each in the free place nearest him. Once over the wall, a man is released to the charge for good.
  - Log lines: `ladder storm started|stopped|climbers ... climbing= waiting= over=`.
- **Diagnostics:** SiegeLadderDiagnosticsMissionLogic reports per ladder every 5 s: `climbs on defOn near stuck milling`. "Near" means within 8 m of the ladder entity.

**Dead ends (do not retry)**
- **Free charge as soon as a ladder is up (runs 8-10).** Men pick any route. At Brough the Left formation walked to the right ladders: L212/L213 climbed 0.10/0.18 per report while about 570 men queued at the right pair.
- **ChargeToTarget on the enemy nearest the lane's ladders (run 11).** Each man still picks his own enemy agent, so the drift stayed.
- **Formation Move to WallSegment.DefenseWaitFrame (run 12).** Brough's wait frames are in the inner ward, which ladders cannot reach. The right formation jammed at its feet: 0.32/0.32 climbs, up to 220 stuck.
- **Every outside man scripted to the wall middle (run 13).** Two problems:
  - The over-the-wall test along the ladder-to-middle line released 75 men still on the slope outside.
  - All men at once crushed the feet at Framlingham with 774 attackers: 85-105 men within 4 m of each foot.
- **Over-the-wall measured on an infinite line (run 14).** Men 25-55 m along the wall outside counted as past it: 84 Brough left men were released and walked to the right feet. It is now limited to 15 m along the wall from its middle.

**Measured climbs per 5 s report**

| Run | Brough L212 / L213 / R302 / R303 | Framlingham L203 / L213 / R303 / R313 |
|---|---|---|
| 8 | 1.34 / 1.63 / 1.27 / 1.44 | — |
| 13 | 0.67 / 1.92 / 1.32 / 1.45 | 0.81 / 1.13 / 0.37 / 0.60 |
| 14 | 0.78 / 1.56 / 1.59 / 1.95 | 1.51 / 1.16 / 0.69 / 0.75 |

- Brough had about 780 attackers v 220 defenders; Framlingham about 774 v 217 from run 13 on.
- Run 14 won both assaults: Brough by 396 s with 37 dead, Framlingham by 501 s with 88 dead.
- Stuck and milling at the feet still fail the user's criteria ([[dadg-siege-ladder-acceptance-criteria]]).
- Run 15 tests the fixes for D4 to D7: the along-wall limit, nearest waiting place, per-ladder climb target, and rows measured from the base.

**Verified in game**
- Eilan Donan's inner gate falls with no ram (run 11: about 117 s; run 12: open by 20 s).
- No false `court entered` from a ladder lane at Framlingham (runs 10, 12 to 14).
- Breaches at Coventry, Newcastle and Framlingham.

Related: [[dadg-siege-scene-ai-facts]], [[siege-ladder-geometry-and-throughput]], [[gabp-persistent-relay-for-playtests]]

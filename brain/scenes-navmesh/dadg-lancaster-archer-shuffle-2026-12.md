---
name: dadg-lancaster-archer-shuffle-2026-12
description: Lancaster siege deployment archers shuffled every tick because ada8ee8 shrank the attacker zone and left the archer marker outside; the 14 shrunk zones were restored 2026-12-21 with a 20 m ladder/gate clearance, and no archer marker moves (a 15 m depth rule was tried and reverted)
type: incident
topic: scenes-navmesh
tags: [siege, lancaster, deployment, archers, scene-fix, attacker_boundry, policy]
sources: [JoeFwd clip 2026-12-21, Rider live eval on slot 1, scratchpad zone solver + siege_scene_audit 2026-12-21]
updated: 2026-12-21
---

**Symptom.** In Lancaster siege deployment, the player-side archer formation (Formation 2, 84 men, AI `BehaviorSparseSkirmish`) blurred around the field. Its facing flipped every tick and every archer was teleported up to 44 m. Formation 3, the battering-ram crew, was not the cause.

**Cause.** Scenes commit ada8ee8 (2026-12-13, the SPN-08 deployment-area fix) pulled the attacker `attacker_boundry` points back in 14 scenes, to about 41 m from every ladder. Lancaster's `attacker_archer_position` (390.062, 269.315) has been in place since 2390efb and was well inside the old zone. ada8ee8 left it 9 m outside. The mechanism is in [[siege-archer-position-inside-deployment-boundary]].

**Policy decided by JoeFwd (2026-12-21).** The real complaint behind ada8ee8 was attackers deploying right in front of the ladders, not the size of the zone. So the zones go back to their old ground, kept clear of the ladders. The rule for the attacker deployment zone (convex hull of the `attacker_boundry` points):
- it covers the union of the pre-ada8ee8 zone and the ada8ee8 zone;
- it is cut back with straight edges so that it stays **at least 20 m from every ladder spawner and every gate**;
- every initial attacker spawn (`sp_attacker_*`) stays inside (see [[siege-attacker-spawn-inside-deployment-boundary]]);
- ~~every `attacker_archer_position` sits at least 15 m inside~~: dropped. Vanilla puts 193 of 233 attacker archer posts *outside* the hull (median 32 m), because posts are forward battle positions, so this is no rule. See [[siege-archer-position-inside-deployment-boundary]].

Vanilla's minimum is 11.1 m from a ladder and 32.9 m from a gate, so the siege audit still reports gates 20-29 m away as minor SPN-08 findings. That is expected.

**Fix (uncommitted in DellarteDellaGuerraScenes, 2026-12-21).** The patch only adds `attacker_boundry` copies at the new hull corners. Existing points already inside the new hull stay as they are; one Lancaster point moved 3.7 m. The zones are Caister, Carisbrooke, Clun, Corfe, Coventry, Dartmouth, Eilan Donan, Framlingham, Lancaster, Lincoln, Newcastle, Piel, Skipton and York. York's two new points were lost when York was re-saved in the editor at 17:28 on 2026-12-21, then re-added to that save (only those 20 lines). Areas went from 805-10,922 m² (ada8ee8) back to 1,628-16,903 m², close to the old areas.

**Archer markers: none moved.** A first pass moved 11 markers in 8 scenes 15 m into the zones. All 11 were reverted to their HEAD positions the same day, at JoeFwd's call: archer posts are forward battle positions, and moving them shifts siege balance (see [[siege-archer-position-inside-deployment-boundary]]). Fix a post only in a scene where the shuffle is seen, and test it live.

Lancaster's marker keeps its original position, 16.1 m inside the restored zone. The temporary move to (328, 229) was reverted.

**Verified.**
- *Live, Lancaster.* The restored polygon was put into the running mission's deployment plan and the marker returned to (390, 269). Facing settled in 2 ticks at (-0.928, 0.373). No archer moved over the next 0.2 s; 10 slots clip at one end.
- *Offline, all 14 scenes and wall levels 1-3.* Ladders and gates are ≥ 20 m from every zone, and every spawn is inside.
- *siege_scene_audit, HEAD vs patched.* Crash, blocker and major counts are identical. Only the spawns/deployment gate goes from ok to warn at Coventry, Framlingham and Newcastle (gate SPN-08 minors).
- *Not yet done.* No fresh siege load of the patched scenes has been played.

**Tooling.** The solver lives in the session scratchpad (`zones/solve.py`, `patch.py`, `fixarch.py`). It is not kept; the rules above are enough to redo it. Some scenes store archer markers as inline entities (`<game_entity name="attacker_archer_position" ...>`) rather than prefab instances, so match them by transform, not by `prefab=`.

Related: [[siege-archer-position-inside-deployment-boundary]] [[siege-attacker-spawn-inside-deployment-boundary]] [[dadg-siege-scene-ai-facts]] [[siege-scene-hard-requirements]]

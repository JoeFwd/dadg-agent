---
name: dadg-map-return-shader-pool-crash-2026-12
description: Native AV at TaleWorlds.Native.dll+0x6726b on a thread-pool worker ~30 s after a siege ended and the game returned to the campaign map while compiling missing map shaders; likely a vanilla engine race, seen once
type: incident
topic: incidents-crashes
tags: [crash, native, shader, campaign-map, thread-pool, siege, 1.5.7]
sources: [siege playtest run 35 2026-12-12, dump Bannerlord.exe.28688.dmp, scratchpad crash_28688_analysis.md]
updated: 2026-12-12
---

# Crash on return to the map: TaleWorlds.Native.dll+0x6726b

**Signature.** c0000005 WRITE to 0x15 at `TaleWorlds.Native.dll+0x6726b`, instruction
`lock cmpxchg byte [rdx+rcx*8+0x15], r8b` with rdx = `[rdi+0x1e0]` = NULL. It is a job-completion
step on a thread-pool worker (stack: +0x6726b <- +0x660f4 <- +0x4760a <- +0x47701 <- +0x22908b <-
+0x229ebe <- ucrtbase <- kernel32 <- ntdll), flipping a slot state 1->2 in an owner whose slot table
is already NULL. There are no managed frames on the faulting stack.

**When.** Bannerlord v1.5.7, DADG .Siege set. A Coventry siege was ended with
`Mission.Current.EndMission()` evaluated at a Rider breakpoint (about 10 s stall mid-tick). The
game returned to the campaign map, and about 300 "Missing shader from sack: pbr_main_map_* /
pbr_shading_*" compiles followed. The crash came about 30 s after the map came back, with 9
D3DCompiler workers busy.

**Verdict.** Most likely a vanilla engine race between a pool task and a released owner during
map render/shader re-init, at moderate confidence. Not proven: the minidump has no heap and the
game has no symbols. No other dump had this offset. Missing map shaders in the DADG sack keep the
compile pool busy at that moment, which may make the race reachable.

**If it recurs.** Capture a full dump (`procdump -ma`), repeat the transition without a debugger
eval, and finish the shader-sack key-set selection so map shaders are precompiled.

Related: [[dadg-breach-navmesh-crash-2026-12]]

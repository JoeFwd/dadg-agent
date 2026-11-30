---
name: worktree-module-alias-playtest
description: Run a DADG worktree in the real game beside the live module - private game root, PlaytestModuleId alias, junction in Modules, GABS slot 2; the traps met doing it for the Affinities worktree.
type: howto
topic: workflow-branches
tags: [worktree, playtest, module-alias, gamefolder, gabs, slot2, junction]
sources: [runtime-evidence/affinities (run 13, 2026-11-29), C:/Users/Joe/.codex/worktrees/campaign-crash-hunt .playtest scripts]
updated: 2026-11-29
---

# Playtesting a DADG worktree beside the live module

A worktree can run in the real game without touching `Modules/DellarteDellaGuerra.Core`: build it
under another module id into a private game root, and link that module into the game's `Modules`
folder. Verified live on 2026-11-29 for `D:\Bannerlord\worktrees\affinities` (run 13: main menu,
old save, UI, weekly rounds, save).

## Layout

- Worktree at a short path, for example `D:\Bannerlord\worktrees\<name>` (no `subst` needed).
  Run `git submodule update --init --recursive` in it.
- Private game root `P = D:\Bannerlord\worktrees\<name>-game` with two junctions:
  `P\Modules\DellarteDellaGuerra.Core.<Name>` -> the worktree root, and `P\bin` -> the real
  game's `bin` (tests read `TaleWorlds*.dll` from `$(GameFolder)\bin`).
- In the real install, a junction `Modules\DellarteDellaGuerra.Core.<Name>` -> the worktree root.
  The worktree root is the module folder, exactly as in the main checkout.

## Commands (from the worktree's `src`)

- Deploy: `dotnet build DellarteDellaGuerra.sln -c Debug -m:1 -p:GameFolder=<P>
  -p:PlaytestModuleId=DellarteDellaGuerra.Core.<Name>`. DLLs land in the worktree's own `bin`.
- Tests, one project at a time: `dotnet test <proj> --artifacts-path <temp> -m:1
  -p:BuildForWindows=false -p:BuildForWindowsStore=false -p:GameFolder=<P>` with
  `DADG_MODULES_ROOT` set to the real `Modules` folder.
- Launch: the real `Bannerlord.exe` with the profile's module list, `DellarteDellaGuerra.Core`
  replaced by the alias, and the environment of a slot-2 profile (port 4826, `bannerlord2`).
  Slot 1 and the live module stay free for whoever works in the main checkout.

`PlaytestModuleId` is a property of the Integration csproj (added on `feature/affinities`): it
overrides `ModuleId` and rewrites the log path in `config/nlog.config` to the alias module. Until
that branch is merged, another worktree needs the same two lines.

## Traps

- **Always pass `-p:GameFolder=<P>`.** Positional `GameFolder` is wrong in a worktree, and a
  submodule with its own `build/common.props` (Affinities) falls back to the registry and finds
  the real game: a test run then drops a stray module folder into the install, and other
  projects deploy over the real `Bannerlord.Cannons` and friends.
- **The log path is hard-coded** to `Modules/DellarteDellaGuerra.Core/log` in
  `technical-config/nlog.dev.config`. Without the rewrite the worktree game writes into, and
  rotates, the live module's `dadg.log` while another game is using it.
- **Content modules are reused unchanged.** `DellarteDellaGuerra` declares a dependency on the id
  `DellarteDellaGuerra.Core`; a direct exe launch does not enforce it and no warning appears.
- **Old saves** made under `DellarteDellaGuerra.Core` show a "Module Mismatch" prompt; answer Yes.
- **Memory.** A crash during the XML load (managed exception after `dadg_action_sets.xml`) came
  from memory exhaustion, not from the alias: two editors, a game and parallel test builds do not
  fit in 32 GB. Check free commit before launching and build with `-m:1`.
- **`~/.gabs/<id>/bridge.json` vanishes when the GABS server restarts.** Rewrite it from the
  launch profile before the launch, as bannerlord-gabs-start prescribes.
- **Moving work out of the main checkout** leaves its deployed `bin` stale: rebuild develop
  without deploying and copy the DLLs into the client folders, or let the owner's next build do
  it. Do not clean `bin/Win64_Shipping_wEditor` while a Modding Tools editor has DLLs loaded.
- `git worktree move` refuses a worktree that contains submodules, so choose the path first.

Related: [[worktree-build-quirks]], [[affinities-module-overview]]

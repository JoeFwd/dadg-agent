---
name: dadg-worktree-playtest
description: >
  Mount a full suffixed DADG worktree set (Core + content + map + scenes worktrees with their own
  module ids) in the live Bannerlord Modules folder, wire it to its own GABS game id and GABP port,
  and launch it under the Rider debugger from the worktree's own solution. Use whenever an agent
  must playtest, debug or GABS-drive a branch without touching the user's game or Dev modules,
  sets up a ".<Suffix>" module set (like .FixQuests or .Siege), adds a new GABS slot
  (bannerlord2, bannerlord3...), picks a launchSettings profile for a worktree, or runs two
  Bannerlord games side by side.
---

# DADG worktree playtest

A worktree set is four git worktrees placed directly in the live game's `Modules` folder, each
renamed to a `.<Suffix>` module id, plus one GABS slot (game id + GABP port) that belongs to
this set alone. `.FixQuests` is the reference set: read its diffs when in doubt.

Load `bannerlord-agent-settings` first (slot table, Rider `project_path` rules, cheat
families). `bannerlord-gabs-start` covers the generic launch steps; this skill says what is
different for a worktree set. Exact commands and templates are in
[references/commands.md](references/commands.md).

`M` below means `D:/SteamLibrary/steamapps/common/Mount & Blade II Bannerlord/Modules`.

## Ground rules

These came from real incidents. Each one protects someone else's running work.

- **Slot 1 is the user's.** Game id `bannerlord`, port 4825. Never launch on it, never call
  GABS with it. Agent sets use `bannerlord2`/4826, `bannerlord3`/4827, and so on.
- **Leave other work alone.** Never stop, drive or rebuild another session's worktree game, and
  never edit, build into or launch the user's own modules (`DellarteDellaGuerra.Core`, and the
  `Dev`-id content folders `DellarteDellaGuerra`, `DellarteDellaGuerraMap`,
  `DellarteDellaGuerraScenes`). If every registered slot is busy, add a new id; never kill a
  game to free one.
- **One game per agent session.** Before a relaunch, confirm your previous `Bannerlord.exe` has
  exited. Check free RAM and commit first: three games plus Rider do not fit in 32 GB, and
  memory exhaustion shows up as a fake crash during XML load.
- **The rename edits are local only.** Module ids, `ModuleId`, and the suffixed launch profiles
  stay uncommitted forever. Stage by path, never `git add -A` / `git commit -a`.
- **Never call JetBrains `pause_execution`.** It wedged a game: Rider showed "running" with 0
  threads, resume said "not paused", and afterwards `start_debug_session` only returned
  "starting" and launched nothing. Stopping a wedged session is the user's call.
- **Never call GABS `core_load_save` inside a running campaign.** It calls `StartNewGame`
  without vanilla's `PopScreen` / `CleanStates(0)` / `GlobalGameStateManager` teardown, so the
  loading screen never advances. Relaunch and load from the main menu (in-game Load Game UI),
  see bannerlord-agent brain `gabs-load-save-in-campaign-hangs-gamestatemanager`.
- **Rebuild only while your set's game is closed.** The game locks the DLLs; a build into a
  running game half-fails. Check the DLL timestamps afterwards.

## Stage 1 - Mount the worktree set

1. Pick a PascalCase suffix and a branch. Check nothing already uses the suffix:
   `ls "$M" | grep "\.<Suffix>$"`.
2. Add one worktree per repo, **directly under `M`**, folder name = module id:

   | Main repo (in `M`) | Worktree folder = module id |
   |---|---|
   | `DellarteDellaGuerra.Core` | `DellarteDellaGuerra.Core.<Suffix>` |
   | `DellarteDellaGuerra` | `DellarteDellaGuerra.<Suffix>` |
   | `DellarteDellaGuerraMap` | `DellarteDellaGuerraMap.<Suffix>` |
   | `DellarteDellaGuerraScenes` | `DellarteDellaGuerraScenes.<Suffix>` |

   Placement matters: `src/build/common.props` derives `GameFolder` positionally
   (`src/build/../../../..`), so only a Core worktree sitting in `M` deploys to the real game.
   Elsewhere it silently deploys into a dead folder (see brain `worktree-build-quirks`).
3. In the Core worktree run `git submodule update --init --recursive`. The content repos use
   LFS: check `git lfs ls-files` shows no `-` (pointer-only) entries.
4. Rename the ids (all local edits; patterns in references):
   - Core: `src/DellarteDellaGuerra.Integration/DellarteDellaGuerra.Integration.csproj`
     `<ModuleId>DellarteDellaGuerra.Core.<Suffix></ModuleId>`. The root `SubModule.xml` is
     generated from `_Module/SubModule.xml` by the build; edit its `<Id>` too so the set is
     consistent before the first build.
   - Content: `<Id value="DellarteDellaGuerra.<Suffix>"/>`, and its `DependedModule`
     `DellarteDellaGuerra.Core` -> `DellarteDellaGuerra.Core.<Suffix>`.
   - Map: `<Id value="DellarteDellaGuerraMap.<Suffix>"/>`, dependency
     `DellarteDellaGuerra` -> `DellarteDellaGuerra.<Suffix>`.
   - Scenes: `<Id value="DellarteDellaGuerraScenes.<Suffix>"/>`, dependencies on
     `DellarteDellaGuerra.<Suffix>` and `DellarteDellaGuerraMap.<Suffix>`.
   - Leave `<Name>` and versions alone (FixQuests keeps them).

**Verify:** `git -C <each worktree> diff --stat` shows only these files;
`grep -o '<Id value="[^"]*"' <each>/SubModule.xml` shows the suffixed ids; no
`DependedModule` in the set still names an unsuffixed DADG id.

## Stage 2 - Build the Core worktree

From `M/DellarteDellaGuerra.Core.<Suffix>/src`, with the set's game closed, build the solution
with `-m:1`, output to a log file, then read the exit code (command in references).

**Verify:** `M/DellarteDellaGuerra.Core.<Suffix>/bin/Win64_Shipping_Client/DellarteDellaGuerra*.dll`
timestamps are from this build, and the root `SubModule.xml` `<Id>` is the suffixed id. The
Core bin also carries the Cannons, PrivateWars, ExpandedTemplate and PocColor DLLs.

Side effects to know, not fix:
- `ExpandedTemplate.Integration` deploys into the shared `M/Bannerlord.ExpandedTemplate` (its
  own positional `GameFolder`); it fails if a game holds those DLLs.
- `CopyTitleEncyclopediaContent` copies `DadgTitleEncyclopediaPage.xml` into the **unsuffixed**
  `M/DellarteDellaGuerraMap/GUI/Prefabs/FeudalTitles` (the user's map checkout). If
  `git -C "$M/DellarteDellaGuerraMap" status` shows it changed, tell the user; do not revert.
- `Bannerlord.Cannons` deploys into an untracked `src/Modules/` folder. Harmless; ignore.
- NLog writes to `M/DellarteDellaGuerra.Core/log/dadg.log`, shared with the user's game
  (path hard-coded in `technical-config/nlog.dev.config`). Filter by timestamp, or point the
  worktree's root `config/nlog.config` at its own `log/` folder as a local edit.

## Stage 3 - Claim a GABS slot

1. List registered ids: `~/.gabs/config.json` `games.*` (`id`, `gabpPort`). As of 2026-12-06:
   `bannerlord` 4825 (user), `bannerlord2` 4826, `bannerlord3` 4827.
2. For each candidate slot >= 2, check the port has no listener (`Get-NetTCPConnection`,
   references). Take the first free one. If none is free, register a new id (step 4).
3. Make sure `~/.gabs/<id>/bridge.json` exists and holds `{"port":<port>,"gameId":"<id>",
   "token":"<token>"}` matching the slot. It vanishes on a GABS server restart or a
   session-reset; rewrite it from the launch profile, never invent a token for an existing slot.
4. **New id** (only when all slots are busy). All four are needed, or GABS cannot route:
   - a `games.<id>` entry in `~/.gabs/config.json` (copy an existing entry; set `id`, `name`,
     `gabpPort`). Back the file up first as `config.json.pre-<id>-<YYYYMMDD>`;
   - `~/.gabs/<id>/bridge.json` with the same port and a fresh 64-hex token;
   - a launch profile (Stage 4) with the same port, token, id and bridge path;
   - a GABS reconnect: the shared server (`gabs.exe server --http localhost:8080`) reads
     `config.json` only at startup. Restarting it drops every connected game, so ask the user
     first, then reconnect the `bannerlord-game-controller` MCP server and rewrite bridge.json.

**Verify:** `games_list` shows the id; bridge.json port/token equal the profile's env values.

## Stage 4 - Launch profile

Add a profile to the Core worktree's
`src/DellarteDellaGuerra.Integration/Properties/launchSettings.json` (local edit), named
`Standalone.NoWarSails.<Suffix>.Slot<N>` (add `NavalDLC` after `CustomBattle` and say
`WarSails` for War Sails saves). Template in references. It must have:

- `executablePath` `$(GameFolder)\\bin\\Win64_Shipping_Client\\Bannerlord.exe` and the same
  `workingDirectory` folder. Rider resolves `$(GameFolder)` from the worktree's MSBuild props.
- `commandLineArgs` `/singleplayer _MODULES_*...*_MODULES_` in this order:
  `Bannerlord.Harmony*Bannerlord.ButterLib*Bannerlord.UIExtenderEx*Bannerlord.MBOptionScreen*Native*SandBoxCore*Sandbox*StoryMode*CustomBattle*`
  [`NavalDLC*`] `DellarteDellaGuerra.Core.<Suffix>*DellarteDellaGuerra.<Suffix>*DellarteDellaGuerraMap.<Suffix>*DellarteDellaGuerraScenes.<Suffix>*Bannerlord.GABS`.
  Never include a plain or `Dev` DADG id: the game then boots native Calradia or the user's
  branch, with only a "Music files could not be loaded" hint.
- env `GABP_SERVER_PORT`, `GABP_TOKEN`, `GABS_GAME_ID`, `GABS_BRIDGE_PATH`
  (`C:\\Users\\Joe\\.gabs\\<id>\\bridge.json`), plus `COMPlus_JITMinOpts=1`,
  `DOTNET_ReadyToRun=0`, `COMPlus_ReadyToRun=0` (unoptimised JIT so breakpoints and evaluation
  see locals).

Without the env vars, Bannerlord.GABS falls back to its MCM port setting (default 4825) and
collides with the user's game.

**Verify:** the JSON parses, and the profile's port, token and id equal bridge.json.

## Stage 5 - Rider

- The worktree is its own Rider project: `project_path` =
  `M/DellarteDellaGuerra.Core.<Suffix>/src` (forward slashes, literal `&`). Pass it on every
  JetBrains MCP call; without it calls hit whichever project is focused. If
  `list_run_configurations` fails for that path, ask the user to open
  `src/DellarteDellaGuerra.sln` in Rider; you cannot.
- Rider turns each launchSettings profile into a run configuration named
  `DellarteDellaGuerra.Integration: <profile>`. Call `list_run_configurations` and use the exact
  name.
- Exception breakpoints come from the worktree's `src/.rider-debugger-settings` (tracked; the
  rider-clr-exception-override plugin applies it). Do not change them in Rider.

## Stage 6 - Launch and connect

1. Pre-flight (references): your previous game gone, port free, enough free RAM/commit,
   Steam running, AssertAutoIgnore running.
2. `start_debug_session` with the configuration name and the worktree `project_path`.
3. Find the new PID listening on the slot port and **confirm its command line contains
   `DellarteDellaGuerra.Core.<Suffix>`**. Only then talk to GABS.
4. Poll `games_connect {gameId:"<id>"}` until it connects, then call the game's
   `core/register_instance {pid}` tool (MCP name `<id>_core_register_instance`, or through
   `games_call_tool`). It returns an error unless that PID is the game behind the id.
5. Follow `bannerlord-gabs-start` Steps 5-7 with `gameId: "<id>"` everywhere. New games go
   through `DADGNewGame` ("Start Dell'arte della Guerra"), never GABS `core/new_game`.

**Verify:** main menu shows the DADG option; the in-game message reads
`[GABS] Connected to GABS on port <port>` with the slot's port (unverified: a `Listening on port`
message seems to mean the bridge does not consider itself GABS-managed); no music-load warning.

**Scripted playtests** (hundreds of GABP calls, sieges): hold one GABP session through the relay in
`bannerlord-gabs-start/scripts/` and never connect per call; a one-shot client crashed a live
siege three times. Siege fixture recipe: references section 9.

**Fallback without the debugger** (Rider down or wedged): start `Bannerlord.exe` directly with
the profile's args, working directory and env vars (references). GABS and console cheats work;
breakpoints and evaluation do not.

## Teardown

Stop your own debug session or game only. Leave the worktrees, ids and slot registration in
place for the next run unless the user asks to remove them. Before committing branch work, run
`git status` in all four worktrees and stage only real changes: not `SubModule.xml`, the
csproj `ModuleId`, `launchSettings.json`, `config/`, or regenerated
`SceneObj/*/ShaderCache/*` files the game rewrites in the Scenes worktree.

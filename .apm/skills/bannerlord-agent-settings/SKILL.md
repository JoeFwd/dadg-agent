---
name: bannerlord-agent-settings
description: >
  DADG values for the generic bannerlord-agent skills - Rider project_path and run
  configurations, CLR exception settings, the safe evaluation-breakpoint anchor, tool
  checkouts, log files, the DADGNewGame option, cheat command families, module folders and
  game installs. Load before any Rider, JetBrains debugger, GABS, playtest or log work.
---

# DADG Bannerlord Agent Settings

These are the project settings that the generic `bannerlord-agent` skills refer to.

## Rider / JetBrains debugging

- `project_path`: `D:/SteamLibrary/steamapps/common/Mount & Blade II Bannerlord/Modules/DellarteDellaGuerra.Core/src`.
  Pass it on every JetBrains MCP call. The `&` is literal; never HTML-escape it.
- Run configuration: default `DellarteDellaGuerra.Integration: Standalone.NoWarSails` (the
  user's choice; a name they give in the request wins). The GABS-enabled profiles in
  `DellarteDellaGuerra.Integration/Properties/launchSettings.json` are `Standalone`,
  `Standalone.NoWarSails`, `Standalone.WarSails` (adds `NavalDLC`) and
  `Standalone.WarSails.Audit` (adds `CampaignAudit`). They all set `GABP_SERVER_PORT`,
  `GABP_TOKEN`, `GABS_GAME_ID` and `GABS_BRIDGE_PATH`, and `bridge.json` must match the chosen
  profile's port and token.
- GABS slots, for parallel playtests (see "Parallel games" in `bannerlord-gabs-start`):

  | Slot | Profiles | Port | Game id | Bridge |
  |---|---|---|---|---|
  | 1 | all the profiles above | 4825 | `bannerlord` | `~/.gabs/bannerlord/bridge.json` |
  | 2 | `Standalone.NoWarSails.Slot2`, `Standalone.WarSails.Slot2` | 4826 | `bannerlord2` | `~/.gabs/bannerlord2/bridge.json` |

  Both ids are registered in `~/.gabs/config.json`. A second agent playtesting at the same
  time uses slot 2 and passes `gameId: "bannerlord2"` on every GABS call. Other mods'
  test games (for example CustomSpawns builds) also default to 4825, so check the port is
  free before launching.
  For a suffixed worktree set with its own slot (`bannerlord3`+ included), use `dadg-worktree-playtest`.
- CLR exception breakpoints: `src/.rider-debugger-settings`, enforced by the
  rider-clr-exception-override Rider plugin. Edit the exception list there, not in Rider.
- Safe per-frame evaluation anchor:
  `src\DellarteDellaGuerra\DisplayCompilingShaders\CompilingShaderNotifier.cs` line 37
  (`_tickCount += dt;`). Lines 43 onward sit behind an early return. Use it only for one-shot
  evaluation breakpoints; never put a logging breakpoint there.

## Tool checkouts

- `BANNERLORD_CRAFTING_TOOL` defaults to `src/submodules/bannerlord-agent/tools/BannerlordCraftingTool.CLI`.
- `BANNERLORD_NAVMESH_STUDIO` defaults to `src/submodules/bannerlord-agent/tools/BannerlordSceneStudio`.
- Initialise them with `git submodule update --init --recursive` from the Core repo root.

## Logs

- NLog file: `../log/dadg.log`, relative to `src/`.
- Mod log: `%USERPROFILE%\Documents\Mount and Blade II Bannerlord\Configs\ModLogs\default<YYYYMMDD>.log`.
  In the Linux sandbox: `/bannerlord-documents/Configs/ModLogs/default<YYYYMMDD>.log`.
- Crash reports and native game logs: `C:\ProgramData\Mount and Blade II Bannerlord`.
  In the Linux sandbox: `/bannerlord-programdata`.
- Main-menu marker: DADG replaces the main-menu screen, so pass
  `--menu-marker "DellarteDellaGuerra.Infrastructure.MainMenu.DadgInitialScreen::HandleActivate"`
  to `bannerlord-gabs-start`'s `wait_main_menu.py`. The rgl log writes this line when the menu activates.

## New game

DADG is a total conversion. Vanilla `start_new_game` / sandbox flows fail. The new-game menu
option is `DADGNewGame`.

## Cheat command families

Discover the exact surface first (`bannerlord.core.list_commands`,
`bannerlord.core.run_command {"command":"help"}`). The families below proved useful in past
playtests, with DADG and vanilla mixed:

- Private wars: `campaign.declare_private_war`, `campaign.list_private_wars`, `campaign.force_peace`
- Siege setup: `campaign.create_siege`, `campaign.force_besiege`, `campaign.complete_siege_prep`
- Ownership: `campaign.capture_settlement`, `campaign.get_settlement`, `campaign.show_settlements`
- Lords and prisoners: `campaign.capture_lord`, `campaign.is_prisoner`, `campaign.focus_hero`, `campaign.focus_mobile_party`
- Party: `campaign.add_troops`, `campaign.heal_player_party`, `campaign.add_morale_to_party`, `campaign.add_item_to_player_party`
- Factions: `campaign.join_kingdom`, `campaign.change_kingdom`, `campaign.print_strength_of_factions`
- CustomSpawns (only on CustomSpawns branches): `campaign.cs_spawn`, `campaign.cs_declare_war`, `campaign.cs_declare_peace`, `campaign.cs_clan_join_kingdom_as_mercenary`
- Missions: `mission.flee_enemies`, `mission.toggleDisableDying`, `mission.kill_all_allies`
- Cheat mode: `config.cheat_mode 1`

Never trust a command's "success". Verify the changed object directly.

## Modules and installs

| Path (from `Modules/`) | Content |
|---|---|
| `DellarteDellaGuerra.Core/src` | this source repo |
| `DellarteDellaGuerra` | items, armour, weapons, animations, music |
| `DellarteDellaGuerraMap` | England/Scotland campaign map, map XML, campaign UI |
| `DellarteDellaGuerraScenes` | custom mission scenes |

| Install | Status |
|---|---|
| `Mount & Blade II Bannerlord` | live 1.5.7 (War Sails 1.3.7); DADG builds deploy here |
| `Mount & Blade II Bannerlord-v1.4` | 1.4.8; builds from its own Core checkout deploy here (`GameFolder` is positional) |
| `Mount & Blade II Bannerlord-v1.3` | obsolete |
| `Mount & Blade II Bannerlord-v1.2` | obsolete |

Map branches matter. For example, the campaign-map distance cache differs between
`DellarteDellaGuerraMap` `develop` and `1.4/complete-navmesh`. Check the map repo's branch
before trusting map behaviour.

Where DADG knowledge lives (the two brains) is in the always-on DADG context.

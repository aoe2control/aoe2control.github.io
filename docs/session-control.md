---
description: "Start, restart, resign and quit matches, load saves and replays, edit the match setup, and choose random maps and seeds from Lua in AoE2Control."
---

# Match automation

Start a single-player game, load a replay or return to the menu from Lua. These calls don't count toward the command limit. **Turn off Multithreading and Tournament Mode** for automation. Both block `Dispatch*` and `RefreshRandomMapSources()`. Tournament Mode also blocks the save list and map queries.

## Engine control

To hide CONTROL or unload it, use [`SetEngineUIVisibility` or `UnloadEngine`](commands.md#engine).

## Session control

`true` means the game accepted the request. Check the result in a later callback. Never wait in a loop.

| Function | Returns | When to use it |
|---|---|---|
| `DispatchStartGame()` | `boolean` | In the menu, start the current setup. From a match end screen, reuse the setup, map source and seed request. From a replay end screen, play it again. |
| `DispatchRestartGame()` | `boolean` | Restart a running or finished single-player game or replay. |
| `DispatchResignGame()` | `boolean` | Resign a live match. Unavailable in replays. |
| `DispatchQuitGame()` | `boolean` | Leave a single-player match for the menu. Unavailable in replays. |
| `GetAvailableSaveFiles()` | `string[]` | Read file names from the game's load list. |
| `DispatchLoadGame(saveGameFileName)` | `boolean` | Outside a match, pass an exact listed file name without a path. `.aoe2record` loads a replay. |
| `GetCurrentGameOptions()` | `GameOptions` or `nil` | Read the current or next setup. |

Multiplayer blocks start, restart, quit and load. A running match or missing setup blocks a new start. Wait for any pending start or quit to finish before requesting another.

For a failed start or quit, check `[SESSION_START]` or `[SESSION_QUIT]` in the log. CONTROL retries a stalled quit after 5 seconds and gives up on either operation after 30 seconds.

## Working with `GameOptions`

Check `GetCurrentGameOptions()` for `nil`, [set the options](game-options.md), then call `DispatchStartGame()`. **Player 1 uses setup index 0.**

## Random map control

Use `SetRandomMapSource()` and `SetRandomMapSeed()` on [GameOptions](game-options.md#random-map-seed-and-source) before launch. The `GetEffective…` calls tell you what actually loaded. They return `nil` outside a running match.

| Function | Returns | Description |
|----------|---------|-------------|
| `GetRandomMapControlCapabilities()` | `table` | Returns which random-map features work on this game build. |
| `GetRandomMapStartStatus()` | `table` | Returns whether a new match can start now, and why not. |
| `RefreshRandomMapSources()` | `number` or `nil` | Makes the game reload its list of random maps. Returns the new catalog generation. |
| `GetAvailableRandomMapSources()` | `RandomMapSource[]` | Returns the random maps in the current list. |
| `GetEffectiveRandomMapSeed()` | `number` or `nil` | Returns the map seed of the running match. |
| `GetEffectiveRandomMapSource()` | `RandomMapSource` or `nil` | Returns the random map of the running match. |

Refresh in the menu or on a single-player end screen. A replay, multiplayer game, running match, pending start or quit, or unreadable list gives `nil`. Check `[RMS_CONTROL]` in the log.

**After every refresh**, call `GetAvailableRandomMapSources()` again. Each list has a new version (`CatalogGeneration`). Earlier entries no longer work.

### Capabilities

`GetRandomMapControlCapabilities()` reports support for this build. A false flag affects only that feature.

| Field | Meaning |
|-------|---------|
| `apiVersion` | `1`. |
| `capabilityRevision` | `2`. |
| `freshStart` | `DispatchStartGame()` can start a new match from an end screen. |
| `requestedSeed` | `GameOptions` seed methods work. |
| `effectiveSeed` | `GetEffectiveRandomMapSeed()` works. |
| `sourceCatalog` | `GetAvailableRandomMapSources()` works. |
| `refresh` | `RefreshRandomMapSources()` works. |
| `selection` | `SetRandomMapSource()` works. |
| `effectiveSource` | `GetEffectiveRandomMapSource()` works. |
| `sourceIdentity`, `authoredSourceHash` | Same as `sourceCatalog`. |
| `explicitQuitThenStart` | Same as `freshStart`. |
| `structuredStartStatus` | Always `true`. |
| `directPath`, `inlineSource`, `atomicFreshStart` | Always `false`. Lua cannot load a map script from an arbitrary path or from a string. |

### Start status

Check `GetRandomMapStartStatus().canStart` before starting a new match.

| Field | Type | Meaning |
|-------|------|---------|
| `canStart` | `boolean` | `true` when `DispatchStartGame()` can start a new match now. |
| `code` | `string` | `"ready"`, or the reason a match cannot start. |
| `optionsAvailable` | `boolean` | `GetCurrentGameOptions()` has a setup. |
| `sessionActive` | `boolean` | A single-player match is running. |
| `multiplayer` | `boolean` | The game is in multiplayer. |
| `replay` | `boolean` | A replay is loaded. |
| `lifecycleTransitionPending` | `boolean` | A start or quit is still in progress. After `DispatchQuitGame()` it stays `true` until the main menu shows. |
| `cleanStartContract` | `string` | Always `"explicit-quit-then-start"`. |
| `capabilityRevision` | `number` | `2`. |

| `code` | What to do |
|---|---|
| `ready` | Start the match. |
| `explicit_clean_end_required` | Call `DispatchQuitGame()` first. |
| `lifecycle_transition_pending`, `rms_session_safety_unknown`, `rms_session_safety_changing` | Check again later. |
| `game_options_unavailable` | Wait for a setup. |
| `multiplayer_not_supported`, `replay_not_supported` | Return to single-player setup. |
| `fresh_start_capability_unavailable` | Check [capabilities](#capabilities). |

### `RandomMapSource`

Each map has read-only properties. `source.DisplayName` and `source:GetDisplayName()` return the same value.

| Property | Type | Meaning |
|----------|------|---------|
| `DisplayName` | `string` | The map's name. For a local mod file, the file name without `.rms`. |
| `NativeMapId` | `number` | The game's map id. |
| `SourceKind` | `string` | `"game-catalog"` for maps in the game's list, `"local-mod"` for `.rms` files in a local mod. |
| `ModIdentity` | `string` or `nil` | The local mod's folder name in lower case, for local mod maps. |
| `ResolvedPath` | `string` or `nil` | The full path of the `.rms` file, when known. |
| `SourceIdentity` | `string` | An id that stays the same for the same map across refreshes. |
| `AuthoredSourceSha256` | `string` or `nil` | The SHA-256 hash of a local mod's `.rms` file, up to 16 MiB. |
| `CatalogGeneration` | `number` | The catalog generation this value belongs to. |

Save local `.rms` files under the folder below, then refresh the list. CONTROL reads the files in place.

```text
%USERPROFILE%\Games\Age of Empires 2 DE\<profile id>\mods\local\<mod name>\resources\_common\random-map-scripts\
```

[AoE2RMSIDE](aoe2rmside/index.md) uses a separate connection.

## Example — Configure and start a match

Run each example separately from the main menu. This one sets Player 1's civilization and restarts the match each time it ends.

```lua
function Load()
    local options = GetCurrentGameOptions()
    if not options then
        return
    end

    if options:SetPlayerCivilization(0, OptionsCivilization.KOREANS) then
        DispatchStartGame()
    end
end

function End()
    DispatchRestartGame()
end
```

## Example — Start a local mod map with a fixed seed

Replace `MyMap` with the script's file name without `.rms`.

```lua
function Load()
    local options = GetCurrentGameOptions()
    local caps = GetRandomMapControlCapabilities()
    if not options or not caps or not caps.selection or not caps.requestedSeed then
        return
    end

    if not RefreshRandomMapSources() then return end
    for _, source in ipairs(GetAvailableRandomMapSources()) do
        if source.SourceKind == "local-mod" and source.DisplayName == "MyMap" then
            if options:SetRandomMapSource(source) and options:SetRandomMapSeed(12345) then
                DispatchStartGame()
            end
            return
        end
    end
    Log("MyMap was not found")
end

function Init()
    local seed = GetEffectiveRandomMapSeed()
    if seed then
        Log("Map seed: " .. seed)
    end
end
```

## Example — Load the first replay

```lua
function Load()
    for _, name in ipairs(GetAvailableSaveFiles()) do
        if name:match("%.aoe2record$") then
            DispatchLoadGame(name)
            return
        end
    end
end
```

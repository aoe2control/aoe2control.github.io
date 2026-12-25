# Limits

This page lists the limits and restrictions that apply to modules.

## Callback Time Limit

A callback, including the entry file's top-level code, may run for at most 1 second. After that CONTROL stops it with the Lua error `callback ran longer than the 1000 ms limit`. Time spent inside a single CONTROL function call is not interrupted.

While a callback runs on the game's thread, the game waits for it. Keep `Update()` and `Render()` short.

When `Update()` or `Render()` ends with an error, this one included, CONTROL stops calling it for the rest of the match. It runs again when the next match starts, or after a reload.

### Spreading work over updates

Handle part of a long list in each `Update()` and continue where the previous call stopped. `GetClockMs()` measures how long the current call has run. Keep ids, not `Object` values, between calls (see [Keeping references](facts.md#keeping-references)).

```lua
local ids = {}
local nextIndex = 1

local function HandleObject(object)
    -- your per-object work
end

function Update()
    if nextIndex > #ids then
        ids = GetObjectStates(GetAssignedPlayer():GetPlayerObjects()).id
        nextIndex = 1
    end
    local started = GetClockMs()
    while nextIndex <= #ids and GetClockMs() - started < 100 do
        local object = GetObjectById(ids[nextIndex])
        if object then
            HandleObject(object)
        end
        nextIndex = nextIndex + 1
    end
end
```

### Catching the time-limit error

`pcall` catches the time-limit error like any other Lua error, so the callback is not stopped. The time is still used up: CONTROL checks it every 10,000 Lua instructions and raises the error again at the next check. After a caught time-limit error, return from the callback in a few statements.

```lua
local lastError = nil

local function PlanArmy()
    -- your long-running work
end

function Update()
    local ok, err = pcall(PlanArmy)
    if not ok then
        lastError = err -- for example, plan less in the next Update
        return
    end
end
```

## Module Depth

- **Module discovery:** entry files in `modules\` and up to three folders below it. See [Module System](module-system.md#discovery-rules).
- **require:** names with up to four dot-separated parts, such as `require("ai.economy.farms.mill")`. A fifth part makes `require` log an error and return `nil`. See [require Behavior](module-system.md#require-behavior).

## Multiplayer

- In a multiplayer match, modules run only when the match has cheats enabled. Without cheats, CONTROL treats the match as not running: `Init()`, `Update()` and `Render()` are not called.
- If CONTROL cannot tell whether a match is multiplayer, it treats it as multiplayer.
- The [Agent Bridge](agent-bridge.md) is not available in multiplayer, even with cheats enabled.

## Performance

- `Render()` runs every frame. Do expensive work in `Update()` and keep `Render()` to drawing.
- `GetClockMs()` and `GetModuleTelemetry()` measure a module's own cost. The **Module Telemetry** view in the DEBUG menu shows every module and CONTROL's share of the frame. See [Interface Options](interface-options.md#debug-submenu).
- In **Tournament Mode**, the part of an `Update()` call above 20 ms is added to the next update interval.

## Sandbox

Modules have the Lua 5.4 `base`, `string`, `table` and `math` libraries. `io`, `os`, `debug`, `coroutine`, `utf8` and `package` are not available.

These base functions are removed:

- `load`
- `loadfile`
- `dofile`
- `module`
- `collectgarbage`

`require` is CONTROL's own version; see [Module System](module-system.md#require-behavior). Use `Log()` for output; `print()` does not write to the log window.

## Game API Timing

Most game functions need a running match. Called outside one, for example in `Load()` in the main menu, they log an error and return `nil` or a default value:

> Lua error: Game API function called before the game started. Move this logic to Init(), Update() or End().

Game commands belong in `Update()`. See [Commands outside Update](lifecycle.md#commands-outside-update).

## Drawing

Draw functions (`Render*`) and [overlay input](render-api.md#overlay-input) functions (`Input.Button` and `Input.CaptureKey`) work only inside `Render()`. Called from another callback, they raise an error.

## Tournament Mode

With **Tournament Mode** on:

- Game commands outside `Update()` are refused.
- The functions below do nothing and return `nil`, `false` or an empty value. CONTROL logs `Tournament Mode blocked ...` once per function and module load.

| Group | Functions |
|-------|-----------|
| Engine | `Log`, `SendChatMessage`, `SetCameraPosition`, `SetEngineUIVisibility`, `UnloadEngine`, `AssignAndLoadModule` |
| Menu and session | `DispatchStartGame`, `DispatchRestartGame`, `DispatchResignGame`, `DispatchQuitGame`, `DispatchLoadGame`, `GetAvailableSaveFiles`, `IsGamePaused`, `IsMenuOpen` |
| Random maps | `GetRandomMapControlCapabilities`, `GetRandomMapStartStatus`, `RefreshRandomMapSources`, `GetAvailableRandomMapSources`, `GetEffectiveRandomMapSeed`, `GetEffectiveRandomMapSource` |
| Replays and speed | `SetGamePaused`, `SetReplaySpeed`, `GetCurrentReplayFileName`, `SetGameSpeedMultiplier` |
| Rendering and input | All `Render*` draw functions, `Input.Button`, `Input.CaptureKey`, `GetScreenSize`, `IsOnScreen`, `IsWorldPosOnScreen`, `WorldToScreen`, `WorldToMinimap`, `GetZoom`, `GetCameraPosition` |
| Game options | Every `GameOptions` method except `SetAssignedPlayerCivilization` |

## Multithreading

With **Multithreading** on, each module runs on its own thread and reads a copy of the game state taken just before each of its callbacks. Game commands are queued and carried out on the game's thread.

- `Render()` is not called.
- These functions do nothing and return `nil`, `false` or an empty value, and CONTROL logs `Multithreading blocked ...` once per function and module load: `DispatchStartGame`, `DispatchRestartGame`, `DispatchResignGame`, `DispatchQuitGame`, `DispatchLoadGame`, `RefreshRandomMapSources`, `SetGamePaused`, `SetReplaySpeed`, `SetGameSpeedMultiplier`, `IPC.WaitForMessage`, `GetScreenSize`, `IsOnScreen`, `IsWorldPosOnScreen`, `WorldToScreen`, `WorldToMinimap`, `GetZoom`, `GetCameraPosition`.
- `ResourceTracker`, `VillagerOccupation` and `ConstructionPlacement` read the live game. Their `Update()` raises an error.

### Game-state copy

With **Multithreading** on, and while the [Agent Bridge](agent-bridge.md) is on for any player, modules read a copy of the game state instead of the live game. CONTROL takes the copy just before a callback runs, and every frame while the module has a `Render()` function. These functions then behave differently:

- `GetFact`, `Player:GetFact`, `Object:GetAttribute` and `Object:GetObjectData` return `nil` for values the copy does not hold.
- `GetObjectTypeData` returns `nil` for every field except `ObjectData.TRAIN_SITE` and `ObjectData.CLASS`.
- `GetObjectTypeAttribute` and `Object:GetAttribute` return `nil` for every attribute except `RADIUS_X`, `RADIUS_Y` and the [combat values](#combat-values-in-the-copy). `Object:GetAttribute` also returns `HITPOINTS`.
- `CheckPlacement()`, `CanPlaceObject()` and `MapTile:IsBuildable()` return `nil`.
- `GetMapTile` returns `nil` for a tile the assigned player has not explored, unless **Modules See
  Everything** is on.
- `CalculatePath` and `Object:CalculatePath` search the copied tiles instead of asking the game's
  pathfinder. The path moves between whole tiles that are explored and that `MapTile:IsWalkable()`
  reports as walkable, and is empty when the start or the target tile is not one of them.
- `GetObjectsInArea` compares the object's exact position, not its tile.
- Garrisoned units are in the copy, at the position of the object they are in. For them
  `GetGarrisonObject()` returns that object, and only identity, class, type, owner, position and
  `IsAlive()` hold values; other methods return `0`, `false` or an empty string.

#### Combat values in the copy

The copy holds these `ObjectAttribute` values, with the owner's upgrades: `SHOWN_ATTACK`,
`SHOWN_MELEE_ARMOR`, `WEAPON_RANGE`, `MINIMUM_WEAPON_RANGE`, `SPEED_OF_ATTACK`, `HIT_CHANCE`,
`SPEED`, `LINE_OF_SIGHT`, and `WEAPON` and `ARMOR` per class. `WEAPON` and `ARMOR` return `nil` for
a class the type has no value for.

- `GetObjectTypeAttribute` has them for the types the assigned player has, has queued or can make now.
- `Object:GetAttribute` has them for the player's own objects of those types, and for other
  players' objects the player can see.

## IPC

| Limit | Value |
|-------|-------|
| Pipe name | 1 to 200 characters, no `\` or `/`, must not start with `AoE2Control` |
| Outbound message (`IPC.Send`) | 1 MiB |
| Messages waiting for one client | 1024 messages or 8 MiB |
| Inbound message | 1 MiB |
| Inbound messages waiting for the module | 1024 per module slot |
| Clients per pipe | 16 |
| Client that stops reading | disconnected after 5 seconds |
| `IPC.WaitForMessage` | waits at most 500 ms |

[IPC API](ipc-api.md#limits) describes what happens when each limit is reached.

## Agent Bridge

| Limit | Value |
|-------|-------|
| Request | 1 MiB |
| Response | 16 MiB |
| Programs per player | 1 session; it ends 30 seconds after its last request |
| Actions per `act` request | 32 |
| Actions of one player waiting in the queue | 64 |
| Actors per action | 256 |
| Positions per placement query | 64 |
| Chat message | 200 characters |
| `act` response | waits at most 5 seconds for the game to run the actions |
| Connect, read, write | 5 seconds each |

[Agent Bridge](agent-bridge.md) describes what happens when each limit is reached.

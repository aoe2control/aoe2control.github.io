# Limits

If a function fails, check **DEBUG → Show Log**, the [callback](lifecycle.md) and which modes are on.

## Callback time limit

Each callback and the entry file's top-level code have **1 second**. CONTROL raises `callback ran longer than the 1000 ms limit` when time runs out. It finishes any single CONTROL function already running before checking again.

An uncaught error stops that `Update()` or `Render()` until reload or the next match.

### Spreading work over updates

Save [IDs between calls](facts.md#keeping-references). This loop stops after roughly 5 ms of processing and resumes on the next update.

```lua
local ids = {}
local nextIndex = 1

local function HandleObject(object)
    -- your per-object work
end

function Update()
    if nextIndex > #ids then
        local player = GetAssignedPlayer()
        if not player then return end
        ids = GetObjectStates(player:GetPlayerObjects()).id
        nextIndex = 1
    end
    local started = GetClockMs()
    while nextIndex <= #ids and GetClockMs() - started < 5 do
        local object = GetObjectById(ids[nextIndex])
        if object then
            HandleObject(object)
        end
        nextIndex = nextIndex + 1
    end
end
```

### Catching the time-limit error

Return immediately if `pcall` catches a timeout. It doesn't reset the timer. CONTROL checks every 10,000 Lua instructions and can raise the error again.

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

## Module depth

CONTROL looks [three folders deep](module-system.md#discovery-rules). [`require`](module-system.md#require-behavior) allows four dot-separated parts.

## Multiplayer

Modules require cheats in multiplayer. If CONTROL can't identify the mode, it assumes multiplayer. Without cheats it skips `Init()`, `Update()` and `Render()`. The [Agent Bridge](agent-bridge.md) is unavailable in all multiplayer games.

## Performance

Keep frame-by-frame work small. Measure elapsed time with `GetClockMs()` or inspect [Module Telemetry](interface-options.md#debug-submenu). Move expensive scans into `Update()`.

## Sandbox

Modules can use Lua 5.4's `base`, `string`, `table` and `math` libraries.

- Unavailable libraries include `io`, `os`, `debug`, `coroutine`, `utf8` and `package`.
- Removed functions include `load`, `loadfile`, `dofile`, `module` and `collectgarbage`.
- Use [CONTROL's `require`](module-system.md#require-behavior) to load files. Use `Log()` to write to the log window.

## Game API timing

Wait for `Init()` to read match data. Most game queries in the main menu return `nil` or a default and log an error. [Give orders in `Update()`](lifecycle.md#commands-outside-update).

## Drawing

`Render*`, `Input.Button` and `Input.CaptureKey` raise errors outside [`Render()`](render-api.md).

## Tournament Mode

Orders require `Update()`. Each millisecond beyond 20 ms in `Update()` delays the next update by the same amount. Blocked calls log once per function per module load and return `nil`, `false` or an empty value.

| Group | Functions |
|-------|-----------|
| Engine | `Log`, `SendChatMessage`, `SetCameraPosition`, `SetEngineUIVisibility`, `UnloadEngine`, `AssignAndLoadModule` |
| Menu and session | `DispatchStartGame`, `DispatchRestartGame`, `DispatchResignGame`, `DispatchQuitGame`, `DispatchLoadGame`, `GetAvailableSaveFiles`, `IsGamePaused`, `IsMenuOpen` |
| Random maps | `GetRandomMapControlCapabilities`, `GetRandomMapStartStatus`, `RefreshRandomMapSources`, `GetAvailableRandomMapSources`, `GetEffectiveRandomMapSeed`, `GetEffectiveRandomMapSource` |
| Replays and speed | `SetGamePaused`, `SetReplaySpeed`, `GetCurrentReplayFileName`, `SetGameSpeedMultiplier` |
| Rendering and input | All `Render*` draw functions, `Input.Button`, `Input.CaptureKey`, `GetScreenSize`, `IsOnScreen`, `IsWorldPosOnScreen`, `WorldToScreen`, `WorldToMinimap`, `GetZoom`, `GetCameraPosition` |
| Game options | Every `GameOptions` method except `SetAssignedPlayerCivilization` |

## Multithreading

Each module runs on a separate thread. CONTROL skips `Render()`. The game runs [queued orders](commands.md#with-multithreading-or-the-agent-bridge) on its own thread.

| Blocked calls | Functions |
|---|---|
| Session | `DispatchStartGame`, `DispatchRestartGame`, `DispatchResignGame`, `DispatchQuitGame`, `DispatchLoadGame`, `RefreshRandomMapSources` |
| Speed and IPC | `SetGamePaused`, `SetReplaySpeed`, `SetGameSpeedMultiplier`, `IPC.WaitForMessage` |
| Drawing queries | `GetScreenSize`, `IsOnScreen`, `IsWorldPosOnScreen`, `WorldToScreen`, `WorldToMinimap`, `GetZoom`, `GetCameraPosition` |

Blocked calls return empty or default values and log once per function per load.

The `Update()` methods of `ResourceTracker`, `VillagerOccupation` and `ConstructionPlacement` require live data. They raise an error with Multithreading on.

### Game-state copy

**Either Multithreading or an active Agent Bridge for any player** makes modules read a copy of the game state. CONTROL refreshes it before callbacks and every frame for modules with `Render()`.

| What changes | Result |
|---|---|
| `GetFact`, `Player:GetFact`, `Object:GetObjectData` | Missing data gives `nil`. |
| `GetObjectTypeData` | Only `TRAIN_SITE` and `CLASS` are available. |
| `GetObjectTypeAttribute`, `Object:GetAttribute` | Only `RADIUS_X`, `RADIUS_Y` and [combat values](#combat-values-in-the-copy). Objects also have `HITPOINTS`. |
| `CheckPlacement`, `CanPlaceObject`, `MapTile:IsBuildable` | Return `nil`. |
| `GetMapTile` | Unexplored tiles give `nil` unless **Modules See Everything** is on. |
| `CalculatePath`, `Object:CalculatePath` | Follow explored walkable tiles. Both endpoints must qualify or the path is empty. |
| `GetObjectsInArea` | Checks exact positions. Results can include foundations and dead objects. |
| Garrisoned units | Use the host's position. `GetGarrisonObject()` identifies the host. Only identity, class, type, owner, position and `IsAlive()` carry data. Other reads give default values. |

#### Combat values in the copy

These `ObjectAttribute` values include the owner's upgrades.

| Group | Available values |
|---|---|
| Attack and defense | `SHOWN_ATTACK`, `SHOWN_MELEE_ARMOR`, `SPEED_OF_ATTACK`, `HIT_CHANCE` |
| Range and movement | `WEAPON_RANGE`, `MINIMUM_WEAPON_RANGE`, `LINE_OF_SIGHT`, `SPEED` |
| By damage class | `WEAPON` and `ARMOR`. Missing classes give `nil`. |

`GetObjectTypeAttribute` covers types you own, have queued or can make. `Object:GetAttribute` covers your objects of those types and other players' visible objects.

## IPC

See [pipe limits and overflow behavior](ipc-api.md#limits).

## Agent Bridge

| Limit | Value |
|-------|-------|
| Request | 1 MiB |
| Response | 16 MiB |
| Programs per player | 1 session. Expires after 30 seconds of inactivity. |
| Actions per `act` request | 32 |
| Pending actions per player | 64 |
| Actors per action | 256 |
| Positions per placement query | 64 |
| Chat message | 200 characters |
| `act` response | waits at most 5 seconds for the game to run the actions |
| Connect, read, write | 5 seconds each |

[Agent Bridge](agent-bridge.md) describes what happens when each limit is reached.

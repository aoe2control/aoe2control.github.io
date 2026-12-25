---
description: Reference for AoE2Control engine functions, menu and replay controls, and in-match command functions in Lua.
---

# Game commands

Call orders from `Update()`. To [start a match or load a save](session-control.md), use the session controls.

## Command rules

- Give orders during a running match. Replays and end screens block gameplay orders.
- **Sequential Actions** allows one command per `Update()` by default. Later commands return `false` or do nothing. [Change it or turn off camera tracking](interface-options.md#modules-submenu).
- Pass a list like `{ scout1, scout2 }` with no gaps. Invalid lists raise an error. CONTROL skips units and buildings owned by other players. If none remain, the order fails.
- `true` normally means the game received the order. `false` means it didn't. For functions marked `nil`, check the game state on a later update.

### With Multithreading or the Agent Bridge

With **either** enabled, `true` means **queued**. The game checks the order again on its next frame or after a pause. A player can run out of resources in between.

| Log entry | What happened |
|---|---|
| `<Call> was not sent: <reason>` | CONTROL refused the call immediately. Check ownership, visibility and the command limit. |
| `[MODULE_COMMAND_REJECTION]` | A queued order failed later. Check `command` and `reason`. Each pair is logged once per module load. |

### Blocked functions

Outside `Update()`, gameplay orders normally trigger a warning. Tournament Mode refuses them. A blocked call logs once per load and gives an empty result, `false` or `nil`. [Full restrictions](limits.md#tournament-mode).

| Functions | Multithreading | Tournament Mode |
|-----------|----------------|-----------------|
| `GetAssignedPlayerId`, `GetCurrentGameOptions` | allowed | allowed |
| `Log`, `SetEngineUIVisibility`, `UnloadEngine`, `AssignAndLoadModule` | allowed | blocked |
| `IsGamePaused`, `IsMenuOpen`, `GetAvailableSaveFiles`, `GetCurrentReplayFileName` | allowed | blocked |
| `SetCameraPosition`, `SendChatMessage` | allowed (queued) | blocked |
| `Dispatch*`, `SetGamePaused`, `SetReplaySpeed`, `SetGameSpeedMultiplier` | blocked | blocked |
| Game commands | queued | `Update()` only |

## Engine

These functions work even in the main menu.

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `Log` | `(message)` | `nil` | Write `[MODULE] <message>` to the log. |
| `SetEngineUIVisibility` | `(visible)` | `nil` | Show or hide the CONTROL menu. |
| `UnloadEngine` | `()` | `nil` | Unload CONTROL. Waits up to 30 seconds for a start or quit to finish. |
| `GetAssignedPlayerId` | `()` | `number` | Assigned player number (1–8), available in `Load()`. |
| `AssignAndLoadModule` | `(playerId, moduleName)` | `boolean` | Assign or reload a module after this callback. |

Use `AssignAndLoadModule(2, "my_bot")` without a file extension. Invalid names or player numbers return `false`. A valid request returns `true`, even if the file is missing and the assignment is later ignored.

## Menu / UI

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `IsGamePaused` | `()` | `boolean` | Returns whether the match or replay is paused. |
| `IsMenuOpen` | `()` | `boolean` | Returns whether the game's in-match menu is open. |
| `DispatchStartGame` | `()` | `boolean` | Starts a single-player match with the current setup. |
| `DispatchRestartGame` | `()` | `boolean` | Restarts the current single-player match or replay. |
| `DispatchResignGame` | `()` | `boolean` | Resigns the current match. |
| `DispatchQuitGame` | `()` | `boolean` | Leaves the current single-player match and returns to the menu. |
| `DispatchLoadGame` | `(saveGameFileName)` | `boolean` | Loads a save or replay by file name. |
| `GetAvailableSaveFiles` | `()` | `string[]` | Returns the file names in the game's load list. |
| `GetCurrentGameOptions` | `()` | `GameOptions` or `nil` | Returns the match setup. See [GameOptions](game-options.md). |

`IsGamePaused()` and `IsMenuOpen()` return `false` and log an error outside matches, replays and end screens. See [session control](session-control.md) for when each `Dispatch*` call works.

## Pause, speed and replays

| Function | Signature | Returns | Effect |
|---|---|---|---|
| `SetGamePaused` | `(paused)` | `nil` | Pause (`true`) or resume (`false`). |
| `SetGameSpeedMultiplier` | `(multiplier)` | `boolean` | Set speed for this and later matches and replays. Returns `true` when allowed. Pass `0` or less to restore normal speed. |
| `SetReplaySpeed` | `(speed)` | `nil` | Use `ReplaySpeed.SLOW`, `NORMAL`, `FAST` or `FASTEST` during replay playback. |
| `GetCurrentReplayFileName` | `()` | `string` | Current replay file name, otherwise `""`. |

Only `SetGameSpeedMultiplier` works in the main menu.

## Commands

Each row shows one valid call. `queue?` is optional. Pass `true` to add an order after existing orders, like Shift-click.

### Training, building and research

| Function | Signature | Returns | Effect |
|---|---|---|---|
| `TrainUnit` | `(unitId)` | `boolean` | Keep one unit of this type in production. |
| `TrainUnit` | `(unitId, amount)` | `boolean` | Top up production to `amount`. |
| `TrainUnit` | `(trainSources, unitId)` | `boolean` | Limit training to the listed `UnitObjectType` building types. |
| `TrainUnit` | `(trainSources, unitId, amount)` | `boolean` | Top up to `amount` using those building types. |
| `UnitsBuildStructure` | `(builders, structureId, position)` | `boolean` | Build at a `Vector3` position. Check [placement](facts.md) first. |
| `ResearchTechnology` | `(technology)` | `boolean` | Research an available `Technology`. |
| `DeleteUnit` | `(unit)` | `nil` | Delete one unit. |
| `DestroyBuilding` | `(building)` | `nil` | Delete one building. |
| `SetGatherPoint` | `(buildings, targetPosition)` | `nil` | Set a `Vector3` gather point. |

`TrainUnit` counts units already in production. If two are training and you request three, it adds one. It uses the eligible building type you own most of. It returns `false` if the target is met, no building qualifies or you lack resources.

`UnitsBuildStructure` checks affordability. Use `CheckPlacement` for the site. Research also requires an available technology and enough resources.

### Movement and combat

| Function | Signature | Returns | Effect |
|---|---|---|---|
| `UnitsTargetObject` | `(units, target, queue?)` | `boolean` | Attack, gather, repair or otherwise interact with the target. |
| `UnitsMove` | `(units, position, queue?)` | `boolean` | Move to a `Vector3` position. |
| `EnableScouting` | `()` | `boolean` | Send eligible idle scouts to explore. |
| `SetUnitStanceAutoScout` | `(units)` | `nil` | Enable auto-scouting for these units. |
| `SetUnitStancePatrol` | `(units, targetPosition)` | `nil` | Patrol to a `Vector3` position. |
| `SetUnitStanceGuard` | `(units, targetObject)` | `nil` | Guard the target and stay near it. |
| `SetUnitStanceFollow` | `(units, targetObject)` | `nil` | Follow the target. Villagers may stop when it moves. |
| `SetUnitStanceAttackMove` | `(units, targetPosition)` | `nil` | Attack-move to a `Vector3` position. |
| `SetUnitCombatStance` | `(units, stance)` | `nil` | Choose `AGGRESSIVE`, `DEFENSIVE`, `NO_ATTACK` or `STAND_GROUND` from `UnitCombatStance`. |
| `SetFormation` | `(units, formation)` | `nil` | Choose `LINE`, `BOX`, `STAGGERED` or `FLANK` from `Formation`. Applies on the next group move. `ObjectData.FORMATION_ID` won't report it. |

`EnableScouting` looks for idle Scout Cavalry, Camel Scouts and Eagle Scouts that aren't already scouting. It returns `false` if none qualify.

### Shelter and work

| Function | Signature | Returns | Effect |
|---|---|---|---|
| `RingTownBell` | `(building, isCallingIn)` | `nil` | `true` calls villagers in. `false` sends them out. |
| `SendBackToWork` | `(building)` | `nil` | Return villagers in this building to work. |
| `SendAllBackToWork` | `(building)` | `nil` | Return villagers in all buildings to work. Pass any building you own. |
| `SetUnitStanceGarrison` | `(units, targetObject)` | `nil` | Enter the target. |
| `SetUnitStanceUngarrison` | `(sourceObjects, unit)` | `nil` | Release one unit from the listed buildings. |
| `SetUnitStanceSeekShelter` | `(units)` | `nil` | Seek shelter. |

### Farms and fish traps

| Function | Signature | Returns | Effect |
|---|---|---|---|
| `QueueFarmReseeds` | `(amount)` | `boolean` | Queue 1–40 farms (or pastures). Pay now and replant on expiry. |
| `CancelFarmReseeds` | `(amount)` | `boolean` | Cancel up to `amount` (1–40) and refund the cost. |
| `SetAutoFarmReseed` | `(enabled)` | `boolean` | Reseed on expiry when affordable. The game's option can enable this at match start. |
| `QueueFishTrapRebuilds` | `(amount)` | `boolean` | Prepay for 1–40 fish trap rebuilds. |
| `CancelFishTrapRebuilds` | `(amount)` | `boolean` | Cancel up to `amount` (1–40) and refund the cost. |
| `SetAutoFishTrapRebuild` | `(enabled)` | `boolean` | Toggle automatic rebuilding. |

Each queue holds 40. The game adds as many as you can afford. Adding fails if the type is unavailable, the queue is full or you can't pay for one. Read `Player:GetFarmReseedQueue()` and `Player:GetFishTrapRebuildQueue()`. Repeating an automatic setting that's already active or pending sends nothing.

### Camera and chat

| Function | Signature | Returns | Effect |
|---|---|---|---|
| `SetCameraPosition` | `(position)` | `nil` | Center on a `Vector2` world position. |
| `SendChatMessage` | `(message)` | `nil` | Send chat in the assigned player's color. |

These work in any callback, including replays and end screens, unless Tournament Mode blocks them. Neither counts toward **Sequential Actions**.

## AI goals

Use goals to share numbers with a computer player's running AI script (`.per`). Turn **Suppress Native AI** off. Human players, replays and multiplayer reject writes.

| Function | Signature | Returns | Effect |
|---|---|---|---|
| `SetGoal` | `(goalId, value)` | `boolean` | Write one [AI goal](#ai-goals). |
| `SetGoals` | `(firstGoalId, values)` | `boolean` | Write consecutive goals starting at `firstGoalId`. |

- Goal IDs run from 1 to 16384. Invalid IDs return `false`. Values must be integers from −2147483648 to 2147483647 or Lua raises an error.
- Read with `Player:GetGoal()` or `Player:GetGoals()`. The script sees all changes from a single `SetGoals` together on its next pass.
- Writes are local, absent from recordings and exempt from **Sequential Actions**. [Queued calls](#with-multithreading-or-the-agent-bridge) run the checks later.

Set goal 200 until the AI script replies with 1 in goal 201.

```lua
function Update()
    local player = GetAssignedPlayer()
    if not player then return end
    if player:GetGoal(201) ~= 1 then
        SetGoal(200, 1)
    end
end
```

```lisp
(defrule (goal 200 1) => (set-goal 201 1))
```

## Examples

**Skip drawing while paused or in the game menu**

```lua
function Render()
    if IsMenuOpen() or IsGamePaused() then
        return
    end

    RenderText("Live gameplay", Vector2(30, 30), 18.0, Color(255, 255, 255), false, true)
end
```

**Play a replay at maximum speed**

```lua
function Update()
    SetReplaySpeed(ReplaySpeed.FASTEST)
end
```

**Keep one villager in production**

```lua
function Update()
    TrainUnit(UnitObjectType.VILLAGER_MALE)
end
```

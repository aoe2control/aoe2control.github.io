# Game facts

Read game data in `Init()`, `Update()`, `Render()` or `End()`. Before a match, use [`GetAssignedPlayerId()`](commands.md#engine) for the player number. Most other game queries log an error and return an empty or default value outside a match or end screen.

## Reference

`?` marks an optional argument. IDs, counts and enums accept whole values like `10.0`. Fractions like `10.5` raise an error.

### Players and victory

| Function | Signature | Returns | Use |
|---|---|---|---|
| `GetAssignedPlayer` | `()` | `Player` or `nil` | Your module's player, when available. |
| `GetPlayerById` | `(id)` | `Player` or `nil` | `0` is Gaia. Players use IDs 1–8. |
| `GetPlayerCount` | `()` | `number` | Includes Gaia. Iterate from 0 to `GetPlayerCount() - 1`. |
| `IsEnemyPlayer` | `(player)` | `boolean` | Is this player an enemy? |
| `GetVictoryCondition` | `()` | `VictoryCondition` | Current victory rule. |
| `GetVictoryPlayer` | `()` | `Player` or `nil` | Winner after the match ends. |

### Economy and research

| Function | Signature | Returns | Use |
|---|---|---|---|
| `GetFact` | `(fact, parameter?)` | `number` or `nil` | Read a `Fact`. Pass a unit type for `Fact.UNIT_TYPE_COUNT`. Default parameter is `0`. |
| `IsObjectTypeAvailable` | `(unitObjectType)` | `boolean` | Is this type available now? |
| `GetUnitTypeCount` | `(unitId)` | `number` | Count this unit type. |
| `GetAttribute` | `(attribute)` | `number` | Read a `PlayerAttribute` such as `WOOD`. |
| `CanAfford` | `(unitId, isBuilding?)` | `boolean` | Check resources and population space. Pass `true` for buildings to skip population. Check availability separately. |
| `GetTechCost` | `(technology)` | `{ resourceId = ResourceType, amount = number }[]` | Current technology cost. |
| `GetObjectCost` | `(unitObjectType, costMultiplier?)` | `{ resourceId = ResourceType, amount = number }[]` | Current unit or building cost times `costMultiplier` (default `1`). |
| `CanResearch` | `(technology)` | `boolean` | Is the technology available and affordable? |
| `IsTechnologyResearched` | `(technology)` | `boolean` | Has research finished? |
| `GetObjectTypeData` | `(objectTypeId, objectData)` | `number` or `nil` | Read `ObjectData` with your technologies and civilization bonuses. |
| `GetObjectTypeAttribute` | `(objectTypeId, objectAttribute, damageType)` | `number` or `nil` | Read `ObjectAttribute`. For `ARMOR` or `WEAPON` pass the damage class, otherwise `0`. |

### Find objects and projectiles

| Function | Signature | Returns | Use |
|---|---|---|---|
| `GetObjectById` | `(id)` | `Object` or `nil` | Look up an ID. Missing or hidden objects give `nil`. |
| `GetObjectsByType` | `(unitType)` | `Object[]` | Match a `UnitObjectType`. |
| `GetObjectsByTypes` | `(unitTypes)` | `Object[]` | Match any listed type. |
| `GetObjectsByClass` | `(unitClass)` | `Object[]` | Match a `UnitClass`. |
| `GetObjectsByClasses` | `(unitClasses)` | `Object[]` | Match any listed class. |
| `GetObjectsInArea` | `(pos1, pos2)` | `Object[]` | Objects on tiles between two `Vector2` corners, edges included. [Game-state copies](#object-lists) use exact positions. |
| `GetObjectsInArea` | `(pos1, pos2, unitClass, owner)` | `Object[]` | Filter by class and owner ID. Pass `nil` to skip either filter. |
| `GetObjectStates` | `(objects)` | `table` | [Read several objects at once](#object-states). |
| `GetObjectChanges` | `()` | `{ created = integer[], destroyed = integer[], damaged = integer[] }` | [Changes since the last call](#object-changes). |
| `GetProjectileById` | `(id)` | `Object` or `nil` | Look up a visible projectile. |
| `GetAllProjectiles` | `()` | `Object[]` | All visible projectiles. |
| `GetProjectilesByType` | `(projectileType)` | `Object[]` | Visible projectiles of a `ProjectileType`. |
| `GetObjectsPtr` | `()` | `number, number` | Packed objects for [external readers](ipc-api.md#snapshot-buffers-for-ipc-ml). |

Global searches include [all owners](#object-lists). To find only your villagers, use `player:GetObjectsByClass(UnitClass.VILLAGER)` on [your player](types.md#player).

### Map and placement

| Function | Signature | Returns | Use |
|---|---|---|---|
| `GetMapWidth` | `()` | `number` | Width in tiles. |
| `GetMapHeight` | `()` | `number` | Height in tiles. |
| `GetMapTile` | `(x, y)` | `MapTile` or `nil` | Tile at integer coordinates. Outside the map gives `nil`. |
| `GetMapTile` | `(position)` | `MapTile` or `nil` | Round `Vector2` coordinates down to the containing tile. |
| `GetAllMapTiles` | `()` | `MapTile[]` | All map tiles. |
| `CheckPlacement` | `(objectTypeId, position)` | `PlacementResult, number?` or `nil` | Check a footprint centered on a `Vector2` or `Vector3`. See [fog rules](#placement-and-paths-in-the-fog). |
| `CanPlaceObject` | `(objectTypeId, position)` | `boolean` or `nil` | `true` for `CAN_PLACE`. Returns `nil` if `CheckPlacement` does. |
| `CalculatePath` | `(startPos, targetPos, collisionRadius?)` | `Vector3[]` | Path between `Vector3` positions. Radius defaults to `0`. Empty if unreachable. |
| `GetMapTilesPtr` | `()` | `number, number` | Packed tiles for [external readers](ipc-api.md#snapshot-buffers-for-ipc-ml). |

### Time and chat

| Function | Signature | Returns | Use |
|---|---|---|---|
| `GetGameTime` | `()` | `number` | Game seconds elapsed. |
| `GetClockMs` | `()` | `number` | Subtract two readings for elapsed milliseconds. |
| `GetModuleTelemetry` | `()` | `table` or `nil` | [Callback timings](#module-telemetry). |
| `GetAllChatMessages` | `()` | `string[]` | Latest 50 lines, oldest first, including game notices. |
| `GetNewChatMessages` | `()` | `string[]` | New lines since this instance's last call. First call reads all available lines. |
| `GetLastChatMessage` | `()` | `string` or `nil` | Newest line, if any. |

## Notes

### Object lists

By default, global searches by type, class or area return living units, completed buildings, resources and dead animals with food. Use `Player:GetFoundations()` for unfinished buildings. Projectiles have `ObjectType.PROJECTILE`.

- Searches respect the assigned player's vision unless **Modules See Everything** is on. Explored animals and resources allow [limited reads in fog](types.md#fog-of-war-and-stale-objects).
- In a [game-state copy](limits.md#game-state-copy), area searches use exact positions and may include dead objects or foundations. Check `IsVisible()` before calling `IsAlive()` or `IsFoundation()`.

### Placement and paths in the fog

With fog enabled, explored trees, mines, cliffs and other known Gaia objects can block a tile. Hidden walls and buildings don't count, even if seen earlier.

- `CheckPlacement` returns `UNEXPLORED` for unexplored ground. `BLOCKED` includes an ID only for a known blocker. Otherwise CONTROL checks known blocked tiles and terrain. `MapTile:IsBuildable()` uses the same visibility rules.
- Unknown types and [copied game data](limits.md#game-state-copy) give `nil` for placement checks.
- `CalculatePath` and `Object:CalculatePath` follow explored, walkable tile centers. With live data and **Modules See Everything** on, they use the game's pathfinder.
- `ConstructionPlacement` ignores unknown buildings and walls. It checks the chosen spot with the same placement rules.

### Keeping references

Keep an ID or position between callbacks. Look up the `Object`, `Player` or `MapTile` again before use. For example, `GetObjectById(id)` may now return `nil`.

### Object states

`GetObjectStates(objects)` returns one array per field. For example, `states.id[i]` and `states.class[i]` describe the same object. The fields are `id`, `unitType`, `class` (`UnitClass`), `playerId`, `x`, `y`, `hitpoints`, `targetId` and `alive`.

- `-1` means no owner or no visible target.
- Match by ID. Missing, hidden and `nil` entries drop out. Other non-object values raise an error.

### Object changes

`GetObjectChanges()` compares your player's objects with this module's previous call. It sorts each list by ID.

| Field | IDs included |
|---|---|
| `created` | New objects. The first call after load includes all objects. |
| `destroyed` | Objects no longer in the list |
| `damaged` | Objects with fewer hitpoints |

If the player is unavailable, you get empty lists. The previous comparison stays intact.

### Module telemetry

`GetModuleTelemetry()` measures your module. Outside callbacks it returns `nil`.

| Field | What it measures |
|---|---|
| `update`, `render` | Lifetime `count` and `totalMs`. Latest 256 calls for `sampleCount`, `averageMs`, `p50Ms` (median), `p95Ms` and `maxMs`. |
| `lateUpdates` | Updates at least one full interval late |
| `skippedIntervals` | Intervals skipped because of that delay |
| `deferredUpdates` | Updates due while a worker was still busy |
| `api` | Enable [API Profiling](interface-options.md#debug-submenu) and reload to see `{ name, count, totalMs }` by function, slowest totals first. Excludes Lua code. Calls through `pcall` can appear as `(unnamed)`. |

### Multithreading

Either **Multithreading** or an active **Agent Bridge** causes [some reads to return `nil`](limits.md#game-state-copy).

## Examples

### Check population, wood and housing

```lua
function Update()
    local assigned = GetAssignedPlayer()
    if not assigned then
        return
    end

    local population = GetFact(Fact.POPULATION, 0)
    local wood = GetAttribute(PlayerAttribute.WOOD)

    if population and population < 60
        and IsObjectTypeAvailable(UnitObjectType.HOUSE_DARK_AGE)
        and CanAfford(UnitObjectType.HOUSE_DARK_AGE, true) then
        Log("Player " .. tostring(assigned:GetId()) .. " has " .. tostring(wood) .. " wood.")
    end
end
```

### Highlight enemy town centers

```lua
function Render()
    for i = 0, GetPlayerCount() - 1 do
        local player = GetPlayerById(i)
        if player and IsEnemyPlayer(player) then
            for _, tc in ipairs(player:GetTownCenters()) do
                RenderObjectBounds(tc, Color(255, 64, 64, 255), 2.0)
            end
        end
    end
end
```

### Inspect a visible tile

```lua
function Update()
    local tile = GetMapTile(40, 40)
    if not tile then
        return
    end

    if tile:GetTileVisibility() == TileVisibility.VISIBLE then
        Log(
            "Tile 40,40 terrain=" .. tostring(tile:GetTerrain())
            .. " elevation=" .. tostring(tile:GetElevation())
            .. " objects=" .. tostring(tile:GetObjectCount())
        )
    end
end
```

### Count waypoints

```lua
function Update()
    local path = CalculatePath(Vector3(20, 20, 0), Vector3(60, 60, 0), 0.5)
    Log("Path waypoint count: " .. tostring(#path))
end
```

### Highlight projectiles

```lua
function Render()
    for _, projectile in ipairs(GetAllProjectiles()) do
        RenderObjectBounds(projectile, Color(255, 160, 64, 255), 1.0)
    end
end
```

### Read the gold cost of Loom

```lua
function Init()
    for _, entry in ipairs(GetTechCost(Technology.LOOM)) do
        if entry.resourceId == ResourceType.GOLD then
            Log("Loom gold cost: " .. tostring(entry.amount))
        end
    end
end
```

### Look up villager stats

```lua
function Init()
    local villagerHp = GetObjectTypeAttribute(UnitObjectType.VILLAGER_MALE, ObjectAttribute.HITPOINTS, 0)
    local villagerTrainTime = GetObjectTypeData(UnitObjectType.VILLAGER_MALE, ObjectData.TRAIN_TIME)

    Log("Villager HP=" .. tostring(villagerHp) .. ", train time=" .. tostring(villagerTrainTime))
end
```

### Count villagers without a target

```lua
function Update()
    local started = GetClockMs()
    local states = GetObjectStates(GetObjectsByClass(UnitClass.VILLAGER))
    local playerId = GetAssignedPlayerId()

    local withoutTarget = 0
    for i = 1, #states.id do
        if states.playerId[i] == playerId and states.targetId[i] == -1 then
            withoutTarget = withoutTarget + 1
        end
    end

    Log(tostring(withoutTarget) .. " villagers without a target, read in "
        .. string.format("%.2f", GetClockMs() - started) .. " ms")
end
```

### Log damage and losses

```lua
function Update()
    local changes = GetObjectChanges()
    for _, id in ipairs(changes.damaged) do
        Log("Object " .. tostring(id) .. " lost hitpoints")
    end
    if #changes.destroyed > 0 then
        Log(tostring(#changes.destroyed) .. " objects are gone")
    end
end
```

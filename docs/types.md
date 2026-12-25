# Types

Jump to [Object](#object), [Player](#player), [MapTile](#maptile), [Color](#color) or [economy helpers](#strategic-component-types). For match setup, see [GameOptions](game-options.md).

Use `:` for methods such as `unit:GetId()`. A trailing `?` marks an optional argument. IDs, counts and enums accept whole numbers like `10` or `10.0`.

## Math types

`Vector3(1, 2, 0)` and `Vector3.new(1, 2, 0)` are equivalent. With no arguments, all components are zero. With one number, all components equal that number.

### Vector2

`Vector2.new(x, y)` has fields `x` and `y`. Multiply by a number on either side or divide by a number on the right. `a:Cross(b)` gives the number `a.x * b.y - a.y * b.x`.

### Vector3

`Vector3.new(x, y, z)` adds `z`. `a:Cross(b)` gives a `Vector3`. You can also write `Vector3.Cross(a, b)`.

### Vector4

`Vector4.new(x, y, z, w)` adds `w`. It has no cross product.

### Shared operations

For two vectors of the same type, `+`, `-`, `*` and `/` work component by component. All three types support `-v` and `==`. `Vector3` and `Vector4` also accept a number on either side of all four arithmetic operators.

| Method | Returns | Result |
|---|---|---|
| `Length()` | `number` | Vector length. |
| `LengthSqr()` | `number` | Squared length. |
| `Normalize()` | `nil` | Changes the vector to length 1. Leaves lengths below `0.00001` alone. |
| `Normalized()` | Same vector type | A copy scaled to length 1. |
| `Dot(other)` | `number` | Dot product. `Vector3.Dot(a, b)` also works. |
| `IsNearlyZero()` | `boolean` | Every component has an absolute value below `0.000001`. |
| `Lerp(target, alpha)` | Same vector type | Linear interpolation from this vector (`0`) to `target` (`1`). |
| `Distance(other)` | `number` | Distance between the two points. |

## Color

**Use one scale throughout.** `Color(255, 255, 255)` and `Color(1.0, 1.0, 1.0)` are white. `Color(1, 1, 1)` is almost black. A single float, including a result like `x / 2`, switches all channels to the 0–1 scale.

```lua
local green = Color(0, 255, 0)
local translucent = Color(0, 255, 0, 128)
local orange = Color("#FF8000")
```

`Color(...)` is short for `Color.new(...)`. Alpha (`a`) controls opacity.

| Constructor | Result |
|-------------|--------|
| `Color.new()` | Transparent black. |
| `Color.new(r, g, b, a?)` with integers | 0–255 per channel. Default alpha 255. |
| `Color.new(r, g, b, a?)` with floats | 0–1 per channel. Default alpha 1. |
| `Color.new(hex)` | `#RRGGBB` or `#RRGGBBAA`, with or without `#`. Invalid strings give opaque white. |

| Method | Returns | Description |
|--------|---------|-------------|
| `Color.Parse(hex)` | `Color` | Same as `Color.new(hex)`. |
| `Color.HSV(h, s, v, a?)` | `Color` | Hue, saturation and value from 0 to 1. Default alpha 1. |

## Game types

### Object

Find a unit, building or resource with [object queries](facts.md#find-objects-and-projectiles), a [Player](#player) or a [MapTile](#maptile).

#### Fog of war and stale objects

Check `object:IsVisible()` before using a stored object. It returns `false` if the object disappeared. Most other methods raise an error when the object disappears or leaves sight. [Store IDs between updates](facts.md#keeping-references).

Unless [Modules See Everything](interface-options.md#perspective-and-visibility) is on, queries show visible objects plus animals and resources on explored tiles. Outside sight, those animals and resources allow only `IsVisible()`, `IsExplored()`, `GetId()`, `GetPosition()`, `GetClass()` and `GetUnitObjectType()`. You can still target them with `UnitsTargetObject(villagers, mine)`.

#### Identity and appearance

| Method | Returns | Description |
|--------|---------|-------------|
| `GetId()` | `number` | Object ID. |
| `GetObjectType()` | `ObjectType` | Category such as building, resource or projectile. |
| `GetUnitObjectType()` | `UnitObjectType` | Type ID. |
| `GetClass()` | `UnitClass` | Class ID. |
| `GetOwningPlayer()` | `Player` | Owner. |
| `GetTypeName()` | `string` | Type name in the game's language, e.g. `Villager`. Empty if missing. |
| `GetName()` | `string` | Current graphic, e.g. `Villager Male (Idle)`. Changes with activity. Empty if missing. |
| `GetGraphicFileName()` | `string` | Current graphic file, e.g. `u_vil_male_villager_idleA_x1`. Empty if missing. |
| `GetSprite()` | `table` or `nil` | Current [graphic and animation details](#sprites), if available. |

#### Visibility and health

| Method | Returns | Description |
|--------|---------|-------------|
| `IsVisible()` | `boolean` | Visible tile or **Modules See Everything**. Safe even if the object is gone. |
| `IsExplored()` | `boolean` | Explored or visible tile. Always safe to call. |
| `IsAlive()` | `boolean` | Finished and alive. False for foundations and dead units. |
| `IsFoundation()` | `boolean` | Unfinished building (`ObjectData.STATUS` is 0). |
| `GetHitpoints()` | `number` | Current hit points. |
| `GetMaxHitpoints()` | `number` | Maximum hit points. |
| `GetAttribute(attribute, damageType?)` | `number` or `nil` | Current `ObjectAttribute`. Default `damageType` is 0. |
| `GetObjectData(objectData)` | `number` or `nil` | Current `ObjectData` field. |

In a [game-state copy](limits.md#game-state-copy), missing fields give `nil`. Available attributes include `HITPOINTS`, `RADIUS_X`, `RADIUS_Y` and [combat values](limits.md#combat-values-in-the-copy).

#### Position and movement

| Method | Returns | Description |
|--------|---------|-------------|
| `GetPosition()` | `Vector3` | World position. |
| `GetCurrentMapTile()` | `MapTile` or `nil` | Tile under the object. |
| `GetGarrisonObject()` | `Object` or `nil` | Host of a garrisoned unit. |
| `GetDirection()` | `Vector3` | Facing direction with `z = 0`. In flight, the projectile's unit vector along the ground. |
| `IsIdle()` | `boolean` | Game marks the unit idle (`ObjectData.IDLING`). |
| `IsMoving()` | `boolean` | Following a path. False for immobile objects. |
| `IsScouting()` | `boolean` | Auto-scouting. |
| `GetPath()` | `Vector3[]` | Waypoints the unit follows. Empty when stationary. |
| `CalculatePath(targetPos)` | `Vector3[]` | Path to a `Vector3` for this object's size. Uses the game's path with **Modules See Everything** or [known terrain and obstacles](facts.md#placement-and-paths-in-the-fog) otherwise. |

#### Targets and projectiles

| Method | Returns | Description |
|--------|---------|-------------|
| `GetTargetPosition()` | `Vector3` | Unit AI target with `z = 0`. Zero vector without unit AI. |
| `GetTargetObject()` | `Object` or `nil` | Object targeted by the unit AI. |
| `GetActionTargetPosition()` | `Vector3` or `nil` | Current action's target, if any. For projectiles, the aim point before the accuracy roll. |
| `GetImpactPosition()` | `Vector3` or `nil` | Fixed flight target after aim correction and accuracy roll. Requires CONTROL 1.2.0 or later. |

`GetImpactPosition()` includes the lead on a moving target and any miss. The point stays fixed in flight (`z = 0`). A hit stops the projectile. A miss can travel up to 2 tiles farther. Units, buildings or higher ground can stop it early. The result is `nil` before launch, for shots without a fixed direction and for other objects.

When CONTROL can't read an action, order or path, the target object and action position are `nil`, the path is empty and `IsMoving()` and `IsScouting()` are false. Static resources and decorations (`ObjectType.RESOURCE_OR_EYE_CANDY` and `ObjectType.ANIMATED_MAP_OBJECT`) also have a zero direction vector.

### Sprites

`Object:GetSprite()` describes the current graphic. The current animation frame is unavailable.

| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Graphic name. Same as `GetName()`. |
| `fileName` | `string` | Graphic file. Same as `GetGraphicFileName()`. |
| `facet` | `number` | Direction starting at 0. Ignore when `facetCount` is 1. |
| `facetCount` | `number` | Number of directions, e.g. 16 for a villager or 1 for a town center. |
| `frameCount` | `number` | Frames per cycle in one direction. |
| `frameDuration` | `number` | Seconds per frame at normal game speed. `0` for graphics without animation. |

### MapTile

Use `GetMapTile`, `GetAllMapTiles`, `Object:GetCurrentMapTile()` or `ConstructionPlacement:GetValidFarmPlacementTile()`.

| Method | Returns | Description |
|--------|---------|-------------|
| `GetPosition()` | `Vector2` | Tile coordinates `(x, y)`. |
| `GetTerrain()` | `Terrain` | Terrain ID or `Terrain.UNKNOWN` if unexplored. |
| `GetElevation()` | `number` | Height or 0 if unexplored. |
| `GetTileVisibility()` | `TileVisibility` | Visibility for the assigned player. |
| `IsBuildable()` | `boolean` or `nil` | Can an outpost fit here? Checks terrain, slope, objects and units. Gives `nil` in a [game-state copy](limits.md#game-state-copy). Use `CheckPlacement` for a specific building. |
| `IsWalkable()` | `boolean` | Can land units stand here? Counts terrain and obstacles like trees and buildings. Ignores units. |
| `IsNavigatable()` | `boolean` | Does the terrain alone allow land movement? False for water. |
| `GetObjectCount()` | `number` | Object count or 0 unless `TileVisibility.VISIBLE`. |
| `GetObjects()` | `Object[]` | Objects on a visible tile. Empty otherwise. |

In live play, all three tile checks give false on unexplored ground. In the [fog](facts.md#placement-and-paths-in-the-fog), only known obstacles count. Units can walk under the edges of a town center. You can't build anywhere on its footprint.

### Player

Use `GetAssignedPlayer()`, `GetPlayerById(id)`, `GetVictoryPlayer()` or `Object:GetOwningPlayer()`.

With **Modules See Everything** off, only the assigned player exposes attributes, facts, counts, costs, research and availability. For others, expect `0`, `false`, an empty list or `ResearchState.NOT_AVAILABLE`. All object lists follow [visibility rules](#fog-of-war-and-stale-objects).

#### Identity and diplomacy

| Method | Returns | Description |
|--------|---------|-------------|
| `GetId()` | `number` | Player ID. |
| `GetPlayerName()` | `string` | Player name. |
| `GetPlayerType()` | `PlayerType` | Player type. |
| `GetColor()` | `Color` | Player color. |
| `GetCivilizationId()` | `number` | Civilization ID or 0 if unknown. |
| `GetCivilizationName()` | `string` | Civilization name or an empty string. |
| `IsAlliedWith(player)` | `boolean` | Allied with another `Player`. |
| `IsEnemyTo(player)` | `boolean` | Enemy of another `Player`. |
| `HasWon()` | `boolean` | Won the finished match or replay. |

#### Camera and selection

| Method | Returns | Description |
|--------|---------|-------------|
| `GetCameraPosition()` | `Vector2` | Camera position. |
| `GetMouseHoveredObject()` | `Object` or `nil` | Object under the cursor. |
| `GetSelectedObject()` | `Object` or `nil` | Last object selected. |
| `GetSelectedObjectCount()` | `number` | Selection size. |

#### Units and buildings

| Method | Returns | Description |
|--------|---------|-------------|
| `GetPlayerObjects()` | `Object[]` | Player's objects. |
| `GetObjectsByTypes(unitTypes)` | `Object[]` | Any type in `unitTypes`. |
| `GetObjectsByMostCommonType(unitTypes)` | `Object[]` | The most numerous type from `unitTypes`. |
| `GetObjectsByClass(unitClass)` | `Object[]` | Objects in a `UnitClass`. |
| `GetObjectsByClassDeadInclusive(unitClass)` | `Object[]` | Also includes dead objects, e.g. dead livestock. |
| `GetFoundations()` | `Object[]` | Unfinished buildings. |
| `GetTownCenters()` | `Object[]` | Town centers. |
| `GetUnitTypeCount(id)` | `number` | Units of this type. |
| `CountObjectsByTypes(unitTypes)` | `number` | Size of `GetObjectsByTypes` without creating the list. |
| `CountObjectsByClass(unitClass)` | `number` | Size of `GetObjectsByClass` without creating the list. |

#### Economy and research

Each cost list contains one `{ resourceId = ResourceType, amount = number }` entry per resource.

| Method | Returns | Description |
|--------|---------|-------------|
| `IsObjectTypeAvailable(unitObjectType)` | `boolean` | Player can obtain this unit or building type. |
| `CanAfford(id, isBuilding?)` | `boolean` | Checks resources and population space. Set `isBuilding` to `true` to skip population. Check availability separately. |
| `GetObjectCost(unitObjectType, costMultiplier?)` | cost list | Current unit or building cost times `costMultiplier` (default 1). |
| `GetResearchState(technology)` | `ResearchState` | Current research state. |
| `GetTechCost(technology)` | cost list | Current technology cost. |
| `CanAffordResearch(technology)` | `boolean` | Can pay for the technology. |
| `CanResearch(technology)` | `boolean` | Can start and pay for research now. |
| `IsTechnologyResearched(technology)` | `boolean` | Research complete. |
| `GetFarmReseedQueue()` | `number` | Farms or pastures waiting for reseeding (0–40). |
| `GetFishTrapRebuildQueue()` | `number` | Fish traps waiting for rebuilding (0–40). |
| `IsAutoFarmReseedEnabled()` | `boolean` | Automatic reseeding is on. |
| `IsAutoFishTrapRebuildEnabled()` | `boolean` | Automatic rebuilding is on. |

#### Attributes, facts and AI goals

| Method | Returns | Description |
|--------|---------|-------------|
| `GetAttribute(attribute)` | `number` | Value of a `PlayerAttribute`. |
| `GetFact(fact, parameter?)` | `number` or `nil` | [Fact](facts.md) for this player. Default parameter 0. Missing facts in a copy give `nil`. |
| `GetGoal(goalId)` | `number` or `nil` | [AI goal](commands.md#ai-goals) 1–16384. Requires a computer player with a script, read access and a valid ID. |
| `GetGoals(firstGoalId, lastGoalId)` | `table` or `nil` | Inclusive range. `values[1]` holds the first goal. Same requirements as `GetGoal`. |

## Visibility example

Label the selected object with its tile coordinates and terrain.

```lua
function Render()
    local player = GetAssignedPlayer()
    if not player then return end

    local selected = player:GetSelectedObject()
    if not selected or not selected:IsVisible() then return end

    local tile = selected:GetCurrentMapTile()
    if not tile then return end

    local tilePos = tile:GetPosition()
    local label = "Tile " .. tostring(tilePos.x) .. "," .. tostring(tilePos.y)
        .. " terrain=" .. tostring(tile:GetTerrain())
    RenderWorldText(label, selected:GetPosition(), 14.0, Color(255, 255, 255), true, true)
end
```

## Strategic component types

These helpers manage the assigned player's economy. Create them in `Init()` and call their `Update()` methods from yours. Use `ResourceTracker.new()` or `ResourceTracker:new()`.

**Turn off [Multithreading](limits.md#multithreading).** The helpers read live data and their updates raise an error on a worker thread.

### ResourceTracker

`ResourceTracker.new()` tracks resources under the usual [visibility rules](#fog-of-war-and-stale-objects).

| Method | Returns | Description |
|--------|---------|-------------|
| `Update()` | `nil` | Refreshes all lists. Removed objects drop out automatically. |
| `GetConvertibleLivestock(position, radius)` | `Object[]` | Visible, living Gaia livestock within `radius` tiles of a `Vector3`. |
| `GetOwnedLivestock()` | `Object[]` | Your livestock, dead or alive. |
| `GetDeadLivestock(position, radius)` | `Object[]` | Your dead livestock within `radius` tiles. |
| `GetForage()` | `Object[]` | Forage bushes. |
| `GetFarms()` | `Object[]` | Your farms. |
| `GetTrees()` | `Object[]` | Trees. |
| `GetGold()` | `Object[]` | Gold mines. |
| `GetStone()` | `Object[]` | Stone mines. |

### VillagerOccupation

`VillagerOccupation.new(resourceTracker)` assigns villagers to wood, food, gold and stone. Each starts at 25%. A profession's share is its weight divided by the total weight.

#### Assign villagers

| Method | Returns | Description |
|--------|---------|-------------|
| `Update()` | `nil` | After `ResourceTracker:Update()`, assign idle villagers to the most understaffed job. One per call with **Sequential Actions**. |
| `GetVillagerCount()` | `number` | Total villagers. |
| `GetVillagerCount(profession)` | `number` | Villagers in a `VillagerProfession`. |
| `GetIdleVillagerCount()` | `number` | Size of `GetIdleVillagers()`. |
| `GetAllVillagers()` | `Object[]` | All villagers. |
| `GetIdleVillagers()` | `Object[]` | Idle villagers except reserved builders. |
| `RequestVillagers(amount, position, urgency)` | `Object[]` | Pick up to `amount` for a `Vector3` position without giving orders. Skips reserved builders. See urgency below. |
| `AssignVillagers(villagers)` | `nil` | Assign a list of objects or IDs to the most understaffed jobs. |
| `AssignVillager(villager)` | `nil` | Assign one `Object` now. |

`UrgencyLevel.HIGH` picks the closest villagers. `MEDIUM` favors jobs above their target share. `LOW` picks only from those jobs.

#### Set priorities

| Method | Returns | Description |
|--------|---------|-------------|
| `SetPriorities(wood, food, gold, stone)` | `nil` | Set weights as integers from 0 to 1,000,000. |
| `GetPriorityPercentage(profession)` | `number` | Target share as a **whole percent**, 0–100. |
| `SetPriorityPercentage(profession, share)` | `nil` | Set a **fraction**, e.g. `0.5` for 50%. Capped at `0.99`. Other jobs keep their relative shares. |
| `ResetPriorities()` | `nil` | Reset each weight to 1. |
| `RebalanceVillagers()` | `nil` | Reassign working villagers to match the targets. |

#### Set limits and distances

| Method | Returns | Description |
|--------|---------|-------------|
| `SetLivestockVillagerLimit(limit)` | `nil` | Use up to 6 villagers by default before trying forage. |
| `SetForageVillagerLimit(limit)` | `nil` | Use up to 8 by default before trying farms. |
| `SetFarmMaxTownCenterDistance(distance)` | `nil` | Maximum tiles from a town center's edge. Default 1. |
| `SetFarmMaxMillDistance(distance)` | `nil` | Maximum tiles from a mill's edge. Default 1. |
| `SetProfessionBuildingRange(profession, range)` | `nil` | Drop-off range in tiles. Default 8. |

- **Food** uses livestock, forage, then farms. If all are full, villagers exceed the forage limit first, then the livestock limit.
- **Wood, gold and stone** use the nearest resource with a camp in range. If none qualify, a linked `ConstructionPlacement` requests a camp at the nearest resource and sends the villager there.

### ConstructionPlacement

`ConstructionPlacement.new(villagerOccupation)` reserves builders so they won't receive gathering orders.

- Use a `UnitObjectType` for `structureType` and a `Vector3` for `targetPos`.
- `padding` leaves 1 free tile around new buildings by default. Set `bypassTownCenterPadding` to `true` to ignore the extra space around town centers.
- Unexplored tiles are blocked. [Unseen obstacles](facts.md#placement-and-paths-in-the-fog) may be missing.

#### Build now

| Method | Returns | Description |
|--------|---------|-------------|
| `Update()` | `nil` | Refresh the grid and process requests. Call before placing buildings on each update. |
| `SetTownCenterPadding(padding)` | `nil` | Keep 0–1024 tiles free around town centers. Default 3. |
| `BuildStructure(structureType, builderUnitId, targetPos, direction?, padding?, bypassTownCenterPadding?)` | `boolean` | Search near `targetPos`. True if the builder received the order. |
| `BuildStructure(structureType, targetPos, direction?, padding?, bypassTownCenterPadding?)` | `boolean` | Use the closest villager. |
| `BuildStructureAtTown(structureType, targetPos?, padding?, bypassTownCenterPadding?)` | `boolean` | Finish an existing building or build near town. See below. |
| `FindBestPosition(structureType, targetPos, direction, padding, bypassTownCenterPadding?)` | `Vector3` | Preview a spot using `PlacementDirection`. Returns `(-1, -1, -1)` if none fits. |
| `GetValidFarmPlacementTile()` | `MapTile` or `nil` | Free farm tile near a town center, then a mill. Uses `VillagerOccupation` distances. With the Agent Bridge active, the [game-state copy](limits.md#game-state-copy) gives `nil`. |

For `BuildStructure`, `direction` accepts a `PlacementDirection` or a `Vector3`. CONTROL tries that side first, then all sides. The default `PlacementDirection.Center` tries all sides.

`BuildStructureAtTown` first sends the nearest villager to an unattended foundation of that type. If the game reports one but no builder can be sent yet, the call returns `false` for 5 seconds before trying a new site. Otherwise it searches around the first town center or on the side of `targetPos` facing town.

#### Queue a building

| Method | Returns | Description |
|--------|---------|-------------|
| `QueueBuildingRequest(structureType, targetPosition, priority?, padding?, bypassTownCenterPadding?, builderUnitId?, requireScouting?)` | `nil` | Build near the target. Scouting defaults to on. |
| `QueueBuildingRequestAtTown(structureType, priority?, padding?, bypassTownCenterPadding?, builderUnitId?, requireScouting?)` | `nil` | Build near the first town center. Scouting defaults to off. |
| `ProcessBuildingRequests()` | `nil` | Work on up to 3 requests, highest priority first. |
| `IsStructureTypeQueued(structureType)` | `boolean` | Type already requested or under construction. |
| `IsUnitAssignedToBuilding(unitId)` | `boolean` | Builder reserved for a request. |

- Default priority is `BuildingRequestPriority.MEDIUM`. The default builder ID (`-1`) picks the nearest villager.
- With `requireScouting`, the builder walks within 5 tiles first. Requests expire after 45 seconds of scouting or 60 seconds total.
- A request ends after the order goes out and the foundation appears or the builder starts work.
- CONTROL skips busy builders and duplicate building types already requested or under construction. Farms can repeat.

## Examples

Assign idle villagers and count food gatherers.

```lua
local resources, villagers

function Init()
    resources = ResourceTracker.new()
    villagers = VillagerOccupation.new(resources)
end

function Update()
    resources:Update()
    villagers:Update()
    Log("Food gatherers " .. villagers:GetVillagerCount(VillagerProfession.FOOD))
end
```

### Autonomous AI base

Scout, build houses, train villagers and aim for 50% on food. With **Sequential Actions**, only the first successful order runs per update.

```lua
local tracker, villagers, placement

function Init()
    tracker = ResourceTracker:new()
    villagers = VillagerOccupation:new(tracker)
    placement = ConstructionPlacement:new(villagers)

    villagers:SetPriorityPercentage(VillagerProfession.FOOD, 0.5)
end

function Update()
    EnableScouting()

    tracker:Update()
    placement:Update()

    local space = GetFact(Fact.HOUSING_HEADROOM)
    if space and space <= 2 then
        placement:BuildStructureAtTown(UnitObjectType.HOUSE_DARK_AGE)
    end

    TrainUnit(UnitObjectType.VILLAGER_MALE)
    villagers:Update()
end
```

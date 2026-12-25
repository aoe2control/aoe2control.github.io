---
description: "Highlight your villagers in AoE2Control with a Lua module and an in-game on/off switch."
---

# Quick example

Highlight your villagers in green. Turn the highlight on or off from the CONTROL menu.

<a id="folder-convention"></a>

## Module structure

Use **MODULES → Open Folder**. Create `villagers\villagers.main.lua` there. This example needs only one file.

## Full example

```lua
function Load()
    Settings.AddBool("Highlight", true)
    Settings.AddColor("Color", Color(0, 255, 0, 90))
end

function Render()
    if not Settings.GetBool("Highlight", true) then return end
    local player = GetAssignedPlayer()
    if not player then return end

    local color = Settings.GetColor("Color", Color(0, 255, 0, 90))
    for _, unit in ipairs(player:GetObjectsByClass(UnitClass.VILLAGER)) do
        if unit:IsAlive() then
            RenderObjectBoundsFilled(unit, color)
        end
    end
end
```

1. Choose `villagers` under **MODULES → Player 1 → Module**. Enable both MODULES and Player 1.
2. Start a single-player match and look at your villagers.
3. Open **VILLAGERS [P1]**. Toggle **Highlight** or pick a new **Color**. The overlay changes immediately.

## What this example covers

- `Load()` adds the [menu controls](settings-api.md).
- `Render()` reads those settings and draws each frame.
- `GetAssignedPlayer()` limits the search to the player you chose. [Commands](commands.md) such as training a villager go in `Update()`.

### Tournament Mode and Multithreading

Leave both off for this example. **Tournament Mode** disables drawing. **Multithreading** skips `Render()`.

## Map API add-on

To label a selected unit's tile, replace the contents of the file with this code. Reload the module and select a unit. Check visibility before reading details of [objects in fog](types.md#fog-of-war-and-stale-objects).

```lua
function Render()
    local player = GetAssignedPlayer()
    if not player then return end

    local selected = player:GetSelectedObject()
    if not selected or not selected:IsVisible() then return end

    local position = selected:GetPosition()
    local tile = GetMapTile(Vector2(position.x, position.y))
    if not tile then return end

    local tilePos = tile:GetPosition()
    local text = "Tile " .. tostring(tilePos.x) .. "," .. tostring(tilePos.y)
        .. " terrain=" .. tostring(tile:GetTerrain())
        .. " moving=" .. tostring(selected:IsMoving())
    RenderWorldText(text, position, 24.0, Color(0, 255, 0), true, true)
end
```

<a id="logger-submodule"></a>

[Example with a separate logger file](module-system.md#example-module) · [More overlay examples](render-api-examples.md)

# Overlay examples

Copy one example into your [module](getting-started.md) at a time. Leave **Multithreading** and **Tournament Mode** off. See the [Render API](render-api.md) for all functions and [overlay input](render-api.md#overlay-input) for a clickable button.

## Screen-space HUD

Show your resources in the top-left corner.

```lua
local resources = {
    { "Food", PlayerAttribute.FOOD },
    { "Wood", PlayerAttribute.WOOD },
    { "Gold", PlayerAttribute.GOLD },
    { "Stone", PlayerAttribute.STONE },
}

function Render()
    local white = Color(255, 255, 255, 255)
    local panel = Color(0, 0, 0, 140)

    RenderRectFilled(Vector2(10, 30), Vector2(170, 40 + #resources * 20), panel, 6.0, 0)
    for i, entry in ipairs(resources) do
        local amount = math.floor(GetAttribute(entry[2]))
        RenderText(entry[1] .. ": " .. amount, Vector2(20, 30 + i * 20), 16.0, white, false)
    end
end
```

## Owned-unit overlay

[Highlight villagers](quick-example.md) with a color picker and an on/off switch.

## World marker

Point at a visible unit to see its name.

```lua
function Render()
    local player = GetAssignedPlayer()
    if not player then return end

    local hovered = player:GetMouseHoveredObject()
    if hovered and hovered:IsVisible() and hovered:IsAlive() then
        local pos = hovered:GetPosition()
        RenderWorldCircle(pos, 1.0, Color(255, 128, 0, 255), 2.0, 24)
        RenderWorldText(hovered:GetTypeName(), pos, 14.0, Color(255, 255, 255, 255))
    end
end
```

## Minimap enemy markers

Mark visible enemy town centers in red.

```lua
function Render()
    for i = 0, GetPlayerCount() - 1 do
        local player = GetPlayerById(i)
        if player and IsEnemyPlayer(player) then
            for _, tc in ipairs(player:GetTownCenters()) do
                RenderMinimapDot(tc:GetPosition(), 3.0, Color(255, 0, 0, 255))
            end
        end
    end
end
```

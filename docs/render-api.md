---
description: "Reference for the AoE2Control Render API, including screen-space, world-space, and minimap overlays for Age of Empires II: Definitive Edition."
---

# Render API

Draw in `Render()`. Use [overlay input](#overlay-input) for clickable buttons and keyboard shortcuts. For ready-to-run code, see [overlay examples](render-api-examples.md).

- Calling `Render*` or `Input.*` outside `Render()` raises an error. An uncaught error stops that callback until reload or the next match.
- Queries like `GetScreenSize()` work in any callback. **Multithreading** skips `Render()`. **Tournament Mode** runs it without drawing or capturing input. Both modes return zero or false for queries.

## Coordinate spaces

| Space | Position | Use for |
|---|---|---|
| Screen | `Vector2` in pixels from the top left | Fixed labels and buttons |
| World | `Vector3` in tiles from `Object:GetPosition()`. `z` is height. | Unit highlights and building sites |
| Minimap | World position projected onto the minimap | Dots, lines and rectangles |

Square brackets mark optional arguments. Use [Color](types.md#color) for all colors.

## Screen space

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetScreenSize` | `()` | Window size in pixels (`Vector2`). |
| `IsOnScreen` | `(position)` | Is the point inside the window? |
| `RenderText` | `(text, position, size, color, center, [border])` | Font size in pixels. Vertically centered at `y`. Starts at `x` unless `center` is true. Black outline by default. |
| `RenderLine` | `(from, to, color, thickness)` | Line between two points. |
| `RenderCircle` | `(position, radius, color, thickness, [segments])` | Circle outline. Omit `segments` or use 0 to choose automatically. |
| `RenderCircleFilled` | `(position, radius, color, [segments])` | Filled circle. |
| `RenderRect` | `(from, to, color, rounding, roundingCornersFlags, thickness)` | Outline between opposite corners. `rounding` is the corner radius in pixels. |
| `RenderRectFilled` | `(from, to, color, rounding, roundingCornersFlags)` | Filled rectangle. |

For rounded corners, use `roundingCornersFlags = 0` for all or add the flags you want. Top left is 1, top right 2, bottom left 4 and bottom right 8. With `rounding = 0`, flags have no effect.

## Overlay input

**Requires CONTROL 1.2.0 or later.** Draw your own controls and register them **every frame** in `Render()`. Registrations take effect after that frame. The CONTROL menu can stay closed.

| Function | Returns | Behavior |
|----------|---------|----------|
| `Input.Button(id, from, to)` | `boolean` | Marks an invisible rectangle. True once per completed left click, at most once per frame. |
| `Input.CaptureKey(vkCode)` | No value | Captures a [key](enums.md#key) press, repeats, typed characters and release, including in chat. |

Click **Help**, then hold **H**. The label changes and the game skips its Town Center shortcut. Click **Close** to restore the shortcut.

```lua
local showHelp = false

function Render()
    local from, to = Vector2(30, 140), Vector2(170, 182)
    if Input.Button("help", from, to) then
        showHelp = not showHelp
    end
    RenderRectFilled(from, to, Color(28, 48, 72, 230), 4, 0)
    RenderText(showHelp and "Close" or "Help", Vector2(100, 161),
        18, Color(255, 255, 255, 255), true)

    if showHelp then
        Input.CaptureKey(Key.H)
        local hint = IsKeyPressed(Key.H) and "H is down" or "Hold H to test"
        RenderText(hint, Vector2(30, 210), 18, Color(255, 255, 255, 255), false)
    end
end
```

### Button behavior

- Use the same pixel coordinates for drawing and input. Pass finite `Vector2` corners from top left to bottom right. Width and height must be positive. Top and left edges count. Bottom and right edges don't.
- Press and release on the same button. Releasing outside cancels. A drag starting outside stays with the game. The last registered button wins overlaps.
- Give each button a stable ID of 1–64 bytes, unique within its module instance. Each instance allows 128 buttons per frame.
- CONTROL saves up to 32 clicks per button between frames. Removing the button discards pending clicks.

### Key capture and limits

**Register before the press.** `IsKeyPressed()` can still read a held key. Once it returns true, the game may already have the press.

- Use keyboard codes 8–254. Skip unset shortcuts. `Key.None` and mouse buttons raise an error.
- Capture blocks game-window messages. Games can also read keys directly. **Right Arrow can still scroll the camera** on build 101.103.57257.0. CONTROL's menu and unload shortcuts still work.
- Whoever gets a press keeps its release, even if a panel closes. CONTROL's menu takes priority over module controls.
- Losing focus, unloading or ending the match clears input. A failed `Render()` discards that module's registrations. In Tournament Mode, `Input.Button` returns false.

## World and minimap space

### Convert coordinates

| Function | Signature | Description |
|----------|-----------|-------------|
| `IsWorldPosOnScreen` | `(worldPos)` | Is the world point on screen? |
| `WorldToScreen` | `(worldPos)` | World point to screen pixels. |
| `WorldToMinimap` | `(worldPos)` | World point to minimap pixels on screen. Ignores `z`. |
| `GetZoom` | `()` | Camera zoom factor. |
| `GetCameraPosition` | `()` | Center of the view as `Vector2` in tiles. |

### Draw on the map

Default thickness is 2. Zoom scales line thickness, circle radii and text size. Circles, labels and object bounds disappear when their center is off screen.

| Function | Signature | Description |
|----------|-----------|-------------|
| `RenderWorldLine` | `(from, to, color, [thickness])` | Line between world points. Skipped if both ends are off screen. |
| `RenderWorldRect` | `(worldPos, width, height, color, [thickness])` | Ground outline centered on `worldPos`. Width and height follow the map axes in tiles. |
| `RenderWorldRectFilled` | `(worldPos, width, height, color)` | Filled ground rectangle. |
| `RenderWorldCircle` | `(worldPos, radius, color, [thickness], [segments])` | Round on screen. Radius in tile widths. Default 16 segments. |
| `RenderWorldCircleFilled` | `(worldPos, radius, color, [segments])` | Filled circle. Default 16 segments. |
| `RenderWorldText` | `(text, worldPos, size, color, [center], [border])` | Label at a world point. `center` and `border` default to true. |
| `RenderObjectBounds` | `(object, color, [thickness])` | Footprint outline. Width and height are twice `ObjectAttribute.RADIUS_X` and `RADIUS_Y`. |
| `RenderObjectBoundsFilled` | `(object, color)` | Filled footprint. |

### Draw on the minimap

Minimap sizes stay fixed as the camera zooms.

| Function | Signature | Description |
|----------|-----------|-------------|
| `RenderMinimapDot` | `(worldPos, radius, color)` | Filled dot. Radius in pixels. |
| `RenderMinimapLine` | `(worldPosFrom, worldPosTo, thickness, color)` | Line. Pass `thickness` before `color`. |
| `RenderMinimapRect` | `(worldPos, width, height, color, thickness)` | Outline centered on `worldPos`. Width and height in tiles. |
| `RenderMinimapRectFilled` | `(worldPos, width, height, color)` | Filled rectangle with the same dimensions. |

## Example

Outline your town centers and label each one.

```lua
function Render()
    local player = GetAssignedPlayer()
    if not player then return end

    local color = Color(255, 0, 0, 120)
    for _, tc in ipairs(player:GetTownCenters()) do
        RenderObjectBounds(tc, color, 2.0)
        RenderWorldText("TC", tc:GetPosition(), 14.0, Color(255, 255, 255, 255))
    end
end
```

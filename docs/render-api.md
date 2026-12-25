---
description: "Reference for the AoE2Control Render API, including screen-space, world-space, and minimap overlays for Age of Empires II: Definitive Edition."
---

# Render API

The Render API draws overlays on the game screen, in the game world and on the minimap.

- Call the draw functions (`Render*`) only from your module's `Render()` callback. Anywhere else they raise an error, for example `RenderLine can only be called from Render() (called during Update).` If `Render()` raises an error, CONTROL stops calling it until the next match or a reload.
- Screen, world and minimap queries such as `GetScreenSize` and `WorldToScreen` work in any callback. [Overlay input](#overlay-input) requires `Render()`.
- The Render API does not work while **Multithreading** or **Tournament Mode** is enabled. The query functions return zero values (`false` for `IsOnScreen` and `IsWorldPosOnScreen`). With Multithreading, CONTROL does not call `Render()`; with Tournament Mode, `Render()` runs but the draw functions draw nothing.
- Colors are `Color(r, g, b, a)` values with components from 0 to 255; see [Color](types.md#color).

Parameters in square brackets are optional; the default is given in the description.

## Coordinate Spaces

| Space | Units | Use for |
|-------|-------|---------|
| **Screen** | `Vector2` in pixels; `(0, 0)` is the top-left corner of the game window. | HUD, labels, fixed UI. |
| **World** | `Vector3` in tiles, as returned by `Object:GetPosition()`; `z` is the height. | Unit highlights, placement markers, tactical overlays. |
| **Minimap** | World positions, drawn at their place on the minimap. | Strategic indicators on the minimap. |

## Screen Space

| Function | Signature | Description |
|----------|-----------|-------------|
| `GetScreenSize` | `()` | Returns the game window size in pixels as `Vector2`. |
| `IsOnScreen` | `(position)` | Returns whether a `Vector2` screen position is inside the game window. |
| `RenderText` | `(text, position, size, color, center, [border])` | Draws text with a font size of `size` pixels. The text is centered vertically on `position.y`; with `center = true` it is also centered horizontally on `position.x`, otherwise it starts there. `border` (default `true`) adds a black outline. |
| `RenderLine` | `(from, to, color, thickness)` | Draws a line. |
| `RenderCircle` | `(position, radius, color, thickness, [segments])` | Draws a circle outline. Without `segments`, or with `0`, the segment count follows the radius. |
| `RenderCircleFilled` | `(position, radius, color, [segments])` | Draws a filled circle. |
| `RenderRect` | `(from, to, color, rounding, roundingCornersFlags, thickness)` | Draws a rectangle outline between two corners. `rounding` is the corner radius in pixels. |
| `RenderRectFilled` | `(from, to, color, rounding, roundingCornersFlags)` | Draws a filled rectangle. |

`roundingCornersFlags` selects the corners that `rounding` applies to: `0` for all corners, or the sum of `1` (top-left), `2` (top-right), `4` (bottom-left) and `8` (bottom-right). With `rounding = 0` the value has no effect.

## Overlay input

Draw your own controls and register their input in the same `Render()` call. The CONTROL menu can stay closed. Use the same screen coordinates for drawing and hit testing.

| Function | Returns | Behavior |
|----------|---------|----------|
| `Input.Button(id, from, to)` | `boolean` | Registers an invisible rectangle. Returns `true` once for each completed left click, at most once per frame. |
| `Input.CaptureKey(vkCode)` | No value | Captures presses of one keyboard key, including repeats, matching typed characters and release. Use a [Key](enums.md#key) value such as `Key.H`. |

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

In this example, clicking **Help** reserves H for the overlay. Holding H changes the label without selecting the Town Center. Click **Close** to restore the shortcut.

### Button behavior

- Give each button a stable string ID of 1 to 64 bytes, unique within that module instance's frame. Each instance can register up to 128 buttons per frame.
- Pass finite `Vector2` corners in pixels. The top and left edges are inside the rectangle. The bottom and right edges are outside. Width and height must be positive.
- The last registered button wins where rectangles overlap. Press and release over the same button to click. Releasing outside cancels the click. A drag that starts outside stays with the game.
- A click between frames still counts. CONTROL keeps up to 32 pending clicks per button. Removing a button drops its pending clicks.

### Key capture and limits

- Call both functions every frame that you need them. New registrations take effect after the frame. The recipient of a press keeps its release, even if a panel opens or closes in between.
- Call `Input.CaptureKey` before the user presses the key. Waiting until `IsKeyPressed()` returns `true` is too late. You can still read the held state. Capturing a letter also suppresses it in game chat.
- Use keyboard virtual-key codes from 8 to 254. Mouse buttons and `Key.None` raise an error. For a configurable shortcut, skip capture when the binding is unset.
- Capture handles game-window messages. Actions that read the keyboard directly can still run. Holding **Right Arrow** still scrolls the camera on game build 101.103.57257.0. CONTROL's menu and unload shortcuts remain available.
- The CONTROL menu has priority when using its controls. Losing focus, unloading a module or ending a match clears its input. A failed `Render()` discards that module's registrations.
- Outside `Render()` both functions raise an error. With **Tournament Mode** on, `Input.Button` returns `false` and neither function captures input. With **Multithreading** on, `Render()` does not run.

## World and Minimap Space

| Function | Signature | Description |
|----------|-----------|-------------|
| `IsWorldPosOnScreen` | `(worldPos)` | Returns whether a world position is inside the game window. |
| `WorldToScreen` | `(worldPos)` | Converts a world position to a screen position. |
| `WorldToMinimap` | `(worldPos)` | Converts a world position to the screen position of that point on the minimap. Ignores `z`. |
| `GetZoom` | `()` | Returns the camera zoom factor. |
| `GetCameraPosition` | `()` | Returns the world position at the center of the screen as `Vector2` (`x`, `y` in tiles). |
| `RenderWorldLine` | `(from, to, color, [thickness])` | Draws a line between two world positions. `thickness` defaults to `2`. Skipped when both ends are off screen. |
| `RenderWorldRect` | `(worldPos, width, height, color, [thickness])` | Draws a rectangle outline on the ground, centered on `worldPos`. `width` and `height` are in tiles along the map's `x` and `y` axes. `thickness` defaults to `2`. |
| `RenderWorldRectFilled` | `(worldPos, width, height, color)` | Draws a filled rectangle on the ground. |
| `RenderWorldCircle` | `(worldPos, radius, color, [thickness], [segments])` | Draws a circle outline around a world position. The circle is round on screen, not flattened onto the ground; `radius` is in tile widths. `thickness` defaults to `2`, `segments` to `16`. Skipped when the center is off screen. |
| `RenderWorldCircleFilled` | `(worldPos, radius, color, [segments])` | Draws a filled circle. `segments` defaults to `16`. Skipped when the center is off screen. |
| `RenderWorldText` | `(text, worldPos, size, color, [center], [border])` | Draws text at a world position. `center` and `border` default to `true`. Skipped when the position is off screen. |
| `RenderObjectBounds` | `(object, color, [thickness])` | Draws the outline of an object's footprint on the ground: a rectangle of `2 × ObjectAttribute.RADIUS_X` by `2 × ObjectAttribute.RADIUS_Y` tiles. `thickness` defaults to `2`. Skipped when the object's center is off screen. |
| `RenderObjectBoundsFilled` | `(object, color)` | Fills the same footprint. Skipped when the object's center is off screen. |
| `RenderMinimapDot` | `(worldPos, radius, color)` | Draws a filled dot on the minimap. `radius` is in pixels. |
| `RenderMinimapLine` | `(worldPosFrom, worldPosTo, thickness, color)` | Draws a line on the minimap. `thickness` comes before `color`. |
| `RenderMinimapRect` | `(worldPos, width, height, color, thickness)` | Draws a rectangle outline on the minimap, centred on `worldPos`, `width` tiles along `x` and `height` tiles along `y`. |
| `RenderMinimapRectFilled` | `(worldPos, width, height, color)` | Draws a filled rectangle on the minimap, centred on `worldPos`, `width` tiles along `x` and `height` tiles along `y`. |

World-space line thickness, `RenderWorldCircle` radii and `RenderWorldText` sizes are multiplied by the zoom factor, so they keep their size relative to the map when the player zooms. Minimap sizes are not.

## Example

```lua
function Render()
    local player = GetAssignedPlayer()
    if not player then
        return
    end

    local color = Color(255, 0, 0, 120)
    for _, tc in ipairs(player:GetTownCenters()) do
        RenderObjectBounds(tc, color, 2.0)
        RenderWorldText("TC", tc:GetPosition(), 14.0, Color(255, 255, 255, 255))
    end
end
```

More examples: [Render API Examples](render-api-examples.md).

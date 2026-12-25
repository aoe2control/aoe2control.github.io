# Settings API

Add controls in `Load()`. Read their values from any callback. CONTROL saves settings in [`settings.ini`](config-location.md).

## Add functions

Controls appear in call order. A default applies only the first time you add a key.

| Function | Arguments | Control |
|---|---|---|
| `Settings.AddBool` | `(key, defaultValue)` | Checkbox |
| `Settings.AddInt` | `(key, defaultValue, minValue, maxValue)` | Whole-number slider |
| `Settings.AddFloat` | `(key, defaultValue, minValue, maxValue)` | Decimal slider |
| `Settings.AddDropdown` | `(key, defaultValue, options)` | List of strings with no gaps. Choose a default from the list. |
| `Settings.AddKeybind` | `(key, defaultVkCode)` | Shortcut picker, for example `Key.Tab` |
| `Settings.AddColor` | `(key, defaultColor)` | [Color](types.md#color) picker |
| `Settings.AddTooltip` | `(key, tooltip)` | Help text on hover |

## Get functions

If the setting is missing, CONTROL uses your optional second argument or the fallback below.

| Function | Arguments | Result | Fallback |
|---|---|---|---|
| `Settings.GetBool` | `(key, defaultValue?)` | Boolean | `false` |
| `Settings.GetInt` | `(key, defaultValue?)` | Integer | `0` |
| `Settings.GetFloat` | `(key, defaultValue?)` | Number | `0.0` |
| `Settings.GetString` | `(key, defaultValue?)` | Selected option | `""` |
| `Settings.GetKeybind` | `(key, defaultVkCode?)` | [Key code](enums.md#key) | `0` |
| `Settings.GetColor` | `(key, defaultColor?)` | Color | `Color(0, 0, 0, 0)` |

## Input helper

`IsKeyPressed(vkCode)` is true while the game has focus and the key is held. Use `Key.LButton` for the left mouse button. Check in `Render()` because `Update()` can miss short presses.

[Register a clickable area or capture a key](render-api.md#overlay-input).

## Example

Enable **Show Overlay** to see the selected mode. Hold **Tab** to hide it.

```lua
function Load(playerId)
    Settings.AddBool("Show Overlay", true)
    Settings.AddDropdown("Mode", "Eco", { "Eco", "Rush", "Boom" })
    Settings.AddColor("Overlay Color", Color(0, 255, 0, 255))
    Settings.AddKeybind("Hide Key", Key.Tab)
    Settings.AddTooltip("Hide Key", "Hold this key to hide the overlay.")
end

function Render()
    if not Settings.GetBool("Show Overlay", true) then
        return
    end

    local hideKey = Settings.GetKeybind("Hide Key", Key.Tab)
    if IsKeyPressed(hideKey) then
        return
    end

    local mode = Settings.GetString("Mode", "Eco")
    local color = Settings.GetColor("Overlay Color", Color(0, 255, 0, 255))
    RenderText("Mode: " .. mode, Vector2(120, 40), 16.0, color, true, true)
end
```

## Multi-module note

`MYBOT [P2]` stores settings for Player 2. Turn on [Sync](interface-options.md#player-module-slots) to share values across slots using the same profile, such as `MYBOT [S1]`.

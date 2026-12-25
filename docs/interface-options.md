# Interface options

Press **Shift** to show or hide CONTROL. Changes save automatically in [`settings.ini`](config-location.md).

## Module discovery

Use **MODULES → Open Folder** to add files. Reopen the **Module** list to refresh it. [Missing or duplicate module?](module-system.md#discovery-rules)

## Player module slots

Under **MODULES**, expand **Player 1** through **Player 8**. Each slot runs one module.

| I want to… | What to do |
|---|---|
| Assign or reload a module | Choose it in **Module**. Select it again after editing. |
| Disable one module | Turn off that slot's **Enabled**. This keeps the selection. |
| Clear the slot | Choose **Remove Module**. |
| Share settings across players | Enable **Sync** and choose the same **Sync Profile** for each copy of the module. |
| Manage profiles | Use **Create Profile** or **Remove Profile**. The last profile stays. |
| Connect a program | Enable **Agent Bridge** globally, then for this player. |

A settings group like **MYBOT [P2]** belongs to Player 2. **MYBOT [S1]** uses shared profile 1. [Add your own controls](settings-api.md).

Check the player slot for Lua errors, Tournament Mode delays and warnings. `Player is not available.` means the current match has no player in that slot.

![CONTROL player slots and module options](images/ControlUI.png)

## MODULES submenu

These settings apply across slots.

| Setting | Default | Effect |
|---|---|---|
| **Enabled** | On | Runs all enabled slots. |
| **Update Interval** | `1.0` | Game seconds between updates. The slider allows 0.1–2.0. In `settings.ini` the minimum is 0.01. |
| **Sequential Actions** | On | Allows one game command per `Update()`. |
| **Auto Move Camera** | On | Follows command targets for your slot, including its Agent Bridge. If no module controls your slot, the lowest assigned player number takes priority. |
| **Command Visualization** | On | Marks executed commands on screen. |
| **Suppress Native AI** | On | Stops the computer player's built-in AI. Turn off to work with its [AI goals](commands.md#ai-goals). |
| **Tournament Mode** | Off | [Restricts functions](limits.md#tournament-mode). Time spent in `Update()` beyond 20 ms delays the next update. |
| **Multithreading** | Off | Reloads modules on separate threads. Disables `Render()` and [some functions](limits.md#multithreading). May put players out of sync. |
| **Modules See Everything** | Off | Lets modules read through fog of war. |
| **Agent Bridge** | Off | Enables per-player connections outside multiplayer. **Any program under your Windows account** can read and command a [connected player](agent-bridge.md). |

## Perspective and visibility

**Player Perspective** and **Spectator Mode** change what you see. **Modules See Everything** changes what scripts can read.

By default, each module sees its player's view. Explored resources and animals remain available in fog with [limited details](types.md#fog-of-war-and-stale-objects).

## MISC submenu

| Setting | Default | Effect |
|---|---|---|
| **Player Perspective** | Default | View the game as yourself, Players 1–8 or Gaia. Switching can cause crashes. |
| **Game Speed Multiplier** | Default | Choose 1, 1.5, 2, 5, 10, 20 or 30. **Default** restores the game's speed. `SetGameSpeedMultiplier()` changes this too. |
| **Spectator Mode** | Off | Shows the whole map. |
| **Unlock Zoom** | Off | Zoom out further. Some graphics may display incorrectly. |
| **Chat Welcome Message** | On | Sends `[CONTROL] Have fun!` at match start. |

Perspective and speed reset to **Default** when CONTROL starts.

## UI submenu

- **Menu Scale** multiplies Windows display scale by 0.5, 0.75, 1.0 (default) or 1.5.
- **Menu Transparency** ranges from 0 to 0.7. Default 0.05.

## KEYBINDS submenu

**Menu Toggle Key** defaults to **Shift**. **Unload Key** defaults to **Delete**. Both work only when the game window has focus.

## DEBUG submenu

Check game compatibility here. Both performance tools default to off.

| Tool | What to look for |
|---|---|
| **Module Telemetry** | Time per frame, CONTROL's share and delays from Tournament Mode. Compare average, 95th percentile and slowest `Update()` and `Render()` over 256 calls. |
| **Baseline Frame** | CONTROL time without callbacks. Hidden with Multithreading. |
| **API Profiling** | Call counts and time in CONTROL and Lua library functions. Reload the module after enabling. Profiling adds overhead. |

Read [`GetModuleTelemetry()`](facts.md#module-telemetry) from Lua or see `moduleTelemetry` in `diagnostics\latest.json`.

## Log window

Choose **DEBUG → Show Log** to see errors and warnings. `Log("message")` adds a line starting with `[MODULE]` unless Tournament Mode is on.

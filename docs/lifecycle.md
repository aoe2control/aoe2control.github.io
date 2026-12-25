# Lifecycle

A **callback** is a function CONTROL calls for you. Define only the ones you need. Use global functions such as `function Update()`. CONTROL can't find a `local function Update()`.

## Callbacks

| Callback | When it runs | What to put here |
|---|---|---|
| [`Load(playerId)`](#load) | The player slot becomes active | [Add settings](settings-api.md) |
| [`Init()`](#init) | The game clock starts | Reset match data and read the map |
| [`Update()`](#update) | Each update interval | Make decisions and [give orders](commands.md) |
| [`Render()`](#render) | Each frame after `Init()` | [Draw and handle clicks](render-api.md) |
| [`End(hasWon)`](#end) | The match ends or you leave it | Check the result |
| [`Unload()`](#unload) | The module stops | Close connections and release resources |

### Load

`playerId` is 1–8, the same as `GetAssignedPlayerId()`. Both **MODULES** and the slot must be enabled. During a match, the assigned player must exist. In the main menu, any slot can load, so wait for `Init()` to read game data.

### Init

Runs once per match after game time passes zero. Reloading or re-enabling a module mid-match runs `Init()` again.

### Update

The default interval is one **game second**. Faster game speeds mean more calls per real second. Pausing stops updates. CONTROL skips missed intervals and counts them in `GetModuleTelemetry().skippedIntervals`.

### Render

Keep it short. Drawing and [overlay input](render-api.md#overlay-input) raise errors outside `Render()`. **Multithreading** skips this callback. **Tournament Mode** disables drawing and input.

### End

`hasWon` is true if the assigned player won. Leaving a match or finishing a replay gives `false`. You can read results on the end screen. Opening the tech tree or a game menu doesn't end the match.

### Unload

Disabling a slot, switching modules, losing the assigned player or unloading CONTROL can trigger `Unload()` without `End()`. Close pipes here with `IPC.StopServer()`.

## Order

```mermaid
flowchart LR
    F["Top-level code"] --> L["Load"]
    L --> I["Init"]
    I --> U["Update and Render"]
    U --> E["End"]
    E -->|next match| I
    L -.-> Un["Unload"]
    U -.-> Un
    E -.-> Un
```

Each slot has its own variables. Re-enabling a slot keeps them and calls `Load()` again. Selecting the module again **reloads the files**, including top-level code and `require` calls.

## Errors

Check the player's section or **DEBUG → Show Log**. If `Update()` or `Render()` fails, that callback stops until you reload or start another match. Each callback and the entry file's top-level code have a [one-second limit](limits.md#callback-time-limit).

## Commands outside Update

Issue orders in `Update()`. Outside it, CONTROL normally warns once per module load. **Tournament Mode** refuses those orders. Replays refuse all gameplay orders.

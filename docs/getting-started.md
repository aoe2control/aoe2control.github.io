---
description: "Install AoE2Control, assign a Lua module to a player and check that it runs."
---

# Getting started

You need 64-bit Windows and Age of Empires II: Definitive Edition. Start with a single-player match.

## Installation

1. [Download CONTROL](https://github.com/aoe2control/AoE2Control/releases) and extract `AoE2Control.exe`. The ZIP password is `control`.
2. Start AoE2: DE. Leave the game window open and visible.
3. Run `AoE2Control.exe`. When it shows **Ready to Start**, click **START**.
4. Wait for **Ready**. The CONTROL menu opens in the game.

**Shift** shows or hides the menu. **Delete** unloads CONTROL. Change either key under **KEYBINDS**.

If **Ready** includes a warning, [check the launcher message](headless-mode.md#output) before continuing.

## First run

Choose **MODULES → Open Folder**. This opens `%appdata%\CONTROL\AoE2Control\modules\`.

Already have a module? Copy its folder here and [assign it to a player](#attach-the-module).

## First module

Create a folder named `hello`. Save this code inside it as `hello.main.lua`.

```lua
function Init()
    Log("Ready for player " .. GetAssignedPlayerId())
end
```

## Attach the module

1. Open **DEBUG → Show Log**. Leave **Tournament Mode** off so `Log()` works.
2. Under **MODULES → Player 1 → Module**, choose `hello` or your own module. Keep **Enabled** on for both MODULES and Player 1.
3. Start a single-player match. For `hello`, look for **Ready for player 1** in the log once the game clock starts.

**Missing from the list?** Check that the file is `modules\hello\hello.main.lua` and Windows hasn't added `.txt`. Reopen the **Module** list to refresh it.

**Edited the file?** Select the module again to reload it.

## Next steps

[Highlight villagers](quick-example.md) or [learn when each callback runs](lifecycle.md).

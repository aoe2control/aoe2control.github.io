# Module system

A module starts with one **entry file**. Put it in its own folder under **MODULES → Open Folder**. Add helper files as needed.

## Entry point

| File | What appears in the Module list |
|---|---|
| `my_bot.main.lua` | `my_bot` (Lua source) |
| `my_bot.main.module` | `my_bot` ([packaged](#encrypted-modules)) |

Start the name with a letter or underscore. Use only letters, digits and underscores. CONTROL ignores `my-bot.main.lua` because it contains a hyphen.

## Folder convention

```text
modules/
└── my_first_module/
    ├── my_first_module.main.lua
    └── utils/
        └── logger.lua
```

### Discovery rules

Reopen the **Module** list to refresh it. CONTROL searches `modules\` and up to three folders below it.

| If two entries share a name… | CONTROL uses… |
|---|---|
| At different depths | The entry closest to `modules\` |
| In the same folder | `.main.lua` before `.main.module` |
| In different folders at the same depth | Neither. Loading fails and lists both files. Rename one. |

## require behavior

### Path resolution

`require("utils.logger")` looks beside the entry file for `utils/logger.lua`, then `utils/logger.module`. Paths must stay inside the module folder, even through links.

### Names

Use up to four dot-separated parts and 127 characters total. Each part follows the [module naming rules](#entry-point).

```lua
local a = require("utils.logger")        -- utils/logger.lua
local b = require("ai.economy.farms.mill") -- four parts: ai/economy/farms/mill.lua
local c = require("a.b.c.d.e")           -- five parts: logs an error, returns nil
local d = require("../shared")           -- not a name: logs an error, returns nil
```

### Results and errors

The first call runs the file. Later calls reuse its result until reload. A file with no return value gives `true`.

An invalid name, missing file, Lua error or circular dependency gives `nil`. Check the player slot or **DEBUG → Show Log**.

### Example module

```lua
-- utils/logger.lua
local logger = {}

function logger.info(message)
    Log("[Bot] " .. message)
end

return logger
```

```lua
-- my_first_module.main.lua
local logger = require("utils.logger")

function Load(playerId)
    if not logger then return end
    logger.info("Loaded for player " .. tostring(playerId))
end
```

## Encrypted modules

A packaged entry file can include all its helpers. [Ask on Discord](community.md#discord) for packaging. The public release omits the packaging tool.

Packaging hides the source from casual inspection. Never include passwords or keys.

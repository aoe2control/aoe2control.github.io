# Config location

Choose **MODULES → Open Folder** to open `modules\`. Go up one folder for settings and reports.

## Contents

CONTROL creates `%appdata%\CONTROL\AoE2Control\` on first launch.

| File or folder | What's inside |
|---|---|
| `settings.ini` | Options, player assignments, shared profiles and module settings |
| `menu.ini` | Window sizes and positions |
| `modules\` | Lua scripts and packaged modules |
| `diagnostics\latest.json` | Most recent game compatibility report |
| `rms-staged.txt` | Map files copied for an AoE2RMSIDE local mod launch |

## Module folder example

```text
modules\
└── hello\
    └── hello.main.lua
```

## Limits

CONTROL searches three folders deep. See [file names and duplicate modules](module-system.md#discovery-rules).

## Launcher overrides

[Headless overrides](headless-mode.md#override-behavior) can replace `settings.ini` or a whole module folder. Back up files you want to keep.

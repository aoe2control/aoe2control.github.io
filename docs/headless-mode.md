---
description: "Start CONTROL from PowerShell or Python, replace settings or modules and check launcher exit codes."
---

# Headless mode

## When to use it

Use `--headless` to launch CONTROL from a script without opening the launcher window. **Start AoE2: DE first.** Leave its window visible and at least 640 × 360 pixels.

## Command line

```powershell
.\AoE2Control.exe --headless | Out-Host
$LASTEXITCODE
```

In PowerShell, `| Out-Host` makes the shell wait for this Windows application and set `$LASTEXITCODE`. Check the [final status](#output) even on exit code 0.

## Arguments

```text
AoE2Control.exe --headless [--timeout-ms <ms>] [--override-settings <file>] [--override-module <file-or-folder>]
```

Use a space or `=` between an option and its value. Quote paths containing spaces.

| Option | Effect |
|---|---|
| `--headless` | Print progress and exit after startup. |
| `--timeout-ms` | Wait up to 120000 ms by default. Accepts integers 1–4294967295. A previous startup or unload can add a second wait of the same length. |
| `--override-settings` | Replace `settings.ini` before launch. |
| `--override-module` | Install a file or folder under `modules\` before launch. |
| `--rmside-status-json` and `--rmside-ui=hidden` | Use together with `--headless` and no overrides. Print JSON and hide CONTROL's menu and module drawings. |

## RMS IDE endpoint

Every launch makes `\\.\pipe\AoE2ControlRmsIdeV1` available to [AoE2RMSIDE](aoe2rmside/index.md). **Any program running under your Windows account can use it** to start or end matches and unload CONTROL. Other users cannot connect.

If another process owns the pipe, the endpoint stays off. Launching with the RMS IDE flags then returns code 10.

## Override behavior

The launcher copies files only after finding a ready game window. If CONTROL is already running, restart the game first. An override failure restores the previous files and returns code 3.

### `--override-settings`

Supply a file to replace `%appdata%\CONTROL\AoE2Control\settings.ini`.

```powershell
.\AoE2Control.exe --headless --override-settings "C:\temp\settings.ini" | Out-Host
```

### `--override-module`

**Back up the destination first.** CONTROL replaces the entire file or folder with that name under [`modules\`](config-location.md). Files missing from the new folder are deleted. Other modules stay untouched.

```powershell
.\AoE2Control.exe --headless --override-module "C:\temp\my_module" | Out-Host
```

```powershell
.\AoE2Control.exe --headless --override-module "C:\temp\my_module.main.lua" | Out-Host
```

A trailing `\` or `\.` is ignored. The source folder cannot contain CONTROL's config folder. The destination cannot be a link or junction.

## Output

For normal headless launches, redirected output is UTF-8. Progress lines can change. Read the exit code and last line.

```text
v1.1.5
Scanning...
Checking game startup...
Waiting for connection...
Initializing...
Fetching Offsets...
Offsets Ready
Testing D3D11
Ready
```

All four results below return **0**. Later in-game checks can find more problems after the launcher exits.

| Last line | Meaning |
|---|---|
| `Ready` | CONTROL started. |
| `Already Running!` | This version was already active. |
| `Ready - Partially outdated` | Some functions are unavailable. Check for an update. |
| `Ready - Requires update` | Important functions are unavailable. Wait for a compatible release. |

## Exit codes

| Code | What to check |
|---:|---|
| 0 | Read the [last line](#output) for warnings. |
| 1 | Another launcher is running. |
| 2 | Check argument names, values and combinations. |
| 3 | Check override paths. Restart the game if CONTROL is already running. |
| 4 | Startup failed. Read the final error message. |
| 5 | A different version is running or an earlier start failed. Restart the game. |
| 6 | `Process not found`. Start AoE2: DE. |
| 7 | `Game window not ready`. Restore or enlarge the window. |
| 8 | The launcher couldn't load CONTROL into the game. |
| 9 | The launcher reached `--timeout-ms` during startup or unload. |
| 10 | RMS IDE couldn't use the pipe. See [RMS IDE endpoint](#rms-ide-endpoint). |

For `Offset Error`, wait for a compatible release. Include the row numbers and [`diagnostics\latest.json`](config-location.md) when reporting the error.

## Examples

See the [PowerShell launch](#command-line), [settings override](#-override-settings) and [module override](#-override-module) above.

## Python example

Set `launcher` to your copy of `AoE2Control.exe`. This prints the final status and passes the exit code back to the shell.

```python
import subprocess

launcher = r"C:\AoE2Control\AoE2Control.exe"
result = subprocess.run(
    [launcher, "--headless"], stdout=subprocess.PIPE,
    stderr=subprocess.STDOUT, encoding="utf-8", errors="replace"
)
lines = result.stdout.splitlines()
print(lines[-1] if lines else "No launcher output")
raise SystemExit(result.returncode)
```

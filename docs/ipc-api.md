# IPC API

Use IPC (inter-process communication) to exchange messages between **your Lua module and another program**. Lua opens a named pipe, a local Windows connection. The other program connects to it.

Want a program to control a player without Lua? Use the [Agent Bridge](agent-bridge.md).

## Try a round trip

1. Save the [Lua example](#lua-example) as `my_module\my_module.main.lua` in [your modules folder](config-location.md).
2. Assign it to **Player 2** in a two-player skirmish. Let the game clock run.
3. Run the [Python example](#python-example) with `pywin32` installed. Expect a `pong` reply with the player ID and game time.

## Functions

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `IPC.StartServer` | `(pipeName)` | `boolean` | Start a server. See [pipe names](#pipe-names). |
| `IPC.StopServer` | `()` | `nil` | Stop and discard unread messages. Automatic on unload. |
| `IPC.Send` | `(message)` | `boolean` | Send to all clients without waiting. See [delivery limits](#limits). |
| `IPC.HasMessages` | `()` | `boolean` | Are messages waiting? |
| `IPC.GetMessages` | `()` | `string[]` | Take all waiting messages, oldest first. Empty if none. |
| `IPC.WaitForMessage` | `([timeoutMs])` | `string` or `nil` | Take the oldest message. Returns `nil` on timeout, with no server or with Multithreading on. |
| `IPC.GetStats` | `()` | `table` or `nil` | Read [counters](#limits). Returns `nil` without a server. |

Use `IPC.HasMessages()` and `IPC.GetMessages()` in `Update()`. The default and maximum wait for `IPC.WaitForMessage()` is 500 ms. Waiting counts toward the [one-second limit](limits.md#callback-time-limit).

### Pipe names

Pass `"AoE_ML_Pipe"` to Lua. CONTROL strips a leading `\\.\pipe\`. Use 1–200 characters. Avoid `\`, `/` and names starting with `AoE2Control` in any letter case.

- One server per module instance. Reusing the name keeps pending messages. Changing it stops the previous server.
- Instances with the same name share clients until the last instance stops.
- `true` means the server started. If Windows refuses the pipe, CONTROL logs the error and retries every second.

## Connection security

Clients must run on the same PC under the game's Windows account. Open `\\.\pipe\<pipeName>`.

## JSON helpers

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `ParseJSON` | `(str)` | `any` | Objects and arrays become tables. JSON `null` and invalid input give `nil`. |
| `ToJSON` | `(value)` | `string` | Nonempty tables indexed 1 through n become arrays. Other tables become objects. Whole numbers become integers. Conversion failure gives `"{}"`. |

## Routing model

By default, all instances sharing the pipe receive each message. To reach one, copy fields from its outgoing `source` into `target`. All supplied fields must match.

| Field | Matches |
|-------|---------|
| `instanceId` or `assignedInstanceId` | The module instance id (integer, or a string of digits). |
| `assignedPlayerId` or `playerId` | The player the module instance controls (integer, or a string of digits). |
| `moduleName` | The module name (string). |
| `settingsGroup` | The module instance's settings group (string). |

| Client sends | Lua receives |
|---|---|
| A `payload` field | The string itself or its JSON text |
| An object without `payload` | JSON with routing fields removed |
| Plain text | The text without trailing line breaks, sent to all instances |

Routing fields can sit at the root if `target` is absent. A non-object `target` or a field of the wrong type drops the message and increments `receiveDroppedInvalidRouting`.

## Outgoing envelope

`IPC.Send(message)` wraps the content in `payload` and identifies the sending module in `source`. Strings containing valid JSON become JSON values. Other strings stay strings.

```json
{
  "type": "module_message",
  "pipeName": "AoE_ML_Pipe",
  "source": {
    "instanceId": 3,
    "assignedPlayerId": 2,
    "moduleName": "my_module",
    "settingsGroup": "my_module [P2]"
  },
  "payload": {
    "...": "your data"
  }
}
```

## Messages

One write equals one message. Empty inbound messages are ignored. Outbound JSON ends in `\n`. In message mode, keep reading on `ERROR_MORE_DATA` (234). In byte mode, split at `\n`.

## Limits

`IPC.Send` returns `true` when all connected clients have the message queued. It returns `false` for `nil`, no clients or a delivery limit.

| Limit | Value | What happens when it is reached |
|-------|-------|---------------------------------|
| Outbound envelope size, including the `\n` | 1 MiB | `IPC.Send` returns `false`. |
| Messages waiting for one client | 1024 messages or 8 MiB | `IPC.Send` returns `false`. Clients with room still get the message. |
| Time for a client to read one message | 5 s | The client is disconnected and its unsent messages are dropped. |
| Inbound message size | 1 MiB | The message is dropped and the client is disconnected. |
| Inbound messages waiting for Lua | 1024 per module instance | Further messages for that instance are dropped until Lua reads them. |
| Clients per pipe | 16 | Further clients cannot connect until one disconnects. |

`IPC.GetStats()` groups counts by scope.

| Scope | Counters |
|---|---|
| Pipe | `connectedClients`, `receiveDroppedTooLarge`, `receiveDroppedInvalidRouting`, `slowClientDisconnects` |
| Module instance | `sentMessages`, `sentBytes`, `sendFailedNoClient`, `sendFailedTooLarge`, `sendFailedQueueFull`, `receivedMessages`, `receiveDroppedQueueFull` |

## Lua example

```lua
local pipeName = "AoE_ML_Pipe"

function Init()
    if not IPC.StartServer(pipeName) then Log("IPC failed to start") end
end

function Update()
    if not IPC.HasMessages() then
        return
    end

    for _, raw in ipairs(IPC.GetMessages()) do
        local msg = ParseJSON(raw)
        if type(msg) == "table" and msg.action == "ping" then
            IPC.Send({
                action = "pong",
                assignedPlayerId = GetAssignedPlayerId(),
                time = GetGameTime()
            })
        end
    end
end
```

## Python example

This client waits for the module, sends one `ping` and prints the reply. If it keeps waiting, check the module name, player number and game clock.

```python
import json
import time
import pywintypes
import win32file
import win32pipe

PIPE_NAME = r"\\.\pipe\AoE_ML_Pipe"

def connect():
    while True:
        try:
            handle = win32file.CreateFile(
                PIPE_NAME,
                win32file.GENERIC_READ | win32file.GENERIC_WRITE,
                0,
                None,
                win32file.OPEN_EXISTING,
                0,
                None,
            )
        except pywintypes.error as exc:
            # 2: the server is not running yet. 231: all pipe instances are busy.
            if exc.winerror in (2, 231):
                time.sleep(0.5)
                continue
            raise
        # Message mode: each read returns (part of) exactly one message.
        win32pipe.SetNamedPipeHandleState(handle, win32pipe.PIPE_READMODE_MESSAGE, None, None)
        return handle

def read_message(handle):
    """Reads one whole message from CONTROL, however large."""
    parts = []
    while True:
        result, data = win32file.ReadFile(handle, 64 * 1024)
        parts.append(data)
        if result == 0:  # 234 (ERROR_MORE_DATA) means the message continues
            return json.loads(b"".join(parts).decode("utf-8"))

targeted_ping = {
    "target": {
        "assignedPlayerId": 2,
        "moduleName": "my_module"
    },
    "payload": {
        "action": "ping"
    }
}

# One WriteFile is one message for Lua.
handle = connect()
try:
    win32file.WriteFile(handle, json.dumps(targeted_ping).encode("utf-8"))
    print(read_message(handle)["payload"])
finally:
    win32file.CloseHandle(handle)
```

## Snapshot buffers for IPC / ML

For large reads, `GetMapTilesPtr()` and `GetObjectsPtr()` return a packed buffer address and an **entry count**. An empty buffer gives `0, 0`.

- Copy data before the module requests another buffer in a later callback or unloads. Each call creates a new buffer.
- Fog rules still apply. Tile counts can exclude unexplored areas. Object buffers include dead objects. Check the alive flag.
- Entries are little-endian without padding.

### Tile (8 bytes)

| Offset | Type | Field | Meaning |
|--------|------|-------|---------|
| 0 | `uint16` | `x` | Tile x. |
| 2 | `uint16` | `y` | Tile y. |
| 4 | `uint8` | `terrain` | Terrain ID (`Terrain` enum). |
| 5 | `uint8` | `elevation` | Elevation level. |
| 6 | `uint8` | `isVisible` | `1` if the tile is visible now, `0` if explored but under fog. |
| 7 | `uint8` | `flags` | Bit 0 means walkable. Bit 1 means land units can cross the terrain regardless of objects. |

### Object (12 bytes)

| Offset | Type | Field | Meaning |
|--------|------|-------|---------|
| 0 | `uint32` | `id` | Object ID. |
| 4 | `uint16` | `unitObjectType` | Object type (`UnitObjectType` enum). |
| 6 | `uint16` | `x` | Tile x the object stands on. |
| 8 | `uint16` | `y` | Tile y the object stands on. |
| 10 | `uint8` | `playerId` | Owner player id, or `255` without an owner. |
| 11 | `uint8` | `flags` | Bit 0 means alive. |

### Share buffer locations

With the pipe open, replace the Lua example's `Update()` with this one.

```lua
function Update()
    local tilesPtr, tileCount = GetMapTilesPtr()
    local objectsPtr, objectCount = GetObjectsPtr()

    IPC.Send({
        type = "snapshot_meta",
        tilesPtr = tilesPtr,
        tileCount = tileCount,
        objectsPtr = objectsPtr,
        objectCount = objectCount
    })
end
```

This Python helper copies the entries with `ReadProcessMemory`. It needs a handle to the game process with `PROCESS_VM_READ` access.

```python
import ctypes
from ctypes import wintypes

class Tile(ctypes.Structure):
    _pack_ = 1
    _fields_ = [
        ("x", ctypes.c_uint16),
        ("y", ctypes.c_uint16),
        ("terrain", ctypes.c_uint8),
        ("elevation", ctypes.c_uint8),
        ("isVisible", ctypes.c_uint8),
        ("flags", ctypes.c_uint8),
    ]

class Object(ctypes.Structure):
    _pack_ = 1
    _fields_ = [
        ("id", ctypes.c_uint32),
        ("unitObjectType", ctypes.c_uint16),
        ("x", ctypes.c_uint16),
        ("y", ctypes.c_uint16),
        ("playerId", ctypes.c_uint8),
        ("flags", ctypes.c_uint8),
    ]

kernel32 = ctypes.WinDLL("kernel32", use_last_error=True)
kernel32.ReadProcessMemory.argtypes = [
    wintypes.HANDLE, ctypes.c_void_p, ctypes.c_void_p, ctypes.c_size_t, ctypes.POINTER(ctypes.c_size_t)]
kernel32.ReadProcessMemory.restype = wintypes.BOOL

def read_snapshot(process_handle, ptr, count, struct_type):
    entries = (struct_type * count)()
    if count == 0:
        return entries
    bytes_read = ctypes.c_size_t()
    if not kernel32.ReadProcessMemory(process_handle, ptr, entries, ctypes.sizeof(entries), ctypes.byref(bytes_read)):
        raise ctypes.WinError(ctypes.get_last_error())
    return entries
```

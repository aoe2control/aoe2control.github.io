# Agent Bridge

Use the bridge to control a player from a Windows program **without a Lua module**. If your program needs to exchange custom messages with a Lua script, use [IPC](ipc-api.md).

**Single-player only.** Replays allow observation. Multiplayer blocks the bridge even with cheats enabled.

## Turning it on

1. Under **MODULES**, enable **Agent Bridge**.
2. Enable **Agent Bridge** again under the player you want, for example **Player 1**.
3. Start a single-player match. Run the [Python example](#example-client) to print the match ID and game time.

**Any program on this PC running under your Windows account can connect.** Turn off the player's bridge when you're done.

In `settings.ini`, set `Agent Bridge` and `Agent Bridge Player 1` to `true` under `[modules]`. Both default to `false`. Substitute a player number from 1 to 8.

- The bridge works even with **MODULES → Enabled** off. A module and a bridge can both issue orders for the same player.
- **Suppress Native AI** stops that player's built-in AI. Turn it off to exchange [AI goals](#ai-goals).
- Enabling any player bridge makes Lua read a [game-state copy](limits.md#game-state-copy). The bridge alone leaves `DispatchStartGame()` and `SetGameSpeedMultiplier()` available.

## Connecting

Player 1 uses `\\.\pipe\AoE2ControlAgentV3.P1`. Change the last digit for other players. Use protocol version 3.

**One connection per request.** Write one UTF-8 JSON message, read one reply and close the handle. Requests for the same player run one at a time. Each connect, read or write has a 5-second timeout. [Size limits](limits.md#agent-bridge) are 1 MiB per request and 16 MiB per response.

## Requests and responses

```json
{ "contract_version": 3, "operation": "observe", "session": "a1b2...", "payload": {} }
```

Omit `session` for `status` and `open`. Include it for all other requests. Unknown request fields cause errors. Ignore extra fields in responses.

| Reply | Read |
|---|---|
| `ok: true` | `data` |
| `ok: false` | `error.code` and `error.message` |

## Sessions

1. Call [`open`](#open) once. Save the session ID and reuse it across connections.
2. Call [`observe`](#observe) for the player's view. Use its `world` value when sending [`act`](#act).
3. Call [`close`](#close) to free the player.

Each player allows one session. A second `open` fails with `player_in_use`. Sessions survive a new match, but `world` changes. Sessions end after 30 seconds without a request, on disable or when CONTROL unloads.

`observe`, `map`, `act` and `query` wait up to 2 seconds for a fresh frame. When the game stops drawing frames, they use the last copy.

## Operations

### `status`

Send `{}` without a session.

| Field | Content |
|---|---|
| `player_id` | The pipe's player. |
| `state` | `waiting_for_match` (also while a match loads), `ready`, `multiplayer_refused`. |
| `session_open` | `true` while a session is alive. |
| `information_policy` | `player_view`, or `omniscient` while **Modules See Everything** is on. |
| `last_result` | Latest completed match since enabling this bridge. Contains `world`, `winner` (ID or `null`) and `won` for this player. Initially `null`. |
| `counters` | `actions_accepted`, `actions_rejected`, `actions_executed`, `observations`, counted since the bridge for this player was turned on. |

### `open`

Send `{ "client_name": "my-agent" }`. Use 1–64 printable ASCII characters. Read `session`, `player_id`, `information_policy`, `limits` and the [`catalog`](#catalog).

### `observe`

Send `{}` for a [full observation](#observation) or add filters. If the match hasn't started, expect `observation_unavailable`.

| Field | Values |
|---|---|
| `entity_fields` | Choose fields from `catalog.entity_fields`. Defaults to all. |
| `object_types` | `"all"` (default), `"relevant"` (owned, queued or available), `"tech_tree"` or `"none"`. |
| `technologies` | `"all"` (default) or `"none"`. |
| `start_goal`, `end_goal` | Supply both [goal IDs](#ai-goals), 1–16384, in ascending order. Both endpoints count. |

### `map`

Send `{}`. Decode each Base64 array row by row. Tile `(x, y)` uses index `y * width + x`.

| Field | Content |
|---|---|
| `width`, `height` | Tiles. |
| `world`, `sequence` | The observation the map was read from. |
| `encoding` | `"base64-u8"`. |
| `terrain` | Terrain ID or `255` for unexplored tiles. |
| `elevation` | Elevation or `255` for unexplored tiles. |
| `visibility` | `0` unexplored, `1` explored, `2` visible. With `omniscient`, every tile reads `2`. |
| `passable` | Bit 0 means an unblocked land tile. Bit 1 means passable terrain regardless of objects. Water and unexplored tiles give `0`. [Fog rules](facts.md#placement-and-paths-in-the-fog) apply. |

### `act`

Use the latest `world`. A stale ID rejects the entire request with `world_changed`. Replace the example IDs with your own.

```json
{
  "world": 3,
  "actions": [
    { "command": "gameplay.train.v1", "args": { "object_type": 83, "amount": 2 } },
    { "command": "gameplay.target.v1", "args": { "actors": [412, 415], "target": 988 } }
  ]
}
```

CONTROL checks 1–32 actions in order. The game runs accepted actions on its next update. More than 64 pending actions per player gives `action_budget`.

After at most 5 seconds, `data.results` lists each action in request order.

| Field | Content |
|---|---|
| `action_id` | Track this action in later observations. `null` if rejected before queuing. |
| `status` | `executed`, `rejected` or `queued` (still waiting, often due to a pause). |
| `stage` | Rejection step. `arguments` checks the catalog, `validation` checks the observation and `execution` checks current game state. |
| `reason` | See [rejection reasons](#reasons). |

`executed` means the game accepted the command. Check a later observation for the result.

### `query`

Both queries are read-only.

| `kind` | Example fields | Result |
|---|---|---|
| `path` | `"from": {"x":10,"y":20}, "to": {"x":40,"y":22}, "radius": 0.5` | `points` is a list of `{x,y}` or empty. Radius is optional. Uses bit 0 of `map.passable`. |
| `placement` | `"object_type": 70, "positions": [{"x":30,"y":41}]` | Checks 1–64 positions on the next game update. Each entry in `results` has `result` (PlacementResult ID), `name` and `blocking_object` (ID or `null`). |

Under `player_view`, a blocker ID requires a visible object or known Gaia object. A known blocked tile can give `BLOCKED` with a null ID. Otherwise the check ignores hidden objects.

### `close`

Send `{}` with the session ID to release the player.

## Catalog

`open` supplies `catalog.commands`, `entity_fields` and `facts`. Each command lists its `id`, `description` and `args`. Arguments have `name`, `type` and `required`.

- `object_ids` and `integers` (32-bit) have count limits. `integer` has value limits. Check `min` and `max`.
- `enum` lists `values` with `name` and `value`. `string` has `max_length`. Other types are `boolean`, `object_id` and `position` (`{x,y}` in tiles).
- `actors` must contain 1–256 distinct, living, visible objects you own. Invalid actors give `unavailable_actor`.
- For commands with an optional Boolean `queue`, pass `true` to append to existing orders.
- Camera, speed, pause, saves and match setup are outside this catalog.

### Production and construction

| Command | Arguments | Effect |
|---|---|---|
| `gameplay.train.v1` | `object_type`, `amount` (1–100, default 1), `producers` (optional) | Top up production to `amount`. Without `producers`, use the most common eligible building type. |
| `gameplay.research.v1` | `technology`, `producer` (optional) | Researches a technology. |
| `gameplay.build.v1` | `actors`, `object_type`, `position` | Places a building foundation and sends the builders. |
| `gameplay.gather_point.v1` | `actors` (buildings), `position` | Sets the gather point. |
| `gameplay.cancel_train.v1` | `target` (a building of the player), `object_type`, `amount` (1–100, default 1) | Cancel and refund the newest matching units first. None queued gives `already_satisfied`. |
| `gameplay.cancel_research.v1` | `target` (a building of the player), `technology` | Cancel and refund research. Inactive research gives `already_satisfied`. |
| `gameplay.delete.v1` | `target` (a unit of the player) | Deletes a unit. Cannot be undone. |
| `gameplay.destroy_building.v1` | `target` (a building of the player) | Destroys a building. Cannot be undone. |
| `gameplay.gate.v1` | `actors` (gates of the player), `locked` | Skip gates already set or changing. No change gives `already_satisfied`. Other objects give `unsupported_object`. |

### Movement and combat

| Command | Arguments | Effect |
|---|---|---|
| `gameplay.target.v1` | `actors`, `target`, `queue` (optional, default `false`) | Interact with a target, as with a right-click. The game chooses the action. |
| `gameplay.move.v1` | `actors`, `position`, `queue` (optional, default `false`) | Move to a position. With `queue: true`, add a waypoint. |
| `gameplay.enable_scouting.v1` | none | Sends the player's idle scout to explore. |
| `gameplay.auto_scout.v1` | `actors` | Sends units to explore. |
| `gameplay.patrol.v1` | `actors`, `position` | Patrols to a position. |
| `gameplay.attack_move.v1` | `actors`, `position` | Attack-moves to a position. |
| `gameplay.guard.v1` | `actors`, `target` | Guards an object. |
| `gameplay.follow.v1` | `actors`, `target` | Follows an object. |
| `gameplay.combat_stance.v1` | `actors`, `stance` (`UnitCombatStance`) | Sets the combat stance. |
| `gameplay.formation.v1` | `actors`, `formation` (`Formation`) | Sets the formation. |
| `gameplay.stop.v1` | `actors` | Stop units and clear their orders. |
| `gameplay.attack_ground.v1` | `actors`, `position`, `queue` (optional, default `false`) | Attack a position with capable units such as mangonels. |
| `gameplay.pack.v1` | `actors` | Packs units that unpack to attack, such as trebuchets. |
| `gameplay.unpack.v1` | `actors`, `position` (optional) | Unpacks units. With `position`, they move there and unpack. |
| `gameplay.drop_relic.v1` | `target` (a monk of the player) | Drops the relic the monk carries. |
| `gameplay.transform.v1` | `actors` | Switches units that have a second form to it, as their transform button does. Other units ignore it. |

### Shelter and work

| Command | Arguments | Effect |
|---|---|---|
| `gameplay.garrison.v1` | `actors`, `target` | Garrisons units in an object. |
| `gameplay.ungarrison.v1` | `actors` (buildings), `target` (a unit of the player) | Ungarrisons the unit from the buildings. |
| `gameplay.seek_shelter.v1` | `actors` | Sends units to seek shelter. |
| `gameplay.town_bell.v1` | `target` (a town center of the player), `calling_in` | Rings the town bell or sounds the all-clear. |
| `gameplay.back_to_work.v1` | `target` (a building of the player) | Sends the villagers garrisoned in it back to work. |
| `gameplay.all_back_to_work.v1` | `target` (a building of the player) | Send sheltered villagers back to work across all buildings. |
| `gameplay.unload.v1` | `actors` (buildings, transport ships, rams or siege towers of the player), `position` (optional) | Unload beside the carrier or at `position`. Ships sail to the nearest shore first. |
| `gameplay.queue_reseeds.v1` | `queue` (`FARM` 50 or `FISH_TRAP` 199), `amount` (1–40, default 1) | Prepay for as many as affordable, up to 40 total. Pastures use the farm queue. |
| `gameplay.cancel_reseeds.v1` | `queue`, `amount` (1–40, default 1) | Removes farms or fish traps from the reseed queue and refunds their cost. |
| `gameplay.auto_reseed.v1` | `queue`, `enabled` | Automatically replace expired farms or traps when affordable. |

### Trade and player actions

| Command | Arguments | Effect |
|---|---|---|
| `gameplay.market_sell.v1` | `target` (a market of the player), `resource` (`FOOD` 0, `WOOD` 1, `STONE` 2), `lots` (1–100, default 1) | Sell 100 per lot for gold. Each lot lowers the price. |
| `gameplay.market_buy.v1` | `target` (a market of the player), `resource` (`FOOD` 0, `WOOD` 1, `STONE` 2), `lots` (1–100, default 1) | Buy 100 per lot with gold. Each lot raises the price. |
| `player.tribute.v1` | `player` (1–8, another player), `resource` (`FOOD` 0, `WOOD` 1, `STONE` 2, `GOLD` 3), `amount` (1–100000) | Requires a finished market. Fee is `amount × player.attributes[46]`. If short, the game sends what you have. |
| `player.diplomacy.v1` | `player` (1–8, another player), `stance` (`ALLY` 0, `NEUTRAL` 1, `ENEMY` 3) | Change stance. Locked teams ignore changes. |
| `player.set_goals.v1` | `start_goal` (1–16384), `goals` (1–16384 integers) | Write consecutive [AI goals](#ai-goals). The last ID must be at most 16384. |
| `player.chat.v1` | `message` (1–200 characters) | Sends a chat message as the player. |
| `player.flare.v1` | `position` | Shows a flare at the position to the player and its allies. |
| `player.resign.v1` | none | Resigns the player. Cannot be undone. |

## Observation

| Field | Content |
|---|---|
| `world`, `sequence`, `session_generation` | `world` changes each match. `sequence` increases with each captured state. |
| `world_turn`, `game_time_ms` | Game time of the observation. |
| `information_policy` | `player_view` or `omniscient`. |
| `match` | `map_width`, `map_height`, `player_count`, `victory_condition`, `replay`. |
| `player` | [Your player](#player-fields), including resources, facts and prices. |
| `players` | [Player list](#player-fields), including Gaia. |
| `object_types` | [Type data](#object-types) for your player, filtered by `observe`. |
| `visible_object_types` | Other owners' fully visible types, including Gaia. Each has `owner`, `id` and the owner’s `stats`. |
| `technologies` | Each technology has `id`, `state` (`ResearchState`), `can_afford` and `cost`. Omits `NOT_AVAILABLE` technologies. |
| `entities` | [Objects](#entities) the player can see or locate. |
| `chat` | The chat messages the game holds. |
| `pending_actions` | Actions of this player that wait in the queue. |
| `recent_results` | The last 64 action results of the session, as in `act`, with `action_id`. |

### Player fields

`players` lists `id`, `name`, `civilization_id`, `player_type`, `color`, `has_won`, `diplomacy`, `current_age` (0–3), `current_age_time` (seconds in this age) and `score`. The last three are `null` for Gaia and before the clock starts. Only your entry includes `attributes` unless the policy is `omniscient`.

`player` also includes `civilization_name` and the fields below. Read `status.last_result` for the winner. `has_won` stays false during play.

| Field | Meaning |
|---|---|
| `attributes`, `facts` | Values by `ResourceType` and facts by name |
| `housing_headroom` | Population space left in houses and Town Centers |
| `market_prices` | `buy` and `sell` prices in gold per 100 food, wood or stone, by `ResourceType` |
| `reseeds` | `farm_queue`, `fish_trap_queue`, `auto_farm`, `auto_fish_trap` |
| `goals` | Requested AI goal range only. `null` without an AI script. |

### Object types

- Identity and size include `id`, `name`, `class_id`, `category`, `max_hitpoints`, `radius_x` and `radius_y`. Double each radius for the footprint in tiles.
- `base_id` is the first type in an upgrade line. Archer, Crossbowman and Arbalester share ID 4. A type without a predecessor uses its own ID.
- `in_tech_tree` covers types available now, base types of owned lines and types still reachable through research.
- Production fields include `available`, `can_afford`, `can_afford_without_population`, `cost` (list of `{resource, amount}`), `train_site`, `count` and `count_with_queued`. Counts may include related upgrades.
- [`stats`](#stats) is `null` for types outside the tree with none owned or queued.

### Entities

`id` and `access` are always present. Positions use tiles.

| Access | What you can read |
|---|---|
| `position` | Explored objects in fog, such as a known mine. Only `id`, `type_id`, `class_id`, `owner`, `x`, `y` and `access`. You can still target them. |
| `full` | Requested fields below. |
| Garrisoned unit | Host position and `garrison_object_id`. Other populated details are `type_id`, `class_id`, `object_type`, `owner`, `status`, `alive` and `commandable`. |

| Group | Fields |
|---|---|
| Identity | `type_id`, `type_name`, `name`, `class_id`, `category` (ObjectType), `object_type` (same value), `owner` (`null` if none) |
| Position | `x`, `y`, `z`, `tile_x`, `tile_y`, `radius_x`, `radius_y` |
| State | `hitpoints`, `max_hitpoints`, `alive`, `idle`, `moving`, `scouting`, `status` (0 foundation, 2 finished), `commandable` |
| Orders | `action`, `target_object_id`, `target_position`, `action_target_position` (point or `null`), `garrison_object_id` |
| Production | `train_count`, `researching`, `progress_type`, `progress_value` |
| Resources | `carry_resource` (0 food, 1 wood, 2 stone, 3 gold or `null`), `carry_amount` (rounded down) |

Resource fields show a unit's load or resources left on a farm or visible Gaia object. Both are `null` for other players' objects. Villagers keep loads when switching sources of the same resource. Drop off before switching resource types.

### Stats

Values include the owner's upgrades.

| Field | Content |
|---|---|
| `attack`, `melee_armor`, `pierce_armor` | As the unit panel shows them. |
| `range`, `min_range` | In tiles. |
| `reload_time` | Seconds between attacks. |
| `accuracy` | Percent. |
| `speed` | Tiles per second. |
| `line_of_sight` | In tiles. |
| `attacks`, `armors` | One `{ "class", "amount" }` per attack or armor class of the type. Damage against a target is computed from these lists. Empty for a type without attacks or armor. |

## AI goals

For a computer player, disable **Suppress Native AI**. Read goals 1–16384 with `observe`. Send this action to tell a running `.per` script that the bridge controls the army.

```json
{ "command": "player.set_goals.v1", "args": { "start_goal": 200, "goals": [1] } }
```

The script can acknowledge it in goal 201.

```lisp
(defrule (goal 200 1) => (set-goal 201 1))
```

Observe with `"start_goal": 200, "end_goal": 201`. After the script responds, `player.goals` is `[1, 1]`.

Reads and writes occur between AI updates. The game applies a batch of goals together. Writes stay local and out of replays. Missing scripts give `no_ai_script`. Replays give `replay`. Unknown multiplayer status gives `multiplayer`.

## Reasons

At the `arguments` stage, `unknown_command` or `invalid_arguments` means you should check the [catalog](#catalog). For `validation` or `execution`, use the reason to decide what to check next.

| Check | Reason |
|---|---|
| Session and match | `missing_snapshot`, `inactive_session`, `replay`, `generation_mismatch`, `multiplayer` |
| Player and units | `unavailable_actor`, `missing_sources`, `unavailable_sources`, `no_ai_script` |
| Target | `missing_target`, `unavailable_target`, `foreign_target`, `unsupported_object` |
| Resources and requirements | `unavailable_object_type`, `unavailable_technology`, `population_capacity`, `unaffordable`, `already_satisfied` |
| Order and pending actions | `invalid_payload`, `queue_unavailable`, `module_unavailable`, `command_unavailable`, `queue_full` |

## Error codes

| Code | Meaning |
|---|---|
| `invalid_request` | Check the request format and the fields for this operation. |
| `unsupported_contract_version` | `contract_version` is not `3`. |
| `unknown_operation` | No such operation. |
| `invalid_session`, `session_expired` | The session id is unknown, or the session ended. |
| `player_in_use` | Another program has a session for this player. |
| `multiplayer_refused` | The match is a multiplayer match. |
| `observation_unavailable` | No match is running or the player is missing. |
| `world_changed` | `act` used an old match ID. Read `world` again. |
| `action_budget` | More than 64 actions would be pending for this player. |
| `query_unavailable` | The query couldn't run. Check whether the game is updating. |
| `request_too_large`, `response_too_large` | A message exceeded its limit. |

## Example client

Run this Python script on Windows with Player 1's bridge enabled. It reads one observation and closes the session. For retries, handle Windows errors 2 (pipe missing) and 231 (pipe busy).

```python
import ctypes, ctypes.wintypes as wt, json

kernel32 = ctypes.WinDLL("kernel32", use_last_error=True)
kernel32.CreateFileW.restype = wt.HANDLE

def call(player, request):
    pipe = wt.HANDLE(kernel32.CreateFileW(rf"\\.\pipe\AoE2ControlAgentV3.P{player}", 0xC0000000, 0, None, 3, 0, None))
    if pipe.value == wt.HANDLE(-1).value:
        raise ctypes.WinError(ctypes.get_last_error())
    try:
        mode = wt.DWORD(2)
        if not kernel32.SetNamedPipeHandleState(pipe, ctypes.byref(mode), None, None):
            raise ctypes.WinError(ctypes.get_last_error())
        body = json.dumps(request).encode()
        if not kernel32.WriteFile(pipe, body, len(body), ctypes.byref(wt.DWORD()), None):
            raise ctypes.WinError(ctypes.get_last_error())
        buffer, chunks = ctypes.create_string_buffer(1 << 20), []
        while True:
            read = wt.DWORD()
            ok = kernel32.ReadFile(pipe, buffer, len(buffer), ctypes.byref(read), None)
            chunks.append(buffer.raw[:read.value])
            if ok:
                break
            if ctypes.get_last_error() != 234:  # More data follows on error 234.
                raise ctypes.WinError(ctypes.get_last_error())
    finally:
        kernel32.CloseHandle(pipe)
    return json.loads(b"".join(chunks))

def request(operation, payload, session=None):
    msg = {"contract_version": 3, "operation": operation, "payload": payload}
    if session is not None:
        msg["session"] = session
    reply = call(1, msg)
    if not reply["ok"]:
        raise RuntimeError(reply["error"])
    return reply["data"]

session = request("open", {"client_name": "example"})["session"]
try:
    observation = request("observe", {}, session)
    print(observation["world"], observation["game_time_ms"])
finally:
    request("close", {}, session)
```

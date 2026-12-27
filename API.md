# 2AM's public API

`TwoAMAPI` is a global that lets your addon send 2AM's route somewhere, follow what the route is doing, and ask how
far a walk is. It is the only part of 2AM you can rely on.

It comes with the first release after 2026-12-27: check that `TwoAMAPI` is there, as below.

## Getting it

Name 2AM in your TOC, so that it loads before your addon:

```
## OptionalDeps: 2AM
```

`TwoAMAPI` then exists when your addon loads. 2AM is ready a moment after login, when the player's route is back:
until then a goal or a walk is answered `nil, "not ready"`. Use `WhenReady`.

```lua
if TwoAMAPI then
    TwoAMAPI.WhenReady("MyAddon", function()
        -- set goals from here on
    end)
end
```

Call the functions with a dot, not a colon. Writing to `TwoAMAPI` does nothing.

## Words used here

- **owner**: your addon's name, the first argument of most calls. It may be shown to the player. Colour codes and
  the like are taken out, and it is cut to 40 bytes.
- **map spot**: a `uiMap` and `x`, `y` from 0 to 1, as the game's map functions give them.
- **world spot**: a map's instance ID (0 Eastern Kingdoms, 1 Kalimdor, ...) and `x`, `y` in yards, as
  `UnitPosition` returns them (x grows north, y grows west).

## Who wins

There is one route, and it is the player's. A goal of yours is the weakest thing in it.

| When you set a goal and ... | What happens |
|---|---|
| there is no route | your goal is the route |
| the route is your own goal | the new one takes its place, under a new id |
| the player made a route, or tracks a quest in it, or goes to a party member | refused: `"busy"` |
| another addon's goal is in the route | refused: `"busy"` |
| a guide is being followed, or may be about to be | refused: `"guide"` |
| the route was made by 2AM itself for the quest in focus | your goal takes its place |

| After your goal is set, when ... | What happens |
|---|---|
| the player starts a new route or clears it | your goal ends |
| the player takes your stop out | your goal ends |
| the player adds a stop | it goes behind your goal, or before it if they put it there. Your goal stays; you can withdraw it, but not move it |
| a guide starts | your goal ends and the guide's step takes its place |
| the player reaches it with nothing after it | it is kept, `"arrived"`, and the way comes back if they walk off. Withdraw it when you are done |
| the player reaches it with a stop after it | your goal ends |
| the player reloads or logs out | your goal is not kept |

Do not set your goal again just because it ended: the player ended it.

## Functions

### `TwoAMAPI.VERSION`

A number that only grows. See [Versions](#versions).

```lua
if TwoAMAPI.VERSION >= 1 then end
```

### `WhenReady(owner, fn) -> true` or `false, reason`

Calls `fn()` once 2AM is ready, on a later frame (also when it is ready already).

```lua
TwoAMAPI.WhenReady("MyAddon", function() print("2AM is ready") end)
```

### `GoToMapSpot(owner, uiMap, x, y, options) -> id` or `nil, reason`

Sets your goal at a map spot. `options` is optional:

- `title`: what the stop is called (plain text, cut to 80 bytes). Without one, 2AM names the place.
- `teleports`: `false` to leave out the character's teleports that have a cooldown (Hearthstone, a mage's Teleport,
  a teleport item). Flights, boats and the like may still be used.

```lua
local id, why = TwoAMAPI.GoToMapSpot("MyAddon", 1429, 0.421, 0.659, { title = "Rare spawn", teleports = false })
```

Reasons: `"bad owner"`, `"bad map"`, `"bad spot"`, `"bad options"`, `"not ready"`, `"guide"`, `"busy"`,
`"too soon"`.

Setting the goal you already have (same spot and options) returns the same id and does nothing. A different one is
taken at most once a second.

### `GoToWorldSpot(owner, map, x, y, options) -> id` or `nil, reason`

The same, at a world spot.

```lua
local id, why = TwoAMAPI.GoToWorldSpot("MyAddon", 0, -9458, 62, { title = "Goldshire" })
```

### `Withdraw(owner, id) -> true` or `false, "not yours"`

Takes your goal out of the route. The player's stops stay. Only the owner and id you set it with will do; an id is
good for this session only.

```lua
TwoAMAPI.Withdraw("MyAddon", id)
```

### `Status(owner) -> table`

What the route is doing, whoever's it is. `owner` is optional.

| Field | What |
|---|---|
| `state` | `"not ready"`, `"none"` (no route), `"finding"`, `"ready"`, `"no way"`, `"arrived"` |
| `why` | with `"no way"`: a short word, such as `"none"`, `"boxed"`, `"data"`, `"position"`. More may be added |
| `seconds`, `yards` | left to go through every stop: time with rides and waits, and distance on foot. `nil` until known |
| `title` | the name of the next stop |
| `stops` | how many stops are left |
| `goal` | your goal's id, while it is in the route (with `owner`) |
| `waiting` | `true` when another stop comes before your goal |

`state`, `seconds` and `yards` are about the route as a whole, so read them as yours only when `goal` is set and
`waiting` is not.

```lua
local s = TwoAMAPI.Status("MyAddon")
if s.goal and not s.waiting and s.state == "ready" then print(s.seconds, s.yards) end
```

### `Steps() -> list`

The route's steps, the one to take first. Empty while nothing is known.

| Field | What |
|---|---|
| `kind` | `"walk"`, `"boat"`, `"zeppelin"`, `"tram"`, `"lift"`, `"fly"`, `"portal"`, `"teleport"`. More may be added |
| `text` | the step in words |
| `seconds`, `yards` | when known |
| `from`, `to` | `{ map, x, y }` in world yards, when known |
| `map`, `points` | for a walk that was found: the instance ID, and `{ { x, y }, ... }` in world yards. For the walk under way, only what lies ahead |

```lua
for _, step in ipairs(TwoAMAPI.Steps()) do print(step.kind, step.text) end
```

A long walk has many points and each call builds them anew: call it when the route changes, not every frame.

### `Listen(owner, fn) -> stop` or `nil, reason`

Calls `fn(event, info)` when the route changes. `stop()` ends it.

```lua
local stop = TwoAMAPI.Listen("MyAddon", function(event, info)
    if info.ended then myId = nil end
    if event == "arrived" then print("there") end
end)
```

| Event | When |
|---|---|
| `"found"` | a way became ready |
| `"noway"` | there is no way |
| `"replaced"` | the route's stops are others than before |
| `"cleared"` | there is no route any more |
| `"arrived"` | a stop was reached |
| `"progress"` | the player moved along the way; at most once a second |

Events are about the route, whoever's it is. `info` has `state`, `why`, `seconds`, `yards`, `title` and `stops` as
in `Status`, as they were at the event, and:

- `goal`: your goal's id, while it is in the route.
- `ended`: the id of your goal that has just left the route (reached, withdrawn, cleared or replaced).

Your function is called on a later frame than the change, so it may call anything here.

### `MeasureWalk(owner, from, to, fn) -> ticket` or `nil, reason`

Asks for the walk between two spots on one continent without showing it. Each spot is `{ uiMap =, x =, y = }` or
`{ map =, x =, y = }`. The answer is `fn(ticket, way, why)`:

- `way`: `{ map, yards, seconds, points = { { x, y }, ... } }`, on foot, by the player's walking settings and at the
  character's pace now. It may end short of a spot nobody can stand on.
- or `way` is `nil` and `why` says why: `"none"`, `"from"`, `"to"`, `"no map data"`, `"error"`.

```lua
TwoAMAPI.MeasureWalk("MyAddon", { uiMap = 1429, x = 0.42, y = 0.65 }, { uiMap = 1429, x = 0.48, y = 0.41 },
    function(ticket, way, why)
        if way then print(way.yards, way.seconds) end
    end)
```

Refused at once with: `"bad owner"`, `"bad function"`, `"bad spot"`, `"bad map"`, `"two continents"`,
`"not ready"`, `"full"`.

Walks are searched one at a time, only while 2AM has nothing of its own to work out, and not during combat: an answer
may take a while. At most 4 of yours and 8 in all can wait.

## Errors

Nothing here raises an error for a bad argument: you get `nil` (or `false`) and a reason. An error in a function you
passed in goes to the game's error handler with your owner name, and does not stop 2AM or other addons.

## What is not promised

`_G.TwoAM` and everything in it is 2AM's inside. It changes without notice. So do the words in `text` and `title`,
the order of events that come on one frame, and how a way is chosen.

## Versions

| `VERSION` | Added |
|---|---|
| 1 | `WhenReady`, `GoToMapSpot`, `GoToWorldSpot`, `Withdraw`, `Status`, `Steps`, `Listen`, `MeasureWalk` |

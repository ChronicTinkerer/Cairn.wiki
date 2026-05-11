# Cairn.Sequencer

> **Status: Future work.** This library is not part of the currently-shipping Cairn build. The design notes below are preserved as a planning record for a possible future release; the lib does not exist in the addon today. For the libraries that DO ship, see [Lib-Index](Lib-Index).

A small, generic step runner. Each step is a function that returns truthy to advance and falsy to retry on the next tick. Useful for guide/quest steps, multi-stage tutorials, deploy-style preflight checks — anything ordered that you want to drive from a ticker.

```lua
local seq = Cairn.Sequencer.New({
    function(s) return playerInZone("Westfall")  end,  -- truthy => advance
    function(s) return questAccepted(123)        end,
    function(s) return mobsKilled(8)             end,
    function(s) return questTurnedIn(123)        end,
}, {
    resetWhen  = function() return playerLeftZone() end,
    abortWhen  = function() return questAbandoned() end,
    onStep     = function(seq, idx, fn) print("done step", idx) end,
    onComplete = function(seq) print("guide done!") end,
})

-- Drive from any ticker (Cairn.Events, C_Timer.NewTicker, OnUpdate, etc).
C_Timer.NewTicker(0.25, function() seq:Execute() end)
```

## Execute vs Next

| Method | Behavior |
|--------|----------|
| `Execute()` | Auto-checks `abortWhen` and `resetWhen` first, then runs `Next`. The recommended driver call. |
| `Next()` | Runs the current step. Advances on truthy. Returns `advanced?` boolean. No condition checks. |

`:Execute()` is the typical driver call inside a ticker. `:Next()` is the raw advance for tests or for cases where you want to handle abort/reset yourself.

## Lifecycle conditions

- `abortWhen` — checked before each `Execute`. If truthy, the sequencer aborts (state: `"aborted"`). Stays aborted until `:Reset()`.
- `resetWhen` — checked before each `Execute`. If truthy, the sequencer resets to step 1.

## Subscribers + inline callbacks

```lua
local seq = Cairn.Sequencer.New(actions, {
    onStep     = function(seq, idx, fn) ... end,  -- inline opt callback
    onComplete = function(seq) ... end,
    onAbort    = function(seq) ... end,
    onReset    = function(seq) ... end,
})

-- Subscribe externally; returns unsubscribe closure.
local unsub = seq:OnStep(function(seq, idx, fn) ... end)
seq:OnComplete(fn)
seq:OnAbort(fn)
seq:OnReset(fn)
```

Subscribers compose with the inline option callbacks (both fire). Errors in any callback are pcall-trapped and logged via `Cairn.Log("Cairn.Sequencer")` so a single bad subscriber doesn't kill the run.

## Step errors

Step functions are also pcall-trapped. A throwing step is treated the same as a falsy return (don't advance) and the error is logged.

## Status + introspection

```lua
seq:Status()    -- "pending" | "running" | "complete" | "aborted"
seq:Index()     -- 1-based current step
seq:Total()     -- total step count
seq:Current()   -- current step function (nil when finished)
seq:Progress()  -- (index - 1) / total, 0..1
seq:Finished()  -- true once index passes the action list
```

## Mutation

```lua
seq:SetActions(newArray)  -- replace the step list (resets to step 1)
seq:Append(fn)            -- extend the list
```

## Sugar

```lua
Cairn.Sequencer(actions, opts)  -- alias for Cairn.Sequencer.New(actions, opts)
```

## API reference

| Method | What it does |
|--------|--------------|
| `New(actions, opts?)` | Build a sequencer. |
| `Execute()` | Auto-check abort/reset, then run `Next`. |
| `Next()` | Run current step; advance on truthy. |
| `Reset()` | Index back to 1; fires `onReset`. |
| `Abort()` | Jump past last step; fires `onAbort`. |
| `Finished()` | True once index passes the action list. |
| `Index()` / `Total()` | Inspector helpers. |
| `Current()` | Current step function (nil when finished). |
| `Progress()` | 0..1 progress. |
| `Status()` | `"pending"` / `"running"` / `"complete"` / `"aborted"`. |
| `SetActions(t)` / `Append(fn)` | Replace or extend the step list. |
| `OnStep(fn)` / `OnComplete(fn)` / `OnAbort(fn)` / `OnReset(fn)` | Subscribe; returns unsub. |

## See also

- [[Cairn.FSM]] — uses Sequencer internally for transitions with `actions = {...}`.
- [[Cairn.Timer]] — typical driver for `:Execute`.

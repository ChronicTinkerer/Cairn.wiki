# Cairn.FSM

> **Status: Future work.** This library is not part of the currently-shipping Cairn build. The design notes below are preserved as a planning record for a possible future release; the lib does not exist in the addon today. For the libraries that DO ship, see [Lib-Index](Lib-Index).

Flat state machine with named transitions, per-state entry/exit hooks, optional guards/actions, and async transitions backed by Sequencer and Timer.

Different shape from [[Cairn.Sequencer]]: where a Sequencer is "do this list of things in order, advance when each one is ready", an FSM is "I'm in some state, named events change which state I'm in, and entering/exiting a state runs hooks." They compose — an FSM with `actions = {...}` on a transition uses Sequencer internally.

```lua
local spec = Cairn.FSM.New({
    initial = "idle",
    context = { retries = 0 },
    states = {
        idle = {
            on = {
                START = "running",                              -- bare target
                BOOM  = { target = "error", action = onBoom },  -- side-effect
                BAD   = { target = "error", guard  = canFail }, -- predicate
                GO    = { target = "ready", delay  = 1.5 },     -- async: timer
                DRAIN = { target = "idle",  wait   = isDone,
                          timeout = 10, onTimeout = "error" },  -- async: poll
                DEPLOY= { target = "deployed",
                          actions = { step1, step2, step3 } }, -- async: steps
            },
            onEnter = function(m) ... end,
            onExit  = function(m) ... end,
        },
        running = {
            -- Auto-register WoW events while in this state, drop on exit.
            events = {
                PLAYER_REGEN_DISABLED = "FAIL",
                PLAYER_DEAD = function(m, ...) m:Send("FAIL") end,
            },
            on = { STOP = "idle", FAIL = "error" },
        },
        error = { onEnter = function(m, payload) ... end },
        ready = { on = { GO = "running" } },
        deployed = {},
    },
})

local m = spec:Instantiate()
m:Send("START")                       -- transition by name
m:Send("FAIL", { reason = "..." })    -- payload merges into context
m:State()                             -- "running" (FROM during pending async)
m:Pending()                           -- { from, to, evt, kind } or nil
m:Can("STOP")                         -- true / false

m:On("Transition", function(_, mm, from, to, evt) ... end)
m:On("Enter:running", function(_, mm) ... end)
m:Cancel()                            -- abort pending async transition
m:Reset()                             -- back to spec.initial
m:Destroy()                           -- unhook events, cancel timers
```

## Transition shapes

| Shape | Example | Behavior |
|-------|---------|----------|
| Bare target | `START = "running"` | Synchronous transition to `"running"`. |
| Action | `BOOM = { target = "error", action = onBoom }` | Run `action(m, payload)`, then transition. |
| Guard | `BAD = { target = "error", guard = canFail }` | Transition only if `guard(m)` is truthy; otherwise fire `Rejected`. |
| Delay | `GO = { target = "ready", delay = 1.5 }` | Wait N seconds (Cairn.Timer), then transition. |
| Wait | `DRAIN = { target = "idle", wait = pred, timeout = 10, onTimeout = "error" }` | Poll `pred(m)` until truthy. Optional timeout reroutes. |
| Actions | `DEPLOY = { target = "deployed", actions = { fn1, fn2, fn3 } }` | Run a Cairn.Sequencer; transition when it finishes. |

## Async transition states

During a pending async transition `m:State()` returns the FROM state — the machine has fired `Exit:from` and dropped FROM's auto-events but hasn't entered TO yet. `m:Cancel()` re-enters FROM and fires `Cancelled`. `m:Pending()` returns a snapshot descriptor `{from, to, evt, kind}` or nil.

## Send during pending

Configurable on the spec via `sendDuringPending`:

| Mode | Behavior |
|------|----------|
| `"drop"` (default) | Ignore the new Send and fire `Rejected`. |
| `"queue"` | Hold it and dispatch after the pending transition completes. |
| `"override"` | Cancel the pending transition, then dispatch the new Send. |

Re-entrant `Send` calls (from inside an `onEnter` / action / callback) are always queued and processed after the current dispatch unwinds, so deep state transitions never grow the stack.

## Per-state event registration

Each state can opt-in to WoW events that are auto-registered on entry and dropped on exit:

```lua
states = {
    running = {
        events = {
            PLAYER_REGEN_DISABLED = "FAIL",                 -- send event by name
            PLAYER_DEAD = function(m, ...) m:Send("FAIL") end,  -- run handler
        },
        on = { STOP = "idle" },
    },
}
```

The string-target form is sugar for `function(m, ...) m:Send("FAIL") end`.

## Subscribers

Subscribers receive `(eventKey, machine, ...trailing)`. Trailing args per event:

| Event key | Trailing args |
|-----------|---------------|
| `"Transition"` | `(m, from, to, evt, payload)` after enter fires |
| `"Enter:<name>"` | `(m, payload)` per-state entry |
| `"Exit:<name>"` | `(m, payload)` per-state exit |
| `"Rejected"` | `(m, evt, reason)` reasons: `"no-rule"`, `"guard-false"`, `"guard-error"`, `"pending"` |
| `"Cancelled"` | `(m, pendingDescriptor)` async aborted |
| `"Destroyed"` | `(m)` after teardown |

Errors in user-supplied functions (guards, actions, onEnter, onExit, event handlers, callbacks) are pcall-trapped and routed to `geterrorhandler()`. A bad consumer can't kill the machine.

## API reference

| Method | What it does |
|--------|--------------|
| `Cairn.FSM.New(spec)` | Build a spec object. Validates shape. |
| `spec:Instantiate(opts?)` | Build a live machine. `opts.context` overlays. |
| `m:Send(evt, payload?)` | Request a transition by event name. |
| `m:State()` | Current state name (FROM during async). |
| `m:Pending()` | Async transition descriptor or `nil`. |
| `m:Can(evt)` | Would Send do anything right now? |
| `m:Context()` | Mutable per-instance context table. |
| `m:Cancel()` | Abort pending async; re-enter FROM. |
| `m:Reset(payload?)` | Back to `spec.initial`. |
| `m:Destroy()` | Unhook events / timers; idempotent. |
| `m:On(eventKey, fn)` | Subscribe; returns unsubscribe closure. |
| `m:Off(eventKey)` | Drop the subscription. |

## Flat now, hierarchical later

The library is flat-now / hierarchical-later: `states[name]` is a table of properties, never a leaf. A future MINOR can extend a state's value to contain its own `{ initial, states }` for nested machines without breaking the v1 API surface.

## See also

- [[Cairn.Sequencer]] — used internally for `actions = {...}` async transitions.
- [[Cairn.Timer]] — used internally for `delay = N` and `wait = pred` async transitions.
- [[Cairn.Events]] — used internally for per-state `events = {...}` auto-registration.

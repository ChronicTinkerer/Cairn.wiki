# Cairn.Flow

Control-flow primitives. Four sub-namespaces under one LibStub MAJOR (`Cairn-Flow-1.0`):

- **Sequencer** — linear-action-with-retry pipeline
- **Decision** — table-declarative decision tree
- **FSM** — hierarchical state machine (HSM)
- **Behavior** — game-AI behavior tree

All four sub-namespaces share a single error-isolation path (`safeCall` routes through `geterrorhandler` so BugSack / BugGrabber catch your callback throws while the driving loop stays alive). All four are decision-table-shaped where applicable, so consumer code reads as a declaration rather than a sea of method calls.

## Sequencer

A linear list of actions. Each step has a `fn` returning truthy when done. The Sequencer advances on truthy, retries on falsy, and exposes optional reset / abort gates that the consumer's drive loop checks every `Tick`.

```lua
local s = Cairn.Flow.Sequencer:New({
    actions = {
        { id = "wait-for-zone",  fn = function() return GetZoneText() == "Stormwind" end },
        { id = "fly-to-mailbox", fn = function() return AtMailbox() end },
        { id = "open-mail",      fn = function() OpenMail(); return true end },
    },
    resetCondition = function() return PlayerInCombat() end,
    abortCondition = function() return PlayerDead() end,
    onComplete     = function() print("done") end,
    onAbort        = function(reason) print("aborted:", reason) end,
})

-- Drive from OnUpdate, a timer, or an event handler:
s:Tick()
```

### API

| Method | What it does |
|--------|--------------|
| `:New(opts)` | Construct. Validates `opts.actions` at build time. |
| `:Tick()` | Canonical drive method. Checks abort gate, then reset gate, then runs current step's fn; advances on truthy. |
| `:Next()` | Manual skip. Bypasses gates AND the current step's fn. Returns true if there was a step to advance. |
| `:Reset()` | Back to step 1; clears finished / aborted state. |
| `:Abort(reason?)` | Mark aborted, fire `onAbort`, stop responding to Tick. Idempotent. |
| `:IsFinished()` | True once the last step returned truthy (or `:Abort` was called). |
| `:IsAborted()` | Distinguishes abort from clean completion. |
| `:CurrentStep()` | Returns `{id, index}` for the active step, or nil if finished / aborted. |

### Opts

| Key | Type | What it does |
|-----|------|--------------|
| `actions` | array of `{id, fn}` | Required. Non-empty. Each `fn()` returns truthy to advance, falsy to retry. |
| `resetCondition` | function | Checked every Tick after the abort check. Truthy → call `:Reset` and skip the current Tick. |
| `abortCondition` | function | Checked first every Tick. Truthy → call `:Abort` and stop. |
| `onComplete` | function | Fired once when the last step advances. |
| `onAbort` | function | Fired once on `:Abort(reason)`. Receives the reason arg. |
| `name` | string | Optional. Used in error context strings for diagnostic output. |

A throwing action fn is treated as falsy (the step retries next Tick) and routed through `geterrorhandler`. A throwing gate is treated as "no-trigger." A throwing lifecycle callback is a no-op.

## Decision

A table-declarative decision tree. Two node shapes — **binary** (`test` + `if_true` + `if_false`) and **multi-way** (`value` + `cases` + `default`). Branches resolve as:

- `nil`, `boolean`, `string`, `number` — returned as-is (a leaf)
- `function` — called and its return value is the leaf (not recursed)
- `table` — recursed as a nested node

```lua
-- Binary
local d = Cairn.Flow.Decision:New({
    test = function() return InCombat() end,
    if_true  = "fight",
    if_false = {
        test = function() return AtTarget() end,
        if_true  = "interact",
        if_false = "move",
    },
})
print(d:Evaluate())   -- "fight" | "interact" | "move"

-- Multi-way
local d2 = Cairn.Flow.Decision:New({
    value = function() return UnitClass("player") end,
    cases = { WARRIOR = "tank", HUNTER = "rdps", PRIEST = "healer" },
    default = "unknown",
})
```

Args passed to `:Evaluate(...)` thread through to every `test` / `value` / function-leaf in the tree. Useful as a lightweight blackboard so the same tree can be reused across consumers without closure-baked state.

### API

| Method | What it does |
|--------|--------------|
| `:New(node)` | Validates the full tree at construction time (malformed nodes surface up front, not on first :Evaluate of a particular branch). |
| `:Evaluate(...)` | Walks root-to-leaf, returns the leaf value. Args thread through to every callable in the tree. |

### Error handling

| Callback throws | Treated as |
|-----------------|------------|
| `test` | `false` → takes `if_false` branch |
| `value` | `nil` → no `cases` match, takes `default` |
| function leaf | `nil` |

All errors route through `geterrorhandler`.

## FSM (hierarchical state machine)

Composite states declare an `initial` child and their own `states` subtree. The machine is always "in" one leaf, and that leaf plus every ancestor up to root are simultaneously active. Events bubble from leaf to root; the first state with a matching `on` entry handles the transition.

```lua
local m = Cairn.Flow.FSM:New({
    initial = "Idle",
    states  = {
        Idle = {
            on = { START = "Combat" },
        },
        Combat = {
            initial = "Engaging",
            on = { END_COMBAT = "Idle" },
            states = {
                Engaging = {
                    on = { ENEMY_DEAD = "Looting" },
                    onEnter = function(event, ...) print("engaging") end,
                },
                Looting = {
                    on = { LOOT_CLOSED = "Idle" },
                    onExit  = function(event, ...) print("done looting") end,
                },
            },
        },
    },
})

m:Send("START")          -- transitions Idle -> Combat -> Engaging (initial chain)
print(m:GetState())      -- "Engaging"
print(m:IsIn("Combat"))  -- true (Combat is an active ancestor)
```

### API

| Method | What it does |
|--------|--------------|
| `:New(opts)` | Validates the full state tree at construction time. |
| `:Send(event, ...)` | Bubble event from active leaf to root; first matching `on` entry handles. |
| `:GetState()` | Name of the active leaf. |
| `:GetPath()` | Root-to-leaf array of state names. |
| `:IsIn(name)` | True if `name` is the leaf OR any ancestor. |
| `:OnTransition(fn)` | Subscribe. Returns an unsub closure. |

### Transition entry shapes

```lua
EVENT = "TargetStateName"                  -- unconditional
EVENT = { target = "X", guard = function(...) return ok end }
                                            -- conditional; guard returning false declines
                                            -- and bubbling continues to the parent
```

### Callback argument shapes

| Callback | Receives |
|----------|----------|
| `onEnter` | `(event, ...)` — event is nil at the :New-time initial entry |
| `onExit` | `(event, ...)` |
| `guard` | `(...)` only — guards are pure context predicates, no event |
| `OnTransition` observer | `(oldLeaf, newLeaf, event, ...)` |

### LCA-based transition semantics

Harel-local statecharts. When transitioning from a leaf in branch A to a leaf in branch B:

1. Walk from the old leaf up to (but NOT including) the lowest common ancestor (LCA). Fire `onExit` at each level walked.
2. Walk from one-below-LCA down to the target. Fire `onEnter` at each level walked.
3. If the target is composite, follow its `initial` chain into the deepest leaf, firing `onEnter` at every level.

The LCA itself is neither exited nor entered (it stays active).

### Error isolation

A throwing `guard` is treated as a decline (transition declined; bubbling continues). A throwing `onExit` or `onEnter` does NOT abort the transition — the machine still ends up in the target state. All errors route through `geterrorhandler`.

## Behavior

Standard game-AI behavior tree. Status sentinels are strings (`"Success"`, `"Failure"`, `"Running"`) for debuggability.

```lua
local BT = Cairn.Flow.Behavior

local tree = BT.Selector({
    BT.Sequence({
        BT.Condition(function(bb) return bb.canEat end),
        BT.Action(function(bb)
            bb.hunger = bb.hunger - 10
            return BT.Status.Success
        end),
    }),
    BT.Action(function(bb) return BT.Status.Failure end),  -- fallback
})

local blackboard = { canEat = true, hunger = 50 }
local status = tree:Tick(blackboard)   -- "Success"
```

The blackboard is the first arg to every `:Tick(blackboard, ...)` call and threads unchanged through composites + decorators down to every Action and Condition. Siblings see each other's mutations.

### Composites (factories, not :New)

| Factory | Semantics |
|---------|-----------|
| `BT.Sequence({a, b, c})` | AND. Tick children left-to-right. Failure on first F. Success on all S. Remembers Running child and resumes there next Tick. |
| `BT.Selector({a, b, c})` | OR. Tick children left-to-right. Success on first S. Failure on all F. Remembers Running child and resumes there next Tick. |
| `BT.Parallel({a, b, c}, opts)` | Ticks all children every Tick. `opts.successThreshold` (default `#children`), `opts.failureThreshold` (default `1`). |

### Decorators

| Factory | Semantics |
|---------|-----------|
| `BT.Invert(child)` | S↔F; R passes through. |
| `BT.RetryN(child, n)` | Retry on Failure up to n times. Counter resets on Success or full exhaustion. |
| `BT.TimeLimit(child, secs, nowFn?)` | Failure if not done in `secs` from first tick after reset. `nowFn` defaults to `GetTime` (mockable for testing). |
| `BT.Cooldown(child, secs, nowFn?)` | After child Success, locks to Failure for `secs` without ticking child. |
| `BT.AlwaysSucceed(child)` | Terminal child status coerced to Success; R passes. |
| `BT.AlwaysFail(child)` | Terminal child status coerced to Failure; R passes. |

### Leaves

| Factory | Semantics |
|---------|-----------|
| `BT.Action(fn)` | `fn(blackboard, ...) -> BT.Status.<Success/Failure/Running>`. Missing or typo'd return is treated as Failure (mis-return, not a throw — doesn't route through geterrorhandler). |
| `BT.Condition(fn)` | `fn(blackboard, ...) -> truthy/falsy`. Truthy → Success; falsy → Failure. |

### Status constants

```lua
BT.Status.Success    -- "Success"
BT.Status.Failure    -- "Failure"
BT.Status.Running    -- "Running"
```

String sentinels (not numeric enums) for debuggability and no-surprise-collisions in test fixtures.

### Reset semantics

`:Reset()` on any node cascades through its subtree, clearing running-child indices, retry counters, time-limit clocks, and cooldown timestamps.

### Hot-reload note

Partial-tick state is NOT serialized across `/reload`. Consumers should treat trees as ephemeral and rebuild on load. (Open question (c) from the Cairn-Flow design walk; deferred indefinitely per OBJECTIVES.md.)

## Dependencies

- `Cairn-Util-1.0` for `Pcall.Call` (the shared error-isolation path).
- `Cairn-Core-1.0` for the `_G.Cairn` namespace bridge.

Standalone embeds work — when Cairn-Util isn't loaded, `safeCall` falls back to raw `pcall`.

## See also

- [[Cairn.Addon]] — `Cairn.Register` orchestrator that wires up addons that consume Cairn.Flow as part of their setup.
- The CairnDemo smoke runner (`/cairndemo smokes` once Cairn is installed standalone) covers every Cairn.Flow sub-namespace with end-to-end assertions.

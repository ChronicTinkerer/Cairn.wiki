# Cairn.Timer

A thin layer over WoW's `C_Timer` that adds two things addons typically need but have to roll themselves: **cancel-all-by-owner** and **named timers** (replace-if-exists, useful for debounce).

```lua
local T = Cairn.Timer

-- One-shot.
local h = T:After(2.0, function() print("two seconds later") end, "MyAddon")

-- Repeating. iterations nil = forever.
T:NewTicker(0.5, function() poll() end, "MyAddon", 10)

-- Debounce: every call replaces the previous "save" timer, so doSave()
-- only fires once 1s after the LAST event.
local function onConfigChanged()
    T:Schedule("save", 1.0, function() doSave() end, "MyAddon")
end

-- Cancel.
T:Cancel(h)
T:CancelByName("save")
T:CancelAll("MyAddon")    -- nuke every timer this owner started

-- Inspect.
T:CountByOwner("MyAddon")
T:GetByName("save")

-- Sugar: Cairn.Timer(seconds, fn, owner) is :After(...).
```

## Owner-grouped timers

Every timer takes an `owner` string. Use it to bulk-cancel from one place:

```lua
T:After(1.0, fn, "MyAddon")
T:After(2.0, fn, "MyAddon")
T:NewTicker(0.5, fn, "MyAddon")
-- ...

T:CancelAll("MyAddon")   -- all three are dropped
```

Common pattern: pass `addonName` (or `MyModule.id`) so a single owner string covers everything from that source. Especially useful in shutdown / `OnLogout` paths or when toggling a feature off.

## Named timers (debounce)

`:Schedule(name, seconds, fn, owner)` cancels any existing timer with the same `name` before scheduling a new one. The result: `doSave` runs once, 1 second after the LAST `onConfigChanged` call:

```lua
local function onConfigChanged()
    T:Schedule("save", 1.0, function() doSave() end, "MyAddon")
end
```

Names are global within `Cairn.Timer`. Pick a name unique to your addon (e.g. `"MyAddon-save"`).

## Error isolation

Callback errors are pcall-trapped and routed through `geterrorhandler()` so a single bad timer doesn't kill its peers.

## API reference

| Method | What it does |
|--------|--------------|
| `After(seconds, fn, owner)` | One-shot. Returns a handle. |
| `NewTicker(seconds, fn, owner, n?)` | Repeating. `n` iterations (nil = forever). |
| `Schedule(name, seconds, fn, owner)` | One-shot, replaces any existing timer with `name`. |
| `Cancel(handle)` | Cancel a single handle. |
| `CancelByName(name)` | Cancel a named timer. |
| `CancelAll(owner)` | Cancel every live handle for an owner. |
| `CountByOwner(owner)` | Number of live handles for an owner. |
| `GetByName(name)` | Look up a named handle. |
| `HandlesFor(owner)` | Snapshot array of an owner's live handles. |

## Sugar

```lua
Cairn.Timer(seconds, fn, owner)  -- alias for :After(seconds, fn, owner)
```

## See also

- [[Cairn.Sequencer]] — typical driver pattern: `T:NewTicker(0.25, function() seq:Execute() end, "MyAddon")`.
- [[Cairn.FSM]] — uses Cairn.Timer internally for `delay = N` and `wait = pred` async transitions.

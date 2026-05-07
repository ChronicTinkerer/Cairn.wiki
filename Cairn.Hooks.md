# Cairn.Hooks

A small wrapper around `hooksecurefunc` that lets multiple addons hook the same function without stomping each other.

Cairn installs one underlying secure hook per `(target, name)` and dispatches to all active callbacks. Returns an unhook closure that flips the callback inactive — the underlying secure hook stays for the session, since `hooksecurefunc` cannot be undone.

```lua
local Hooks = Cairn.Hooks

-- Post-hook a global function (two-arg form).
local unhook = Hooks.Post("seterrorhandler", function(newHandler)
    -- runs after seterrorhandler(newHandler), with the same args
end)

-- Post-hook a method on a frame or table (three-arg form).
Hooks.Post(SomeFrame, "Show", function(self) print("shown") end)

-- Sugar alias of the three-arg form.
Hooks.Method(SomeFrame, "Show", function(self) ... end)

-- Inspect.
Hooks.Has(_G, "seterrorhandler")    -- true once we have a hook on it
Hooks.Count(SomeFrame, "Show")      -- active callbacks (excluding unhooked)

unhook()                            -- mark our callback inactive
```

## Why this exists

`hooksecurefunc` is the canonical "post-hook a Blizzard function" primitive in WoW. It's safe (the original function is still called; you only run after) but has two limitations:

1. **No undo.** A hook installed via `hooksecurefunc` cannot be removed for the lifetime of the client.
2. **Stomping risk.** Two consumers calling `hooksecurefunc` on the same `(target, name)` both work, but each one wraps the previous, building a chain. Inspecting "is this function hooked by anyone?" or "how many hooks are there?" is awkward.

`Cairn.Hooks` solves both: one underlying secure hook per `(target, name)`, and a registry of active callbacks dispatched to in registration order. Unhooking marks a callback inactive (it stops being called) while the underlying hook stays.

## Pre-hooks

Pre-hooks are intentionally NOT included in v0.2. Secure pre-hooking (taint-safely running before a Blizzard function) is risky; unsecure pre-hooks (blocking or modifying args) will land in v0.3 as `Cairn.Hooks.Pre` if demand is there.

## Error isolation

Each callback runs in `pcall`, so a single broken hook won't kill the dispatch chain. Errors route through `geterrorhandler()`.

## Sugar

```lua
Cairn.Hooks(...)  -- alias for Cairn.Hooks.Post(...)
```

## API reference

| Method | What it does |
|--------|--------------|
| `Post(name, fn)` | Post-hook a global. Returns unhook closure. |
| `Post(target, name, fn)` | Post-hook `target[name]`. Returns unhook closure. |
| `Method(target, name, fn)` | Sugar for the three-arg `Post`. |
| `Has(target, name)` | True if at least one active callback exists. |
| `Count(target, name)` | Number of active callbacks (excluding unhooked). |

## See also

- WoW API docs for [`hooksecurefunc`](https://warcraft.wiki.gg/wiki/API_hooksecurefunc) — the underlying primitive.

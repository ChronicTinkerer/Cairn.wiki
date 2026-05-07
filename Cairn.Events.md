# Cairn.Events

WoW event subscription with owner-based unsubscribe.

```lua
local unsub = Cairn.Events:Subscribe(event, handler, owner)
unsub()
Cairn.Events:UnsubscribeAll(owner)
Cairn.Events:Has(event)
```

`handler` receives the event payload args directly (not the event name first). Errors caught with `pcall` and routed to `geterrorhandler()` so a single bad subscriber can't kill the chain.

## Examples

Subscribe to a single event:

```lua
local unsub = Cairn.Events:Subscribe("PLAYER_LOGIN", function()
    print("welcome")
end, "MyAddon")
```

Unsubscribe later via the returned closure:

```lua
unsub()
```

Tear down everything an owner registered:

```lua
Cairn.Events:UnsubscribeAll("MyAddon")
```

## When to use this vs. `Cairn.Callback`

`Cairn.Events` wraps Blizzard's WoW-event system: one global subscriber list per event name (PLAYER_LOGIN, COMBAT_LOG_EVENT_UNFILTERED, etc.). Use it to react to game state.

`Cairn.Callback` (separate library) is a per-instance registry for library-to-consumer messaging: each library or object instantiates its own registry and declares custom events its consumers can subscribe to. Use it when YOUR library wants to publish events.

Different problem, different lib. They don't share code.

## ElvUI and CallbackHandler-1.0

Cairn ships a `CallbackHandler-1.0` shim at `Libs/CallbackHandler-1.0/CallbackHandler-1.0.lua`, registered at MINOR=7. This is independent of `Cairn.Events` (which uses Cairn's own dispatch). The shim exists so consumers of `LibSharedMedia-3.0`, the Cairn-Gui-* widget family, and other Ace3-style libs find a working CallbackHandler when no other addon supplies one.

The MINOR=7 choice is deliberate: it loses to ElvUI's bundled MINOR=8 when ElvUI is in the user's environment. Empirically, having Cairn's `:New` win LibStub when ElvUI is present causes ElvUI's unitframe init to race catastrophically. Don't bump the shim past 7 without testing with ElvUI enabled before and after.

## API reference

| Method | What it does |
|--------|--------------|
| `Subscribe(event, handler, owner)` | Listen for `event`. Returns unsubscribe closure. |
| `UnsubscribeAll(owner)` | Cancel every subscription owned by `owner`. |
| `Has(event)` | True if at least one subscriber exists for `event`. |

## See also

- [[Cairn.Addon]] — addons typically subscribe to `PLAYER_LOGIN` and similar through `Cairn.Addon`'s lifecycle hooks instead of registering manually.
- [[FAQ]] — for the difference between Events and Callback in more detail.

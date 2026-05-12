# Cairn.Slash

Generic slash router for any addon. Subcommands, aliases, args parsing, and auto-help.

```lua
local s = Cairn.Slash.Register("MyAddon", "/myaddon", { aliases = { "/ma" } })

s:Subcommand("config", function(rest) MyAddon:OpenConfig() end, "open config")
s:Subcommand("reset",  function() MyAddon:Reset() end, "reset everything")
s:Default(function(input) MyAddon:DefaultAction(input) end)

s:Run("config")
s:Aliases({ "/m", "/ma" })
s:PrintHelp()

local args = s:Args('hello "two words"')   -- {"hello","two words"}

Cairn.Slash.Get("MyAddon")
```

`/myaddon help` and `/myaddon ?` always print auto-help with the registered subcommands and their help text.

![Chat output after running /myaddon help with several subcommands registered, showing the auto-help formatted listing](screenshots/slash-auto-help.png)

## Args parsing

`s:Args(input)` splits input into a Lua array, respecting double-quoted segments:

```lua
s:Args('hello world')              -- {"hello", "world"}
s:Args('hello "two words"')        -- {"hello", "two words"}
s:Args('"escaped \\"quote\\""')    -- {'escaped "quote"'}
```

Useful inside subcommand handlers when the rest-string holds multiple tokens.

## Aliases

Set aliases at registration:

```lua
local s = Cairn.Slash.Register("MyAddon", "/myaddon", { aliases = { "/ma", "/m" } })
```

Or update them later:

```lua
s:Aliases({ "/ma" })       -- replace
```

All aliases share the same dispatcher and subcommands.

## Subcommands

`s:Subcommand(name, fn, helpText)` registers a name. The dispatcher matches the first whitespace-separated token of input against registered names; the rest of the input is passed to the handler as a single string.

```lua
s:Subcommand("set", function(rest)
    local key, value = rest:match("^(%S+)%s+(.+)$")
    -- ...
end, "set <key> <value>")
```

`/myaddon set scale 1.5` calls the handler with `rest = "scale 1.5"`.

## Default handler

Unmatched input falls through to the default handler if one is registered:

```lua
s:Default(function(input) MyAddon:DefaultAction(input) end)
```

If no default is registered, unmatched input prints the auto-help text.

## Introspection (MINOR 2+)

Read the registered subcommands and slashes for debug UIs:

```lua
local subs = s:GetSubcommands()  -- [{ name = "config", help = "..." }, ...]
local slashes = s:GetSlashes()   -- ["/myaddon", "/ma", "/m"]
```

Both return fresh arrays; mutations don't affect the slash object's internal state.

This API was added in `Cairn-Slash-1.0` MINOR=2 because the only path was peeking at the private `_subs` / `_slashes` tables. The Cairn-Demo Slash tab needed it.

## Programmatic dispatch

```lua
s:Run("config")        -- dispatches "config" through the same handler chain
s:Run("config foo")    -- handler gets rest = "foo"
```

Useful for testing or for one slash command invoking another.

## API reference

| Method | What it does |
|--------|--------------|
| `Cairn.Slash.Register(addonName, primary, opts?)` | Register a router. Returns the slash object. |
| `Cairn.Slash.Get(addonName)` | Look up an existing slash object. |
| `s:Subcommand(name, fn, help)` | Add a subcommand. |
| `s:Default(fn)` | Set the fallback handler for unmatched input. |
| `s:Run(input)` | Dispatch programmatically. |
| `s:Aliases(arrayOfStrings)` | Replace the alias list. |
| `s:Args(input)` | Split into tokens (quote-aware). |
| `s:PrintHelp()` | Print the auto-help text to chat. |
| `s:GetSubcommands()` | Array of `{ name, help }` (MINOR 2+). |
| `s:GetSlashes()` | Array of every slash this object responds to (MINOR 2+). |

## MINOR 16 — `:RegisterSubcommand` (locale-fallback + case-insensitive)

Sister method to `:Sub` that integrates with [[Cairn.Locale]] for non-English clients. A sub-command registered with a phrase ID matches BOTH the current-locale form AND the English form, so non-English users can follow English-language guides verbatim while typing the localized form natively in-game.

```lua
-- Locale setup
local L = Cairn.Locale:New("MyAddon")
L:Set("enUS", { resetcmd = "reset", showcmd = "show" })
L:Set("deDE", { resetcmd = "zuruecksetzen", showcmd = "zeigen" })

-- Slash registration with locale-aware sub-commands
local s = Cairn.Slash:Register("MyAddon", "/myaddon")
s:RegisterSubcommand("resetcmd", function() MyAddon:Reset() end,
                     { description = "reset everything" })
s:RegisterSubcommand("showcmd",  function() MyAddon:Show() end)
```

On a German client, BOTH `/myaddon zuruecksetzen` AND `/myaddon reset` route to the reset handler. Case-insensitive matching is automatic for these subs — the user-typed token is lowercased before lookup, but locale strings keep their consumer-declared case (German nouns stay capitalized).

### opts

| Option | What it does |
|--------|--------------|
| `description` | Auto-help text (forwarded to `:Sub`). |
| `strictLocale = true` | Register ONLY the current-locale form. English fallback skipped. |

### `opts.addonName` on `:Register`

The root node captures the consumer's addon name at `:Register` time and uses it to query [[Cairn.Locale]]. By default the addon name equals the `name` arg. Pass `opts.addonName = "OtherName"` if your Cairn-Locale instance is registered under a different name:

```lua
local s = Cairn.Slash:Register("MyAddonSlash", "/myaddon",
                               { addonName = "MyAddon" })
```

### Case-insensitive dispatch

Sub-commands registered via `:RegisterSubcommand` populate `_subsLower[name:lower()]` alongside the case-sensitive `_subs[name]`. The dispatcher tries case-sensitive lookup first, then falls back to lowercase lookup. Existing `:Sub` semantics (case-sensitive only) are preserved for backward-compat — only `:RegisterSubcommand` opts into case-insensitive matching.

## See also

- [[Cairn.Addon]] — addons typically register their slash in `OnInit`.
- [[Cairn.Locale]] — `:GetPhrase` + `:GetEnglishFallback` are the lookup methods `:RegisterSubcommand` uses.
- The `/cairn` slash itself is registered via `Cairn:RegisterSlashSub` on the umbrella, not via `Cairn.Slash.Register`. They're separate systems.

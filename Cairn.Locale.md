# Cairn.Locale

Per-addon i18n with locale fallback. Author registers per-locale string tables; Cairn picks the active locale from `GetLocale()` and falls back to a default locale (then to the key itself) for missing translations.

```lua
local L = Cairn.Locale.New("MyAddon", {
    enUS = { hello = "Hello", welcome = "Welcome back, %s!" },
    deDE = { hello = "Hallo", welcome = "Willkommen zurück, %s!" },
    frFR = { hello = "Bonjour" },  -- partial; missing keys fall back to enUS
}, { default = "enUS" })

-- Three ways to read a string:
print(L.hello)                   -- direct table access (recommended)
print(L["hello"])
print(L:Get("hello"))            -- explicit method form

-- Format strings (printf on top of Get):
print(L("welcome", playerName))  -- callable sugar
print(L:Format("welcome", playerName))
```

## Lookup chain

For each key:

1. Active locale (from `GetLocale()`) — if the key is present, use it.
2. Default locale (from `opts.default`, defaulting to `"enUS"`) — fallback.
3. The key itself — last-ditch fallback so the UI doesn't show `nil`.

A one-time warning per missing key is emitted via `Cairn.Log` (suppress with `opts.silent = true`). If the user's locale has no table at all, Cairn quietly switches the active locale to the default rather than warning on every key.

## Introspection

```lua
L:GetLocale()        -- active locale code, e.g. "deDE"
L:GetDefault()       -- fallback locale code, e.g. "enUS"
L:Has("hello")       -- true if active or default has it
L:GetMissing()       -- array of keys present in default but missing in active
                     -- (handy debug aid for translators)
```

`L:GetMissing()` is useful for translators: ship a debug command that prints the missing keys for the current locale to chat, and contributors know exactly what to fill in.

## Registry lookup

```lua
Cairn.Locale.Get("MyAddon")  -- nil if unregistered
```

## Sugar

```lua
local L = Cairn.Locale("MyAddon", locales, opts)  -- same as Cairn.Locale.New
print(L("welcome", name))                          -- same as L:Format("welcome", name)
```

## Integration with Cairn-Gui-2.0

Cairn-Gui-2.0 widget text setters (`Button.SetText`, `Label.SetText`, etc.) accept an `@namespace:key` prefix that's resolved against `Cairn.Locale`:

```lua
Gui:Acquire("Button", parent, { text = "@MyAddon:hello" })
```

The Button's text becomes `L:Get("hello")` if `Cairn.Locale.Get("MyAddon")` exists. Plain strings (no `@` prefix) pass through unchanged.

## API reference

| Method | What it does |
|--------|--------------|
| `Cairn.Locale.New(name, locales, opts?)` | Register and return a localizer. |
| `Cairn.Locale(name, locales, opts?)` | Sugar for `:New`. |
| `Cairn.Locale.Get(name)` | Look up an existing localizer. |
| `L:Get(key)` / `L[key]` | Translate a key. |
| `L:Format(key, ...)` / `L(key, ...)` | Translate + printf-format. |
| `L:Has(key)` | True if active or default locale has the key. |
| `L:GetLocale()` | Active locale code. |
| `L:GetDefault()` | Fallback locale code. |
| `L:GetMissing()` | Keys missing in active but present in default. |

## Behavior on missing keys

| Active has? | Default has? | Result |
|-------------|--------------|--------|
| yes | (any) | active locale's value |
| no | yes | default locale's value + one-time warning |
| no | no | the key itself + one-time warning |

Suppress all warnings with `opts.silent = true`.

## See also

- [[Cairn-Gui-2.0]] — widget text setters resolve `@namespace:key` prefixes through Cairn.Locale.

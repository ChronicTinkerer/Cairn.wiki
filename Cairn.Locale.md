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

## MINOR 16 — AceLocale-style `:NewLocale` write-proxy API

Sister API alongside `:New` + `L:Set` that returns a metatable-only write-proxy. Cuts source-locale-file line counts roughly in half via the auto-key-as-value shorthand.

```lua
-- enUS.lua  (default locale, auto-key-as-value)
local L = Cairn.Locale:NewLocale("MyAddon", "enUS", true)
if L then
    L["Hello"]   = true        -- becomes "Hello" via the proxy
    L["Goodbye"] = true        -- becomes "Goodbye"
    L["Custom"]  = "Custom!"   -- explicit strings still accepted
end

-- deDE.lua  (translation, explicit values)
local L = Cairn.Locale:NewLocale("MyAddon", "deDE")
if L then
    L["Hello"]   = "Hallo"
    L["Goodbye"] = "Auf Wiedersehen"
end
```

### Nil-return for non-current non-default locales

Production default: `:NewLocale` returns `nil` when the locale isn't relevant to this client. A consumer's `if L then ... end` guard bails the rest of the locale file. Skips loading 200+ translated entries per non-current locale.

The default locale ALWAYS returns the proxy (the default is canonical and needed for English-fallback lookup). The current client locale ALWAYS returns the proxy.

### Dev-mode bypass

```lua
Cairn.Locale.devMode = true  -- set BEFORE any locale file loads
```

When set, EVERY `:NewLocale` call returns a proxy regardless of current. Banks populate for every locale. Combine with `GAME_LOCALE` (see below) to force-render a specific locale during translation work — translators see their target locale live without changing the client install.

### First-definition-wins on default

The default-locale proxy's `__newindex` no-ops if the key already exists. Locale files load in any order — later-loaded files don't trample earlier definitions. Explicit `nil` writes still delete (typo correction path).

Non-default proxies overwrite as normal (translators legitimately fix their own typos).

### Missing-key modes

4th arg to `:NewLocale(app, locale, isDefault, mode)`:

| Mode | Missing-key behavior |
|------|---------------------|
| `"warn"` (default) | Returns the key as value + prints a one-time chat warning per missing key (per session). |
| `"silent"` | Returns the key as value. No print. Production-quiet. |
| `"raw"` | Returns `nil`. Consumer handles fallback. |

Mode is stored per-instance with last-call-wins. Typically the default-locale file sets the mode; translation files leave it unspecified.

### Runtime locale switching

```lua
Cairn.Locale:SetActiveLocale("frFR")  -- or :SetOverride, same thing
Cairn.Locale:GetLocale()              -- "frFR"
```

Fires `Cairn-Locale:Changed` via Cairn-Events when the effective locale moves. UIs displaying localized text can subscribe and refresh.

### GAME_LOCALE precedence

If `GAME_LOCALE` is set to a non-empty string, `Cairn.Locale:GetLocale()` returns it (after the `:SetOverride`/`:SetActiveLocale` value if set, before `GetLocale()`). Translator-tooling pattern: set `GAME_LOCALE` in your dev install before any addon loads; combine with `devMode = true` and target-locale population in `:NewLocale` proxies for live re-renders.

### API reference (MINOR 16 additions)

| Method | What it does |
|--------|--------------|
| `Cairn.Locale:NewLocale(app, locale, isDefault, mode)` | Return a write-proxy or nil. |
| `Cairn.Locale.devMode` (bool) | When true, force all `:NewLocale` calls to return proxies. |
| `Cairn.Locale:SetActiveLocale(locale)` | Alias for `:SetOverride`. |
| `Cairn.Locale:GetPhrase(app, key)` | Lib-level lookup; nil on miss (MINOR 15). |
| `Cairn.Locale:GetEnglishFallback(app, key)` | Reads only the enUS bank, regardless of current (MINOR 15). |

## See also

- [[Cairn-Gui-2.0]] — widget text setters resolve `@namespace:key` prefixes through Cairn.Locale.
- [[Cairn.Slash]] — `:RegisterSubcommand` uses `:GetPhrase` + `:GetEnglishFallback` for locale-fallback sub-command matching.

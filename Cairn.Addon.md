# Cairn.Addon

Addon lifecycle wrapper plus a single-call orchestrator that wires up everything a typical Cairn consumer wants in one line.

Two API surfaces, in increasing convenience.

## Lifecycle wrapper

Subscribes to the standard event sequence and dispatches to your handlers.

```lua
local Cairn_Addon = LibStub("Cairn-Addon-1.0")
-- equivalent shorthand once Cairn is loaded:
-- local Cairn_Addon = Cairn.Addon

local addon = Cairn_Addon:New("MyAddon")

function addon:OnInit()    end  -- on or after ADDON_LOADED for "MyAddon"
function addon:OnLogin()   end  -- on or after PLAYER_LOGIN
function addon:OnDisable() end  -- on PLAYER_LOGOUT (best-effort)

Cairn_Addon:Get("MyAddon")      -- registry lookup, returns the instance or nil
```

The **defining feature is retro-fire**: if you assign `OnInit` or `OnLogin` AFTER the matching event has already happened (load-on-demand addons, code that runs late, dev /reload paths), the handler fires immediately. No more silently-broken setup code in OnLogin.

Each handler fires at most once per session. Handler errors are caught via `geterrorhandler()` so one bad handler doesn't break dispatch for the rest. `:New(name)` is idempotent: the same name returns the same instance.

## Single-call orchestrator

`Cairn.Register` chains four phases for you: TOC metadata extraction, a Cairn-DB instance, an auto-generated Cairn-Settings panel, and companion-lib auto-wiring.

```lua
local Addon = {}

Addon.Settings = Cairn.Register("MyAddon", Addon, {
    minimap = true,        -- include the "Hide minimap button" toggle
    Gui     = true,        -- attach Cairn.Gui as Addon.Gui
    Slash   = true,        -- attach Cairn.Slash as Addon.Slash
    DB      = true,        -- attach Cairn.DB as Addon.DB
    Events  = true,        -- and so on for Hooks / Timer / Locale / Media
})

-- After Register returns:
print(Addon.Settings.AddonName)      -- "MyAddon"
print(Addon.Settings.Version)         -- "2.4.1" (from TOC ## Version)
print(Addon.Settings.NominalVersion)  -- 2       (first integer from Version)
print(Addon.Settings.AddonDBName)     -- "MyAddonDB" (auto-derived)
print(Addon.Settings.AddonNameWithIcon) -- "|T<icon>:0|t MyAddon"

Addon.Gui:Acquire("Window", ...)      -- companion libs "just exist"
Addon.Slash:RegisterChatCommand(...)
```

**SavedVariables note for orchestrator consumers:** `Cairn.Register` auto-creates a Cairn-DB instance at `<AddonName>DB`. Persistence requires `## SavedVariables: <AddonName>DB` in your addon's TOC. Without that line, the DB instance lives in memory but discards on `/reload`.

### Idempotent on tocName

Re-registration with the same `tocName` returns the existing Metadata table, not a new one. Safe to call from dev workflows that re-source files or from chained registration paths.

```lua
local md1 = Cairn.Register("MyAddon", Addon, opts)
local md2 = Cairn.Register("MyAddon", Addon, opts)
assert(md1 == md2)  -- same table, no second registration
```

### Metadata table fields

`Cairn.Register` returns a 12-field Metadata table. Eager-populated for diagnostic dumps.

| Field | Source | Example |
|-------|--------|---------|
| `AddonName` | TOC `## Title` (fallback: tocName) | `"MyAddon"` |
| `AddonNameWithSpaces` | TOC `## X-Title-With-Spaces` (fallback: AddonName) | `"My Addon"` |
| `Version` | TOC `## Version` normalized (BigWigs `@.+@` → `"Developer Build"`) | `"2.4.1"` |
| `NominalVersion` | First integer of Version | `2` |
| `Dependencies` | TOC `## Dependencies` parsed | `{"Cairn"}` |
| `OptionalDeps` | TOC `## OptionalDeps` parsed | `{"Forge"}` |
| `IconTexture` | `opts.icon` or TOC `## IconTexture` | `"Interface\\AddOns\\MyAddon\\icon.tga"` |
| `AccentColor` | `opts.accent` or TOC `## X-AccentColor` ("r g b") | `{r=0.4, g=0.6, b=1.0}` |
| `AddonDBName` | AddonName .. "DB" | `"MyAddonDB"` |
| `AddonOptionsSlashCommand` | "/" .. AddonName:lower() | `"/myaddon"` |
| `AddonTooltipName` | AddonName .. "Tooltip" | `"MyAddonTooltip"` |
| `AddonNameWithIcon` | Pre-formatted with icon escape | `"\|T<icon>:0\|t MyAddon"` |

### Auto-wiring flags

Pass any of these flags in `opts` to attach the companion lib onto your `Addon` namespace.

| Flag | Attaches | LibStub MAJOR |
|------|----------|---------------|
| `Gui` | `Addon.Gui` | `Cairn-Gui-2.0` |
| `Slash` | `Addon.Slash` | `Cairn-Slash-1.0` |
| `Events` | `Addon.Events` | `Cairn-Events-1.0` |
| `Hooks` | `Addon.Hooks` | `Cairn-Hooks-1.0` |
| `Timer` | `Addon.Timer` | `Cairn-Timer-1.0` |
| `Locale` | `Addon.Locale` | `Cairn-Locale-1.0` |
| `DB` | `Addon.DB` | `Cairn-DB-1.0` |
| `Media` | `Addon.Media` | `Cairn-Media-1.0` |

`Settings` is intentionally NOT in the flag set — `Addon.Settings` is reserved for the Metadata return value.

### Auto-options panel override

By default `Cairn.Register` creates a minimal Cairn-Settings panel containing a version header and a "Hide minimap button" toggle (the second only when `opts.minimap` is truthy). Provide your own schema via `opts.options` to override:

```lua
Cairn.Register("MyAddon", Addon, {
    options = {
        { key = "_about", type = "header", label = "MyAddon — version 2.4.1" },
        { key = "scale",  type = "range",  label = "Scale",
          min = 0.5, max = 2.0, step = 0.1, default = 1.0,
          onChange = function(v) Addon:Rescale(v) end },
    },
})
```

See [[Cairn.Settings]] for the full schema reference.

## Registry

Two registries, two concerns.

```lua
-- Lifecycle-instance registry: keyed by addon name, holds OnInit/OnLogin/OnDisable bearers.
Cairn.Addon.registry["MyAddon"]      -- the addon table from :New
Cairn.Addon:Get("MyAddon")            -- same thing, accessor form

-- Rich per-tocName registry: keyed by tocName, holds Metadata + lifecycle + DB + Settings.
local snap = Cairn.GetRegistry()      -- shallow COPY (consumer-safe to iterate)
for tocName, entry in pairs(snap) do
    print(tocName, entry.Metadata.Version)
end
```

`Cairn.GetRegistry()` returns a shallow copy — mutating the top level doesn't affect Cairn's internal state. Inner tables (Metadata, Addon, registerOptions) are still live references.

Cairn self-registers, so `snap.Cairn` always exists.

## Library-author shape

For people writing libraries (not just consumers), Cairn ships a thin wrapper around `LibStub:NewLibrary` that folds cross-cutting setup into one call.

```lua
-- In MyLib-1.0.lua, top of file:
local MyLib = Cairn.NewLibrary("MyLib-1.0", 1, {
    SetCurrent = true,   -- stashes at Cairn.CurrentLibrary
    MountAs    = "MyLib", -- also assign as _G.Cairn.MyLib
})
if not MyLib then return end  -- already loaded at this MINOR

-- ... fill in MyLib ...
```

### Submodules

The returned lib gets an injected `:NewSubmodule` method that does TWO assignments at once: a LibStub entry for cross-file consumers, AND a parent-table assignment for dotted-namespace lookups.

```lua
-- In MyLib-1.0/Button.lua:
local Button = Cairn.CurrentLibrary:NewSubmodule("Button", 1)
-- Now both work:
--   LibStub("MyLib-1.0_Button")   -- LibStub-side
--   MyLib.Button                    -- parent-table-side
```

**TOC load-order gotcha:** the submodule's file MUST appear in your TOC AFTER the parent file. Otherwise `Cairn.CurrentLibrary` either points at the wrong lib (whatever loaded last) or is nil, and `:NewSubmodule` throws a specific "Check TOC order" error.

## Lifecycle order

For your addon's first session:

1. `OnInit` — when WoW fires `ADDON_LOADED` for this addon. SavedVariables are now available.
2. `OnLogin` — `PLAYER_LOGIN`. Once per session.
3. `OnDisable` — `PLAYER_LOGOUT`. Last chance to write to SavedVariables before they're frozen.

After `/reload`:

1. `OnInit` fires again (ADDON_LOADED is re-emitted).
2. `OnLogin` does NOT fire (`/reload` doesn't re-fire PLAYER_LOGIN per WoW).
3. `OnDisable` had fired before the reload.

Cairn-Addon does NOT subscribe to `PLAYER_ENTERING_WORLD`. Wire your own listener via `Cairn.Events:Subscribe("PLAYER_ENTERING_WORLD", ...)` when you need it; that event fires for every zone change, not just login.

## Common patterns

### Initialize state in OnInit

```lua
local addon = Cairn.Addon:New("MyAddon")

function addon:OnInit()
    -- SavedVariables are loaded; safe to read/write the SV table.
    if MyAddonDB == nil then MyAddonDB = {} end
    if MyAddonDB.firstRun == nil then MyAddonDB.firstRun = time() end
end
```

### Welcome message in OnLogin

```lua
function addon:OnLogin()
    print("|cFF8888FFMyAddon|r ready.")
end
```

### Persist state in OnDisable

```lua
function addon:OnDisable()
    MyAddonDB.lastSeen = time()
end
```

### Cross-addon coordination via the registry

```lua
local other = Cairn.Addon:Get("OtherAddon")
if other then
    -- It exists; the addon is loaded and Cairn-Addon-managed.
end
```

## API reference

### Lifecycle (on the Cairn-Addon lib)

| Method | What it does |
|--------|--------------|
| `:New(name)` | Register a lifecycle object. Idempotent on name. |
| `:Get(name)` | Look up an existing instance. Nil if unregistered. |
| `addon:OnInit()` | Override. Fires on ADDON_LOADED for your addon. |
| `addon:OnLogin()` | Override. Fires on PLAYER_LOGIN. |
| `addon:OnDisable()` | Override. Fires on PLAYER_LOGOUT. |
| `.registry` | Table of `{[name] = instance, ...}`. Read-only by convention. |
| `.tocRegistry` | Table of `{[tocName] = rich entry, ...}`. Read-only by convention. |

### Orchestrator (on the `_G.Cairn` namespace)

| Function | What it does |
|----------|--------------|
| `Cairn.Register(tocName, addon, opts)` | One-call setup. Returns the 12-field Metadata. Idempotent on tocName. |
| `Cairn.GetRegistry()` | Shallow copy of the rich registry. |
| `Cairn.NewLibrary(name, version, opts)` | LibStub:NewLibrary wrapper with cross-cutting setup. |
| `Cairn.CurrentLibrary` | Last lib registered with `SetCurrent = true`. |
| `lib:NewSubmodule(subName, version, parent?)` | Mount a submodule (LibStub entry + parent-table assignment). |

### `Cairn.Register` opts

| Key | Type | Default | What it does |
|-----|------|---------|--------------|
| `minimap` | bool | false | Include the "Hide minimap button" toggle in the auto-options panel. |
| `tooltip` | bool | false | Reserved for future use. |
| `accent` | `{r,g,b}` | nil | AccentColor for the Metadata table. |
| `icon` | string | nil | IconTexture path. |
| `options` | table | (auto-generated) | Cairn-Settings schema override. |
| `dbDefaults` | table | `{profile={}}` | Cairn-DB defaults table for the auto-created DB. |
| `Gui` / `Slash` / `Events` / `Hooks` / `Timer` / `Locale` / `DB` / `Media` | bool | false | Auto-wire the named companion lib onto the consumer's addon namespace. |

## See also

- [[Cairn.Events]] — event subscription for handlers Cairn.Addon doesn't fire.
- [[Cairn.DB]] — the SavedVariables wrapper that Cairn.Register auto-creates.
- [[Cairn.Settings]] — the schema language for the auto-options panel.
- [[Cairn.Log]] — separate logging lib (no longer wired through addon:Log in v1).

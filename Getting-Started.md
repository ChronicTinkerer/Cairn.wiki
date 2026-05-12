# Getting Started

Two paths: **install Cairn as a standalone addon** (recommended for end users), or **embed it inside your addon** (recommended for authors shipping a single zip).

## Path 1: Standalone addon

1. Download from [CurseForge](https://www.curseforge.com/wow/addons/cairn), [Wago](https://addons.wago.io/addons/cairn), or [WoW Interface](https://www.wowinterface.com/downloads/info27134-Cairn.html).
2. Drop the `Cairn/` folder into your client's `Interface\AddOns\` directory:
   - Retail: `World of Warcraft\_retail_\Interface\AddOns\Cairn\`
   - MoP Classic: `World of Warcraft\_classic_\Interface\AddOns\Cairn\`
   - TBC Anniversary: `World of Warcraft\_anniversary_\Interface\AddOns\Cairn\`
   - Classic Era / Hardcore: `World of Warcraft\_classic_era_\Interface\AddOns\Cairn\`
   - Experimental PTR: `World of Warcraft\_xptr_\Interface\AddOns\Cairn\`
3. Enable Cairn in the in-game AddOns list.
4. Optionally install [LibEditMode](https://www.curseforge.com/wow/addons/libeditmode) if you want EditMode integration to work (Retail-only; no-ops on Classic).
5. After login, type `/cairn` to see available subcommands.

The published zip ships separate per-flavor builds. CurseForge picks the right one automatically. Folder content is identical; the client picks the matching `Cairn_<flavor>.toc` for its Interface number.

Any addon that depends on Cairn loads after it automatically.

## Path 2: Embedded

Drop the Cairn module files into your addon's `Libs/` directory and include them in your `.toc` BEFORE your own files. `CairnUtil/` must load first — every other Cairn lib pulls shared helpers from it. LibStub's version dedup means only the highest-version copy stays loaded even if multiple addons embed the same module.

```
MyAddon/
  MyAddon.toc
  Libs/
    LibStub/LibStub.lua
    Cairn/
      Core.lua                        -- namespace bootstrap, MUST load first
      CairnUtil/Cairn-Util.lua        -- shared helpers, MUST load second
      CairnUtil/AF_MD5.lua            -- vendored MD5 algorithm
      CairnAddon/Cairn-Addon.lua
      CairnDB/Cairn-DB.lua
      CairnEvents/Cairn-Events.lua
      CairnSlash/Cairn-Slash.lua
      CairnLocale/Cairn-Locale.lua
      CairnLog/Cairn-Log.lua
      CairnHooks/Cairn-Hooks.lua
      CairnTimer/Cairn-Timer.lua
      CairnCallback/Cairn-Callback.lua
      CairnMedia/Cairn-Media.lua
      CairnSettings/Cairn-Settings.lua
      CairnFlow/Cairn-Flow.lua
  Core.lua
```

Two non-negotiable rules for embedding: `Core.lua` (the namespace bootstrap) MUST be the first Cairn file in your TOC; `Cairn-Util.lua` MUST be the second. Every other Cairn lib pulls shared helpers from Cairn-Util at load time.

## Your first Cairn addon

![Chat output of the 25-line addon on first login: two Cairn.Log INFO lines from MyAddon](screenshots/getting-started-chat-output.png)

A complete addon: lifecycle hooks, persistent settings, a real Blizzard Settings panel entry, slash commands, printf-style logging. Under 25 lines.

```lua
-- MyAddon/Core.lua
local addonName = ...
local addon     = Cairn.Addon:New(addonName)
local log       = Cairn.Log:New(addonName)

local db        = Cairn.DB:New("MyAddonDB", {
    profile = { scale = 1.0, enabled = true },
})

local settings  = Cairn.Settings:New(addonName, db, {
    { key = "enabled", type = "toggle", default = true, label = "Enabled" },
    { key = "scale",   type = "range",  default = 1.0,
      min = 0.5, max = 2.0, step = 0.1, label = "Scale" },
})

local slash     = Cairn.Slash:Register(addonName, "/myaddon")
slash:Sub("config", function() settings:Open() end, "open settings")

function addon:OnInit()  log:Info("init: SVs ready") end
function addon:OnLogin() log:Info("welcome back, scale=%s", tostring(db.profile.scale)) end
```

The `Cairn.X:Method(...)` form is the namespace style and is the recommended consumer surface. The equivalent direct form is `LibStub("Cairn-Addon-1.0"):New(...)`.

### One-call alternative: `Cairn.Register`

The 25-line example above wires each lib explicitly. For typical addons the same setup collapses into a single call:

```lua
local addonName = ...
local Addon     = {}

Addon.Settings = Cairn.Register(addonName, Addon, {
    minimap = false,
    Slash   = true,    -- Addon.Slash = Cairn.Slash
    DB      = true,    -- Addon.DB    = Cairn.DB
    Events  = true,    -- Addon.Events = Cairn.Events
    options = {
        { key = "enabled", type = "toggle", default = true,  label = "Enabled" },
        { key = "scale",   type = "range",  default = 1.0,   label = "Scale",
          min = 0.5, max = 2.0, step = 0.1 },
    },
})

local addon = Cairn.Addon:Get(addonName)
function addon:OnInit()  print("init") end
function addon:OnLogin() print("welcome") end
```

`Cairn.Register` creates the Cairn-DB instance, registers a Cairn-Settings panel, auto-wires companion libs as `Addon.<Flag>`, and returns a 12-field Metadata table. See [[Cairn.Addon]] for the full reference.

Your `.toc` needs:

```
## Interface: 120005
## Title: MyAddon
## SavedVariables: MyAddonDB
## Dependencies: Cairn

Core.lua
```

## Critical: don't read `db.profile` at file scope

WoW loads SavedVariables AFTER your addon's `.lua` files execute, but BEFORE `ADDON_LOADED` fires. Reading `db.profile` at file scope causes the lib to lazy-init while `_G[svName]` is still nil; it builds an empty table, pins the wrapper to it, and WoW then overwrites `_G[svName]` with the on-disk data — leaving your wrapper orphaned. Symptom: settings appear to save but vanish after `/reload`.

Defer the first access to `OnInit`:

```lua
local db = Cairn.DB:New("MyAddonDB", { profile = {...} })
ns.db = db
-- Do NOT read db.profile here.

local addon = Cairn.Addon:New("MyAddon")
function addon:OnInit()
    local _ = db.profile          -- safe: SVs are loaded
    if db.profile.foo == nil then db.profile.foo = {} end
end
```

## Confirming a working install

The Cairn repo ships a `CairnDemo` sub-addon at `Cairn/SubAddons/CairnDemo/`. Enable it in the AddOns list, then:

- `/cairndemo smokes` — opens the button-driven smoke runner (1000+ assertions across every Cairn-X-1.0 lib in a scrollable window).
- `/cairndemo gui` — pops a visible window with a clicky button, confirming the Cairn-Gui-2.0 stack + Theme-Default loaded.

CairnDemo's source also doubles as a reference implementation for new consumers.

## Next steps

- [[Library Index|Lib-Index]] for the full surface.
- [[FAQ]] for common gotchas.
- The [README](https://github.com/ChronicTinkerer/cairn/blob/main/README.md) for the marketing-friendly tour.

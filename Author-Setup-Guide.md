# Author Setup Guide

Step-by-step setup instructions for every Cairn module. Use the table of contents to jump to the module you need; each section is self-contained.

For pure-reference docs (full API tables, advanced topics) see the per-module pages linked from each section header. This page is the **how-do-I-wire-this-up** companion.

## Table of contents

**Foundation (read first):**

- [[Author Setup Guide#prerequisites|Prerequisites: LibStub, .toc, dependencies]]
- [[Author Setup Guide#standalone-vs-embedded-mode|Standalone vs embedded mode]]
- [[Author Setup Guide#minimal-cairn-addon|Minimal Cairn addon (the 25-line baseline)]]

**Per-module setup (rewritten `-1.0` libs):**

- [[Author Setup Guide#cairnaddon-setup|Cairn.Addon]]
- [[Author Setup Guide#cairndb-setup|Cairn.DB]]
- [[Author Setup Guide#cairnslash-setup|Cairn.Slash]]
- [[Author Setup Guide#cairnevents-setup|Cairn.Events]]
- [[Author Setup Guide#cairnlocale-setup|Cairn.Locale]]
- [[Author Setup Guide#cairnlog-setup|Cairn.Log]]
- [[Author Setup Guide#cairnlogwindow-setup|Cairn.LogWindow]]
- [[Author Setup Guide#cairnhooks-setup|Cairn.Hooks]]
- [[Author Setup Guide#cairntimer-setup|Cairn.Timer]]
- [[Author Setup Guide#cairnmedia-setup|Cairn.Media]]
- [[Author Setup Guide#cairnsettings-setup|Cairn.Settings]]

> **Note:** sections in this guide for `Cairn.Sequencer`, `Cairn.FSM`, `Cairn.Comm`, `Cairn.Deque`, and `Cairn.EditMode` describe libs that were cut from the rewrite's initial scope (per `.dev/docs/OBJECTIVES.md`) and no longer ship. They remain below for historical reference until each is either reintroduced when a real consumer needs it or removed from this guide. Treat their setup instructions as outdated.

**Widget toolkit:**

- [[Author Setup Guide#cairn-gui-20-setup|Cairn-Gui-2.0]]

---

## Prerequisites

Cairn ships as a normal WoW addon. You can either depend on the standalone addon (your users install Cairn separately) or embed Cairn's modules inside your own addon's `Libs/` folder.

**Required for any setup:**

- Your addon needs a `.toc` manifest with the right Interface number for the WoW client you target. Cairn supports Retail (`120005`), MoP Classic (`50503`), TBC Anniversary (`20505`), Classic Era / Hardcore (`11508`), and Experimental PTR (`120007`).
- LibStub must be loaded before any Cairn module. If you embed Cairn, drop `Libs/LibStub/LibStub.lua` in. If you depend on the standalone Cairn addon, it ships LibStub.

**Per-module prerequisites:**

Some Cairn modules depend on other Cairn modules (e.g. `Cairn.Addon` requires `Cairn.Events`). Each section below calls out its specific prereqs.

---

## Standalone vs embedded mode

Decide once, up-front. Both modes expose the same `Cairn.X` API; the difference is how Cairn ships to users.

### Standalone (recommended for most consumer addons)

Add a hard dependency in your `.toc`:

```
## Dependencies: Cairn
```

Your users install Cairn separately (from CurseForge / Wago / WoW Interface). WoW loads Cairn first, then your addon. You don't ship any Cairn files.

### Embedded (recommended if you ship a single zip and don't want a runtime dependency)

Drop the Cairn modules you use into your addon's `Libs/` folder. List them in your `.toc` BEFORE your own files.

```
MyAddon/
  MyAddon.toc
  Libs/
    LibStub/LibStub.lua
    Cairn/
      Cairn.lua
      CairnEvents/Cairn-Events-1.0.lua
      CairnLog/Cairn-Log-1.0.lua
      CairnDB/Cairn-DB-1.0.lua
      CairnSettings/Cairn-Settings-1.0.lua
      CairnAddon/Cairn-Addon-1.0.lua
      CairnSlash/Cairn-Slash-1.0.lua
      CairnEditMode/Cairn-EditMode-1.0.lua    -- optional; needs LibEditMode
  Core.lua
```

LibStub's version dedup means only the highest-version copy of each module stays loaded even if multiple addons embed the same module. Different addons can ship different MINOR versions safely.

**Do NOT embed `CairnStandalone/Cairn-Standalone-1.0.lua`.** It's only meant for the standalone Cairn addon (it wires SavedVariables and the `/cairn log` slash router).

For the rest of this guide, examples assume **standalone mode** (`## Dependencies: Cairn` in your `.toc`). If you embed, the only difference is that you list each module's `.lua` file in your `.toc` instead of declaring a dependency.

---

## Minimal Cairn addon

Before diving into per-module setup, here's the baseline a typical Cairn addon starts from. Every module section below assumes you already have this skeleton in place.

`MyAddon/MyAddon.toc`:

```
## Interface: 120005
## Title: MyAddon
## SavedVariables: MyAddonDB
## Dependencies: Cairn

Core.lua
```

`MyAddon/Core.lua`:

```lua
local addonName = ...
local addon     = Cairn.Addon.New(addonName)
local log       = addon:Log()

function addon:OnInit()
    log:Info("init: SVs ready")
end

function addon:OnLogin()
    log:Info("welcome back")
end
```

That's a complete Cairn addon: lifecycle hooks fire, log lines appear in chat, SavedVariables are wired (even though the addon doesn't use them yet). Build the rest by adding modules from the sections below.

---

## Cairn.Events setup

> **Reference:** [[Cairn.Events]] · **Status:** v0.1

### Step 1: Confirm the dependency

`Cairn.Events` is a v0.1 module loaded by both standalone and embedded modes. No extra `.toc` line needed if you already have `## Dependencies: Cairn` (standalone) or `CairnEvents/Cairn-Events-1.0.lua` in your embedded list.

### Step 2: Subscribe to a WoW event

```lua
local unsub = Cairn.Events:Subscribe("PLAYER_LOGIN", function()
    print("welcome")
end, addonName)
```

The handler receives the event payload args directly (no event-name prefix). Errors caught with `pcall` so a single bad subscriber can't kill the chain.

### Step 3: Unsubscribe when you're done

Two ways:

```lua
unsub()                                    -- single subscription
Cairn.Events:UnsubscribeAll(addonName)     -- everything you registered under this owner
```

Use `UnsubscribeAll` in shutdown paths or when toggling a feature off.

### Step 4: Verify it works

```
/run Cairn.Events:Subscribe("CHAT_MSG_SAY", function(msg, sender) print(sender, ":", msg) end, "Test")
```

Type something in /say in-game; the chat handler fires.

### Common patterns

- **Per-module owner string.** Pass `addonName` (or `MyModule.id`) consistently so `UnsubscribeAll` covers everything from that source.
- **Gate by event payload.** Subscribe broadly, filter inside the handler. WoW only fires the event once per game-tick regardless of subscriber count, so the cost is in your handler.
- **Don't use this for library-to-consumer events.** That's `Cairn.Callback`, not `Cairn.Events`. See the FAQ.

### Gotchas

- Most addons use `Cairn.Addon`'s lifecycle hooks (`OnInit`, `OnLogin`, `OnEnter`, `OnLogout`) instead of subscribing to `ADDON_LOADED` / `PLAYER_LOGIN` / `PLAYER_ENTERING_WORLD` / `PLAYER_LOGOUT` directly. Skip a level of plumbing.
- Subscribe before the event fires. Subscribing to `PLAYER_LOGIN` after login already happened means your handler never runs.

---

## Cairn.Log setup

> **Reference:** [[Cairn.Log]] · **Status:** v0.1

### Step 1: Confirm the dependency

Standalone: covered by `## Dependencies: Cairn`. Embedded: include `CairnLog/Cairn-Log-1.0.lua` in your `.toc`.

### Step 2: Get a logger for your addon

```lua
local log = Cairn.Log("MyAddon")
```

Repeat calls with the same source string return the same logger instance. If you're using `Cairn.Addon`, prefer `addon:Log()` instead of calling `Cairn.Log` directly — same instance, but cached on the addon object.

### Step 3: Emit lines at the right level

```lua
log:Trace("noisy detail: x=%d, y=%d", x, y)   -- hidden by default
log:Debug("subscribed to %d events", n)        -- hidden by default
log:Info("loaded v%s", version)                -- shown + chat-echoed
log:Warn("config key %q deprecated", k)        -- shown
log:Error("parse failed: %s", err)             -- shown
```

Format args use `printf` semantics. Format errors are caught: a malformed format string emits the raw text plus `[LOG FORMAT ERROR: ...]` rather than throwing.

### Step 4: Wire it into your addon's lifecycle

```lua
local addon = Cairn.Addon.New(addonName)
local log   = addon:Log()

function addon:OnInit()  log:Info("init: SVs ready") end
function addon:OnLogin() log:Info("welcome back") end
```

### Step 5: Verify it works

```
/run Cairn.Log("Test"):Info("hello at %s", date("%H:%M:%S"))
```

Then `/cairn log` (in standalone mode) opens [[Cairn.LogWindow]] and you see the line.

### Common patterns

- **Bump per-source verbosity for debugging.** `log:SetLevel("DEBUG")` raises this source's cutoff without affecting other addons. `log:ClearLevel()` reverts to the global level.
- **Persist log entries to SavedVariables.** Standalone mode does this automatically (`Cairn-Standalone-1.0` wires `CairnLogSV`). Embedded users wire their own:
  ```lua
  function addon:OnLogout()
      MyAddonDB.cairnLog = Cairn.Log:DumpToSV()
  end
  function addon:OnInit()
      if MyAddonDB.cairnLog then Cairn.Log:LoadFromSV(MyAddonDB.cairnLog) end
  end
  ```

### Gotchas

- INFO is chat-echoed by default; high-frequency INFO lines spam chat. Use DEBUG or TRACE for noisy details.
- Buffer is a fixed-size ring (default 1000 entries). Older entries fall off; if you need historical archival, dump to SVs more frequently or bump the buffer with `Cairn.Log:SetBufferSize(N)`.

---

## Cairn.LogWindow setup

> **Reference:** [[Cairn.LogWindow]] · **Status:** v0.1 (current default is v2)

### Step 1: Confirm the dependency

Standalone: included automatically. Embedded: include `CairnLog/Cairn-Log.lua` plus the full v2 stack (`Cairn-Gui/...` + `CairnLogWindow-2.0/Cairn-LogWindow-2.0.lua`). The standalone Cairn-LogWindow-1.0 variant has been removed; the v2 version is the only shipped log window.

You also need the Cairn-Gui-2.0 family loaded; see the [[#cairn-gui-20-setup|Cairn-Gui-2.0 setup section]] below.

### Step 2: Open the window

In standalone mode:

```
/cairn log
```

Programmatically:

```lua
Cairn.LogWindow:Toggle()
Cairn.LogWindow:Show()
Cairn.LogWindow:Hide()
```

### Step 3: Apply filters from code (optional)

```lua
Cairn.LogWindow:SetMinLevel("DEBUG")
Cairn.LogWindow:SetSourceFilter("MyAddon")
Cairn.LogWindow:SetSearch("config")
```

In v2 these calls also update the inline toolbar dropdowns/edit-box live.

### Step 4: Verify it works

Make sure `Cairn.Log` has emitted at least one entry, then run `/cairn log`. The window appears with the entry visible. Toggle the level dropdown; entries below the cutoff disappear.

![Cairn-LogWindow-2.0 with the Level dropdown set to DEBUG, Source narrowed to MyAddon, and a substring search applied](screenshots/log-window-filtered.png)

### Common patterns

- **Default the source filter to your addon.** When you ship your own debug command, narrow the LogWindow to your source automatically:
  ```lua
  slash:Subcommand("debug", function()
      Cairn.LogWindow:SetSourceFilter(addonName)
      Cairn.LogWindow:Show()
  end)
  ```
- **Persist LogWindow state.** Storing `lib.minLevel`, `lib.sourceFilter`, `lib.searchText` in SavedVariables and re-applying on `OnInit` survives `/reload`.

### Gotchas

- v2 `Cairn.LogWindow` default size is 720x420 with no drag-to-resize handle. `:SetSize` works programmatically.
- v2 strata is `DIALOG` (one tier above v2 Window's default `HIGH`) so the window layers above any consumer Window. If your own code uses `DIALOG`, the LogWindow may render below it — bump yours to `FULLSCREEN_DIALOG` or close the LogWindow first.

---

## Cairn.DB setup

> **Reference:** [[Cairn.DB]] · **Status:** v0.1

### Step 1: Declare SavedVariables in your `.toc`

```
## SavedVariables: MyAddonDB
```

The name must match exactly between the `.toc` line and the `Cairn.DB.New` call.

### Step 2: Create the wrapper at file scope

```lua
local db = Cairn.DB.New("MyAddonDB", {
    defaults = {
        profile = { scale = 1.0, enabled = true },
        global  = { dataVersion = 1 },
    },
    profileType = "char",  -- "char" (default) | "default"
})
ns.db = db   -- expose to other files in your addon
```

`profileType = "char"` gives one profile per character (default). `"default"` shares one profile across the account.

### Step 3: DEFER the first read of `db.profile` to OnInit

This is the most important rule. WoW loads SavedVariables AFTER your `.lua` files execute, but BEFORE `ADDON_LOADED` fires. Reading `db.profile` at file scope orphans the wrapper.

```lua
local addon = Cairn.Addon.New(addonName)

function addon:OnInit()
    -- safe: SavedVariables are loaded
    if db.profile.foo == nil then db.profile.foo = {} end
end
```

**Symptom of getting this wrong:** settings appear to save but vanish after `/reload`.

### Step 4: Read and write the profile

```lua
print(db.profile.scale)      -- read
db.profile.scale = 1.5       -- write (auto-persists)
```

Mutations to `db.profile` / `db.global` / `db.char` persist automatically on logout. No save call needed.

### Step 5: Verify it works

```lua
function addon:OnInit()
    log:Info("scale on load = %s", tostring(db.profile.scale))
    db.profile.scale = (db.profile.scale or 1.0) + 0.1
    log:Info("scale after bump = %s", tostring(db.profile.scale))
end
```

`/reload` and confirm the second log line increments each time. If it stays the same, you're hitting the file-scope read bug.

### Common patterns

- **Profile management slash command:**
  ```lua
  slash:Subcommand("profile", function(rest)
      if rest ~= "" then db:SetProfile(rest)
      else log:Info("current: %s", db:GetCurrentProfile()) end
  end)
  ```
- **React to profile changes:**
  ```lua
  db:OnProfileChanged(function(newName, oldName)
      log:Info("profile %s -> %s", oldName, newName)
      MyAddon:Reapply()
  end, addonName)
  ```

### Gotchas

- **Defaults are NOT retroactive.** Existing profiles are not auto-updated when you ship new defaults. Either tolerate missing keys (`db.profile.theme or "dark"`) or call `:ResetProfile()`.
- **Defaults are deep-copied.** Mutating `db.profile.x.y` won't accidentally mutate the defaults table.

---

## Cairn.Settings setup

> **Reference:** [[Cairn.Settings]] · **Status:** v0.1

### Step 1: Confirm prerequisites

Requires `Cairn.DB` (passed in as the second arg) and `Cairn.Events` (used internally). Both load automatically in standalone mode.

### Step 2: Define your schema

```lua
local schema = {
    { key = "h_general", type = "header", label = "General" },
    { key = "enabled",   type = "toggle", default = true,  label = "Enabled" },
    { key = "scale",     type = "range",  default = 1.0,
      min = 0.5, max = 2.0, step = 0.1, label = "Scale" },
    { key = "anchor",    type = "dropdown", default = "TOPLEFT", label = "Anchor",
      choices = { TOPLEFT = "Top Left", TOPRIGHT = "Top Right" } },
}
```

Schema types: `header`, `toggle`, `range`, `dropdown`, `anchor`, `text`, `color`, `keybind`. The last three are storage-only (no Blizzard panel widget; addon owns the UI).

### Step 3: Create the settings object

```lua
local settings = Cairn.Settings.New(addonName, db, schema)
```

This validates the schema, seeds defaults into `db.profile` for any keys currently nil, and registers an entry in Blizzard's modern Settings panel.

### Step 4: Wire change reactions

Two ways. Per-entry inline callback:

```lua
{ key = "scale", type = "range", default = 1.0, min = 0.5, max = 2.0,
  step = 0.1, label = "Scale",
  onChange = function(value, oldValue) MyAddon:Rescale(value) end },
```

Or programmatic subscription:

```lua
settings:OnChange("scale", function(value, oldValue) MyAddon:Rescale(value) end, addonName)
```

Both fire (the schema-level callback first, then subscribers).

### Step 5: Open the panel from a slash command

```lua
slash:Subcommand("config", function() settings:Open() end, "open settings")
slash:Default(function() settings:Open() end)  -- /myaddon with no args
```

For the Cairn-Gui-2.0-rendered standalone panel (renders every type including text/color/keybind):

```lua
settings:OpenStandalone()
```

### Step 6: Verify it works

`/myaddon config` (or whatever you wired) opens Blizzard's Settings → AddOns → MyAddon. Toggle the checkbox; `db.profile.enabled` flips. `/reload` and the new value persists.

![Blizzard Settings panel with a MyAddon entry showing toggle, range, and dropdown rows from the schema](screenshots/settings-blizzard-panel.png)

For the standalone Cairn-Gui-2.0-rendered panel (renders every type, including `text`, `color`, `keybind`):

![Cairn-SettingsPanel-2.0 standalone panel rendering all 8 schema types in one window](screenshots/settings-standalone-panel.png)

### Common patterns

- **Owned UI for storage-only types.** `text`, `color`, and `keybind` don't render a Blizzard panel widget. Build your own:
  ```lua
  -- color: open ColorPickerFrame and write back via :Set
  ColorPickerFrame:SetupColorPickerAndShow({
      r = c.r, g = c.g, b = c.b,
      swatchFunc = function()
          local r, g, b = ColorPickerFrame:GetColorRGB()
          settings:Set("accent", { r = r, g = g, b = b })
      end,
  })
  ```
- **Nest sub-panels via header rows.** Multiple `header` entries split the panel into visual sections. Useful for big schemas.

### Gotchas

- The `anchor` type does NOT seed `db.profile` — LibEditMode persists position via Blizzard's EditMode SavedVariables.
- On Vanilla 1.15.x and TBC Anniversary 2.5.5, the modern Settings API is partial. `Cairn.Settings.New` returns a Get/Set/OnChange-only stub on those flavors. Treat `:Open()` as best-effort there.

---

## Cairn.Addon setup

> **Reference:** [[Cairn.Addon]] · **Status:** v0.1

### Step 1: Confirm the dependency

Requires `Cairn.Events` (loaded automatically when you depend on Cairn).

### Step 2: Register your addon

```lua
local addonName = ...        -- the addon name from WoW's vararg
local addon = Cairn.Addon.New(addonName)
```

Returns a lifecycle object. Subsequent `Cairn.Addon.Get(addonName)` calls return the same object for cross-file access.

### Step 3: Override the lifecycle hooks you need

```lua
function addon:OnInit()
    -- ADDON_LOADED for your addon. SVs are now available.
end

function addon:OnLogin()
    -- PLAYER_LOGIN. Once per session.
end

function addon:OnEnter(isLogin, isReload)
    -- PLAYER_ENTERING_WORLD. Multiple times: login, zone change, /reload.
end

function addon:OnLogout()
    -- PLAYER_LOGOUT. Last chance to write SVs.
end
```

Hooks that aren't defined are skipped. ADDON_LOADED is filtered to your addon name automatically. Errors caught with `pcall` so a single bad hook doesn't kill subsequent hooks.

### Step 4: Use the cached logger

```lua
local log = addon:Log()   -- lazy, cached Cairn.Log(addonName)
log:Info("hi")
```

### Step 5: Verify it works

```lua
function addon:OnInit()  log:Info("OnInit fired") end
function addon:OnLogin() log:Info("OnLogin fired") end
function addon:OnEnter(isLogin, isReload)
    log:Info("OnEnter fired (isLogin=%s, isReload=%s)",
        tostring(isLogin), tostring(isReload))
end
```

`/reload` and watch the log entries fire in order.

### Common patterns

- **Initialize derived state in OnInit.** SavedVariables are available; build any caches keyed off persisted data here.
- **Welcome message in OnLogin.** Once per session.
- **Zone reactions in OnEnter.** `isLogin` and `isReload` let you distinguish the first fire from later ones.
- **Save derived state in OnLogout.** Last chance before WoW freezes SavedVariables.

### Gotchas

- **OnLogin does NOT fire after `/reload`** — only `OnInit` and `OnEnter` (with `isReload = true`) re-fire on reload. If you put session-init logic in `OnLogin`, it's missed on reload.
- The `addon` object is a regular Lua table; you can stash arbitrary fields on it (`addon.cache`, `addon.frame`) for cross-file access via `Cairn.Addon.Get`.

---

## Cairn.Slash setup

> **Reference:** [[Cairn.Slash]] · **Status:** v0.1

### Step 1: Confirm the dependency

No Cairn module dependencies. Standalone-loaded by default.

### Step 2: Register your slash command

```lua
local slash = Cairn.Slash.Register(addonName, "/myaddon", {
    aliases = { "/ma", "/m" },   -- optional
})
```

Returns a slash object. `Cairn.Slash.Get(addonName)` returns the same object for cross-file access.

### Step 3: Add subcommands

```lua
slash:Subcommand("config", function(rest) MyAddon:OpenConfig() end, "open config")
slash:Subcommand("reset",  function() db:ResetProfile() end, "reset to defaults")
```

`/myaddon help` and `/myaddon ?` always print auto-help with the registered subcommands and their help text.

### Step 4: Add a default handler (optional)

```lua
slash:Default(function(input) settings:Open() end)
```

Unmatched input falls through to the default. If no default is registered, unmatched input prints the auto-help text.

### Step 5: Parse multi-token input

```lua
slash:Subcommand("set", function(rest)
    local args = slash:Args(rest)
    local key, value = args[1], args[2]
    -- ...
end)
```

`:Args` is quote-aware: `'hello "two words"'` parses to `{"hello", "two words"}`.

### Step 6: Verify it works

```
/myaddon
/myaddon help
/myaddon config
```

The first two should print the auto-help text. The third should fire your config handler.

![Chat output of /myaddon help showing the auto-help listing with config, reset, and other registered subcommands](screenshots/slash-auto-help.png)

### Common patterns

- **Register slash in OnInit, not at file scope.** SavedVariables-derived state isn't ready at file scope; if your handler needs `db.profile`, register the slash from `OnInit`.
- **Cross-addon dispatch:**
  ```lua
  Cairn.Slash.Get("OtherAddon"):Run("config")
  ```
  Fires the other addon's `config` subcommand programmatically.

### Gotchas

- Don't collide with well-known slashes (`/say`, `/raid`, `/cast`, etc.). WoW registers system slashes first.
- The `/cairn` slash itself is the umbrella's slash router (`Cairn:RegisterSlashSub(name, fn, helpText)`), NOT a `Cairn.Slash.Register` call. They're separate systems.

---

## Cairn.EditMode setup

> **Reference:** [[Cairn.EditMode]] · **Status:** v0.2

### Step 1: Make sure LibEditMode is available

Cairn does NOT vendor LibEditMode. Users install it separately (CurseForge: [LibEditMode](https://www.curseforge.com/wow/addons/libeditmode)). Your `.toc` should declare it as an optional dep:

```
## OptionalDeps: LibEditMode
```

If LibEditMode isn't loaded, `Cairn.EditMode:IsAvailable()` returns false; `Register` returns false; nothing else breaks.

### Step 2: Make sure your frame has a name

Anonymous frames (`CreateFrame("Frame", nil, parent)`) won't work. Edit Mode persists position by frame name.

```lua
local f = CreateFrame("Frame", "MyAddonFrame", UIParent, "BackdropTemplate")
```

### Step 3: Register the frame

Most consumers should use the `anchor` schema type in [[Cairn.Settings]] instead of calling `:Register` directly:

```lua
{ key = "framePos", type = "anchor", label = "Frame position",
  frame = MyAddonFrame,
  default = { point = "CENTER", x = 0, y = 0 },
  onChange = function() MyAddon:Reanchor() end },
```

For direct registration (when you need finer control):

```lua
Cairn.EditMode:Register(MyAddonFrame, {
    point = "CENTER", x = 0, y = 0,
}, function(frame, point, x, y)
    MyAddon:OnFrameMoved(point, x, y)
end, addonName)
```

### Step 4: Open Edit Mode from a slash (optional)

```lua
slash:Subcommand("edit", function() Cairn.EditMode:Open() end, "open Edit Mode")
```

### Step 5: Verify it works

`/myaddon edit` (or whatever slash) opens Blizzard's Edit Mode panel. Drag your frame; the position persists across `/reload`.

![Edit Mode active in Retail with a MyAddon frame highlighted (blue selection outline) and the Edit Mode side panel visible](screenshots/edit-mode-frame.png)

### Common patterns

- **Lock layout when not in Edit Mode.** Many addons want their frame static during normal play. LibEditMode handles this for you when you go through the `anchor` schema.
- **Combine with `Cairn.Settings`.** The `anchor` schema type IS the recommended way to participate in Edit Mode; direct `:Register` is for cases where you don't want a Settings panel entry.

### Gotchas

- **No-ops on Classic flavors.** Edit Mode is Retail-only. `IsAvailable()` returns false on MoP Classic / TBC Anniversary / Vanilla. Your code should still call `:Register` (it returns false harmlessly) and provide a manual fallback (e.g., a `/myaddon move` slash that calls `frame:StartMoving`).
- LibEditMode vendors its own SavedVariables; the position you register doesn't go in YOUR `db.profile`.

---

## Cairn.Locale setup

> **Reference:** [[Cairn.Locale]] · **Status:** v0.2

### Step 1: Confirm the dependency

No Cairn module dependencies (`Cairn.Log` is used softly for missing-key warnings; not required).

### Step 2: Build your locale tables

```lua
local L = Cairn.Locale.New(addonName, {
    enUS = { hello = "Hello", welcome = "Welcome back, %s!" },
    deDE = { hello = "Hallo", welcome = "Willkommen zurück, %s!" },
    frFR = { hello = "Bonjour" },  -- partial; missing keys fall back to enUS
}, { default = "enUS" })
```

The active locale comes from `GetLocale()`. Missing keys fall back to the default locale, then to the key itself.

### Step 3: Use translations in your code

Three equivalent reads:

```lua
print(L.hello)         -- direct table access (recommended)
print(L["hello"])
print(L:Get("hello"))
```

Format strings:

```lua
print(L("welcome", playerName))   -- callable sugar
print(L:Format("welcome", playerName))
```

### Step 4: Use translations in Cairn-Gui-2.0 widgets

Widget text setters accept an `@namespace:key` prefix that resolves through your registered locale:

```lua
Gui:Acquire("Button", parent, { text = "@MyAddon:hello" })
```

Plain strings (no `@` prefix) pass through unchanged.

### Step 5: Verify it works

```lua
log:Info("hello = %s", L.hello)
```

Then change client locale via `/console reloadui` workflows or a different installed client and confirm the right table fires.

### Common patterns

- **Per-translator debug command.** `L:GetMissing()` returns keys present in the default locale but missing in the active one. Useful for translators:
  ```lua
  slash:Subcommand("missing", function()
      for _, key in ipairs(L:GetMissing()) do print(key) end
  end)
  ```

### Gotchas

- **First missing-key access logs a warning.** Suppress with `opts.silent = true` if you want clean logs.
- **Don't forget the `default` opt.** If you don't pass one and the user's locale has no table, every key falls through to the literal key string. Setting `default = "enUS"` is the safe choice.

---

## Cairn.Hooks setup

> **Reference:** [[Cairn.Hooks]] · **Status:** v0.2

### Step 1: Confirm the dependency

No Cairn module dependencies.

### Step 2: Post-hook a global function (two-arg form)

```lua
local unhook = Cairn.Hooks.Post("seterrorhandler", function(newHandler)
    -- runs after seterrorhandler(newHandler), with the same args
end)
```

### Step 3: Post-hook a method on a frame or table (three-arg form)

```lua
Cairn.Hooks.Post(SomeFrame, "Show", function(self) print("shown") end)
-- or sugar:
Cairn.Hooks.Method(SomeFrame, "Show", function(self) ... end)
```

### Step 4: Unhook later (mark inactive)

```lua
unhook()
```

The underlying secure hook stays for the session (`hooksecurefunc` cannot be undone), but your callback flips inactive and stops being called.

### Step 5: Verify it works

```
/run Cairn.Hooks.Post(GameTooltip, "Show", function() print("tooltip shown") end)
```

Hover over any item; the chat line fires every time the tooltip shows.

### Common patterns

- **Multiple addons hooking the same function.** Cairn installs one underlying secure hook per `(target, name)` and dispatches to all callbacks. No stomping; no chain-of-wraps growth.
- **Inspect existing hooks:**
  ```lua
  Cairn.Hooks.Has(_G, "seterrorhandler")    -- true if at least one active
  Cairn.Hooks.Count(SomeFrame, "Show")      -- number of active callbacks
  ```

### Gotchas

- **Post-hooks only.** v0.2 doesn't ship pre-hooks; secure pre-hooking is risky. v0.3 may add `Cairn.Hooks.Pre` if demand shows up.
- **Errors in your callback are pcall-trapped.** They don't kill the dispatch chain, but they DO route through `geterrorhandler()` so the error surfaces (BugSack/!BugGrabber will catch them). Don't rely on a hook silently swallowing errors.

---

## Cairn.Sequencer setup

> **Reference:** [[Cairn.Sequencer]] · **Status:** v0.2

### Step 1: Confirm the dependency

No Cairn module dependencies (`Cairn.Log` is used for step-error logging).

### Step 2: Define your steps

```lua
local seq = Cairn.Sequencer.New({
    function(s) return playerInZone("Westfall")  end,  -- truthy => advance
    function(s) return questAccepted(123)        end,
    function(s) return mobsKilled(8)             end,
    function(s) return questTurnedIn(123)        end,
}, {
    resetWhen  = function() return playerLeftZone() end,
    abortWhen  = function() return questAbandoned() end,
    onStep     = function(seq, idx, fn) print("done step", idx) end,
    onComplete = function(seq) print("guide done!") end,
})
```

Each step is a function that returns truthy to advance and falsy to retry on the next tick.

### Step 3: Drive it from a ticker

```lua
Cairn.Timer:NewTicker(0.25, function() seq:Execute() end, addonName)
```

`:Execute` checks `abortWhen` and `resetWhen` first, then runs the current step.

### Step 4: Subscribe to lifecycle events

```lua
local unsub = seq:OnStep(function(seq, idx, fn) ... end)
seq:OnComplete(fn)
seq:OnAbort(fn)
seq:OnReset(fn)
```

Subscribers compose with the inline option callbacks (both fire).

### Step 5: Verify it works

```lua
local seq = Cairn.Sequencer.New({
    function() return true end,
    function() return true end,
    function() return true end,
})
seq:Execute(); seq:Execute(); seq:Execute()
print(seq:Status())   -- "complete"
```

### Common patterns

- **Quest guide steps.** Each step checks a quest condition (zone, accepted, killed, turned-in). Drive from `Cairn.Timer:NewTicker(0.25, ...)`.
- **Preflight checks.** Validate environment (saved variables loaded, dependencies present, frames built) before showing UI.
- **Tutorial steps.** `onStep` callback drives the tutorial UI to the next stage.

### Gotchas

- **Aborted sequencers stay aborted until `:Reset()`.** They don't auto-recover when `abortWhen` flips back to false.
- **Step errors are pcall-trapped.** A throwing step is treated as falsy (don't advance) and the error logs. The run continues; it doesn't blow up.

---

## Cairn.Timer setup

> **Reference:** [[Cairn.Timer]] · **Status:** v0.2

### Step 1: Confirm the dependency

No Cairn module dependencies. Wraps WoW's `C_Timer`.

### Step 2: Schedule a one-shot timer

```lua
local h = Cairn.Timer:After(2.0, function() print("two seconds later") end, addonName)
```

Always pass `addonName` as the owner so `CancelAll` works.

### Step 3: Schedule a repeating ticker

```lua
Cairn.Timer:NewTicker(0.5, function() poll() end, addonName, 10)  -- 10 iterations
Cairn.Timer:NewTicker(0.5, function() poll() end, addonName)      -- forever
```

### Step 4: Use named timers for debounce

```lua
local function onConfigChanged()
    Cairn.Timer:Schedule("save", 1.0, function() doSave() end, addonName)
end
```

`:Schedule` cancels any existing timer with the same name before scheduling a new one. Result: `doSave` runs once, 1 second after the LAST `onConfigChanged` call.

### Step 5: Cancel timers in shutdown paths

```lua
function addon:OnLogout()
    Cairn.Timer:CancelAll(addonName)
end
```

### Step 6: Verify it works

```
/run Cairn.Timer:After(1.0, function() print("ping") end, "Test")
```

One second later, `ping` appears in chat.

### Common patterns

- **Owner-grouped cancel-all.** Pass `addonName` (or `MyModule.id`) consistently. `Cairn.Timer:CancelAll(owner)` nukes everything for that owner — useful when toggling a feature off.
- **Debounce save calls.** `:Schedule` with a name is the canonical debounce primitive.
- **Drive a Sequencer:**
  ```lua
  Cairn.Timer:NewTicker(0.25, function() seq:Execute() end, addonName)
  ```

### Gotchas

- **Names are global to `Cairn.Timer`.** Pick a name unique to your addon (`"MyAddon-save"`) to avoid collision.
- **Callback errors are pcall-trapped.** A bad timer doesn't kill its peers, but the error routes through `geterrorhandler()`.

---

## Cairn.FSM setup

> **Reference:** [[Cairn.FSM]] · **Status:** v0.2

### Step 1: Confirm dependencies

`Cairn.FSM` uses `Cairn.Sequencer` for transitions with `actions = {...}` and `Cairn.Timer` for `delay = N` and `wait = pred` async transitions. Both are loaded in standalone mode; embedded users need to include both alongside `Cairn-FSM-1.0.lua`.

### Step 2: Define the spec

```lua
local spec = Cairn.FSM.New({
    initial = "idle",
    context = { retries = 0 },
    states = {
        idle = {
            on = {
                START = "running",
                BAD   = { target = "error", guard = canFail },
            },
            onEnter = function(m) ... end,
        },
        running = {
            events = {
                PLAYER_REGEN_DISABLED = "FAIL",
            },
            on = { STOP = "idle", FAIL = "error" },
        },
        error = { onEnter = function(m, payload) ... end },
    },
})
```

### Step 3: Instantiate a live machine

```lua
local m = spec:Instantiate()
```

### Step 4: Send events to drive transitions

```lua
m:Send("START")                       -- transition by name
m:Send("FAIL", { reason = "..." })    -- payload merges into context
```

### Step 5: Subscribe to lifecycle

```lua
m:On("Transition", function(_, mm, from, to, evt) ... end)
m:On("Enter:running", function(_, mm) ... end)
```

### Step 6: Tear down when done

```lua
m:Destroy()   -- unhook events, cancel timers
```

### Step 7: Verify it works

```lua
local spec = Cairn.FSM.New({
    initial = "off",
    states = { off = { on = { TOGGLE = "on" } }, on = { on = { TOGGLE = "off" } } },
})
local m = spec:Instantiate()
print(m:State())  -- "off"
m:Send("TOGGLE")
print(m:State())  -- "on"
```

### Common patterns

- **Guarded transitions.** Use `guard = function(m) ... end` to conditionally allow a transition.
- **Async transitions:**
  - `delay = N` — schedule the commit after N seconds via `Cairn.Timer`.
  - `wait = pred` — poll `pred(m)` each tick (default 0.1s) and commit when truthy. Optional `timeout` + `onTimeout` reroute.
  - `actions = {fn1, fn2, ...}` — run the list as a `Cairn.Sequencer` and commit when it finishes.

### Gotchas

- **`m:State()` returns FROM during pending async.** The machine has fired `Exit:from` and dropped FROM's auto-events but hasn't entered TO yet. `m:Pending()` returns the descriptor `{from, to, evt, kind}` or nil.
- **Re-entrant `Send` calls are queued.** Sending from inside an `onEnter` / action / callback doesn't grow the call stack; it gets processed after the current dispatch unwinds.
- **Always call `:Destroy()`** in the addon's `OnLogout` (or when tearing down a feature) to unhook events and cancel pending timers.

---

## Cairn.Comm setup

> **Reference:** [[Cairn.Comm]] · **Status:** v0.2

### Step 1: Confirm the dependency

No Cairn module dependencies. Wraps `CHAT_MSG_ADDON` / `C_ChatInfo.SendAddonMessage`.

### Step 2: Pick a prefix

WoW caps addon-message prefixes at 16 ASCII characters. Pick something unique:

```lua
local PREFIX = "MYADDON_V1"
```

`Cairn.Comm` registers it with the WoW client on first subscribe (no manual `RegisterAddonMessagePrefix` call needed).

### Step 3: Subscribe to incoming messages

```lua
local unsub = Cairn.Comm:Subscribe(PREFIX, function(msg, channel, sender)
    print(sender, "via", channel, ":", msg)
end, addonName)
```

### Step 4: Send a message

```lua
Cairn.Comm:Send(PREFIX, "hello", "PARTY")
Cairn.Comm:Send(PREFIX, "ping", "WHISPER", "Steven-Area52")
Cairn.Comm:SendBroadcast(PREFIX, "hello world")  -- auto-pick channel
```

`:SendBroadcast` picks: in raid → RAID, in party → PARTY, else guild, else nil.

### Step 5: Cleanup on shutdown

```lua
function addon:OnLogout()
    Cairn.Comm:UnsubscribeAll(addonName)
end
```

### Step 6: Verify it works

Two clients with the addon installed in the same party:

```
/run Cairn.Comm:Send("MYADDON_V1", "hello", "PARTY")
```

The other client's subscriber fires.

### Common patterns

- **Versioned prefix.** Including a version (`"MYADDON_V1"`) lets you ship a v2 with a new prefix and keep both running side by side during a transition.
- **Type-tagged messages.** Prefix the message text with a type code so a single subscriber can dispatch to typed handlers:
  ```lua
  Cairn.Comm:Send(PREFIX, "PING:" .. timestamp, "PARTY")
  -- subscriber:
  local kind, body = msg:match("^([^:]+):(.+)$")
  ```

### Gotchas

- **255-char message cap.** Payload chunking is the caller's problem in v0.2. If you need more, split + reassemble with sequence numbers.
- **`sender` is `Name-Realm` format on cross-realm.** Don't assume `==` to a bare `Name`.
- **Don't collide with well-known prefixes** from popular addons. Pick something unique.

---

## Cairn.Deque setup

> **Reference:** [[Cairn.Deque]] · **Status:** v0.2

### Step 1: Confirm the dependency

No Cairn module dependencies. Pure Lua data structure.

### Step 2: Decide your role — queue, stack, or deque

The same instance covers all three; pick the alias set that reads naturally at the call site:

```lua
-- Queue (FIFO):
local q = Cairn.Deque.New()
q:Enqueue("a"); q:Enqueue("b")
print(q:Dequeue())  -- "a"

-- Stack (LIFO):
local s = Cairn.Deque.New()
s:Push(1); s:Push(2); s:Push(3)
print(s:Pop(), s:Top())  -- 3   2

-- Deque (both ends):
local d = Cairn.Deque.New()
d:PushFront("head"); d:PushBack("tail")
print(d:PopFront(), d:PopBack())  -- "head"   "tail"
```

### Step 3: (Optional) Cap the size

```lua
local recent = Cairn.Deque.New({ capacity = 50 })  -- onFull defaults to "drop"
```

When `capacity` is set and `onFull = "drop"` (the default), pushing onto a full deque silently evicts the **opposite** end. So `:PushBack` / `:Enqueue` evicts the oldest (front); `:PushFront` evicts the newest (back). Set `onFull = "error"` if you want overflow to raise instead — useful for back-pressure on work queues.

### Step 4: (Optional) Subscribe to lifecycle events

```lua
local jobs = Cairn.Deque.New({ capacity = 1000, onFull = "error" })

jobs:OnPushed(function(_, value, side)
    log:Debug("queued at %s: %s", side, tostring(value))
end, addonName)

jobs:OnEmptied(function() log:Info("queue drained") end, addonName)
```

Subscriptions are lazy — instances pay zero overhead until the first `:OnX` call.

### Step 5: Drain on a ticker (optional pattern)

```lua
Cairn.Timer:NewTicker(0.05, function()
    local job = jobs:Dequeue()
    if job then job:run() end
end, addonName)
```

### Step 6: Cleanup in shutdown paths

```lua
function addon:OnLogout()
    jobs:UnsubscribeAll(addonName)
end
```

### Step 7: Verify it works

```
/run local d = Cairn.Deque.New() d:Push(1) d:Push(2) print(d:Pop(), d:Pop())
```

Prints `2  1`.

### Common patterns

- **Ring-buffer log tail:** `Cairn.Deque.New({ capacity = N })` plus `:Enqueue` for events. The deque always holds the most recent N entries; older ones evict silently.
- **Work queue with back-pressure:** `onFull = "error"` plus `pcall` around `:Enqueue` lets you shed load when the queue saturates.
- **Undo stack:** `:Push(snapshot)` on action, `:Pop()` to restore. Bound it with `capacity` so old undo state can't grow unbounded.
- **BFS vs DFS frontier:** Same deque, swap `:Dequeue` (BFS) for `:Pop` (DFS).

### Gotchas

- **`capacity` overflow evicts the OPPOSITE end.** `:PushBack` evicts front (drop-oldest); `:PushFront` evicts back. Invariant: the newest value always wins a place.
- **`onFull = "error"` raises a Lua error.** Wrap `:Enqueue` / `:PushBack` in `pcall` if you want to handle saturation without crashing the caller.
- **Mutating mid-iteration is undefined.** `:Iter()` snapshots the current `_first` / `_last` indexes; pushing during iteration may visit or skip the new entry depending on which end you push.

---

## Cairn.Media setup

> **Reference:** [[Cairn.Media]] · **Status:** v0.2

### Step 1: Confirm the dependency

No hard Cairn module dependencies. `LibSharedMedia-3.0` is a soft dep — used only when you register PUBLIC entries. Cairn vendors LSM, so standalone configurations always have it.

### Step 2: Look up a built-in font / texture / sound

```lua
local Media = Cairn.Media

local fontPath  = Media:GetFont("Default")        -- Fonts\FRIZQT__.TTF
local barPath   = Media:GetStatusbar("Plain")
local soundPath = Media:GetSound("Alert")
```

Five short-name spaces — `font`, `statusbar`, `border`, `background`, `sound` — each with their own `Get<Type>(name)` accessor. Lookup checks both public and private buckets; public wins on collision. The full reference list is in [[Cairn.Media]].

### Step 3: Use them in your widgets

```lua
local fs = frame:CreateFontString(nil, "OVERLAY")
fs:SetFont(Cairn.Media:GetFont("Default"), 12, "")
fs:SetText("hello")

PlaySoundFile(Cairn.Media:GetSound("Notify"), "Master")
```

### Step 4: (Optional) Decide private vs public for new assets

| Mode      | Visible to other addons (WeakAuras / ElvUI / Details!)? | Use when                                        |
|-----------|---------------------------------------------------------|-------------------------------------------------|
| `private` | no                                                      | The asset is for your own addons (Vellum, Forge, etc.) |
| `public`  | yes (registered as `"Cairn <ShortName>"`)                | You want to share the asset with the wider WoW ecosystem |

You can mix: most entries private, a few specifically public.

### Step 5: (Optional) Add your own free-license assets

**Private addition** (visible only to Cairn consumers):

1. Drop the file in `Cairn/CairnMedia/Assets/Private/<type>/<filename>`.
2. Add one line in `_registerPrivate<Type>s()` inside `Cairn-Media-1.0.lua`:

   ```lua
   registerPrivate("font", "Inter", PRIVATE_ASSETS .. [[fonts\Inter-Regular.otf]])
   ```

**Public addition** (also LSM-registered):

1. Drop the file in `Cairn/CairnMedia/Assets/Public/<type>/<filename>`.
2. Add one line in `_registerPublic<Type>s()`:

   ```lua
   registerPublic("statusbar", "Smooth", PUBLIC_ASSETS .. [[statusbars\smooth.tga]])
   ```

After `/reload`, `Cairn.Media:GetFont("Inter")` returns the new path. For public entries, `LSM:Fetch("font", "Cairn Inter")` also works.

The `.gitkeep` files in each folder include a one-line reminder of which `register*` function to call, so you don't have to look it up.

### Step 6: (Optional) Build a settings dropdown listing Cairn media

```lua
-- Every Cairn font (merged across both buckets):
local choices = {}
for _, name in ipairs(Cairn.Media:ListFonts()) do
    choices[name] = name
end

-- Or only public entries (matching what other LSM addons see):
local publicChoices = {}
for _, name in ipairs(Cairn.Media:ListPublicFonts()) do
    publicChoices[name] = "Cairn " .. name   -- the LSM-registered display name
end

Cairn.Settings.New(addonName, db, {
    { key = "font", type = "dropdown", default = "Default",
      label = "Font", choices = choices },
})
```

`:ListStatusbars()`, `:ListBorders()`, `:ListBackgrounds()`, `:ListSounds()` are the same shape, with matching `:ListPublic<Type>s()` and `:ListPrivate<Type>s()` filters.

### Step 7: Verify it works

```
/run print(Cairn.Media:GetFont("Default"))
/run print(Cairn.Media:IsPublic("font", "Default"))   -- false in v1; all built-ins are private
```

### Common patterns

- **Theme tie-in:** `Cairn-Gui-Theme-Default-2.0` already soft-deps on Cairn.Media for `font.body` / `font.heading` / `font.small`. If you write your own theme bundle, do the same: `local Media = LibStub("Cairn-Media-1.0", true)` then `(Media and Media:GetFont("Default")) or STANDARD_TEXT_FONT`. Mode-agnostic — works whether `Default` is currently private or has been promoted to public.
- **Promote a private entry to public without moving the file:** add a `registerPublic(...)` line that re-references the same path the `registerPrivate(...)` line uses. Public wins on collision, so `IsPublic` flips true after `/reload`.

### Gotchas

- **Private is the default.** All v1 built-ins ship as private. The public bucket starts empty — you have to opt in by registering with `registerPublic(...)`.
- **Public registrations need LSM loaded.** Standalone Cairn vendors LSM, so this is automatic. Embedded consumers who omit `Libs/LibSharedMedia-3.0/` get private-only behavior; `registerPublic` silently skips the LSM call but still stores the entry internally.
- **`Get*` returns nil for unknown names.** Defensive callers should `or` a fallback: `Media:GetFont("Maybe") or STANDARD_TEXT_FONT`.
- **`SetFont` flags arg is mandatory on Interface 120005.** Pass `""` for no flags: `fs:SetFont(path, 12, "")`. The two-arg form errors silently.

### Step 8: (Optional) Render Material Symbols icons

Three Material Symbols icon fonts ship as PUBLIC entries (`MaterialOutlined`, `MaterialRounded`, `MaterialSharp`). Pair them with the icon-glyph registry to display named icons:

```lua
local Media = Cairn.Media
local fs = frame:CreateFontString(nil, "OVERLAY")
fs:SetFont(Media:GetFont("MaterialOutlined"), 16, "")   -- pick a style
fs:SetText(Media:GetIconGlyph("close"))                  -- pick an icon
fs:SetTextColor(1, 1, 1)
```

53 commonly-needed UI / WoW icon names are pre-registered (`close` / `menu` / `settings` / `search` / `info` / `warning` / `lock` / `star` / `folder` / `emoji_events` / `bolt` / `shield` / etc.). The full list and Material Symbols Unicode codepoints are documented in [[Cairn.Media]].

Add more glyphs via `Cairn.Media:RegisterIcon("custom_thing", 0xE9F0)` from consumer code, or edit `_registerIcons()` inside `Cairn-Media-1.0.lua` directly. Find more codepoints at https://fonts.google.com/icons.

---

## Cairn-Gui-2.0 setup

> **Reference:** [[Cairn-Gui-2.0]] · **Status:** v0.2

### Step 1: Confirm dependencies

Cairn-Gui-2.0 ships several bundles. Cairn's `.toc` loads them in this order:

1. `Cairn-Gui-2.0` (Core engine)
2. `Cairn-Gui-Widgets-Standard-2.0` (Container, Button, Label, Window, Checkbox, ScrollFrame, EditBox, Slider, Dropdown, TabGroup)
3. `Cairn-Gui-Widgets-Secure-2.0` (ActionButton, MacroButton, UnitButton)
4. `Cairn-Gui-Theme-Default-2.0` (default visual theme; auto-activates)
5. `Cairn-Gui-Layouts-Extra-2.0` (optional: Hex, Polar)

Standalone mode loads all five automatically. Embedded mode: include them in the order above.

### Step 2: Get the lib handle

```lua
local Gui = LibStub("Cairn-Gui-2.0")
```

### Step 3: Acquire your first widget

```lua
local win = Gui:Acquire("Window", UIParent, {
    title  = "MyAddon",
    width  = 400,
    height = 300,
})
```

`Acquire(typeName, parent, opts?)` is the universal constructor. Returns a Lua frame with a `.Cairn` field where mixin methods live.

### Step 4: Set a layout on the content area

```lua
local content = win.Cairn:GetContent()
content.Cairn:SetLayout("Stack",
    { direction = "vertical", gap = 8, padding = 12 })
```

Built-in layouts: `Manual`, `Fill`, `Stack`, `Grid`, `Form`, `Flex`. Plus `Hex` and `Polar` from the optional Extra bundle.

### Step 5: Add child widgets

```lua
Gui:Acquire("Label",  content, { text = "Hello", variant = "heading" })
Gui:Acquire("Button", content, { text = "OK", variant = "primary" })
   .Cairn:On("Click", function() print("clicked") end)
```

### Step 6: Wire events

Mixin methods live on `widget.Cairn`, NOT on the frame:

```lua
btn.Cairn:On("Click", function(widget) ... end)        -- correct
btn:On("Click", ...)                                    -- WRONG (no such frame method)
```

The frame itself supports the standard WoW Frame API (`SetPoint`, `SetSize`, `Show`, `Hide`, etc.).

### Step 7: Release widgets when done

```lua
btn.Cairn:Release()  -- returns to pool; subscriptions auto-clear
```

For top-level windows you typically don't release; just hide them.

### Step 8: Verify it works

```lua
local Gui = LibStub("Cairn-Gui-2.0")
local win = Gui:Acquire("Window", UIParent, { title = "Test", width = 200, height = 100 })
win:SetPoint("CENTER")
```

A small window appears in the middle of the screen. Drag the title bar; close button hides it.

![A simple Cairn-Gui-2.0 Window centered on screen with the default theme: title bar, close button, empty content area](screenshots/gui2-basic-window.png)

Once you've added child widgets and a layout, the window fills out:

![A Cairn-Gui-2.0 Window with a TabGroup, Form layout containing EditBox + Slider + Dropdown + Checkbox + Button rows, and a primary-variant Button at the bottom](screenshots/gui2-complex-window.png)

### Common patterns

- **Strata convention.** Window default is `HIGH`; pass `strata = "DIALOG"` if your window IS itself a popup that should layer above other windows. Dropdowns and child Windows default to `DIALOG`.
- **Localized text.** Widget text setters resolve `@namespace:key` prefixes against [[Cairn.Locale]]:
  ```lua
  Gui:Acquire("Label", parent, { text = "@MyAddon:hello" })
  ```
- **Settings panel via Cairn-Gui-2.0.** Use `Cairn-SettingsPanel-2.0` (auto-loaded) and call `settings:OpenStandalone()` instead of `settings:Open()`.

### Gotchas

- **`widget.Cairn:SetText(...)` for setters; not `widget:SetText(...)`.** Mixin methods live on `.Cairn`.
- **`widget.Cairn:On("Click", fn)` events.** Not WoW's `SetScript("OnClick", fn)` — those are different layers.
- **Layout strategies don't run on `SetLayoutManual` containers.** If you `SetLayoutManual(true)` then call `SetLayout("Stack", ...)`, the manual flag wins and the strategy is ignored. Pick one.
- **No drag-to-resize handle on `Window`** in v0.2. Set fixed `width` / `height` at acquire time.
- **Secure widgets need real combat-aware code.** ActionButton / MacroButton / UnitButton use Blizzard `Secure*Template` and have constraints around mid-combat mutations. The Core auto-queues mutations during combat, but consumer-side `frame:SetAttribute` is your responsibility. See [[Cairn-Gui-2.0]] reference for the full secure-widget contract.

---

## See also

- [[Getting Started|Getting-Started]] — install + first 25-line addon (the one-screen version of this page).
- [[Lib-Index]] — quick directory of every library.
- [[FAQ]] — common gotchas (init timing, ElvUI compat, embedding).
- [[Contributing]] — repo conventions for sending pull requests.

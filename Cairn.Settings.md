# Cairn.Settings

Declarative schema + Blizzard panel bridge. Validates types, seeds defaults into your DB, registers a real entry in the modern Settings panel.

```lua
local settings = Cairn.Settings.New(addonName, db, {
    { key = "h_general", type = "header", label = "General" },
    { key = "enabled",   type = "toggle", default = true, label = "Enabled" },
    { key = "scale",     type = "range",  default = 1.0,
      min = 0.5, max = 2.0, step = 0.1, label = "Scale",
      onChange = function(value, oldValue) MyAddon:Rescale(value) end },
    { key = "anchor",    type = "dropdown", default = "TOPLEFT", label = "Anchor",
      choices = { TOPLEFT = "Top Left", TOPRIGHT = "Top Right" } },
})

settings:Open()
settings:Get("scale")
settings:Set("scale", 1.5)
settings:OnChange("scale", fn, owner)
```

## Schema types

| Type | Required fields | Notes |
|------|-----------------|-------|
| `header` | `label` | Section header, not a setting. |
| `toggle` | `default`, `label` | Boolean checkbox. |
| `range` | `default`, `label`, `min`, `max` | Numeric slider; `step` defaults to 0.1. |
| `dropdown` | `default`, `label`, `choices` | `choices` is `{value = label, ...}`. |
| `anchor` | `frame` (named), `label` | EditMode-movable; needs LibEditMode. |
| `text` | `default` (string), `label` | **Storage-only.** No Blizzard widget. |
| `color` | `default = {r,g,b[,a]}`, `label` | **Storage-only.** Validator accepts named (`{r=,g=,b=}`) or positional (`{r,g,b}`) shapes. |
| `keybind` | `default` (string), `label` | **Storage-only.** Stores whatever string the addon writes. |

## Storage-only types

`text`, `color`, and `keybind` are storage-only: Cairn validates the schema, seeds defaults into `db.profile`, and routes `Set` through the `onChange` / subscriber pipeline. **No Blizzard panel widget is rendered.** The addon owns the UI (popup EditBox, slash command, ColorPickerFrame, custom panel).

This is intentional: rendering these in the Blizzard Settings panel uniformly would require APIs that aren't available across all client patches. Cairn keeps a clean contract: schema = data layer; addon wires whatever UI fits.

For a fully owned panel that DOES render every type including the storage-only ones, use [[Cairn-Gui-2.0|Cairn-SettingsPanel-2.0]] via `:OpenStandalone()`.

## Anchor type

The `anchor` type does NOT seed `db.profile` — LibEditMode persists position via Blizzard's EditMode SavedVariables. Defaults seed `db.profile` only for keys currently `nil`.

```lua
{ key = "framePos", type = "anchor", label = "Frame position",
  frame = MyAddonFrame,
  default = { point = "CENTER", x = 0, y = 0 },
  onChange = function() MyAddon:Reanchor() end },
```

`frame` must be a globally named frame (`:GetName()` returns non-nil). On Classic flavors, the anchor type no-ops because Edit Mode doesn't exist.

## Live updates

Two ways to react to a setting change:

1. **Per-entry `onChange` callback** in the schema:
   ```lua
   { key = "scale", type = "range", ..., onChange = function(value, oldValue) ... end }
   ```
2. **Programmatic `OnChange` subscription:**
   ```lua
   settings:OnChange("scale", function(value, oldValue) ... end, "MyAddon")
   ```

Both fire. Schema-level callbacks are useful for the "always-on" reaction; programmatic subscriptions are useful for transient observers (a debug panel that reads the value live).

## Two panel paths

```lua
settings:Open()             -- Blizzard panel
settings:OpenStandalone()   -- Cairn-Gui-2.0 panel (if Cairn-SettingsPanel-2.0 is loaded)
```

![Blizzard Settings panel with a MyAddon entry showing toggle, range, dropdown, and anchor schema rows](screenshots/settings-blizzard-panel.png)

![Cairn-SettingsPanel-2.0 standalone panel rendering every schema type including text, color, and keybind rows](screenshots/settings-standalone-panel.png)

Both coexist. `:OpenStandalone()` prefers `Cairn-SettingsPanel-2.0` when present and falls back to v1 (`Cairn-SettingsPanel-1.0`) when only v1 is loaded. The standalone path renders every schema type including the storage-only ones.

## Defaults seeding rules

- Defaults seed `db.profile[key]` only for keys currently `nil`. Existing values are preserved.
- The `anchor` type does NOT seed (LibEditMode owns it).
- Schema order is preserved in the rendered panel.
- If Blizzard's modern `Settings` global isn't available, `New` returns a Get/Set/OnChange-only stub. Useful for Vanilla/TBC where the modern API is partial.

## API reference

| Method | What it does |
|--------|--------------|
| `Cairn.Settings.New(addonName, db, schema)` | Build a settings object. Validates schema, seeds defaults. |
| `settings:Open()` | Open Blizzard Settings panel to this addon's entry. |
| `settings:OpenStandalone()` | Open the Cairn-Gui-2.0 panel (or v1 fallback). |
| `settings:Get(key)` | Current value. |
| `settings:Set(key, value)` | Update; fires schema `onChange` and subscribers. |
| `settings:OnChange(key, fn, owner)` | Subscribe; returns unsub closure. |
| `settings:GetSchema()` | The schema array (read-only). |

## Recent additions

### Reactive disable
```lua
{ key = "useFancy", type = "toggle", label = "Use fancy mode", default = true },
{ key = "fancyOpts", type = "range", label = "Fancy intensity",
  min = 0, max = 10, step = 1, default = 5,
  disableif = function(get) return not get("useFancy") end },
```

`disableif` returns truthy → the widget visually disables. Re-evaluated after every value write so siblings can react to changes. `disabled = true` is a static-disable shorthand for the truly-constant case.

```lua
local unsub = settings:OnDisableStateChanged(function(key, isDisabled) ... end)
```

Fires only on transitions, not on every refresh.

### Search tags + locale phrase IDs
```lua
{ key = "scale", type = "range", label = "Frame Scale",
  tags = { "size", "zoom" },
  namePhraseId = "settings_scale_label",
  descPhraseId = "settings_scale_tooltip",
  ... },
```

`tags` populate the Blizzard panel's search bar (the widget's `label` is auto-added). `namePhraseId` / `descPhraseId` resolve through [[Cairn.Locale]] at panel-build time; they win over direct `label` / `tooltip` when both are set.

### Batch introspection
```lua
local sliders = settings:GetWidgetsByType("range")
for _, w in ipairs(sliders) do
    settings:Set(w.entry.key, w.entry.default)
end
```

Returns `{entry, setting, initializer}` tuples for every schema entry of the requested kind.

### Custom control kinds
```lua
Cairn.Settings:RegisterControl("my_custom_widget", {
    storageOnly = false,
    requireArguments = {
        choices = "table",
        modifier = { type = "string", optional = true },
        validator = function(value, entry)
            if value < 0 then return false, "must be non-negative" end
            return true
        end,
    },
})
```

Consumer-defined control kinds register into the same `controlTypes` registry the built-ins use. `requireArguments` declares per-field validation: a Lua type string, an `{ type = "...", optional = true }` table, or a custom predicate function (MINOR 17). Schemas using the new kind validate at `:New` time with zero special-casing.

### Modifier-click helper
```lua
local choices = Cairn.Settings:ModifiedClickOptions(false)
-- { ALT = "Alt", CTRL = "Ctrl", SHIFT = "Shift", NONE = "None" }

-- mustChooseKey = true excludes NONE (for cases where a modifier IS required)
local choices2 = Cairn.Settings:ModifiedClickOptions(true)
-- { ALT = "Alt", CTRL = "Ctrl", SHIFT = "Shift" }
```

Drop-in for any schema with a `type = "dropdown"` modifier-key picker.

### Deep-link to a panel
```lua
Cairn.Settings:OpenToCategory("MyAddon")              -- main panel
Cairn.Settings:OpenToCategory("MyAddon", "Display")   -- sub-section (future)
```

Slash commands can route to the panel by addon name without tracking Blizzard's category IDs.

### Runtime predicates
```lua
{ key = "devOnly", type = "toggle", label = "Debug logging",
  default = false,
  isVisible  = function() return Cairn.devMode end,
  canSearch  = false,             -- skip in panel search
  newFeature = function() return version > 5 end },
```

`isVisible` HIDES (vs `disableif` which locks). `canSearch = false` removes the widget from search results. `newFeature` shows Blizzard's NEW tag.

### Sub-settings
```lua
{ key = "enableFeature", type = "toggle", label = "Enable Feature",
  default = true,
  subSettings = {
      { key = "featureScale", type = "range", label = "Scale",
        min = 0, max = 2, step = 0.1, default = 1.0 },
      { key = "featureColor", type = "toggle", label = "Use accent color",
        default = false },
  } },
```

Children visually nest below the parent and auto-lock when the parent value is falsy. Same flat key namespace as top-level entries (children are NOT scoped under the parent key). Override the parent-lock predicate via `entry.subSettingsModifiable = function(get) -> bool` for multi-condition locks.

### Canvas vs vertical layout
```lua
-- Vertical (default): schema-driven panel
Cairn.Settings:New(addonName, db, schema)

-- Canvas: consumer owns the panel frame entirely
Cairn.Settings:New(addonName, db, schema,
                   { layout = "canvas", frame = myCustomPanel })
```

Vertical builds a Blizzard `Settings.RegisterVerticalLayoutCategory` panel from the schema. Canvas registers a `Settings.RegisterCanvasLayoutCategory` with your frame and skips schema-based rendering — storage / Get / Set / OnChange still flow through the schema. Missing `opts.frame` in canvas mode logs a warning and falls back to vertical so a misuse doesn't break the panel entirely.

## See also

- [[Cairn.DB]] — backing storage.
- [[Cairn.Locale]] — `namePhraseId` / `descPhraseId` resolve through it at panel-build time.
- [[Cairn.EditMode]] — required for the `anchor` type.
- [[Cairn-Gui-2.0]] — backs `Cairn-SettingsPanel-2.0`.

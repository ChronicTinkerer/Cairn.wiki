# Cairn.EditMode

> **Status: Future work.** This library is not part of the currently-shipping Cairn build. The design notes below are preserved as a planning record for a possible future release; the lib does not exist in the addon today. For the libraries that DO ship, see [Lib-Index](Lib-Index).

Optional [LibEditMode](https://github.com/p3lim-wow/LibEditMode) wrapper. Lets your addon's frame participate in Blizzard's Edit Mode (the "drag your UI around" feature in modern Retail).

```lua
Cairn.EditMode:IsAvailable()                          -- true if LibEditMode loaded
Cairn.EditMode:Register(frame, defaults, callback, name)
Cairn.EditMode:Open()                                 -- toggle Edit Mode panel
```

## Requirements

- **LibEditMode must be installed separately.** Cairn does not vendor it.
- **Retail-only.** Edit Mode doesn't exist on Classic flavors. `Cairn.EditMode:IsAvailable()` returns false there; `Register` returns false; nothing else breaks.

## Frame requirements

The frame you register must have a non-nil `:GetName()`. Anonymous frames (`CreateFrame("Frame", nil, parent)`) won't work — Edit Mode persists position by frame name.

```lua
local frame = CreateFrame("Frame", "MyAddonFrame", UIParent, "BackdropTemplate")
```

## Registration

```lua
Cairn.EditMode:Register(MyAddonFrame, {
    point = "CENTER",
    x = 0,
    y = 0,
}, function(frame, point, x, y)
    -- callback fired when the user drags the frame in Edit Mode
    MyAddon:OnFrameMoved(point, x, y)
end, "MyAddon")
```

`defaults` is `{ point = "CENTER", x = 0, y = 0 }` (any subset). LibEditMode persists position via Blizzard's Edit Mode SavedVariables; you don't need to store it in your own DB.

`callback` fires whenever the user finishes dragging the frame in Edit Mode. Use it to trigger a re-anchor or save derived state.

## Integration with Cairn.Settings

The `anchor` schema type in [[Cairn.Settings]] uses `Cairn.EditMode` under the hood:

```lua
local settings = Cairn.Settings.New(addonName, db, {
    { key = "framePos", type = "anchor", label = "Frame position",
      frame = MyAddonFrame,
      default = { point = "CENTER", x = 0, y = 0 },
      onChange = function() MyAddon:Reanchor() end },
})
```

This is the recommended path for most consumers. Direct `:Register` calls are for cases where you need finer control over the Edit Mode integration.

## Opening Edit Mode

```lua
Cairn.EditMode:Open()
```

Toggles Blizzard's Edit Mode panel (same as the player clicking Game Menu → Edit Mode).

![Edit Mode active in Retail with a MyAddon frame highlighted and selected, the EditMode side panel visible](screenshots/edit-mode-frame.png)

## API reference

| Method | What it does |
|--------|--------------|
| `IsAvailable()` | True if LibEditMode is loaded AND the client supports Edit Mode (Retail). |
| `Register(frame, defaults, callback, name)` | Register a frame. Returns true on success, false on Classic / no LibEditMode. |
| `Open()` | Toggle the Edit Mode panel. |

## See also

- [[Cairn.Settings]] — the `anchor` schema type wraps EditMode.
- [LibEditMode](https://github.com/p3lim-wow/LibEditMode) — upstream lib.

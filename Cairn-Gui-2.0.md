# Cairn-Gui-2.0

Modern widget library for Cairn addons. Composable, themed, animated, layout-aware. Ported verbatim from the legacy Cairn at d89e0ad — it was already feature-complete and meets Cairn-2.0's simplicity principle without a rewrite. Lives at `Cairn-Gui/` in the repo (the `-2.0` suffix lives on the LibStub MAJOR, not the folder name; sub-folders for sub-MAJORs DO keep `-2.0` to match the MAJORs they register).

Unlike the rewritten `-1.0` libs, the Cairn-Gui family is NOT exposed through the `Cairn.<Name>` umbrella — its MAJORs are at `-2.0`, not `-1.0`. Reach it directly via `LibStub("Cairn-Gui-2.0")`.

```lua
local Gui = LibStub("Cairn-Gui-2.0")

local win = Gui:Acquire("Window", UIParent, {
    title  = "MyAddon",
    width  = 400,
    height = 300,
})

local content = win.Cairn:GetContent()
content.Cairn:SetLayout("Stack",
    { direction = "vertical", gap = 8, padding = 12 })

Gui:Acquire("Label",  content, { text = "Hello", variant = "heading" })
Gui:Acquire("Button", content, { text = "OK", variant = "primary" })
   .Cairn:On("Click", function() print("clicked") end)
```

![A Cairn-Gui-2.0 Window with a heading Label and a primary-variant Button, vertical Stack layout](screenshots/gui2-basic-window.png)

![A more complex Cairn-Gui-2.0 example: Window with a TabGroup containing a Form layout, EditBox, Slider, Dropdown, and Checkbox](screenshots/gui2-complex-window.png)

## Bundles

The Cairn TOC loads four bundles by default:

| Bundle | LibStub MAJOR | Contents |
|--------|---------------|----------|
| Core | `Cairn-Gui-2.0` | Engine: registries, Acquire/Release, theme cascade, drawing primitives, layout strategies, animation. |
| Standard widgets | `Cairn-Gui-Widgets-Standard-2.0` | Container, Button, Label, Window, Checkbox, ScrollFrame, EditBox, Slider, Dropdown, TabGroup. |
| Secure widgets | `Cairn-Gui-Widgets-Secure-2.0` | ActionButton, MacroButton, UnitButton (combat-aware via Core/CombatQueue). |
| Default theme | `Cairn-Gui-Theme-Default-2.0` | Color tokens, font tokens, atlas tokens. Auto-activates on load. |
| Layouts (extra) | `Cairn-Gui-Layouts-Extra-2.0` | Optional bundle: Hex (axial-coord grid), Polar (radial). |

Consumers can add their own bundles (custom widget kits, alternate themes, niche layout strategies) by registering against the Core's public registries.

## Widget lifecycle: Acquire and Release

Every widget is created via `Gui:Acquire(typeName, parent, opts?)` and disposed via `widget.Cairn:Release()`. The framework pools released widgets and reuses them.

```lua
local btn = Gui:Acquire("Button", parent, { text = "Click me" })
-- ... later ...
btn.Cairn:Release()  -- returns to pool; subscriptions auto-clear
```

The returned object is a Lua frame with a `Cairn` field. Mixin methods live on `widget.Cairn`, not on the frame itself:

```lua
btn.Cairn:On("Click", fn)        -- correct
btn.Cairn:SetText("New label")   -- correct
btn:SetText("New label")         -- WRONG (would call WoW's frame method, which doesn't exist on a Frame)
```

The frame itself supports the standard WoW Frame API (`SetPoint`, `SetSize`, `Show`, `Hide`, `IsShown`, etc.).

## Layout strategies

Containers (and the Window's `:GetContent()`) can adopt a layout strategy that auto-positions children:

```lua
content.Cairn:SetLayout("Stack",
    { direction = "vertical", gap = 8, padding = 12 })
```

Built-in strategies (Core registers all six):

| Strategy | Use case |
|----------|----------|
| `Manual` | No auto-layout; `SetPoint` your children yourself. |
| `Fill` | Single child fills the parent. |
| `Stack` | Vertical or horizontal flow with gap + padding. |
| `Grid` | N-column flow with optional explicit cell sizes. |
| `Form` | Pair-iteration label/field with auto-fit label column. |
| `Flex` | CSS-flexbox-inspired (direction / justify / align / gap / per-child flexGrow + flexBasis). |

Optional via `Cairn-Gui-Layouts-Extra-2.0`:

| Strategy | Use case |
|----------|----------|
| `Hex` | Axial-coord hexagonal grid. Hex pickers, hex-aesthetic icon arrangements. |
| `Polar` | Radial arrangement around a center point. Radial menus, dial pickers, ring-of-icons HUDs. |

Custom strategies register via `lib:RegisterLayout(name, strategy)`.

## Theme tokens

Widgets reference colors / fonts / atlas textures by token name (`color.bg.panel`, `color.fg.text`, `font.body`, etc.). The default theme bundle (`Cairn-Gui-Theme-Default-2.0`) populates these. Swap themes by activating a different bundle.

Common tokens:

| Token | Purpose |
|-------|---------|
| `color.bg.panel` | Window background. |
| `color.bg.surface` | Title bar / inset bg. |
| `color.bg.button[.hover/.pressed]` | Button surfaces. |
| `color.border.default` | Standard border. |
| `color.border.focus` | Focused element border. |
| `color.fg.text[.muted/.disabled/.danger/.success/.warning/.on_accent]` | Text colors. |
| `color.accent.primary[.hover]` | Brand accent. |
| `font.body` / `font.heading` / `font.small` | Standard text fonts. The default theme soft-deps on [[Cairn.Media]] for these — `font.body` and `font.small` resolve to `Cairn.Media:GetFont("Default")` and `font.heading` to `:GetFont("Heading")` when Cairn-Media is loaded, with `STANDARD_TEXT_FONT` / `Fonts\MORPHEUS.TTF` fallbacks otherwise. |

## Strata convention

Window default frame strata is `HIGH` (NOT `DIALOG`):

| Strata | Role |
|--------|------|
| `HIGH` | Container windows owned by an addon. |
| `DIALOG` | Transient popups (Dropdown option lists, child windows, modals). |
| `FULLSCREEN_DIALOG` | Critical alerts that must layer above everything. |

If a Window is at `DIALOG` and a Dropdown inside it opens its option popup, the popup is at the SAME strata. They race for frame level and the popup often loses, rendering invisibly behind the window. Defaulting Window to `HIGH` lifts the entire convention out of the collision zone.

Pass `strata = "DIALOG"` explicitly when a Window IS itself a popup that should layer above other Windows. [[Cairn.LogWindow]] does this.

## Localization

Widget text setters (`Button.SetText`, `Label.SetText`, etc.) accept an `@namespace:key` prefix that's resolved against [[Cairn.Locale]]:

```lua
Gui:Acquire("Button", parent, { text = "@MyAddon:hello" })
```

Plain strings (no `@` prefix) pass through unchanged. Cost is zero when not in use.

## Animation engine

Widgets have a built-in animation engine accessible via `widget.Cairn:Animate(prop, def)` and shortcuts (`:Tween`, `:Sequence`, `:Parallel`, `:Stagger`).

- Spring physics opt-in via `def.spring = { stiffness, damping, mass }`.
- ReduceMotion accessibility flag clamps duration + start-delay to zero.
- Off-screen pause stops anims when the widget is positioned outside the viewport.
- AnimationGroup-backend routing for Alpha/Scale/Translation/Rotation; OnUpdate fallback for non-mappable easings + springs.

For most consumers the animation engine runs implicitly: state-variant color changes (button hover, focus ring) animate via the theme's `transition` token without explicit calls.

## Introspection (Decision 10B)

`Cairn.Dev = true` enables debug overlays:

- Inspector tracks every Acquire'd widget; `widget.Cairn:Dump()` prints state.
- Stats counters bumped from instrumentation points.
- EventLog ring buffer records every Fire dispatch.
- Frame outline + name label rendered on every tracked widget.

Forge_CairnInspect is the first consumer of these surfaces.

## Combat lockdown

Secure widgets (`ActionButton`, `MacroButton`, `UnitButton` from the Secure bundle) auto-queue mutations during combat via `Core/CombatQueue.lua`. Layouts skip secure children when in combat and re-include them on combat exit.

For safe-mid-combat consumer code: typed wrappers (`SetSpell`, `SetMacroText`, `SetClickAction`) route through the combat queue. Direct `frame:SetAttribute` is still the consumer's responsibility.

## Public registries

```lua
Gui.widgets       -- name -> widget definition
Gui.layouts       -- name -> layout strategy
Gui.themes        -- name -> theme object
Gui.easings       -- name -> easing function
Gui.localeOverlay -- locale -> override table
Gui.contracts     -- registration-shape validators
```

Consumers register custom widgets / layouts / themes / easings against these.

## Design note: per-widget pub/sub is inline

`widget.Cairn:On(eventName, fn)` / `:Fire(eventName, ...)` (the per-widget event registry used by `Click`, `TextChanged`, etc.) is implemented in a small inline registry inside `Cairn-Gui/Core/Events.lua` — ~25 lines. Cairn-Gui does NOT depend on `Cairn-Callback-1.0` for this.

The decision: `Cairn-Callback-1.0` stays a pure CallbackHandler-1.0 upstream-compatibility shim (so it can win the `CallbackHandler-1.0` LibStub slot cleanly when no other implementation is loaded). Per-widget event registries are a Gui-internal concern with different needs than CallbackHandler's instance-per-target model, and absorbing those needs into Cairn-Callback would have grown that shim past its scoped surface. Two small registries, one purpose each.

## v1 family

Removed. Cairn-2.0 ships with no Cairn-Gui-1.0 family. Existing v1 consumers should either migrate to Cairn-Gui-2.0 or pick up the BSD-licensed [Diesal Continued](https://www.curseforge.com/wow/addons/diesal-continued) under the original `DiesalGUI-1.0` MAJORs.

## See also

- [[Cairn.Settings]] — `Cairn-SettingsPanel-2.0` is the schema-to-panel renderer built on Cairn-Gui-2.0.
- [[Cairn.LogWindow]] — built entirely on Cairn-Gui-2.0 widgets.
- [[Cairn.Locale]] — backs the `@namespace:key` text resolution.

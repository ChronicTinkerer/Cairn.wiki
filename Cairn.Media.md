# Cairn.Media

A dual-mode media registry for Cairn-using addons. A curated set of fonts, statusbar textures, borders, backgrounds, and sounds, accessible by short name (`Default`, `Heading`, `Plain`, etc.) — no LSM ceremony, no prefix to remember at the call site.

```lua
local fontPath = Cairn.Media:GetFont("Default")        -- Fonts\FRIZQT__.TTF
local barPath  = Cairn.Media:GetStatusbar("Plain")     -- Interface\TargetingFrame\UI-StatusBar
local sound    = Cairn.Media:GetSound("Alert")         -- Sound\Interface\RaidWarning.ogg

myFontString:SetFont(Cairn.Media:GetFont("Heading"), 16, "")
PlaySoundFile(Cairn.Media:GetSound("Notify"), "Master")
```

The `Cairn.Media` umbrella reference is equivalent to `LibStub("Cairn-Media-1.0")`.

## Two modes: public + private

Every entry registers as either **private** or **public**:

| Mode      | Stored in lib's internal table | Registered with LibSharedMedia-3.0 | Visible to other addons (WeakAuras / ElvUI / Details!) |
|-----------|--------------------------------|-------------------------------------|--------------------------------------------------------|
| `private` | yes                            | no                                  | no                                                     |
| `public`  | yes                            | yes (as `"Cairn <ShortName>"`)      | yes                                                    |

**Lookup is mode-agnostic.** `Media:GetFont("Default")` checks both buckets and returns the path. If the same short name exists in both (rare; usually a deliberate override), public wins.

**Listings can filter.** `Media:ListFonts()` returns the merged sorted list. `Media:ListFonts("public")` (or `Media:ListPublicFonts()`) returns only LSM-registered entries; `"private"` only internal-only ones.

```lua
Media:ListFonts()              -- { "Combat", "Default", "Heading", "Numeric" }
Media:ListPrivateFonts()       -- { "Combat", "Default", "Heading", "Numeric" } (v1: all)
Media:ListPublicFonts()        -- { } (v1: empty until you add some)
Media:IsPublic("font", "Default")   -- false in v1; true after registerPublic
```

## Choosing public vs private

**Use private (default) when:**

- The asset is for your own addons only (Vellum, Forge, etc.)
- You don't want to pollute every other addon's LSM media dropdowns
- The asset is a Blizzard built-in (no point sharing it via LSM since everyone already has it)

**Use public when:**

- You want WeakAuras / ElvUI / Details! / etc. to be able to pick the asset in their media dropdowns
- The asset is a free-license font / texture / sound you've curated and want to share with the wider WoW addon ecosystem
- You're building a themed pack other people might want to consume

You can also keep most entries private and selectively expose a few publicly — the two modes coexist on the same lib instance.

## Folder layout

User-supplied free-license assets live under one of two folders:

```
Cairn/CairnMedia/Assets/
  Private/
    fonts/         -> registerPrivate("font", ...) entries
    statusbars/    -> registerPrivate("statusbar", ...)
    borders/       -> registerPrivate("border", ...)
    backgrounds/   -> registerPrivate("background", ...)
    sounds/        -> registerPrivate("sound", ...)
  Public/
    fonts/         -> registerPublic("font", ...) entries (also LSM-visible)
    statusbars/    -> registerPublic("statusbar", ...)
    borders/       -> registerPublic("border", ...)
    backgrounds/   -> registerPublic("background", ...)
    sounds/        -> registerPublic("sound", ...)
```

Each folder ships with a `.gitkeep` containing a one-line reminder of which `register*` function to call. The lib pre-builds two path constants for use in registrations:

```lua
local PRIVATE_ASSETS = [[Interface\AddOns\Cairn\CairnMedia\Assets\Private\]]
local PUBLIC_ASSETS  = [[Interface\AddOns\Cairn\CairnMedia\Assets\Public\]]
```

So a private font drop-in becomes:

```lua
registerPrivate("font", "Inter", PRIVATE_ASSETS .. [[fonts\Inter-Regular.otf]])
```

And a public statusbar drop-in becomes:

```lua
registerPublic("statusbar", "Smooth", PUBLIC_ASSETS .. [[statusbars\smooth.tga]])
```

The folder structure persists in git via the `.gitkeep` files. Asset binaries (`.ttf`, `.otf`, `.tga`, `.blp`, `.png`, `.ogg`, `.mp3`) are tracked by the `.gitignore` allowlist; design source files (`.psd`, `.ai`, etc.) are excluded.

## Shipped media (v1)

Initial release ships WoW's built-in asset paths only as PRIVATE entries. No binary files included. The public bucket starts empty — drop your own free-license assets in `Assets/Public/<type>/` to populate it.

### Fonts (private)

| Short name | Source path                       | Role                                              |
|------------|-----------------------------------|---------------------------------------------------|
| `Default`  | `Fonts\FRIZQT__.TTF`              | Body / general UI text. The WoW UI default (Friz Quadrata). |
| `Numeric`  | `Fonts\ARIALN.TTF`                | Condensed numerics for nameplate / bar readouts (Arial Narrow). |
| `Heading`  | `Fonts\MORPHEUS.TTF`              | Decorative chapter / section headings (Morpheus). |
| `Combat`   | `Fonts\skurri.TTF`                | Heavy display weight for combat text and call-outs (Skurri). |

All four are available in every locale of every shipping WoW client (Retail, MoP Classic, TBC Anniversary, Classic Era / Hardcore, Experimental PTR), so the lookup never returns nil regardless of flavor.

### Statusbar textures (private)

| Short name | Source path                                  | Role                                                |
|------------|----------------------------------------------|-----------------------------------------------------|
| `Plain`    | `Interface\TargetingFrame\UI-StatusBar`      | The basic flat statusbar Blizzard's bars use.       |
| `Solid`    | `Interface\Buttons\WHITE8X8`                 | 8x8 white pixel; tints to any color via `SetStatusBarColor`. Use for flat single-color bars without texture noise. |

### Borders (private)

| Short name | Source path                                      | Role                                              |
|------------|--------------------------------------------------|---------------------------------------------------|
| `Tooltip`  | `Interface\Tooltips\UI-Tooltip-Border`           | The standard WoW tooltip border (8-slice).        |
| `Dialog`   | `Interface\DialogFrame\UI-DialogBox-Border`      | Heavier border used by Blizzard dialog popups.    |

### Backgrounds (private)

| Short name | Source path                                       | Role                                              |
|------------|---------------------------------------------------|---------------------------------------------------|
| `Tooltip`  | `Interface\Tooltips\UI-Tooltip-Background`        | The cream tooltip background.                     |
| `Dialog`   | `Interface\DialogFrame\UI-DialogBox-Background`   | The parchment dialog background.                  |
| `Solid`    | `Interface\Buttons\WHITE8X8`                      | 8x8 white pixel; tint via `SetVertexColor`. Pair with a Cairn border to build flat panels. |

### Sounds (private)

| Short name | Source path                                  | Role                                                |
|------------|----------------------------------------------|-----------------------------------------------------|
| `Alert`    | `Sound\Interface\RaidWarning.ogg`            | The raid-warning klaxon. Loud; reserve for genuine alerts. |
| `Notify`   | `Sound\Interface\AuctionWindowOpen.ogg`      | Softer; auction-window-style notification.          |
| `LevelUp`  | `Sound\Interface\LevelUp.ogg`                | Celebratory; achievements, milestones.              |

Sound paths are stable across the modern WoW clients Cairn targets. Play with `PlaySoundFile(path, "Master")` — the channel arg matters; `"Master"` plays even when the user has SFX volume muted, which is usually what you want for an addon notification.

## Adding your own assets

### Adding a private entry

Private entries are visible to `Cairn.Media` consumers only. They never reach LSM.

1. Drop the file in `Cairn/CairnMedia/Assets/Private/<type>/<filename>`. Example: `Assets/Private/fonts/Inter-Regular.otf`.
2. Add one line in the matching `_registerPrivate*()` function inside `Cairn-Media-1.0.lua`:

```lua
registerPrivate("font", "Inter", PRIVATE_ASSETS .. [[fonts\Inter-Regular.otf]])
```

3. `/reload` in-game. `Cairn.Media:GetFont("Inter")` returns the new path.

### Adding a public entry

Public entries do everything a private entry does AND get registered with LSM under `"Cairn Inter"` so other addons (WeakAuras, ElvUI, Details!, etc.) can pick them.

1. Drop the file in `Cairn/CairnMedia/Assets/Public/<type>/<filename>`.
2. Add one line in the matching `_registerPublic*()` function inside `Cairn-Media-1.0.lua`:

```lua
registerPublic("font", "Inter", PUBLIC_ASSETS .. [[fonts\Inter-Regular.otf]])
```

3. `/reload`. Both `Cairn.Media:GetFont("Inter")` AND `LSM:Fetch("font", "Cairn Inter")` return the path.

### Promoting a private entry to public

If you decide an existing private entry should be shared with the wider ecosystem, you don't need to move the file. Just add a one-line `registerPublic` call in the matching `_registerPublic*()` function — it can re-reference the same file path:

```lua
-- Already in _registerPrivateFonts():
registerPrivate("font", "Inter", PRIVATE_ASSETS .. [[fonts\Inter-Regular.otf]])

-- Add to _registerPublicFonts() to also share it via LSM:
registerPublic("font", "Inter", PRIVATE_ASSETS .. [[fonts\Inter-Regular.otf]])
```

After `/reload`, `Cairn.Media:IsPublic("font", "Inter")` returns true (public wins on collision), and the entry shows up in LSM dropdowns.

## Public API

### Path lookups

Each method returns the file path string for the given short name, or `nil` when not registered in either bucket. Public bucket is checked first.

| Method                          | Returns                                       |
|---------------------------------|-----------------------------------------------|
| `Media:GetFont(name)`           | Font file path (`.ttf` / `.otf`).             |
| `Media:GetStatusbar(name)`      | Statusbar texture path.                       |
| `Media:GetBorder(name)`         | Border texture path.                          |
| `Media:GetBackground(name)`     | Background texture path.                      |
| `Media:GetSound(name)`          | Sound file path (`.ogg` / `.mp3`).            |

The `Get*Path` aliases (`GetFontPath`, etc.) are exact synonyms reserved for theme code that reads "the path" semantically rather than "fetch from registry."

### Listing

Each method returns a fresh sorted array of short names. Optional `visibility` argument is `nil` (merged), `"public"`, or `"private"`.

| Method                                | Returns                                  |
|---------------------------------------|------------------------------------------|
| `Media:ListFonts(visibility?)`        | Short names; merged or filtered.         |
| `Media:ListStatusbars(visibility?)`   | Same shape.                              |
| `Media:ListBorders(visibility?)`      | Same shape.                              |
| `Media:ListBackgrounds(visibility?)`  | Same shape.                              |
| `Media:ListSounds(visibility?)`       | Same shape.                              |

Convenience helpers that read more naturally at call sites:

| Method                              | Equivalent to                          |
|-------------------------------------|----------------------------------------|
| `Media:ListPublicFonts()`           | `Media:ListFonts("public")`            |
| `Media:ListPrivateFonts()`          | `Media:ListFonts("private")`           |
| `Media:ListPublicStatusbars()`      | `Media:ListStatusbars("public")`       |
| `Media:ListPrivateStatusbars()`     | `Media:ListStatusbars("private")`      |
| (and the same pair for borders, backgrounds, sounds)             |

### Inspection + iteration

```lua
Media:Has("font", "Default")      -- true if in either bucket
Media:IsPublic("font", "Default") -- true if in the public bucket (LSM-registered)

for name, path in Media:Iter("font") do          -- merged
    print(name, "->", path)
end

for name, path in Media:Iter("font", "public") do -- public only
    print(name, "->", path)
end
```

### Direct LSM access

```lua
Media.LSM    -- = LibStub("LibSharedMedia-3.0", true), or nil if not loaded
```

For cases the sugar doesn't cover (one-off `LSM:Register` of consumer assets, `LSM:IsValid` checks, hash table access, etc.).

## Theme tie-in

`Cairn-Gui-Theme-Default-2.0` (MINOR ≥ 2) soft-deps on this lib at file-scope load:

```lua
local Media = LibStub("Cairn-Media-1.0", true)
local FONT_BODY    = (Media and Media:GetFont("Default")) or STANDARD_TEXT_FONT
local FONT_HEADING = (Media and Media:GetFont("Heading")) or [[Fonts\MORPHEUS.TTF]]
```

(Theme code uses the direct `LibStub` form rather than the `Cairn.Media` umbrella because Theme-Default loads before the umbrella's `__index` would necessarily be present, and because the soft-dep pattern wants an explicit `nil` rather than a missing-table error if Cairn-Media isn't loaded.)

Lookup is mode-agnostic, so if you later override the private `Default` font with a public `Default` font (e.g., a free-license Inter you've shipped), the theme picks it up automatically without needing a code change.

## Common patterns

### FontString anywhere

```lua
local font = Cairn.Media:GetFont("Default")
local fs   = frame:CreateFontString(nil, "OVERLAY")
fs:SetFont(font, 12, "")
fs:SetText("hello")
```

WoW's modern `SetFont` requires three args; pass `""` for no flags (the flags arg is mandatory on Interface 120005).

### Backdrop-style panel using Cairn assets

```lua
local Media = Cairn.Media
local panel = CreateFrame("Frame", nil, UIParent, "BackdropTemplate")
panel:SetBackdrop({
    bgFile   = Media:GetBackground("Solid"),
    edgeFile = Media:GetBorder("Tooltip"),
    edgeSize = 12,
    insets   = { left = 3, right = 3, top = 3, bottom = 3 },
})
panel:SetBackdropColor(0.06, 0.06, 0.07, 0.97)
```

### Settings dropdown listing only Cairn fonts

```lua
local choices = {}
for _, name in ipairs(Cairn.Media:ListFonts()) do
    choices[name] = name      -- {value = label} per Cairn.Settings convention
end

Cairn.Settings.New(addonName, db, {
    { key = "font", type = "dropdown", default = "Default",
      label = "Font", choices = choices },
})

-- Resolve the chosen font:
local fontPath = Cairn.Media:GetFont(db.profile.font)
```

### Settings dropdown of public-only entries (matches what other addons see)

```lua
local choices = {}
for _, name in ipairs(Cairn.Media:ListPublicFonts()) do
    choices[name] = "Cairn " .. name   -- match the LSM-registered display name
end
```

## Implementation notes

- Storage is `lib._media[visibility][type][shortName] = path`, two parallel buckets per type. No metatables, no laziness — registration runs at file-scope load and everything is immediately available.
- Hot-reload safe: the `_media` table is reused across reloads via `lib._media or {...}`, so consumers caching `Cairn.Media` between reloads see new entries without needing to re-resolve.
- LSM is a soft dependency. The lib probes via `LibStub("LibSharedMedia-3.0", true)`; if missing (embedded consumers who omitted LSM), `registerPublic` silently skips the LSM registration and the entry behaves as private. Cairn vendors LSM, so standalone configurations always have it.
- Public wins on a name collision in `Get*` lookups. Listings deduplicate (merged listings show each name once even when present in both buckets).
- The `Get*` methods return `nil` for unknown names instead of erroring. Defensive callers should `or` a fallback: `Media:GetFont("Maybe") or STANDARD_TEXT_FONT`.

## Icon glyphs (Material Symbols)

Three Material Symbols variable fonts ship as **public** entries — pick the style that fits your UI:

| Font name          | Style                                | File size |
|--------------------|--------------------------------------|-----------|
| `MaterialOutlined` | Outlined (modern, fits dark themes)  | ~11 MB    |
| `MaterialRounded`  | Rounded (friendlier, casual)         | ~15 MB    |
| `MaterialSharp`    | Sharp (industrial, dev/log feel)     | ~8 MB     |

All three are Apache 2.0; the `LICENSE.txt` ships alongside each font in `Assets/Public/fonts/Material_Symbols_<Style>/`.

To render an icon: pick a font, fetch its glyph string by name, set both on a FontString.

```lua
local Media = Cairn.Media

local fs = frame:CreateFontString(nil, "OVERLAY")
fs:SetFont(Media:GetFont("MaterialOutlined"), 16, "")
fs:SetText(Media:GetIconGlyph("close"))
fs:SetTextColor(1, 1, 1)
```

Recolor with `SetTextColor`. Resize by passing a different size to `SetFont`. Vector glyphs scale cleanly.

### Pre-registered icons (53)

Curated starter set covering common UI roles. All names map to canonical Material Symbols Unicode codepoints in the Private Use Area (U+E000 - U+F8FF).

| Category    | Names                                                                                        |
|-------------|----------------------------------------------------------------------------------------------|
| Navigation  | `close`, `menu`, `more_vert`, `more_horiz`, `arrow_back`, `arrow_forward`, `arrow_upward`, `arrow_downward`, `chevron_left`, `chevron_right`, `expand_more`, `expand_less`, `first_page`, `last_page` |
| Actions     | `add`, `remove`, `check`, `cancel`, `delete`, `edit`, `save`, `refresh`, `search`, `settings`, `filter_list`, `sort`, `done` |
| Status      | `info`, `warning`, `error`, `help`, `check_circle`                                            |
| Toggles     | `visibility`, `visibility_off`, `lock`, `lock_open`, `star`, `favorite`, `bookmark`           |
| Objects     | `folder`, `description`, `home`, `person`, `group`, `notifications`                           |
| WoW-flavored| `emoji_events` (trophy), `bolt`, `shield`, `speed`, `map`, `explore` (compass), `timer`, `schedule` (clock) |

### Icon API

| Method                                | Returns                                                |
|---------------------------------------|--------------------------------------------------------|
| `Media:GetIconCodepoint(name)`        | Integer codepoint (e.g., `0xE5CD`), or `nil`.          |
| `Media:GetIconGlyph(name)`            | UTF-8 glyph string ready for `SetText`, or `nil`.      |
| `Media:HasIcon(name)`                 | `true` if the name is registered.                      |
| `Media:ListIcons()`                   | Fresh sorted array of every registered icon name.      |
| `Media:IterIcons()`                   | Stateless iterator yielding `(name, codepoint)` pairs. |
| `Media:RegisterIcon(name, codepoint)` | Programmatic add. Use to extend with more glyphs.      |

`GetIconGlyph` uses the standard `utf8.char` library on modern WoW clients (8.0+) with a manual 1/2/3-byte UTF-8 encoder fallback for older flavors. All Material Symbols glyphs are in the BMP, so the fallback always succeeds.

### Adding more icon names

Material Symbols ships ~3,600 glyphs total. Only the most common 53 are pre-registered. To add more:

1. Find the glyph at https://fonts.google.com/icons. Click the icon, look at the "Code point" field in the side panel (e.g., `e3c9` for `edit`).
2. Add a one-line `registerIcon` call in `_registerIcons()` inside `Cairn-Media-1.0.lua`:

   ```lua
   registerIcon("autorenew", 0xE863)
   ```

3. `/reload`. `Cairn.Media:GetIconGlyph("autorenew")` returns the glyph.

For one-off additions from consumer code (without editing the lib), use the public method:

```lua
Cairn.Media:RegisterIcon("custom_thing", 0xE9F0)
```

### Why a private codepoint table instead of name-based ligature lookup

Material Symbols also supports ligatures (you can `SetText("close")` and the font replaces it with the close glyph). WoW's `FontString:SetText` does NOT route through a shaper that supports ligatures — it renders each codepoint as-is. So ligature lookup wouldn't work. The codepoint table is the only viable path.

## See also

- [[Cairn-Gui-2.0]] — consumes `Cairn.Media` for default font tokens via the theme tie-in.
- [[Cairn.Settings]] — pair with `:ListFonts()` / `:ListStatusbars()` to build native dropdowns.
- [LibSharedMedia-3.0](https://www.curseforge.com/wow/addons/libsharedmedia-3-0) — the cross-addon media registry. Public Cairn-Media entries appear under `"Cairn <ShortName>"` once registered.
- [Material Symbols icon picker](https://fonts.google.com/icons) — browse all ~3,600 glyphs to find codepoints to register.

# Screenshots Needed

Working list of screenshots to capture for the wiki. Image references in other pages already point to these filenames; once you take the screenshot and upload it under `screenshots/<filename>.png` in the wiki repo, the embed renders automatically.

**Naming convention:** kebab-case, lowercase, descriptive. No spaces, no underscores. PNG format. Capture at 100% UI scale where possible so text reads cleanly on Retina/HiDPI displays.

**Where to put them:** create a `screenshots/` folder at the wiki repo root. GitHub wiki images go in the same repo as the markdown.

## Capture order

These are listed in suggested capture order so you can set up the in-game state once and grab several screenshots in a row.

### Setup A: a complete demo addon running

Set up a small test addon (or load CairnSettingsDemo / CairnTest from the Cairn repo) that uses every Cairn module relevant for screenshots: `Cairn.Addon`, `Cairn.DB`, `Cairn.Settings` (with toggle + range + dropdown + anchor schema rows), `Cairn.Slash` (with several subcommands), and a movable frame registered with `Cairn.EditMode`.

| # | Filename | Where it appears | What to capture |
|---|----------|------------------|-----------------|
| 1 | `home-hero.png` | `Home.md` (top of landing page) | Side-by-side composition: Cairn-LogWindow-2.0 on the left + a Cairn-SettingsPanel-2.0 standalone panel on the right, both populated. Aim for a "marketing shot" feel. ~1200 wide. |
| 2 | `getting-started-chat-output.png` | `Getting-Started.md` (after the 25-line addon code block) | Just the chat frame area, showing the two `Cairn.Log` INFO lines from MyAddon: `init: SVs ready` and `welcome back, scale=1.0`. Crop tight to chat. |
| 3 | `slash-auto-help.png` | `Cairn.Slash.md` + `Author-Setup-Guide.md` | Chat output of `/myaddon help` with at least 3 registered subcommands visible. Shows the `[Cairn]` color prefix + sorted subcommand list. Crop tight to chat. |

### Setup B: Cairn.LogWindow with active filters

Open `/cairn log`. Make sure the buffer has entries from at least 3 different sources at multiple levels (run `/cairntest spam` if `CairnTest` is loaded). Set the Level dropdown to DEBUG, the Source dropdown to a specific addon (e.g. "Cairn"), and type a substring into the Search field.

| # | Filename | Where it appears | What to capture |
|---|----------|------------------|-----------------|
| 4 | `log-window-filtered.png` | `Cairn.LogWindow.md` + `Author-Setup-Guide.md` (LogWindow Step 4) | The full Cairn-LogWindow-2.0 with the toolbar visible (Level dropdown showing "DEBUG", Source dropdown showing a specific name, Search field with text), the body scrolled showing several filtered entries, and the status footer reading something like `showing 4 of 87 | level >=DEBUG | source=Cairn | search=loaded`. Crop to the window only. |

### Setup C: Blizzard Settings panel

`/myaddon config` (or however your demo addon opens its settings entry). Make sure the schema includes at least: a header row, a toggle, a range slider, a dropdown, and ideally an anchor row.

| # | Filename | Where it appears | What to capture |
|---|----------|------------------|-----------------|
| 5 | `settings-blizzard-panel.png` | `Cairn.Settings.md` + `Author-Setup-Guide.md` (Cairn.Settings Step 6) | The Blizzard Settings panel with the AddOns category open and your demo addon's entry selected. Show the schema-rendered rows (toggle / range / dropdown). Crop to the Settings window. |

### Setup D: Cairn-SettingsPanel-2.0 standalone panel

Either call `settings:OpenStandalone()` from your demo addon, or open the demo's panel via `/csdemo` if loaded. Schema should include all 8 types if possible: header, toggle, range, dropdown, text, color, keybind, anchor.

| # | Filename | Where it appears | What to capture |
|---|----------|------------------|-----------------|
| 6 | `settings-standalone-panel.png` | `Cairn.Settings.md` + `Author-Setup-Guide.md` (Cairn.Settings Step 6) | The standalone Cairn-Gui-2.0 settings panel showing rows for every schema type. Color row shows a tinted swatch + hex label; keybind row shows a captured shortcut like `CTRL-SHIFT-X`. Crop to the panel only. |

### Setup E: Edit Mode in Retail

Retail client only. Load a demo addon that registers a named frame with `Cairn.EditMode` (or uses the `anchor` schema). `/myaddon edit` (or `/csdemo edit`).

| # | Filename | Where it appears | What to capture |
|---|----------|------------------|-----------------|
| 7 | `edit-mode-frame.png` | `Cairn.EditMode.md` + `Author-Setup-Guide.md` (EditMode Step 5) | Edit Mode active with the Edit Mode side panel visible on the right and your demo frame highlighted (blue selection outline) somewhere in the viewport. The frame should be visibly draggable. Show enough of the screen that the context is clear; full viewport is fine. |

### Setup F: Cairn-Gui-2.0 windows

Best done in a clean game state with no other UI overlapping. Load Cairn-Gui-Demo-2.0 if available (it has every widget on a TabGroup) or write a quick test snippet.

| # | Filename | Where it appears | What to capture |
|---|----------|------------------|-----------------|
| 8 | `gui2-basic-window.png` | `Cairn-Gui-2.0.md` + `Author-Setup-Guide.md` (Cairn-Gui-2.0 Step 8) | A simple Cairn-Gui-2.0 Window with a heading Label ("Hello") and a primary-variant Button ("OK"), Stack-vertical layout. Default theme. Centered. Crop to the window. |
| 9 | `gui2-complex-window.png` | `Cairn-Gui-2.0.md` + `Author-Setup-Guide.md` (Cairn-Gui-2.0 Step 8) | A more complex Window: TabGroup with at least 2 tabs visible, content area showing a Form layout with EditBox + Slider + Dropdown (open or closed) + Checkbox + Button. Default theme. Crop to the window. |

## Quick capture script

If you want to grab Setup A, B, C, D in one session: load the standalone Cairn addon + your demo addon, run `/cairntest spam` a few times to populate the log buffer, then:

1. Open chat and screenshot for `getting-started-chat-output.png` and `slash-auto-help.png` (run `/myaddon help` first).
2. `/cairn log` → set filters → screenshot for `log-window-filtered.png`.
3. `/myaddon config` → screenshot for `settings-blizzard-panel.png`.
4. Close that panel, run the standalone open → screenshot for `settings-standalone-panel.png`.
5. (Retail only) `/myaddon edit` → screenshot for `edit-mode-frame.png`.

For Setup F (Cairn-Gui-2.0 windows): separate session, load a demo / scratch addon that builds the windows, screenshot each.

For `home-hero.png`: composite Cairn-LogWindow + standalone settings panel side-by-side. Either capture both in one shot if they fit, or stitch two screenshots.

## Image format guidance

- **PNG** preferred (lossless; clean text rendering). Avoid JPG for UI screenshots.
- **HiDPI / Retina capture** if your client supports it: text reads sharper at 2x. The wiki will scale down.
- **Crop tight** to the relevant UI element. Avoid screenshotting the whole game viewport unless the surrounding context is informative (Edit Mode is the exception).
- **No personally identifying information**. Crop or blur character names, realm names, guild names, BNet handles where they appear in the captured area.

## Once captured

1. Drop the file into `C:\Users\steve\Documents\Claude\Projects\Wikis\Cairn.wiki\screenshots\<filename>.png`.
2. `git add screenshots/<filename>.png && git commit -m "Add <filename> screenshot" && git push origin master` from the wiki folder.
3. Reload the wiki page on GitHub; the image embed renders.

If you replace a screenshot later, keep the filename the same so the markdown references don't need to change.

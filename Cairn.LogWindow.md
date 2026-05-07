# Cairn.LogWindow

Movable viewer for the [[Cairn.Log]] buffer. Built on [[Cairn-Gui-2.0]] (Window + ScrollFrame + Label body + toolbar with Level / Source `Dropdown`s, Search `EditBox`, and Clear `Button`).

![Cairn-LogWindow-2.0 showing entries with the Level dropdown set to DEBUG, the Source dropdown narrowed to "MyAddon", and a search filter applied](screenshots/log-window-filtered.png)

Open with `/cairn log` in the standalone addon, or call the public API directly.

```lua
Cairn.LogWindow:Toggle()
Cairn.LogWindow:Show()
Cairn.LogWindow:Hide()
Cairn.LogWindow:IsShown()
Cairn.LogWindow:SetSourceFilter("MyAddon")
Cairn.LogWindow:SetMinLevel("DEBUG")
Cairn.LogWindow:SetSearch("config")
Cairn.LogWindow:Refresh()
```

Requires `Cairn.Log`.

## Filter controls

The window has four inline filter controls in a single toolbar at the top:

- **Level Dropdown** — shows only entries at this level OR more severe. Default INFO. Options: TRACE / DEBUG / INFO / WARN / ERROR.
- **Source Dropdown** — narrow to a single source, or "all". Auto-populates from `Cairn.Log`'s registered loggers + live buffer entries; refreshes automatically when an unknown source logs while the window is open.
- **Search EditBox** — substring filter (case-insensitive) applied to the entry message text. Empty field = no filter.
- **Clear Button** — empties the log buffer (`Cairn.Log:Clear()`) and refreshes the window. Does NOT clear the search field; backspace or Escape does that.

A status footer at the bottom of the window shows `showing X of Y | level >=INFO | source=... | search=...`.

## Slash commands

Registered by `Cairn-Standalone-1.0` when the addon is loaded as standalone:

```
/cairn log                 toggle window
/cairn log clear           clear buffer
/cairn log level <name>    set window minimum level + global level
/cairn log source <name>   filter window to one source (or "all")
/cairn log search <query>  substring search
/cairn log echo <name>     chat-echo level
/cairn log stats           show buffer/level summary
```

The slash dispatcher prefers `Cairn-LogWindow-2.0` and falls back to `Cairn-LogWindow-1.0` if v2 isn't loaded (e.g., embedded mode without v2).

## v1 vs v2

The current default is **`Cairn-LogWindow-2.0`**, built on Cairn-Gui-2.0 widgets. Public API is identical to v1 so consumers don't need to change calls.

`Cairn-LogWindow-1.0` (raw `CreateFrame` + Blizzard templates) is still in the repo for the embedded-without-v2 case but is not the active path.

The umbrella facade (`Cairn.LogWindow`) resolves to v2 via a `rawset` trick at v2 file-scope load. The umbrella's `__index` hardcodes `-1.0` and would otherwise pin v1; v2 wins by writing directly into the cached slot.

## Strata

The window uses `DIALOG` strata explicitly. v2 Window's default is `HIGH`; the LogWindow IS itself a popup-style debug surface that should layer above any consumer Window, so it explicitly opts up one tier. This matches the v1 MINOR 2 strata fix and the [[Cairn-Gui-2.0|SettingsPanel-2.0 precedent]].

## Limitations

- **No drag-to-resize handle.** v2 Window doesn't ship a resize affordance yet. The window comes up at 720x420 and can be `:SetSize`d by consumers if needed.
- **Display caps at 200 rows by default.** Older entries are still in the buffer; widen the window's display via `Cairn.LogWindow.maxRows = N`.

## API reference

| Method | What it does |
|--------|--------------|
| `Toggle()` | Show or hide. |
| `Show()` | Build and show the window; refresh. |
| `Hide()` | Hide if shown. |
| `IsShown()` | Boolean. |
| `SetSourceFilter(name \| "all" \| nil)` | Filter to one source. `"all"` or `nil` clears it. |
| `SetMinLevel(name)` | Set the minimum level shown. Accepts level name or number. |
| `SetSearch(str \| nil)` | Substring filter. |
| `Refresh()` | Rebuild visible rows from the buffer. |

## See also

- [[Cairn.Log]] — the data source.
- [[Cairn-Gui-2.0]] — the widget toolkit underneath.
- Forge_Logs — the standalone developer dashboard that replaced the retired `Cairn.Dashboard`.

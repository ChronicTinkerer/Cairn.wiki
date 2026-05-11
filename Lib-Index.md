# Library Index

Every public Cairn library at a glance. Click through for full reference.

## Rewritten libs (build 14 — `-1.0` MAJORs)

The 12 rewritten libs all carry a `-1.0` LibStub MAJOR suffix. The preferred consumer surface is the `_G.Cairn` umbrella (`Cairn.<Name>:Method(...)`), which lazy-resolves to `LibStub("Cairn-<Name>-1.0")`.

| Library | Purpose | LibStub MAJOR |
|---------|---------|---------------|
| [[Cairn.Addon]] | `OnInit` / `OnLogin` / `OnDisable` lifecycle hooks with retro-fire | `Cairn-Addon-1.0` |
| [[Cairn.DB]] | SavedVariables wrapper with profiles + defaults | `Cairn-DB-1.0` |
| [[Cairn.Slash]] | Slash command registry with nested subcommands + auto-help | `Cairn-Slash-1.0` |
| [[Cairn.Events]] | WoW event router + internal addon-to-addon event channel | `Cairn-Events-1.0` |
| [[Cairn.Locale]] | Per-addon i18n with locale fallback + runtime-change events | `Cairn-Locale-1.0` |
| [[Cairn.Log]] | Shared categorized ring-buffer log | `Cairn-Log-1.0` |
| [[Cairn.Hooks]] | Pre / Post / Wrap hook helpers with batch cancel | `Cairn-Hooks-1.0` |
| [[Cairn.Timer]] | After / Every / Debounce / Stopwatch with ownership tracking | `Cairn-Timer-1.0` |
| Cairn.Callback | CallbackHandler-1.0 compatibility shim. Registers itself under both `Cairn-Callback-1.0` and the upstream `CallbackHandler-1.0` LibStub slots | `Cairn-Callback-1.0` |
| Cairn.Util | Small utilities organized into sub-namespaces: `Hash` (MD5 digest), `Pcall` (shared pcall wrapper), `Table` (Snapshot, MergeDefaults) | `Cairn-Util-1.0` |
| [[Cairn.Media]] | Dual-mode asset registry (private + public via LSM) with fonts, statusbars, borders, backgrounds, sounds, and Material Symbols icon glyphs | `Cairn-Media-1.0` |
| [[Cairn.Settings]] | Declarative schema bridged to Blizzard's native Settings panel | `Cairn-Settings-1.0` |
| [[Cairn.LogWindow]] | Movable viewer for the Log buffer (built on Cairn-Gui-2.0) | `Cairn-LogWindow-2.0` |

## Widget toolkit

The Cairn-Gui family was ported verbatim from the legacy Cairn (it was already feature-complete) and keeps its `-2.0` LibStub MAJORs. The Gui libs are NOT in the `Cairn.*` umbrella; access them directly via `LibStub("Cairn-Gui-2.0")`.

| Library | Purpose | LibStub MAJOR |
|---------|---------|---------------|
| [[Cairn-Gui-2.0]] | Modern widget library (Window, Button, Label, ScrollFrame, EditBox, Slider, Dropdown, TabGroup, Checkbox, Container) | `Cairn-Gui-2.0` |
| Cairn-Gui-Widgets-Standard-2.0 | Core widget set | `Cairn-Gui-Widgets-Standard-2.0` |
| Cairn-Gui-Widgets-Secure-2.0 | Secure-template widgets (ActionButton / MacroButton / UnitButton) | `Cairn-Gui-Widgets-Secure-2.0` |
| Cairn-Gui-Layouts-Extra-2.0 | Hex + Polar layout strategies | `Cairn-Gui-Layouts-Extra-2.0` |
| Cairn-Gui-Theme-Default-2.0 | Default theme bundle | `Cairn-Gui-Theme-Default-2.0` |
| Cairn-SettingsPanel-2.0 | Schema-to-panel renderer built on Cairn-Gui-2.0 | `Cairn-SettingsPanel-2.0` |

The repo folder for the Gui family is `Cairn-Gui/` (the `-2.0` was dropped from the folder name in build 14; sub-folders keep `-2.0` because they match their LibStub MAJORs).

## How libraries compose

Cairn libs are independently usable. The umbrella `Cairn` table resolves them on first access via `LibStub`. There is no required core; depend on what you use.

A common stack for a new addon: `Cairn.Addon` (lifecycle) + `Cairn.DB` (persistence) + `Cairn.Settings` (config schema) + `Cairn.Slash` (commands) + `Cairn.Log` (debugging). See [[Getting Started|Getting-Started]] for a wiring example.

## Reference implementation

The standalone Cairn addon ships a `CairnDemo` sub-addon (at `Cairn/SubAddons/CairnDemo/`) that exercises every rewritten lib through the umbrella. Use `/cairndemo run` for a 20-line PASS/FAIL smoke and `/cairndemo gui` for a visible Cairn-Gui-2.0 sanity window. Source is the most accurate "how to use Cairn" example in the project.

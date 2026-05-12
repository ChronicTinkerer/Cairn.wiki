# Library Index

Every public Cairn library at a glance. Click through for full reference.

## Rewritten libs (build 15 — `-1.0` MAJORs)

The rewritten libs all carry a `-1.0` LibStub MAJOR suffix. The preferred consumer surface is the `_G.Cairn` namespace (`Cairn.<Name>:Method(...)`), which lazy-resolves to `LibStub("Cairn-<Name>-1.0")`.

A few top-level functions live directly on the `_G.Cairn` namespace (not inside a sub-lib):

| Function | What it does | Defined in |
|----------|--------------|------------|
| `Cairn.Register(toc, addon, opts)` | Single-call orchestrator: metadata + DB + settings panel + companion-lib auto-wiring | `Cairn-Addon-1.0` |
| `Cairn.GetRegistry()` | Shallow copy of the per-tocName registry | `Cairn-Addon-1.0` |
| `Cairn.NewLibrary(name, ver, opts)` | LibStub:NewLibrary wrapper with cross-cutting setup | `Cairn-Addon-1.0` |
| `Cairn.CurrentLibrary` | Last lib registered with `SetCurrent = true` | `Cairn-Addon-1.0` |

See [[Cairn.Addon]] for full details.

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
| Cairn.Util | Small utilities organized into sub-namespaces: `Pcall` (shared pcall wrapper), `Table` (Snapshot, MergeDefaults, DeepCopy), `String` (TitleCase, NormalizeWhitespace, ParseVersion, NormalizeVersion), `Path` (Get / Set), `Numbers` (FormatWithCommas, FormatWithCommasToThousands), `Queue`, `ObjectPool`, `Bitfield`, `Array` (22 functional helpers), `Frame` (NormalizeSetPointArgs), `Texture` (AnimateSpriteSheet), `Hash` (MD5, FNV1a32, Combine), plus the top-level `Memoize` and `ResolveProviderMethod` | `Cairn-Util-1.0` |
| [[Cairn.Flow|Cairn.Flow]] | Control-flow primitives: Sequencer, Decision tree, FSM (hierarchical), Behavior tree | `Cairn-Flow-1.0` |
| [[Cairn.Media]] | Dual-mode asset registry (private + public via LSM) with fonts, statusbars, borders, backgrounds, sounds, and Material Symbols icon glyphs | `Cairn-Media-1.0` |
| [[Cairn.Settings]] | Declarative schema bridged to Blizzard's native Settings panel | `Cairn-Settings-1.0` |
| [[Cairn.LogWindow]] | Movable viewer for the Log buffer (built on Cairn-Gui-2.0) | `Cairn-LogWindow-2.0` |

## Widget toolkit

The Cairn-Gui family was ported verbatim from the legacy Cairn (it was already feature-complete) and keeps its `-2.0` LibStub MAJORs. The Gui libs are NOT in the `Cairn.*` namespace; access them directly via `LibStub("Cairn-Gui-2.0")` or via `Cairn.Register`'s `Gui = true` flag.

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

Cairn libs are independently usable. The `Cairn` namespace resolves them on first access via `LibStub`. The hard dependency is `Cairn-Core-1.0` (the namespace bootstrap, in root-level `Core.lua`) and `Cairn-Util-1.0` (shared helpers every other lib pulls from); everything else is opt-in.

A common stack for a new addon: a single `Cairn.Register(toc, Addon, { Slash = true, Events = true, DB = true })` call gives you lifecycle, slash commands, event router, persistence, and a settings panel out of the box. See [[Getting Started|Getting-Started]] for a wiring example.

## Reference implementation

The standalone Cairn addon ships a `CairnDemo` sub-addon (at `Cairn/SubAddons/CairnDemo/`) that exercises every rewritten lib through the namespace. Use `/cairndemo smokes` for the button-driven smoke runner (1000+ assertions across every Cairn-X-1.0 lib in a scrollable window) and `/cairndemo gui` for a visible Cairn-Gui-2.0 sanity window. Source is the most accurate "how to use Cairn" example in the project.

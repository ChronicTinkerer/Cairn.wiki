# Library Index

Every public Cairn library at a glance. Click through for full reference.

## Core (v0.1)

| Library | Purpose | LibStub MAJOR |
|---------|---------|---------------|
| [[Cairn.Events]] | WoW event subscription with owner-based unsubscribe | `Cairn-Events-1.0` |
| [[Cairn.Log]] | Leveled per-source logger with ring buffer + chat echo | `Cairn-Log-1.0` |
| [[Cairn.LogWindow]] | Movable viewer for the Log buffer (toggled via `/cairn log`) | `Cairn-LogWindow-2.0` (with v1 fallback) |
| [[Cairn.DB]] | SavedVariables wrapper with profiles + defaults | `Cairn-DB-1.0` |
| [[Cairn.Settings]] | Declarative schema. Renders into Blizzard Settings panel; storage-only types for text/color/keybind | `Cairn-Settings-1.0` |
| [[Cairn.Addon]] | `OnInit`/`OnLogin`/`OnEnter`/`OnLogout` lifecycle hooks | `Cairn-Addon-1.0` |
| [[Cairn.Slash]] | Generic slash router for any addon. Subcommands, aliases, auto-help | `Cairn-Slash-1.0` |

## v0.2 additions

| Library | Purpose | LibStub MAJOR |
|---------|---------|---------------|
| [[Cairn.EditMode]] | LibEditMode wrapper (optional dep, no-ops on Classic) | `Cairn-EditMode-1.0` |
| [[Cairn.Locale]] | Per-addon i18n with locale fallback chain | `Cairn-Locale-1.0` |
| [[Cairn.Hooks]] | `hooksecurefunc` wrapper that lets multiple callbacks coexist | `Cairn-Hooks-1.0` |
| [[Cairn.Sequencer]] | Step-runner for ordered async work (guides, preflight, tutorials) | `Cairn-Sequencer-1.0` |
| [[Cairn.Timer]] | Owner-grouped timers + named replacement (built-in debounce) | `Cairn-Timer-1.0` |
| [[Cairn.FSM]] | Flat state machine with async transitions, guards, per-state events | `Cairn-FSM-1.0` |
| [[Cairn.Comm]] | Addon-to-addon messaging via `CHAT_MSG_ADDON` | `Cairn-Comm-1.0` |

## Widget toolkit

| Library | Purpose | LibStub MAJOR |
|---------|---------|---------------|
| [[Cairn-Gui-2.0]] | Modern widget library (Window, Button, Label, ScrollFrame, EditBox, Slider, Dropdown, TabGroup, Checkbox, Container) | `Cairn-Gui-2.0` |

The v1 widget family (`Cairn-Gui-Tools-1.0`, `Cairn-Gui-Style-1.0`, `Cairn-Gui-Core-1.0`, `Cairn-Gui-Menu-1.0`) is derived from the BSD-licensed Diesal libraries and is also available standalone as [Diesal Continued](https://www.curseforge.com/wow/addons/diesal-continued). New code should use Cairn-Gui-2.0; the v1 family is in transition.

## Internal / advanced

| Library | Purpose | LibStub MAJOR |
|---------|---------|---------------|
| Cairn-Callback | Registry-style callback dispatcher (separate from Cairn.Events) | `Cairn-Callback-1.0` |
| Cairn-SettingsPanel-2.0 | Schema-to-panel renderer built on Cairn-Gui-2.0 | `Cairn-SettingsPanel-2.0` |

These don't get their own wiki page yet (advanced surface). See the file headers in the repo for full API.

## How libraries compose

Cairn modules are independently usable. The umbrella `Cairn` table just resolves them on first access via `LibStub`. There is no required core; depend on what you use.

A common stack for a new addon: `Cairn.Addon` (lifecycle) + `Cairn.DB` (persistence) + `Cairn.Settings` (config schema) + `Cairn.Slash` (commands) + `Cairn.Log` (debugging). See [[Getting Started|Getting-Started]] for a 25-line example wiring all five.

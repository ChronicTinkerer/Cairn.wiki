# Cairn Wiki

> Modern composable libraries for World of Warcraft addons.

Cairn is a small collection of independent, modern Lua libraries for WoW addon authors. Pick the pieces you need, leave the rest. Positioned as a fresh alternative to Ace3, designed to play well with Blizzard's modern UI surfaces.

This wiki is the **reference manual**. The repo's [README](https://github.com/ChronicTinkerer/cairn/blob/main/README.md) is the marketing page; pages here go deeper.

![Cairn LogWindow + a built-on-Cairn-Gui-2.0 settings panel side by side](screenshots/home-hero.png)

## Start here

- **[[Getting Started|Getting-Started]]** — install, embed, write your first 25-line addon
- **[[Author Setup Guide|Author-Setup-Guide]]** — step-by-step setup instructions for every module, in one combined page
- **[[Library Index|Lib-Index]]** — one-paragraph summary + link to every library
- **[[FAQ]]** — common questions about init timing, ElvUI compat, embedding, etc.
- **[[Contributing]]** — repo conventions, release pipeline, version bumping, MINOR strategy

## Library reference

Core libraries (v0.1):

- [[Cairn.Events]] — WoW event subscription
- [[Cairn.Log]] — leveled per-source logger
- [[Cairn.LogWindow]] — built-in log viewer
- [[Cairn.DB]] — SavedVariables with profiles
- [[Cairn.Settings]] — declarative schema + Blizzard panel bridge
- [[Cairn.Addon]] — addon lifecycle helpers
- [[Cairn.Slash]] — generic slash router

v0.2 additions:

- [[Cairn.EditMode]] — optional LibEditMode wrapper
- [[Cairn.Locale]] — i18n with locale fallback
- [[Cairn.Hooks]] — multi-callback hook helper
- [[Cairn.Sequencer]] — composable step runner
- [[Cairn.Timer]] — owner-grouped timers + named replacement
- [[Cairn.FSM]] — flat state machine with async transitions
- [[Cairn.Comm]] — addon-to-addon messaging

Widget toolkit:

- [[Cairn-Gui-2.0]] — modern widget library (Window, Button, ScrollFrame, EditBox, Dropdown, ...)

## Status

**Current:** v0.2.0-dev. v0.1 shipped. v0.2 in progress.

**WoW client coverage:** Retail (120005), MoP Classic (50503), TBC Anniversary (20505), Classic Era / Hardcore (11508), Experimental PTR (120007).

**Distribution:**

- [CurseForge](https://www.curseforge.com/wow/addons/cairn) (project ID 1532175)
- [Wago](https://addons.wago.io/addons/cairn) (ID `b6XemBKp`)
- [WoW Interface](https://www.wowinterface.com/downloads/info27134-Cairn.html)

## Bug reports + feature requests

Issue templates are wired up at [github.com/ChronicTinkerer/cairn/issues/new/choose](https://github.com/ChronicTinkerer/cairn/issues/new/choose). Pick the right template:

- **Bug** — the lib throws, returns wrong values, or crashes the client
- **Feature** — propose a new API or library
- **Library API question** — "how do I use X?" If the wiki doesn't cover it, file this
- **Framework gap** — "the lib technically works but forced me into a workaround"

## License

MIT. See [LICENSE](https://github.com/ChronicTinkerer/cairn/blob/main/LICENSE).

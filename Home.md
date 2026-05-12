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

The rewritten libs (all at LibStub MAJOR `Cairn-<Name>-1.0`, all reachable via the `Cairn.<Name>` namespace):

- [[Cairn.Addon]] — lifecycle helpers + `Cairn.Register` single-call orchestrator
- [[Cairn.DB]] — SavedVariables with profiles + defaults
- [[Cairn.Slash]] — slash router with nested subcommands + auto-help
- [[Cairn.Events]] — WoW event router + internal addon-to-addon channel
- [[Cairn.Locale]] — i18n with locale fallback + runtime-change events
- [[Cairn.Log]] — leveled per-source logger
- [[Cairn.LogWindow]] — built-in log viewer
- [[Cairn.Hooks]] — Pre / Post / Wrap hook helpers
- [[Cairn.Timer]] — After / Every / Debounce / Stopwatch with ownership tracking
- Cairn.Callback — CallbackHandler-1.0 upstream-compat shim
- Cairn.Util — Pcall / Table / String / Path / Numbers / Queue / ObjectPool / Bitfield / Array / Frame / Texture / Hash + Memoize / ResolveProviderMethod
- Cairn.Flow — Sequencer / Decision tree / FSM (hierarchical) / Behavior tree
- [[Cairn.Media]] — dual-mode media registry (private + public; fonts, statusbars, borders, backgrounds, sounds, icon glyphs)
- [[Cairn.Settings]] — declarative schema + Blizzard panel bridge

Widget toolkit (kept at `-2.0` MAJORs; accessed via `LibStub("Cairn-Gui-2.0")` or via `Cairn.Register`'s `Gui = true` flag):

- [[Cairn-Gui-2.0]] — modern widget library (Window, Button, ScrollFrame, EditBox, Dropdown, ...)

## Status

**Current:** build 15. Cairn-Addon orchestrator (`Cairn.Register` / `Cairn.NewLibrary` / `Cairn.GetRegistry`) shipped. 1100+ smoke assertions passing.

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

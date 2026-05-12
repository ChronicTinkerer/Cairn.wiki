# FAQ

## Why "Cairn"? What's the relationship to Ace3?

Cairn is a fresh alternative, not a fork or a successor. It targets the same problem space (composable WoW addon libraries) but is designed for the modern client tier with modern Lua patterns. Use whichever fits your project. Cairn deliberately stays small and plays well alongside Ace3 if you're already invested.

Most popular WoW addons today don't actually use Ace3 wholesale. WeakAuras, Details!, BigWigs, DBM, Plater, MRT all rolled their own architecture. Cairn is what that "rest from scratch" could look like if you started today.

## Can I use Cairn alongside Ace3 / ElvUI / Plater?

Yes. Cairn is composable; nothing prevents you from depending on Cairn AND any Ace3-based lib. The one caveat is the bundled `CallbackHandler-1.0` shim — `Cairn-Callback-1.0` also registers itself under the upstream `CallbackHandler-1.0` LibStub slot at MINOR=1, so any other CallbackHandler-1.0 implementation in the user's environment (ElvUI's, AceComm's, etc.) wins the slot. Cairn's copy is just a working fallback for when nothing else is loaded.

## My settings don't persist across `/reload`. Why?

You're touching `db.profile` at file scope. SavedVariables aren't loaded yet at file-scope eval time; doing so orphans the DB wrapper. Defer the first access to `OnInit` (or `ADDON_LOADED`). See the [[Getting Started|Getting-Started]] page's "Critical: don't read `db.profile` at file scope" section for the full explanation.

## What's the difference between `Cairn.Events` and `Cairn.Callback`?

`Cairn.Events` wraps Blizzard's WoW-event system: one global subscriber list per event name (PLAYER_LOGIN, COMBAT_LOG_EVENT_UNFILTERED, etc.). Use it to react to game state.

`Cairn.Callback` is a per-instance registry for library-to-consumer messaging: each library or object instantiates its own registry and declares custom events its consumers can subscribe to. Use it when YOUR library wants to publish events.

Different problem, different lib. They don't share code.

## Why does my v2 Window have a Dropdown that renders below it?

Window's default frame strata is `HIGH` (since `Cairn-Gui-Widgets-Standard-2.0` MINOR 3). Dropdown popups use `DIALOG`, which is one tier above. If your Window is itself a popup-style debug surface that should layer above other Windows, pass `strata = "DIALOG"` explicitly when acquiring it. See [[Cairn-Gui-2.0#strata-convention|Strata convention]].

## Should I use `Cairn-Gui-1.0` or `Cairn-Gui-2.0`?

**Cairn-Gui-2.0.** Cairn ships with no v1 widget family anymore. Existing v1 consumers should either migrate to Cairn-Gui-2.0 or pick up the standalone [Diesal Continued](https://www.curseforge.com/wow/addons/diesal-continued) addon under the original BSD-licensed `DiesalGUI-1.0` MAJORs.

## How do I get bug reports + a developer log dashboard?

Install [Forge](https://www.curseforge.com/wow/addons/forge) alongside Cairn. Forge is the developer-tools companion: per-source log viewer, Lua REPL, addon manager, API reference, bug catcher, profile inspector.

Cairn deliberately stays focused on libraries; the dashboard split was made in v0.2 (the old `Cairn.Dashboard` was retired).

## Can I depend on Cairn from a Vanilla / Hardcore / TBC Anniversary addon?

Yes. Cairn ships per-flavor TOCs: `Cairn.toc` (Retail), `Cairn_Mists.toc` (MoP Classic), `Cairn_TBC.toc` (TBC Anniversary), `Cairn_Vanilla.toc` (Classic Era / Hardcore), `Cairn_XPTR.toc` (Experimental PTR).

Caveats:

- `Cairn.Settings` uses the modern Settings API which is partially supported on Vanilla 1.15.x and TBC Anniversary 2.5.5; on flavors where the global isn't available, the lib runs in stub mode (Get/Set/OnChange still work, but `:Open` prints a warning instead of opening a panel).
- Everything else (Addon, DB, Events, Slash, Locale, Log, Hooks, Timer, Callback, Util, Media) works identically across flavors.

## How do I confirm Cairn installed correctly?

The standalone Cairn addon ships a `CairnDemo` sub-addon (`Cairn/SubAddons/CairnDemo/`). Enable it in your AddOns list, then:

- `/cairndemo smokes` — opens the button-driven smoke runner (1000+ assertions across every Cairn-X-1.0 lib in a scrollable window).
- `/cairndemo gui` — pops a visible window with a clicky button, confirming Cairn-Gui-2.0 + Theme-Default loaded.

CairnDemo also doubles as a reference implementation for new consumers — its source is the most complete worked example of using every Cairn lib through the namespace.

## How do I report a bug?

Use the [Bug report](https://github.com/ChronicTinkerer/cairn/issues/new?template=bug_report.yml) issue template. Include the Cairn build number, WoW interface number, reproduction steps, expected vs. actual, and the full Lua error text + stack if any.

## How do version numbers work?

Sequential integer build numbers. Each `release.ps1` (or GitHub Actions release workflow) run bumps `## Version:` in `Cairn.toc` by 1. Higher integer = newer. The convention switched from YYMMDDHHMM stamps on 2026-05-06; older stamped versions are still valid and any integer build is newer than any stamped version. Per-lib MINORs (`Cairn-Foo-1.0` MINOR=N) bump independently when the lib changes; see [[Contributing]] for the strategy.

## What's the license?

MIT for everything in the Cairn repo, except:

- LibStub (vendored, public domain)
- LibSharedMedia-3.0 (vendored, LGPL v2.1)
- `CairnUtil/AF_MD5.lua` (vendored kikito md5.lua + WoW compatibility tweaks, MIT; original copyright preserved in the file).

End-user addons in Steven's other projects (Vellum, Forge, Forge_*, GPSGuide) are All Rights Reserved. Cairn-the-library and Cairn-Gui-2.0 are MIT.

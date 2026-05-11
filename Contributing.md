# Contributing

Cairn is open to issues, ideas, and pull requests. This page covers the repo conventions so contributions land cleanly.

## Repo layout

```
Cairn/
  Cairn.toc                  Retail manifest (Interface 120005).
  Cairn_Mists.toc            MoP Classic.
  Cairn_TBC.toc              TBC Anniversary.
  Cairn_Vanilla.toc          Classic Era / Hardcore.
  Cairn_XPTR.toc             Experimental PTR.
                             All five share the same load order.
  CairnUtil/                 Loads FIRST; everything else pulls from here.
                             Cairn-Util.lua + Cairn-Util-Hash.lua
                             + Cairn-Util-Pcall.lua + Cairn-Util-Table.lua
                             (plus vendored AF_MD5.lua).
  CairnAddon/, CairnDB/, ... One folder per rewritten lib (all at MAJOR -1.0).
  CairnMedia/                Cairn-Media-1.0 + Cairn-Media-Icons.lua sub-file.
  CairnCallback/             Cairn-Callback-1.0 (also registers under
                             upstream CallbackHandler-1.0 slot).
  Libs/LibStub/              Vendored LibStub.
  Libs/LibSharedMedia-3.0/   Vendored LSM (unmodified).
  Cairn-Gui/                 v2 widget library + bundles. Sub-folders are
                             Cairn-Gui-Widgets-Standard-2.0/,
                             Cairn-Gui-Widgets-Secure-2.0/,
                             Cairn-Gui-Layouts-Extra-2.0/,
                             Cairn-Gui-Theme-Default-2.0/
                             (each keeps -2.0 because the folder name
                              matches the LibStub MAJOR it registers).
  CairnLogWindow-2.0/        Cairn-Gui-2.0 consumer (log viewer).
  CairnSettingsPanel-2.0/    Cairn-Gui-2.0 consumer (settings renderer).
  SubAddons/CairnDemo/       Reference-implementation sub-addon.
  README.md, CHANGELOG.md, LICENSE
```

The `.dev/` folder at the repo root holds dev-local artifacts (release.ps1, intermediate dumps, caches). Ignored by `.gitignore`.

## What's tracked, what's ignored

The repo's `.gitignore` is a strict allowlist for markdown:

- Tracked: `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`
- Ignored: every other `.md` (ARCHITECTURE.md, NOTES.md, TODO.md, design drafts, etc.)

Also ignored: PowerShell scripts (`.ps1`/`.psm1`/`.psd1`), art source files (`.psd`/`.ai`/`.fig`/etc.), all editor configs (`.vscode`, `.idea`, `.cursor`, etc.), `.dev/` folder, packager output (`.release/`, `*.zip`).

Tracked exceptions: GitHub workflow + issue templates under `.github/`, `.pkgmeta` for the BigWigs packager.

## Versioning

**Cairn package version** (`## Version:` in the TOC files): sequential integer build numbers. Each release run bumps by 1. Higher integers are newer than any older YYMMDDHHMM-stamped version (the convention changed 2026-05-06).

**Per-lib MINOR** (e.g. `Cairn-Events-1.0` MINOR=N): independent integer per library. Build 14 reset all 12 rewritten libs' MINORs to a uniform 14 (one-time alignment for the rewrite cut). After this, MINORs bump independently. Bump on:

- Public API addition (compatible) — bump MINOR
- Public API change (breaking) — bump the LibStub MAJOR (`Cairn-Events-2.0`), keep v1 loading until consumers migrate
- Internal-only fix that doesn't change public API — usually still worth a MINOR bump for telemetry

Document each MINOR bump in a comment block at the top of the lib file. Pattern:

```lua
-- MINOR history:
--   1  initial
--   2  added :GetSubcommands() / :GetSlashes() introspection
--   3  fixed: dispatch order regression when alias overlaps subcommand
local MAJOR, MINOR = "Cairn-Slash-1.0", 3
```

## CHANGELOG

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format, loosely. Section ordering per release: Added, Changed, Deprecated, Removed, Fixed, Security.

Pending changes go under `## [Unreleased]` at the top. Each release.ps1 run rolls `[Unreleased]` into `## [N]` with the new build number and date.

Each entry should name the affected library + MINOR bump and explain the consumer impact, not the implementation. Example:

```markdown
- **Cairn-Slash-1.0 MINOR=2** — added public introspection methods so dev/debug UIs don't have to read the private `_subs` / `_slashes` tables.
  - `slash:GetSubcommands()` returns a fresh array of `{ name = "config", help = "open the config panel" }` entries sorted by name.
  - `slash:GetSlashes()` returns a fresh array of every slash this object responds to (primary + aliases).
```

## Release pipeline

The release workflow lives at `.github/workflows/release.yml` and uses [BigWigsMods/packager](https://github.com/BigWigsMods/packager) to publish to CurseForge, Wago, and WoW Interface on tag push. The packager reads `.pkgmeta` for project IDs and exclusion rules.

For local one-off releases, the dev-only `.dev/release.ps1` does the version bump, tag, and push. (The PowerShell file is git-ignored; it lives only in the local working tree.)

A known gotcha: in VSCode, "Push (Follow Tags)" silently skips lightweight tags. Always type a tag message (annotated tag) or push tags explicitly via the terminal.

## Coding conventions

- **Tabs, not spaces**, in Lua source. Width = 4 visual.
- **No globals** except the umbrella `Cairn` table. Each lib registers via `LibStub:NewLibrary` and works with `local lib = ...`.
- **Errors caught with `pcall`** in any consumer-facing handler (event handlers, callbacks, hooks, slash dispatchers). Route to `geterrorhandler()` so a single bad subscriber doesn't kill the chain.
- **Public API documented in the file header.** A copy-pasteable usage block at the top of every lib file is the canonical reference.
- **Preserve state across LibStub upgrades.** `lib.x = lib.x or {}` for any lib-level mutable state, so a MINOR bump during dev (`/reload`) doesn't lose subscriptions / state.
- **Init timing.** Don't read SavedVariables-backed data at file scope; defer to `OnInit` or `ADDON_LOADED`. See the [[Getting Started|Getting-Started]] page.

## Issue templates

Filed bug reports use [these templates](https://github.com/ChronicTinkerer/cairn/issues/new/choose):

- **Bug** — lib throws, returns wrong values, or crashes the client
- **Feature** — propose a new API or library addition
- **Library API question** — "how do I use X?"
- **Framework gap** — "the lib technically works but forced me into a workaround"

The Framework Gap template is the input for MINOR-bump candidates: triaged gaps result in a public API addition that removes the workaround.

## Pull requests

- Fork, branch, PR. Branch name format: `feature/<short-summary>`, `fix/<short-summary>`, `gap/<short-summary>`.
- Reference any related issue in the PR description.
- Update `CHANGELOG.md`'s `[Unreleased]` section in the same PR as the code change.
- For a MINOR bump, update the file's MINOR history comment block alongside the bump.
- The CI release workflow runs on tag push, not on PR merge, so PRs don't trigger releases.

## License + provenance

MIT for everything in the Cairn repo with two exceptions:

- Vendored libs (`LibStub`, `LibSharedMedia-3.0`) keep their upstream licenses (public domain, LGPL v2.1).
- `CairnUtil/AF_MD5.lua` (vendored kikito md5.lua + WoW compatibility tweaks) is MIT with the original copyright notice preserved in the file.

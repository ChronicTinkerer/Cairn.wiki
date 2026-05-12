# Cairn.DB

SavedVariables wrapper with profiles, defaults, and migration helpers.

```lua
-- .toc:  ## SavedVariables: MyAddonDB

local db = Cairn.DB.New("MyAddonDB", {
    defaults = {
        profile = { scale = 1.0, enabled = true },
        global  = { dataVersion = 1 },
    },
    profileType = "char",  -- "char" (default) | "default"
})

print(db.profile.scale)
db.profile.scale = 1.5

db:GetCurrentProfile()
db:GetProfiles()
db:SetProfile("PvP")
db:ResetProfile()
db:DeleteProfile("OldOne")
db:CopyProfile("From", "To")

local unsub = db:OnProfileChanged(function(newName, oldName) ... end, addonName)
```

## Critical: don't read `.profile` / `.global` at file scope

WoW loads SavedVariables AFTER your addon's `.lua` files execute, but BEFORE `ADDON_LOADED` fires. Reading `db.profile` at file scope causes the lib to lazy-init while `_G[svName]` is still nil; it builds an empty table, pins the wrapper to it, and WoW then overwrites `_G[svName]` with the on-disk data — leaving your wrapper orphaned.

**Symptom:** settings appear to save but vanish after `/reload`.

**Fix:** defer the first access to `OnInit` (or `ADDON_LOADED`):

```lua
local db = Cairn.DB.New("MyAddonDB", { defaults = {...} })
ns.db = db
-- Do NOT read db.profile here.

local addon = Cairn.Addon.New("MyAddon")
function addon:OnInit()
    local _ = db.profile          -- safe: SVs are loaded
    if db.profile.foo == nil then db.profile.foo = {} end
end
```

## Profile types

The `profileType` option controls how the active profile is selected:

| Value | Behavior |
|-------|----------|
| `"char"` (default) | One profile per character (`<Name> - <Realm>`). Switching characters switches profiles. |
| `"default"` | One shared profile across the whole account. Switching characters keeps the same data. |

Authors can switch types per-call via `:SetProfile(name)` regardless of the configured type. The `profileType` is just the default for new accounts.

## Defaults are deep-copied on profile creation

The `defaults` table is the seed for any newly created profile. Existing profiles are NOT retroactively updated when you ship new defaults — to push new defaults into existing data, call `:ResetProfile()` (or design your settings to tolerate missing keys).

```lua
local db = Cairn.DB.New("MyAddonDB", {
    defaults = { profile = { scale = 1.0, enabled = true } },
})

-- New install: profile starts as { scale = 1.0, enabled = true }
-- After you ship a new default { scale = 1.0, enabled = true, theme = "dark" },
-- existing users' profiles are still { scale = 1.0, enabled = true } (theme is missing)
-- until they :ResetProfile() or you read with `db.profile.theme or "dark"`.
```

## Profile change subscription

`:OnProfileChanged` returns an unsub closure. Handler receives `(newName, oldName)`:

```lua
local unsub = db:OnProfileChanged(function(newName, oldName)
    log:Info("profile %s -> %s", oldName, newName)
    MyAddon:Reapply()
end, "MyAddon")
```

## API reference

| Method | What it does |
|--------|--------------|
| `Cairn.DB.New(svName, opts)` | Create or recover a wrapper. `svName` matches `## SavedVariables:`. |
| `db.profile`, `db.global`, `db.char` | Live tables. Mutate to persist. |
| `db:GetCurrentProfile()` | Active profile name. |
| `db:GetProfiles()` | Array of all known profile names. |
| `db:SetProfile(name)` | Switch to (or create) a profile. Fires OnProfileChanged. |
| `db:ResetProfile(name?)` | Reset to defaults (current profile if `name` is nil). |
| `db:DeleteProfile(name)` | Drop a non-active profile. |
| `db:CopyProfile(from, to)` | Deep-copy. Overwrites `to`. |
| `db:OnProfileChanged(fn, owner)` | Subscribe; returns unsub closure. |

## MINOR 16 — Automatic SV shrinkage on PLAYER_LOGOUT

At PLAYER_LOGOUT, Cairn.DB walks every registered instance and strips per-key values that equal the consumer's defaults. On the next load, the wildcardMerge pass re-fills the stripped keys transparently. **Effect:** the SV file on disk shrinks proportional to how-much-the-user-stuck-with-defaults; load time stays identical.

No consumer wiring required — `:New(svName, defaults)` installs a lazy PLAYER_LOGOUT listener the first time an instance is created with non-nil defaults. Addons that don't pass defaults pay zero cost.

### Blocker rule (table-default vs scalar user value)

The walk never recurses into a user-set scalar where the default is a table. This prevents corrupting structural data the user (or a migration) intentionally placed there:

```lua
-- Defaults
defaults = { profile = { meta = { wrap = "table" } } }

-- User writes a scalar where the default was a table
db.profile.meta = 5

-- After PLAYER_LOGOUT: db.profile.meta stays at 5
-- (the lib doesn't try to "match" a scalar against a table default)
```

### Wildcard support

Wildcard defaults (`["*"]` one-level + `["**"]` recursive) participate in the strip pass. User-keys not covered by an explicit default are compared against the wildcard sub-default; full matches strip, partial matches keep diverged keys.

```lua
defaults = { profile = {
    characters = { ["*"] = { level = 1, xp = 0 } },
} }

-- After user plays:
-- db.profile.characters.Hero1 = { level = 1, xp = 0 }  (entirely default)
-- db.profile.characters.Hero2 = { level = 10, xp = 0 } (diverged on level)

-- After PLAYER_LOGOUT:
-- Hero1: removed entirely
-- Hero2: { level = 10 }  (xp stripped, level kept)
```

### Manual trigger

Exposed for testing and introspection (e.g. a debug "would-be-stripped" preview):

```lua
db:_RemoveDefaults()                  -- run the strip now
Cairn.DB._RunRemoveDefaults()         -- strip EVERY registered DB (what PLAYER_LOGOUT fires)
Cairn.DB._removeDefaultsWalk(t, d)    -- raw strip fn, for unit tests
```

## See also

- [[Cairn.Settings]] — declarative schema that uses Cairn.DB as its storage.
- [[Cairn.Addon]] — `OnInit` is the right place to first touch `db.profile`.
- [[Getting Started|Getting-Started]] — full init-timing example.

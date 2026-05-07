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

## See also

- [[Cairn.Settings]] — declarative schema that uses Cairn.DB as its storage.
- [[Cairn.Addon]] — `OnInit` is the right place to first touch `db.profile`.
- [[Getting Started|Getting-Started]] — full init-timing example.

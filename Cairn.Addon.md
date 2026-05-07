# Cairn.Addon

Addon lifecycle helpers. Subscribes to the standard event sequence and dispatches to your handlers.

```lua
local addon = Cairn.Addon.New("MyAddon")

function addon:OnInit()    end  -- ADDON_LOADED for your addon (SVs ready)
function addon:OnLogin()   end  -- PLAYER_LOGIN
function addon:OnEnter(isLogin, isReload) end  -- PLAYER_ENTERING_WORLD
function addon:OnLogout()  end  -- PLAYER_LOGOUT

addon:Log()                     -- lazy Cairn.Log("MyAddon"), cached
Cairn.Addon.Get("MyAddon")      -- registry lookup

-- v0.2 timestamp tracking:
addon.initFiredAt                  -- epoch seconds, or nil if not yet fired
addon.loginFiredAt
addon.enterFiredAt
addon.logoutFiredAt
```

Hooks that aren't defined are skipped. ADDON_LOADED is filtered to your addon name automatically. Errors caught with `pcall` so a single bad hook doesn't kill subsequent hooks.

Requires `Cairn.Events` (loaded automatically when you depend on Cairn).

## Lifecycle order

For your addon's first session of the game client:

1. `OnInit` — when WoW fires `ADDON_LOADED` for this addon. SavedVariables are now available.
2. `OnLogin` — `PLAYER_LOGIN`. Once per session.
3. `OnEnter` — `PLAYER_ENTERING_WORLD`. Fires multiple times: initial login, every zone-load, every `/reload`. Args: `isLogin` (true on the first fire post-login), `isReload` (true on `/reload`).
4. `OnLogout` — `PLAYER_LOGOUT`. Last chance to write SavedVariables before they're frozen.

After `/reload`:

1. `OnInit` fires again (ADDON_LOADED is re-emitted).
2. `OnLogin` does NOT fire (`/reload` doesn't re-fire PLAYER_LOGIN).
3. `OnEnter` fires with `isReload = true`.
4. `OnLogout` had fired before the reload.

## Common patterns

### Initialize DB in OnInit

```lua
local addon = Cairn.Addon.New("MyAddon")
local db    = Cairn.DB.New("MyAddonDB", { defaults = {...} })

function addon:OnInit()
    -- SavedVariables are loaded; safe to read/write db.profile
    if db.profile.firstRun == nil then
        db.profile.firstRun = time()
    end
end
```

### Welcome message in OnLogin

```lua
function addon:OnLogin()
    self:Log():Info("welcome back")
end
```

### Handle zone changes via OnEnter

```lua
function addon:OnEnter(isLogin, isReload)
    if isLogin then
        -- first time entering the world this session
    else
        -- crossed a zone boundary
    end
end
```

### Persist debug data in OnLogout

```lua
function addon:OnLogout()
    db.global.lastSeen = time()
end
```

## Logger

`addon:Log()` lazily creates and caches `Cairn.Log(addonName)`. Repeat calls return the same logger.

```lua
local addon = Cairn.Addon.New("MyAddon")
local log   = addon:Log()
log:Info("ready")
```

## Registry lookup

Other code can find an existing addon's lifecycle object by name:

```lua
local addon = Cairn.Addon.Get("MyAddon")  -- nil if not registered
```

Useful for cross-addon coordination without creating a new global.

## Timestamp tracking (v0.2)

Each lifecycle handler stores its fire-time epoch on the addon object. Read these for telemetry / debug surfaces:

```lua
print(addon.initFiredAt)    -- e.g. 1714857600 (or nil if not yet fired)
print(addon.loginFiredAt)
print(addon.enterFiredAt)
print(addon.logoutFiredAt)
```

Forge_Logs reads these to render addon load order in its Info tab.

## API reference

| Method | What it does |
|--------|--------------|
| `Cairn.Addon.New(name)` | Register a lifecycle object for this addon. |
| `Cairn.Addon.Get(name)` | Look up an existing addon. Returns nil if unregistered. |
| `addon:Log()` | Get-or-create the cached `Cairn.Log(name)` instance. |
| `addon:OnInit()` | Override. Fired on ADDON_LOADED. |
| `addon:OnLogin()` | Override. Fired on PLAYER_LOGIN. |
| `addon:OnEnter(isLogin, isReload)` | Override. Fired on PLAYER_ENTERING_WORLD. |
| `addon:OnLogout()` | Override. Fired on PLAYER_LOGOUT. |
| `addon.initFiredAt` / `loginFiredAt` / `enterFiredAt` / `logoutFiredAt` | Epoch timestamps; nil if not yet fired. |

## See also

- [[Cairn.Events]] — what `Cairn.Addon` uses internally.
- [[Cairn.Log]] — `addon:Log()` is sugar for it.
- [[Cairn.DB]] — `OnInit` is the right place to first touch `db.profile`.

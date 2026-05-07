# Cairn.Log

Leveled, per-source logger with a ring buffer, optional chat echo, and configurable persistence to SavedVariables.

```lua
local log = Cairn.Log("MyAddon")
log:Info("loaded v%s", "1.0")
log:Warn("config key %q deprecated", k)
log:Error("parse failed: %s", err)
log:SetLevel("DEBUG")

Cairn.Log:SetGlobalLevel("WARN")
Cairn.Log:SetChatEchoLevel("WARN")
Cairn.Log:SetPersistence(1000)
Cairn.Log:GetEntries(filterFn)
Cairn.Log:OnNewEntry(fn, owner)
```

## Levels

| Level | Number | Default visibility |
|-------|--------|--------------------|
| `ERROR` | 1 | shown |
| `WARN` | 2 | shown |
| `INFO` | 3 | shown, chat-echoed |
| `DEBUG` | 4 | hidden |
| `TRACE` | 5 | hidden |

The default visibility cutoff is `INFO+` (levels 1, 2, 3 are shown). Bump per-source via `log:SetLevel("DEBUG")` or globally via `Cairn.Log:SetGlobalLevel("TRACE")`.

## Per-source loggers

`Cairn.Log("MyAddon")` is sugar for `Cairn.Log.New("MyAddon")`. Repeat calls with the same source string return the same logger instance. Each logger has its own level override that wins over the global level.

```lua
local log = Cairn.Log("MyAddon")
log:Info("hi")            -- visible (INFO+ default)
log:Trace("noisy detail") -- hidden by default

log:SetLevel("TRACE")     -- per-source bump
log:Trace("noisy detail") -- now visible
log:ClearLevel()          -- back to global level
```

## Format strings

Every level method takes `printf` arguments:

```lua
log:Info("loaded v%s with %d entries", version, count)
```

Format errors are caught: a malformed format string emits the raw text plus `[LOG FORMAT ERROR: ...]` rather than throwing. Level-suppressed calls cost nothing; the format isn't applied.

## Subscribers

Subscribe to every new entry across all sources (used internally by `Cairn.LogWindow`):

```lua
local unsub = Cairn.Log:OnNewEntry(function(entry)
    -- entry = { ts = epoch_seconds, level = 1..5, source = "MyAddon", message = "formatted" }
end, "MyOwner")

unsub()  -- drop subscription
```

## Buffer + persistence

The buffer is a fixed-size ring (default 1000 entries). On logout, `Cairn.Log:DumpToSV()` returns the most recent N entries (configurable via `:SetPersistence(N)`). The standalone Cairn addon wires this to `CairnLogSV`.

Resize the buffer at runtime:

```lua
Cairn.Log:SetBufferSize(2000)
```

Embedded users get the libraries without the SavedVariables glue. Wire your own:

```lua
function MyAddon:OnLogout()
    MyAddonDB.cairnLog = Cairn.Log:DumpToSV()
end

function MyAddon:OnInit()
    if MyAddonDB.cairnLog then
        Cairn.Log:LoadFromSV(MyAddonDB.cairnLog)
    end
end
```

## API reference

| Method | What it does |
|--------|--------------|
| `Cairn.Log("Source")` / `Cairn.Log.New(s)` | Get-or-create a per-source logger. |
| `log:Trace/Debug/Info/Warn/Error(fmt, ...)` | Emit at the named level. |
| `log:SetLevel(name)` | Per-source level override. |
| `log:GetLevel()` | Current effective level (override or global). |
| `log:ClearLevel()` | Revert to global level. |
| `Cairn.Log:SetGlobalLevel(name)` | Default level for all sources. |
| `Cairn.Log:GetGlobalLevel()` | Current global level. |
| `Cairn.Log:SetChatEchoLevel(name)` | Cap chat-echo to this level + above. |
| `Cairn.Log:GetChatEchoLevel()` | Current chat-echo cap. |
| `Cairn.Log:SetPersistence(n)` | Save the last N entries on logout. 0 = off. |
| `Cairn.Log:GetEntries(filterFn?)` | Snapshot of buffer (oldest first). |
| `Cairn.Log:OnNewEntry(fn, owner)` | Subscribe to new entries. Returns unsub closure. |
| `Cairn.Log:Clear()` | Empty the buffer. |
| `Cairn.Log:Count()` | Live entries in buffer. |
| `Cairn.Log:DumpToSV()` | Return a table for SavedVariables. |
| `Cairn.Log:LoadFromSV(tbl)` | Restore from SavedVariables. |
| `Cairn.Log:SetBufferSize(n)` | Resize the ring. |

## See also

- [[Cairn.LogWindow]] — UI viewer for the buffer.
- [[Cairn.Addon]] — `addon:Log()` returns a cached `Cairn.Log(addonName)`.

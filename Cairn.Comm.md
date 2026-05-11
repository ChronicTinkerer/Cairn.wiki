# Cairn.Comm

> **Status: Future work.** This library is not part of the currently-shipping Cairn build. The design notes below are preserved as a planning record for a possible future release; the lib does not exist in the addon today. For the libraries that DO ship, see [Lib-Index](Lib-Index).

Thin wrapper over `CHAT_MSG_ADDON` / `C_ChatInfo.SendAddonMessage`. Each addon picks a prefix (max 16 chars) and subscribes to incoming messages on that prefix. Supports `PARTY` / `RAID` / `INSTANCE_CHAT` / `GUILD` / `WHISPER` channels plus a `SendBroadcast` that auto-picks the best one.

```lua
local C = Cairn.Comm

-- Subscribe. Returns an unsubscribe closure.
local unsub = C:Subscribe("MYADDON", function(msg, channel, sender)
    print(sender, "via", channel, ":", msg)
end, "MyAddon")

-- Send.
C:Send("MYADDON", "hello", "PARTY")
C:Send("MYADDON", "ping", "WHISPER", "Steven-Area52")

-- Broadcast: in raid -> RAID, in party -> PARTY, else guild, else nil.
C:SendBroadcast("MYADDON", "hello world")

-- Cleanup.
unsub()
C:UnsubscribeAll("MyAddon")
```

## Prefixes

WoW caps addon-message prefixes at 16 ASCII characters. Pick something unique to your addon (`"MYADDON_V1"`, `"GuideSync"`). Don't collide with well-known prefixes from popular addons.

The prefix is also what you register with the WoW client. `Cairn.Comm` calls `C_ChatInfo.RegisterAddonMessagePrefix(prefix)` internally on first subscribe so you don't need to.

## Channels

| Channel | When to use |
|---------|-------------|
| `PARTY` | When in a party (not in a raid). |
| `RAID` | When in a raid. |
| `INSTANCE_CHAT` | When in an LFG / LFD / scenario instance. |
| `GUILD` | When in a guild. |
| `WHISPER` | Direct to one player; `target` arg required. |

Use `:SendBroadcast(prefix, message)` to auto-pick: in raid → RAID, in party → PARTY, else guild, else nil.

```lua
C:GetBroadcastChannel()  -- what SendBroadcast would use right now ("RAID" / "PARTY" / "GUILD" / nil)
```

## Payload size

WoW caps each message at 255 chars. Payload chunking is the caller's problem in v0.2 — if you need to send more than 255 chars, split it yourself and reassemble on the receiving end.

A common pattern: prefix each chunk with a sequence number and a total count.

## Error isolation

Handler errors run under `pcall` so a single bad subscriber doesn't kill the dispatch chain.

## API reference

| Method | What it does |
|--------|--------------|
| `Subscribe(prefix, fn, owner)` | Listen on `prefix`. Returns unsub closure. |
| `UnsubscribeAll(owner)` | Cancel every subscription owned by `owner`. |
| `Send(prefix, message, channel, target?)` | Send. `target` only used for `WHISPER`. |
| `SendBroadcast(prefix, message)` | Auto-pick channel and send. |
| `GetBroadcastChannel()` | What `SendBroadcast` would use right now. |
| `IsRegistered(prefix)` | True if at least one subscriber exists. |
| `CountSubscribers(prefix)` | Number of live subscribers. |

## Handler signature

```lua
function(message, channel, sender) end
```

- `message` — the text payload (capped at 255 chars by WoW).
- `channel` — the channel the message came on (`"PARTY"`, `"RAID"`, etc.).
- `sender` — the sending player (`"Name-Realm"` format on cross-realm).

## See also

- WoW API docs for [`CHAT_MSG_ADDON`](https://warcraft.wiki.gg/wiki/CHAT_MSG_ADDON) and [`C_ChatInfo`](https://warcraft.wiki.gg/wiki/API_C_ChatInfo.SendAddonMessage).

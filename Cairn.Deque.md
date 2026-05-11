# Cairn.Deque

> **Status: Future work.** This library is not part of the currently-shipping Cairn build. The design notes below are preserved as a planning record for a possible future release; the lib does not exist in the addon today. For the libraries that DO ship, see [Lib-Index](Lib-Index).

A double-ended queue with O(1) push/pop at both ends. The same instance covers **deque, queue (FIFO), and stack (LIFO)** usage via method aliases — pick whichever vocabulary fits the call site. Useful for ring-buffer log tails, work queues with back-pressure, undo/redo stacks, BFS/DFS frontiers, and recent-items caches.

```lua
local d = Cairn.Deque.New({
    capacity = 100,        -- optional; nil = unbounded
    onFull   = "drop",     -- "drop" (default) or "error"
})

-- Use it as a FIFO queue:
d:Enqueue("first"); d:Enqueue("second")
print(d:Dequeue())  -- "first"

-- Or as a LIFO stack:
d:Push(1); d:Push(2); d:Push(3)
print(d:Pop(), d:Top())  -- 3   2

-- Or as a true deque (push/pop at either end):
d:PushFront("head"); d:PushBack("tail")
print(d:PopFront(), d:PopBack())  -- "head"   "tail"
```

## Three roles, one instance

`Cairn.Deque` exposes the deque-native methods plus aliases that let consumer code read naturally regardless of role:

| Role  | Add                | Remove              | Look at next         |
|-------|--------------------|---------------------|----------------------|
| Deque | `PushBack(v)` / `PushFront(v)` | `PopBack()` / `PopFront()` | `PeekBack()` / `PeekFront()` |
| Queue | `Enqueue(v)` *(= PushBack)* | `Dequeue()` *(= PopFront)* | `Peek()` *(= PeekFront)* |
| Stack | `Push(v)` *(= PushBack)* | `Pop()` *(= PopBack)* | `Top()` *(= PeekBack)* |

There's no separate `Queue` or `Stack` type — the aliases live on the same prototype and dispatch to the same underlying storage. This means a single deque can stand in for any of the three; you don't need to pick at construction time.

## Capacity + overflow behavior

```lua
local d = Cairn.Deque.New({ capacity = 3, onFull = "drop" })
d:OnDropped(function(_, v) print("evicted:", v) end)

d:Enqueue("a"); d:Enqueue("b"); d:Enqueue("c")
d:Enqueue("d")   -- prints "evicted: a"
print(d:ToArray()[1], d:ToArray()[3])  -- "b"  "d"
```

| `onFull`  | Behavior on push to a full deque                         |
|-----------|----------------------------------------------------------|
| `"drop"` *(default)* | Evict the **opposite** end, fire `Dropped`, then place the new value. |
| `"error"` | Raise a Lua error. Caller's responsibility to check `:IsFull()` first. |

**Why "opposite end"?** Drop-oldest semantics map naturally to `PushBack` (the typical ring-buffer / log-tail pattern). The symmetric rule for `PushFront` keeps the invariant *"the newest value always wins a place in the deque."* So `PushBack` evicts the front; `PushFront` evicts the back.

`capacity` is optional. Omit it for an unbounded deque — `IsFull()` always returns false and `Dropped` never fires.

## Subscriptions

Every instance exposes lazy callback hooks. Storage is created on first `:OnX` call, so unsubscribed deques pay zero overhead.

```lua
d:OnPushed(function(deque, value, side) ... end,  "MyAddon")  -- side = "front"|"back"
d:OnPopped(function(deque, value, side) ... end,  "MyAddon")
d:OnDropped(function(deque, value) ... end,       "MyAddon")  -- capacity overflow
d:OnEmptied(function(deque) ... end,              "MyAddon")  -- transitioned to empty

-- Each :OnX returns an unsubscribe closure:
local unsub = d:OnPushed(function(_, v) print("pushed", v) end)
unsub()

-- Mass cleanup by owner:
d:UnsubscribeAll("MyAddon")
```

Subscriber errors are `pcall`-trapped and routed through `geterrorhandler()`, so one bad subscriber never breaks dispatch for the others.

## Inspection + iteration

```lua
d:Size()        -- current element count
d:IsEmpty()
d:IsFull()      -- false when unbounded
d:Capacity()    -- nil when unbounded
d:Clear()       -- drops all entries; fires Emptied if non-empty
d:ToArray()     -- snapshot copy, front -> back

-- Stateless iterators:
for v in d:Iter() do print(v) end          -- front -> back
for v in d:IterReverse() do print(v) end   -- back -> front
```

Iteration runs against the storage as it stood when `:Iter()` was called; mutating the deque mid-iteration is undefined behavior (same contract as iterating a Lua table during `pairs`).

## Common patterns

### Ring-buffer log tail

```lua
local recent = Cairn.Deque.New({ capacity = 50 })  -- onFull defaults to "drop"
function logEvent(msg)
    recent:Enqueue({ ts = GetTime(), msg = msg })
end
-- recent:ToArray() always holds at most the 50 most recent events.
```

### Work queue with back-pressure

```lua
local jobs = Cairn.Deque.New({ capacity = 1000, onFull = "error" })
local ok, err = pcall(jobs.Enqueue, jobs, newJob)
if not ok then
    log:Warn("job queue full, shedding load")
end
```

### Undo stack

```lua
local undo = Cairn.Deque.New({ capacity = 100 })  -- newest 100 actions
local function performAction(action)
    undo:Push({ action = action, snapshot = currentState() })
    apply(action)
end
local function undoLast()
    local entry = undo:Pop()
    if entry then restore(entry.snapshot) end
end
```

### BFS / DFS

```lua
local frontier = Cairn.Deque.New()
frontier:Enqueue(start)
while not frontier:IsEmpty() do
    local node = frontier:Dequeue()              -- BFS: dequeue front (FIFO)
    -- local node = frontier:Pop()               -- DFS: pop back (LIFO)
    for _, neighbor in ipairs(node.neighbors) do
        if not visited[neighbor] then
            visited[neighbor] = true
            frontier:Enqueue(neighbor)
        end
    end
end
```

## Implementation notes

- Backed by the classic two-index scheme (`_first`, `_last`) over a Lua table. No element shifting (`table.remove` is O(n) and we avoid it), no ring-buffer modulus arithmetic.
- Indexes monotonically grow/shrink, but auto-reset to `0/-1` on natural drain or `:Clear()` so they don't drift forever in long-lived deques.
- Hot-reload safe: the `Deque` prototype is reused across reloads via `lib._Deque`, so existing instances pick up new method bodies without needing recreation.

## Sugar

`Cairn.Deque(opts)` is *not* aliased to `New` — call `Cairn.Deque.New(opts)` explicitly. (Unlike `Cairn.Sequencer` which has callable-table sugar, `Cairn.Deque` keeps the constructor explicit because the most idiomatic shorthand `Cairn.Deque()` reads ambiguously — "the empty deque" vs "a constructor call.")

## API reference

### Construction

| Method | What it does |
|--------|--------------|
| `Cairn.Deque.New(opts?)` | Build a new deque. `opts.capacity` is a positive integer or nil; `opts.onFull` is `"drop"` (default) or `"error"`. |

### Mutation (deque-native)

| Method | What it does |
|--------|--------------|
| `:PushBack(v)` | Append to back. May evict / error if full. Fires `Pushed` with side `"back"`. |
| `:PushFront(v)` | Prepend to front. May evict / error if full. Fires `Pushed` with side `"front"`. |
| `:PopBack()` | Remove and return back element, or nil if empty. Fires `Popped` (and `Emptied` if drained). |
| `:PopFront()` | Remove and return front element, or nil if empty. Fires `Popped` (and `Emptied` if drained). |
| `:Clear()` | Drop everything. Fires `Emptied` if non-empty. |

### Mutation (queue / stack aliases)

| Method | Equivalent to |
|--------|---------------|
| `:Enqueue(v)` | `:PushBack(v)` |
| `:Dequeue()` | `:PopFront()` |
| `:Push(v)` | `:PushBack(v)` |
| `:Pop()` | `:PopBack()` |

### Inspection

| Method | Returns |
|--------|---------|
| `:Size()` | Current element count. |
| `:IsEmpty()` | `true` when size == 0. |
| `:IsFull()` | `true` when bounded and at capacity. Always `false` if unbounded. |
| `:Capacity()` | Capacity value, or `nil` if unbounded. |
| `:PeekFront()` / `:Peek()` | Front element without removing. `nil` if empty. |
| `:PeekBack()` / `:Top()` | Back element without removing. `nil` if empty. |
| `:ToArray()` | Snapshot copy, front -> back. |
| `:Iter()` | Stateless iterator, front -> back. |
| `:IterReverse()` | Stateless iterator, back -> front. |

### Subscriptions

| Method | Subscriber signature |
|--------|---------------------|
| `:OnPushed(fn, owner?)` | `fn(deque, value, side)` where `side = "front"\|"back"` |
| `:OnPopped(fn, owner?)` | `fn(deque, value, side)` |
| `:OnDropped(fn, owner?)` | `fn(deque, value)` — fired on capacity overflow eviction |
| `:OnEmptied(fn, owner?)` | `fn(deque)` — fired when the last element leaves |
| `:UnsubscribeAll(owner)` | Cancel every subscription tagged with `owner` across all events. |

Each `:OnX` method returns an unsubscribe closure. Subscribe-during-fire is safe and correctly compacts after dispatch.

## See also

- [[Cairn.Events]] — for global WoW-event subscription (different shape: one global registry per event name).
- [[Cairn.Callback|Lib-Index]] — for general-purpose callback registries owned by libraries.
- [[Cairn.Timer]] — common driver if you want to drain a queue on a fixed cadence.

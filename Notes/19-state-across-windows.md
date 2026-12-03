# State Across Windows

`Phase 2 · Chapter 19` · `Reading time: ~20 min` · Prereqs: [16 · IPC: One-Way Messages and Main to Renderer](16-ipc-one-way-messages-and-main-to-renderer.md), [18 · Designing IPC as an API](18-designing-ipc-as-an-api.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** when several windows show the same data, keep the one real copy in main, let
windows ask for it and send **changes as intents** ("add pizza"), and have main broadcast every
new state to all windows; otherwise two windows writing at once silently overwrite each other.

**After this chapter, you can:** keep shared state in main as the single source of truth ·
broadcast changes to every window · explain the lost-update race when two windows write at once
· prevent it with intents or a version check

---

## 1. The problem: each window has its own memory

Two windows are two renderer processes (chapter 08). If each keeps its own `orders` array (in
React state, say), they drift apart the moment one changes: window A adds a pizza, window B never
hears about it.

> **Picture:** a restaurant with two waiters, each keeping orders in their own notebook. Table 5
> tells waiter A "add a dessert" and waiter B "cancel the starter". Neither notebook is right. The
> fix every restaurant uses: **one board in the kitchen**. Waiters write changes on the board, and
> everyone reads from it.

Main is the kitchen board. It outlives every window, it's the only process all windows can
reach, and it's where saving to disk happens anyway.

## 2. Main holds the state and broadcasts it

```ts
// main.ts (part 1)
import { app, BrowserWindow, ipcMain } from "electron";
import path from "node:path";

type State = { version: number; orders: string[] };
let state: State = { version: 1, orders: [] };

function broadcast() {
  for (const win of BrowserWindow.getAllWindows()) {
    if (!win.isDestroyed()) win.webContents.send("state:changed", state);
  }
}

ipcMain.handle("state:get", () => state);
```

The pattern, from a window's point of view:

1. **On start:** ask for the current state with `invoke("state:get")`. (A push sent before the
   page subscribed is lost, chapter 16, so never rely on pushes alone to start.)
2. **Subscribe** to `state:changed` and re-render whenever it arrives.
3. **To change something:** send a request to main; don't change the local copy.
4. Main updates the state, **then broadcasts** the new state to every window, including the one
   that asked.

`version` goes up by one on every change. Windows can use it to ignore stale data, and section 5
uses it to detect conflicts.

## 3. The race: two windows write at once

The tempting way to change the list: read it, change it in the page, send the whole new list
back.

```ts
// main.ts (part 2) — the race-prone way: the page sends the whole new list
ipcMain.handle("orders:replace", (_event, orders: string[]) => {
  state = { version: state.version + 1, orders };
  broadcast();
});
```

```ts
// renderer.ts
async function addTheRacyWay(item: string) {
  const { orders } = await store.get();
  await wait(100);
  await store.replace([...orders, item]);
}
```

(`wait(100)` stands for anything that takes time between reading and writing: the user typing,
a network call, a confirm dialog.)

Window A adds "pizza" and window B adds "pasta" at the same moment. For this demo, main forwards
both windows' console messages to the terminal, so you see them in one list:

```
A sees v2: [pizza]
A sees v3: [pasta]
B sees v2: [pizza]
B sees v3: [pasta]
```

**The pizza is gone.** What happened:

1. A reads `[]`. B reads `[]`.
2. A writes `[] + pizza` = `[pizza]` (version 2).
3. B writes `[] + pasta` = `[pasta]` (version 3), built from the **old** list it read before A's
   change. A's pizza is overwritten.

This is the **lost-update** problem: read, modify, write, with someone else writing in between.
No error, no warning: data just disappears. It's the same bug as two HTTP clients doing
`GET` then `PUT` on the same record.

## 4. Fix 1: send intents, not results

Let the page say **what it wants to happen**, and let main apply it to the **current** state:

```ts
// main.ts (part 3) — the safe way: the page sends an intent
ipcMain.handle("orders:add", (_event, item: string) => {
  state = { version: state.version + 1, orders: [...state.orders, item] };
  broadcast();
});
```

Both windows call `store.add(...)` at the same moment:

```
A sees v2: [pizza]
B sees v2: [pizza]
B sees v3: [pizza, pasta]
A sees v3: [pizza, pasta]
```

Both orders survive. Main handles IPC messages **one at a time** on its single thread (chapter
11), so the two `add`s can't interleave inside the handler: each one starts from the state the
previous one left.

**Important:** `orders:add`, `orders:remove(id)`, `orders:setQty(id, qty)` are better channels
than `orders:replace(list)` for this reason alone. They're also easier to validate (chapter 18).

(One caution: the guarantee holds while the handler has no `await` between reading and writing
`state`. If it awaits something in between, another message can run in that gap. Read and write
the state in one synchronous step.)

## 5. Fix 2: a version check, when the page must send a whole value

Sometimes the page edits a whole document (a settings form, a text note) and must send all of it.
Then use **optimistic concurrency**: the page sends the version it started from, and main refuses
if the state has moved on.

```ts
// main.ts (part 4)
ipcMain.handle("orders:replaceIfUnchanged", (_event, expectedVersion: number, orders: string[]) => {
  if (expectedVersion !== state.version) return { ok: false, code: "CONFLICT", current: state };
  state = { version: state.version + 1, orders };
  broadcast();
  return { ok: true };
});
```

```ts
// renderer.ts
const { version, orders } = await store.get();
await wait(100);
const item = store.name === "A" ? "pizza" : "pasta";
const result = await store.replaceIfUnchanged(version, [...orders, item]);
if (!result.ok) {
  console.log(`${store.name}: conflict, retrying on v${result.current.version}`);
  await store.replaceIfUnchanged(result.current.version, [...result.current.orders, item]);
}
```

```
A sees v2: [pizza]
B sees v2: [pizza]
B: conflict, retrying on v2
B sees v3: [pizza, pasta]
A sees v3: [pizza, pasta]
```

B's first write was based on version 1, but the state was already at version 2, so main refused
it and returned the current state. B re-applied its change on top and succeeded. Nothing was
lost. In a real form, instead of retrying blindly, you'd show "This was changed in another window"
and let the user decide.

## 6. Where the state lives, and who saves it

| Kind of state | Where |
|---|---|
| Shared by several windows, or must survive a window closing | **Main** (and saved to disk from main, chapter 30) |
| Belongs to one window only (which tab is open, a half-typed search) | That window's own React state |
| Derived from shared state (a filtered view) | Computed in the window from what main sent |

A simple rule: if two windows could ever disagree about it, it belongs in main.

---

## 7. Common mistakes

**Each window keeping its own copy of shared data.** They drift apart. Keep it in main and
broadcast.

**Read–modify–write from the page** (`replace(wholeList)`). Loses concurrent updates. Send
intents.

**Awaiting between reading and writing state in a handler.** Another message can run in the gap.
Do the update in one synchronous step.

**Starting from pushes alone.** A window that opens after the last broadcast shows nothing. Ask
with `invoke` on start, then subscribe.

**Broadcasting to destroyed windows.** `webContents.send` throws "Object has been destroyed".
Check `isDestroyed()` or remove closed windows from your list.

**Broadcasting huge states on every keystroke.** Every message is copied to every window. Send
smaller changes, or throttle.

---

## 8. How it all connects

| Idea | Where it goes next |
|---|---|
| `MessagePort`s for direct, high-volume window links | Chapter 20 |
| Saving the state to disk from main | Chapter 30 |
| State, services and handlers in a layered app | Chapter 47 |
| Syncing local state with a backend, and conflicts | Chapter 49 |
| Main's single thread processes one message at a time | Chapter 11 |

## 9. Remember this

- Shared state lives in main: the single source of truth for every window.
- Windows `invoke` the current state on start, subscribe to changes, and send requests to change it.
- Main updates, then broadcasts the new state to all windows.
- Read–modify–write from two windows loses updates silently; send intents (`add`, `remove`) instead.
- When a whole value must be sent, include the version it was based on and refuse stale writes.

---

## In interviews

| Question | Short answer |
|---|---|
| How do you keep several Electron windows in sync? | Hold the state in main, have windows fetch it on start and subscribe to changes, and broadcast every change with `webContents.send` to all windows. |
| What goes wrong if each window writes its full copy back? | Lost updates: two windows read the same version and the later write erases the earlier one. |
| How do you prevent it? | Send intents that main applies to the current state, or use a version number and reject stale writes. |

**Say it like this:** "Main is the single source of truth for shared state, like a backend for
its clients. Windows load it via `invoke`, subscribe to a broadcast, and send intents rather than
whole objects, so main applies each change to the latest state. Because main handles IPC
messages one at a time, intents can't interleave; where I must send whole documents, I add a
version check, which is optimistic concurrency."

## Test yourself

**Quick check**

<details><summary>1. Window A adds an order through main. Which windows receive the <code>state:changed</code> broadcast?</summary>

All of them, including A. A re-renders from the broadcast too, like everyone else.
</details>

<details><summary>2. Two windows call <code>orders:add</code> at the same moment. How many orders are added?</summary>

Two. Main handles the two messages one after the other, each starting from the latest state.
</details>

<details><summary>3. A window opens after the last broadcast and only subscribes to <code>state:changed</code>. What does it show until the next change?</summary>

Nothing (or its empty starting state). It should `invoke("state:get")` on start.
</details>

**Explain it**

<details><summary>4. Why does sending an intent avoid the lost update that sending the whole list causes?</summary>

The whole list is built from a copy the page read earlier, which may be stale. An intent is applied
by main to the current state at the moment it's handled, so it always builds on every earlier change.
</details>

<details><summary>5. Why does the version check catch the conflict?</summary>

Each change increases the version. A write that says "I started from version 1" when the state is
at version 2 must have been built from an old copy, so main refuses it and sends back the current
state.
</details>

<details><summary>6. Your app has a "Settings" window and the main window. Both can change the theme and the font size. A user changes the font in Settings while the main window, at the same moment, saves a theme change it made by sending the whole settings object. Afterwards the font change is gone. Explain why, and fix the design two ways.</summary>

The main window sent the whole settings object, built from an old copy that didn't have the new
font, so it overwrote the font change (a lost update). Fix 1: send intents per field
(`settings:set("theme", "dark")`), applied by main to the current settings. Fix 2: include the
settings version in the save and have main reject stale versions, so the main window re-reads and
re-applies its theme change.
</details>

---

**Previous:** [18 · Designing IPC as an API](18-designing-ipc-as-an-api.md) · **Next:** [20 · MessagePorts and Utility Processes](20-messageports-and-utility-processes.md) · [↑ Track index](../README.md)

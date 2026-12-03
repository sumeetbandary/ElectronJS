# IPC: One-Way Messages and Main to Renderer

`Phase 2 · Chapter 16` · `Reading time: ~22 min` · Prereqs: [15 · IPC: Request and Response](15-ipc-request-and-response.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** `ipcRenderer.send` + `ipcMain.on` carry one-way messages from a page to main;
`webContents.send` + `ipcRenderer.on` let main push messages to a page; two pages talk only
through main; and every listener the page adds must be removable, or it leaks.

**After this chapter, you can:** send fire-and-forget messages from the page to main · push events
from main to a window · build a safe `onSomething(callback)` subscription in the preload that
returns an unsubscribe function · pass a message from one window to another through main · avoid
listener leaks and leaking `ipcRenderer`

---

## 1. The four IPC patterns

| Pattern | Page side | Main side | Like |
|---|---|---|---|
| **Request–response** (chapter 15) | `ipcRenderer.invoke` | `ipcMain.handle` | An HTTP request |
| **Page → main, one way** | `ipcRenderer.send` | `ipcMain.on` | Posting a letter: no reply |
| **Main → page** | `ipcRenderer.on` | `win.webContents.send` | A server push (WebSocket, server-sent events) |
| **Page → page** | `send` to main, then main `send`s on | `ipcMain.on` + `webContents.send` | A chat server relaying messages |

> **Picture:** `invoke` is a phone call (ask, wait, answer). `send` is dropping a note in the
> back office's tray: no answer expected. `webContents.send` is the back office ringing a
> bell at your table: "your order's ready". And two tables never talk directly; notes go
> through the back office.

## 2. Page → main: `send` and `on`

Use it when the page reports something and needs no answer: analytics events, "user is typing",
log lines.

```ts
// main.ts (part)
ipcMain.on("log:event", (event, message: string) => {
  console.log("main: page", event.sender.id, "says:", message);
});
```

```ts
// preload.ts (part)
logEvent: (message: string) => ipcRenderer.send("log:event", message),
```

Differences from `handle`:

| `ipcMain.on` | `ipcMain.handle` |
|---|---|
| Any number of listeners per channel | Exactly one handler |
| Return value ignored; the page gets nothing back | Return value goes back to the page |
| An error in the listener stays in main | An error rejects the page's promise |

**Important:** if the page needs an answer or needs to know it worked, use `invoke`, not `send`
plus a separate reply channel. `invoke` already pairs each answer with its question.

## 3. Main → page: `webContents.send`

Main often has news the page didn't ask for: a file changed on disk, a device was plugged in, a
download progressed, an update is available. Main **pushes** it to a window:

```ts
// main.ts
import { app, BrowserWindow, ipcMain } from "electron";
import path from "node:path";

ipcMain.on("log:event", (event, message: string) => {
  console.log("main: page", event.sender.id, "says:", message);
});

app.whenReady().then(async () => {
  const win = new BrowserWindow({
    webPreferences: { preload: path.join(__dirname, "preload.cjs") },
  });
  await win.loadFile(path.join(__dirname, "index.html"));

  let count = 2;
  const timer = setInterval(() => {
    count++;
    win.webContents.send("orders:updated", count);
    if (count === 5) clearInterval(timer);
  }, 200);
});
```

The preload exposes a **subscription**: the page passes a callback and gets back a function that
unsubscribes:

```ts
// preload.ts
import { contextBridge, ipcRenderer, IpcRendererEvent } from "electron";

contextBridge.exposeInMainWorld("app", {
  logEvent: (message: string) => ipcRenderer.send("log:event", message),

  onOrdersUpdated: (callback: (count: number) => void) => {
    const listener = (_event: IpcRendererEvent, count: number) => callback(count);
    ipcRenderer.on("orders:updated", listener);
    return () => ipcRenderer.removeListener("orders:updated", listener);
  },
});
```

```ts
// renderer.ts
const app = (window as any).app;

app.logEvent("page opened");

const stop = app.onOrdersUpdated((count: number) => {
  console.log("page: orders updated, count =", count);
  if (count === 4) {
    stop();
    console.log("page: unsubscribed");
  }
});
```

Terminal:

```
main: page 1 says: page opened
```

DevTools:

```
page: orders updated, count = 3
page: orders updated, count = 4
page: unsubscribed
```

What happens:

1. The page sends "page opened"; main logs it. No reply.
2. Main pushes `orders:updated` three times (3, 4, 5).
3. The preload's `listener` receives each message and calls the page's callback with **just the
   data**, not the `event`.
4. At 4, the page calls `stop()`, which removes the exact listener. Message 5 arrives at the
   renderer but nobody listens, so nothing prints.

Two details in the preload matter:

- **It wraps the callback** (`(_event, count) => callback(count)`). Section 5 shows why.
- **It returns the unsubscribe function.** `removeListener` needs the **same** function object
  that was added, and only the preload has `listener`. Without the returned function, the page
  could never unsubscribe.

In React, this fits a `useEffect` exactly: subscribe in the effect, return `stop` as its
clean-up.

## 4. Page → page: always through main

Two windows are two renderer processes. They can't message each other directly; main relays,
like a chat server:

```ts
// main.ts
import { app, BrowserWindow, ipcMain } from "electron";
import path from "node:path";

let ordersWin: BrowserWindow;
let kitchenWin: BrowserWindow;

ipcMain.on("order:placed", (event, item: string) => {
  if (event.sender !== ordersWin.webContents) return;
  console.log("main: forwarding", item, "to the kitchen window");
  kitchenWin.webContents.send("kitchen:new-order", item);
});

function makeWindow(role: string) {
  const win = new BrowserWindow({
    webPreferences: { preload: path.join(__dirname, "preload.cjs"), additionalArguments: [`--role=${role}`] },
  });
  win.loadFile(path.join(__dirname, "index.html"));
  return win;
}

app.whenReady().then(() => {
  ordersWin = makeWindow("orders");
  kitchenWin = makeWindow("kitchen");
});
```

```ts
// preload.ts
import { contextBridge, ipcRenderer } from "electron";

const role = process.argv.find((a) => a.startsWith("--role="))?.split("=")[1];

contextBridge.exposeInMainWorld("app", {
  role,
  placeOrder: (item: string) => ipcRenderer.send("order:placed", item),
  onNewOrder: (callback: (item: string) => void) => {
    const listener = (_e: unknown, item: string) => callback(item);
    ipcRenderer.on("kitchen:new-order", listener);
    return () => ipcRenderer.removeListener("kitchen:new-order", listener);
  },
});
```

```ts
// renderer.ts
const app = (window as any).app;

if (app.role === "kitchen") {
  app.onNewOrder((item: string) => console.log("kitchen page: cook", item));
} else {
  setTimeout(() => app.placeOrder("pizza"), 500);
}
```

Terminal: `main: forwarding pizza to the kitchen window`. The kitchen window's DevTools:
`kitchen page: cook pizza`.

What happens:

1. `additionalArguments` adds `--role=…` to that renderer's `process.argv`, so one preload can
   tell the two windows apart. (Real apps more often load different pages per window.)
2. The orders page sends `order:placed`. Main **checks who sent it** (`event.sender` must be the
   orders window) before relaying: the kitchen window shouldn't be able to place orders.
3. Main sends `kitchen:new-order` to the kitchen window only.

Because every message passes through main, main stays in control: it can check, log, store, or
refuse. (Chapter 20 shows `MessagePort`s for direct, high-volume channels when relaying
becomes a bottleneck.)

## 5. Two leaks to avoid

**Leak 1: listeners that are never removed.** Every `ipcRenderer.on` adds a listener that lives
until removed. A React component that subscribes on every render, or on every mount without
clean-up, piles them up. Each one runs on every message, and holds whatever its callback
references in memory. Electron warns at the 11th listener on one channel:

```
MaxListenersExceededWarning: Possible EventEmitter memory leak detected. 11 orders:updated listeners added. Use emitter.setMaxListeners() to increase limit
```

The fix is not `setMaxListeners`: it's calling the unsubscribe function, for example as the
`useEffect` clean-up.

**Leak 2: handing the page `ipcRenderer` through the event.** It's tempting to write the preload
as `onOrdersUpdated: (callback) => ipcRenderer.on("orders:updated", callback)`. Then the
page's callback receives Electron's `event` object, whose `sender` property **is `ipcRenderer`
itself**. Electron's security docs warn against exactly this. In Electron 45, crossing the
`contextBridge` strips the methods off it, so the page can't actually use it:

```
page: count = 3 | event.sender.send is a undefined
```

But don't rely on that: it also means `ipcRenderer.on` returns `ipcRenderer` (so the page gets a
reference to it as a return value), you can't unsubscribe, and the next refactor might change the
details. Always wrap: `(_event, ...args) => callback(...args)`, and return an unsubscribe
function.

---

## 6. Common mistakes

**`send` plus a reply channel to fake a request.** Use `invoke`.

**Passing the page's callback straight to `ipcRenderer.on`.** Leaks the event (and its
`sender`) and makes unsubscribing impossible. Wrap it.

**Subscribing without unsubscribing.** Listeners pile up and leak memory; the 11th triggers a
warning.

**Sending to a window that has closed.** `webContents.send` on a destroyed window throws. Check
`win.isDestroyed()`, or remove windows from your list on `closed`.

**Relaying page-to-page messages without checking the sender.** Any window could then trigger
actions meant for one.

**Pushing before the page has loaded.** Messages sent before the page subscribes are lost. Send
after `did-finish-load`, or let the page ask for the current state with `invoke` when it starts.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| What data survives `send` | Chapter 17 |
| One typed contract for all channels, including push events | Chapter 18 |
| Broadcasting state to several windows | Chapter 19 |
| `MessagePort`s for direct channels | Chapter 20 |
| Device events pushed from main | Chapter 34 |
| Update-available events | Chapter 39 |

## 8. Remember this

- `send`/`on`: one-way, page to main, no reply. Need an answer? Use `invoke`.
- `webContents.send(channel, data)` pushes from main to one window; the preload listens with `ipcRenderer.on`.
- The preload wraps the page's callback (dropping `event`) and returns an unsubscribe function.
- Pages never talk directly: main relays, and checks `event.sender` first.
- Every subscription needs a matching unsubscribe; the 11th listener on a channel triggers a leak warning.

---

## In interviews

| Question | Short answer |
|---|---|
| How does main send a message to a renderer? | `win.webContents.send(channel, data)`; the preload listens with `ipcRenderer.on` and forwards to a page callback. |
| `invoke` vs `send`? | `invoke` is request–response with a promise; `send` is fire-and-forget. |
| How do two windows communicate? | Through main: one sends to main, main validates and forwards with `webContents.send` (or sets up a `MessagePort`). |
| How do you expose an event subscription safely? | Wrap the callback to drop the event, and return an unsubscribe function that removes that exact listener. |

**Say it like this:** "Main-to-renderer is `webContents.send`. In the preload I expose
`onX(callback)` which registers a wrapper that strips the IPC event, so `ipcRenderer` never
reaches the page, and returns an unsubscribe function, which React calls in the effect's
clean-up. Windows never talk directly: main relays and checks the sender, so it stays the single
point of control."

## Test yourself

**Quick check**

<details><summary>1. A listener registered with <code>ipcMain.on</code> returns <code>{ ok: true }</code>. What does the page receive?</summary>

Nothing. `send`/`on` is one-way; the return value is ignored.
</details>

<details><summary>2. A React component calls <code>app.onOrdersUpdated(cb)</code> in its body (not in an effect) and re-renders 20 times. What happens?</summary>

20 listeners pile up; each message runs the callback 20 times, and Electron prints a
`MaxListenersExceededWarning` at the 11th.
</details>

<details><summary>3. Main calls <code>win.webContents.send(...)</code> right after <code>loadFile</code> starts, before the page has subscribed. Does the page get the message?</summary>

No. Nobody is listening yet, so it's lost.
</details>

**Explain it**

<details><summary>4. Why must the preload, not the page, return the unsubscribe function?</summary>

`removeListener` needs the exact function object passed to `on`. That wrapper exists only in the
preload's world, so only the preload can build a function that removes it.
</details>

<details><summary>5. Why does main relay messages between windows instead of windows talking directly?</summary>

They're separate processes with no direct channel by default, and relaying keeps main in control:
it can check the sender, validate, log, and decide which window should receive what.
</details>

<details><summary>6. You're adding a "download progress" bar. Main downloads a large file and knows the percentage as it goes. Which IPC pattern carries the progress, which carries "start download", and what must the page do when the user closes the panel mid-download?</summary>

"Start download" is a request (`invoke`), so the page knows it started or failed. Progress is a push
from main with `webContents.send("download:progress", percent)`, received through a preload
`onProgress(callback)` subscription. When the panel closes, the page calls the unsubscribe function
(the effect clean-up), so the listener doesn't leak.
</details>

---

**Previous:** [15 · IPC: Request and Response](15-ipc-request-and-response.md) · **Next:** [17 · What Can Cross IPC](17-what-can-cross-ipc.md) · [↑ Track index](../README.md)

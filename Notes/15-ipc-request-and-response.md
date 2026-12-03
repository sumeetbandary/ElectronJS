# IPC: Request and Response

`Phase 2 · Chapter 15` · `Reading time: ~22 min` · Prereqs: [13 · The Preload Script](13-the-preload-script.md), [14 · Context Isolation and contextBridge](14-context-isolation-and-contextbridge.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** the page asks main for something with `ipcRenderer.invoke(channel, data)` (through
the preload), main answers with `ipcMain.handle(channel, handler)`, and the page gets a promise
that resolves with the handler's return value, or rejects if the handler throws.

**After this chapter, you can:** build a request–response IPC call through all three layers ·
return data from main, synchronously or asynchronously · explain how an error in main reaches the
page, and what's lost on the way · explain what a channel is and how to name it

---

## 1. Request and response, like an HTTP call

> **Picture:** the page phones the back office (main) with a question and waits on the line,
> doing other work while it waits, until the answer comes back. One question, one answer.

In the client–server picture (chapter 08), this is exactly an HTTP request:

| Web app | Electron |
|---|---|
| `fetch("/api/orders")` | `ipcRenderer.invoke("orders:load")` |
| Route: `app.get("/api/orders", handler)` | `ipcMain.handle("orders:load", handler)` |
| The URL path | The **channel**: a string naming the call |
| JSON response | The handler's return value, copied across |
| HTTP 500 | The handler throws; the promise rejects |

A **channel** is just a name both sides agree on. A common convention is `area:action`:
`orders:load`, `orders:save`, `settings:get`.

## 2. The three layers, end to end

**Main** registers a handler for each channel:

```ts
// main.ts
import { app, BrowserWindow, ipcMain } from "electron";
import path from "node:path";

type Order = { item: string; qty: number };
const orders: Order[] = [{ item: "pizza", qty: 2 }];

ipcMain.handle("orders:load", () => {
  console.log("main: orders:load");
  return orders;
});

ipcMain.handle("orders:save", async (event, order: Order) => {
  console.log("main: orders:save from window", event.sender.id, "with", order);
  if (order.qty < 1) {
    throw new Error("Quantity must be at least 1");
  }
  await new Promise((resolve) => setTimeout(resolve, 100));
  orders.push(order);
  return { saved: true, count: orders.length };
});

app.whenReady().then(() => {
  const win = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: { preload: path.join(__dirname, "preload.cjs") },
  });
  win.loadFile(path.join(__dirname, "index.html"));
});
```

The **preload** turns each channel into a named function for the page:

```ts
// preload.ts
import { contextBridge, ipcRenderer } from "electron";

type Order = { item: string; qty: number };

contextBridge.exposeInMainWorld("orders", {
  load: () => ipcRenderer.invoke("orders:load"),
  save: (order: Order) => ipcRenderer.invoke("orders:save", order),
});
```

The **page** calls those functions and awaits the answers:

```ts
// renderer.ts
const orders = (window as any).orders;

async function run() {
  const list = await orders.load();
  console.log("page: loaded", JSON.stringify(list));

  const result = await orders.save({ item: "pasta", qty: 1 });
  console.log("page: save result", JSON.stringify(result));

  try {
    await orders.save({ item: "salad", qty: 0 });
  } catch (err) {
    console.log("page: save failed:", (err as Error).message);
  }

  console.log("page: now", (await orders.load()).length, "orders");
}

run();
```

(`index.html` is chapter 13's page. Chapter 18 replaces `as any` with a typed contract.)

**Terminal** (main's logs):

```
main: orders:load
main: orders:save from window 1 with { item: 'pasta', qty: 1 }
main: orders:save from window 1 with { item: 'salad', qty: 0 }
Error occurred in handler for 'orders:save': Error: Quantity must be at least 1
    at /Users/you/order-board/.vite/build/main.cjs:35:11
main: orders:load
```

**DevTools** (the page's logs):

```
page: loaded [{"item":"pizza","qty":2}]
page: save result {"saved":true,"count":2}
page: save failed: Error invoking remote method 'orders:save': Error: Quantity must be at least 1
page: now 2 orders
```

(Your path and line number will differ.)

## 3. Step by step: one call

What happens when the page calls `orders.save({ item: "pasta", qty: 1 })`:

1. **Page → preload.** The page calls the wrapped function (chapter 14). It runs in the preload's
   world.
2. **Preload → main.** `ipcRenderer.invoke("orders:save", order)` copies the order into a message
   and sends it to the main process. It returns a promise immediately; the page isn't blocked
   (chapter 11).
3. **Main.** Electron finds the handler registered for `"orders:save"` and calls it with an
   `event` and a fresh copy of the order.
4. **The handler** can be synchronous (`orders:load` returns at once) or `async` (`orders:save`
   awaits). Either way, Electron waits for its result.
5. **Main → page.** The return value (`{ saved: true, count: 2 }`) is copied back, and the page's
   promise resolves with it.

**Important:** both directions **copy** the data (chapter 02). The page's `order` object and the
one main pushes into `orders` are different objects. Chapter 17 shows exactly what survives the
copy.

## 4. The `event` argument: who's asking?

Every handler gets an `event` first, before the data:

| Property | What it is | Used for |
|---|---|---|
| `event.sender` | The `webContents` of the page that called | Knowing which window asked; replying to it later |
| `event.sender.id` | A number unique to that page | Logging, per-window state (chapter 19) |
| `event.senderFrame` | The exact frame that called, including its URL | **Checking the caller is your own page** (chapter 18) |

Main serves **every** window through the same handlers, like a server serving every client.
`event` is how a handler tells them apart.

## 5. Errors: what reaches the page

When a handler throws (or its promise rejects):

1. Main logs it: `Error occurred in handler for 'orders:save': …` with the stack trace.
2. The page's promise **rejects** with a new `Error` whose message is
   `Error invoking remote method 'orders:save': Error: Quantity must be at least 1`.

Only the **message** crosses. The stack stays in main (good: you don't leak file paths into the
page), and so does every other property. A handler that throws an error with a `code`:

```ts
// main.ts
ipcMain.handle("orders:save", () => {
  const err = new Error("Order 42 already exists") as Error & { code: string };
  err.code = "DUPLICATE";
  throw err;
});

ipcMain.handle("orders:save-safe", () => {
  return { ok: false, code: "DUPLICATE", message: "Order 42 already exists" };
});
```

```ts
// renderer.ts
orders.save().catch((err: any) => console.log("thrown error: code =", err.code, "| message =", err.message));
orders.saveSafe().then((result: any) => console.log("returned result:", JSON.stringify(result)));
```

```
thrown error: code = undefined | message = Error invoking remote method 'orders:save': Error: Order 42 already exists
returned result: {"ok":false,"code":"DUPLICATE","message":"Order 42 already exists"}
```

The `code` is lost when thrown, and the message has a prefix the page has to strip. So for
**expected** failures the page must react to ("duplicate order", "file not found"), **return** a
result object instead of throwing:

```ts
type Result<T> = { ok: true; value: T } | { ok: false; code: string; message: string };
```

Keep throwing for **unexpected** failures (bugs), which the page can only report generically.

## 6. One handler per channel

`ipcMain.handle` allows exactly one handler per channel. Registering a second throws:

```ts
ipcMain.handle("orders:load", () => []);
ipcMain.handle("orders:load", () => []);
```

```
Error: Attempted to register a second handler for 'orders:load'
```

That's deliberate: a request needs exactly one answer. Register handlers **once**, at startup,
not inside `createWindow` (which may run many times, chapter 09's `activate`). To replace a
handler, call `ipcMain.removeHandler(channel)` first.

What if the page invokes a channel with **no** handler? Its promise rejects with
`No handler registered for 'channel-name'`. Useful when debugging a typo in a channel name.

---

## 7. Common mistakes

**Registering handlers inside `createWindow`.** The second window throws "Attempted to register a
second handler". Register once at startup.

**Throwing errors with extra properties and expecting them in the page.** Only the message
crosses, with a prefix. Return a result object for expected failures.

**Returning something that can't be copied** (a class instance, a function, a database
connection). Chapter 17.

**Doing slow synchronous work in a handler.** It blocks main for every window (chapter 11). Make
handlers `async` and hand heavy work off.

**Trusting the data.** The page might be compromised; validate in the handler (chapter 18).

**Channel name typos.** `"orders:laod"` rejects with "No handler registered". Chapter 18 makes
channel names typed constants.

---

## 8. How it all connects

| Idea | Where it goes next |
|---|---|
| One-way messages, and main pushing to the page | Chapter 16 |
| Exactly what data survives the copy | Chapter 17 |
| Typed channels, validation, checking the sender frame | Chapter 18 |
| Per-window state using `event.sender` | Chapter 19 |
| Why `invoke` beats `sendSync` | Chapter 11 |
| Handlers as controllers in a layered app | Chapter 47 |

## 9. Remember this

- Page → preload function → `ipcRenderer.invoke(channel, data)` → `ipcMain.handle(channel, handler)` → return value back as a resolved promise.
- Handlers can be sync or async; data is copied in both directions.
- `event.sender` is the calling page; `event.senderFrame` tells you its exact frame and URL.
- A thrown error rejects the page's promise with only its message (prefixed); return a result object for expected failures.
- One handler per channel, registered once at startup.

---

## In interviews

| Question | Short answer |
|---|---|
| How does a renderer get data from main? | Through the preload: `ipcRenderer.invoke(channel, args)` returns a promise; main answers with `ipcMain.handle(channel, handler)`. |
| What happens if the handler throws? | The renderer's promise rejects with an error carrying only the message; the stack and other properties stay in main. |
| Why `invoke` rather than `send` for requests? | `invoke` gives a promise with the answer and error handling built in; `send` is one-way. |

**Say it like this:** "Request–response IPC is `invoke` and `handle`. It's an RPC: the preload
maps a named function to a channel, main's handler validates and does the work, and the return
value comes back as the resolution of a promise. Errors reject the promise but only carry the
message, so for expected failures I return a typed result object, and I register each handler
once at startup."

## Test yourself

**Quick check**

<details><summary>1. A handler returns <code>orders</code> (an array in main). The page pushes an item onto the array it received. Does main's <code>orders</code> change?</summary>

No. The page received a copy.
</details>

<details><summary>2. The page calls <code>ipcRenderer.invoke("orders:delete", 7)</code> through a preload, but main never registered that channel. What happens?</summary>

The promise rejects with "No handler registered for 'orders:delete'".
</details>

<details><summary>3. A handler throws <code>new Error("Disk full")</code>. What is <code>err.message</code> in the page?</summary>

`Error invoking remote method '<channel>': Error: Disk full`.
</details>

**Explain it**

<details><summary>4. Why does the page's promise only get the error message, and why is that good?</summary>

The error is turned into a message to cross the process boundary; other properties and the stack
aren't sent. That keeps main's internals (file paths, stack traces) out of a page that might be
compromised.
</details>

<details><summary>5. Why should handlers be registered once, at startup, rather than when a window is created?</summary>

Handlers belong to main, not to a window, and serve every window. Registering in `createWindow`
runs again for each new window, and `ipcMain.handle` throws on a second registration for the same
channel.
</details>

<details><summary>6. Your page needs to show "That order number is already taken" in red when the user saves a duplicate, but "Something went wrong" for anything else. How do you design the <code>orders:save</code> channel's result so the page can tell these apart reliably?</summary>

Return a result object instead of throwing for the expected case:
`{ ok: false, code: "DUPLICATE", message: "…" }` on a duplicate and `{ ok: true, value }` on
success. The page checks `code`. Unexpected errors still throw, and the page shows the generic
message when its promise rejects.
</details>

---

**Previous:** [14 · Context Isolation and contextBridge](14-context-isolation-and-contextbridge.md) · **Next:** [16 · IPC: One-Way Messages and Main to Renderer](16-ipc-one-way-messages-and-main-to-renderer.md) · [↑ Track index](../README.md)

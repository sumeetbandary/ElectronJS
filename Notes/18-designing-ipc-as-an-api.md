# Designing IPC as an API

`Phase 2 · Chapter 18` · `Reading time: ~25 min` · Prereqs: [15 · IPC: Request and Response](15-ipc-request-and-response.md), [16 · IPC: One-Way Messages and Main to Renderer](16-ipc-one-way-messages-and-main-to-renderer.md), [17 · What Can Cross IPC](17-what-can-cross-ipc.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** treat IPC exactly like a public HTTP API: a small set of narrow, named channels;
one typed contract shared by main, preload and page; every input validated in main; the calling
frame checked; and never a general-purpose channel like an exposed `ipcRenderer`.

**After this chapter, you can:** write a typed IPC contract shared by all three layers · validate
input in main and return typed results · check which page is calling · explain why exposing
`ipcRenderer` or a generic `send(channel, data)` is dangerous · map preload and handlers onto
routes and controllers

---

## 1. Think "public API", not "function call"

In a web app, you'd never trust a request body: anyone can call your API with anything. The same
is true here, because the page is the part of the app most likely to be compromised (Phase 3: a
bug that lets an attacker run script in the page, called XSS).

| Web API rule | IPC version |
|---|---|
| Only the routes you define exist | Only the channels the preload exposes exist |
| Each route does one specific thing | Each channel does one specific thing (`orders:save`, not `db:query`) |
| Validate every request body on the server | Validate every argument **in main** |
| Check who's calling (auth) | Check the calling **frame** (`event.senderFrame`) |
| A typed contract (OpenAPI, shared types) | A shared TypeScript contract file |
| Return a predictable error shape | Return a `Result` object (chapter 15) |

> **Picture:** routes and controllers. The **preload is the route table**: it lists which
> endpoints exist. The **handlers in main are the controllers**: each validates its input and
> does one job. The **contract file** is the API documentation both sides compile against.

## 2. The anti-pattern: a general-purpose channel

You'll see preloads like these in tutorials and old code:

```ts
// preload.ts — DON'T
contextBridge.exposeInMainWorld("ipc", ipcRenderer);
```

```ts
// preload.ts — DON'T
contextBridge.exposeInMainWorld("ipc", {
  send: (channel: string, data: unknown) => ipcRenderer.send(channel, data),
  invoke: (channel: string, data: unknown) => ipcRenderer.invoke(channel, data),
});
```

Both let the page call **any** channel with **any** data. Every handler in main, including ones
written for internal use, for another window, or for an admin screen, is now reachable by any
script in the page. It's like an Express server with one route: `POST /run?route=anything`.

**Important:** the preload exposes **named functions**, each bound to **one** fixed channel. The
page never chooses the channel name.

## 3. The contract: one file, three users

```ts
// shared/ipc.ts — the contract, imported by main, preload and renderer
export const Channels = {
  ordersLoad: "orders:load",
  ordersSave: "orders:save",
} as const;

export type Order = { id: number; item: string; qty: number };
export type NewOrder = { item: string; qty: number };

export type Result<T> =
  | { ok: true; value: T }
  | { ok: false; code: "INVALID" | "FORBIDDEN"; message: string };

export interface OrdersApi {
  load(): Promise<Order[]>;
  save(order: NewOrder): Promise<Result<Order>>;
}
```

| Part | Prevents |
|---|---|
| `Channels` constants | Typos in channel names (`"orders:laod"`) on either side |
| `Order`, `NewOrder` | Main and the page disagreeing about data shapes |
| `Result<T>` | Ad-hoc error shapes; forces the page to handle `ok: false` |
| `OrdersApi` | The preload exposing something different from what the page expects |

The file contains **only types and constants**, nothing that needs Node or the DOM, so all three
environments can import it (chapter 12).

## 4. The preload: the route table

```ts
// preload.ts
import { contextBridge, ipcRenderer } from "electron";
import { Channels, OrdersApi } from "./shared/ipc";

const orders: OrdersApi = {
  load: () => ipcRenderer.invoke(Channels.ordersLoad),
  save: (order) => ipcRenderer.invoke(Channels.ordersSave, order),
};

contextBridge.exposeInMainWorld("orders", orders);
```

Typing the object as `OrdersApi` means TypeScript complains if the preload forgets a function or
gets a signature wrong. Each function maps to exactly one channel. That's the entire attack
surface of this window, and it fits on one screen.

## 5. The page: fully typed

```ts
// renderer.ts
import type { OrdersApi } from "./shared/ipc";

declare global {
  interface Window {
    orders: OrdersApi;
  }
}

async function run() {
  console.log("loaded:", JSON.stringify(await window.orders.load()));
  console.log("good:", JSON.stringify(await window.orders.save({ item: " pasta ", qty: 1 })));
  console.log("bad qty:", JSON.stringify(await window.orders.save({ item: "salad", qty: 9999 })));
  console.log("bad shape:", JSON.stringify(await window.orders.save("DROP TABLE" as any)));
}
run();
```

`import type` brings in only types, so nothing from the contract ends up in the page's bundle.
The `declare global` block tells TypeScript `window.orders` exists (in a real project it lives
in one `.d.ts` file). The last call uses `as any` to imitate what an attacker's script would do:
types don't exist at run time, so main still has to check.

## 6. Main: validate everything, check the caller

```ts
// main.ts
import { app, BrowserWindow, ipcMain, IpcMainInvokeEvent } from "electron";
import path from "node:path";
import { pathToFileURL } from "node:url";
import { Channels, NewOrder, Order, Result } from "./shared/ipc";

const orders: Order[] = [{ id: 1, item: "pizza", qty: 2 }];
const APP_PAGE = pathToFileURL(path.join(__dirname, "index.html")).href;

function isTrustedSender(event: IpcMainInvokeEvent): boolean {
  return event.senderFrame?.url === APP_PAGE;
}

function parseNewOrder(input: unknown): NewOrder | string {
  if (typeof input !== "object" || input === null) return "order must be an object";
  const { item, qty } = input as Record<string, unknown>;
  if (typeof item !== "string" || item.trim() === "" || item.length > 100) return "item must be 1–100 characters";
  if (!Number.isInteger(qty) || (qty as number) < 1 || (qty as number) > 50) return "qty must be a whole number from 1 to 50";
  return { item: item.trim(), qty: qty as number };
}

ipcMain.handle(Channels.ordersLoad, (event): Order[] => {
  if (!isTrustedSender(event)) throw new Error("Forbidden");
  return orders;
});

ipcMain.handle(Channels.ordersSave, (event, input: unknown): Result<Order> => {
  if (!isTrustedSender(event)) {
    console.log("main: refused orders:save from", event.senderFrame?.url.slice(0, 30));
    return { ok: false, code: "FORBIDDEN", message: "Not allowed" };
  }
  const parsed = parseNewOrder(input);
  if (typeof parsed === "string") return { ok: false, code: "INVALID", message: parsed };
  const order = { id: orders.length + 1, ...parsed };
  orders.push(order);
  return { ok: true, value: order };
});

app.whenReady().then(() => {
  const preload = path.join(__dirname, "preload.cjs");
  const appWin = new BrowserWindow({ webPreferences: { preload } });
  appWin.loadFile(path.join(__dirname, "index.html"));

  const otherWin = new BrowserWindow({ show: false, webPreferences: { preload } });
  otherWin.loadURL(`data:text/html,<script>window.orders.save({ item: "free pizza", qty: 50 }).then(r => console.log("untrusted page got:", JSON.stringify(r)))</script>`);
});
```

The second window imitates a mistake: a page that isn't yours (here a `data:` page) ended up with
the same preload. Its script calls `orders.save` like an attacker would.

Terminal:

```
main: refused orders:save from data:text/html,<script>window.
```

The app window's DevTools:

```
loaded: [{"id":1,"item":"pizza","qty":2}]
good: {"ok":true,"value":{"id":2,"item":"pasta","qty":1}}
bad qty: {"ok":false,"code":"INVALID","message":"qty must be a whole number from 1 to 50"}
bad shape: {"ok":false,"code":"INVALID","message":"order must be an object"}
```

The untrusted window's DevTools:

```
untrusted page got: {"ok":false,"code":"FORBIDDEN","message":"Not allowed"}
```

What happens:

1. **The parameter is typed `unknown`**, not `NewOrder`. Whatever the contract says, at run time
   the page can send anything; `unknown` forces the handler to check before using it.
2. **`parseNewOrder`** checks type, presence and limits, and returns a clean, trimmed value
   (`" pasta "` → `"pasta"`). Limits matter: an unlimited `qty` or a 10 MB `item` string is a bug
   or an attack.
3. **`isTrustedSender`** compares the calling frame's URL with the app's own page. The `data:`
   page is refused even though it has the exact same preload.
4. **Every failure is a typed `Result`**, so the page can show a precise message.

For larger apps, a validation library such as **zod** replaces hand-written checks like
`parseNewOrder`: you describe the shape once, and get both the check and the TypeScript type
from it.

## 7. Checking the sender in a Forge project

In development the page comes from the Vite dev server; when packaged, from a file inside
`app.asar` (chapter 12). The trusted-sender check must accept exactly those two:

```ts
// src/main.ts (Forge + Vite)
import { ipcMain, IpcMainInvokeEvent } from 'electron';
import { pathToFileURL } from 'node:url';

function isTrustedSender(event: IpcMainInvokeEvent): boolean {
  const url = event.senderFrame?.url;
  if (!url) return false;
  if (MAIN_WINDOW_VITE_DEV_SERVER_URL) {
    return new URL(url).origin === new URL(MAIN_WINDOW_VITE_DEV_SERVER_URL).origin;
  }
  return url === pathToFileURL(path.join(__dirname, `../renderer/${MAIN_WINDOW_VITE_NAME}/index.html`)).href;
}
```

A test handler that logs `event.senderFrame?.url` and the check's result printed this when called
from the app's own page, first under `npm start`, then in the packaged app:

```
sender http://localhost:5173/ trusted: true
sender file:///…/order-board.app/Contents/Resources/app.asar/.vite/renderer/main_window/index.html trusted: true
```

(The packaged path is shortened.)

(Chapter 25 replaces `file://` with a custom protocol, which makes this check a simple origin
comparison in both modes.)

Why check the frame at all, if only your windows have the preload? Because pages **navigate**:
a link, a redirect or an injected `location.href = …` can take your window to another site, and
the preload comes along. Embedded iframes can also send messages. Chapter 24 blocks navigation;
the sender check is the second lock on the same door.

## 8. A checklist for every channel

| Question | Good answer |
|---|---|
| Is it one specific action? | `orders:save`, `file:openOrderExport` (not `fs:writeFile`, `shell:run`) |
| Does the page choose paths, commands or URLs? | No: main decides them; the page passes an ID or picks through a dialog (chapter 28) |
| Is every argument validated in main, with limits? | Yes, from `unknown` |
| Is the sender checked? | Yes, against the app's own page |
| Is the result typed, with expected failures as data? | Yes, a `Result` |
| Does the preload expose only named functions? | Yes; never `ipcRenderer`, never a channel parameter |

---

## 9. Common mistakes

**Exposing `ipcRenderer` or a `send(channel, …)` wrapper.** The page can reach every handler.

**Trusting TypeScript types at run time.** They're erased; validate from `unknown`.

**Channels that take paths or commands** (`file:read(path)`, `exec(cmd)`). That's handing the
page your file system or shell. Make channels specific.

**No sender check.** A navigated or embedded page with your preload can call everything.

**Validation without limits.** A string with no maximum length or a number with no range invites
denial-of-service and bugs.

**Throwing for expected failures.** The page loses the error code. Return a `Result`.

---

## 10. How it all connects

| Idea | Where it goes next |
|---|---|
| Sharing state across windows through these channels | Chapter 19 |
| XSS: how attacker script gets into the page | Chapter 21 |
| What a compromised page can reach with a bad API | Chapter 22 |
| Blocking navigation so the right page keeps the preload | Chapter 24 |
| Custom protocols and simpler origin checks | Chapter 25 |
| The checklist item "validate the sender of all IPC messages" | Chapter 27 |
| Dialogs so the user, not the page, chooses files | Chapter 28 |
| Handlers as controllers, services behind them | Chapter 47 |

## 11. Remember this

- IPC is a public API: narrow named channels, never `ipcRenderer` or a channel parameter.
- One shared contract file (channel constants, data types, API interface) for main, preload and page.
- Main types every argument as `unknown` and validates it, with limits.
- Main checks `event.senderFrame.url` against the app's own page.
- Expected failures return a typed `Result`; the preload is the route table, handlers are controllers.

---

## In interviews

| Question | Short answer |
|---|---|
| Why never expose `ipcRenderer` to the page? | Any script in the page could then send on any channel with any data, reaching every handler in main. |
| How do you secure an IPC handler? | Narrow, specific channel; validate the arguments from `unknown` in main; check `event.senderFrame`; return typed results. |
| How do you keep main, preload and renderer in sync? | A shared contract file with channel constants, data types and the API interface, imported by all three. |

**Say it like this:** "I design IPC like a public HTTP API. The preload is the route table: named
functions, each bound to one channel, never `ipcRenderer` itself. A shared TypeScript contract
keeps the three layers in sync at compile time, but because types are erased, every handler
treats its input as `unknown`, validates it with limits, checks the sender frame against our own
origin, and returns a typed result."

## Test yourself

**Quick check**

<details><summary>1. A preload exposes <code>invoke: (channel, data) =&gt; ipcRenderer.invoke(channel, data)</code>. Main has a handler <code>admin:resetDatabase</code> meant for an admin window only. Can the main window's page call it?</summary>

Yes. The page chooses the channel name, so every handler is reachable.
</details>

<details><summary>2. The handler parameter is typed <code>order: NewOrder</code>. A compromised page sends <code>{ item: 42 }</code>. What does TypeScript do about it at run time?</summary>

Nothing. Types are erased; the handler receives `{ item: 42 }` unless it validates.
</details>

<details><summary>3. Your app's window follows a link to <code>https://evil.example</code>. Does the preload still run there?</summary>

Yes, the preload runs on every page the window loads. That's why main checks the sender's URL (and
chapter 24 blocks the navigation).
</details>

**Explain it**

<details><summary>4. Why is <code>file:read(path)</code> a bad channel even with validation that the path is a string?</summary>

The page decides which file is read, so a compromised page can read any file the app can (SSH keys,
other apps' data). A good channel is specific (`orders:loadExport(id)`), with main deciding the path,
or the user choosing it in a dialog.
</details>

<details><summary>5. Why does the shared contract file contain only types and constants?</summary>

It's imported by main (Node), the preload (sandboxed) and the page (browser). Anything that needed
Node or the DOM would break in at least one of them.
</details>

<details><summary>6. Design the IPC for "export today's orders as CSV": the user picks where to save it. List the channel(s), what the page sends, what main validates and decides, and what comes back.</summary>

One channel, `orders:exportCsv`, exposed as `orders.exportCsv(date)`. The page sends only the date
(validated in main as a real date within a sensible range). Main checks the sender, opens a native
save dialog so the user picks the path (the page never sends a path), builds the CSV and writes it.
It returns a `Result`: `{ ok: true, value: { path } }`, or `{ ok: false, code: "CANCELLED" }` if the
user closed the dialog, or another code for write errors.
</details>

---

**Previous:** [17 · What Can Cross IPC](17-what-can-cross-ipc.md) · **Next:** [19 · State Across Windows](19-state-across-windows.md) · [↑ Track index](../README.md)

# The Preload Script

`Phase 2 · Chapter 13` · `Reading time: ~20 min` · Prereqs: [08 · The Main Process and Renderer Processes](08-the-main-process-and-renderer-processes.md), [12 · Project Tooling](12-project-tooling.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** the preload script is a small, trusted script that runs inside the renderer
before the page loads, with access to a few Electron APIs (most importantly `ipcRenderer`) that
the page never gets; its job is to hand the page a short list of safe functions.

**After this chapter, you can:** explain what a preload is and why it exists · say when it runs
and what it can and can't reach · set one up in `webPreferences` · explain how the sandbox
changes what a preload may `require`

---

## 1. The problem a preload solves

From chapter 08: the page (renderer) can't reach the computer, and main can. They talk by IPC.
But the page has **no IPC tool**: no `require`, no `ipcRenderer`. So how does a button in the
page ever ask main to save a file?

You could give the page Node and `ipcRenderer` directly. That's the old, unsafe way (chapter 22):
then **any** script that ends up in the page, including an attacker's, can send any message to
main.

The preload is the answer: a separate, trusted script, written by you, that **does** have
`ipcRenderer`, and that exposes to the page only the specific functions you choose.

> **Picture:** a bank teller's window. The customer (the page) can't walk into the vault (main).
> The teller (the preload) sits behind the glass with a phone to the back office (IPC). The
> customer can only ask for the services printed on the board: "deposit", "check balance". There
> is no "open the vault" option on the board.

In the client–server picture from chapter 08, the preload is the **gateway**: it decides which
API calls exist at all.

## 2. Setting one up

The preload is named in the window's `webPreferences`:

```ts
// main.ts
import { app, BrowserWindow } from "electron";
import path from "node:path";

app.whenReady().then(() => {
  const win = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, "preload.cjs"),
    },
  });
  win.loadFile(path.join(__dirname, "index.html"));
});
```

The path must be **absolute** and point at the **built** file (with Forge, `preload.cjs` next to
`main.cjs`, chapter 12). Every window you want to have the API needs its own `preload` option;
a window without one gets nothing.

## 3. What a preload can reach, and when it runs

Here's a preload that reports on its surroundings, then exposes two values to the page:

```ts
// preload.ts
import { contextBridge } from "electron";

console.log("preload: process.type =", process.type, "| sandboxed =", process.sandboxed);
console.log("preload: document.readyState =", document.readyState);
console.log("preload: <h1> exists yet?", document.querySelector("h1") !== null);

try {
  require("node:fs");
} catch (err) {
  console.log("preload: require('node:fs') failed:", (err as Error).message);
}

window.addEventListener("DOMContentLoaded", () => {
  console.log("preload: DOM ready, <h1> says", document.querySelector("h1")?.textContent);
});

contextBridge.exposeInMainWorld("appInfo", {
  version: "1.0.0",
  platform: process.platform,
});
```

```ts
// renderer.ts  (the page's own script)
console.log("page: appInfo =", JSON.stringify((window as any).appInfo));
console.log("page: typeof require =", typeof (window as any).require, "| typeof process =", typeof (window as any).process);
```

```html
<!-- index.html -->
<!doctype html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="Content-Security-Policy" content="default-src 'self'" />
    <title>Order Board</title>
  </head>
  <body>
    <h1>Order Board</h1>
    <script type="module" src="renderer.js"></script>
  </body>
</html>
```

The window's DevTools console:

```
preload: process.type = renderer | sandboxed = true
preload: document.readyState = loading
preload: <h1> exists yet? false
preload: require('node:fs') failed: module not found: node:fs
page: appInfo = {"version":"1.0.0","platform":"darwin"}
page: typeof require = undefined | typeof process = undefined
preload: DOM ready, <h1> says Order Board
```

What happens:

1. **It runs in the renderer process** (`process.type` is `"renderer"`), so its logs go to the
   window's DevTools, not the terminal.
2. **It runs before the page.** The document is still `loading` and the `<h1>` doesn't exist
   yet. To touch the page's elements, wait for `DOMContentLoaded`.
3. **It's sandboxed** (`sandboxed = true`, the default since Electron 20): it can't
   `require("node:fs")` or any Node module.
4. **`contextBridge.exposeInMainWorld("appInfo", …)`** puts an object on the page's `window`.
   The page sees `appInfo`, and nothing else from the preload: still no `require`, no `process`.
5. The page's own script runs, then the DOM finishes, and the preload's `DOMContentLoaded`
   listener fires.

**Important:** the page gets exactly what the preload exposes, and nothing more. That list is
your app's entire attack surface from the page's side.

## 4. What exactly can a sandboxed preload use?

| Available | Not available |
|---|---|
| `require("electron")` with the renderer modules: **`contextBridge`**, **`ipcRenderer`**, `webFrame`, `webUtils`, `nativeImage`, `crashReporter` | `require` of any Node module (`fs`, `path`, `child_process`) or npm package at run time |
| A limited `process`: `platform`, `versions`, `env`, `argv`, `type`, `sandboxed`… | Node's `Buffer`, `setImmediate`, `require("events")`, `require("url")` (removed in Electron 45; use `Uint8Array`, `setTimeout`, `URL`) |
| Every web API: `document`, `window`, `fetch`, `URL`, `TextEncoder` | The file system, other programs |

So what about npm packages in the preload? With a bundler (Forge + Vite), you `import` them and
they're **bundled into** the preload file at build time, so nothing needs to be `require`d at run
time. That works as long as the package doesn't need Node itself.

**Without the sandbox** (`sandbox: false` in `webPreferences`), the preload is a different
animal:

```ts
// preload.ts, with sandbox: false
const fs = require("node:fs");
console.log("unsandboxed preload: sandboxed =", process.sandboxed, "| fs.readFileSync is", typeof fs.readFileSync);
```

```
unsandboxed preload: sandboxed = undefined | fs.readFileSync is function
```

Full Node, inside the renderer process that also runs the page. If the page is ever compromised
(Phase 3), that's much closer to the attacker. Keep the sandbox on; do Node work in main and
reach it by IPC.

## 5. What a preload should and shouldn't do

| Should | Shouldn't |
|---|---|
| Expose a **small, named API**: `saveOrder(order)`, `loadOrders()` | Expose `ipcRenderer` itself, or a generic `send(channel, data)` (chapter 18) |
| Turn each function into one IPC call | Contain business logic: that belongs in main or the page |
| Stay short enough to review in a minute | Grow into a second app |
| Wait for `DOMContentLoaded` before touching the DOM | Assume page elements exist |

A typical real preload, which you'll build in chapters 14 and 15, is barely ten lines:

```ts
// preload.ts (preview of chapter 15)
import { contextBridge, ipcRenderer } from "electron";

contextBridge.exposeInMainWorld("orders", {
  load: () => ipcRenderer.invoke("orders:load"),
  save: (order: { item: string; qty: number }) => ipcRenderer.invoke("orders:save", order),
});
```

---

## 6. Common mistakes

**A relative preload path** (`preload: "preload.js"`). It must be absolute: `path.join(__dirname, …)`.

**Pointing at the TypeScript source.** Electron runs the built `.cjs` file.

**`require("fs")` in a sandboxed preload.** Fails with "module not found". Do file work in main.

**Turning the sandbox off to make `require` work.** It hands Node to the process running the
page. Move the work to main instead.

**Touching the DOM at the top of the preload.** The page hasn't loaded; wait for `DOMContentLoaded`.

**Looking for preload logs in the terminal.** They're in the window's DevTools.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| `contextBridge` and why the page can't see the preload's variables | Chapter 14 |
| `ipcRenderer.invoke` and `ipcMain.handle` | Chapter 15 |
| Why never to expose `ipcRenderer` | Chapter 18 |
| Typing the exposed API in TypeScript | Chapter 18 |
| What the sandbox and other `webPreferences` protect | Chapters 22 and 23 |

## 8. Remember this

- The preload is your trusted script inside the renderer, set with `webPreferences.preload` (an absolute path to the built file).
- It runs before the page's scripts; wait for `DOMContentLoaded` to touch the DOM.
- Sandboxed (the default), it can `require("electron")` only: `contextBridge`, `ipcRenderer` and a few more; no Node modules.
- It exposes a small, named API to the page with `contextBridge`; the page gets nothing else.
- It's the gateway: the list of functions it exposes is everything the page can ask main for.

---

## In interviews

| Question | Short answer |
|---|---|
| What is a preload script? | A script that runs in the renderer before the page, with access to `contextBridge` and `ipcRenderer`, used to expose a safe API to the page. |
| Why not give the page `ipcRenderer` directly? | Any script in the page (including injected ones) could then send any message to main; the preload limits the page to named functions. |
| What can a sandboxed preload `require`? | Only `electron` (its renderer modules); no Node modules. |

**Say it like this:** "The preload is the gateway between an untrusted page and main. It runs
first, in the renderer, sandboxed, with only Electron's renderer APIs. Its single job is to use
`contextBridge` to expose a handful of named functions, each mapping to one IPC channel, so the
page can ask for specific things but never gets a general-purpose channel to main."

## Test yourself

**Quick check**

<details><summary>1. A preload logs <code>document.querySelector("#save")</code> at its top level. The button is in the page's HTML. What's logged?</summary>

`null`. The preload runs before the page's HTML has been parsed.
</details>

<details><summary>2. A sandboxed preload calls <code>require("node:path")</code>. What happens?</summary>

It throws "module not found: node:path". A sandboxed preload can only require `electron`.
</details>

<details><summary>3. A window is created without a <code>preload</code> option. What can its page call in main?</summary>

Nothing. With no preload, the page has no IPC access at all.
</details>

**Explain it**

<details><summary>4. Why does the preload exist, when Electron could simply give the page <code>ipcRenderer</code>?</summary>

To keep a boundary: the page might run untrusted or injected code. The preload, written and
reviewed by you, exposes only specific functions, so even a compromised page can only do what those
functions allow.
</details>

<details><summary>5. How can a sandboxed preload use an npm package if it can't <code>require</code> one?</summary>

A bundler (Vite) copies the package's code into the preload file at build time, so nothing is
required at run time. This works only for packages that don't need Node.
</details>

<details><summary>6. A teammate needs the page to show the size of a file the user picked. Their plan: set <code>sandbox: false</code> so the preload can <code>require("node:fs")</code> and expose <code>fs.statSync</code> to the page. What's wrong with it, and what would you do instead?</summary>

It gives Node to the process running the page, and exposing `fs.statSync` lets the page inspect any
path on the disk. Instead, keep the sandbox on, add an IPC handler in main like `file:getSize`
that checks the path is one the user picked, and expose one preload function that calls it.
</details>

---

**Previous:** [12 · Project Tooling](12-project-tooling.md) · **Next:** [14 · Context Isolation and contextBridge](14-context-isolation-and-contextbridge.md) · [↑ Track index](../README.md)

# The Main Process and Renderer Processes

`Phase 1 · Chapter 08` · `Reading time: ~22 min` · Prereqs: [04 · How a Browser Is Built: Chromium's Processes](04-how-a-browser-is-built-chromiums-processes.md), [07 · Your First Electron App from a Blank Folder](07-your-first-electron-app-from-a-blank-folder.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** every Electron app has one main process (Node, owns the app and every window)
and one renderer process per page (a sandboxed web page); think of them as a server and its
clients on one machine, talking over IPC.

**After this chapter, you can:** say which process runs a given line of code and what it can
reach · predict which crash takes down what · explain the client–server picture used for the
rest of this track

---

## 1. Two kinds of process

| | Main process | Renderer process |
|---|---|---|
| How many | **Exactly one** | **One per page** (each window, each embedded view) |
| Runs | Your `main.js` (the `"main"` entry) | The HTML, CSS and JS loaded into a window |
| Environment | Node.js + Electron's main APIs | A Chromium web page, sandboxed |
| Can reach | Files, programs, network, devices, native UI (menus, tray, dialogs) | The DOM and web APIs only |
| Has `require`, `fs`, `child_process` | Yes | **No** |
| Has `document`, `window` | **No** | Yes |
| Logs to | The terminal | That window's DevTools |
| Chromium name (chapter 04) | Browser process | Renderer process |
| If it dies | **The whole app ends** | Only that page goes blank |

## 2. The picture for the whole track: a server and its clients

> **Picture:** a web app you've built: a React front end in the browser, an Express server
> behind it, and an HTTP API between them. The browser can't touch the database; it asks the
> server, and the server decides.
>
> An Electron app is the same thing, squeezed onto one machine:
>
> | Web app | Electron app |
> |---|---|
> | Browser page (the client) | **Renderer** |
> | Node server | **Main process** |
> | HTTP API, routes | **IPC** channels (chapter 15) |
> | API gateway / route table that decides which calls exist | **Preload script** (chapter 13) |
> | Database, file storage | Files, devices, the OS, through Node in main |

Everything later in the track fits this picture:

- The renderer can't read files, just as a browser page can't query your database.
- Every ability you give the page is an **API endpoint** you design (chapter 18).
- Main must **validate** every request, just like a server validates every HTTP request,
  because the client might be compromised (Phase 3).
- Heavy work in main slows every client, just like a blocked server (chapter 11).

## 3. What runs where, in one app

```
┌──────────────────────── Main process (Node) ────────────────────────┐
│ main.js: app lifecycle, BrowserWindow, Menu, Tray, dialog,          │
│          fs, child_process, devices, database, auto-update          │
└───────────────┬──────────────────────────────┬──────────────────────┘
          IPC   │                              │   IPC
┌───────────────┴───────────┐    ┌─────────────┴─────────────┐
│ Renderer: Orders window   │    │ Renderer: Reports window  │
│ index.html, React, DOM    │    │ reports.html, DOM         │
│ (sandboxed, no Node)      │    │ (sandboxed, no Node)      │
└───────────────────────────┘    └───────────────────────────┘
```

Some examples:

| Code | Process | Why |
|---|---|---|
| `new BrowserWindow(...)` | Main | Windows belong to the app; only main creates them |
| `document.querySelector("h1")` | Renderer | Only a page has a DOM |
| `fs.readFile(...)` | Main | Files need Node |
| `dialog.showOpenDialog(...)` | Main | Native dialogs are main-process APIs |
| `fetch("https://api.example")` | Either | A web API in the renderer, and available in main's Node too |
| `button.addEventListener("click", …)` | Renderer | A page event |
| `Menu.setApplicationMenu(...)` | Main | The menu bar belongs to the app |

## 4. A renderer crash stays in its window

Two windows; one renderer is killed on purpose:

```js
// main.js
const { app, BrowserWindow } = require("electron");

app.whenReady().then(async () => {
  const orders = new BrowserWindow({ show: false });
  const reports = new BrowserWindow({ show: false });
  await orders.loadURL("data:text/html,<h1>Orders</h1>");
  await reports.loadURL("data:text/html,<h1>Reports</h1>");

  orders.webContents.on("render-process-gone", (event, details) => {
    console.log("orders renderer gone, reason:", details.reason);
  });

  orders.webContents.forcefullyCrashRenderer();

  setTimeout(async () => {
    const title = await reports.webContents.executeJavaScript("document.querySelector('h1').textContent");
    console.log("reports window still answers:", title);
    console.log("main process still running:", true);
    orders.reload();
    orders.webContents.once("did-finish-load", async () => {
      console.log("orders reloaded:", await orders.webContents.executeJavaScript("document.querySelector('h1').textContent"));
      app.quit();
    });
  }, 500);
});
```

(`show: false` keeps the windows hidden for this demo; `loadURL("data:text/html,…")` loads a
page from a string.)

```
orders renderer gone, reason: killed
reports window still answers: Reports
main process still running: true
orders reloaded: Orders
```

What happens:

1. `webContents` is a window's page: the object main uses to control what's inside the window.
2. `forcefullyCrashRenderer()` kills the Orders renderer. (A real crash reports
   `reason: "crashed"`; an out-of-memory one, `"oom"`.)
3. Main is told through the `render-process-gone` event. The Reports window, in its own
   process, still answers.
4. `orders.reload()` starts a fresh renderer for the same window. The app recovers without the
   user restarting anything. Chapter 43 builds proper crash recovery on this.

## 5. A main-process failure takes everything down

The main process owns every window. If it dies, they all go:

| What happens in main | Result |
|---|---|
| A native crash (in Electron itself or a native module) | The whole app disappears, every window with it |
| An uncaught JavaScript exception | Electron shows an error dialog ("A JavaScript error occurred in the main process"); the app is now in an unknown state |
| A long synchronous task | Every window freezes until it ends (chapter 11) |

**Important:** keep main small, careful and idle. Risky or heavy work goes to separate processes
(a utility process, chapter 20), where a crash costs one task, not the app.

## 6. How do they talk?

They're separate processes (chapter 02), so they share no variables. They talk by **IPC**:
messages carrying copies of plain data.

- The page wants something ("load the orders"): it sends a message; main does the work and
  replies (chapter 15).
- Main has news ("a device was plugged in"): it sends a message to the window (chapter 16).

Main can also drive a page directly through its `webContents` (load, reload, run DevTools,
`executeJavaScript` like the demo above). That's for main's own use, never a way for pages to
reach main.

## 7. How does code know where it's running?

`process.type` tells Node-side code which kind of process it's in:

| Value | Where |
|---|---|
| `"browser"` | The main process |
| `"renderer"` | A renderer's preload script (chapter 13) |
| `"utility"` | A utility process (chapter 20) |

(Page scripts have no `process` at all, which tells you something too.)

---

## 8. Common mistakes

**Putting app logic in the renderer and asking main for "raw" access.** Like a front end
asking a server for "run any SQL". Main should expose narrow actions, not tools (chapter 18).

**Trying to use `BrowserWindow`, `dialog` or `fs` in page code.** They're main-process APIs.

**Treating main as a place for heavy work.** It's the server for every window; blocking it
freezes all of them.

**Assuming a renderer crash kills the app.** It only blanks that window, and main can reload it.

---

## 9. How it all connects

| Idea | Where it goes next |
|---|---|
| Lifecycle of the main process | Chapter 09 |
| Windows and `webContents` | Chapter 10 |
| Two event loops, and why blocking main freezes all windows | Chapter 11 |
| The preload script (the gateway) | Chapter 13 |
| IPC (the API) | Chapters 15–18 |
| Utility processes for risky work | Chapter 20 |
| Crash recovery | Chapter 43 |
| A real app's layers on this picture | Chapter 47 |

## 10. Remember this

- One main process (Node, owns the app and windows); one sandboxed renderer per page.
- The renderer is the client, main is the server, IPC is the API, preload is the gateway.
- The renderer can't reach the computer; main can, and must check every request.
- A renderer crash blanks one window (main can reload it); a main crash ends the app.
- Main logs to the terminal, renderers to their DevTools.

---

## In interviews

| Question | Short answer |
|---|---|
| Main vs renderer process? | Main is a Node process that owns the app and windows and reaches the OS; each renderer is a sandboxed Chromium page with no Node. |
| What happens if a renderer crashes? | Only that window's page dies; main gets `render-process-gone` and can reload it. |
| What happens if the main process crashes? | The whole app ends, with all its windows. |
| How do they communicate? | IPC: messages with copies of plain data, through a preload bridge. |

**Say it like this:** "I think of an Electron app as a client–server app on one machine. The
renderer is the client, a sandboxed web page. Main is the server, with Node and the OS. IPC is
the API, and the preload decides which endpoints exist. So the same rules apply as for a web
backend: the server validates everything, never trusts the client, and stays responsive because
every window depends on it."

## Test yourself

**Quick check**

<details><summary>1. Which process runs <code>dialog.showSaveDialog(...)</code>?</summary>

The main process. Native dialogs are main-process APIs.
</details>

<details><summary>2. An app has three windows. The renderer of one crashes. How many windows still work?</summary>

Two, and main can reload the third.
</details>

<details><summary>3. In page code, <code>typeof process</code> is…?</summary>

`"undefined"`. A sandboxed page has no Node `process`.
</details>

**Explain it**

<details><summary>4. Explain the client–server picture of Electron in your own words, naming all four parts.</summary>

The renderer is the client (a web page), main is the server (Node with OS access), IPC is the API
between them, and the preload script is the gateway that decides which API calls the page can
make.
</details>

<details><summary>5. Why should risky work (like parsing files from strangers) not run in the main process?</summary>

Main owns every window. If the risky work crashes or hangs it, the whole app dies or freezes. In a
separate process, a crash costs only that task.
</details>

<details><summary>6. A teammate wants the renderer to call <code>fs.writeFile</code> directly "to keep it simple", by turning Node on in the page. Using the client–server picture, explain what they'd be giving up.</summary>

It's like letting a browser page connect straight to the production database: the server no longer
decides anything. Any script that ends up in the page (a bug, an XSS) could then write any file.
Keeping fs in main and exposing one narrow "save order" action keeps main in control and able to
validate.
</details>

---

**Previous:** [07 · Your First Electron App from a Blank Folder](07-your-first-electron-app-from-a-blank-folder.md) · **Next:** [09 · The App Lifecycle](09-the-app-lifecycle.md) · [↑ Track index](../README.md)

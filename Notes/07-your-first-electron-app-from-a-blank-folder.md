# Your First Electron App from a Blank Folder

`Phase 1 · Chapter 07` · `Reading time: ~20 min` · Prereqs: [05 · Node.js: What the Main Process Gives You](05-nodejs-what-the-main-process-gives-you.md), [06 · What Electron Is](06-what-electron-is.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** an Electron app needs only four files: `package.json` (which says where to
start), `main.js` (Node code that opens a window), `index.html` (the page in the window) and a
page script; you'll build each one and know which process runs it.

**After this chapter, you can:** create a working Electron app with no template · explain what
every line of `main.js` does · say which process runs each file · see logs from both processes

---

> No template, no build tool, no TypeScript yet. Chapter 12 adds those. Here, every file is
> small enough to read completely, so nothing is magic.

## 1. Create the project

```bash
mkdir order-board && cd order-board
npm init -y
npm install --save-dev electron
```

Then edit `package.json` so it looks like this:

```json
{
  "name": "order-board",
  "version": "1.0.0",
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  },
  "devDependencies": {
    "electron": "^45.6.0"
  }
}
```

| Field | What it does |
|---|---|
| `"main": "main.js"` | **The entry point.** When Electron starts, it runs this file in the main process |
| `"start": "electron ."` | `npm start` runs the `electron` command on this folder (`.`) |
| `devDependencies.electron` | Electron itself; a dev dependency because packaged apps carry their own copy (chapter 36) |

The first time you run the app, Electron downloads its binary (Chromium + Node, roughly
100 MB) and caches it.

## 2. The main file: `main.js`

```js
// main.js
const { app, BrowserWindow } = require("electron");
const path = require("node:path");

function createWindow() {
  const win = new BrowserWindow({ width: 800, height: 600 });
  win.loadFile(path.join(__dirname, "index.html"));
}

app.whenReady().then(() => {
  createWindow();

  app.on("activate", () => {
    if (BrowserWindow.getAllWindows().length === 0) createWindow();
  });
});

app.on("window-all-closed", () => {
  if (process.platform !== "darwin") app.quit();
});

console.log("main.js is running in Node", process.versions.node);
```

Line by line:

1. `require("electron")` gives you Electron's APIs. `app` is the application itself (its
   lifecycle). `BrowserWindow` creates windows.
2. `createWindow` makes an 800 × 600 window and loads `index.html` into it. `path.join(__dirname, …)`
   builds the full path to the file next to `main.js` (chapter 05).
3. `app.whenReady()` is a promise that resolves when Electron has finished starting. **You
   can't create windows before this.**
4. `activate`: on macOS, clicking the Dock icon when no windows are open should open one. That's
   what this does.
5. `window-all-closed`: on Windows and Linux, closing the last window should quit the app. On
   macOS (`"darwin"`), apps normally stay running until you press Cmd+Q, so we don't quit there.
   Chapter 09 explains the lifecycle.

`main.js` is plain Node: you can `require("node:fs")`, run programs, anything from chapter 05.

## 3. The page: `index.html` and `renderer.js`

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
    <p id="status">Loading…</p>
    <script src="renderer.js"></script>
  </body>
</html>
```

```js
// renderer.js
document.getElementById("status").textContent = "The page is running.";
console.log("renderer.js: typeof require =", typeof require);
```

This is a normal web page (chapter 03). One new line: the **Content Security Policy** (CSP)
`<meta>` tag. `default-src 'self'` tells the page "only load scripts, styles and images from my
own files". Chapter 21 explains it properly; for now, know that without it Electron prints a
security warning in DevTools, and that it blocks a whole class of attacks.

## 4. Run it

```bash
npm start
```

A window opens with "Order Board" and "The page is running.". Your **terminal** shows:

```
main.js is running in Node 24.23.0
```

Open DevTools in the window (**View → Toggle Developer Tools**, or Cmd+Option+I on macOS,
Ctrl+Shift+I on Windows and Linux). Its **Console** shows:

```
renderer.js: typeof require = undefined
```

What happens, in order:

1. `npm start` runs `electron .`. Electron reads `package.json`, finds `"main": "main.js"`.
2. The **main process** starts and runs `main.js`. Its `console.log` goes to the **terminal**,
   because the main process is a Node process started from your terminal.
3. When Electron is ready, `createWindow` runs. Chromium starts a new **renderer process** for
   the window and loads `index.html` into it.
4. The page runs `renderer.js` in the renderer. Its `console.log` goes to that window's
   **DevTools**, like any web page.
5. `typeof require` is `undefined`: the page has no Node. It's a sandboxed web page.

**Important:** two logs, two places. Main process logs appear in the terminal; renderer logs
appear in the window's DevTools. When a log "disappears", you're looking in the wrong one.

## 5. Which process runs which file

| File | Runs in | Can use |
|---|---|---|
| `package.json` | Nobody runs it; Electron reads it | (configuration) |
| `main.js` | **Main process** | Node (`fs`, `path`, `child_process`) and Electron's main APIs (`app`, `BrowserWindow`, `dialog`, `Menu`) |
| `index.html` | **Renderer process** | The browser |
| `renderer.js` | **Renderer process** | The DOM and web APIs; **not** Node, not `require` |

So right now the page can't do anything a website can't. To give it one ability, such as "save
this order to a file", you'll add a **preload script** and **IPC** (Phase 2).

## 6. Stopping and restarting

- Closing the window on Windows or Linux quits the app (our `window-all-closed` handler).
- On macOS the app stays in the Dock; quit with Cmd+Q.
- Changed `main.js`? Quit and run `npm start` again; the main process only reads it at start.
- Changed `index.html` or `renderer.js`? Reload the window (Cmd+R or Ctrl+R) in the window; the
  renderer loads the files again. (Chapter 12's tooling does both automatically.)

---

## 7. Common mistakes

**Creating a window before `app.whenReady()`.** It throws
`Cannot create BrowserWindow before app is ready`.

**Forgetting `"main"` in `package.json`.** Electron falls back to `index.js`; if that doesn't
exist either, the app fails to start.

**Looking for main's logs in DevTools, or the page's logs in the terminal.** Each process logs
to its own place.

**Using `require` in `renderer.js`.** It isn't defined; the page has no Node, on purpose.

**Loading the page with a relative path** (`win.loadFile("index.html")`). It's resolved from
the app's folder, which works when you start from there, but `path.join(__dirname, …)` is
explicit and always right.

---

## 8. How it all connects

| Idea | Where it goes next |
|---|---|
| Main vs renderer, and what each can reach | Chapter 08 |
| `app` events in detail (`ready`, `window-all-closed`, `activate`) | Chapter 09 |
| `BrowserWindow` options and loading pages | Chapter 10 |
| Forge, Vite, TypeScript and live reload | Chapter 12 |
| Giving the page an ability: preload and IPC | Chapters 13–15 |
| The Content Security Policy | Chapter 21 |

## 9. Remember this

- Four files: `package.json` (`"main"` points to the entry), `main.js`, `index.html`, a page script.
- `main.js` runs in the main process with Node; create windows only after `app.whenReady()`.
- The page runs in a renderer process, with no Node and no `require`.
- Main's logs go to the terminal; the page's logs go to the window's DevTools.
- Quit on `window-all-closed` except on macOS; reopen a window on `activate`.

---

## In interviews

| Question | Short answer |
|---|---|
| How does Electron know which file to run? | The `"main"` field in `package.json`; that file runs in the main process. |
| Why wait for `app.whenReady()`? | Windows and most native APIs can't be used until Electron has finished starting. |
| Why does a `console.log` in the page not show in the terminal? | It runs in the renderer process; its console is that window's DevTools. |

**Say it like this:** "The entry in package.json runs in the main process: Node plus Electron's
main APIs. After `whenReady` it creates a `BrowserWindow`, which gets its own renderer process
and loads the HTML. That page is a sandboxed web page with no `require`, so anything it needs
from the machine has to go through a preload and IPC."

## Test yourself

**Quick check**

<details><summary>1. You add <code>console.log("hi")</code> at the top of <code>main.js</code>. Where does "hi" appear?</summary>

In the terminal you started the app from.
</details>

<details><summary>2. You add <code>const fs = require("node:fs")</code> at the top of <code>renderer.js</code>. What happens?</summary>

It fails: `require` is not defined in the page (an `Uncaught ReferenceError` in DevTools).
</details>

<details><summary>3. On Windows, the user closes the only window. With this chapter's <code>main.js</code>, what happens?</summary>

The app quits: `window-all-closed` fires and the platform isn't `darwin`.
</details>

**Explain it**

<details><summary>4. Why is Electron a dev dependency rather than a normal dependency?</summary>

It's needed to run and build the app during development. The packaged app carries its own copy of
Electron, so it doesn't need it installed as a package at run time.
</details>

<details><summary>5. Why do macOS apps stay running after their last window closes, and how does the code respect that?</summary>

On macOS, the app is separate from its windows: it keeps its menu and Dock icon until Cmd+Q. The
code skips `app.quit()` on `darwin` and recreates a window on `activate`.
</details>

<details><summary>6. A teammate edits <code>main.js</code> to open the window at 1200 × 800, presses Cmd+R in the window, and nothing changes. What's going on, and what should they do?</summary>

Cmd+R reloads only the page in the renderer. `main.js` runs in the main process, which read it
once at startup. They must quit the app and start it again (or use tooling that restarts main on
changes, chapter 12).
</details>

---

**Previous:** [06 · What Electron Is](06-what-electron-is.md) · **Next:** [08 · The Main Process and Renderer Processes](08-the-main-process-and-renderer-processes.md) · [↑ Track index](../README.md)

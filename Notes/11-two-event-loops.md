# Two Event Loops

`Phase 1 · Chapter 11` · `Reading time: ~22 min` · Prereqs: [03 · How a Web Page Works](03-how-a-web-page-works.md), [05 · Node.js: What the Main Process Gives You](05-nodejs-what-the-main-process-gives-you.md), [08 · The Main Process and Renderer Processes](08-the-main-process-and-renderer-processes.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** the main process runs one thread that serves both Node and the app's native UI,
and every renderer runs its own browser event loop; so slow synchronous work in main delays
every window, slow work in a page freezes only that page, and `sendSync` lets main's delays
freeze a page too.

**After this chapter, you can:** explain which event loop runs where · predict what freezes
when main or a renderer is busy · explain why `ipcRenderer.sendSync` is a trap · choose where
heavy work should go instead

---

## 1. One event loop per process

From chapters 03 and 05: an event loop is one thread taking jobs from a queue, one at a time.
Electron has several processes (chapter 08), and **each has its own loop**:

| Process | Its loop handles | Thread |
|---|---|---|
| **Main** | Node's work (files, timers, child processes, IPC messages from every window) **and** Chromium's UI work for the app (windows, menus, dialogs, the tray) | **One thread for all of it** |
| **Each renderer** | That page's JavaScript, events, timers, and drawing | One thread per page |

> **Picture:** a restaurant. Each table (window) has its **own waiter** (renderer loop) who
> serves only that table. Behind them is **one manager** (main) who handles every request that
> needs the back office: the till, the stockroom, the phone, the front door. If one waiter gets
> stuck, only their table waits. If the manager gets stuck, **every** table's back-office
> request waits.

How does main serve Node and native UI on one thread? Electron **merges** Node's event loop
(libuv, from the NodeJS track) into Chromium's main UI loop, so one queue holds both kinds of
job. That's efficient, but it means anything that blocks Node in main also blocks the app's UI
plumbing.

## 2. Watching it: main is blocked, the page keeps going

A page that logs a tick every 500 ms:

```html
<!-- page.html -->
<!doctype html>
<html>
  <head><meta http-equiv="Content-Security-Policy" content="default-src 'self'" /></head>
  <body><script src="page.js"></script></body>
</html>
```

```js
// page.js  (runs in the renderer)
const t0 = Date.now();
setInterval(() => {
  console.log("page tick at", Math.round((Date.now() - t0) / 100) * 100, "ms");
}, 500);
```

Main forwards the page's logs to the terminal (the `console-message` event) and then blocks
itself for 2 seconds:

```js
// main.js
const { app, BrowserWindow } = require("electron");
const path = require("node:path");

function busyFor(ms) {
  const end = Date.now() + ms;
  while (Date.now() < end) {}
}

app.whenReady().then(async () => {
  const win = new BrowserWindow({ show: false });
  const start = Date.now();
  win.webContents.on("console-message", (e) => {
    console.log(`main got it at ${Math.round((Date.now() - start) / 100) * 100} ms → ${e.message}`);
  });
  await win.loadFile(path.join(__dirname, "page.html"));

  setTimeout(() => {
    console.log("main: starting 2 s of blocking work");
    busyFor(2000);
    console.log("main: done blocking");
  }, 700);

  setTimeout(() => app.quit(), 3300);
});
```

```
main got it at 500 ms → page tick at 500 ms
main: starting 2 s of blocking work
main: done blocking
main got it at 2700 ms → page tick at 1000 ms
main got it at 2700 ms → page tick at 1500 ms
main got it at 2700 ms → page tick at 2000 ms
main got it at 2700 ms → page tick at 2500 ms
main got it at 3000 ms → page tick at 3000 ms
```

(Timings on your machine may differ by 100 ms or so.)

What happens:

1. The page ticks every 500 ms in its **own** process, on its own loop.
2. At 700 ms, main starts a 2-second busy loop. Main's thread can't take any job from its queue.
3. The page **keeps ticking** (1000, 1500, 2000, 2500 ms): its loop is untouched.
4. But every message from the page to main waits in main's queue. When main frees up at about
   2700 ms, four messages arrive at once.

That last point is the whole problem. In a real app, the messages waiting in main's queue are:
"save this order" from window 1, "load the report" from window 2, a click on the menu bar, a
drag of the window, a tray click. **All of them wait.** To the user, every window looks frozen
even though each page is technically running.

**Important:** slow synchronous work in main freezes the **whole app**: every window's requests,
menus, dialogs and window dragging. Main must stay idle and quick.

## 3. Blocking a renderer freezes only that page

The reverse case is milder. A `while` loop in one page's JavaScript freezes **that page**: its
buttons, its scrolling, its animations (chapter 03). Other windows have their own renderer
loops and carry on, and main is unaffected. Chromium may eventually offer to reload the
unresponsive page.

| Busy process | What freezes |
|---|---|
| A renderer | That page only |
| Main | Every window's requests to main, menus, dialogs, window moving and resizing, tray, IPC |

## 4. `sendSync`: how main's delay freezes a page

Phase 2 teaches IPC properly. You need one preview here, because one IPC function breaks the
"each page has its own loop" protection: **`ipcRenderer.sendSync`**.

`sendSync` sends a message to main and **blocks the renderer's thread** until main answers. The
page can do nothing in the meantime. Compare it with `ipcRenderer.invoke`, which returns a
promise and lets the page carry on.

This demo uses a **preload script**: a script that runs in the renderer before the page, with
access to `ipcRenderer` (chapter 13 explains it). Read it now just for the timings:

```js
// preload.js  (runs in the renderer, before the page)
const { ipcRenderer } = require("electron");

const t0 = Date.now();
const at = () => Math.round((Date.now() - t0) / 100) * 100 + " ms";
setInterval(() => console.log("tick at", at()), 300);

setTimeout(() => {
  console.log("sendSync starts at", at());
  const total = ipcRenderer.sendSync("total-sync");
  console.log("sendSync got", total, "at", at());
}, 400);

setTimeout(async () => {
  console.log("invoke starts at", at());
  const total = await ipcRenderer.invoke("total-async");
  console.log("invoke got", total, "at", at());
}, 2000);
```

```js
// main.js
const { app, BrowserWindow, ipcMain } = require("electron");
const path = require("node:path");

ipcMain.on("total-sync", (event) => {
  const end = Date.now() + 1000;
  while (Date.now() < end) {}
  event.returnValue = 620;
});

ipcMain.handle("total-async", async () => {
  await new Promise((resolve) => setTimeout(resolve, 1000));
  return 620;
});

app.whenReady().then(() => {
  const win = new BrowserWindow({
    show: false,
    webPreferences: { preload: path.join(__dirname, "preload.js") },
  });
  win.webContents.on("console-message", (e) => console.log(e.message));
  win.loadFile(path.join(__dirname, "index.html"));
  setTimeout(() => app.quit(), 3600);
});
```

(`index.html` is any page with the CSP `<meta>` tag from chapter 07.)

```
tick at 300 ms
sendSync starts at 400 ms
sendSync got 620 at 1400 ms
tick at 1400 ms
tick at 1500 ms
tick at 1800 ms
invoke starts at 2000 ms
tick at 2100 ms
tick at 2400 ms
tick at 2700 ms
tick at 3000 ms
invoke got 620 at 3000 ms
tick at 3300 ms
```

What happens:

1. **`sendSync` (400 → 1400 ms):** no ticks at 600, 900 or 1200 ms. The renderer's thread was
   stuck waiting for main's answer: the page was frozen for a full second. The ticks that were
   due all fire late (1400, 1500).
2. **`invoke` (2000 → 3000 ms):** main took the same second, but ticks continue every 300 ms.
   The page stayed alive and simply received the answer when it came.

**Important:** never use `sendSync`. It ties a page's responsiveness to main's: a slow main now
freezes the page itself, and a busy main can freeze several pages at once. Use `invoke`
(chapter 15).

## 5. Where heavy work goes instead

"Heavy" means CPU-bound work that takes more than a few milliseconds: hashing a large file,
parsing a big CSV, image processing, compression. In order of preference:

| Option | When | Chapter |
|---|---|---|
| **An asynchronous API** | The work is I/O (files, network, child processes): use the promise versions, which hand the waiting to the operating system | 05 |
| **A utility process** (`utilityProcess.fork`) | Heavy or crash-prone work from main: its own process, its own loop, and a crash doesn't kill the app | 20 |
| **A worker thread** in main (`node:worker_threads`) | CPU work that needs to share memory with main | NodeJS track |
| **A Web Worker** in the renderer | CPU work that belongs to one page (filtering a big list for display) | 20 |
| **A child process** | Running an existing program (`git`, `adb`, ffmpeg) | 33 |

What should stay in main: quick decisions and coordination. Receive a request, validate it,
start the work somewhere else, send the result back.

---

## 6. Common mistakes

**`fs.readFileSync`, `execSync` or big `JSON.parse` calls in IPC handlers.** Each one freezes
every window while it runs. Use the async versions or move the work.

**`ipcRenderer.sendSync`.** Ties the page to main's speed. Use `invoke`.

**Blaming the renderer when the whole app freezes.** If every window stalls together, main is
blocked.

**Running CPU-heavy work in main "because it has Node".** Main has Node so it can coordinate,
not so it can compute. Use a utility process or worker.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| The preload script | Chapter 13 |
| `invoke` and `handle` | Chapter 15 |
| Utility processes and Web Workers | Chapter 20 |
| Running programs without blocking | Chapter 33 |
| Measuring startup and a busy main | Chapters 44 and 45 |
| Node's event loop and worker threads in depth | NodeJS track |

## 8. Remember this

- Main runs one thread for Node **and** the app's native UI (Electron merges the two loops).
- Each renderer has its own loop; a busy page freezes only itself.
- A busy main freezes the whole app: every window's IPC, menus, dialogs, window dragging.
- `sendSync` blocks the page until main answers, so a slow main freezes pages too; use `invoke`.
- Heavy work goes to async APIs, a utility process, a worker, or a child process; main only coordinates.

---

## In interviews

| Question | Short answer |
|---|---|
| Why does slow synchronous code in main freeze every window? | Main's single thread runs both Node and Chromium's UI loop, and handles every window's IPC; while it's busy, none of that runs. |
| Why avoid `ipcRenderer.sendSync`? | It blocks the renderer until main replies, so any delay in main freezes the page. |
| Where should CPU-heavy work go in an Electron app? | Off main: a utility process, a worker thread, a Web Worker, or a child process. |

**Say it like this:** "Electron merges Node's libuv loop into Chromium's main UI loop, so the
main process has one thread doing both OS-level UI and every IPC handler. If I block it, every
window stalls, not just one. Renderers have their own loops, so a busy page only hurts itself,
unless I use `sendSync`, which chains the page to main's latency. So main stays a thin
coordinator, and heavy work goes to utility processes or workers."

## Test yourself

**Quick check**

<details><summary>1. Window A's page runs a 3-second loop. Can the user still click buttons in window B?</summary>

Yes. Each window has its own renderer and loop; only A is frozen.
</details>

<details><summary>2. Main runs a 3-second loop in an IPC handler. Can the user open the app's menu during it?</summary>

No. Menus are handled on main's thread, which is busy.
</details>

<details><summary>3. A page calls <code>ipcRenderer.sendSync</code> and main takes 2 seconds to answer. Do the page's animations keep running?</summary>

No. The renderer's thread is blocked waiting for the answer, so the page is frozen for 2 seconds.
</details>

**Explain it**

<details><summary>4. Why does blocking main affect windows whose pages are still running?</summary>

Their pages run, but everything they need from main (IPC replies, and the window's own native
handling like resizing, menus and dialogs) waits in main's queue. To the user, the app is frozen.
</details>

<details><summary>5. Why is <code>invoke</code> safe where <code>sendSync</code> isn't, even when main takes equally long to answer?</summary>

`invoke` returns a promise, so the renderer's loop keeps running and handles the answer when it
arrives. `sendSync` stops the renderer's thread until main answers.
</details>

<details><summary>6. Users report that when they click "Export all orders to CSV" (10 MB), the whole app freezes for 4 seconds, including the menu and other windows. The handler in main builds the CSV with a big synchronous loop and writes it with <code>fs.writeFileSync</code>. What's happening, and how would you restructure it?</summary>

The handler blocks main's single thread, which every window and the native UI depend on. Move the
CSV building to a utility process (or worker thread) and write with the async `fs` API, so main
only receives the request, hands the work off, and sends back "done" when the result arrives.
</details>

---

**Previous:** [10 · Windows](10-windows.md) · **Next:** [12 · Project Tooling](12-project-tooling.md) · [↑ Track index](../README.md)

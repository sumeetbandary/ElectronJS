# The App Lifecycle

`Phase 1 · Chapter 09` · `Reading time: ~20 min` · Prereqs: [07 · Your First Electron App from a Blank Folder](07-your-first-electron-app-from-a-blank-folder.md), [08 · The Main Process and Renderer Processes](08-the-main-process-and-renderer-processes.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** the `app` object announces each stage of your app's life (starting, ready,
windows closed, about to quit, quit) as events; you hook into them to open windows, follow each
operating system's habits, save work before quitting, and stop a second copy of the app from
starting.

**After this chapter, you can:** list the lifecycle events in the order they fire · explain why
macOS and Windows quit differently and code for both · pause a quit to save data · use the
single-instance lock to keep one copy of the app running

---

## 1. What is the app lifecycle?

**The lifecycle is the sequence of stages an app goes through from launch to exit.** The `app`
object (in the main process) emits an **event** at each stage, like the EventEmitters in the
NodeJS track: `app.on("name", handler)` runs your handler when that stage arrives.

> **Picture:** a shop's day. The owner unlocks the door (launching), the shop is ready for
> customers (`ready`), the last customer leaves (`window-all-closed`), the owner announces
> closing time (`before-quit`), locks up (`will-quit`), and goes home (`quit`). Each moment is a
> chance to do something: turn on the lights, cash up, check nobody's left inside.

## 2. The events, in order

```js
// main.js
const { app, BrowserWindow } = require("electron");

console.log("1. main.js starts; ready yet?", app.isReady());

app.on("will-finish-launching", () => console.log("2. will-finish-launching"));
app.on("ready", () => console.log("3. ready"));
app.on("browser-window-created", () => console.log("   a window was created"));
app.on("window-all-closed", () => console.log("   window-all-closed"));
app.on("before-quit", () => console.log("5. before-quit"));
app.on("will-quit", () => console.log("7. will-quit"));
app.on("quit", (event, exitCode) => console.log("8. quit, exit code", exitCode));

app.whenReady().then(() => {
  console.log("4. whenReady resolved; ready now?", app.isReady());
  const win = new BrowserWindow({ show: false });
  win.on("close", () => console.log("6. window close"));
  setTimeout(() => app.quit(), 200);
});
```

```
1. main.js starts; ready yet? false
2. will-finish-launching
3. ready
4. whenReady resolved; ready now? true
   a window was created
5. before-quit
6. window close
7. will-quit
8. quit, exit code 0
```

| Event | When | Use it for |
|---|---|---|
| (top of `main.js`) | Immediately | Settings that must be set before ready (some `app` switches), the single-instance lock (section 5) |
| `will-finish-launching` | Early, before ready | Rarely: early macOS hooks such as `open-url` (chapter 31) |
| `ready` / `app.whenReady()` | Electron has started | **Creating windows**, menus, tray, IPC handlers |
| `window-all-closed` | The last window has closed | Quitting on Windows and Linux |
| `activate` (macOS) | The Dock icon is clicked | Reopening a window if none is open |
| `before-quit` | Quitting has started, before windows close | Pausing to save work (section 4) |
| `will-quit` | Windows have closed, about to exit | Last clean-up: unregister shortcuts, stop child processes |
| `quit` | Exiting | Logging only; it's too late for async work |

Notice what **didn't** print: `window-all-closed`. When you call `app.quit()` (or the user
presses Cmd+Q), Electron closes the windows itself, and `window-all-closed` is **not** emitted.
It fires only when windows close on their own (the user clicking the red button or the X).

**Important:** prefer `app.whenReady().then(...)` over `app.on("ready")`. The promise also works
if your code runs after ready has already fired; the event would be missed.

## 3. macOS and Windows quit differently

| | Windows and Linux | macOS |
|---|---|---|
| Close the last window | The app quits | The app **keeps running** (menu bar and Dock icon stay) |
| Quit | Close the last window, or File → Exit | Cmd+Q, or App menu → Quit |
| Click the app's icon while it runs with no windows | Not applicable | A new window should open (`activate`) |

That's why chapter 07's main has these two handlers:

```js
app.on("window-all-closed", () => {
  if (process.platform !== "darwin") app.quit();
});

app.on("activate", () => {
  if (BrowserWindow.getAllWindows().length === 0) createWindow();
});
```

Here's `window-all-closed` firing when a window closes on its own, on a Mac:

```js
app.whenReady().then(() => {
  const win = new BrowserWindow({ show: false });
  win.on("closed", () => console.log("window closed"));
  win.close();
});

app.on("window-all-closed", () => {
  console.log("window-all-closed: platform is", process.platform);
  if (process.platform !== "darwin") app.quit();
  else console.log("on macOS: staying alive");
});
```

```
window closed
window-all-closed: platform is darwin
on macOS: staying alive
```

If you don't listen to `window-all-closed` at all, Electron's default is to **quit** on every
platform. Listening to it means you decide.

## 4. Pausing a quit to save work

`before-quit` gets an `event`. Calling `event.preventDefault()` **cancels** the quit. You can
then do async work and call `app.quit()` again:

```js
// main.js
const { app, BrowserWindow } = require("electron");
const fs = require("node:fs/promises");
const path = require("node:path");

let unsavedOrders = ["pizza", "pasta"];

app.on("before-quit", async (event) => {
  if (unsavedOrders.length === 0) return;
  event.preventDefault();
  console.log("quit paused: saving", unsavedOrders.length, "orders");
  await fs.writeFile(path.join(app.getPath("temp"), "orders-backup.json"), JSON.stringify(unsavedOrders));
  unsavedOrders = [];
  console.log("saved; quitting for real");
  app.quit();
});

app.on("quit", () => console.log("quit"));

app.whenReady().then(() => {
  new BrowserWindow({ show: false });
  setTimeout(() => app.quit(), 200);
});
```

```
quit paused: saving 2 orders
saved; quitting for real
quit
```

What happens:

1. The first `app.quit()` fires `before-quit`. There's unsaved data, so `preventDefault()`
   cancels the quit.
2. The handler awaits the save. (`app.getPath("temp")` is the system's temp folder; chapter 30
   covers app paths.)
3. With nothing unsaved, it calls `app.quit()` again. This time the handler returns early, and
   the app quits.

**Important:** the "nothing left to save" check is what stops an endless loop: without it,
every `app.quit()` would cancel itself. And keep the work short: the user is waiting, and the
operating system may force-quit a slow app at shutdown.

(For "Do you want to save changes?" per window, listen to the window's `close` event instead,
and call `event.preventDefault()` there.)

## 5. The single-instance lock

Double-click an app's icon twice, and by default you get **two copies** of the app: two main
processes, both writing the same settings file, both holding the same device. Most apps want
one copy, and want the second launch to bring the first to the front.

```js
// main.js
const { app, BrowserWindow } = require("electron");

const gotLock = app.requestSingleInstanceLock();
console.log("got the lock:", gotLock);

if (!gotLock) {
  app.quit();
} else {
  let win;

  app.on("second-instance", (event, argv) => {
    const order = argv.find((arg) => arg.startsWith("--open="));
    console.log("a second copy was started with", order);
    if (win) {
      if (win.isMinimized()) win.restore();
      win.focus();
    }
  });

  app.whenReady().then(() => {
    win = new BrowserWindow({ width: 800, height: 600 });
  });
}
```

Start it once with `npx electron .`, then, while it runs, start it again from a second
terminal with `npx electron . --open=order-42`.

First terminal:

```
got the lock: true
a second copy was started with --open=order-42
```

Second terminal:

```
got the lock: false
```

What happens:

1. The first copy asks for the lock and gets it (`true`).
2. The second copy asks, gets `false`, and quits immediately, before creating any window.
3. The first copy receives `second-instance` with the second copy's **command-line arguments**
   (`argv`). It focuses its window and can act on the arguments: here, open order 42.

This is also how **deep links** and **"open with"** reach a running app on Windows and Linux:
the operating system starts a second copy with the link or file path in its arguments, and the
first copy reads it in `second-instance` (chapter 31).

(`argv` also contains arguments Chromium adds itself, which is why the code searches for its own
`--open=` instead of reading a fixed position.)

---

## 6. Common mistakes

**Creating windows before ready.** Use `app.whenReady()`.

**Quitting on `window-all-closed` on macOS.** Mac users expect the app to stay in the Dock.

**Expecting `window-all-closed` when calling `app.quit()`.** It doesn't fire then; use
`before-quit` or `will-quit` for clean-up.

**`preventDefault()` in `before-quit` with no exit condition.** The app can never quit.

**Long async work in `quit`.** Too late; the process is exiting. Do it in `before-quit`.

**No single-instance lock** in an app that owns files or devices. Two copies fight over them.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| Creating and configuring windows after ready | Chapter 10 |
| Per-window "save changes?" with the `close` event | Chapter 10 |
| Cleaning up child processes on quit | Chapter 33 |
| App paths like `temp` and `userData` | Chapter 30 |
| Deep links and file opening through `second-instance` and `open-url` | Chapter 31 |
| Restarting after an update | Chapter 39 |

## 8. Remember this

- Order: `ready` → (windows) → `before-quit` → windows close → `will-quit` → `quit`.
- Create windows in `app.whenReady()`; it works even if ready already fired.
- Windows and Linux quit when the last window closes; macOS keeps running, and `activate` reopens a window.
- `before-quit` + `preventDefault()` pauses a quit for saving; always have an exit condition.
- `requestSingleInstanceLock()` keeps one copy; the running copy gets the new launch's arguments in `second-instance`.

---

## In interviews

| Question | Short answer |
|---|---|
| Why does an Electron app on macOS stay open after closing its window? | It follows the Mac convention: the code skips `app.quit()` in `window-all-closed` on `darwin`. |
| How do you save data before the app quits? | Handle `before-quit`, `preventDefault()`, save, then `app.quit()` again with an exit condition. |
| How do you stop two copies of your app running? | `app.requestSingleInstanceLock()`; quit if it returns false, and handle `second-instance` in the first copy. |

**Say it like this:** "Lifecycle work lives on the `app` object in main. Windows are created
after `whenReady`; `window-all-closed` quits except on macOS, where `activate` reopens a window;
`before-quit` is where I pause to flush state; and `requestSingleInstanceLock` keeps one copy,
with `second-instance` delivering the new launch's argv, which is also how deep links reach a
running app on Windows."

## Test yourself

**Quick check**

<details><summary>1. The user presses Cmd+Q with two windows open. Does <code>window-all-closed</code> fire?</summary>

No. When quitting, Electron closes the windows itself and doesn't emit `window-all-closed`.
</details>

<details><summary>2. A Windows user closes the last window of chapter 07's app. Which events fire, in order?</summary>

`window-all-closed` (whose handler calls `app.quit()`), then `before-quit`, `will-quit`, `quit`.
</details>

<details><summary>3. <code>requestSingleInstanceLock()</code> returns <code>false</code>. What should the code do?</summary>

Quit straight away; another copy is already running and has been sent this launch's arguments.
</details>

**Explain it**

<details><summary>4. Why is <code>app.whenReady()</code> safer than <code>app.on("ready", ...)</code>?</summary>

If your code registers after ready has fired (for example, in a module loaded later), the event
handler never runs, while the promise resolves immediately.
</details>

<details><summary>5. Why must a <code>before-quit</code> handler that calls <code>preventDefault()</code> have an exit condition?</summary>

Its own later `app.quit()` fires `before-quit` again. Without a condition like "nothing left to
save", it cancels itself every time and the app never quits.
</details>

<details><summary>6. Your app talks to a USB barcode scanner. Testers report that double-clicking the icon twice opens a second copy that shows "device busy". What's the fix, and how should the second launch behave instead?</summary>

Take the single-instance lock at startup and quit when it's not granted. The running copy handles
`second-instance` by restoring and focusing its window, so the second double-click brings the
existing app forward instead of fighting over the scanner.
</details>

---

**Previous:** [08 · The Main Process and Renderer Processes](08-the-main-process-and-renderer-processes.md) · **Next:** [10 · Windows](10-windows.md) · [↑ Track index](../README.md)

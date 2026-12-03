# Windows

`Phase 1 · Chapter 10` · `Reading time: ~22 min` · Prereqs: [08 · The Main Process and Renderer Processes](08-the-main-process-and-renderer-processes.md), [09 · The App Lifecycle](09-the-app-lifecycle.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** `BrowserWindow` creates a native window with a page inside; you choose its
size and behaviour with options, load the page from a file or a URL, show it only when it has
painted, link windows as parent and child or modal, and embed extra pages with `WebContentsView`.

**After this chapter, you can:** create a window with the options real apps use · choose between
`loadFile` and `loadURL` · avoid the white flash with `ready-to-show` · build parent, child and
modal windows · embed a second page in a window with `WebContentsView` · stop a window closing
with unsaved changes

---

## 1. A window and its page are two objects

> **Picture:** a picture frame and the picture in it. The **`BrowserWindow`** is the frame: its
> size, its position, its title bar, whether it's on top. Its **`webContents`** is the picture:
> the page being shown, its URL, its DevTools, its renderer process. You can change the picture
> without replacing the frame.

| Object | What it controls | Examples |
|---|---|---|
| `BrowserWindow` | The native window | `setSize`, `minimize`, `focus`, `close`, `setTitle` |
| `win.webContents` | The page inside it | `loadURL`, `reload`, `openDevTools`, `send` (IPC, chapter 16) |

Both live in the **main process**. The page itself runs in its renderer (chapter 08).

## 2. Creating a window with real options

This chapter builds one `main.js` in parts. Here's the first part:

```js
// main.js (part 1)
const { app, BrowserWindow, WebContentsView } = require("electron");
const path = require("node:path");

let main;

function createMainWindow() {
  main = new BrowserWindow({
    width: 1000,
    height: 700,
    minWidth: 600,
    title: "Order Board",
    backgroundColor: "#ffffff",
    show: false,
  });

  main.once("ready-to-show", () => {
    console.log("ready-to-show; visible yet?", main.isVisible());
    main.show();
    console.log("after show(); visible?", main.isVisible());
  });

  return main.loadFile(path.join(__dirname, "index.html"));
}
```

The options you'll use most:

| Option | Does | Note |
|---|---|---|
| `width`, `height` | Starting size in pixels | |
| `minWidth`, `minHeight` | Smallest size the user can drag to | Stops layouts breaking |
| `x`, `y` | Starting position | Leave out to centre-ish; chapter 32 restores saved positions |
| `title` | The title bar text | The page's `<title>` replaces it unless you prevent that |
| `show` | Show immediately? | `false` + `ready-to-show` avoids a white flash |
| `backgroundColor` | Colour shown before the page paints | Match your page to hide the gap |
| `resizable`, `frame`, `alwaysOnTop` | Behaviour and look | Frameless windows: chapter 32 |
| `parent`, `modal` | Link windows | Section 5 |
| `icon` | Window icon (Windows, Linux) | macOS uses the app bundle's icon |
| `webPreferences` | **The page's powers**: `preload`, `sandbox`, `contextIsolation` | Chapters 13, 14 and 23 |

**Important:** `webPreferences` is the security-critical option. Its defaults are safe
(sandboxed, isolated, no Node); chapter 23 explains each one before you ever change it.

## 3. `loadFile` vs `loadURL`

| | `win.loadFile(path)` | `win.loadURL(url)` |
|---|---|---|
| Loads | An HTML file from disk (as a `file://` URL) | Any URL: `https://…`, `http://localhost:…`, `data:…` |
| Typical use | Your packaged app's own pages (the simple way) | The dev server during development (chapter 12); remote content |
| Returns | A promise that resolves when the page has loaded | The same |

Most real apps use both: `loadURL("http://localhost:5173")` while developing, so changes reload
instantly, and the built files when packaged. Chapter 25 shows a safer alternative to `file://`
for packaged apps (a custom protocol).

**Important:** loading a **remote** website into a window with powers (a preload, IPC handlers)
gives that website those powers. Load your own code; treat any remote page as untrusted
(chapter 22).

## 4. `ready-to-show`: no white flash

A window shown immediately appears **empty** (white) for a moment while its page loads, then
the content pops in. It looks cheap.

The fix is in part 1: create the window with `show: false`, and show it on the window's
`ready-to-show` event, which fires when the page has **painted** for the first time. The window
appears with its content already drawn. `backgroundColor` covers any remaining gap, for example
a dark colour for a dark-themed app.

(The output for the whole `main.js` is in section 8.)

## 5. Several windows: parent, child and modal

```js
// main.js (part 2)
function openSettings() {
  const settings = new BrowserWindow({ parent: main, modal: true, show: false, width: 400, height: 300 });
  console.log("settings' parent is main:", settings.getParentWindow() === main);
  console.log("main's child windows:", main.getChildWindows().length);
  return settings;
}
```

| Kind | Option | Behaviour |
|---|---|---|
| Independent window | (none) | Its own window, moves and closes on its own |
| **Child** window | `parent: main` | Stays on top of its parent; closes with it (on macOS it also moves with it) |
| **Modal** window | `parent: main, modal: true` | A child that **blocks** the parent: the user can't use the parent until it closes. Use it for settings and "are you sure?" screens |

Every window is a separate renderer process with its own memory (chapter 45). For a small
question, `dialog.showMessageBox` (chapter 28) is lighter than a whole window.

To find windows later: `BrowserWindow.getAllWindows()`, `BrowserWindow.getFocusedWindow()`, or
keep a reference, as `main` here does. Keep references in variables your code owns; a window
you lose track of can't be closed or messaged.

## 6. `WebContentsView`: more than one page inside a window

Sometimes one window needs **two pages side by side**: your app on the left, a help site or a
preview on the right. A `WebContentsView` is a page you can place inside a window:

```js
// main.js (part 3)
async function addHelpPanel() {
  const help = new WebContentsView();
  main.contentView.addChildView(help);
  help.setBounds({ x: 700, y: 0, width: 300, height: 700 });
  await help.webContents.loadURL("data:text/html,<h2>Help</h2>");
  console.log("views inside main:", main.contentView.children.length);
  console.log("the view has its own renderer:", help.webContents.getOSProcessId() !== main.webContents.getOSProcessId());
}
```

What happens:

1. `new WebContentsView()` creates a page that isn't attached to anything yet.
2. `main.contentView.addChildView(help)` places it in the window.
3. `setBounds` sets its position and size in the window, in pixels. (You re-set it when the
   window is resized.)
4. It has its own `webContents` and **its own renderer process**, separate from the main page,
   so content loaded into it can't reach your app's page.

Why not an `<iframe>`? An iframe sits inside your page and shares its document tree;
a `WebContentsView` is a separate page that main controls: its own process, its own
`webPreferences`, and its own navigation rules.

**History you'll meet in old code:** `BrowserView` did this job until Electron 30, when it was
deprecated in favour of `WebContentsView`. Old tutorials and Stack Overflow answers still use
`BrowserView`.

## 7. Stopping a close: unsaved changes

A window's `close` event fires **before** it closes, and `event.preventDefault()` cancels it,
the per-window version of chapter 09's `before-quit`:

```js
// main.js (part 4)
function guardUnsavedChanges() {
  let unsaved = true;
  main.on("close", (event) => {
    if (unsaved) {
      event.preventDefault();
      console.log("close blocked: unsaved changes");
      unsaved = false;
      main.close();
    } else {
      console.log("closing for real");
    }
  });
}
```

In a real app, the block would ask "Save changes?" (a dialog, chapter 28), save, then close.
`close` fires before closing and can be cancelled; `closed` fires after, when the window object
can no longer be used.

## 8. Running it all

```js
// main.js (part 5)
app.whenReady().then(async () => {
  await createMainWindow();
  console.log("loadFile finished");
  openSettings();
  await addHelpPanel();
  guardUnsavedChanges();
  setTimeout(() => main.close(), 300);
});

app.on("window-all-closed", () => app.quit());
```

With an `index.html` next to it (any page, like chapter 07's), `npx electron .` prints:

```
loadFile finished
settings' parent is main: true
main's child windows: 1
ready-to-show; visible yet? false
after show(); visible? true
views inside main: 1
the view has its own renderer: true
close blocked: unsaved changes
closing for real
```

What happens:

1. The window is created hidden and its page loads (`loadFile` resolves).
2. A modal settings window is created as its child (hidden here, so it doesn't block the demo).
3. The first paint finishes: `ready-to-show` fires, and only then is the window shown.
4. A help panel is embedded in its own renderer process.
5. The first close is blocked by the unsaved-changes guard; the second goes through.

---

## 9. Common mistakes

**Showing a window before it paints.** A white flash. Use `show: false` + `ready-to-show`.

**Losing the reference to a window.** You can't message or close it. Keep it in a variable
your code owns, and clear it on `closed`.

**Using a window after `closed`.** The object is destroyed; calling its methods throws.

**Loading remote websites into a window that has a preload with powerful APIs.** The website
gets those powers.

**Copying `BrowserView` code.** Deprecated since Electron 30; use `WebContentsView`.

**Many windows for small questions.** Each is a whole renderer process. Use a dialog.

---

## 10. How it all connects

| Idea | Where it goes next |
|---|---|
| Each window is a renderer with its own event loop | Chapter 11 |
| Dev server URL vs built files | Chapter 12 |
| `webPreferences.preload` | Chapter 13 |
| Sending messages to a window's `webContents` | Chapter 16 |
| Sharing state between several windows | Chapter 19 |
| Secure `webPreferences` | Chapter 23 |
| Controlling navigation and new windows | Chapter 24 |
| `file://` vs a custom protocol | Chapter 25 |
| Dialogs instead of small windows | Chapter 28 |
| Frameless windows, saved positions, several screens | Chapter 32 |
| Memory per window | Chapter 45 |

## 11. Remember this

- `BrowserWindow` is the frame; `win.webContents` is the page inside it.
- `loadFile` for your own files, `loadURL` for the dev server or remote content; never give remote content your app's powers.
- `show: false` + `ready-to-show` + a matching `backgroundColor` = no white flash.
- `parent` makes a child window; `modal: true` makes it block the parent.
- `WebContentsView` embeds another page, in its own renderer, inside a window (it replaced `BrowserView`).

---

## In interviews

| Question | Short answer |
|---|---|
| How do you avoid the white flash when opening a window? | Create it with `show: false` and call `show()` on `ready-to-show`; set `backgroundColor`. |
| `BrowserWindow` vs `webContents`? | The window is the native frame; `webContents` is the page inside it and its renderer. |
| How do you show two web pages in one window? | `WebContentsView` (the replacement for `BrowserView`), each in its own renderer. |
| How do you stop a window closing with unsaved work? | Handle its `close` event and call `event.preventDefault()`. |

**Say it like this:** "A `BrowserWindow` is the native frame and its `webContents` the page and
renderer inside it. I create windows hidden and show on `ready-to-show`, use parent and modal
windows for secondary UI, and `WebContentsView` when I need to embed a separate page, which also
gives it its own process and its own `webPreferences`, important when that content is less
trusted than the app."

## Test yourself

**Quick check**

<details><summary>1. A window is created with <code>show: false</code> and nothing ever calls <code>show()</code>. What does the user see?</summary>

Nothing. The window exists and its page runs, but it's never displayed.
</details>

<details><summary>2. A settings window has <code>parent: main, modal: true</code>. Can the user click a button in the main window while settings is open?</summary>

No. A modal window blocks its parent until it closes.
</details>

<details><summary>3. You embed a <code>WebContentsView</code> showing a help website. How many renderer processes do the window's two pages use?</summary>

Two: the view has its own `webContents` and its own renderer.
</details>

**Explain it**

<details><summary>4. Why is <code>ready-to-show</code> better than showing the window immediately?</summary>

The page hasn't painted yet, so an immediately shown window is blank for a moment. Waiting for the
first paint means the window appears with its content already drawn.
</details>

<details><summary>5. What's the difference between the <code>close</code> and <code>closed</code> events?</summary>

`close` fires before the window closes and can be cancelled with `preventDefault()`. `closed`
fires after; the window is gone and its object can't be used.
</details>

<details><summary>6. A product manager wants the app to show the company's public documentation website in a side panel next to the app. The app's window has a preload exposing <code>saveOrder</code> and <code>deleteOrder</code>. How do you build the panel, and why that way?</summary>

Use a `WebContentsView` for the docs with no preload (and the default sandboxed
`webPreferences`), placed beside the app's page. It runs in its own renderer and gets none of the
app's APIs, so if the docs site were ever compromised, it couldn't call `deleteOrder`. Loading the
site into the app's own page (or an iframe in it) would put it next to those powers.
</details>

---

**Previous:** [09 · The App Lifecycle](09-the-app-lifecycle.md) · **Next:** [11 · Two Event Loops](11-two-event-loops.md) · [↑ Track index](../README.md)

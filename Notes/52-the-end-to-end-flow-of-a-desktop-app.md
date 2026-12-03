# The End-to-End Flow of a Desktop App

`Phase 8 · Chapter 52` · `Reading time: ~25 min` · Prereqs: [11 · Two Event Loops](11-two-event-loops.md), [18 · Designing IPC as an API](18-designing-ipc-as-an-api.md), [36 · Packaging and asar](36-packaging-and-asar.md), [47 · Structuring a Real Electron App](47-structuring-a-real-electron-app.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** one click in an Electron app travels page → preload → IPC → main's handler →
service → the device or OS → back up as a result and a broadcast → React re-renders; following one
neutral app (a device manager) from launch to update gives you a model you can redraw for any
desktop app, and the answer to "walk me through what happens when…".

**After this chapter, you can:** narrate an Electron app from double-click to quit, naming the
process at each step · trace one user action through every layer, with real timings · say what
happens on each failure path (no device, hung tool, crashed renderer) · draw the whole picture on a
whiteboard in under two minutes

---

## 1. The app

A neutral example: a **device manager**, a desktop app that lists devices plugged into the
computer over USB (test instruments, phones, scanners), shows each one's battery, and lets the
user scan again. It talks to the devices through a command-line tool that ships with the app, the
way Android tools use `adb` (chapter 33).

> **Picture:** a hotel front desk. The guest (user) speaks to the receptionist (the window). The
> receptionist doesn't go upstairs; they phone the back office (IPC to main). The back office
> calls the maintenance crew (the device tool), writes the answer in the logbook (state), and
> tells every receptionist on duty (broadcast). The guest sees the update on the screen.

The pieces, using chapter 47's layers:

```
┌──────────────── Renderer process (sandboxed) ───────────────┐
│  React UI  ──calls──▶  window.devices (from preload)        │
└──────────────────────────────┬──────────────────────────────┘
                     IPC: invoke "devices:scan"  ▲  send "devices:changed"
┌──────────────────────────────▼──────────────────────────────┐
│ Main process                                                │
│  handler (sender check, validate) → DeviceService (rules,   │
│  state) → DeviceTool (spawns CLI, parses) / repo (SQLite)   │
└──────────────────────────────┬──────────────────────────────┘
                  child process: device-tool devices / battery
                               ▼
                    USB devices, via the tool
```

## 2. Launch: from double-click to a window

What happens before any of your code shows anything:

1. **The OS starts the executable** (`Device Manager.app/Contents/MacOS/Device Manager`, or the
   `.exe`): the renamed Electron binary (chapter 36). macOS checks the signature and notarization
   (chapter 38); fuses are read (chapter 23).
2. **Electron starts the main process** and finds your code: `Resources/app.asar`, its
   `package.json`, its `main` field.
3. **Your `main.js` runs, before the app is ready.** Register privileged schemes, request the
   single-instance lock (chapter 09), set up crash and log handling. Keep this short: anything slow
   here delays everything.
4. **`ready` fires.** Now: the CSP header, permission and navigation handlers, the `app://`
   protocol handler (chapters 23–25), the composition root (services, repositories, IPC handlers),
   then the window.
5. **`new BrowserWindow`** asks Chromium for a **renderer process** (chapter 08). The preload runs
   first in its isolated world and exposes `window.devices` (chapters 13–14).
6. **The page loads** from `app://bundle/index.html`; React mounts, calls `devices.list()` to get
   the current state (never relying only on a later push, chapter 19), and subscribes to changes.
7. **`ready-to-show`**: the window appears with content, not a white flash (chapter 10).

From the traced run below: main started at +0 ms, was ready at +27 ms, and page script ran at
+124 ms. In a real app with React and a database, aim to show **something** in well under a second
(chapter 44).

## 3. One click, traced

The user clicks **Scan**. A small version of the app, with every step logging its time since main
started:

```js
// preload.js
contextBridge.exposeInMainWorld("devices", {
  scan: () => ipcRenderer.invoke("devices:scan"),
  onChanged: (cb) => ipcRenderer.on("devices:changed", (_e, list) => cb(list)),
});
```

```js
// main.js (the handler; service and tool code folded in for the demo)
ipcMain.handle("devices:scan", async (event) => {
  // 5. arrives in main
  const out = await runTool(["devices"]);         // 6. child process: the device tool
  const found = parseDevices(out);
  for (const d of found) if (d.state === "device") d.battery = await readBattery(d.serial);
  devices = found;                                // 7. new state
  broadcast();                                    // 8. tell every window
  return { ok: true, count: found.length };       //    and reply to the caller
});
```

`runTool` uses `execFile` with a 5-second timeout; the "tool" here is a small script that prints
what `adb devices` prints, so the demo needs no hardware.

```
+   0ms [main] 1. main.js running (process.type=browser)
+  27ms [main] 2. ready → create window
+ 124ms [renderer] 3. page script running
+ 129ms [renderer] 4. click → devices.scan()
+ 128ms [main] 5. devices:scan from index.html
+ 302ms [main] 6. tool replied: "DX100-7781\tdevice" …
+ 484ms [main] 7. parsed + enriched: 2 devices
+ 484ms [main] 8. broadcast devices:changed, replying
+ 485ms [renderer] 10. rendered 2 devices: ["DX100-7781 device 82%","DX200-0042 unauthorized -%"]
+ 485ms [renderer] 9. scan resolved: {"ok":true,"count":2}
```

Step by step:

4. **Click.** React's handler calls `window.devices.scan()`. The preload function calls
   `ipcRenderer.invoke`, which copies the arguments with structured clone (chapter 17) and returns a
   promise. The renderer's event loop is free: the UI stays responsive, and can show a spinner.
5. **IPC to main.** The message crosses processes. (The renderer and main clocks differ by a
   millisecond here, which is why 5 seems to come before 4.) The handler checks the sender and
   validates any input (chapter 18).
6. **Main talks to the outside world.** It spawns the tool as a **child process**, asynchronously:
   main's event loop keeps handling other windows while the tool works (chapter 11). The tool took
   about 175 ms.
7. **Parse and enrich.** Text becomes `{ serial, state }` objects; a second call per ready device
   reads the battery (another ~180 ms). The `unauthorized` device is kept, with no battery, so the
   UI can tell the user to accept the prompt on the device.
8. **New state, broadcast, reply.** Main replaces its device list (the single source of truth,
   chapter 19), sends `devices:changed` to **every** window, and returns a small result to the
   caller.
9. **and 10. Back in the page.** The `invoke` promise resolves, and the broadcast arrives; React
   sets state from the broadcast and re-renders. **These two can arrive in either order** (chapter
   47's run saw the opposite), so the UI renders from the broadcast and uses the reply only for
   "scan finished, hide the spinner".

Total: about 360 ms from click to screen, almost all of it in the device tool. That's the usual
shape: IPC costs well under a millisecond; the real time is spent in the outside world.

## 4. When things go wrong

A real answer to "walk me through it" includes the failure paths:

| What fails | What the app does | Chapter |
|---|---|---|
| No devices | Tool returns an empty list; UI shows "No devices. Check the cable." | 33 |
| Device unplugged mid-scan | Battery call fails for that device; mark it "disconnected", keep the others | 33 |
| Tool hangs | `execFile` timeout kills it; handler returns `{ ok: false, code: "TIMEOUT" }`; UI offers Retry | 33 |
| Tool missing from the package | Caught at start-up; clear error, not a crash on first click | 36 |
| Bad input from the page | Handler returns `INVALID`; service never runs | 18, 47 |
| A bug in main's handler | Logged in main; page gets `INTERNAL`, no stack trace | 43, 47 |
| Renderer crashes | `render-process-gone` in main; reload the window; state is safe in main | 08, 43 |
| Main blocked by heavy work | Every window freezes; move the work to a utility process | 11, 20 |
| XSS in a device name | `textContent` not `innerHTML`; CSP blocks inline script; API is narrow | 21–27 |

Notice the last row: a device **name** is data from outside, just like a web form field. Anything
that came from a device, a file or the network is untrusted input when the page shows it.

## 5. Saving, quitting and updating

**Saving.** Each scan is written to a history table in SQLite under `userData` (chapter 30), by the
repository, from main.

**Quitting.** The user closes the window → `window-all-closed` → `app.quit()` on Windows and Linux
(the app stays in the Dock on macOS) → `before-quit` (stop child processes, close the database,
flush logs) → `will-quit` → `quit` (chapter 09). Child processes that aren't stopped can outlive the
app.

**Updating** (chapter 39, in outline):

1. A few seconds after start, when the app is idle, main asks the update server whether a newer
   version exists.
2. If so, it downloads it in the background and **verifies the signature**.
3. The app tells the user "Update ready, restart to install"; on restart (or next quit), the
   installer swaps the app and starts the new version.
4. The new version may need to migrate `userData` (settings shape, SQLite schema) on first launch.

## 6. Redraw it for any app

The same skeleton fits almost every Electron app; only the box at the bottom changes:

```
User action
  → React component → hook → window.api.x()              [renderer]
  → preload: ipcRenderer.invoke("domain:action", input)   [preload]
  → IPC (structured clone)
  → handler: sender check, validate, call service         [main]
  → service: rules, state
  → the outside world: device tool | file | SQLite | HTTP API | OS API
  ← result → state update → broadcast to windows + reply
  → React re-renders from the broadcast                   [renderer]
```

For a notes app, the bottom box is SQLite; for a chat app, an HTTPS API and a WebSocket; for a
video editor, `ffmpeg` in a child process. Practise drawing it for an app you use every day.

---

## 7. Common mistakes (in the design, and in the interview answer)

**Talking to the device from the renderer with Node.** Needs `nodeIntegration`; insecure. Main (or a
utility process) owns it.

**Blocking main** with synchronous tool calls (`execFileSync`) or heavy parsing. Every window
freezes.

**No timeout on the external tool.** One hung process, and the scan never finishes.

**Rendering from the reply instead of the broadcast.** Other windows don't update, and the two
messages' order isn't fixed.

**Leaving child processes running on quit.**

**In an interview: describing only the happy path,** or skipping which process each step runs in.
Name the process at every step and add two failure paths.

---

## 8. How it all connects

| Step | Chapter |
|---|---|
| Processes and their jobs | 04, 08 |
| Lifecycle, single instance, quitting | 09 |
| Windows and `ready-to-show` | 10 |
| Event loops, why nothing may block main | 11 |
| Preload, isolation, IPC contract | 13–18 |
| Shared state and broadcasts | 19 |
| Security layers | 21–27 |
| Data in `userData`, SQLite | 30 |
| Running the device tool | 33 |
| Packaging the tool | 36 |
| Auto-update | 39 |
| Crashes and logs | 43 |
| Layers in main | 47 |

## 9. Remember this

- Launch: OS starts the renamed Electron binary → main runs → `ready` → protocol, security
  handlers, services → window → renderer + preload → page loads, fetches state, subscribes.
- One action: page → preload → `invoke` → handler (sender, validation) → service → outside world
  → state → broadcast + reply → render from the broadcast.
- IPC is fast; time goes to the outside world. Keep main's event loop free; use timeouts.
- Always know the failure paths: no device, hung tool, bad input, crashed renderer, blocked main.
- The skeleton is the same for every app; only the outside world changes.

---

## In interviews

| Question | Short answer |
|---|---|
| Walk me through what happens when a user clicks a button that reads from a device. | Click in React → preload function → `ipcRenderer.invoke` → main's handler checks sender and input → service calls the device layer (a child process or device API, async, with a timeout) → parses → updates state → broadcasts to windows and replies → React re-renders from the broadcast. |
| What happens when the app starts? | OS starts the Electron binary; main runs the app's entry from the asar; on `ready` it sets up protocols, security handlers and services, then creates a window; the renderer loads the preload and the page, which fetches initial state and subscribes. |
| What if the device tool hangs? | `execFile` with a timeout kills it; the handler returns a `TIMEOUT` result; the UI offers retry. Main's event loop was never blocked, so the rest of the app kept working. |
| Where would you put the device code and why? | In main (or a utility process if heavy), behind a service: Node access, one owner for the device, testable, and unreachable from page code. |

**Say it like this:** "When the user clicks Scan, the React handler calls a function the preload
exposed, which does an `ipcRenderer.invoke`. In main, a thin handler checks the sender and input
and calls the device service, which spawns the device tool asynchronously with a timeout and
parses its output. The service updates the single copy of the state in main, broadcasts it to all
windows and replies. React renders from the broadcast. The renderer never touches Node, main never
blocks, and if the tool hangs or a device disappears, the user gets a clear result instead of a
frozen app."

## Test yourself

**Quick check**

<details><summary>1. In which process does the device tool's output get parsed?</summary>

Main (or a utility process main started), never the renderer.
</details>

<details><summary>2. In the traced run, where did most of the ~360 ms go?</summary>

The device tool: two child-process calls of about 175–180 ms each. IPC itself took about a
millisecond.
</details>

<details><summary>3. Why does the UI render from the broadcast rather than the reply?</summary>

Every window gets the broadcast (not just the one that asked), and the reply and broadcast can
arrive in either order; the reply is only used to know the scan finished.
</details>

**Explain it**

<details><summary>4. During a scan the tool takes 4 seconds. Why does the window stay responsive, and what would make it freeze?</summary>

The renderer awaits a promise, so its event loop is free; main runs the tool with async `execFile`,
so main's event loop keeps handling other IPC and window events. Using `execFileSync`, or a long
synchronous parse in main, would block main and freeze every window (chapter 11).
</details>

<details><summary>5. A device names itself <code>&lt;img src=x onerror=...&gt;</code>. Trace which layers protect the app.</summary>

The renderer shows names with `textContent` (or React's escaping), so it's text, not HTML. If some
code used `innerHTML`, the CSP (`script-src 'self'`) blocks the inline handler. If script still
ran, isolation, sandbox and no Node keep it from Node, and the preload only exposes `scan` and
`onChanged`, which main validates.
</details>

<details><summary>6. Redraw the flow for a different app: a desktop notes app where clicking "Save" stores a note and syncs it to a server. Name each step and its process, and add two failure paths.</summary>

Renderer: Save → `useNotes().save(note)` → preload `notes.save(note)` → `invoke("notes:save")`.
Main: handler checks sender and validates the note's shape → `NoteService.save` applies rules
(title length, version check for conflicts, chapter 19) → repository writes to SQLite in `userData`
→ state updated, `notes:changed` broadcast, reply `{ ok: true }` → a sync service queues the note
and sends it over HTTPS with the user's token held in main (chapter 26). Renderer re-renders from
the broadcast. Failures: offline — the note is saved locally, marked "not synced", retried later
(chapter 49); version conflict — `{ ok: false, code: "CONFLICT" }` and the UI asks the user which
version to keep.
</details>

---

**Previous:** 51 · Electron vs Tauri vs PWA vs Native · [↑ Track index](../README.md)

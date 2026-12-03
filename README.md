# ElectronJS

**Type:** Skill Based · **Priority: #6** (low; track order lives in `_System/PLAN.md`) · Started 2026-12-02 · **Rebuilt from scratch 2026-12-03**
**Starting point:** from scratch, as if meeting Electron for the first time (`_System/WORKFLOW.md` §1, Scope) · **Target:** 4
**No deadline.** A phase ends when its phase test passes, not on a date.

**Scope: Electron from zero to advanced: what it rests on, how it runs, how its processes talk, how it's secured, how it reaches the OS and devices, how an app is shipped, and how a real one is built and explained.**
- **Foundations** (Phase 0): desktop vs web apps, processes and messages, how a web page works, how Chromium is built, and the Node the main process runs.
- **Fundamentals** (Phases 1–2): what Electron is, a first app, main and renderer processes, the lifecycle, windows, the event loops, tooling, the preload bridge and IPC.
- **Intermediate** (Phases 3–6): security, the OS features, other programs and devices, and shipping (packaging, signing, auto-update, the Store).
- **Advanced** (Phases 7–8): debugging, performance, crashes, testing, architecture, login and offline, Electron's internals, and the end-to-end flow.
- **Self-contained.** Where a chapter needs a Node, browser or web-security idea, it explains it in place from scratch, as much as the chapter needs. The owner tracks go deeper: NodeJS, JavaScript, React, Frontend Fundamentals (`Skill Based/README.md`, "Who owns what").
- **Out:** CI/CD pipeline authorship and hosting update servers (parked in `PLAN.md`), Next.js inside Electron.
- **Version:** Electron 45, checked against electronjs.org for every API when its chapter is written. Anything renamed or removed in recent years (`remote`, `BrowserView`, the old insecure defaults) is called out where it matters.
- **Running code:** Electron + TypeScript, scaffolded with Electron Forge (Vite template) from Phase 1's tooling chapter, React in the renderer after that. Every snippet is run on macOS. Windows-only material (MSIX, the Store, Squirrel.Windows) can't run on this Mac: those chapters say so, and the commands are shown but not run.

**One picture runs through the whole track:** an Electron app is **a client and a server on
one machine**. The renderer is the client (a web page), the main process is the server, IPC
is the API between them, and the preload script is the gateway that decides which API calls
exist. Chapter `08` builds this picture from scratch.

Every chapter follows `_System/CHAPTER-SPEC.md`: plain words, every term defined before it's used.

---

## 1. What this track is for

**Understanding Electron properly, from the ground up:** being able to explain, defend and
rebuild a desktop app from the process model up. Why a click in the page can't just read a
file, where a device command actually runs, why one unsafe line of HTML can let an attacker
run programs on the user's machine, how the app updates itself. And building one again
without AI explaining it.

It assumes nothing. Having shipped Electron apps doesn't count as having learned Electron:
the track teaches every layer as if for the first time, including the processes, browser and
Node ideas Electron rests on. Electron is also on the resume, so an interviewer can open it
at any time *(current phase)*.

---

## 2. How this track works

The standard workflow (`_System/WORKFLOW.md`): I read a chapter, answer its Test yourself
questions, say "read NN", and a no-AI phase test closes each phase. What's specific to this track:

- **Chapters start from a small running app** (one window, one button, one IPC call) and walk
  through which process does what, step by step.
- **Quick check predicts:** which process logs it, what crosses IPC and what doesn't, what
  breaks, what an attacker gets.
- **Build after reading.** The labs in §5 rebuild each phase from a blank folder.

**Chapter order is the dependency order.** Phase 0 comes first because Electron is explained
with its ideas (a process, a page, a renderer). The process model comes next because every
later topic is built on it: IPC exists because there are two processes, security is about what
the renderer can reach, devices are reached through main, packaging is about what each process
loads. Security comes straight after IPC, because the two are one design.

**Starting diagnostic (optional):** not useful here; the track starts from zero.

---

## 3. The 80/20

**If time runs short** *(current phase)*: read the ⭐ chapters first. Nothing is skimmed: a
chapter is read properly, or not yet.

| Topic | Chapters |
|---|---|
| **Desktop apps, processes, web pages, Chromium** | `01`–`04` |
| **What Electron is, a first app, main vs renderer** | `06`–`08` |
| **The two event loops** | `11` |
| **Preload, context isolation, IPC designed as an API** | `13`–`15`, `18` |
| **Security: web basics, threat model, defaults, checklist** | `21`–`23`, `27` |
| **Storing data** | `30` |
| **Running programs and talking to devices** | `33`, `34` |
| **Packaging and auto-update** | `36`, `39` |
| **Startup and memory** | `44`, `45` |
| **A real app's structure, end to end** | `47`, `52` |

---

## 4. The chapters

⭐ = 80/20 · 🎯 = frequently asked in interviews · Status: ☐ not written · 📖 written, to read · ✅ read · ☑ phase test passed

Each row is its chapter's content plan: the chapter covers it point by point
(`_System/CHAPTER-SPEC.md` §4). A row's title becomes a link when the chapter is written.

### Phase 0: What Electron rests on

Desktop apps, processes, web pages and browsers, and the Node Electron's main process runs. No Electron yet; each chapter teaches only the part Electron needs.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 01 | ⭐ [Desktop Apps, Web Apps, and Where Electron Fits](Notes/01-desktop-apps-web-apps-and-where-electron-fits.md) | What a desktop app is (installed, works offline, reaches files and devices), what a web app is, native apps, and why teams build desktop apps with web technology. Examples: VS Code, Slack, Figma's desktop app. | 📖 2026-12-03 |
| 02 | ⭐🎯 [Processes, Threads, and Sending Messages Between Them](Notes/02-processes-threads-and-sending-messages.md) | A program vs a process, a thread, why two processes can't share variables, how they talk by sending messages (inter-process communication, IPC, in plain words), and why one crashing process needn't take down the others. | 📖 2026-12-03 |
| 03 | ⭐ [How a Web Page Works](Notes/03-how-a-web-page-works.md) | HTML, CSS and JavaScript, the DOM, events and the browser's event loop in plain words, loading a page from a file vs from a URL, and what a page is never allowed to do (read your files, run programs). | 📖 2026-12-03 |
| 04 | ⭐🎯 [How a Browser Is Built: Chromium's Processes](Notes/04-how-a-browser-is-built-chromiums-processes.md) | Chromium's browser process and one renderer process per page, the sandbox, why a tab crash doesn't close the browser, and why Electron inherits this design. | 📖 2026-12-03 |
| 05 | 🎯 [Node.js: What the Main Process Gives You](Notes/05-nodejs-what-the-main-process-gives-you.md) | What Node is (JavaScript with access to the computer), modules and npm, `fs` and `path`, async code with promises, `child_process` in one paragraph, and Node's event loop in plain words. The NodeJS track goes deeper. | 📖 2026-12-03 |

**Phase test:** Explain in plain words why a browser runs each tab as a separate process, how two processes exchange data, and what a web page can and can't touch on your computer.

### Phase 1: Meet Electron

What Electron is, a first app from a blank folder, and the two kinds of process every app has.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 06 | ⭐🎯 [What Electron Is](Notes/06-what-electron-is.md) | Chromium + Node + native APIs in one program. Why teams choose it, what it costs (download size, memory per window, a browser engine to keep patched), the version this track pins, and what changed in recent years (`remote` removed, secure defaults, `BrowserView` → `WebContentsView`). | 📖 2026-12-03 |
| 07 | ⭐ [Your First Electron App from a Blank Folder](Notes/07-your-first-electron-app-from-a-blank-folder.md) | `package.json`, a main file, an HTML page, `npm start`, and what each file does. No template, so nothing is magic. | 📖 2026-12-03 |
| 08 | ⭐🎯 [The Main Process and Renderer Processes](Notes/08-the-main-process-and-renderer-processes.md) | One main process (Node, owns the app and every window) and one renderer per page (a sandboxed web page), what each can reach, which crash takes down what, and the picture used all track: **the renderer is the client, main is the server, IPC is the API between them**. | 📖 2026-12-03 |
| 09 | 🎯 [The App Lifecycle](Notes/09-the-app-lifecycle.md) | `app` events (`ready`, `window-all-closed`, `activate`, `before-quit`), why macOS and Windows quit differently, and the single-instance lock. | 📖 2026-12-03 |
| 10 | 🎯 [Windows](Notes/10-windows.md) | `BrowserWindow` and its options, `loadFile` vs `loadURL`, `ready-to-show` to avoid a white flash, several windows, parent and modal windows, and `WebContentsView` for embedding. | 📖 2026-12-03 |
| 11 | ⭐🎯 [Two Event Loops](Notes/11-two-event-loops.md) | Main runs Node's loop merged with Chromium's UI loop; each renderer runs a browser loop. Why slow synchronous work in main freezes every window, why `sendSync` is a trap, and where heavy work goes instead. | 📖 2026-12-03 |
| 12 | [Project Tooling](Notes/12-project-tooling.md) | Electron Forge vs electron-builder, the Vite template, dev server vs packaged files, TypeScript across main, preload and renderer (and why each needs its own config), and React in the renderer. | 📖 2026-12-03 |

**Phase test:** Say which process runs a given line, predict what freezes the app, explain the process model from memory with the client–server picture.

### Phase 2: Preload and IPC

How the page and the main process talk safely: the preload bridge and the IPC patterns.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 13 | ⭐🎯 [The Preload Script](Notes/13-the-preload-script.md) | What it is, when it runs (before the page), what it can reach, and why it exists at all. | 📖 2026-12-03 |
| 14 | ⭐🎯 [Context Isolation and contextBridge](Notes/14-context-isolation-and-contextbridge.md) | Two JavaScript worlds sharing one page, what goes wrong without isolation, and `contextBridge.exposeInMainWorld` as the only door between them. | 📖 2026-12-03 |
| 15 | ⭐🎯 [IPC: Request and Response](Notes/15-ipc-request-and-response.md) | `ipcRenderer.invoke` and `ipcMain.handle` step by step, returning data, and how an error in main reaches the page. | 📖 2026-12-03 |
| 16 | 🎯 [IPC: One-Way Messages and Main to Renderer](Notes/16-ipc-one-way-messages-and-main-to-renderer.md) | `send`/`on`, `webContents.send` for pushing from main, renderer to renderer through main, and removing listeners. | 📖 2026-12-03 |
| 17 | 🎯 [What Can Cross IPC](Notes/17-what-can-cross-ipc.md) | The structured clone in plain words: what survives (objects, arrays, dates, buffers) and what's dropped or rejected (functions, class prototypes, DOM nodes), and how to design data for it. | 📖 2026-12-03 |
| 18 | ⭐🎯 [Designing IPC as an API](Notes/18-designing-ipc-as-an-api.md) | Narrow named channels, one typed contract shared by both sides, validating input in main, checking which frame sent a message, and never exposing `ipcRenderer` itself. Handlers as controllers, preload as the route table. | 📖 2026-12-03 |
| 19 | 🎯 [State Across Windows](Notes/19-state-across-windows.md) | Main as the single source of truth for several windows, broadcasting changes, and the race when two windows write at once. | 📖 2026-12-03 |
| 20 | [MessagePorts and Utility Processes](Notes/20-messageports-and-utility-processes.md) | `MessageChannelMain` for direct, streaming channels, `utilityProcess` for heavy or crash-prone work, and when each beats plain IPC or a Web Worker. | 📖 2026-12-03 |

**Phase test:** Write a typed `invoke` channel from memory, predict what arrives after a structured clone, find the hole in a preload script.

### Phase 3: Security

Why a bug that's minor in a browser is serious in Electron, and the defaults and checks that stop it.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 21 | ⭐🎯 [Web Security Basics](Notes/21-web-security-basics.md) | Untrusted content, cross-site scripting (XSS) shown step by step, origins, and a Content Security Policy in plain words. | 📖 2026-12-03 |
| 22 | ⭐🎯 [The Electron Threat Model](Notes/22-the-electron-threat-model.md) | Why XSS in a browser steals a session but in a badly configured Electron app runs code on the user's machine, and what an attacker gets from each misconfiguration, from the old `nodeIntegration: true` days to now. | 📖 2026-12-03 |
| 23 | ⭐🎯 [Secure Defaults](Notes/23-secure-defaults.md) | `contextIsolation`, `sandbox`, `nodeIntegration: false`, `webSecurity`, a CSP for Electron, and fuses, each with the attack it stops. | 📖 2026-12-03 |
| 24 | 🎯 [Navigation, New Windows and External Links](Notes/24-navigation-new-windows-and-external-links.md) | `will-navigate`, `setWindowOpenHandler`, the danger in `shell.openExternal`, and permission request handlers. | 📖 2026-12-03 |
| 25 | 🎯 [Custom Protocols Instead of file://](Notes/25-custom-protocols-instead-of-file.md) | Why `file://` is risky, `protocol.handle` for serving the app's own files, and rules for loading remote content. | 📖 2026-12-03 |
| 26 | 🎯 [Secrets and Local Data](Notes/26-secrets-and-local-data.md) | `safeStorage` and the OS keychain, why `asar` is packing and not encryption, what must never ship inside the app, and where tokens should live. | 📖 2026-12-03 |
| 27 | ⭐🎯 [The Security Checklist, End to End](Notes/27-the-security-checklist.md) | Electron's official checklist item by item, audited on one small app, with the attack each item stops. | 📖 2026-12-03 |

**Phase test:** Audit a deliberately insecure app (supplied in the test), name each hole and the attack it allows, and fix it.

### Phase 4: Reaching the operating system

The desktop features a web page can't have: dialogs, menus, tray, notifications, files and deep links.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 28 | 🎯 Dialogs and Menus | Open and save dialogs, message boxes, the application menu, context menus, and which process each API lives in. | ☐ |
| 29 | Tray, Notifications, Shortcuts and the Clipboard | A tray icon and its menu, native notifications, global shortcuts, and clipboard access. | ☐ |
| 30 | ⭐🎯 [Files, App Paths and Storing Data](Notes/30-files-app-paths-and-storing-data.md) | `app.getPath` and where each OS keeps app data, settings files, a local database (SQLite), and writing files safely from main. | 📖 2026-12-03 |
| 31 | 🎯 Deep Links and File Associations | Registering a protocol (`setAsDefaultProtocolClient`), receiving the link on each OS (`open-url`, `second-instance`), and opening files with the app. | ☐ |
| 32 | Window and Platform Polish | Frameless windows and custom title bars, several displays and screen scaling, `nativeTheme` and dark mode, and macOS vs Windows conventions. | ☐ |

**Phase test:** Say which process owns each OS API, design a deep link from a browser into the app, store settings safely.

### Phase 5: Programs and devices

Running other programs and talking to hardware from a desktop app.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 33 | ⭐🎯 Running Other Programs from Main | Spawning a command-line tool from main (`adb` as the example), streaming its output to a window, line-based protocols, timeouts, and killing children on quit. | ☐ |
| 34 | ⭐🎯 Talking to Devices | Web Serial, WebUSB and HID in Electron (the device-selection handlers in main) vs Node modules, and how to choose. | ☐ |
| 35 | 🎯 Native Modules | Node-API addons in plain words, why Electron's Node needs its own build, `@electron/rebuild` and prebuilt binaries, and why native modules make packaging harder. | ☐ |

**Phase test:** Design the path from a button to a device command and back (processes, channels, failures), and explain why device access belongs in main.

### Phase 6: Shipping

Turning the code into something users install, trust and keep up to date.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 36 | ⭐🎯 [Packaging and asar](Notes/36-packaging-and-asar.md) | What a packaged app contains, the `asar` archive, `extraResources`, unpacked native modules, and where app size comes from. | 📖 2026-12-03 |
| 37 | Installers for Each Platform | Makers and installers: DMG on macOS, Squirrel and NSIS on Windows, deb and rpm on Linux, and what each gives the user. | ☐ |
| 38 | 🎯 Code Signing and Notarization | Why an unsigned app meets SmartScreen or Gatekeeper, Windows signing certificates, and macOS notarization. Conceptual; no real certificate needed. | ☐ |
| 39 | ⭐🎯 Auto-Update | The update cycle (check, download, verify, install on restart), Squirrel vs `electron-updater`, update feeds, staged rollouts, and what goes wrong: a broken release, an update that can't update itself. | ☐ |
| 40 | The Microsoft Store and MSIX | Store distribution vs a direct download, MSIX packaging, what the Store takes over (signing, updates), and the limits it adds. Conceptual on this Mac. | ☐ |
| 41 | Building for Three Platforms | Why each OS is built on its own OS, what cross-building can't do, and a CI build matrix in outline. | ☐ |

**Phase test:** Walk a release from `npm run make` to a user's machine updating itself, and name what breaks at each step.

### Phase 7: Debugging, performance and testing

Finding problems in a running app, making it fast, and proving it works.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 42 | 🎯 Debugging Electron | DevTools for renderers, `--inspect` for main, VS Code debugging across processes, and tracing a slow startup. | ☐ |
| 43 | 🎯 Crashes and Logging | `render-process-gone` and `child-process-gone`, uncaught errors in main, the crash reporter, logging to a file, and recovering a window instead of losing the app. | ☐ |
| 44 | ⭐🎯 Startup Performance | Measuring startup, loading less at launch, deferring windows and modules, and showing something fast. | ☐ |
| 45 | ⭐🎯 Memory, and Keeping Main Idle | Memory per process and `app.getAppMetrics`, leaks in a renderer that never reloads, and keeping the main process free. | ☐ |
| 46 | 🎯 Testing Electron Apps | Keeping logic out of Electron so it tests in plain Node, testing IPC handlers, end-to-end tests with Playwright's Electron support, and what to mock. | ☐ |

**Phase test:** Diagnose a slow, leaking app from its symptoms; say what to test at which level.

### Phase 8: Architecture and the bigger picture

How real apps are structured, how they talk to the outside world, how Electron works inside, and how to explain it all.

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 47 | ⭐🎯 [Structuring a Real Electron App](Notes/47-structuring-a-real-electron-app.md) | Layers in a production app: main as the backend (services, IPC handlers as controllers), preload as the gateway, renderer as a React app, and why business logic doesn't live in the renderer. | 📖 2026-12-03 |
| 48 | 🎯 Logging In from a Desktop App | OAuth from a desktop app in plain words: the system browser, PKCE, returning through a deep link or a local loopback server, and storing the tokens. | ☐ |
| 49 | 🎯 Talking to a Backend, and Working Offline | Calling an API from main vs renderer, local-first data with sync, conflicts, and what the app does with no network. | ☐ |
| 50 | Inside Electron: How Chromium and Node Are Joined | How Electron embeds Node in Chromium, how the two event loops are merged, what `process.type` and the sandboxed preload really are, and why Electron must follow Chromium's release cycle. | ☐ |
| 51 | 🎯 Electron vs Tauri vs PWA vs Native | What each one is, the trade-off of each in one sentence, a decision rule, and a case where none is right. | ☐ |
| 52 | ⭐🎯 [The End-to-End Flow of a Desktop App](Notes/52-the-end-to-end-flow-of-a-desktop-app.md) | One neutral app (a device-manager desktop app) walked end to end: launch, window, click, IPC, main, device, result, update. A model you can redraw for any app. | 📖 2026-12-03 |

**Phase test:** Explain the flow of an unfamiliar desktop app from a short spec, and defend each process boundary under follow-up.

---

## 5. Labs and practice

I predict and spec, AI may type, I explain every line (`_System/PRACTICE-MODES.md` §2).
None of them block the next phase.

| # | Lab | After phase | Done when |
|---|---|---|---|
| L1 | A window from a blank folder, no template: `package.json`, main, preload, one page | 1 | It runs, and I can say which process every file belongs to |
| L2 | A typed IPC layer: a notes app where the page reads and writes files only through validated `invoke` channels | 2 | Invalid input is rejected in main; I can explain why each check sits where it does |
| L3 | Security audit: an insecure app supplied in the session, fixed to the checklist | 3 | Every hole named with its attack, and an XSS payload that worked before fails after |
| L4 | A process bridge: run a long command-line tool from a button, stream its output live, cancel it, clean up on quit | 5 | No orphan processes after quit or cancel; output never freezes the UI |
| L5 | Package the L4 app and run an update cycle against a local feed | 6 | Two versions built and the update path traced. macOS updates need a signed app, so the cycle is traced through the logs if signing isn't set up |
| L6 | Measure and test: startup time before and after one fix, and one Playwright end-to-end test | 7 | A number before, a number after, and a green test I can explain |

---

## 6. Questions I should be able to answer cold

1. What is a process, and why can't two processes share variables?
2. Why does Chromium run each page in its own process?
3. What is Electron, and what does it cost compared with a web app or a native app?
4. Main process vs renderer process: what does each do and what can each reach?
5. What is the preload script, and why does it exist?
6. What is context isolation, and what attack does it stop?
7. `invoke`/`handle` vs `send`/`on`: when is each right?
8. Why must you never expose `ipcRenderer` directly to the page?
9. What can and can't be sent over IPC, and why?
10. Why is XSS worse in Electron than in a browser?
11. Walk through the most important items of the Electron security checklist.
12. Why does a slow synchronous call in main freeze every window?
13. How would you talk to a USB or adb-connected device from an Electron app?
14. How does auto-update work, and what happens if a release is broken?
15. What is `asar`, and is it a security measure?
16. Why do native modules need rebuilding for Electron?
17. How would you cut an Electron app's startup time and memory?
18. How would you test an Electron app?
19. How does a desktop app log a user in with OAuth?
20. Electron vs Tauri: when would you pick each?
21. Walk me through what happens, end to end, when a user clicks a button in your Electron app.

---

## 7. Project that proves I know this

Picked after Phase 7, once the labs show what's solid. Small, mine from the spec up, and
exercising the whole track: a typed IPC layer, the secure defaults, a spawned process or
device, persisted state, packaging, an update path, and one Playwright test. A candidate: a
desktop log viewer that tails a command-line tool's output (for example `adb logcat` from an
Android phone or emulator) with filtering and saved sessions. The bar: for every decision, I
can answer *"why that way?"* and *"what didn't work?"*

---

## 8. Primary sources

Chapters are checked against these while they're written (`_System/CHAPTER-SPEC.md` §5).

| Source | Use it for |
|---|---|
| electronjs.org docs: Process Model, Context Isolation, Inter-Process Communication, Security, Performance, API reference | Every claim and API |
| Electron release notes and breaking-changes page | `06`, and version-sensitive behaviour |
| Chromium design docs ("Multi-process Architecture", "Sandbox") and MDN | Phase 0 |
| nodejs.org docs | `05`, `33` |
| Electron Forge docs (electronforge.io) | Phases 1 and 6 |
| electron-builder and `electron-updater` docs | Phase 6 |
| Playwright docs, Electron support | `46` |
| Microsoft Learn: MSIX and Store submission for desktop apps | `40` |
| OWASP and Doyensec's Electron security research (Electronegativity) | Phase 3 and L3 |
| Source code of a public Electron app (VS Code, or a smaller one) | Code reading after Phase 8 |

---

## 9. Levels

Measured by the phase tests; nothing is assumed.

| Area | Now | Target |
|---|---|---|
| Foundations: processes, pages, Chromium, Node | not measured | 4 |
| Process model, lifecycle, windows | not measured | 4–5 |
| Preload and IPC | not measured | 4–5 |
| Security | not measured | 4 |
| OS features | not measured | 4 |
| Programs, devices, native modules | not measured | 4 |
| Packaging, signing, auto-update, the Store | not measured | 4 |
| Debugging, performance, crashes, testing | not measured | 4 |
| Architecture and explaining an app end to end | not measured | 4–5 |

## Known gaps

Filled in by the phase tests, and tracked in the Weakness Log in
[`_review-queue.md`](_review-queue.md).

## Files

`Notes/` chapters · `Tests/` phase tests · `Labs/`, `Practice/`, `Projects/` when the first
one starts · `_flashcards.md` · `_anki-export.txt` (generated) · `_review-queue.md` (phase
reviews and the Weakness Log). Layout and workflow:
`_System/WORKFLOW.md`.

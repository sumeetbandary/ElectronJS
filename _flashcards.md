# Flashcards — ElectronJS

> Source of truth for this track's cards. **Don't import this file into Anki.** Import
> `_anki-export.txt`, regenerated with `python3 "_System/tools/anki_export.py"`.
> Sections marked `[unread]` are for chapters not read yet and aren't exported.
> Format: `_System/CHAPTER-SPEC.md` §10.

---

## 01 — Desktop Apps, Web Apps, and Where Electron Fits [unread]

Q: Why does a web page run inside a browser sandbox, and what does that stop it doing?
A: So that visiting an untrusted website is safe.
   The page can't read your files, run programs or reach devices on its own.

Q: What does a desktop app get that a web app doesn't, and what does that cost in trust?
A: It's installed and can reach files, programs and devices directly.
   So the user has to trust it far more than a website.

Q: What is the main trade-off of a fully native app compared with Electron?
A: Native is fast and small, but needs a separate codebase per operating system.
   Electron uses one web codebase for all of them, at the cost of size and memory.

Q: In one sentence, what is Electron?
A: A web page for the interface plus Node.js for the computer, shipped together as one installable desktop app.

Q: What do you pay for choosing Electron?
A: A large download (it ships its own browser), higher memory use, security work, and frequent upgrades to stay patched.

## 02 — Processes, Threads, and Sending Messages [unread]

Q: What's the difference between a program and a process?
A: A program is a file on disk.
   A process is that program running, with its own private memory and a process ID (PID).

Q: Two processes need to share data. Why can't one just read the other's variable, and what do they do instead?
A: Each process's memory is private to it.
   They send messages to each other (inter-process communication, IPC).

Q: Why can a message between processes carry plain data but not a function?
A: A message is a copy sent into another process's memory; a function's code and the variables it closes over live in the sender's memory and can't be copied across.

Q: How do threads differ from processes in what they share?
A: Threads live inside one process and share its memory; processes don't share memory at all.

Q: Why do apps like browsers split risky work into separate processes?
A: A crash stays inside its own process, so one broken part doesn't take down the rest.

## 03 — How a Web Page Works [unread]

Q: What does the browser build from HTML, and how does JavaScript change what's on screen?
A: The DOM, a tree of objects for the page's elements.
   JavaScript changes the DOM, and the browser redraws the screen to match.

Q: How does a page react to a click, in terms of listeners and the event loop?
A: The page registers an event listener; when the click happens, the event loop runs that listener on the page's one thread, one task at a time.

Q: Why does a long-running loop in page JavaScript freeze the page?
A: The same thread that runs the JavaScript also draws the screen and handles input, so nothing else happens until the loop ends.

Q: An Electron window shows a web page. What can that page do on its own with files and programs?
A: Nothing: like any web page it can't read files, run programs or use Node.

## 04 — How a Browser Is Built: Chromium's Processes [unread]

Q: In Chromium, what's the job of the browser process vs a renderer process?
A: The browser process is trusted and controls everything: windows, network, files.
   Each renderer process runs web pages, sandboxed.

Q: A renderer needs to save a download. How does it get that done?
A: It can't touch files itself; it asks the browser process over IPC, which decides and does it.

Q: Why does one tab crashing not close the whole browser?
A: Each page runs in its own renderer process, so the crash stays in that process.

Q: How do Chromium's process roles map onto Electron?
A: Electron's main process is Chromium's browser process, running your code.
   Each window's page is a renderer process.

## 05 — Node.js: What the Main Process Gives You [unread]

Q: What does Node add to JavaScript, and what does it lack compared with a browser page?
A: Access to the computer: files, programs, the network.
   It has no DOM, because there's no page.

Q: Why build file paths with `path.join` instead of joining strings with "/"?
A: It uses the right separator for the OS and normalises the result.

Q: `fs.readFile` fails. How do you tell "the file doesn't exist" from other errors?
A: Check `err.code`: `ENOENT` means not found.

Q: What does `await` pause, and what keeps running?
A: It pauses only the current async function; the rest of the program keeps running on the event loop.

Q: Why must code in Electron's main process never block its thread?
A: One thread runs all of main's JavaScript and the app's UI events, so blocking it freezes the whole app.

## 06 — What Electron Is [unread]

Q: What three things does Electron combine?
A: Chromium (windows showing web pages), Node.js (the computer) and native APIs (menus, tray, dialogs).

Q: Why does each Electron release pin one Chromium and one Node version, and what does that mean for upgrades?
A: They're compiled together into the binary.
   Staying patched against Chromium bugs means upgrading Electron every few months.

Q: Why did the old default `nodeIntegration: true` make every XSS so dangerous?
A: Page script could `require` Node modules, so injected script could read files and run programs on the user's machine.

Q: What versions does Electron 45 ship?
A: Chromium 156 and Node 24.

## 07 — Your First Electron App from a Blank Folder [unread]

Q: How does Electron know which file to run first?
A: The `"main"` field in `package.json` points at the entry file.

Q: You create a `BrowserWindow` at the top of `main.js`. What happens, and what's the fix?
A: It throws "Cannot create BrowserWindow before app is ready".
   Create windows inside `app.whenReady().then(...)`.

Q: A `console.log` in `main.js` and one in the page script: where does each appear?
A: Main's appears in the terminal.
   The page's appears in that window's DevTools console.

Q: Why does the standard template quit on `window-all-closed` except on macOS, and what does `activate` do?
A: macOS apps stay running with no windows open, Windows and Linux apps usually quit.
   `activate` (clicking the Dock icon) reopens a window if none is open.

Q: The page script calls `require("fs")`. What happens, and why?
A: It fails: `require` doesn't exist in the page, which runs in a renderer with no Node.

## 08 — The Main Process and Renderer Processes [unread]

Q: How many main processes and renderer processes does an Electron app have?
A: One main process; one renderer per page (each window, and any embedded view).

Q: Map main, renderer, IPC and preload onto a web app's client and server.
A: Renderer = client, main = server, IPC = the API, preload = the gateway that exposes it.

Q: A renderer crashes. What does the user see, and what can main do?
A: That one window goes blank.
   Main gets `render-process-gone` and can reload or recreate it.

Q: What happens if the main process crashes?
A: The whole app ends, every window with it.

Q: Why must main check every request from a renderer?
A: Main can reach the computer and the renderer can't; if the page is compromised, its requests are the attacker's.

## 09 — The App Lifecycle [unread]

Q: In order, which app events fire from start to quit?
A: `ready` → (windows are created and used) → `before-quit` → windows close → `will-quit` → `quit`.

Q: Why use `app.whenReady()` instead of `app.on("ready")`?
A: `whenReady()` is a promise, so it still works if `ready` has already fired.

Q: How do you pause a quit to save unsaved work, and what must you avoid?
A: Call `event.preventDefault()` in `before-quit`, save, then call `app.quit()` again.
   Have an exit condition, or the app can never quit.

Q: The user double-clicks the app while it's already running. How does a single-instance app handle it?
A: `requestSingleInstanceLock()` fails in the new copy, which quits.
   The running copy gets `second-instance` with the new launch's arguments and focuses its window.

Q: Does `window-all-closed` fire when you call `app.quit()`?
A: No: it fires only when windows close on their own, not during a quit you started.

## 10 — Windows [unread]

Q: What's the difference between a `BrowserWindow` and its `webContents`?
A: The `BrowserWindow` is the frame (size, position, title bar).
   `webContents` is the page inside it: loading, events, sending messages.

Q: How do you avoid a white flash when a window opens?
A: Create it with `show: false` and a `backgroundColor` matching the page, then `win.show()` on `ready-to-show`.

Q: What do `parent` and `modal: true` do to a window?
A: `parent` makes it a child that stays with its parent.
   `modal: true` also blocks the parent until it closes.

Q: What replaced `BrowserView`, and what does it do?
A: `WebContentsView`: it embeds another page, in its own renderer process, inside a window.

Q: When do you use `loadFile` vs `loadURL`?
A: `loadFile` for your own bundled HTML; `loadURL` for a dev server, a custom protocol, or remote content.

## 11 — Two Event Loops [unread]

Q: What does Electron's main thread run, and why does that matter?
A: Both Node's event loop and the app's native UI events, merged.
   Blocking it freezes menus, dialogs, window dragging and every window's IPC.

Q: One window runs a 5-second loop. What freezes?
A: Only that window: each renderer has its own thread and event loop.

Q: Why is `ipcRenderer.sendSync` dangerous?
A: It blocks the page until main answers, so a slow or busy main freezes the page too.
   `invoke` returns a promise and doesn't block.

Q: Where does heavy work go instead of main's thread?
A: Async APIs, a utility process, a Web Worker, or a child process; main only coordinates.

## 12 — Project Tooling [unread]

Q: In a Forge + Vite project, what does each tool do?
A: Forge runs, builds and packages the app.
   Vite bundles each process's code.

Q: Why does `package.json` `"main"` point at `.vite/build/main.cjs` instead of `src/main.ts`?
A: Electron runs the built JavaScript, not the TypeScript source.

Q: How does the Forge template's main decide whether to load the dev server or built files?
A: If `MAIN_WINDOW_VITE_DEV_SERVER_URL` is set (development), it loads that URL; otherwise it loads the built `index.html`.

Q: Why are main, preload and renderer built as three separate bundles?
A: They run in three different environments: Node, a sandboxed preload, and a browser page.

Q: Why can a TypeScript type error ship even though Vite built fine?
A: Vite strips types without checking them; run `tsc --noEmit` (`npm run typecheck`).

## 13 — The Preload Script [unread]

Q: What is the preload, and when does it run?
A: Your trusted script inside the renderer, set with `webPreferences.preload`.
   It runs before the page's own scripts.

Q: Your preload touches `document.body` at the top level and gets null. Why, and the fix?
A: It runs before the page's HTML is parsed.
   Wait for `DOMContentLoaded`.

Q: In a sandboxed preload, what can `require` load?
A: Only `electron` (and a few built-ins); no Node modules like `fs`.

Q: Why is the preload called the gateway?
A: The functions it exposes are everything the page can ask main for; nothing else gets through.

Q: What kind of path must `webPreferences.preload` be?
A: An absolute path to the built preload file, usually from `path.join(__dirname, ...)`.

## 14 — Context Isolation and contextBridge [unread]

Q: What does context isolation separate, and what stays shared?
A: The preload and the page get separate JavaScript worlds: separate globals and built-ins.
   The DOM is shared.

Q: With isolation off, how can page script defeat the preload's checks?
A: It can read the preload's variables and rewrite built-ins like `Array.prototype` that the preload's code relies on.

Q: What does `contextBridge.exposeInMainWorld` do to data and to functions?
A: It copies data and wraps functions in proxies; the exposed object is read-only to the page.

Q: You expose a class instance through `contextBridge`. What does the page receive?
A: A plain object with its data; the class's methods are lost.

Q: What does `contextBridge` do if context isolation is off?
A: It throws: "contextBridge API can only be used when contextIsolation is enabled".

Q: Why doesn't context isolation alone make an app safe?
A: It guarantees the preload runs as written, but a badly designed exposed API is still callable with any arguments.

## 15 — IPC: Request and Response [unread]

Q: In order, how does a page's request reach main and its answer come back?
A: Page calls a preload function → `ipcRenderer.invoke(channel, data)` → main's `ipcMain.handle(channel, handler)` runs → its return value comes back as the page's resolved promise.

Q: A handler throws `new Error("Out of stock")`. What does the page's promise reject with?
A: An error whose message is "Error invoking remote method 'channel': Error: Out of stock"; only the message crosses.

Q: Why return a result object instead of throwing for expected failures?
A: Thrown errors lose everything but a prefixed message; a result object carries a code and data the page can handle.

Q: What happens if you register `ipcMain.handle` twice for the same channel?
A: It throws "Attempted to register a second handler for 'channel'".

Q: What does the page get if it invokes a channel with no handler?
A: A rejection: "No handler registered for 'channel'".

## 16 — IPC: One-Way Messages and Main to Renderer [unread]

Q: When do you use `ipcRenderer.send` instead of `invoke`?
A: For fire-and-forget messages that need no reply.

Q: How does main push a message to one window?
A: `win.webContents.send(channel, data)`; the preload listens with `ipcRenderer.on(channel, ...)`.

Q: Why does the preload wrap the page's callback and return a function?
A: Wrapping drops the `event` object so the page doesn't get `ipcRenderer`'s internals.
   The returned function removes the listener (unsubscribe).

Q: Window A wants to tell window B something. How does the message travel?
A: A sends to main; main checks the sender and forwards to B with `webContents.send`. Pages never talk directly.

Q: What does a MaxListenersExceededWarning on an IPC channel usually mean?
A: Subscriptions are added without being removed (often on every React render); the 11th listener triggers it.

Q: What happens when main sends to a window that has been closed?
A: It throws "Object has been destroyed"; check `isDestroyed()` first.

## 17 — What Can Cross IPC [unread]

Q: What algorithm copies IPC data, and what's the rule of thumb for what survives?
A: Structured clone: data travels, behaviour doesn't.

Q: You send a function over IPC. What happens?
A: It fails with "An object could not be cloned."

Q: A main-process `Buffer` arrives in the renderer as what?
A: A `Uint8Array`.

Q: A custom error class with a `code` property is sent over IPC. What arrives?
A: An Error with its message, but without the custom properties.

Q: You send a DOM element over IPC. What arrives?
A: An empty object, `{}`.

Q: How should IPC messages be designed, given structured clone?
A: As small, plain data, like a JSON API body.

## 18 — Designing IPC as an API [unread]

Q: Why is exposing `ipcRenderer`, or a function that takes a channel name, unsafe?
A: The page can then call every handler main has, with any arguments.

Q: What goes in the shared IPC contract file, and why share it?
A: Channel constants, data types and the API interface.
   Main, preload and page import it, so a mismatch fails the build instead of at run time.

Q: Why does a handler type its argument as `unknown`?
A: It comes from another process and may be anything, so it has to be checked before use.

Q: How does a handler check which page is calling?
A: Compare `event.senderFrame.url` against the app's own page or origin.

Q: In the API analogy, what are the preload and the handlers?
A: The preload is the route table; the handlers are controllers.

## 19 — State Across Windows [unread]

Q: Where does state shared by several windows live, and why there?
A: In main: it outlives every window, all windows can reach it, and it's where saving to disk happens.

Q: In order, what does a window do to use shared state?
A: `invoke` the current state on start → subscribe to changes → send requests to change it → re-render from each broadcast.

Q: Two windows both read the list, add an item and send the whole list back. What goes wrong?
A: A lost update: the later write was built from an old copy and erases the earlier change.

Q: Why does sending an intent like `orders:add` avoid lost updates?
A: Main applies it to the current state at the moment it's handled, one message at a time.

Q: When a page must send a whole document, how do you stop stale writes?
A: Send the version it was based on; main refuses the write if the state's version has moved on.

## 20 — MessagePorts and Utility Processes [unread]

Q: Why run heavy Node work in `utilityProcess.fork` instead of main?
A: Main stays responsive, and a crash only ends the utility process.

Q: How do main and a utility process exchange messages?
A: Main uses `child.postMessage` and `child.on("message")`; the utility uses `process.parentPort`.

Q: What does `MessageChannelMain` let main do?
A: Create a two-way pipe, give one end to each side, and step out of the conversation.

Q: A `MessagePortMain` receives nothing. What's the usual cause?
A: It wasn't started: call `.start()`.

Q: What can a Web Worker do, and what can't it?
A: Move pure JavaScript CPU work off a page's thread; it has no Node access.

Q: How do you create a Web Worker that uses `import`?
A: `new Worker(url, { type: "module" })`.

## 21 — Web Security Basics [unread]

Q: What is XSS?
A: Untrusted content running as script in your page.

Q: Why does `textContent` prevent XSS when `innerHTML` causes it?
A: `textContent` treats the value as text; `innerHTML` parses it as HTML, so `<img onerror=...>` runs.

Q: What makes up an origin?
A: Scheme + host + port.

Q: What does the same-origin policy stop, and what is CORS?
A: Pages reading responses from other origins.
   CORS is the other server opting in with headers.

Q: How does a CSP of `default-src 'self'` stop an injected inline script?
A: It only allows script from the page's own origin as files; inline script isn't allowed, so the browser blocks it.

Q: Why keep a CSP even after fixing an XSS bug?
A: It's a second layer: the next XSS bug is stopped even if nobody notices it.

## 22 — The Electron Threat Model [unread]

Q: Why is XSS worse in Electron than in a website?
A: In a browser it costs one site; in Electron it costs whatever the page can reach, possibly the whole computer.

Q: Under the old defaults, how did XSS become running a program?
A: Node was in the page with no isolation or sandbox, so injected script could `require("child_process")`.

Q: With modern defaults, what is the attack surface after an XSS?
A: The preload's exposed API: the attacker can call every exposed function with any arguments.

Q: Why is a preload function like `runCommand(cmd)` a hole even with isolation and sandbox on?
A: Injected script just calls it with its own command; the settings don't limit what main does on its behalf.

Q: A device-manager app shows the names that plugged-in devices report. Why is that an XSS risk?
A: The names come from outside the app, so a malicious name rendered as HTML is an XSS, like text typed into a web form.

## 23 — Secure Defaults [unread]

Q: What is defence in depth, applied to Electron?
A: Several independent layers, so an attack has to beat all of them: CSP, isolation, sandbox, no Node, a narrow API, fuses.

Q: What attack does `sandbox: true` limit that context isolation doesn't?
A: The renderer process touching the OS directly, even after a bug in Chromium itself; isolation only separates JavaScript worlds.

Q: A teammate sets `nodeIntegration: true` to fix "require is not defined". What do they lose, and what's the fix?
A: Any XSS can now `require` Node and run programs.
   Move the Node work to main and expose one narrow function through the preload.

Q: What does `webSecurity: false` allow page script to do?
A: Read responses from any origin, ignoring the same-origin policy, and load insecure content.

Q: How do you give every page a CSP from main?
A: `session.defaultSession.webRequest.onHeadersReceived`, adding a `Content-Security-Policy` header to every response.

Q: Which two CSP values in `script-src` cancel most of its protection?
A: `'unsafe-inline'` and `'unsafe-eval'`.

Q: What is a fuse, and what does `RunAsNode: false` stop?
A: A build-time switch written into the Electron binary.
   It stops `ELECTRON_RUN_AS_NODE=1` turning your signed app into a plain Node runtime for someone else's script.

Q: Which fuses stop someone changing or replacing your packaged code?
A: `EnableEmbeddedAsarIntegrityValidation` (checks `app.asar` wasn't edited) and `OnlyLoadAppFromAsar` (ignores an `app/` folder dropped beside it).

## 24 — Navigation, New Windows and External Links [unread]

Q: How do you stop an XSS from navigating your window to a fake login page?
A: Handle `will-navigate` on every `webContents` and call `event.preventDefault()` if the URL's origin isn't your app's.

Q: Why register navigation and window rules in `web-contents-created`?
A: It fires for every `webContents`, including child windows and frames you didn't create yourself.

Q: What does `window.open` do in Electron by default, and how do you control it?
A: Opens a new Electron window with no address bar.
   `setWindowOpenHandler` returning `{ action: "deny" }`, sending safe links to the system browser.

Q: Why is `shell.openExternal(url)` on an unchecked URL dangerous?
A: The OS opens any scheme with its registered program; a `file:` URL can launch an application.

Q: Why is `url.startsWith("https://example.com")` a bad check?
A: `https://example.com.evil.net/` passes. Parse with `new URL` and compare `protocol` and `hostname` exactly.

Q: An Electron page calls `getUserMedia` and you set no handler. What happens?
A: It's granted silently; Electron allows permission requests by default. Set `setPermissionRequestHandler`.

## 25 — Custom Protocols Instead of file:// [unread]

Q: Why is loading your app's pages from `file://` risky?
A: Every local file shares one meaningless origin, so origin checks and `'self'` mean little, and a compromised page can read other local files.

Q: In order, how do you serve your app from `app://`?
A: `protocol.registerSchemesAsPrivileged` (standard, secure, supportFetchAPI) before ready → `protocol.handle("app", handler)` after ready → `win.loadURL("app://bundle/index.html")`.

Q: What does `standard: true` do for a custom scheme?
A: Parses it like `https`: a real host and origin, and working relative URLs.

Q: Why did `app://bundle/..%2fsecret.txt` escape the folder when a plain `../` didn't?
A: The URL parser resolves plain `..` segments, but `%2f` hides the slash until `decodeURIComponent` runs, after which `path.join` steps out. Check the resolved path stays inside the root.

Q: Why must a window showing a third-party website never get your app's preload?
A: One XSS or compromised script on that site would get your whole IPC API; remote content gets no preload (or the system browser).

## 26 — Secrets and Local Data [unread]

Q: Why can't you hide an API key inside an Electron app?
A: Everything in the app is on the user's machine; `app.asar` is an archive anyone can list and extract.

Q: Where does a shared secret like an LLM provider key belong in a desktop app's design?
A: On your backend; the app calls your backend with the user's own login token.

Q: What does `safeStorage` use as its key store on macOS, Windows and Linux?
A: The Keychain on macOS, DPAPI on Windows, the secret service (GNOME Keyring or KWallet) on Linux.

Q: Why use the async `safeStorage` methods in Electron 45?
A: The sync ones block main while the OS provides the key, which can freeze every window.

Q: What does `decryptStringAsync` return, and what do you do with `shouldReEncrypt`?
A: `{ result, shouldReEncrypt }`.
   If `shouldReEncrypt` is true, encrypt and save the value again.

Q: What does `safeStorage` protect against, and what doesn't it?
A: Protects data at rest: a copied file or backup is useless without the OS key.
   Doesn't protect against malware running as the user, or a token you send to the renderer.

Q: Why keep the user's token in main rather than the renderer?
A: An XSS can read it from the page and use it elsewhere for as long as it's valid; in main, an attacker can only act through your API while the app runs.

Q: Why must secrets never go in `VITE_` environment variables?
A: They're inlined into the renderer bundle as plain text.

## 27 — The Security Checklist, End to End [unread]

Q: An app has context isolation, sandbox and a CSP, but its preload exposes `readFile(path)`. Why does the checklist still fail it?
A: The settings limit what page code can reach directly, but the exposed API decides what it can do through main; an XSS calls `readFile` with any path.

Q: Why is a preload function `invoke(channel, ...args)` as bad as exposing `ipcRenderer`?
A: The page picks the channel and arguments, so it can reach every handler main registered.

Q: Why is "use a current version of Electron" a security item?
A: Each release bundles Chromium; only recent majors get security fixes, so an old Electron carries known, public bugs.

Q: In order, what four things does every IPC handler do?
A: Check the sender → validate the input's shape → call the service → return a result in the contract's shape.

Q: A handler reads a file at a path the page sends. What should it take instead?
A: A name or ID, validated against a strict pattern, from which main builds the path inside its own folder.

Q: How should audit findings be ordered?
A: By what the attacker gets: code execution and file access first, then other sites' data, then nuisances.

## 30 — Files, App Paths and Storing Data [unread]

Q: Why must an Electron app never write data next to its own code?
A: When packaged, it's inside the read-only `app.asar`; around it may need admin rights, break the signature, or be shared by all users.

Q: Where is `userData` on macOS, Windows and Linux?
A: `~/Library/Application Support/<app>`, `%APPDATA%\<app>`, `~/.config/<app>`.

Q: You rename the app in `package.json` and users report lost data. Why?
A: `userData` is named after the app, so the new version reads a new, empty folder. Migrate the old folder on first launch.

Q: Why write settings to a temp file and rename it, instead of writing in place?
A: Writing in place empties the file first, so a crash leaves half a file; a rename on the same disk is atomic, so the real file is always a complete version.

Q: Why merge saved settings over defaults with `{ ...DEFAULTS, ...saved }`?
A: Settings added in a newer version get their default when an older file lacks them.

Q: Why use `?` placeholders in SQLite queries?
A: Values are sent separately from the SQL, so they can never run as SQL (no SQL injection).

Q: The renderer needs to export a CSV. Who picks the path, and how?
A: The user, in a save dialog main shows; the page calls `export()` with no path.

## 36 — Packaging and asar [unread]

Q: What's the difference between packaging and making in Forge?
A: Package produces a runnable app folder; make turns it into installers or archives (DMG, ZIP, Setup.exe, deb, rpm).

Q: In a packaged macOS app, where does your code live, and roughly how big is it compared with the app?
A: `Contents/Resources/app.asar`; a few hundred KB out of about 250 MB, which is mostly Chromium.

Q: Why does Electron pack the code into asar?
A: Faster reads and installs than thousands of small files, no long-path problems on Windows, and an integrity check at start-up.

Q: Main writes a file to `__dirname` in the packaged app. What happens?
A: It fails: `__dirname` is inside `app.asar`, which is read-only.

Q: How do you ship a command-line tool with the app and find it at run time?
A: Add it to Forge's `extraResource`; in the packaged app it's in `process.resourcesPath`.

Q: Why must native `.node` modules be unpacked, and where do they go?
A: The OS loads them as libraries, which must be real files; they go in `app.asar.unpacked`.

Q: Why is `process.resourcesPath` wrong during development?
A: It points inside the Electron binary's folder in `node_modules`, not your project; choose the path with `app.isPackaged`.

## 47 — Structuring a Real Electron App [unread]

Q: In order, through which layers in main does a request pass?
A: IPC handler (controller) → service (rules) → repository (data).

Q: Why should services not import `electron`?
A: So they test in plain Node and can be reused; they get collaborators like the repository injected.

Q: Which layer checks "qty is a whole number", and which checks "at most 20 of one item"?
A: The handler checks shape (input is untrusted IPC data).
   The service checks the business rule.

Q: What is the composition root?
A: The one place in `main.ts` that creates the concrete repository, services and handlers and wires them together.

Q: Why does business logic not belong in the renderer?
A: Page code can be skipped by an XSS, windows can disagree, other entry points miss it, and it's hard to test.

Q: Why give main, preload and renderer separate tsconfigs?
A: Each sees only its own globals, so `fs` in the renderer or `document` in main is a compile error.

Q: Why does a handler turn unexpected errors into `{ code: "INTERNAL" }`?
A: The page shouldn't see stack traces or paths; main logs the real error.

## 52 — The End-to-End Flow of a Desktop App [unread]

Q: In order, what happens from double-clicking the app to the first window?
A: OS starts the renamed Electron binary → main runs the entry from the asar → `ready` → protocol, security handlers, services → `BrowserWindow` → renderer + preload → page loads, fetches state, subscribes → `ready-to-show`.

Q: In order, how does a Scan click travel through a device-manager app and back?
A: React → preload `devices.scan()` → `invoke` → handler (sender, input) → service → device tool in a child process → parse → update state → broadcast + reply → React renders from the broadcast.

Q: In the traced scan, where did most of the time go?
A: The device tool's child processes; IPC took about a millisecond.

Q: Why does the UI render from the broadcast rather than the invoke reply?
A: Every window gets the broadcast, and the reply and broadcast can arrive in either order.

Q: The device tool hangs. What should happen?
A: An `execFile` timeout kills it, the handler returns a `TIMEOUT` result, the UI offers retry; main's event loop never blocked.

Q: What must `before-quit` do in an app that spawns child processes?
A: Stop them (and close the database, flush logs), or they can outlive the app.

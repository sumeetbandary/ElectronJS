# What Electron Is

`Phase 1 · Chapter 06` · `Reading time: ~18 min` · Prereqs: [04 · How a Browser Is Built: Chromium's Processes](04-how-a-browser-is-built-chromiums-processes.md), [05 · Node.js: What the Main Process Gives You](05-nodejs-what-the-main-process-gives-you.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** Electron is one program that contains Chromium (to show web pages in windows),
Node.js (to reach the computer) and native APIs (menus, tray, dialogs), so you can build a
desktop app in JavaScript; you pay for it in size, memory, and keeping a browser patched.

**After this chapter, you can:** say what the three parts of Electron are and what each gives
you · see Electron's processes and versions for yourself · explain why teams choose it and what
it costs · name what changed in recent Electron versions and why it matters for old tutorials

---

## 1. Electron = Chromium + Node + native APIs

> **Picture:** Electron is a car kit. **Chromium** is the dashboard and windscreen: what the
> driver sees and touches. **Node** is the engine: it actually moves things. **Native APIs**
> are the extras that make it feel like a real car on this road: indicators, horn, glovebox
> (menus, tray icons, dialogs, notifications). You build the car; Electron supplies the parts.

| Part | Gives you | From chapter |
|---|---|---|
| **Chromium** | Windows that show web pages: HTML, CSS, JavaScript, DevTools | 03, 04 |
| **Node.js** | Files, programs, network, npm packages, in the main process | 05 |
| **Native APIs** | `BrowserWindow`, `Menu`, `Tray`, `dialog`, `Notification`, `app`, auto-update | Phase 1 and Phase 4 |

All three are **inside one program**. When a user installs your app, they get your code plus a
complete Chromium and a complete Node, which is why the app works the same on every machine and
why it's big.

## 2. See it for yourself

You don't need to understand this code yet (chapter 07 builds an app line by line). Here, an
app prints what's inside Electron and which processes it runs:

```js
// main.js
const { app, BrowserWindow } = require("electron");

console.log("Electron", process.versions.electron);
console.log("Chromium", process.versions.chrome);
console.log("Node", process.versions.node);

app.whenReady().then(async () => {
  const a = new BrowserWindow({ show: false });
  const b = new BrowserWindow({ show: false });
  await a.loadURL("data:text/html,<h1>Window A</h1>");
  await b.loadURL("data:text/html,<h1>Window B</h1>");
  setTimeout(() => {
    const types = app.getAppMetrics().map((p) => p.type);
    console.log("processes:", types.sort().join(", "));
    app.quit();
  }, 500);
});
```

Run with `npx electron .` (chapter 07 sets this up):

```
Electron 45.6.0
Chromium 156.0.8078.114
Node 24.23.0
processes: Browser, GPU, Tab, Tab, Utility
```

What happens:

1. One Electron release pins **one** Chromium version and **one** Node version. Electron 45.6
   brings Chromium 156 and Node 24.23, whatever is installed on the computer.
2. Two windows mean two **Tab** processes: two renderers, one per page.
3. **Browser** is the main process, your `main.js`. **GPU** draws. **Utility** is the network
   service. Exactly Chromium's design from chapter 04.

**Important:** the "Browser" process is where your Node code runs. Electron calls it the **main
process**, and every renderer is a sandboxed web page (chapter 08).

## 3. Why teams choose Electron

| Reason | What it means in practice |
|---|---|
| **One codebase, three systems** | The same code ships on macOS, Windows and Linux |
| **Web skills and libraries** | React, CSS, npm's whole ecosystem, the team you already have |
| **Reuse a web app** | Slack, Figma and Notion share most code between their website and desktop app |
| **Full computer access** | Through Node: files, programs, devices, the network |
| **The same engine everywhere** | No "works in Chrome but not Safari": you ship your own Chromium |
| **Fast to build and change** | DevTools, hot reload, JavaScript all the way |

## 4. What it costs

| Cost | Why | Rough size |
|---|---|---|
| **Download and disk size** | A full Chromium and Node inside every app | The bare Electron app is about 250 MB on disk on macOS; installers are commonly around 100 MB compressed |
| **Memory** | Main, GPU, network, plus one renderer per window, each a process | Often a few hundred MB for a real app |
| **Security work** | Web pages next to Node: one mistake lets a page reach the computer | Phase 3 |
| **Keeping up** | Chromium gets security fixes constantly; an old Electron means an old, known-vulnerable browser | Upgrade regularly |
| **Not fully native** | Your UI is web UI; it doesn't automatically look like each system | Chapter 32 |

The keeping-up cost is real: Electron releases a **new major version every 8 weeks**, following
Chromium, and only the **latest three** majors get security fixes. An app stuck on an old
Electron is running a browser with publicly known holes.

## 5. Recent changes that make old tutorials wrong

Electron is over ten years old, and its early defaults were unsafe. Many tutorials and Stack
Overflow answers still show the old way. What changed:

| Version | Change | What it means |
|---|---|---|
| 5 | `nodeIntegration` off by default | Pages no longer get `require` and Node automatically |
| 12 | `contextIsolation` on by default | The page's JavaScript and Electron's code no longer share one world (chapter 14) |
| 14 | The `remote` module removed from Electron | Pages can no longer call main-process objects directly; you use IPC (chapter 15) |
| 20 | Renderers **sandboxed** by default | Pages and their preload scripts run with no Node at all (chapter 13) |
| 30 | `BrowserView` deprecated, `WebContentsView` added | Embedding a second page in a window uses the new API (chapter 10) |
| 44 | `clipboard` module removed from renderers | The page uses the web's Clipboard API, or asks main |
| 45 | Sandboxed preloads lose `Buffer`, `setImmediate` and the `events`, `timers` and `url` shims | Preloads use web APIs (`Uint8Array`, `URL`) instead |

**Important:** if a tutorial sets `nodeIntegration: true` and `contextIsolation: false`, or uses
`remote`, it's teaching the insecure, outdated way. Chapter 22 shows what an attacker gets from
it.

## 6. What Electron is not

| Myth | Reality |
|---|---|
| "It's a website in a window" | It's a full program; the page is only the interface |
| "The page can use Node" | Not by default, and it shouldn't (Phase 3) |
| "It uses the browser already on the computer" | It ships its own Chromium; it never uses the user's Chrome or Safari |
| "It runs your website from the server" | It can, but most apps ship their own HTML, CSS and JS inside the app |

---

## 7. Common mistakes

**Copying old tutorials.** `nodeIntegration: true`, `contextIsolation: false` and `remote` are
from before Electron fixed its defaults.

**Pinning an old Electron "because it works".** It works with an old, vulnerable Chromium.
Upgrade within the supported three majors.

**Assuming the system Node is used.** Your app runs the Node bundled in its Electron version.

**Thinking every window is cheap.** Each one is a renderer process with its own memory.

---

## 8. How it all connects

| Idea | Where it goes next |
|---|---|
| Building the app from an empty folder | Chapter 07 |
| Main vs renderer processes | Chapter 08 |
| Windows and `WebContentsView` | Chapter 10 |
| The preload script and the sandbox | Chapter 13 |
| Context isolation | Chapter 14 |
| IPC instead of `remote` | Chapter 15 |
| What the old defaults gave attackers | Chapter 22 |
| Memory per window | Chapter 45 |
| Electron vs Tauri vs PWA vs native | Chapter 51 |

## 9. Remember this

- Electron = Chromium (windows with web pages) + Node (the computer) + native APIs (menus, tray, dialogs).
- Each release pins one Chromium and one Node; Electron 45 ships Chromium 156 and Node 24.
- Your main process is Chromium's browser process; each window is a sandboxed renderer.
- Costs: size, memory, security work, and upgrading every few months to stay patched.
- `nodeIntegration: true`, `contextIsolation: false` and `remote` belong to the old, unsafe era.

---

## In interviews

| Question | Short answer |
|---|---|
| What is Electron? | A framework that combines Chromium and Node.js in one program, with native APIs, to build desktop apps in web technology. |
| Why is an Electron app so big? | It ships its own Chromium and Node rather than using a shared browser. |
| Why must Electron apps be upgraded often? | They contain a browser engine; old versions carry known security holes, and only the latest three majors are supported. |
| What changed in Electron's defaults? | Node integration off (5), context isolation on (12), `remote` removed (14), sandbox on (20). |

**Say it like this:** "Electron bundles Chromium and Node with native OS APIs. The main process
is Chromium's browser process running our Node code; each window is a sandboxed renderer. The
trade-off is one web codebase across three OSes against bundle size, memory per window, and the
obligation to keep a browser engine patched. Modern Electron is secure by default: no Node in
pages, context isolation, sandboxing, and no `remote`."

## Test yourself

**Quick check**

<details><summary>1. An app opens three windows. How many renderer processes do you expect, at least?</summary>

Three, one per window, plus the main (Browser), GPU and network (Utility) processes.
</details>

<details><summary>2. A user has Node 18 installed and runs your app built on Electron 45. Which Node does your main process run?</summary>

Node 24, the version bundled in Electron 45.
</details>

<details><summary>3. A tutorial uses <code>require("electron").remote</code> in a page. Will it work on Electron 45?</summary>

No. `remote` was removed from Electron in version 14. Use IPC.
</details>

**Explain it**

<details><summary>4. Why does "Electron ships its own Chromium" count as both an advantage and a cost?</summary>

Advantage: the app looks and behaves the same everywhere, with no cross-browser bugs. Cost: every
app is large, and the team must keep updating Electron to get Chromium's security fixes.
</details>

<details><summary>5. Why did Electron change its defaults (no Node in pages, isolation, sandbox)?</summary>

Because a page that can use Node turns any script injected into it into code that controls the
computer. The defaults keep the page a normal, sandboxed web page and make developers expose
abilities on purpose.
</details>

<details><summary>6. A team's Electron app is on version 33, released over a year ago, and "everything works fine". A security reviewer flags it as high risk. Explain the risk to the team in two sentences.</summary>

Version 33 is long out of the supported three majors, so it contains a Chromium with publicly
known, unpatched security holes. Any web content the app shows (or any injected script) can use
those holes, so the app must be upgraded to a supported Electron.
</details>

---

**Previous:** [05 · Node.js: What the Main Process Gives You](05-nodejs-what-the-main-process-gives-you.md) · **Next:** [07 · Your First Electron App from a Blank Folder](07-your-first-electron-app-from-a-blank-folder.md) · [↑ Track index](../README.md)

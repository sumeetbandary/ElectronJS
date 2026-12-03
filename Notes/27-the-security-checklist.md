# The Security Checklist, End to End

`Phase 3 · Chapter 27` · `Reading time: ~25 min` · Prereqs: [22 · The Electron Threat Model](22-the-electron-threat-model.md), [23 · Secure Defaults](23-secure-defaults.md), [24 · Navigation, New Windows and External Links](24-navigation-new-windows-and-external-links.md), [25 · Custom Protocols Instead of file://](25-custom-protocols-instead-of-file.md), [26 · Secrets and Local Data](26-secrets-and-local-data.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** Electron's official security checklist has 20 items; each one closes a specific
attack you've already met in chapters 21–26, and this chapter groups them, ties each to its
attack, and audits a small insecure app against them until an attack that worked stops working.

**After this chapter, you can:** walk through the official checklist and name the attack each item
stops · group the items so you can recall them in an interview · audit a small Electron app and
write up its findings · fix the most common real-world hole: a preload that forwards any channel

---

## 1. The list, grouped so you can remember it

The official list (Electron docs, "Security", "Checklist: Security recommendations") is 20 items
in no particular order. Grouped by what they protect, it's five ideas:

> **Picture:** a house. **What you let in** (who comes through the door), **what a visitor can
> touch** inside, **where they can wander**, **what you keep in the safe**, and **keeping the
> building itself in repair**.

### A. What you let in: content

| # | Item | Attack it stops | Chapter |
|---|---|---|---|
| 1 | Only load secure content (HTTPS, not HTTP) | Someone on the network changing your page in transit | 21 |
| 7 | Define a Content Security Policy | Injected script running at all | 21, 23 |
| 8 | Don't enable `allowRunningInsecureContent` | HTTP scripts loaded into an HTTPS page | 23 |
| 18 | Avoid `file://`; prefer custom protocols | Compromised page reading local files; no real origin | 25 |

### B. What page code can touch: the renderer's power

| # | Item | Attack it stops | Chapter |
|---|---|---|---|
| 2 | Don't enable Node.js integration for remote content | XSS becoming "run any program" | 22, 23 |
| 3 | Enable context isolation | Page script tampering with the preload | 14 |
| 4 | Enable process sandboxing | Renderer touching the OS directly, even after a Chromium bug | 23 |
| 6 | Don't disable `webSecurity` | Page reading other sites' data | 23 |
| 9 | Don't enable experimental features | Unreviewed browser features | 23 |
| 10 | Don't use `enableBlinkFeatures` | Same, one feature at a time | 23 |
| 20 | Don't expose Electron APIs to untrusted web content | Page calling `ipcRenderer` (or similar) directly | 13, 18 |
| 17 | Validate the sender of all IPC messages | A frame or page you didn't expect calling your handlers | 18 |

### C. Where it can go: navigation, windows, links, permissions

| # | Item | Attack it stops | Chapter |
|---|---|---|---|
| 13 | Disable or limit navigation | Your window replaced by a fake login page | 24 |
| 14 | Disable or limit creation of new windows | Address-bar-less windows of attacker pages | 24 |
| 15 | Don't use `shell.openExternal` with untrusted content | A link launching a program | 24 |
| 5 | Handle session permission requests | Silent camera, mic or location access | 24 |
| 11 | `<webview>`: don't use `allowpopups` | Webview content opening windows | 24 |
| 12 | Verify `<webview>` options before creation | Page asking for a webview with Node or a preload | 24 |

### D and E. The safe, and the building

| # | Item | Attack it stops | Chapter |
|---|---|---|---|
| 19 | Check which fuses you can change | Your signed app reused as a Node runtime; asar swapped | 23 |
| 16 | Use a current version of Electron | Known Chromium and Node bugs, fixed in newer releases | below |

The secrets rules (no shared secrets in the app, `safeStorage` for user tokens, tokens stay in
main) aren't numbered in the official list, but every review asks about them (chapter 26).

**Item 16, briefly.** Each Electron release bundles a specific Chromium. Chromium fixes serious
security bugs every few weeks, and only the latest three Electron major versions get those fixes.
An app stuck on an old Electron carries every browser bug fixed since. Plan regular upgrades
(chapter 39, auto-update, is how users receive them).

## 2. The audit: one small app

A small "notes" app. Here are its two important files. Read them and look for holes before
reading on.

```js
// preload.js
const { contextBridge, ipcRenderer } = require("electron");
contextBridge.exposeInMainWorld("electron", {
  invoke: (channel, ...args) => ipcRenderer.invoke(channel, ...args),
});
```

```js
// main.js
const { app, BrowserWindow, ipcMain, shell } = require("electron");
const fs = require("node:fs/promises");
const path = require("node:path");

ipcMain.handle("fs:read", (_event, filePath) => fs.readFile(filePath, "utf8"));
ipcMain.handle("link:open", (_event, url) => shell.openExternal(url));

app.whenReady().then(() => {
  const win = new BrowserWindow({
    webPreferences: { preload: path.join(__dirname, "preload.js"), webSecurity: false },
  });
  win.loadFile("index.html");
});
```

It looks tidy: context isolation and the sandbox are on (defaults), it uses `contextBridge`. And
yet, an XSS payload in a note:

```js
window.electron.invoke("fs:read", "/etc/hosts");
```

```
attack: ## … (214 chars)
```

It read a file outside the app (the first characters of `/etc/hosts` and its length). Swap the
path for `~/.ssh/id_rsa` and it's a disaster.

### Findings

| # | Finding | Checklist item | Attack |
|---|---|---|---|
| 1 | Preload forwards **any** channel with **any** arguments (`invoke(channel, ...)`) | 20, 17 | The page reaches every handler main has, including ones meant for other windows |
| 2 | `fs:read` takes any path | 17 (validation), chapter 18 | Read any file the user can |
| 3 | `link:open` passes the URL straight to `openExternal` | 15 | Launch programs via `file:` URLs |
| 4 | `webSecurity: false` | 6 | Read any site's responses |
| 5 | No CSP | 7 | Injected script runs freely |
| 6 | `loadFile` (`file://`) | 18 | No real origin; local file reads |
| 7 | No `will-navigate` or `setWindowOpenHandler` | 13, 14 | Window replaced or new fake windows |
| 8 | No permission handler | 5 | Silent camera/mic/location |
| 9 | No sender check in handlers | 17 | Any frame can call them |
| 10 | Fuses not set (plain `electron .` project, no Forge fuses plugin) | 19 | `ELECTRON_RUN_AS_NODE` on the shipped app |

Finding 1 is the most common real-world Electron hole. It feels safe because `contextBridge` is
used, but a generic `invoke(channel, ...args)` gives the page the same power as raw `ipcRenderer`.
**Exposing a "send anything" function is exposing the whole of main.**

### The fix for the worst holes

```js
// preload.js — one function per action, fixed channel
const { contextBridge, ipcRenderer } = require("electron");
contextBridge.exposeInMainWorld("notes", {
  read: (name) => ipcRenderer.invoke("notes:read", name),
});
```

```js
// main.js — check the sender, validate the input, decide the path yourself
const NOTES = path.join(app.getPath("userData"), "notes");

ipcMain.handle("notes:read", async (event, name) => {
  if (!isTrustedSender(event.senderFrame)) throw new Error("untrusted sender");
  if (typeof name !== "string" || !/^[a-z0-9-]+$/.test(name)) return { ok: false, code: "INVALID" };
  return { ok: true, text: await fs.readFile(path.join(NOTES, name + ".txt"), "utf8") };
});
```

What changed:

1. The page no longer chooses a channel; it can only call `notes.read`.
2. It no longer chooses a path; it gives a **note name**, checked against a strict pattern
   (letters, digits, dashes), and main builds the path inside the notes folder.
3. Main checks who's asking (chapter 18's `isTrustedSender`, comparing `senderFrame.url` with
   your app's origin).

Re-running the attacks:

```
attack 1: failed: Cannot read properties of undefined (reading 'invoke')
attack 2: {"ok":false,"code":"INVALID"}
normal use: {"ok":true,"text":"Hello\n"}
```

1. The generic `window.electron.invoke` doesn't exist any more.
2. `notes.read("../../../../etc/hosts")` fails validation.
3. The app still works for real notes.

Then the rest, each from its own chapter: remove `webSecurity: false`; add the CSP header from
main (23); serve from `app://` (25); add the navigation, window-open and permission handlers in
`web-contents-created` (24); validate `link:open` with an allow-list or remove it (24); add the
Forge fuses plugin (23).

## 3. Writing up an audit

In a code review, an interview take-home, or a real audit, write each finding the same way:

```
Finding: fs:read accepts any path from the renderer
Where: main.js, ipcMain.handle("fs:read", ...)
Attack: XSS in a note calls window.electron.invoke("fs:read", "~/.ssh/id_rsa") and reads the SSH key
Fix: replace with notes:read(name); validate name against ^[a-z0-9-]+$; build the path in main
Checklist: #17 (validate IPC), #20 (don't expose Electron APIs)
```

Order the findings by **what the attacker gets**: code execution and file access first, then data
from other sites, then nuisance (pop-ups).

## 4. Tools that help

- **Electronegativity** (`npx @doyensec/electronegativity -i .`): scans an Electron project for
  many checklist items (dangerous `webPreferences`, missing CSP, `openExternal` use). It finds
  the settings; it can't judge whether your IPC API is too broad, so you still read the preload.
- **Electron's console warnings** in development (chapter 23) flag disabled `webSecurity`,
  insecure content and missing CSP.
- **`npx @electron/fuses read --app <app>`** checks the packaged fuses.

---

## 5. Common mistakes

**"We use contextBridge, so we're safe."** Not if the bridge forwards any channel.

**Validating in the preload instead of main.** The preload can be bypassed by anything that reaches
IPC another way; main is the gate.

**Letting the page send file paths.** Send IDs or names; build paths in main.

**Fixing settings but not the API.** Settings make an XSS less powerful; the API decides what's
left.

**Auditing once.** Every new IPC channel and every new window is a new item to check. Make the
checklist part of code review.

**Staying on an old Electron.** Every month behind is a list of public Chromium bugs.

---

## 6. How it all connects

| Idea | Where it goes next |
|---|---|
| Safe file access and app paths | Chapter 30 |
| Packaging, asar integrity, what ships | Chapter 36 |
| Signing, which fuses and integrity checks rely on | Chapter 38 |
| Auto-update, how security fixes reach users | Chapter 39 |
| Structuring IPC handlers and services in a real app | Chapter 47 |
| A full audit as practice | Lab L3 in the track README |

## 7. Remember this

- The 20 checklist items group into five ideas: what you let in, what page code can touch, where
  it can go, what you keep secret, and keeping Electron current.
- Each item stops a named attack; learn them as pairs.
- The most common real hole is a preload that forwards any channel. Expose one narrow function per
  action, with a fixed channel.
- Main validates every input and checks every sender; the page sends names and IDs, never paths or
  commands.
- An audit finding says where, the attack, the fix and the checklist item, ordered by what the
  attacker gets.

---

## In interviews

| Question | Short answer |
|---|---|
| Walk through the most important Electron security items. | Keep the defaults (isolation, sandbox, no Node); a strict CSP; no `webSecurity: false`; custom protocol over `file://`; limit navigation, new windows and `openExternal`; handle permissions; validate IPC senders and inputs and expose a narrow API; set fuses; stay on a current Electron. |
| What's wrong with exposing `invoke(channel, ...args)` from the preload? | It gives the page every IPC handler main has, which is the same as exposing `ipcRenderer`. Expose one function per action. |
| How would you audit an Electron app? | Read `webPreferences` for every window, read the preload's exposed API, read every IPC handler for validation and sender checks, check navigation/window/permission handlers, CSP, protocol, fuses and Electron version; run Electronegativity to catch settings. |
| Why keep Electron up to date? | Each release bundles Chromium; only recent majors get security fixes, so old Electron means known browser bugs. |

**Say it like this:** "I group the checklist into five things: what content we load (HTTPS, CSP,
custom protocol), what page code can reach (isolation, sandbox, no Node, a narrow preload API with
validated, sender-checked handlers), where it can go (navigation, new windows, `openExternal`,
permissions), what we keep secret (nothing shared ships, tokens in `safeStorage` in main), and
keeping the app itself sound (fuses, a current Electron). The hole I see most in real apps is a
preload that forwards any channel, which undoes everything else."

## Test yourself

**Quick check**

<details><summary>1. Which checklist item does a preload with <code>invoke: (channel, ...args) =&gt; ipcRenderer.invoke(channel, ...args)</code> break?</summary>

"Do not expose Electron APIs to untrusted web content" (#20), and with it #17, since the page can
reach every handler.
</details>

<details><summary>2. Why is "use a current version of Electron" a security item?</summary>

Each Electron release bundles Chromium and Node; only recent majors get their security fixes, so
an old one carries known, public bugs.
</details>

<details><summary>3. In the fixed notes app, what does the page send to main to read a note?</summary>

A note name, which main validates and turns into a path inside its own notes folder.
</details>

**Explain it**

<details><summary>4. Context isolation and the sandbox are on in the audited app. Why could the XSS still read <code>/etc/hosts</code>?</summary>

Those settings stop page code using Node directly; they don't limit what the exposed preload
function does. The preload forwarded any channel and `fs:read` accepted any path, so the page asked
main to read the file, and main, which has full Node, did.
</details>

<details><summary>5. Why order audit findings by what the attacker gets, rather than by checklist number?</summary>

The numbers have no priority. Fixing file access and code execution first removes the worst
outcomes soonest; a missing permission handler matters less than an IPC handler that reads any file.
</details>

<details><summary>6. You review a new feature: a "Export to PDF" button. The preload adds <code>exportPdf: (outputPath) =&gt; ipcRenderer.invoke("pdf:export", outputPath)</code>, and main writes the PDF wherever <code>outputPath</code> points. Write the finding and the fix.</summary>

Finding: `pdf:export` writes to any path the renderer chooses. Attack: an XSS calls
`exportPdf("/Users/x/Library/LaunchAgents/evil.plist")` or overwrites the user's files. Fix: main
shows a save dialog (`dialog.showSaveDialog`, chapter 28) and writes only to the path the **user**
picked there; the renderer calls `exportPdf()` with no path (or just a suggested file name, which
main validates). Main also checks the sender. Checklist: #17, #20.
</details>

---

**Previous:** [26 · Secrets and Local Data](26-secrets-and-local-data.md) · **Next:** 28 · Dialogs and Menus · [↑ Track index](../README.md)

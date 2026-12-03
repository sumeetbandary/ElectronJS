# The Electron Threat Model

`Phase 3 · Chapter 22` · `Reading time: ~24 min` · Prereqs: [14 · Context Isolation and contextBridge](14-context-isolation-and-contextbridge.md), [18 · Designing IPC as an API](18-designing-ipc-as-an-api.md), [21 · Web Security Basics](21-web-security-basics.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** in a browser, XSS lets an attacker act as the user **on one website**; in an
Electron app, the same XSS reaches whatever the page can reach, which with old settings meant
running any program on the user's computer, and with modern settings means exactly the functions
your preload exposes, so those functions are your real attack surface.

**After this chapter, you can:** explain why the same bug is worse in Electron · list the ways
untrusted content gets into an Electron app · say what an attacker gets from each
misconfiguration · run through the layers that stop an attacker, from the page to the operating
system

---

## 1. What is a threat model?

**A threat model is a clear answer to four questions: what are we protecting, who might attack
it, how could they get in, and what stops them?**

> **Picture:** securing a house. What's valuable (the safe, the family)? Who might come (a
> burglar, a curious neighbour)? How would they get in (a window, the back door, a copied key)?
> What stops them (locks, an alarm, a dog)? You don't buy locks before you know where the doors
> are.

For an Electron app:

| Question | Answer |
|---|---|
| What are we protecting? | The user's computer: files, other apps' data, saved passwords and tokens, the ability to run programs; plus the app's own data and accounts |
| Who attacks? | Anyone who can get content in front of the app: another user, a malicious file, a compromised website or server, a network attacker |
| How do they get in? | Untrusted content running as script in a renderer (XSS), or a page navigating somewhere it shouldn't (section 3) |
| What stops them? | The layers in section 5 |

## 2. Why XSS is worse in Electron

In a browser, a page lives in the sandbox (chapters 01 and 04). An XSS attacker gets that
**one site**: they can act as the user there, read what that site shows. Bad, but contained.

In Electron, the page sits next to **main**, which has Node and the whole computer. What the
attacker gets depends entirely on how wide the path from the page to main is.

Here is one XSS payload, the same `innerHTML` bug from chapter 21, with a note that tries three
things:

```js
// board.js — the same innerHTML bug as chapter 21; the note now carries a real attack
const note = `<img src="x" onerror="
  try {
    const out = require('child_process').execSync('whoami').toString().trim();
    console.log('ATTACK 1: ran a program on the computer as user:', out.length > 0);
  } catch (e) { console.log('attack 1 failed:', e.message); }
  try {
    console.log('ATTACK 2: called exposed runCommand:', window.api.runCommand('echo pwned'));
  } catch (e) { console.log('attack 2 failed:', e.message); }
  try {
    window.api.saveOrder({ item: 'free pizza', qty: 50 }).then((r) => console.log('ATTACK 3: saveOrder answered:', JSON.stringify(r)));
  } catch (e) { console.log('attack 3 failed:', e.message); }
">`;
const li = document.createElement("li");
li.innerHTML = note;
document.getElementById("notes").appendChild(li);
```

Three windows load it, each with different `webPreferences`:

```js
// main.js
const { app, BrowserWindow, ipcMain } = require("electron");
const { execSync } = require("node:child_process");
const path = require("node:path");

ipcMain.on("run-command", (event, cmd) => { event.returnValue = execSync(cmd).toString().trim(); });
ipcMain.handle("orders:save", (_e, order) => {
  if (!Number.isInteger(order?.qty) || order.qty < 1 || order.qty > 5) return { ok: false, code: "INVALID" };
  return { ok: true };
});

const setups = {
  "old defaults": { nodeIntegration: true, contextIsolation: false, sandbox: false, preload: path.join(__dirname, "preload-bad.js") },
  "secure defaults, dangerous API": { preload: path.join(__dirname, "preload-bad.js") },
  "secure defaults, narrow API": { preload: path.join(__dirname, "preload-good.js") },
};

app.whenReady().then(async () => {
  for (const [name, webPreferences] of Object.entries(setups)) {
    const win = new BrowserWindow({ show: false, webPreferences });
    win.webContents.on("console-message", (e) => { if (!e.message.includes("Security Warning")) console.log(`[${name}]`, e.message); });
    await win.loadFile(path.join(__dirname, "index.html"));
    await new Promise((r) => setTimeout(r, 400));
  }
  app.quit();
});
```

```js
// preload-bad.js — exposes a command runner (never do this)
const { contextBridge, ipcRenderer } = require("electron");
const api = {
  runCommand: (cmd) => ipcRenderer.sendSync("run-command", cmd),
  saveOrder: (order) => ipcRenderer.invoke("orders:save", order),
};
if (process.contextIsolated) contextBridge.exposeInMainWorld("api", api); else window.api = api;
```

```js
// preload-good.js — exposes one narrow action
const { contextBridge, ipcRenderer } = require("electron");
contextBridge.exposeInMainWorld("api", {
  saveOrder: (order) => ipcRenderer.invoke("orders:save", order),
});
```

(`index.html` is chapter 21's board page without a CSP, loading `board.js`.)

```
[old defaults] ATTACK 1: ran a program on the computer as user: true
[old defaults] ATTACK 2: called exposed runCommand: pwned
[old defaults] ATTACK 3: saveOrder answered: {"ok":false,"code":"INVALID"}
[secure defaults, dangerous API] attack 1 failed: require is not defined
[secure defaults, dangerous API] ATTACK 2: called exposed runCommand: pwned
[secure defaults, dangerous API] ATTACK 3: saveOrder answered: {"ok":false,"code":"INVALID"}
[secure defaults, narrow API] attack 1 failed: require is not defined
[secure defaults, narrow API] attack 2 failed: window.api.runCommand is not a function
[secure defaults, narrow API] ATTACK 3: saveOrder answered: {"ok":false,"code":"INVALID"}
```

What each setup gave the attacker:

1. **Old defaults** (`nodeIntegration: true`, `contextIsolation: false`, `sandbox: false`): the
   page has `require`. The note **ran a program** (`whoami`) on the computer. With
   `rm`, `curl … | sh` or a read of `~/.ssh`, that's the whole machine. This is what "XSS → remote
   code execution" means, and it's how several real Electron apps were attacked before the
   defaults changed.
2. **Secure defaults, dangerous API**: no `require` in the page, but the preload exposes
   `runCommand`. The attacker simply **calls it**. The defaults protected nothing, because the app
   built its own door to the shell.
3. **Secure defaults, narrow API**: no `require`, no `runCommand`. All the attacker can do is call
   `saveOrder`, and main's validation refuses 50 pizzas. That's the target state.

**Important:** with modern defaults, **your preload's API is the attack surface**. An attacker in
the page can do exactly what those functions allow, with any arguments they like. Chapter 18's
rules (narrow channels, validation, sender checks) are security rules.

## 3. How untrusted content gets in

| Way in | Example |
|---|---|
| **Data shown in the page** | Order notes, chat messages, file names, product descriptions rendered with `innerHTML` |
| **Remote content loaded into a window** | `win.loadURL("https://…")`, an embedded help site, ads, a CDN script that gets compromised |
| **Navigation** | A link, a redirect, `window.open`, or injected `location.href = …` takes a window with your preload to an attacker's page (chapter 24) |
| **Files the user opens** | A project file, a Markdown file rendered as HTML, an SVG with a script inside |
| **Deep links and command-line arguments** | `myapp://open?file=…` with crafted values (chapter 31) |
| **Devices and other programs** | Output of `adb` or a serial device shown in the page |
| **Network attackers** | Content fetched over `http:` (not `https:`) can be changed on the way |
| **Outdated Electron** | Publicly known Chromium bugs that a malicious page can use to escape the renderer (chapter 06) |

## 4. Misconfigurations, and what each one gives away

| Setting or habit | What the attacker gets |
|---|---|
| `nodeIntegration: true` | `require` in the page: every file, every program. Total control |
| `contextIsolation: false` | Access to the preload's objects and built-ins; prototype pollution to subvert its checks (chapter 14) |
| `sandbox: false` | A preload with full Node in the renderer process; and a Chromium bug in the renderer now lands outside the sandbox |
| `webSecurity: false` | The same-origin policy switched off: the page can read any origin's data |
| Exposing `ipcRenderer`, `send(channel)`, `runCommand`, `readFile(path)` | Every handler, the shell, or the file system, by API (chapter 18) |
| No sender check in handlers | Any page with your preload (navigated, embedded) can call them |
| Loading remote content with your preload | That website gets your API |
| No navigation or new-window control | A link leads your privileged window to the attacker's page |
| `shell.openExternal(untrustedUrl)` | The operating system opens whatever the attacker chose, which can include `file:` and other protocols that run programs (chapter 24) |
| No CSP, or `'unsafe-inline'` for scripts | Injected scripts run; stolen data can be sent out |
| An old, unsupported Electron | Known Chromium vulnerabilities |

## 5. The layers, from the page to the operating system

> **Picture:** a castle. The moat, the outer wall, the gate, the inner keep, the guards at the
> treasury. An attacker who crosses the moat still faces the wall. You want several layers, so
> one mistake isn't the end.

| Layer | What it does | Chapter |
|---|---|---|
| 1. Render untrusted data as text | No injection in the first place | 21 |
| 2. CSP | Injected scripts don't run; data can't leave | 21, 23 |
| 3. Context isolation | Injected scripts can't tamper with the preload | 14, 23 |
| 4. No Node in the page, sandboxed renderer | Injected scripts can't touch the computer directly | 13, 23 |
| 5. Narrow preload API | Injected scripts can only call a few specific actions | 18 |
| 6. Validation and sender checks in main | Those actions refuse bad input and strangers | 18 |
| 7. Navigation, new-window and `openExternal` control | The window stays on your pages; links can't launch programs | 24 |
| 8. Up-to-date Electron, fuses, signed builds | Known holes are patched; the packaged app can't be repurposed | 23, 38 |

Phase 3 builds these one by one, and chapter 27 checks them all against Electron's official
checklist.

---

## 6. Common mistakes

**"We only load our own code, so XSS can't happen."** Your code displays data from users, files
and servers. That's how XSS gets in.

**Turning off isolation or the sandbox to make something work.** Each one removes a layer for
every future bug.

**Assuming secure defaults make the app secure.** They protect the page boundary; a preload that
exposes powerful functions walks around them.

**Giving remote content a preload.** A website you don't control gets your app's powers.

**Ignoring Electron upgrades.** An old Chromium is a list of published exploits.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| Each `webPreferences` default and the attack it stops | Chapter 23 |
| Controlling navigation, new windows, `openExternal`, permissions | Chapter 24 |
| A safe origin for the app's files | Chapter 25 |
| Secrets the attacker would go for | Chapter 26 |
| The whole checklist on one app | Chapter 27 |
| Deep links as a way in | Chapter 31 |
| Fuses and code signing | Chapters 23 and 38 |

## 8. Remember this

- In a browser, XSS costs one site; in Electron, it costs whatever the page can reach.
- Old defaults (Node in the page, no isolation, no sandbox) turned XSS into running programs on the user's machine.
- With modern defaults, the preload's API is the attack surface: an attacker can call every exposed function with any arguments.
- Untrusted content gets in through displayed data, remote content, navigation, files, deep links, devices and old Chromium bugs.
- Defend in layers, from rendering text safely to keeping Electron up to date.

---

## In interviews

| Question | Short answer |
|---|---|
| Why is XSS worse in Electron than in a browser? | The page can reach main's privileges through Node integration or the preload's API, so XSS can become code execution on the user's machine. |
| What does an attacker get with `nodeIntegration: true`? | `require` in the page: files, child processes, the whole computer. |
| With secure defaults, what's the remaining risk? | The functions the preload exposes and how main validates them; an attacker in the page can call them with any input. |

**Say it like this:** "The Electron threat model starts from the assumption that the renderer can
be compromised, through XSS, navigation or remote content. In a browser that costs one origin;
in Electron it costs whatever the renderer can reach. The defaults (no Node, context isolation,
sandbox) shrink that to the preload's API, so I treat each exposed function as an
attacker-callable endpoint: narrow, validated in main, sender-checked, and backed by CSP and
navigation controls as additional layers."

## Test yourself

**Quick check**

<details><summary>1. An app has <code>nodeIntegration: true</code> and an XSS bug. Can the attacker delete the user's files?</summary>

Yes. The injected script can `require("node:fs")` and do anything the user can.
</details>

<details><summary>2. An app uses all secure defaults and exposes <code>readFile(path)</code> from its preload. What can an XSS attacker read?</summary>

Any file the app can read, by calling `readFile` with whatever path they like (unless main restricts
the path).
</details>

<details><summary>3. A window with a powerful preload follows a link to <code>https://evil.example</code>. What does the evil site get?</summary>

The preload runs there too, so the site gets the exposed API, unless navigation is blocked (chapter
24) and handlers check the sender (chapter 18).
</details>

**Explain it**

<details><summary>4. Why did the "secure defaults, dangerous API" window still lose?</summary>

The defaults stop the page using Node directly, but the preload deliberately built a path to the
shell (`runCommand`). The attacker didn't need `require`; they used the door the app provided.
</details>

<details><summary>5. Why is keeping Electron up to date part of the threat model?</summary>

Old versions contain Chromium bugs that are publicly known. A malicious page can use them to escape
the renderer's sandbox, skipping every layer that relies on the page boundary.
</details>

<details><summary>6. You're reviewing a desktop app that displays Markdown files the user opens, converts them to HTML with <code>innerHTML</code>, and exposes <code>saveFile(path, content)</code> and <code>openExternal(url)</code> from its preload. Walk through how an emailed Markdown file could attack the user, and the fixes, layer by layer.</summary>

The Markdown can contain raw HTML such as `<img onerror>`, which runs as script when inserted with
`innerHTML` (XSS). The script then calls `saveFile` to write anywhere (for example into a startup
folder), and `openExternal` with a dangerous URL. Fixes: sanitise the converted HTML (DOMPurify), add
a strict CSP, replace `saveFile(path, …)` with a save dialog decided in main, restrict `openExternal`
to `https:` URLs (validated in main), and check the sender in every handler.
</details>

---

**Previous:** [21 · Web Security Basics](21-web-security-basics.md) · **Next:** [23 · Secure Defaults](23-secure-defaults.md) · [↑ Track index](../README.md)

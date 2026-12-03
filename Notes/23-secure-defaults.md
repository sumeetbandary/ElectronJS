# Secure Defaults

`Phase 3 · Chapter 23` · `Reading time: ~25 min` · Prereqs: [21 · Web Security Basics](21-web-security-basics.md), [22 · The Electron Threat Model](22-the-electron-threat-model.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** Electron's safety comes from a handful of settings: `contextIsolation`,
`sandbox` and `nodeIntegration: false` keep page code away from Node, `webSecurity` keeps the
browser's own rules on, a **Content Security Policy** stops injected scripts from running, and
**fuses** lock the packaged app so nobody can reuse it as a Node runtime. Each one stops a
specific attack; know which.

**After this chapter, you can:** name each security setting and the attack it stops · explain
why the defaults are already safe and what breaks them · set a strict CSP from main for every
page · turn the main fuses on in Forge and check them in a packaged app · spot a dangerous
`webPreferences` block in a code review

---

## 1. Layers, not one lock

Chapter 22 showed the attacker's path: get script into the page (XSS, a bad link, a compromised
dependency), then use whatever power the page has. Each setting in this chapter cuts that path
at a different point.

> **Picture:** a jewellery shop. A lock on the door (CSP: stop the burglar getting in), a glass
> case inside (context isolation and the sandbox: even inside, he can't reach the jewels), a
> counter where staff hand items over one at a time (the narrow preload API), and the safe bolted
> to the floor so nobody carries it away (fuses). Any one can fail; the shop is safe because all
> of them have to fail together.

This idea, several independent layers, is called **defence in depth**. Interviewers ask for it
by name.

| Layer | Stops |
|---|---|
| CSP | Injected script running at all |
| `contextIsolation` | Page script tampering with the preload's objects |
| `sandbox` | Renderer process touching files and the OS directly |
| `nodeIntegration: false` | `require` in page script |
| Narrow preload API + validation in main | A compromised page doing anything dangerous through IPC (chapters 18, 22) |
| `webSecurity` | Page reading other sites' data, loading insecure content |
| Fuses | Someone running your signed app as a plain Node binary or swapping its code |

## 2. The three renderer settings, and their defaults

```ts
new BrowserWindow({
  webPreferences: {
    preload: path.join(__dirname, "preload.js"),
    contextIsolation: true, // default since Electron 12
    sandbox: true,          // default since Electron 20
    nodeIntegration: false, // default since Electron 5
  },
});
```

All three are **already the defaults** in Electron 45. Writing them out is still common: it makes
the intent visible in code review, and it protects you if someone copies the block into an old
project.

**`nodeIntegration: false`.** With it `true`, page script gets `require`, so one XSS bug becomes
"run any program". Chapter 22's attack 1 ran a program with it on, and failed with
`require is not defined` with it off.

**`contextIsolation: true`.** The preload runs in its own JavaScript world, so page script can't
change the built-in objects the preload uses (`Array.prototype`, `JSON`, and so on) or reach its
variables. Chapter 14's demo showed page script hijacking the preload when isolation was off.
`contextBridge` refuses to work without it.

**`sandbox: true`.** The renderer process runs under the operating system's sandbox: it can't
open files, start programs or make most system calls itself; it has to ask the browser process.
The preload only gets a small `require` that loads `electron` and a few built-ins (chapter 13).
Even if an attacker finds a bug in Chromium itself and runs native code in the renderer, the OS
blocks it from the rest of the machine.

**Important:** these are about **where page code can reach**, not about blocking injected code.
They make a successful XSS much less harmful. The next setting tries to stop it happening.

### What turns them off

The danger isn't new projects; it's someone "fixing" a problem:

| Someone writes | Usually because | What they lose |
|---|---|---|
| `nodeIntegration: true` | "`require is not defined` in my renderer" | XSS becomes code execution |
| `contextIsolation: false` | an old tutorial used `window.myThing = …` in preload | Page can tamper with preload |
| `sandbox: false` | the preload needs `fs` | OS-level containment |

Each "fix" has a safe version: move the Node work into main and expose one narrow function
through `contextBridge` (chapters 13 and 18).

## 3. `webSecurity`: keep the browser's own rules

`webSecurity` is `true` by default. It keeps Chromium's normal web rules on, mainly the
**same-origin policy**: a page may only read responses from its own origin unless the other
server allows it with CORS (chapter 21).

A page at `http://localhost:5173` reads a JSON endpoint on another origin, `http://localhost:5174`,
which sends no CORS header:

```js
// main.js (demo)
for (const webSecurity of [true, false]) {
  const win = new BrowserWindow({ show: false, webPreferences: { webSecurity } });
  await win.loadURL("http://localhost:5173/");
  const read = await win.webContents.executeJavaScript(
    `fetch("http://localhost:5174/").then(r => r.text()).catch(e => e.name + ": " + e.message)`);
  console.log(`webSecurity: ${webSecurity} → cross-origin read:`, read);
}
```

```
webSecurity: true → cross-origin read: TypeError: Failed to fetch
webSecurity: false → cross-origin read: {"balance":1200}
```

With `webSecurity: false`, any script in your page, including injected script, can read any
site's responses. Electron also prints warnings in the DevTools console (in development builds):
`Electron Security Warning (Disabled webSecurity)` and, because turning it off also allows
mixed content, `Electron Security Warning (allowRunningInsecureContent)`.

People turn it off to "fix CORS errors" while calling their backend. The right fixes: have the
backend send the correct CORS header, or make the request from **main** (Node has no same-origin
policy) and give the renderer the result through IPC.

**Important:** never set `webSecurity: false` or `allowRunningInsecureContent: true` in
production.

## 4. A Content Security Policy, set from main

Chapter 21 taught CSP: a list of where the page may load script, styles, images and connections
from. A strict CSP stops injected inline script from running even if an XSS bug exists.

In chapter 07 the CSP was a `<meta>` tag in the HTML. That works, but it has gaps: a page without
the tag has no policy, and some directives (like `frame-ancestors`) only work as a header. The
stronger way: **add the header from main for every response**, so every page gets a policy.

```js
// main.js
const { app, session } = require("electron");

app.whenReady().then(() => {
  session.defaultSession.webRequest.onHeadersReceived((details, callback) => {
    callback({
      responseHeaders: {
        ...details.responseHeaders,
        "Content-Security-Policy": ["default-src 'self'"],
      },
    });
  });
  // ...create windows after this
});
```

What happens:

1. `session.defaultSession` is the browser profile all windows share by default (cookies, cache,
   network).
2. `webRequest.onHeadersReceived` runs for every response before the page sees it.
3. You keep the original headers (`...details.responseHeaders`) and add one more.
4. `callback` hands the changed headers back to Chromium, which enforces the policy.

The demo injects an inline script and tries a cross-origin fetch:

```
Executing inline script violates the following Content Security Policy directive 'default-src 'self''. Either the 'unsafe-inline' keyword, a hash ('sha256-KqG8JC2gsc/8am502f2BI51NnjEjvgQJvnG4ApP0yUI='), or a nonce ('nonce-...') is required to enable inline execution. Note also that 'script-src' was not explicitly set, so 'default-src' is used as a fallback. The action has been blocked.
injected inline script ran: false
Connecting to 'http://localhost:5174/' violates the following Content Security Policy directive: "default-src 'self'". Note that 'connect-src' was not explicitly set, so 'default-src' is used as a fallback. The action has been blocked.
cross-origin read: TypeError: Failed to fetch
```

The injected script never ran, and the page couldn't even connect to the other origin. Note that
the CSP blocked the fetch **even with `webSecurity: false`**; the two are independent layers.

**A realistic policy** for a packaged React app that calls one API:

```
default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self' https://api.example.com
```

- `script-src 'self'`: only script files shipped with the app; no inline script, no `eval`.
- `style-src 'unsafe-inline'`: many UI libraries inject `<style>` tags; allowing inline styles is
  a much smaller risk than allowing inline script.
- `connect-src`: the only servers `fetch` may talk to.

**Development is different.** Vite's dev server injects inline script for hot reload, so a dev
build often needs a looser policy. Apply the strict one when `app.isPackaged` is true, and keep
the loose one strictly for development.

**Important:** never put `'unsafe-eval'` or `'unsafe-inline'` in `script-src` in production;
either one cancels most of the protection.

## 5. Fuses: locking the packaged app

Your packaged app contains a full Electron binary, which is a full Node.js. If an attacker on the
machine can start your app with special flags or environment variables, they can use your
**signed, trusted** app to run their own code. Antivirus and macOS trust checks see your app's
signature and let it through.

**Fuses** are on/off switches written into the Electron binary itself when you package. They
can't be changed at run time; changing them changes the file, which breaks the code signature.

The ones that matter, as set in the Forge template's `forge.config.ts`:

```ts
new FusesPlugin({
  version: FuseVersion.V1,
  [FuseV1Options.RunAsNode]: false,
  [FuseV1Options.EnableCookieEncryption]: true,
  [FuseV1Options.EnableNodeOptionsEnvironmentVariable]: false,
  [FuseV1Options.EnableNodeCliInspectArguments]: false,
  [FuseV1Options.EnableEmbeddedAsarIntegrityValidation]: true,
  [FuseV1Options.OnlyLoadAppFromAsar]: true,
}),
```

| Fuse | Attack it stops |
|---|---|
| `RunAsNode: false` | `ELECTRON_RUN_AS_NODE=1 YourApp -e "evil()"` running any script as your app |
| `EnableNodeOptionsEnvironmentVariable: false` | `NODE_OPTIONS=--require evil.js` loading code into your app |
| `EnableNodeCliInspectArguments: false` | `--inspect` opening a debugger port into your main process |
| `EnableEmbeddedAsarIntegrityValidation: true` | Editing the code inside `app.asar` after it was signed |
| `OnlyLoadAppFromAsar: true` | Dropping a plain `app/` folder next to `app.asar` to replace your code |
| `EnableCookieEncryption: true` | Cookies on disk being readable by other programs (encrypted with an OS key) |

**See `RunAsNode` work.** The development Electron binary has every fuse in its default state:

```bash
ELECTRON_RUN_AS_NODE=1 npx electron -e 'console.log("running as plain Node:", process.versions.node)'
```

```
running as plain Node: 24.23.0
```

It ran an arbitrary script as plain Node. The same command against the packaged Forge app, built
with `RunAsNode: false`, ignored the variable and just started the app normally (its own logs
appeared instead; the script never ran).

**Check a packaged app's fuses:**

```bash
npx @electron/fuses read --app out/order-board-darwin-arm64/order-board.app
```

```
Analyzing app: order-board.app
Fuse Version: v1
  RunAsNode is Disabled
  EnableCookieEncryption is Enabled
  EnableNodeOptionsEnvironmentVariable is Disabled
  EnableNodeCliInspectArguments is Disabled
  EnableEmbeddedAsarIntegrityValidation is Enabled
  OnlyLoadAppFromAsar is Enabled
  LoadBrowserProcessSpecificV8Snapshot is Disabled
  GrantFileProtocolExtraPrivileges is Enabled
  WasmTrapHandlers is Enabled
```

`GrantFileProtocolExtraPrivileges` is worth knowing: it gives `file://` pages extra powers. Once
your app loads its pages through a custom protocol instead of `file://` (chapter 25), you can turn
it off too.

**Important:** fuses protect against someone **on the user's machine** misusing your app. They
don't protect a page from XSS; the other layers do that.

## 6. Reading a `webPreferences` block in review

Put it together as a checklist you can run your eye down:

```ts
// ❌ a dangerous window
new BrowserWindow({
  webPreferences: {
    nodeIntegration: true,
    contextIsolation: false,
    sandbox: false,
    webSecurity: false,
    allowRunningInsecureContent: true,
    experimentalFeatures: true,
  },
});
```

Every line is a finding. The safe version leaves all of them out and sets only `preload`.
`experimentalFeatures` and `enableBlinkFeatures` turn on unfinished browser features that haven't
had full security review; leave them off.

---

## 7. Common mistakes

**Setting `nodeIntegration: true` to fix "require is not defined".** Move the work to main and
expose a function through the preload.

**Turning off `sandbox` because the preload needs `fs`.** Same fix: the preload asks main.

**Turning off `webSecurity` to fix CORS.** Fix CORS on the server, or fetch from main.

**A CSP with `'unsafe-inline'` or `'unsafe-eval'` in `script-src`.** It no longer stops injected
script.

**Shipping the development CSP.** Choose the policy with `app.isPackaged`.

**Leaving fuses at their defaults.** The plain Electron binary allows `ELECTRON_RUN_AS_NODE` and
`NODE_OPTIONS`; your signed app becomes a tool for running anyone's code.

**Thinking one layer is enough.** "We have context isolation, so XSS doesn't matter." It still
lets the attacker call every function your preload exposes.

---

## 8. How it all connects

| Idea | Where it goes next |
|---|---|
| Blocking navigation and new windows | Chapter 24 |
| Serving pages from a custom protocol, then turning off file privileges | Chapter 25 |
| Cookie encryption and `safeStorage` | Chapter 26 |
| Auditing an app against the whole list | Chapter 27 |
| asar and integrity checks at packaging time | Chapter 36 |
| Code signing, which fuses rely on | Chapter 38 |

## 9. Remember this

- Security is layers: CSP stops injected script; isolation, sandbox and no Node limit what it can
  reach; the narrow preload API and validation in main limit what it can do; fuses protect the
  packaged binary.
- `contextIsolation`, `sandbox` and `nodeIntegration: false` are the defaults. Never turn them off
  to fix a problem; move the work to main.
- `webSecurity: false` lets any page script read any site's data. Fix CORS properly.
- Set a strict CSP for every page from main with `session.webRequest.onHeadersReceived`; no
  `unsafe-inline` or `unsafe-eval` in `script-src`.
- Turn fuses on when packaging: `RunAsNode` off, `NODE_OPTIONS` and `--inspect` off, asar
  integrity and asar-only on. Check them with `@electron/fuses read`.

---

## In interviews

| Question | Short answer |
|---|---|
| What are the key Electron security settings? | `contextIsolation`, `sandbox`, `nodeIntegration: false` (all default), `webSecurity` on, a strict CSP, and fuses in the packaged app. |
| What does context isolation do that sandboxing doesn't? | Isolation separates JavaScript worlds, so page script can't tamper with the preload. Sandboxing limits what the whole renderer process can do at the OS level. |
| How do you set a CSP in Electron? | A `<meta>` tag works, but the header from main via `session.webRequest.onHeadersReceived` covers every page. |
| What are fuses? | Build-time switches in the Electron binary; e.g. `RunAsNode: false` stops `ELECTRON_RUN_AS_NODE` turning your signed app into a Node runtime. |
| A teammate sets `webSecurity: false` to fix CORS. What do you say? | That lets any script read any origin; fix the server's CORS headers or make the call from main. |

**Say it like this:** "I think of Electron security as layers. A strict CSP set from main stops
injected script running. If something gets through, context isolation, the sandbox and no Node
integration mean page code can't reach Node or tamper with the preload, and the preload only
exposes narrow, validated functions. `webSecurity` stays on so the same-origin policy holds, and
in the packaged app the fuses are set so nobody can reuse our signed binary as a Node runtime or
swap the asar."

## Test yourself

**Quick check**

<details><summary>1. Which three renderer settings are already safe by default in Electron 45, and what is each default?</summary>

`contextIsolation: true`, `sandbox: true`, `nodeIntegration: false`.
</details>

<details><summary>2. A page has an XSS bug but a CSP of <code>script-src 'self'</code>. Does an injected <code>&lt;script&gt;alert(1)&lt;/script&gt;</code> run?</summary>

No. Inline script isn't from `'self'` (a file shipped with the app), so the browser blocks it and
logs a CSP violation.
</details>

<details><summary>3. Which fuse stops <code>ELECTRON_RUN_AS_NODE=1</code> from working on your packaged app?</summary>

`RunAsNode`, set to `false`.
</details>

**Explain it**

<details><summary>4. Why set the CSP as a header from main instead of only a <code>&lt;meta&gt;</code> tag?</summary>

The header is added to every response, so every page gets a policy even if someone forgets the
tag, and some directives only work as a header. The meta tag only protects pages that include it.
</details>

<details><summary>5. Context isolation is on, sandbox is on, Node integration is off. Why can an XSS bug still be serious?</summary>

The attacker's script can still call everything the preload exposed, with whatever arguments it
likes. If the API includes something broad (`runCommand`, `readFile(anyPath)`), the attacker uses
that. The narrow API and validation in main are a layer of their own.
</details>

<details><summary>6. A teammate's renderer shows "require is not defined" when they write <code>require("fs").readFileSync(path)</code> to show a log file. They plan to set <code>nodeIntegration: true</code> and <code>sandbox: false</code>. Explain what they would lose and give the safe design.</summary>

They'd turn any XSS in the page into full access to the machine: script could `require`
`child_process` and run programs, and the renderer would lose OS containment. Safe design: in main,
`ipcMain.handle("logs:read", ...)` reads only the app's own log file (fixed path, no path from the
page), and the preload exposes `logs.read()` through `contextBridge`. The page calls that.
</details>

---

**Previous:** [22 · The Electron Threat Model](22-the-electron-threat-model.md) · **Next:** [24 · Navigation, New Windows and External Links](24-navigation-new-windows-and-external-links.md) · [↑ Track index](../README.md)

# Custom Protocols Instead of file://

`Phase 3 · Chapter 25` · `Reading time: ~20 min` · Prereqs: [21 · Web Security Basics](21-web-security-basics.md), [24 · Navigation, New Windows and External Links](24-navigation-new-windows-and-external-links.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** a page loaded from `file://` has no real origin and can read other files on the
disk; serving your app's files through your own scheme, like `app://bundle/index.html`, with
`protocol.handle` gives the app a proper origin, lets you decide exactly which files can be
loaded, and makes CSP and navigation checks meaningful.

**After this chapter, you can:** explain what's risky about `file://` · register a privileged
custom scheme and serve the app's files from it · stop path-traversal requests in the handler ·
load the dev server in development and the custom scheme when packaged · state the rules for
showing remote content

---

## 1. What's wrong with `file://`

`win.loadFile("index.html")` loads the page from a `file://` URL. It's how chapter 07 started,
and how many packaged apps ship. Three problems:

**1. No real origin.** Chapter 21: the browser's protection is built on origins (scheme + host +
port). Every `file://` page shares one meaningless origin:

```
file:// page origin: file://
```

So `'self'` in a CSP, the origin check in `will-navigate` (chapter 24), and cookies and storage
have nothing distinct to stick to. Your page and any other local HTML file look the same.

**2. It can read other files.** A `file://` page, in Electron's default setup, can load other
`file://` URLs. From the app's page:

```js
const x = new XMLHttpRequest();
x.open("GET", "file:///etc/hosts");
```

```
file:// page reads /etc/hosts via XHR: read 214 bytes
```

An XSS bug in a `file://` page can read files the user can read: SSH keys, browser profiles,
documents. (Electron's fuse `GrantFileProtocolExtraPrivileges`, on by default, is part of why;
chapter 23.)

**3. Anything on disk can claim to be you.** A downloaded HTML file opened in a window of your app
has the same `file://` "origin" as your own pages.

> **Picture:** a building where every office's mail is addressed just "The Building". Anyone can
> pick up anyone's letters. A custom protocol gives your app its own street address, and a
> receptionist (the handler) who only hands out what's on the list.

## 2. A custom scheme, step by step

You make up a scheme (`app`, or your app's name) and tell Electron how to answer requests for it.

```js
// main.js
const { app, BrowserWindow, protocol, net } = require("electron");
const path = require("node:path");
const { pathToFileURL } = require("node:url");

// Step 1: before the app is ready
protocol.registerSchemesAsPrivileged([
  { scheme: "app", privileges: { standard: true, secure: true, supportFetchAPI: true } },
]);

const ROOT = path.join(__dirname, "dist"); // the built renderer files

app.whenReady().then(() => {
  // Step 2: answer every app:// request
  protocol.handle("app", (request) => {
    const { pathname } = new URL(request.url);
    const filePath = path.join(ROOT, decodeURIComponent(pathname));

    // Step 3: refuse anything outside ROOT
    const rel = path.relative(ROOT, filePath);
    if (rel.startsWith("..") || path.isAbsolute(rel)) {
      return new Response("Forbidden", { status: 403 });
    }

    return net.fetch(pathToFileURL(filePath).toString())
      .catch(() => new Response("Not found", { status: 404 }));
  });

  const win = new BrowserWindow();
  win.loadURL("app://bundle/index.html");
});
```

What happens:

1. **`registerSchemesAsPrivileged`** must run before `ready`. It tells Chromium how to treat the
   new scheme:
   - `standard: true`: parse it like `https` (host, path, relative URLs, a real origin). Without it,
     relative links like `./main.js` break.
   - `secure: true`: treat it like `https` (secure context, so APIs that need HTTPS work).
   - `supportFetchAPI: true`: page code can `fetch()` from it.
2. **`protocol.handle("app", handler)`** runs your handler for each request. It receives a
   standard `Request` and returns a `Response` (or a promise of one), the same objects as `fetch`.
3. The handler turns the URL path into a file path inside `ROOT`, checks it, and uses `net.fetch`
   on a `file://` URL to stream the file back. **Main** reads the file; the page never gets
   `file://` access.
4. `bundle` in `app://bundle/` is just a host name, so the origin is fixed and recognisable.

Running it:

```
app:// page origin: app://bundle
app:// page title: Orders
fetch file:///etc/hosts: TypeError: Failed to fetch
```

The page has a real origin, and it can no longer read local files directly.

## 3. Path traversal: the handler is a gate

The handler decides which files the page may load, so it must not be tricked into reading outside
`ROOT`. The classic trick is `..` ("go up a folder").

Three attempts, with the guard and without it:

```
// with the check
fetch app://bundle/../secret.txt: 404 Not Found
fetch app://bundle/%2e%2e/secret.txt: 404 Not Found
fetch app://bundle/..%2fsecret.txt: 403 Forbidden

// without the check
fetch app://bundle/..%2fsecret.txt: 200 OK
```

What happened:

1. `../secret.txt` and `%2e%2e/secret.txt`: the URL parser (because the scheme is `standard`)
   already resolved the `..` away, so the path became `/secret.txt` inside `ROOT`, which doesn't
   exist.
2. `..%2fsecret.txt`: `%2f` is an encoded `/`, so the URL parser sees one odd file name, not a
   folder step. Then `decodeURIComponent` turns it into `../secret.txt`, and `path.join` goes up
   out of `ROOT`. Without the check, the file outside the app folder was served.

**Important:** always resolve the final path and check it's still inside the root
(`path.relative` must not start with `..`). Don't rely on the URL parser alone; decoding happens
after it.

Same idea, `Response` with `403`: the handler is a tiny web server, and has the same bugs web
servers have.

## 4. Development vs packaged

During development the renderer comes from the Vite dev server (chapter 12), with hot reload. In
the packaged app, use your scheme:

```js
if (!app.isPackaged) {
  win.loadURL("http://localhost:5173/");
} else {
  win.loadURL("app://bundle/index.html");
}
```

(Forge's Vite template gives you `MAIN_WINDOW_VITE_DEV_SERVER_URL` for the first branch; keep its
check and swap only the packaged branch.)

What changes once you use the scheme:

- **CSP** `'self'` now means `app://bundle`, a real origin. Your `default-src 'self'` policy from
  chapter 23 means something.
- **Navigation checks** compare against `app://bundle` (chapter 24's `APP_ORIGIN`).
- **Sender checks** in IPC (chapter 18) compare `senderFrame.url` against `app://bundle/`.
- **Storage** (`localStorage`, IndexedDB) belongs to `app://bundle`. Moving an existing app from
  `file://` to a scheme gives it an empty storage area; migrate data if users have some.
- **The `GrantFileProtocolExtraPrivileges` fuse** can now be turned off, since you no longer load
  pages from `file://`.

**Single-page apps:** if React Router asks for `app://bundle/orders/42`, there's no such file.
Make the handler fall back to `index.html` for paths without a file extension, the same as a web
server does for an SPA.

## 5. Rules for remote content

Sometimes a window must show a real website (a help centre, a payment page, a map). Treat it as
**untrusted**:

| Rule | Why |
|---|---|
| No preload, or a separate one with nothing sensitive | The site must not reach your IPC API |
| Its own `session` (`partition: "remote"`) | Keeps its cookies and storage away from your app's |
| Sandbox on, Node off (the defaults) | Same as any renderer |
| HTTPS only | So nobody on the network can change it in transit |
| Navigation and window rules (chapter 24) | Keep it from wandering into other sites |
| Never `loadURL` a URL that came from user input or the network unchecked | It could be `file:`, `javascript:` or an attacker's page |

Better still, open it in the system browser with `shell.openExternal` (after the checks in chapter
24). The browser is built for untrusted sites; your app window isn't.

**Important:** never load remote content into a window that has your app's preload. One XSS on
that site, or one compromised CDN script, and the attacker has your whole API.

---

## 6. Common mistakes

**Shipping with `loadFile` and never revisiting it.** Every page shares `file://`, and an XSS can
read local files.

**Calling `protocol.handle` without `registerSchemesAsPrivileged`.** Relative URLs, `fetch` and
secure-context APIs break, and people "fix" it with `file://` again.

**Registering privileges after `ready`.** It must happen before the app is ready.

**No path check in the handler.** An encoded `..%2f` escapes the app folder.

**Serving the whole project folder.** Point `ROOT` at the built renderer output only, never at a
folder that contains main's code, `.env` files or the user's data.

**Loading remote sites in a window with your preload.** Give remote content no preload and its own
session.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| The full security checklist, including "use a custom protocol" | Chapter 27 |
| Reading the user's own files safely, from main | Chapter 30 |
| Deep links: a scheme the OS sends **to** your app (different from this one) | Chapter 31 |
| What's inside `app.asar`, where `ROOT` really lives | Chapter 36 |

## 8. Remember this

- `file://` pages share one meaningless origin and can read other local files.
- Register a scheme with `registerSchemesAsPrivileged` (`standard`, `secure`, `supportFetchAPI`)
  before `ready`, then answer it with `protocol.handle`.
- The handler is a tiny web server: resolve the path, check it's inside the root, return `403`
  otherwise, `404` for missing files.
- Load the dev server in development and `app://…` when packaged; CSP, navigation and sender
  checks then compare against a real origin.
- Remote content gets no preload, its own session, HTTPS only, or better, the system browser.

---

## In interviews

| Question | Short answer |
|---|---|
| Why avoid `file://` for your app's pages? | No real origin (so CSP and origin checks are weak), and a `file://` page can read other local files if it's compromised. |
| What do you use instead? | A custom scheme: `protocol.registerSchemesAsPrivileged` before ready, then `protocol.handle` serving only files from the app's folder. |
| What must the protocol handler check? | That the resolved path stays inside the app's folder (path traversal), and return 403/404 otherwise. |
| How do you show a third-party website safely? | No preload, separate session partition, sandbox, HTTPS, navigation rules; or open it in the system browser. |

**Say it like this:** "In the packaged app I don't load pages from `file://`, because every file
shares one origin and a compromised page can read local files. I register an `app://` scheme as
standard and secure, serve the built renderer through `protocol.handle`, and check every resolved
path stays inside the bundle folder. That gives the app a real origin, so the CSP, the navigation
guard and the IPC sender check all compare against something meaningful."

## Test yourself

**Quick check**

<details><summary>1. When must <code>protocol.registerSchemesAsPrivileged</code> be called?</summary>

Before the app's `ready` event.
</details>

<details><summary>2. What does <code>location.origin</code> return for a page loaded with <code>loadFile</code>?</summary>

`file://`, the same for every local file.
</details>

<details><summary>3. What does the handler from section 2 return for a path that resolves outside <code>ROOT</code>?</summary>

`new Response("Forbidden", { status: 403 })`.
</details>

**Explain it**

<details><summary>4. Why did <code>app://bundle/../secret.txt</code> fail even without the check, while <code>app://bundle/..%2fsecret.txt</code> succeeded?</summary>

Because the scheme is `standard`, the URL parser resolves a plain `..` segment before the handler
sees the URL, leaving `/secret.txt` inside the root. `..%2f` isn't a segment to the parser (the
slash is encoded), so it reaches the handler intact; `decodeURIComponent` then turns it into
`../`, and `path.join` steps out of the root.
</details>

<details><summary>5. Your app moves from <code>file://</code> to <code>app://bundle</code>. What else in the app should change to benefit?</summary>

The CSP's `'self'` now means `app://bundle`; the `will-navigate` origin check and the IPC sender
check should compare against `app://bundle`; the `GrantFileProtocolExtraPrivileges` fuse can be
turned off; and saved `localStorage` data needs migrating, because storage is per origin.
</details>

<details><summary>6. A product manager wants your desktop app to show the company's online help centre inside a panel of the main window, "so users don't leave the app". The main window has your preload with order and payment functions. How do you build it safely?</summary>

Don't load it in the main window or any webContents with that preload. Use a separate
`WebContentsView` (or window) with no preload, its own session partition, sandbox on, HTTPS URL
only, and navigation limited to the help centre's origin (`will-navigate`,
`setWindowOpenHandler` sending other links to the system browser after checks). If the help
centre is compromised, it can't reach the order and payment API. Simpler still: open it in the
user's browser.
</details>

---

**Previous:** [24 · Navigation, New Windows and External Links](24-navigation-new-windows-and-external-links.md) · **Next:** [26 · Secrets and Local Data](26-secrets-and-local-data.md) · [↑ Track index](../README.md)

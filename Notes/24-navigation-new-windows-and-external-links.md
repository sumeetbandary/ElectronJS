# Navigation, New Windows and External Links

`Phase 3 · Chapter 24` · `Reading time: ~20 min` · Prereqs: [22 · The Electron Threat Model](22-the-electron-threat-model.md), [23 · Secure Defaults](23-secure-defaults.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** a window should only ever show **your** app. Block navigation away from it with
`will-navigate`, decide what `window.open` and `target="_blank"` links do with
`setWindowOpenHandler`, open real web links in the user's browser with `shell.openExternal`
**only after checking the URL**, and refuse camera, microphone and location requests you didn't
plan for.

**After this chapter, you can:** stop a window from being navigated to another site · control
new windows from one place · open external links safely · explain why `shell.openExternal` with an
unchecked URL can run programs · deny unexpected permission requests

---

## 1. Why a window must stay on your app

Your window is trusted: it has your preload, your IPC channels, and it looks like your app. If
something makes it load a different site, that site gets all of that.

> **Picture:** a bank teller's window. Customers can only talk to the teller through it. If
> someone could swap the teller for a stranger in the same uniform, customers would hand over
> their money happily. Your window's "uniform" is your app's look and your preload's API.

How a window ends up somewhere else:

- An XSS payload runs `location.href = "https://evil.example.net/login"`, a page that looks
  like your login screen.
- A link in user content (a comment, a chat message, an imported document) is clicked.
- `window.open(...)` or a `target="_blank"` link creates a **new Electron window**, with no
  address bar, so the user can't see where it went.

By default, `window.open` really does create a new Electron window:

```
new window created, loading: https://evil.example.net/login
windows open: 2
```

The user sees what looks like a second window of your app.

## 2. Handle it for every page, in one place

Windows, `<webview>`s and child windows all have a `webContents`. The `web-contents-created`
event fires for **each** of them, including ones you didn't create yourself, so it's the right
place to add rules once:

```js
// main.js
const { app, shell } = require("electron");

const APP_ORIGIN = "http://localhost:5173"; // in a packaged app: your custom protocol (chapter 25)

app.on("web-contents-created", (_event, contents) => {
  contents.on("will-navigate", (event, url) => {
    if (new URL(url).origin !== APP_ORIGIN) {
      event.preventDefault();
      console.log("blocked navigation to", url);
    }
  });

  contents.setWindowOpenHandler(({ url }) => {
    if (isSafeExternal(url)) {
      shell.openExternal(url);
      console.log("opened in system browser:", url);
    } else {
      console.log("refused to open:", url);
    }
    return { action: "deny" };
  });
});
```

### `will-navigate`

Fires when the page itself starts going somewhere else: a link click, a form submit,
`location.href = ...`. Calling `event.preventDefault()` cancels it.

The XSS payload from section 1:

```js
location.href = "https://evil.example.net/phish";
```

```
blocked navigation to https://evil.example.net/phish
still on: http://localhost:5173/
```

**Important:** compare the **origin** (scheme + host + port) with `new URL(url).origin`, never with
`url.startsWith("http://localhost:5173")`. That string check accepts
`http://localhost:5173.evil.net/`, which is a completely different host.

A single-page app (React Router) changes the URL with the History API, which doesn't fire
`will-navigate` and stays on your origin anyway; this guard doesn't get in its way.

### `setWindowOpenHandler`

Called whenever the page asks for a new window: `window.open(url)`, a `target="_blank"` link,
a middle-click. It returns what should happen:

- `{ action: "deny" }`: no Electron window is created.
- `{ action: "allow", overrideBrowserWindowOptions: {...} }`: create one, with options **you**
  choose (so the page can't ask for `nodeIntegration`).

Most apps never need the page to open its own windows. Deny everything, and if the URL is a
web link you're happy for the user to visit, hand it to their real browser:

```js
window.open("https://example.com/help");
window.open("https://evil.example.net");
```

```
opened in system browser: https://example.com/help
refused to open: https://evil.example.net/
windows open: 1
```

If your app does need a second window of its own (a "Preferences" window), create it from main
in response to an IPC message, not from `window.open` in the page.

## 3. `shell.openExternal`: powerful, so check the URL

`shell.openExternal(url)` asks the operating system to open a URL with whatever program is
registered for it. For `https:` that's the browser. But the OS supports many schemes:

| URL | What the OS does |
|---|---|
| `https://example.com` | Opens the browser |
| `mailto:a@b.com` | Opens the mail app |
| `file:///Applications/Calculator.app` | **Launches the program** (macOS) |
| `smb://server/share/file.exe` | Can mount a network share and open a file from it (Windows) |
| Some app's custom scheme | Runs that app with arguments the attacker chose |

So `shell.openExternal(urlFromThePage)` is "let the page start programs". Real Electron
vulnerabilities have been exactly this: a link in a chat message, passed straight to
`openExternal`.

**Check it with an allow-list:**

```js
function isSafeExternal(url) {
  try {
    const u = new URL(url);
    return u.protocol === "https:" && ["example.com", "docs.example.com"].includes(u.hostname);
  } catch {
    return false; // not a valid URL at all
  }
}
```

What happens:

1. `new URL(url)` parses the URL; anything unparseable throws and is refused.
2. Only `https:` passes; `file:`, `smb:`, `javascript:` and custom schemes are refused.
3. Only hosts you listed pass. If your app shows links to anywhere (a chat app), allow any host
   but still require `https:` (and maybe `http:`), and never `file:` or custom schemes.

**Important:** allow-list what's permitted; don't block-list what's dangerous. You'll never list
every dangerous scheme.

## 4. Permission requests

Web pages can ask for the camera, microphone, location, notifications, screen capture and more. In
Chrome, the user sees a prompt. In Electron, **by default every request is granted**, silently.

Decide them in main with `setPermissionRequestHandler`:

```js
const { session } = require("electron");

app.whenReady().then(() => {
  session.defaultSession.setPermissionRequestHandler((webContents, permission, callback) => {
    const allowed = ["notifications"]; // whatever your app really needs
    const fromOurApp = new URL(webContents.getURL()).origin === APP_ORIGIN;
    callback(fromOurApp && allowed.includes(permission));
  });
});
```

With a handler that denies everything, the page sees ordinary browser refusals:

```
permission asked: media → denied
camera: NotAllowedError: Permission denied
permission asked: geolocation → denied
location: geo error code 1: User denied Geolocation
```

`media` is camera and microphone together; `details.mediaTypes` (the handler's fourth argument)
says which. There's also `setPermissionCheckHandler`, for the quick "do I already have it?"
checks some APIs make before asking; give it the same rules.

## 5. Other ways content gets in

- **`<webview>` tags** embed another page with its own process. They're off unless you set
  `webviewTag: true`. Leave them off; use `WebContentsView` from main if you must show
  third-party content (chapter 10). If you do enable them, check their settings in
  `will-attach-webview` and strip any preload or `nodeIntegration` the page asked for.
- **`will-redirect`** fires when a server redirect takes the page elsewhere; the same origin
  check applies if you load remote content.
- **Remote content in general:** if a window must show a website you don't control, give it **no
  preload**, its own `session`, and the sandbox. It's a browser tab, not part of your app.

---

## 6. Common mistakes

**No `will-navigate` guard.** Any XSS or stray link can replace your app with a fake one.

**Leaving `window.open` at its default.** Pages create Electron windows with no address bar.

**`shell.openExternal(url)` on a URL from the page, unchecked.** It can launch programs.

**Checking URLs with `startsWith` or `includes`.** `https://example.com.evil.net` passes. Parse
with `new URL` and compare `protocol`, `hostname` or `origin`.

**No permission handler.** Every camera, microphone and location request is granted silently.

**Opening a second app window with `window.open`.** Create app windows from main, with options
you control.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| A real app origin to compare against: a custom protocol | Chapter 25 |
| The full checklist these rules belong to | Chapter 27 |
| Deep links: URLs coming **into** your app from outside | Chapter 31 |
| Device permission handlers for Serial, USB and HID | Chapter 34 |
| Sending the user to the system browser to log in | Chapter 48 |

## 8. Remember this

- A window must only show your app. Add rules for every `webContents` in `web-contents-created`.
- `will-navigate` + `preventDefault()` blocks navigation to another origin.
- `setWindowOpenHandler` returns `{ action: "deny" }` for everything you don't need; app windows
  are created from main.
- `shell.openExternal` can launch programs. Only call it after parsing the URL and allow-listing
  `https:` and known hosts.
- Electron grants permissions by default; set `setPermissionRequestHandler` and allow only what
  you need.

---

## In interviews

| Question | Short answer |
|---|---|
| How do you stop a window navigating to another site? | `will-navigate` on every `webContents` (via `web-contents-created`), compare the origin, `preventDefault()` if it's not yours. |
| What happens with `window.open` in Electron by default? | A new Electron window opens. Control it with `setWindowOpenHandler`, usually returning `deny` and opening safe links in the system browser. |
| Why is `shell.openExternal` dangerous? | The OS opens any scheme, including `file:` and custom ones, which can launch programs. Validate with an allow-list first. |
| How are camera and location permissions handled? | Granted by default; set `session.setPermissionRequestHandler` and allow only what the app needs. |

**Say it like this:** "A window should only ever show our own app. I register rules once in
`web-contents-created`: `will-navigate` blocks anything off our origin, `setWindowOpenHandler`
denies new windows and hands safe links to the system browser, and before any `openExternal` I
parse the URL and allow only `https` to known hosts, because the OS will happily launch a program
for a `file:` URL. And since Electron grants permissions by default, a permission handler allows
only what we actually use."

## Test yourself

**Quick check**

<details><summary>1. Which event lets you cancel a page navigating to another URL?</summary>

`will-navigate` on the `webContents`, with `event.preventDefault()`.
</details>

<details><summary>2. What does <code>setWindowOpenHandler</code> return to stop a window being created?</summary>

`{ action: "deny" }`.
</details>

<details><summary>3. Your app has no permission handler. A page calls <code>getUserMedia({ video: true })</code>. What happens?</summary>

It's granted: Electron allows permission requests by default, with no prompt.
</details>

**Explain it**

<details><summary>4. Why is <code>url.startsWith("https://example.com")</code> a bad check before <code>openExternal</code>?</summary>

`https://example.com.evil.net/` and `https://example.com@evil.net/` both start with that string
but go to a different host. Parse with `new URL(url)` and compare `protocol` and `hostname` exactly.
</details>

<details><summary>5. Why use <code>web-contents-created</code> instead of adding the handlers to the window you create?</summary>

It fires for every `webContents`, including windows and frames you didn't create directly (child
windows, webviews), so the rules can't be forgotten on one of them.
</details>

<details><summary>6. You're building a team chat app in Electron. Messages can contain links. A security report says: "a message containing <code>file:///System/Applications/Calculator.app</code>, when clicked, starts Calculator." Explain the bug and fix it.</summary>

The link probably opens a new window or is passed to the main process, and main calls
`shell.openExternal` on the raw URL; the OS launches the program the `file:` URL points to. Fix: in
`setWindowOpenHandler` (and any IPC that opens links), parse with `new URL`, allow only `https:`
(and `http:` if needed), return `{ action: "deny" }`, and call `openExternal` only for URLs that
pass. Also block `will-navigate` off the app's origin so clicking a link in the window itself
can't navigate away.
</details>

---

**Previous:** [23 · Secure Defaults](23-secure-defaults.md) · **Next:** [25 · Custom Protocols Instead of file://](25-custom-protocols-instead-of-file.md) · [↑ Track index](../README.md)

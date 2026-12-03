# Web Security Basics

`Phase 3 · Chapter 21` · `Reading time: ~24 min` · Prereqs: [03 · How a Web Page Works](03-how-a-web-page-works.md), [14 · Context Isolation and contextBridge](14-context-isolation-and-contextbridge.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** anything you didn't write yourself (user input, files, server data, websites)
is **untrusted content**; if a page puts it into HTML as code, an attacker's script runs in your
page (**cross-site scripting, XSS**); browsers limit what a page can reach by its **origin**, and
a **Content Security Policy** (CSP) tells the browser which scripts and connections to allow at
all.

**After this chapter, you can:** recognise untrusted content in an app · explain XSS step by step
and prevent it · explain what an origin is and what the same-origin policy and CORS do · write
and read a Content Security Policy

---

> This is the web knowledge Phase 3 rests on. Chapter 22 then shows why each of these matters
> far more in Electron than in a browser.

## 1. Untrusted content

**Untrusted content is any data your own code didn't produce**, because someone else may have
chosen it on purpose.

| Source | Example in an order app |
|---|---|
| What users type | A customer's order note, a product name |
| Files the user opens | An imported CSV, a PDF, a project file someone emailed them |
| Data from servers | API responses, even from your own backend (it stores what other users typed) |
| Websites | A help page, an embedded map, an ad |
| Devices and other programs | Output of a command-line tool, a barcode scanner's text |

> **Picture:** a restaurant that prints customers' special requests straight onto the
> kitchen's instruction sheet. Most write "no onions". One writes "and give the cashier's keys
> to table 9". If the kitchen follows whatever is printed, that customer controls the kitchen.
> The fix: print customers' words in a box marked "customer note", never as instructions.

## 2. XSS, step by step

**Cross-site scripting (XSS) is when untrusted content ends up running as JavaScript in your
page.** The most common way: putting text into the page with `innerHTML`.

An order board shows customer notes. One customer wrote something sneaky:

```js
// board.js — shows customer notes on the order board
const notes = [
  "Extra cheese please",
  '<img src="nothing.png" onerror="console.log(\'attacker code is running! it can read:\', document.title)">',
];

const list = document.getElementById("notes");
for (const note of notes) {
  const li = document.createElement("li");
  li.innerHTML = note;
  list.appendChild(li);
}
console.log("board rendered", notes.length, "notes");
```

```html
<!-- nocsp.html -->
<!doctype html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Order Board</title>
  </head>
  <body>
    <ul id="notes"></ul>
    <script src="board.js"></script>
  </body>
</html>
```

DevTools:

```
board rendered 2 notes
attacker code is running! it can read: Order Board
```

What happens:

1. `li.innerHTML = note` tells the browser: "treat this text as **HTML**".
2. The second note is HTML: an `<img>` tag with a missing picture and an `onerror` attribute.
3. The picture fails to load, so the browser runs the `onerror` attribute **as JavaScript**.
4. The attacker's code runs inside your page, with everything your page has: its DOM, its data,
   and every API the preload exposed (chapter 22 shows why that last one is the disaster).

Here it only logs. A real attacker would read data, send it to their server, or call your
preload's functions.

**The fix: treat text as text.** `textContent` puts the note in as plain characters, never as
HTML:

```js
// board-safe.js — the same, with textContent
li.textContent = note;
```

```
safe board rendered; second note shows as text: <img src="nothing.pn…
```

The note appears on screen literally, angle brackets and all. Nothing runs.

| Puts untrusted text in as code (dangerous) | Safe |
|---|---|
| `element.innerHTML = text` | `element.textContent = text` |
| `element.outerHTML`, `insertAdjacentHTML`, `document.write` | `document.createElement` + `textContent` |
| React's `dangerouslySetInnerHTML={{ __html: text }}` | Plain JSX `{text}`: React escapes it for you |
| `link.href = url` where `url` could be `javascript:…` | Check that links start with `https:` |
| `eval(text)`, `new Function(text)`, `setTimeout("code")` | Never turn strings into code |

If you truly must render user-supplied HTML (a rich-text note), clean it first with a
well-maintained sanitiser such as DOMPurify, which strips scripts and event attributes.

**Important:** React protects you by default: `{note}` in JSX is always text. XSS in React apps
comes from the escape hatches: `dangerouslySetInnerHTML` and direct DOM access. (React 19 also
refuses `javascript:` URLs in `href`; code that sets links through the DOM gets no such help.)

## 3. Origins and the same-origin policy

An **origin** is where a page comes from: **scheme + host + port** together.

| URL | Scheme | Host | Port | Origin |
|---|---|---|---|---|
| `https://shop.example/menu` | `https` | `shop.example` | 443 (default) | `https://shop.example` |
| `https://shop.example:8443/` | `https` | `shop.example` | 8443 | different from the line above |
| `http://shop.example/` | `http` | `shop.example` | 80 | different: other scheme |
| `https://api.shop.example/` | `https` | `api.shop.example` | 443 | different: other host |
| `http://localhost:5173/` | `http` | `localhost` | 5173 | the Vite dev server (chapter 12) |

The **same-origin policy** is the browser's basic rule: **a page may freely read data from its
own origin, but not from other origins**, unless they say it's allowed.

Here's a page from `http://localhost:5173` fetching from three places:

```js
fetch("http://localhost:5173/board.js");  // same origin
fetch("http://localhost:5174/balance");   // other origin, which says nothing
fetch("http://localhost:5175/menu");      // other origin, which allows 5173
```

```
read 200
Access to fetch at 'http://localhost:5174/balance' from origin 'http://localhost:5173' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
TypeError: Failed to fetch
read 200
```

What happens:

1. Same origin: allowed.
2. Port 5174 is another origin and sends no permission: the browser **refuses to let the page
   read the answer**.
3. Port 5175 replies with the header `Access-Control-Allow-Origin: http://localhost:5173`, which
   says "that origin may read me". This permission system is **CORS** (cross-origin resource
   sharing).

Why it matters: without it, any website you visit could read your bank's pages using your
logged-in cookies. The origin is the browser's idea of "who is this page". Electron uses it too:
chapter 18 checked the sender's URL, chapter 25 gives your app its own origin.

## 4. Content Security Policy: a list of what's allowed

**A Content Security Policy (CSP) is a rule list you give the browser: "this page may only load
scripts, styles, images and connections from these places."** Anything else is blocked, even if
an attacker manages to inject it.

You've already seen one (chapter 07):

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'" />
```

Add it to the vulnerable board (`csp.html` = `nocsp.html` + this line), keeping `innerHTML`:

```
Executing inline event handler violates the following Content Security Policy directive 'default-src 'self''. Either the 'unsafe-inline' keyword, a hash ('sha256-...'), or a nonce ('nonce-...') is required to enable inline execution. Note that hashes do not apply to event handlers, style attributes and javascript: navigations unless the 'unsafe-hashes' keyword is present. Note also that 'script-src' was not explicitly set, so 'default-src' is used as a fallback. The action has been blocked.
board rendered 2 notes
```

The `<img onerror>` was injected, but its JavaScript **didn't run**: the policy only allows
scripts from the page's own files, and an `onerror="…"` attribute is an **inline** script. The
bug (`innerHTML`) is still there; the CSP stopped it from becoming an attack.

The same policy also blocks connections to other origins:

```
Connecting to 'http://localhost:5174/balance' violates the following Content Security Policy directive: "default-src 'self'". Note that 'connect-src' was not explicitly set, so 'default-src' is used as a fallback. The action has been blocked.
```

So an injected script couldn't send stolen data to an attacker's server either.

The parts of a policy:

| Directive | Controls | Example |
|---|---|---|
| `default-src` | Everything not listed separately | `'self'` |
| `script-src` | Where scripts may come from | `'self'` |
| `style-src` | Stylesheets and inline styles | `'self' 'unsafe-inline'` |
| `img-src` | Images | `'self' data: https://images.shop.example` |
| `connect-src` | `fetch`, WebSockets | `'self' https://api.shop.example` |
| `object-src` | Plugins (`<object>`, `<embed>`) | `'none'` |

| Value | Means |
|---|---|
| `'self'` | The page's own origin |
| `'none'` | Nothing at all |
| `https://api.shop.example` | That origin |
| `'unsafe-inline'` | Allow inline code (`<script>…</script>`, `onclick="…"`): **defeats XSS protection for scripts** |
| `'unsafe-eval'` | Allow `eval` and `new Function`: avoid |

**Important:** a CSP is a **second line of defence**. Fix the `innerHTML` bug too. And never
allow `'unsafe-inline'` or `'unsafe-eval'` for **scripts**: that undoes the point. (Allowing
inline **styles** in development, as chapter 12 did, is a much smaller risk.)

A CSP can be set with the `<meta>` tag, or as an HTTP response header
(`Content-Security-Policy: …`) from the server, or, in Electron, from main for every response
(chapter 23).

## 5. Defence in layers

No single fix is enough. Each layer catches what the one before missed:

| Layer | Stops |
|---|---|
| Treat untrusted data as text (`textContent`, JSX) | Injection happening at all |
| Sanitise when HTML is truly needed | Scripts inside rich text |
| CSP without `unsafe-inline` / `unsafe-eval` for scripts | Injected code running, and data leaving |
| Same-origin policy | Reading other origins' data |
| (Electron) isolation, sandbox, narrow IPC | An attacker's script reaching the computer (chapters 22–27) |

---

## 6. Common mistakes

**`innerHTML` with anything that contains user or server data.** Use `textContent` or JSX.

**`dangerouslySetInnerHTML` without sanitising.** The name is a warning.

**Trusting data because it comes from "our own server".** The server stores what other users
typed.

**`'unsafe-inline'` in `script-src` to silence CSP errors.** It turns the CSP off for exactly the
attack it's meant to stop. Move inline scripts into files.

**Thinking CORS protects the server.** It protects the user's data in the browser: it stops pages
reading responses. The server still receives the request.

**Removing the CSP when it gets in the way.** Relax the one directive that's needed.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| Why XSS in Electron can mean running programs on the user's machine | Chapter 22 |
| Setting a strict CSP for packaged apps, from main | Chapter 23 |
| Links and navigation to untrusted sites | Chapter 24 |
| Giving your app its own origin instead of `file://` | Chapter 25 |
| The full checklist | Chapter 27 |
| Checking the sender's origin in IPC | Chapter 18 |

## 8. Remember this

- Untrusted content = anything your code didn't produce: typed text, files, server data, websites.
- XSS = untrusted content running as script in your page; `innerHTML` and its relatives cause it, `textContent` and JSX prevent it.
- An origin is scheme + host + port; the same-origin policy stops pages reading other origins, and CORS is the opt-in.
- A CSP lists what a page may load and connect to; `default-src 'self'` blocks injected inline scripts and outgoing connections.
- Security comes in layers: fix the bug, and keep the CSP as the second line.

---

## In interviews

| Question | Short answer |
|---|---|
| What is XSS? | Untrusted input being interpreted as script in your page, typically through `innerHTML` or similar, letting an attacker run code with the page's privileges. |
| How do you prevent it? | Render untrusted data as text (`textContent`, JSX), sanitise if HTML is required, and add a CSP without `unsafe-inline` for scripts. |
| What is an origin? | Scheme + host + port; the unit the same-origin policy uses to decide what a page may read. |
| What does a CSP do? | Tells the browser which sources of scripts, styles and connections to allow, so injected code is blocked. |

**Say it like this:** "XSS is untrusted data crossing from data into code, usually via
`innerHTML`. I prevent it at the source by rendering as text, which React does by default, and
sanitising when HTML is genuinely needed. Then a CSP with `script-src 'self'` and no
`unsafe-inline` is the safety net: even if something is injected, it doesn't execute and can't
connect out. In Electron that net matters even more, because the page sits next to privileged
APIs."

## Test yourself

**Quick check**

<details><summary>1. A React component renders <code>&lt;p&gt;{order.note}&lt;/p&gt;</code> where the note is <code>&lt;script&gt;alert(1)&lt;/script&gt;</code>. Does the script run?</summary>

No. JSX inserts it as text; the user sees the tag literally.
</details>

<details><summary>2. Are <code>https://app.example</code> and <code>https://app.example:443</code> the same origin? And <code>https://app.example</code> and <code>https://www.app.example</code>?</summary>

Yes (443 is the default port for https). No (different host).
</details>

<details><summary>3. A page with <code>default-src 'self'</code> contains <code>&lt;button onclick="save()"&gt;</code>. What happens when it's clicked?</summary>

Nothing runs: the inline `onclick` handler is blocked by the CSP. Attach the listener from a script
file with `addEventListener` instead.
</details>

**Explain it**

<details><summary>4. Why does <code>textContent</code> prevent XSS while <code>innerHTML</code> doesn't?</summary>

`innerHTML` parses the string as HTML, so tags and event attributes become real elements and
scripts. `textContent` inserts it as characters only; nothing is parsed, so nothing can run.
</details>

<details><summary>5. If you've fixed every <code>innerHTML</code>, why still bother with a CSP?</summary>

Because you'll miss one someday, or a library will introduce one. The CSP blocks injected scripts
and outgoing connections even when an injection bug exists.
</details>

<details><summary>6. Your order app shows product descriptions written by restaurant owners in a rich-text editor (bold, lists, links). The page renders them with <code>dangerouslySetInnerHTML</code>. What could go wrong, and what would you put in place, in layers?</summary>

An owner (or someone who took over their account) could save a description with an event-handler
attribute or a `javascript:` link, which would run in every customer's page: XSS. Layers: sanitise
the HTML with DOMPurify before rendering (allowing only formatting tags and `https:` links), keep a
CSP with `script-src 'self'` and no `unsafe-inline`, and in Electron keep the page's exposed API
narrow so even a successful injection can do little.
</details>

---

**Previous:** [20 · MessagePorts and Utility Processes](20-messageports-and-utility-processes.md) · **Next:** [22 · The Electron Threat Model](22-the-electron-threat-model.md) · [↑ Track index](../README.md)

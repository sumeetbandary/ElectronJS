# How a Web Page Works

`Phase 0 · Chapter 03` · `Reading time: ~22 min` · Prereqs: [02 · Processes, Threads, and Sending Messages Between Them](02-processes-threads-and-sending-messages.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** a web page is HTML (what's there), CSS (how it looks) and JavaScript (what it
does); the browser turns the HTML into a live tree called the DOM, runs your JavaScript one
callback at a time, and never lets the page reach your computer.

**After this chapter, you can:** explain what HTML, CSS and JavaScript each do · explain the
DOM and change a page with JavaScript · explain events and the browser's event loop · explain
loading a page from a file vs a URL, and list what a page is never allowed to do

---

> Electron's window **is** a web page, so this chapter is the inside of every Electron window.
> The JavaScript and Frontend tracks go much deeper; here you get what Electron needs.

## 1. The three languages of a page

> **Picture:** a house. **HTML** is the structure (walls, doors, rooms). **CSS** is the
> decoration (paint, furniture). **JavaScript** is the electricity (what happens when you press
> a switch).

Here's one small page: an order board with a button that adds orders.

```html
<!-- index.html -->
<!doctype html>
<html>
  <head>
    <title>Order Board</title>
    <style>
      body { font-family: sans-serif; }
      .done { color: green; }
    </style>
  </head>
  <body>
    <h1>Orders</h1>
    <button id="add">Add order</button>
    <ul id="list"></ul>
    <script src="app.js"></script>
  </body>
</html>
```

| Part | Language | Job |
|---|---|---|
| `<h1>`, `<button>`, `<ul>` | HTML | What's on the page: a heading, a button, an empty list |
| `<style>…</style>` | CSS | How it looks: the font, a green colour for finished orders |
| `<script src="app.js">` | JavaScript | What it does: loads and runs `app.js` |

HTML is made of **elements**, written as tags: `<button id="add">Add order</button>` is a
button element with the text "Add order" and an `id` (a unique name you can find it by).

## 2. The DOM: the page as a live tree

When the browser reads HTML, it builds a **tree of objects** in memory, one object per element.
This tree is the **DOM** (Document Object Model).

```
document
└── html
    ├── head
    │   ├── title
    │   └── style
    └── body
        ├── h1
        ├── button#add
        ├── ul#list
        └── script
```

The screen shows the DOM, not the HTML file. **Change the DOM with JavaScript, and the screen
changes.** That's how every interactive page works, including every React app.

## 3. JavaScript changes the page

```js
// app.js
const button = document.getElementById("add");
const list = document.getElementById("list");
let count = 0;

button.addEventListener("click", () => {
  count++;
  const item = document.createElement("li");
  item.textContent = `Order ${count}`;
  list.appendChild(item);
  console.log("list now has", list.children.length, "items");
});

console.log("app.js ran; the button exists:", button !== null);
```

Open the page, then click the button twice. The browser's DevTools console (right-click →
Inspect → Console) shows:

```
app.js ran; the button exists: true
list now has 1 items
list now has 2 items
```

And the list in the DOM is now:

```html
<ul id="list"><li>Order 1</li><li>Order 2</li></ul>
```

What happens:

1. `document.getElementById("add")` finds the button object in the DOM.
2. `addEventListener("click", fn)` says: "when this button is clicked, run `fn`". The function
   doesn't run now; it waits.
3. The last line runs straight away and logs.
4. Each click runs `fn`: it creates a new `<li>` object, sets its text, and attaches it to the
   list. The screen shows the new item at once.

**Why is the `<script>` at the end of `<body>`?** The browser reads HTML top to bottom. If the
script ran from `<head>`, the button wouldn't exist yet:

```html
<!-- early.html -->
<html>
  <head><script src="app.js"></script></head>
  <body><button id="add">Add order</button><ul id="list"></ul></body>
</html>
```

```
Uncaught TypeError: Cannot read properties of null (reading 'addEventListener')
```

`getElementById` returned `null`, because the body hadn't been read yet. (Adding `defer` to the
script tag, `<script defer src="app.js">`, also fixes it: the script then waits until the whole
page is read.)

## 4. Events: the page reacts, it doesn't run in a loop

A page doesn't run in a big `while` loop checking "was the button clicked yet?". It registers
**event listeners** and then sits idle. The browser calls a listener when its event happens.

| Event | Fires when |
|---|---|
| `click` | An element is clicked |
| `input` | The text in a text box changes |
| `submit` | A form is submitted |
| `keydown` | A key is pressed |
| `DOMContentLoaded` | The HTML has been read and the DOM built |
| `load` | The page and its images and styles have all loaded |

## 5. The browser's event loop

The page's JavaScript runs on **one thread** (chapter 02), called the **main thread**. It runs
one thing at a time. Clicks, timers and network replies all wait in a **queue**, and the
**event loop** takes them one at a time:

> **Picture:** one cashier and a queue. The cashier serves one customer completely, then calls
> "next". Clicks, timers and network replies are customers in the queue.

```js
// loop.js
console.log("1. script starts");
setTimeout(() => console.log("3. timer callback"), 0);
document.body.addEventListener("click", () => console.log("click handled"));
console.log("2. script ends");
```

Load the page and click it:

```
1. script starts
2. script ends
3. timer callback
click handled
```

What happens:

1. The script runs from top to bottom. `setTimeout(fn, 0)` doesn't run `fn` now; it puts it in
   the queue for "as soon as possible".
2. The script finishes.
3. The loop takes the timer callback from the queue: "3. timer callback".
4. Later the user clicks; the click callback joins the queue and runs.

The same thread also **draws the screen**. While your JavaScript runs, the page can't repaint or
react to clicks:

**Important:** a long-running piece of JavaScript **freezes the page**: no clicks, no scrolling,
no animation, until it finishes. Keep each callback short. (Chapter 11 shows the same rule in
Electron, where it can freeze every window.)

## 6. Loading a page: from a URL or from a file

A browser can load a page two ways:

| | From a URL (`https://…` or `http://localhost:…`) | From a file (`file:///Users/you/app/index.html`) |
|---|---|---|
| Who sends the HTML | A web server | The browser reads it from disk |
| Usual use | Websites; a local dev server while building | Opening a saved HTML file |
| Its **origin** | `https://shop.example` (scheme + host + port) | A special, limited origin |

An **origin** is the "address" a page comes from: scheme, host and port together. The browser
uses it to decide what a page may access: a page from `https://shop.example` can talk freely to
`https://shop.example`, but is restricted when reaching other origins. Chapter 21 explains
origins properly.

Electron apps do both: `loadURL("http://localhost:5173")` during development (a dev server,
chapter 12), and loading the app's own files when packaged. Chapter 25 explains why loading
from `file://` is risky and what to use instead.

## 7. What a web page is never allowed to do

The page runs in the browser's **sandbox** (chapter 01). Here's a page, served from a local web
server, trying to reach the computer:

```js
fetch("file:///etc/hosts").then(() => "read it").catch((e) => e.name + ": " + e.message);
typeof require + " / " + typeof process;
```

```
Not allowed to load local resource: file:///etc/hosts
TypeError: Failed to fetch
undefined / undefined
```

What happens:

1. The page asks to read a system file. The browser refuses (the first line is its warning) and
   the request fails.
2. `require` and `process`, the Node tools for reaching the computer (chapter 05), don't exist
   in a page at all.

| A page can't | Unless |
|---|---|
| Read or write files on its own | The user picks a file in a dialog |
| Run programs | Never |
| See other tabs or apps | Never |
| Use the camera or microphone | The user grants permission |
| Reach USB or serial devices | The user picks a device (in browsers that support it) |
| Read data from another origin freely | That origin allows it |

**Important:** an Electron window starts with exactly these limits. Everything it can do beyond
them, you give it on purpose, through the preload script (chapter 13). That's the design of the
whole framework.

---

## 8. Common mistakes

**Running a script before the HTML it uses exists.** Put scripts at the end of `<body>` or use
`defer`.

**Thinking the screen shows the HTML file.** It shows the DOM. Change the DOM to change the
screen.

**Long work in a click handler.** It freezes the page. Keep handlers short; move heavy work
elsewhere (chapter 11).

**Expecting `require` or `process` in a page.** A normal page has no Node. An Electron page,
correctly set up, doesn't either.

---

## 9. How it all connects

| Idea | Where it goes next |
|---|---|
| Each page runs in its own process | Chapter 04 |
| Node's `require` and `process` | Chapter 05 |
| The renderer process is this page | Chapter 08 |
| The renderer's event loop vs main's | Chapter 11 |
| Origins, XSS and the Content Security Policy | Chapter 21 |
| Why `file://` is risky in Electron | Chapter 25 |

## 10. Remember this

- HTML is the structure, CSS the look, JavaScript the behaviour.
- The browser turns HTML into the DOM; JavaScript changes the DOM and the screen follows.
- A page registers event listeners and the event loop runs them one at a time on one thread.
- Long JavaScript freezes the page, because the same thread draws the screen.
- A page can't read files, run programs or use Node; an Electron window starts with the same limits.

---

## In interviews

| Question | Short answer |
|---|---|
| What is the DOM? | The tree of objects the browser builds from HTML; changing it changes the screen. |
| Why does a long loop freeze a page? | The page's JavaScript and the drawing share one main thread, and the event loop runs one thing at a time. |
| What can't a web page do on your computer? | Read files on its own, run programs, see other tabs, or use devices without permission. |

**Say it like this:** "The browser parses HTML into the DOM, and JavaScript manipulates the DOM
in response to events. All of it runs on one main thread through the event loop, which also
paints, so long synchronous work freezes the UI. And the page lives in a sandbox: no files, no
processes, no Node. An Electron renderer is exactly this kind of page."

## Test yourself

**Quick check**

<details><summary>1. What does this print, in order? <code>console.log("a"); setTimeout(() => console.log("b"), 0); console.log("c");</code></summary>

`a`, `c`, `b`. The timer callback waits in the queue until the script finishes.
</details>

<details><summary>2. A script in <code>&lt;head&gt;</code> (without <code>defer</code>) calls <code>document.getElementById("save")</code> for a button in the body. What does it get?</summary>

`null`. The body hasn't been read yet when the script runs.
</details>

<details><summary>3. A button's click handler runs a loop that takes 3 seconds. What does the user see during those 3 seconds?</summary>

A frozen page: no clicks, no scrolling, no repainting, until the loop ends.
</details>

**Explain it**

<details><summary>4. What is the difference between the HTML file and the DOM?</summary>

The HTML file is text the browser reads once. The DOM is the live tree of objects built from it,
which JavaScript can change at any time; the screen always shows the DOM.
</details>

<details><summary>5. Why doesn't a page need a loop that keeps checking whether a button was clicked?</summary>

It registers an event listener. The browser notices the click, puts the callback in the queue,
and the event loop runs it when the thread is free.
</details>

<details><summary>6. A teammate's to-do page adds a list item on click, but the new items don't appear, and there's no error. Their code creates the element with <code>document.createElement("li")</code> and sets its text. What have they most likely forgotten, and why does it matter?</summary>

Attaching it to the DOM (`list.appendChild(item)`). Creating an element only makes an object in
memory; the screen shows the DOM tree, so the element appears only once it's added to it.
</details>

---

**Previous:** [02 · Processes, Threads, and Sending Messages Between Them](02-processes-threads-and-sending-messages.md) · **Next:** [04 · How a Browser Is Built: Chromium's Processes](04-how-a-browser-is-built-chromiums-processes.md) · [↑ Track index](../README.md)

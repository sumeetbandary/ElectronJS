# Node.js: What the Main Process Gives You

`Phase 0 · Chapter 05` · `Reading time: ~20 min` · Prereqs: [02 · Processes, Threads, and Sending Messages Between Them](02-processes-threads-and-sending-messages.md), [03 · How a Web Page Works](03-how-a-web-page-works.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** Node.js is JavaScript with access to the computer (files, programs, the
network), and Electron's main process runs it; this chapter gives you the parts of Node an
Electron app uses.

**After this chapter, you can:** explain what Node is and how it differs from a page · use
modules and npm · read and write files with `fs` and `path` using promises · explain in one
paragraph how Node runs other programs, and how its event loop stays free

---

> The NodeJS track teaches Node from the ground up. This chapter gives only what an Electron
> main process needs, enough to read Phase 1.

## 1. What is Node.js?

**Node.js is a program that runs JavaScript outside a browser, with access to the computer.**

> **Picture:** browser JavaScript is a guest in a hotel room: it can rearrange the furniture
> (the DOM) but can't leave the room. Node JavaScript is the hotel's own staff: no room to
> decorate, but keys to the storerooms (files), the phones (network) and the other staff
> (programs).

| | JavaScript in a page | JavaScript in Node |
|---|---|---|
| Has `document`, the DOM | Yes | No |
| Can read and write files | No | Yes (`fs`) |
| Can run programs | No | Yes (`child_process`) |
| Can open network servers | No | Yes (`http`, `net`) |
| Gets the computer's details | No | Yes (`os`, `process`) |

Node is built from the same JavaScript engine Chrome uses (V8), plus libraries that reach the
operating system.

In Electron, the **main process runs Node** (chapter 08). Electron ships its **own** copy of
Node inside the app: Electron 45 includes Node 24, whatever version is installed on your
machine.

## 2. Modules: splitting code into files

A **module** is a file that exports some values for other files to use. Node has two module
styles. Electron's main process supports both; this track's first Electron chapters use the
older, simpler one, **CommonJS** (`require` and `module.exports`), because Electron's preload
scripts need it (chapter 13).

```js
// prices.js
function total(items) {
  return items.reduce((sum, item) => sum + item.price * item.qty, 0);
}
module.exports = { total };
```

```js
// app.js
const { total } = require("./prices");
const os = require("node:os");

console.log("total:", total([{ price: 250, qty: 2 }, { price: 120, qty: 1 }]));
console.log("running on:", os.platform());
console.log("typeof require:", typeof require, "| typeof document:", typeof document);
```

Run `node app.js`:

```
total: 620
running on: darwin
typeof require: function | typeof document: undefined
```

(On Windows the second line says `win32`; on Linux, `linux`.)

What happens:

1. `require("./prices")` loads your file and gives you what it put in `module.exports`.
2. `require("node:os")` loads one of Node's **built-in** modules. The `node:` prefix makes it
   clear it's built in.
3. Node has `require`; it has no `document`, because there's no page.

The newer style, **ES modules**, writes `import { total } from "./prices.js"` and
`export function total…`. It's the same idea; chapter 12 uses it with TypeScript.

## 3. npm: other people's modules

**npm** is Node's package manager: a tool that downloads modules other people published.

```bash
npm init -y              # create package.json, the project's description
npm install electron --save-dev
```

| File or folder | What it is |
|---|---|
| `package.json` | Your project: its name, its entry file (`"main"`), its scripts, its dependencies |
| `node_modules/` | The downloaded packages (never edit, never commit) |
| `package-lock.json` | The exact versions installed, so every machine gets the same ones (commit it) |

`dependencies` are needed when the app runs; `devDependencies` only while building. Electron
itself is a devDependency, because the packaged app carries its own copy (chapter 36).

## 4. Files and paths: `fs` and `path`

The two modules every Electron main process uses:

```js
// files.js
const fs = require("node:fs/promises");
const path = require("node:path");

async function main() {
  const file = path.join(__dirname, "data", "orders.json");
  console.log("path:", path.relative(__dirname, file));

  await fs.mkdir(path.dirname(file), { recursive: true });
  await fs.writeFile(file, JSON.stringify([{ id: 1, item: "pizza" }]));

  const text = await fs.readFile(file, "utf8");
  const orders = JSON.parse(text);
  console.log("read back:", orders);

  try {
    await fs.readFile(path.join(__dirname, "missing.json"), "utf8");
  } catch (err) {
    console.log("error code:", err.code);
  }
}

main();
```

```
path: data/orders.json
read back: [ { id: 1, item: 'pizza' } ]
error code: ENOENT
```

What happens:

1. `__dirname` is the folder this file is in. `path.join` glues path parts with the right
   separator for the system (`/` on macOS and Linux, `\` on Windows). Never glue paths with `+`.
2. `fs.mkdir(..., { recursive: true })` creates the folder (and parents) if missing.
3. `fs.writeFile` writes text; `fs.readFile(file, "utf8")` reads it back as text.
4. A missing file rejects with an error whose `code` is `ENOENT` ("no such file"). Check
   `err.code`, not the message.

## 5. Promises and `await`: waiting without stopping

Reading a file takes time. Node doesn't stop and wait; it starts the work, carries on, and comes
back when the result arrives. A **promise** is an object standing for that future result.
`await` pauses only **the current function** until the promise settles.

```js
// order.js
const fs = require("node:fs/promises");

console.log("1. start reading");
fs.readFile(__filename, "utf8").then(() => {
  console.log("3. the file has arrived");
});
console.log("2. not waiting; doing other work");
```

```
1. start reading
2. not waiting; doing other work
3. the file has arrived
```

`.then(fn)` means "when the result arrives, run `fn`". The code after it runs first.

## 6. Running other programs: `child_process` in one paragraph

Node can start any program on the computer as a **child process** (chapter 02) and read what it
prints:

```js
// child.js
const { execFile } = require("node:child_process");

execFile("git", ["--version"], (err, stdout) => {
  if (err) return console.log("could not run git:", err.message);
  console.log("git answered:", stdout.startsWith("git version"));
});
```

```
git answered: true
```

`execFile(program, args, callback)` runs `git --version` and calls back with its output
(`stdout`). This is how an Electron app runs command-line tools such as `git` or `adb`; chapter
33 does it properly, with streaming output, timeouts and clean-up.

**Important:** this is also why Node must **never** be reachable from an untrusted page. A page
that could call `execFile` could run any program on the user's machine.

## 7. Node's event loop in plain words

Node runs your JavaScript on **one thread**, like a page (chapter 03). Slow things (files,
network, child processes) are handed to the operating system or to helper threads. When one
finishes, its callback joins a queue, and Node's **event loop** runs the callbacks one at a
time.

> **Picture:** a single waiter in a restaurant. They take an order to the kitchen and
> immediately serve the next table, instead of standing at the kitchen door. When a dish is
> ready, the kitchen rings a bell, and the waiter brings it out when they're free.

The rule is the same as in a page: **never keep the one thread busy for long.** A slow loop or a
`readFileSync` on a big file stops every other callback. In Electron that's worse: the main
process's thread also runs the app's windows and menus, so blocking it freezes the whole app
(chapter 11).

---

## 8. Common mistakes

**Gluing paths with strings** (`dir + "/" + name`). Breaks on Windows. Use `path.join`.

**Forgetting `await`** on an `fs/promises` call. You get a promise, not the data, and errors
escape your `try/catch`.

**Using `readFileSync` and friends in an app that must stay responsive.** They block the thread.
Use the promise versions.

**Assuming the system Node version is what Electron runs.** Electron brings its own Node.

**Thinking Node and the page are the same JavaScript.** Same language; completely different
abilities.

---

## 9. How it all connects

| Idea | Where it goes next |
|---|---|
| The main process runs Node | Chapters 06 and 08 |
| `package.json` and the `"main"` entry | Chapter 07 |
| Why blocking the main process freezes every window | Chapter 11 |
| Why Node must stay out of the page | Chapters 13, 14 and 22 |
| Running programs like `adb` properly | Chapter 33 |
| Where to store app data on disk | Chapter 30 |

## 10. Remember this

- Node is JavaScript with access to the computer: files, programs, network; no DOM.
- Modules: `require`/`module.exports` (CommonJS) or `import`/`export` (ES modules); npm downloads packages.
- `path.join` builds paths; `fs/promises` reads and writes files; check `err.code`.
- `await` pauses only the current function; the rest of the program keeps going.
- One thread runs your code: never block it, especially in Electron's main process.

---

## In interviews

| Question | Short answer |
|---|---|
| What is Node.js? | A runtime that runs JavaScript outside the browser, with access to files, network and processes, on one thread with an event loop. |
| Why use `fs/promises` instead of `readFileSync` in an app? | The sync version blocks the only thread; nothing else runs until it finishes. |
| Which Node version does an Electron app use? | The one bundled with that Electron release, not the one installed on the machine. |

**Say it like this:** "Node is V8 plus OS access: files, sockets, child processes, all
asynchronous so one thread can juggle many waits. In Electron, the main process is a Node
process, which is exactly why it's powerful and why its thread must never be blocked: it's also
the thread that runs the app's UI plumbing."

## Test yourself

**Quick check**

<details><summary>1. In a Node script, what is <code>typeof document</code>?</summary>

`"undefined"`. Node has no page, so no DOM.
</details>

<details><summary>2. <code>const data = fs.readFile("a.txt", "utf8");</code> (from <code>fs/promises</code>, no <code>await</code>). What is <code>data</code>?</summary>

A promise, not the text. You need `await` (or `.then`) to get the text.
</details>

<details><summary>3. Reading a missing file rejects. Which property tells you it was missing, and what value does it have?</summary>

`err.code`, with the value `"ENOENT"`.
</details>

**Explain it**

<details><summary>4. Why does <code>path.join</code> matter for a desktop app more than for a web server?</summary>

A desktop app runs on the user's machine, which may be Windows (`\`), macOS or Linux (`/`).
`path.join` uses the right separator everywhere; a hand-glued path breaks on some of them.
</details>

<details><summary>5. Explain in your own words how one Node thread can wait for ten files at once.</summary>

It doesn't wait itself: it hands each read to the operating system or a helper thread and keeps
running. When a read finishes, its callback joins the queue, and the event loop runs it when the
thread is free.
</details>

<details><summary>6. A teammate's Electron prototype hashes a 2 GB video file with a synchronous loop when the user clicks "Verify". During verification, menus stop opening and windows won't move. Using this chapter, why?</summary>

The work runs on the main process's single thread and never yields, so the event loop can't run
anything else, and in Electron that thread also handles the app's windows and menus. The work
needs to be asynchronous or moved off that thread (chapter 11).
</details>

---

**Previous:** [04 · How a Browser Is Built: Chromium's Processes](04-how-a-browser-is-built-chromiums-processes.md) · **Next:** [06 · What Electron Is](06-what-electron-is.md) · [↑ Track index](../README.md)

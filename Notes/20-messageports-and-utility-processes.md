# MessagePorts and Utility Processes

`Phase 2 · Chapter 20` · `Reading time: ~24 min` · Prereqs: [11 · Two Event Loops](11-two-event-loops.md), [16 · IPC: One-Way Messages and Main to Renderer](16-ipc-one-way-messages-and-main-to-renderer.md), [17 · What Can Cross IPC](17-what-can-cross-ipc.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** a **utility process** is a separate Node process that main starts for heavy or
crash-prone work, so main stays free and survives the crash; a **`MessagePort`** is a direct,
two-way pipe between two processes, so a window can talk to that utility process without main
relaying every message; and a **Web Worker** moves heavy work off one page's thread.

**After this chapter, you can:** run work in a utility process and talk to it · survive its
crash · connect a window directly to a utility process with `MessageChannelMain` · run CPU work
in a Web Worker · choose between plain IPC, a `MessagePort`, a utility process and a Web Worker

---

## 1. Why more processes?

Chapter 11's rule: main coordinates, it doesn't compute. And chapter 08's: if main dies, the app
dies. So where does work go that is:

- **Heavy** (hashing large files, parsing big exports, image processing)?
- **Risky** (a native library that sometimes crashes, parsing files from strangers)?

Into its own process.

> **Picture:** the restaurant manager (main) doesn't bake bread. They hire a baker (a utility
> process) with their own oven in a separate room. If the oven catches fire, the baker's room
> burns, the restaurant stays open, and the manager hires a new baker. And once a waiter knows
> the baker, they talk through a hatch (a `MessagePort`) instead of going through the manager
> every time.

## 2. A utility process: start it, talk to it, survive its crash

The utility process runs its own file, with full Node:

```ts
// hasher.ts — runs in a utility process
import { createHash } from "node:crypto";

process.parentPort.on("message", (event) => {
  const { id, text, rounds } = event.data as { id: number; text: string; rounds: number };
  if (text === "crash") process.exit(1);
  let hash = text;
  for (let i = 0; i < rounds; i++) hash = createHash("sha256").update(hash).digest("hex");
  process.parentPort.postMessage({ id, hash: hash.slice(0, 16) });
});
```

Main starts it with `utilityProcess.fork` and exchanges messages:

```ts
// main.ts
import { app, utilityProcess } from "electron";
import path from "node:path";

app.whenReady().then(() => {
  const start = Date.now();
  const at = () => `${Math.round((Date.now() - start) / 100) * 100} ms`;

  const hasher = utilityProcess.fork(path.join(__dirname, "hasher.cjs"), [], { serviceName: "Order Hasher" });
  hasher.once("spawn", () => console.log("main: utility process started, its own pid:", hasher.pid !== process.pid));

  const ticker = setInterval(() => console.log("main: still responsive at", at()), 400);

  hasher.on("message", (msg) => {
    console.log("main: got result", JSON.stringify(msg), "at", at());
    hasher.postMessage({ id: 2, text: "crash", rounds: 0 });
  });

  hasher.on("exit", (code) => {
    console.log("main: utility process exited with code", code, "— main carries on at", at());
    clearInterval(ticker);
    setTimeout(() => app.quit(), 300);
  });

  hasher.postMessage({ id: 1, text: "order-42", rounds: 3_000_000 });
});
```

```
main: utility process started, its own pid: true
main: still responsive at 400 ms
main: still responsive at 800 ms
main: still responsive at 1200 ms
main: got result {"id":1,"hash":"ed71bf57a3588b1b"} at 1200 ms
main: utility process exited with code 1 — main carries on at 1200 ms
```

What happens:

1. **`utilityProcess.fork(file)`** starts a new process running `hasher.cjs` (the built file;
   with Forge, add it as another `build` entry in `forge.config.mts`). `serviceName` is the name
   shown in Activity Monitor and in `app.getAppMetrics()`.
2. **Main → utility:** `hasher.postMessage(data)`. **Utility → main:**
   `process.parentPort.postMessage(data)`, received with `hasher.on("message")`. Data is copied
   with structured clone (chapter 17).
3. **Main stays free.** Three million hashes take over a second, and main's timer keeps ticking
   every 400 ms the whole time. The same loop in main would have frozen every window (chapter 11).
4. **A crash stays contained.** The second message makes the utility process exit with code 1.
   Main gets an `exit` event and carries on; it could start a new one.

Utility process vs alternatives:

| | Utility process | `child_process.fork` (Node) | Worker thread (Node) |
|---|---|---|---|
| Separate process, crash-isolated | Yes | Yes | No: a crash can take main with it |
| Can receive `MessagePort`s from windows | **Yes** | No | No |
| Started and managed by Chromium's process model | Yes (listed in `app.getAppMetrics()` under its `serviceName`) | No | No |
| Electron's recommendation for app work | **Yes** | For running other programs (chapter 33) | For CPU work that must share memory with main |

## 3. `MessagePort`: a direct line between two processes

With plain IPC, every message between a window and the utility process goes **page → main →
utility → main → page**. Main is busy relaying, and every message is copied twice.

A **`MessagePort`** is one end of a two-way pipe. `new MessageChannelMain()` creates a pair,
`port1` and `port2`: whatever goes into one comes out of the other. Main creates the pair, hands
one end to each side, and steps out of the way.

**Main** connects them:

```ts
// main.ts
import { app, BrowserWindow, MessageChannelMain, utilityProcess } from "electron";
import path from "node:path";

app.whenReady().then(async () => {
  const hasher = utilityProcess.fork(path.join(__dirname, "hasher.cjs"));
  const win = new BrowserWindow({ webPreferences: { preload: path.join(__dirname, "preload.cjs") } });
  await win.loadFile(path.join(__dirname, "index.html"));

  const { port1, port2 } = new MessageChannelMain();
  hasher.postMessage(null, [port1]);
  win.webContents.postMessage("hasher:port", null, [port2]);
  console.log("main: connected the window to the hasher; main's job is done");
});
```

The **utility process** receives its end and answers on it:

```ts
// hasher.ts — runs in a utility process
import { createHash } from "node:crypto";
import type { MessagePortMain } from "electron";

process.parentPort.once("message", (event) => {
  const [port] = event.ports as MessagePortMain[];
  port.on("message", (msg) => {
    const { id, text } = msg.data as { id: number; text: string };
    const hash = createHash("sha256").update(text).digest("hex").slice(0, 16);
    port.postMessage({ id, hash });
  });
  port.start();
});
```

The **preload** receives the other end, keeps it, and exposes a promise-based function to the
page:

```ts
// preload.ts
import { contextBridge, ipcRenderer } from "electron";

let port: MessagePort | undefined;
const pending = new Map<number, (hash: string) => void>();
let nextId = 1;

ipcRenderer.once("hasher:port", (event) => {
  port = event.ports[0];
  port.onmessage = (msg) => {
    const { id, hash } = msg.data as { id: number; hash: string };
    pending.get(id)?.(hash);
    pending.delete(id);
  };
});

contextBridge.exposeInMainWorld("hasher", {
  hash: (text: string) =>
    new Promise<string>((resolve, reject) => {
      if (!port) return reject(new Error("hasher not connected yet"));
      const id = nextId++;
      pending.set(id, resolve);
      port.postMessage({ id, text });
    }),
});
```

The page just calls `await hasher.hash("order-1")`:

```
page: order-1 → 0bafe22156d2698c
page: order-2 → 3d5e3106cd72ba03
```

and the terminal shows main's only involvement:

```
main: connected the window to the hasher; main's job is done
```

What happens:

1. **`postMessage(message, [port])`**: the second argument is a list of objects to
   **transfer**. A transferred port moves to the other process; the sender can't use it any
   more. (`webContents.postMessage` is the main → renderer version.)
2. In main and utility processes, ports are `MessagePortMain`: listen with `.on("message")` and
   call **`.start()`**, or nothing is delivered. In the renderer, it's the web's `MessagePort`
   (`onmessage`).
3. A port only carries messages, not replies, so the preload matches each answer to its request
   with an `id` and a `pending` map: it builds `invoke`-style request–response on top.
4. The port stays in the **preload**. The page gets only `hash(text)`, the same principle as
   never exposing `ipcRenderer` (chapter 18).

**When is it worth it?** When a window and a worker exchange **many** messages (streaming log
lines, progress, live data), or large ones. For an occasional request, plain `invoke` to main,
with main calling the utility process, is simpler.

## 4. Web Workers: heavy work for one page

A **Web Worker** is a browser feature: a separate **thread** inside the renderer process, with
its own event loop and no DOM. Use it for CPU work that belongs to one page, such as filtering
100,000 rows for display.

```ts
// worker.ts — a Web Worker: runs in its own thread inside the renderer process
self.onmessage = (event: MessageEvent<number>) => {
  let primes = 0;
  for (let n = 2; n < event.data; n++) {
    let isPrime = true;
    for (let d = 2; d * d <= n; d++) if (n % d === 0) { isPrime = false; break; }
    if (isPrime) primes++;
  }
  self.postMessage(primes);
};
```

```ts
// renderer.ts
const worker = new Worker("worker.js", { type: "module" });
const t0 = Date.now();
const ticker = setInterval(() => console.log("page: still responsive at", Math.round((Date.now() - t0) / 100) * 100, "ms"), 300);
worker.onmessage = (event) => {
  clearInterval(ticker);
  console.log("page: worker counted", event.data, "primes below 3 million");
};
worker.postMessage(3_000_000);
```

```
page: still responsive at 300 ms
page: worker counted 216816 primes below 3 million
```

The page's timer keeps running while the worker counts. `{ type: "module" }` matters when your
build outputs worker files as ES modules (Vite does); without it the worker fails with
`Uncaught SyntaxError: Unexpected token 'export'`. (With Vite, write
`new Worker(new URL("./worker.ts", import.meta.url), { type: "module" })` and it bundles the
worker for you.)

A Web Worker has **no Node** and no IPC: it can only compute and talk back to its page.

## 5. Choosing

| Situation | Use |
|---|---|
| Occasional request from a page for something main can do quickly | Plain IPC: `invoke` / `handle` |
| Heavy or crash-prone work that needs Node (files, crypto, native modules) | **Utility process**, started by main |
| A page and a utility process exchanging many messages | Utility process + **`MessagePort`** |
| Two windows streaming data to each other | **`MessagePort`** between them, set up by main |
| CPU work that only needs JavaScript and belongs to one page | **Web Worker** |
| Running an existing program (`git`, `adb`) | `child_process` from main or a utility process (chapter 33) |

---

## 6. Common mistakes

**Heavy work in main "because it's only for a second".** Every window freezes for that second.
Use a utility process.

**Forgetting `port.start()`** on a `MessagePortMain`. Messages queue up and never arrive.

**Exposing the `MessagePort` itself to the page.** Same mistake as exposing `ipcRenderer`; wrap it
in named functions.

**Not handling the utility process's `exit`.** The next request waits forever. Reject pending
requests and restart it.

**Using a Web Worker for Node work.** It has no Node; use a utility process.

**A `MessagePort` for one request a minute.** Extra machinery for nothing; plain IPC is fine.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| Running command-line programs, streaming their output | Chapter 33 |
| Native modules, often run in a utility process | Chapter 35 |
| Crash reporting and recovering child processes | Chapter 43 |
| Keeping main idle | Chapter 45 |
| Services and processes in a real app's structure | Chapter 47 |
| Worker threads in Node | NodeJS track |

## 8. Remember this

- `utilityProcess.fork(file)` runs Node work in its own process: main stays responsive, and a crash only ends that process.
- Main ↔ utility: `child.postMessage` / `process.parentPort`; data is structured-cloned.
- `MessageChannelMain` makes a two-way pipe; main transfers one end to each side and steps out.
- `MessagePortMain` needs `.start()`; keep ports in the preload and expose named functions.
- Web Workers move pure JavaScript CPU work off a page's thread; they have no Node.

---

## In interviews

| Question | Short answer |
|---|---|
| Where should CPU-heavy work go in Electron? | Out of main: a utility process if it needs Node, a Web Worker if it's pure JavaScript for one page. |
| What is a utility process? | A Chromium-managed Node child process started with `utilityProcess.fork`, isolated from main, able to receive `MessagePort`s. |
| What is `MessageChannelMain` for? | Creating a direct two-way channel between two processes (e.g. a window and a utility process) so main doesn't relay every message. |

**Say it like this:** "I keep main as a coordinator. Heavy or crash-prone Node work goes into a
utility process: if it crashes I get an exit event and restart it, and main never blocks. When a
window needs a high-traffic link to that process, main creates a `MessageChannelMain` and
transfers one port to each side, and the preload wraps its port in named functions. Pure
JavaScript work for one page goes into a Web Worker."

## Test yourself

**Quick check**

<details><summary>1. A utility process calls <code>process.exit(1)</code>. What happens to the app's windows?</summary>

Nothing. Only the utility process ends; main gets an `exit` event with code 1.
</details>

<details><summary>2. Main creates a <code>MessageChannelMain</code>, sends <code>port1</code> to a utility process, and the utility process attaches <code>port.on("message", …)</code> but never calls <code>port.start()</code>. What happens?</summary>

No messages are delivered; they wait in the port's queue until `start()` is called.
</details>

<details><summary>3. A Web Worker tries <code>require("node:fs")</code>. What happens?</summary>

It fails. A Web Worker is a browser thread with no Node and no `require`.
</details>

**Explain it**

<details><summary>4. Why is a utility process safer than a Node worker thread for code that might crash?</summary>

A utility process is a separate process with its own memory, so a crash ends only it. A worker
thread lives inside main's process; a native crash there can take main, and the whole app, down.
</details>

<details><summary>5. Why does a direct <code>MessagePort</code> help when a window streams many messages to a utility process?</summary>

Without it, each message goes through main twice (in and out), using main's thread and copying the
data twice. With a port, messages go straight between the two processes and main stays idle.
</details>

<details><summary>6. Your app shows live logs from an Android device (thousands of lines per minute) in a window, read by a tool that occasionally crashes. Design the process layout: which process runs the tool, how lines reach the window, and what happens on a crash.</summary>

Main starts a utility process that runs the tool and parses its output, isolating crashes. Main
connects the window and the utility process with a `MessageChannelMain`, so log lines flow directly
over the port without main relaying each one; the preload exposes `onLogLine(callback)` and
`stop()`. If the utility process exits, main gets the `exit` event, tells the window (a push or a
port message: "disconnected"), and can start a new one and hand out new ports.
</details>

---

**Previous:** [19 · State Across Windows](19-state-across-windows.md) · **Next:** [21 · Web Security Basics](21-web-security-basics.md) · [↑ Track index](../README.md)

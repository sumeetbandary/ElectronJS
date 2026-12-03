# Processes, Threads, and Sending Messages Between Them

`Phase 0 · Chapter 02` · `Reading time: ~20 min` · Prereqs: [01 · Desktop Apps, Web Apps, and Where Electron Fits](01-desktop-apps-web-apps-and-where-electron-fits.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** a process is a running program with its own private memory; two processes
can't share variables, so they talk by sending each other messages, and that separation is also
what lets one crash without taking down the other.

**After this chapter, you can:** explain program vs process vs thread · show why two processes
can't share a variable · explain what inter-process communication (IPC) is and why a crash
stays inside one process

---

## 1. Program vs process

**A program is a file on disk. A process is that program running.**

> **Picture:** a recipe book is the program. A cook actually making the dish, with their own
> chopping board and ingredients, is a process. One recipe can be cooked by three cooks at
> once: three processes from one program.

When you double-click VS Code, the operating system (macOS, Windows, Linux):

1. Reads the program file from disk.
2. Gives it a **private block of memory**.
3. Gives it a number, the **process ID** (PID).
4. Starts running its code.

Open Activity Monitor (macOS) or Task Manager (Windows): every row is a process. You'll see
many rows for one app like Chrome or VS Code. Chapter 04 explains why.

## 2. Each process has its own private memory

This is the most important fact in this chapter.

**One process can't read or change another process's memory.** The operating system enforces
it. A variable in one process simply doesn't exist in another.

Here it is in Node.js (chapter 05 introduces Node; for now, read it as JavaScript that runs on
your computer). `fork` starts a second Node process:

```js
// parent.js  (package.json has "type": "module")
import { fork } from "node:child_process";

let orders = 1;
console.log("waiter: orders =", orders);

const kitchen = fork("kitchen.js");

kitchen.on("message", (msg) => {
  console.log("waiter got:", msg);
  console.log("waiter still sees orders =", orders);
  kitchen.disconnect();
});

kitchen.send({ type: "cook", item: "pizza" });
```

```js
// kitchen.js
let orders = 100;
console.log("kitchen: am I a separate process?", process.pid !== process.ppid);

process.on("message", (msg) => {
  orders++;
  console.log("kitchen got:", msg, "kitchen orders =", orders);
  process.send({ type: "done", item: msg.item });
});
```

Run `node parent.js`:

```
waiter: orders = 1
kitchen: am I a separate process? true
kitchen got: { type: 'cook', item: 'pizza' } kitchen orders = 101
waiter got: { type: 'done', item: 'pizza' }
waiter still sees orders = 1
```

What happens:

1. The parent (the "waiter") has its own `orders = 1`.
2. `fork("kitchen.js")` starts a **new process** with its own memory. Its `orders` is a
   completely different variable, starting at 100. (`process.ppid` is the parent's PID, so
   `pid !== ppid` shows it's a different process.)
3. The waiter can't reach into the kitchen's memory. It **sends a message**:
   `{ type: "cook", item: "pizza" }`.
4. The kitchen receives a **copy** of that object, changes its own `orders` to 101, and sends a
   message back.
5. The waiter's `orders` is still 1. Nothing the kitchen did touched it.

**Important:** what travels between processes is a **copy** of the data, not the data itself.
Change the copy on one side, and the other side never sees it.

## 3. Inter-process communication (IPC)

**IPC (inter-process communication) means processes talking by sending messages.**

> **Picture:** two offices in different buildings. Nobody can walk into the other office and
> read its whiteboard. They send letters. A letter is a copy; the original stays where it was.

The pattern is always the same:

1. One side **packs** the data into a message (turns it into bytes).
2. The operating system **delivers** the bytes to the other process.
3. The other side **unpacks** them into its own fresh copy.

Because data is packed and unpacked, only **plain data** can travel well: numbers, strings,
arrays, plain objects. A function, or a live connection to a database, can't be put in a letter.
Chapter 17 shows exactly what Electron can and can't send.

Electron is built on this: the web page and the Node side are **separate processes** and talk
only by IPC (chapter 08, then all of Phase 2).

## 4. Threads: workers inside one process

**A thread is one line of work running inside a process.** A process starts with one thread
and can create more.

> **Picture:** a process is a kitchen. Threads are cooks in that kitchen. Cooks in the same
> kitchen share the same counter and fridge (the process's memory). Cooks in different kitchens
> share nothing.

Threads in one process **can** share memory. Here a helper thread writes to memory the main
thread also sees:

```js
// threads.js  (package.json has "type": "module")
import { Worker, isMainThread, workerData } from "node:worker_threads";

if (isMainThread) {
  const board = new Int32Array(new SharedArrayBuffer(4));
  const helper = new Worker(new URL(import.meta.url), { workerData: board });
  helper.on("exit", () => console.log("main thread reads the board:", board[0]));
} else {
  workerData[0] = 42;
  console.log("helper thread wrote 42 on the shared board");
}
```

```
helper thread wrote 42 on the shared board
main thread reads the board: 42
```

What happens:

1. The main thread creates a small block of **shared** memory (a `SharedArrayBuffer`, 4 bytes)
   and starts a second thread with it.
2. The helper thread writes 42 into it.
3. The main thread reads 42: the same memory, because both threads live in one process.

(JavaScript threads share memory only through special objects like this one; ordinary variables
are still separate. The NodeJS track's chapter on worker threads goes deeper.)

| | Process | Thread |
|---|---|---|
| What it is | A running program | A line of work inside a process |
| Memory | Its own, private | Shares its process's memory |
| Talks to others by | Messages (IPC) | Shared memory, or messages |
| If it crashes | Only that process dies | Usually the whole process dies |
| Cost to start | Higher | Lower |

## 5. A crash stays inside its process

Because a process's memory is private, a crashing process can't corrupt another one. The
operating system cleans it up, and the others keep running:

```js
// crash-parent.js
import { fork } from "node:child_process";
const child = fork("crasher.js");
child.on("exit", (code) => {
  console.log("child exited with code", code);
  console.log("parent is still running");
});
```

```js
// crasher.js
console.log("child starting");
null.boom;
```

```
child starting
file:///Users/you/demo/crasher.js:2
null.boom;
     ^

TypeError: Cannot read properties of null (reading 'boom')
    ...stack lines...
child exited with code 1
parent is still running
```

(Your path will differ; the stack lines are trimmed.)

What happens:

1. The child process hits an error and dies with exit code 1 (a non-zero code means "failed").
2. The parent is told (`exit` event) and keeps running.

**Important:** this is why browsers put each tab in its own process (chapter 04), and why an
Electron window can crash without taking the whole app down.

## 6. Why split a program into processes at all?

| Reason | What it buys |
|---|---|
| **Crash isolation** | One part failing doesn't kill the rest |
| **Security** | A risky part can run with fewer permissions (a "sandbox"), and can't read the others' memory |
| **Using several CPU cores** | Each process can run on its own core |

The price: every conversation between them is a message, which takes a little time and only
carries plain data.

---

## 7. Common mistakes

**Expecting a variable changed in one process to change in another.** They're different
variables in different memory. Send a message.

**Sending a function or a class instance through IPC.** Only plain data survives the trip.

**Thinking threads and processes are the same.** Threads share their process's memory; processes
share nothing.

**Thinking a crash in a child process kills the parent.** It doesn't, unless the parent chooses
to exit.

---

## 8. How it all connects

| Idea | Where it goes next |
|---|---|
| Separate processes for safety and crash isolation | Chapter 04: Chromium's processes |
| Electron's main and renderer processes | Chapter 08 |
| IPC between the page and Node | Phase 2, starting at chapter 15 |
| What data survives the trip | Chapter 17 |
| Running other programs as child processes | Chapter 33 |

## 9. Remember this

- A program is a file; a process is the program running, with its own private memory and a PID.
- Processes can't share variables. They talk by sending messages: IPC.
- A message carries a copy of plain data, never a function.
- Threads live inside one process and can share its memory.
- A crash stays inside its process, which is why apps split risky work into separate processes.

---

## In interviews

| Question | Short answer |
|---|---|
| Process vs thread? | A process is a running program with private memory; threads run inside a process and share its memory. |
| How do two processes share data? | By sending messages (IPC); each side gets its own copy. |
| Why split an app into several processes? | Crash isolation, security (sandboxing), and using several cores. |

**Say it like this:** "Each process has private memory, so the OS guarantees one can't read or
corrupt another. That's why they talk by IPC: data is serialised, copied across, and rebuilt on
the other side, so only plain data travels. The payoff is isolation: a crash or a compromised
process stays contained, which is exactly why Chromium, and so Electron, is multi-process."

## Test yourself

**Quick check**

<details><summary>1. Process A has <code>let count = 5</code>. Process B sets its own <code>count = 50</code>. What does A see?</summary>

5. They are different variables in different memory.
</details>

<details><summary>2. A parent sends <code>{ item: "pizza" }</code> to a child, and the child changes <code>msg.item</code> to "pasta". What does the parent's object hold?</summary>

Still "pizza". The child changed its own copy.
</details>

<details><summary>3. A child process throws an uncaught error. Does the parent stop?</summary>

No. The child exits (code 1); the parent gets an `exit` event and keeps running.
</details>

**Explain it**

<details><summary>4. Why can't you send a function from one process to another?</summary>

A message is packed into bytes and rebuilt on the other side. A function's code may depend on
variables that live only in the sender's memory, which can't be packed, so only plain data
travels.
</details>

<details><summary>5. When would you choose a separate process over a thread?</summary>

When you want isolation: if the work might crash, or must run with fewer permissions, or must
not be able to read the rest of the app's memory. Threads are cheaper but share memory and
usually crash together.
</details>

<details><summary>6. A video app decodes untrusted video files from the internet. A bug in the decoder could let a crafted file take control of the code running it. How would you use processes to limit the damage?</summary>

Run the decoder in its own process with as few permissions as possible, and send it only the
file data and receive only decoded frames by IPC. If a crafted file crashes or takes over the
decoder, it can't read the main app's memory or reach things the decoder process isn't allowed
to, and the main app survives the crash.
</details>

---

**Previous:** [01 · Desktop Apps, Web Apps, and Where Electron Fits](01-desktop-apps-web-apps-and-where-electron-fits.md) · **Next:** [03 · How a Web Page Works](03-how-a-web-page-works.md) · [↑ Track index](../README.md)

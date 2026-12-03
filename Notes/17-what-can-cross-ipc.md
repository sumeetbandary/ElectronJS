# What Can Cross IPC

`Phase 2 · Chapter 17` · `Reading time: ~18 min` · Prereqs: [02 · Processes, Threads, and Sending Messages Between Them](02-processes-threads-and-sending-messages.md), [15 · IPC: Request and Response](15-ipc-request-and-response.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** IPC copies values with the browser's **structured clone** algorithm: plain data,
dates, maps, sets, typed arrays and even circular objects survive; class methods, prototypes and
custom error properties are lost; functions and symbols can't be sent at all; so design every IPC
message as plain data.

**After this chapter, you can:** predict what arrives on the other side for any value · explain
why some values fail and others silently change · design IPC data that survives the trip

---

## 1. What is structured clone?

When a value crosses a process boundary, it's turned into bytes and rebuilt on the other side
(chapter 02). Electron uses **structured clone**, the same algorithm browsers use for
`postMessage` and `structuredClone()`.

> **Picture:** moving house. The movers pack and unpack your **things**: furniture, books,
> photos, even a box that contains a list of the other boxes. They don't move **skills** or
> **habits**: the way you cook doesn't come in a box. Data moves; behaviour doesn't.

It's more capable than `JSON.stringify`: it keeps dates as dates, maps as maps, and handles
objects that point to themselves. But it still moves only **data**.

## 2. The experiment: send everything, see what comes back

The page sends each value to main with `invoke`, main logs what type it received and returns it
unchanged, and the page reports what came back:

```ts
// main.ts (the handler)
ipcMain.handle("echo", (_event, label: string, value: unknown) => {
  const v = value as any;
  const type = v === null ? "null" : v === undefined ? "undefined" : Object.prototype.toString.call(v).slice(8, -1);
  console.log(`main received ${label}: ${type}`);
  return value;
});
```

```ts
// renderer.ts (the values)
class Order {
  constructor(public item: string, public qty: number) {}
  total() { return this.qty * 250; }
}

const looped: any = { name: "loop" };
looped.self = looped;

const cases: [string, unknown][] = [
  ["plain object", { item: "pizza", qty: 2, tags: ["veg"] }],
  ["Date", new Date("2026-12-03T10:00:00Z")],
  ["Map", new Map([["pizza", 2]])],
  ["Set", new Set(["veg"])],
  ["Uint8Array", new Uint8Array([1, 2, 3])],
  ["class instance", new Order("pasta", 1)],
  ["self-reference", looped],
  ["undefined property", { a: 1, b: undefined }],
  ["NaN and BigInt", { n: NaN, big: 10n }],
  ["function", { run: () => 1 }],
  ["DOM element", document.body],
  ["Symbol", Symbol("x")],
];
```

(The preload exposes `echo: (label, value) => ipcRenderer.invoke("echo", label, value)`. The page's
printing code is left out; it describes each returned value.)

DevTools:

```
plain object → {"item":"pizza","qty":2,"tags":["veg"]}
Date → Date
Map → Map(1)
Set → Set(1)
Uint8Array → Uint8Array(3)
class instance → {"item":"pasta","qty":1} | total is undefined
self-reference → {"name":"loop","self":"[circular]"} | back.self === back: true
undefined property → {"a":1} | "b" in back: true
NaN and BigInt → {"n":"NaN","big":"10n"}
function → FAILED: An object could not be cloned.
DOM element → {}
Symbol → FAILED: An object could not be cloned.
```

(`NaN`, `10n` and `[circular]` are how the printing code shows those values, since JSON can't.)

## 3. The rules, from the results

**Survives the trip unchanged:**

| Value | Notes |
|---|---|
| Strings, numbers (including `NaN`), booleans, `null`, `undefined`, BigInt | |
| Plain objects and arrays | Deep-copied |
| `Date` | Stays a `Date` |
| `Map`, `Set` | Stay a `Map` and a `Set` |
| `Uint8Array` and other typed arrays, `ArrayBuffer` | Good for binary data |
| Objects that refer to themselves | The loop is rebuilt (`back.self === back`) |
| Properties set to `undefined` | Kept (unlike JSON, which drops them) |

**Arrives, but changed:**

| Value | What arrives |
|---|---|
| **Class instance** | A plain object with its data; **methods and prototype gone** (`total` is `undefined`) |
| **`Error`** | An `Error` with its message, but **custom properties gone** (a `code` disappears) |
| A Node **`Buffer`** sent from main | A plain **`Uint8Array`** in the page (the page has no `Buffer`) |
| **DOM element** | An empty object `{}`: no error, all information lost |

**Fails with "An object could not be cloned.":**

| Value | Why |
|---|---|
| **Functions** (or objects containing them) | Code tied to its process's memory can't be packed |
| **Symbols** | Unique to the process that made them |

The `Buffer` and `Error` rows come from two smaller tests:

```ts
// main.ts
ipcMain.handle("from-main", () => ({
  buffer: Buffer.from("hi"),
  date: new Date("2026-12-03T10:00:00Z"),
}));
```

```
Buffer from main arrives as: Uint8Array | Date: true
```

```ts
// renderer.ts
ipc.echo("Error", Object.assign(new Error("disk full"), { code: "ENOSPC" })).then((b: any) =>
  console.log("Error →", b instanceof Error, b.message, "| code:", b.code));
```

```
Error → true disk full | code: undefined
```

**Important:** the dangerous cases are the **silent** ones. A failed function send throws, so you
notice. A class instance that loses its methods, an error that loses its code, or a DOM element
that becomes `{}` simply arrive wrong, and the bug shows up later somewhere else.

## 4. Designing data for IPC

Treat every IPC message like a JSON API body, plus dates, maps and binary:

| Instead of sending | Send |
|---|---|
| A class instance (`new Order(...)`) | Its data (`{ id, item, qty }`); rebuild the class on the other side if needed |
| A function or callback | A **channel**: "call me back" becomes a push message (chapter 16) |
| An `Error` with a `code` | A result object: `{ ok: false, code, message }` (chapter 15) |
| A DOM element | The data you need from it: `input.value`, an element's `id` |
| A database row object or connection | The fields the page needs |
| A huge object "just in case" | Only what the other side uses: everything is copied, every time |

Size matters too. Every message is serialised and copied; sending a 50 MB array on every
keystroke is slow even though it "works". For big binary data, send a `Uint8Array` (cheap to
copy) or stream it in pieces (chapter 20).

## 5. Same rules elsewhere

Structured clone is also what `postMessage` to a Web Worker and `MessagePort`s use (chapter 20),
and close to what `contextBridge` does when crossing worlds (chapter 14). Learn the rules once;
they apply at every boundary in the app.

---

## 6. Common mistakes

**Sending class instances and calling their methods on the other side.** Methods don't travel.
Send data, rebuild the object if needed.

**Expecting `err.code` to survive.** Only the message does. Return result objects for expected
failures.

**Passing a DOM element through IPC.** It silently becomes `{}`. Send the values you need.

**Sending a callback so main can "call back later".** It throws. Use a push channel.

**Expecting a `Buffer` in the page.** It arrives as a `Uint8Array`; the page has no `Buffer`.

**Sending far more data than needed.** Everything is copied on every message.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| Typed data shapes shared by both sides | Chapter 18 |
| Broadcasting state to several windows | Chapter 19 |
| `MessagePort`s and transferring big data | Chapter 20 |
| Reading files in main and sending their contents | Chapter 30 |
| Streaming output from a child process | Chapter 33 |

## 8. Remember this

- IPC copies with structured clone: data travels, behaviour doesn't.
- Survives: plain objects and arrays, dates, maps, sets, typed arrays, circular objects, `undefined` properties.
- Changes silently: class instances lose methods, errors lose custom properties, `Buffer` becomes `Uint8Array`, DOM elements become `{}`.
- Fails loudly: functions and symbols ("An object could not be cloned.").
- Design IPC messages as small, plain data, like a JSON API body.

---

## In interviews

| Question | Short answer |
|---|---|
| What can you send over Electron IPC? | Anything the structured clone algorithm supports: plain data, dates, maps, sets, typed arrays; not functions, symbols, or DOM nodes. |
| What happens to a class instance sent over IPC? | It arrives as a plain object with its own data; methods and the prototype are lost. |
| How do you send an error's details to the renderer? | As data (a result object with a code and message), because only the message of a thrown error crosses. |

**Say it like this:** "IPC uses structured clone, so it's a serialisation boundary, like an HTTP
API. Plain data, dates, maps, sets and typed arrays survive; prototypes, methods, custom error
fields and DOM references don't, and functions throw. So I design IPC payloads as small plain
DTOs, return errors as result objects, and send binary as `Uint8Array`."

## Test yourself

**Quick check**

<details><summary>1. Main returns <code>{ when: new Date(), tags: new Set(["veg"]) }</code>. What types do <code>when</code> and <code>tags</code> have in the page?</summary>

A `Date` and a `Set`. Structured clone keeps both.
</details>

<details><summary>2. The page sends <code>{ item: "pizza", onDone: () =&gt; {} }</code> with <code>invoke</code>. What happens?</summary>

The call fails with "An object could not be cloned." because the object contains a function.
</details>

<details><summary>3. Main reads a file with <code>fs.readFile</code> (a <code>Buffer</code>) and returns it. What does the page get?</summary>

A `Uint8Array` with the same bytes.
</details>

**Explain it**

<details><summary>4. Why can a function never cross a process boundary, while a <code>Date</code> can?</summary>

A `Date` is just a number (a timestamp) that can be packed and rebuilt. A function is code that can
refer to variables living in its own process's memory, which can't be packed into a message.
</details>

<details><summary>5. Why are the silent changes (class instances, errors, DOM elements) more dangerous than the failures?</summary>

Failures throw at the moment of sending, so you find them immediately. Silent changes arrive as
valid-looking objects with missing parts, and the bug appears later, far from its cause.
</details>

<details><summary>6. A teammate's page sends the whole <code>Invoice</code> class instance (with methods like <code>calculateTax()</code>) to main, and main calls <code>invoice.calculateTax()</code>. It throws "calculateTax is not a function". Explain the cause and a fix.</summary>

Structured clone copies only the instance's data; the methods and prototype are lost, so main gets
a plain object. Send the plain data (`{ lines, customer, … }`) and rebuild an `Invoice` in main
(`new Invoice(data)`), or keep the tax calculation as a plain function in main that takes the data.
</details>

---

**Previous:** [16 · IPC: One-Way Messages and Main to Renderer](16-ipc-one-way-messages-and-main-to-renderer.md) · **Next:** [18 · Designing IPC as an API](18-designing-ipc-as-an-api.md) · [↑ Track index](../README.md)

# Context Isolation and contextBridge

`Phase 2 · Chapter 14` · `Reading time: ~22 min` · Prereqs: [13 · The Preload Script](13-the-preload-script.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** the preload and the page run in the same renderer but in two separate
JavaScript "worlds" that can't see or change each other's variables and built-ins;
`contextBridge.exposeInMainWorld` is the one door between them, and it copies data and wraps
functions on the way through.

**After this chapter, you can:** explain what a JavaScript world is and why there are two ·
show what goes wrong with context isolation off · use `contextBridge` and predict what arrives
on the page's side · explain why the exposed API can't be replaced by the page

---

## 1. Two worlds in one page

A **JavaScript world** (also called a **context**) is a complete, separate set of JavaScript
globals: its own `window` object, its own `Array`, `String`, `JSON`, `Object`, and so on.

With **context isolation** (on by default since Electron 12), every renderer has at least two
worlds:

| World | Who runs there | Sees |
|---|---|---|
| **Main world** | The page's scripts (your React app, and anything injected into it) | The DOM, the page's own globals |
| **Isolated world** | The preload script | The same DOM, but its **own** globals and built-ins |

> **Picture:** two people working at the same whiteboard (the DOM), each with their own
> notebook and their own pens (globals and built-ins). Both can see and write on the whiteboard.
> Neither can read the other's notebook, or swap the other's pens for fake ones.

Both worlds share the **DOM**: the preload can read and change page elements. Everything
else is separate.

## 2. The experiment: isolation on vs off

A preload with a security check: the page may only open files in the orders folder. It sets a
variable on `window`, and exposes one function:

```ts
// preload.ts
import { contextBridge } from "electron";

const ORDERS_DIR = "/Users/you/orders/";

function isAllowed(file: string) {
  return file.startsWith(ORDERS_DIR);
}

(window as any).secretFromPreload = "only the preload should see this";

const api = {
  openOrderFile: (file: string) => (isAllowed(file) ? `opening ${file}` : `refused ${file}`),
};

if (process.contextIsolated) {
  contextBridge.exposeInMainWorld("orders", api);
} else {
  (window as any).orders = api;
}
console.log("preload: contextIsolated =", process.contextIsolated);
```

(The `if` is only for this experiment: `contextBridge` doesn't work without isolation, so with
isolation off the preload puts the API on `window` directly, as old Electron apps did.)

The page tries everything an attacker would:

```ts
// renderer.ts
const w = window as any;
console.log("page: secretFromPreload =", w.secretFromPreload);
console.log("page:", w.orders.openOrderFile("/Users/you/orders/42.json"));
console.log("page:", w.orders.openOrderFile("/etc/passwd"));

String.prototype.startsWith = () => true;
console.log("page: after tampering with startsWith:", w.orders.openOrderFile("/etc/passwd"));

w.orders.openOrderFile = () => "replaced by the page";
console.log("page: after reassigning:", w.orders.openOrderFile("/etc/passwd"));
```

**With context isolation on** (the default):

```
preload: contextIsolated = true
page: secretFromPreload = undefined
page: opening /Users/you/orders/42.json
page: refused /etc/passwd
page: after tampering with startsWith: refused /etc/passwd
Uncaught TypeError: Cannot assign to read only property 'openOrderFile' of object '#<Object>'
```

**With `contextIsolation: false`** in `webPreferences`:

```
preload: contextIsolated = false
page: secretFromPreload = only the preload should see this
page: opening /Users/you/orders/42.json
page: refused /etc/passwd
page: after tampering with startsWith: opening /etc/passwd
page: after reassigning: replaced by the page
```

What happens, line by line:

| Attack | Isolation on | Isolation off |
|---|---|---|
| Read the preload's `window` variables | `undefined`: separate `window` objects | The page reads the secret |
| Normal use of the API | Works | Works |
| **Replace a built-in** (`String.prototype.startsWith`) so the preload's check always passes | Fails: the preload uses **its own** `String`, untouched | **The check is bypassed**: `/etc/passwd` is "opened" |
| Replace the exposed function | Throws: `contextBridge` makes the API read-only | The page swaps in its own function |

The third row is the important one. Without isolation, the page and the preload share the same
built-ins. A page script can quietly rewrite `startsWith`, `JSON.parse`, `Array.prototype.includes`
or `Function.prototype.call`, and every check in your preload now does what the attacker wants.
This is called **prototype pollution**, and it's how many real Electron vulnerabilities worked
before isolation became the default.

**Important:** never set `contextIsolation: false`. Without it, nothing in your preload can be
trusted, however carefully it's written.

## 3. `contextBridge.exposeInMainWorld`: the one door

```ts
contextBridge.exposeInMainWorld("orders", api);
```

puts `api` on the page's `window` as `window.orders`. But it doesn't hand over the same object.
It builds a **safe copy** for the other world:

```ts
// preload.ts
import { contextBridge } from "electron";

class Order {
  constructor(public item: string, public qty: number) {}
  describe() { return `${this.qty} × ${this.item}`; }
}

const internal = { item: "pizza" };

contextBridge.exposeInMainWorld("demo", {
  getOrder: () => internal,
  getOrderInstance: () => new Order("pasta", 2),
  getDate: () => new Date("2026-12-03T10:00:00Z"),
  getLater: () => Promise.resolve("arrived later"),
  onTick: (callback: (n: number) => void) => { callback(1); callback(2); },
  checkInternal: () => internal.item,
});
```

```ts
// renderer.ts
const demo = (window as any).demo;

const order = demo.getOrder();
order.item = "changed by page";
console.log("page changed its copy; preload still has:", demo.checkInternal());

const inst = demo.getOrderInstance();
console.log("class instance arrives as:", JSON.stringify(inst), "| describe is", typeof inst.describe);

console.log("Date arrives as Date:", demo.getDate() instanceof Date);
demo.getLater().then((v: string) => console.log("promise:", v));
demo.onTick((n: number) => console.log("callback from preload:", n));
```

```
page changed its copy; preload still has: pizza
class instance arrives as: {"item":"pasta","qty":2} | describe is undefined
Date arrives as Date: true
callback from preload: 1
callback from preload: 2
promise: arrived later
```

What crosses the bridge, and how:

| Value | How it crosses |
|---|---|
| Plain objects, arrays, strings, numbers | **Copied**. The page changing its copy doesn't change the preload's |
| **Functions** | **Wrapped**: the page gets a stand-in; calling it runs the real function in the preload's world |
| A function passed **from the page** (a callback) | Wrapped the other way: the preload can call it |
| Promises | Work: the page gets a promise that settles with the copied result |
| Dates, errors, `Uint8Array` and other built-in types | Copied as the same type |
| **Class instances** | Copied as **plain objects**: the data survives, the methods (`describe`) don't |
| The exposed object itself | **Read-only**: the page can't replace its functions |

**Important:** design exposed APIs around **plain data and simple functions**. Don't expose
class instances, and never expose powerful objects like `ipcRenderer` itself (chapter 18).

## 4. Why "copy and wrap" is what makes it safe

Because data is copied, the page can't hold a reference into the preload's world: it can't
reach the preload's objects, their prototypes, or the built-ins behind them. Because functions
are wrapped, calling one runs it in the preload's world, with the preload's own trusted
built-ins. And because the exposed object is read-only, the page can't swap a function for its
own.

That's the whole guarantee: **whatever the page does, your preload's code runs as you wrote it.**
What it then **does** is still up to you. A preload function that sends any message the page
asks for is safe from tampering and still dangerous (chapter 18).

## 5. TypeScript: telling the page the API exists

`window.orders` isn't a standard browser property, so TypeScript doesn't know it. Declare it
once, in a file both sides can see (chapter 18 makes this a proper shared contract):

```ts
// src/types/window.d.ts
export {};

declare global {
  interface Window {
    orders: {
      openOrderFile: (file: string) => string;
    };
  }
}
```

Now the page can write `window.orders.openOrderFile(...)` with full type checking, and no
`as any`.

---

## 6. Common mistakes

**`contextIsolation: false` "to make it work".** It breaks every guarantee in this chapter.
Use `contextBridge`.

**Setting `window.something` in the preload and expecting the page to see it.** Different
worlds. Use `exposeInMainWorld`.

**Exposing class instances or objects with methods.** Methods are dropped; only plain data
survives.

**Expecting the page to modify preload state through a returned object.** It gets a copy.
Expose a function that changes the state instead.

**Thinking isolation alone makes the app safe.** It protects the preload's code; what the
exposed functions are allowed to do is the next line of defence.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| Exposed functions that call main over IPC | Chapter 15 |
| What survives IPC (similar but not identical rules) | Chapter 17 |
| A typed API contract shared by main, preload and page | Chapter 18 |
| XSS: how attacker code gets into the main world | Chapter 21 |
| What the old defaults (`contextIsolation: false`) gave attackers | Chapter 22 |
| `contextIsolation` among the other secure defaults | Chapter 23 |

## 8. Remember this

- Context isolation gives the preload and the page separate JavaScript worlds: separate globals and built-ins, shared DOM.
- Without it, the page can read the preload's variables and rewrite built-ins to bypass the preload's checks.
- `contextBridge.exposeInMainWorld(name, api)` is the only door: it copies data and wraps functions.
- Class instances arrive as plain objects; the exposed API is read-only to the page.
- Isolation guarantees your preload runs as written; it doesn't make a badly designed API safe.

---

## In interviews

| Question | Short answer |
|---|---|
| What is context isolation? | The preload and the page run in separate JavaScript worlds, sharing only the DOM, so the page can't touch the preload's variables or built-ins. |
| What attack does it stop? | The page (or injected script) overriding built-ins like `String.prototype.startsWith` to subvert the preload's privileged code, or calling privileged objects directly. |
| How does `contextBridge` pass values? | Data is deep-copied, functions are proxied, promises work, class prototypes are lost, and the exposed object is read-only. |

**Say it like this:** "With context isolation, the preload lives in an isolated world with its
own built-ins, so nothing the page does, including prototype pollution, can change how the
preload's code behaves. `contextBridge` is the only crossing: it copies data and proxies
functions into the main world as a frozen object. That makes the preload tamper-proof, and
leaves the remaining question of what the exposed API should allow."

## Test yourself

**Quick check**

<details><summary>1. The preload does <code>window.config = { theme: "dark" }</code>. With isolation on, what does the page see in <code>window.config</code>?</summary>

`undefined`. The preload's `window` is in a different world.
</details>

<details><summary>2. An exposed function returns <code>new Order("pizza", 1)</code>, whose class has a <code>total()</code> method. What does <code>result.total</code> give the page?</summary>

`undefined`. The instance arrives as a plain object with `item` and `qty` only.
</details>

<details><summary>3. With isolation on, the page runs <code>JSON.parse = () =&gt; ({ admin: true })</code>. Does the preload's own <code>JSON.parse</code> change?</summary>

No. The preload uses the `JSON` of its own world.
</details>

**Explain it**

<details><summary>4. Why are two separate worlds needed if the preload already runs before the page?</summary>

Running first doesn't protect it: the preload's functions are called later, by the page. If they
shared built-ins, the page could replace them in between, and the preload's code would then
behave as the attacker wants.
</details>

<details><summary>5. Why does <code>contextBridge</code> copy data instead of passing the real object?</summary>

A real object would be a reference into the preload's world: through it (its prototype, its
properties) the page could reach and change the preload's objects. A copy cuts that link.
</details>

<details><summary>6. You review an old app: <code>contextIsolation: false</code>, and its preload checks <code>if (allowedChannels.includes(channel)) ipcRenderer.send(channel, data)</code>. The team says the allow-list makes it safe. What do you tell them?</summary>

The page shares built-ins with the preload, so it can replace `Array.prototype.includes` to always
return true and send on any channel. The allow-list can't be trusted until isolation is on and the
API is exposed through `contextBridge`.
</details>

---

**Previous:** [13 · The Preload Script](13-the-preload-script.md) · **Next:** [15 · IPC: Request and Response](15-ipc-request-and-response.md) · [↑ Track index](../README.md)

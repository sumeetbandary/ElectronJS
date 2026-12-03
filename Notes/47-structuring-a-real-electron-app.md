# Structuring a Real Electron App

`Phase 8 · Chapter 47` · `Reading time: ~30 min` · Prereqs: [18 · Designing IPC as an API](18-designing-ipc-as-an-api.md), [19 · State Across Windows](19-state-across-windows.md), [27 · The Security Checklist, End to End](27-the-security-checklist.md), [30 · Files, App Paths and Storing Data](30-files-app-paths-and-storing-data.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** structure an Electron app like a small web system on one machine: **main is the
backend** (services hold the rules, repositories hold the data, IPC handlers are thin controllers),
**the preload is the API gateway**, **the renderer is a React client** that only shows things and
sends requests, and one **shared contract** file keeps all three agreeing on types.

**After this chapter, you can:** lay out the folders of a real Electron app and say what goes in
each · write an IPC handler as a thin controller over a service · keep business rules testable in
plain Node, without Electron · explain why business logic doesn't belong in the renderer · set up
separate TypeScript configs for main, preload and renderer

---

## 1. Why structure matters more here

A small Electron app often starts as one `main.ts` with 40 `ipcMain.handle` calls, each with
validation, SQL and file writes mixed together, and React components that call
`window.api.whatever` from everywhere. It works until:

- a rule (say, "at most 20 of one item") is checked in one window but not another;
- nobody can test anything without starting Electron;
- a security review finds a handler that skipped validation.

> **Picture:** a restaurant. Waiters (renderer) take orders and serve food; they don't cook. The
> pass (preload) is the one hatch where orders go in and plates come out. The head chef (IPC
> handler) checks each ticket and hands it to the right station. The stations (services) know the
> recipes. The pantry (repository) is where ingredients are stored. Nobody walks into the pantry
> from the dining room.

You already know this shape from web backends: routes → controllers → services → repositories.
Electron just runs both ends on one machine.

## 2. The layers

```
src/
├── shared/
│   └── ipc.ts                 ← the contract: channel names, types, the API interface
├── main/
│   ├── main.ts                ← composition root: create everything, wire it, open windows
│   ├── ipc/
│   │   └── orderHandlers.ts   ← controllers: sender check, validation, call service, map errors
│   ├── services/
│   │   ├── orderService.ts    ← business rules; no Electron imports
│   │   └── orderService.test.ts
│   ├── repo/
│   │   └── orderRepo.ts       ← data access: SQLite, files, network
│   └── windows/               ← creating and tracking windows
├── preload/
│   └── preload.ts             ← the gateway: one narrow function per action
└── renderer/
    ├── app.tsx                ← React: components, hooks, view state
    └── index.html
```

| Layer | Its job | Must not |
|---|---|---|
| `shared` | Names and types every side agrees on | Contain code that runs (only constants and types) |
| `main/ipc` (controllers) | Check the sender, validate input, call a service, turn errors into a `Result` | Contain business rules or SQL |
| `main/services` | The rules: what's allowed, what happens next | Import `electron`, know about IPC or windows |
| `main/repo` | Read and write data | Decide rules |
| `main/main.ts` | Build the objects once, connect them, handle app lifecycle | Contain features |
| `preload` | Expose exactly the API in the contract | Contain logic, or forward any channel (chapter 27) |
| `renderer` | Show state, collect input, call the API | Hold the source of truth, enforce rules, touch files |

**The one direction rule:** dependencies point inward. Handlers know services; services know the
repository's interface; nothing in `services` knows about Electron. That's what makes them
testable and swappable.

## 3. The contract, again

Chapter 18's shared file, trimmed:

```ts
// src/shared/ipc.ts
export const Channels = {
  ordersList: "orders:list",
  ordersAdd: "orders:add",
  ordersChanged: "orders:changed",
} as const;

export type Order = { id: number; item: string; qty: number };
export type NewOrder = { item: string; qty: number };
export type Result<T> = { ok: true; value: T } | { ok: false; code: string; message: string };

export interface OrdersApi {
  list(): Promise<Result<Order[]>>;
  add(order: NewOrder): Promise<Result<Order>>;
  onChanged(cb: (orders: Order[]) => void): () => void;
}
```

Main, preload and renderer all import it, so renaming a channel or changing a type breaks the
build in every place that needs updating, instead of failing silently at run time.

## 4. Service and repository: plain TypeScript

```ts
// src/main/repo/orderRepo.ts
export interface OrderRepo {
  all(): Order[];
  insert(order: NewOrder): Order;
}

export function createMemoryOrderRepo(): OrderRepo { /* an array; SQLite in the real app */ }
```

```ts
// src/main/services/orderService.ts
export class DomainError extends Error {
  code: string;
  constructor(code: string, message: string) {
    super(message);
    this.code = code;
  }
}

export function createOrderService(repo: OrderRepo, onChange: (orders: Order[]) => void) {
  return {
    list(): Order[] {
      return repo.all();
    },
    add(input: NewOrder): Order {
      if (input.qty > 20) throw new DomainError("QTY_LIMIT", "At most 20 of one item per order");
      const order = repo.insert(input);
      onChange(repo.all());
      return order;
    },
  };
}
```

What to notice:

1. **No `electron` import.** The service gets what it needs passed in: a repository and an
   `onChange` callback. It doesn't know a broadcast happens through windows. This is
   **dependency injection** in its simplest form: hand an object its collaborators instead of
   letting it create or import them.
2. **The rule lives here, once.** Every window, every future channel, a CLI or a background job
   all go through `add`, so all of them get the 20-item rule.
3. **`DomainError` with a `code`**: an expected business failure, different from a bug.

Because it's plain TypeScript, it tests in plain Node, no Electron, in milliseconds:

```ts
// src/main/services/orderService.test.ts
test("adds an order and reports the change", () => {
  const changes: number[] = [];
  const service = createOrderService(createMemoryOrderRepo(), (o) => changes.push(o.length));
  assert.deepEqual(service.add({ item: "pizza", qty: 2 }), { id: 1, item: "pizza", qty: 2 });
  assert.deepEqual(changes, [1]);
});

test("refuses more than 20 of one item", () => {
  const service = createOrderService(createMemoryOrderRepo(), () => {});
  assert.throws(() => service.add({ item: "pizza", qty: 21 }), DomainError);
});
```

```bash
node --test src/main/services/orderService.test.ts
```

```
✔ adds an order and reports the change (0.468ms)
✔ refuses more than 20 of one item (0.1435ms)
ℹ tests 2
ℹ pass 2
ℹ fail 0
```

(Node 24+ runs `.ts` files directly by stripping the types, for code that uses only erasable
TypeScript, which is why `DomainError` sets `this.code` in the body rather than using a
`constructor(public code…)` shortcut.)

## 5. The handler: a thin controller

```ts
// src/main/ipc/orderHandlers.ts
function parseNewOrder(input: unknown): NewOrder | null {
  if (typeof input !== "object" || input === null) return null;
  const { item, qty } = input as Record<string, unknown>;
  if (typeof item !== "string" || item.trim() === "" || item.length > 100) return null;
  if (!Number.isInteger(qty) || (qty as number) < 1) return null;
  return { item: item.trim(), qty: qty as number };
}

function toResult<T>(fn: () => T): Result<T> {
  try {
    return { ok: true, value: fn() };
  } catch (err) {
    if (err instanceof DomainError) return { ok: false, code: err.code, message: err.message };
    console.error("[orders] unexpected error", err);
    return { ok: false, code: "INTERNAL", message: "Something went wrong" };
  }
}

export function registerOrderHandlers(service: OrderService, isTrustedSender: (e: IpcMainInvokeEvent) => boolean) {
  ipcMain.handle(Channels.ordersAdd, (event, input: unknown): Result<Order> => {
    if (!isTrustedSender(event)) return { ok: false, code: "FORBIDDEN", message: "Untrusted sender" };
    const order = parseNewOrder(input);
    if (!order) return { ok: false, code: "INVALID", message: "item must be text, qty a whole number ≥ 1" };
    return toResult(() => service.add(order));
  });
  // ordersList the same way
}
```

Every handler does the same four steps, in order:

1. **Who's asking?** Sender check (chapter 18).
2. **Is the input the right shape?** Treat it as `unknown`, check it, build a clean value. (A
   schema library like Zod does this with less code.)
3. **Do it.** Call the service.
4. **Answer in the contract's shape.** Expected failures become `{ ok: false, code }`; unexpected
   ones are logged in main and become `INTERNAL`, so the page never sees stack traces or file paths.

Splitting "is it the right shape?" (handler) from "is it allowed?" (service) matters: shape
depends on IPC (input arrives as untrusted data); rules don't.

## 6. Composition root, preload, renderer

```ts
// src/main/main.ts
app.whenReady().then(() => {
  // composition root: build the pieces and wire them together, once
  const repo = createMemoryOrderRepo();
  const orders = createOrderService(repo, (all) => broadcast(Channels.ordersChanged, all));
  registerOrderHandlers(orders, isTrustedSender);
  createMainWindow();
});
```

The **composition root** is the one place that knows every concrete piece. Swap the memory repo for
a SQLite one here, and nothing else changes.

```ts
// src/preload/preload.ts
const orders: OrdersApi = {
  list: () => ipcRenderer.invoke(Channels.ordersList),
  add: (order) => ipcRenderer.invoke(Channels.ordersAdd, order),
  onChanged: (cb) => {
    const listener = (_e: IpcRendererEvent, all: Order[]) => cb(all);
    ipcRenderer.on(Channels.ordersChanged, listener);
    return () => ipcRenderer.removeListener(Channels.ordersChanged, listener);
  },
};
contextBridge.exposeInMainWorld("orders", orders);
```

Typing the object as `OrdersApi` means the preload can't drift from the contract.

The renderer uses only `window.orders`:

```ts
// src/renderer (a plain script for the demo; a React hook in a real app)
const show = (label: string, r: unknown) => console.log(label, JSON.stringify(r));
window.orders.onChanged((all) => console.log("changed:", JSON.stringify(all.map((o) => o.item))));
show("add pizza:", await window.orders.add({ item: "pizza", qty: 2 }));
show("add 21 pasta:", await window.orders.add({ item: "pasta", qty: 21 }));
show("add bad input:", await window.orders.add({ item: "", qty: "lots" } as never));
show("list:", await window.orders.list());
```

```
changed: ["pizza"]
add pizza: {"ok":true,"value":{"id":1,"item":"pizza","qty":2}}
add 21 pasta: {"ok":false,"code":"QTY_LIMIT","message":"At most 20 of one item per order"}
add bad input: {"ok":false,"code":"INVALID","message":"item must be text, qty a whole number ≥ 1"}
list: {"ok":true,"value":[{"id":1,"item":"pizza","qty":2}]}
```

What happened:

1. The pizza went through all four layers; the service's `onChange` broadcast arrived **before**
   the reply to `add`, because main sent the broadcast first, while still inside the handler.
   Don't assume an order between the two; render from the broadcast.
2. 21 pasta passed the handler's shape check but broke the service's rule: `QTY_LIMIT`.
3. Bad input never reached the service: `INVALID`.

In React, wrap the API in a hook so components never call `window.orders` directly:

```tsx
function useOrders() {
  const [orders, setOrders] = useState<Order[]>([]);
  useEffect(() => {
    window.orders.list().then((r) => r.ok && setOrders(r.value)); // load on start (chapter 19)
    return window.orders.onChanged(setOrders);                     // returns the unsubscribe
  }, []);
  return { orders, add: window.orders.add };
}
```

## 7. Why business logic doesn't live in the renderer

| If the rule is in the renderer… | Because… |
|---|---|
| A compromised page skips it | Page code is the attacker's code after an XSS (chapter 22) |
| Two windows can disagree | Each has its own copy (chapter 19) |
| Other entry points miss it | A deep link, a tray menu action or a background sync doesn't go through React |
| It's hard to test | It's mixed with components and needs a browser |

The renderer **may** check input too, for fast feedback ("quantity must be a number"), but that's
for the user's convenience. Main checks again, because main is the one that counts.

## 8. Three TypeScript configs

Each process runs in a different environment, so each needs different type information:

| Config | Includes | `lib` / `types` | Why |
|---|---|---|---|
| `tsconfig.main.json` | `src/main`, `src/shared` | `ES2023`, `types: ["node"]` | Node APIs; **no DOM**, so `document` in main is a compile error |
| `tsconfig.preload.json` | `src/preload`, `src/shared` | `ES2023`, `DOM`, `types: ["node"]` | Bridges both worlds |
| `tsconfig.renderer.json` | `src/renderer`, `src/shared` | `ES2023`, `DOM`, **no `node` types** | `require` or `fs` in the renderer is a compile error |

A root `tsconfig.json` lists the three as `references`. The payoff: mistakes like importing `fs` in
a React component fail at build time, not in a security review. Forge's Vite template starts with
one config; splitting it is a small, valuable change once the app grows.

---

## 9. Common mistakes

**Fat handlers.** Validation, SQL, rules and file writes in one `ipcMain.handle`. Split into
controller, service and repository.

**Services importing `electron`.** Now they can only be tested inside Electron. Inject what they need.

**Rules in React components.** Skippable, duplicated across windows, untestable.

**Components calling `window.api` everywhere.** Wrap it in hooks or a small client module, so one
place handles loading, subscribing and errors.

**Throwing raw errors across IPC.** The page gets "Error invoking remote method…" with internals.
Return a `Result` with a code.

**Creating services inside handlers or modules.** Build them once in the composition root.

**One tsconfig for everything.** DOM types in main, Node types in the renderer; mistakes compile.

---

## 10. How it all connects

| Idea | Where it goes next |
|---|---|
| Testing services in Node and the whole app with Playwright | Chapter 46 |
| Logging in, and where the token service lives | Chapter 48 |
| A sync service between the repo and a backend | Chapter 49 |
| The whole flow of one action, end to end | Chapter 52 |
| Heavy services moved into a utility process | Chapter 20 |

## 11. Remember this

- Main is the backend: handlers (controllers) → services (rules) → repositories (data); the
  preload is the gateway; the renderer is the client.
- Services don't import Electron; they get their collaborators injected, so they test in plain Node.
- Every handler: check sender, validate shape, call service, return a `Result`.
- The composition root in `main.ts` builds and wires everything once.
- Business rules live in main; the renderer may pre-check for UX, never as the real check.
- One shared contract; three tsconfigs so each process only sees its own APIs.

---

## In interviews

| Question | Short answer |
|---|---|
| How would you structure a large Electron app? | Main as backend (IPC handlers as controllers, services, repositories, a composition root), a preload exposing a typed narrow API, a React renderer that only displays and requests, and a shared contract. |
| Where does business logic go, and why? | Main's services: one copy, enforced for every window and entry point, unreachable by page code, testable in Node. |
| How do you test it? | Services and repos with plain Node tests and fakes; handlers by calling them with fake events; the whole app end-to-end with Playwright (chapter 46). |
| Why separate tsconfigs? | Each process has different globals; separate configs make `fs` in the renderer or `document` in main a compile error. |

**Say it like this:** "I treat main as a backend: thin IPC handlers that check the sender, validate
the input and call a service; services hold the rules and have no Electron imports, so I test them
in plain Node; repositories own SQLite and files. Everything is wired once in a composition root.
The preload implements a typed contract shared by all three sides, and the React renderer only
renders state and sends intents, because anything enforced in the page can be skipped."

## Test yourself

**Quick check**

<details><summary>1. Which layer checks "is <code>qty</code> a whole number", and which checks "at most 20 of one item"?</summary>

The handler checks the shape (whole number). The service checks the business rule (at most 20).
</details>

<details><summary>2. What is the composition root?</summary>

The one place (in `main.ts`) that creates the concrete repository, services and handlers and wires
them together.
</details>

<details><summary>3. In the demo, which arrived first in the renderer: the <code>changed</code> broadcast or the reply to <code>add</code>?</summary>

The broadcast, because main sent it during the handler, before returning the reply.
</details>

**Explain it**

<details><summary>4. Why can the order service be tested without Electron?</summary>

It imports no Electron modules: its repository and change callback are passed in. The test passes
a memory repository and a callback that records calls, and runs with `node --test`.
</details>

<details><summary>5. A teammate puts the "at most 20" check in the React form and removes it from main, "since the form already checks". What can go wrong?</summary>

An XSS or any page code can call `orders.add` directly and skip the form; another window or a new
entry point (a tray action, a deep link, a sync job) won't have the check; and the rule now exists
only where it's hardest to test. Keep it in the service; the form check can stay for fast feedback.
</details>

<details><summary>6. Your device-manager app has one 900-line <code>main.ts</code> with handlers that run <code>adb</code>, parse its output, save to SQLite and send events to windows. Describe how you'd restructure it, layer by layer.</summary>

`shared/ipc.ts`: channels, `Device`, `Result`, `DevicesApi`. `main/repo`: a SQLite device-history
repository. `main/services`: an `AdbClient` (spawns `adb`, parses output, no Electron) and a
`DeviceService` (rules: which device is active, what happens on disconnect, when to save), with the
client and repo injected and change events as callbacks. `main/ipc/deviceHandlers.ts`: sender
check, input validation, call the service, return `Result`. `main.ts`: create repo, client and
service, register handlers, connect service events to the broadcaster, create windows. `preload`:
implements `DevicesApi`. `renderer`: a `useDevices` hook and components. Then add Node tests for the
parser and service with a fake `adb` output.
</details>

---

**Previous:** 46 · Testing Electron Apps · **Next:** 48 · Logging In from a Desktop App · [↑ Track index](../README.md)

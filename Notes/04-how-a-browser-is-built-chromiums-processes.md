# How a Browser Is Built: Chromium's Processes

`Phase 0 · Chapter 04` · `Reading time: ~18 min` · Prereqs: [02 · Processes, Threads, and Sending Messages Between Them](02-processes-threads-and-sending-messages.md), [03 · How a Web Page Works](03-how-a-web-page-works.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** Chromium (the engine inside Chrome and Electron) runs one trusted **browser
process** that controls everything, and puts web pages in separate, sandboxed **renderer
processes** that can only ask the browser process for things, by message.

**After this chapter, you can:** name Chromium's main kinds of process and what each does ·
explain the sandbox and why pages run in it · explain why a tab crash doesn't close the browser
· explain why Electron inherits this design

---

## 1. What is Chromium?

**Chromium** is the open-source browser engine Google builds. Chrome is Chromium plus Google's
branding and extras. Microsoft Edge, Brave and Opera are built on Chromium too. And so is
**Electron**: every Electron app contains a copy of Chromium to show its windows.

So the way Chromium is built is the way every Electron app is built. That's why this chapter
comes before Electron itself.

## 2. Why not run everything in one process?

The first browsers ran everything in one process: every tab, the address bar, the network code.
That caused two problems:

1. **One bad page crashed everything.** A page that hit a bug in the engine took down the whole
   browser, with all your other tabs.
2. **One hacked page could read everything.** Browsers have bugs. If a malicious page found a
   bug that let it run its own code, that code lived in the same memory as your banking tab and
   could read it.

Chromium's answer, from its first release in 2008: **split the browser into processes**
(chapter 02), and give the risky parts as little power as possible.

## 3. The processes inside Chromium

> **Picture:** a bank. The **browser process** is the manager's office: it holds the keys and
> the vault. **Renderer processes** are customers at the counter, behind glass: they can see
> and talk, but every real action goes through the clerk, who checks it. The **GPU process**
> is the print shop, and the **network service** is the mail room.

| Process | How many | What it does | Trusted? |
|---|---|---|---|
| **Browser process** | One | The boss: the window frame, address bar and tabs, files, permissions, starting the other processes | **Yes**: it can reach the computer |
| **Renderer process** | One per site (roughly one per tab) | Runs a web page: parses HTML, builds the DOM, runs its JavaScript, lays it out | **No**: sandboxed |
| **GPU process** | One | Draws to the screen using the graphics card | Partly (it's restricted too) |
| **Network service** | One (a "utility" process) | Makes the actual network requests | Partly |
| Other utility processes | Some | Audio, storage, decoding untrusted data | Partly |

You can see them: in Chrome, open **⋮ → More tools → Task manager**. Each tab and extension is
its own row, plus rows for "Browser", "GPU Process" and "Network Service".

**"Roughly one per tab" in more detail:** Chromium uses **site isolation**. Pages from different
**sites** (like `bank.example` and `news.example`) always get different renderer processes,
even inside one tab (an embedded frame from another site gets its own process). Two tabs on the
same site may share one.

## 4. The sandbox: what a renderer can't do

A renderer runs the code of whatever website you visit, so Chromium assumes it might be hostile.
It starts renderers inside a **sandbox**: operating-system rules that take away its powers.

| A sandboxed renderer can | A sandboxed renderer can't |
|---|---|
| Run the page's JavaScript and build its DOM | Open files on disk |
| Send messages to the browser process | Start other programs |
| Receive data the browser process gives it | Open network connections itself |
| | Read other processes' memory |

So when a page does something real ("fetch this URL", "save this download", "use the
microphone"), the renderer **sends a message (IPC) to the browser process**, which checks it
and decides:

1. The page calls `fetch("https://shop.example/menu")`.
2. Its renderer can't touch the network. It sends a message: "please fetch this URL".
3. The network service makes the request, after checks such as whether the page may read the
   answer.
4. The answer is sent back by message, and the page's promise resolves.

**Important:** even if an attacker fully takes over a renderer, they're locked in the sandbox.
To do real harm they need a **second** bug, in the browser process or the operating system. Two
bugs is much harder than one. This idea, layers of defence, comes back in Phase 3.

## 5. Why a tab crash doesn't close the browser

Each renderer is a separate process with its own memory (chapter 02). When one crashes:

1. That process dies. The operating system cleans it up.
2. The browser process notices and shows a sad-face "Aw, Snap!" page in that tab.
3. Every other tab, in its own process, keeps working. Click "Reload" and a fresh renderer
   process starts.

(You can try it: type `chrome://crash` in Chrome's address bar. Only that tab dies.)

The same goes for **hangs**: a page stuck in an endless loop freezes only its own renderer. The
browser offers "Page unresponsive: Wait / Exit page" because the browser process is still free.

## 6. The cost: memory

Each process carries its own copy of some things (its JavaScript engine, its own memory for its
page). So many processes use **more memory** than one. Chromium trades memory for safety and
stability, and limits the cost by sharing a renderer between pages from the same site when it
can.

## 7. Why this matters for Electron

Electron is Chromium plus Node, so it **inherits this whole design**:

| Chromium | Electron (chapter 08) |
|---|---|
| Browser process: trusted, controls everything | **Main process**: your Node.js code, controls the app and its windows |
| Renderer process per page: sandboxed | **Renderer process** per window: your web page, sandboxed |
| Renderer asks the browser process by IPC | Your page asks your main process by IPC (Phase 2) |
| GPU and utility processes | The same, plus your own utility processes (chapter 20) |

The big difference: in Chrome, Google wrote the browser process. In Electron, **you** write the
main process, and you decide what messages it accepts from pages. If you accept a message like
"run this command" from any page, you've thrown away everything the sandbox protects.
Phase 3 is about not doing that.

---

## 8. Common mistakes

**Saying "one process per tab" as the whole truth.** It's one per site, roughly; an embedded
frame from another site gets its own process, and same-site tabs may share.

**Thinking the renderer fetches URLs and reads files itself.** It asks the browser process (or
the network service) by message.

**Thinking the sandbox makes renderer bugs harmless.** It contains them; an attacker still
needs a second bug to escape. In Electron, a careless main process can be that "second bug".

---

## 9. How it all connects

| Idea | Where it goes next |
|---|---|
| Node in the trusted process | Chapter 05 |
| Electron's main and renderer processes | Chapter 08 |
| IPC between page and main | Chapters 15–18 |
| The sandbox setting in Electron | Chapter 23 |
| Utility processes for risky or heavy work | Chapter 20 |
| Memory per process | Chapter 45 |

## 10. Remember this

- Chromium is the engine inside Chrome, Edge and Electron.
- One trusted browser process controls everything; web pages run in separate, sandboxed renderer processes.
- A renderer can't touch files, programs or the network; it asks the browser process by IPC.
- A crash or hang stays in its own renderer, so the rest of the browser keeps working.
- Electron inherits this: main = browser process (your code), renderer = page.

---

## In interviews

| Question | Short answer |
|---|---|
| Why is Chrome multi-process? | Stability (a page crash stays in its process) and security (pages run sandboxed, away from the trusted browser process). |
| What can a renderer process do on its own? | Run its page; anything real (network, files, devices) it must request from the browser process by IPC. |
| How does this map to Electron? | Main process = browser process, renderer process = page, and they talk by IPC. |

**Say it like this:** "Chromium splits into a privileged browser process and sandboxed renderer
processes, one per site. Renderers run untrusted web content and can only ask the browser
process for things over IPC, so a compromised page still needs a sandbox escape to do damage,
and a crash stays in one tab. Electron inherits this exactly, except the browser process, the
main process, is code we write, so the security of the whole app depends on what our main
process agrees to do."

## Test yourself

**Quick check**

<details><summary>1. A page in one Chrome tab runs <code>while (true) {}</code>. Can you still switch to another tab and use it?</summary>

Yes. Only that page's renderer process is stuck; other tabs run in their own processes and the
browser process is free.
</details>

<details><summary>2. A page calls <code>fetch(...)</code>. Which process actually makes the network request?</summary>

Not the renderer. It sends a message, and the network service (a separate process, started by the
browser process) makes the request.
</details>

<details><summary>3. Which Chromium process corresponds to the Electron code that can read files: the browser process or the renderer?</summary>

The browser process. In Electron that's the main process.
</details>

**Explain it**

<details><summary>4. What does the sandbox protect against, and why isn't it the only defence?</summary>

It stops a compromised renderer from touching files, programs or other processes. But the
renderer can still send messages to the browser process; if that process does whatever it's told,
the attacker gets through. So the trusted process must check every request too.
</details>

<details><summary>5. Why does Chromium accept the extra memory cost of many processes?</summary>

Because isolation buys stability (one crash stays contained) and security (an attacker in one
page can't read others' memory), which matter more than memory for a program that runs code from
strangers.
</details>

<details><summary>6. Your Electron app has a window showing your UI and a second window that displays help pages loaded from the internet. If the help site is hacked, what does the multi-process design protect, and what decides whether the attacker can reach the user's files?</summary>

The help window runs in its own sandboxed renderer, so the attacker can't read your UI window's
memory or touch files directly. Whether they reach files depends on what that window's renderer is
allowed to ask your main process for: if your main process accepts "read file" messages from that
window, the sandbox doesn't save you.
</details>

---

**Previous:** [03 · How a Web Page Works](03-how-a-web-page-works.md) · **Next:** [05 · Node.js: What the Main Process Gives You](05-nodejs-what-the-main-process-gives-you.md) · [↑ Track index](../README.md)

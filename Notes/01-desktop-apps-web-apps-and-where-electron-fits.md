# Desktop Apps, Web Apps, and Where Electron Fits

`Phase 0 · Chapter 01` · `Reading time: ~15 min` · Prereqs: none · `Electron 45` · `Created: 2026-12-03`

**In one line:** a desktop app is installed on your computer and can reach its files and devices;
a web app runs inside a browser that keeps it away from them; Electron lets you build the first
kind with the tools of the second.

**After this chapter, you can:** say what makes an app "desktop" and what makes it "web" ·
explain what a browser forbids a page to do, and why · say what problem Electron solves and
name real apps built with it

---

## 1. What is a desktop app?

**A desktop app is a program installed on your computer that runs directly on it.**

> **Picture:** a desktop app is a cook who lives in your house. They can open your fridge, use
> your stove, and work during a power cut of the internet. A web app is a cook on a video call:
> they can tell you what to do, but they can't touch anything in your kitchen.

You download it once, install it, and open it from the Dock, the Start menu or the Applications
folder. Examples: VS Code, Slack's desktop app, Spotify, Figma's desktop app, Microsoft Word,
Calculator.

What a desktop app can do that a website normally can't:

| Ability | Example |
|---|---|
| Read and write any file you let it | VS Code opens a whole project folder and saves files back |
| Work offline | A notes app keeps working on a plane |
| Run other programs | VS Code runs `git` and your terminal |
| Talk to devices | A tool that flashes firmware onto a board over USB |
| Live in the system | A tray icon, a global keyboard shortcut, starting at login |
| Open from a file or a link | Double-clicking a `.psd` opens Photoshop |

**Important:** "desktop" means installed and with access to the computer, not "has a big window".

## 2. What is a web app?

**A web app is a program that runs inside a browser tab, loaded from a server each time.**

Gmail, Google Docs and Figma in the browser are web apps. You don't install them; you open a
URL. The code (HTML, CSS and JavaScript) is downloaded, and the browser runs it.

Their big advantages:

| Advantage | Why |
|---|---|
| Nothing to install | Open a link and you're in |
| Always up to date | The server sends the newest code on every visit |
| Runs everywhere | Any computer or phone with a browser |
| One codebase | The same code runs on Mac, Windows and Linux |

## 3. Why can't a web page read your files?

Because the browser **deliberately stops it**. You visit hundreds of websites you don't trust.
If any one of them could read your Documents folder or run a program, visiting a bad website
would be enough to lose everything.

So the browser runs every page inside a **sandbox**: a locked room where the page can draw on
its tab, talk to its own server and store a little data, and nothing more.

| A web page can | A web page can't |
|---|---|
| Draw in its tab | Read your files by itself (you must pick one in a file dialog) |
| Talk to servers over the network | Run programs on your computer |
| Store small data in the browser | See other tabs or other apps |
| Ask for the camera, with your permission | Open a USB device without asking you (and many browsers don't support it at all) |

**Important:** the sandbox isn't a weakness of the web. It's what makes it safe to click links.
Remember this, because Electron removes part of the sandbox, and Phase 3 is about doing that
safely.

## 4. Native apps: the traditional way to build desktop apps

A **native app** is written with the tools of one operating system:

| Operating system | Native language and UI toolkit |
|---|---|
| macOS | Swift with SwiftUI or AppKit |
| Windows | C# with WinUI or WPF, or C++ |
| Linux | C or C++ with GTK or Qt |

Native apps are fast, small and look exactly like the system. The cost: to ship on all three,
you write (and maintain) the interface **three times**, in three languages, with three teams.

## 5. The problem Electron solves

Most teams already know how to build interfaces with HTML, CSS and JavaScript, and many
already have a web app. They want a desktop app too, on all three systems, without writing the
interface three times.

**Electron** is a framework that lets you do exactly that:

- The **interface** is a web page (HTML, CSS, JavaScript, often React), shown in a window.
- **Behind** the page is a full Node.js program with access to the computer: files, programs,
  devices, the system tray.
- The result is a real, installable app for macOS, Windows and Linux, built from one codebase.

> **Picture:** Electron gives your web app a body. The web page is still the face. Electron
> adds hands (files, programs, devices) and a home address (an installed app with an icon).

Real apps built with Electron: **VS Code**, **Slack**, **Discord**, **Figma's desktop app**,
**Microsoft Teams' original version**, **Notion's desktop app**, **Postman**, **1Password 8**.

How it works inside (a browser engine plus Node, in one program) is chapter 06. Phase 0 teaches
the ideas it's built from first.

## 6. What Electron costs

Electron isn't free. Each app carries its own copy of a browser engine:

| Cost | Why |
|---|---|
| A big download (often 80–150 MB) | Every app ships its own Chromium and Node |
| More memory than a native app | Each window is a browser page with its own process |
| Security work | Web pages that can reach the computer must be locked down (Phase 3) |
| Updates to keep up with | The browser engine inside needs security patches, so you ship updates often |

Teams accept these costs to get one codebase, the web's huge ecosystem, and fast development.
Chapter 51 compares Electron with the alternatives (Tauri, a PWA, native).

## 7. Where Electron fits, in one table

| | Web app | Electron app | Native app |
|---|---|---|---|
| Built with | HTML, CSS, JS | HTML, CSS, JS + Node | Swift, C#, C++ |
| Installed? | No | Yes | Yes |
| Reaches files and devices | Very limited | Yes, through its Node side | Yes |
| One codebase for all systems | Yes | Yes | No |
| Size and memory | Small (the browser is shared) | Large | Smallest |
| Looks like the system | No | Partly | Exactly |

---

## 8. Common mistakes

**Thinking Electron is "a website in a window".** The window shows a web page, but behind it is
a full program with Node's access to the computer. That's the whole point, and the whole risk.

**Thinking the browser sandbox is a limitation to work around.** It's a safety feature. Electron
apps keep the page sandboxed and give it only narrow, chosen abilities (Phase 2).

**Thinking Electron apps are small because web apps are.** Each Electron app brings its own
browser engine.

---

## 9. How it all connects

| Idea | Where it goes next |
|---|---|
| Programs, processes and how they talk | Chapter 02 |
| How a web page works and what it may do | Chapter 03 |
| How Chromium runs pages in separate, sandboxed processes | Chapter 04 |
| The Node side that reaches the computer | Chapter 05 |
| What Electron is, exactly | Chapter 06 |
| Electron vs Tauri vs PWA vs native | Chapter 51 |

## 10. Remember this

- A desktop app is installed and can reach files, programs and devices; a web app runs in a browser's sandbox.
- The sandbox exists so that visiting an untrusted website is safe.
- Native apps are fast and small but need one codebase per operating system.
- Electron = a web page for the interface + Node for the computer, shipped as one installable app.
- The costs: download size, memory, security work, and frequent updates.

---

## In interviews

| Question | Short answer |
|---|---|
| Why would a team choose Electron? | One codebase in web technology for macOS, Windows and Linux, with full access to the computer through Node. |
| What does Electron cost compared with native? | Bigger downloads, more memory, and a browser engine to keep patched. |
| Why can't a normal web page read your files? | The browser sandboxes every page, because you visit pages you don't trust. |

**Say it like this:** "A web app lives in the browser's sandbox, so it can't touch the machine.
A native app can, but you write it once per OS. Electron sits in between: the UI is a web page,
and a Node process behind it reaches files, programs and devices. You get one codebase, and you
pay for it in size, memory, and the job of keeping that web page locked down."

## Test yourself

**Quick check**

<details><summary>1. A user opens a link to a web app. Can that page read <code>~/Documents/passwords.txt</code> without the user doing anything?</summary>

No. The browser's sandbox forbids it. The page can only see a file the user picks in a file
dialog.
</details>

<details><summary>2. Which of these does a team gain by moving from three native apps to one Electron app: smaller downloads, one codebase, or lower memory use?</summary>

One codebase. Downloads get bigger and memory use goes up.
</details>

<details><summary>3. Name the two things Electron combines, in one sentence.</summary>

A web page for the interface, and a Node.js program behind it that can reach the computer.
</details>

**Explain it**

<details><summary>4. Why does the browser sandbox exist, and why does it matter more for Electron than for a website?</summary>

You run pages from strangers, so the browser stops them reaching your computer. An Electron app's
page sits next to code that **can** reach the computer, so if the two aren't kept apart, a bad
page could do anything the app can.
</details>

<details><summary>5. Why does every Electron app download take up so much space?</summary>

Each app ships its own copy of the Chromium browser engine and Node.js, instead of using one
shared browser like websites do.
</details>

<details><summary>6. A company has a web app for managing warehouse barcode scanners. Customers ask for an offline mode and direct USB scanner support. Why might they reach for Electron, and what new job do they take on?</summary>

Electron reuses their existing web interface and adds a Node side that can store data offline
and talk to USB devices, on every operating system. They take on shipping and updating an
installed app, and locking the page down so it can't misuse that access.
</details>

---

**Previous:** none · **Next:** [02 · Processes, Threads, and Sending Messages Between Them](02-processes-threads-and-sending-messages.md) · [↑ Track index](../README.md)

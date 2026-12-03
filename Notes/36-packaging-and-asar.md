# Packaging and asar

`Phase 6 · Chapter 36` · `Reading time: ~20 min` · Prereqs: [12 · Project Tooling](12-project-tooling.md), [26 · Secrets and Local Data](26-secrets-and-local-data.md), [30 · Files, App Paths and Storing Data](30-files-app-paths-and-storing-data.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** packaging copies a whole Electron runtime, renamed as your app, and puts your
built code beside it in one archive called `app.asar`; files that must stay real files (programs
you run, native modules, data you ship) go next to it with `extraResource` or are "unpacked";
almost all of the size is Chromium, not your code.

**After this chapter, you can:** describe what's inside a packaged app, folder by folder ·
explain what asar is, why it exists and what it isn't · ship extra files and find them at run time
with `process.resourcesPath` · explain why native modules and executables must be unpacked · say
where app size comes from and what you can and can't shrink

---

## 1. Package vs make

Two steps, often confused (chapter 12):

| Step | Forge command | Produces |
|---|---|---|
| **Package** | `electron-forge package` | A runnable app folder: `order-board.app` on macOS, a folder with `order-board.exe` on Windows |
| **Make** | `electron-forge make` | **Installers or archives** of that app: DMG or ZIP, Squirrel `Setup.exe`, deb, rpm (chapter 37) |

This chapter is about the first: what the app itself contains.

> **Picture:** a food truck. The truck (Electron: engine, kitchen, generator) is the same for every
> food truck; your menu and recipes (your code) are a small box loaded into it. Packaging is
> painting your name on a truck and loading your box. Making is building the showroom it's sold
> from.

## 2. Inside a packaged app

The Forge + Vite + React app from chapter 12, packaged on macOS (`.app` is a folder that Finder
shows as one icon):

```
order-board.app/Contents/
├── Info.plist              ← the app's name, version, icon, bundle ID
├── MacOS/order-board       ← the Electron executable, renamed
├── Frameworks/
│   ├── Electron Framework.framework   ← Chromium + Node + V8
│   ├── order-board Helper.app         ← (and variants) renderer, GPU, utility processes
│   └── Squirrel.framework, ...        ← auto-update support
├── Resources/
│   ├── app.asar            ← YOUR code
│   ├── electron.icns       ← icon (Electron's default until you set one)
│   └── en.lproj, de.lproj, ...   ← Chromium's translations
└── _CodeSignature/         ← the signature (chapter 38)
```

Sizes:

```
252M  order-board.app
251M  order-board.app/Contents/Frameworks
250M  .../Frameworks/Electron Framework.framework
228K  order-board.app/Contents/Resources/app.asar
```

**Your code is 228 KB of a 252 MB app.** Everything else is the runtime. On Windows it's the same
idea in a different shape: `order-board.exe` and Chromium's DLLs and `.pak` files in one folder,
with `resources\app.asar`.

The Helper apps match chapter 04: each renderer, GPU and utility process is started from a helper
executable, so the OS shows "order-board Helper (Renderer)" in Activity Monitor.

## 3. What asar is

`app.asar` is an **archive**: many files joined into one, with an index at the start, like a
`.zip` without compression.

```bash
npx @electron/asar list out/order-board-darwin-arm64/order-board.app/Contents/Resources/app.asar
```

```
/.vite
/.vite/build
/.vite/build/main.cjs
/.vite/build/preload.cjs
/.vite/renderer
/.vite/renderer/main_window
/.vite/renderer/main_window/assets
/.vite/renderer/main_window/assets/index-B43i0lJt.css
/.vite/renderer/main_window/assets/index-CU5vX4aJ.js
/.vite/renderer/main_window/index.html
/package.json
```

Only eleven entries: Vite **bundled** main, preload and the React renderer (including React itself)
into a few files, so no `node_modules` folder is needed inside. Without a bundler, the asar would
contain your whole production `node_modules`, often thousands of files.

**Why archive at all?**

1. **Speed.** Windows in particular is slow at opening thousands of small files; one file with an
   index is faster to read and to install.
2. **Long paths.** Deep `node_modules` paths can exceed Windows' path limit.
3. **Integrity.** One file can be hashed and checked at start-up (the
   `EnableEmbeddedAsarIntegrityValidation` fuse, chapter 23).

**What it isn't:** encryption or protection. Anyone can list and extract it (chapter 26).

### Reading from the asar at run time

Electron patches Node's `fs`, so your code reads files inside the archive as if it were a folder.
Running the packaged app:

```
[ch36] isPackaged: true
[ch36] __dirname: <resources>/app.asar/.vite/build
[ch36] read own file inside asar: 117 chars
[ch36] write into asar: ENOENT ENOENT, .vite/build/x.txt not found in …/Contents/Resources/app.asar
```

What happens:

1. `__dirname` points **inside** `app.asar`, as if it were a folder.
2. Reading a bundled file works.
3. Writing fails: the archive is read-only. Data goes in `userData` (chapter 30).

## 4. Files that must stay real: `extraResource`

Some files can't live in the archive:

- **Programs you run** (a command-line tool like `adb`, chapter 33). The OS can only start an
  executable that is a real file on disk. (Electron can run one from inside the asar with
  `execFile` by first copying it out to a temporary folder, but that's slow and breaks with code
  signing and antivirus; don't rely on it.)
- **Data files other programs open**, or large files you'd rather stream than load.

Forge's `extraResource` copies them next to `app.asar`:

```ts
// forge.config.ts
packagerConfig: {
  asar: true,
  extraResource: ["./resources/devices.json", "./resources/devtool"],
},
```

```
Resources/
├── app.asar
├── devices.json
├── devtool
└── electron.icns
```

Finding them at run time: `process.resourcesPath` is the `Resources` folder in a packaged app.

```ts
const devices = path.join(process.resourcesPath, "devices.json");
fs.readFileSync(devices, "utf8");
execFileSync(path.join(process.resourcesPath, "devtool"), ["scan"]);
```

```
[ch36] extra resource: <resources>/devices.json {"models":["DX-100","DX-200"]}
[ch36] run tool: tool ran: scan
```

**Development vs packaged:** while developing, `process.resourcesPath` points inside the Electron
binary in `node_modules`, not at your project. So pick the folder once:

```ts
const resourcesDir = app.isPackaged
  ? process.resourcesPath
  : path.join(app.getAppPath(), "resources");
```

(electron-builder calls the same thing `extraResources`, plural, with `from`/`to` entries.)

## 5. Native modules: unpacked

A **native module** (chapter 35) is compiled machine code: a `.node` file that the OS loads like a
library (`better-sqlite3`, `serialport`). The OS can't load a library from inside an archive.

The fix is **unpacking**: those files are stored in a real folder, `app.asar.unpacked`, next to
the archive, and Electron redirects reads of `app.asar/...` to `app.asar.unpacked/...` for them
automatically.

- **Forge:** the `@electron-forge/plugin-auto-unpack-natives` plugin (in the template's
  dependencies) finds `.node` files and unpacks them.
- **Manually:** `packagerConfig.asar: { unpack: "**/*.node" }`; in electron-builder,
  `asarUnpack: ["**/*.node"]`.
- **Bundlers:** Vite can't bundle a `.node` file into JavaScript. Mark native modules as
  `external` in the main build config, so they stay in `node_modules` and get packaged and
  unpacked.

Native modules also must be **compiled for Electron's Node**, not your system Node, and for each
OS and CPU (chapter 35). That's the usual reason a packaged app crashes with "was compiled against
a different Node.js version".

## 6. Where size comes from, and what you can shrink

| Part | Size (macOS arm64, Electron 45) | Can you shrink it? |
|---|---|---|
| Chromium + Node + V8 | ~250 MB unpacked | No; it's the price of Electron |
| Locale `.lproj` / `.pak` files | A few MB | Yes, drop languages you don't support (packager options) |
| Your code | KB to a few MB | Bundle it, don't ship dev dependencies |
| `node_modules` (if not bundled) | Often tens of MB | Bundle, or prune; move build tools to `devDependencies` |
| Native modules, ffmpeg, extra binaries | Varies | Only ship what you use, for the target CPU |

Installers compress, so a 250 MB app is typically around 90–120 MB to download. Auto-update can
download only differences in some setups (chapter 39).

**Important:** when someone asks "why is the app 250 MB for a todo list?", the honest answer is:
each Electron app ships its own browser. That's the main trade-off against Tauri, which uses the
OS's built-in web view (chapter 51).

Things that often bloat an app by accident:

- Packaging without a bundler and with build tools in `dependencies`.
- Shipping the same large asset twice (inside the asar and in `extraResource`).
- Universal macOS builds (Intel + Apple Silicon in one app) are about twice the size; ship per-CPU
  builds if downloads matter.

---

## 7. Common mistakes

**Writing to `__dirname` in the packaged app.** It's inside the read-only asar.

**Running a tool bundled inside the asar.** Put it in `extraResource` and run it from
`process.resourcesPath`.

**Using `process.resourcesPath` during development.** It points into Electron's own folder. Choose
the path with `app.isPackaged`.

**Native module not unpacked or not marked external.** The packaged app can't load it.

**Thinking asar hides your code.** It's an archive anyone can extract.

**Turning asar off to "fix" a path problem.** You lose the speed, the integrity check and the
`OnlyLoadAppFromAsar` fuse. Fix the path instead.

**Putting dev tools in `dependencies`.** Without a bundler, they ship.

---

## 8. How it all connects

| Idea | Where it goes next |
|---|---|
| Running a bundled program from main | Chapter 33 |
| Native modules and rebuilding them | Chapter 35 |
| Turning the packaged app into installers | Chapter 37 |
| Signing the package, and why changing it after breaks the signature | Chapter 38 |
| Shipping new versions | Chapter 39 |
| Why Electron is big compared with Tauri | Chapter 51 |

## 9. Remember this

- Package = a runnable app (the Electron runtime renamed, plus your code). Make = installers.
- Your code lives in `Resources/app.asar`, an archive that `fs` reads like a folder. It's
  read-only and not encrypted.
- Executables and files that must be real go in `extraResource`; find them with
  `process.resourcesPath` when packaged.
- Native `.node` modules are unpacked into `app.asar.unpacked` and must be built for Electron.
- Almost all of an app's ~250 MB is Chromium. Bundle your code, drop unused locales, and keep dev
  tools out to control the rest.

---

## In interviews

| Question | Short answer |
|---|---|
| What is asar? | A simple archive of the app's code, read by Electron's patched `fs` as a folder. It speeds up reading and install, avoids long paths, and enables integrity checks. It isn't encryption. |
| Why must native modules be unpacked? | The OS loads `.node` files as libraries, which must be real files; unpacked files sit in `app.asar.unpacked`. |
| How do you ship a CLI tool with your app? | `extraResource` (Forge) / `extraResources` (builder), then run it from `process.resourcesPath`. |
| Why are Electron apps big? | Each one ships Chromium, Node and V8, about 250 MB unpacked; your code is usually tiny. |

**Say it like this:** "A packaged Electron app is the Electron runtime, renamed and branded, with
our bundled code in `app.asar` in the resources folder. asar is just an archive for faster loads
and integrity checks, not protection. Anything that has to be a real file, like a CLI tool we
spawn, goes in extra resources and is found through `process.resourcesPath`, and native modules
are unpacked so the OS can load them. The size is almost all Chromium, which is the core trade-off
against Tauri."

## Test yourself

**Quick check**

<details><summary>1. In a packaged macOS app, where is <code>app.asar</code>?</summary>

`<App>.app/Contents/Resources/app.asar`.
</details>

<details><summary>2. What does <code>__dirname</code> look like in a packaged app's main process?</summary>

A path inside the archive, like `…/Resources/app.asar/.vite/build`.
</details>

<details><summary>3. What's the name of the folder that holds unpacked files?</summary>

`app.asar.unpacked`, next to `app.asar`.
</details>

**Explain it**

<details><summary>4. Why does the Forge + Vite app's asar have no <code>node_modules</code> folder?</summary>

Vite bundled main, preload and the renderer, including their dependencies like React, into a few
output files. Only those files are packaged. (Native modules marked `external` would be the
exception.)
</details>

<details><summary>5. Your app runs fine with <code>npm start</code> but the packaged version can't find <code>resources/devtool</code>. List two likely causes.</summary>

The file isn't in `extraResource`, so it was never copied next to the asar; or the code builds the
path from the project folder or `__dirname` (which is inside the asar when packaged) instead of
`process.resourcesPath`. Using `process.resourcesPath` during development is the reverse bug.
</details>

<details><summary>6. A device-manager app ships <code>adb</code>, a SQLite native module and 40 MB of device firmware images that are sent to devices during updates. Plan where each goes in the package and how main finds it.</summary>

`adb` (per OS) and the firmware images go in `extraResource`, found via `process.resourcesPath`
(with an `app.isPackaged` switch for development); firmware is streamed from disk, not loaded into
memory. The SQLite module stays out of the Vite bundle (`external`), is rebuilt for Electron, and
is unpacked into `app.asar.unpacked` (auto-unpack-natives plugin). Everything else is bundled into
the asar. The database itself lives in `userData`, never in the package.
</details>

---

**Previous:** 35 · Native Modules · **Next:** 37 · Installers for Each Platform · [↑ Track index](../README.md)

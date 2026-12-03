# Project Tooling

`Phase 1 · Chapter 12` · `Reading time: ~25 min` · Prereqs: [07 · Your First Electron App from a Blank Folder](07-your-first-electron-app-from-a-blank-folder.md), [10 · Windows](10-windows.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** a real Electron project uses a tool like **Electron Forge** to run, build and
package the app, **Vite** to bundle and live-reload each process's code, **TypeScript** for all
three kinds of code (main, preload, renderer), and **React** for the page; this chapter sets that
up and explains every generated file.

**After this chapter, you can:** create a Forge + Vite + TypeScript project and add React ·
explain what each generated file does · explain the dev server vs the packaged files and how
`main.ts` picks one · explain why main, preload and renderer are built separately · compare Forge
with electron-builder

---

> From here on, this track's examples use this setup: TypeScript everywhere, React in the
> renderer. Chapter 07's four hand-written files are still what's underneath.

## 1. Why tooling at all?

Chapter 07's app had no build step: the browser and Node ran your files as written. That stops
working quickly:

| Need | Without tooling | With Forge + Vite |
|---|---|---|
| TypeScript | Nothing runs `.ts` files | Compiled automatically |
| React and npm packages in the page | The page can't `require`; you'd copy files by hand | Bundled into the page |
| Instant feedback | Quit and restart for every change | The page updates on save; main restarts with a keypress |
| Installers for three systems | Hand-assemble app bundles | `npm run make` |

> **Picture:** chapter 07 was cooking at home: you carry each ingredient to the pan yourself.
> Tooling is a restaurant kitchen: a prep station (Vite) chops and portions everything, the
> head chef (Forge) runs service and packs takeaway orders (installers).

## 2. Electron Forge vs electron-builder

Two tools do the "run, package, make installers" job:

| | **Electron Forge** | **electron-builder** |
|---|---|---|
| Who makes it | The Electron team itself | A separate open-source project |
| Scope | Create, run (dev), package, make installers, publish | Package, make installers, publish, and its own auto-updater (`electron-updater`) |
| Dev experience | Built in, with plugins (Vite, webpack) | You bring your own dev setup |
| Configuration | `forge.config.ts`, in code | `electron-builder.yml` or a `build` key in `package.json` |
| Installers | "Makers" per format | Many formats built in, very configurable |

**Decision rule:** reach for **Forge** for a new app (it's the officially recommended tool and
covers the whole life of the project); reach for **electron-builder** when you need one of its
specific installer or update features, or the project already uses it. Many production apps use
each. Chapters 36–39 return to packaging and updates with both in mind.

## 3. Create the project

```bash
npx create-electron-app@latest order-board --template vite --typescript
cd order-board
```

(Older guides say `--template=vite-typescript`; current Forge replies that this template "no
longer exists" and tells you to use `--template vite --typescript` instead.)

It installs Forge 8, Vite, TypeScript and Electron 45, and creates:

```
order-board/
├── forge.config.mts          ← Forge: how to build, package and make installers
├── index.html                ← the page (renderer entry)
├── package.json
├── tsconfig.json             ← TypeScript settings for all code
├── vite.main.config.mts      ← Vite settings for main
├── vite.preload.config.mts   ← Vite settings for preload
├── vite.renderer.config.mts  ← Vite settings for the page
└── src/
    ├── main.ts               ← main process
    ├── preload.ts            ← preload script (empty for now; chapter 13)
    ├── renderer.ts           ← page script
    ├── index.css
    └── declarations.d.ts     ← types for Forge's Vite constants
```

## 4. The important parts of `package.json`

```json
{
  "name": "order-board",
  "main": ".vite/build/main.cjs",
  "scripts": {
    "start": "electron-forge start",
    "package": "electron-forge package",
    "make": "electron-forge make",
    "typecheck": "tsc --noEmit"
  }
}
```

| Field | Meaning |
|---|---|
| `"main": ".vite/build/main.cjs"` | Electron no longer runs your source file; it runs the **built** main file Vite writes |
| `npm start` | Build main and preload, start the Vite dev server for the page, launch Electron |
| `npm run package` | Build everything for production and assemble the app (chapter 36) |
| `npm run make` | Package, then create installers (chapter 37) |
| `npm run typecheck` | Check types with TypeScript; Vite itself only strips types, it doesn't check them |

**Important:** Vite removes TypeScript types without checking them. A type error doesn't stop
`npm start`. Run `npm run typecheck` (or your editor) to actually catch them.

## 5. The generated `main.ts`

```ts
// src/main.ts
import { app, BrowserWindow } from 'electron';
import path from 'node:path';
import started from 'electron-squirrel-startup';

// Handle creating/removing shortcuts on Windows when installing/uninstalling.
if (started) {
  app.quit();
}

const createWindow = () => {
  const mainWindow = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.cjs'),
    },
  });

  if (MAIN_WINDOW_VITE_DEV_SERVER_URL) {
    mainWindow.loadURL(MAIN_WINDOW_VITE_DEV_SERVER_URL);
  } else {
    mainWindow.loadFile(
      path.join(__dirname, `../renderer/${MAIN_WINDOW_VITE_NAME}/index.html`),
    );
  }

  mainWindow.webContents.openDevTools();
};

app.whenReady().then(() => {
  createWindow();
  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) {
      createWindow();
    }
  });
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});
```

You know most of this from chapters 07–10. What's new:

1. **`electron-squirrel-startup`**: on Windows, the Squirrel installer briefly runs your app
   with special arguments to create and remove shortcuts. This check quits straight away in
   that case, so no window flashes up during install (chapter 37).
2. **`preload: path.join(__dirname, 'preload.cjs')`**: the built preload file, next to the
   built main file in `.vite/build/` (chapter 13).
3. **`MAIN_WINDOW_VITE_DEV_SERVER_URL`**: a constant Forge fills in at build time. During
   `npm start` it holds the dev server's address (`http://localhost:5173`), so the window
   loads from Vite and live-reloads. In a packaged app it's empty, so the window loads the
   built `index.html` from disk. `MAIN_WINDOW_VITE_NAME` is the renderer's name (`main_window`)
   from `forge.config.mts`. `declarations.d.ts` tells TypeScript these constants exist.
4. **`openDevTools()`**: opens DevTools on start. Handy while developing; remove it (or wrap
   it in a check) for real builds.

## 6. Dev server vs packaged files

| | `npm start` (development) | Packaged app |
|---|---|---|
| Page comes from | Vite's dev server, `http://localhost:5173` | Built files inside the app, `index.html` + hashed `.js` and `.css` |
| Change the page's code | Updates instantly (hot reload) | Rebuild and repackage |
| Change `main.ts` | Rebuilt automatically; type `rs` in the terminal to restart Electron with it (or set `hotRestart: true` in the Vite plugin's options to restart on every save) | Rebuild and repackage |
| Code | Unminified, with source maps | Minified bundles |

Running `npm start`:

```
[@electron-forge/plugin-vite] target built src/preload.ts
[@electron-forge/plugin-vite] target built src/main.ts
```

then the window opens, and its DevTools console shows `[vite] connecting...` and
`[vite] connected.`: the page has a live connection to the dev server, which is how it knows to
reload when you save. (The terminal also prints Forge's own "Checking your system" lines and
timestamps.)

After `npm run package`, the app's code sits in one archive, `app.asar`. Listing it
(`npx asar list out/order-board-darwin-arm64/order-board.app/Contents/Resources/app.asar`):

```
/.vite
/.vite/build
/.vite/build/main.cjs
/.vite/build/preload.cjs
/.vite/renderer
/.vite/renderer/main_window
/.vite/renderer/main_window/assets
/.vite/renderer/main_window/assets/index-B43i0lJt.css
/.vite/renderer/main_window/assets/index-BSa_bEtG.js
/.vite/renderer/main_window/index.html
/package.json
```

(The `index-…` names contain a hash of the contents, so yours will differ.) No `src/`, no
TypeScript, no `node_modules` for the page: just what each process needs. The whole packaged
app is about 257 MB on disk, almost all of it Electron itself. Chapter 36 explains `asar` and
packaging.

## 7. Why three separate builds?

Main, preload and renderer run in three different environments, so Vite builds each one
differently:

| Code | Runs in | Built as | Why |
|---|---|---|---|
| `main.ts` | Node (main process) | CommonJS `main.cjs`; `electron` and Node's built-ins left as `require` calls | Node loads them at run time; bundling them would break them |
| `preload.ts` | A sandboxed renderer (chapter 13) | One self-contained CommonJS file | A sandboxed preload can only `require("electron")`, nothing else, so everything it uses must be bundled into the file |
| `renderer.ts(x)` | A browser page | Browser JavaScript modules + CSS files | The page is a website; no Node at all |

That's why there are three `vite.*.config.mts` files. They're nearly empty because Forge's Vite
plugin supplies the right settings for each target; you add to them, as with React below.

**TypeScript and the three environments.** The template has **one** `tsconfig.json` for all
three. It works, but it lets you write code that type-checks and then fails at run time, such
as `document` in `main.ts` or `fs` in the renderer. Larger projects split it into three configs
(one per environment, each with only that environment's types) so the compiler catches those
mistakes. Chapter 47 shows that layout.

## 8. Adding React to the renderer

```bash
npm install react react-dom
npm install --save-dev @types/react @types/react-dom @vitejs/plugin-react
```

```ts
// vite.renderer.config.mts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

// https://vitejs.dev/config
export default defineConfig({
  plugins: [react()],
});
```

In `tsconfig.json`, add `"jsx": "react-jsx"` to `compilerOptions`. Then replace `renderer.ts`
with a React entry and a component:

```tsx
// src/renderer.tsx
import { createRoot } from 'react-dom/client';
import { App } from './App';
import './index.css';

createRoot(document.getElementById('root')!).render(<App />);
```

```tsx
// src/App.tsx
import { useState } from 'react';

export function App() {
  const [orders, setOrders] = useState<string[]>([]);

  return (
    <main>
      <h1>Order Board</h1>
      <button onClick={() => setOrders([...orders, `Order ${orders.length + 1}`])}>Add order</button>
      <ul>
        {orders.map((order) => (
          <li key={order}>{order}</li>
        ))}
      </ul>
    </main>
  );
}
```

```html
<!-- index.html -->
<!doctype html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="Content-Security-Policy" content="default-src 'self'; style-src 'self' 'unsafe-inline'" />
    <title>Order Board</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/renderer.tsx"></script>
  </body>
</html>
```

`npm run typecheck` passes, and `npm start` shows the Order Board with a working "Add order"
button.

**Why `style-src 'self' 'unsafe-inline'`?** With chapter 07's strict `default-src 'self'`,
DevTools shows this error during `npm start`:

```
Applying inline style violates the following Content Security Policy directive 'default-src 'self''. Either the 'unsafe-inline' keyword, a hash ('sha256-4rV+3FouP5sF2gZI9FmPVW4TDHKi4CIoejTmX/NYNGo='), or a nonce ('nonce-...') is required to enable inline execution. Note also that 'style-src' was not explicitly set, so 'default-src' is used as a fallback. The action has been blocked.
```

In development, Vite injects your CSS as inline `<style>` tags, which a strict policy blocks.
Allowing inline **styles** is a small, common relaxation; scripts stay restricted to your own
files, which is what matters most. Chapter 23 tightens the policy for packaged builds.

---

## 9. Common mistakes

**Assuming Vite checks types.** It doesn't. Run `tsc --noEmit`.

**Editing files in `.vite/` or `out/`.** They're build output, overwritten every build.

**Using `require("some-package")` in the preload.** A sandboxed preload can only require
`electron`; bundle what you need (Vite does it if you `import` it).

**Leaving `openDevTools()` in production builds.** Users get DevTools on every launch.

**Fixing the CSP error by deleting the CSP.** Relax only what's needed (inline styles), keep
scripts strict.

**Copying `--template=vite-typescript` from old guides.** Use `--template vite --typescript`.

---

## 10. How it all connects

| Idea | Where it goes next |
|---|---|
| `preload.ts` and the sandboxed preload environment | Chapter 13 |
| Typed IPC shared between main, preload and renderer | Chapter 18 |
| The Content Security Policy in depth | Chapters 21 and 23 |
| Fuses in `forge.config.mts` | Chapter 23 |
| `asar`, packaging, app size | Chapter 36 |
| Makers and installers, Squirrel | Chapter 37 |
| Project layout with three tsconfigs | Chapter 47 |

## 11. Remember this

- Forge runs, builds and packages the app; Vite bundles each process's code; TypeScript everywhere; React in the page.
- `package.json` `"main"` points at the **built** main file, `.vite/build/main.cjs`.
- In dev the window loads Vite's dev server URL; packaged, it loads built files. `MAIN_WINDOW_VITE_DEV_SERVER_URL` decides.
- Main, preload and renderer are built separately because they run in Node, a sandboxed preload, and a browser page.
- Vite strips types without checking them: run `npm run typecheck`.

---

## In interviews

| Question | Short answer |
|---|---|
| Electron Forge vs electron-builder? | Forge is the Electron team's all-in-one tool (create, dev, package, make, publish); electron-builder is a packaging/installer tool with its own updater. Forge for new projects, builder for its specific features. |
| How does the window load code in dev vs production? | Dev: the Vite dev server URL, for hot reload. Production: the built HTML from inside the app. |
| Why are main, preload and renderer built separately? | They run in different environments (Node, sandboxed preload, browser), so each needs a different bundle format. |

**Say it like this:** "I use Forge with the Vite plugin: Vite builds three targets (main as
CommonJS for Node, the preload as a single self-contained bundle because the sandboxed preload
can only require `electron`, and the renderer as a normal web bundle), while Forge runs dev,
packages into an asar, and makes installers. In dev the window points at Vite's dev server; in
production at the built files. And I run `tsc` separately, because Vite only strips types."

## Test yourself

**Quick check**

<details><summary>1. You change <code>App.tsx</code> during <code>npm start</code>. What do you need to do to see it?</summary>

Nothing: the page updates through the Vite dev server.
</details>

<details><summary>2. You change <code>main.ts</code> during <code>npm start</code>. What do you need to do?</summary>

Restart Electron: type `rs` in the terminal (or stop and run `npm start` again). Main only reads its
code at startup.
</details>

<details><summary>3. <code>App.tsx</code> has a type error, but <code>npm start</code> runs fine. Why?</summary>

Vite strips types without checking them. Only `tsc` (`npm run typecheck`) or the editor reports
type errors.
</details>

**Explain it**

<details><summary>4. What does <code>MAIN_WINDOW_VITE_DEV_SERVER_URL</code> do, and why does the code check it?</summary>

Forge sets it to the Vite dev server's address during development and leaves it empty when
packaging. The check makes one `main.ts` load the live dev server while developing and the built
files in the packaged app.
</details>

<details><summary>5. Why must the preload be bundled into one file, while main can leave <code>require("node:fs")</code> in place?</summary>

Main runs in full Node, which can load modules at run time. A sandboxed preload can only
`require("electron")`, so any other code it uses must already be inside its own file.
</details>

<details><summary>6. A teammate added a strict CSP and now, in dev, the page has no styling and DevTools shows "Applying inline style violates the following Content Security Policy directive". Their fix is to remove the CSP. What do you suggest instead, and why?</summary>

Keep the CSP and allow inline styles only: `style-src 'self' 'unsafe-inline'`, because Vite injects
CSS as inline style tags in development. Removing the whole policy would also allow injected
scripts, which the CSP exists to stop.
</details>

---

**Previous:** [11 · Two Event Loops](11-two-event-loops.md) · **Next:** [13 · The Preload Script](13-the-preload-script.md) · [↑ Track index](../README.md)

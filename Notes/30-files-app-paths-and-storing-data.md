# Files, App Paths and Storing Data

`Phase 4 · Chapter 30` · `Reading time: ~25 min` · Prereqs: [09 · The App Lifecycle](09-the-app-lifecycle.md), [18 · Designing IPC as an API](18-designing-ipc-as-an-api.md), [26 · Secrets and Local Data](26-secrets-and-local-data.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** a desktop app keeps its data in the folder the operating system gives it
(`app.getPath("userData")`), never next to its own code; small settings go in a JSON file written
safely (write a temporary file, then rename), larger structured data goes in SQLite, and all of
it is read and written by **main**, with the renderer asking through IPC.

**After this chapter, you can:** find the right folder for each kind of file on macOS, Windows and
Linux · explain why the app's own folder is the wrong place for data · read and write a settings
file that survives a crash mid-write · store records in SQLite from main · let the user pick files
without giving the page file-system access

---

## 1. Where does an app keep its stuff?

A web app keeps data on a server. A desktop app keeps it **on the user's computer**, and every
operating system has rules about where.

> **Picture:** a hotel. Your app's code is the hotel building: the guest doesn't change it, and
> on some systems it's locked (Windows `Program Files` needs admin rights; a macOS `.app` is
> signed, and changing it breaks the signature). Each guest gets **a room** for their things.
> `app.getPath("userData")` is that room.

So the rule: **never write into the app's own folder.** `__dirname` in a packaged app is inside
`app.asar` (chapter 36), which is read-only, and the folder around it may be shared by every user
of the machine.

## 2. `app.getPath`: the OS's answer for each kind of file

`app.getPath(name)` returns the right folder for the current OS and user. On macOS, for an app
named `order-board`:

```js
// main.js
app.setName("order-board");
app.whenReady().then(() => {
  for (const n of ["home", "appData", "userData", "sessionData", "logs", "temp", "downloads", "documents", "exe"]) {
    console.log(n.padEnd(11), app.getPath(n).replace(app.getPath("home"), "~"));
  }
});
```

```
home        ~
appData     ~/Library/Application Support
userData    ~/Library/Application Support/order-board
sessionData ~/Library/Application Support/order-board
logs        ~/Library/Logs/order-board
temp        /var/folders/5m/hth_bxb92jn5nhvgt499t1k00000gn/T/
downloads   ~/Downloads
documents   ~/Documents
exe         …/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron
```

| Name | What it's for | Windows | Linux |
|---|---|---|---|
| `appData` | Parent of every app's data folder | `C:\Users\<you>\AppData\Roaming` | `~/.config` (or `$XDG_CONFIG_HOME`) |
| `userData` | **Your app's data**: settings, database, saved tokens | `appData\<app name>` | `~/.config/<app name>` |
| `sessionData` | Chromium's cookies, cache, `localStorage` (same as `userData` unless you change it) | | |
| `logs` | Your log files | `userData\logs` | `userData/logs` |
| `temp` | Scratch files the OS may delete | `%TEMP%` | `/tmp` |
| `documents`, `downloads`, `desktop` | The **user's** folders: only for files the user asked to save there | | |
| `exe` | The running executable | | |

What happens with the name:

1. `userData` ends in your app's **name**, which comes from `productName` (or `name`) in
   `package.json`. During development with plain `electron .` it may be `Electron` unless you set
   it.
2. **Changing the name later moves the folder**, and existing users seem to lose their data.
   Pick it once; if you must change it, migrate the old folder on first launch.
3. Call `app.setPath("userData", ...)` only before `ready`, and only for a real reason (a
   "portable" build that keeps data next to the exe on a USB stick, or tests that need a fresh
   folder each run).

**Also useful:** `app.isPackaged` (`false` while developing) and `app.getAppPath()` (the folder or
asar your code is in), for **reading** your own bundled files.

## 3. A settings file that survives a crash

Settings are small: a theme, a font size, the last window position. A JSON file in `userData` is
enough. The interesting part is what happens when something goes wrong.

```js
// main.js
const fs = require("node:fs/promises");
const path = require("node:path");

const SETTINGS = path.join(app.getPath("userData"), "settings.json");
const DEFAULTS = { theme: "light", fontSize: 14 };

async function readSettings() {
  try {
    return { ...DEFAULTS, ...JSON.parse(await fs.readFile(SETTINGS, "utf8")) };
  } catch (err) {
    if (err.code === "ENOENT") return { ...DEFAULTS };            // first run
    if (err instanceof SyntaxError) {                              // damaged file
      console.log("corrupt settings, using defaults:", err.message);
      return { ...DEFAULTS };
    }
    throw err;                                                     // anything else is a real problem
  }
}

async function writeSettings(settings) {
  const tmp = SETTINGS + ".tmp";
  await fs.writeFile(tmp, JSON.stringify(settings, null, 2));
  await fs.rename(tmp, SETTINGS);
}
```

```js
console.log("first run:", await readSettings());
await writeSettings({ ...(await readSettings()), theme: "dark" });
console.log("after save:", await readSettings());
await fs.writeFile(SETTINGS, '{"theme": "da');   // simulate a crash halfway through a plain write
console.log("after crash mid-write:", await readSettings());
```

```
first run: { theme: 'light', fontSize: 14 }
after save: { theme: 'dark', fontSize: 14 }
corrupt settings, using defaults: Unterminated string in JSON at position 13 (line 1 column 14)
after crash mid-write: { theme: 'light', fontSize: 14 }
```

What happens:

1. **First run:** the file doesn't exist (`ENOENT`), so defaults are used. Not an error.
2. **`{ ...DEFAULTS, ...saved }`:** when a new version of the app adds a setting, older files
   don't have it; spreading the defaults first fills it in.
3. **Writing:** `writeFile` straight onto `settings.json` truncates the file first, then writes.
   If the app crashes or power goes in between, the file is half-written: the third line shows
   what reading that looks like. Writing to `settings.json.tmp` and then **renaming** it over the
   real file avoids that: on the same disk, a rename is atomic, meaning it either fully happens or
   doesn't. The real file is always either the old version or the new one.
4. **Damaged file:** the app still starts, with defaults, instead of crashing on launch forever.

**Important:** two saves at the same time can still race (chapter 19). Keep settings in main as
the single copy, apply changes as intents, and write from one place. Libraries like `electron-store`
do the same things (defaults, atomic writes, a schema); fine to use once you know what they do.

## 4. Bigger data: SQLite

When you have records (orders, notes, a device history) that you search, filter and update one at
a time, rewriting a whole JSON file on every change gets slow and fragile. Use a database file.

**SQLite** is a whole SQL database in one file, with no server. It's what browsers, phones and
most desktop apps use. Node 24 (inside Electron 45) has one built in, `node:sqlite`:

```js
// main.js
const { DatabaseSync } = require("node:sqlite");

const db = new DatabaseSync(path.join(app.getPath("userData"), "orders.db"));
db.exec(`CREATE TABLE IF NOT EXISTS orders (
  id INTEGER PRIMARY KEY, item TEXT NOT NULL, qty INTEGER NOT NULL)`);

const insert = db.prepare("INSERT INTO orders (item, qty) VALUES (?, ?)");
insert.run("pizza", 2);
insert.run("pasta", 1);

console.log(db.prepare("SELECT id, item, qty FROM orders WHERE qty >= ?").all(1));
```

```
rows: [{"id":1,"item":"pizza","qty":2},{"id":2,"item":"pasta","qty":1}]
```

What happens:

1. `new DatabaseSync(file)` opens (or creates) the database file in `userData`.
2. `CREATE TABLE IF NOT EXISTS` sets up the table the first time; later runs skip it. Real apps
   keep a schema version and run **migrations** when an update changes the tables.
3. `prepare` + `?` placeholders pass values separately from the SQL, so a value like
   `"'); DROP TABLE orders; --"` is stored as text, never run as SQL (SQL injection, the same idea
   as XSS).
4. `DatabaseSync` is **synchronous**: each call blocks main until it finishes. For small queries
   that's microseconds. For big imports or reports, run the database in a utility process
   (chapter 20) so main's event loop stays free (chapter 11).

The widely used alternative is `better-sqlite3`, also synchronous and very fast, but it's a
**native module**: it must be rebuilt for Electron's Node and unpacked from the asar when packaged
(chapters 35 and 36). `node:sqlite` avoids that.

## 5. The renderer never touches files

The page asks; main decides and does the work (chapters 18 and 27):

```ts
// main
ipcMain.handle("settings:get", () => settings);
ipcMain.handle("settings:set", async (_e, key: string, value: unknown) => {
  if (!(key in DEFAULTS)) return { ok: false, code: "UNKNOWN_SETTING" };
  settings = { ...settings, [key]: value };
  await writeSettings(settings);
  broadcast("settings:changed", settings);
  return { ok: true };
});
```

### When the user picks a file

For "Open…" and "Save as…", **the user** chooses the path in a native dialog run by main
(chapter 28); the page never sends a path:

```ts
// main
ipcMain.handle("orders:export", async (event) => {
  const win = BrowserWindow.fromWebContents(event.sender)!;
  const { canceled, filePath } = await dialog.showSaveDialog(win, {
    defaultPath: path.join(app.getPath("documents"), "orders.csv"),
    filters: [{ name: "CSV", extensions: ["csv"] }],
  });
  if (canceled || !filePath) return { ok: false, code: "CANCELLED" };
  await fs.writeFile(filePath, toCsv(listOrders()));
  return { ok: true };
});
```

The page calls `orders.export()` with no arguments. An XSS can make the dialog appear, but can't
choose where anything is written.

### Reading big files

`fs.readFile` loads the whole file into memory. For a 2 GB log, use a stream
(`fs.createReadStream`) and process it in pieces, ideally in a utility process, and send the
renderer only what it shows (a page of lines, a summary).

---

## 6. Common mistakes

**Writing next to the app's code** (`path.join(__dirname, "data.json")`). Read-only inside asar,
and shared or protected outside it. Use `userData`.

**Hard-coding `~/Library/...` or `C:\Users\...`.** Use `app.getPath`, which is right on every OS.

**Writing the settings file in place.** A crash leaves half a file. Write a temp file, then rename.

**Crashing on a damaged settings file.** Fall back to defaults and log it.

**Renaming the app without migrating `userData`.** Every user appears to lose their data.

**The page sending file paths to main.** Paths come from main's own folders or from a dialog the
user answered.

**Big synchronous database work on main.** It freezes every window; move it to a utility process.

**Storing tokens in the settings file.** They belong in `safeStorage` (chapter 26).

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| Open and save dialogs | Chapter 28 |
| Native modules like `better-sqlite3` | Chapter 35 |
| asar: why `__dirname` is read-only when packaged | Chapter 36 |
| Writing logs to the `logs` folder | Chapter 43 |
| Services and repositories in a layered app | Chapter 47 |
| Local data that syncs with a backend | Chapter 49 |

## 8. Remember this

- Data goes in `app.getPath("userData")`, never in the app's own folder.
- `app.getPath` knows each OS's folders; `userData` is named after the app, so don't rename it
  casually.
- Settings: defaults merged with the saved file; write a temp file then rename (atomic); survive a
  damaged file.
- Records: SQLite (`node:sqlite`, or `better-sqlite3` as a native module), with `?` placeholders and
  migrations; heavy work off main.
- The renderer never sends paths; main uses its own folders or a dialog the user answered.

---

## In interviews

| Question | Short answer |
|---|---|
| Where should an Electron app store user data? | `app.getPath("userData")`: `~/Library/Application Support/<app>` on macOS, `%APPDATA%\<app>` on Windows, `~/.config/<app>` on Linux. |
| Why not next to the app? | Inside asar it's read-only; Program Files needs admin; changing a signed bundle breaks the signature; it's shared across users. |
| How do you write a file without corrupting it on a crash? | Write to a temp file in the same folder, then rename over the original; rename is atomic. |
| What would you use for structured local data? | SQLite in `userData`, accessed from main (or a utility process for heavy work), with parameterised queries and migrations. |
| How does the renderer save a file? | It asks main through a narrow IPC call; main shows a save dialog and writes to the path the user picked. |

**Say it like this:** "All persistent data lives under `userData`, which `app.getPath` resolves
per OS, and only main touches the file system. Settings are a JSON file merged over defaults and
written atomically with temp-file-and-rename, so a crash can't corrupt it. Records go in SQLite
with parameterised queries and versioned migrations, and anything heavy runs in a utility process
so the main event loop stays free. The renderer never sends a path; for exports main shows a save
dialog and writes where the user chose."

## Test yourself

**Quick check**

<details><summary>1. On macOS, for an app named <code>order-board</code>, where is <code>userData</code>?</summary>

`~/Library/Application Support/order-board`.
</details>

<details><summary>2. What error code does <code>fs.readFile</code> give when the settings file doesn't exist yet?</summary>

`ENOENT`.
</details>

<details><summary>3. Why do the queries use <code>?</code> instead of building the SQL string with the values?</summary>

Placeholders send values separately from the SQL, so a value can never be run as SQL (prevents SQL
injection).
</details>

**Explain it**

<details><summary>4. Why does writing to a temp file and renaming it protect the settings, when writing directly doesn't?</summary>

Writing directly empties the file and then fills it; a crash in between leaves a half-written file.
With a temp file, the real file isn't touched until the rename, and a rename on the same disk
either happens completely or not at all, so the real file is always a complete old or new version.
</details>

<details><summary>5. Your app shipped as "Order Board" and you rename it "OrderPro" in <code>package.json</code>. Users update and report all their data is gone. What happened, and how do you fix it?</summary>

`userData` is named after the app, so the new version looks in a new, empty folder; the old data
is still in the old one. Fix: on first launch of the new version, if the new folder is empty and
the old one exists, move or copy the old folder's contents across (or set `userData` to the old
path explicitly before `ready`).
</details>

<details><summary>6. A device-manager app records every reading from a connected device, about 50 per second, and has a screen showing the last 24 hours as a chart. Design where the data lives and who reads and writes it.</summary>

Store readings in SQLite in `userData`, not JSON (too many small writes; queries by time range).
Writing 50 rows a second and querying a day of data shouldn't run on main's event loop, so a utility
process owns the database: it receives readings (from main or directly from the device code), writes
them in batches inside a transaction, and answers "last 24 hours, downsampled to N points" queries.
The renderer asks through a narrow API (`readings.range(from, to)`) and gets only the points it
draws, not every row. Old rows are deleted on a schedule so the file doesn't grow forever.
</details>

---

**Previous:** 29 · Tray, Notifications, Shortcuts and the Clipboard · **Next:** 31 · Deep Links and File Associations · [↑ Track index](../README.md)

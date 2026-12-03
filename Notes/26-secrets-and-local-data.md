# Secrets and Local Data

`Phase 3 · Chapter 26` · `Reading time: ~20 min` · Prereqs: [22 · The Electron Threat Model](22-the-electron-threat-model.md), [23 · Secure Defaults](23-secure-defaults.md) · `Electron 45` · `Created: 2026-12-03`

**In one line:** everything you ship inside a desktop app is readable by anyone who installs it,
so **no shared secret may ship in the app**; secrets that belong to **this user** (their login
token) are stored encrypted with `safeStorage`, which uses the operating system's keychain, and
are only ever handled in main.

**After this chapter, you can:** show why `asar` hides nothing · decide which secrets may live in
an app and which must stay on a server · store a user's token with the async `safeStorage` API ·
explain what `safeStorage` does and doesn't protect against · keep tokens out of the renderer

---

## 1. Your app is in the user's hands

A web app's code runs on your server, behind a locked door. A desktop app's code is **copied onto
every user's computer**. They can open it, read it, run it under a debugger, and change it.

> **Picture:** a restaurant's recipe vs a cake you sell in a box. The recipe stays in the
> kitchen; nobody sees it. The cake goes home with the customer, who can take it apart crumb by
> crumb. Everything inside your desktop app is the cake.

### asar is packing, not encryption

The packaged app keeps its code in `app.asar` (chapter 36). It's one file that holds many, like a
`.zip` without compression. Anyone can open it with the official tool:

```js
// src/config.js, packed into app.asar
module.exports = { API_KEY: "sk-demo-1234567890abcdef" };
```

```bash
npx @electron/asar list app.asar
npx @electron/asar extract-file app.asar config.js
cat config.js
```

```
/config.js
/main.js
module.exports = { API_KEY: "sk-demo-1234567890abcdef" };
```

Even without the tool, the text is sitting in the file: `strings app.asar | grep sk-demo` prints
the same line. Minifying or obfuscating the code only slows someone down by minutes.

**Important:** treat every string in your app, including `.env` values bundled at build time, as
public.

## 2. Two kinds of secret

| Kind | Example | Where it lives |
|---|---|---|
| **App secret**: the same for every user | A payment provider's secret key, a database password, an OpenAI API key, a signing key | **Never in the app.** On your backend. The app calls your backend, which uses the secret. |
| **User secret**: belongs to this user | Their login token, refresh token, a key they pasted in | On their machine, **encrypted with `safeStorage`**, handled only in main |
| Not a secret | A public API's client ID, a Stripe *publishable* key, your backend's URL | Fine to ship; designed to be public |

If an app secret ships, one person extracts it and everyone using your account (or your bill)
pays for it. Rotating it means a new release that every user must install.

**The fix is always the same:** a small backend endpoint. The app sends "summarise this text" to
your server, with the user's own login token; your server checks the user, adds the real API key,
and calls the provider.

**OAuth note:** a desktop app can't keep an OAuth *client secret* either. That's why desktop and
mobile apps use the "public client" flow with PKCE (chapter 48).

## 3. `safeStorage`: encryption the OS looks after

To encrypt a token you need a key, and a key stored next to the data protects nothing. The OS
already has a safe place for keys:

| OS | Where `safeStorage`'s key lives |
|---|---|
| macOS | The **Keychain**, readable only by your signed app (other apps trigger a prompt) |
| Windows | **DPAPI**, tied to the Windows user account |
| Linux | The **secret service** (GNOME Keyring or KWallet), if the desktop has one |

`safeStorage` encrypts a string with that key and gives you bytes to store anywhere. It's
available in main only.

In Electron 45, use the **async** methods. The older sync ones (`encryptString`,
`decryptString`) block main while the OS is asked for the key, which on some systems can
show a prompt and freeze every window (chapter 11).

```js
// main.js
const { app, safeStorage } = require("electron");
const fs = require("node:fs/promises");
const path = require("node:path");

const TOKEN_FILE = () => path.join(app.getPath("userData"), "session.bin");

async function saveToken(token) {
  if (!(await safeStorage.isAsyncEncryptionAvailable())) {
    throw new Error("No OS encryption available");
  }
  const encrypted = await safeStorage.encryptStringAsync(token);
  await fs.writeFile(TOKEN_FILE(), encrypted);
}

async function loadToken() {
  try {
    const encrypted = await fs.readFile(TOKEN_FILE());
    const { result, shouldReEncrypt } = await safeStorage.decryptStringAsync(encrypted);
    if (shouldReEncrypt) await saveToken(result);
    return result;
  } catch (err) {
    if (err.code === "ENOENT") return null; // never logged in
    throw err;
  }
}
```

Using it:

```js
console.log("before save:", await loadToken());
await saveToken("demo-token-8f2a91");

const raw = await fs.readFile(TOKEN_FILE());
console.log("file:", path.relative(app.getPath("home"), TOKEN_FILE()));
console.log("file has", raw.length, "bytes, starts with", JSON.stringify(raw.subarray(0, 3).toString()),
  "| contains token text?", raw.includes("demo-token"));

console.log("after load:", await loadToken());
```

```
before save: null
file: Library/Application Support/token-demo/session.bin
file has 35 bytes, starts with "v10" | contains token text? false
after load: demo-token-8f2a91
```

What happens:

1. `isAsyncEncryptionAvailable()` checks the OS can give a key. On Linux with no keyring it may
   not; then decide: refuse to remember the login, or warn the user.
2. `encryptStringAsync` returns a `Buffer`. The file holds a version marker (`v10`) and
   ciphertext; the token text is nowhere in it.
3. `app.getPath("userData")` is the app's own data folder (chapter 30), the right place for it.
4. `decryptStringAsync` returns `{ result, shouldReEncrypt }`. `shouldReEncrypt` is `true` when
   the OS key has changed or a better scheme is available; save it again so it stays current.
5. Feeding it bytes that weren't encrypted by it throws
   `Error while decrypting the ciphertext provided to safeStorage.decryptStringAsync.`
   Treat that as "logged out": delete the file and ask the user to sign in again.

### What it protects against, and what it doesn't

| Threat | Protected? |
|---|---|
| Someone copies the file (a backup, a synced folder, a stolen disk image) | **Yes**: without the OS key it's useless |
| Another user account on the same computer | **Yes** |
| Another app running as the same user | **Partly**: macOS ties the key to your app's signature; Windows DPAPI and Linux keyrings generally let any program of that user decrypt |
| Malware running as the user, or your own compromised app | **No**: it can just ask your app, or the OS, while the user is logged in |
| An XSS in your renderer | **Depends on you**: safe only if the token never goes to the renderer |

**Important:** `safeStorage` protects data **at rest**. It doesn't make a compromised machine
safe, and nothing in an app can.

## 4. Keep the token in main

If the renderer holds the token (in `localStorage`, a React state, a cookie it can read), any XSS
can send it to an attacker. Keep it in main and make the network calls there:

```ts
// main: the token never leaves this process
ipcMain.handle("orders:list", async () => {
  const token = await loadToken();
  if (!token) return { ok: false, code: "NOT_LOGGED_IN" };
  const res = await fetch("https://api.example.com/orders", {
    headers: { Authorization: `Bearer ${token}` },
  });
  return { ok: true, orders: await res.json() };
});
```

The renderer asks for orders; it never sees the token. An attacker with XSS can still call
`orders.list()` while the app is open (chapter 22 is honest about that), but can't take the token
away and use it for a month.

### Where other data goes

| Data | Store it |
|---|---|
| Login and refresh tokens, passwords the user saved | `safeStorage`, file in `userData`, handled in main |
| Settings (theme, window size) | Plain JSON in `userData` (chapter 30) |
| The user's business data (orders, notes) | Files or SQLite in `userData`; encrypt the database only if the threat needs it |
| Anything in `localStorage` | Assume page script, and so any XSS, can read it |
| Logs | Never write tokens, passwords or full personal data into them |

## 5. What must never ship

Before every release, check the packaged app (`npx @electron/asar list` on it):

- `.env` files, and any build step that inlines environment variables into the bundle
  (`import.meta.env.VITE_*` is meant for **public** values only)
- API keys, database URLs with passwords, private signing keys, service-account JSON files
- Source maps if you don't want readable source shipped (they're not secrets, but they hand over
  your code)
- Test fixtures with real customer data

Search the built output for a few known prefixes (`sk-`, `AKIA`, `-----BEGIN`) as a CI step.

---

## 6. Common mistakes

**Shipping an API key "because it's in the asar".** Anyone can extract it in a minute.

**Using `VITE_` env vars for secrets.** They're inlined into the renderer bundle in plain text.

**Storing tokens in `localStorage`.** Any XSS reads them. Keep them in main.

**Writing the token to a plain file in `userData`.** A copied backup leaks it. Encrypt with
`safeStorage`.

**Using the sync `safeStorage` methods in main.** They can block the whole app while the OS
answers. Use the async ones.

**Not handling decrypt failure.** After an OS reinstall or key change, decrypt throws; the app
should treat it as "logged out", not crash.

**Logging tokens while debugging** and leaving the log line in.

---

## 7. How it all connects

| Idea | Where it goes next |
|---|---|
| Everything in the full checklist | Chapter 27 |
| `userData`, settings files and SQLite | Chapter 30 |
| What's inside `app.asar` | Chapter 36 |
| Code signing, which macOS Keychain access depends on | Chapter 38 |
| Logging in with OAuth + PKCE and storing the tokens | Chapter 48 |
| Calling the backend from main | Chapter 49 |

## 8. Remember this

- Everything in the app is public: asar is a container, not encryption.
- App secrets (shared API keys) live on a backend; the app calls the backend.
- User secrets (their tokens) are encrypted with `safeStorage`, whose key the OS keychain keeps.
- In Electron 45 use `encryptStringAsync`, `decryptStringAsync` (`{ result, shouldReEncrypt }`)
  and `isAsyncEncryptionAvailable`.
- `safeStorage` protects data at rest, not a compromised machine.
- Tokens stay in main; the renderer asks main to make the calls.

---

## In interviews

| Question | Short answer |
|---|---|
| Can you hide an API key in an Electron app? | No. The asar is readable and code can be debugged. Put the key on a backend and have the app call that. |
| How do you store a user's token? | Encrypted with `safeStorage` (OS keychain / DPAPI / secret service), written to `userData`, handled only in main. |
| Is asar encryption? | No; it's an archive format. `npx @electron/asar extract` opens it. |
| Why keep the token out of the renderer? | An XSS could read it and use it later from anywhere; in main, an attacker can only act through your API while the app runs. |

**Say it like this:** "Anything that ships in a desktop app is public, so shared secrets like a
provider API key live on our backend, and the app calls that. Per-user secrets like the session
token are encrypted with `safeStorage`, which keeps its key in the OS keychain, stored in the
app's data folder and only ever used in main. The renderer asks main for data and never sees the
token."

## Test yourself

**Quick check**

<details><summary>1. What command lists the files inside an <code>app.asar</code>?</summary>

`npx @electron/asar list app.asar`.
</details>

<details><summary>2. In which process can you use <code>safeStorage</code>?</summary>

Main only.
</details>

<details><summary>3. What does <code>decryptStringAsync</code> resolve to?</summary>

An object `{ result, shouldReEncrypt }`: the decrypted string, and whether you should encrypt and
save it again.
</details>

**Explain it**

<details><summary>4. Why does minifying the code not protect an API key bundled in the app?</summary>

Minifying renames variables and removes spaces, but the key is a string literal the code needs at
run time, so it stays in the file as-is. `strings` or a text search finds it.
</details>

<details><summary>5. A teammate says "we encrypt the token with <code>safeStorage</code>, so XSS can't steal it." Are they right?</summary>

Only if the token never reaches the renderer. `safeStorage` protects the file on disk. If main
decrypts it and sends it to the page, an XSS reads it from memory. Keep it in main and have main
make the authenticated calls.
</details>

<details><summary>6. Your desktop app adds an "AI summary" button that calls an LLM provider. The quick version puts the provider key in <code>VITE_LLM_KEY</code> and calls the provider from React. Explain what's wrong and design the safe version.</summary>

`VITE_` variables are inlined into the renderer bundle, so the key ships in the asar for anyone to
extract and use on your bill; and calling from React means any XSS could use it too. Safe design:
your backend holds the key and exposes `POST /summaries`, which checks the user's login token,
applies limits, and calls the provider. In the app, main holds the user's token (encrypted with
`safeStorage`) and calls your backend; the renderer calls `summaries.create(text)` through the
preload.
</details>

---

**Previous:** [25 · Custom Protocols Instead of file://](25-custom-protocols-instead-of-file.md) · **Next:** [27 · The Security Checklist, End to End](27-the-security-checklist.md) · [↑ Track index](../README.md)

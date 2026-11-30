# WebPC portal (GitHub Pages)

A static portal for your own computers: sign in, it detects the machine the browser is running
on, lists your computers, and opens a live session when you point it at a WebPC server.

Live at **https://mccraekaiser48-cell.github.io/webpc/** once Pages serves this folder.

## What is real, and what is not

**Real, no server needed**

- The sign-in gate (name + PIN) — but it is a *device lock*, kept in `localStorage` on that browser.
  Anyone who can use the machine can read it. It is not account authentication.
- Detection of the current machine: OS, browser, GPU, cores, memory, screen, timezone, language,
  network type, battery. All read from the browser, all refreshed by **Re-scan**.
- The device list, per-machine names, per-machine addresses, and the Connect launcher.

**Needs a server + agent**

- Actually controlling another computer. A static page has no way to reach a machine behind your
  router. You need:

  1. a **server** reachable from the internet,
  2. an **agent** on each PC that registers with it,
  3. its address pasted into **Settings → Remote gateway address** (or per-PC **Address**).

  A good reference implementation is [powerpuffpenguin/webpc](https://github.com/powerpuffpenguin/webpc)
  (remote desktop, shell and files over HTTP). Run its server somewhere, run its agent on the PC,
  then paste the server URL into Settings — Connect will load the session in the page.

Some servers refuse to be embedded in an iframe; the session dialog's **Open in new tab** covers that.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Sign-in gate, portal, settings, add-computer and session dialogs |
| `detect.js` | Machine detection (OS, browser, GPU, screen, battery, network) |
| `app.js` | Local sign-in state, device list, rendering |
| `portal.js` | Device actions, dialogs, connect flow |
| `style.css` | Dark UI, responsive grid, modal styling |

No build step, no dependencies — drop the files anywhere static.

## Hosting it

Any static host works: GitHub Pages (this repo, `/webpc/` folder), Cloudflare Pages, Netlify,
or a plain web server. GitHub Pages: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.

## Before you make it public

- Replace the local PIN with real authentication (a server-issued session) if more than one person
  will use it, or if it will front machines you care about.
- Serve anything holding a session over HTTPS only.
- Keep the gateway server behind its own login; never expose an unauthenticated remote-desktop
  endpoint to the open internet.

# The Engine

The one thing that doesn't change. An interactive panel for the foundation underneath every market regime: the economy runs on **credit**, money is created and destroyed in one place, and that place keeps one hand on the **price of money**.

Grab the two mandate forces and watch the whole machine move.

## What's inside

- **The two forces — the mandate.** Two sliders, *inflation* (price stability) and *the labor market* (maximum employment). The engine reads them and shows which half is binding — and which way it's forced to drag the hand: **EASE**, **HOLD**, **TIGHTEN**, or **TRAPPED** (both halves pointing opposite ways).
- **The money door.** Not a faucet — a door. Money flows *out* when it's created and back *in* to be destroyed. The animation runs in the direction and at the speed the hand dictates.
- **Price vs quantity of money.** Two gauges that move opposite each other, with a plain definition of *dear* (expensive) vs *cheap* money pinned underneath so it never trips you up again.
- **Who it lands on.** The two camps — **owers** and **owners** — each showing not just who they are but what the current stance *does* to them, plus the direction cash and value cross the line between them.
- **Say it out loud.** A live readout that narrates the whole cascade in one breath for the current state.

## Run it

Open `index.html` in any modern browser. No build step, no dependencies, works fully offline.

## Install as an app (PWA)

Served over HTTPS (e.g. GitHub Pages), it installs to a phone or desktop home screen:

- **iPhone / iPad (Safari):** Share → *Add to Home Screen*.
- **Android (Chrome):** menu → *Install app* / *Add to Home Screen*.
- **Desktop (Chrome/Edge):** the install icon in the address bar.

The service worker (`sw.js`) caches everything for offline use and serves the page network-first so updates show up. Bump `CACHE` in `sw.js` when you ship a new version.

### GitHub Pages

Push these files to a repo and enable Pages (Settings → Pages → deploy from branch, root). The panel will be live at your Pages URL and installable from there.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole panel — markup, styles, and logic in one self-contained file |
| `sw.js` | Service worker (offline cache, network-first page) |
| `manifest.webmanifest` | PWA manifest (name, colors, icons) |
| `icon-192.png`, `icon-512.png` | App icons (maskable) |
| `apple-touch-icon.png` | iOS home-screen icon |

## Palette

Deep green `#042e28`, lime `#d9f2a6`, coral `#ff9a88`.

---

*Part of the Sovereign Trading Infrastructure. Educational — illustrative mechanics only, not market data or trading advice.*

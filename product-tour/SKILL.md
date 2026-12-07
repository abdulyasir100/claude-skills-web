---
name: product-tour
description: Use when asked to add a product tour, onboarding walkthrough, first-visit guide, feature highlight, "show me around", tutorial overlay or coach marks to a web app or site (dashboards, admin panels, landing pages). Builds it with a pinned, vendored driver.js 1.14.0 and a cobalt-on-white / navy popover theme. Not for written docs, video tutorials or in-game tutorials.
---

# Product tour (driver.js 1.14.0)

A tour points at real elements on the page, one short step at a time. Everything needed is in this folder:
`vendor/driver.js-1.14.0/` (driver.js.iife.js, driver.css, LICENSE; sha256 in VENDORED.md) and `theme/tour-theme.css`.
Never load driver.js from a CDN and never `npm install driver.js` without the exact version: `1.14.0` is the one that was scanned.

## 1. Plan the tour before code

- Read the page first (open it in a browser, take a screenshot). List what a first-time visitor must find to get value: usually 3 to 5 things. More than 6 steps means the UI needs fixing, not a longer tour.
- One step = one element + a title of 2 to 5 words + one or two sentences that say what to DO there, not what it is.
- Step 1 may be a centred welcome (no `element`); the last step points at whatever the visitor should do next (the main button).
- Pick elements by a stable hook: add `data-tour="<name>"` attributes to the markup instead of relying on generated classes.
- Copy follows the project's own rules (language, casing, no hype) and is written in the product's language.

## 2. Install, by project type

**No bundler (static `web/` folder):** copy `vendor/driver.js-1.14.0/driver.js.iife.js`, `driver.css` and
`theme/tour-theme.css` into the project's static folder (e.g. `web/vendor/driver/`) with its LICENSE, and load them:
```html
<link rel="stylesheet" href="vendor/driver/driver.css"><link rel="stylesheet" href="vendor/driver/tour-theme.css">
<script src="vendor/driver/driver.js.iife.js" defer></script>
```
The global is `window.driver.js.driver`.

**Bundler (Vite / Next / pnpm monorepo):** `pnpm add driver.js@1.14.0 --save-exact` (or npm with `--save-exact`), in that app only.
```js
import { driver } from "driver.js"; import "driver.js/dist/driver.css"; import "./tour-theme.css";
```
Copy `theme/tour-theme.css` next to the component. Load the tour lazily (dynamic import on first visit) so it costs nothing for returning users.

## 3. The tour code

```js
const KEY = "tour:<page>:v1";            // bump v1 when the steps change enough to show again
function startTour(force = false) {
  if (!force && localStorage.getItem(KEY)) return;
  const make = window.driver?.js?.driver ?? driver;    // IIFE global or the imported function
  const tour = make({
    popoverClass: "tour-cobalt",          // or "tour-atlas" on navy UIs
    showProgress: true, progressText: "{{current}} / {{total}}",
    allowClose: true, overlayColor: "#0b1b3f", overlayOpacity: 0.55,   // navy dim, not grey stagePadding: 6, stageRadius: 10,
    smoothScroll: !matchMedia("(prefers-reduced-motion: reduce)").matches,
    animate: !matchMedia("(prefers-reduced-motion: reduce)").matches,
    skipMissingElement: true,             // a hidden panel never breaks the tour
    onDestroyed: () => localStorage.setItem(KEY, String(Date.now())),
    steps: [
      { popover: { title: "Welcome", description: "One line on what this page is for." } },
      { element: '[data-tour="main-input"]', popover: { title: "Start here", description: "What to type or click.", side: "bottom", align: "start" } },
      // ...
    ],
  });
  tour.drive();
}
```
- Start it after the page has rendered (after the data loads), never during a loading state.
- Always give a way to replay it: a "?" / "Tour" button that calls `startTour(true)`.
- Closing (Esc, X, overlay click) counts as seen. Never re-show a tour someone closed.
- Phones: check every step at 390 px wide. Use `side: "top"`/`"bottom"`, and skip steps whose element is hidden on mobile.
- Single highlights without a tour (a "new" badge on one feature): `make({ popoverClass: "tour-cobalt" }).highlight({ element, popover })`.

## 4. Theme and motion

`tour-theme.css` gives two looks: `tour-cobalt` (white card, cobalt accent, HUD corner ticks, mono progress) and `tour-atlas`
(navy card, hairline border). Map `--tour-accent`, `--tour-ink`, `--tour-paper`, `--tour-font` to the project's own tokens on `:root`
rather than editing the file. Keep motion to driver.js's own stage transition plus the button lift. Reduced motion turns both off.

## 5. Check it

- Open the page in a real browser (playwright-cli / Playwright MCP). Clear localStorage, load, and screenshot every step on desktop and on a 390 px phone.
- Check: every step points at a visible element, nothing is cut off at the screen edge, Esc closes it, Tab reaches the buttons, the replay button works, and a reload after closing does NOT show it again.
- Bump the project's shown version when it ships.

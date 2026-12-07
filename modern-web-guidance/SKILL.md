---
name: modern-web-guidance
description: "Modern native web platform guides (Chrome/Edge/Firefox/MDN teams, offline copy). Use when writing or reviewing front-end HTML/CSS/client JS and the native way matters: dialogs/popovers, anchor positioning, view transitions, scroll-driven animation, container queries, forms and validation, accessibility, Core Web Vitals (LCP/INP/CLS), security, dates. Not for backend, infra or tooling."
---

# Modern web guidance (local)

Ponytail's rung 4 in practice: before adding JS or a library for a UI behaviour, check whether the platform already does it.

1. Find the guide: grep `INDEX.md` (one row per guide, area + title), or grep `guides/` for the feature name
   (`popover`, `anchor`, `view-transition`, `user-invalid`, `content-visibility`, `fetchpriority`).
2. Read the matching guide **and** the area's broad guide when one exists (`guides/accessibility/accessibility.md`,
   `guides/css/...`, `guides/forms/...`, `guides/performance/...`).
3. Apply it. When a guide names a browser-support caveat, keep the fallback it gives.
4. In the reply, cite the guide path for each native choice you made (one line each). No other ceremony.

Offline only: never run `npx modern-web-guidance` (unpinned, sends queries to Google telemetry). Guides are a
snapshot; see VENDORED.md for the version and how to refresh.

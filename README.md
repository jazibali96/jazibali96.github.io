# jazibali96.github.io

Personal site for **Muhammad Jazib Ali** — operational excellence and supply chain, Riyadh.

**Live at [jazibali96.github.io](https://jazibali96.github.io)**

## What it is

A single-page professional profile: short intro, headline figures, experience
timeline with role progressions, certifications, and two collapsible panels in
the header for skills/tools and contact details. The panels are CSS-only —
a hidden checkbox plus a `<label>`, opened by `#tools-toggle:checked ~ .tools-panel`.
No `<details>` element and no JavaScript anywhere on the page.

## How it's built

No framework, no build step, no dependencies. `index.html` is the entire site —
styles are inline and the portrait is embedded as a base64 data URI, so the page
makes no external requests and works offline.

| File | Purpose |
| --- | --- |
| `index.html` | The site |
| `preview.jpg` | 1200×630 card shown when the link is shared (Open Graph) |

Dark for every visitor. A light palette is defined under
`:root[data-theme="light"]`, but nothing on this page sets that attribute — there
is no `prefers-color-scheme` rule and no JavaScript — so it never activates here.
It exists for embeddings that supply their own theme switch.

Responsive down to phone width, and respects `prefers-reduced-motion`.

## Editing

Edit `index.html`, then:

    git add -A
    git commit -m "describe the change"
    git push

GitHub Pages redeploys from `main` automatically, usually within a minute.

Note that browsers cache the page for 10 minutes (`cache-control: max-age=600`),
so use a hard refresh to see changes immediately.

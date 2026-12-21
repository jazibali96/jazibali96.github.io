# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A one-page personal CV site for Muhammad Jazib Ali, served by GitHub Pages at
<https://jazibali96.github.io>. There is no framework, no build step, no package
manager, and no test suite. `index.html` is the entire site — ~91 KB, all CSS
inline, all images embedded as base64 data URIs.

## Commands

There is nothing to build or install. Everything below is verification or deploy.

```sh
open index.html                     # preview locally
open "https://jazibali96.github.io/?v=$(date +%s)"   # live, bypassing cache

git add -A && git commit -m "…" && git push    # deploy; Pages rebuilds in ~30s
```

**Render before claiming a visual change works.** Reading the HTML is not
sufficient — several bugs in this repo's history were invisible in source and
obvious on screen (an element painting over a popover, a name wrapping mid-word):

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --hide-scrollbars --force-color-profile=srgb \
  --virtual-time-budget=4000 --window-size=900,3400 \
  --screenshot=/tmp/page.png index.html
```

`--virtual-time-budget` is required: entrance animations use `both` fill mode, so
content starts at `opacity: 0` and a screenshot taken too early is blank. To see
the tools panel open, copy the file with `checked` added to `#tools-toggle` first.

**Validate markup and dead CSS after structural edits.** Both have caught real
debris left by earlier edits (orphan `</details>`, styles for deleted elements):

```sh
python3 -c "
import html.parser, re
src = open('index.html').read()
VOID = {'area','base','br','col','embed','hr','img','input','link','meta','source','track','wbr'}
class P(html.parser.HTMLParser):
    def __init__(s): super().__init__(convert_charrefs=True); s.stack=[]; s.errs=[]
    def handle_starttag(s,t,a):
        if t not in VOID: s.stack.append((t, s.getpos()[0]))
    def handle_endtag(s,t):
        if not s.stack: s.errs.append(f'stray </{t}> l{s.getpos()[0]}'); return
        top, ln = s.stack[-1]
        if top != t: s.errs.append(f'l{s.getpos()[0]}: </{t}> vs open <{top}>')
        else: s.stack.pop()
p = P(); p.feed(src)
for t, ln in p.stack: p.errs.append(f'<{t}> l{ln} unclosed')
print('markup:', p.errs or 'balanced')
css = re.sub(r'url\([^)]*\)', '', re.sub(r'/\*.*?\*/', '', src[src.index('<style>'):src.index('</style>')], flags=re.S))
used = {c for v in re.findall(r'class=\"([^\"]+)\"', src[src.index('<body>'):]) for c in v.split()}
print('orphan css:', sorted(set(re.findall(r'\.([a-zA-Z][\w-]*)', css)) - used - {'vh'}) or 'none')
"
```

Strip `url(...)` before scanning selectors, or the `w3.org` namespace inside the
inline SVG favicon reports as phantom `.org` / `.w3` classes.

**Verify against the live site, not the local file**, before reporting a deploy done:

```sh
curl -s "https://jazibali96.github.io/?x=$(date +%s)" | grep -c "some new string"
git rev-parse HEAD && git rev-parse origin/main    # must match
```

## Architecture

**Single file, ordered as:** `<head>` metadata → `<style>` → `.card` wrapper →
`<header class="topbar">` → `<main>`. The topbar deliberately sits *outside*
`<main>` so `<main>` opens with the `<h1>`; card styling lives on the wrapper to
keep the topbar visually inside the card.

**Theming is token-based and dark-first.** Three blocks define the same custom
properties and must be kept in sync:

- `:root` — dark, the default for every visitor regardless of OS setting
- `:root[data-theme="light"]` — light, only when a viewer explicitly opts in
- `:root[data-theme="dark"]` — explicit dark

There is deliberately **no `prefers-color-scheme` media query**; it was removed
because it made the page follow the device instead of being dark. Style
components through the tokens, never with literal colours.

**Zero external requests is an invariant.** The portrait and all four company
logos are base64 data URIs (5 blobs total). The page works offline, can be
emailed as a single file, and does not break when a third party moves an asset.
Adding a CDN link, webfont, or remote image breaks this.

**Sections are marked by banner comments** in the CSS (`─ tokens ─`, `─ hero ─`,
`─ timeline ─`, …) and the CSS order mirrors the markup order. Keep both aligned
when adding a section.

**`preview.jpg`** (1200×630) is the Open Graph card — what LinkedIn, WhatsApp and
Slack display when the link is shared. It duplicates the name, kicker and
portrait, so **it must be regenerated whenever that hero content changes**, or
the preview silently drifts from the page. It was produced by rendering a
throwaway HTML card with headless Chrome at 1200×630, then `sips -s format jpeg`.
Scrapers cannot read base64, so this must stay a real file.

## Content rules

Everything on the page traces to the user's own documents, which live outside the
repo:

- `~/Desktop/Jazib/Resumes & Cover Letters/Refined/Muhammad_Jazib_Ali_Resume_Ops_Excellence.pdf`
  — the user's designated source of truth for wording, figures and skills
- `~/Desktop/Jazib/Resumes & Cover Letters/Jazib Ali - Linkedin Profile.pdf`
  — the authority for exact start/end months; the live LinkedIn page is gated and
  returns dates as `####`, so use the export

Read PDFs with `pdftotext -layout` (poppler, installed via Homebrew).

**Do not introduce a figure the page itself does not state.** A claim derivable
only by summing other entries has already been rejected once. Job titles and
their nested role-progression rows must use identical wording — the same
mismatch has appeared twice, at Aajil and Lucky Cement.

## Gotchas

- **Never open `.html` here in TextEdit.** It saves as an `.rtfd` bundle,
  destroying the source. This happened once; recovery was `git restore`.
  `jazib-ali.rtfd/` is gitignored as a leftover.
- **GitHub Pages sends `cache-control: max-age=600`.** A change can be live and
  still look absent in a browser. Verify with `curl` plus a cache-busting query
  before investigating further, and tell the user to hard-refresh.
- **Commits use `369786418+jazibali96@users.noreply.github.com`**, set per-repo so
  the user's real Gmail stays out of a public history. Do not change it.
- The repo is public. Anything committed is permanent and scrapeable — removing
  a secret from the page does not remove it from history.

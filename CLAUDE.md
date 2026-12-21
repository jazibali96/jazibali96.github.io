# CLAUDE.md

## What this is
A single-page CV site for Muhammad Jazib Ali, published at jazibali96.github.io.

## Stack
Plain HTML and CSS. No framework, no build step, no package manager, no
dependencies. Do not add any. If a change seems to require tooling, stop and
ask me first.

## Layout
- index.html — the entire site, at the repo root
- There is no separate stylesheet. All CSS is in one inline `<style>` block
  inside index.html.
- The portrait is not a separate file either. It is embedded in index.html as a
  base64 data URI, as are the four company logos — five embedded images in
  total. This is why the page makes zero external requests.
- preview.jpg — the only real image file. It is the 1200x630 card shown when the
  link is shared on LinkedIn or WhatsApp. It has to be a real file because link
  scrapers cannot read base64. It repeats the name, kicker and portrait from the
  top of the page, so if any of those change it must be regenerated or the
  preview will quietly keep showing the old version.
- README.md, CLAUDE.md, .gitignore — served publicly, but not part of the
  rendered page. The repo is public, so all three are readable by anyone. The
  first two are also served by Pages at jazibali96.github.io/<filename> and
  return HTTP 200 as text/markdown; .gitignore 404s there because Pages skips
  dotfiles, but it is still public at raw.githubusercontent.com. Treat the
  contents of all three as published.

Every file except preview.jpg is hand-written and safe to edit directly.
preview.jpg is the one generated file: it was produced by rendering a throwaway
HTML card in headless Chrome at 1200x630 and converting it with sips, so it
cannot be edited by hand. Do not create a build or dist directory.

## Deployment
The site publishes automatically from the `main` branch via GitHub Pages.
Anything merged to `main` is public immediately.

This is a user site, served from the repo root. index.html must stay at the
root — if it moves, the published site breaks silently.

## Never change without asking me first
- Contact details: phone number, email address, LinkedIn URL. Never reformat
  or "tidy" these.
- Any figure anywhere on the page: the headline stats (USD 520M+ purchasing,
  800+ deals per year, 2 days to 3 hours order processing) and every number in
  the Experience bullets.
- Job titles, employer names and dates.
- Certification names and dates.

This is a CV that recruiters read. Wording and content are my decisions.
Propose changes and explain them; do not make them yourself.

## Commits
One change per commit — never bundle unrelated edits.
Imperative mood, under 60 characters, no full stop.
Good: "Add tools section"
Bad: "Added tools section and fixed some spacing issues."

## Working style
Show me the diff before applying anything. If I reject a change, do not try a
variation of it — ask what I actually want instead.

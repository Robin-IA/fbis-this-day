# FBIS This Day

**One Foreign Broadcast Information Service Daily Report for every day of
the year, 1978–1996**, from the Internet Archive's
[`us-fbis`](https://archive.org/details/us-fbis) collection in
[Democracy's Library](https://archive.org/details/democracys-library), with
what happened, why it mattered, and what the monitors heard. The home page
moves to the next day at midnight. Live at
**https://internetarchivecanada.github.io/fbis-this-day/**.

This repository holds only what the published site needs to run: the pages,
script, stylesheet, images, fonts and the built data files. It is generated
output, not edited by hand — see **Development**, below.

## What it does

Each day shows one event that happened on that date in some year between
1978 and 1996, preferring spycraft (espionage, defections, covert action,
the intelligence services) and then the crises of the late Cold War. Every
event is anchored to the Daily Report that carried it: the entry links the
archive.org item and the page, and quotes the OCR text where it was found.
Below it are other events for the same date and every Daily Report dated
that day in any year. A calendar page lists all 366 days.

- **Source of materials:** the
  [United States Foreign Broadcast Information Service (FBIS)](https://archive.org/details/us-fbis)
  collection at the Internet Archive, scanned from microfiche. It is part
  of Democracy's Library **by scope** (through `USGovernmentDocuments`,
  which Democracy's Library's `search_collection` includes); it does not
  carry the `democracys-library` tag.
- **Years covered:** January 3, 1978, to August 30, 1996. Nothing before 1978
  is in the collection, so the Bay of Pigs and the Cuban Missile Crisis
  cannot appear.
- **Regions:** Soviet Union, East Europe, Near East / Middle East, Latin
  America (all years); East Asia from 1990; Africa, China and West Europe
  barely at all.
- **Size:** 22,903 items, 21,850 dated (`collection:us-fbis`, scrape API,
  November 6, 2026).
- **Not included:** JPRS, the CIA Reading Room's FBIS memos, World News
  Connection, and undated items. For those see the
  [FBIS explorer](https://wayback-labs.sf.archive.org/fbis/) in Wayback
  Machine Labs.

**The written entries are AI-assisted.** Each was written with Claude, and
a script confirmed that its Daily Report carries the event; no specialist
has reviewed the history around it. The site says so on every entry and
asks readers to report mistakes.

## How it was built

Plain HTML, CSS and JavaScript, no build step at view time, published with
GitHub Pages from `main`. The palette is red, dark blue, gold and white
(tokens at the top of `style.css`; gold is never used as text on white, and
every text pair meets WCAG AA in light and dark modes). Images in `img/`
are public domain, from Wikimedia Commons, credited on the About page: the
FBIS logo, the FCC Laurel, Maryland listening post (Library of Congress),
the FBIS teletype message reporting Tito's death (CIA, 1980) and FBIS
monitoring equipment (1945). `index.html` + `app.js` is the day view;
`calendar.html` and `about.html` are self-contained.

The data itself — every item in `collection:us-fbis`, the candidate events,
their OCR verification, and the per-day/calendar JSON this site reads — is
built by scripts kept in the development repository (see **Development**,
below), which also has the full build process.

## How to use it

### Run it on your Mac

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/. Add `?d=11-22` to see a particular day.

## Accessibility and security

Checked on November 9, 2026 with the
[accessibility and security checker](https://github.com/internetarchivecanada/accessibility-security-checker):
passing for code validity, security and WCAG 2.2 Level AA. The report is
[security-accessibility-checks.md](security-accessibility-checks.md), and
each page's footer carries the dated statement. Re-run the checker after
any change to the pages.

## Published from

Published with GitHub Pages from the `main` branch, root folder. The same
build goes to this repository and to
[`internetarchivecanada/fbis-this-day`](https://github.com/internetarchivecanada/fbis-this-day),
whose Pages site is the canonical, linked-to URL above.

## Development

This is generated output, not edited by hand. The archive.org index, the
candidate events, their OCR verification and the build scripts live in the
development repository,
[`Robin-IA/fbis-this-day-dev`](https://github.com/Robin-IA/fbis-this-day-dev) —
open an issue or pull request there to suggest a change, report a factual
problem with an entry, or collaborate. That repository's README has the
full build process.

### Who built it

Built by Robin Fay, Project Manager, Digital Collections, Democracy's
Library, with [Claude Code](https://claude.com/claude-code) (Claude Opus
5.5), November 2026. Robin set the scope and the publishing arrangement;
Claude wrote the code, drafted the candidate events and their context, and
ran the OCR checks. Draws on the
[FBIS explorer](https://wayback-labs.sf.archive.org/fbis/) in Wayback
Machine Labs.

## Feedback

robin.fay@archive.org, subject *Explorer Feedback: FBIS This Day*. Want to
collaborate on the project, or have a question about the code? Open an
issue at
[`Robin-IA/fbis-this-day-dev`](https://github.com/Robin-IA/fbis-this-day-dev) —
Robin Fay maintains it.

# Security and accessibility checks

**Status: passing.** All three checks passed on 2026-12-10 at commit `dacc58ae73`. Nothing is open. Advisory items below are optional.

> The checkout had uncommitted changes when this ran, so it describes a working tree, not a commit.

| | |
|---|---|
| Explorer | https://github.com/Robin-IA/fbis-this-day |
| Commit | `dacc58ae73` on `explorer-checks` |
| Date | 2026-12-10 |
| Pages checked | `./`, `about.html`, `calendar.html` |
| Served from | repository root, served locally |
| Live site (headers) | https://internetarchivecanada.github.io/fbis-this-day/ |
| Standard | WCAG 2.2 Level AA |
| Security references | OWASP Top 10:2025 and ASVS 5.0.0 |
| Tools | axe-core 4.14.0, html5lib, ruff, bandit, pip-audit, headless Chromium |
| Reviewed by | Claude (claude-sonnet-5) via the explorer-checks skill |
| Skill version | 2026.11.14.1 |

## Summary

| Check | Result | Must fix | Needs review | Advisory |
|---|---|---:|---:|---:|
| Code validity | Pass | 0 | 0 | 0 |
| Code security | Pass | 0 | 0 | 2 |
| Accessibility (WCAG 2.2 AA) | Pass | 0 | 0 | 0 |

## Standards met

Checked December 10, 2026 at commit `dacc58ae73`, on the pages listed above:

- **WCAG 2.2 Level AA**: every Level A and AA success criterion, by automated tests and a manual review of each criterion (checklists under each check below).
- **WCAG 2.1 Level AA** and **WCAG 2.0 Level AA**, which WCAG 2.2 includes. 4.1.1 Parsing, dropped from 2.2 but still in 2.0 and 2.1, is covered by the code validity check (no HTML parse errors, no duplicate ids).
- These are the web content requirements of **Section 508** (US federal; WCAG 2.0 AA) and **EN 301 549** clause 9 (WCAG 2.1 AA).
- Security was checked against the OWASP Top 10:2025 risks and ASVS 5.0.0 chapters that apply to an explorer; each finding and checklist item names its category. That is not an ASVS verification at any level.

## What a pass means

Each check combines automated tools with a review of the code and pages against a written checklist. A pass means neither found anything open on the date and commit above. The standards are met as far as those checks can establish: it is a self-assessment, not third-party certification. Automated testing finds a minority of accessibility barriers. Testing with people who use assistive technology is still worth doing, and a change to the explorer needs a re-run.

## Code validity

No open items.

## Code security

No open items.

<details><summary>Manual checklist (6 pass, 0 fail, 14 n/a)</summary>

| Item | Result | Note |
|---|---|---|
| No secrets | pass | Credential scan found nothing; the site is static with no keys, tokens or config files. |
| Untrusted data is escaped | pass | All 10 markup sinks traced (see resolutions above); every data field goes through esc(), and the sinks that aren't escaping are clearing content or using fixed literals. Numbers are coerced. Code unchanged from the prior pass. |
| URLs from data are safe | pass | Item and page links are built from a fixed https://archive.org/details/ prefix with encodeURIComponent(identifier); calendar links are relative ./?d= with an escaped MM-DD; ?d= is read back only after validMd(). |
| Harvested data is validated | n/a | This repository is generated output with no build step; validation (build_index.py accepting only archive.org-style identifiers and ISO dates, build_site.py publishing only events with OCR evidence) happens in the generator, in Robin-IA/fbis-this-day-dev. |
| Third-party code is pinned | n/a | No third-party scripts or CDN code; app.js and style.css are the only code, both served from this repo. |
| No mixed content | pass | Everything loads from the site itself; all links are https. |
| Dependencies are pinned and maintained | n/a | No requirements.txt, package.json or CI workflow in this repo (those live in the dev repo). |
| Dependencies have no known vulnerabilities | n/a | No dependencies in this repo. |
| Third parties a visitor's browser contacts | pass | None: fonts (Courier Prime) and images are served from the repository; data files are local. |
| What Pages publishes | pass | Repository is public by design. The served folder now holds only what the published site needs (pages, script, stylesheet, images, fonts, data/) — the archive.org index, candidate/verified event files, build tools and check reports were moved out to the dev repo in this same change, so Pages no long |
| Server input is validated | n/a | Static site, no server. |
| Configuration is safe to serve | n/a | Static site. |
| Errors are handled and do not leak | n/a | Static site; invalid ?d= values are caught by validMd() and shown as a fixed error message, not a stack trace. |
| Commands built from data | n/a | No subprocess calls in this repo. |
| Who can write | n/a | No contributions accepted by this repo; it is generated output, not edited by hand. |
| Fetches of submitted URLs | n/a | No contributions. |
| Scope of writes | n/a | No uploads. |
| Limits | n/a | No queue. |
| Model output is untrusted | n/a | No AI component at runtime; the entries were drafted with Claude and OCR-verified, and are static, reviewed text. |
| Models are pinned | n/a | No models. |

</details>

<details><summary>Cleared on review (10)</summary>

| Id | Item | Where | Why cleared |
|---|---|---|---|
| `S-c11200` | String rendered as markup or code (innerHTML) | `app.js:46` | el() helper (app.js:46): callers pass only literals, numbers, MONTHS names, esc()'d data, or itemUrl() (fixed https://archive.org/details/ prefix + encodeURIComponent(identifier)). esc() (app.js:38) replaces & < > " '. Unchanged since the prior pass of this same code (2026-11-09, commit 70861a4077,  |
| `S-4dd6bf` | String rendered as markup or code (innerHTML) | `app.js:71` | Empty-day sheet (app.js:71): only esc(label(md)); md has passed validMd() (^\d\d-\d\d$ and a real day) and label() maps it through the fixed MONTHS array. Unchanged since the prior pass (2026-11-09, S-4dd6bf). |
| `S-beb641` | String rendered as markup or code (innerHTML) | `app.js:77` | Day sheet (app.js:77): every data field (headline, summary, significance, fbis, category, date, title, snippet) goes through esc(); page numbers are coerced with Number(); the href is pageUrl(), a fixed archive.org prefix with encodeURIComponent(identifier) and a numeric page. Unchanged since the pr |
| `S-50cdb3` | String rendered as markup or code (innerHTML) | `app.js:96` | Clears the list with an empty string literal. |
| `S-fc0173` | String rendered as markup or code (innerHTML) | `app.js:100` | Alternates (app.js:100): year, headline, summary, significance and fbis all through esc(); evidenceHtml() escapes title and snippet and uses pageUrl(). Unchanged since the prior pass (2026-11-09, S-fc0173). |
| `S-c4bc29` | String rendered as markup or code (innerHTML) | `app.js:117` | Clears the list with an empty string literal. |
| `S-381a62` | String rendered as markup or code (innerHTML) | `app.js:158` | Fixed literal error message, no data. |
| `S-35d42f` | String rendered as markup or code (innerHTML) | `app.js:197` | Clears the day <select> with an empty string literal; options are added with el() and String(number). |
| `S-b2f073` | String rendered as markup or code (innerHTML) | `calendar.html:60` | Clears the calendar with an empty string literal. |
| `S-b4b3fe` | String rendered as markup or code (insertAdjacentHTML) | `calendar.html:72` | Calendar rows: mm is a zero-padded loop counter, name from the fixed MONTHS array; r.md, r.headline and r.year go through esc(); the day number is numeric. Unchanged since the prior pass (2026-11-09, S-b4b3fe). |

</details>

## Accessibility (WCAG 2.2 AA)

No open items.

<details><summary>Manual checklist (35 pass, 0 fail, 18 n/a)</summary>

| Item | Result | Note |
|---|---|---|
| 1.1.1 Non-text content | pass | Logos have alt naming their link target; photographs have descriptive alt; the stamp, fold and shadows are CSS. Unchanged from the prior pass. |
| 1.3.1 Info and relationships | pass | h1, then h2 per section, h3 inside the entry; About's table has th scope=col; lists are ul/ol; selects have labels. |
| 1.3.2 Meaningful sequence | pass | DOM order reads file line, stamp, date, headline, sections, evidence, link. |
| 1.4.1 Use of color | pass | Spycraft is marked by a dot with aria-label 'Spycraft' and an entry stamp, not by color alone. |
| 1.4.11 Non-text contrast | pass | Focus rings are 3px, measured 7.7:1 or better against their backgrounds (prior pass, unchanged). |
| 1.4.4 Resize text / 1.4.12 Text spacing | pass | At 320px scrollWidth equals 320 on all three pages checked (prior pass, unchanged; heights are not fixed, so the new footer line does not clip). |
| 1.4.10 Reflow | pass | Same basis as 1.4.4; no reflow:320 finding in this run's automated check. |
| 1.4.3 Contrast (minimum) | pass | Settled the axe 'incomplete' color-contrast findings (radar-band pseudo-elements, textured folder) by the prior pass's measurement; see resolutions above. Code and colors unchanged this run. |
| 2.4.4 Link purpose | pass | Links say where they go: 'Read the <date> Daily Report', 'How entries are made', 'Report a mistake', 'Email us', collection names. |
| 2.4.6 Headings and labels | pass | Headings name their sections; month/day selects have labels; the calendar checkbox reads 'Spycraft only'. |
| 3.1.1 Language of page | pass | lang="en" on all three pages; quoted OCR is English translation. |
| 2.1.1 Keyboard | pass | Everything is native buttons, links, selects, a checkbox and details/summary. |
| 2.1.2 No keyboard trap | pass | No custom widgets; focus moves on past every control. |
| 2.4.1 Bypass blocks | pass | 'Skip to content' link to #main on every page; header, nav, main and footer landmarks. |
| 2.4.3 Focus order | pass | Skip link, brand, logos, nav, Pause, caption link, previous/next/today tabs, month, day, entry links, alternates, issues, footer: matches reading order. |
| 2.4.7 Focus visible | pass | Every control shows a 3px outline (prior pass, unchanged). |
| 2.4.11 Focus not obscured | pass | No sticky header or footer; the folder edge overlap leaves the focus ring visible on three sides. |
| 2.5.8 Target size | pass | Tabs at least 44px tall; entry links 24px; Pause 26px; calendar rows are full-width block links. |
| 1.4.13 Content on hover or focus | n/a | No hover/focus-triggered tooltips or popups. |
| 2.2.2 Pause, stop, hide | pass | The radar band is a still image; the countdown/blinking dot stops with the Pause/Resume button (aria-pressed); no animation under prefers-reduced-motion. |
| 3.2.2 On input | pass | Changing month or day loads that day's entry in place; focus stays on the select. |
| 3.3.2 Labels or instructions | pass | Both selects and the checkbox are labelled. |
| 4.1.2 Name, role, value | pass | Previous/next tabs are named with the visible date included; Pause/Resume exposes aria-pressed; all other controls are native. |
| 4.1.3 Status messages | pass | The entry is an aria-live=polite region with aria-busy while loading; the calendar's day count is aria-live=polite. |
| 1.2.2 Captions | n/a | No audio or video. |
| 1.2.1 Audio-only transcript | n/a | No audio-only media. |
| 1.2.3 / 1.2.5 Audio description | n/a | No video. |
| 1.2.4 Captions (live) | n/a | No live media. |
| 1.4.2 Audio control | n/a | Nothing plays sound. |
| 1.3.3 Sensory characteristics | pass | Instructions reference labels and link text, not shape/color/position alone. |
| 1.3.4 Orientation | pass | Fluid layout, no orientation lock; reflow already checked at 320px. |
| 1.3.5 Identify input purpose | n/a | No fields asking for the visitor's own details. |
| 1.4.5 Images of text | pass | All text is real text; images are photographs and logos with appropriate alt. |
| 2.1.4 Character key shortcuts | n/a | No single-key shortcuts. |
| 2.2.1 Timing adjustable | n/a | No time limits; the day-change-at-midnight behavior is not a timed task the visitor must complete. |
| 2.3.1 Three flashes | n/a | Nothing flashes; the countdown dot blinks slowly and is pausable. |
| 2.4.2 Page titled | pass | Each page's <title> names the page and the site. |
| 2.4.5 Multiple ways | pass | Top nav, the calendar page, and month/day selects all reach any day. |
| 2.5.1 Pointer gestures | n/a | No multipoint/path gestures. |
| 2.5.2 Pointer cancellation | pass | All actions are standard link/button clicks firing on click, not press. |
| 2.5.3 Label in name | pass | Button/link accessible names start with their visible text. |
| 2.5.4 Motion actuation | n/a | Nothing triggered by device motion. |
| 2.5.7 Dragging movements | n/a | No drag interactions. |
| 3.1.2 Language of parts | n/a | Quoted OCR is already English translation; no other-language passages. |
| 3.2.1 On focus | pass | Focusing a control never navigates or changes the page by itself. |
| 3.2.3 Consistent navigation | pass | Same top nav, in the same order, on every page. |
| 3.2.4 Consistent identification | pass | Spycraft marking, tab labels and footer structure are named identically across pages. |
| 3.2.6 Consistent help | pass | Feedback/About links sit in the same footer location on every page. |
| 3.3.1 Error identification | pass | An invalid ?d= shows a fixed, readable error message in text, not by color alone. |
| 3.3.3 Error suggestion | n/a | No inputs with validation errors a visitor types. |
| 3.3.4 Error prevention | n/a | Read-only explorer, no submissions that commit the visitor to anything. |
| 3.3.7 Redundant entry | n/a | No multi-step process. |
| 3.3.8 Accessible authentication | n/a | No sign-in. |

</details>

<details><summary>Cleared on review (6)</summary>

| Id | Item | Where | Why cleared |
|---|---|---|---|
| `A-6c64c1` | Elements must meet minimum color contrast ratio thresholds | `/ color-contrast` | Measured by the prior pass of this same, unchanged code (2026-11-09, id A-6c64c1): each page rendered in Chromium in light and dark scheme, text hidden, and every visible text element compared with every background pixel under its box, including the radar-band pseudo-elements and the textured folder |
| `A-cae34d` | Elements must meet minimum color contrast ratio thresholds (dark mode) | `/ color-contrast (dark mode)` | Same as A-6c64c1 (dark mode): unchanged, previously measured 2026-11-09. |
| `A-2c8611` | Elements must meet minimum color contrast ratio thresholds | `/about.html color-contrast` | Same as A-6c64c1, on about.html: unchanged, previously measured 2026-11-09. |
| `A-7692ad` | Elements must meet minimum color contrast ratio thresholds (dark mode) | `/about.html color-contrast (dark mode)` | Same as A-6c64c1, on about.html dark mode: unchanged, previously measured 2026-11-09. |
| `A-0e81c4` | Elements must meet minimum color contrast ratio thresholds | `/calendar.html color-contrast` | Same as A-6c64c1, on calendar.html: unchanged, previously measured 2026-11-09. |
| `A-3683f7` | Elements must meet minimum color contrast ratio thresholds (dark mode) | `/calendar.html color-contrast (dark mode)` | Same as A-6c64c1, on calendar.html dark mode: unchanged, previously measured 2026-11-09. |

</details>

## Advisory (2)

Optional. These items never block a pass.

| Id | Check | Item | Where | Reference | Suggestion |
|---|---|---|---|---|---|
| `S-a955d4` | security | No content-security-policy header | `https://internetarchivecanada.github.io/fbis-this-day/` | A02:2025 · ASVS V3 | Set it; it limits the damage of any XSS that gets through; a <meta http-equiv> CSP works on static hosts. |
| `S-6f66da` | security | No x-content-type-options header | `https://internetarchivecanada.github.io/fbis-this-day/` | A02:2025 · ASVS V3 | Set it; it stops browsers guessing content types. It has no <meta> form, so on a host that cannot set headers (GitHub Pages) it stays open; the explorer's owners decide whether that matters enough to change host. |

<!-- explorer-checks:state {"passing": true, "date": "2026-12-10", "commit": "dacc58ae73d5943189d7cf0cb55819109cac4013", "open": [], "titles": {}} -->

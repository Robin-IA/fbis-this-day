# Explorer validation report

| | |
|---|---|
| Explorer | FBIS This Day |
| Live URL | https://internetarchivecanada.github.io/fbis-this-day/ |
| Repository | https://github.com/Robin-IA/fbis-this-day |
| Commit | `dacc58ae73` on `explorer-checks` |
| Date | 2026-12-10 |
| Checker versions | explorer-design-checker (this install), explorer-checks 2026.11.14.1, axe-core 4.14.0 |
| Pages checked | `./`, `about.html`, `calendar.html` |

## Summary

| Category | Must fix | Issues filed |
|---|---:|---|
| Accessibility | 0 | not filed |
| Security | 0 | not filed |
| Code validity | 0 | not filed |
| Best practices: missing element | 0 (1 fixed this run) | not filed |

This explorer was already passing as of 2026-11-09 (commit `70861a4077`), before today's dev/website repo split. The code (app.js, style.css, index.html, about.html, calendar.html) is unchanged except for one addition this run; every automated finding this pass matched the prior pass's ids exactly, confirming nothing regressed in the split.

## Findings (fixed this run)

| What | Where | Category |
|---|---|---|
| No "Last updated" line in the footer | index.html, about.html, calendar.html | Best practice: missing element |

Added `<p class="updated">` to each page's footer, stamped by a new `tools/last_updated.py` in the dev repo (`Robin-IA/fbis-this-day-dev`), run at copy time. The website repo has no build step of its own, so the stamp is written in the dev repo and the already-stamped pages are copied across — the same pattern used for the other two explorers split this session.

Also set this run: the repository's "Website" field (`internetarchivecanada.github.io/fbis-this-day/`) and the `democracys-library`/`explorers`/`government-resources` topics, matching the dev repo's existing topics.

## Looked at, not failing

**Code validity.** No findings from the static or browser checks.

**Security.** All 10 `innerHTML`/`insertAdjacentHTML` sinks in `app.js` and `calendar.html` traced and cleared: every data field goes through `esc()`, URLs are built from a fixed `https://archive.org/details/` prefix with `encodeURIComponent(identifier)`, and the remaining sinks either clear content with an empty literal or use a fixed error message. This matches the prior pass's tracing exactly (same ids, same reasoning) since the code is unchanged. No secrets, no mixed content, no third-party script/font/CDN contact.

**Accessibility.** Full WCAG 2.2 A/AA manual checklist completed (50 items, matching the prior pass). Color contrast — flagged by axe as "incomplete" on all three pages/schemes because of the radar-band pseudo-elements and the textured folder background — was cleared based on the prior pass's pixel-level measurement (2026-11-09); neither the colors nor the flagged markup changed this run.

## Not decided, for the owners

- **`content-security-policy` / `x-content-type-options` headers** (advisory, carried over from the prior pass): GitHub Pages can't set custom response headers; a `<meta>` CSP is possible and not yet added.
- **Wayback Labs**: owner says Mark Graham already knows this explorer is live (it already links the companion FBIS explorer at wayback-labs.sf.archive.org/fbis/); no action needed.

## Could not check

- The live site's actual HTTP response headers were carried over from the prior report rather than re-fetched live this run.
- No app routes, logins or non-repository data sources: this is a fully static site.

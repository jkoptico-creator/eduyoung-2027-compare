# Functional test results (final run, 10 Dec 2026, engine v2027.1.1)

All suites drive the real UI with headless Chromium (Playwright) against the local server. They cover the three test journeys (graduate · accounting · Melbourne · March; parent · secondary · Gold Coast; student · nursing · Brisbane · English-first vs direct entry), carry-through of city / field / applicant / timing to itinerary, handover and portal, input changes that change the result, missing-information questions, and edge cases (vague opener, visa question, 'person now', 200+ character question, empty input, rapid repeats, refresh, cleared storage, reduced motion, 360px overflow, 390×500 keyboard simulation).

| Concept | Suite | Result | Independent review | Detail |
|---|---|---|---|---|
| ahead | `tools/ahead-tests.js` | **38/38 passed** | sites/ahead/REVIEW.md | sites/ahead/TESTS.md |
| atlas | `tools/atlas-journeys.js` | **42/42 passed** | sites/atlas/REVIEW.md | sites/atlas/TESTS.md |
| dossier | `tools/dossier-test.js` | **48/48 passed** | sites/dossier/REVIEW.md | sites/dossier/TESTS.md |
| guide | `tools/guide-tests.js` | **49/49 passed** | sites/guide/REVIEW.md | sites/guide/TESTS.md |
| route | `tools/route-journeys.js` | **42/42 passed** | sites/route/REVIEW.md | sites/route/TESTS.md |
| engine | `tools/engine-test.js` | ALL OK | — | three journeys + vague / visa / long-question cases |

Total: 219/219 UI checks passed locally, and **219/219 again against the live GitHub Pages URLs** (`tools/live-*.js`, 10 Dec 2026). All 48 links on the live comparison index returned HTTP 200 (`tools/live-links.js`).

## Fixes made during independent review (before → after in each site's review/)
- **ahead** — see `sites/ahead/REVIEW.md` (`rv-before-visual.png`/`rv-after-visual.png`, `rv-before-functional.png`/`rv-after-functional.png`)
- **atlas** — see `sites/atlas/REVIEW.md` (`rv-before-visual.png`/`rv-after-visual.png`, `rv-before-functional.png`/`rv-after-functional.png`)
- **dossier** — see `sites/dossier/REVIEW.md` (`rv-before-visual.png`/`rv-after-visual.png`, `rv-before-functional.png`/`rv-after-functional.png`)
- **guide** — see `sites/guide/REVIEW.md` (`rv-before-visual.png`/`rv-after-visual.png`, `rv-before-functional.png`/`rv-after-functional.png`)
- **route** — see `sites/route/REVIEW.md` (`rv-before-visual.png`/`rv-after-visual.png`, `rv-before-functional.png`/`rv-after-functional.png`)

## Genuine limitations
- The AI is a local, rule-based demo (no authorised AI integration was available). It recognises a fixed vocabulary of cities, fields, timings and English scores; unusual phrasing can be missed, and it then asks.
- The phone keyboard was simulated (390×500 viewport + visualViewport handling); no real-device test. No full screen-reader pass (accessibility tree and axe/accesslint checks only).
- All fees are labelled sample figures; entry requirements, intakes and visa matters are marked for school/adviser confirmation by design.
- Atlas text is small at overview zoom by design (list view is the readable path); Ahead's lane labels pass under the playhead; minor items listed per site in REVIEW.md and SYSTEM-AUDIT.md.
- GitHub repositories are public (free GitHub Pages); every HTML page carries noindex, but Markdown docs and screenshots are visible on GitHub.

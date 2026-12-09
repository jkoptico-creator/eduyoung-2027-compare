# EduYoung 2027 — five website prototypes: run instructions

## Open them
- Live (GitHub Pages, noindex): see the comparison index — https://jkoptico-creator.github.io/eduyoung-2027-compare/
  - A Ahead — https://jkoptico-creator.github.io/eduyoung-2027-ahead/
  - B Atlas — https://jkoptico-creator.github.io/eduyoung-2027-atlas/
  - C Dossier — https://jkoptico-creator.github.io/eduyoung-2027-dossier/
  - D Guide — https://jkoptico-creator.github.io/eduyoung-2027-guide/
  - E Route — https://jkoptico-creator.github.io/eduyoung-2027-route/
  - Current public homepage (unchanged) — https://jkoptico-creator.github.io/eduyoung-prototype/
- Local: from the project root, start the `concepts-2027` entry in `.claude/launch.json` (or `python -m http.server 8820 --directory 10_concepts-2027`) and open http://127.0.0.1:8820/ (comparison index) or http://127.0.0.1:8820/sites/<slug>/.
  Opening the HTML files directly (file://) is not supported: scripts and relative assets need a web server.

## Try the three test journeys (type, or use each site's example chips)
1. `경영학과 졸업했는데 멜버른에서 회계 공부하고 싶어요. 3월에 시작할 수 있을까요?` → answer the English question → itinerary (March 2027 is flagged as tight, with July 2027 / Feb 2028 alternatives). Change English to 7.0 or the start to July and watch the plan change.
2. `중학교 2학년 딸이 골드코스트에서 학교 다니는 걸 알아보고 있어요.` → start timing → homestay or parent → state / independent / living options.
3. `브리즈번에서 간호학 공부하고 싶은데 영어 과정을 먼저 할지 바로 입학할지 고민이에요. 아이엘츠는 6.0이에요.` → start timing → "영어 먼저" ranks first; change IELTS to 7.0 and "바로 입학" moves first.
Each site keeps its state in this browser's localStorage only (`ey27:<slug>`); clear it with the site's reset/처음부터 control.

## Structure (`10_concepts-2027/`)
| Path | What |
|---|---|
| `index.html`, `review-board/` | Comparison index and rendered screenshots |
| `sites/<slug>/` | Each prototype, self-contained (deployable alone). Docs inside: `DESIGN-NOTES.md`, `skill-usage.md`, `TESTS.md`, `REVIEW.md` (independent review), `SYSTEM-AUDIT.md`, `IMAGE-SOURCES.md`, `ENGINE-ISSUES.md`, `review/` screenshots |
| `shared/ey-engine.js` | Local demo consultation engine v2027.1.1 (rule-based; no AI service, nothing transmitted). Each site vendors a copy in `vendor/` |
| `research/` | Source records, 22 candidate notes, screenshots, `SHORTLIST.md` |
| `FUNCTIONAL-BRIEF.md`, `DESIGN-MATRIX.md`, `TEAM-BRIEF-COMMON.md`, `REVIEW-BRIEF.md` | Programme briefs |
| `PROGRAMME-AUDIT.md` | Independent cross-site platform / CRO / SEO audit |
| `skill-inventory.md`, `docs/SKILL-USAGE.md` | Installed skills and the consolidated skill-use record |
| `tools/` | Playwright test and capture scripts (`node tools/<slug>-tests.js` etc.; `npm i` in `tools/` first) |

## Re-run the tests
```
cd 10_concepts-2027/tools && npm install && npx playwright install chromium
node ahead-tests.js      # 38 checks
node atlas-journeys.js   # 42
node dossier-test.js     # 48
node guide-tests.js      # 49
node route-journeys.js   # 42
node engine-test.js      # engine unit checks
```
The local server must be running on port 8820.

## Updating a live prototype
Edit `sites/<slug>/`, then run `bash tools/publish.sh <slug>` (copies the folder to a clean deploy directory and force-pushes it to `jkoptico-creator/eduyoung-2027-<slug>`; GitHub Pages refreshes in ~1 minute). `bash tools/publish.sh compare` republishes the index.

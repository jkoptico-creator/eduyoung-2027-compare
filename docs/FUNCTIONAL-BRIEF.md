# EduYoung 2027 — shared functional brief (all five concept teams)

This is the only shared brief. It defines what every concept must do, not how it looks. Each team owns its own composition, components, tokens, copy voice, motion and responsive layout. There is no shared scaffold.

## Start fresh
Previous EduYoung prototypes (`09_scroll-journey/`, `DESIGN.md`, `DESIGN_REVIEW.md`, earlier concepts), their layouts, copy, palettes, mascots, card styles, six-scene structure and the "Jimin in Brisbane studying nursing" storyline have **no authority**. Do not open them for inspiration. The teal brand colour and the Yumi (유미 AI) character are optional.

## The business (carries forward)
- EduYoung (Young Education Centre Pty Ltd) helps Korean-speaking students explore studying and living in Australia. Started in Brisbane in 1998. Free consultation and free school application. Local support after arrival.
- Public copy: natural, professionally edited Korean (해요체 or a register the concept justifies). Adult, concise. No literal translation, no filler, no copy that narrates the animation, no 꿈/도전 clichés, no 당신/여러분.
- Keep the EduYoung name recognisable. Logo files (optional to use; you may set your own wordmark treatment): `../../07_brand-current-eduyoung-com/logos/master-2019/` — copy what you need into your site folder.

## Claims policy (hard rules)
- No real fees, entry requirements, intake dates, visa outcomes, work rights, rankings, statistics, guarantees or outcome timelines. Use clearly labelled sample figures (`샘플 수치`) and `학교 확인 필요`.
- No adviser credentials, years of experience or specialties. The confirmed counsellor first names are Harry, Jane, Jimmy, Simon, Tevin (portraits exist in `../../09_scroll-journey/prototype/assets/img/team/`); you may show them only as people in the team, never with credentials, and never imply a specific person received a request.
- No testimonials, no generated people presented as real students/advisers. The only real testimonials are 조가람 (QUT Nursing), 경희숙 (QUT IT), 조나라 (Griffith Design) — and you do not have their quotes, so don't use testimonials at all.
- Visa, legal or eligibility questions are recorded and routed to EduYoung's migration specialist; never answered as fact.
- The AI is a **local demo**. Label it visibly (e.g. `데모 · 실제 AI가 아닌 예시 응답`). Do not send real enquiries, do not pretend an adviser received anything (`api.DEMO_NOTICE`).

## Required experience (all through the normal interface)
1. **Homepage** — distinctive; an immediately discoverable way to ask a question in ordinary language, and a direct route to a human adviser from the first screen.
2. **AI consultation** — starts from free text. You decide its form (spatial, editorial, search-like, beside a comparison, …). It must respond meaningfully to different scenarios, preserve context across screens, and ask an appropriate question when information is missing. A typed question that only changes the first chat bubble fails.
3. **Personal itinerary** — the student's stated goal, practical options, a meaningful comparison, uncertainties, next steps. The student can open it, change an input (city, start, English score, child grade, …) and see the relevant result change, and save or print it (print stylesheet required) — **before** giving any contact details.
4. **Human handover** — shows exactly what the student chooses to share (per-item consent, nothing pre-shared silently), what happens next, and the demo notice. Contact fields are optional demo inputs that are never transmitted.
5. **Student portal preview** — continues the same plan after "registration" and demonstrates one actual task: e.g. review the school comparison and mark a choice, check/confirm an appointment slot, or identify and resolve an outstanding document.
6. Give a sense of what the future might feel like (lived experience), not only tasks. `plan.life` has neutral prompts; write your own if better.

## Shared engine (use it; don't fork it)
`vendor/ey-engine.js` (copied into your site folder; source `../../shared/ey-engine.js`) → `window.EYEngine`:
- `respond(text, state)` → `{ profile, understood[], notes[], ask, ready, canDraft, intents[], questionsForAdviser, text }`. `ask` = `{ key, ko, options[] }` for missing info. `notes` types: route (visa/work), info (cost), human, warn (tight timing / past date), update.
- `optionToText(key, option)` turns a quick-reply chip into parseable text.
- `buildPlan(profile)` → `{ goal, who, options[], comparison{dimensions,rows}, timeline{milestones,tight,alternatives}, uncertainties[], nextSteps[], life, disclaimer, complete, missing[] }`.
- `edit(profile, key, value)` for form controls: keys `city` (`melbourne`…), `field`, `start` (`'2027-07'`), `english` (`'6.5'` or `'none'|'low'|'mid'|'high'`), `child` (`'중학교 2학년'`), `accompany` (bool), `priorDegree` (`accounting|business|other`), `applicant`.
- `shareItems(state)`, `whatHappensNext(channel)`, `DEMO_NOTICE`, `portal(plan)` (documents with status, outstanding, comparisonReview, appointment.slots, nextMilestone), `store(ns)` (localStorage; use your concept slug as `ns`), `labels`, `josa()`, `scenarios` (the three test journeys).
- Engine copy is a neutral default. You may rewrite all user-facing wording in your concept's voice by composing from the structured fields (`understood`, `ask.key`, `plan.options[i].pros` …). Keep facts and caveats intact.
- If you find an engine bug, do **not** edit `shared/` or your vendor copy: write it in your `ENGINE-ISSUES.md` and work around it in your own code.

Engine dates: real "today" (2026-12-09 at build time). "3월" → March 2027 (≈3 months away → `timeline.tight` with alternatives). Show that consequence well — it's a real planning insight.

## Three test journeys (run on your site, record results in `TESTS.md`)
1. Graduate considering accounting in Melbourne, March start — `경영학과 졸업했는데 멜버른에서 회계 공부하고 싶어요. 3월에 시작할 수 있을까요?` → expect question about English; tight-timing warning; plan with master / grad-dip / pathway; changing English to 7.0 or start to 2027-07 changes the result.
2. Parent exploring secondary school on the Gold Coast — `중학교 2학년 딸이 골드코스트에서 학교 다니는 걸 알아보고 있어요.` → expect question about start timing, then accompany/homestay; plan with state / independent / living option.
3. Student comparing English preparation with direct entry to nursing in Brisbane — `브리즈번에서 간호학 공부하고 싶은데 영어 과정을 먼저 할지 바로 입학할지 고민이에요. 아이엘츠는 6.0이에요.` → expect start question; plan ranks "영어 먼저" first; changing IELTS to 7.0 flips to "바로 입학".
Check that city, field, applicant type and timing carry through to itinerary, handover and portal. Also test: a vague opener (`호주 유학 생각 중인데 뭐부터 해야 할지 모르겠어요`), a visa question, "I want a person now", a very long Korean question (200+ chars) and empty input.

## Technical frame
- Static HTML/CSS/JS only (no build step required; if you use a CDN library — GSAP, etc. — pin the version; prefer self-hosting the file in `vendor/`). Fonts: self-host or Google Fonts with `display=swap`; Korean fonts must be subset or variable (Pretendard Variable dynamic subset, Noto Serif KR, SUIT, Wanted Sans, Gowun, IBM Plex Sans KR … pick for your concept).
- Your site lives entirely inside your folder `10_concepts-2027/sites/<slug>/` and must work when that folder alone is deployed to GitHub Pages at `https://<user>.github.io/<repo>/` (relative URLs only, no `/`-rooted paths, no references outside your folder).
- Every page: `<meta name="robots" content="noindex, nofollow">` (staging), `lang="ko"`, accurate `<title>`/description, semantic landmarks, a `robots.txt` with `Disallow: /`. Add JSON-LD `EducationalOrganization`/`Service` only with facts above.
- Accessibility: WCAG 2.2 AA target; keyboard operable, visible focus, labels, `prefers-reduced-motion` (essential content and navigation must work with animation disabled), 200% zoom, no horizontal overflow at 360px.
- Mobile chat with the on-screen keyboard: the input must stay visible (use `100dvh`/`visualViewport`, avoid fixed elements covering the field).
- Performance: hero media optimised (WebP/AVIF, `width/height`, lazy below the fold), no layout shift, total JS small.
- Local server already running: `http://127.0.0.1:8820/sites/<slug>/`. Do not start another server.
- Browser testing: use your own headless Playwright via node scripts in `10_concepts-2027/tools/` (`require('playwright')` resolves there; prefix your scripts with your slug). Do not use shared MCP browsers — five teams run in parallel.
- Imagery: original, licensed or authorised only, with a record in `IMAGE-SOURCES.md`. Options: Wikimedia Commons via `node tools/commons.js search "<query>"` / `get "File:…" <site-dir> <name>` (CC0/PD/CC BY/BY-SA only; credit on the site); EduYoung-owned media in `../../02_images/` and `../../09_scroll-journey/prototype/assets/` (videos, campus/lifestyle stock, staff portraits); or a direction that needs no photography (type, illustration, maps, data). Don't let the existing photo folder decide your concept. Never present a person in a photo as an actual EduYoung student or adviser unless it is a confirmed staff portrait.

## Deliverables inside your folder
`index.html` (+ any pages), `DESIGN-NOTES.md` (premise, reference and how it was reinterpreted, signature visual decision / signature interaction / editorial decision, tokens, IA/wireframe summary), `skill-usage.md` (table: Skill or installed alias | Agent | Applied to | Concrete decision or defect found | Evidence), `TESTS.md` (three journeys + edge cases with pass/fail and evidence), `IMAGE-SOURCES.md`, `review/` screenshots (1440 and 390 and 360: first viewport, one viewport down, mid-conversation, completed itinerary, handover, portal; before/after for fixes), `robots.txt`, `ENGINE-ISSUES.md` if any.

# EduYoung 2027: programme audit of the five concept sites

- **Auditor:** independent programme auditor (built none of the five sites). **Date:** 2026-12-10. Engine: `vendor/ey-engine.js` 2027.1.1 on every site.
- **Inputs read:** `FUNCTIONAL-BRIEF.md`, `DESIGN-MATRIX.md`, and every site's `DESIGN-NOTES.md` and `REVIEW.md`.
- **Method:** my own headless Playwright scripts. I did not start a server or use a shared MCP browser.
  - `tools/audit-journey.js`: first viewport plus J1 run through the real UI (home → conversation → itinerary → handover → portal) at 1440×900 and 390×844. It measures the AI field and the adviser control (bounding box, fully in viewport, covered or not) and the demo label. At the itinerary it counts visible contact fields and save/print controls, and at handover it counts pre-checked share items.
  - `tools/audit-seo.js`: static HTML scan plus JS-off and JS-on renders of all 21 public pages. Output is in `review-board/audit/seo-scan.json`.
  - `tools/audit-facts.js`: checks whether the service facts appear in crawlable text and in rendered text.
  - `tools/audit-mobile-input.js`: iOS zoom-on-focus risk and tap targets under 24 px.
- **Evidence:** 74 screenshots in `review-board/audit/`, named `<slug>-<d|m>-<step>.png`, plus `journey-log.json`. I opened and looked at every screenshot cited below.
- **Skills:** `ui-design:platform-audit` (command file read), `cro-auditor`, `seo-audit`, `technical-seo-audit`, `seo-content-writer`, `schema-markup`, `aeo-geo-optimizer`, `programmatic-seo`, `llms-txt`. All are logged in `skill-usage-programme.md`.

---

## 1. Platform and CRO comparison

### 1.1 First viewport: AI entry and human-adviser route (measured)

Size = rendered box in CSS px. "In VP" means the element sits fully inside the first viewport without scrolling and is not covered (hit-tested at its centre). The demo label was visible in the first viewport on all ten runs.

| Site | Width | AI entry (label · size · position) | Human route (label · size) | Label clarity |
|---|---|---|---|---|
| A Ahead | 1440 | Field labelled "질문" under the H1 "무엇을, 어디서, 언제부터 공부하고 싶어요?" · 299×62 · y285 · in VP | Header "상담사와 바로 이야기하기" 190×44, plus an inline text link 140×**16** | Clear. The adviser button is a deliberate outline, secondary to the filled 보내기 |
| | 390 | Field docked at the bottom · 249×66 · y725 · in VP | Header 156×40, plus the same 16 px-tall inline link | Clear. The inline link fails the 24 px minimum target (WCAG 2.5.8) |
| B Atlas | 1440 | Question card at the canvas centre, "물어보기" · 442×79 · y469 · in VP | Magenta "상담사와 이야기하기 · 무료" 184×40 | Clearest value cue: "무료" sits on the button |
| | 390 | Dock at the bottom · 276×72 · y762 · in VP | Header 139×40 | Clear |
| C Dossier | 1440 | Textarea "내 상황으로 바꾸기" + "문서에 반영하기" · 324×128 · y340 · in VP | Header 174×40 **and** a rail button 324×48 (y805) with staff faces | AI is framed as "edit the document", not "ask". Less obviously AI, very obviously safe |
| | 390 | 358×88 · y292 · in VP | Header 166×40 **and** an inline 254×48 button (y611) | Two human routes, both in the first viewport |
| D Guide | 1440 | Search "호주 유학 질문 검색" · 535×81 · y392 · in VP | Blue header "상담사 연결" 139×44 **and** a blue service panel with its own button 147×44 | Blue is reserved for the human route, so it is unmistakable |
| | 390 | 236×72 · y319 · in VP | Header 92×42, visible at every width and on every page | Clear |
| E Route | 1440 | Composer at the bottom of the left pane, "상황이나 질문 입력" · 309×64 · y787 · in VP, plus three starter rows | Header "상담사와 직접 상담 신청" 185×**36** | Clear, but the empty 경로표 gets more visual weight than the composer |
| | 390 | Composer 296×64 · y704 · in VP | Header "상담 신청" 70×**36**, plus the bottom tab "상담" | Two routes. Header target is under the 44 pt (iOS) and 48 dp (Android) guidance |

All five pass the brief's "discoverable from the first screen" test at both widths. In ranking order:
- **D and C** expose two human routes in the first viewport at desktop, and C does at mobile too. Their targets are 44–48 px.
- **A and B** have one strong header control.
- **E** relies on a 36 px header button, plus its tab bar on mobile.

Shots: `*-d-1-first.png`, `*-m-1-first.png`.

### 1.2 Is the itinerary visible before contact details?

All five pass. At the completed itinerary of J1, the run found **0 visible contact fields** on every site, and a save/print control without any contact step:

| Site | Control |
|---|---|
| A | "저장·인쇄" (desktop header; on mobile it sits inside 목록 view, one extra step) |
| B | "저장·인쇄" |
| C | "인쇄 · PDF로 저장" |
| D | "인쇄", plus a ♡ save |
| E | Printer icon with an aria-label on mobile; "저장·인쇄" on desktop |

Contact fields appear only on the handover screens, and they are optional and marked as never sent.

### 1.3 Handover consent (CRO anxiety factor)

| Site | Share items | Pre-checked | Evidence |
|---|---|---|---|
| **A Ahead** | 11 | **10** (only "full chat" unchecked) | `ahead-d-4-handover.png` |
| B Atlas | 9 | 0 ("아무것도 미리 체크해 두지 않았어요") | `atlas-d-4-handover.png` |
| C Dossier | 9 | 0, with a live preview "아직 아무것도 고르지 않았어요" | `dossier-d-4-handover.png` |
| D Guide | 9 | 0, with a live preview and "0개 항목" | `guide-d-4-handover.png` |
| E Route | 9 switches | 0 ("처음에는 모두 꺼져 있어요", "0 / 9줄 공유") | `route-d-4-handover.png` |

**New finding (not in Ahead's REVIEW.md or TESTS.md).** Ahead inherits the engine's `shareItems().def` defaults (`js/ahead.js:947`), so goal, situation, field, city, start, English, major and itinerary are all pre-ticked. The checkboxes are visible, so nothing is shared *silently*. But this is opt-out, and the brief asks for per-item consent. It is also the only site of the five that does this.

Recommendation: start every item unchecked, keep the existing "모두" shortcut, and copy B's or E's "핵심만 고르기 / 대화 기록 빼고 모두 켜기" pattern. The fix is one line: ignore `it.def`.

### 1.4 Does the concept's character survive the full journey?

Each site was walked through home → conversation → itinerary → handover → portal.

| Site | Survives | Where it weakens or collapses | Evidence |
|---|---|---|---|
| A Ahead | **Yes, at both widths.** The goal line with native selects, the giant month numeral, the season tint and the ruler persist into handover and portal, and the portal pins today's tasks at 오늘 on the same ruler | Handover is a plain three-column checkbox form inside the shell (the ruler leaves the first viewport). That is the weakest screen | `ahead-d-3b-scrub-end.png` (tint turns winter-blue, "멜버른은 겨울, 서울은 여름"), `ahead-d-5-portal.png`, `ahead-m-3-itinerary.png` (vertical ruler + thumb scrubber) |
| B Atlas | **Desktop yes.** Handover lets you tick items on the surface nodes; the portal lights task nodes on the route | **Mobile collapses into a generic dark list.** The surface becomes a 3:2 thumbnail ("지도 펼치기"), and the itinerary becomes native `<select>`s plus text. The magenta route is not visible in the itinerary viewport | `atlas-d-3-itinerary.png`, `atlas-d-5-portal.png` vs `atlas-m-3-itinerary.png`, `atlas-m-4-handover.png` |
| C Dossier | **Yes.** Paper sheets, serif headings, seal-ink confirmers and the "예시 문서 · 실제 학생 아님" stamp carry through handover (요청서 sheets) and portal (living file with status chips) | The portal's native file input renders "Choose File / No file chosen" in English. It is the only foreign, generic control in the journey | `dossier-d-3b-timeline-ledger.png`, `dossier-d-4-handover.png`, `dossier-m-5b-portal-task.png` |
| D Guide | **Yes, by design.** The sign system (green direction panel, blue services, yellow warning, brown places) carries every page, including 내 여정 and the portal | The portal's comparison review is the most conventional screen (radio cards). The whole concept *intends* to look like a public guide, so with the logo covered it reads as "a trustworthy guide", less as EduYoung | `guide-d-3-itinerary.png`, `guide-d-5b-portal-task.png` |
| E Route | **Yes, the most consistent.** Chips and the 경로표 slip persist into handover (a slip with 공유/안 함 switches) and portal (the same route spine goes live). The mobile tabs keep the model | None found. Its first screen is a tool with almost no "who is EduYoung" (that line sits in the slip footer only) | `route-d-3b-chip-recompute.png`, `route-d-4-handover.png`, `route-d-5-portal.png`, `route-m-3-itinerary.png` |

### 1.5 Platform conventions (ui-design:platform-audit, mobile web on iOS/Android)

- **Tap targets.**
  - Header human buttons are 36 px (E), 40 px (A, B, C) and 42–44 px (D). iOS HIG asks for 44 pt and Material for 48 dp, so all are below except D. All pass WCAG 2.5.8 (24 px).
  - The only sub-24 px interactive item found is Ahead's inline "상담사와 바로 이야기하기" link at 140×16. E's "처음부터" (45×21) and the logo home links (19–23 px tall) are borderline (`audit-mobile-input.js`).
- **Input zoom.** Every AI field is ≥16 px (Guide 18.3 px), so iOS Safari will not zoom on focus. A, B and E also declare `interactive-widget=resizes-content` and use `visualViewport`/`100dvh` for the keyboard. C and D do not; reviewers found no field covered.
- **Navigation patterns.**
  - E: bottom tab bar (대화 · 경로 · 상담) with icon plus label. This matches both platforms' tab conventions and is the most native-feeling mobile model.
  - B: 지도/목록 is an iOS-style segmented control.
  - C and D: hamburger menus with the human button kept outside the menu (correct; the primary action is not hidden).
  - A: a custom right-edge thumb scrubber. The right edge is not a system gesture on iOS or Android, so there is no conflict. The left edge (Safari back swipe) is unused.
- **Intentional departures (acceptable):**
  - A's scrubber as navigation;
  - B's pannable surface (mobile is list-first, so it does not fight page scroll);
  - E's chip editor as a modal sheet on mobile, which matches the platform sheet pattern.
- **Unintended conflict:** the dossier portal's native file picker. It shows English UI and, in a demo, it is the only control that touches a real local file. Recommend a demo "제출로 표시" toggle with no file access.

### 1.6 Scores (1–5)

| Site | Brand distinction | Trust | AI experience | Adviser discoverability | Mobile journey | Total |
|---|---|---|---|---|---|---|
| **A Ahead** | **5** | 3 | 4 | 4 | 4 | 20 |
| **B Atlas** | 4 | 3 | 4 | 4 | 3 | 18 |
| **C Dossier** | 4 | **5** | 4 | **5** | 4 | **22** |
| **D Guide** | 3 | **5** | 4 | **5** | 4 | 21 |
| **E Route** | 4 | 4 | **5** | 4 | **5** | **22** |

Justifications (each tied to a visible decision or a tested interaction):

- **A Ahead**
  - **Brand 5.** "12 ──── ?" giant tabular numerals on the first screen (`ahead-d-1-first`). The season tint changes under the playhead: I pressed End on the slider and the stage turned winter-blue with "멜버른은 겨울, 서울은 여름" (`ahead-d-3b-scrub-end`). Tight timing is drawn as folded months ("접힌 5개월"). On mobile the ruler becomes vertical with a thumb scrubber (`ahead-m-3-itinerary`).
  - **Trust 3.** Strengths: 확인 필요 flags say who confirms; 1998 and 무료 appear in the first viewport. Against that, 10 of 11 share items are pre-ticked (`ahead-d-4-handover`).
  - **AI 4.** Replies are placed on months, and "2027년 3월로 이동" walks the playhead. The question with IELTS chips is visible after the first send (`ahead-d-2-conversation`). The reply pane is narrow (384 px tall at 1440×900).
  - **Adviser 4.** 190×44 header button on every mode, but styled as an outline. The secondary inline link is 16 px tall.
  - **Mobile 4.** Docked keyboard-safe field, a sticky goal strip and the thumb scrubber. Print is one step deeper (inside 목록).
- **B Atlas**
  - **Brand 4.** The desktop surface (ink, chart-magenta route, A-L × 1-12 grid, hatched past) is the most radical composition in the programme (`atlas-d-3-itinerary`). It is lost on mobile (`atlas-m-3-itinerary`).
  - **Trust 3.** Strengths: consent is opt-in, "?" marks sit on the edge they qualify, and the human button says "무료". Against that, the dark instrument look and small mono labels read as experimental to parents, and the service facts (1998, Brisbane) are not in visible page text (§2).
  - **AI 4.** A reply spawns nodes: five "방금 이해함" condition nodes, satellite answer chips and lanes (`atlas-d-2-conversation`). The toast "먼저 볼 길이 '영어 먼저'에서 '석사'로 바뀌었어요" explains the change (`atlas-d-3-itinerary`). Surface labels are still small at overview scale.
  - **Adviser 4.** Magenta, fixed top-right, 184×40.
  - **Mobile 3.** The journey completes, after the reviewer's dock-overlap fix. It is a list with native selects; the route drawing needs "지도 펼치기".
- **C Dossier**
  - **Brand 4.** Paper sheet, Noto Serif KR, seal-ink confirmer seals (`dossier-d-1-first`). Distinct, but in a familiar "document" genre.
  - **Trust 5.**
    - The whole sample plan is shown before any ask, stamped "예시 문서 · 실제 학생 아님".
    - Every uncertain claim carries a 학교, 이민 or 본인 seal.
    - The letterhead says "1998년 브리즈번에서 시작 · 상담·학교 지원 무료".
    - The consent sheet starts empty and shows a live preview.
    - The tight-timing ledger strikes past months instead of alarming (`dossier-d-3b-timeline-ledger`).
  - **AI 4.** Answering rewrites sections with tracked-change highlights. The margin question quotes the visitor's words back (`dossier-d-2-conversation`). On mobile the open question is a pointer, "남은 질문 1개 · 영어 점수 · 2절 옆에서 답하기", away from the margin (`dossier-m-2-conversation`).
  - **Adviser 5.** Two first-viewport routes at both widths (48 px rail button with staff faces).
  - **Mobile 4.** Coherent single column. The page is long and the file chooser is in English.
- **D Guide**
  - **Brand 3.** The Australian guide-sign rule is coherent and semantic (`guide-d-1-first`), but it intentionally resembles a public-service site, so EduYoung-specific recall is lowest.
  - **Trust 5.** Verification marks (● ◐ ◉), "이 페이지로 알 수 있는 것 / 알 수 없는 것", blue reserved for humans, empty consent with preview (`guide-d-4-handover`), and 15 crawlable guide pages.
  - **AI 4.** The answer leads with the direct reply "2027년 3월 시작은 빠듯해요." and then an editable understood sentence with underlined tokens (`guide-d-2-conversation`). Context crosses search → 내 여정 → consult → portal.
  - **Adviser 5.** Blue "상담사 연결" on every page and width, plus a services panel beside the search.
  - **Mobile 4.** Search-first layout, sticky section chips and a one-line conditions summary (`guide-m-3-itinerary`).
- **E Route**
  - **Brand 4.** A 경로표 slip with a perforated edge, cobalt spine, dot leaders to mono figures, and hatching only where time is compressed (`route-m-3-itinerary`). It is closer to a well-made SaaS tool than to a brand world.
  - **Trust 4.** Assumptions are stated, every figure says 샘플 수치, "맞지 않아요" carries equal weight, and all switches start off. The first screen says little about who EduYoung is, and content is JS-only (§2).
  - **AI 5.** Tested: I changed the 시작 chip from 2027.03 to 2027.07.
    - The slip recomputed with the old values struck: 준비 3개월→7개월, 총 기간 21–27→25–31개월, 과정 끝 shifted.
    - The "먼저" marker moved to 석사.
    - The chat logged "직접 수정 · 시작 2027.03 → 2027.07 / 총 기간 21–27개월 → 25–31개월 · 빠듯함 풀림" (`route-d-3b-chip-recompute`).
  - **Adviser 4.** Present on every view, but 36 px tall. Mobile has the tab bar as well.
  - **Mobile 5.** Three tabs, a sticky summary "경로 B 영어 먼저 24–35개월 질문 6개 빠듯", a "새 계산" badge on the 경로 tab, and a keyboard-safe composer (`route-m-2-conversation`).

### 1.7 CRO recommendations (ICE = (Impact + Confidence + Ease) / 3)

| # | Site | Change | ICE |
|---|---|---|---|
| 1 | A | Start share items unchecked (ignore `it.def`) and keep a "핵심만 고르기" shortcut | 8.7 |
| 2 | B, E | Put one server-rendered service sentence in visible text (see §2.4). Today it is JS-only (E) or missing (B) | 8.0 |
| 3 | E (and A, B, C) | Raise the header human button to ≥44 px (E is 36, A/B/C are 40) | 7.7 |
| 4 | A | Pad the inline "상담사와 바로 이야기하기" link to ≥24 px tall | 7.7 |
| 5 | C | Replace the portal's native file input with a demo toggle and Korean copy | 7.3 |
| 6 | B | On mobile, auto-expand the map card when the route first completes, so the itinerary keeps the concept's drawn route | 6.3 |
| 7 | E | Show "1998년 브리즈번 · 상담·학교 지원 무료" on the mobile 대화 tab (desktop shows it in the slip footer) | 6.0 |
| 8 | D | Add one EduYoung-specific cue to the header (e.g. the Brisbane-since-1998 line Dossier uses) so the civic look still carries the brand | 5.7 |

Social proof is intentionally absent (claims policy: no testimonials). The permitted substitute, real staff first names and portraits with no credentials, is used well by C and D.

---

## 2. SEO / AEO review

### 2.1 Per-site technical scan (21 public HTML pages)

The figures come from `tools/audit-seo.js` and `review-board/audit/seo-scan.json`. "No-JS text" is the visible text length with JavaScript disabled.

| Check | A Ahead (1 page) | B Atlas (1) | C Dossier (3) | D Guide (15) | E Route (1) |
|---|---|---|---|---|---|
| `lang="ko"` | ✔ | ✔ | ✔ all | ✔ all | ✔ |
| `<title>` (unique, accurate) | ✔ 41 chars | ✔ 34 | ✔ 28–34 | ✔ 24–48, unique per page | ✔ 28 |
| Meta description | ✔ 100 chars | ✔ 87 | ✔ 70–90 | ✔ 60–133, unique | ✔ 101 |
| `robots` meta | `noindex, nofollow` ✔ | ✔ | ✔ ×3 | ✔ ×15 | ✔ |
| `robots.txt` | `Disallow: /` ✔ | ✔ | ✔ | ✔ | ✔ |
| Canonical | none (correct for staging) | none | none | none | none |
| Open Graph | none | none | none | ✔ 5–6 tags | none |
| Heading outline | ✖ **two `<h1>`** (hidden list-view "내 여정표" + visible question) | ✖ **duplicate `<h1>`** (list view) and two empty `<h2>` | ✔ one H1 → H2 sections → H3/H4 | ✔ one H1 per page; guide pages use answer-phrased H2s | ⚠ one empty `<h3>` |
| Landmarks | banner, nav, main, contentinfo ✔ | ✖ **two `<main>`** (`#surfaceMain` + hidden `#list`), no contentinfo | ✔ | ✔ | ⚠ no contentinfo (footer lives in the slip) |
| No-JS crawlable text | 499 chars; H1, field and service line present | **203 chars**; H1 and composer only | 1,345 chars; the whole sample plan is server-rendered | 1,500–4,100 chars per guide page | **214 chars**; the noscript says "자바스크립트가 필요해요" |
| Images without `alt` | 0 / 2 | 0 / 1 | 0 / 9 | 0 on every page | 0 / 1 |
| JSON-LD syntax | valid | valid | valid (index) | valid on all pages | valid |
| JSON-LD types | EducationalOrganization + 2 free Offers | EducationalOrganization + 2 Offers | EducationalOrganization + Offer | EducationalOrganization, Service, BreadcrumbList, WebPage(about City/State), CollectionPage | EducationalOrganization + 2 Offers |
| Service facts in no-JS text (1998 · Brisbane · free consultation/application) | ✔ all | ✖ only in meta description, JSON-LD and the JS list view | ✔ letterhead + footer | ✔ "EduYoung은 이런 곳이에요" block | ✖ JS-only (slip footer) |

**JSON-LD truthfulness.** Every claim I found is supported by the brief:
- founded 1998;
- foundingLocation Brisbane;
- legalName Young Education Centre Pty Ltd;
- free consultation and free school application (price "0" AUD);
- local support after arrival;
- for Guide, City/State facts (Brisbane in Queensland, Melbourne in Victoria) and the build date.

There are no invented addresses, phone numbers, ratings, courses or FAQPage markup. Remarks:
- **B:** `name` is "EduYoung (Young Education Centre Pty Ltd)". Split it into `name` + `legalName` as the others do.
- **B and E:** the structured data describes facts the visitor cannot see without JavaScript (E) or at all (B). Google's guidelines expect structured data to reflect visible content.
- **All:** no `url` or `logo`. That is correct for now: add them only with the production domain. Do not invent an address or phone number; take them from EduYoung.
- **D:** BreadcrumbList `item` values are relative (`index.html`). Make them absolute canonical URLs at launch, as the team already notes.

### 2.2 Staging stays out of search

- Every public HTML page on all five sites has `noindex, nofollow`, and each site has `robots.txt` with `Disallow: /`.
- The one other HTML file in a deploy folder, `sites/guide/review/brandkit.html`, already had `noindex`.
- **Important nuance (technical-seo-audit).** On GitHub Pages *project* sites (`https://<user>.github.io/<repo>/`), crawlers read `robots.txt` only at the host root. A `robots.txt` inside `/<repo>/` or `/<repo>/sites/<slug>/` is ignored.
  - The per-page `noindex` meta is therefore the control that actually works. It is present everywhere, so staging is protected.
  - Do not "fix" this by disallowing at the root. A root Disallow stops crawlers from ever seeing `noindex`, and linked URLs can then be indexed without content.
- **Gap.** Non-HTML files in each site folder cannot carry `noindex`: `review/*.png`, `review/*.pdf`, `*.md` (REVIEW, TESTS, DESIGN-NOTES, skill-usage), and in Guide, `_src/` (about 4 MB of raw JPEGs and template fragments). If the folder is deployed as-is these files are public and indexable. Recommendation: deploy only the runtime files (an artifact that excludes `review/`, `_src/`, `*.md`, `brand-profile.json`), or add a Jekyll `_config.yml` `exclude:`.

### 2.3 Safe fixes I made

| File | Fix | Why |
|---|---|---|
| `sites/guide/review/brandkit.html` | Added `<meta name="description">` ("…내부 검토용 아이덴티티 키트예요. 공개 페이지가 아니에요.") | It was the only HTML file in a deploy folder without a description. `noindex` and `lang` were already present |

Nothing else in the allowed category needed fixing: no missing `noindex`, `robots.txt`, description or `lang`, and no invalid JSON-LD. Everything below is a recommendation only. I did not edit it.

### 2.4 Recommendations (not applied)

| Sev | Site | Recommendation |
|---|---|---|
| High | B, E | Add a server-rendered, visible service sentence, e.g. in the header or footer HTML (seo-content-writer; every fact comes from the brief): **"EduYoung(Young Education Centre Pty Ltd)은 1998년 브리즈번에서 시작한 유학 상담 기관이에요. 호주 유학과 생활을 알아보는 한국어 사용 학생과 가족에게 상담과 학교 지원을 무료로 하고, 도착한 뒤에도 현지에서 도와요."** That makes the JSON-LD truthful to visible content and gives crawlers and answer engines a quotable definition |
| High | E | Without JS the page is an empty shell. Render the intro, the starter questions and the service line in HTML and let JS enhance them |
| High | all | Exclude `review/`, `_src/` and `*.md` from the Pages deploy (§2.2) |
| Medium | A | Demote the hidden list-view heading "내 여정표" to `<h2>` so the page has one H1 |
| Medium | B | Make `#list` a `<section>` (not a second `<main>`) and demote its `<h1>`; fill or remove the two empty `<h2>`s; add a `<footer>` landmark containing the service sentence |
| Medium | B | Split JSON-LD `name` into `name` + `legalName` |
| Low | E | Remove the empty `<h3>` and add a `<footer>`/contentinfo |
| Low | A, B, C, E | Add Open Graph tags (title, description, image) at production. Messaging-app previews (KakaoTalk) matter for this audience |
| Production | all | Flip `noindex` to `index, follow` **only** on the home page and the guide/content pages. Keep `search.html`, `journey.html`, `consult.html` and `portal.html` (D), `handover.html` and `portal.html` (C), and the hash views (A, B, E) `noindex` permanently, because they show personal state and thin search results. Add absolute `<link rel="canonical">`, a root `robots.txt` with a `Sitemap:` line, and an XML sitemap of the indexable pages only |

### 2.5 AEO / GEO (aeo-geo-optimizer)

- **D Guide is the only concept that answer engines could cite.**
  - It has answer-phrased H2s ("석사: 전공을 깊게 하거나 바꿀 때").
  - Each page has "이 페이지로 알 수 있는 것 / 알 수 없는 것".
  - Verification marks tell an LLM which statements are general guidance and which need a school check.
  - Pages carry `WebPage.dateModified`.
  - Scorecard: direct answers 4, structure 5, schema 4, freshness 3 (no visible date), source attribution 2 (by policy there are no external figures), quotability 4.
- **C Dossier.** Its 자주 묻는 질문 section is real on-page Q&A. FAQPage markup would be truthful there, but Google has limited FAQ rich results to government and health sites since 2023, so the value is low. Optional.
- **A, B, E** are applications, and their AEO value comes only from the service sentence above.
- **Across the programme.** Never add statistics, fees or outcomes to "improve citability". The claims policy overrides AEO advice about data density.

### 2.6 programmatic-seo and llms-txt: applicability decisions

- **programmatic-seo: not applied, no pages generated.**
  - The obvious pattern is Guide's city × study-type matrix (e.g. "멜버른 회계 유학", "골드코스트 조기유학"). Every useful entity page needs entity-specific facts: fees, entry requirements, intakes, school lists. The claims policy forbids all of these.
  - Without those facts, the pages would be templated near-duplicates with the city name swapped. That is the "doorway page" anti-pattern the skill itself warns against.
  - **Needed for production:**
    - a dated, sourced data set owned and maintained by EduYoung (schools and courses per city, each fact with source and review date);
    - adviser review of each page's unique introduction;
    - hub-and-spoke internal links from the existing guide hubs;
    - sitemap inclusion only after review.
  - Start with the 3 cities × 3 study types (9 pages), hand-written, and measure before templating.
- **llms-txt: not generated.**
  - Staging is `noindex`, so an `llms.txt` would invite AI crawlers to unverified demo content. Like `robots.txt`, it is only discovered at the host root, which a project subfolder is not.
  - **For production:** a curated `/llms.txt` at the domain root with:
    - a two-sentence description of EduYoung (the service sentence above);
    - links to the guide hubs (도시, 공부 종류, 준비 단계), "EduYoung은 이런 곳이에요" and the consult page;
    - no demo or AI pages.
  - It needs EduYoung's sign-off on every fact. Allowing or blocking AI crawlers (GPTBot, ClaudeBot, PerplexityBot) in the root `robots.txt` is a business decision to record first.

---

## 3. Summary judgements

- **Strongest brand distinction: A Ahead.** Covering the logo still leaves an unmistakable site:
  - the "12 ──── ?" span numerals on the first screen;
  - a season tint that changes as you scrub (tested: End on the slider → winter-blue stage with "멜버른은 겨울, 서울은 여름", `ahead-d-3b-scrub-end.png`);
  - tight timing drawn as folded months.
  - Unlike B, the idea survives on a phone as a vertical ruler with a thumb scrubber (`ahead-m-3-itinerary.png`).
  - Runner-up: B Atlas has the most radical desktop composition (`atlas-d-3-itinerary.png`), but it collapses to a generic dark list at 390 px.
- **Inspires the most trust: C Dossier.**
  - It shows the complete deliverable, stamped "예시 문서 · 실제 학생 아님", before asking for anything (`dossier-d-1-first.png`).
  - Every uncertain claim carries a seal naming who confirms it (학교 / 이민 / 본인).
  - The letterhead states "1998년 브리즈번에서 시작 · 상담·학교 지원 무료".
  - Tight timing is a calm ledger of struck-through months (`dossier-d-3b-timeline-ledger.png`).
  - The consent sheet starts empty, with a live "아직 아무것도 고르지 않았어요" preview (`dossier-d-4-handover.png`).
  - It also has two human routes in the first viewport at both widths.
  - D Guide is a close second: verification marks, blue reserved for people, and the best SEO.
- **Best AI experience: E Route.** The conversation visibly writes editable assumption chips, and editing one recomputes the plan in place with an explanation. Tested in `route-d-3b-chip-recompute.png`:
  - 시작 2027.03 → 2027.07;
  - the slip strikes 3개월 → 7개월 and 21–27 → 25–31개월;
  - the "먼저" marker moves to 석사;
  - the chat logs "빠듯함 풀림".
  - No other concept makes cause and effect this legible, and it carries through on mobile via the "새 계산" badge.

### Audience fit, usability trade-offs, implementation complexity

Own JS excludes the shared engine (59 KB) on every site.

| Concept | Audience fit | Usability trade-offs | Own JS | Pages | Maintenance risk |
|---|---|---|---|---|---|
| A Ahead | 20s–30s students imagining the year. Strong fit. The season and lived-moment layer gives the "what will it feel like" brief point its best answer | One-screen surface with inner scroll panes; lane labels run under the playhead; month cells clip in "과정 끝까지"; pre-ticked consent; print is one step deeper on mobile | 86 KB + GSAP 72 KB (≈216 KB with the engine) | 1 (5 hash modes) | **High.** Custom scrubber physics, a layout that swaps axes at 900 px, and month-geometry measurement |
| B Atlas | Undecided explorers on desktop. Weak fit for parents and on mobile | Small text at overview scale; about 55 tab stops before regions; the list view is the real accessible path; mobile loses the concept | 125 KB (+ a 523 KB SUIT subset font; 778 KB transferred on first load) | 1 | **Highest.** Custom spring camera, semantic LOD, lasso selection, world/screen coordinate layout |
| C Dossier | Parents and cautious professionals. Best fit for the trust-led brief | A long document; on mobile the open question sits screens away (a pointer mitigates it); English file chooser in the portal | 83 KB split across 4 page scripts | 3 | **Low to medium.** Content-led and easy to re-word; per-section diff rendering is the only complex part |
| D Guide | Parents and postgraduates who want official clarity; the SEO/content channel | The least distinctive brand; context crosses four pages through localStorage; 15 content pages need continual fact review | 101 KB across 5 scripts | 15 (built from `_src/` by `tools/guide-build.js`) | **Low code risk, high content risk.** Every guide claim must be kept true; the build step must be kept |
| E Route | Time-poor professionals and decisive graduates | Tool-first: a cold visitor gets little "who is EduYoung"; JS-only content; 36 px header button | 98 KB | 1 (hash views) | **Medium.** Chip editor, WAAPI flights and recompute diffing, all in one file |

**Programme note.** The two highest-scoring concepts are complementary. C's trust mechanics (deliverable first, confirmer seals, empty consent) and E's visible cause and effect (chips → recompute → change log) do not compete structurally. D's crawlable guide layer is the only concept with an SEO footprint, so it is worth keeping as the content tier whichever concept is chosen.

## Lead follow-up (2026-12-10)
- Ahead handover now starts with every item unticked (opt-in) — `sites/ahead/js/ahead.js:947`.
- Atlas and Route: crawlable service description (1998 · Brisbane · free consultation and application) added in `<noscript>` so it is present without JavaScript; first screens unchanged.
- Deploy note accepted: per-page `noindex` is the effective control on GitHub Pages; repositories are public by nature, so docs and review screenshots are visible on GitHub but not linked from indexable pages.

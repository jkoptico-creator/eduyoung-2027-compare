# Research shortlist — five references for EduYoung 2027

Review date: **2026-12-09**. "Current" Awwwards = homepage featured set and SOTD/SOTM/travel/education/culture/architecture archives as loaded on that date (`sources/awwwards-record.md`).

## How the three sources fed the shortlist

| Source | Accessible? | What it contributed |
|---|---|---|
| Awwwards (awwwards.com) | Headless 403; read fully in a real browser session | 10 featured entries + 6 archive pages scanned; 11 candidates taken forward (Griflan Labs, 6G Studio, PDA Architecture, Kiss Branding, Lithuania Travel, Hedwig, Kino Pavasaris, Where Opportunity Takes Root, Tracing Art, David Whyte, Casa Momo, Lexi's World, Polpharma Biologics). Finalists: **Tracing Art, Griflan Labs, Lithuania Travel**. |
| Figma — Top web design trends for 2026 | Full article read (13 trends + 3 AI trends) | Principles, not finalists: *experimental navigation* (interactive maps, nonlinear journeys — cited Google Arts & Culture, which we inspected) → Concepts A and B; *sustainable/accessible web design* (keyboard-only flows, no dark patterns) → C and D; *AI chatbots* and *progressive lead nurturing* (forms that learn over time instead of asking everything up front) → D and E; *motion with purpose / scrollytelling* → A. Explicitly rejected for EduYoung: neumorphism, retrofuturism, Y2K maximalism — no user purpose here. Headspace (vibrant colour) inspected; its "start from how you feel" entry and stated AI limits informed E's tone. |
| Tabnav — 60 best website design examples | Full article read (60 examples + trends section) | 9 candidates inspected (Typeform, Wispr Flow, Flourish Commerce, August Health, Origin, KINHIVE, Chargetrip, Travelwise — domain no longer resolves, Polpharma via Awwwards). Finalists: **Flourish Commerce, Chargetrip**. Supporting principles: Origin (AI answers as baseline-vs-change tables, team beside the AI), KINHIVE (reason-first suggestions with an equal "not a fit" control), August Health (status chip per document in a family portal), Typeform (later questions quote earlier answers). Tabnav's own trend list (human-centred storytelling, accessibility-first, purposeful motion) set the review bar. |

22 distinct candidates were opened in headless Chromium with desktop, 390px mobile, a deeper page and one interaction each (`notes-batch-a/b/c.md`, `screens/`). Travelwise could not be inspected (DNS failure, recorded).

## The five finalists

### 1. Tracing Art — Getty → Concept A "Ahead" (bold, experimental)
- **Live URL:** https://www.getty.edu/tracingart/ · **Source:** Awwwards Site of the Day · **Reviewed:** 2026-12-09
- **Inspected:** the full home story (~81,000px, 20 scroll checkpoints), the menu panel, artwork captions, mobile view.
- **Memorable decision:** one artwork stays fixed while a year scrubber beneath it moves through its history (1669 → 1944); the subject never changes, time does.
- **Why it helps a student:** studying abroad is a sequence over time. Keeping the student's own goal fixed while they scrub from today to the end of the first semester shows both what to do and what each month might feel like.
- **Fails if copied literally:** 80k px of scroll with no early action, nowhere to ask, heavy on phones.
- **Reinterpretation:** the time scrubber becomes the primary navigation and the itinerary itself; the question is asked at "today" on the first screen; the scale is months (with the tight-timing warning made visible as compressed space), not decades.
- **Evidence:** `screens/tracingart-home-desktop.png` (scrubber), `tracingart-deep-desktop.png` (data-cloud chapter).

### 2. Griflan Labs → Concept B "Atlas" (bold, experimental)
- **Live URL:** https://labs.griflan.com/ · **Source:** Awwwards Site of the Day, 9 Dec 2026 · **Reviewed:** 2026-12-09 (needs WebGPU; rendered with WebGPU flags)
- **Inspected:** overview, drag to pan, wheel zoom out/in, click into one project cluster, about/services, mobile.
- **Memorable decision:** the whole body of work is one pannable, zoomable surface — overview first, detail on zoom.
- **Why it helps:** a student with an incomplete thought needs to see the whole option space (cities × study types × pathways) before narrowing; a spatial overview makes trade-offs visible at a glance.
- **Fails if copied literally:** WebGPU-only, inaccessible to keyboard/screen readers, disorienting on phones, no clear action.
- **Reinterpretation:** a DOM/SVG canvas where the student's question is placed at the centre and the engine's options bloom as regions; the itinerary is a drawn route through chosen nodes; an always-available list view and keyboard focus order give the same content linearly; no WebGPU.
- **Evidence:** `screens/griflan-home-desktop.png`, `griflan-interaction.png` (after drag).

### 3. Flourish Commerce → Concept C "Dossier" (conservative, trust-led — parents)
- **Live URL:** https://www.flourishcommerce.com/ · **Source:** Tabnav #43 · **Reviewed:** 2026-12-09
- **Inspected:** home (hero audit card with numbered pins, ROI calculator, "You are here" process map), /pricing + FAQ, /our-work, mobile home and menu.
- **Memorable decision:** the deliverable is on the homepage — a real sample audit with numbered pins, each explained beside it.
- **Why it helps:** a parent or time-poor applicant decides on trust; showing a complete sample itinerary, annotated so every part is explained, proves what they'll receive before they type anything.
- **Fails if copied literally:** CRO effort/impact metrics mean nothing to families; e-commerce green/black; a calculator implying outcomes would be risky for visa/cost.
- **Reinterpretation:** an annotated sample study plan (clearly marked 예시) that the visitor converts into their own by answering in place; pins explain "why this is here / who confirms it"; print-quality document identity.
- **Evidence:** `screens/flourish-interaction.png` (pin 4 active), `flourish-deep-desktop.png`.

### 4. Lithuania Travel → Concept D "Guide" (conservative, trust-led — public-service clarity)
- **Live URL:** https://lithuania.travel/en · **Source:** Awwwards nominee · **Reviewed:** 2026-12-09
- **Inspected:** home, mega-menu, a place page, "Search with AI" panel, one suggested question → AI answer (generic, no personal data), mobile.
- **Memorable decision:** AI lives inside ordinary search — a suggested question returns a day-by-day plan linked to the site's own pages.
- **Why it helps:** students and parents already search; putting the AI where they type "멜버른 회계" keeps it unintimidating and grounds answers in browsable guide pages.
- **Fails if copied literally:** the plan is disposable chat text that can't be saved or inspected; long bubbles bury it on mobile.
- **Reinterpretation:** search results show an AI answer block that resolves into a saved "내 여정" page (sections linked to city/study-type guide pages), alongside normal guide results; civic-grade, accessible design system.
- **Evidence:** `screens/lithuania-interaction-3.png` (AI answer), `lithuania-interaction-2.png` (mega-menu).

### 5. Chargetrip → Concept E "Route" (conversation + decision hybrid)
- **Live URL:** https://www.chargetrip.com/ and public planner https://go.chargetrip.com/ · **Source:** Tabnav #45 · **Reviewed:** 2026-12-09
- **Inspected:** home scroll, Products mega-menu, the public planner (loaded, nothing entered).
- **Memorable decision:** a route reduced to one receipt-like card (stops, totals) next to editable assumptions; the planner works without login.
- **Why it helps:** a study plan is a set of assumptions (city, start, English, budget sensitivity). If the conversation writes those as editable chips and the itinerary recomputes live, the student sees cause and effect — the core of decision-making.
- **Fails if copied literally:** B2B framing, dark/orange tech mood, a geographic map is the wrong metaphor for study pathways.
- **Reinterpretation:** chat on one side writes assumption chips; the other side is a "receipt" of the chosen route (stages, duration, sample cost band, open questions) with alternative routes; each option carries a plain reason and an equal "맞지 않아요" control (principle from KINHIVE, without match percentages).
- **Evidence:** `screens/chargetrip-deep-desktop.png` (planner), `kinhive-deep-desktop.png` (reason card).

## Not selected (and why)
Origin (strong, but its AI is a decorative demo behind sign-up; its baseline-vs-change table principle is given to E and D), KINHIVE (principle absorbed into E), Typeform (one-question-per-screen is too slow for a free-text first question; "quote earlier answers back" principle given to C), Google Arts & Culture (scale browsing overlaps A's scrubber), Hedwig (editorial corners memorable but service ladder overlaps C), PDA Architecture (fact row principle given to C/D), Polpharma (rule-driven shape system — principle offered to D), Kino Pavasaris (out of season, schedule empty), Headspace, August Health, Wispr Flow, Kiss Branding, Lexi's World, David Whyte, 6G Studio (no Hangul at all), Casa Momo, Where Opportunity Takes Root (no input; guided story only).

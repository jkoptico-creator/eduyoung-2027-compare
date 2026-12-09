# Design matrix — internal review before implementation (2026-12-09)

Starting positions for each team. Teams may refine anything except the **structural** rows (navigation model, AI placement, itinerary format), which keep the five sites structurally distinct.

| Dimension | A · Ahead (bold) | B · Atlas (bold) | C · Dossier (trust: parents) | D · Guide (trust: public-service) | E · Route (hybrid) |
|---|---|---|---|---|---|
| Reference | Tracing Art (Getty) | Griflan Labs | Flourish Commerce | Lithuania Travel | Chargetrip (+ KINHIVE principle) |
| Opening composition | One sentence field pinned at "오늘" on a full-width month ruler running to the first semester; the rest of the screen is the future, mostly empty until you ask | Full-screen surface; question field at its centre, faint option regions (cities, study types) around it at the edges of legibility | A complete annotated sample plan as a paper document, pins in the margin; a short headline and a plain "내 상황으로 바꾸기" field beside it | Conventional header, very large search bar ("멜버른 회계 3월" style), popular questions, guide categories; looks like a trustworthy public guide | Two-pane tool: conversation left, an empty receipt on the right with dotted stage placeholders that fill as you talk |
| **Navigation model** (structural) | The time scrubber *is* the navigation (drag / arrow keys / month buttons); minimal menu | Pan / zoom canvas + mini-map + always-available list view | Conventional top nav; single long document with table of contents and anchors | Mega-menu + breadcrumbs + search; multi-page directory (city / study-type guide pages) | App shell; on mobile three tabs (대화 · 경로 · 상담); no marketing scroll |
| **AI placement** (structural) | Input lives at the "today" marker; replies become annotations placed along the timeline | Centre of the canvas; each reply spawns or re-arranges nodes | Inside the sample: answering rewrites the annotated document in place, pin by pin | Inside search: results page = AI answer block + regular guide results | Persistent left column; each turn writes editable assumption chips |
| **Itinerary format** (structural) | Horizontal (mobile: vertical) month timeline: milestones + lived moments, scrub to inspect; tight timing shown as compressed months | Drawn route through chosen nodes; zoom into a node for detail; list mode = ordered stages | Printable report: numbered sections with margin annotations ("왜 / 누가 확인") and a checklist | Saved "내 여정" page: sections linked to guide pages, heart-to-save, print view | Receipt card: stages, totals (duration, sample cost band, open questions); alternative routes as tabs; assumptions panel edits it live |
| Typography (start) | Large tabular month numerals + a contemporary Korean sans for moments (e.g. SUIT / Pretendard) | Mono labels + geometric Korean sans; small, precise type on a large surface | Korean serif headings (Noto Serif KR / Gowun Batang) + quiet sans body; document hierarchy | Highly legible public-service sans (Wanted Sans / IBM Plex Sans KR); generous sizes | Sans + tabular mono figures (receipt) |
| Imagery | Season/city photographs that change with scrub position (Commons, credited) | No photography: diagrammatic surface | Sparse documentary photography or none; the document is the image; real staff portraits optional (no credentials) | Place photography for guide pages (Commons, credited) | None: line, stage and route marks |
| Colour (start) | Light that shifts with the season under the scrubber (purposeful) on a calm neutral base | Dark ink surface, one signal accent | Paper cream, ink, annotation highlight | White, deep civic green/teal, AA-strong neutrals | Off-white, graphite, one route colour |
| Motion | Scrub-linked (drag + GSAP/rAF), momentum, reduced-motion = stepped | Spring pan/zoom, node bloom; reduced-motion = instant | Almost none: pin focus, highlight draw | Functional only (menus, result reveal) | Receipt lines recompute / tick; chip insertion |
| Mobile flow | Vertical timeline, thumb scrubber at the edge; input docked at bottom | List-first with a compact canvas card; tap node → sheet | Single column, annotations inline under each section | Search-first, standard stacked guide; bottom-sheet answer | Tabs; sticky summary bar on the receipt; keyboard-safe input |
| Primary audience | 20s–30s students imagining the year | Undecided explorers | Parents | Parents and postgraduates who want official-feeling clarity | Time-poor professionals, decisive graduates |

## Pairwise check (≥4 dimensions incl. ≥1 structural)
Every pair differs on all three structural rows (navigation, AI placement, itinerary format) and on at least three of opening composition / typography / imagery / colour / motion. Closest pair: **C vs D** (both trust-led). They differ in navigation (single document vs multi-page directory), AI placement (rewrite-in-place vs search), itinerary (annotated report vs linked saved page), typography (serif document vs public sans), imagery (none/sparse vs place photography), colour (paper vs civic) — 6 of 9. **A vs E** (both show a plan over time): navigation (scrubber vs app tabs), AI (timeline annotations vs chat column writing chips), itinerary (timeline vs receipt), imagery (photos vs none), motion (scrub vs ticking) — 5 structural+visual differences. No pair collapses into the same site after removing colour and fonts.

## Programme-wide skill allocation
| Skill | Team(s) |
|---|---|
| visual-style-presets | A, B (concept exploration) |
| hallmark | C, E (distinctiveness critique) |
| emil-design-eng | A, E (interaction polish) |
| apple-design | B, D (motion/material critique; gesture for B) |
| taste-skill:taste-skill (design-taste-frontend) | A, B, E |
| taste-skill:soft-skill (high-end-visual-design) | A, C |
| taste-skill:minimalist-skill | C, D |
| taste-skill:brutalist-skill | B (evaluate for the surface's labelling system) |
| taste-skill:brandkit | D (public-service identity kit) |
| taste-skill:image-to-code-skill | C (convert the team's own annotated wireframe image to code) |
| liquid-glass, progressive-blur, staggered-word-reveal, reveal-hover-effect | Each team evaluates against its concept and records adopt/reject with reason |
| animate / gsap / css-animations | A (gsap), B (animate), C/D (css-animations), E (animate + css-animations) |
| pricing-page | Not applicable to any team (no pricing; consultation and application are free) — recorded |
| taste-skill:redesign-skill | Lead only: protects the existing public homepage route (unchanged) |

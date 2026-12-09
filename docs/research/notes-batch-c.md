# Reference research, batch C

Reviewed 2026-12-09 using headless Chromium (Playwright). Desktop viewport was 1440x900. Mobile was 390x844 at 1x with an iPhone user agent. The scripts are in `10_concepts-2027/tools/` (`research-c-pass1.js`, `-pass2.js`, `-pass3.js`, `-tracing.js`, `-heavy.js`, `-gpu.js`) and screenshots are in `research/screens/`. All observations below come from the screenshots and the DOM text dumps. No forms were filled. Where a cookie banner offered a choice, I picked Deny/Reject.

---

## 1. Tracing Art (Getty)
- **URL / source:** https://www.getty.edu/tracingart/ · Awwwards SOTD · **HTTP 200**
- **Inspected:** I scrolled the whole home story (about 81,000 px, 20 checkpoints), opened the menu panel, read the artwork captions, and loaded the mobile view. The Provenance Index links lead off-site and I did not open them.
- **Navigation:** The site is one long scrollytelling page. A black button at top right opens an "About the Getty Provenance Index" panel, which is not a sitemap. A vertical progress pill sits on the right edge. A toast reads "Click on an artwork to learn more."
- **Mobile:** Same story with a "Tap on an artwork" toast. The first mobile capture timed out and the second worked.
- **Type / colour:** Bardford serif for display (up to 207 px) and Graphik for 9–14 px captions. White background, black text, grey placeholder tiles. All colour comes from the artworks.
- **Motion:** One WebGL canvas. The intro has a ribbon of hundreds of artworks woven between "Tracing" and "Art". Thumbnails float in parallax. Later, thousands of thumbnails collect into a data cloud.
- **Memorable decision:** One object carries the story. Kalf's *Still Life with a Chinese Porcelain Jar* stays in the centre while a year scrubber below it moves 1669 → 1700 → 1864 → 1936 → 1944 and the sentence changes, e.g. "Sometime between 1936 and 1944, the painting traveled to New York…". The view then zooms out from that one history to the whole dataset ("The vast majority of artworks in the GPI sit outside of museums…").
- **For a Korean student:** A study plan could be shown as a timeline the student scrubs: IELTS → diploma intake → bachelor → graduate visa. Each stop explains itself in one line, then zooms out to aggregates for "students like you".
- **Fails if copied:** 80k px of scroll with no early action. Nowhere to ask a question. Heavy on phones. No conversion path.
- **Reinterpretation:** The AI answer produces a scrubbable timeline of the student's own plan. Each year-stop shows its cost and visa condition. An optional zoom-out shows sourced cohort data.
- **Evidence:** `tracingart-home-desktop.png`, `-home-mobile.png`, `-interaction.png` (menu panel), `-deep-desktop.png` (data-cloud chapter)
- **Fit 4/5:** Bold experimental. The timeline could also anchor the itinerary view in a hybrid concept.

## 2. David Whyte Experience
- **URL / source:** https://davidwhyte.com/experience/ · Awwwards SOTD · **HTTP 200** (partly degraded headless)
- **Inspected:** /experience/ scroll states, /maps/ and the root https://davidwhyte.com/.
  - **Loader:** At the top of the page the circular "Loading" screen never cleared, even after 25 s or more. Content only appeared once I scrolled.
  - **Mobile:** The loader stayed for 25 s. A second mobile load hit the 90 s navigation timeout.
  - **Rendering:** Some watercolour masks rendered as solid black blocks over text. This is probably a SwiftShader artefact, not confirmed.
- **Structure:** Become a companion → Subscriber Benefits (poetry, talks, Maps) → $75/yr with a 1-week trial, and a gift option → FAQ accordion → "Restart the experience" / "Open the landscape".
- **Gating:** /maps/ redirects to "You must be logged in or create an account". The content is behind sign-up.
- **Type / colour:** Canela Text (light serif, up to 52 px) and Roobert sans. Warm grey-white #E7E7E2, black, rust accents.
- **Imagery and motion:** Hand-painted watercolour landscapes (a viaduct, fields, fences) assemble and dissolve as you scroll. The root site uses photographic heroes.
- **Memorable decision:** A subscription sales page is staged as a walk through a painted landscape. Each benefit and price block appears as you move through the scenery.
- **For a Korean student or parent:** A painted journey from Incheon to an Australian campus could carry emotional reassurance.
- **Fails if copied:**
  - The loader gate and weak mobile behaviour.
  - Text over imagery is hard to read.
  - Its "register before you see the maps" gate is the opposite of EduYoung's rule of letting students inspect before giving contact details.
- **Reinterpretation:** Use painted illustrations of real Australian places only as quiet section dividers around the itinerary. Never as a gate or a loader.
- **Evidence:** `davidwhyte-home-desktop.png` (first content state after scroll), `-interaction.png` (pricing scroll state), `-home-mobile.png` (stuck loader), `-deep-desktop.png` (/maps/ login gate)
- **Fit 2/5:** Bold experimental, mood only.

## 3. Griflan Labs
- **URL / source:** https://labs.griflan.com/ · Awwwards SOTD 9 Dec 2026 · **HTTP 200, but default headless is blocked:** "THIS SITE NEEDS WEBGPU. OPEN IT IN AN UP-TO-DATE CHROME, EDGE OR SAFARI."
  - With `--enable-unsafe-webgpu --use-webgpu-adapter=swiftshader` the adapter loaded and the site rendered fully.
- **Inspected:** Overview, a drag to pan, wheel zoom out and in, a click into the Handwrytten cluster, the about/services text, and mobile.
  - About includes a contact form (Name, Email, Company, Phone, Budget). I did not touch it.
- **Navigation:**
  - A framed header grid holds Home / About / Insta / Link, two taglines and a red "Start A Project" block.
  - The work sits on a curved, globe-like grid. Each project is a 2x3 cluster of tiles.
  - Latitude/longitude readouts in the corners change as you pan. A ticker at the bottom runs client news.
  - Clicking a cluster zooms into a project gallery with service tags. A "G" globe button returns to the overview.
- **Mobile:** Same globe with sparse tiles, the ticker at the top and a floating "Start A Project" button.
- **Type / colour:** Condensed serif display, a sans, and Roboto Mono labels. Near-black #181616, cream #FFFDDB, red #FF3831.
- **Memorable decision:** The whole portfolio is a map you pan and zoom. You get the overview first and zoom in for detail.
- **For a Korean student:** Seeing every option at once (cities, institution types, course families) before narrowing down reduces fear of missing out.
- **Fails if copied:**
  - The WebGPU requirement locks out many phones and probably in-app browsers.
  - Tiles have no labels until you zoom.
  - Easy to get lost. No search. Not suitable for parents.
- **Reinterpretation:** A bird's-eye view of the student's own itinerary with all stages laid out spatially. Pinch into a stage for detail. Always offer a plain list as a fallback.
- **Evidence:** `griflan-home-desktop.png`, `-home-mobile.png`, `-interaction.png` (after drag), `-deep-desktop.png` (zoomed project). Raw fallback screen: `scratchpad/rawc/heavy/griflan-nowebgpu-fallback.png`
- **Fit 3/5:** Bold experimental.

## 4. 6G Studio
- **URL / source:** https://www.6g-studio.com/ · Awwwards nominee Dec 2026 · **HTTP 200** (heavy: 4 canvases)
  - A pink loader with a spinning "G" plays first. On desktop it cleared after scrolling.
  - **Mobile:** It stayed on the pink loader for 30 s and more across two attempts.
  - The project page also stayed on the loader in screenshots, although its text loaded.
- **Inspected:** Home, the THUMBNAILS filter, the ZERO GRAVITY toggle (inverts to a dark scene with an inset preview), /about, /clients, /contact, and /projects/karmine-corp-karmine-life-worlds-2026.
- **Korean/Latin typography: none to study.**
  - `<html lang="en">`. I found zero Hangul characters in the text or HTML of home, about, clients, contact or the project page.
  - Only Eurostile is loaded.
  - About says "French freelance graphic designer based in Seoul", with languages listed as French and English.
  - The Seoul link shows only as dual header clocks: "PARIS (FR) 1:37 PM · SEOUL (SK) 9:37 PM". Note "SK", not "KR".
- **Navigation:** Works / About / Clients / Contact. A category list on the right acts as a filter. A client-logo strip, a sound toggle, and Contact marked "(NO FORM)" with email, phone and WhatsApp.
- **Visual:** A 3D-scanned figure of the designer leaps in the centre of a curved cylindrical room of floating work cards. All-caps Eurostile, white and black, chromatic-aberration fringes.
- **Memorable decision:** The maker is literally at the centre: a floating 3D self-portrait surrounded by the work, with a two-city clock as identity.
- **For a Korean student:** Two ideas transfer:
  - The dual clock, e.g. "서울 9:37 PM · 멜버른 11:37 PM — 상담사 온라인" (adviser online), makes the cross-border handover feel real.
  - "No form, just message me" fits a KakaoTalk-style handover.
- **Fails if copied:** The gamer/esports look alienates parents. It is too heavy for mobile. There is no Korean typography lesson here.
- **Reinterpretation:** A real adviser's face and local time sit at the centre of the handover screen.
- **Evidence:** `6gstudio-home-desktop.png`, `-home-mobile.png` (stuck loader), `-interaction.png` (THUMBNAILS filter), `-deep-desktop.png` (/about)
- **Fit 2/5:** Bold experimental, detail-level borrowing only.

## 5. PDA Architecture
- **URL / source:** https://pda.archi/en · Awwwards SOTD · **HTTP 200** (smooth scroll)
- **Inspected:** Home, the menu overlay, /en/projects (Grid/List toggle, "Filters" pill), /en/project/volney, and mobile plus the mobile menu.
  - /en/expertise/refurbishment returned 200 but its screenshot timed out.
  - **Mobile:** The hero video did not render. The frame was grey with headline and thumbnails only.
- **Navigation:** Text nav and a "Contact us" pill. On scroll it collapses to the pill and a hamburger. The full-screen dark overlay has large links, agency/recruitment/phone contacts and an FR/EN switch.
- **Type / colour:** A single family, SequelSans 500/600 at 11–60 px with tight tracking. Warm grey #ECEAE5, ink #161616, sand #C2BCAD.
- **Imagery:** Aerial renders, architecture photos and an archival "Hotel Chatham" postcard.
- **Motion:** Hero video. The name is split across the full width ("Partners & Dalous Architecture"). A testimonial carousel shows 01—03 with a progress line.
- **Memorable decision:** The project hero puts the evidence first. A rail of four facts sits along its bottom edge: ENERGY USE −50 % · AREA 2,400 m² · TYPE Offices · PROJECT STATUS ● Delivered. A later "HQE indicator: Excellent" card adds proof.
- **For a Korean student / parent:** An itinerary header could carry a fact rail: total cost (AUD/KRW), duration, visa subclass, first intake, and a status such as "Draft / Adviser-reviewed".
- **Fails if copied:**
  - SequelSans has no Hangul. Tight negative tracking damages Hangul.
  - The look is almost wordless and gives no conversational entry.
- **Reinterpretation:** A reusable "fact rail plus status dot" component across the itinerary, the handover and the portal.
- **Evidence:** `pda-home-desktop.png`, `-home-mobile.png`, `-interaction.png` (menu overlay), `-deep-desktop.png` (Volney fact rail)
- **Fit 4/5:** Trust-led conservative.

## 6. KINHIVE
- **URL / source:** https://kinhive.com/ · Tabnav #56 · **HTTP 200**
- **Inspected:** The full home scroll, the Features mega menu, /feature/ai-networking-matchmaking-women, and mobile plus its menu.
- **Navigation:** A floating white rounded nav bar under an orange "free, forever" bar. The mega menu has lime icon tiles and a dark "$0" pricing card. On mobile the hamburger opens a full list with Join/Log in at the top.
- **Type / colour:** An "affairs" serif (40–84 px) and Figtree. Cream #F8F2CF, dark brown #1E0E07, orange #E8734F, lime, cobalt, off-white #F6F6F4 cards.
- **Imagery:** Warm, candid editorial photography of women working.
- **Shape:** Every card and section edge has chamfered (clipped) corners.
- **Memorable decision:** The AI recommendation is shown with its reason. A match card ("Priya R. · 91% match") carries a "WHY YOU TWO" note in plain language: "You're both designing for caregivers…". It offers an equal-weight "Not a good fit" next to "Connect". The thesis line is "Introductions, not a directory."
- **For a Korean student:** Each suggested course, city or adviser comes with "왜 이 과정인가요" (why this course), built from the student's own answers. "맞지 않아요" (not a fit) refines the plan without starting over. This fits letting students inspect before giving contact details, and a "why this adviser" handover.
- **Fails if copied:** Match percentages imply admission or visa probabilities. That is misleading and a regulatory risk. Lifestyle photos look stocky.
- **Reinterpretation:** Recommendation cards that lead with the reason, have no fake percentages, keep inputs editable and always offer an exit to "not for me".
- **Evidence:** `kinhive-home-desktop.png`, `-home-mobile.png`, `-interaction.png` (Features mega menu), `-deep-desktop.png` (WHY YOU TWO card)
- **Fit 5/5:** Conversation + exploration hybrid.

## 7. Chargetrip
- **URL / source:** https://www.chargetrip.com/ · Tabnav #45 · **HTTP 200**
- **Inspected:** The home scroll, the Products mega menu (three photo panels: No-code / API / Integration Partners), and the public planner at https://go.chargetrip.com/ (loaded, nothing entered).
  - One planner load timed out and the retry worked.
  - Mobile was also captured.
- **Navigation:** White floating bar. A "Tailored to your industry" pill switcher (CPO / Rental / eMSP / Leasing) floats at the foot of sections.
- **Mobile:** The hero keeps only "Book a demo". "Plan a route" is hidden.
- **Type / colour:** Cirka serif (28–88 px) and Geist. Charcoal #262322 panels, warm off-white #EFEDE5, signal orange #F94D00, green for the CO2 card.
- **Imagery and motion:** A hand holding a plug, orange speed-streak "route lines", product UI cards used as illustration, and sand/marble textures.
- **Planner:** Full-screen map with a "Choose a vehicle" panel and Stations / Route / Range tabs. An onboarding story card with segmented progress reads "See how far you can really go", then "Select vehicle". No login needed to start.
- **Memorable decision:** A route reduces to one receipt-like card: "Renault 5 · Amsterdam to Porto · 13 charge sessions · €238.40 · 462 kWh". It sits next to an editable assumptions panel (battery at start/arrival, occupants, climate, weight) that drives it.
- **For a Korean student:** A summary card such as "Seoul → Melbourne · 3 stages · ₩total · 26 months", with an assumptions panel (IELTS band, budget, intake, family situation) that recalculates live, and a public planner with no sign-up.
- **Fails if copied:** The B2B revenue framing. The dark/orange tech mood. The map metaphor, since study paths aren't geographic.
- **Reinterpretation:** An "assumptions panel + itinerary receipt" pair. The receipt is what the student saves before sharing contact details.
- **Evidence:** `chargetrip-home-desktop.png`, `-home-mobile.png`, `-interaction.png` (Products menu), `-deep-desktop.png` (go.chargetrip.com planner)
- **Fit 5/5:** Conversation + exploration hybrid.

## 8. Polpharma Biologics
- **URL / source:** https://www.polpharmabiologics.com/ · Awwwards SOTD · **HTTP 200**
- **Inspected:**
  - The full home scroll: bubble hero, stats, vial, "Swiss engineered", Key Pillars tabs (auto-advancing with dots), and a lifecycle numbered 1 / 1.1–1.4.
  - The Company dropdown, /pipeline, and mobile plus its menu.
- **Navigation:**
  - Pill buttons joined by gooey "liquid" connectors. Dropdown items chain below as more pills. A coral Contact pill.
  - A persistent "Get in touch" button at bottom right.
  - Mobile is a full-screen teal list with a coral Contact bar.
- **Type / colour:** Concrettem serif display (40–160 px, tight) and Seasonsans. Deep teal #005453, pale teal #E6EFEF, coral #F55D5D, white.
- **Imagery:** Glassy 3D bubbles and vials. The imagery carries an "AI GENERATED" badge.
- **Memorable decision:** A strict geometric grammar taken from the logo's square and circle. It produces circle-in-rounded-square frames, notched tabs on rules and table rows, numbered sections and pill nav. In a technical field, the rules themselves read as precision.
- **Deep page:** /pipeline is a notched-row table: Program / Reference drug / Area / Status / Partner.
- **For a Korean student / parent:** A portal status table (Course / Institution / Stage / Status / Adviser) and numbered stages (1 Apply → 1.1 Offer → 1.2 CoE…) give a sense of control. The visible AI-imagery disclosure matches an honest AI agent.
- **Fails if copied:** Cold pharma teal. Abstract bubbles with no people or place. The tight serif is not ready for Hangul.
- **Reinterpretation:** Build a small rule set from EduYoung's gradient-O logo that governs stage markers, status pills and frames everywhere. Label AI-made content.
- **Evidence:** `polpharma-home-desktop.png`, `-home-mobile.png`, `-interaction.png` (Company pill dropdown), `-deep-desktop.png` (pipeline status table)
- **Fit 4/5:** Trust-led conservative.

---

## Access notes
- **Griflan:** Default headless shows only the WebGPU-required screen. It rendered fully once I added the SwiftShader WebGPU flags.
- **David Whyte:** The loader never clears at the top of the page, and the mobile load failed. Some watercolour masks rendered black, probably an artefact. /maps/ requires login and I did not try it.
- **6G Studio:** Mobile and the project page stayed on the loader. Some desktop screenshots timed out.
- **PDA:** The mobile hero video did not render. The expertise-page screenshot timed out.
- **Tracing Art:** The first mobile capture timed out and the retry worked.
- **go.chargetrip.com:** One load timed out and the retry worked.

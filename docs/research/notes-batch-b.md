# Reference research, batch B

Review date: 2026-12-09. Method: headless Chromium (Playwright) scripts in `10_concepts-2027/tools/research-b-*.js`. Desktop runs at 1440×900; mobile runs use iPhone 13 emulation (390 px viewport, so the PNGs are 1170 px wide at 3× DPR). For cookie banners the scripts clicked "Reject/Deny" where it was offered, otherwise hid the banner overlay. No consent was given. No forms were submitted, no accounts were created and no personal data was entered. Raw page text and link dumps are in `research/sources/batch-b/`. All screenshot filenames below refer to `research/screens/`.

---

## 1. Typeform
- **URL / source:** https://www.typeform.com/ (Tabnav #40, editorial serif, conversational form preview)
- **Access:** HTTP 200 on desktop and mobile. One template preview (`/templates/event-registration`) loaded the embedded form as "Sorry, you can't access this typeform until its creator says so". The trivia template worked.
- **Inspected:** the home page (10 scroll positions), the Platform mega-menu, the mobile menu, `/templates/event-registration`, `/templates/interactive-fiction`, and `/templates/trivia`, where I started the live preview (form.typeform.com/to/DoXI3z). While advancing the preview, one placeholder letter "a" was typed into the name field. Nothing was submitted.
- **Navigation:** a dark sticky top bar with three mega-menus (Platform/Solutions/Resources, plus Pricing). On mobile this becomes a full-screen dark accordion with very large type.
- **Type / colour:** headlines in Tobias serif at 80 px, UI text in TWK Lausanne. The aubergine-black (#2A222B) hero gives way to a pale lilac (#FAF9FB) body with purple glow accents.
- **Imagery / motion:** a scripted demo of the AI builder ("Structuring questions… Adding logic…" → form → "Thank you!"), and ASK/ACT/LEARN tabs with a progress bar that advance on their own.
- **Memorable decision:** **one question per screen, keyboard-first**. The preview has "press Enter ↵", a "Takes X minutes" estimate, a thin progress bar and up/down arrows. Later screens quote earlier answers back ("Okay, ____, let's see what you're made of…").
- **For a Korean student:** a quiet, one-thing-at-a-time intake ("Which city? What budget? When?") is far less intimidating than a long enquiry form. Echoing their answers back makes the result feel personal.
- **Copied literally it fails:** a strict linear sequence cannot handle a free-text AI question. It also hides the overall picture, while parents want to see everything at once. And the playful tone does not suit a visa or money decision.
- **EduYoung reinterpretation:** open with the free-text question, then ask only for the 2–3 missing facts, one at a time, each answer written straight into a visible draft itinerary. Show the time estimate up front ("약 2분").
- **Evidence:** typeform-home-desktop.png, typeform-home-mobile.png, typeform-deep-desktop.png, typeform-interaction.png (trivia Q1), typeform-interaction-2.png (preview start screen)
- **Fit 4/5. Anchor:** conversation+exploration hybrid

## 2. Wispr Flow
- **URL / source:** https://wisprflow.ai/ (Tabnav #21, editorial cream, voice-first)
- **Access:** HTTP 200. The `/demo` page needs microphone access, which headless Chromium could not grant ("Please enable microphone access…"), so the voice demo was **not** exercised. The Dictation/Notetaker toggle click did not change the page in my run, and the mobile hamburger did not open.
- **Inspected:** the home page (14 scroll positions), `/students`, `/demo` (static UI only), and the mobile home page.
- **Navigation:** a floating rounded-box nav with a Dictation/Notetaker segmented toggle. The CTA adapts to the device: "Get started on Windows" on the desktop run, "Get started on iPhone" on the iPhone run.
- **Type / colour:** EB Garamond at 96 px, with italic for emphasis ("*just speak.*"), over Figtree body text. Cream background (#FFFFEB), deep green (#034F46) bands, lilac CTA (#F0D7FF).
- **Motion:** in the hero, a ribbon of messy rambling text ("Umm…", "the the") spirals into a voice-pill and comes out as clean text, with a "Grammar corrected" tag and letters fixed in orange (visible on mobile). Sticky scroll steps follow (Speak naturally → Edits as you speak → Use it anywhere).
- **Memorable decision:** **the before→after transformation is the hero**. You see your messy input become polished output before any feature list.
- **For a Korean student:** the same story fits EduYoung exactly. Someone types a vague, half-Korean worry ("호주 가고 싶은데 돈이 얼마나…") and watches it become a structured plan. That builds trust in the AI before any commitment.
- **Copied literally it fails:** a voice-first entry suits a dictation app, not a site browsed on the subway or at the office. The ribbon text is decorative and hard to read. And the cream-plus-Garamond look is now a common "AI startup" trope.
- **EduYoung reinterpretation:** a hero that animates a real example question turning into a draft itinerary card, then hands the same input box to the visitor. The CTA can also adapt to context (for example KakaoTalk on mobile).
- **Evidence:** wisprflow-home-desktop.png, wisprflow-home-mobile.png, wisprflow-deep-desktop.png (/students), wisprflow-interaction.png (sticky "Speak naturally" step)
- **Fit 4/5. Anchor:** conversation+exploration hybrid

## 3. Flourish Commerce
- **URL / source:** https://www.flourishcommerce.com/ (Tabnav #43, professional services, editorial trust, annotated audits)
- **Access:** HTTP 200 on every page.
- **Inspected:** the home page (hero audit card, ROI calculator, "You are here" process map), `/pricing` including the FAQ, `/our-work`, the mobile home page and the mobile menu.
- **Navigation:** five links plus a black "Get Your Audit" pill. On mobile, a full overlay with huge serif links and a full-width CTA.
- **Type / colour:** Tobias serif headlines (64–80 px) with LTSuperior sans for body text. Warm off-white (#F8F5ED), signal green (#3CDC64) bands and black buttons.
- **Imagery / interaction:** a real product page carries numbered pins (1–5). Each pin opens a card with the recommendation plus EFFORT and IMPACT bars, and the cards auto-advance (3→4 captured). The ROI calculator is interactive: switching the uplift from 5% to 10% changed "$9,500" to "$19,000/month". Portfolio cards have an AFTER/BEFORE toggle. Pricing is stated openly: $199, $547 and $895.
- **Memorable decision:** **the deliverable itself is shown on the homepage**, as an annotated sample audit with effort/impact ratings, rather than a description of the service.
- **For a Korean student:** show a sample itinerary marked up the way an adviser would ("① 이 코스는 IELTS 6.5 필요 · 난이도 높음 · 영향 큼"). That makes the adviser's expertise tangible, and visible prices build trust with parents.
- **Copied literally it fails:** "effort/impact" is a CRO metric that means nothing to students. The green-and-black palette reads as e-commerce. And a calculator that implies guaranteed outcomes would be risky for visa or cost estimates.
- **EduYoung reinterpretation:** an "annotated itinerary" pattern in which the AI draft carries numbered adviser notes (cost, risk, deadline). The ROI calculator becomes a transparent cost and timeline estimator with stated assumptions.
- **Evidence:** flourish-home-desktop.png, flourish-home-mobile.png, flourish-deep-desktop.png (/pricing), flourish-interaction.png (pin 4 active)
- **Fit 5/5. Anchor:** trust-led conservative

## 4. August Health
- **URL / source:** https://www.augusthealth.com/ (Tabnav #27, warm human, circular portraits)
- **Access:** HTTP 200. On the 390 px run the hero circles rendered as flat colour discs with **no portraits** after a 6 s wait. Either lazy loading or a mobile-specific choice; I could not tell which. When the mobile menu was open, its "Request demo" button overlapped the hero's button.
- **Inspected:** the home page (hero at 0, 3 and 6 s, then 10 scroll positions), the Platform mega-menu, `/move-ins`, `/about`, and the mobile home page and menu.
- **Navigation:** a floating glass pill nav, a 7-item icon mega-menu with a summary strip, and one "Request demo" CTA repeated throughout.
- **Type / colour:** Reckless Neue serif (64 px) with Saans sans. White and cream, blue (#4865FF), orange, pink and green circles, and indigo (#1F1A6B) brand bands.
- **Imagery / motion:** circles that drift slowly (positions changed between t0 and t3) and hold **either** smiling caregiver portraits **or** product UI fragments ("Create alert for this resident?", a resident card). The move-ins page shows a family portal with per-document status chips ("Ready for your signature", "3 days overdue") and progress bars for each prospect.
- **Memorable decision:** **people and product share one shape**. Portraits and UI cards sit in the same circles, so the software reads as part of a human care team.
- **For a Korean student:** circles that pair a named adviser's face with the student's own itinerary card answer the question "who will actually help me?" The move-ins status chips are a ready model for a portal checklist (CoE, OSHC, visa).
- **Copied literally it fails:** US-style stock warmth and saturated circles can feel generic. On mobile the device disappeared entirely in my capture. And B2B demo-only CTAs don't fit a consumer service.
- **EduYoung reinterpretation:** a "human + plan" shape system, with adviser portraits and live plan fragments in one consistent shape, plus a portal built on status chips that the student can read at a glance.
- **Evidence:** augusthealth-home-desktop.png, augusthealth-home-mobile.png, augusthealth-deep-desktop.png (/move-ins), augusthealth-interaction.png (Platform mega-menu)
- **Fit 4/5. Anchor:** trust-led conservative

## 5. Lexi's World
- **URL / source:** https://lexisworld.org/ (Awwwards nominee, typing a word brings it to life)
- **Access:** HTTP 200. "Start trial" opened the game in the same page with no account and no data entry (a 15-minute timer shows top-left). After "bunny" was accepted (✓), **the bunny never appeared** in my headless capture, even after 15 s (probably the 3D/WebGL rendering in headless mode). The intended result is visible only in the homepage carousel frames, which show animals appearing.
- **Inspected:** the home page including the carousel and the language menu (9 languages, no Korean), the game (typed b → bunny, then "carrot"), and the mobile home page.
- **Navigation:** essentially none. One page, one CTA ("Start trial"), a language dropdown and footer links. Pricing is short and plain ($3 / $5 / $10, "Nothing renews").
- **Type / colour:** Google Sans with a rounded display logotype. Sky blue (#1BC1E6), moon grey and deep slate (#1F3B47). Low-poly 3D.
- **Interaction:** **the keyboard only lights up letters that lead to a real word**. After "b", only A, E, I and U stayed active, and once the word is complete everything greys out except backspace.
- **Memorable decision:** constrained input that cannot fail. Every keystroke is guaranteed to produce something.
- **For a Korean student:** many visitors don't know what to ask. Guided input that always leads somewhere valid, with chips that narrow as they type ("시드니 → 대학원 → 간호"), removes the fear of asking a "wrong" question.
- **Copied literally it fails:** it is a children's game. A disabled keyboard would feel patronising, and it directly contradicts the requirement for free-text AI input. The 3D playfulness doesn't suit postgrad applicants or professionals.
- **EduYoung reinterpretation:** keep free text, but show live suggestions that always resolve to a real course, city or visa path, and make each accepted answer "appear" in the itinerary right away (the word-to-world moment).
- **Evidence:** lexisworld-home-desktop.png, lexisworld-home-mobile.png, lexisworld-deep-desktop.png (game start), lexisworld-interaction.png (keyboard narrowed after "b"), lexisworld-interaction-2.png ("bunny ✓", 15 s)
- **Fit 3/5. Anchor:** bold experimental

## 6. Where Opportunity Takes Root (Walton Family Foundation)
- **URL / source:** https://opportunity.waltonfamilyfoundation.org/ (Awwwards SOTD, research turned into an exploratory experience)
- **Access:** HTTP 200 on desktop and mobile.
- **Inspected:** the full home narrative (40 wheel steps, chapters 01–08), the menu panel, and the sub-report `/opportunity-grows-when-people-can-shape-their-path`, all on desktop and mobile. I found **no personal input**: the "personal" quality comes from tone and pacing, not from data the visitor gives.
- **Navigation:** a minimal "MENU" button opens a side panel listing 4 numbered reports. A right-rail scroll progress indicator, a persistent "02/08 · FULL REPORT ↗" pill and a "Share" link on each statistic.
- **Type / colour:** Serrif Compressed at 212 px, all caps with italic contrast ("*OPPORTUNITY*"), with Mona Sans for body text. Paper off-white with a small ochre/green/blue square motif and chartreuse data accents.
- **Motion:** a scattered photo collage gathers into one image, which then scales to full-bleed. Statistics fade in over the photos, and chapters switch between cream and dark.
- **Memorable decision:** **data drawn directly onto photographs of people**: dashed frames around faces labelled 63% vs 25%, a radial 67% arc across a workshop photo, a 61% dial over a classroom.
- **For a Korean student:** dry facts (cost of living, work-hours limits, graduate-visa outcomes) become human when pinned onto scenes of real students in Australian cities. The chapter pill (03/08) also helps a parent keep their place.
- **Copied literally it fails:** a long, scroll-locked, one-way story slows down time-poor professionals. The giant compressed caps don't work for Hangul. And a narrative with no input contradicts the brief's itinerary goal.
- **EduYoung reinterpretation:** "evidence on the scene". The itinerary's key numbers are pinned onto city or campus photos, structured as short numbered chapters you can skip, with a share button on each fact (for sending to parents).
- **Evidence:** waltonopportunity-home-desktop.png, waltonopportunity-home-mobile.png, waltonopportunity-deep-desktop.png, waltonopportunity-interaction.png (menu panel)
- **Fit 4/5. Anchor:** bold experimental

## 7. Kiss Branding
- **URL / source:** https://kissbranding.co.uk/ (Awwwards SOTD, professional services)
- **Access:** HTTP 200, but the **desktop home page stayed blank white for 14 s**. The preloader is an MP4, and Playwright's Chromium probably lacks the codec. After wheel-scrolling, a black particle canvas showed "FROM … SOUL". The mobile run did render the "BRANDS THAT KISS" film frame. The page height is fixed at 900 px with body overflow hidden, so the site uses scroll-hijacking. The mobile menu was not found.
- **Inspected:** the home page (wheel steps), `/what-we-do/`, `/works/`, and the linked Brand Health Test (brandhealthtest.replit.app, start screen only).
- **Navigation:** four items (Watch film / What We Do / Our Studio / Selected Work) plus "GET IN TOUCH". On Works, a vertical serif list of clients (Lane7, Dense, AutogenAI…) scrolls beside full-bleed footage.
- **Type / colour:** PP Migra serif with TT Commons Pro. Black, cream (#F1EBDF) and lipstick red. A cupid mark.
- **Motion:** heavy particle text ("MOMENTS THAT…") and a film-first approach. Case cards lead with one outcome number ("110% increase in average order value").
- **Memorable decision:** **each case leads with a single outcome number** over cinematic footage. The Brand Health Test also stands out: "24 questions… Your answers are private until you choose to share them."
- **For a Korean student:** outcome-first stories ("IELTS 5.5 → 석사 합격, 7개월") are persuasive. The Brand Health Test's privacy promise maps directly onto "inspect your itinerary before you give contact details".
- **Copied literally it fails:** a blank first screen, video dependency, scroll-hijacking and tiny 10 px text are bad for slow mobile networks, for accessibility and for parents. In my run the main content did not render.
- **EduYoung reinterpretation:** outcome-number case stories, and an explicit "your plan stays private until you choose to share it" promise next to the itinerary save button. The cinematic loading should not be copied.
- **Evidence:** kissbranding-home-desktop.png (blank, shows the failure), kissbranding-home-mobile.png, kissbranding-deep-desktop.png, kissbranding-deep-desktop-2.png, kissbranding-interaction.png (/works list), kissbranding-interaction-2.png (Brand Health Test)
- **Fit 2/5. Anchor:** bold experimental (only for the outcome-story and privacy-promise ideas)

## 8. Headspace
- **URL / source:** https://www.headspace.com/ (Figma "vibrant colour" trend example, calming and guided)
- **Access:** HTTP 200. "Reject All" was clicked on desktop. On mobile the cookie banner appeared late and blocked the menu tap.
- **Inspected:** the home page (intent tiles, tabbed carousel, category chips), the "For You" hover, the "Sleep resources" tab and `/ai-mental-health-companion` (Ebb), on desktop and mobile.
- **Navigation:** a conventional 6-item top nav plus Log in, Help and "Try for free". Directly below the hero sit six **intent tiles** (Stress less, Sleep soundly, Manage anxiety, Process thoughts, Practice meditation, Start therapy), then a tab row (AI guidance / Guided meditations / Sleep resources / Expert-led programs / Online therapy).
- **Type / colour:** Headspace Apercu, 52 px headlines in warm charcoal. White and warm-grey cards, with saturated yellow, orange, purple and blue panels. Blob characters with closed-eye smiles.
- **Motion:** the headline verb rotates ("Feel less anxious" / "Sleep better" / "Improve relationships … all with Headspace"). Clicking a tab swaps a full-colour panel; the Sleep tab showed a typing "Falling asleep" search field. The Ebb page uses chat-bubble demos ("You: I get so stressed talking to my mom…"), with numbered steps that include "Safe by design" and an escalation to crisis support.
- **Memorable decision:** **entry by feeling, not by product**. Visitors pick the state they're in, and the AI companion is framed with explicit safety and handover.
- **For a Korean student:** intent tiles like "영어가 걱정돼요 / 비용이 걱정돼요 / 대학원 준비 / 일하면서 공부" meet anxious visitors where they are. Ebb's "connect you to extra help" framing is a model for the AI-to-adviser handover.
- **Copied literally it fails:** the mental-health tone and cartoon blobs would trivialise a high-stakes financial decision. The vibrant palette competes with the content. And the page is long and conventional, with a generic SaaS structure.
- **EduYoung reinterpretation:** intent chips beside the free-text box, an AI with stated limits ("이 부분은 상담사가 확인합니다"), and one calm accent colour per intent.
- **Evidence:** headspace-home-desktop.png, headspace-home-mobile.png, headspace-deep-desktop.png (Ebb), headspace-interaction.png (Sleep tab selected)
- **Fit 4/5. Anchor:** conversation+exploration hybrid

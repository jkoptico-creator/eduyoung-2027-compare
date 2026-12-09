# Reference research, batch A

Review date: 2026-12-09. Method: headless Chromium (Playwright) scripts in `10_concepts-2027/tools/research-a-*.js`. Desktop viewport 1440x900. Mobile viewport 390x844 using an iOS 18 Safari user agent. I declined non-essential cookies wherever a banner appeared. No forms were submitted, no accounts were created, and no personal data was entered. Every observation below comes from screenshots I opened and looked at, or from the page text I dumped. Screenshots are in `research/screens/`.

| Site | Memorable decision | Fit | Concept type | Key evidence |
|---|---|---|---|---|
| Lithuania Travel | "Search with AI": a full-width chat with suggestion chips, sitting inside the normal search and returning a day-by-day plan linked to site pages | 5 | Conversation + exploration hybrid | lithuania-interaction-3.png |
| Hedwig | Navigation pinned to the four corners of the screen around a field of numbered film photos | 3 | Bold experimental (editorial) | hedwig-interaction-2.png |
| Kino Pavasaris | Programme, film, screening and ticket handled as one chain with a save (heart) on every film | 3 | Trust-led conservative (structure) | kinopavasaris-deep-desktop.png |
| Travelwise | NOT INSPECTED: domain does not resolve | n/a | n/a | travelwise-access-failed-*.png |
| Origin | AI answers shown as structured comparison tables (baseline vs change) under a serif "ask anything" voice | 5 | Trust-led conservative, or a hybrid | origin-interaction.png |
| Google Arts & Culture | Browsing by dimension: a year ruler (Time) and a colour swatch bar (Color) instead of menus | 4 | Bold experimental / exploration | gac-interaction-3.png, gac-deep-desktop.png |
| Casa Momo | Spec chips (m², guests, parking) on every unit, plus a first-person host voice | 3 | Trust-led conservative (warm) | casamomo-interaction.png |

---

## 1. Lithuania Travel

- **URL:** https://lithuania.travel/ (it redirects to /lt; I reviewed /en). **Source:** Awwwards nominee. **Access:** HTTP 200.
- **Mobile caveat:** with an iOS 15 user agent the mobile site serves a full-screen "You are using an outdated web browser" page. It renders normally with iOS 18.
- **Inspected:**
  - /en (home)
  - the "Where to visit?" mega-menu
  - /en/where-to-visit/regions/dzukija (region page)
  - /en/why-lithuania/country-of-4-seasons/winter-in-lithuania/festive-day-trips-in-lithuania (story)
  - /en/search: I opened "Search with AI" and tapped the chip "Can you help me plan a cultural weekend?"
  - the mobile home page
- **Navigation:** a white rounded "card" header with three intent questions ("Why Lithuania / Where to visit? / What to do?"). Each opens an icon row: Top sites, Regions, Nature, Undiscovered gems, Seasonal highlights, Major cities. Pages carry breadcrumbs, and a sticky compact header appears on scroll. The footer has an "AI guide" link. On mobile the hamburger sits on the left, with search, accessibility and favourites icons beside it, and "Discover more" becomes a full-width pill.
- **Type:** Stabil Grotesk (300/700), large and light, in sentence case.
- **Colour:** deep forest green, lilac/violet gradient side panels, yellow card labels for "experiences" and lilac labels for regions.
- **Imagery:** aerial landscape photography with a credit "(i)" on each image.
- **Motion:** card carousels with arrows and dots, and the sticky header. The home page also has a clickable five-region map.
- **AI panel:** it opens as a full-width chat with a gradient top bar, four suggestion chips, a text field and a mic icon. The answer came back as "Saturday / Sunday" headings with bullets and inline links to lithuania.travel articles. It is plain chat text, with no save or export.
- **Memorable decision:** the AI is placed *inside search*, as an alternative mode next to filters (city, region, season, sustainability) rather than as a separate bot.
- **For EduYoung:** this is almost exactly the "free-text question returns a plan" behaviour. Its gap is that the plan is disposable text that can't be inspected or saved. If copied literally, a long chat bubble would bury the itinerary on mobile. **Reinterpretation:** the AI answer resolves into an itinerary object (city, course, intake, cost bands) linked to EduYoung's own pages, with a save action that needs no contact details.
- **Evidence:** lithuania-home-desktop.png, lithuania-home-mobile.png, lithuania-deep-desktop.png, lithuania-interaction.png (AI panel), lithuania-interaction-2.png (mega-menu), lithuania-interaction-3.png (AI answer).
- **Fit:** 5. Anchors a **conversation + exploration hybrid**.

## 2. Hedwig Curated Travel

- **URL:** https://hedwigtravel.com/. **Source:** Awwwards HM. **Access:** HTTP 200.
- **Inspected:**
  - / (home, scrolled through several positions)
  - the ABOUT corner menu
  - /services/, /principles/, /faq/, /contact/, /menu/
  - the mobile home page
- **Navigation:** four fixed corner labels (ABOUT top-left, OFFERINGS top-right, READ bottom-left, CONTACT bottom-right) stay on screen throughout. ABOUT expands in place into STORY / ETHICAL PRINCIPLES / TESTIMONIALS / FAQ'S. On mobile the corners collapse into a single orange dot button. The page scrolls inside its own container, so full-page captures only return the last screen.
- **Type:** a grotesk for nav and body (set very large on statements), with small condensed serif captions numbered in roman numerals ("XVI. No two ferries are the same... Caleta Gonzalo, Chile").
- **Colour:** chartreuse field, white, black, an orange accent for the active state, and pale blue on the services page.
- **Imagery:** grainy 35 mm-style film photos scattered off-grid.
- **Motion:** a tilted outline-oval logo, and photo positions change as you scroll.
- **Services:** they form a clear ladder: 1-hour consultation, then 3-week planning support, then bespoke itinerary, all behind a "Book a discovery call" CTA. The FAQ is explicit about deposits and the 15% fee.
- **Memorable decision:** four-corner navigation that leaves the centre free for a contemplative photo field.
- **For EduYoung:** the tiered service ladder maps cleanly onto AI → adviser → full service. The pace-led tone could reassure anxious students. If copied literally, the corner labels and the scattered photos give poor scannability for parents and time-poor professionals, and the Korean labels would crowd the corners. **Reinterpretation:** keep a fixed, always-reachable "talk to a person" anchor in one corner, and borrow the numbered caption voice for student stories.
- **Evidence:** hedwig-home-desktop.png, hedwig-home-mobile.png, hedwig-deep-desktop.png (services), hedwig-interaction.png (ABOUT expanded), hedwig-interaction-2.png (scroll state).
- **Fit:** 3. Suits a **bold experimental** editorial concept, used in moderation.

## 3. Kino Pavasaris

- **URL:** https://kinopavasaris.lt/ (/en/ is a reduced version). **Source:** Awwwards nominee. **Access:** HTTP 200.
- **Inspected:**
  - / and /en/
  - the MENIU overlay
  - /programa/kategorijos/ and /programa/ (film list)
  - /filmai/artimas-kontaktas-2/ (film page)
  - /repertuaras/, /bilietai/, /rekomendacijos/, /paieska/
  - shop.kinopavasaris.lt/collections/kp-2027
  - mobile
- **Off-season caveat:** the 2027 festival programme is not published yet. /repertuaras/ shows a film search box and "TOKIO PASIRINKIMO NĖRA" (no such selection), so I could not see a populated schedule. What I could see was the summer "Kinas po žvaigždėmis" programme.
- **Navigation:** the top bar has external links (Go3, e-shop, business) plus search, account and MENIU. MENIU opens a full-screen index grouped by festival year, with a neon-green side panel of large links. On mobile this becomes search, account and hamburger icons.
- **Type:** ABC Monument Grotesk set in huge uppercase headlines.
- **Colour:** black and white, with neon green only in the menu.
- **Imagery:** full-bleed film stills.
- **Motion:** an autoplay hero slider with segmented progress bars.
- **Journey:** programme tabs (Programmes / Films), then film cards (director, original title, synopsis), then the film page. The film page shows title, director, year, country, minutes and language, a "PAMĖGTI" heart, programme tag, screening date and venue, crew, subtitle language, share and rating. The ticket page explains 5- and 10-ticket passes with per-ticket price and savings.
- **Memorable decision:** every film carries its own metadata line and a save heart, so the programme behaves like a shortlist builder that feeds directly into tickets.
- **For EduYoung:** courses and institutions could get the same standard spec line (city, length, intake, fee band, English requirement) plus a save action that builds the student's itinerary. If copied literally, the all-caps Latin display type does not translate to Hangul, the event-season framing does not fit, and save needs a login here. **Reinterpretation:** save without an account, and use one consistent metadata grammar on every course.
- **Evidence:** kinopavasaris-home-desktop.png, kinopavasaris-home-mobile.png, kinopavasaris-deep-desktop.png (film page), kinopavasaris-interaction.png (menu), kinopavasaris-interaction-2.png (film list).
- **Fit:** 3. Gives structural backbone to a **trust-led conservative** concept.

## 4. Travelwise

- **URL:** https://www.travelwise.com/. **Source:** Tabnav #9.
- **Access: FAILED.**
  - www.travelwise.com returns NXDOMAIN (local resolver and 1.1.1.1).
  - travelwise.com has Cloudflare nameservers but no A record (checked via 8.8.8.8).
  - Plain-HTTP and HTTPS curl both fail. Playwright reported `net::ERR_NAME_NOT_RESOLVED`.
- **Not inspected:** nothing on the site was viewed. I did not substitute a similarly named domain (travelwise.co is an unrelated Hebrew expense tracker), and a web search found no live family-planning "Travelwise".
- **Evidence:** travelwise-access-failed-desktop.png and -mobile.png (blank captures).
- **Fit:** none assigned. Needs a correct URL from whoever sourced it.

## 5. Origin

- **URL:** https://useorigin.com/. **Source:** Tabnav #52. **Access:** HTTP 200.
- **Inspected:**
  - / (full scroll)
  - /products/forecasting, /products/investing, /products/spending
  - the floating support chat (opened only, nothing sent)
  - mobile
- **Navigation:** a translucent pill bar (PRODUCTS+, FOR EMPLOYERS, RESOURCES) with LOG IN and a white GET STARTED. On mobile this becomes logo, hamburger and a large GET STARTED button.
- **Type:** Lyon Display serif with *italic* emphasis words ("Meet your *proactive* AI Financial Advisor", "*Forecast* your future"), Suisse Int'l body text, and Roboto Mono uppercase buttons.
- **Colour:** sky-photo hero, then black sections and nature-photo tiles.
- **Motion:**
  - an auto-typing prompt in a pill input on Forecasting ("What|"). This is decorative: the DOM has no usable text input apart from a newsletter email field.
  - a stacking notification feed ("1m ago")
  - a marquee of financial health checks
- **Phone mock-ups:** they show the AI answering "retire at 60 instead of 67" as a Baseline/Change table (Net Worth, % Success, Cash Flow) with thumbs up/down.
- **Human handover:** the floating button opens "Customer Support · The team can also help".
- **Memorable decision:** AI advice is presented as quantified, comparable outputs (tables, scores, "14 actions save $3,457") in a calm serif voice, not as chat prose.
- **For EduYoung:** a student could see "Sydney vs Brisbane" or "1-year vs 2-year master's" as baseline/change tables (cost, visa work rights, PR pathway) before handing over contact details. If copied literally, the AI is only demoed and is locked behind sign-up, which is exactly the barrier EduYoung wants to remove. The US-finance confidence could also read as over-promising for visa outcomes. **Reinterpretation:** make the input real on the first screen, return comparison tables with sources, and show "a human adviser can check this" next to the answer.
- **Evidence:** origin-home-desktop.png, origin-home-mobile.png, origin-deep-desktop.png (forecasting), origin-interaction.png (AI table section), origin-interaction-2.png (support chat).
- **Fit:** 5. Anchors a **trust-led conservative** concept, or the premium side of a hybrid.

## 6. Google Arts & Culture

- **URL:** https://artsandculture.google.com/. **Source:** cited in Figma's "experimental navigation" trend. **Access:** HTTP 200.
- **Inspected:**
  - home, plus a click on the "Click for a surprise" card deck
  - search typed "Sydney" (suggestion, then results)
  - /explore, /time, /color, /nearby
  - a story page
  - mobile
- **Failed URL:** my guessed entity URL returned 404. That was my error, not the site's.
- **Navigation:** standard tabs (Home, Explore, Play, Nearby, Favorites, The Lab) plus side menu and search. On mobile these become a bottom tab bar (Home, Discover, Play, Nearby, Favorites). The home page opens with "What do you want to explore?" and a fanned card deck (PLACES / MUSEUMS / ART / GAMES); clicking a card expands it in place.
- **Explore page:** it offers "Explore by time and color". /time puts a year ruler (500 … 1960) above an artwork grid. /color uses a 12-swatch bar as the filter.
- **Search results:** grouped by type: "Topics about 'Sydney'", "36 collections", "542 stories".
- **Type and colour:** Google Sans on white, with colour coming from the content.
- **Motion:** the card deck and carousels.
- **Memorable decision:** browsing by a continuous dimension (time, colour) instead of category menus.
- **For EduYoung:** "explore by budget", "by intake month" or "by distance from the coast/city" rulers would let undecided students wander Australia without knowing course names. If copied literally, Google's huge image corpus is what makes it work. EduYoung's smaller catalogue would look sparse, and playful browsing undermines the trust parents need. **Reinterpretation:** a single "cost per year" or "intake timeline" ruler that filters destinations and courses, used as a secondary exploration mode next to the AI box.
- **Evidence:** gac-home-desktop.png, gac-home-mobile.png, gac-deep-desktop.png (Color), gac-interaction.png (Sydney search), gac-interaction-2.png (card deck), gac-interaction-3.png (Time).
- **Fit:** 4. Anchors **bold experimental** exploration.

## 7. Casa Momo

- **URL:** https://www.casamomo.at/. **Source:** Awwwards SOTD. **Access:** HTTP 200, and no cookie banner appeared.
- **Inspected:**
  - home (scrolled)
  - the hover state on an apartment card
  - /apartments, /apartments/boutique-n1, /about
  - /book (viewed only, no dates entered)
  - mobile
- **Navigation:** a small dark pill top-right (Apartments, About, Contact, cream "Book Now ↗"). On mobile it becomes a single "Menu" pill. Apartment pages add "Scroll to Explore" and a sticky "Check Availability ↗" button.
- **Type:** EL PACRE display serif for CASA / MOMO, split across opposite corners of the hero, and Lay Grotesk for everything else. Nav labels are duplicated letter-by-letter in the DOM, which suggests a hover letter-roll; I did not verify this visually.
- **Colour:** near-black olive, cream, and a terracotta footer.
- **Imagery:** warm interior photography and a hero video. A different clip was playing on desktop and on mobile.
- **Motion:**
  - scroll-linked word-by-word brightening of "Between quiet minimalism and warm coziness…"
  - a cursor-following "Apartment Details ↗" label on hover
- **Unit cards:** each card carries chips (60 m², 3 guests, Free Parking). Unit pages have a features table, a location map and "Other places to stay". The About page is written in the first person ("I believe a temporary home deserves as much care as your own").
- **Memorable decision:** dense, honest spec chips on emotionally styled cards, which balances warmth with checkable facts.
- **For EduYoung:** accommodation and city cards for students (rent band, commute, room type) and a first-person adviser voice would feel personal. If copied literally, the dark, moody, short-stay hospitality aesthetic doesn't signal education credibility, and booking-first CTAs are wrong for a long consideration cycle. **Reinterpretation:** chip grammar on itinerary items, plus a named adviser's first-person note, with a sticky "save my plan" CTA in place of "book".
- **Evidence:** casamomo-home-desktop.png, casamomo-home-mobile.png, casamomo-deep-desktop.png, casamomo-interaction.png (hover chips), casamomo-interaction-2.png (scroll text reveal).
- **Fit:** 3. Supports a warm **trust-led conservative** concept.

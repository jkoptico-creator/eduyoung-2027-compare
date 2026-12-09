# Comparison — audience fit, strengths, trade-offs, complexity

Scores come from the independent programme audit (`PROGRAMME-AUDIT.md`), 1–5, each tied to a screenshot or tested interaction.

| Concept | Brand distinction | Trust | AI experience | Adviser discoverability | Mobile journey | Total |
|---|---|---|---|---|---|---|
| A · Ahead | **5** | 3 | 4 | 4 | 4 | 20 |
| B · Atlas | 4 | 3 | 4 | 4 | 3 | 18 |
| C · Dossier | 4 | **5** | 4 | **5** | 4 | **22** |
| D · Guide | 3 | **5** | 4 | **5** | 4 | 21 |
| E · Route | 4 | 4 | **5** | 4 | **5** | **22** |

## Judgements
- **Strongest brand distinction — A · Ahead.** Recognisable with the logo covered: the "12 ──── ?" span on the first screen, a season tint that changes as you scrub (End → "멜버른은 겨울, 서울은 여름"), and a too-early March start drawn as folded months. It survives on a phone as a vertical ruler with a thumb scrubber. (B · Atlas has the most radical desktop composition but becomes a plain dark list at 390px.)
- **Inspires the most trust — C · Dossier.** It shows the complete deliverable, stamped "예시 문서 · 실제 학생 아님", before asking anything; every uncertain fact carries a seal naming who confirms it (학교 / 상담 / 이민 / 본인); the consent sheet starts empty with a live "아직 아무것도 고르지 않았어요" preview. D · Guide is a close second (verification labels on every claim, blue reserved for people, the only real SEO footprint).
- **Best AI experience — E · Route.** The conversation visibly writes editable assumption chips; editing 시작 2027.03 → 2027.07 recomputes the slip in place (3개월 → 7개월, 21–27 → 25–31개월 struck through), moves the "먼저" marker, and the chat logs "빠듯함 풀림". No other concept makes cause and effect this legible.

## Audience fit, creative strength, trade-offs, complexity
| Concept | Audience fit | Creative strength | Usability trade-offs | Implementation complexity |
|---|---|---|---|---|
| A · Ahead | 20s–30s students imagining the year | Time as interface; best answer to "what will it feel like" | One-screen surface with inner panes; lane labels pass under the playhead; month labels clip in the long view | High — custom scrubber physics, axis swap at 900px; 86 KB own JS + GSAP |
| B · Atlas | Undecided explorers on desktop | Most radical composition; spatial overview of the option space | Small text at overview zoom; list view is the accessible path; weakest on mobile | Highest — spring camera, level-of-detail, lasso; 125 KB JS + 523 KB font |
| C · Dossier | Parents, cautious professionals | Trust through showing the work; seal-ink confirmer stamps | Long document; on mobile the open question sits below (a header pointer mitigates it) | Low–medium — content-led; 83 KB JS over 3 pages |
| D · Guide | Parents, postgraduates; search/content channel | Civic road-sign system; AI inside ordinary search; 15 crawlable pages | Least distinctive brand; context crosses pages via localStorage; content needs ongoing fact review | Low code risk, high content risk; static build step |
| E · Route | Time-poor professionals, decisive graduates | Visible cause and effect; reason + "맞지 않아요" on every route | Tool-first: a cold visitor learns little about who EduYoung is | Medium — chip editor, recompute diffing; 98 KB JS |

## Recommendation for the next round
The highest scorers are complementary rather than competing: C's trust mechanics (deliverable first, confirmer seals, empty consent), E's chips → recompute → change log, and D's crawlable guide layer as the content tier. A production direction could pair one primary experience (C or E) with D's guide pages, and borrow A's lived-experience layer.

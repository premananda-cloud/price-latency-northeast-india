# IEEE Eu-Reka 2026 — Final Round PPT Build Plan
**Reference document — everything needed to build the actual .pptx, in one place.**

---

## 0. Event facts (lock these first)

| Item | Detail |
|---|---|
| Round | Final Round ("Idea and Experience Presentation") |
| Venue | MCCIA, Pune |
| Dates | 29–30 Aug 2026, 9:00 AM onwards, offline/physical |
| Time slot | **7 min presentation + 3 min Q&A = 10 min total** |
| Judged by | Jury + IEEE Pune Section members |
| Field | Shortlisted from 630 teams → 33 teams in the final |
| Team | Mayanglambam Premananda Singh (Leader), Thajaba Naoroibam, Prateek Kumar Jain, Asem Anjali Devi — 4/4 members, IEEE member ✓, female member ✓ |
| Mentor | Usham Sanjota Chanu, Assistant Professor, National Institute of Electronics & Information Technology (NIELIT), Imphal |
| Track | Agriculture & Food Processing |
| Bring to venue | Signed School Feedback Acknowledgement forms, IEEE Release form, paper (PDF), and the PPT — all four are required uploads and may be checked on-site |
| Logistics to-do | Reply to Ninad Deo's email with confirmed travel; join the IEEE Eu-Reka WhatsApp group for schedule/reporting-time/demo guidelines |

---

## 1. Scoring rubric (what actually earns points)

| Criterion | Points | What it rewards |
|---|---|---|
| Innovation & creativity in research + clarity/structure of the talk | 30 | Whether the audience can follow your logic, and whether you name what's novel |
| Alignment with Eu-Reka's aim/objectives (rural/urban inclusion, STEM literacy) | 10 | A short, honest mention of the school outreach — not a long story |
| Visual aids, pedagogical tools, depth of content | 10 | Clean figures/tables, not walls of text |
| Engagement, communication, time management | 10 | Staying inside 7 minutes, speaking plainly |
| Use of IEEE resources + data/evidence | 10 | Citing your actual data source (USDA NASS) and figures |
| Q&A handling, professionalism | 10 | Not being defensive; saying "I don't know" and pivoting when needed |
| Round 1 score (paper), carried forward | 20 | Already locked in — nothing to do here |

**Reading:** 20 of 100 points are already fixed (your paper was already scored). The remaining 80 are about *presentation quality and mission alignment*, not re-proving the econometrics. Don't over-defend the research; communicate it well and close the loop on outreach in one line.

---

## 2. The one-sentence thesis (say this near the top)

> "The interesting part wasn't running four statistical tests — it's that two of them can disagree, and figuring out *why* they disagree is itself the finding."

Supporting facts behind that line:
- Iowa–Ohio: prices move together the **same month** (short-run sync) but show **no stable long-run link**.
- Iowa–Nebraska: prices move together the same month **and** show a **stable long-run link**.
- The difference: Nebraska shares Iowa's transport corridor; Ohio doesn't. **Corridor alignment, not short-run sync, drives long-run integration.**

---

## 3. Mandatory template rules (from the official slide 12 — non-negotiable)

- **Font:** Times New Roman, everywhere.
- **Headings:** size 32, bold.
- **Subheadings/body text:** size 20–24; bold for subheadings, regular for body.
- **6–8 lines per slide, maximum.** No long paragraphs.
- **Light background, dark text.**
- **Every figure** needs a caption **below** it: `Figure N: <description>`
- **Every table** needs a title **above** it: `Table N: <description>`
- Keep layout clean, aligned, uniformly formatted; proofread spelling/grammar.
- Deck structure is **fixed** — 13 slides in this exact order, do not reorder or skip a required section (the rubric explicitly checks whether "all the points" on the Agenda slide are covered).

### Fixed slide order (official template)
1. Title
2. Agenda
3. Problem Statement
4. Scope of the Project
5. Methodology / Approach
6. Implementation
7. Results / Output
8. Challenges Faced
9. Learning and Takeaways
10. Future Scope / Improvements
11. Conclusion
12. *(Slide Preparation Guidelines — reference-only page from the template; strip before final export, it's not content)*
13. Thank You

---

## 4. Time budget across the 7 minutes

| Slide(s) | Time | Notes |
|---|---|---|
| 1 Title | 0:00–0:15 | Say names/team/mentor while it's on screen, don't linger |
| 2 Agenda | 0:15–0:30 | One breath, read the list, move on |
| 3 Problem Statement | 0:30–1:15 | Include the one-line school-visit mention here (see §6) |
| 4 Scope | 1:15–1:45 | What's covered / left out |
| 5 Methodology | 1:45–2:45 | Data source justification + the 4-method pipeline (Fig. 1) |
| 6 Implementation | 2:45–3:30 | The actual pipeline code / what was built and validated |
| 7 Results | 3:30–5:15 | **Longest slide** — the core finding, Fig. 2–4, Table VIII |
| 8 Challenges | 5:15–5:40 | 1–2 real technical snags |
| 9 Learning | 5:40–6:00 | Brief |
| 10 Future Scope | 6:00–6:25 | Real-time API / Iowa–Illinois pair |
| 11 Conclusion | 6:25–6:55 | Restate the one-sentence thesis |
| 13 Thank You | 6:55–7:00 | — |

If running long: compress slides 8–9 to one sentence each. If running short: expand Results with the corridor explanation.

---

## 5. Slide-by-slide content

### Slide 1 — Title
- School/College name
- **"Short-Run Synchronization Without Long-Run Equilibrium: Price Transmission in U.S. Corn Belt Markets"**
- Team: Mayanglambam Premananda Singh (Leader), Thajaba Naoroibam, Prateek Kumar Jain, Asem Anjali Devi
- Mentor: Usham Sanjota Chanu, Assistant Professor, NIELIT Imphal

### Slide 2 — Agenda
One line per section, matching slides 3–11 exactly:
Introduction & Problem Statement · Scope · Methodology · Implementation · Results · Challenges · Learning · Future Scope · Conclusion

### Slide 3 — Problem Statement
- Do price shocks in one U.S. state's corn market show up fast in another (short-run), and does that link hold up over years (long-run)? These turn out to be **different questions with different answers**.
- Why it matters: markets assumed to be "linked" because prices move together may not actually share a stable equilibrium — this affects arbitrage, storage timing, and risk decisions.
- **One-liner on outreach (say once, move on):** "This research also became the basis for a STEM outreach effort — four schools, two rural and two urban."
  *(Rubric §"Alignment with Aim & Objectives" is satisfied by this single sentence — don't expand it here.)*

### Slide 4 — Scope of the Project
**Covered:**
- Two U.S. state pairs: Iowa–Ohio (primary), Iowa–Nebraska (robustness/control)
- Monthly corn price-received data, USDA NASS, Jan 2015–May 2026 (137 months)
- Four methods: TLCC, Granger causality, Engle-Granger cointegration, Zivot-Andrews structural break
- Train/holdout validation (split at Jan 2024)

**Left out (limitations, state plainly):**
- Daily/intra-month transmission (not observable at monthly NASS resolution)
- A third pair, Iowa–Illinois, confirmed data-available but not yet analyzed
- Only corn (soybeans confirmed available, not yet run)

### Slide 5 — Methodology / Approach
- **Data justification (say plainly):** USDA NASS QuickStats API — public, monthly, clean, no missing months, 137 months of history. A good proving ground to develop and validate a method before extending it.
- **The four-method pipeline** — use **Figure 1** (the pipeline diagram already in the paper):
  - Stationarity screening (ADF) routes *returns* → short-run tests (TLCC, Granger causality); routes *price levels* → long-run tests (Engle-Granger cointegration, Zivot-Andrews break)
  - Both branches re-estimated on the training split and replicated on the Iowa–Nebraska pair
- **Figure 1: Analytical pipeline — stationarity screening routes returns to short-run tests and price levels to long-run tests; both branches are re-estimated on the training split and replicated on the Iowa–Nebraska pair.**

### Slide 6 — Implementation
- Built a working, validated pipeline: `fetch → clean → analyze → validate` (Python), tested end-to-end on both state pairs
- Key modules: data-quality screening (NASS suppression codes treated as missing, ALL CLASSES/TOTAL filter to avoid duplicate rows), panel construction (levels, returns, spread), 1,000-resample bootstrap on TLCC lag, rolling 60-month cointegration test
- Validated against a held-out period (Jan 2024–May 2026, 29 months) not used in development
- **Table caption if included:** `Table VI: Backtest — train-only vs. full-period results (Iowa–Ohio)` — short-run results stable across splits; cointegration p-value shifts (0.0004 → 0.1545), which is itself part of the finding, not a validation failure

### Slide 7 — Results / Output *(your strongest slide — spend the most time here)*
**Short-run (same for both pairs):**
- Peak cross-correlation at **k\* = 0 months** (same-month sync), bootstrap 95% CI collapses to [0.0, 0.0]
- Iowa–Ohio: ρ = 0.840; Iowa–Nebraska: ρ = 0.918
- Iowa Granger-causes the local market in both pairs (Iowa→Ohio: lags 1–8, min p=0.0089; Iowa→Nebraska: lags 1–12, min p<0.0001); reverse direction not supported in either pair

**Long-run (this is where the pairs diverge — the core finding):**
- Iowa–Ohio: **no cointegration** (p = 0.1545), rolling test significant in only 20/78 windows (26%), no structural break (ZA p = 0.8224)
- Iowa–Nebraska: **robustly cointegrated** (p = 0.0082), stable across backtest, **structural break detected Sept 2022** (ZA p < 0.001)
- **Interpretation:** shared transport corridor (Iowa–Nebraska), not short-run sync alone, explains long-run integration

**Visuals to use:**
- **Figure 2: Time-lagged cross-correlation between Iowa and Ohio corn returns, ±12-month window. The peak is found at lag 0 (ρ = 0.840); the marked k\* = 0 coincides with the bootstrap 95% CI, which collapses to [0.0, 0.0].**
- **Table VIII: Cross-pair comparison, Iowa–Ohio vs. Iowa–Nebraska** (this single table carries almost the entire "innovation" argument — worth a full column of screen time)

### Slide 8 — Challenges Faced
- NASS suppression codes ((D), (NA), (Z)) had to be handled as missing, not zero, to avoid biasing the price series
- A single-month spread anomaly (Sept 2023, Iowa $5.77→$5.22 while Ohio held near-flat) had to be manually checked against raw NASS values to rule out a cleaning artifact before treating it as genuine
- Choosing a lag window (±12 months) that balanced statistical power against the sample only having 137 months total

### Slide 9 — Learning and Takeaways
- Short-run co-movement and long-run equilibrium are **not the same test** — a literature that treats them as interchangeable can reach conclusions that don't generalize across market pairs
- Practical skills: time-series validation (ADF, Zivot-Andrews), building a reproducible analysis pipeline, translating technical findings for a non-specialist audience (school outreach)

### Slide 10 — Future Scope / Improvements
- **Proof-of-concept, not yet built:** a real-time decision-support pipeline — live price feed in, the same validated method applied, a "price latency" signal out (how fast, and how reliably, two markets transmit price information), delivered to merchants/policymakers/traders without needing a human analyst in the loop
- State plainly in Q&A if asked: *"This is a proposed pipeline design, not yet implemented — the analytical engine is built and validated; only the live-feed swap is undone."*
- Also: extend to Iowa–Illinois (data-available, not yet run), extend to soybeans (same 137-month NASS availability), daily-resolution USDA AMS data to test if the Granger asymmetry holds at finer lags

### Slide 11 — Conclusion
- Restate the thesis: short-run synchronization is common to both pairs; long-run equilibrium is not — corridor alignment is the differentiator
- One line tying back to Eu-Reka's mission: data literacy taught through a real, contested agricultural question resonates with the same rural/urban divide theme Eu-Reka itself is built around

### Slide 13 — Thank You

---

## 6. What to say about the school visits (keep this short, everywhere)

Per your own call: mention it once, briefly, don't turn it into a second talk.
- **Where it goes:** one sentence on Slide 3 (Problem Statement), nothing more unless asked in Q&A.
- **If Q&A asks "how did students react":** the live demo was image recognition — showed kids a trained-from-scratch model fail, then a pretrained model succeed, to make the point that "AI learns from examples, not magic." One school's students asked it to recognize a footballer (Ronaldo) — a natural, spontaneous test of the model's limits.
- **Do not** lecture the jury on the econometrics-vs-outreach split; state the one line and move to the research.

---

## 7. Q&A prep — expect these questions

| Likely question | Your answer |
|---|---|
| "Why does this matter for India?" | Same logic applies to any producing region with multiple markets on different transport corridors (e.g., different mandi/APMC zones) — the method is data-source agnostic in principle |
| "Would this work with Indian mandi/APMC data?" | Method is data-source agnostic in principle, but Indian mandi data has different reporting frequency and quality issues that would need separate validation before reuse |
| "Is the real-time API built?" | No — proof-of-concept design. The analytical engine (fetch/clean/analyze/validate) is built and validated; only the live-feed swap is undone |
| "Why only two state pairs?" | Time and data-cleaning constraints; Iowa–Illinois is confirmed data-available and is listed as immediate future work |
| "What would you do differently?" | Add a third pair sooner, and pursue the daily-resolution AMS data to test if the Granger lag holds at finer granularity |
| "How did students react?" | See §6 — one memorable natural moment (Ronaldo), used to land the "AI needs examples" lesson |
| Anything you don't know | Say so plainly, then pivot to what you do know — defensiveness costs more points than a gap |

---

## 8. What to avoid (rubric-costing mistakes)

- Reading slides verbatim, or lingering on ADF/Zivot-Andrews technical jargon for the jury
- Going over 7 minutes — rehearse with a timer, cut Challenges/Learning first if short on time
- Skipping the school-visit mention entirely (costs the 10-pt alignment line) — one sentence is enough
- Overclaiming the real-time API as "built" — call it a validated pipeline design, not yet implemented
- Leaving template placeholder text ("Project Name or Domain or Title", "Date") unreplaced anywhere in the footer

---

## 9. Source assets to pull from (already on disk)

- Paper figures: `paper/figures/fig_rolling_coint_iowa_ohio.png`, `fig_spread_iowa_ohio.png`, `fig_tlcc_iowa_ohio.png`
- Full paper text + all tables (I–VIII): `paper/Price_Transmission_Corn_Belt.pdf`
- School-visit photos: the "Memories" collage images already used in the earlier custom deck
- Mentor / team details: confirmed in this document, §0

---

## 10. Build checklist

- [ ] Confirm travel + reply to Ninad Deo's email
- [ ] Join IEEE Eu-Reka WhatsApp group
- [ ] Re-confirm team composition (4/4, IEEE member, female member) ✓ already done
- [ ] Build deck **inside** the official template (do not replace it) — edit slide XML directly, preserve every font/size/color rule from Slide 12
- [ ] Fill Slides 3–11 per §5 above; keep 6–8 lines/slide max
- [ ] Add Figure 1, 2 (or 3/4 as space allows) with captions below; Table VIII with title above
- [ ] Strip Slide 12 (guidelines) before final export — it's reference-only
- [ ] Run visual QA: no overflow, no leftover "Project Name / Date" placeholders, footer populates correctly
- [ ] Rehearse out loud against §4's timing, first reading the script, then from memory using slides only as prompts

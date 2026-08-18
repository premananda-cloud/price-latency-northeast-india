# IEEE Eu-Reka 2026 — Final Round Presentation Plan

**Venue:** MCCIA, Pune | **Dates:** 29–30 Aug 2026 | **Format:** 7 min presentation + 3 min Q&A
**Audience:** Jury + IEEE Pune Section members
**Status:** ✅ Deck built (`eu_reka_2026_presentation.pptx`, 10 slides). ✅ Script written (`eu-reka-presentation-script.md`). Remaining work is rehearsal only.

---

## 1. What's actually being scored here

Round-1 paper score is already locked in (worth 20/100 of this round, fixed).
The remaining 80 points in Pune are about **presentation, alignment, and delivery** — not re-proving the research is good.

| Rubric line | Pts | What actually earns it |
|---|---|---|
| Innovation/creativity + clarity of structure | 30 | The *framing* — say out loud what's non-obvious (see §3) |
| Alignment with Eu-Reka aim/objectives | 10 | One clean line on the school visits, not a full retelling |
| Visual aids, pedagogical tools, depth | 10 | Slide 2 (visit collage), slide 7 (corridor comparison), charts on slides 5–6 |
| Engagement, communication, time mgmt | 10 | Rehearsed, on-time, confident delivery — use the script |
| IEEE resources + data/evidence | 10 | NASS data provenance, public/verifiable |
| Q&A + professionalism | 10 | Live — prep this deliberately (§6) |
| Round 1 score (scaled) | 20 | Already fixed — nothing to do here |

---

## 2. The one-line thesis (say this early, repeat at the close)

> "Markets can be tightly synced month-to-month and still have no stable long-run relationship — proving that requires two different kinds of tests, not one. I built a pipeline that runs both, validated it, and it's designed to plug into a live feed."

Everything in the 7 minutes supports this sentence. It appears on slide 3 (framed as a question) and slide 10 (as the closing line).

---

## 3. Where the actual innovation is (say this explicitly — it won't be obvious otherwise)

1. **Short-run sync ≠ long-run equilibrium** — most people assume these are the same thing. Iowa–Ohio diverges; Iowa–Nebraska doesn't. (Slide 7.)
2. **You explain *why* they diverge** — transport corridor alignment — and test that explanation with a natural control pair, not just assert it. (Slide 7.)
3. **The rolling-window analysis is a deliberately more honest result** than a single static p-value — the finding *flickers* rather than forcing a clean verdict. (Slide 6.)
4. **The pipeline is source-agnostic by design** — corn/NASS is the pair that *passed* a built-in usability check, not the only one that could. (Slide 4.)

Closing line (slide 10): *"The interesting part isn't running four statistical tests — it's that two of them can disagree, and figuring out why is itself the finding."*

---

## 4. Structure & timing — locked to the actual 10-slide deck (7:00 total)

| Time | Slide | Segment |
|---|---|---|
| 0:00–0:15 | 1 | Title / who you are |
| 0:15–0:45 | 2 | School-visit line — alignment criterion, move fast |
| 0:45–1:30 | 3 | Frame the two questions + thesis |
| 1:30–2:10 | 4 | Data choice — why NASS corn |
| 2:10–3:10 | 5 | Finding 1 — short-run sync (TLCC) |
| 3:10–4:20 | 6 | Finding 2 — long-run instability (rolling cointegration + spread) |
| 4:20–5:20 | 7 | Corridor contrast — Iowa–Ohio vs Iowa–Nebraska |
| 5:20–5:50 | 8 | Decision relevance — real vs coincidental gap |
| 5:50–6:40 | 9 | Proof-of-concept pipeline — who it's for, what it answers |
| 6:40–7:00 | 10 | Close — restate thesis |

Full spoken text for each block is in **`eu-reka-presentation-script.md`**. Rehearse with a visible timer — slide 6 is the one to speed through if you're running long; slide 7 is the one to protect.

---

## 5. The "real-time API" framing — locked

> "The fetch, clean, analysis, and validation stages are built and already run end-to-end as a single pipeline — validated on two state pairs. The one piece not yet wired up is swapping the historical NASS pull for a live feed. The analysis logic doesn't change — it's the same tested method, just pointed at current data instead of an archive."

**Who it's for** (slide 9): merchants and policymakers coordinating and strategizing around market timing; builders who need a decision protocol/framework rather than a one-off analysis.

**What it answers, live** (slide 9):
1. How long a price change takes to reach a given market
2. Why that estimate holds — real equilibrium or coincidence
3. What historically tends to follow such a signal

**The line that ties it together:** *"This isn't a dashboard that shows raw numbers — it's the same four-test method from the paper, running on live data, so a merchant or policymaker gets a research-backed answer instead of a raw feed they still need an analyst to interpret."*

Don't over-promise a UI, real-time infrastructure, or deployment target beyond this.

---

## 6. Anticipated Q&A — prep 1-line answers now

| Likely question | Answer direction |
|---|---|
| "Would this work with Indian mandi/APMC data?" | "Method is source-agnostic in principle — the pipeline checks any candidate source for frequency and completeness first. Indian mandi data has different reporting frequency/quality and would need separate validation, not a redesign." |
| "Is the API actually built?" | Be exact: pipeline (fetch→clean→analyze→validate) is built and tested on 2 pairs; the live-feed swap is the undone piece. Don't blur this. |
| "Why only 2 state pairs?" | Time/scope constraint for this round; the pipeline already supports scaling to more pairs without new code. |
| "What's the practical decision someone makes from this?" | A merchant sees a price gap open between two markets and needs to know: is this a real, exploitable window (cointegrated, mean-reverting) or a coincidence that won't close (like Iowa–Ohio)? The pipeline answers that live instead of requiring a manual re-analysis. |
| "Why not just have an analyst do this?" | An analyst re-running four statistical tests by hand every time a price gap appears doesn't scale — the pipeline encodes the exact same validated method so the answer is available on demand. |
| "Why does the AI demo connect to this project at all?" | Same core idea — a model/method needs the right evidence, not just any data, to justify a conclusion. |

---

## 7. Assets used in the final deck

- `fig_tlcc_iowa_ohio.png` — slide 5
- `fig_rolling_coint_iowa_ohio.png` + `fig_spread_iowa_ohio.png` — slide 6
- School-visit "Memories" collage (cropped, black bars removed) — slide 2
- Corridor contrast (Iowa–Ohio vs Iowa–Nebraska) rebuilt as a clean two-card comparison — slide 7, in place of the paper's Fig. 5
- Pipeline flow rebuilt as a 4-step diagram — slide 9, in place of the paper's Fig. 1

---

## 8. What to avoid on stage

- ADF/stationarity tests, ZA statistic values, exact p-values beyond 1–2 headline numbers
- Reading slides verbatim — use the script as a guide, not a teleprompter
- Full retelling of all 4 schools — one line, move on
- Implying the live API exists when it doesn't
- Going over time — cut slide 6 short before rushing the close

---

## Next step

Rehearse against `eu-reka-presentation-script.md` with a visible timer. Once you've run it 2–3 times, time each slide individually and flag any that consistently run long — that's the one to trim first.

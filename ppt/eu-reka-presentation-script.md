# Presentation Script — 7:00 target

Read this a few times out loud, then stop reading it verbatim and speak from memory of the *shape* of each block — that's what will actually sound natural on stage. Timings are cumulative; the number in brackets is when you should be starting that line, not how long it takes.

Delivery notes are in *italics*. Don't say them out loud.

---

## Slide 1 — Title [0:00]

*Stand still for a second before you start. Let the title sit on screen.*

"Good morning. I'm [your name], and this is a look at how price information moves between agricultural markets — and what that tells us about when a market signal can actually be trusted."

**[0:15 — move to slide 2]**

---

## Slide 2 — School visits [0:15]

*Don't linger here. This is one beat, not a story.*

"Before I get into the research — this project also took me into four schools, two rural and two urban. In each one I opened with a live AI demo on stage, building a small model in front of the students to show them, hands-on, that data drives decisions. That same idea — that a method is only as good as the evidence behind it — is the bridge into what I actually studied."

**[0:45 — move to slide 3]**

---

## Slide 3 — The core question [0:45]

"Here's the question at the center of this work. When two markets' prices move together fast, month to month — does that mean they're actually linked, long-term? Most people assume the answer is yes. It turns out these are two separate questions, with two separate answers. And figuring out which one you're actually looking at is what this research is about."

**[1:30 — move to slide 4]**

---

## Slide 4 — Data choice [1:30]

"I used corn price data from the USDA — public, monthly, complete, January 2015 to May 2026, with zero missing months in either state. But I want to be precise about why corn: before committing to it, I built a check that tests any candidate commodity and state pair for exactly this — enough frequency, enough completeness, to actually support the analysis. Corn passed that check. It wasn't a default choice."

**[2:10 — move to slide 5]**

---

## Slide 5 — Finding 1: short-run sync [2:10]

"First finding: short-run synchronization. Comparing Iowa and Ohio corn prices, the peak correlation is at zero lag — meaning within the same reporting month, these two markets are already moving together. A correlation of 0.84, and a bootstrapped confidence interval that collapses to exactly zero. This isn't sampling noise — it's a strong, real, same-month co-movement."

**[3:10 — move to slide 6]**

---

## Slide 6 — Finding 2: long-run instability [3:10]

*This is your densest slide. If you're running behind schedule, this is where to speed up — don't skip it, just move faster.*

"So the short-run link is strong. But does that mean these two markets share a stable relationship over time? I tested that with rolling 60-month cointegration windows — and the result flickers. Significant in only 26% of those windows, crossing back and forth across the threshold instead of settling into a clear regime. And the spread between the two states' prices drifts across a wide range rather than reverting to a stable average. There's no confirmed structural break either — this isn't a relationship that broke at some point. It's a relationship that was never fully stable to begin with."

**[4:20 — move to slide 7]**

---

## Slide 7 — Corridor contrast [4:20]

*This is your best slide. Slow down here, make eye contact, let the comparison land.*

"So why does that instability exist? I tested a second pair to find out — Iowa and Nebraska, which share the same rail and barge corridor Iowa uses, unlike Ohio. Both pairs show the same short-run synchronization. But Iowa and Nebraska are robustly cointegrated — a stable, statistically strong long-run link — and there's even a detectable structural break in September 2022. Ohio shows neither. The difference isn't the state — it's the transport corridor. States on the same corridor face the same shocks the same way, and that's what turns short-run sync into a lasting equilibrium."

**[5:20 — move to slide 8]**

---

## Slide 8 — Decision relevance [5:20]

"So what does this actually give someone making a decision? A price gap between two markets only means something if you know whether it's real. If the pair is cointegrated — like Iowa and Nebraska — that gap is a real, exploitable signal that should close. If it's not — like Iowa and Ohio — that gap can drift indefinitely, and treating it as an opportunity is a mistake. That distinction, the same test I just showed you, is the actual decision-relevant output here."

**[5:50 — move to slide 9]**

---

## Slide 9 — Proof of concept [5:50]

"I've built this as a full pipeline — fetch, clean, analyze, validate — and tested it end-to-end on two state pairs. The one piece not yet wired up is swapping the historical pull for a live feed. The method itself doesn't change; it's the same tested logic, just pointed at current data instead of an archive. The reason that matters: this is meant for merchants and policymakers who need to coordinate and strategize around real market timing, and for builders who need a decision protocol, not a one-off analysis. Live, it would answer three things: how long a price change takes to reach a given market, why that estimate can be trusted, and what's historically followed a signal like it — without needing a human analyst to re-run the study by hand each time."

**[6:40 — move to slide 10]**

---

## Slide 10 — Close [6:40]

*Slow right down. This is your last impression.*

"The interesting part of this project isn't that I ran four statistical tests. It's that two of them can disagree — and figuring out why they disagree is itself the finding. Thank you. I'm happy to take questions."

**[7:00 — done]**

---

## If you're running long

Cut in this order:
1. Shorten slide 6 — drop the spread-drift sentence, keep only the 26% flicker line
2. Shorten slide 4 — drop to "public, monthly, complete, and it passed a usability check before I used it"
3. Never cut slide 7 or slide 10 — these carry the innovation and the closing impression

## If you're running short

Add back, in this order:
1. On slide 2, one sentence on what surprised you comparing rural vs urban reactions
2. On slide 9, the "why not just have an analyst do this" line from the Q&A prep — it strengthens the pitch pre-emptively

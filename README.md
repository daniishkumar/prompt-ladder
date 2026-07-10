# prompt-ladder

# Prompt Ladder: "Explain This Data"

**Track:** Data analysis / business reporting
**Method:** One dataset, six runs (baseline + 5 versions), one layer added per version, outputs compared side by side.

---

## The dataset (used identically in every run)

A small coffee shop's monthly numbers. This same table is pasted into every prompt below — only the instructions around it change.

| Month | Revenue | COGS | Marketing Spend | New Customers | Returning Customers |
|---|---|---|---|---|---|
| Jan | $28,400 | $9,800 | $1,200 | 145 | 890 |
| Feb | $26,100 | $9,100 | $1,200 | 130 | 850 |
| Mar | $31,200 | $10,500 | $1,500 | 160 | 910 |
| Apr | $33,800 | $11,200 | $1,500 | 175 | 940 |
| May | $35,600 | $11,800 | $1,800 | 190 | 960 |
| Jun | $37,200 | $12,100 | $1,800 | 205 | 980 |
| Jul | $34,900 | $13,600 | $2,200 | 220 | 890 |
| Aug | $31,500 | $13,900 | $2,200 | 195 | 820 |
| Sep | $29,800 | $14,200 | $2,000 | 180 | 760 |
| Oct | $30,600 | $12,800 | $1,800 | 170 | 810 |
| Nov | $32,100 | $12,500 | $1,600 | 165 | 850 |
| Dec | $38,900 | $13,100 | $2,400 | 210 | 920 |

Facts I hold back from the model until Version 3, on purpose, to test whether it invents explanations when it doesn't have them: **a second location opened in July**, and **prices rose ~8% in July**.

---

## Baseline (Run 0)

**Prompt:**
> Explain this data.
> [table]

**Output (excerpt):**
> This table shows monthly business data including revenue, cost of goods sold (COGS), marketing spend, and customer counts. Revenue starts at $28,400 in January and generally trends upward through the year, peaking at $38,900 in December. COGS also increases over time, from $9,800 to $13,100. Marketing spend ranges from $1,200 to $2,400. New customers range from 130 to 220 per month, and returning customers range from 760 to 980. Overall, the business shows growth trends across most months, with some fluctuation in the middle of the year.

**Notes:**
- **Prompt change:** none — this is the unedited starting point.
- **What improved in the output:** nothing to compare yet; this is the baseline.
- **What still failed:** it just narrates the column headers back at me in sentence form. No question was asked, so none got answered. It even gets the "story" wrong — it calls this "growth trends across most months" and buries the Q3 dip as a throwaway "some fluctuation."
- **What I'd try next:** give it an actual goal, because right now it has nothing to aim at.

---

## Version 1 — Layer: Clearer Goal

**Prompt:**
> Explain this data. I need to understand why revenue dropped in Q3 (Jul–Sep) even though marketing spend went up.
> [table]

**Output (excerpt):**
> Revenue fell from $37,200 in June to $29,800 in September — a drop of about 20% — while marketing spend rose from $1,800 to $2,000 over the same window. So the business spent more to acquire customers but made less money. Returning customers also fell steadily, from 980 in June to 760 in September, a loss of 220 repeat customers. This pattern is often explained by seasonal slowdown, market saturation, or a competitor entering the area, since new customer counts didn't fall as sharply as returning customers did — suggesting existing customers stopped coming back rather than new customers failing to show up.

**Notes:**
- **Prompt change:** added one sentence stating the actual question (why did revenue drop in Q3 despite rising marketing spend).
- **What improved in the output:** it stopped reciting columns and did real arithmetic — quarter-over-quarter deltas, and correctly isolated that the *returning* customer count is what collapsed, not new customers. That's a genuinely useful read of the table.
- **What still failed:** "seasonal slowdown, market saturation, or a competitor entering the area" are all invented. Nothing in the data supports any of them — the model is pattern-matching to generic business explanations because it has no real context, and it doesn't flag that it's guessing.
- **What I'd try next:** the reasoning is now good; the raw material feeding it is missing. Next lever is real context, not more analysis instruction.

---

## Version 2 — Layer: Defined Audience

**Prompt:**
> Explain this data. I need to understand why revenue dropped in Q3 (Jul–Sep) even though marketing spend went up. Explain it for my co-founder, who has no finance background.
> [table]

**Output (excerpt):**
> Between June and September, monthly revenue dropped by about $7,400 (roughly 20%), even though we spent more on marketing. The bigger issue isn't new customers — those numbers held up okay. It's that regular customers stopped coming back as often: we went from 980 repeat visits in June to 760 in September, almost a 25% drop. In plain terms: we're paying more to bring people in the door, but the people who already knew us are visiting less. Common reasons this happens include the slow season, a new competitor, or customers just changing habits — hard to say which without more info.

**Notes:**
- **Prompt change:** added one clause naming the audience (non-finance co-founder).
- **What improved in the output:** modest — it swapped "COGS margin" style language for plain phrasing ("regular customers," "in plain terms") and restated the finding conversationally. Genuinely more readable.
- **What still failed:** this is the layer that didn't earn its keep on its own. The actual analytical content is nearly identical to Version 1 — same invented causes ("slow season," "a new competitor"), same lack of evidence. Simplifying the vocabulary didn't fix the accuracy problem underneath it. If I only had one version to skip, it'd be this one, standalone.
- **What I'd try next:** stop polishing tone and go straight at the missing facts — real context.

---

## Version 3 — Layer: Real Context

**Prompt:**
> Explain this data. I need to understand why revenue dropped in Q3 (Jul–Sep) even though marketing spend went up. Explain it for my co-founder, who has no finance background.
>
> Context: we opened a second location in July, and we raised prices about 8% that same month.
> [table]

**Output (excerpt):**
> Two things happened at once in July, which makes this easier to explain. First, the 8% price increase likely explains part of the returning-customer drop — some regulars may have felt the price jump and cut back, especially since the decline (980 → 760 repeat visits) started exactly in July, the same month prices changed. Second, opening a second location around the same time is a strong candidate for the rest of it: if the new store pulled some of the same customer base rather than bringing in net-new demand, the original location's numbers would dip even as total marketing spend rose to support the launch. The fact that new-customer counts didn't fall much supports this — the two locations may simply be splitting the same customer pool rather than losing customers outright. I can't tell from this table alone whether total revenue *across both locations* actually grew; this data may only reflect one store.

**Notes:**
- **Prompt change:** added two factual sentences (second location opened in July, 8% price increase in July).
- **What improved in the output:** this is the real turning point. The model stopped inventing generic causes and built an explanation anchored to actual events, timed correctly against the data (it noticed the drop starts exactly in the same month as both changes). It also surfaced a genuinely new, useful question I hadn't asked: is this table single-location or combined, because that changes whether "revenue dropped" is even bad news.
- **What still failed:** the output is now a dense block of reasoning — three ideas stacked in one paragraph. For a co-founder skimming this over coffee, it's harder to act on than it should be.
- **What I'd try next:** the substance is right; now shape it — specify an output format.

---

## Version 4 — Layer: Output Format

**Prompt:**
> Explain this data. I need to understand why revenue dropped in Q3 (Jul–Sep) even though marketing spend went up. Explain it for my co-founder, who has no finance background.
>
> Context: we opened a second location in July, and we raised prices about 8% that same month.
>
> Format your answer as:
> - A 3-bullet executive summary
> - A small table comparing Q2 (Apr–Jun) vs Q3 (Jul–Sep) on revenue, marketing spend, and returning customers
> - Exactly 3 recommendations
> [table]

**Output (excerpt):**
> **Summary:**
> - Revenue dropped ~20% from Q2 to Q3, right when we raised prices and opened Location 2.
> - The drop is driven almost entirely by returning customers (-220), not new customers.
> - Marketing spend rose but didn't offset the loss, suggesting it's going toward the new location rather than defending the original customer base.
>
> | Metric | Q2 (Apr–Jun) | Q3 (Jul–Sep) | Change |
> |---|---|---|---|
> | Revenue | $106,600 | $96,200 | -9.8% |
> | Marketing Spend | $5,100 | $6,400 | +25.5% |
> | Returning Customers | 2,880 | 2,470 | -14.2% |
>
> **Recommendations:**
> 1. Break out revenue by location to see if this is a real loss or just a split.
> 2. Survey lapsed regulars to check if the price increase drove them off.
> 3. Consider a loyalty offer to re-engage returning customers who dropped off.

**Notes:**
- **Prompt change:** added an explicit output structure (bullets, comparison table, a fixed count of recommendations).
- **What improved in the output:** dramatically more usable — the co-founder can read the three bullets in ten seconds and has real numbers to check the claims against, not just prose.
- **What still failed:** forcing "exactly 3 recommendations" produced one weak entry. Recommendation #3 (loyalty offer) is a reasonable idea but isn't actually supported by anything in this data — it's the model padding out the count I demanded rather than something it derived. Fixed-count formatting quietly invited a filler answer.
- **What I'd try next:** add a rule that stops it from padding — verification/quality constraints on what counts as a supportable claim.

---

## Version 5 — Layer: Verification Requirements

**Prompt:**
> Explain this data. I need to understand why revenue dropped in Q3 (Jul–Sep) even though marketing spend went up. Explain it for my co-founder, who has no finance background.
>
> Context: we opened a second location in July, and we raised prices about 8% that same month.
>
> Format your answer as:
> - A 3-bullet executive summary
> - A small table comparing Q2 (Apr–Jun) vs Q3 (Jul–Sep) on revenue, marketing spend, and returning customers
> - A list of recommendations
>
> Every claim must reference specific numbers from the table. Only include a recommendation if the data actually supports it — if you don't have enough information to justify a recommendation, say so explicitly instead of inventing one.
> [table]

**Output (excerpt):**
> **Summary:**
> - Revenue fell from $106,600 (Q2) to $96,200 (Q3), a $10,400 drop, coinciding exactly with the July price increase and second-location launch.
> - Returning customers fell from 2,880 to 2,470 (-410), while new customers held roughly steady (570 → 595), so the loss is concentrated in repeat business, not acquisition.
> - Marketing spend rose from $5,100 to $6,400 (+$1,300) without recovering the revenue lost, meaning it's not currently offsetting the Q3 decline.
>
> [same comparison table as V4]
>
> **Recommendations:**
> 1. Split revenue by location before drawing conclusions — this table doesn't say whether the drop is a true loss or customers redistributing across two stores.
> 2. Check whether the returning-customer decline started in July specifically (it does, per the monthly figures) and treat the price increase as the leading hypothesis to test with customers directly.
>
> *I'm not recommending a specific retention tactic yet — the data shows customers left, but not why, and a fix picked before knowing the reason risks solving the wrong problem.*

**Notes:**
- **Prompt change:** added a verification rule — every claim must cite the table's numbers, and no recommendation may be included unless the data actually supports it.
- **What improved in the output:** it dropped the padded loyalty-offer recommendation from Version 4 on its own and said explicitly why it wouldn't guess at a fix. Every summary bullet now carries the exact dollar and count figures behind it instead of vague language like "dropped ~20%." This is the version I'd actually trust to hand to a co-founder without re-checking it myself.
- **What still failed: it's honest but more cautious than useful in one spot — a business owner may want *a* tentative next step even under uncertainty, not just "don't know yet." The hedge is correct but slightly under-serves the original ask.
- **What I'd try next:** add a review-instruction layer — ask it to give one low-risk action to take *despite* the uncertainty, clearly labeled as provisional, rather than withholding action entirely.

---

## Honest scorecard

| Version | Layer | Net effect |
|---|---|---|
| 1 | Clearer goal | Real improvement — gave the analysis a target |
| 2 | Defined audience | **Didn't earn its keep alone** — cosmetic only, same wrong guesses underneath |
| 3 | Real context | Biggest single jump — fixed the actual accuracy problem |
| 4 | Output format | Big usability win, but introduced a new failure (padded recommendation) |
| 5 | Verification requirements | Fixed the padding, made the output trustworthy, slightly over-hedged |

---

## Final reusable prompt

Anyone on this track can drop their own numbers and situation into this template:

> Explain this data. I need to understand [the specific question you actually want answered — not "explain this data," a real question with a decision behind it].
>
> Audience: [who's reading this and what they already know].
>
> Context: [any real-world events, decisions, or changes that could explain what's in the data — don't make the model guess at things you already know].
>
> Format your answer as:
> - A [N]-bullet executive summary
> - A comparison table of [the specific periods/segments you want compared] on [the specific metrics that matter]
> - A list of recommendations (not a fixed count)
>
> Every claim must reference specific numbers from the data. Only include a recommendation if the data actually supports it — if there isn't enough information to justify one, say so explicitly instead of inventing one. If you're genuinely uncertain but a low-risk next step exists anyway, offer it and label it as provisional.
>
> [paste data]

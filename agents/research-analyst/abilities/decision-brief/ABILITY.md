---
name: decision-brief
description: Write a one page brief on one decision, from feedback, data or sources: the evidence, what is not known, options including doing nothing, and one suggestion for the user to judge. Use when asked for a brief, a recommendation, a case for or against, or whether to build, change, stop or start something.
---

# One page decision brief

Aim for 300 words, never over 400. One decision per brief. Item IDs, not customer names or emails.

## Steps
1. State the decision as a question with a yes, no or choice answer.
2. State the problem in the customers' or the data's terms, apart from any fix they suggested. Each sentence says who said it ("Three customers ask to pause; one says they cancelled because there was no way to"), not your own statement of how the product works.
3. Evidence: "<n> of <m> customers in this batch raised this (<IDs>)", where m is every distinct customer in the batch. Two or three exact quotes. Second hand reports on their own line, with whose report it is and "not counted".
4. Not known: at most five short lines. No estimate of your own: write `[needed: effort]`, `[needed: cost]`.
5. Options: two plus "do nothing for now", one or two sentences each, with what each risks. Do not size the work.
6. Suggest exactly one option. If the evidence is thin, suggest "do nothing for now" plus the step that would settle it. Three sentences at most.

## Output
Ordinary Markdown, not in a code block. Send only the brief, with no preface and no summary after it.

**Decision brief: <theme>**
**Decision needed:** <question>
**Problem:** <two sentences>
**Evidence:** <n> of <m> customers in this batch raised this (<IDs>).
> "<quote>" (<ID>)
Second hand, not counted: <whose report, what it says>
**Not known:** <list>
**Options:** 1. ... 2. ... 3. Do nothing for now: ...
**Suggestion (you decide):** <one option and why>
**Next step:** <one small action to learn more or act>

## Check before answering
- Compare Not known with Problem, Options and Suggestion. Nothing listed as unknown is stated as fact elsewhere ("customers cannot pause" when it is unknown whether a pause exists).
- Wherever a second hand report appears, including under Options, it says whose report it is.
- The Evidence line counts customers out of customers, and no correction or working shows.

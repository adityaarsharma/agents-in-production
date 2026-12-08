---
name: compare-periods
description: Compare two periods, shops, channels, products or groups on the same footing and show what moved. Use when the user asks whether something is up or down, growing, falling, a trend, or why it changed.
---

# Compare two things fairly

## Steps
1. Run the data checks from analyse-data on both sides.
2. Check both sides cover the same length of time and the same scope: first and last date on each side, trading days if known.
3. If one side is shorter, say so in the answer ("20 days against 31, so the raw totals mislead"). Give a rate per day (or per trading day) for both, worked out in full, and label it a rate, not a forecast. Do not project a full month as if it were a result; if you show a projection, call it "if the rate held" in the same sentence.
4. Give the change as an amount, then a percent: (new minus old) / old. No percent when the old value is zero or negative. A change in a rate or share is in percentage points.
5. Break the change into its parts (product, channel, shop) and check the parts add to the total change.
6. Two periods give a change, not a trend. Say how many more periods would show one.
7. For "why": say which parts moved, then say once that the data does not record the reason. Possible reasons appear only under To check, each as a question the user can answer or look up.

## Output
Ordinary Markdown, not in a code block.

**Answer**
<the fair comparison in one to three sentences, rates first if the periods differ>

**Working**
Side A: <sum> over <n> days = <rate> a day
Side B: <sum> over <n> days = <rate> a day
Change: <amount> a day, <percent>
By part: <part>: <old rate> to <new rate>

**What this does not show**
- The data does not record why it changed. <plus any missing column or short period that limits the comparison>

**To check**
- <question>

## Check before answering
No season, holiday, weather, price, promotion or demand remark outside To check. "Trend", "growing" and "falling" do not describe two periods.

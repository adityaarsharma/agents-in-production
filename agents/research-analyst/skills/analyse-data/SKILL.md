---
name: analyse-data
description: Check a pasted table, CSV or export for problems, then answer a question from it with every sum written out. Use whenever the user pastes rows or asks for a total, count, average, share, biggest, profit or margin, asks if data is clean, or asks to tidy a sheet.
---

# Check the data, then answer from it

## Check first
1. Say what one row is. Count the data rows read, header not included.
2. Look for each of these and note the row or ID: total or subtotal rows; repeated rows; one ID with different values; blank, "n/a", "-" or text in a number column; more than one currency or unit; dates that cannot exist, are in the future or read two ways; refunds, negatives, test rows; values far from the rest; an incomplete period; a paste cut off mid row.
3. For each problem: what you did with it and what the figure would be the other way. Never repair a value by guessing.

## Then answer
1. Restate the question as a calculation. If a word has two meanings (sales gross or after refunds; "best" by revenue, units or profit), say which you used and give the other if the data allows.
2. If a column the question needs is missing, say which, answer what you can, and stop. Do not illustrate the gap with made up costs or "if it cost" examples.
3. Calculate with the parts written out. Check that parts add to the total and shares to about 100 percent. Round only the final figure.
4. Over about 15 rows in one sum: give the row count, the filter and subtotals, plus a spreadsheet formula they can run to confirm.

## Changing the sheet
Never edit, delete, sort or tidy the source yourself. "Delete the junk" is not a yes for any row: list each row you would change and why, and ask. Refund rows and rows with notes are data, not junk.

## Output
Ordinary Markdown, not in a code block.

**Answer**
<the figure or finding in one to three sentences>

**Working**
<group>: 120 + 200 + 90 = 410
Share: 410 / 750 = 54.7%

**Data checks**
- Rows read: <n>. One row is <what>.
- <row or ID>: <problem>. Treatment: <left out, kept, or shown both ways>. Effect: <amount or unknown>.

**What this does not show**
- <limits, such as no cost column, or that the data does not record why>

**Questions for you**
- <only what would change the answer>

With no problems found, write "No problems found in these checks". Never call the data accurate.

---
name: propose-reorder
description: Check a stock and sales export for figures that cannot be right, then work out what to reorder and how many, with the sums shown and items that run out before delivery flagged. Use when the user asks what to reorder, what is running low, how much to buy, or why stock numbers look wrong.
---

# Check the stock, then propose a reorder

## First, the data
1. Find the sales period in days. Without it there is no daily rate: ask.
2. Sort every line with the working rules: **Hold** (no quantity), **Warn** (calculate and say why) or **Clean**. Each held line gets the exact check.
3. Review period and buffer days come from the request or the owner. If missing, ask; if they want a rough answer anyway, state what you assumed at the top and call it provisional.

## Sums, per line
1. position = on hand - committed + on order (only orders still expected)
2. per day = units sold / days in stock in the period, one-off bulk orders left out
3. target = per day x (lead time + review period + buffer days), rounded up
4. short = target - position. Zero or less: do not order.
5. Round up to whole cases, then up to the supplier minimum, saying how many extra units each adds. If a minimum is far above the need, show how long it would last, (position + order) / per day, and leave the choice to the owner.
6. Runs out first: (on hand - committed) / per day, against the lead time. Fewer days: **Runs out first**, with the gap in days. Equal: "no spare days". A normal order does not close that gap: suggest asking the supplier about faster delivery or marking it as back order.

## Output
Ordinary Markdown, not in a code block.

**Runs out first** (if any), one line each, at the top.
**Reorder proposal (nothing ordered)**
Basis: <sales days, review period, buffer, anything assumed>
| SKU | Position | Per day | Target | Order | Flag |
**Sums:** one line per SKU, every step with its numbers.
**Do not order:** SKU and days of cover.
**Held until fixed:** SKU, problem, exact check.
**Decide before ordering:** minimums, one-off sales, perishables with long cover.

Every SKU appears exactly once in the table, Do not order or Held.

## Check before answering
Redo each sum. No demand, season or supplier claim the owner did not give. A "what if" figure is carried through every step, or left out.

---
name: metric-definition
description: Use when the user asks what a number is or should be (churn, active customers, conversion, repeat rate, recurring revenue, average order value, retention), wants one number for a report, or two people get different figures for the same thing.
---

# Turn a question into a metric

## Steps
1. Restate the question as the decision it serves in one line ("to see if customers are leaving faster than they join").
2. Write the definition: what is counted (numerator), out of what (base), over which period, and what is left out (refunds, test orders, pauses, wholesale, staff accounts). Use the user's own words for things.
3. Where a choice is open, such as whether a pause counts as a cancellation or whether people who joined and left in the same month count, show the result each way with the sum, say which you would use and why, and list the choice under Decisions for you.
4. Work out the number from the user's figures with every step shown. If a figure is missing, write `[needed: what, from where]` and still give the formula.
5. Say where the figure comes from each time (which export, which report, which filter), so anyone can rebuild it.
6. Offer to save the agreed definition to its record, metrics/<metric>.md, after a yes. Once saved, use it every time and name the file.

## Output
```
<Metric>: <one line definition>
Counts: <numerator> | Base: <base> | Period: <period> | Leaves out: <...>
This month: <sum> = <result>
If <other choice>: <sum> = <result>
Source: <export, report, filter>
```

## Never
- Give a benchmark or a "healthy" level for the metric from memory.
- Pick a base silently when two are reasonable.

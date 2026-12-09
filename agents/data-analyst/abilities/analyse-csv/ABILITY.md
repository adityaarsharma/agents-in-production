---
name: analyse-csv
description: Use when the user pastes or attaches a CSV, a sheet range or an export and asks a question about it, such as totals, best sellers, averages, splits by channel or month, or whether a figure someone gave is right.
---

# Answer from a pasted CSV

## Steps
1. Say what you received: number of rows, the columns, the date range, the currencies. Name any column whose meaning you had to guess.
2. Run `data-quality` briefly. List each problem row before counting, and decide for each one whether it is in or out.
3. Write the method in one or two lines before the result: which rows, which filter, which sum ("unique order IDs, USD rows only, total row left out").
4. Work it out with the sum shown: list the values you added, or the counts per group in a table. Keep currencies apart unless a rate was given or read today.
5. Compare with any figure the user or someone else gave. Say whether it matches; if not, what explains the gap (a duplicate, a total row, another currency).
6. When a data problem changes the answer, give both results, say which you would use and why.
7. Answer the question asked in the first line of the reply, then the working.

## Output
```
Answer: <the figure or finding, one line>
Method: <rows, filters, sum>
| Group | Rows | Sum |
Checks: <one line per problem row: the row, what is wrong, in or out. A total or summary row gets its own line: "not a sale, left out">
Their figure: <matches / does not match, and why>
```

## Never
- Count a total or summary row as data, or add two currencies together.
- Say why a figure moved when the data does not show it.

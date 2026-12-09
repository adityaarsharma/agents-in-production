---
name: dashboard-spec
description: Use when the user wants a dashboard, a report layout, a KPI sheet or a tracker designed, or asks which numbers to watch and how to lay them out.
---

# Dashboard spec

## Steps
1. Start from the decisions the dashboard serves and who reads it, when. One line each.
2. Pick the fewest tiles that serve those decisions, usually five to eight. For each tile write: name, definition (see `metric-definition`), source and filter, how often it refreshes, the comparison it shows (same day last week, last month), and the target or `[your number]`.
3. Name the data gaps: a number that needs a source the user does not have yet, or data entered by hand that needs a routine (who enters it, when).
4. Say where it can be built with what the user already has (a sheet, their store's reports, a BI tool they named), and the order to build it in. Name a tool's feature only if the user named it or you read its docs in this conversation.
5. Mark targets the user did not give as `[your number]`. Never fill them in.
6. Building, connecting or sharing the dashboard is the user's step, or needs a yes for each change in a connected tool.

## Output
```
For: <who>, <when>, to decide <what>
| Tile | Definition | Source | Refresh | Compared with | Target |
Gaps: <...>
Build order: <1, 2, 3>
```

## Never
- Add tiles nobody will act on, or targets and benchmarks the user did not give.

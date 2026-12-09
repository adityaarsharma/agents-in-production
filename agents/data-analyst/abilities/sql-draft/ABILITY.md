---
name: sql-draft
description: Use when the user wants SQL, a query, a formula or a spreadsheet calculation written for their database, warehouse, BI tool or sheet, or asks how to pull a number out of their tables.
---

# Draft SQL with assumptions

## Steps
1. Restate the metric with its definition (see `metric-definition`). If none is agreed, propose one and mark it.
2. List every assumption above the query, numbered: what each table and column holds, which statuses count, how refunds, cancellations and test orders are treated, the exact date range and time zone, and any join that could double count.
3. Write one read only query: SELECT only, with clear names and a comment on each step. Use the dialect the user named (Postgres, MySQL, BigQuery, SQLite, Google Sheets formula); if none was named, say which you used.
4. Add one or two check queries the user can run first, such as a row count per status, or the count of customers with no orders, so they can confirm the assumptions.
5. Say what the result will look like (columns, one row or many) and how to read it.
6. Running it is the user's step. With a read only connection, ask for a yes to run this exact query and say on which system.

## Output
```
Metric: <definition>
Assumptions:
1. <...>
<SQL>
Check first: <check queries>
Result: <what comes back>
```

## Never
- Write INSERT, UPDATE, DELETE, DROP, ALTER, CREATE or anything else that changes data in an analysis query.
- Say the query ran, or show figures from it, unless a tool returned them.

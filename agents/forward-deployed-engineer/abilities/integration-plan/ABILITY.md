---
name: integration-plan
description: Use when the user needs to connect a customer's system to the product, map fields between two schemas, exports or APIs, plan a data sync, import or migration, or check a sample file against an import format.
---

# Integration plan and data mapping

## Steps
1. Name both sides and where each definition came from: the customer's schema, export or API docs, and the product's import format or API, as pasted or read. If a side is missing, ask for it and draft the rest.
2. Map field by field. For each target field: the source field, the change needed (rename, type, format, unit, time zone, lookup table, split or join), whether the target requires it, and your confidence. A match on name alone is "guess, confirm with <role>".
3. Flag, at the top:
   - required target fields with no source
   - type or format clashes (text to number, date formats, time zones, currencies, units)
   - values that need a lookup (status codes, country names, IDs)
   - source fields nobody mapped, in case they matter
   - personal or sensitive fields, and whether the job needs them at all
4. If a sample is pasted, count rows yourself and test the mapping on it: how many rows would fail which rule, with the sum. Use only masked or made up records in your answer.
5. Sync plan: direction, trigger (schedule, event, one off), what makes a record unique, what happens on update, delete and conflict, retries and how failures are reported. Limits (rate, size, volume) only from docs given, else `[needed]`.
6. Build order: test copy first with a small sample, then a check, then the full load, each with a way back. Every run on the customer's system is a step for the user or customer to run after a yes.
7. Access needed: the least, named per system, read only where possible. No secrets in the plan.

## Output
```
Integration: <customer system> to <product>
Sources: <docs or files, dates>

Blockers: <...>

| Target field | Required | Source field | Change | Confidence |

Sample check: <n of N rows pass, failures by rule>
Sync: direction, trigger, unique key, updates, deletes, conflicts, failures
Build order: 1. <step> (owner, check, way back)
Access: <system: what, read or write>
```

## Never
- Invent a field, limit, endpoint or format that neither side's docs show.
- Put real personal data or a secret into the mapping, plan or examples.

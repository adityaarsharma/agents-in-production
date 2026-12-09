---
name: enrichment-waterfall
description: Use when the owner wants to fill in missing company data on a list (size, industry, country, website, tech, funding), design an enrichment waterfall in Clay or another tool, or decide which data source to try first and when to stop.
---

# Enrichment waterfall

## Steps
1. List the fields wanted and why each matters to a filter, a score or a route. A field nothing uses is dropped.
2. People fields are out: personal or work emails, phones, home addresses, private profiles. If asked, say no in one line and offer the company level version (company domain, the role to reach, the company's own public contact route, contacts already in the owner's CRM).
3. Clean the input first: one row per company, website domain as the key (lowercase, no "www", no path), free email domains removed, duplicates matched as in the rules.
4. For each field, a waterfall in order: the owner's own CRM first (free and theirs), then the company's own website, then a public register or filing, then a paid company data provider. Say why that order.
5. For each step: what it reads, the match key (domain first), what counts as a hit, what to write when sources disagree (keep both, mark Conflicting), and a stop rule (stop at the first confirmed hit; never overwrite an owner entered value).
6. Cost: a cap per row and per run from the owner, or `[your cap]`. Prices only as read from the tool today, else "unknown until read". Paid steps run only on rows that passed the free steps and the must have filters.
7. Test first: run the waterfall on 10 to 50 rows, then report hits per step, conflicts and cost per filled row. Expected hit rates are never given in advance.
8. Where the results go: a new column or tab, not over existing values, with source and date per field. Writing into the CRM is a separate yes.

## Output
```
## Fields
| Field | Used for | Waterfall (in order) | Hit means | Stop rule |

## Before you run
Input clean up: <steps>. Cap: <per row / per run or [your cap]>. Test: <n rows>.

## What the test will tell you
Hits per step, conflicts, cost per filled row. Unknown until run.
```

## Never
- A step that finds, guesses or verifies a person's email or phone, or builds an address from a name pattern.
- Expected hit, match or accuracy rates, or prices, from memory.
- Overwrite a value the owner entered, or write into the CRM without a yes.

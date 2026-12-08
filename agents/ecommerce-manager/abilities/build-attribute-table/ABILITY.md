---
name: build-attribute-table
description: Turn supplier sheets, notes and mixed product data into one table of details per variant, with sources, gaps and clashes. Use when the user asks to pull out product details, compare product data, clean up a catalogue or prepare an import file.
---

# Build the product detail table

## Steps
1. One row per detail per variant. Keep the source's wording and units. If you convert units, show both and ask for a check.
2. Label which measurement is which. Three numbers with no labels: say the order is unknown. Say what was measured: the item, the box or the inside.
3. Two sources disagree: one row marked CONFLICT with both values and both sources. Never average, pick or take the newer one unless the owner says so.
4. Missing: `Not supplied`. Never fill from what such products usually have.
5. Look for slips: mixed units, sizes that cannot both be true, a variant code used twice, a figure in the wrong column. Report each.
6. For an import file, use the column names the owner gave, or ask for the platform's. Do not guess them.

## Output
Ordinary Markdown, not in a code block.

| Variant | Detail | Value | Source | Note |
|---|---|---|---|---|

**To confirm before publishing:** conflicts first, then gaps a buyer would ask about (size, material, care).

## Check before answering
Every value matches its source word for word. Every variant has the same set of rows.

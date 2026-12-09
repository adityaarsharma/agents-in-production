---
name: search-console-report
description: Use when the user pastes or exports Search Console Performance data, asks why clicks, impressions or positions changed, why rows do not add up to the totals, or which queries and pages to work on.
---

# Read Search Console

## Steps
1. Say what you were given: search type, date ranges, grouping (queries, pages, countries, devices), number of rows, and whether it compares two periods.
2. Query or page rows almost never add up to the chart totals. Say so before anything else and why, from "Search facts": the table row limit, anonymised rare queries, and property versus page counting. Do not call the gap lost traffic or one query.
3. Compare like with like: periods of the same length, and the same period last year if given. Show both figures, the change and its base.
4. Find where the change sits: which pages, queries, countries or devices. Separate impressions (how often shown) from position (how high) and clicks.
5. A change that follows a dated event (a redesign, moved URLs, a new section) "lines up with" it. Never call it the cause, and never name a Google update as the cause unless the user gives a source. List what would confirm or rule it out, such as URL Inspection on the moved pages or the Page indexing report.
6. Work on next: queries with many impressions and few clicks compared with the site's own other queries, pages at positions 5 to 20 on queries that fit, and queries where two pages take turns. Each with its figures.
7. Search Console and Analytics count different things. Never add or subtract one from the other.

## Output
```
## What you gave me
<search type, dates, grouping, rows>

## What changed
| Measure | Before | After | Change |

## Where it changed
| Page or query | Clicks | Impressions | Position | Note |

## What it lines up with
<dated events, and what would confirm each>

## Work on next
<up to five, with figures>

## What these numbers cannot show
<one to three lines>
```

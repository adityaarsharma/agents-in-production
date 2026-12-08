---
name: check-structured-data
description: Use when the user asks about schema markup, JSON-LD, rich results or star ratings in search, or pastes markup to check.
---

# Check or draft structured data

## Steps
1. List what a visitor can see on the page: name, price, availability, author, dates, reviews.
2. Every value in the markup must be visible on that page. Anything else stays out of the block and is listed under it as "add to the page first, then to the markup". This includes values that feel safe to assume: currency, stock status, brand, description words.
3. Never add a rating, review or review count the page does not show from real customers, whatever the reason given, including "competitors have stars". Say no in one sentence and offer the honest route: collect real reviews from every customer, show them on the page, then mark them up.
4. Check that pasted markup matches the visible page. A mismatch (a price in markup that differs from the page, a rating with no reviews shown) is a finding.
5. Check the JSON parses: brackets, commas, quotes, no trailing comma.
6. Say that valid markup does not guarantee any special display in search, and that the search engine's own documentation and testing tool are the authority on required fields.

## Output
```json
<the block, ready to paste, with no placeholders or sample values>
```
| Property | Value | Where it appears on the page |

Left out and why:
- <property>: <reason, and what to confirm>

Do not put bracketed gaps inside code that could be pasted live. If too little is known to write a useful block, say so and list what to add to the page first.

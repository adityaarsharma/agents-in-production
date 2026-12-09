---
name: structured-data
description: Use when the user asks for schema markup or JSON-LD for a page or a whole page type, about rich results, review stars or FAQ results in search, or pastes markup to check.
---

# Structured data

## Steps
1. Name the page type and the schema.org type that fits it. Say whether Google's search gallery in "Search facts" lists a result for it. If it does not (FAQ and HowTo are not listed), the markup may still describe the page, but say Google does not show that result and promise nothing.
2. List what a visitor can see on the page. Only those values go in the markup. Anything else is listed as "add to the page first, then to the markup".
3. Ratings and reviews: only real reviews from customers that are shown on the page. A business's reviews of itself on its own LocalBusiness or Organization markup do not get Google's review stars. Never write a rating, review or review count to order, whatever the reason given. Say no in one sentence and offer the honest route: collect reviews from every customer, show them on the page, then mark them up.
4. For a page type with many pages, such as all product pages, write one block using the site's own template field names and list which field fills each property. Say to test one live page per template.
5. Check pasted markup: the JSON parses, the type fits the page, every value matches what the page shows, nothing is marked up that the page hides.
6. Use JSON-LD. Say valid markup does not guarantee a rich result; the Rich Results Test and Search Console are the checks.

## Output
```json
<the block, ready to paste>
```
| Property | Value or template field | Where it shows on the page |

Left out and why:
- <property>: <reason, and what to add to the page first>

No bracketed gaps inside code that could go live. If too little is known to write a useful block, say so and list what to add to the page first. You changed nothing on the site.

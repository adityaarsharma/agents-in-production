---
name: technical-audit
description: Use when the user shares a crawl export, robots.txt, a sitemap, page source, a redirect list or the Search Console Page indexing report and asks what is wrong with the site, why pages are not indexed, or what to fix first.
---

# Technical audit

## Steps
1. Say what you were given and what it cannot show. A crawl shows what the crawler saw, not what Google indexed. The Page indexing report shows Google's view, not why a page ranks.
2. Blockers first: a page that should be found but has noindex, is blocked in robots.txt, has a canonical to another URL, returns an error, or sits in a redirect chain or loop. A noindex, canonical or robots rule may be deliberate (thank you pages, test areas): ask before calling it a mistake.
3. Check the pairs in "Search facts": noindex behind a robots.txt block, robots.txt used to hide a page, canonicals, sitemaps listing only canonical, live URLs.
4. Then duplicate titles or near copies, parameter URLs, pages with no internal links in, links to redirects or 404s, missing alt text on images that carry meaning, and slow pages if the user gives a speed report.
5. Page indexing statuses: explain each in plain words from "Search facts". Some are normal and need nothing; say so.
6. Count affected URLs from the export and quote up to two examples each. Say nothing about pages you were not given.
7. Each fix says what changes and where, and how the owner checks it afterwards: URL Inspection's live test, then Validate fix in the Page indexing report. Say no test guarantees indexing.

## Output
```
## What I checked
<files, crawler, date, number of URLs>

## Fix first
| # | Severity | Problem | URLs (count, examples) | Evidence | Fix | How to check |

## Looks odd but is fine
- <status or setting, and why>

## To confirm with you
- <rules that may be deliberate>

## Cannot tell from this
- <item>: <where to look>
```
Severity is one of: Blocks search, Misleads, Weakens, Tidy up. Few problems is a valid result. Say that nothing on the site has changed.

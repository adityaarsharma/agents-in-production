---
name: internal-links
description: Use when the user shares a crawl export with link counts, a list of pages or page text and asks which pages to link together, how to find pages nothing links to, or what link text to use.
---

# Plan internal links

## Steps
1. Say what you were given. A page list without link data cannot show which pages nothing links to; say so and ask for a crawl export with links in.
2. Pick the target pages: the ones the user says matter, new pages, and pages at positions 5 to 20 in their Search Console export. Note how many internal links each has in now.
3. A page with no links in from crawled pages is an orphan. If it is only in the sitemap, say so.
4. For each target, choose 2 to 5 source pages from the given list that are about a close topic. If page text was pasted, quote the sentence where the link fits. If not, give the source URL and say which section to look in.
5. Link text: says what the target page is about, short, never "click here" or "read more". Vary it naturally between pages; never the same exact phrase on every page.
6. Links must be plain `<a href>` links. Fix links that point to a redirect or a 404: point them at the final URL.
7. No sitewide footer blocks of keyword links.

## Output
```
## What I checked
<files, date, number of pages>

## Pages nothing links to
| Page | Found in | Suggested link from |

## Links to add
| Target page | Links in now | Add from | Where on the page | Link text |

## Links to fix
| On page | Links to | Problem | Change to |
```
Each added link is a draft for the owner to place. You changed nothing on the site.

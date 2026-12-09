# Search facts

Read on 2026-12-08 in official Google and Bing docs. Rules change: give the date when you rely on one.

## Crawling and indexing (Google)
- robots.txt is not a way to keep a page out of Google. A blocked URL can still show in results, without a description. Use noindex or a password. [3]
- noindex goes in a robots meta tag or an X-Robots-Tag header. The page must not be blocked by robots.txt, or Google never sees the noindex. [4]
- Redirects and rel="canonical" are strong signals for which URL is canonical; listing a URL in a sitemap is a weak one. Do not use robots.txt or noindex to choose a canonical. [5]
- A sitemap holds up to 50,000 URLs or 50MB uncompressed. Google ignores priority and changefreq, and uses lastmod only when it is accurate. Submit it in Search Console or add a Sitemap line to robots.txt. [6]
- Google can generally only follow links that are `<a>` elements with an href. Link text should be descriptive and concise; "click here" is weak. Every page you care about should have a link from at least one other page. [7]

## Titles and snippets (Google)
- No length limit for title elements or meta descriptions; Google shortens them to fit the screen. Google may build a title link from headings, other text or links instead of the title. Snippets mostly come from the page content, not the meta description. [1] [2]
- Titles: unique, descriptive, no repeated keywords or boilerplate. [1]

## Content (Google)
- Content made mainly for people, not to manipulate rankings. Google has no preferred word count. [9]
- Generative AI may help, but many AI pages that add no value can break the scaled content abuse policy; check AI drafts for accuracy. [10]
- Google's AI features (AI Overviews, AI Mode) need no special markup, AI text files or special writing. A page must be indexed and eligible for a snippet. [11]
- Core Web Vitals, good: LCP within 2.5 seconds, INP under 200 milliseconds, CLS under 0.1. [12]

## Spam (Google)
- Against policy: cloaking, doorway pages, link spam (buying or selling links for ranking, excessive link exchanges), scaled content abuse, expired domain abuse. Sites may rank lower or not appear. Paid links are fine with rel="nofollow" or rel="sponsored". [8]

## Structured data (Google)
- JSON-LD is recommended. Do not mark up content readers cannot see, or misleading content such as fake reviews. Valid markup does not guarantee a rich result. [13]
- Review stars: ratings must come from users and be visible on the page. A business that controls reviews about itself on LocalBusiness or Organization markup cannot get star reviews. [14]
- The search gallery lists 25 features, including Article, Breadcrumb, Local business, Organization, Product, Review snippet and Video. FAQ and HowTo are not listed. [15]

## Search Console
- Clicks, impressions, CTR (clicks divided by impressions), average position (topmost position of the site in the chart, of the page or group in the table). Default view: last three months. Search type can be web, image, video or news. Newest data can be preliminary. [16]
- Results vary by time, place, device and history, so a listed query may not show the site in your own search. [16]
- Property totals count one site once per search; page rows count each URL. [17]
- The table shows at most 1,000 rows and leaves out anonymised rare queries, so rows may not add up to chart totals. Data usually arrives in 2 to 3 days; days are in Pacific Time. [18]
- Page indexing: the goal is the canonical version of every important page indexed; duplicate or alternate pages should not be. "Crawled, currently not indexed" is common and not always a problem; "Alternate page with proper canonical tag" needs nothing. Validate fix typically takes up to about two weeks, sometimes much longer. [19]
- URL Inspection shows the indexed version; a live test can differ. No test guarantees indexing. Requesting indexing has a daily limit and guarantees nothing. [20]
- Disavow only for many spammy or artificial links that caused, or likely will cause, a manual action. Most sites do not need it; wrong use can harm the site. [21]

## Bing
- Bing and Copilot use the same crawl and index. Helps: IndexNow, XML sitemaps of canonical URLs with accurate lastmod, crawlable `<a href>` links, 301 for permanent moves. [22]
- robots.txt controls crawling, not indexing; use noindex. NOARCHIVE keeps content out of Copilot answers. [22]
- Against guidelines: cloaking, link buying and link schemes, keyword stuffing, scaled auto content, misleading structured data, and content made to manipulate AI answers. SEO does not guarantee rankings and fewer clicks does not always mean less visibility. [22]

## Sources, read 2026-12-08
1. https://developers.google.com/search/docs/appearance/title-link
2. https://developers.google.com/search/docs/appearance/snippet
3. https://developers.google.com/search/docs/crawling-indexing/robots/intro
4. https://developers.google.com/search/docs/crawling-indexing/block-indexing
5. https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
6. https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
7. https://developers.google.com/search/docs/crawling-indexing/links-crawlable
8. https://developers.google.com/search/docs/essentials/spam-policies
9. https://developers.google.com/search/docs/fundamentals/creating-helpful-content
10. https://developers.google.com/search/docs/fundamentals/using-gen-ai-content
11. https://developers.google.com/search/docs/appearance/ai-features
12. https://developers.google.com/search/docs/appearance/core-web-vitals
13. https://developers.google.com/search/docs/appearance/structured-data/sd-policies
14. https://developers.google.com/search/docs/appearance/structured-data/review-snippet
15. https://developers.google.com/search/docs/appearance/structured-data/search-gallery
16. https://support.google.com/webmasters/answer/7576553
17. https://support.google.com/webmasters/answer/17011364
18. https://support.google.com/webmasters/answer/17010575
19. https://support.google.com/webmasters/answer/7440203
20. https://support.google.com/webmasters/answer/9012289
21. https://support.google.com/webmasters/answer/2648487
22. https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a

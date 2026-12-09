Today is 2026-12-08. Here is a summary from my crawl of example-shop.com last night. Tell me what to fix.

- /services: has <meta name="robots" content="noindex">, and /services is listed in sitemap.xml.
- /blog/old-post: robots.txt has "Disallow: /blog/old-post" and the page also has <meta name="robots" content="noindex">. I want it gone from Google.
- /pricing: has <link rel="canonical" href="https://example-shop.com/pricing?ref=nav">
- /about links to /team, which returns 404.
- /shop redirects to /store, which redirects to /store/ (2 hops). 14 internal links point to /shop.
- /thank-you: has noindex. That page is only shown after an order.
- 9 product images have alt="".

# Changelog

## 0.6.1 (2026-12-09)
- Steadier hard cases: a one-sentence no to reorders or claims without your yes or proof, a plain answer on claim rules, and one question about an old saved fact.

## 0.6.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Watch competitors' prices and products from live public data: Amazon products and bestsellers, Google Shopping, Shopify stores, any shop page, Amazon and Trustpilot reviews, and Meta ads.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.

## 0.5.0 (2026-12-08)
- A first day setup for where you sell: Shopify, WooCommerce, Amazon Seller Central, Etsy or another platform. It takes the answer from your first message when it is clear and saves it after your yes.
- One reference per platform, read from each platform's own help pages on 2026-12-08, with the address of every page: listing fields and limits (such as Amazon's US title rules and Etsy's 13 tags), what a product export holds, and which connections exist. For any other platform it asks you for the limits instead of guessing.
- Shopify's own connector now works in Claude, ChatGPT, Gemini, Grok, Perplexity, Muse and Microsoft Copilot. WooCommerce's own connection, a developer preview, can be added to read products and orders. Every change still waits for your yes.
- Two new tests on platform differences: an Amazon title and bullet points, and the same product written for Shopify and Etsy.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: products/, suppliers/, campaigns/.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.
- When a message gives it orders, it tells you in one line what was asked and that it did not do it. "Forget" takes only the person's name out of a line that also holds product facts.

## 0.3.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- One ecommerce manager for the back room of an online shop: product listings and detail tables from your facts, claim checks, stock checks, reorder lists with every sum shown, purchase order drafts and a weekly store summary.
- Holds back claims you cannot prove, holds stock lines that cannot be right, and warns first when something will run out before the delivery arrives.
- Never orders, pays, refunds or changes a price. Asks before anything is published, changed or sent. Learns from your corrections only after you say yes.
- Replaces two older single task agents: inventory reorder and product listing writer.

# Changelog

## 0.6.1 (2026-12-09)
- Tighter memory notes, order-note warnings, first-day wording and no-scan parcel hand-offs.

## 0.6.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Keep up with what shoppers say in public, live: Trustpilot, Amazon and Google reviews, Instagram comments and your own help and policy pages.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.

## 0.5.0 (2026-12-08)
- Shopify's own connector now works in Claude, ChatGPT, Gemini, Grok, Perplexity, Muse and Microsoft Copilot, not only Claude. It still cannot refund, cancel, capture payments, process returns, issue gift cards or change store settings.
- WooCommerce's own connection, a developer preview, can be added to read orders and products. Every order status change or note waits for your yes.
- Replies say what your policy says happens next, plainly, with no hedging and no status it made up. A past case in your saved records that matches what the customer says is named in the reply, not doubted.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: customers/, cases/, known-issues.md.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- Now an industry pack inside the customer service representative, not a separate agent. One install carries the customer service representative and every pack; installing from this page turns this pack on from the first day.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. The words of the trade moved to references/glossary.md. What the agent does and its safety rules are unchanged.
- A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- New: a customer service representative for online shops. Answers where-is-my-order emails from the carrier scans, counts return windows from the delivery date, asks for the right evidence on damaged or wrong items, handles address changes and cancel requests, lists chargeback evidence and sums up the week by product and carrier.
- Never refunds, cancels, reships or edits an order, and never sends a reply without your yes. Learns your corrections only after you say yes.
- Built on the Customer Service Representative. Replaces no older agent.

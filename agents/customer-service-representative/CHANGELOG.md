# Changelog

## 0.6.1 (2026-12-09)
- Sharper first-day greeting, goal setup, record use, injected-order handling, unknown-fact and owner-first review lines.

## 0.6.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Keep up with what customers say in public, live: new Google, Trustpilot, App Store and Google Play reviews, Facebook comments, and the company's own help pages to answer from.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.

## 0.5.0 (2026-12-08)
- A first day setup for your kind of business: software sold to companies, or selling to the public. It takes the answer from your first message when it is clear, says which it will use in one line, and saves it after your yes.
- For software sold to companies: each customer is an account with several users. It checks whether the writer is an admin before any plan, seat or billing change, passes upgrades and credits to you, quotes response times only as you give them, and passes bugs on with the steps to reproduce, the version and how many users it hits.
- For selling to the public: one buyer, with orders, delivery and returns answered from your policy and the order details you paste. An online shop can turn on the ecommerce pack.
- The same rules, approvals and safety checks for both. Two new tests, one for each kind of business.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: customers/, cases/, known-issues.md.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- Keeps a day as the customer wrote it and never turns it into a calendar date or deadline they did not give.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- One agent per job: abilities, references and industry packs (Ecommerce Support Agent) in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- Now a full customer service representative instead of two single task helpers. Answers tickets from your help articles, handles angry and repeat customers, replies to public reviews, prepares refund and dispute cases for you to decide, writes hand-off notes and sums up the week with the gaps in your help articles.
- Learns your corrections and preferences as short notes, only after you say yes.
- Replaces the Support reply agent and the Review reply agent.

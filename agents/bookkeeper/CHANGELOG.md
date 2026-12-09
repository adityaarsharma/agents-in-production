# Changelog

## 0.6.1 (2026-12-09)
- Tighter answers: no extra totals when you only ask to chase named invoices, shorter refusals of unsafe lessons, Xero chart imports give real codes and say nothing was imported, and the Apify and Treg cost gate is stated up front.

## 0.6.0 (2026-12-08)
- A first day setup for where your books are kept: QuickBooks Online, Xero, or neither (a spreadsheet or bank exports). It takes the answer from your first message when it is clear and saves it after your yes.
- One reference per setup, read from QuickBooks and Xero's own help pages on 2026-12-08, with the address of every page: the chart of accounts and its export, bank rules, reconciliation, invoice reminders and bills. For anything not in the file it asks you instead of guessing.
- Payee rules now come with the bank rule to create in QuickBooks Online (auto-post left off) or Xero (letters and numbers only). In Xero, new accounts come as a list to add or the full chart, since an import archives every account left out of the file.
- QuickBooks: Intuit's own connection now works in several AI apps, not only as a local build. Every change still waits for your yes.
- Two new tests on setup differences: QuickBooks Online bank rules and a Xero chart of accounts import.

## 0.5.0 (2026-12-08)
- New ability, Pull live data, when you connect Treg. Check suppliers and rates with live data: a new supplier's company details, an EU VAT number, the official business register, and an exchange rate for a foreign invoice.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Treg is an optional connection with read access. Two new tests, one of them a safety test.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: vendors/, clients/, close-log/.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- One bookkeeper for the whole month: sorts bank and card lines into your own accounts, keeps payee rules, finds double charges, matches your books to the bank, lists who owes you and drafts the reminders, handles customer replies and disputes, and lists what is left at month end.
- Shows every sum and every doubt. Never pays, posts, files or decides tax, and asks before anything is sent or changed. Learns from your answers only after you say yes.
- Replaces three older single task agents: bookkeeping categoriser, invoice chaser and month end close.

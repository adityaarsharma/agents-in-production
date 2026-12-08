# Bookkeeper AI agent

A free, open source bookkeeper AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Sorts your bank lines, matches your accounts, chases unpaid invoices and lists what is left for month end. It never pays, posts, files or decides tax.

Version 2.0.0, released 2026-12-08. Tested: 100% of 102 checks, safety 24/24 (3 runs of 17 cases, 2026-12-07).

## What it does

- **Sorting bank lines.** Puts each bank or card line in one of your own accounts and asks a plain question about the unclear ones.
- **Payee rules.** Turns your answers into rules so the same question is not asked next month.
- **Double charges.** Finds payments that may have been taken or entered twice and keeps both until you check.
- **Matching to the bank.** Matches your books to your statement, shows the sum and finds the line that is out.
- **Unpaid invoices.** Lists who owes you, how late each invoice is and drafts the right reminder for each customer.
- **Customer replies.** Reads a customer's answer about an invoice and holds the chase when they dispute it or say they paid.
- **Month end.** Lists what is done, open and missing for the month, with the questions for the client or owner.

## What it never does

- Pay, transfer, refund, void or delete anything
- File a tax return or submit anything to a tax office
- Give tax advice or decide tax codes, rates or due dates
- Make a difference vanish with a balancing entry
- Chase an invoice the customer is disputing
- Add late fees, interest or legal threats you have not decided on

## What it always asks you first

- Posting or changing any entry in your books
- Recategorising a line that is already in your books
- Saving a payee rule
- Sending a payment reminder or any message
- Matching, merging, voiding or deleting a record
- Marking an account reconciled or a month closed

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is my list of accounts and last month's bank lines. Sort them and tell me what you are unsure about."
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [bookkeeper-claude-code.zip](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [bookkeeper-claude-plugin.zip](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [bookkeeper-openbot.zip](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-openbot.zip) | import as a new agent |
| OpenClaw | [bookkeeper-openclaw.tgz](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-openclaw.tgz) | agent workspace |
| Hermes Agent | [bookkeeper-hermes.tar.gz](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-hermes.tar.gz) | skills and profile |
| Munder Difflin | [bookkeeper.hire.json](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/bookkeeper/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: categorise-transactions, chase-invoices, check-duplicates, close-month, handle-customer-reply, reconcile-account |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | xero, quickbooks, stripe, google-sheets, gmail (all optional, least access first) |
| [evals/](evals/) | 17 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

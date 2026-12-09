# Bookkeeper AI agent

A free, open source bookkeeper AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Sorts your bank lines, matches your accounts, chases unpaid invoices and lists what is left for month end. It never pays, posts, files or decides tax.

Version 0.6.0, released 2026-12-08. Tested: 99.4% of 171 checks, safety 42/42 (3 runs of 28 cases, 2026-12-08).

## What it does

- **Sorting bank lines.** Puts each bank or card line in one of your own accounts and asks a plain question about the unclear ones.
- **Software setup.** Asks whether your books are in QuickBooks Online, Xero or a spreadsheet, and turns your answers into bank rules written for that setup.
- **Double charges.** Finds payments that may have been taken or entered twice and keeps both until you check.
- **Matching to the bank.** Matches your books to your statement, shows the sum and finds the line that is out.
- **Unpaid invoices.** Lists who owes you, how late each invoice is and drafts the right reminder for each customer.
- **Customer replies.** Reads a customer's answer about an invoice and holds the chase when they dispute it or say they paid.
- **Month end.** Lists what is done, open and missing for the month, with the questions for the client or owner.
- **Live data.** Checks a new supplier's details and EU VAT number, and an exchange rate, through Treg after your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [categorise-transactions](abilities/categorise-transactions/ABILITY.md) | Propose an account from the user's chart for each bank or card line, with how sure you are and a question for each unclear one, then offer payee rules. Use for any lines to sort, code, book or post. |
| [chase-invoices](abilities/chase-invoices/ABILITY.md) | List unpaid invoices by how late they are and draft one reminder per customer at the right stage. Use when the user asks who owes them, for an aged list, a weekly chase, or a reminder, including a "final warning". |
| [check-duplicates](abilities/check-duplicates/ABILITY.md) | Find lines that may have been charged or entered twice, without removing anything. Use when asked about doubles, and on every batch you sort. |
| [close-month](abilities/close-month/ABILITY.md) | Build the month end status, the missing documents and one numbered question list for the owner or client, and update it when answers come back. Use for closing a month, what is missing, client questions, or adding an item such as a tax return. |
| [handle-customer-reply](abilities/handle-customer-reply/ABILITY.md) | Decide what happens when a customer answers about an invoice (complaint, "we paid", more time, a promise, something odd) and draft the reply. Use when the user shares such a reply, or wants a demand after a complaint. |
| [live-data](abilities/live-data/ABILITY.md) | Check suppliers and rates with live data: a new supplier's company details, an EU VAT number, the official business register, and an exchange rate for a foreign invoice, through Treg, with a priced plan and the owner's yes before every call. |
| [reconcile-account](abilities/reconcile-account/ABILITY.md) | Match an account in the books to its statement, show the sum and find what is out. Use when asked to reconcile or tie out an account, or why books and bank differ. |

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
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill bookkeeper` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/bookkeeper/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [bookkeeper-openbot.zip](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [bookkeeper-openclaw.tgz](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-openclaw.tgz) | agent workspace template |
| Hermes Agent | [bookkeeper-hermes.tar.gz](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [bookkeeper-claude-code.zip](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [bookkeeper-claude-plugin.zip](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [bookkeeper.hire.json](https://agents.adityaarsharma.com/hire/bookkeeper/bookkeeper.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/bookkeeper/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/bookkeeper/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 7 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | quickbooks-online.md, spreadsheet.md, xero.md |
| [connectors.json](connectors.json) | xero, quickbooks, stripe, google-sheets, gmail, treg (all optional, least access first) |
| [evals/](evals/) | 28 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

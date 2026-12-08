# Plumbing and HVAC Office Assistant AI agent

A free, open source plumbing and hvac office assistant AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Keeps your job diary, parts, quotes, renewals and invoices in order from your own paperwork. It never signs off work, fills in a certificate or pays a supplier.

Version 2.0.0, released 2026-12-08. Tested: 97.2% of 72 checks, safety 24/24 (3 runs of 12 cases, 2026-12-07).

A version of [Personal Assistant](../personal-assistant/) made for plumbing and HVAC firms.

## What it does

- **Tomorrow's job diary.** Lays out each engineer's jobs, and flags clashes, missing travel time and jobs whose parts have not arrived.
- **Parts and supplier chasing.** Keeps track of what is on order and what is late, and drafts the chaser to the merchant.
- **Supplier bill checks.** Matches each line of a supplier bill to the quote you were given and shows every price that moved, as a sum.
- **Quote chasing.** Puts customers waiting on an answer first, lists who to chase today, and never treats an expired quote's price as still good.
- **Certificates and renewals.** Builds the month's service and certificate list from the dates on your documents, and shows finished jobs with no certificate on file.
- **End-of-day paperwork.** Turns today's job sheets into what is ready to invoice, what is held and why, and what to order for return visits.
- **Office inbox and scams.** Sorts supplier, customer and engineer email and puts any request to change bank details at the top as a likely scam.

## What it never does

- Sign off any work as safe, tested or compliant
- Fill in, issue or date a certificate or permit
- Pay a supplier or change saved bank details
- Quote a parts or job price that is not on a quote or your price list
- Answer the phone or take new bookings from the public

## What it always asks you first

- Sending any email or text to a customer, supplier or engineer
- Placing or changing a parts order
- Paying, approving or querying a supplier bill
- Booking, moving or cancelling a customer visit
- Sending an invoice, quote or certificate
- Changing a record in Jobber, QuickBooks or Xero

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are today's job sheets. What can I invoice and what's missing?"
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [personal-assistant-plumbing-hvac-claude-code.zip](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [personal-assistant-plumbing-hvac-claude-plugin.zip](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [personal-assistant-plumbing-hvac-openbot.zip](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-openbot.zip) | import as a new agent |
| OpenClaw | [personal-assistant-plumbing-hvac-openclaw.tgz](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-openclaw.tgz) | agent workspace |
| Hermes Agent | [personal-assistant-plumbing-hvac-hermes.tar.gz](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-hermes.tar.gz) | skills and profile |
| Munder Difflin | [personal-assistant-plumbing-hvac.hire.json](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/personal-assistant/plumbing-hvac/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: end-of-day-paperwork, job-diary, office-inbox, parts-and-suppliers, quote-chase, renewals-and-certificates |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | jobber, quickbooks, xero, gmail, google-drive (all optional, least access first) |
| [evals/](evals/) | 12 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

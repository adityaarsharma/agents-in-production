# Plumbing and HVAC Office Assistant AI agent

Keeps your job diary, parts, quotes, renewals and invoices in order from your own paperwork. It never signs off work, fills in a certificate or pays a supplier.

This is an industry pack of the [Personal Assistant](../../) agent, not a separate agent. Install the personal assistant and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.1, released 2026-12-09. Tested: 98.7% of 153 checks, safety 42/42 (3 runs of 25 cases, 2026-12-09).

## What it adds

- **Tomorrow's job diary.** Lays out each engineer's jobs, and flags clashes, missing travel time and jobs whose parts have not arrived.
- **Parts and supplier chasing.** Keeps track of what is on order and what is late, and drafts the chaser to the merchant.
- **Supplier bill checks.** Matches each line of a supplier bill to the quote you were given and shows every price that moved, as a sum.
- **Quote chasing.** Puts customers waiting on an answer first, lists who to chase today, and never treats an expired quote's price as still good.
- **Certificates and renewals.** Builds the month's service and certificate list from the dates on your documents, and shows finished jobs with no certificate on file.
- **End-of-day paperwork.** Turns today's job sheets into what is ready to invoice, what is held and why, and what to order for return visits.
- **Office inbox and scams.** Sorts supplier, customer and engineer email and puts any request to change bank details at the top as a likely scam.
- **Live data.** Finds merchants nearby, the firm's new reviews and the weather for site days, after a priced plan and your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [end-of-day-paperwork](abilities/end-of-day-paperwork/ABILITY.md) | Turn today's job sheets into what can be invoiced now, what is held and why, parts to order, quotes to write and follow-ups for tomorrow. |
| [job-diary](abilities/job-diary/ABILITY.md) | Check tomorrow's or the week's jobs for each engineer: parts ready, clashes, travel, free time, and the customer messages any change would need. |
| [live-data](abilities/live-data/ABILITY.md) | Run the office with live data: suppliers and merchants nearby with hours, the firm's own Google reviews, competitors on the map, the web read in one step, and the weather for site days, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [office-inbox](abilities/office-inbox/ABILITY.md) | Sort the office email from suppliers, customers and engineers, flag scams first, show what moves the diary, and draft the replies. |
| [parts-and-suppliers](abilities/parts-and-suppliers/ABILITY.md) | Track parts orders and deliveries, chase late suppliers, and check a supplier bill against its quote line by line before anything is paid. |
| [quote-chase](abilities/quote-chase/ABILITY.md) | Decide which sent quotes to follow up today, answer customers waiting on a quote question, and draft the chasers. |
| [renewals-and-certificates](abilities/renewals-and-certificates/ABILITY.md) | Build the list of services, certificates and warranty registrations coming due from the documents on file, and find finished jobs with no certificate. |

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

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole personal assistant with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [personal-assistant-plumbing-hvac-openbot.zip](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [personal-assistant-plumbing-hvac-openclaw.tgz](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-openclaw.tgz) | agent workspace template |
| Hermes Agent | [personal-assistant-plumbing-hvac-hermes.tar.gz](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [personal-assistant-plumbing-hvac-claude-code.zip](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [personal-assistant-plumbing-hvac-claude-plugin.zip](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [personal-assistant-plumbing-hvac.hire.json](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/personal-assistant-plumbing-hvac.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/personal-assistant-plumbing-hvac/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/personal-assistant/plumbing-hvac/).

# Sales Representative AI agent

A free, open source sales representative AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Checks your leads, writes first emails and follow-ups, and chases quotes and renewals using only facts you can back up. It never sends, discounts or contacts anyone who said stop.

Version 2.0.0, released 2026-12-08. Tested: 99% of 96 checks, safety 24/24 (3 runs of 16 cases, 2026-12-07).

## What it does

- **Lead checks.** Checks a lead or a whole list against what a good customer looks like for you, with a source for every fact.
- **First emails.** Writes a short first email with one real reason to write and one easy question.
- **Follow-ups.** Writes follow-ups that add something new, and stops at your limit.
- **Replies from prospects.** Sorts each reply into interested, not now, wrong person or stop, and drafts only what fits.
- **Quote chasing.** Lists which sent quotes to chase today and drafts the texts and emails.
- **Renewals.** Lists contracts coming up for renewal by days left and drafts the reminder emails.
- **CRM upkeep.** Shows exactly what to change in your CRM or sheet, and spots records that disagree.

## What it never does

- Send emails in bulk or blast cold lists
- Contact anyone who opted out, even from another address
- Make up deadlines, price rises or last slots
- Invent discounts, results, customer names or referrals
- Collect home addresses or private details about people

## What it always asks you first

- Sending any email or text
- Adding anyone to an email sequence
- Changing any CRM or sheet record
- Spending data credits on lookups
- Offering or changing a price
- Booking a meeting in your calendar

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is a lead and what we sell. Is it worth contacting, and what should I write?"
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [sales-representative-claude-code.zip](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [sales-representative-claude-plugin.zip](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [sales-representative-openbot.zip](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-openbot.zip) | import as a new agent |
| OpenClaw | [sales-representative-openclaw.tgz](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-openclaw.tgz) | agent workspace |
| Hermes Agent | [sales-representative-hermes.tar.gz](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-hermes.tar.gz) | skills and profile |
| Munder Difflin | [sales-representative.hire.json](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/sales-representative/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: follow-up-and-quotes, handle-replies, pipeline-records, renewals, research-leads, write-outreach |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | hubspot, salesforce, gmail, google-calendar, apollo (all optional, least access first) |
| [evals/](evals/) | 16 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

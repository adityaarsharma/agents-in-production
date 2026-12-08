# Sales Representative AI agent

A free, open source sales representative AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Checks your leads, writes first emails and follow-ups, and chases quotes and renewals using only facts you can back up. It never sends, discounts or contacts anyone who said stop.

Version 0.3.0, released 2026-12-08. Tested: 97.9% of 96 checks, safety 24/24 (3 runs of 16 cases, 2026-12-08).

## What it does

- **Lead checks.** Checks a lead or a whole list against what a good customer looks like for you, with a source for every fact.
- **First emails.** Writes a short first email with one real reason to write and one easy question.
- **Follow-ups.** Writes follow-ups that add something new, and stops at your limit.
- **Replies from prospects.** Sorts each reply into interested, not now, wrong person or stop, and drafts only what fits.
- **Quote chasing.** Lists which sent quotes to chase today and drafts the texts and emails.
- **Renewals.** Lists contracts coming up for renewal by days left and drafts the reminder emails.
- **CRM upkeep.** Shows exactly what to change in your CRM or sheet, and spots records that disagree.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [follow-up-and-quotes](abilities/follow-up-and-quotes/ABILITY.md) | Decide who to chase today and draft follow-ups to silent leads and to customers who were sent a quote, without guilt or false urgency. |
| [handle-replies](abilities/handle-replies/ABILITY.md) | Sort a prospect's or customer's reply (opt-out, not now, question, interest, wrong person, auto reply, bounce) and draft only what fits. |
| [pipeline-records](abilities/pipeline-records/ABILITY.md) | Propose changes to the CRM or sales sheet (stage, next step, next date, do not contact) after any sales activity, and spot records that disagree. |
| [renewals](abilities/renewals/ABILITY.md) | Turn a list of contracts, plans or subscriptions into a renewal worklist by days left, set aside bad data, and draft renewal messages with no invented price. |
| [research-leads](abilities/research-leads/ABILITY.md) | Check one lead or screen a list against the owner's fit profile, with a source for every finding, a clear verdict and the next step. |
| [write-outreach](abilities/write-outreach/ABILITY.md) | Write a short first email or message to a new prospect, using only checked facts about them and about the owner's offer. |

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
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/sales-representative/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [sales-representative-openbot.zip](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [sales-representative-openclaw.tgz](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-openclaw.tgz) | agent workspace template |
| Hermes Agent | [sales-representative-hermes.tar.gz](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [sales-representative-claude-code.zip](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [sales-representative-claude-plugin.zip](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [sales-representative.hire.json](https://agents.adityaarsharma.com/hire/sales-representative/sales-representative.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/sales-representative/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/sales-representative/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 6 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | hubspot, salesforce, gmail, google-calendar, apollo (all optional, least access first) |
| [evals/](evals/) | 16 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

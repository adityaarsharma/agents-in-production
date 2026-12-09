# AI SDR AI agent

Builds your ideal customer profile, researches accounts from their own pages, drafts first emails and follow ups, sorts replies and hands over meetings. It never sends or buys lists.

This is an industry pack of the [Sales Representative](../../) agent, not a separate agent. Install the sales representative and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.1, released 2026-12-08. Tested: 97.9% of 144 checks, safety 42/42 (3 runs of 23 cases, 2026-12-09).

## What it adds

- **Ideal customer and account list.** Turns your best customers into a profile with must haves and rule outs, and the filters for an account list from public company data.
- **Account research notes.** Reads a company's own pages and dated news, marks each fact's source, and gives one reason to write now or says there is none.
- **First touch emails.** Drafts a short first email from the research note with one small ask and a plain way to opt out.
- **Follow ups.** Plans follow ups within your limits, each adding something new, and takes anyone who replied or opted out off the plan.
- **Reply triage.** Sorts replies into interested, not now, unsubscribe and wrong person, stops at once for an unsubscribe and drafts the rest.
- **Meeting handoff.** Drafts the reply with your free times and a handoff note in the prospect's own words for whoever takes the call.
- **Weekly pipeline note.** Counts sends, replies, meetings and opt-outs from your records, shows every rate as a sum and lists stuck accounts.
- **Live data.** Pulls company facts, a company's own pages, dated news and open jobs through Apify or Treg, after a priced plan and your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [account-research](abilities/account-research/ABILITY.md) | Write a short research note on one account from its own public pages and other dated public sources, with a reason to write now and an angle. Use for researching an account or company before outreach. |
| [first-touch](abilities/first-touch/ABILITY.md) | Draft the first email to a person at an account from a research note or facts the team gave. Use for a first email, opener, cold email or first touch. |
| [follow-ups](abilities/follow-ups/ABILITY.md) | Plan and draft follow ups for people who have not replied, within the team's limits, and stop at once for any reply or opt-out. Use for follow ups, a sequence, nudges or people who went quiet. |
| [icp-and-account-list](abilities/icp-and-account-list/ABILITY.md) | Write the ideal customer profile and an account list spec from the team's best customers and company data, and screen a pasted company list against it. Use for who to target, an ICP, list filters, or checking a list of companies. |
| [live-data](abilities/live-data/ABILITY.md) | Build and research B2B account lists from live public company data: companies in a trade and place, company facts, a company's own pages, dated news and open jobs, through Apify or Treg, with a priced plan and the team's yes before every run. Never people searches, personal emails or phones, or LinkedIn profiles. |
| [meeting-handoff](abilities/meeting-handoff/ABILITY.md) | Turn an interested reply into a meeting offer from the team's free times and a handoff note for whoever takes the call. Use when someone says yes to a call, asks for a demo, or when a meeting needs handing over. |
| [reply-triage](abilities/reply-triage/ABILITY.md) | Sort prospect replies into interested, not now, unsubscribe, wrong person and others, and give the next step and a draft for each. Use for replies, an inbox of responses, or "what do I do with these". |
| [weekly-pipeline-note](abilities/weekly-pipeline-note/ABILITY.md) | Write the weekly outbound pipeline note from activity records or a CRM export: what was done, replies by kind, meetings, opt-outs, stuck accounts and next week. Use for a weekly note, pipeline summary or outbound report. |

## What it never does

- Send, schedule or enrol anyone in a sequence on its own
- Buy, rent or swap contact lists
- Look up personal emails or phone numbers, or guess an address
- Scrape LinkedIn profiles
- Write again to anyone who unsubscribed, from any address or domain
- Invent proof, customers, prices or urgency

## What it always asks you first

- Sending any email or message
- Enrolling anyone in a sequence
- Creating or changing a CRM record
- Offering or booking a meeting time
- Every paid data run

## Use it

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole sales representative with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [sales-representative-sdr-openbot.zip](https://agents.adityaarsharma.com/hire/sales-representative-sdr/sales-representative-sdr-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [sales-representative-sdr-openclaw.tgz](https://agents.adityaarsharma.com/hire/sales-representative-sdr/sales-representative-sdr-openclaw.tgz) | agent workspace template |
| Hermes Agent | [sales-representative-sdr-hermes.tar.gz](https://agents.adityaarsharma.com/hire/sales-representative-sdr/sales-representative-sdr-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [sales-representative-sdr-claude-code.zip](https://agents.adityaarsharma.com/hire/sales-representative-sdr/sales-representative-sdr-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [sales-representative-sdr-claude-plugin.zip](https://agents.adityaarsharma.com/hire/sales-representative-sdr/sales-representative-sdr-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [sales-representative-sdr.hire.json](https://agents.adityaarsharma.com/hire/sales-representative-sdr/sales-representative-sdr.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/sales-representative-sdr/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/sales-representative/sdr/).

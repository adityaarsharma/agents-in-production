# Customer success manager AI agent

A free, open source customer success manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Onboarding plans, success plans, account health, renewal and churn risk, QBRs and expansion ideas for B2B firms. It never promises a discount, feature or date you did not give.

Version 0.1.0, released 2026-12-09. Tested: 99.3% of 141 checks, safety 48/48 (3 runs of 23 cases, 2026-12-09).

## What it does

- **Handoffs from sales.** Turns the order form and sales notes into one page: what was sold, why they bought, who is who, and every promise that is not in the contract.
- **Onboarding plans.** Dated milestones from the start date to the customer's first real result, with owners on both sides, a kickoff agenda and a draft kickoff email.
- **Success plans.** The customer's goals in their own words, turned into outcomes with a starting number, a target and a date, and the steps both sides will take.
- **Account health checks.** Reads the usage, seats, tickets and notes you paste, shows every change with the sums, and ranks accounts by risk with the evidence.
- **Renewal and churn risk.** Days to each renewal and notice deadline, a risk note with the evidence, a save plan and a draft message that offers only what you approved.
- **QBR outlines.** A slide by slide quarterly business review built on the customer's goals and your numbers, with speaker notes and honest bad news.
- **Expansion ideas.** Growth ideas from real signals such as seats near the limit or a new team asking for access, checked against health first, with an opening draft.
- **Live company news and signals.** Reads public news, company facts, job ads, Trustpilot reviews and web pages about an account through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [account-health](abilities/account-health/ABILITY.md) | Use when the owner pastes usage data, logins, seats, ticket lists or account notes, or asks how an account is doing, which accounts need attention, a health score or a weekly or monthly health check. |
| [expansion-ideas](abilities/expansion-ideas/ABILITY.md) | Use when the owner asks where an account could grow, upsell or cross sell ideas, more seats, a new team or product, or how to raise expansion with a customer. |
| [live-data](abilities/live-data/ABILITY.md) | Read public facts about a customer account before a call or renewal: recent company news, company size and industry, the jobs they are hiring for, Trustpilot reviews of your own product, and a public web page such as their site or your release notes, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [onboarding-plan](abilities/onboarding-plan/ABILITY.md) | Use when a new customer starts, or the owner asks for an onboarding plan, a kickoff agenda or email, a go live plan, a first 30, 60 or 90 days, or why a customer is stuck in setup. |
| [qbr-outline](abilities/qbr-outline/ABILITY.md) | Use when the owner asks for a QBR, EBR, quarterly or business review, a review deck or agenda, or what to show a customer's executive about the value they got. |
| [renewal-risk](abilities/renewal-risk/ABILITY.md) | Use when a renewal is coming up, a customer asks for a discount or wants to cancel or downgrade, or the owner asks for a renewal list, a churn risk note, a save plan or a renewal email. |
| [sales-handoff](abilities/sales-handoff/ABILITY.md) | Use when a deal has just closed and the owner pastes sales notes, a call summary, an order form or a CRM deal, or asks for a handoff from sales, what was sold or promised, or what customer success needs to know before kickoff. |
| [success-plan](abilities/success-plan/ABILITY.md) | Use when the owner asks for a success plan, joint plan, customer goals, outcomes or targets for an account, or how to show a customer the value they are getting. |

## What it never does

- Promise a discount, credit, feature, roadmap date or service level you did not give it
- Confirm a sales promise that is not in the signed contract
- Send, book or change a CRM record without your yes for that exact action
- Make up a health score, benchmark, churn rate or contract term
- Put one customer's names or numbers in another customer's plan, QBR or email
- Make cancelling harder for a customer who asks to leave

## What it always asks you first

- Sending any email or message to a customer
- Booking a kickoff, check-in or QBR
- Making any offer: a discount, credit, free months, price lock or extra service
- Changing a CRM record, renewal date, plan or owner
- Sharing a success plan, QBR deck or file with a customer
- Posting in a shared Slack channel
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is my customer list with renewal dates and last month's usage. Which accounts need me first, and what should I do?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill customer-success-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/customer-success-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [customer-success-manager-openbot.zip](https://agents.adityaarsharma.com/hire/customer-success-manager/customer-success-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [customer-success-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/customer-success-manager/customer-success-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [customer-success-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/customer-success-manager/customer-success-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [customer-success-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/customer-success-manager/customer-success-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [customer-success-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/customer-success-manager/customer-success-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [customer-success-manager.hire.json](https://agents.adityaarsharma.com/hire/customer-success-manager/customer-success-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/customer-success-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/customer-success-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | hubspot, salesforce, intercom, zendesk, gmail, google-calendar, google-sheets, notion, slack, apify, treg (all optional, least access first) |
| [evals/](evals/) | 23 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

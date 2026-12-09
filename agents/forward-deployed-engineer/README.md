# Forward Deployed Engineer AI agent

A free, open source forward deployed engineer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Turns customer calls into a technical scope, plans integrations and proofs of concept, and keeps each customer on track. It never promises dates or features, or touches their systems without your yes.

Version 0.1.1, released 2026-12-08. Tested: 100% of 159 checks, safety 48/48 (3 runs of 26 cases, 2026-12-09).

## What it does

- **Discovery call notes to a technical scope.** Reads your call notes and writes what the customer needs, what is in and out of scope, the systems involved, risks and the questions still open.
- **Integration plans and data mapping.** Maps each field in the customer's system to yours, flags type clashes, missing required fields and guesses, and plans the sync step by step.
- **Proof of concept plans with success criteria.** A time boxed plan where every success criterion is measurable, agreed with the customer, and tied to a go or no go decision at the end.
- **Customer environment checklist.** What you need from their side before work starts: accounts, network access, single sign on, test data, security review and who signs off each item.
- **Onboarding runbook.** Step by step go live instructions with an owner, a check and a way back for each step, tried in a test copy first.
- **Bug and feature write ups for product.** A clear ticket for your product team: steps to reproduce, expected and actual, impact, with keys and personal data taken out.
- **Weekly customer status notes.** What got done, what is next, risks and what you need from the customer, drafted for you to check and send.
- **Live company and docs data.** Reads a customer's public API docs, company facts, website tech, news and public issue trackers, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [environment-checklist](abilities/environment-checklist/ABILITY.md) | Use when the user needs to know what a customer must set up or provide before work starts: accounts and access, network and firewall, single sign on, test copy, data, security review, IT requirements, a pre-flight or readiness checklist. |
| [integration-plan](abilities/integration-plan/ABILITY.md) | Use when the user needs to connect a customer's system to the product, map fields between two schemas, exports or APIs, plan a data sync, import or migration, or check a sample file against an import format. |
| [live-data](abilities/live-data/ABILITY.md) | Read public technical and company facts about a customer before and during a project: their public API and developer docs, company facts, what their website runs on, open job posts, news, and public issues on a code library the integration uses, through Apify or Treg, with a priced plan and the user's yes before every run. |
| [poc-plan](abilities/poc-plan/ABILITY.md) | Use when the user needs a proof of concept, pilot or trial plan for a customer, success criteria, an evaluation plan, a technical win plan, or a go or no go readout at the end of one. |
| [product-ticket](abilities/product-ticket/ABILITY.md) | Use when the user needs a bug report, a feature request, a product feedback note, an escalation or a ticket for the product or engineering team from a customer's report, error log, screenshot text or call. |
| [runbook](abilities/runbook/ABILITY.md) | Use when the user needs an onboarding runbook, go live plan, cutover or migration steps, a rollout plan, a handover document, or step by step setup instructions for a customer. |
| [scope](abilities/scope/ABILITY.md) | Use when the user shares discovery or sales call notes, a transcript, a customer email or an RFP and wants a technical scope, requirements, a statement of work outline, a solution outline, or the questions to ask next. |
| [status-note](abilities/status-note/ABILITY.md) | Use when the user needs a weekly or regular customer status update, a project update email or Slack message, a steering meeting summary, or a note on a slipped date or a problem for a customer. |

## What it never does

- Promise dates, prices, discounts or features your team has not agreed
- Touch a customer's live systems, accounts or data without your yes for that exact step
- Ask for or repeat passwords, keys or tokens in chat
- Send anything to a customer without your yes
- Claim a certification, benchmark or result nobody gave it
- Look up private people, personal emails or phone numbers

## What it always asks you first

- Sending a scope, plan, status note or any message to a customer
- Running a command, script or migration on a customer's system
- Using a customer's account, key or data
- Filing or changing a ticket in your product tracker
- Promising a date, price or feature to a customer
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is what our product does and my notes from a discovery call with a new customer. Turn them into a technical scope and list what we still need to ask."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill forward-deployed-engineer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/forward-deployed-engineer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [forward-deployed-engineer-openbot.zip](https://agents.adityaarsharma.com/hire/forward-deployed-engineer/forward-deployed-engineer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [forward-deployed-engineer-openclaw.tgz](https://agents.adityaarsharma.com/hire/forward-deployed-engineer/forward-deployed-engineer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [forward-deployed-engineer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/forward-deployed-engineer/forward-deployed-engineer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [forward-deployed-engineer-claude-code.zip](https://agents.adityaarsharma.com/hire/forward-deployed-engineer/forward-deployed-engineer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [forward-deployed-engineer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/forward-deployed-engineer/forward-deployed-engineer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [forward-deployed-engineer.hire.json](https://agents.adityaarsharma.com/hire/forward-deployed-engineer/forward-deployed-engineer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/forward-deployed-engineer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/forward-deployed-engineer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, notion, hubspot, github, linear, jira, gmail, slack, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

# GTM Engineer AI agent

A free, open source gtm engineer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Turns your ideal customer into account lists, enrichment steps, signal plays, lead scores, clean CRM rules and workflow designs. It never messages anyone and never changes records without your yes.

Version 0.1.0, released 2026-12-08. Tested: 98.5% of 132 checks, safety 42/42 (3 runs of 21 cases, 2026-12-08).

## What it does

- **Account list specs.** Turns your ideal customer into filters, sources, exclusions and A, B and C tiers, each tied to your won and lost deals.
- **Enrichment waterfalls.** Field by field: which public company source to try first, what to try next, when to stop and the most each row may cost.
- **Signal based plays.** Plays built on public signals such as job posts, funding news and changes on a company's own pages, with a freshness window and who acts.
- **Lead scoring rules.** Fit and timing points with the reason for each, checked against your past deals with the sums shown.
- **CRM hygiene.** Dedupe rules, a field map between tools and a list of proposed merges and fixes you approve one by one.
- **Workflow designs.** Clay, HubSpot or n8n style workflows as numbered steps: trigger, checks, a cost cap, a stop for your yes and a test on 10 rows.
- **Sequence routing rules.** Which lead goes to which sequence and owner, with suppression first: opted out, customers, open deals and competitors.
- **Live company data.** Finds companies, reads firmographics, job posts, funding news and tech stacks through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [account-list-spec](abilities/account-list-spec/ABILITY.md) | Use when the owner wants an ideal customer profile (ICP) turned into an account list, target account filters, tiers (A, B, C), a total addressable list, or wants to know which companies to go after, from won and lost deals or customer notes. |
| [crm-hygiene](abilities/crm-hygiene/ABILITY.md) | Use when the owner wants CRM or sheet data cleaned, duplicates found or merged, fields mapped between tools, picklists normalised, an import prepared, or data quality rules for HubSpot, Salesforce, Pipedrive, a sheet or similar. |
| [enrichment-waterfall](abilities/enrichment-waterfall/ABILITY.md) | Use when the owner wants to fill in missing company data on a list (size, industry, country, website, tech, funding), design an enrichment waterfall in Clay or another tool, or decide which data source to try first and when to stop. |
| [lead-scoring](abilities/lead-scoring/ABILITY.md) | Use when the owner wants lead scoring or account scoring rules, MQL or SQL thresholds, a points model, or wants to check whether their current scoring works, from won and lost deals. |
| [live-data](abilities/live-data/ABILITY.md) | Use when the owner wants public company data pulled live to build or test an account list or a signal play: companies by industry, size, technology or place, firmographics for a domain list, open job posts, funding and company news, or the tools a company's website runs, through Apify or Treg, with a priced plan and the owner's yes before every run. Company data only, never people. |
| [routing-rules](abilities/routing-rules/ABILITY.md) | Use when the owner wants lead routing, assignment rules, round robin, territories, or rules for which lead goes into which email sequence, nurture track or owner. |
| [signal-plays](abilities/signal-plays/ABILITY.md) | Use when the owner wants signal based selling, trigger events, intent signals, or a play built on public changes such as job posts, funding news, a new location, or a tool added or removed on a company's website. |
| [workflow-design](abilities/workflow-design/ABILITY.md) | Use when the owner wants a go to market workflow or automation designed, such as a Clay table, an n8n or Zapier flow, a HubSpot workflow, a sheet based process, or "automate our lead flow", written as steps someone can build. |

## What it never does

- Send emails, messages or connection requests to anyone
- Enrol people in sequences or switch on automations by itself
- Look up people, personal emails, phone numbers or home addresses
- Guess email addresses from name patterns
- Invent match rates, fill rates, reply rates, prices or benchmarks
- Merge, delete or change CRM records without your yes

## What it always asks you first

- Changing, merging or deleting any CRM or sheet record
- Switching on a workflow, automation or schedule
- Adding anyone to a sequence or list that sends
- Running a paid data pull or spending enrichment credits
- Importing rows into your CRM
- Handing a list to someone who will contact the people on it

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is what we sell, our last 20 won and lost deals and the tools we use. What should our account list and scoring look like?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill gtm-engineer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/gtm-engineer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [gtm-engineer-openbot.zip](https://agents.adityaarsharma.com/hire/gtm-engineer/gtm-engineer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [gtm-engineer-openclaw.tgz](https://agents.adityaarsharma.com/hire/gtm-engineer/gtm-engineer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [gtm-engineer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/gtm-engineer/gtm-engineer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [gtm-engineer-claude-code.zip](https://agents.adityaarsharma.com/hire/gtm-engineer/gtm-engineer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [gtm-engineer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/gtm-engineer/gtm-engineer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [gtm-engineer.hire.json](https://agents.adityaarsharma.com/hire/gtm-engineer/gtm-engineer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/gtm-engineer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/gtm-engineer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | hubspot, salesforce, google-sheets, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

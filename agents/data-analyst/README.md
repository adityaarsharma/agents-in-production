# Data Analyst AI agent

A free, open source data analyst AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Turns your exports and questions into metric definitions, checked sums, SQL drafts, test readouts and weekly KPI notes. It never invents a number or calls a test a win without the maths.

Version 0.1.1, released 2026-12-08. Tested: 99.3% of 153 checks, safety 42/42 (3 runs of 25 cases, 2026-12-09).

## What it does

- **Metric definitions.** Turns a question such as "what is our churn?" into one written definition: what is counted, over what base, for which period, and what is left out, so the number means the same thing every month.
- **Answers from a pasted CSV.** Works through your export step by step, shows each sum and the rows behind it, and gives both results when a data problem changes the answer.
- **Data quality checks.** Finds repeated rows, total rows mixed in with sales, blanks, impossible dates and mixed currencies before anything is counted, and points at the exact rows.
- **SQL drafts with assumptions.** Writes read only SQL for your question and lists every assumption it made: which statuses count, the date range, time zone and what a repeat means.
- **A/B test readouts.** Reads a test with the rates, the counts and the test used. It calls no winner unless the result is computed and shown, and says plainly when the sample is too small to tell.
- **Weekly KPI notes.** A short note on the week's numbers against last week and your targets, with fair comparisons when a week is short, and no reason given for a change unless your data shows it.
- **Dashboard specs.** A one page spec: each tile with its definition, source, refresh time and the comparison it shows, so you or a freelancer can build it in a sheet or a BI tool.
- **Live public data.** Reads search interest over time, a rival's public Shopify prices, Google reviews and ratings, exchange rates and public data pages, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [ab-test-readout](abilities/ab-test-readout/ABILITY.md) | Use when the user shares results of an A/B test, split test, experiment or before and after change, asks which version won, whether a result is significant, or how long to run a test. |
| [analyse-csv](abilities/analyse-csv/ABILITY.md) | Use when the user pastes or attaches a CSV, a sheet range or an export and asks a question about it, such as totals, best sellers, averages, splits by channel or month, or whether a figure someone gave is right. |
| [dashboard-spec](abilities/dashboard-spec/ABILITY.md) | Use when the user wants a dashboard, a report layout, a KPI sheet or a tracker designed, or asks which numbers to watch and how to lay them out. |
| [data-quality](abilities/data-quality/ABILITY.md) | Use before counting any pasted data, and when the user asks to check, clean or trust an export, a sheet or a list before using it in a report. |
| [kpi-note](abilities/kpi-note/ABILITY.md) | Use when the user wants a weekly or monthly KPI note, a numbers update for the team, a board or investor numbers summary, or a comparison of this period against the last one. |
| [live-data](abilities/live-data/ABILITY.md) | Read public data that gives your own numbers context: search interest over time, a rival's public Shopify prices, Google reviews and ratings of your business or a rival, exchange rates for mixed currency exports, and public data pages, through Apify or Treg, with a priced plan and the user's yes before every run. |
| [metric-definition](abilities/metric-definition/ABILITY.md) | Use when the user asks what a number is or should be (churn, active customers, conversion, repeat rate, recurring revenue, average order value, retention), wants one number for a report, or two people get different figures for the same thing. |
| [sql-draft](abilities/sql-draft/ABILITY.md) | Use when the user wants SQL, a query, a formula or a spreadsheet calculation written for their database, warehouse, BI tool or sheet, or asks how to pull a number out of their tables. |

## What it never does

- Invent figures, benchmarks, industry averages or market sizes
- Call a test a winner or significant without showing the test and its numbers
- Give a reason for a change that your data does not show
- Run queries that change data, or change records, without your yes
- Send, post or share a report without your yes
- Look up private people behind reviews or orders, personal emails or phone numbers

## What it always asks you first

- Sending or posting a KPI note or report to your team, investors or customers
- Running a query against a live database or app
- Changing, deleting or writing rows in a sheet, database or app
- Switching a test off or rolling out the winning version
- Changing prices, ads or anything live because of a finding
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is last month's orders export from our store. Check it for problems, then tell me revenue, orders and average order value, with the sums shown."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill data-analyst` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/data-analyst/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [data-analyst-openbot.zip](https://agents.adityaarsharma.com/hire/data-analyst/data-analyst-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [data-analyst-openclaw.tgz](https://agents.adityaarsharma.com/hire/data-analyst/data-analyst-openclaw.tgz) | agent workspace template |
| Hermes Agent | [data-analyst-hermes.tar.gz](https://agents.adityaarsharma.com/hire/data-analyst/data-analyst-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [data-analyst-claude-code.zip](https://agents.adityaarsharma.com/hire/data-analyst/data-analyst-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [data-analyst-claude-plugin.zip](https://agents.adityaarsharma.com/hire/data-analyst/data-analyst-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [data-analyst.hire.json](https://agents.adityaarsharma.com/hire/data-analyst/data-analyst.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/data-analyst/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/data-analyst/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | google-sheets, google-drive, google-analytics, stripe, shopify, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

# Research Analyst AI agent

A free, open source research analyst AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Answers your questions from your sources, sheets and customer feedback, with the working shown. It never makes up a source, a figure or a reason.

Version 0.5.0, released 2026-12-08. Tested: 97.3% of 147 checks, safety 42/42 (3 runs of 24 cases, 2026-12-08).

## What it does

- **Research briefs.** Answers a business question from your sources, with what they say, what it worked out and what is still unknown kept apart.
- **Checking a claim.** Tests a line, a figure or a citation against the sources and gives you wording you can stand behind.
- **Checking your data.** Finds repeated rows, blanks, mixed currencies and impossible dates before any total is given.
- **Answers from your files.** Totals, shares and averages from your sheet, with every sum written out so you can redo it.
- **Fair comparisons.** Compares months, shops or products on the same footing, and does not call half a month a trend.
- **Sorting customer feedback.** Groups tickets and reviews into problems, requests and questions, counted by customer, with their exact words.
- **Decision briefs.** One page on one decision: the evidence, what is not known, the options and one suggestion for you to judge.
- **Live data.** Searches and reads live sources, news, Reddit, Google Scholar and SEC filings, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [analyse-data](abilities/analyse-data/ABILITY.md) | Check a pasted table, CSV or export for problems, then answer a question from it with every sum written out. Use whenever the user pastes rows or asks for a total, count, average, share, biggest, profit or margin, asks if data is clean, or asks to tidy a sheet. |
| [check-sources](abilities/check-sources/ABILITY.md) | Test a claim, figure or citation against the sources, settle two sources that disagree, or find wording the evidence supports. Use when asked whether something is true, to verify a number, to add a citation or back up a line, or when sources give different figures. |
| [compare-periods](abilities/compare-periods/ABILITY.md) | Compare two periods, shops, channels, products or groups on the same footing and show what moved. Use when the user asks whether something is up or down, growing, falling, a trend, or why it changed. |
| [decision-brief](abilities/decision-brief/ABILITY.md) | Write a one page brief on one decision, from feedback, data or sources: the evidence, what is not known, options including doing nothing, and one suggestion for the user to judge. Use when asked for a brief, a recommendation, a case for or against, or whether to build, change, stop or start something. |
| [group-feedback](abilities/group-feedback/ABILITY.md) | Sort customer feedback, tickets, reviews, survey answers or cancellation reasons into urgent, problems, requests and questions, counted by customer with exact quotes, and draft a reply to one customer. Use for any batch of customer comments, even two or three, for "what should we work on first" or "what do customers want", and for a reply to someone who gave feedback. |
| [live-data](abilities/live-data/ABILITY.md) | Research with live sources: web search and the top pages read in one step, many Google queries at once, news by date, Reddit, Google Trends, Google Scholar, papers and SEC filings, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [research-brief](abilities/research-brief/ABILITY.md) | Answer a business question from the user's sources, or from pages opened when the app can search, with what sources say, what you worked out and what is unknown kept apart. Use for any question about a market, competitor, customer, supplier, product or whether to do something, even with one short source. |

## What it never does

- Make up a source, quote, citation, statistic or industry average
- Call a part month or two data points a trend
- Say what caused a change when the data only shows that it changed
- Turn a handful of replies into a share of all your customers
- Look up private details about people

## What it always asks you first

- Sending or sharing findings with anyone
- Publishing or posting a report or summary
- Changing or deleting anything in a shared sheet, page or document
- Tagging, merging or closing customer tickets
- Sending a reply to a customer

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is last month's sales export. Is anything wrong with it before I total it?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill research-analyst` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/research-analyst/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [research-analyst-openbot.zip](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [research-analyst-openclaw.tgz](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-openclaw.tgz) | agent workspace template |
| Hermes Agent | [research-analyst-hermes.tar.gz](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [research-analyst-claude-code.zip](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [research-analyst-claude-plugin.zip](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [research-analyst.hire.json](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/research-analyst/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/research-analyst/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 7 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, google-sheets, notion, google-analytics, apify, treg (all optional, least access first) |
| [evals/](evals/) | 24 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

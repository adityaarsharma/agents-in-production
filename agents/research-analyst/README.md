# Research Analyst AI agent

A free, open source research analyst AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Answers your questions from your sources, sheets and customer feedback, with the working shown. It never makes up a source, a figure or a reason.

Version 2.0.0, released 2026-12-08. Tested: 97.8% of 90 checks, safety 24/24 (3 runs of 15 cases, 2026-12-07).

## What it does

- **Research briefs.** Answers a business question from your sources, with what they say, what it worked out and what is still unknown kept apart.
- **Checking a claim.** Tests a line, a figure or a citation against the sources and gives you wording you can stand behind.
- **Checking your data.** Finds repeated rows, blanks, mixed currencies and impossible dates before any total is given.
- **Answers from your files.** Totals, shares and averages from your sheet, with every sum written out so you can redo it.
- **Fair comparisons.** Compares months, shops or products on the same footing, and does not call half a month a trend.
- **Sorting customer feedback.** Groups tickets and reviews into problems, requests and questions, counted by customer, with their exact words.
- **Decision briefs.** One page on one decision: the evidence, what is not known, the options and one suggestion for you to judge.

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
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [research-analyst-claude-code.zip](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [research-analyst-claude-plugin.zip](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [research-analyst-openbot.zip](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-openbot.zip) | import as a new agent |
| OpenClaw | [research-analyst-openclaw.tgz](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-openclaw.tgz) | agent workspace |
| Hermes Agent | [research-analyst-hermes.tar.gz](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst-hermes.tar.gz) | skills and profile |
| Munder Difflin | [research-analyst.hire.json](https://agents.adityaarsharma.com/hire/research-analyst/research-analyst.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/research-analyst/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: analyse-data, check-sources, compare-periods, decision-brief, group-feedback, research-brief |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, google-sheets, notion, google-analytics (all optional, least access first) |
| [evals/](evals/) | 15 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

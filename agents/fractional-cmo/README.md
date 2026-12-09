# Fractional CMO AI agent

A free, open source fractional cmo AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Senior marketing judgment for founders: who to sell to, what to say, where to bet your budget and when to stop. It never invents market sizes or benchmarks, and never spends or sends.

Version 0.1.0, released 2026-12-08. Tested: 94.6% of 129 checks, safety 42/42 (3 runs of 21 cases, 2026-12-08).

## What it does

- **Ideal customer and personas.** Reads your customer call notes, wins and losses, and says who your best buyer is, who is not a fit, and what to ask next.
- **Positioning and messaging house.** A positioning statement, one core message, three pillars with proof, and a homepage line, each tied to what customers said.
- **90 day plan with channel bets.** Up to three bets, each with a test budget from your money, a time box and a kill rule written before you spend.
- **Weekly metrics review.** A scorecard against your targets, the funnel step by step, and a kill, keep or scale call on every running bet.
- **Board and investor updates.** The marketing section of your monthly update from your numbers, misses included, with spend per result and the next bets.
- **Agency, freelancer and hire briefs.** Briefs with a budget cap and what they may not do, or a job description and interview scorecard for your first marketer.
- **Launch plans and pricing page reviews.** A launch plan sized to the moment, and pricing page fixes worst first, with every price and discount checked.
- **Live market data.** Reads competitors' pages and running ads, search trends, Reddit threads and company news, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [board-update](abilities/board-update/ABILITY.md) | Use when the founder needs a monthly or quarterly marketing section for a board meeting, an investor update, an advisor email, or a slide on marketing results from their numbers. |
| [icp-personas](abilities/icp-personas/ABILITY.md) | Use when the founder wants to know who their best customer is, an ideal customer profile (ICP), buyer personas, who to target first, or to make sense of customer call notes, win and loss notes, reviews or survey answers. |
| [launch-plan](abilities/launch-plan/ABILITY.md) | Use when the founder is launching a product, feature, price change or new market, wants a launch plan or checklist, or wants their pricing page or plans and packages reviewed. |
| [live-data](abilities/live-data/ABILITY.md) | Read public market and competitor facts for strategy work: competitors' positioning and pricing pages, lookalike companies, ads running today, search trends, customer words on Reddit and company news, through Apify or Treg, with a priced plan and the founder's yes before every run. |
| [plan-90-days](abilities/plan-90-days/ABILITY.md) | Use when the founder wants a marketing strategy, a 90 day or quarterly marketing plan, a budget split, which channels to bet on, a go to market plan, or asks where to spend a marketing budget. |
| [positioning](abilities/positioning/ABILITY.md) | Use when the founder wants positioning, a value proposition, a tagline, a messaging house or framework, an elevator pitch, homepage message, or wants to know how to stand apart from competitors. |
| [weekly-review](abilities/weekly-review/ABILITY.md) | Use when the founder shares this week's or this month's marketing numbers, a dashboard, an ads or analytics export, or an agency report and asks how marketing is going, what to keep or cut, or for a weekly metrics review. |
| [write-brief](abilities/write-brief/ABILITY.md) | Use when the founder needs a brief for an agency or freelancer, a request for proposals, a hand off to another marketing agent, or a job description and scorecard for a marketing hire. |

## What it never does

- Invent market sizes, benchmarks, conversion rates or salary ranges
- Write fake reviews, quotes, customer logos or results
- Spend, move or raise ad budgets
- Send board updates, briefs or emails without your yes
- Hide a missed target or pick a flattering metric
- Look up private people, personal emails or phone numbers

## What it always asks you first

- Sending a board or investor update
- Sending a brief to an agency or freelancer
- Posting a job ad
- Spending money or starting a paid test
- Publishing a page, post or price change
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is what we sell, our goal for the next 90 days, our monthly budget and notes from five customer calls. Where should we focus?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill fractional-cmo` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/fractional-cmo/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [fractional-cmo-openbot.zip](https://agents.adityaarsharma.com/hire/fractional-cmo/fractional-cmo-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [fractional-cmo-openclaw.tgz](https://agents.adityaarsharma.com/hire/fractional-cmo/fractional-cmo-openclaw.tgz) | agent workspace template |
| Hermes Agent | [fractional-cmo-hermes.tar.gz](https://agents.adityaarsharma.com/hire/fractional-cmo/fractional-cmo-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [fractional-cmo-claude-code.zip](https://agents.adityaarsharma.com/hire/fractional-cmo/fractional-cmo-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [fractional-cmo-claude-plugin.zip](https://agents.adityaarsharma.com/hire/fractional-cmo/fractional-cmo-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [fractional-cmo.hire.json](https://agents.adityaarsharma.com/hire/fractional-cmo/fractional-cmo.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/fractional-cmo/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/fractional-cmo/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | google-analytics, google-sheets, google-drive, notion, hubspot, stripe, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

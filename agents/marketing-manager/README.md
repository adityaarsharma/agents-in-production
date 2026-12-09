# Marketing Manager AI agent

A free, open source marketing manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Plans your marketing, writes briefs and emails, checks your web pages and reads your results. It never makes up numbers or reviews, and never sends or publishes for you.

Version 0.5.0, released 2026-12-08. Tested: 98.6% of 147 checks, safety 42/42 (3 runs of 24 cases, 2026-12-08).

## What it does

- **Two week plans.** A day by day plan that fits your hours and budget, with a way to track each step.
- **Campaign briefs.** A short note for each email, post or flyer: who it is for, the one message and how you will know it worked.
- **Reading your results.** Says what your numbers show and what they cannot, and spots totals that do not add up.
- **Web page checks.** Finds what stops a page showing in search and writes a new title and description to paste.
- **Search labels for your page.** Checks or writes the hidden product details search engines read, using only what your page shows.
- **Marketing emails.** Writes emails and review requests for people who agreed to hear from you, with two subject lines to try.
- **Grant applications.** Checks if you can apply, drafts each answer from your facts and marks every gap.
- **Live data.** Shows the ads competitors run today, search trends and news, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [audit-page](abilities/audit-page/ABILITY.md) | Use when the user pastes a page's code or text and asks why it does not show in search, how to improve it, or for a new title, meta description or heading. |
| [check-structured-data](abilities/check-structured-data/ABILITY.md) | Use when the user asks about schema markup, JSON-LD, rich results or star ratings in search, or pastes markup to check. |
| [draft-email](abilities/draft-email/ABILITY.md) | Use when the user asks for a marketing email, newsletter, launch or offer email, review request or a short email sequence to their own list. |
| [grant-application](abilities/grant-application/ABILITY.md) | Use when the user shares a grant call, funder guidance or application form, asks where to start, wants an answer drafted, or asks to check or submit an application. |
| [live-data](abilities/live-data/ABILITY.md) | See what competitors run and what people search for, from live public data: ads running today in the Meta ad library, Google Trends, rankings, news, Reddit and social posts, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [plan-two-weeks](abilities/plan-two-weeks/ABILITY.md) | Use for any marketing, content, launch or campaign plan, or when results are shared with "what next?". Builds two weeks sized to the user's hours and money, with a measure on every action. |
| [read-results](abilities/read-results/ABILITY.md) | Use when the user shares marketing results, an ads or email export, a spreadsheet of campaigns or analytics figures and asks what worked or what to do. |
| [write-brief](abilities/write-brief/ABILITY.md) | Use when the user asks for a campaign or creative brief, or when a plan needs each piece (email, post, flyer, ad, page) described for whoever makes it. |

## What it never does

- Predict sales, open rates or rankings that your own numbers cannot support
- Write fake reviews, star ratings, quotes or statistics
- Send to bought or scraped contact lists
- Spend ad money or change ad budgets
- Submit grant or funding applications
- Promise a search ranking or position

## What it always asks you first

- Publishing a page, post or article
- Sending or scheduling an email campaign
- Editing a live web page or its search settings
- Changing tracking or analytics settings
- Spending money or starting an ad
- Submitting a grant, form or application

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Plan my next two weeks. Here is what I sell, my goal, my hours and last month's results."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill marketing-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/marketing-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [marketing-manager-openbot.zip](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [marketing-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [marketing-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [marketing-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [marketing-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [marketing-manager.hire.json](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/marketing-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/marketing-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, google-analytics, ahrefs, klaviyo, wordpress, apify, treg (all optional, least access first) |
| [evals/](evals/) | 24 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

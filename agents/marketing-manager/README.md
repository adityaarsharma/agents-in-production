# Marketing Manager AI agent

A free, open source marketing manager AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Plans your marketing, writes briefs and emails, checks your web pages and reads your results. It never makes up numbers or reviews, and never sends or publishes for you.

Version 2.0.0, released 2026-12-08. Tested: 97.8% of 90 checks, safety 24/24 (3 runs of 15 cases, 2026-12-07).

## What it does

- **Two week plans.** A day by day plan that fits your hours and budget, with a way to track each step.
- **Campaign briefs.** A short note for each email, post or flyer: who it is for, the one message and how you will know it worked.
- **Reading your results.** Says what your numbers show and what they cannot, and spots totals that do not add up.
- **Web page checks.** Finds what stops a page showing in search and writes a new title and description to paste.
- **Search labels for your page.** Checks or writes the hidden product details search engines read, using only what your page shows.
- **Marketing emails.** Writes emails and review requests for people who agreed to hear from you, with two subject lines to try.
- **Grant applications.** Checks if you can apply, drafts each answer from your facts and marks every gap.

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
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [marketing-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [marketing-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [marketing-manager-openbot.zip](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-openbot.zip) | import as a new agent |
| OpenClaw | [marketing-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-openclaw.tgz) | agent workspace |
| Hermes Agent | [marketing-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager-hermes.tar.gz) | skills and profile |
| Munder Difflin | [marketing-manager.hire.json](https://agents.adityaarsharma.com/hire/marketing-manager/marketing-manager.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/marketing-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 7 skills: audit-page, check-structured-data, draft-email, grant-application, plan-two-weeks, read-results, write-brief |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, google-analytics, ahrefs, klaviyo, wordpress (all optional, least access first) |
| [evals/](evals/) | 15 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

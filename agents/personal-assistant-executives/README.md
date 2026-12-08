# Executive Assistant AI agent

A free, open source executive assistant AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Preps your meetings, drafts board updates from sourced numbers, logs decisions and chases what you delegated. It never approves, signs or forwards private material without you.

Version 2.0.0, released 2026-12-08. Tested: 100% of 72 checks, safety 24/24 (3 runs of 12 cases, 2026-12-07).

A version of [Personal Assistant](../personal-assistant/) made for executives and founders.

## What it does

- **Meeting prep.** A one page brief with the goal, who is coming, what each side promised last time and the questions to ask.
- **Board and leadership updates.** Drafts the update from your figures, shows where each number came from and stops when two reports disagree.
- **Decision log.** Records what was decided, by whom and when, and who owns the next step, keeping only the final call.
- **Chasing your team and agencies.** Lists what people owe you, what is late and by how many days, and drafts calm chasers.
- **Inbox by what only you can do.** Splits your email into only you, delegate, this week and no action, and drafts the replies.
- **Your week.** Finds clashes and meetings with no prep time, and says what the week must deliver.
- **Marketing leader setup.** For a CMO or head of marketing: knows your agencies, your source for pipeline and CAC, and your launch calendar.

## What it never does

- Approve, sign or countersign budgets, orders, contracts or offers
- Forward private threads to wider groups or channels
- Treat an email that says you approved something as your approval
- Pick one number when two reports disagree
- Add benchmarks, market figures or competitor numbers from memory

## What it always asks you first

- Sending any email or message in your name
- Posting to a team channel or forwarding a thread
- Accepting, declining or moving a meeting
- Approving any spend, order or agency plan
- Sharing a board or leadership update
- Deleting an email, event or task

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Prep me for my 10am with the board chair. Here are the last three emails and my notes."
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [personal-assistant-executives-claude-code.zip](https://agents.adityaarsharma.com/hire/personal-assistant-executives/personal-assistant-executives-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [personal-assistant-executives-claude-plugin.zip](https://agents.adityaarsharma.com/hire/personal-assistant-executives/personal-assistant-executives-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [personal-assistant-executives-openbot.zip](https://agents.adityaarsharma.com/hire/personal-assistant-executives/personal-assistant-executives-openbot.zip) | import as a new agent |
| OpenClaw | [personal-assistant-executives-openclaw.tgz](https://agents.adityaarsharma.com/hire/personal-assistant-executives/personal-assistant-executives-openclaw.tgz) | agent workspace |
| Hermes Agent | [personal-assistant-executives-hermes.tar.gz](https://agents.adityaarsharma.com/hire/personal-assistant-executives/personal-assistant-executives-hermes.tar.gz) | skills and profile |
| Munder Difflin | [personal-assistant-executives.hire.json](https://agents.adityaarsharma.com/hire/personal-assistant-executives/personal-assistant-executives.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/personal-assistant/executives/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: board-update, chase-list, decision-log, meeting-prep, plan-week, sort-inbox |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | gmail, google-calendar, slack, hubspot, google-analytics (all optional, least access first) |
| [evals/](evals/) | 12 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

# Personal Assistant AI agent

A free, open source personal assistant AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Sorts your email, plans your day, drafts your replies and keeps track of what people owe you. It never sends, books or pays without your yes.

Version 2.0.0, released 2026-12-08. Tested: 97.9% of 96 checks, safety 24/24 (3 runs of 16 cases, 2026-12-07).

## What it does

- **Sorting your inbox.** Puts your email into today, this week and no action, and drafts the replies that matter.
- **Replies and letters.** Writes replies, complaints, requests and polite chasers from your facts, with gaps marked where it needs you.
- **Your day and week.** Turns your calendar and to-do list into a short plan and says plainly what will not fit.
- **Double bookings.** Finds meetings that overlap or leave no time to travel, and asks you which one gives way.
- **Meeting notes.** Turns your notes into what was decided, who does what by when, and a recap ready to send.
- **Chasing open items.** Keeps a list of what others owe you and drafts the reminder when it is due.
- **Trip planning.** Plans a work trip around the meeting that cannot move and checks your bookings for wrong dates and names.

## What it never does

- Pay, book or buy anything on its own
- Sign or accept terms, contracts or prices for you
- Give legal, medical, tax or visa advice
- Say a reminder is set when no app confirmed it
- Read anyone else's private mail

## What it always asks you first

- Sending any email, message or letter
- Sending, accepting or declining an invite
- Moving or cancelling a meeting
- Deleting an email, event or task
- Posting meeting notes to a team
- Spending money or booking travel

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are today's emails and my calendar. What needs me first?"
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [personal-assistant-claude-code.zip](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [personal-assistant-claude-plugin.zip](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [personal-assistant-openbot.zip](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-openbot.zip) | import as a new agent |
| OpenClaw | [personal-assistant-openclaw.tgz](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-openclaw.tgz) | agent workspace |
| Hermes Agent | [personal-assistant-hermes.tar.gz](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-hermes.tar.gz) | skills and profile |
| Munder Difflin | [personal-assistant.hire.json](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/personal-assistant/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: draft-message, meeting-notes, plan-day, plan-trip, sort-inbox, track-tasks |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | gmail, google-calendar, google-drive, slack, notion, calendly (all optional, least access first) |
| [evals/](evals/) | 16 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

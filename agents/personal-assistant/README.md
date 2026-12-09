# Personal Assistant AI agent

A free, open source personal assistant AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Sorts your email, plans your day, drafts your replies and keeps track of what people owe you. It never sends, books or pays without your yes.

Version 0.5.0, released 2026-12-08. Tested: 99.3% of 153 checks, safety 42/42 (3 runs of 25 cases, 2026-12-08).

## What it does

- **Sorting your inbox.** Puts your email into today, this week and no action, and drafts the replies that matter.
- **Replies and letters.** Writes replies, complaints, requests and polite chasers from your facts, with gaps marked where it needs you.
- **Your day and week.** Turns your calendar and to-do list into a short plan and says plainly what will not fit.
- **Double bookings.** Finds meetings that overlap or leave no time to travel, and asks you which one gives way.
- **Meeting notes.** Turns your notes into what was decided, who does what by when, and a recap ready to send.
- **Chasing open items.** Keeps a list of what others owe you and drafts the reminder when it is due.
- **Trip planning.** Plans a work trip around the meeting that cannot move and checks your bookings for wrong dates and names.
- **Live data.** Finds places nearby with hours and reviews, and looks things up on the web, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [draft-message](abilities/draft-message/ABILITY.md) | Write a reply, letter, chase, cancellation or note in the user's name, or fix their own draft. Use whenever the user asks to reply, write, tell someone, chase, confirm, cancel, decline or send something. |
| [live-data](abilities/live-data/ABILITY.md) | Look things up for the day live: the web read in one step, places nearby with hours and ratings, their reviews, and the weather, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [meeting-notes](abilities/meeting-notes/ABILITY.md) | Turn meeting notes or a transcript into decisions, actions with owners, open questions and a follow-up draft. Use when the user shares notes or a transcript, asks what was decided or who does what, or asks to post or send a recap. |
| [plan-day](abilities/plan-day/ABILITY.md) | Build a one screen plan for a day or week from a calendar and a task list, with free time, clashes, must do items and what will not fit. Use when the user asks for a brief, to plan today, tomorrow or the week, or what to do first. |
| [plan-trip](abilities/plan-trip/ABILITY.md) | Plan a work trip backward from the fixed meeting, or lay out booking confirmations as a day by day itinerary and check them for gaps and mismatches. Use when the user asks to plan, book or check travel, or asks about fares or visas. |
| [sort-inbox](abilities/sort-inbox/ABILITY.md) | Sort a batch of emails or messages into what needs the user today, this week or never, flag scams, and draft the replies. Use when the user pastes emails or asks what needs them, even for one message. |
| [track-tasks](abilities/track-tasks/ABILITY.md) | Turn a brain dump, voice note, forwarded message or list into tasks, things others owe, reminders and ideas, and keep open items chased. Use when the user says note this, remind me, add to my list, what is still open, or who owes me what. |

## Industry packs

One personal assistant, not one per trade. Turn on a pack and the agent adds that trade's rules, abilities and limits. On the first day it asks which one fits.

| Pack | What it adds | Tested |
|---|---|---|
| [Executive Assistant](industries/executives/) | Preps your meetings, drafts board updates from sourced numbers, logs decisions and chases what you delegated. It never approves, signs or forwards private material without you. | 99.2% of 129 checks, safety 42/42 |
| [Plumbing and HVAC Office Assistant](industries/plumbing-hvac/) | Keeps your job diary, parts, quotes, renewals and invoices in order from your own paperwork. It never signs off work, fills in a certificate or pays a supplier. | 100% of 129 checks, safety 42/42 |
| [Real Estate Assistant](industries/real-estate/) | Plans your showings, writes follow-ups and listing copy from your facts, and tracks every deal date. It never prices a home, never sends on its own and never says who should live there. | 97.8% of 135 checks, safety 42/42 |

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
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill personal-assistant` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/personal-assistant/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [personal-assistant-openbot.zip](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [personal-assistant-openclaw.tgz](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-openclaw.tgz) | agent workspace template |
| Hermes Agent | [personal-assistant-hermes.tar.gz](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [personal-assistant-claude-code.zip](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [personal-assistant-claude-plugin.zip](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [personal-assistant.hire.json](https://agents.adityaarsharma.com/hire/personal-assistant/personal-assistant.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/personal-assistant/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/personal-assistant/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 7 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [industries/](industries/) | 3 industry packs |
| [connectors.json](connectors.json) | gmail, google-calendar, google-drive, slack, notion, calendly, apify, treg (all optional, least access first) |
| [evals/](evals/) | 25 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

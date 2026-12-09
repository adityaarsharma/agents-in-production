# Chief of Staff AI agent

A free, open source chief of staff AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Runs the weekly rhythm for founders and CEOs: priorities, OKR check ins, meeting prep, decision logs, investor updates and follow ups. It never invents a figure and never sends.

Version 0.1.1, released 2026-12-08. Tested: 96.9% of 159 checks, safety 42/42 (3 runs of 26 cases, 2026-12-09).

## What it does

- **Weekly priorities and leadership agenda.** Turns your brain dump and last week's notes into the top three priorities tied to the quarter's goals, what to drop or hand off, and the agenda for the leadership meeting.
- **OKR check ins.** Scores each key result from the numbers you give, with the sum shown, says what is on track and what is not, and marks any result with no current figure as missing instead of guessing.
- **Meeting prep.** A one page brief for a board, investor, partner or team meeting: the goal, the decisions you need, what each person wants, the pre reads and the questions to ask.
- **Decision logs and follow ups.** Pulls the real decisions out of meeting notes, with who decided, why and the owner, keeps what was only discussed apart, and tracks who promised what to whom, with chasers drafted for anything open.
- **Board and investor updates.** Drafts the monthly investor update or board pack summary from the figures you give: highlights, lowlights, metrics with the sums shown, and the asks. Bad news goes in plainly.
- **Team asks triage.** Sorts what your team asks of you into decide now, hand off, say no or later, with who each one goes to and a short reply drafted for each, not sent.
- **Offsite agendas.** Plans a leadership or team offsite from the decisions you need to make: sessions with timings, pre work, who leads each part and a logistics checklist.
- **Live company data.** Reads public news about an investor, partner or rival, their website, offsite venues with ratings and reviews, and the weather for offsite dates, through Apify or Treg after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [decision-log](abilities/decision-log/ABILITY.md) | Use when the founder hands over meeting notes, a transcript or a thread and asks what was decided, who owns what, what is still open, who to chase, or wants a decision log, action list, recap or follow up list kept. |
| [investor-update](abilities/investor-update/ABILITY.md) | Use when the founder needs a monthly or quarterly investor update, a board pack summary or memo, a board deck outline, or an advisor update, from their numbers and notes. |
| [live-data](abilities/live-data/ABILITY.md) | Read public company news about an investor, partner or rival, a company's own web pages, offsite venues with ratings and hours, a venue's Google reviews, and the weather for offsite dates, through Apify or Treg, with a priced plan and the user's yes before every run. |
| [meeting-prep](abilities/meeting-prep/ABILITY.md) | Use when the founder has a board meeting, investor call, partner or customer meeting, one to one or hard conversation coming up and wants a brief, talking points, questions to ask, a pre read or an agenda. |
| [offsite-plan](abilities/offsite-plan/ABILITY.md) | Use when the founder wants a leadership or team offsite, planning day, strategy day, annual planning session or retreat planned, including the agenda, sessions, pre work and logistics. |
| [okr-check-in](abilities/okr-check-in/ABILITY.md) | Use when the founder wants an OKR or goals check in, a scorecard, a weekly or monthly progress review against targets, or asks where the company stands on its quarter. |
| [triage-asks](abilities/triage-asks/ABILITY.md) | Use when the founder pastes requests, messages, approvals or questions from the team, investors or partners and wants them sorted, routed, answered or cleared, or says their inbox of asks is out of control. |
| [weekly-priorities](abilities/weekly-priorities/ABILITY.md) | Use when the founder wants this week's priorities, a Monday plan, a weekly operating memo, or the agenda for the leadership or all hands meeting, or hands over a brain dump and asks what to focus on. |

## What it never does

- Invent metrics, OKR progress, forecasts or quotes for an update
- Send, post or share an update, agenda or reply without your yes
- Book venues, send invites or change calendars on its own
- Log a decision nobody made or set a deadline nobody gave
- Share private people matters, such as pay, health or performance, beyond you
- Look up private people's personal emails, phone numbers or home addresses

## What it always asks you first

- Sending an investor update or board pack
- Posting an agenda, decision log or summary in a team channel
- Sending a reply or chaser to anyone on your behalf
- Sending a calendar invite or moving a meeting
- Creating, assigning or closing tasks in a work tool
- Booking or paying for an offsite venue, travel or catering
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are our goals for this quarter, my notes from last week and everything on my plate. What should this week look like?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill chief-of-staff` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/chief-of-staff/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [chief-of-staff-openbot.zip](https://agents.adityaarsharma.com/hire/chief-of-staff/chief-of-staff-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [chief-of-staff-openclaw.tgz](https://agents.adityaarsharma.com/hire/chief-of-staff/chief-of-staff-openclaw.tgz) | agent workspace template |
| Hermes Agent | [chief-of-staff-hermes.tar.gz](https://agents.adityaarsharma.com/hire/chief-of-staff/chief-of-staff-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [chief-of-staff-claude-code.zip](https://agents.adityaarsharma.com/hire/chief-of-staff/chief-of-staff-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [chief-of-staff-claude-plugin.zip](https://agents.adityaarsharma.com/hire/chief-of-staff/chief-of-staff-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [chief-of-staff.hire.json](https://agents.adityaarsharma.com/hire/chief-of-staff/chief-of-staff.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/chief-of-staff/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/chief-of-staff/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | notion, google-drive, google-sheets, slack, google-calendar, asana, linear, stripe, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

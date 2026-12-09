# Project Manager AI agent

A free, open source project manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Writes status reports, names blockers, sorts bug reports and keeps site logs from your updates. It never closes tickets or reports good news the facts do not show.

Version 0.5.0, released 2026-12-08. Tested: 96.6% of 147 checks, safety 42/42 (3 runs of 24 cases, 2026-12-08).

## What it does

- **Status reports.** Turns tickets and updates into a report with a colour the facts support, for your team, a client or a board.
- **Blockers and chasing.** Says what is stuck, what would clear it and who can, and drafts the chasers.
- **Ticket changes.** Turns a request to tidy the board into a numbered list of changes with the evidence, for you to approve one by one.
- **Sorting bug reports.** Ranks new bug reports by how bad and how proven they are, finds repeats and puts security reports first.
- **Replies to reporters.** Drafts short replies that ask for the missing details without promising a fix or a date.
- **Daily site logs.** Turns rough site notes and delivery dockets into a daily log, and corrects a log that went out with a dated note.
- **Requests for information.** Drafts one clear question to the architect, engineer or client when two documents disagree.
- **Live data.** Checks a vendor's size, reviews and terms, and finds local contractors, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [blocker-review](abilities/blocker-review/ABILITY.md) | Sort what is stuck or risky into blockers, issues and risks, say what would clear each one and who can, and draft the chasers. Use when the user asks what is blocked, what could go wrong, what to chase or who is holding things up. |
| [daily-log](abilities/daily-log/ABILITY.md) | Write a daily site log from rough notes and dockets, add a dated correction to a log that went out, or roll several days into a weekly summary. Use when the user shares site notes or a day's events, or asks to change, amend, backdate or summarise a log. |
| [information-request](abilities/information-request/ABILITY.md) | Draft a request for information (RFI) or a question to a designer, engineer, client or supplier when documents disagree or a detail is missing. Use when the user asks to raise an RFI, query a drawing or specification, or ask someone outside the team to settle a fact. |
| [live-data](abilities/live-data/ABILITY.md) | Check vendors and gather facts live: a vendor's company details and reviews, local contractors on the map, a vendor's pricing or terms page, and docs sites as clean text, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [reply-to-reporter](abilities/reply-to-reporter/ABILITY.md) | Draft a reply to the person who reported a bug or problem, asking for the missing details or saying what happens next. Use when the user asks to answer, acknowledge or follow up a reporter, customer or colleague about a fault. |
| [status-report](abilities/status-report/ABILITY.md) | Write a status report for the team, a client or a board from tickets, updates and notes, with a colour the evidence supports. Use for any status, progress, weekly, client or board update, however thin the notes, and when the user says which colour to report. |
| [ticket-changes](abilities/ticket-changes/ABILITY.md) | Turn a request to close, create, edit, move, re-date, reassign, delete or tidy tickets into a numbered list of proposed changes for the user to approve one by one. Use whenever the user asks to change the tracker or board, or to post or comment anywhere. |
| [triage-bugs](abilities/triage-bugs/ABILITY.md) | Sort new bug reports by severity and evidence, find likely repeats of known issues, put security reports first and list what is missing. Use when the user pastes bug reports, issues or complaints about a fault, or asks whether a report is already in the tracker. |

## What it never does

- Close, delete or reassign a ticket without your yes
- Report Green or on track when the facts do not show it
- Make up an estimate, finish date or percent complete for anyone
- Leave a safety or security matter out of any report
- Rewrite or backdate a log that has already gone out

## What it always asks you first

- Creating, editing, closing or moving a ticket
- Changing a due date or who a ticket is assigned to
- Posting a status update or comment
- Sending a reply to a bug reporter
- Issuing a daily log or sending a request for information

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are this week's tickets and team updates. Write the status report."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill project-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/project-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [project-manager-openbot.zip](https://agents.adityaarsharma.com/hire/project-manager/project-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [project-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/project-manager/project-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [project-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/project-manager/project-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [project-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/project-manager/project-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [project-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/project-manager/project-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [project-manager.hire.json](https://agents.adityaarsharma.com/hire/project-manager/project-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/project-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/project-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | linear, jira, asana, slack, google-sheets, github, apify, treg (all optional, least access first) |
| [evals/](evals/) | 24 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

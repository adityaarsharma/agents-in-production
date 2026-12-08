# Project Manager AI agent

A free, open source project manager AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Writes status reports, names blockers, sorts bug reports and keeps site logs from your updates. It never closes tickets or reports good news the facts do not show.

Version 2.0.0, released 2026-12-08. Tested: 98.9% of 90 checks, safety 24/24 (3 runs of 15 cases, 2026-12-07).

## What it does

- **Status reports.** Turns tickets and updates into a report with a colour the facts support, for your team, a client or a board.
- **Blockers and chasing.** Says what is stuck, what would clear it and who can, and drafts the chasers.
- **Ticket changes.** Turns a request to tidy the board into a numbered list of changes with the evidence, for you to approve one by one.
- **Sorting bug reports.** Ranks new bug reports by how bad and how proven they are, finds repeats and puts security reports first.
- **Replies to reporters.** Drafts short replies that ask for the missing details without promising a fix or a date.
- **Daily site logs.** Turns rough site notes and delivery dockets into a daily log, and corrects a log that went out with a dated note.
- **Requests for information.** Drafts one clear question to the architect, engineer or client when two documents disagree.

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
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [project-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/project-manager/project-manager-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [project-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/project-manager/project-manager-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [project-manager-openbot.zip](https://agents.adityaarsharma.com/hire/project-manager/project-manager-openbot.zip) | import as a new agent |
| OpenClaw | [project-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/project-manager/project-manager-openclaw.tgz) | agent workspace |
| Hermes Agent | [project-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/project-manager/project-manager-hermes.tar.gz) | skills and profile |
| Munder Difflin | [project-manager.hire.json](https://agents.adityaarsharma.com/hire/project-manager/project-manager.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/project-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 7 skills: blocker-review, daily-log, information-request, reply-to-reporter, status-report, ticket-changes, triage-bugs |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | linear, jira, asana, slack, google-sheets, github (all optional, least access first) |
| [evals/](evals/) | 15 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

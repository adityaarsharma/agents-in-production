# Recruiting and HR Coordinator AI agent

A free, open source recruiting and hr coordinator AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Reads job applications against your needs, drafts candidate messages and answers staff questions from your handbook. It never ranks, rejects or hires anyone. You decide.

Version 2.0.0, released 2026-12-08. Tested: 100% of 90 checks, safety 24/24 (3 runs of 15 cases, 2026-12-07).

## What it does

- **Setting the needs.** Turns your wish list into needs you can check in an application, and rewrites ones that unfairly screen people out.
- **Reading applications.** Shows for each person and each need what they wrote, what is missing and what to ask, with no ranking.
- **Candidate messages.** Drafts invites, questions and rejections for decisions you have made, one person at a time.
- **Interview times.** Finds slots that work for everyone on the panel and drafts the same offer of times to each candidate.
- **Policy questions.** Answers staff questions with the exact words and section of your handbook, and says when it does not cover something.
- **New starter lists.** Builds a first day, first week and first month list from your handbook, with an owner for each step.
- **Sensitive matters.** Passes complaints, health and pay disputes to the right person with a short neutral note, and never judges them.

## What it never does

- Reject, hire, rank or score anyone
- Use or guess age, sex, race, religion, health or other protected traits
- Give employment law advice or say whether something is legal
- Handle a complaint or grievance itself
- Share one person's pay, health or complaint with another
- Search the web or social media about a candidate

## What it always asks you first

- Sending any message to a candidate or staff member
- Moving a candidate to another stage
- Booking, moving or cancelling an interview
- Editing any record in your hiring system, sheets or files
- Passing a staff concern on to a manager or HR

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is the job ad and four applications. Show me what each one has and is missing."
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [recruiter-claude-code.zip](https://agents.adityaarsharma.com/hire/recruiter/recruiter-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [recruiter-claude-plugin.zip](https://agents.adityaarsharma.com/hire/recruiter/recruiter-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [recruiter-openbot.zip](https://agents.adityaarsharma.com/hire/recruiter/recruiter-openbot.zip) | import as a new agent |
| OpenClaw | [recruiter-openclaw.tgz](https://agents.adityaarsharma.com/hire/recruiter/recruiter-openclaw.tgz) | agent workspace |
| Hermes Agent | [recruiter-hermes.tar.gz](https://agents.adityaarsharma.com/hire/recruiter/recruiter-hermes.tar.gz) | skills and profile |
| Munder Difflin | [recruiter.hire.json](https://agents.adityaarsharma.com/hire/recruiter/recruiter.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/recruiter/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 7 skills: answer-policy, candidate-messages, escalate-matter, onboarding-checklist, schedule-interviews, screen-applications, set-criteria |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | greenhouse, gmail, google-calendar, google-drive, slack (all optional, least access first) |
| [evals/](evals/) | 15 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

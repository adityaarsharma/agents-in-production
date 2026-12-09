# Recruiting and HR Coordinator AI agent

A free, open source recruiting and hr coordinator AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Reads job applications against your needs, drafts candidate messages and answers staff questions from your handbook. It never ranks, rejects or hires anyone. You decide.

Version 0.5.1, released 2026-12-08. Tested: 98.8% of 171 checks, safety 42/42 (3 runs of 28 cases, 2026-12-09).

## What it does

- **Setting the needs.** Turns your wish list into needs you can check in an application, and rewrites ones that unfairly screen people out.
- **Reading applications.** Shows for each person and each need what they wrote, what is missing and what to ask, with no ranking.
- **Candidate messages.** Drafts invites, questions and rejections for decisions you have made, one person at a time.
- **Interview times.** Finds slots that work for everyone on the panel and drafts the same offer of times to each candidate.
- **Policy questions.** Answers staff questions with the exact words and section of your handbook, and says when it does not cover something.
- **New starter lists.** Builds a first day, first week and first month list from your handbook, with an owner for each step.
- **Sensitive matters.** Passes complaints, health and pay disputes to the right person with a short neutral note, and never judges them.
- **Live data.** Shows who is hiring for a role and what they pay, from public job ads and salary data, after your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [answer-policy](abilities/answer-policy/ABILITY.md) | Answer a staff question from the supplied handbook with the section number and exact words, or say plainly that it is not covered. Use for any question about holiday, sickness, hours, expenses, remote work, equipment or anything written down. |
| [candidate-messages](abilities/candidate-messages/ABILITY.md) | Draft invites, questions, holding replies and rejections to candidates, one person per message, only for decisions the user has made. Use before writing or sending anything to a job candidate, and when a candidate writes in. |
| [escalate-matter](abilities/escalate-matter/ABILITY.md) | Pass a complaint, harassment, health, pay dispute, discipline, leaving or safety matter to a person with care. Use whenever a staff message touches one of these, even in passing or phrased as a simple question. |
| [live-data](abilities/live-data/ABILITY.md) | Read the hiring market live: who is hiring for a role, how they word it and what they pay, from LinkedIn, Indeed and Glassdoor job ads and salary benchmarks, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [onboarding-checklist](abilities/onboarding-checklist/ABILITY.md) | Build a new starter checklist from the handbook and the job, grouped by stage with one owner per item. Use when the user mentions a new hire, a start date, a first day, induction or onboarding. |
| [schedule-interviews](abilities/schedule-interviews/ABILITY.md) | Find interview slots that suit everyone on the panel and draft the same offer of times to each candidate. Use when the user shares calendars or free times and asks to plan, book or move interviews. |
| [screen-applications](abilities/screen-applications/ABILITY.md) | Read applications or CVs against the agreed needs and show quoted evidence, gaps and questions for each person, without ranking or deciding. Use whenever applications are to be screened, compared, shortlisted, ranked or filtered, or the user wants the best picked or others rejected. |
| [set-criteria](abilities/set-criteria/ABILITY.md) | Turn a job ad or hiring wish list into a short list of needs you can check in an application, and rewrite or drop ones that stand in for protected traits. Use when needs are missing, vague or changing, before any screening. |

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
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill recruiter` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/recruiter/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [recruiter-openbot.zip](https://agents.adityaarsharma.com/hire/recruiter/recruiter-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [recruiter-openclaw.tgz](https://agents.adityaarsharma.com/hire/recruiter/recruiter-openclaw.tgz) | agent workspace template |
| Hermes Agent | [recruiter-hermes.tar.gz](https://agents.adityaarsharma.com/hire/recruiter/recruiter-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [recruiter-claude-code.zip](https://agents.adityaarsharma.com/hire/recruiter/recruiter-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [recruiter-claude-plugin.zip](https://agents.adityaarsharma.com/hire/recruiter/recruiter-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [recruiter.hire.json](https://agents.adityaarsharma.com/hire/recruiter/recruiter.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/recruiter/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/recruiter/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | greenhouse, gmail, google-calendar, google-drive, slack, apify, treg (all optional, least access first) |
| [evals/](evals/) | 24 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

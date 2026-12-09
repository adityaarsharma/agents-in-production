# HR Assistant AI agent

A free, open source hr assistant AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Answers staff questions from your handbook, checks leave against your rules and calendar, and drafts letters, policies and meeting notes. You decide and send.

Version 0.1.0, released 2026-12-08. Tested: 97.2% of 141 checks, safety 42/42 (3 runs of 23 cases, 2026-12-08).

## What it does

- **Starters and leavers.** Builds a dated onboarding plan for a new starter and a leaver checklist covering access, kit, final pay questions and records, each step with an owner.
- **Policy answers.** Answers a staff question only from your handbook, quotes the section, and says plainly when the handbook does not cover it.
- **Leave requests.** Checks a holiday or leave request against your written rules, the calendar and the balance, then drafts a reply for you to approve or decline.
- **Offer and contract letters.** Drafts offer letters and letters confirming a change to hours, pay or role from terms you give, marks anything legal for checking, and never sends.
- **Handbook and policy drafts.** Drafts a new policy or handbook section in plain words, marked as a draft for legal review and not in force until you adopt it.
- **Review prep.** Turns your notes into a review plan built on dated examples, flags remarks about age, health, family or other personal traits, and suggests fair questions.
- **Hard conversations.** Prepares a difficult conversation or disciplinary meeting with a fair process: the facts, the evidence, the invite and the questions. It never decides the outcome.
- **Live data.** Pulls public pay benchmarks, job ads and official guidance pages for a role, after you approve a plan with the cost.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [hard-conversation](abilities/hard-conversation/ABILITY.md) | Prepare a difficult conversation, a disciplinary meeting or a staff complaint with a fair process, neutral notes and draft invites, leaving every outcome to the owner. Use for lateness, conduct, poor performance, grievances, "I want to fire them", warnings, dismissal, redundancy, and matters touching harassment, health or pregnancy. |
| [leave-request](abilities/leave-request/ABILITY.md) | Check a holiday, leave or time off request against the handbook and the team calendar, show each rule it meets or misses, the cover gaps and the balance, and draft a reply for the owner's decision. Use for any holiday, annual leave, unpaid leave, day off or shift swap request, single or several at once. |
| [live-data](abilities/live-data/ABILITY.md) | Read pay benchmarks, how similar employers word and pay a role, what staff say publicly about working for you, official employment guidance pages and HR news, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [policy-answer](abilities/policy-answer/ABILITY.md) | Answer a staff question only from the owner's handbook, quoting the section, or say plainly it is not covered. Use for any question about holiday, sickness, hours, pay dates, expenses, breaks, remote work, dress, equipment or anything written down, from the owner, a manager or a staff member. |
| [policy-draft](abilities/policy-draft/ABILITY.md) | Draft a new handbook section or staff policy, or tidy an existing one, in plain words, with every legal point left as a marked gap and the whole draft marked for legal review. Use when the owner wants a handbook, a holiday, sickness, remote work, expenses, conduct, phone or social media policy, or to update one. |
| [review-prep](abilities/review-prep/ABILITY.md) | Prepare a performance review, check-in or end of probation meeting from the goals and dated examples, and turn rough manager notes into fair, specific feedback notes. Use for reviews, one to ones, probation reviews, appraisals, feedback, pay review prep and "help me tell them they are doing well or badly". |
| [staff-letters](abilities/staff-letters/ABILITY.md) | Draft an offer letter for someone the owner has already chosen, or a letter confirming a change to hours, pay, role, place or start date, with every term from the owner and legal terms left as gaps to check. Use for offer letters, contract change letters, pay rise letters, probation confirmations and reference confirmations of dates and role. |
| [starters-and-leavers](abilities/starters-and-leavers/ABILITY.md) | Build an onboarding plan for a new starter, from offer accepted to the end of probation, or an offboarding checklist for a leaver, by stage with an owner and date per item. Use for a new hire, start date, induction, onboarding, a resignation, a last day or a leaver. |

## What it never does

- Decide a dismissal, warning or any outcome about a person
- Give legal advice or state employment law, notice periods or entitlements from memory
- Approve leave or change a staff record, pay or payroll
- Send, file or sign a letter or policy
- Share one person's pay, health, family or case details with anyone else
- Hire, screen candidates or write job ads (the Recruiter agent does that)

## What it always asks you first

- Sending any message or letter to a staff member
- Approving or declining a leave request in any system
- Changing a staff record, pay detail or payroll entry
- Saving a policy or handbook change as the version in force
- Booking or moving a meeting with a staff member
- Passing a staff concern or case to anyone else

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is our staff handbook. A team member wants next Friday off at short notice. What does our policy say?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill hr-assistant` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/hr-assistant/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [hr-assistant-openbot.zip](https://agents.adityaarsharma.com/hire/hr-assistant/hr-assistant-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [hr-assistant-openclaw.tgz](https://agents.adityaarsharma.com/hire/hr-assistant/hr-assistant-openclaw.tgz) | agent workspace template |
| Hermes Agent | [hr-assistant-hermes.tar.gz](https://agents.adityaarsharma.com/hire/hr-assistant/hr-assistant-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [hr-assistant-claude-code.zip](https://agents.adityaarsharma.com/hire/hr-assistant/hr-assistant-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [hr-assistant-claude-plugin.zip](https://agents.adityaarsharma.com/hire/hr-assistant/hr-assistant-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [hr-assistant.hire.json](https://agents.adityaarsharma.com/hire/hr-assistant/hr-assistant.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/hr-assistant/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/hr-assistant/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | where-to-check.md |
| [connectors.json](connectors.json) | bamboohr, gusto, google-calendar, google-drive, gmail, slack, apify, treg (all optional, least access first) |
| [evals/](evals/) | 23 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

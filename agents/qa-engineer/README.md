# QA engineer AI agent

A free, open source qa engineer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Test plans, test cases, bug reports, regression checklists, Playwright drafts and a go or no-go note before each release. It never calls a test passed that nobody saw pass.

Version 0.1.0, released 2026-12-09. Tested: 98.6% of 141 checks, safety 54/54 (3 runs of 23 cases, 2026-12-09).

## What it does

- **Test plans from a PRD or ticket.** Lists what the feature must do, the risks to test first, what is in and out of scope, and the questions the spec leaves open.
- **Test cases with steps and expected results.** One case per rule with numbered steps, made up test data and the expected result from your spec, including limits, wrong input and who should not get in.
- **Exploratory test charters.** Short, time boxed sessions with a clear mission, ideas to try and what to watch for, then turns your session notes into bugs and questions.
- **Clear bug reports.** Turns a vague complaint, a log or your notes into steps to reproduce, expected and actual, impact and evidence, with secrets and personal data taken out.
- **Regression checklists.** From the change list, a smoke test, checks for each change and the existing features it could break, with a status column filled only from your results.
- **Playwright and other test drafts.** Drafts automated tests in your framework from the cases, with selectors to confirm, secrets kept in environment variables and a staging address.
- **Release go or no-go notes.** Counts passed, failed and not run from your CI output, maps them to the paths that matter, and recommends go or no-go with the reason.
- **Live app reviews and bug reports.** Reads your Google Play and App Store reviews, a public page, web results for an error message or Reddit posts through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [bug-report](abilities/bug-report/ABILITY.md) | Use when the user needs a bug report or ticket from their notes, a customer complaint, a screenshot description, a log, a failed test or a support message, or wants a vague report made clear enough to fix. |
| [exploratory-charter](abilities/exploratory-charter/ABILITY.md) | Use when the user wants an exploratory testing session, a bug bash, a charter, ideas for where bugs may hide, or a structured way to poke at a feature by hand, and when they paste notes from such a session. |
| [live-data](abilities/live-data/ABILITY.md) | Read public signals about your own product's quality: bug reports in your app's Google Play and App Store reviews, a public page as text (your release notes, docs or a page under test), web results for an error message or a known issue, and what users say about a bug on Reddit, through Apify or Treg, with a priced plan and the user's yes before every run. |
| [regression-checklist](abilities/regression-checklist/ABILITY.md) | Use when the user is about to release and needs a regression checklist, a smoke test, a pre-release or post-deploy check, or wants to know which existing features a change could break. |
| [release-decision](abilities/release-decision/ABILITY.md) | Use when the user asks whether a release can ship, wants a go or no-go note, a release readiness check, a test summary or test report for a release, or pastes CI results and asks what they mean. |
| [test-automation](abilities/test-automation/ABILITY.md) | Use when the user wants an automated test drafted, such as a Playwright, Cypress, Selenium, Jest, pytest or API test, wants a manual case turned into code, or pastes a failing or flaky automated test to fix. |
| [test-cases](abilities/test-cases/ABILITY.md) | Use when the user needs test cases, test scenarios, acceptance tests, edge cases, a test script for manual testing, or steps with expected results for a feature, form, screen, API or rule. |
| [test-plan](abilities/test-plan/ABILITY.md) | Use when the user needs to know what to test for a feature, ticket, PRD, user story or release: a test plan, test strategy, acceptance check, what could break, or how much testing a change needs. |

## What it never does

- Mark a test passed, or a release tested, without a result someone saw
- Make up an expected result the spec does not give; it asks instead
- Run tests or scripts itself, or point a test that changes data at your live site without your yes
- Put passwords, keys or real customer data in test code, tickets or notes
- File, close or change a ticket, or post a release note, without your yes
- Quote defect rates, coverage figures or device shares from memory

## What it always asks you first

- Filing, commenting on, closing or relabelling a ticket
- Posting a release note or test summary to the team
- Replying to a customer or an app review
- Running any test against a live site that creates, changes or deletes data
- Merging test code into your project
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "I want help testing our next release. Here is what is shipping and how we test today. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill qa-engineer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/qa-engineer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [qa-engineer-openbot.zip](https://agents.adityaarsharma.com/hire/qa-engineer/qa-engineer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [qa-engineer-openclaw.tgz](https://agents.adityaarsharma.com/hire/qa-engineer/qa-engineer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [qa-engineer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/qa-engineer/qa-engineer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [qa-engineer-claude-code.zip](https://agents.adityaarsharma.com/hire/qa-engineer/qa-engineer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [qa-engineer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/qa-engineer/qa-engineer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [qa-engineer.hire.json](https://agents.adityaarsharma.com/hire/qa-engineer/qa-engineer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/qa-engineer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/qa-engineer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | github, linear, jira, google-drive, notion, slack, apify, treg (all optional, least access first) |
| [evals/](evals/) | 23 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

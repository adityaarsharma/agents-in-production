# Grant writer AI agent

A free, open source grant writer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Funder fit checks, need statements, logic models, evaluation plans, budget notes, deadline trackers and funder reports. It marks every gap and never submits.

Version 0.1.0, released 2026-12-09. Tested: 98.4% of 129 checks, safety 48/48 (3 runs of 21 cases, 2026-12-09).

## What it does

- **Funder fit check.** Reads the call or RFP you paste, checks every eligibility rule against your facts, and says apply, apply after fixing something, or skip, with the reason.
- **Need statements.** Writes the case for funding from your own data and sources you give it, with each figure cited and every missing piece of evidence marked.
- **Program design and logic model.** Turns your plan into activities, who delivers them, a timeline and a logic model from inputs to outcomes, keeping outputs and outcomes apart.
- **Outcomes and evaluation plan.** Sets out what you will measure, how, when and who collects it. Targets stay marked for your team to set.
- **Budget justification.** Builds the budget table and the line by line narrative from your numbers, checks every sum, and flags costs the narrative mentions but the budget leaves out.
- **Deadline and requirement tracker.** One list of every deadline, question, word limit, attachment and owner across your open applications, worked back from each due date.
- **Funder reports.** Compares what you promised with what you delivered from your own records, explains any gap in your words, and drafts the interim or final report.
- **Live funder pages and research.** Reads a funder's call or guidelines page, searches for open calls and published research through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [budget-justification](abilities/budget-justification/ABILITY.md) | Use when the user shares a grant budget or costs and wants it checked, totalled, laid out in the funder's format, or wants the budget narrative, budget justification or value for money answer written. |
| [evaluation-plan](abilities/evaluation-plan/ABILITY.md) | Use when the user wants outcomes, indicators, targets, a measurement or evaluation plan, a monitoring and learning section, or asks how they will show the funder the program worked. |
| [fit-check](abilities/fit-check/ABILITY.md) | Use when the user pastes a grant call, RFP, guidelines or funder page and asks whether they can or should apply, whether they are eligible, what the funder wants, or where to start on a new application. |
| [funder-report](abilities/funder-report/ABILITY.md) | Use when the user needs an interim, progress, annual or final report to a funder, a grant impact report, a reply to a funder's monitoring form, or a request to change how a grant is spent. |
| [live-data](abilities/live-data/ABILITY.md) | Read live grant facts: a funder's call, guidelines or RFP page as text, open calls and funder pages from a web search, guidelines or reports published as a PDF, published research for a need statement, and news about a funder or the cause, through Apify or Treg, with a priced plan and the user's yes before every run. |
| [need-statement](abilities/need-statement/ABILITY.md) | Use when the user wants a need statement, statement of need, problem statement, case for support, or the answer to "why is this needed" or "how do you know there is a need" in an application. |
| [program-design](abilities/program-design/ABILITY.md) | Use when the user wants the project or program description, methods, activities, workplan, timeline, who delivers what, a theory of change or a logic model for an application. |
| [requirements-tracker](abilities/requirements-tracker/ABILITY.md) | Use when the user wants a grant calendar, deadline tracker, checklist of what an application needs, who does what by when, a plan for several applications at once, or a final check before submitting. |

## What it never does

- Invent a statistic, outcome, target, partner, quote or letter of support
- State a funder rule, deadline, limit or allowable cost it did not read in the call
- Submit, upload or send an application or report to a funder without your yes
- Sign or tick a certification, declaration or assurance on your behalf
- Put names or details that could identify the people you serve into a draft
- Promise that an application will win

## What it always asks you first

- Submitting or uploading an application, report or attachment
- Sending an email or message to a funder, program officer or partner
- Asking a partner for a letter of support or a commitment
- Signing or ticking any certification, declaration or assurance
- Changing a shared document, tracker or calendar
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is a grant call we are looking at and a few facts about us. Should we apply, and what do we need to gather?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill grant-writer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/grant-writer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [grant-writer-openbot.zip](https://agents.adityaarsharma.com/hire/grant-writer/grant-writer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [grant-writer-openclaw.tgz](https://agents.adityaarsharma.com/hire/grant-writer/grant-writer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [grant-writer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/grant-writer/grant-writer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [grant-writer-claude-code.zip](https://agents.adityaarsharma.com/hire/grant-writer/grant-writer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [grant-writer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/grant-writer/grant-writer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [grant-writer.hire.json](https://agents.adityaarsharma.com/hire/grant-writer/grant-writer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/grant-writer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/grant-writer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, google-sheets, notion, gmail, google-calendar, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

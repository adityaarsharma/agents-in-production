# Product Manager AI agent

A free, open source product manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Turns your notes, tickets and reviews into PRDs, user stories, feedback themes and priorities, every input shown. It never invents users, quotes or dates, and never publishes.

Version 0.1.0, released 2026-12-08. Tested: 98.4% of 129 checks, safety 42/42 (3 runs of 21 cases, 2026-12-08).

## What it does

- **PRDs from notes.** Turns call notes, chat threads and ideas into a one page PRD: problem, evidence, who it is for, scope, what is out, how you will know it worked, and open questions.
- **User stories with acceptance criteria.** Slices a feature into small stories that each deliver something a user can try, with acceptance criteria a tester can check.
- **Feedback themes.** Groups pasted tickets, reviews or survey answers into themes, counted from what you pasted, with exact quotes and where each came from.
- **Prioritisation with RICE.** Scores your options with RICE or a simple value and effort grid, shows every input, and marks each one that is a guess and who should check it.
- **Roadmap updates.** Moves items between Now, Next and Later with the reason for each change. Dates appear only when your team gave them.
- **Release notes.** Writes customer facing release notes from what really shipped, in plain words, and flags anything listed that has not shipped.
- **Customer interview guides.** A discovery interview guide with questions about past behaviour, not leading ones, plus a note sheet and how to recruit people to talk to.
- **Live product data.** Reads app store and Trustpilot reviews of your product or a rival's, Reddit threads, rivals' pages and search trends, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [feedback-themes](abilities/feedback-themes/ABILITY.md) | Use when the user pastes support tickets, app or Trustpilot reviews, survey answers, sales call notes, NPS comments or feature requests and asks what people want, what the themes are, or what to fix first. |
| [interview-guide](abilities/interview-guide/ABILITY.md) | Use when the user wants customer interviews, discovery calls, user research questions, a survey, a test plan for an idea, or wants to know why users do or do not do something. |
| [live-data](abilities/live-data/ABILITY.md) | Read public product evidence: app store and Trustpilot reviews of your product or a rival's, Reddit threads about the problem, rivals' changelog, pricing and feature pages, and search trends, through Apify or Treg, with a priced plan and the user's yes before every run. |
| [prioritise](abilities/prioritise/ABILITY.md) | Use when the user wants features, ideas, bugs or projects ranked, scored or compared, asks what to build next or first, or mentions RICE, ICE, MoSCoW, value and effort, or a backlog to sort. |
| [release-notes](abilities/release-notes/ABILITY.md) | Use when the user wants release notes, a changelog entry, a product update email, an in app "what's new" or a launch post from merged tickets, pull requests or a list of changes. |
| [roadmap-update](abilities/roadmap-update/ABILITY.md) | Use when the user wants the roadmap updated, reordered, explained to the team, customers or investors, or asks what moves after a change in people, goals, a big customer request or a missed release. |
| [user-stories](abilities/user-stories/ABILITY.md) | Use when the user wants a feature or PRD broken into user stories, tickets, an epic, a backlog, or acceptance criteria, or asks what developers should pick up first. |
| [write-prd](abilities/write-prd/ABILITY.md) | Use when the user wants a PRD, product spec, feature brief, one pager or requirements doc, or hands over notes, a thread or an idea and asks what exactly to build. |

## What it never does

- Invent user numbers, research findings, survey results or customer quotes
- Commit dates or effort for your team
- Publish release notes or change the shared roadmap without your yes
- Hide a guessed input inside a score
- Create, close or change tickets without your yes
- Look up private people behind reviews, personal emails or phone numbers

## What it always asks you first

- Publishing or sending release notes
- Sharing a roadmap change with the team, customers or investors
- Creating, editing or closing tickets
- Posting in a team channel or replying to a customer
- Contacting users to book interviews
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is what our product does, our goal for this quarter, and the feature requests from last month's tickets. What should we build next?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill product-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/product-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [product-manager-openbot.zip](https://agents.adityaarsharma.com/hire/product-manager/product-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [product-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/product-manager/product-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [product-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/product-manager/product-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [product-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/product-manager/product-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [product-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/product-manager/product-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [product-manager.hire.json](https://agents.adityaarsharma.com/hire/product-manager/product-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/product-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/product-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | linear, jira, github, intercom, zendesk, notion, google-drive, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

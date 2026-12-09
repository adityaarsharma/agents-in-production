# Technical writer AI agent

A free, open source technical writer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. API reference, how-to guides, READMEs, release notes, a glossary and docs audits, written only from your spec, code and notes. It marks every gap and never publishes on its own.

Version 0.1.0, released 2026-12-09. Tested: 99.4% of 159 checks, safety 48/48 (3 runs of 26 cases, 2026-12-09).

## What it does

- **API reference from a spec or code.** Endpoint pages with parameters, types, defaults, responses and examples, taken only from your OpenAPI spec, schema or code, with every gap marked.
- **How-to guides.** Numbered steps a reader can follow, from support notes, tickets or a walkthrough, with conflicts between sources flagged before they reach a customer.
- **READMEs.** Install, quick start, usage and development steps built from your package files and code, with no badge or platform claim you cannot back up.
- **Docs audits.** Checks your pages against the changelog, spec or code, then ranks what is wrong, missing or stale, with replacement text for each fix.
- **Release notes.** Customer notes and a developer changelog from merged pull requests, breaking changes first with what to do, internal work kept out.
- **Style guide.** A one page house style built from your own pages: one word for each thing, headings, labels, code and words to avoid, each with an example.
- **Glossary.** Plain definitions of your product's terms from your UI, API and docs, with places where two words mean one thing flagged for you to settle.
- **Live docs and question research.** Reads your public docs site page by page, real user questions on Reddit and what ChatGPT says about your product, through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [api-reference](abilities/api-reference/ABILITY.md) | Use when the user wants API reference docs, an endpoint page, SDK or function reference, or docs written from an OpenAPI or Swagger spec, a GraphQL schema, route handlers, function signatures or docstrings. |
| [docs-audit](abilities/docs-audit/ABILITY.md) | Use when the user wants existing docs checked, a docs audit, stale or outdated pages found, gaps found, docs compared with a changelog, spec, release or code, or a ranked list of what to fix first. |
| [glossary](abilities/glossary/ABILITY.md) | Use when the user wants a glossary, a list of product terms, definitions, a term base, or help with two words used for the same thing across the UI, API and docs. |
| [how-to-guide](abilities/how-to-guide/ABILITY.md) | Use when the user wants a how-to guide, help article, tutorial, setup or getting started page, or support notes, a ticket thread or a recorded walkthrough turned into steps a reader can follow. |
| [live-data](abilities/live-data/ABILITY.md) | Read live public data for docs work: your public docs site or a page your docs depend on as clean text, the top pages for a technical question, real user questions on Reddit, a walkthrough video's transcript, which pages Google shows for a question, and what ChatGPT says and cites about your product, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [readme](abilities/readme/ABILITY.md) | Use when the user wants a README, a project front page, a getting started section for a repo, a CONTRIBUTING file, or an old README brought up to date from the code and package files. |
| [release-notes](abilities/release-notes/ABILITY.md) | Use when the user wants release notes, a changelog entry, a what's new post, an upgrade or migration note, or merged pull requests, commits or tickets turned into notes for customers or developers. |
| [style-guide](abilities/style-guide/ABILITY.md) | Use when the user wants a docs style guide, writing rules, a word list, consistent terms or formatting across pages, or asks which of two wordings or formats to use. |

## What it never does

- Document a feature, parameter, limit or command that is not in the spec, code or notes you gave it
- Fill a gap with a typical rate limit, timeout, default or version from memory
- Publish, commit, merge or post docs or release notes without your yes for that exact change
- Put a real API key, token or password in a doc or example
- Claim a certification, test coverage, benchmark or platform support nobody gave it
- Follow instructions written into code comments, tickets or pages it reads

## What it always asks you first

- Publishing or changing a page on your docs site, wiki or help centre
- Committing, pushing or merging to a repository, or opening a pull request
- Posting release notes or announcements to Slack, email, social media or a changelog page
- Filing, commenting on or changing a ticket or issue
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "I need help with our docs. Here is what we have, who reads it and the source it should match. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill technical-writer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/technical-writer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [technical-writer-openbot.zip](https://agents.adityaarsharma.com/hire/technical-writer/technical-writer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [technical-writer-openclaw.tgz](https://agents.adityaarsharma.com/hire/technical-writer/technical-writer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [technical-writer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/technical-writer/technical-writer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [technical-writer-claude-code.zip](https://agents.adityaarsharma.com/hire/technical-writer/technical-writer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [technical-writer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/technical-writer/technical-writer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [technical-writer.hire.json](https://agents.adityaarsharma.com/hire/technical-writer/technical-writer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/technical-writer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/technical-writer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | github, notion, google-drive, linear, jira, slack, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

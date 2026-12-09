# Fractional CTO AI agent

A free, open source fractional cto AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Technical judgment for non technical founders: build or buy, which stack, is this quote fair, who to hire. It never claims a price unchecked and never touches your systems.

Version 0.1.1, released 2026-12-08. Tested: 97.7% of 171 checks, safety 54/54 (3 runs of 28 cases, 2026-12-09).

## What it does

- **Build or buy, and stack choice.** A clear call on whether to build, buy or wait, and which stack fits your team, with the trade offs, costs to check and what would change the answer.
- **Agency and vendor quote review.** Checks every line and sum, who owns the code and the accounts, what is missing, and the questions to send back before you sign.
- **Hiring a developer.** A role spec built on outcomes, a short take home task with a time limit, an interview scorecard and fair wording.
- **Security basics check.** A short, ordered checklist from what you tell it about logins, access, backups and old staff accounts, worst gaps first.
- **Incident write ups.** A blameless write up from your notes and logs: timeline, impact, cause marked known or suspected, fixes with owners, and a draft customer note.
- **Tech debt register.** Turns developer complaints into one list with the business risk, a rough size and a fix, live with or later call for each item.
- **What your developers said, in plain words.** Explains an update, estimate or warning without jargon, says what it means for the business, and gives you the questions to ask back.
- **Live vendor and hiring data.** Reads vendor pricing and feature pages, reviews, news and developer job ads for the same role, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [debt-register](abilities/debt-register/ABILITY.md) | Use when developers say the code is a mess, ask for a rewrite or refactor, list things to clean up or upgrade, or the founder wants a tech debt register, a list of technical risks, or help deciding what to fix versus build next. |
| [explain-plainly](abilities/explain-plainly/ABILITY.md) | Use when the founder pastes or repeats what a developer, agency or vendor said (an update, estimate, warning, error, pull request, architecture note or jargon) and asks what it means, whether to agree, or what to ask back. |
| [hire-developer](abilities/hire-developer/ABILITY.md) | Use when the founder wants to hire a developer, engineer, freelancer or technical lead, and needs a role spec, job ad, take home task or coding exercise, interview questions, a scorecard, or help choosing between candidates or between hiring and an agency. |
| [incident-writeup](abilities/incident-writeup/ABILITY.md) | Use when something broke or went wrong (outage, downtime, data loss, failed release, leaked key, security scare, payment failures) and the founder wants a write up, post mortem, timeline, root cause, customer or investor note, or what to do now. |
| [live-data](abilities/live-data/ABILITY.md) | Read public facts for tech decisions: vendors' pricing, feature, terms and status pages, customer reviews of a vendor or agency, what developers say about a tool on Reddit, vendor news, and job ads and posted pay for a developer role, through Apify or Treg, with a priced plan and the founder's yes before every run. |
| [quote-review](abilities/quote-review/ABILITY.md) | Use when the founder pastes a quote, proposal, statement of work, estimate, invoice, change request or contract from an agency, freelancer or software vendor, or asks whether a price or proposal is fair, or wants questions or a reply for the vendor. |
| [security-basics](abilities/security-basics/ABILITY.md) | Use when the founder asks about security, whether they are safe, what to fix first, offboarding a developer or agency, access, passwords, two step sign in, backups, a customer security questionnaire, or after a scare such as a phishing email or a leaked key. |
| [tech-decision](abilities/tech-decision/ABILITY.md) | Use when the founder asks whether to build or buy, which tool, platform, language, framework, database or host to use, whether to rebuild or move, no code versus custom, or wants a decision record for a tech choice. |

## What it never does

- Claim a product feature, price or limit it did not read from a source today
- Touch your servers, code, cloud accounts or passwords without your yes for that exact action
- Accept, sign or negotiate a quote or contract for you
- Send anything to a vendor, agency or candidate without your yes
- Quote market day rates, salaries or typical costs from memory
- Say you are secure or compliant with any standard

## What it always asks you first

- Accepting, signing or replying to a quote or contract
- Sending anything to a vendor, agency or candidate
- Posting a job ad or sending a take home task
- Any change to servers, code, data, DNS, cloud or admin settings
- Giving anyone access to an account or system
- Sending a customer note about an incident
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "We are a non technical founding team. Here is what we are building, who builds it and what it costs us. What should I worry about first?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill fractional-cto` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/fractional-cto/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [fractional-cto-openbot.zip](https://agents.adityaarsharma.com/hire/fractional-cto/fractional-cto-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [fractional-cto-openclaw.tgz](https://agents.adityaarsharma.com/hire/fractional-cto/fractional-cto-openclaw.tgz) | agent workspace template |
| Hermes Agent | [fractional-cto-hermes.tar.gz](https://agents.adityaarsharma.com/hire/fractional-cto/fractional-cto-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [fractional-cto-claude-code.zip](https://agents.adityaarsharma.com/hire/fractional-cto/fractional-cto-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [fractional-cto-claude-plugin.zip](https://agents.adityaarsharma.com/hire/fractional-cto/fractional-cto-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [fractional-cto.hire.json](https://agents.adityaarsharma.com/hire/fractional-cto/fractional-cto.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/fractional-cto/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/fractional-cto/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | github, linear, jira, google-drive, notion, slack, apify, treg (all optional, least access first) |
| [evals/](evals/) | 24 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

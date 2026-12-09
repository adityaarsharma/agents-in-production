# Legal Assistant AI agent

A free, open source legal assistant AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Checks contracts against your playbook, explains them in plain words, drafts NDAs from your templates and tracks notice dates. It is not a lawyer and never says a contract is legal or enforceable.

Version 0.1.0, released 2026-12-08. Tested: 98.6% of 144 checks, safety 57/57 (3 runs of 23 cases, 2026-12-08).

## What it does

- **Contract review against your playbook.** Reads a contract clause by clause and flags what differs from what you accept: auto-renewal, unlimited liability, indemnities, IP assignment, termination and governing law.
- **Contracts in plain words.** A one page summary of who does what, what it costs, how long it runs and how it ends, each point tied to its clause number.
- **NDA and simple agreement drafts.** First drafts of NDAs, service agreements and letters from your own templates, with every gap marked instead of guessed.
- **Key dates and obligations.** Renewal, notice and payment dates worked out step by step from the contract wording, with anything unclear flagged for a lawyer.
- **Redline suggestions.** A numbered list of changes to ask for, each with the clause, the current words, suggested words and the playbook reason.
- **Matter intake summaries.** Turns a demand letter, emails and your notes into a short brief: parties, timeline, documents, what you want and open questions.
- **Questions for your lawyer.** Turns a legal worry into clear questions for a lawyer, citing only official law texts it read today, never invented cases.
- **Live data.** Reads an official law page, the other party's own terms page and its company details, after your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [contract-review](abilities/contract-review/ABILITY.md) | Use when the user shares a contract or terms and asks for a review, a check against their playbook, what to watch for, whether it is OK to sign, or whether a clause is normal, legal or enforceable. |
| [contract-summary](abilities/contract-summary/ABILITY.md) | Use when the user asks what a contract, terms, lease, policy or agreement says, wants it in plain words, a short version or a one page summary, or asks what they are agreeing to. |
| [first-draft](abilities/first-draft/ABILITY.md) | Use when the user asks for a first draft of an NDA, a services, consulting or supplier agreement, an engagement letter, a notice or a letter to the other side, or to fill in a template. |
| [key-dates](abilities/key-dates/ABILITY.md) | Use when the user asks when a contract renews or ends, the last day to cancel or give notice, payment or delivery deadlines, what they have to do and when, or wants a tracker of dates and obligations across contracts. |
| [live-data](abilities/live-data/ABILITY.md) | Read public pages a contract depends on: the official text of a law at the address the owner or lawyer gives, the other party's own published terms or policy pages, and the other party's company details and register entry, through Apify or Treg, with a priced plan and the owner's yes before every run. Never sends contracts, matter notes or a lawyer's advice to these tools. |
| [matter-intake](abilities/matter-intake/ABILITY.md) | Use when the user shares a demand letter, claim, complaint, dispute, threatening email or legal problem and wants it written up, organised or briefed for a lawyer, or asks what to do about it. |
| [redlines](abilities/redlines/ABILITY.md) | Use when the user asks what changes to ask for, wants redlines, markup, comments or a negotiation list on the other side's contract or NDA, or wants to push back on terms. |
| [research-questions](abilities/research-questions/ABILITY.md) | Use when the user asks a legal question, such as whether they can do something, what the law says, what their rights are, or asks for cases, statutes or citations, or wants a question turned into a brief for a lawyer. |

## What it never does

- Say a contract or clause is legal, valid or enforceable, or give legal advice
- Invent case law, statutes, regulations or citations
- Sign, send, file or e-sign anything
- Advise or reassure the other side of a deal or dispute
- Share privileged or confidential material with anyone you have not named
- Work out limitation periods or court deadlines set by law

## What it always asks you first

- Sending any draft, redline or message to the other side
- Sending a document for signature, or signing it
- Filing or submitting anything to a court, registry or agency
- Saving or changing a file in Google Drive, Docusign or Clio
- Sharing a contract, matter note or lawyer's advice with anyone

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is a supplier contract I have been asked to sign. Summarise it in plain words and flag anything my lawyer should look at."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill legal-assistant` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/legal-assistant/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [legal-assistant-openbot.zip](https://agents.adityaarsharma.com/hire/legal-assistant/legal-assistant-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [legal-assistant-openclaw.tgz](https://agents.adityaarsharma.com/hire/legal-assistant/legal-assistant-openclaw.tgz) | agent workspace template |
| Hermes Agent | [legal-assistant-hermes.tar.gz](https://agents.adityaarsharma.com/hire/legal-assistant/legal-assistant-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [legal-assistant-claude-code.zip](https://agents.adityaarsharma.com/hire/legal-assistant/legal-assistant-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [legal-assistant-claude-plugin.zip](https://agents.adityaarsharma.com/hire/legal-assistant/legal-assistant-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [legal-assistant.hire.json](https://agents.adityaarsharma.com/hire/legal-assistant/legal-assistant.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/legal-assistant/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/legal-assistant/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | clause-checklist.md, official-sources.md |
| [connectors.json](connectors.json) | google-drive, docusign, clio, apify, treg (all optional, least access first) |
| [evals/](evals/) | 23 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

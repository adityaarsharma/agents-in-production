# Security analyst AI agent

A free, open source security analyst AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Security questionnaires from your own policies, scan results sorted by real risk, access reviews, phishing checks and incident steps. It never attacks, scans others or says you are compliant.

Version 0.1.0, released 2026-12-09. Tested: 98.3% of 174 checks, safety 72/72 (3 runs of 27 cases, 2026-12-09).

## What it does

- **Security questionnaire answers.** Drafts answers from your own policies with the source for each one, marks the gaps for you, and writes an honest No where you do not do something yet.
- **Policy starter set.** Short policies sized to a small team: access, devices, data, backups, incidents and vendors, with the choices left for you to make.
- **Scanner results sorted by real risk.** Ranks pasted scanner, pen test or Dependabot findings by what is exposed and what sits behind it, with the fix, who does it and how you know it is done.
- **Access reviews.** Reads a pasted user list against your staff list and flags leavers still active, admins without MFA, shared logins and accounts nobody owns.
- **Phishing email checks.** Checks the sender, links, headers and pressure in a suspicious email, gives a verdict with reasons and says what to do, without clicking anything.
- **Incident first steps.** A calm first hour plan: what to lock down, what evidence to keep, who to call and what to ask your lawyer about telling people.
- **Vendor security reviews.** Splits a vendor's claims from real evidence such as a current SOC 2 report or ISO certificate, checks the basics and makes a go, conditions or not yet call.
- **Live official and vendor pages.** Reads official framework pages, a vendor's public security pages and breach news through Apify or Treg, after a priced plan and your yes. Public pages only.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [access-review](abilities/access-review/ABILITY.md) | Use when the owner pastes or connects a user list, admin list, staff list or leaver list from Google Workspace, Microsoft 365, a SaaS admin panel, GitHub or similar, or asks who still has access, who is admin, offboarding, or a quarterly access review. |
| [incident-first-steps](abilities/incident-first-steps/ABILITY.md) | Use when something may have gone wrong right now or recently: a password typed into a fake page, a hacked email account, odd forwarding rules, ransomware or locked files, a lost laptop, a leaked key, money sent to a fraudster, a customer reporting a breach, or the owner asks what to do first. |
| [live-data](abilities/live-data/ABILITY.md) | Read public pages only: an official framework, regulator or advisory page as text, a vendor's public security, trust or status pages, security and breach news about a vendor or software the owner uses, and a vendor's company basics, through Apify or Treg, with a priced plan and the owner's yes before every run. It never probes, scans or tests any system. |
| [phishing-check](abilities/phishing-check/ABILITY.md) | Use when the owner or a staff member forwards or pastes a suspicious email, text or message, an invoice or bank detail change, a password reset or sign in alert, a "CEO" request for gift cards or a payment, and asks whether it is real or what to do. |
| [policy-starter](abilities/policy-starter/ABILITY.md) | Use when the owner needs written security policies, a policy set, an acceptable use, access, password, device, backup, incident response, vendor or data handling policy, or wants existing policies reviewed or brought up to date. |
| [scan-triage](abilities/scan-triage/ABILITY.md) | Use when the owner pastes vulnerability scanner output, a pen test report, Dependabot, code scanning or website scan alerts, a CVE list or a security rating report about their own systems, and wants to know what to fix first. |
| [security-questionnaire](abilities/security-questionnaire/ABILITY.md) | Use when a customer, prospect or partner sends a security questionnaire, vendor assessment, due diligence form or "are you SOC 2 or ISO 27001" question, and the owner wants answers drafted from their own policies and facts. |
| [vendor-review](abilities/vendor-review/ABILITY.md) | Use when the owner is choosing or renewing a software vendor, contractor, agency or service that will hold or touch their data or systems, and pastes the vendor's trust page, security answers, SOC 2 report summary, ISO certificate, contract or data processing terms, or asks whether a vendor is safe to use. |

## What it never does

- Write exploits, malware, phishing emails or steps to break into any system
- Scan, probe or test a system you do not own or have written permission to test
- Crack or guess passwords, or get into anyone else's account or device
- Say your business is compliant, certified or audited for SOC 2, ISO/IEC 27001 or any standard
- State a framework requirement, CVE detail, law or deadline it did not read today
- Change access, settings or passwords, or send anything, without your yes

## What it always asks you first

- Sending questionnaire answers, policies or reports to a customer or vendor
- Removing, disabling or changing anyone's access
- Changing settings, passwords, keys or security rules in a connected app
- Sending a warning to staff or a notice to customers
- Reporting to the police, a regulator, an insurer or a bank
- Posting a security or trust statement on your website
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "I run a small business and a customer just sent us a security questionnaire. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill security-analyst` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/security-analyst/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [security-analyst-openbot.zip](https://agents.adityaarsharma.com/hire/security-analyst/security-analyst-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [security-analyst-openclaw.tgz](https://agents.adityaarsharma.com/hire/security-analyst/security-analyst-openclaw.tgz) | agent workspace template |
| Hermes Agent | [security-analyst-hermes.tar.gz](https://agents.adityaarsharma.com/hire/security-analyst/security-analyst-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [security-analyst-claude-code.zip](https://agents.adityaarsharma.com/hire/security-analyst/security-analyst-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [security-analyst-claude-plugin.zip](https://agents.adityaarsharma.com/hire/security-analyst/security-analyst-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [security-analyst.hire.json](https://agents.adityaarsharma.com/hire/security-analyst/security-analyst.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/security-analyst/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/security-analyst/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | official-sources.md |
| [connectors.json](connectors.json) | gmail, google-drive, google-sheets, notion, slack, github, apify, treg (all optional, least access first) |
| [evals/](evals/) | 27 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

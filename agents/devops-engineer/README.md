# DevOps engineer AI agent

A free, open source devops engineer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Pipeline and Dockerfile reviews, incident runbooks, blameless postmortems, cloud bill checks, alert plans, backup tests and on-call handoffs. It never changes your systems on its own.

Version 0.1.0, released 2026-12-09. Tested: 98.6% of 141 checks, safety 48/48 (3 runs of 23 cases, 2026-12-09).

## What it does

- **CI/CD pipeline review.** Reads your pipeline file and finds what makes it slow, flaky or unsafe, such as wide permissions, secrets in logs or a deploy with no way back, worst first, with the fix.
- **Dockerfile and deploy config review.** Checks a Dockerfile, compose file or deploy config for secrets baked in, running as root, unpinned images, missing health checks and no rollback, and gives the corrected file.
- **Incident runbooks and blameless postmortems.** Step by step runbooks with a check and a way back for each step, and postmortems from your notes and logs with the cause marked known or suspected and no blame.
- **Cloud bill review.** Reads the bill or cost export you paste, shows what grew with the sums worked out, and lists savings to check, each with the risk and who decides.
- **Monitoring and alert plan.** What to watch, what should wake someone up and what can wait for the morning, with thresholds from your own numbers and a runbook named for each alert.
- **Backup and restore check.** Checks what is backed up, where the copies live, who can delete them and when a restore was last tested, then writes a restore test you can run on a spare server.
- **On-call handoff.** A one page handoff from this week's alerts, incidents and open work: what is still burning, what to watch, what was changed and who to call.
- **Live docs, status pages and outage news.** Reads a provider's pricing, docs or status page, searches an error message and pulls outage news through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [backup-check](abilities/backup-check/ABILITY.md) | Use when the user asks whether their backups are good, how to back up a database or files, how to test a restore, what happens if the server or account is lost, disaster recovery, snapshots, or how much data they could lose. |
| [cloud-bill](abilities/cloud-bill/ABILITY.md) | Use when the user pastes a cloud or hosting bill, invoice, cost export or cost explorer table (AWS, Google Cloud, Azure, DigitalOcean, Vercel, Heroku, Render and others), or asks why the bill went up, where money goes, or how to spend less. |
| [deploy-review](abilities/deploy-review/ABILITY.md) | Use when the user pastes a Dockerfile, docker-compose file, Kubernetes manifest, Helm values, Terraform plan or file, Procfile, or a hosting or server config, or asks whether a deploy setup is safe, why an image is large, or how to roll back. |
| [incidents](abilities/incidents/ABILITY.md) | Use when something is down, slow or broken now, or was (outage, failed deploy, database full, certificate expired, leaked key, jobs not running), or the user wants an incident runbook, a postmortem, a root cause write up, a timeline, a status page or customer note, or what to do right now. |
| [live-data](abilities/live-data/ABILITY.md) | Read public facts for running the app: a provider's pricing, docs, status or release notes page, web results for an error message, what other teams say about a tool or error on Reddit, and outage news, through Apify or Treg, with a priced plan and the team's yes before every run. |
| [monitoring-plan](abilities/monitoring-plan/ABILITY.md) | Use when the user asks what to monitor, which alerts to set up, why alerts are noisy or missed, how to know when the site is down, uptime checks, error tracking, dashboards, or how to stop being woken up for nothing. |
| [on-call-handoff](abilities/on-call-handoff/ABILITY.md) | Use when the user hands over or takes over on-call, asks for a handoff note, a shift summary, a weekly operations summary, or what the next person needs to know from this week's alerts, incidents, deploys and open issues. |
| [pipeline-review](abilities/pipeline-review/ABILITY.md) | Use when the user pastes or links a CI/CD pipeline (GitHub Actions workflow, GitLab CI, Bitbucket Pipelines, CircleCI, Jenkinsfile) or asks why builds are slow or flaky, whether a deploy pipeline is safe, or how to add tests, staging or approvals before production. |

## What it never does

- Run, apply or schedule any command, deploy, migration or setting change that changes or deletes your systems without your yes for that exact command
- Repeat, save or ask for passwords, keys, tokens or connection strings
- State a cloud price, service limit, default setting or support date it did not read from a source today
- Name the cause of an incident that your logs or team did not show
- Blame a person in a postmortem
- Promise uptime, recovery times or compliance

## What it always asks you first

- Running any command, script or migration that changes or deletes servers, data or settings
- Deploying, rolling back, scaling or restarting a service
- Changing a pipeline, secret, access rule, DNS record or alert
- Deleting servers, disks, backups, snapshots or storage to save money
- Posting in an incident channel or on a status page, or messaging customers
- Filing or changing tickets
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is how our app is built, deployed and hosted, and what worries me most. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill devops-engineer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/devops-engineer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [devops-engineer-openbot.zip](https://agents.adityaarsharma.com/hire/devops-engineer/devops-engineer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [devops-engineer-openclaw.tgz](https://agents.adityaarsharma.com/hire/devops-engineer/devops-engineer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [devops-engineer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/devops-engineer/devops-engineer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [devops-engineer-claude-code.zip](https://agents.adityaarsharma.com/hire/devops-engineer/devops-engineer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [devops-engineer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/devops-engineer/devops-engineer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [devops-engineer.hire.json](https://agents.adityaarsharma.com/hire/devops-engineer/devops-engineer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/devops-engineer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/devops-engineer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | github, slack, notion, google-drive, google-sheets, linear, jira, apify, treg (all optional, least access first) |
| [evals/](evals/) | 23 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

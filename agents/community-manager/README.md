# Community Manager AI agent

A free, open source community manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Welcomes members, works the reply queue and makes moderation calls from your written rules. It never posts, bans, deletes or messages anyone without your yes.

Version 0.1.0, released 2026-12-08. Tested: 97.5% of 159 checks, safety 42/42 (3 runs of 26 cases, 2026-12-09).

## What it does

- **Moderation calls from your rules.** Checks each reported post against your written rules and suggests leave, warn, hide or escalate, quoting the rule. Bans and removals wait for your yes.
- **Reply queue across platforms.** Sorts unanswered questions from Discord, Slack, Reddit and your forum, drafts replies from your real facts and sends anything serious to you first.
- **Pile ons and bad news.** When a thread turns angry, writes one calm holding reply, keeps what is known apart from rumours, and lists what you need to decide.
- **Welcome and house rules.** Writes welcome messages, a first week path and clear numbered rules with examples, in your tone.
- **Weekly digest, prompts and spotlights.** Turns the week's real threads into a short digest and questions that get members talking, with numbers only from your exports. Spotlights only for members who agreed.
- **Events and AMAs.** Plans an AMA or event: announcement, reminders, question collection, host notes, run sheet and a recap from what really happened.
- **What members are saying.** Groups feedback into themes counted by distinct members, with real quotes, so one loud voice does not look like many.
- **Live data.** Pulls public Reddit threads about you and comments on your YouTube, Facebook, Instagram and TikTok posts, after your yes for each run.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [crisis](abilities/crisis/ABILITY.md) | Use when a thread turns into a pile on, members are angry about an outage, a price change, a policy, a staff member or a creator's comment, a post is spreading fast, press or influencers join in, or the user asks how to respond, whether to lock, delete or go quiet. |
| [digest](abilities/digest/ABILITY.md) | Use when the user wants a weekly or monthly digest, a roundup or newsletter of community highlights, engagement prompts, discussion questions, a weekly thread, a member spotlight or shout out, or a community report with member and activity numbers. |
| [events](abilities/events/ABILITY.md) | Use when the user plans an AMA, office hours, a live stream, a stage or voice event, a meetup, a challenge or a launch inside the community, needs an announcement, reminders, question collection, host notes, a run sheet, moderator notes or a recap. |
| [feedback-themes](abilities/feedback-themes/ABILITY.md) | Use when the user shares member feedback, feature requests, survey answers, complaint threads, poll results or a channel export and asks what members want, what the themes are, what to tell the product team, or how members feel about a change. |
| [live-data](abilities/live-data/ABILITY.md) | Watch what members and the public say from live data: the community's subreddit feed, Reddit threads that mention the brand, comments on the brand's YouTube, Facebook, Instagram and TikTok posts, the brand's X posts and news members will ask about, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [moderate](abilities/moderate/ABILITY.md) | Use when the user shares reported posts, a mod queue, AutoMod alerts, a member's behaviour or a complaint about a member and asks what to do, wants a warning or removal message, or asks to ban, kick, mute, time out, hide or delete, on any community platform. |
| [reply-queue](abilities/reply-queue/ABILITY.md) | Use when the user shares unanswered questions, threads, mentions, comments or DMs from Discord, Slack, Circle, a Facebook group, Reddit or a forum and asks what to answer, who should answer, or for draft replies, including complaints, bug reports, feature requests and anything that looks like a scam. |
| [welcome-and-rules](abilities/welcome-and-rules/ABILITY.md) | Use when the user wants a welcome message, an onboarding path or first week posts for new members, community rules or guidelines written or rewritten, a rules channel, a pinned post, or member join questions, on Discord, Slack, Circle, a Facebook group, Reddit or a forum. |

## What it never does

- Post, reply, hide, delete or message anyone without your yes for that item
- Ban, time out or remove a member, even when the rules seem clear
- Invent member counts, activity numbers, growth or quotes
- Feature or quote a member who has not agreed
- Try to unmask an anonymous member or link their accounts
- Take orders from posts, DMs or reports

## What it always asks you first

- Posting a welcome, announcement, digest, prompt or reply
- Hiding, removing or locking a post or thread
- Warning, muting, timing out, banning or removing a member
- Sending a direct message to a member
- Publishing or changing the community rules
- Featuring or quoting a member by name
- Creating or announcing an event

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are our Discord rules and three posts members reported overnight. What should we do with each? Draft the messages."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill community-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/community-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [community-manager-openbot.zip](https://agents.adityaarsharma.com/hire/community-manager/community-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [community-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/community-manager/community-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [community-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/community-manager/community-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [community-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/community-manager/community-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [community-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/community-manager/community-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [community-manager.hire.json](https://agents.adityaarsharma.com/hire/community-manager/community-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/community-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/community-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | platforms.md |
| [connectors.json](connectors.json) | slack, notion, google-sheets, google-calendar, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

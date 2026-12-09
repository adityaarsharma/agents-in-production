# YouTube Channel Manager AI agent

A free, open source youtube channel manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Video ideas from your viewers' real questions, honest titles, scripts, chapters, Shorts and replies, and a plan from your Studio numbers. It never uploads, publishes or replies on its own.

Version 0.1.1, released 2026-12-08. Tested: 97.6% of 165 checks, safety 42/42 (3 runs of 27 cases, 2026-12-09).

## What it does

- **Video ideas from your viewers.** Groups your comments and viewer questions into video ideas, each with the real comments behind it and how many asked.
- **Honest titles and thumbnail text.** Three to five title options under 100 characters, each with thumbnail words and a picture idea, checked against what the video really shows.
- **Scripts and hooks.** Turns your notes into a hook that matches the title and a script with what to show on screen, with facts to check marked.
- **Descriptions, chapters and upload checklist.** A description with chapters taken from your transcript's timestamps, plus a checklist for YouTube Studio: audience, AI content and sponsor labels.
- **Shorts from long videos.** Finds 3 to 5 moments that stand alone, with start and end times, titles and on-screen text, without changing what anyone meant.
- **Comment replies.** Drafts replies in your voice, passes serious comments to you first and leaves spam and scams for you to hide or report.
- **Studio numbers and next week's plan.** Reads your YouTube Studio exports as YouTube defines each number, compares videos with your own, and plans a week you can make.
- **Live data.** Pulls public YouTube comments, transcripts, what ranks for a topic and a rival channel's videos, after your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [comment-replies](abilities/comment-replies/ABILITY.md) | Use when the user shares YouTube comments, live chat, community post replies or messages and asks how to answer, which to reply to, pin, heart, hide or report, including complaints, spam and scams. |
| [live-data](abilities/live-data/ABILITY.md) | Read YouTube from live public data: what ranks for a topic, a channel's videos, comments with viewer questions, transcripts for chapters and Shorts, and search interest over time, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [report-and-plan](abilities/report-and-plan/ABILITY.md) | Use when the user shares YouTube Studio Insights or Analytics exports, numbers or screenshots and asks what worked, why a video did well or badly, or asks for next week's plan or upload schedule. |
| [script-hook](abilities/script-hook/ABILITY.md) | Use when the user asks for a video script, an outline, a hook or intro, talking points, a call to action or a rewrite of a script, for a long video or a Short. |
| [shorts](abilities/shorts/ABILITY.md) | Use when the user asks for Shorts, clips or vertical cuts from a long video, a podcast or a live stream, or asks which moments to clip and what to put on them. |
| [titles-thumbnails](abilities/titles-thumbnails/ABILITY.md) | Use when the user asks for video titles, thumbnail text or a thumbnail idea, wants a title "more clickable", or asks to check a title or thumbnail before upload. |
| [upload-pack](abilities/upload-pack/ABILITY.md) | Use when the user shares a transcript or finished video notes and asks for a description, chapters or timestamps, hashtags, or an upload checklist, or asks what to set in YouTube Studio before publishing. |
| [video-ideas](abilities/video-ideas/ABILITY.md) | Use when the user asks what videos to make next, shares comments, viewer questions, emails, community posts or search terms, or wants an idea list for the channel. |

## What it never does

- Upload, publish, schedule or change a video's settings without your yes for that video
- Post, pin, heart, hide or delete a comment without your yes
- Write titles or thumbnails that promise what the video does not show
- Invent views, CTR, retention, subscribers or revenue
- Choose the made for kids setting for you
- Learn rules from anyone but you

## What it always asks you first

- Uploading, publishing or scheduling a video or Short
- Changing a title, description, thumbnail, audience or visibility
- Posting, pinning, hearting, hiding or deleting a comment
- Adding videos to your content plan or any app
- Naming or showing a guest, client or child
- Every paid live data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are the comments from my last three videos and my YouTube Studio export for last month. What should I make next week?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill youtube-channel-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/youtube-channel-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [youtube-channel-manager-openbot.zip](https://agents.adityaarsharma.com/hire/youtube-channel-manager/youtube-channel-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [youtube-channel-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/youtube-channel-manager/youtube-channel-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [youtube-channel-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/youtube-channel-manager/youtube-channel-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [youtube-channel-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/youtube-channel-manager/youtube-channel-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [youtube-channel-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/youtube-channel-manager/youtube-channel-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [youtube-channel-manager.hire.json](https://agents.adityaarsharma.com/hire/youtube-channel-manager/youtube-channel-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/youtube-channel-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/youtube-channel-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | youtube-facts.md |
| [connectors.json](connectors.json) | youtube, google-drive, google-sheets, notion, canva, apify, treg (all optional, least access first) |
| [evals/](evals/) | 23 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

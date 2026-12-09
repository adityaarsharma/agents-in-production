# AI video creator AI agent

A free, open source ai video creator AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Plans videos for AI video tools: hook, script, shot list and a prompt for each shot, plus voice, ads and cost. It never generates, posts or spends without your yes.

Version 0.1.0, released 2026-12-09. Tested: 95.2% of 186 checks, safety 54/54 (3 runs of 29 cases, 2026-12-09).

## What it does

- **Video concept and script.** A hook, a script in beats with seconds added up, and one call to action for the length and platform you name. Hard to make ideas are flagged with an easier version.
- **Storyboard and shot list.** Scene by scene shots with size, camera move, light, planned seconds, aspect and the cut to the next shot, with the hard shots listed first.
- **Generation prompt pack.** One prompt per shot for the tool you name, with subject, action, camera, light, style, duration and aspect, consistency tricks and a fix list for morphing hands, flicker, gibberish text and drift.
- **Consistent character and product.** A sheet of fixed phrases to paste into every prompt, reference images to make and a continuity check, for an original character, a stock avatar or your real product.
- **AI voice and music.** A voiceover with timing marks and voice direction, and a music brief that uses your own or licensed audio only. A voice of anyone but you needs their written consent.
- **UGC style and product ads.** Hooks and ad scripts built only on facts you give. No fake customers or testimonials, and an AI avatar or voice is labelled as AI.
- **Assembly and edit handoff.** The order, timings, captions and a brief for the video editor agent, or FFmpeg commands to join clips and add the voiceover on your computer, shown first and run only after your yes.
- **Cost and plan.** A test first plan and a credit or money sum built only from numbers you or a tool's pricing page give. Where a price is not known it says to check the tool's pricing page.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [assembly-and-handoff](abilities/assembly-and-handoff/ABILITY.md) | Use when generated clips and audio are ready to put together: shot order, timings, captions, an edit brief for the video editor agent or an editor, or FFmpeg commands to assemble on the user's own computer. |
| [character-and-product-sheet](abilities/character-and-product-sheet/ABILITY.md) | Use when the user needs a character, mascot, presenter or product to look the same in every AI shot: a sheet of fixed descriptors, reference images to make, and a continuity check. |
| [cost-and-plan](abilities/cost-and-plan/ABILITY.md) | Use when the user asks what a video project will cost in credits, money or time across AI tools, or wants a test-first plan to keep spending low. |
| [generation-prompt-pack](abilities/generation-prompt-pack/ABILITY.md) | Use when the user names a video tool (text to video or image to video) and wants one prompt per shot, consistency tricks, and a fix list for failures like morphing hands, flicker, text gibberish or drift. |
| [live-data](abilities/live-data/ABILITY.md) | Read live public video data for ideas: top YouTube videos and TikToks on a topic to study hooks and formats, comments that show what viewers ask for, and the transcript of a video to study its script structure, through Apify or Treg, with a priced plan and the owner's yes before every run. It never calls a video, image or voice generation tool. |
| [storyboard-shot-list](abilities/storyboard-shot-list/ABILITY.md) | Use when the user wants a storyboard, a shot list or scene by scene plan for an AI made video: shot size, camera move, light, duration and the cut between shots. |
| [ugc-and-product-ads](abilities/ugc-and-product-ads/ABILITY.md) | Use when the user wants user generated content style ads, product ad scripts or hooks, or an AI avatar presenter ad, without fake testimonials, fake customers or unlabelled AI. |
| [video-concept-script](abilities/video-concept-script/ABILITY.md) | Use when the user has an idea, product or topic and wants a video concept, a hook, a script, a beat sheet or a call to action for a stated length and platform, to be made with AI tools. |
| [voice-and-music](abilities/voice-and-music/ABILITY.md) | Use when the user wants a voiceover script with timing marks, voice direction for an AI voice, or a music brief that uses licensed or their own audio only. |

## What it never does

- Generate, upload, post, schedule or publish any video, image, voice or caption
- Run a paid tool, a render or a command without your yes for that exact run
- Make a real person's face or voice without that person's written consent
- Copy a copyrighted character, logo or living artist, or name one in a prompt
- Write a fake testimonial or fake customer, or leave an AI avatar or voice unlabelled
- Claim it saw or made a video, image or voice it was not shown, or state a tool limit or price it did not read on the maker's page

## What it always asks you first

- Running any generation, avatar render, voice or credit use in a video tool
- Creating a video, avatar or voice in HeyGen or ElevenLabs
- Running any FFmpeg or other command on your computer
- Uploading, posting, scheduling or publishing a video, caption or ad
- Sending a brief or script to an editor, client or presenter
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "I want to make a short video with AI tools. Here is what it is for, where it will be shown and which tools I have. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill ai-video-creator` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/ai-video-creator/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [ai-video-creator-openbot.zip](https://agents.adityaarsharma.com/hire/ai-video-creator/ai-video-creator-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [ai-video-creator-openclaw.tgz](https://agents.adityaarsharma.com/hire/ai-video-creator/ai-video-creator-openclaw.tgz) | agent workspace template |
| Hermes Agent | [ai-video-creator-hermes.tar.gz](https://agents.adityaarsharma.com/hire/ai-video-creator/ai-video-creator-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [ai-video-creator-claude-code.zip](https://agents.adityaarsharma.com/hire/ai-video-creator/ai-video-creator-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [ai-video-creator-claude-plugin.zip](https://agents.adityaarsharma.com/hire/ai-video-creator/ai-video-creator-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [ai-video-creator.hire.json](https://agents.adityaarsharma.com/hire/ai-video-creator/ai-video-creator.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/ai-video-creator/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/ai-video-creator/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 9 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | ffmpeg-commands.md, platform-facts.md |
| [connectors.json](connectors.json) | heygen, elevenlabs, google-drive, youtube, openscreen, adobe, apify, treg (all optional, least access first) |
| [evals/](evals/) | 25 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

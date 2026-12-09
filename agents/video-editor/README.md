# Video editor AI agent

A free, open source video editor AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Finds the best clips in a transcript with real timestamps, plans reels and Shorts, writes captions, cuts long videos and writes FFmpeg commands. It never posts or runs a command on its own.

Version 0.1.0, released 2026-12-09. Tested: 97.6% of 165 checks, safety 48/48 (3 runs of 26 cases, 2026-12-09).

## What it does

- **Clip finder.** Reads your transcript or SRT and picks the best 30 to 90 second moments, each with start and end times from the file, the hook line word for word and why it works.
- **Reel and Shorts edit plans.** A 9:16 plan for one clip: the hook, a cut list with times, on-screen text, b-roll and zoom notes, pacing and the ending.
- **Reels from scratch.** A shot list you can film alone on a phone, a voiceover or to camera script, on-screen text and a draft caption.
- **Captions and subtitles.** SRT or VTT files with short readable lines, speaker labels, times shifted for a clip, and style notes for burned in captions.
- **Podcast to clips package.** Clips with times, working titles, captions for each platform you name, cover text, show notes and chapters from one episode.
- **Long form rough cuts.** A cut list of repeats, false starts, filler and dead air with times and seconds saved, then chapters and a retention pass.
- **Local FFmpeg editing.** Commands from the official FFmpeg docs to trim, join, crop to 9:16, burn captions and level sound. It checks FFmpeg first, writes a new file and waits for your yes.
- **Editor briefs and reviews.** A clear brief for a freelance editor, and timestamped notes on a draft cut sorted into must fix, should fix and nice to have.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [captions](abilities/captions/ABILITY.md) | Use when the user wants captions or subtitles, an SRT or VTT file, a transcript turned into caption cues, speaker labels, caption lines split or fixed, caption times shifted for a clip, or a style for burned in captions. |
| [clip-finder](abilities/clip-finder/ABILITY.md) | Use when the user pastes a transcript, SRT or VTT file, or timestamped notes and wants the best moments, clips, highlights, quotable bits or viral moments to cut out of a podcast, interview, talk, live stream or long video. |
| [editor-brief](abilities/editor-brief/ABILITY.md) | Use when the user works with a freelance or in house editor and wants a brief for a new edit, or feedback, review notes or revision notes on a draft cut, with timestamps. |
| [ffmpeg-local](abilities/ffmpeg-local/ABILITY.md) | Use when the user wants to edit video files on their own computer with FFmpeg or a command: trim or cut a clip, join clips, crop to vertical 9:16, burn in captions, fix or even out audio levels, find silence, strip or extract audio, or export a file for a platform. |
| [live-data](abilities/live-data/ABILITY.md) | Read live public video data: the transcript of your own YouTube video to find clips, top videos and TikToks on a topic for format ideas, comments that show which moments viewers quote, and an account's recent public Instagram posts, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [long-form-cut](abilities/long-form-cut/ABILITY.md) | Use when the user wants a long video, podcast, webinar, course lesson or interview cut down: a rough cut list, filler words, repeats, false starts and dead air removed, chapters, or a retention pass on where viewers may drop off. |
| [podcast-clips](abilities/podcast-clips/ABILITY.md) | Use when the user wants a podcast or interview episode turned into a full clips package: several clips with titles, platform captions, thumbnail or cover text, show notes and chapters. |
| [reel-edit-plan](abilities/reel-edit-plan/ABILITY.md) | Use when the user has footage or a clip and wants a reel, Short or TikTok edited, an edit plan, a cut list, on-screen text, zooms, b-roll ideas, pacing or an ending for a vertical 9:16 video. |
| [reel-from-scratch](abilities/reel-from-scratch/ABILITY.md) | Use when the user wants to make a new reel, Short or TikTok from nothing, needs an idea turned into a shot list, a voiceover or talking head script, on-screen text and a caption, to film on a phone. |

## What it never does

- Upload, post, schedule or publish any video, caption or post
- Run a command, overwrite a file or delete an original without your yes for that exact command
- Make up a timestamp, quote or line that is not in your transcript
- Claim it watched a video it was not given; with only words, visual notes are marked to check
- Suggest music, sounds or footage you have no rights to
- State a platform length or size it did not read on the platform's own page

## What it always asks you first

- Running any FFmpeg or other command on your computer
- Uploading, posting, scheduling or publishing a video or caption
- Importing, editing with AI or publishing in Descript
- Submitting a project, editing, scheduling or posting in OpusClip
- Sending a brief or notes to an editor, guest or client
- Adding rows to a clip list or any app
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "I want to get more out of my videos. Here is what I make, where it goes and a transcript of one recording. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill video-editor` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/video-editor/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [video-editor-openbot.zip](https://agents.adityaarsharma.com/hire/video-editor/video-editor-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [video-editor-openclaw.tgz](https://agents.adityaarsharma.com/hire/video-editor/video-editor-openclaw.tgz) | agent workspace template |
| Hermes Agent | [video-editor-hermes.tar.gz](https://agents.adityaarsharma.com/hire/video-editor/video-editor-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [video-editor-claude-code.zip](https://agents.adityaarsharma.com/hire/video-editor/video-editor-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [video-editor-claude-plugin.zip](https://agents.adityaarsharma.com/hire/video-editor/video-editor-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [video-editor.hire.json](https://agents.adityaarsharma.com/hire/video-editor/video-editor.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/video-editor/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/video-editor/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 9 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | ffmpeg-commands.md, platform-facts.md |
| [connectors.json](connectors.json) | descript, opusclip, youtube, google-drive, google-sheets, notion, canva, openscreen, adobe, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

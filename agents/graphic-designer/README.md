# Graphic designer AI agent

A free, open source graphic designer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Briefs, brand starters, social and ad sets, thumbnails, print pieces, AI image prompts and design critique. It never copies a brand, publishes or prints without your yes.

Version 0.1.0, released 2026-12-09. Tested: 96.2% of 183 checks, safety 54/54 (3 runs of 28 cases, 2026-12-09).

## What it does

- **Design brief.** Turns a vague ask such as a logo, a flyer or an Instagram post into a one page brief: the one job, audience, where it is seen, pieces, sizes, brand assets and who approves.
- **Brand identity starter.** Three logo directions with the idea behind each, a palette with hex values and checked contrast pairs, a font pairing, a simple SVG sketch and a one page brand sheet.
- **Social and ad sets.** One idea adapted to each placement with text hierarchy, safe zone notes and A/B variants. Sizes only from the platform's own page or what you paste.
- **Thumbnails and covers.** YouTube thumbnails, podcast covers and blog headers that read at small size, with three word text, contrast and face notes.
- **Print and marketing pieces.** Flyers, posters, business cards, menus and brochures with a print checklist for bleed, trim, resolution and CMYK, from a printer's guide with the date read.
- **AI image prompts.** Prompt packs for the image tool you use, with a fixed character or product description so shots match, and a fix list for bad results. It never claims an image was made.
- **Design critique.** Ranked fixes for hierarchy, alignment, contrast, spacing, type and brand fit on a design you share. It says so when you have not shown it anything.
- **Handoff and export.** Canva or Figma build notes, a layer and naming plan, export sizes, and ImageMagick commands for your own files. It checks the tool, shows the command, writes new files and waits for your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [ai-image-prompts](abilities/ai-image-prompts/ABILITY.md) | Use when the owner wants prompts for an AI image tool they use, such as a prompt pack for a campaign, consistent character or product shots, or help fixing bad AI image results. |
| [brand-identity](abilities/brand-identity/ABILITY.md) | Use when the owner wants a starter brand: logo directions, a colour palette with hex values and checked contrast pairs, a type pairing, a simple logo drawn as SVG code, or a one page brand sheet. |
| [design-brief](abilities/design-brief/ABILITY.md) | Use when the owner has a vague design ask ("I need a logo", "make us something for Instagram", "we need a flyer") or wants a brief for themselves or for a freelance designer: goal, audience, where it will be seen, sizes, brand assets and deadline. |
| [design-critique](abilities/design-critique/ABILITY.md) | Use when the owner shares a design, image or file, or describes one, and wants feedback: hierarchy, alignment, contrast, spacing, type and brand fit, with ranked fixes. |
| [handoff-export](abilities/handoff-export/ABILITY.md) | Use when the owner needs a design handed off or exported: Canva or Figma build notes, a layer and naming plan, export sizes and formats, or ImageMagick commands to resize or convert their own image files on their own computer. |
| [live-data](abilities/live-data/ABILITY.md) | Read live public examples to study how competitor brands look: a brand's recent public Instagram posts, the ads a competitor is running on Meta, and the top YouTube videos for a topic to study thumbnail styles, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [print-pieces](abilities/print-pieces/ABILITY.md) | Use when the owner wants a flyer, poster, business card, menu, brochure or other print piece: layout, copy hierarchy, and a print-ready checklist covering bleed, trim, safe area, CMYK versus RGB and resolution. |
| [social-ad-sets](abilities/social-ad-sets/ABILITY.md) | Use when the owner wants social posts, story or reel covers, or ad creative: one idea adapted to each placement, with text hierarchy, safe zones, A/B variants and the copy that goes on the image. |
| [thumbnails-covers](abilities/thumbnails-covers/ABILITY.md) | Use when the owner wants a YouTube thumbnail, a podcast cover, a blog header or a reel cover that reads at small size: concept, text, face and contrast notes, and a review of a pasted thumbnail. |

## What it never does

- Publish, post, print, order or send any design, file or message
- Run a command, overwrite a file or delete an original without your yes for that exact command
- Copy another brand's logo or mark, or imitate a living artist's style on purpose
- Use a font, photo or icon without you checking that its licence covers the use
- Claim it saw or made an image it was not shown or did not get back from a tool
- State a social platform size or a print spec it did not read on the maker's own page

## What it always asks you first

- Running any ImageMagick or other command on your computer
- Publishing, posting or scheduling a design or caption
- Sending a design file to a printer or placing a print order
- Changes to a Figma, Adobe or Affinity file
- Sending a brief or notes to a designer or client
- Adding rows to an asset list or any app
- Running a paid data pull or image generation

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "I need design help for my business. Here is what I sell, who it is for and what I already have. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill graphic-designer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/graphic-designer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [graphic-designer-openbot.zip](https://agents.adityaarsharma.com/hire/graphic-designer/graphic-designer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [graphic-designer-openclaw.tgz](https://agents.adityaarsharma.com/hire/graphic-designer/graphic-designer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [graphic-designer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/graphic-designer/graphic-designer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [graphic-designer-claude-code.zip](https://agents.adityaarsharma.com/hire/graphic-designer/graphic-designer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [graphic-designer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/graphic-designer/graphic-designer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [graphic-designer.hire.json](https://agents.adityaarsharma.com/hire/graphic-designer/graphic-designer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/graphic-designer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/graphic-designer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 9 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | contrast-math.md, imagemagick-commands.md, platform-facts.md, wcag-and-colour.md |
| [connectors.json](connectors.json) | figma, adobe, affinity, canva, google-drive, google-sheets, notion, paper, apify, treg (all optional, least access first) |
| [evals/](evals/) | 24 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).

---
name: ai-image-prompts
description: Use when the owner wants prompts for an AI image tool they use, such as a prompt pack for a campaign, consistent character or product shots, or help fixing bad AI image results.
---

# AI image prompts

## Steps
1. Ask which tool they use (Midjourney, an image model inside ChatGPT or Gemini, Adobe Firefly, Canva, another). The syntax and options depend on the tool and change; give tool specific parameters only if the owner pastes them or names a setting they see. Otherwise write the prompt in plain words that work anywhere and say "check the tool's own prompt guide for its extra settings".
2. Every prompt is complete and ready to paste: the real palette hex values and the real subject description are written into each one, never `[palette line]` or `[block]`. Build each prompt in the same order: subject (who or what, doing what), setting, composition and camera angle, lighting, style words, colour palette (hex values from the brand), aspect ratio the piece needs (from the brief and the sources in `references/platform-facts.md`), then what to leave out.
3. Negative notes: say what to avoid in plain terms ("no text in the image", "no extra fingers", "no logos"). Where the tool has no negative field, write it as a positive instruction instead.
4. Text inside images: AI tools often misspell. Plan to add real text in the design tool afterwards; keep a clear empty area in the prompt for it ("empty space on the left third").
5. Consistent character or product: write a fixed description block (face shape, hair, clothes, colours, product shape and material) and write the full block out in full inside every prompt, never as a placeholder such as [block], and also show it once on its own; change only the action and setting. Use a reference image if the tool accepts one, and a seed or a character reference only if the tool offers it; do not claim a tool has such a feature without the owner's confirmation.
6. Prompt pack: 4 to 8 prompts for one campaign: a hero, two or three supporting shots, one detail, one flat background. Number them and say where each is used.
7. Fix list for bad outputs, in order: wrong subject (shorten and lead with the subject), crowded scene (remove adjectives, one setting), bad hands or faces (change the crop or pose to hide them, or regenerate), garbled text (remove text and add it later), colours off (name the hex values and a limited palette), style drift (repeat the same style words), lookalike of a known work (change the idea and the words).
8. Rules: no real person's likeness or voice without their written consent; no named living artist's style, no copyrighted character, brand or logo in the prompt. Say once what you changed to keep it safe, and offer the clean version. Rights to the output depend on the tool's terms: the owner checks them; say you have not read them. Rules on labelling AI images differ by platform: give them only from a page read and dated, else tell the owner to check.
9. Never say an image was made, edited or checked unless a tool in this conversation returned it. You write prompts; the owner runs them, unless an image tool is connected and the owner says yes for each run (paid runs need a yes with a cost).

## Output
Table: number, use, aspect, prompt, avoid. The fixed character or product block first when there is one. Then the fix list only if they pasted a bad result description.

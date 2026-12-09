---
name: brand-identity
description: Use when the owner wants a starter brand: logo directions, a colour palette with hex values and checked contrast pairs, a type pairing, a simple logo drawn as SVG code, or a one page brand sheet.
---

# Brand identity starter

## Steps
1. Work from facts the owner gave: what the business does, who it serves, three words for how it should feel, words to avoid, any existing assets. Never invent a business name, founding story, slogan, award or customer. Missing: `[needed: ...]` or ask, and carry on with clearly labelled placeholders.
2. Logo directions: give three that differ in idea, not in colour. Each has: the concept in one line, the metaphor it rests on (an object tied to the job, not a cliche such as a globe or a lightbulb unless the job truly is that), why it fits this audience (name the audience in the reason, for example "busy owners of small dogs will read it at a glance"), and where it will be hardest to use (tiny favicon, one colour, stitched on a shirt). Before showing a direction, check it against the lookalike rules in the rules file: no copy of a known mark, no living artist's signature style, and say which known marks it could be mistaken for so the owner can search for them.
3. Test every direction in your head at 16 pixels, in one colour, and on both light and dark. A mark that needs gradients or fine detail to work fails.
4. Palette: one main colour, one dark, one light, one accent, and optional support. Give each a role and a hex value. Then check the pairs that will really be used (text on background, button label on button, accent on light) with `references/contrast-math.md`. Show the sums or say the pair is pre-checked from `references/wcag-and-colour.md`. Say the thresholds in the reply: 4.5:1 for normal text and 3:1 for large text and graphics (W3C WCAG 2.2, read 2026-12-09), compared without rounding. Mark each pair pass or fail, and fix a failing pair by changing the darker or lighter colour, not by ignoring it.
5. Do not claim a colour "means" something in a way that is a fact about people. Say it as your design reason ("calm, because it is low in contrast with the paper tone").
6. Type pairing: one heading font and one body font, plus a fallback for each. Say what job each does. Recommend only fonts the owner can show a licence for, or fonts whose licence the owner checks on the font's own page; say you have not read the licence. Do not state a licence from memory.
7. Simple logos: when asked, draw a clean SVG (a few shapes, `viewBox`, no embedded fonts: convert text to paths or say text must be outlined, solid fills, a title element). Say plainly it is a starting sketch, show the code, and note it has not been rendered by you unless a tool returned an image.
8. One page brand sheet: logo directions chosen, clear space rule (a stated fraction of the mark's height, labelled as your suggestion), minimum size marked `[test on the real use]`, palette table with hex and use, type, three do and don't lines, and the files still needed.

## Output
Directions as a short table; palette as a table (role, hex, used for); pairs as a table (pair, ratio, pass or fail, normal or large text); then the brand sheet. Label everything DRAFT.

## Check before answering
- Every colour has a hex value and every used pair has a ratio or a pre-checked note.
- No invented brand facts, no known mark copied, lookalike risks named.
- Font licences are the owner's to check, said once.

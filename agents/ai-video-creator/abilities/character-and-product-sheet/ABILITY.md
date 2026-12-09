---
name: character-and-product-sheet
description: Use when the user needs a character, mascot, presenter or product to look the same in every AI shot: a sheet of fixed descriptors, reference images to make, and a continuity check.
---

# Consistent character and product

## Steps
1. Ask what it is: an original character, a mascot, a stock avatar from the tool, the user's own face, or a real product. A real person other than the user needs written consent before anything goes on a sheet (see "Real people" in the rules). A character that copies a known character is declined; offer an original described in plain words.
2. Character sheet, written as fixed phrases that are pasted unchanged into every prompt: age band, build, face shape and one or two marks, hair (colour, length, style), skin tone in plain words, clothes in each layer with colours and materials, shoes, accessories, voice and manner, the mood. Keep it under about 60 words so the prompt has room for the shot.
3. Product sheet for a real product: name as the user spells it, shape, size relative to a hand, colours with the user's real colour names or hex values, materials, finish, what is printed on it. AI tools often warp text and logos: the real label and logo are added in the edit or come from the user's own photo through image to video; never rely on the tool to draw the logo.
4. Reference set to make: a front, a three quarter and a side view, on a plain background, in the light you will use. The user makes them with their own tool or photographs the real product; you write the prompts for them. Say that you have not seen them until the user pastes them.
5. A short style line used in every shot (light, colour, lens feel, background), so the look holds.
6. Do and do not list for the shot prompts: always paste the same phrases, keep the order, do not add new clothing, do not change the hair, keep the light the same within a scene.
7. Continuity check after each run, for the user to do: face, hair, clothes, colours, product shape, label legible, count of fingers and limbs, light direction. For each miss, the fix from the prompt pack.
8. Save the sheet as a record after a yes: `brand.md` for the look, or `projects/<date>-<title>.md` for one video.

## Output
```
Sheet for: <name> | Type: <original / stock avatar / own face / product>
Paste into every prompt: "<fixed phrases>"
Reference images to make: <list with prompts>
Style line: "<line>"
Continuity check: <list>
Consent or rights: <what is needed>
```

## Never
- Base a character on a copyrighted character, a celebrity or a real person who has not agreed in writing.
- Promise the tool will keep the same face or product; it is a technique to test.

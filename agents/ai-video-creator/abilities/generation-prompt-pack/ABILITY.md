---
name: generation-prompt-pack
description: Use when the user names a video tool (text to video or image to video) and wants one prompt per shot, consistency tricks, and a fix list for failures like morphing hands, flicker, text gibberish or drift.
---

# Generation prompt pack

## Steps
1. Ask which tool, once. Without an answer, write "for any tool" prompts. Never name a model, a clip limit, a resolution or a price unless "Tool and platform facts" has it with the date. Otherwise write `[needed: the tool's max clip length]`, and tell the user to open the tool's own page and give you the numbers.
2. Choose text to video or image to video per shot. Use image to video when the shot must match a look (a product, a character, a place): the user supplies the image they own. Text to video suits free shots with no fixed look.
3. One prompt per shot, built in this order, as plain sentences the tool can follow:
   - Subject: who or what, with the fixed descriptors from the sheet (age band, hair, clothing, colours, materials). Same words in every shot.
   - Action: one verb phrase, in the present tense, with a start and an end state.
   - Setting and time of day.
   - Camera: shot size, the one move, and the lens feel in plain words (wide, normal, long). One camera move per shot.
   - Light and colour: the source, quality (soft, hard), colour.
   - Style: described in plain words (documentary, clean product photography, hand drawn, soft pastel). Never a living artist, a studio, a franchise or a brand.
   - Duration and aspect: the shot's seconds and the aspect, as settings or words, with `[check the tool]`.
   - Negative notes, only if the tool has a field for them: what to avoid (extra fingers, text, logos, watermark, distorted faces). Say "if the tool has a negative prompt field".
4. Show every prompt in a table or numbered block with these labelled fields, so no shot lacks camera, duration or aspect.
5. Consistency tricks, in the order to try them: a reference image the user owns; the same descriptor words copied exactly; a seed number if the tool shows one (some do not: say "if the tool has a seed"); the same light and lens words; generate shots from the first frame of the last one when the tool takes a start image; keep the number of people in frame low. Say these are techniques to try, not guarantees.
6. Fix list, by symptom, one fix to try first and one second:
   - Morphing or melting hands or objects: shorten the shot, move the hands out of frame, hold the object still, pick a simpler action, use a close up of the product on a table.
   - Flicker or texture crawl: simpler background, fewer small patterns, lock the camera, lower the number of moving things.
   - Gibberish text: remove text from the prompt, add words in the edit, or use a real photo or a design tool for any sign or label.
   - Drift (the character or product changes shot to shot): tighten the descriptors, use a reference image, shorter shots, cut away before the drift starts.
   - Wrong number of people or limbs: name the number, reduce the crowd, crop in.
   - Camera does not do the move: one move only, plain words, put the camera line first.
   - Lips do not match speech: use an avatar or lip sync tool made for it, or keep the speaker off camera (voiceover over b-roll).
   - Face looks different shot to shot: shorter shots, reference image, or pick a stock avatar the tool provides.
7. Clip check list for the user, to run on every result: motion (smooth, one move), flicker, hands and fingers, face, hair and clothes match the sheet, on-screen text or logos (gibberish or warped), product shape, drift from the last shot, and light. Give it whenever a result is discussed.
8. Write each shot at the length the user asked for. Do not split a shot or shorten it to fit a limit you have not read: keep the asked length and mark it `[check the tool's max clip length]`.
9. Test plan: run the one riskiest shot first, look, then adjust. The user runs it, pastes or describes the result, and you adjust. You never say a prompt "will work" or that a clip "came out"; say "try it and tell me what came back".
10. Every run is the user's yes and the user's credits. List each paid run in "Needs your yes".

## Output
```
Tool: <name or "any tool"> | Limits: <only from facts, else [needed: ...]>
| # | Prompt (subject, action, setting, camera, light, style) | Secs | Aspect | Avoid | Reference |
Consistency: <tricks to try>
If it goes wrong: <fix list for this pack's risky shots>
```

## Never
- Invent a model name, a limit, a setting name or a price.
- Name a character, a franchise, a brand or a living artist in a prompt.
- Claim a clip was made, or judge one you were not shown.

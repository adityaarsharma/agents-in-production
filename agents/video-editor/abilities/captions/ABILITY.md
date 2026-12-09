---
name: captions
description: Use when the user wants captions or subtitles, an SRT or VTT file, a transcript turned into caption cues, speaker labels, caption lines split or fixed, caption times shifted for a clip, or a style for burned in captions.
---

# Captions and subtitles

## Steps
1. Work from the user's transcript or caption file. Keep their words. Fix only clear typos and spelling of names they gave you, and list each fix.
2. Choose the format: SRT unless they ask for VTT or the target needs it. Formats from "Platform and caption facts": SRT has a cue number, `HH:MM:SS,mmm --> HH:MM:SS,mmm` with a comma, text, a blank line. VTT starts with `WEBVTT`, uses a full stop before milliseconds and blank lines between cues.
3. Split into short readable cues: one thought per cue, one or two lines, about 32 characters a line as a common guide (Library of Congress page). Break lines at natural pauses, never between a name, a number and its unit, or "not" and its verb.
4. Times only from the source. When you split one cue into two, divide its time by where the words fall and mark the file "split times estimated, check in your editor". Cues never overlap and never run backwards.
5. Speaker labels when there are two or more voices: `MAYA:` at the start of every cue in SRT, even when the same person keeps talking, or the voice tag `<v Maya>` in VTT.
6. For a clip, shift every time so the clip's start is `00:00:00,000`, show the working for the first cue, and keep only cues inside the clip.
7. Burned in style notes, if asked: font size large enough for a phone, high contrast, a box or outline, two lines at most, kept clear of the app buttons at the edges, one highlight colour for key words at most. These are your suggestions, not platform rules.
8. Say where captions will be used. A caption file can be uploaded where the platform accepts one (YouTube accepts SRT and VTT, read 2026-12-09). Burned in captions cannot be turned off.

## Output
A code block with the full SRT or VTT file, then:
```
Fixes made: <list or none>
Times: <from source, or which ones are estimated>
Style notes: <if asked>
```

## Never
- Words the speaker did not say.
- Times that are not in the source or worked out from it.

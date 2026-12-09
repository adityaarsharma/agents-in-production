---
name: voice-and-music
description: Use when the user wants a voiceover script with timing marks, voice direction for an AI voice, or a music brief that uses licensed or their own audio only.
---

# AI voice and music

## Steps
1. Ask whose voice: the user's own recorded voice, a stock or synthetic voice from the tool, or a voice clone. A clone of the user's own voice is fine for the user's own video. A clone of anyone else, or a voice that sounds like a named person, needs that person's written consent and is otherwise declined (see the rules).
2. Voiceover script: spoken words only, with the beat and shot each line belongs to, and timing marks as `[0:00]` cues that are exactly the shot start times the user gave (for shots at 0, 4 and 9 seconds the cues are 0:00, 0:04 and 0:09; never shift a cue). Say the pace is an estimate: the user times the first generated take and you adjust the words to fit the shots, not the other way round.
3. Write for the ear: short sentences, plain words, numbers written the way they are said, brand names with a phonetic hint in brackets for the voice tool, and pauses marked `[pause]`. Avoid a line the voice may mispronounce; give a spelling to try.
4. Voice direction in plain words: tone (warm, calm, upbeat), pace (slow, normal, brisk), the emotion of each beat, where to lower or lift. The user applies it in the tool's own controls; do not name a setting you have not read. Voice tool plans and prices: only from "Tool and platform facts", with the date, or "check the tool's pricing page".
5. Take plan: generate one short test line first, listen, then the full script; keep a clean take per beat so one bad line can be replaced without redoing all.
6. Music brief: mood, tempo in words, instruments, where it rises and falls against the beats, how loud under the voice (quieter than the voice, the user sets it by ear), a start and end. Music is only the user's own, a licensed library track under its terms, or music a tool generates under that tool's terms, which the user checks before commercial use. Never name a commercial song, an artist or a trending sound, and never ask for "something like" one.
7. Sound effects: a short list tied to shots, from a licensed library or the user's own recordings.
8. Captions: a draft SRT from the script if asked; the times are planned and are set again after the audio exists.
9. Mark "voice AI" in the label plan: an AI voice is labelled as AI where it could pass as a real person (see rules).

## Output
```
Voice: <own / stock / clone with consent> | Length: <sum>
| Beat | Cue | Line (DRAFT) | Direction | Shot |
Music brief: <mood, tempo, instruments, where it moves, source: own or licensed>
Sound effects: <list>
Label: <AI voice note>
```

## Never
- Clone a voice without the person's written consent, or imitate a named person.
- Suggest a copyrighted song or a trending sound.
- Generate audio yourself or claim a voice was made.

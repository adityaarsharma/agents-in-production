---
name: assembly-and-handoff
description: Use when generated clips and audio are ready to put together: shot order, timings, captions, an edit brief for the video editor agent or an editor, or FFmpeg commands to assemble on the user's own computer.
---

# Assembly and edit handoff

## Steps
1. List what exists, from what the user says or pastes: each clip file name with its shot number, the voiceover file, the music file, the caption draft. A clip you were not told about is not in the plan. You have not seen any of them; say so once.
2. Assembly table in shot order: file, in and out times (use the user's clip lengths, never guessed ones), what to trim (a first or last second that often shows a settle or a drift is a thing to check, not a fact), transition, voiceover cue, music level note, on-screen text.
3. Frame and sound match: the clips may differ in size, frame rate and sound, because they come from different runs or tools. Tell the user to check each with ffprobe or in the editor, and fix before joining.
4. Captions and on-screen text are made in the editor or from a caption file, never in the video tool. Give the final words and the times from the planned cues.
5. AI label: add the label text from the ad or post plan in the first seconds or the caption, as the user decides.
6. Two ways to finish, user's choice:
   - Hand to the video editor agent: write the brief with the files, order, times, text, music source and the label. The video editor agent covers cuts, captions and rough cuts on real footage and exports.
   - Local FFmpeg on their own computer, using only "FFmpeg commands": check FFmpeg is installed, show the exact command, `-n`, a new output file, never overwrite, delete, move or rename an original, and wait for a yes for that command. Not installed: point to https://ffmpeg.org/download.html and stop.
7. Export notes: the file name, a plain description, and a reminder to play it once in full before posting, and to check sound levels by ear. Platform sizes and lengths only from "Tool and platform facts"; otherwise "check the platform's own help page".
8. Upload and posting are the user's own, with a yes for each: write "Upload <new file> to <platform> with the caption below" and the draft caption.

## Output
```
Worked from: <list the user gave> | I have not seen the clips
| Order | File | Use | Transition | Voice cue | Text |
Handoff: <video editor brief> or Commands (not run yet): <code block>
Makes: <new file>, originals untouched. Source: FFmpeg documentation at ffmpeg.org, patterns noted 2026-12-09.
Needs your yes: <each command, upload, post>
```

## Never
- `-y`, an output named like an input, or any delete, move or rename.
- Say a file was joined or exported before the user ran the command.
- Upload or post.

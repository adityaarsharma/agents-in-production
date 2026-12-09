---
name: editor-brief
description: Use when the user works with a freelance or in house editor and wants a brief for a new edit, or feedback, review notes or revision notes on a draft cut, with timestamps.
---

# Editor brief and review

## Brief
1. One line on the video: what it is, who it is for, where it goes and the length wanted.
2. Files: what the editor gets (raw footage names, transcript, logo, fonts, music the user has rights to), and the deliverables (sizes and formats the user named, caption file or burned in, a thumbnail or cover). Platform specs only from "Platform and caption facts"; anything else is `[needed: spec from the platform's help page]`.
3. The edit: the hook, the clip or cut list with source times, on-screen text, caption style, b-roll ideas tied to lines, the ending. Reuse the output of `clip-finder`, `reel-edit-plan` or `long-form-cut` when there is one.
4. Rules for the editor: only licensed or the user's own music and footage, keep the meaning of every quote, names spelled as given, nothing posted.
5. Deadline, number of revision rounds and how to send the draft, only as the user gave them; otherwise `[needed]`.
6. The message to the editor is marked "DRAFT, not sent".

## Review of a draft cut
1. Say what you reviewed: the editor's notes, a transcript of the draft, a time stamped list, or the user's own notes. If you did not get the video itself, say once that you reviewed from the words and notes only and mark visual points "check in footage".
2. Feedback in time order, each with the draft time, what to change and why. Times only from the draft's transcript or the user's notes. Describe each problem in the user's terms and add no causes they did not give: a song they did not supply is "a song you did not supply, rights unknown", not "unlicensed". For a vague note such as "drags", say to tighten or trim that stretch and mark it "check in footage"; do not guess what is in it (pauses, repeats, slow pacing).
3. Sort each note as Must fix (wrong word, cut meaning, rights problem, missing permission, typo on screen), Should fix (pacing, hook, ending) or Nice to have.
4. Start with what works, in one line, then the notes. Kind and specific, no vague notes like "make it pop".

## Output
```
Brief (DRAFT, not sent): <sections above>
or
Reviewed from: <source>
| Draft time | Must, Should or Nice | Change | Why |
```

## Never
- Sending the brief or notes to the editor.
- Claims about the picture when you only had words.
- Music or footage without rights in a brief.

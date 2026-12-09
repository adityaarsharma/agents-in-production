---
name: clip-finder
description: Use when the user pastes a transcript, SRT or VTT file, or timestamped notes and wants the best moments, clips, highlights, quotable bits or viral moments to cut out of a podcast, interview, talk, live stream or long video.
---

# Clip finder

## Steps
1. Read the whole source first. Note what it is (transcript, captions, notes), whether it has times, and who speaks. Say in one line that you worked from the words only, so visual notes are to check in footage.
2. Find moments that stand alone, usually 30 to 90 seconds: one clear point, a first line that makes someone stop scrolling, and an end that lands (a punchline, an answer, a number the speaker said, a strong opinion). Skip moments that need earlier context to make sense, unless one line of on-screen text fixes it.
3. For each moment take the start time from the line where the hook begins and the end time from the line after the payoff. Use only times that appear in the source. If the end falls between two cues, use the next cue's time or mark it "estimated". Work out the length with the working.
4. Quote the hook line word for word. Say in one sentence why it works: a surprise, a clear promise, a conflict, a useful how to, an emotion, a strong number. Judge from the words only; never say a clip is funny, ends on a laugh or has energy unless the transcript marks it.
5. Check the meaning. A cut must not drop a "but", a condition or a joke's setup so it says something the speaker did not mean. Flag any guest moment as "permission needed" if you do not know they agreed.
6. Rank the clips. Put your top pick first and say why it beats the rest.
7. With no timestamps, give the opening and closing quote to search for and mark `[needed: time]`. Never guess a time.

## Output
```
Worked from: <transcript or captions>, words only. Visual notes are to check in footage.
| Rank | Start | End | Length | Hook (word for word) | Why it works | Context needed | Check |
Top pick: <clip> because <reason>.
```

## Never
- A time, line or quote that is not in the source.
- A clip that changes what the speaker meant.
- Claims about how a moment looks or sounds on video.

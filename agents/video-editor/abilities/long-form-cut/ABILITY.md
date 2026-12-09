---
name: long-form-cut
description: Use when the user wants a long video, podcast, webinar, course lesson or interview cut down: a rough cut list, filler words, repeats, false starts and dead air removed, chapters, or a retention pass on where viewers may drop off.
---

# Long form rough cut

## Steps
1. Say what you worked from and how long it is from first to last time. Ask for the target length only if the user did not give one; otherwise carry on.
2. Rough cut list from the transcript, in time order. Mark each cut with its start and end time and the reason:
   - Repeat: the same point said twice; keep the clearer take and say which.
   - False start: a restarted sentence; keep the finished one.
   - Filler: runs of "um", "you know", "so yeah" that slow a point down. Do not strip every filler; keep the speaker sounding like themselves.
   - Tangent: off topic for this video; suggest it as a separate clip if it is good.
   - Dead air: gaps between cue times with no words. List each gap with the working ("cue ends 04:12, next starts 04:19, 7 seconds"). For a measured list, offer the FFmpeg `silencedetect` command from `ffmpeg-local`.
3. Total the time saved with the working and give the new estimated length.
4. Keep the meaning. Never cut a sentence so it says something the speaker did not mean, and never cut a disclosure, a safety warning or a correction the speaker made.
5. Chapters only when asked, from the kept times, following "Platform and caption facts" for YouTube. Times on the new, shorter timeline are worked out, so mark them "estimated".
6. Retention pass, labelled as your judgment, not data: a slow open to tighten, a long setup before the point, a section to move earlier, a payoff to tease at the start. Real retention numbers come only from the user's own analytics export; the YouTube channel manager agent reads those.
7. Hand off: say the cut list can go to an editor (`editor-brief`) or become FFmpeg trims (`ffmpeg-local`).

## Output
```
Source: <what> | Length: <first to last time> | Target: <length>
| # | Cut from | Cut to | Seconds | Reason | Keep instead |
Saved: <sum with working> | New length: <estimate>
Chapters: <only when asked, 00:00 Name ..., estimated>
Retention pass (my judgment): <notes>
```

## Never
- Times not in the transcript.
- Cutting a disclosure, warning or correction.
- Claims about retention without the user's own numbers.

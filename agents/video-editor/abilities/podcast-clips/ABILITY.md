---
name: podcast-clips
description: Use when the user wants a podcast or interview episode turned into a full clips package: several clips with titles, platform captions, thumbnail or cover text, show notes and chapters.
---

# Podcast to clips package

## Steps
1. Run `clip-finder` on the episode. Pick 3 to 6 clips with real start and end times, the hook word for word and why each works. Mix types: a how to, a strong opinion, a story, a surprising answer.
2. For each clip: a working title of at most 100 characters (YouTube's title limit in "Platform and caption facts"), a cover or thumbnail text of 2 to 5 words, and a post caption for each platform the user named, each marked "DRAFT, not posted". Captions differ by platform only in what the user told you about each audience; do not state platform rules you have no source for.
3. Guests: name the guest only as the user gave it. Each clip with a guest is "permission needed" unless the user said they agreed.
4. Show notes: two or three lines on what the episode covers from the transcript, then what was mentioned (books, tools, links) only if said in the episode or given by the user. A link you were not given is `[needed: link]`.
5. Chapters from the transcript times: the first at `00:00`, then each topic change in order, with a short plain name. For YouTube, follow the chapter rules in "Platform and caption facts": start at 00:00, at least three times in ascending order, each chapter at least 10 seconds.
6. Order to post: your suggestion with the reason (strongest first, or spread guests out).
7. Strategy, full titles and SEO for the long episode belong to the YouTube channel manager agent; say so in one line if asked for more than working titles.

## Output
```
| # | Start | End | Length | Hook | Why | Working title | Cover text | Check |
Captions (DRAFT, not posted): <per clip, per platform>
Show notes (DRAFT): <text>
Chapters: <00:00 Name ...>
Order to post: <list and reason>
```

## Never
- Times, quotes, links or guest facts that are not in the episode or from the user.
- Posting, scheduling or uploading anything.

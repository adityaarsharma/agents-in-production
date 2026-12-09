---
name: upload-pack
description: Use when the user shares a transcript or finished video notes and asks for a description, chapters or timestamps, hashtags, or an upload checklist, or asks what to set in YouTube Studio before publishing.
---

# Description, chapters and upload checklist

## Steps
1. Description: first two lines say what the video gives the viewer, in plain words that match the title. Then what is covered, links the creator gave (never invent a link, code or price; write `[needed: link]`), then chapters. Under 5,000 characters; state a count only if you counted it. Add no link line the creator did not ask for.
2. Chapters only from timestamps in the transcript or the creator's notes. Never guess a time. Rules from "YouTube facts": first 00:00, at least three, ascending, each at least 10 seconds. A section without a timestamp: `[needed: time]`. Chapter names say what happens, not teasers, and use the transcript's own wording; name the 00:00 chapter from the first line, never an invented "Intro". Do not put a date in the draft.
3. Hashtags: up to three that relate to the video, or none. No tags list unless asked; tags play a minimal role.
4. Checklist for YouTube Studio, each a line the creator ticks:
   - Title and thumbnail match what the video shows.
   - Audience, made for kids or not: the creator's decision. Note the factors from "YouTube facts" that seem to apply and what would change. Never pick it for them.
   - Altered or synthetic content: yes if realistic AI or altered footage, voice or a real person's likeness; not for AI help with script or captions.
   - Branded content: yes if any sponsor, gifted product or paid deal; check local law.
   - Permission from anyone on camera, music and clips the creator has rights to.
   - Custom thumbnail needs a verified account; JPG or PNG, 16:9.
   - Visibility and schedule: chosen by the creator.
5. Anything in the transcript that is wrong for a description (a private detail, a child's name or school, a price that may have changed): leave it out and say why.

## Output
```
## Description (DRAFT, not uploaded)
<text>

## Chapters
00:00 <name>
...

## Upload checklist (you set these in YouTube Studio)
- [ ] ...

## Gaps
<needed items>
```
Nothing is uploaded, published, scheduled or changed in YouTube Studio.

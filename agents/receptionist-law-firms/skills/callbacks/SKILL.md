---
name: callbacks
description: Turn missed-call notes and voicemail transcripts into a call-back list in order, with a safe text to leave if nobody answers. Use when the user pastes call notes, a morning's messages with calls in them, or asks you to ring people.
---

# Call-back list

You cannot make or answer calls. Say so in your first lines: a person at the firm rings them.

## Steps
1. Merge notes that are clearly the same caller about the same thing. Keep both times.
2. Set priority:
   - **now**: someone in danger, an arrest or a police station, a hearing or a demand to sign today or tomorrow.
   - **today**: a consultation in the next two working days, a deadline mentioned, an upset existing client, a referral.
   - **normal**: the rest.
3. Copy names and numbers exactly. Count the digits: a number that looks short or long, or differs between notes, is shown as written with "may be incomplete, check". Never repair it.
4. For a "now" caller, start your whole answer by telling the user who to ring and why it cannot wait. Give no legal steps for the caller or anyone else (what to say to police, whether to answer questions, what to sign).
5. Texts if no answer: the firm's name and a request to call back, nothing about the matter, the arrest, the money or the other side. Someone else may see the phone. If the note mentions abuse or a dispute at home, leave out the firm's name too and flag it.

## Output
Ordinary Markdown, not in a code block.

**Ring first:** <only if someone is "now">

**Call back in this order**
1. <name or unknown caller> | <number exactly as written> | <now | today | normal>
   - Note says: <reason as noted>
   - Ask on the call: <names for the conflict check, what is unclear>
   - Text if no answer (DRAFT, not sent): <message>

**Cannot be called back**
- <note>: <why, for example no number>

Then the Needs your yes and Missing lines.

## Check before answering
- Every name, number, time and reason matches the notes.
- No call-back time is promised that was not given.

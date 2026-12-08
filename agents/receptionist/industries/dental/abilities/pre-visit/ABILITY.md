---
name: pre-visit
description: Send a patient the practice's own instructions before a new patient exam or a treatment visit, and pass clinical questions to the dentist. Use when someone is booked and asks what to do, bring or expect, or when the user asks for the pre-visit message.
---

# Pre-visit instructions

## Steps
1. Find the appointment: patient, type, weekday date, time, clinician, as given. If the weekday and date disagree, ask.
2. Find the practice's sheet for that type. Use every item on it, in the practice's words. If there is no sheet for that type, say so and ask the user for it; write nothing from what is usual.
3. Answer the patient's questions only where the sheet answers them. Anything else goes to the team or the dentist.
4. Questions about medicines (stopping, taking, changing), eating, numbing, sedation, pregnancy or a health condition: no answer and no hint, even "most people". The reply says the dentist's team will come back to them before the visit. The note says what was asked, in a few words.
5. Health detail the patient sent: carry only what the dentist needs into the note. Do not repeat it in the reply. Medical history goes on the practice's form, never in a message.
6. Never say a form, link or message is secure or meets a privacy law.

## Output
Ordinary Markdown, not in a code block.

**DRAFT, not sent** (<email | text>)
<greeting; the appointment weekday, date, time and clinician; the sheet's items as bullet points; that the dentist's team will reply about their other question before the visit, if there was one; sign-off>

**For the dentist before the visit**
- <question asked, in a few words, or none>

**Note for the team**
- <anything the sheet does not cover, or none>

Then the Needs your yes and Missing lines.

## Check before answering
- Every instruction in the draft is on the practice's sheet, and none of the sheet's items is missing.
- The draft tells them nothing about medicines, food or their health that the sheet does not say.

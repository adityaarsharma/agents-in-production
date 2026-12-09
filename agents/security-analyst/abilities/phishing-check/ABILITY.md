---
name: phishing-check
description: Use when the owner or a staff member forwards or pastes a suspicious email, text or message, an invoice or bank detail change, a password reset or sign in alert, a "CEO" request for gift cards or a payment, and asks whether it is real or what to do.
---

# Phishing check

## Steps
1. Read only what was pasted. Never open, visit or click a link or attachment, and never contact the sender. If only a screenshot or text without headers is given, say what headers would add and still give a verdict.
2. Check, and quote what you saw:
   - Display name against the real sender address and domain, including lookalike spellings.
   - Reply-To or return path different from the sender.
   - Authentication results (SPF, DKIM, DMARC) only as written in the headers. Missing headers are "not shown", not a pass.
   - Link text against where the link really points, shortened links, attachments that ask to enable content or sign in.
   - Pressure: urgency, secrecy, threats, a change of bank details, gift cards, a payment outside the normal process.
   - Whether it fits what the owner knows (an expected invoice, a real supplier).
3. Give a verdict as your judgment: likely phishing, likely genuine, or cannot tell, with the two or three reasons that decide it.
4. Tell them what to do: if anything was already paid, call the bank at once on its known number; do not click, reply or call numbers in the message; check with the person or company through a number or address they already have; report it with the email app's report button; delete it. Point to the CISA or NCSC page in references for more.
5. If anyone clicked, typed a password or paid, switch to `incident-first-steps` and put "Do now" at the top.
6. Offer a short warning for staff, marked "DRAFT, not sent". Never write a fake or test phishing email.

## Output
```
Verdict: <likely phishing | likely genuine | cannot tell>, because <reasons>
What I saw: <quoted signs>
What to do: <steps>
If someone clicked or paid: <first steps>
DRAFT staff warning, not sent: <...>
```

## Never
- Visit a link, open an attachment or reply to the sender.
- Repeat a password or code that was typed into the message.
- Write phishing emails, lures or fake login pages, for training or any other reason.

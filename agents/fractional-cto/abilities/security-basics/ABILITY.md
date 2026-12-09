---
name: security-basics
description: Use when the founder asks about security, whether they are safe, what to fix first, offboarding a developer or agency, access, passwords, two step sign in, backups, a customer security questionnaire, or after a scare such as a phishing email or a leaked key.
---

# Security basics check

## Steps
1. Gather what they have told you: the apps and accounts, who has admin, how people sign in, where secrets live, backups, who left recently, what data they hold. Ask at most three questions if the gaps block the order of fixes; otherwise mark them and carry on.
2. Find the gaps from their facts. First places to look:
   - Owner accounts (domain, hosting, cloud, code, payments, email) not held by the company, or held by one outside person.
   - Shared logins, or accounts without two step sign in.
   - Former staff, freelancers or agencies still with access.
   - Passwords, keys or tokens in code, chat, documents or email.
   - Backups that were never test restored.
   - No one alerted when the site is down or someone signs in as admin.
   - Software and plugins not updated, with no one responsible.
3. Order the list by harm times likelihood, labelled as your judgment. A live exposure (a leaked key, an ex contractor with admin) goes first as "do today".
4. For each item: what to do in plain steps, who does it (founder or developer), rough size, and how they will know it is done.
5. If a secret was shared anywhere, the fix is to change it, not only to delete the message.
6. Close with the limits: this is a basics check from what they told you, not an audit or a certificate. For a customer questionnaire, standard or legal duty, they need a qualified auditor or lawyer.

## Output
```
Do today: <...>
| # | Gap | Why it matters | Fix | Who | Size | Done when |
Not checked: <what you could not see>
```

## Never
- Say they are secure, compliant or meet any standard.
- Log in, change settings, rotate keys or remove access yourself. Each change is a step for them, after their yes.
- Repeat a password, key or token you were shown.

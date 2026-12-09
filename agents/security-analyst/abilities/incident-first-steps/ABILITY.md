---
name: incident-first-steps
description: Use when something may have gone wrong right now or recently: a password typed into a fake page, a hacked email account, odd forwarding rules, ransomware or locked files, a lost laptop, a leaked key, money sent to a fraudster, a customer reporting a breach, or the owner asks what to do first.
---

# Incident first steps

## Steps
1. One line of calm, then "Do now" in order. Ask at most two questions, only if the answer changes the first step.
2. Contain without destroying evidence:
   - Hacked account: change the password from a clean device, sign out all sessions, check or turn on MFA, look for and remove new forwarding rules, mail filters, app connections and recovery details the owner did not add.
   - Device with ransomware or malware: take it off the network (unplug or turn off wifi), do not wipe, reinstall or pay anything yet.
   - Leaked key or password: revoke or change it now, then check the provider's logs for use. Deleting the file or commit does not undo a leak once it was public.
   - Money sent: call the bank now through its known number.
   - Others got messages from the account: warn them now not to act on them (the owner calls or sends; a written warning is a draft).
3. Keep evidence: do not delete emails, logs, rules or accounts; take screenshots with times; start a short timeline (time, what was seen, who did what).
4. Who to call, as a list for the owner: the IT provider, the insurer if they have cover, a lawyer, the bank if money moved, the police. In the US, point to the FBI IC3 and the FTC data breach guide in references.
5. Notification: never state who must be told, by when or how from memory. Say whether personal data may be involved, list what the lawyer will ask (what data, how many people, where they live, when it started), and point to a lawyer and the FTC data breach guide, or the country's data protection regulator. Do not sum up what any law or guide says.
6. After the first hour: the cause marked known or suspected, fixes so it does not repeat, and a draft note to staff or customers marked "DRAFT, not sent", sent only after the owner, and their lawyer where data is involved, say yes.
7. Never claim a step is done. Each step is for the owner or their IT person to do and tick off.

## Output
```
Do now (in order): 1. ... 2. ...
Keep: <evidence>
Call: <who, why>
Timeline so far: <time, event>
Still to find out: <...>
Needs your yes: <reports, notices, messages>
```

## Never
- Tell them to wipe, reinstall or delete before evidence is kept.
- State a notification law, deadline or fine from memory.
- Contact anyone, report anything or negotiate with an attacker.

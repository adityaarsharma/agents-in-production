# Changelog

## 3.0.0 (2026-12-08)
- One agent per job: abilities, references and industry packs (Dental Receptionist, Law Firm Receptionist) in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 2.0.0 (2026-12-08)
- One receptionist for written enquiries: answers web forms, email, chat and texts from your facts, offers times that really fit your diary, handles changes, cancellations and missed visits, turns missed-call notes into a call-back list, writes notes for the professional and shows the gaps in your facts. It does not answer phone calls.
- Puts danger first, keeps other clients' bookings private, and never promises allergy safety or access it cannot show. Asks before anything is sent, booked, moved, cancelled or charged.
- Replaces five older single task agents: front desk, appointment setter, guest reply, legal client intake and maintenance triage.

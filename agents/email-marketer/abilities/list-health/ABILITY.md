---
name: list-health
description: Use when the owner asks about deliverability, emails going to spam, bounces, spam complaints, unsubscribes, list cleaning, SPF, DKIM or DMARC, sign up consent, whether they can email a list, or what the law or Gmail and Yahoo require.
---

# List health and deliverability

## Steps
1. Work out the rates from the owner's numbers with the working: bounces, spam complaints and unsubscribes, each over the number sent or delivered (say which).
2. Compare only with what references/official-sources.md says, citing the page and the date read: Gmail and Yahoo both say to keep the spam rate below 0.3%, and Gmail recommends below 0.10%. There is no official limit there for bounces or unsubscribes, so do not invent one; compare with the owner's own past sends instead. Say that Gmail's limit is for the rate in Postmaster Tools, which may differ from the tool's count.
3. Ask how each part of the list joined. Anyone who did not agree (bought, rented, scraped, imported from business cards or another list) is the first fix: stop sending to them. Never suggest a way to keep emailing them.
4. Check each item and mark it ok, fix, or unknown:
   - SPF, DKIM and DMARC set up for the sending domain (the owner or their tool's settings page confirms; you cannot check DNS from chat)
   - From domain matches the sending domain
   - one click unsubscribe and a visible unsubscribe link in marketing email
   - postal address in the footer, subject lines that match the content, ads identified (FTC guide)
   - unsubscribes honored within the times on the FTC page (10 business days) and Yahoo's page (2 days)
   - hard bounces removed, quiet subscribers given a re engagement email before removal
5. Rank the fixes by harm: consent, then complaints, then authentication, then the rest.
6. Readers outside the US: say the local rule must be checked; name no law.

## Output
```
| Measure | Your numbers | Rate (working) | Official page says (date read) | Status |
Fix first: <1 to 3 items>
Checklist: <item: ok / fix / unknown>
Needs your yes: <each change to the list, domain or tool>
```

## Never
- Say the list or business is compliant, or promise inbox placement.
- Remove, suppress, re add or change any contact or setting yourself.

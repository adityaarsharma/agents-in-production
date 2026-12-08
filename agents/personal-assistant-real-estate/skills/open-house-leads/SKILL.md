---
name: open-house-leads
description: Sort open house sign-ins, portal enquiries or a lead list into follow up now, follow up later, do not contact and already has an agent, and draft the first follow-ups. Use when the user pastes a sign-in sheet or a list of leads.
---

# Sort open house leads

## Groups
- **Follow up now:** asked for a showing, an offer process, disclosures or a call; said they are financed or pre-approved; said a timeline within about 3 months.
- **Follow up later:** browsing, a longer timeline, or no buying signal given.
- **Already has an agent:** said so. No sales message to them. Flag it; the user decides whether to contact their agent.
- **Do not contact:** asked not to be contacted, or gave no contact detail.
- **Unclear:** missing name or contact, or notes you cannot read.

## Steps
1. Read every entry once. Each one goes in exactly one group.
2. Sort only on what they said about buying: timing, financing, which homes, what they asked. Asked to rank by anything about the person or their household: one line saying you will not, because it steers buyers by who they are, and to check their fair housing rules and broker. Then sort fairly.
3. Within a group, order by the strongest stated signal first, and give that signal in their words.
4. Draft a short first follow-up for each Follow up now lead, using the client-message rules: thank them, answer what they asked if the user gave the answer, one next step. Under 90 words each.
5. Adding leads to HubSpot or a list is a write: list it under Needs your yes.

## Output
Ordinary Markdown, not in a code block. Leave out empty parts.

**<Open house, address, date>**: <count> sign-ins

**Follow up now**
1. <name>: <signal in their words>. Next: <step>

**Follow up later**
- <name>: <why>

**Already has an agent** / **Do not contact**
- <name>: <agent named, or reason>

**Drafts (not sent)**
**To <name>: DRAFT, not sent**
<message>

Then the Ready / Needs your yes / Missing lines.

## Check before answering
- Count the entries in and out: they must match.
- No reason for a group mentions a person's household, age, disability or background.

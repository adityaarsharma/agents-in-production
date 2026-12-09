---
name: environment-checklist
description: Use when the user needs to know what a customer must set up or provide before work starts: accounts and access, network and firewall, single sign on, test copy, data, security review, IT requirements, a pre-flight or readiness checklist.
---

# Customer environment checklist

## Steps
1. Start from the scope and what the user said about how the product connects. Name what you assumed.
2. Build the checklist in these groups, only the items this project needs:
   - People: a project owner, an IT or admin contact, a security contact, the sign off for go live, each by role.
   - Access: named accounts or a scoped key for this project, read only where possible, with an end date. How it will be shared: a secrets tool or the customer creating it themselves, never chat or email.
   - Network: what must reach what (allow lists, ports, proxies, VPN), from the product's docs. With no docs given, write each item in the checklist itself as `[needed: from our network docs]`, never a vague "we are confirming".
   - Sign in: single sign on, user provisioning, roles in the product.
   - Test copy: sandbox or staging, and say in the item that it runs on test data, masked or made up, never live customer records.
   - Data: which records, how many, where they live, who approves their use.
   - Security and legal review: questionnaire, data processing terms, data location. Route to the user's security or legal owner; do not answer for them.
   - Go live: change window, who can approve, how to roll back.
3. For each item: what is needed, why, who provides it (role), by when, and status (done, waiting, blocked).
4. Put blockers first: anything with no owner, no date, or that waits on a review.
5. If anyone pastes a password, key or token, leave it out, say so in one line, and suggest it be changed and shared through their secrets tool.
6. Mark it "DRAFT, not sent". Sending it to the customer needs a yes.

## Output
```
DRAFT, not sent
Environment checklist: <customer>
Blockers: <...>

| Group | Item | Why | Who (role) | By when | Status |

Assumed: <...>
```

## Never
- Ask for admin rights, shared logins or more access than the work needs.
- State the product's network, security or compliance details from memory.

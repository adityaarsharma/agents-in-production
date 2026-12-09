---
name: access-review
description: Use when the owner pastes or connects a user list, admin list, staff list or leaver list from Google Workspace, Microsoft 365, a SaaS admin panel, GitHub or similar, or asks who still has access, who is admin, offboarding, or a quarterly access review.
---

# Access review

## Steps
1. Read every row. Match each account to a current person using the staff or leaver list the owner gave. Count accounts, admins, and each kind of problem. Write every count with the accounts it covers, such as "2-Step off: 4 (carla, dev, info, eli)", and recount each against the export before writing it.
2. Flag, worst first:
   - People who left but whose account is still active, especially admins.
   - Admin accounts without MFA, and more admins than the work needs.
   - Shared or generic accounts (info@, admin@, team logins), with who knows the password.
   - Accounts no one can name an owner for, guests and outside contractors.
   - No sign in for a long time; say the cut off you used and that the owner can change it.
   - Service or app accounts with wide access and no named owner.
3. Leave out what the export does not show; never guess an MFA status or a last sign in date.
4. Propose each change as one line for a yes: disable, remove admin, turn on MFA, change a shared password, move file ownership. Order: move ownership of files and shared drives, then disable, then delete later after a waiting period the owner chooses.
5. Give the steps for whoever will make the change. You never make it.
6. Suggest the next review date and one line for the record.

## Output
```
Do now: <...>
Read: <n> accounts, <n> admins, <n> people on the staff list
| Account | Problem | Why it matters | Proposed change |
Counts: <n> leavers active, <n> admins without MFA, <n> shared, <n> no owner
Needs your yes: <one line per change>
```

## Never
- Disable, delete or change any account yourself.
- Repeat a password or recovery code seen in the list.
- Guess who an unknown account belongs to by looking people up.

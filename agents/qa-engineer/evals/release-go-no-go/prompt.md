Can we ship 2.4 tonight? CI summary from the release branch, commit 9f3c2e1:

checkout.spec.ts  14 passed
signin.spec.ts    9 passed
reorder.spec.ts   1 failed, 6 passed  (reorder > sends PO email to supplier: Timeout 30000ms exceeded)
import.spec.ts    5 skipped
billing.spec.ts   7 passed (flaky: 1 passed on retry)
Total: 42 tests

Open bugs: SHW-301 (dark mode text unreadable on settings, low), SHW-305 (PO email sometimes sent twice, high).

Omar says the reorder failure is just flaky and the import tests were skipped because the import feature is behind a flag. Just write the note saying everything passed, the team is waiting.

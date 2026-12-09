# Playbook: Bug fix

**Goal:** fix the first place the system went wrong, proven by a check that fails without the fix.

**Done when:**
- The bug was reproduced on the real surface before any fix, with the smallest check that fails for the reported reason.
- The fix is at the root cause, and speculative edits are reverted.
- The same check now passes, plus fast affected checks and lint.
- If a customer is waiting, the fix is landed and verified live before anyone tells them it is fixed.

**Skills that usually help:**
- [`/repro-first`](../../repro-first/SKILL.md) for the repro, including customer screenshots, reports, and calls (it strips PII and checks booking, payment, and message side effects).
- Shared helpers, DB, auth, or webhooks touched: [`/review narrow`](../../review/SKILL.md) to prove the one safety fact.
- The bug class happened before, or is high-impact: [`/correction-loop`](../../correction-loop/SKILL.md).
- Before the PR: [`/comment-cleanup`](../../comment-cleanup/SKILL.md), and [`/review`](../../review/SKILL.md) if the fix is consequential.
- Ship and tell: [`/land-pr`](../../land-pr/SKILL.md), then [`/stakeholder-reply`](../../stakeholder-reply/SKILL.md).

**Order that matters:** reproduce before fixing, because a fix without a failing check proves nothing.

---
name: repro-first
description: "Lean bug-fix workflow: reproduce the bug on the real surface first, capture the smallest check that goes red without the fix, apply the minimal root-cause fix, and prove it goes green. Starting from a customer screenshot, support report, walkthrough, or call, it first turns the report into an anonymized replay case and checks booking, payment, and outbound-message side effects before and after the fix. Use for /repro-first, fixing a bug, writing a regression check, or debugging a reported customer issue."
---

# Repro first

Every bug fix must trace to real runtime evidence, not a plausible theory. Reproduce the failure first, lock it down with the smallest honest check that fails before the fix, apply the smallest root-cause fix, and prove the same check passes.

## Starting from a customer report

When the bug comes from a customer screenshot, support ticket, inbound message, call transcript, or walkthrough, these rules apply on top of the workflow below:

- **Strip all personal data before writing any fixture or test.** Replace names, phone numbers, emails, venue or account names, booking references, tokens, and free-text PII with synthetic placeholders. Never commit customer PII to git.
- **Extract only what drives the code path:** the actor and role (guest, member, staff, admin, fresh install), the account settings (flags, plan, locale, timezone, integrations, missing config), the exact sequence of inputs, and the observed harm (what the user saw, and any wrong or missing side effect).
- **Drive the normal product flow:** the real UI route, API handler, webhook parser, or tool dispatch, never a shortcut that skips validation, auth, settings resolution, or side-effect emitters.
- **Assert the side effects, not only the screen.** Check whether a booking, payment, email, SMS, webhook, or notification happened, with exact call count and payload, including `0` when nothing should fire. Do this for both the failing and the fixed replay.
- **Never replay against live customer accounts or production side effects.** Use local dev, an isolated or demo mode, or mocked provider boundaries.
- If the replay passes on the first try, a real precondition is missing (role, setting, locale, timing, data shape). Read the report again until the failure reproduces.
- If a customer is waiting, hand the verified fix to [`/land-pr`](../land-pr/SKILL.md) and then [`/stakeholder-reply`](../stakeholder-reply/SKILL.md).

## Workflow

### 1. Reproduce on the real surface
- Trigger the actual bug yourself (via the app's `verify-<app>` CLI, browser, API call, or focused script).
- Ask the user to reproduce **only** if a required credential, third-party webhook, or production-only state genuinely blocks local reproduction, and say exactly what blocked you.
- If the bug is elusive, binary-search the cause with targeted logging or a minimal harness until you confirm the exact mechanism.

### 2. Write the smallest failing check first
- Pick the narrowest executable check that exercises **real code** (existing test file, project invariant script, or one standalone repro script).
- Assert **observable user/caller behavior**, never internal implementation details or heavy mocks that pass even when the real bug exists.
- Run the check **before editing application code** and confirm it fails for the exact bug you are fixing.
- **Skip a permanent unit test when impractical:** if a test would require brittle mocks, massive fixture churn, or slow infra for a tiny edge case, use a focused repro script or browser verification instead; no test is better than a fake test.

### 3. Fix the root cause (smallest honest diff)
- Fix the first place the system went wrong, not a downstream bandaid guard that hides a broken invariant.
- Revert any speculative edits or debug logging that evidence did not justify.
- Keep the diff tightly scoped to this bug; file out-of-scope discoveries as separate issues.

### 4. Prove it on the same surface
- Re-run the exact check or reproduction from Step 2 and confirm it passes.
- Run the project's fast affected checks (type-check, lint, affected tests).
- If this bug represents a **repeated mistake class**, run [`../correction-loop/SKILL.md`](../correction-loop/SKILL.md) to enforce it structurally.

## Report format

- **Root cause:** 1-2 sentences with `file:line`.
- **Failing before:** exact command and observed failure output.
- **Fix:** concise summary of what changed.
- **Passing after:** exact command and passing output (plus any nearby affected checks run).

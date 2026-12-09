# Playbook: Feature

**Goal:** the smallest change that delivers the user outcome, with no new surface it does not earn.

**Done when:**
- Every external API, SDK call, or CLI flag the change uses is checked against docs or installed source, with versions from the manifest. If one cannot be verified, stop and say so rather than guess.
- For a non-trivial change, a short plan (under 25 lines) was stated before editing: data shape and defaults, files to touch and files promised not to touch, the checks that prove it, and one hidden risk.
- The change is proven by a Receipt Table (`Check | Result | Evidence`): fast affected checks and lint, plus desktop and `390x844` mobile for visible UI.
- The PR is open, ready, and under 40 lines of body (see `worker.md`).

**Skills that usually help:**
- Value or timing is unclear: [`/business-value`](../../business-value/SKILL.md). Scope is vague: [`/sharpen`](../../sharpen/SKILL.md).
- Visible UI changes: [`/feature-fit`](../../feature-fit/SKILL.md) before writing UI code. If the verdict is `CUT`, `DEFAULT`, or a different placement than asked, check with the user first, because building the wrong surface is the expensive mistake.
- Multiple locales: [`/locale-craft`](../../locale-craft/SKILL.md).
- Live UI proof: the repo's `verify-<app>` skill or [`/beta-testers`](../../beta-testers/SKILL.md).
- Before the PR: [`/comment-cleanup`](../../comment-cleanup/SKILL.md). For guest or user answers, bookings, billing, auth, or state writes: [`/review`](../../review/SKILL.md) on the committed branch (`council` depth for auth, billing, tenancy, or migrations).
- The user asked to merge or ship: [`/land-pr`](../../land-pr/SKILL.md).

**Order that matters:** verify APIs and run feature-fit before writing code; commit before review.

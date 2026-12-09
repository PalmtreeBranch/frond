# Playbook: Audit and harden

**Goal:** find the real risks, fix the ones that matter now, and make the fixes permanent.

**Done when:**
- A read-only audit produced a ranked list (`P0` to `P3`, with Effort) before anything was edited.
- The user chose which `P0` and `P1` items to fix now.
- Each chosen item is fixed in its own small PR, landed, and its fixed SHA is recorded in the audit.
- Every systemic class has a structural check with red-without-fix proof.

**Skills that usually help:**
- [`/system-audit`](../../system-audit/SKILL.md) for the ranked list. For AI-authored branches, prompt or guard layers, model routers, or ML pipelines, add [`/review nerf`](../../review/SKILL.md) from a different model provider than the code author.
- [`/work-queue`](../../work-queue/SKILL.md) to run the chosen fixes (one issue, one branch, one PR), with [`/review council`](../../review/SKILL.md) on auth, tenancy, and billing fixes.
- [`/consolidate`](../../consolidate/SKILL.md) for parallel implementations; [`/test-fit`](../../test-fit/SKILL.md) for bypassable CI gates and test gaps.
- [`/correction-loop`](../../correction-loop/SKILL.md) to pin each class; [`/land-pr`](../../land-pr/SKILL.md) to ship.

**Order that matters:** discovery stays read-only until the user picks what to fix.

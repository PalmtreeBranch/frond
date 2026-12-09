# Playbook: Ship queue

**Goal:** every item in the list reaches the agreed done level, one issue per branch and one branch per PR.

**Done when:**
- Every item maps to an issue (search before creating), with the user's scope notes kept word for word.
- One live status table shows each item's state.
- Each item reached the done level, or is reported as blocked with the exact reason, and no blocked item stalled the independent ones.

**Skills that usually help:**
- [`/work-queue`](../../work-queue/SKILL.md) runs the queue. Run dependent or same-file items in order from the latest base; run independent items in parallel worktrees, each subagent brief starting with `Read <path>/worker.md before anything else.`
- Per item, only when its risk calls for it: [`/feature-fit`](../../feature-fit/SKILL.md), [`/beta-testers`](../../beta-testers/SKILL.md), or [`/review`](../../review/SKILL.md). Do not add reviews as a blanket gate on routine items.
- [`/land-pr`](../../land-pr/SKILL.md) to land each ready PR; [`/stakeholder-reply`](../../stakeholder-reply/SKILL.md) to draft updates for anyone waiting (never sent without a yes).
- After a long run with recurring friction: [`/correction-loop reflect`](../../correction-loop/SKILL.md).

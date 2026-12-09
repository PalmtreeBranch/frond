# Standing authority

A standing authority file lists the actions the user has pre-approved in one repo, so agents stop asking "merge it?" or "run the migration?" every time. Without it, an agent asks before every external step, and the user answers "yes" again and again.

## Where it lives

Agents look in this order and use the first one they find:
1. `.frond/authority.md` in the repo root.
2. A `## Standing authority` section in the repo's `AGENTS.md`.

Only the user writes or edits it. An agent never adds an entry, because a self-granted approval is not an approval.

## Format

One line per action: the action, then its conditions. Keep it short and concrete; vague entries ("deploy stuff") do not count.

```markdown
# Standing authority

- merge-on-green: merge my own PRs when every required check is green on the head SHA (pinned merge, no admin bypass)
- release-after-merge: trigger the release workflow after a merge to main when I asked to ship
- apply-migrations: run `supabase db push` after a clean `--dry-run` on the same branch, then confirm the migration list
- auto-fix-ci: push fixes for CI failures this PR caused, within the 2-round limit
- test-calls: place up to 5 test calls per task to our own demo numbers
- paid-api-tests: spend up to 2 USD of provider credits per task on test runs
- browser-setup: use my signed-in browser to change settings in our own vendor dashboards (not billing)
```

## What it can never cover

These stay behind a yes in the current turn, whatever the file says, because a wrong guess reaches a real person or cannot be undone:
- Messages to customers, partners, colleagues, or the public (email, SMS, chat, posts).
- Writes to live customer records (bookings, accounts, orders). Schema migrations are not records, so `apply-migrations` can be listed.
- Force-pushes, bypassing branch protection, or editing CI rules to get a pass.
- Deleting data, issues, or branches the agent did not create.
- Purchases, billing changes, refunds, or moving money.
- Entering passwords, card numbers, or other secrets.

## How agents use it

- An action on the list runs without a question, and the agent lists it in the receipt (`Check | Result | Evidence`) with its evidence.
- An entry's conditions are part of it. If `apply-migrations` says "after a clean dry-run" and the dry-run shows a destructive change, the agent stops and asks.
- If the file is missing, agents fall back to the normal pause list in `frond-mode`.

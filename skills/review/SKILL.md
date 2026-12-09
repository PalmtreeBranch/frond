---
name: review
description: "Independent read-only review of a committed branch, at the depth the change needs: narrow (name the one safety fact and prove it by running code), standard (one fresh reviewer checks the diff against the intent), or council (three model families review blind in parallel). The owner verifies every finding against the code and records its fate. Nerf, cache-wall, and test-gaming checks load only when the diff touches those surfaces, or on a dedicated nerf audit. Use for /review, 'what could this break?', a pre-ship or pre-merge review, a council review of auth, billing, tenancy, or migrations, or a cross-provider nerf audit of AI-authored code."
---

# Review

The session that wrote a change shares the blind spots that created its bugs. A review is a fresh, read-only look at the committed change against what it claims to do, at the lowest cost that fits the risk.

**Done when:** every finding has a verified fate, and the user has one verdict tied to a full `head` SHA.

Read [`../../docs/harness.md`](../../docs/harness.md) to map subagents and model families to the active runtime.

## Pick the depth

| Depth | Use it for | Shape |
| --- | --- | --- |
| `narrow` | A small diff you do not fully trust, "what could this break?", or "one short review" | You, no subagents. Prove the one safety fact with code. |
| `standard` (default) | Changes to user-facing behavior, state writes, bookings, billing, or notifications | One fresh read-only reviewer, then your verification. |
| `council` | Auth, tenancy, billing, migrations, critical flows, or when the user asks | Three reviewers from three model families, blind and in parallel. |
| `nerf` | A dedicated audit of an AI-authored branch or repo for silent nerfs, cache walls, or check gaming | One cross-provider auditor using [`references/nerf-checks.md`](./references/nerf-checks.md). |

The user's words decide ("a short review" means `narrow`). If the risk is unclear, use `standard`.

## Inputs

- `base`: target branch (default `origin/main` or the repo's integration branch).
- `head`: the committed full 40-character SHA. Commit first; never review a dirty working tree, because the next agent cannot see what you saw.
- `intent`: what changes and what must stay unchanged, in plain words.
- `round`: count it from the `Finding fates` already on this PR or branch (`prior rounds + 1`). A caller-supplied `round: 1` does not reset the count.
- `author_provider`: from the branch prefix, commit trailers, or PR metadata, so a reviewer from another model family can be picked when one is available.

Reviewers read only committed state: `git diff <base>...<head>`, `git show <head>:<path>`, `git grep -n <pattern> <head>`. They never edit files or touch production.

---

## Narrow: prove the one safety fact

Most risky-looking changes are safe because of one assumption ("the migration backfills before `NOT NULL`", "no webhook consumer reads the old key"). Find it and prove it.

1. Read the full diff, including implicit changes: defaults, nullability, ordering, timing.
2. Name the one safety fact.
3. Trace where grep stops: DB columns, RLS, SQL functions and workers that read the same rows; API and webhook JSON and client caches; env vars, flags, and tenant config at on, off, and absent; the installed version of third-party code (read `node_modules` or the lockfile, not memory); render, effect, retry, and cleanup timing.
4. Prove the fact as far down this ladder as is cheap, and say where you stopped: assertion only (worthless alone), `file:line` pointer, step-by-step trace, an executed check against the real code, a live repro. Aim for an executed check. If you cannot run one, mark the fact `unproven`.

Report: what changes (2-3 sentences), the safety fact with its evidence level and command output, confirmed risks with `file:line` and impact, what you checked and cleared, and the cheapest check to keep so it cannot regress.

## Standard: one fresh reviewer

Spawn one read-only reviewer with fresh context, from a different model family than `author_provider` when the runtime offers one (state it in one line if not). Give it the goal, `base`, `head`, `intent`, the git commands above, and the questions below as a menu. It applies the ones the diff calls for; it does not walk every question on every diff.

- **Callers:** every caller of each changed function at `head`, every branch condition (mode, channel, flag, config), and proof that paths the intent promises to leave alone are unchanged.
- **Sequences:** for each write, side effect, or notification: twice in a row, `A` then `B` and `B` then `A`, retry after timeout, two at once, failure midway, async job versus synchronous flag. Report any duplicate, silent drop, wrong message, or inconsistent state.
- **Blast radius:** every flag and setting the code reads, at its extremes; notification recipients and opt-outs; tenant scoping on every read and write; PII, secrets, or raw errors in logs; new dependencies (exact version and whether needed).
- **Proof:** every changed test. Flag a removed, loosened, or skipped assertion (quote old and new lines), a vacuous assertion that passes without the fix, a new mock that hides a real boundary, and edits outside the intent. The only valid test removal is a [`/test-fit`](../test-fit/SKILL.md) PR with a Coverage Equivalence Receipt.
- **Nerf surfaces:** if the diff touches outbound filters, regex guards, denylists, prompt builders or `cache_control`, model routers, ML inference or training config, or CI check scripts, also apply [`references/nerf-checks.md`](./references/nerf-checks.md). This is where silent product nerfing hides.

Split into a second reviewer only when the diff has two parts that need different context (for example a migration and a UI flow), never as a fixed set of roles.

The reviewer returns findings (`severity: blocker|major|minor`, `title`, `evidence: file:line + path + trigger input`, `suggested_fix`), a `paths_checked` list ("nothing found" without it is invalid), and the 3 `file:line` spots a human should read. Report a `minor` only with a concrete user, cost, or maintenance risk.

## Council: three families, blind

1. **Seats.** Read `~/.config/frond/models.md` (or the repo's orchestration rules) and pick three distinct model families plus one stand-in. Never bill outside the user's subscription without approval. On a single-family runtime, say so. If `council-mode: single-family-fallback` is set, run the single-family panel and label it as such; otherwise ask whether to run it or switch runtimes. Announce the seats in one line, because each seat spends quota.
2. **Parity.** Every seat gets the same diff, intent, file access, and context budget. Never summarize or truncate context for one provider and not another. No provider is sole judge or tie-breaker; you verify every finding against `head`.
3. **Round 1.** Launch all seats in one turn, read-only, with the same brief as a standard reviewer plus: `Council review of <change>, round <n>, seat <family>. Read-only.` Each seat ends with `VERDICT: APPROVE` (no blocker or major survives) or `VERDICT: BLOCK`. No seat sees another's output.
4. **Merge.** Number the merged list `cross:0..n`. Two findings merge only when they describe the same wrong outcome on the same path. Keep which seats raised each one and the highest severity.
5. **Later rounds.** Fresh seats review only `<since>...<head>` and get the merged list with fates. For each settled item they reply `ACCEPT`, or `OBJECT` with a code path and input. An evidenced `OBJECT` reopens the item.
6. **Approved** when every seat returns `APPROVE` in the same round, no `OBJECT` is open, and every blocker and major is `fixed`, `wrong`, or `intended` with evidence.

A seat that fails, times out, or hits a quota is never an approval. Fill it with the stand-in at once (retry a transient non-quota error once). Fewer than three seats is not a council; ask the user.

## Nerf: dedicated audit

Follow [`references/nerf-checks.md`](./references/nerf-checks.md) in full. It is strictly read-only and applies the cross-provider auditor rule.

---

## Verify every finding yourself

A reviewer's claim, a refutation, or three seats agreeing is not proof. For each finding:

1. **Merge by user-visible wrong outcome**, not by shared function. Every raw finding lands in exactly one merged item.
2. **Try to refute each blocker and major** by re-reading the code at `head`. Confirm it only if the path exists and gives the claimed outcome. A contract that accepts a harm does not refute it: confirm it and note that the contract accepted it, so the human decides.
3. **"Old behavior" needs proof at `base`** (`git show <base>:<path>`). Code this diff added is never old behavior.
4. **Set severity by impact.** Ordinary actions that cause data loss, duplicates, silent product nerfing, or a false confirmation to a user are at least `major`. Reviewers often under-rate silent drops as `minor`; promote them when they hold.
5. **Fix every confirmed blocker and major** in new commits, each with a check that goes red when the fix is reverted.

Record one `Finding fates` JSONL line per item on the PR or issue:

```jsonl
{"head":"<40-char-SHA>","round":1,"finding":"confirmed:0","fate":"fixed","evidence":"<fix SHA; check name and red-without-fix result>"}
```

Fates: `fixed` (fix SHA and a check that fails without it), `wrong` (the code path that disproves it), `intended` (why it stands and that no user is harmed), `ignored` (`minor` only, with a reason and an issue link).

## Rounds

Rounds 2 and later review only `<since>...<head>`, never repeat settled findings unless the new diff makes them worse, and check that each `fixed` bug was fixed as a class across every instance.

After round 3, stop and report before going on: the open items, the evidence on each side, and your recommendation (one more round, or simplify the design and restart at round 1). Many rounds usually mean the design is the problem, so the user decides whether a fourth round is worth it. Count rounds statefully from the recorded fates so a default `round: 1` cannot reset the count.

## Hard rules

- Reviewers are strictly read-only. Briefs point at code only: no production data, customer PII, secrets, or account IDs.
- On a quota or rate-limit error, stop retrying that provider and fail over to the stand-in, or stop and report.
- Record the result in the PR body or an issue comment: depth, reviewers and models (and any stand-in and why), reviewed `head` SHA, round count, per-seat verdicts for a council, and the `Finding fates` block.
- If a bug escapes review and ships, save its `base`, `head`, `intent`, harm, and the finding that should have caught it in the repo's review calibration set, so review prompts can be tested against real misses.

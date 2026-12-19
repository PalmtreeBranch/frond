# frond skill index

Use this list in help mode, or when two skills look alike. Each skill's own description says when it applies.

| What you want to do | Skill | Example prompt |
| --- | --- | --- |
| Run a non-trivial task end to end, or ask which skill to use | [`/frond-mode`](../SKILL.md) | `/frond-mode fix the double-submit bug on the billing page and verify it live` |
| Configure models for this tool | [`/setup-frond`](../../setup-frond/SKILL.md) | `/setup-frond` |
| Decide whether an idea, issue, or stuck task is worth building now | [`/business-value`](../../business-value/SKILL.md) | `/business-value is VOC-142 worth building now given our 2-month growth plan?` |
| Make a vague idea or rough ticket sharper before coding | [`/sharpen`](../../sharpen/SKILL.md) | `/sharpen add exportable monthly reports to the portal` |
| Push a modest request 10x-100x with a hard invariant and proof bar | [`/be-delusional`](../../be-delusional/SKILL.md) | `/be-delusional make the CSV import a bit faster` |
| Check whether a UI feature belongs, and catch visual AI slop | [`/feature-fit`](../../feature-fit/SKILL.md) | `/feature-fit should we add a new status card to the portal home?` |
| Work through an ordered list of issues (1 issue = 1 PR) | [`/work-queue`](../../work-queue/SKILL.md) | `/work-queue do VOC-120, VOC-124, and VOC-129 in order to PR open` |
| Fix a bug repro-first, including from a customer report | [`/repro-first`](../../repro-first/SKILL.md) | `/repro-first turn this support screenshot into a replay test and fix it` |
| Iterate on a stubborn bug, eval score, or metric until it plateaus | [`/hill-climb`](../../hill-climb/SKILL.md) | `/hill-climb raise our booking eval from 72% to 95%` |
| Unblock a stuck non-sensitive task with a fresh model | [`/strongman`](../../strongman/SKILL.md) | `/strongman push this local Playwright setup over the finish line` |
| Write or audit multi-language UI copy | [`/locale-craft`](../../locale-craft/SKILL.md) | `/locale-craft audit the new Swedish and Dutch strings in this diff` |
| Build a safe `verify-<app>` browser CLI | [`/create-ui-verification-skill`](../../create-ui-verification-skill/SKILL.md) | `/create-ui-verification-skill` |
| Test live UI with real-world personas | [`/beta-testers`](../../beta-testers/SKILL.md) | `/beta-testers 5 personas on balanced focusing on /onboarding` |
| Strip slop comments and unsafe suppressions before review | [`/comment-cleanup`](../../comment-cleanup/SKILL.md) | `/comment-cleanup` |
| Deduplicate parallel helpers in small closed-loop PRs | [`/consolidate`](../../consolidate/SKILL.md) | `/consolidate --batches 3 deduplicate webhook and retry helpers` |
| Audit CI and tests for bypasses, gaps, slow runs, and sprawl | [`/test-fit`](../../test-fit/SKILL.md) | `/test-fit --batches 3 fix CI bypasses and trim redundant checks` |
| Move AI rules from prompts to code, schemas, tool gates, and blind evals | [`/code-not-prompts`](../../code-not-prompts/SKILL.md) | `/code-not-prompts audit the voice agent prompt and move code rules out` |
| Review a committed branch (narrow, standard, council, or nerf) | [`/review`](../../review/SKILL.md) | `/review narrow what could changing this webhook payload break?` |
| Full security, scalability, performance, and AI-integrity audit | [`/system-audit`](../../system-audit/SKILL.md) | `/system-audit full --explorers balanced --chief deep` |
| Merge when green, release, and verify live | [`/land-pr`](../../land-pr/SKILL.md) | `/land-pr merge when green and verify live` |
| Draft an email, SMS, or chat update from verified facts | [`/stakeholder-reply`](../../stakeholder-reply/SKILL.md) | `/stakeholder-reply draft a Swedish email to Anna saying it is live` |
| Write a paste-ready handover for another agent, thread, or tool | [`/handover`](../../handover/SKILL.md) | `/handover write a prompt so a Codex agent can finish VOC-4019` |
| Humanize or audit copy a person will read | [`/anti-ai-writing`](../../anti-ai-writing/SKILL.md) | `/anti-ai-writing edit the launch post in content/blog/new-harness.md` |
| Turn a repeated mistake into a structural fix, or reflect on a session | [`/correction-loop`](../../correction-loop/SKILL.md) | `/correction-loop reflect` |

## Close calls

- **`/sharpen` vs `/be-delusional` vs `/hill-climb`:** `sharpen` makes a vague task deeper, not bigger; `be-delusional` pushes a clear task 10x-100x on the same axis and stops at a prompt; `hill-climb` executes a measured target. Typical order: sharpen, then be-delusional, then hill-climb.
- **`/review` depths vs `/system-audit`:** `review narrow` proves one safety fact for a small diff; `review` (standard) is one fresh reviewer before a PR; `review council` adds three model families for auth, billing, tenancy, or migrations; `review nerf` is a cross-provider forensic audit of AI-authored code; `system-audit` covers the whole repository.
- **`/feature-fit` vs `/beta-testers`:** `feature-fit` decides before coding whether a UI element belongs and checks it for visual slop; `beta-testers` clicks through the built UI as real users.
- **`/anti-ai-writing` vs `/stakeholder-reply` vs `/locale-craft` vs `/comment-cleanup`:** `anti-ai-writing` is the style pass for any prose; `stakeholder-reply` adds message structure, verified facts, and the send gate; `locale-craft` owns translation and ICU safety; `comment-cleanup` handles code comments.
- **`/handover` vs `/stakeholder-reply`:** `handover` briefs another agent; `stakeholder-reply` writes to a person.
- **`/consolidate` vs `/test-fit` vs `/comment-cleanup`:** `comment-cleanup` works inside one diff; `consolidate` deduplicates production code one closed-loop PR at a time; `test-fit` does the same for CI and tests.
- **`/code-not-prompts` vs `/correction-loop` vs `/hill-climb` vs `/repro-first`:** `repro-first` reproduces and fixes any bug with a minimal check; `correction-loop` stops repeated engineering mistakes across code/types/lint/tests/docs; `hill-climb` iterates one hypothesis at a time on a frozen metric until plateau; `code-not-prompts` specifically keeps AI product behavior out of prompt soup using the five-level AI ladder, blind eval gates, and anonymized AI regression evals.

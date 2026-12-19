---
name: code-not-prompts
description: "Keep AI product behavior out of prompt soup by climbing a five-level enforcement ladder (deterministic code > typed schema/tool contract > tool-surface gating > deterministic output guard > prompt last resort), requiring blind eval proof for every prompt rule, and turning every production AI bug into an anonymized permanent regression eval. Built for solo builders and small teams shipping small PRs with zero enterprise bloat. Use for /code-not-prompts, adding or editing LLM prompts, auditing prompt bloat, or turning a production AI bug into an eval."
---

# Code, not prompts

Every prompt line you add is unverified behavior that drifts on the next model update, burns tokens on every turn, and hides bugs behind vague prose. For solo builders and small teams, the fix is not a giant eval platform or prompt-governance committee: it is **small, independently mergeable PRs** that move rules into deterministic code and force every surviving prompt line to earn its seat with blind eval proof.

Read [`../../docs/guardrails.md`](../../docs/guardrails.md) for the Receipt Table format and anti-nerfing rules.

## Hard rules

1. **Never add a prompt rule when deterministic code can enforce it.** If a rule checks state, dates, permissions, counts, formatting, routing, or tool preconditions, climb the ladder below before writing a single word of prompt text.
2. **No prompt line survives without blind eval proof.** Keep a prompt rule only when a frozen blind eval on real or representative inputs proves it measurably beats the baseline without it, past noise. Delete lines that do not move pass rates.
3. **Never paste failing eval cases into the prompt.** Overfitting prompts to test fixtures fakes green scores and breaks real users. Generalize the mechanism (prefer code at Levels 1-4) and check every prompt edit for fixture leaks.
4. **Strip all personal data before saving any eval case.** Replace names, phone numbers, emails, account or venue names, booking IDs, tokens, and free-text PII with synthetic placeholders. Never commit customer PII to git.
5. **Never weaken the eval harness or skip noise checks to ship a prompt edit.** Keep train and test splits frozen, keep changes to one small focused PR per batch, and never silently nerf legitimate product behavior (see [`../review/references/nerf-checks.md`](../review/references/nerf-checks.md)).

---

## The five-level AI enforcement ladder

Enforce every AI behavior at the **highest level that holds**, in strict order. Move down a rung only when you can state in one sentence why every rung above it cannot express the rule.

| Level | Mechanism | Examples | Prompt cost |
| --- | --- | --- | --- |
| **1. Deterministic code / state machine** | App code decides flow, branches, calculations, and eligibility before or around the model call | Compute available slots, total price, tax, retries, auth, tenant scoping, and step transitions in code; never ask the model to do math or enforce workflow order | 0 tokens, 100% reliable |
| **2. Typed schema & tool contract** | Compiler-checked types, Zod/JSON Schema, enums, ranges, and strict parameter validation at tool boundaries | Reject malformed phone numbers, out-of-range dates, missing IDs, or invalid enum values with structured errors the caller handles | Minimal |
| **3. Tool-surface gating** | Hide or disable tools the model must not call in the current state or role | Do not expose `cancel_booking` to unauthenticated guests or `issue_refund` when no paid order exists; gate by code flags and session state, not "please don't call X" | 0 prompt rules |
| **4. Deterministic post-processor / output guard** | Validate, normalize, strip, or block output after generation with pure code (scoped strictly to real harm or format invariants) | Enforce length caps, JSON parsing, citation/URL existence checks against fetched records, and exact redaction rules; never ship blunt substring blocklists that silently nerf valid content | Predictable fallback |
| **5. Prompt instruction (last resort)** | Natural-language guidance in the system or task prompt | Tone, phrasing, conversational nuance, disambiguation judgment, or soft preferences that Levels 1-4 genuinely cannot express | Must pass the blind eval gate |

---

## The blind eval gate (mandatory for Level 5)

Before keeping any new or existing prompt line:

1. **Outcome-first metric:** grade real user-facing outcomes and side effects (correct tool call, right booking state, right answer, zero forbidden actions), never whether the output echoes prompt wording.
2. **Frozen train/test split:** split cases into a small tuning set (to inspect failures and form hypotheses) and a held-out blind test set (never read while tuning). Freeze both before editing the prompt. For small teams, 10-30 clean representative cases per critical flow beats a bloated benchmark nobody runs.
3. **Measure the noise floor:** run the baseline multiple times (or at least enough repeats to see run-to-run variance on the model and temperature you ship). Record the spread before declaring a win.
4. **Keep-or-revert verdict:**
   - Compare **with** vs **without** the prompt line on the held-out blind test set.
   - **Keep** only if pass rate improves past the measured noise floor with zero regressions on critical side-effect checks.
   - **Revert / delete** if flat, within noise, or worse. "Might help" and "feels safer" are not passing verdicts.
5. **Calibrated swap-blind judge (tone and clarity only):** use an LLM judge only for subjective Level 5 qualities (tone, clarity, natural phrasing) that deterministic checks cannot score. Always run pairs in both orders (A/B and B/A), hide which output is baseline vs candidate, keep it calibrated against a handful of human-labeled anchors, and use a different model family than the generator when available (never let one model silently rubber-stamp itself).
6. **Fixture leak check:** inspect the prompt diff against the eval fixtures. Reject any edit that embeds test strings, verbatim failing inputs, synthetic names, or special-case examples copied from the eval set.

---

## Four modes

### 1. Pre-edit gate (`/code-not-prompts <proposed rule or prompt diff>`)
Run before editing any prompt, system message, or agent instruction:
1. State the exact failure or desired behavior in one sentence.
2. Walk the five-level ladder from Level 1 to Level 5. Stop at the highest level that holds.
3. If the answer is Levels 1-4, implement the code, schema, tool gate, or post-processor instead of editing the prompt.
4. If the answer is truly Level 5, explain why Levels 1-4 fail, define the outcome metric and frozen train/test split, run the baseline (with noise floor), apply the single smallest prompt edit, and run the blind eval gate before keeping it.

### 2. Prompt-to-code audit (`/code-not-prompts audit <prompt file or folder>`)
Break an existing prompt into individual rules or paragraphs and assign every item exactly one verdict:

| Verdict | When it applies | Required action |
| --- | --- | --- |
| **`MOVE TO CODE`** | Rule describes logic, math, dates, workflow order, retries, tenant rules, or output checks that deterministic code can handle | Implement at Level 1 or Level 4 in a small PR, add a behavioral check, and delete the prompt line |
| **`CONSTRAIN SCHEMA`** | Rule tells the model how to format fields, IDs, enums, or required parameters | Tighten the JSON Schema / Zod / typed tool contract (Level 2) and delete the prompt line |
| **`GATE TOOL`** | Rule asks the model not to call a tool in a given state, role, or flow | Filter the exposed tool list in code based on state/role (Level 3) and delete the prompt line |
| **`PROVE BY EVAL`** | Genuine Level 5 judgment or tone rule with no blind eval proof yet | Keep temporarily only until you run the blind eval gate (with vs without); delete if it fails to beat noise |
| **`DELETE`** | Redundant with code/schema, contradicted elsewhere, leaked eval fixture, dead feature, or failed blind eval | Delete in the same small PR and cite the proof (enforcing code path or eval delta) |

Ship migrations in small, independently mergeable PRs (one coherent rule cluster per PR). Never rewrite an entire production prompt and its tool layer in one giant branch.

### 3. Production AI bug -> regression eval (`/code-not-prompts bug <incident, log, or report>`)
Run whenever a real call, chat, email, or agent run goes wrong in production:
1. **Reproduce and sanitize:** follow [`../repro-first/SKILL.md`](../repro-first/SKILL.md) rules. **Strip all personal data** (names, phones, emails, venue/account names, tokens, transcripts containing PII) and extract only the minimal state, settings, tool outputs, and user turns that trigger the failure.
2. **Add the permanent regression eval case before marking done:** save the anonymized case into the project's canonical eval suite (held-out regression set) and run it to confirm it **fails before the fix**. Assert observable outcomes and side effects (bookings, payments, emails, SMS, webhooks, including `0` when nothing should fire).
3. **Fix at the highest ladder level that holds:** prefer Level 1-4 code/schema/tool-gate fixes over Level 5 prompt patches. If a Level 5 prompt change is genuinely required, run the blind eval gate so the fix does not regress other held-out cases or overfit to this one incident.
4. **Prove green and record:** confirm the new regression case passes, existing evals/tests stay green, and no personal data leaked into the fixture diff.

### 4. Pre-push diff audit (`/code-not-prompts` on a branch or PR)
Inspect `git diff <base>...HEAD` for every touched prompt string, system message, tool description, or LLM instruction:
1. Assign every added or changed line a ladder level (`L1`-`L5`) and one verdict (`MOVE TO CODE`, `CONSTRAIN SCHEMA`, `GATE TOOL`, `PROVE BY EVAL`, `DELETE`, or `KEEP (PROVEN)`).
2. Flag any prompt edit with no blind eval receipt, any fixture leak copied from failing evals, any new PII in eval fixtures, and any prompt bloat where an old rule should have been deleted.
3. For a broader cross-provider audit of whether a guard silently degrades product behavior, pair with [`../review/SKILL.md`](../review/SKILL.md) (`nerf` depth).

---

## Final output format

End every `/code-not-prompts` run with all three blocks (keep them compact):

### 1. Ladder / Verdict Table
```markdown
| Rule or diff hunk | Current home | Ladder level | Verdict | Action / Enforcing path |
| --- | --- | --- | --- | --- |
| <short rule summary> | <prompt file:line> | <L1-L5> | <MOVE TO CODE / CONSTRAIN SCHEMA / GATE TOOL / PROVE BY EVAL / DELETE / KEEP (PROVEN)> | <exact code path, schema, tool gate, or delete> |
```

### 2. Eval Receipt
Include this block for every kept Level 5 prompt line and every production AI bug fix (write `N/A (all changes moved to L1-L4 code)` when zero prompt lines survived):
```markdown
- **Metric & outcome assertions:** <what is graded, including side effects>
- **Split:** <train count> tuning / <test count> frozen blind test (regression case added: <path or none>)
- **Noise floor:** <measured variance across N repeats, temperature/model>
- **Result (without -> with):** <baseline %> -> <candidate %> (delta <+/-X%>, verdict: KEEP / REVERT / DELETE)
- **Judge (if tone/clarity):** <swap-blind A/B + B/A, calibration anchor count, judge model family, or N/A>
- **Fixture leak & PII check:** <pass / finding>
```

### 3. Receipt Table
```markdown
| Check | Result | Evidence |
| --- | --- | --- |
| Ladder / diff audit | Pass / Fail | <files and lines audited> |
| Blind eval gate | Pass / N/A / Fail | <command, split, noise floor, delta> |
| Anonymized regression eval | Pass / N/A | <red-before-fix and green-after-fix case path> |
| Fixture leak & PII sweep | Pass / Fail | <diff paths checked, 0 leaks / 0 PII> |
```

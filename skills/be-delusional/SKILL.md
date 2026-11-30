---
name: be-delusional
description: "Rewrite a modest prompt or ticket into an order-of-magnitude target on the same axis (10x-100x faster, 50%+ less code, every past bug turned into a permanent check, or exhaustive proof), fenced by a hard invariant and an objective proof bar with an honest floor. Strikes human-team time estimates and re-scopes in agent time. Does not implement the task: hands back one copyable prompt and stops. Use for /be-delusional when a request aims too low or an agent scopes itself down."
disable-model-invocation: true
---

# Be delusional

Incremental prompts get incremental work. Ask to "make this a bit faster" and you get a minor tweak. Ask to "make this 100x faster" and the target itself forces profiling, algorithmic redesign, and deleting whole layers. **The target decides which solutions are even on the table.**

This skill raises the target, not the risk. Do not implement the task; rewrite the prompt, then stop.

## Why: the calibration gap

Frontier agents routinely underrate themselves. They borrow estimates from human teams ("2-3 weeks for 4 engineers", "needs a dedicated sprint") for work an agent can finish in an afternoon, then quietly shrink the plan to match the estimate. That self-imposed ceiling, not capability, is usually what caps the result. `/be-delusional` removes the false ceiling and keeps every real guardrail.

## Hard rules

1. **Same axis, bigger number.** Push the axis the user already cares about (latency, memory, cost, build time, token usage, code size, bug classes, proof coverage). Never bolt on unrelated scope (new features, new UI, a rewrite in another language) to look ambitious. Pair with [`/feature-fit`](../feature-fit/SKILL.md) if anything visible would change.
2. **Ambition lives in the target, not the diff.** A 100x target still ships as small, closed-loop PRs. The rewritten prompt must ask for stages that are each independently mergeable, measured, and green.
3. **Never weaken the hard invariant to hit the target.** Never delete, skip, or loosen a test; never drop required behavior, error handling, security checks, or user/owner data; never add a hidden nerf to make a number move.
4. **No faked wins.** The metric comes from a frozen harness measured before the first edit. Never game it: no caching the benchmark input, no skipping work the benchmark cannot see, no mocking the slow path, no moving the cost somewhere unmeasured.
5. **Honest floor beats fake 100x.** If physics or architecture caps the target (network round trips, disk or memory bandwidth, a third-party API's latency, a provider rate limit), the prompt must ask for a ceiling proof: the measured floor and the component that sets it. Landing 12x with a proven floor is a win. Claiming 100x without proof is a failure.
6. **Stop after writing the prompt.** The user reviews and edits it before anything runs.

---

## Step 0: Recalibrate the estimate (agent time, not team time)

- If the request, the ticket, or your own first instinct contains a human-team estimate ("a quarter", "2-3 sprints", "too big for one PR"), strike it.
- Re-estimate in agent time: count the real steps (read, profile, change, measure) and how many can run as parallel subagents.
- Treat "too big for one session" as a reason to **stage** the work, never as a reason to **shrink** the target.

## Step 1: Ground it (minutes, not hours)

Read the code the request touches and, when cheap, capture a real baseline so the target is a number and not a vibe:
- **Speed/size/cost:** run the existing benchmark, build, or bundle report once.
- **Code mass:** count lines, files, dependencies, or config keys on the target surface.
- **History:** count past bug-fix commits on the surface (`git log --oneline --grep=fix -- <path>`).
- **Surface:** count endpoints, flags, or entry points that would need coverage.

Do not start optimizing. If no baseline is cheap, say what the first step of the rewritten prompt must measure.

## Step 2: Lay out four things

1. **The tame ceiling:** the modest, local-minimum improvement the current request is implicitly settling for (for example: "add an index and shave 30%").
2. **The order-of-magnitude lever:** pick **one** lever (two at most) that pushes the same axis 10x-100x. Say in one line why it fits and which levers you rejected.

   | Lever | What it forces | Frond skill that executes it |
   | --- | --- | --- |
   | **10x-100x leap** | Push a measurable metric (latency, memory, cost, build time, token usage) far past what tuning can reach: profile, then redesign the algorithm, data layout, or architecture | [`/hill-climb`](../hill-climb/SKILL.md) with the new target as Definition of Done |
   | **Radical subtraction** | Delete 50%+ of the code, config, dependencies, or steps while preserving every required behavior | [`/consolidate`](../consolidate/SKILL.md) (Deletion Test + Semantic Equivalence Gate) |
   | **Total systematization** | Sweep the entire history or surface (every past bug in `git log`, every endpoint, every flag) into permanent automated checks or property tests | [`/correction-loop`](../correction-loop/SKILL.md) and [`/test-fit`](../test-fit/SKILL.md) |
   | **Exhaustive proof or counterexample** | Extract implicit invariants and formally verify them, fuzz them, or surface concrete counterexamples | [`/repro-first`](../repro-first/SKILL.md) for each counterexample found |

3. **The hard invariant:** the non-negotiable guardrail that keeps an aggressive target from becoming vandalism ("without breaking any existing behavior", "zero regressions on the full test suite", "same public API and output bytes", "no new runtime dependencies").
4. **The proof bar:** the objective benchmark, test suite, diff stat, or ceiling proof that verifies success, plus the **honest floor** clause for when physics or architecture caps the full target.

## Step 3: Write the upgraded prompt

Write it in **one** fenced, copyable block. Fill every `<...>`; delete lines that do not apply. Keep it under 20 lines.

```text
Goal: take <axis> on <surface> from <baseline> to <target> (<N>x / <N>% less).
Lever: <lever>. Do not add unrelated features, UI, settings, or dependencies.
Hard invariant: <invariant>. Any change that breaks it gets reverted, not patched over.
Baseline first: run <frozen command> and record the result before any edit. Never change the harness.
Approach: measure before guessing. Rank the top costs by measured share, then attack the biggest one structurally (algorithm, data layout, deleting layers), not by tuning constants.
Ship in stages: each stage is one small PR with its own before/after number and a green invariant.
Proof bar: <benchmark / test suite / diff stat>. Report baseline -> final with the exact command output.
Honest floor: if <target> is capped by physics or architecture, stop at the cap and report the measured floor and the component that sets it. Do not game the benchmark to close the gap.
Calibration: this is agent-hours of work, not a multi-week team project. Do not shrink the target to fit a human-team estimate; stage it instead.
Run with: </hill-climb | /consolidate | /test-fit | /frond-mode>.
```

## Step 4: Stop

Reply with exactly:
1. Four tight bullets: tame ceiling, lever (and rejected levers), hard invariant, proof bar.
2. The single prompt block.
3. One line: "Review or edit the prompt, then run it."

Do not start the work in the same turn, even if the prompt looks obviously right.

---

## Worked example

Request: *"Can you make the CSV import a bit faster?"*

- **Tame ceiling:** batch the inserts and get maybe 2x on a 50k-row file.
- **Lever:** 10x-100x leap on import wall-clock time. Rejected: radical subtraction (the importer is small), systematization (no bug history on this path).
- **Hard invariant:** byte-identical database state and identical row-level error report for every fixture in `tests/fixtures/imports/`.
- **Proof bar:** `npm run bench:import -- 500k.csv` median of 5 runs, plus the full import test suite green. Honest floor: Postgres `COPY` throughput on the same machine.

```text
Goal: take CSV import wall-clock time for a 500k-row file from <baseline>s to under 1/50 of that.
Lever: 10x-100x leap. Do not add new import options, UI, or dependencies beyond the existing Postgres driver.
Hard invariant: byte-identical DB state and identical row-level error report for every fixture in tests/fixtures/imports/. Any change that breaks it gets reverted.
Baseline first: run `npm run bench:import -- 500k.csv` 5 times and record the median before any edit. Never change the bench script.
Approach: profile first. Rank parse, validate, and write by measured share, then redesign the biggest one (streaming parse, set-based validation, COPY instead of row inserts), not constant tuning.
Ship in stages: one small PR per bottleneck, each with its own before/after median and green import tests.
Proof bar: bench median baseline -> final with raw output, plus the full import test suite.
Honest floor: if the target is capped, report raw `COPY` throughput for the same file on the same machine as the floor and stop there.
Calibration: this is agent-hours of work, not a multi-week team project. Stage it instead of shrinking it.
Run with: /hill-climb.
```

## When not to use

- **Production incidents:** restore service first ([`/repro-first`](../repro-first/SKILL.md)), get delusional afterwards.
- **Irreversible or sensitive surfaces:** live customer data, billing, outbound messages. The target may be bold; the execution still follows the normal autonomy boundaries.
- **No measurable axis and none can be built:** say so instead of inventing a number. Pure taste or product calls belong to the user.
- **Ambiguous requests:** run [`/sharpen`](../sharpen/SKILL.md) first. `sharpen` makes a task deeper; `be-delusional` pushes a clear task an order of magnitude further on the same axis.

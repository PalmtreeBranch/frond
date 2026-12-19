<img src="./assets/logo.png" alt="frond logo" width="80" height="80" />

# frond

[![Validate & Security Audit](https://github.com/PalmtreeBranch/frond/actions/workflows/ci.yml/badge.svg)](https://github.com/PalmtreeBranch/frond/actions/workflows/ci.yml)

I'm Herman Palmgren ([X](https://x.com/palmgren_herman), [YouTube](https://www.youtube.com/@HermanPalmgren), [TrustMRR](https://trustmrr.com/founder/hpalmtreebranch)), a founder and developer in Stockholm. "Palmgren" means palm branch in Swedish, which is where `frond` (and `PalmtreeBranch`) comes from.

I co-founded [VOCA](https://vocasolutions.com), where we build an AI receptionist that handles phone calls, chat, email, SMS, and social messages for local businesses and books into their existing systems, in seven languages. Before and alongside VOCA, I built and ran a bunch of bootstrapped businesses and apps: [Arboristbutiken](https://arboristbutiken.se) (arborist and tree-climbing gear e-commerce in Sweden), [Tree Nerd Academy](https://www.treenerdacademy.com) (ISA Certified Arborist exam prep with Chris Comer), VenturePals, [FrondFrame](https://frondframe.io), [MobiLaunch](https://mobilaunch.io), and several mobile apps including [ISA Flashcards](https://isaflashcards.com), [Arbster](https://apps.apple.com/app/arbster/id1661608920), [Steady](https://apps.apple.com/app/steady-fear-of-flying/id6764277758), and [Pouch Quit](https://apps.apple.com/us/app/pouch-quit-quit-nicotine/id6566173079).

Across my projects, this workflow lets me push and merge 300+ PRs a day with a <0.25% revert rate, backed by 1,100+ automated invariant checks across 336 API routes and 7 UI languages on VOCA alone.

## Why frond exists

AI coding agents are fast, and they are reckless.

Leave an agent alone for ten minutes and it will happily bolt four extra cards onto your dashboard, copy-paste a third parallel helper instead of fixing the first one, weaken a test to make CI turn green, break a webhook three files away, ship machine-translated Dutch that clips off a mobile screen, and tell you "it's fixed in production" before the deploy even ran. Tell it to "clean up the architecture" without guardrails and it does the opposite extreme: a 10,000-line mega-branch across twelve folders that nobody can review and that quietly breaks edge cases in production.

Most popular skill stacks solve this for huge engineering orgs with stacked PR trains and internal bots. If you are an indie hacker or a small team living in Linear or GitHub Issues, that is way too much ceremony.

`frond` is built around **small PRs and low reverts**: one focused change or one closed-loop cleanup per branch, backed by real runtime receipts instead of giant diffs or process theater. Here is how the pieces fit together:

- **Stop UI slop and wasted work before it gets written.** [`/business-value`](./skills/business-value/SKILL.md) checks real usage (PostHog, GA, DB) and your 1-3 month growth trajectory before you spend days building something nobody needs, or helps you decide whether to keep pushing when stuck. [`/feature-fit`](./skills/feature-fit/SKILL.md) pauses before you add another card, tab, or toggle to a portal and asks if it should just be a smart default, live inline, replace something old, or get cut.
- **Kill architectural and test-suite drift in small, closed-loop PRs.** [`/consolidate`](./skills/consolidate/SKILL.md) looks at high-churn hotspots with "Day 1 with full hindsight", applies Ousterhout's Deletion Test to shallow wrappers, proves semantic equivalence, locks a behavioral baseline, migrates every caller, and deletes the old v1 path in the same small, mergeable PR (never a 10,000-line refactor). [`/test-fit`](./skills/test-fit/SKILL.md) brings that exact discipline to CI and unit tests: catching bypassable CI gates and vacuous mocks, adding missing behavioral tests on unprotected critical paths, speeding up slow runs with measured wall-clock proof, and deleting redundant or `readFileSync`-theater checks with a Coverage Equivalence Receipt.
- **Catch real-user breakage before customers do.** [`/beta-testers`](./skills/beta-testers/SKILL.md) is my favourite skill in the whole stack. It spins up 10 realistic user personas (a 62-year-old who hates tech, a mobile-first thumb scroller, a double-clicker, a dark-mode skeptic, and more) to click through your actual app and hand back one reproducible bug report.
- **Stop sneaky breaking changes, silent nerfs, and fake green tests.** [`/review`](./skills/review/SKILL.md) picks the depth the change needs: `narrow` traces past grep and proves the one safety fact by running real code, `standard` sends one fresh reviewer at the diff and flags silent product nerfing and weakened or gamed tests, `council` puts 3 model families on a risky diff blind with equal context, and `nerf` runs a cross-provider forensic audit for Notes-App over-blocking, compute/cache walls, and rival-provider handicapping.
- **Turn real bugs and repeat mistakes into permanent checks.** [`/repro-first`](./skills/repro-first/SKILL.md) reproduces before fixing, and turns a support screenshot or call into an anonymized replay test. [`/correction-loop`](./skills/correction-loop/SKILL.md) fixes repeated mistakes at the highest level that holds (architecture, types, lint, test, docs last).
- **Ship honestly, without the yes-yes-yes.** [`/land-pr`](./skills/land-pr/SKILL.md) runs merge, migrations, release, and live check as one chain, pins merges to the checked commit SHA, and verifies the live deploy before anyone says "live". A per-repo [standing authority](./docs/authority.md) file lists what agents may do without asking. [`/handover`](./skills/handover/SKILL.md) writes a paste-ready brief for the next agent. [`/stakeholder-reply`](./skills/stakeholder-reply/SKILL.md) drafts a short human update from verified facts only and never sends without your yes. [`/anti-ai-writing`](./skills/anti-ai-writing/SKILL.md) strips AI tells from any copy a person will read, without inventing facts to sound specific.
- **Keep one rule over all of it: no receipt, no merge.**

Works from one repo across **Antigravity**, **Cursor**, **Claude Code**, **Codex**, **T3 Code**, **OpenCode**, **GitHub Copilot**, **Windsurf**, **Gemini CLI**, and any other Agent Skills runtime. Fork it, strip out whatever you do not need, and make it yours.

## Get started

Two steps:

1. Clone and symlink `frond` into your tools:

```bash
git clone https://github.com/PalmtreeBranch/frond.git ~/Developer/frond
~/Developer/frond/scripts/install.sh all
```

Or link one tool at a time:

```bash
~/Developer/frond/scripts/install.sh antigravity  # ~/.gemini/config/plugins/frond
~/Developer/frond/scripts/install.sh cursor       # ~/.cursor/plugins/frond
~/Developer/frond/scripts/install.sh claude       # ~/.claude/skills/*
~/Developer/frond/scripts/install.sh codex        # ~/.codex/skills/*
~/Developer/frond/scripts/install.sh opencode     # ~/.config/opencode/skills/*
~/Developer/frond/scripts/install.sh copilot      # ~/.copilot/skills/*
~/Developer/frond/scripts/install.sh windsurf     # ~/.codeium/windsurf/skills/*
~/Developer/frond/scripts/install.sh gemini-cli   # ~/.gemini/skills/*
~/Developer/frond/scripts/install.sh grok         # ~/.grok/skills/*
~/Developer/frond/scripts/install.sh agents       # ~/.agents/skills/* (shared path many other runtimes read)
```

2. Run [`/setup-frond`](./skills/setup-frond/SKILL.md) inside each tool you use. It detects only the models available in that runtime and saves them to its own section in `~/.config/frond/models.md` (`## antigravity`, `## claude-code`, `## cursor`, `## codex`, `## t3-code`, `## opencode`, `## copilot`, `## windsurf`, `## gemini-cli`, or any custom runtime name) so your Claude Code setup never clobbers your OpenCode, T3 Code, or Cursor setup.

Not sure which skill to run? Type [`/frond-mode`](./skills/frond-mode/SKILL.md) with no task, or ask it which skill fits.

## How it looks in practice

Mostly I start with [`/frond-mode`](./skills/frond-mode/SKILL.md), which picks one of 5 lean playbooks (`feature`, `bug-fix`, `ui-polish`, `audit-and-harden`, `ship-queue`), hands `worker.md` to subagents, and routes to the right skills as needed. You can also call any skill directly:

```text
worth building?:    /business-value check if VOC-142 is worth finishing or if we should cut it
anti-slop UI gate:  /feature-fit should we add a new status card to the portal home?
live persona QA:    /beta-testers 10 personas on balanced focusing on /onboarding
quick smoke QA:     /beta-testers 4 personas on deep on the new billing modal
risky small diff:   /review narrow check what changing this webhook payload could break
customer bug:       /repro-first turn this support screenshot into a replay test
multi-model review: /review council this auth migration before opening the PR
full system audit:  /system-audit full --explorers balanced --chief deep
cross-provider nerf:/review nerf audit this AI-authored branch for silent nerfs, cache/compute walls, and fake proofs
fast diff sweep:    /system-audit --scope diff
de-entropy batch:   /consolidate --batches 3 deduplicate webhook and retry helpers
audit & trim tests: /test-fit --batches 3 fix CI bypasses, fill gaps, and cut slow/redundant checks
code over prompts:  /code-not-prompts audit the voice agent prompt and move code rules out
run an issue list:  /work-queue do VOC-120, VOC-124, and VOC-129 in order to PR open
ship it cleanly:    /land-pr merge when green and verify live
customer update:    /stakeholder-reply draft a short Swedish email to Anna saying it is live
hand it over:       /handover write a prompt so a Codex agent can finish VOC-4019
de-AI some copy:    /anti-ai-writing edit the launch post in content/blog/new-harness.md
aim 10x higher:     /be-delusional make the CSV import a bit faster
climb an eval/fix:  /hill-climb get the booking eval above 95% and stop if gains plateau
unstick a loop:     /strongman push this local Playwright setup over the finish line
```

## All 24 skills

<details>
<summary>Open the full skill list</summary>

### Entry point and setup
| Skill | Use it when | What it does |
| --- | --- | --- |
| [`/frond-mode`](./skills/frond-mode/SKILL.md) | Starting any non-trivial task, or asking which skill to use | Picks one of 5 goal-and-done playbooks, propagates `worker.md` to subagents, follows the repo's standing authority, and ends with a receipt table. With no task it answers as frond help |
| [`/setup-frond`](./skills/setup-frond/SKILL.md) | First run or adding another tool | Detects models in any active runtime (Antigravity, Claude Code, Cursor, Codex, T3 Code, OpenCode, Copilot, Windsurf, Gemini CLI, or custom) and updates only its section in `~/.config/frond/models.md` |

### Plan and shape
| Skill | Use it when | What it does |
| --- | --- | --- |
| [`/business-value`](./skills/business-value/SKILL.md) | Prioritizing an idea/issue, or deciding whether to keep going when stuck | Checks real usage analytics (PostHog, GA, DB) and 1-3 month growth trajectory, then returns `BUILD NOW`, `BUILD NOW (CRITICAL FIX)`, `BUILD NOW FOR UPCOMING SCALE`, `SIMPLIFY`, `DEFER`, or `SKIP / STOP` |
| [`/sharpen`](./skills/sharpen/SKILL.md) | Starting from a vague idea or rough ticket | Rewrites the brief deeper (not bigger) with raw source files, cheap prototypes to run, and product calls left to you |
| [`/be-delusional`](./skills/be-delusional/SKILL.md) | A request aims for a small tweak, or an agent scopes down to a human-team estimate | Names the tame ceiling, picks one 10x-100x lever on the same axis (leap, radical subtraction, total systematization, or exhaustive proof), fences it with a hard invariant and a proof bar with an honest floor, then hands back one prompt and stops |
| [`/feature-fit`](./skills/feature-fit/SKILL.md) | Before adding a UI card, tab, or toggle, or auditing a UI diff | Forces a placement verdict (`CUT`, `DEFAULT`, `INTEGRATE`, `REPLACE`, or `NEW SURFACE`), counts load against numeric thresholds, and checks the rendered screen for visual AI-slop patterns |
| [`/work-queue`](./skills/work-queue/SKILL.md) | Working through an ordered Linear or GitHub issue list | One issue per branch and PR, one live status table, skips blocked items without stalling independent ones, hands PRs to `/land-pr` |

### Build, debug, and localize
| Skill | Use it when | What it does |
| --- | --- | --- |
| [`/repro-first`](./skills/repro-first/SKILL.md) | Fixing a bug, including from a customer screenshot, report, or call | Reproduces on the real surface first, writes the smallest failing-then-passing check, and ships the minimal root-cause fix; for customer reports it strips personal data and checks bookings, payments, and outbound messages |
| [`/hill-climb`](./skills/hill-climb/SKILL.md) | Pushing a low eval score, perf metric, or stubborn bug until gains plateau | Sets a frozen baseline and definition of done, loops one hypothesis at a time (keep or revert), pivots at plateaus, and stops cleanly when incremental gains run out |
| [`/strongman`](./skills/strongman/SKILL.md) | An agent is looping or stalling on a non-sensitive task | Spawns a fresh model or provider for a different angle and drives every allowed tool (shell, browser, tests) to a verified finish |
| [`/locale-craft`](./skills/locale-craft/SKILL.md) | Translating UI copy, adding a locale, or auditing multi-language apps | Builds per-language glossaries and style guides, catches translationese and ICU/tag/length bugs, and feeds locale checks into `/beta-testers` and `/feature-fit` |

### UI verification and QA
| Skill | Use it when | What it does |
| --- | --- | --- |
| [`/create-ui-verification-skill`](./skills/create-ui-verification-skill/SKILL.md) | A web app has no safe scripted browser harness yet | Builds a project-local `verify-<app>` CLI with `isolated`/`demo`/`env` safety modes, `doctor`, persistent headless Chromium, and a feature map |
| [`/beta-testers`](./skills/beta-testers/SKILL.md) | Before shipping a UI change or onboarding flow | Launches context-grounded user personas (default 10, configurable count and `light`/`balanced`/`deep` model tier) to click through the live app and return one reproducible bug report |

### Clean and review
| Skill | Use it when | What it does |
| --- | --- | --- |
| [`/consolidate`](./skills/consolidate/SKILL.md) | Deduplicating parallel helpers, removing shallow wrappers, or reducing codebase entropy | Maps high-churn hotspots ("Day 1 with full hindsight"), runs the Deletion Test + Semantic Equivalence Gate, locks a behavioral baseline, migrates callers, and deletes the old path in small, low-revert closed-loop PRs |
| [`/test-fit`](./skills/test-fit/SKILL.md) | Auditing CI and test suites that feel bypassable, slow, gap-ridden, or bloated | Audits CI bypasses and vacuous tests, adds missing behavioral tests on critical paths, speeds up slow runs (with before/after timing), and merges/deletes redundant checks with a Coverage Equivalence Receipt |
| [`/code-not-prompts`](./skills/code-not-prompts/SKILL.md) | Editing prompts, auditing prompt bloat, or turning a production AI bug into an eval | Enforces a five-level ladder (code > schema > tool gate > output guard > prompt last resort), requires blind eval proof for surviving prompt lines, and turns anonymized production AI bugs into permanent regression evals |
| [`/comment-cleanup`](./skills/comment-cleanup/SKILL.md) | Before opening a PR or after heavy AI edits | Deletes slop comments and unsafe lint/TS suppressions, flags internal workarounds to refactor, and proposes checks for claimed constraints |
| [`/review`](./skills/review/SKILL.md) | Before a PR or merge, or "what could this break?" | Read-only review at the depth the change needs (`narrow`, `standard`, `council`, `nerf`), owner-verified finding fates, and a stop-and-ask checkpoint after 3 rounds |
| [`/system-audit`](./skills/system-audit/SKILL.md) | Full security, scalability, performance, and AI-integrity audit (or `--scope nerfs` / `--scope diff`) | 7 parallel mid-tier explorers (including cross-provider Slice 7) plus a larger flagship cross-provider Chief Auditor/Skeptic pass, ranked by Severity x Likelihood (`P0` to `P3`) and Effort |

### Ship, communicate, and improve
| Skill | Use it when | What it does |
| --- | --- | --- |
| [`/land-pr`](./skills/land-pr/SKILL.md) | Merging a ready PR and confirming it is live | Runs the whole chain without re-asking: classifies CI failures (2-round cap), pins merge to the checked head SHA, applies pre-approved migrations, verifies live deploy via ancestor check, and drafts the stakeholder update |
| [`/stakeholder-reply`](./skills/stakeholder-reply/SKILL.md) | Drafting an email, SMS, or chat reply to a customer, partner, or colleague | Short human message in the recipient's language built strictly from verified session facts; never sends without an explicit yes in the current turn |
| [`/anti-ai-writing`](./skills/anti-ai-writing/SKILL.md) | Drafting or polishing any copy a person will read (posts, emails, landing pages, docs, PR descriptions) | Removes AI tells by tier (vocabulary, staging, participle-heavy grammar, formatting, chatbot residue, and over-correction), keeps every fact with a preservation receipt, never invents specifics, and covers English and Swedish |
| [`/handover`](./skills/handover/SKILL.md) | Passing work to another agent, thread, or tool | Writes a self-contained, verified handover prompt as a code block, file, or calendar event |
| [`/correction-loop`](./skills/correction-loop/SKILL.md) | After a reviewer, CI, or user catches a repeated mistake, or after a bumpy session | Fixes at the highest level that holds (Architecture > Types > Lint/Check > Behavioral test > Docs) with red-without-fix proof; `reflect` mode mines a session for skill and `AGENTS.md` edits |

</details>

## Guardrails and cross-tool notes

- [docs/harness.md](./docs/harness.md): primitive and model-tier mapping across Antigravity, Cursor, Claude Code, Codex, and T3 Code.
- [docs/guardrails.md](./docs/guardrails.md): standing deny rules, "no-done-while-red" stop hooks (so agents cannot claim finished while tests are failing), the Receipt Table format, and anti-nerfing, compute-integrity, and cross-provider auditing rules.
- [docs/authority.md](./docs/authority.md): the per-repo standing authority file that lists what agents may do without asking, and what always needs a yes.

## Inspiration

Big thanks to Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack) and Matt Pocock's [skills](https://github.com/mattpocock/skills). Both shaped how I think about making coding agents less reckless. `frond` sits nicely alongside them if you already use either one.

## Trust and security audit

You should never blindly install random agent skills from the internet. `frond` ships plain text only (zero npm dependencies, zero compiled binaries, zero network-calling scripts), and GitHub Actions runs an automated security audit on every commit.

Run both checks yourself before symlinking anything:

```bash
node scripts/validate.mjs
node scripts/security-audit.mjs
```

`validate.mjs` checks all manifests, skill frontmatter, relative links, and bans em dashes. `security-audit.mjs` checks every file for hidden zero-width/bidi Unicode, hidden HTML comments, remote shell pipes, secret shapes, unallowlisted URLs, script network calls, and required safety guardrails across high-impact skills. See [SECURITY.md](./SECURITY.md) for details.

## License

[MIT](./LICENSE)

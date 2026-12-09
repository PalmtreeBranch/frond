# Playbook: UI polish and release QA

**Goal:** a screen that a real user can use on every viewport, theme, and locale, and that does not look generated.

**Done when:**
- The target screen passes the feature-fit gates: no bolted-on cards or toggles, counts inside the load thresholds, and no unchosen visual slop patterns.
- The rendered checks pass on desktop and `390x844` mobile (and dark theme and the longest locale when the app has them), with measured values as evidence. JSX alone is not evidence.
- Confirmed P0 to P2 bugs from persona QA are fixed and re-checked on the live UI.
- The PR links the screenshots.

**Skills that usually help:**
- [`/feature-fit`](../../feature-fit/SKILL.md) for placement, clutter, and visual slop ([`slop-patterns.md`](../../feature-fit/references/slop-patterns.md), [`render-checks.md`](../../feature-fit/references/render-checks.md)).
- Multiple locales: [`/locale-craft`](../../locale-craft/SKILL.md).
- No safe way to drive the UI yet: [`/create-ui-verification-skill`](../../create-ui-verification-skill/SKILL.md).
- Live persona QA: [`/beta-testers`](../../beta-testers/SKILL.md).
- Before the PR: [`/comment-cleanup`](../../comment-cleanup/SKILL.md).

**Optional detector step (after your own pass):**
- Form your own judgment of the rendered UI first. Detector output read earlier anchors that judgment.
- If the `impeccable` CLI is installed, run `impeccable detect --json --changed`; for a running URL add `--viewport 390x844` and run it once per viewport. Exit `0` is no findings, `2` is findings. frond does not ship or require the CLI; skip this step when it is absent.
- Fix real findings, and list false positives with a reason.
- An empty result must list what was scanned (files, URLs, viewports). It is not proof the UI is clean, because the detector does not judge layout, hierarchy, or fit.

**Order that matters:** capture once per viewport, then fix in one batch; your own pass comes before the detector.

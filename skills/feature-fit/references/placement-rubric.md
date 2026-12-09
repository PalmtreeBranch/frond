# Placement rubric & output template for `/feature-fit`

## Quick scoring checklist

| Gate | Pass | Fail (red flag) |
| --- | --- | --- |
| **User frequency** | Used daily/weekly, or critical during setup/recovery | Rare edge case elevated to primary nav or dashboard |
| **Smart default** | Genuine user preference that varies by customer | Behavior that is clearly better on for everyone |
| **Moment of need** | Appears right where the user sees the problem or data | Buried in unrelated settings or bolted onto the overview page |
| **Single source of truth** | One clear place to view and edit this concept | Second place that mirrors or conflicts with an existing page |
| **Visual weight** | Matches the importance of the job (link < inline action < drawer < section < top-level nav) | Hero banner or top-level card for a secondary utility |
| **Subtraction** | Net UI surface stays flat or shrinks | Pure addition with zero cleanup |
| **Clutter budget** | Stays inside the numbers in "Load thresholds" below | Pushes any count past its limit without removing something |
| **Mobile & states** | Clean at `390x844`; empty, loading, and error states defined | Desktop-only card; assumes happy-path populated data |

## Escalation ladder (cheapest surface first)

Always start at rung 1 and move down only when the rung above provably fails:

1. **No UI (smart default in code)**: best possible outcome.
2. **Improve existing copy, empty state, or error message**: zero new widgets.
3. **Inline action or contextual disclosure**: inside an existing row, detail drawer, or menu.
4. **Section inside an existing page**: grouped with related controls.
5. **Replace an existing card/tab**: net-zero navigation growth.
6. **New top-level nav item or dashboard card**: requires explicit proof of frequent, standalone user value.

## Load thresholds (clutter budget)

People hold about four items in working memory, so counts are the cheapest way to see overload before a screenshot does. Count what a user sees at one decision point on the target screen, before and after the change. These are starting defaults; if the app is already below a limit, the lower number is the budget.

| Count | Good | Watch | Overloaded |
| --- | --- | --- | --- |
| Visible options at one decision point (buttons, tabs, menu items, filter chips) | 4 or fewer | 5 to 7: group them or disclose the rest | 8 or more: users skip, misclick or leave |
| Actions in one view | 1 primary plus 1 to 2 secondary; the rest in a menu | 2 primaries | 3 or more primaries |
| Top-level nav items | 5 or fewer | 6: merge before adding | 7 or more |
| Summary cards in the first viewport of an overview page | 4 or fewer, one clearly leading | 5 to 6 | 7 or more |
| Toggles visible in one settings group | 7 or fewer | 8 to 10: split the group | 11 or more |

A change that moves any count from Good to Watch, or Watch to Overloaded, needs a matching removal in the same change (Subtraction gate).

### Cognitive-load checklist (8 items)

Answer yes or no for the target screen after the change. Count the noes.

1. **Single focus:** the primary task completes without competing elements.
2. **Chunking:** information comes in groups of 4 or fewer.
3. **Grouping:** related items sit together (proximity, a shared border or background).
4. **Hierarchy:** one element is clearly most important.
5. **One decision at a time:** the user settles one choice before the next appears.
6. **Minimal choices:** 4 or fewer visible options at each decision point.
7. **Working memory:** the user need not remember a value from a previous screen to act on this one.
8. **Progressive disclosure:** rare or advanced options stay hidden until asked for.

| Noes | Load | Action |
| --- | --- | --- |
| 0 to 1 | Good | Proceed |
| 2 to 3 | Watch | Fix the noes in the same change if cheap; note the rest |
| 4 or more | Critical | Verdict is `REPLACE` or `CUT` until the noes drop |

---

## Pre-build output template

```markdown
## Feature fit verdict: `<CUT | DEFAULT | INTEGRATE | REPLACE | NEW SURFACE>`

**Proposed change:** <1 sentence>
**User job & frequency:** <who needs this, when, and how often>

### Current surface check
- **Existing related surfaces:** `<route/file>`: <what already lives there>
- **Current clutter budget:** <counts against the Load thresholds, e.g., 7 sidebar items (Overloaded), 5 overview cards (Watch)>
- **Cognitive-load checklist:** <number of noes before and after, e.g., 3 -> 3>

### Placement comparison
| Option | Where | Pros | Cons |
| --- | --- | --- | --- |
| A (Inline) | `<file / component>` | ... | ... |
| B (Existing page) | `<file / route>` | ... | ... |
| C (New surface) | `<proposed location>` | ... | ... |

### Slop & subtraction check
- **Slop risks caught:** <list or "None">
- **Subtract or merge:** <what can be deleted/simplified in the same change>

### Recommendation
<Concrete 2-4 line placement plan, plus empty/loading/error/mobile notes if building.>
```

---

## Pre-push diff audit template

```markdown
## UI diff feature-fit audit (`<base>...<head>`)

| Added UI element | File | Type | Verdict | Action |
| --- | --- | --- | --- | --- |
| `<name>` | `<path:line>` | card / tab / toggle / banner / modal | `KEEP` / `MOVE INLINE` / `DEFAULT` / `REMOVE` | `<concrete 1-line fix>` |

**Summary:** <1-2 sentences on overall flow fit and whether the diff is ready to push.>
```

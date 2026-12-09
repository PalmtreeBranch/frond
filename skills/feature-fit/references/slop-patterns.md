# Visual slop patterns (checkable)

Used by Gate 3 of [`/feature-fit`](../SKILL.md). Each pattern is a default that generated UIs reach for without a decision. A pattern is a finding only when nobody chose it: the brief and the repo's design system (`DESIGN.md`, tokens, existing components) win over this list. Where a test below needs a rendered page, run it in the live UI, not from JSX alone.

Report each hit as `pattern | file:line or selector | fix`. Say why it matters in one clause so the fix is not cosmetic.

## Structure

| Pattern | Why it is a tell | One-line test |
| --- | --- | --- |
| Icon tile above a heading, repeated in a row of same-size cards | The default feature-card template; the layout carries no information | A rounded-square icon container is the previous sibling of a heading, 3 or more times in one grid |
| Card nested inside a card | Extra depth with no extra meaning | A node with `border-radius` plus border or shadow has an ancestor with the same |
| Hero metric: big number, tiny label, supporting stats | Looks like analytics, answers no user job | A number at 2x or more body size above a label under 1x, in 3 or more tiles |
| Eyebrow or kicker above a heading | The heading already says it | Small uppercase letter-spaced text is the previous sibling of an `h1` to `h3` |
| Numbered section labels (01 / 02 / 03) | The page numbers its own chapters | Index digits beside headings when the order carries no meaning |
| Modal for a task with no need for interruption | Blocks the page to avoid designing an inline flow | A dialog opened for a single field, a confirmation of a reversible action, or a toast-sized message |

## Surface

| Pattern | Why it is a tell | One-line test |
| --- | --- | --- |
| Gradient text | Decoration in place of weight or size | grep `background-clip:\s*text` or `bg-clip-text` |
| Side stripe on a rounded box | Reads as a status without saying which | grep `border-(left|l)-[2-9]` on an element that also has `rounded` / `border-radius` |
| Glow shadow or radial halo | The "cool" default on dark pages | `box-shadow` with zero x and y offset and a saturated color; a `radial-gradient` of one hue fading to transparent behind content |
| Hard offset shadow (`4px 4px 0`) outside a neobrutalist design | A costume, not a depth system | grep `box-shadow:\s*[4-9]px [4-9]px 0` |
| Hairline border plus wide soft shadow on every card of a row | One panel earns both; a row of them is a default | Same `border` + blur above 20px on 3 or more siblings |
| Grid-line, stripe or marquee decoration | Fills space; hides content or adds nothing | `repeating-linear-gradient` backgrounds, auto-scrolling tracks, `@keyframes` on a status dot with no live data |
| Emoji or glyphs as icons | Mixed weights, no accessible name | Non-ASCII symbol or emoji in a button or nav label; icons not from one library at one stroke |
| Bounce or elastic easing | Real objects slow down; bounce reads dated | grep `cubic-bezier` with a y value above 1, or `bounce` / `elastic` |
| Purple-to-blue or cyan-on-dark palette, warm cream page background | The most common generated palettes | Primary and background colors both match a stock preset with no token naming them |

## Type and copy

| Pattern | Why it is a tell | One-line test |
| --- | --- | --- |
| Display or decorative face in labels, buttons, table cells | Product UI should disappear into the task | `font-family` on `button`, `th`, `label` differs from body |
| Fonts from the usual shortlist (Inter as display, Space Grotesk, Fraunces, Plus Jakarta) | Advisory only: workhorse faces are fine in product UI. Flag it only when the repo has no declared type system and the face is the display voice | Compare computed `font-family` to the tokens file |
| Flat hierarchy | Heading and body sizes under 1.25x apart | Compare computed sizes of `h1` to `h3` against body |
| Buzzword copy (streamline, empower, supercharge, seamless, cutting-edge) and "Not X. Y." cadence | Says nothing a user can act on | grep the list; see [`/anti-ai-writing`](../../anti-ai-writing/SKILL.md) and [`/locale-craft`](../../locale-craft/SKILL.md) for other languages |

## Operate rules (dashboards, settings, tools)

A person doing a task needs the screen to be familiar. Strangeness without a reason is the failure here, not flatness.

- **Modal last.** Try inline edit, a drawer or a section first (see the escalation ladder in [`placement-rubric.md`](./placement-rubric.md)).
- **Accent color is for action, selection and state.** Test: the accent token appears on a heading, an icon with no action, or a decorative border.
- **Same control, same look.** Two save buttons that differ in shape, size or color on different screens: one is wrong.
- **No decorative motion.** Motion that does not show a state change or acknowledge an action is cut.

## Self-check

Cover the product name. Could an unrelated product ship this screen unchanged? If yes, the screen is generic and the finding is the structure, not the polish.

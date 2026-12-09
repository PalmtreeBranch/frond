# Render checks (Gate 5 evidence)

Used by Gate 5 of [`/feature-fit`](../SKILL.md) and by the UI polish playbook. These checks need a rendered page. JSX shows intent, not what the browser painted, so read computed values in the live UI.

## Process

1. Capture each target screen once per viewport: desktop (`1440x900`) and mobile (`390x844`). Add the dark theme and the longest locale when the app has them.
2. Run every check below against those captures and the computed styles.
3. Fix everything found in one batch, then capture once more to confirm. One capture per tweak costs more than it finds.

A capture is evidence only when it is valid. If it has a blank region, a half-loaded state, a skeleton that never resolved, or content hidden by an entrance animation, recapture after the page settles (disable or finish the animation). Do not report a missing element from an invalid capture; the fix would be a regression.

## Checks

| Area | Pass | How to check |
| --- | --- | --- |
| Contrast | Body and placeholder text 4.5:1 or more; large text (24px, or 19px bold) and UI parts such as borders, icons and focus rings 3:1 or more | Computed color against the real background, in both themes. On a colored surface, text is a shade of that hue, not gray |
| Measure | Body copy 65 to 75 characters per line; no prose line past about 80 | Count characters on a rendered line, or check `max-width` in `ch` |
| Heading rhythm | Space above a heading is greater than space below it | Computed `margin-top` / `padding-top` against `margin-bottom` for each heading and its first following block |
| Type steps | Heading and body sizes differ by at least 1.25x; body 16px or more | Computed `font-size` of `h1` to `h3`, body, and labels |
| States | Every control has hover, `:focus-visible`, active, disabled, loading and error styles; lists and tables have an empty state with a next action | Tab through the screen; force each state; the focus ring is visible against its background |
| Touch targets | 44x44px on mobile (24px is the WCAG AA floor, not the goal) | Bounding box of each button, link and icon button at `390x844` |
| Numbers | Tabular numerals (`font-variant-numeric: tabular-nums`) in tables, prices and counters, so columns align | Compare digit widths across rows |
| Motion | Feedback 100 to 150 ms; routine state change 150 to 300 ms; layout, overlay or route change 300 to 500 ms; a single authored entrance up to 800 ms. Exits shorter than entrances | Read `transition` / `animation` durations; no bounce easing |
| Reduced motion | Under `prefers-reduced-motion: reduce`, movement is removed or shortened to a fade, and state changes stay visible | Emulate the setting and repeat one interaction. A rule that disables all transitions also removes useful feedback |
| Dark mode | Same contrast numbers, surfaces separated by elevation or border, no pure-white text on pure black | Capture the dark theme; check images, charts and shadows, which often break first |
| Overflow | No horizontal scroll; no clipped label; no text under another element | Document width equals viewport width; look for truncated buttons in the longest locale |
| Browser defaults | Text selection, caret, scrollbar and link underline match the palette | Select text and focus an input in the capture |

## Reporting

List each failure as `check | screen and viewport | measured value | fix`. A measured value ("3.1:1") is a finding; "looks low contrast" is not.

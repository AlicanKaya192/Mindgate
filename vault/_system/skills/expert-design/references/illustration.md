# Illustration (SVG scene card)

A hand-written SVG illustration for a page, an empty screen, an error screen or a presentation. No image generation service is needed; the agent writes the SVG itself.

## Style recipe (written once per style)
- **One-sentence look:** such as "thick outline, flat fill, block shadow falling to the lower right".
- **Palette:** 4–7 measured colors with their roles (background, main figure, accent, line). No color outside the palette.
- **Line and fill:** line widths (outer and inner separately), cap and join shape, fill type (flat, hatching, texture).
- **Proportions:** the figure's share of the card, head-to-body ratio, margin.
- **Ornament and composition:** how many ornaments and where; the main figure is the only focus.
- **Fault list:** the 5–8 defects seen most often in this style.
- **Check list:** what to look at before finishing (below).

## SVG contract
- A fixed canvas (e.g. a 480×360 `viewBox`); every `id` is prefixed with the card name, so two cards on one page do not collide.
- No `<script>`, no external `<image>`, no external font and no inline event attributes; colors only from the palette.
- Accessibility: `role="img"` and `<title>`; if it is ornament, `aria-hidden="true"`.

## Hand and figure check
- For a hand, right or left and palm or back are decided and written first; the thumb direction follows from that. The fingers are painted in separate colors for a moment and counted, then returned to the real color.
- Lines do not touch at a tangent: they either cross clearly or leave a gap. A figure does not sit tangent to the card edge.

## Critique loop
- The card is drawn side by side with an example and the picture is looked at; details are inspected zoomed in (e.g. 8×).
- 4–5 criteria, each 0–2 (e.g. fit to the style, readability, hands and proportions, composition, cleanness). The target threshold is written up front; while it is not reached, the lowest criterion is fixed first. Scores are not rounded.
- Get two separate evaluations if possible; the lower one counts (`evaluation-method`).

## When not to use it
- If a real photograph or product picture is needed, or the brand identity asks for another illustration language (`expert-brand-content`).

Idea source: MengTo/Skills (MIT, Meng To) `illustration-*` skills and their shared craft note; read on 22 December 2026 (two styles in full, the start of the rest), the method written in our own words, no example SVG, kit or script taken. The source's claim of "scores close to commercial packs in a blind jury" was not verified.

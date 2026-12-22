# Scroll-driven scene

For scroll-bound transforms, pinned sections, text revealed word by word and horizontal scrolling. Whether the motion is needed is asked first, in `motion-interaction.md`. For a 3D camera scene, `3d-product-site.md`.

## One source of truth: position
- The state of the picture is computed only from the scroll position: `progress = clamp((viewportTop − sectionTop) / (sectionHeight − viewportHeight), 0, 1)`. Wheel delta, elapsed time or autoplay are never the source of truth.
- The same position always gives the same frame: scrolling forward, backward, jumping to a position and reloading the page must show the same result. Smoothing is added only after this works.
- No scroll hijacking and no forced snap points; the browser's own scrolling stays.
- Write the states first: section height (e.g. 280 vh), number of frames, poster frame, the frame shown under reduced motion, the progress points where the text changes.

## Choosing the renderer
| Visual | Renderer |
|---|---|
| Continuous, photographic or expensive to draw live | Video (frequent keyframes; batch the `currentTime` write to once per frame) |
| Art directed frame by frame | Image sequence (the current frame first, then its neighbors; first paint does not wait for the whole sequence) |
| Drawn or composed in code | Canvas (DPR at most 2, redraw only when progress changes) |
| Diagram, card, interface state, text to be read | SVG or DOM (`transform`, `opacity`, `clip-path`, CSS variables; no property that changes layout) |
| Depth, light or a real camera truly strengthens the idea | WebGL (still poster and resource cleanup, `live-graphics.md`) |

## Scene skeleton
1. The section stays in the normal flow and its height comes from the length of the progress; the visual sits in a viewport-high stage with `position: sticky`.
2. Text and controls are on a separate layer; the main text is not baked into the frame.
3. Measurements are taken again after fonts and media sizes settle.
4. The scene is left clean before the next section; the footer can be reached.
5. If the project already uses a scroll library, pinning and the timeline are done with it; a page has a single smooth-scroll engine. When the component unmounts, triggers and listeners are removed together.
6. Horizontal scrolling: each scene gets a hold long enough to read it (about 1 screen) and a transition span; an off-screen scene is `inert`, so the keyboard and the screen reader skip it.

## Text reveal
- A word or line reveal runs once; stagger 25–80 ms, a section entrance about 0.7–0.9 s.
- A screen reader gets the original of split text in one piece (`aria-label` or a hidden copy); the parts are `aria-hidden`.
- If JavaScript does not load, the text stays visible: hiding is done with a class added when the script runs.

## Accessibility and fallback
- Reduced motion (`prefers-reduced-motion`): the scene drops to a single designed still frame and text and controls work; it is not enough to hide the effect and leave an empty area.
- On a slow device, or if the renderer cannot start, the poster frame is shown; the layout does not break, and media that does not load keeps its space.

## Test (before finishing)
- Scroll forward and backward, jump to the middle (address `#section`), reload the page: the same frame at the same position.
- Reduced motion on and off; narrow screen; tab order with the keyboard.
- Frame time is measured in the profiler (`motion-interaction.md` "Motion performance").

Idea source: MengTo/Skills (MIT, Meng To) `scroll-scrubbed-*`, `horizontal-scroll-scenes`, `staggered-word-reveal`, `masked-reveal`, `build-awwwards-quality-sites`; read on 22 December 2026, the method written in our own words, no code taken.

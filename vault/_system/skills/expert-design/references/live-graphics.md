# Live graphics: canvas and WebGL lifecycle

For background effects, particles, shaders, cursor trails and three.js scenes. Ask first: does the effect carry the idea, or is it an ornament (`ai-traces.md`)? A page has at most one or two live effects.

## Loop
- A single `requestAnimationFrame` loop drives all effects; an effect does not open its own.
- The step time is capped: `dt = min(elapsed, 1/30 s)`. When the tab comes back the time base is reset, so the effect does not jump.
- Damping is written independently of the frame rate: `value += (target − value) · (1 − (1 − k)^(dt·60))`.
- It stops when not seen: drawing stops off screen (`IntersectionObserver`) and while `document.hidden`; these are two separate conditions.

## Budget
- Pixel density (DPR) cap: at most 2 for canvas, 1.5 for heavy WebGL (`expert-game/references/engine-web.md`). The cap also applies to the drawn pixel area (e.g. a few megapixels).
- The post-processing chain and the renderer get the same DPR; when one changes, both are updated together, otherwise memory can grow fourfold.
- Particles: a few (dozens) on canvas, thousands in WebGL; emitted by the distance the cursor travels, not by its speed; a fixed-size ring pool and a cap on new particles per frame; motion in the vertex shader. Cost is measured in the profiler, and the measurement is repeated.
- Shaders are compiled at startup (e.g. `compileAsync`, a small invisible warm-up frame), so the first interaction does not stall.

## Cleanup
- When the component unmounts or the page changes (SPA): the loop is cancelled, observers and listeners are removed; geometry, material, texture, render target and renderer are `dispose`d.
- A WebGL context can be lost (`webglcontextlost`): a still poster is shown, and the scene is rebuilt when the context returns.
- Capability gate: WebGPU or a heavy shader package is loaded lazily, only if it is supported and needed; otherwise a plain fallback.

## Look
- Under reduced motion the effect is not removed; it drops to a designed still frame, and the controls work.
- Contrast of text over a live background is measured on the worst frame (text 4.5:1, large text and icons 3:1); if needed, a solid surface is put behind the text.
- Labels and text to be read are not drawn inside the canvas; they are on a separate DOM layer.

## Test
- Switch tabs and come back, scroll off screen and back, open and close the page a few times (does memory grow), reduced motion, a narrow and a high-DPR screen.

Idea source: MengTo/Skills (MIT, Meng To) particle, shader background, three.js scene, `fire-paper-loader` and `3d-retina-resolution` skills; read on 22 December 2026, the method written in our own words, no code taken. The measurement figures in the source were not verified and not taken.

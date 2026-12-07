# 3D product site: a scene drawn in code and directed by the scroll

When to read: when a page presents a product or object with a live 3D scene drawn in the browser (instead of a video or a downloaded model). It does not replace the design flow (SKILL.md 1–9); the "one memorable element" of step 4 is the 3D object here. In-game three.js details (pixel ratio, `Timer`, colour space, `OutputPass`): `expert-game` → `references/engine-web.md`.

## Idea: four layers, zero footage
A scroll-driven video plays back pixels someone else rendered; a live scene draws every frame on the visitor's device, so it can react to the cursor, tilt, scroll and touch. Layers from the bottom up: **geometry** (every part from code) → **material** (physical metal and glass) → **light** (a small studio inside the scene) → **direction** (the scroll drives the camera).

## Steps
1. **One object, one verb.** An object with many parts, of metal, glass or stone, that people want to hold (camera lens, headphones, synth, engine, fragrance bottle, lighter). The verb is a one-thumb action by the visitor that changes the object: hold to power up, twist, open, pull apart, tilt to see the light. Before starting:
   - list every part with its real size (mm); real units keep proportions honest,
   - pick the one frame that becomes the thumbnail,
   - write the scroll story in five beats: hero, close-up, apart, around, back together.
2. **One canvas behind, the story in front.** One fixed (`position: fixed`) full-screen `canvas` behind, normal HTML sections scrolling over it. One engine class for the 3D; the framework (Next.js, plain page) is the project's decision. Use `overflow-x: clip` on the page wrapper, not `hidden`: `hidden` turns the wrapper into a scroll box and `position: sticky` stops working.
3. **Every part from code.** Build a flat part from simple 2D shapes (circle, capsule), blend the shapes smoothly (signed distance field, SDF), trace the outline (marching squares), then give it depth with `ExtrudeGeometry` and turn on a bevel. The source's measure: a polished edge of ~0.05 mm, "the gap between CAD and luxury"; light lives on the edges. Round parts are turned with `LatheGeometry`.
4. **Metal is a mirror.** `MeshPhysicalMaterial`, `metalness: 1`; on metal the colour is only the tint of the reflection, and roughness decides between polished and satin. Two materials per part: face and edge (the first group of `ExtrudeGeometry` is the cap faces, the second the side walls and bevel). For brushed metal, generate direction textures in code at boot (circular, radial, striped) and stretch the highlight along them with `anisotropy`. Special surfaces: `iridescence` for heat-tinted steel, `clearcoat` for lacquer, `ior` for gemstones.
5. **Light it like a photographer.** Metal is only as good as what it reflects. A dark room with one off-axis softbox and two thin strip lights; bake this small studio into the environment map with `PMREMGenerator.fromScene` (`scene.environment`). The cursor rotates `scene.environmentRotation`: the studio turns, not the object. Glass reflects only the environment; direct lights are removed from glass, otherwise a fake hot spot appears.
6. **The scroll directs the camera.** Write a cue list pinned to page sections: each cue has a scroll position and a shot (frame, angle, offset, explode, time scale). The engine blends between two cues and eases toward the result every frame. Frame by size, not distance ("fit 52 mm on screen"); the same cue then works on a phone and on a monitor.
7. **Take it apart on camera.** The exploded view is the main shot. Every part has a lift direction and an order; top parts leave first and come back last (a delay by order, then eased progress). Labels: project the 3D points to the screen every frame and stack them in two clean columns with leader lines. **Blueprint mode:** one toggle swaps every surface for its edge lines; it proves this is geometry, not a video.
8. **Give it a pulse.** Don't write keyframes; simulate. One clock drives every moving part, so nothing drifts out of sync: `time += dt * timeScale`. Drop the time scale to 1/12 in the close-up: real slow motion with no extra footage. Sound: clicks and taps from filtered noise bursts with Web Audio, no audio files; events fire on the beat. A hold-to interaction with a progress ring; the same tap turns on sound and phone tilt, because browsers gate both behind a user gesture.
9. **Finish it like film, ship it light.** A short post chain: multisampled anti-aliasing (MSAA) and HDR → high-threshold bloom (glints only) → ACES tone mapping → light grain. Adaptive quality: a pixel ratio cap on phones (the source says 1.75; the game pack says 1.5); if the frame rate drops below 40, first lower the resolution, then turn bloom off. No hitching: compile shaders with `compileAsync` behind the loader, build heavy extras once the page is idle.

## Known traps (the source's experience)
| Symptom | Fix |
|---|---|
| Sticky sections stop sticking | `overflow-x: clip` on the wrapper |
| Round parts render inside out | Draw the lathe profile counter-clockwise |
| A hot spot in the middle of the glass | Glass reflects only the environment, blended additively on top |
| Text reveals miss at random | Drive reveals from the scroll position; the observer (IntersectionObserver) skips on heavy GPU frames |
| Screenshots lie | A headless browser draws 3D at ~1 frame/s; judge motion on a real phone |

## Our additions (not in the source)
- **Reduced motion:** when `prefers-reduced-motion` is on, camera cues jump instead of easing, the continuous rAF loop stops and the scene holds one good frame (audit T38, T39).
- **No WebGL:** a still image of the same framing plus text; the page reads without 3D. One canvas also fits T37 (WebGL context limit).
- **Accessibility:** the hold-to interaction also works from the keyboard (space bar) and its progress is announced to screen readers; sound is off by default, turns on with the first tap and can be turned off.
- **Measurement:** `page_audit.py` from step 8 measures still frames and layout; motion and frame rate cannot be measured in a headless browser, so `UNMEASURABLE` is printed and the user is asked to look on a real device.
- **Installation:** `three` and framework packages are not installed without asking the user; the source's `npx …@latest` command is not run, and a pinned version is proposed instead.
- **Unverified claims:** "the whole site ~320 kB", "a hero video is 20 MB+", the effect of a 0.05 mm bevel and the numeric cue values are the source's claims; nothing is promised to the user before it is measured in the project. The API names (`anisotropy`, `iridescence`, `environmentRotation`, `compileAsync`) belong to recent three.js releases; check that they exist in the project's version.

## Brief template (in our own words)
When a model or agent builds a 3D scene, write like a director: the object and its real sizes, the verb, the five-beat scroll story, materials (face and edge), studio light, camera cues, explode order, labels, blueprint mode, sound, post-processing, adaptive quality and the accessibility items above. When done, look at the still frame of every section and fix what is off; the user sees the motion on a phone.

## Source
"Build 3D websites that run live", a 14-page PDF guide in 9 steps, @uijonah / Parallel Studios (no licence stated; only the method was taken, no text or code copied). Read from a copy the user downloaded (7 December 2026); the text was extracted with `pdftotext`, the images could not be inspected. Its authenticity was not verified.

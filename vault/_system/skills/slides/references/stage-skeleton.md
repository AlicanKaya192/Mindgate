# Stage skeleton

A fixed 1920×1080 stage, scaled to the window as a whole; the slides sit on top of each other and only the active one is visible. This skeleton was written for this skill (10 December 2026); it is a starting point, and the style comes from the chosen preview.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Deck title</title>
<style>
  :root { --bg: #111; --text: #f2f2f2; --accent: #e07a5f; }
  * { box-sizing: border-box; margin: 0; }
  html, body { height: 100%; background: #000; overflow: hidden; }
  .viewport { position: fixed; inset: 0; display: grid; place-items: center; }
  .stage {
    width: 1920px; height: 1080px; position: relative; flex: none;
    transform: scale(var(--scale, 1)); transform-origin: center;
    background: var(--bg); color: var(--text); overflow: hidden;
  }
  .slide {
    position: absolute; inset: 0; padding: 120px 160px;
    visibility: hidden; opacity: 0; pointer-events: none;
    transition: opacity 240ms ease-out, visibility 0s linear 240ms;
  }
  .slide.active {
    visibility: visible; opacity: 1; pointer-events: auto;
    transition: opacity 240ms ease-out, visibility 0s;
  }
  .page-no { position: absolute; right: 64px; bottom: 48px; font-size: 24px; opacity: .6; }
  @media (prefers-reduced-motion: reduce) {
    .slide, .slide.active { transition: none; }
  }
  @media print {
    html, body { overflow: visible; background: none; }
    .viewport { position: static; display: block; }
    .stage { transform: none; height: auto; }
    .slide { position: relative; visibility: visible; opacity: 1; height: 1080px; break-after: page; }
    .page-no { display: none; }
    @page { size: 1920px 1080px; margin: 0; }
  }
</style>
</head>
<body>
<div class="viewport">
  <main class="stage" aria-live="polite">
    <section class="slide active" aria-label="Slide 1"><h1>Title</h1></section>
    <section class="slide" aria-label="Slide 2"><h2>Second slide</h2></section>
    <div class="page-no" aria-hidden="true"></div>
  </main>
</div>
<script>
  const stage = document.querySelector('.stage');
  const slides = [...document.querySelectorAll('.slide')];
  const pageNo = document.querySelector('.page-no');
  let current = 0;

  function fitStage() {
    const scale = Math.min(innerWidth / 1920, innerHeight / 1080);
    stage.style.setProperty('--scale', scale);
  }

  function show(target) {
    current = Math.max(0, Math.min(slides.length - 1, target));
    slides.forEach((s, i) => s.classList.toggle('active', i === current));
    pageNo.textContent = `${current + 1} / ${slides.length}`;
    history.replaceState(null, '', `#${current + 1}`);
  }

  addEventListener('keydown', (e) => {
    if (['ArrowRight', 'PageDown', ' '].includes(e.key)) { e.preventDefault(); show(current + 1); }
    if (['ArrowLeft', 'PageUp'].includes(e.key)) { e.preventDefault(); show(current - 1); }
    if (e.key === 'Home') show(0);
    if (e.key === 'End') show(slides.length - 1);
  });

  let touchX = null;
  addEventListener('touchstart', (e) => { touchX = e.touches[0].clientX; }, { passive: true });
  addEventListener('touchend', (e) => {
    if (touchX === null) return;
    const dx = e.changedTouches[0].clientX - touchX;
    if (Math.abs(dx) > 50) show(current + (dx < 0 ? 1 : -1));
    touchX = null;
  });

  addEventListener('resize', fitStage);
  fitStage();
  show(Number(location.hash.slice(1)) - 1 || 0);
</script>
</body>
</html>
```

## Notes
- `#3` at the end of the address opens slide 3 directly; this is also how a headless browser takes an image of every slide.
- The print (PDF) rule puts each slide on its own page.
- Type sizes are written in pixels at the 1920×1080 design size; `clamp()` only for interface outside the stage.

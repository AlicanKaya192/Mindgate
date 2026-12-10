# Sahne iskeleti

Sabit 1920×1080 sahne, pencereye bütün olarak ölçeklenir; slaytlar üst üste durur, yalnızca etkin olan görünür. Bu iskelet bu beceri için yazıldı (10 Aralık 2026); başlangıç noktasıdır, stil seçilen önizlemeden gelir.

```html
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Deste adı</title>
<style>
  :root { --zemin: #111; --metin: #f2f2f2; --vurgu: #e07a5f; }
  * { box-sizing: border-box; margin: 0; }
  html, body { height: 100%; background: #000; overflow: hidden; }
  .pencere { position: fixed; inset: 0; display: grid; place-items: center; }
  .sahne {
    width: 1920px; height: 1080px; position: relative; flex: none;
    transform: scale(var(--olcek, 1)); transform-origin: center;
    background: var(--zemin); color: var(--metin); overflow: hidden;
  }
  .slayt {
    position: absolute; inset: 0; padding: 120px 160px;
    visibility: hidden; opacity: 0; pointer-events: none;
    transition: opacity 240ms ease-out, visibility 0s linear 240ms;
  }
  .slayt.etkin {
    visibility: visible; opacity: 1; pointer-events: auto;
    transition: opacity 240ms ease-out, visibility 0s;
  }
  .sayfa-no { position: absolute; right: 64px; bottom: 48px; font-size: 24px; opacity: .6; }
  @media (prefers-reduced-motion: reduce) {
    .slayt, .slayt.etkin { transition: none; }
  }
  @media print {
    html, body { overflow: visible; background: none; }
    .pencere { position: static; display: block; }
    .sahne { transform: none; height: auto; }
    .slayt { position: relative; visibility: visible; opacity: 1; height: 1080px; break-after: page; }
    .sayfa-no { display: none; }
    @page { size: 1920px 1080px; margin: 0; }
  }
</style>
</head>
<body>
<div class="pencere">
  <main class="sahne" aria-live="polite">
    <section class="slayt etkin" aria-label="Slayt 1"><h1>Başlık</h1></section>
    <section class="slayt" aria-label="Slayt 2"><h2>İkinci slayt</h2></section>
    <div class="sayfa-no" aria-hidden="true"></div>
  </main>
</div>
<script>
  const sahne = document.querySelector('.sahne');
  const slaytlar = [...document.querySelectorAll('.slayt')];
  const sayfaNo = document.querySelector('.sayfa-no');
  let sira = 0;

  function olcekle() {
    const olcek = Math.min(innerWidth / 1920, innerHeight / 1080);
    sahne.style.setProperty('--olcek', olcek);
  }

  function goster(yeni) {
    sira = Math.max(0, Math.min(slaytlar.length - 1, yeni));
    slaytlar.forEach((s, i) => s.classList.toggle('etkin', i === sira));
    sayfaNo.textContent = `${sira + 1} / ${slaytlar.length}`;
    history.replaceState(null, '', `#${sira + 1}`);
  }

  addEventListener('keydown', (e) => {
    if (['ArrowRight', 'PageDown', ' '].includes(e.key)) { e.preventDefault(); goster(sira + 1); }
    if (['ArrowLeft', 'PageUp'].includes(e.key)) { e.preventDefault(); goster(sira - 1); }
    if (e.key === 'Home') goster(0);
    if (e.key === 'End') goster(slaytlar.length - 1);
  });

  let dokunmaX = null;
  addEventListener('touchstart', (e) => { dokunmaX = e.touches[0].clientX; }, { passive: true });
  addEventListener('touchend', (e) => {
    if (dokunmaX === null) return;
    const fark = e.changedTouches[0].clientX - dokunmaX;
    if (Math.abs(fark) > 50) goster(sira + (fark < 0 ? 1 : -1));
    dokunmaX = null;
  });

  addEventListener('resize', olcekle);
  olcekle();
  goster(Number(location.hash.slice(1)) - 1 || 0);
</script>
</body>
</html>
```

## Notlar
- Adres sonundaki `#3` doğrudan 3. slaytı açar; ekransız tarayıcıyla her slaytın görüntüsünü almak için de bu kullanılır.
- Yazdırma (PDF) kuralı her slaytı bir sayfaya koyar.
- Yazı ölçüleri 1920×1080 tasarım boyutunda piksel olarak yazılır; `clamp()` yalnızca sahne dışındaki arayüz için.

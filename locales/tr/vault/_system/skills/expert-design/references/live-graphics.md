# Canlı grafik: canvas ve WebGL yaşam döngüsü

Arka plan efekti, parçacık, shader, imleç izi ve three.js sahnesi için. Önce sor: efekt fikri taşıyor mu, yoksa süs mü (`yapay-zeka-izi.md`)? Sayfada en çok bir iki canlı efekt olur.

## Döngü
- Tek bir `requestAnimationFrame` döngüsü bütün efektleri sürer; her efekt kendi döngüsünü açmaz.
- Adım süresi sınırlanır: `dt = min(geçen, 1/30 sn)`. Sekme geri gelince zaman tabanı sıfırlanır; efekt sıçramaz.
- Sönüm kare hızından bağımsız yazılır: `değer += (hedef − değer) · (1 − (1 − k)^(dt·60))`.
- Görünmeyince durur: `IntersectionObserver` ile ekran dışında ve `document.hidden` iken çizim durur; ikisi ayrı koşuldur.

## Bütçe
- Ekran yoğunluğu (DPR) sınırı: canvas en çok 2, ağır WebGL için 1,5 (`uzman-oyun/references/motor-web.md`). Sınır çizilen piksel alanına da konur (ör. birkaç megapiksel).
- Son işlem (post-processing) zinciri ile çiziciye aynı DPR verilir; biri değişince ikisi birlikte güncellenir, yoksa bellek dört katına çıkabilir.
- Parçacık: az sayıda (onlarca) canvas'ta, binlercesi WebGL'de; yayım hıza değil imlecin aldığı yola göre; sabit boyutlu halka havuz, kare başına yeni parçacık sınırı; hareket köşe shader'ında (vertex shader). Maliyet profilde ölçülür, ölçüm tekrarlanır.
- Shader derlemesi açılışta yapılır (ör. `compileAsync`, görünmez küçük bir ısınma karesi); ilk etkileşimde takılma olmaz.

## Temizlik
- Bileşen kapanınca ya da sayfa değişince (SPA): döngü iptal, gözlemci ve dinleyiciler sökülür; geometri, malzeme, doku, çizim hedefi ve çizici `dispose` edilir.
- WebGL bağlamı kaybolabilir (`webglcontextlost`): durağan poster gösterilir, bağlam gelince yeniden kurulur.
- Yetenek kapısı: WebGPU ya da ağır shader paketi yalnızca destek varsa ve gerektiğinde tembel yüklenir; yoksa sade yedek.

## Görünüm
- Azaltılmış harekette efekt silinmez, tasarlanmış durağan bir kareye iner; kontroller çalışır.
- Canlı arka plan üstündeki metnin karşıtlığı en kötü karede ölçülür (metin 4,5:1, büyük metin ve simge 3:1); gerekirse metnin arkasına sabit bir yüzey konur.
- Etiket ve okunacak metin canvas'ın içine çizilmez, ayrı DOM katmanındadır.

## Sınama
- Sekme değiştir ve dön, ekran dışına kaydır ve dön, sayfayı birkaç kez aç-kapat (bellek artıyor mu), azaltılmış hareket, dar ve yüksek DPR ekran.

Fikir kaynağı: MengTo/Skills (MIT, Meng To) parçacık, shader arka planı, three.js sahne, `fire-paper-loader`, `3d-retina-resolution` becerileri; 22 Aralık 2026'da okundu, yöntem kendi cümlelerimizle yazıldı, kod alınmadı. Kaynaktaki ölçüm sayıları doğrulanmadı, alınmadı.

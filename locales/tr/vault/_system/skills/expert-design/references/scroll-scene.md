# Kaydırmayla sürülen sahne

Kaydırmaya bağlı dönüşüm, sabitlenen (pinned) bölüm, kelime kelime açılan metin ve yatay kaydırma için. Hareketin gerekli olup olmadığı önce `hareket-etkilesim.md`'de sorulur. 3B kamera sahnesi için `3b-urun-sitesi.md`.

## Tek doğruluk kaynağı: konum
- Görüntünün durumu yalnızca kaydırma konumundan hesaplanır: `ilerleme = sınırla((görünümÜstü − bölümÜstü) / (bölümBoyu − görünümBoyu), 0, 1)`. Tekerlek farkı, geçen süre ya da kendiliğinden oynatma doğruluk kaynağı olmaz.
- Aynı konum her zaman aynı kareyi verir: ileri, geri, bir konuma sıçrama ve sayfa yenileme aynı sonucu göstermeli. Yumuşatma ancak bu doğru çalıştıktan sonra eklenir.
- Tekerleği ele geçirme (scroll hijack) ve zorla durma noktası (snap) yok; tarayıcının kendi kaydırması kalır.
- Önce durumları yaz: bölüm boyu (ör. 280 vh), kare sayısı, poster karesi, azaltılmış harekette gösterilecek kare, metnin değiştiği ilerleme noktaları.

## Çizici seçimi
| Görsel | Çizici |
|---|---|
| Sürekli, fotoğrafik ya da canlı çizmesi pahalı | Video (sık anahtar kare, `currentTime` yazımını kareye bir kez topla) |
| Karesi karesine yönetilen sanat | Görüntü dizisi (önce o anki kare, sonra komşular; ilk boyamayı bütün diziye bekletme) |
| Kodla çizilen ya da birleştirilen | Canvas (DPR en çok 2, yalnızca ilerleme değişince yeniden çiz) |
| Şema, kart, arayüz durumu, okunacak metin | SVG ya da DOM (`transform`, `opacity`, `clip-path`, CSS değişkeni; düzen değiştiren özellik yok) |
| Derinlik, ışık ya da gerçek kamera fikri gerçekten güçlendiriyorsa | WebGL (durağan poster ve kaynak temizliği, `canli-grafik.md`) |

## Sahne iskeleti
1. Bölüm normal akışta kalır, boyu ilerleme süresinden gelir; görsel `position: sticky` ve görünüm boyunda bir sahnede durur.
2. Metin ve kontroller ayrı katmandadır; asıl metin karenin içine gömülmez.
3. Ölçümler yazı tipleri ve medya boyutu yerleşince yeniden alınır.
4. Sahne bir sonraki bölümden önce temiz bırakılır; alt bilgiye (footer) ulaşılabilir.
5. Proje zaten bir kaydırma kütüphanesi kullanıyorsa sabitleme ve zaman çizelgesi onunla yapılır; sayfada tek bir yumuşak kaydırma motoru olur. Bileşen kapanınca tetikleyiciler ve dinleyiciler topluca sökülür.
6. Yatay kaydırma: her sahnede okumaya yetecek bekleme payı (yaklaşık 1 ekran) ve geçiş payı bırakılır; görünmeyen sahne `inert` olur, klavye ve ekran okuyucu onu atlar.

## Metin açılımı
- Kelime ya da satır açılımı bir kez çalışır; sıra aralığı 25–80 ms, bölüm girişi yaklaşık 0,7–0,9 sn.
- Bölünen metnin aslı ekran okuyucuya tek parça okunur (`aria-label` ya da gizli kopya); parçalar `aria-hidden`.
- JavaScript yüklenmezse metin görünür kalır: gizleme, betik çalıştığında eklenen bir sınıfla yapılır.

## Erişilebilirlik ve yedek
- Azaltılmış hareket (`prefers-reduced-motion`): sahne tasarlanmış tek bir durağan kareye iner, metin ve kontroller çalışır; efekt yalnızca gizlenip boş alan kalmaz.
- Yavaş cihaz ya da çizici açılamazsa poster karesi gösterilir; düzen bozulmaz, medya yüklenmezse yeri korunur.

## Sınama (bitirmeden)
- İleri ve geri kaydırma, ortadan sıçrama (adres `#bölüm`), sayfa yenileme: aynı konumda aynı kare.
- Azaltılmış hareket açık ve kapalı; dar ekran; klavyeyle sekme sırası.
- Kare süresi profilde ölçülür (`hareket-etkilesim.md` "Hareket performansı").

Fikir kaynağı: MengTo/Skills (MIT, Meng To) `scroll-scrubbed-*`, `horizontal-scroll-scenes`, `staggered-word-reveal`, `masked-reveal`, `build-awwwards-quality-sites`; 22 Aralık 2026'da okundu, yöntem kendi cümlelerimizle yazıldı, kod alınmadı.

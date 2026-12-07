# 3B ürün sitesi: kodla çizilen, kaydırmayla yönetilen sahne

Ne zaman okunur: Bir ürünü ya da nesneyi tarayıcıda canlı çizilen 3B sahneyle tanıtan sayfa (video ya da indirilmiş model yerine) yapılacaksa. Tasarım akışının (SKILL.md 1–9) yerine geçmez; 4. adımdaki "tek akılda kalacak öğe" burada 3B nesnedir. Oyun içi three.js ayrıntıları (piksel oranı, `Timer`, renk uzayı, `OutputPass`): `uzman-oyun` → `references/motor-web.md`.

## Fikir: dört katman, sıfır görüntü dosyası
Kaydırmayla oynatılan video, başkasının çizdiği pikselleri gösterir; canlı sahne her kareyi ziyaretçinin cihazında çizer, bu yüzden imlece, eğmeye, kaydırmaya ve dokunmaya tepki verebilir. Katmanlar alttan üste: **geometri** (her parça koddan) → **malzeme** (fiziksel metal ve cam) → **ışık** (sahnenin içinde küçük bir stüdyo) → **yönetim** (kaydırma kamerayı sürer).

## Adımlar
1. **Tek nesne, tek fiil.** Çok parçalı, metal, cam ya da taştan, elde tutulmak istenen bir nesne (objektif, kulaklık, sentezleyici, motor, parfüm şişesi, çakmak). Fiil, ziyaretçinin tek parmakla yaptığı ve nesneyi değiştiren eylemdir: basılı tut ve çalıştır, çevir, aç, ayır, eğ ve ışığı gör. Başlamadan:
   - her parçayı gerçek ölçüsüyle (mm) listele; gerçek birim oranları dürüst tutar,
   - küçük resim olacak tek kareyi seç,
   - kaydırma hikâyesini beş vuruşta yaz: giriş, yakın plan, ayrılma, etrafında dönme, yeniden birleşme.
2. **Arkada tek tuval, önde hikâye.** Ekranı kaplayan sabit (`position: fixed`) tek bir `canvas` arkada, normal HTML bölümleri onun üzerinde kayar. 3B için tek bir motor sınıfı; çerçeve (Next.js, düz sayfa) projenin kararıdır. Sayfa sarmalayıcısında `overflow-x: clip` kullan, `hidden` değil: `hidden` sarmalayıcıyı kaydırma kutusuna çevirir ve `position: sticky` çalışmaz.
3. **Her parça koddan.** Düz parçayı basit 2B şekillerden (daire, kapsül) kur, şekilleri yumuşak birleştir (işaretli uzaklık alanı, SDF), dış çizgiyi izle (marching squares), sonra `ExtrudeGeometry` ile kalınlık ver ve eğimli kenar (bevel) aç. Kaynağın ölçüsü: ~0,05 mm parlak kenar, "CAD görünümü ile lüks arasındaki fark"; ışık kenarlarda yaşar. Yuvarlak parçalar `LatheGeometry` ile döndürülür.
4. **Metal aynadır.** `MeshPhysicalMaterial`, `metalness: 1`; metalde renk yalnızca yansımanın tonudur, pürüzlülük (roughness) parlak ile saten arasında karar verir. Her parçaya iki malzeme: yüzey ve kenar (`ExtrudeGeometry` ilk grubu kapak yüzleri, ikinci grubu yan duvar ve bevel). Fırçalanmış metal için yön dokusunu açılışta kodla üret (dairesel, ışınsal, çizgili) ve `anisotropy` ile vurguyu o yönde uzat. Özel yüzeyler: ısıyla renk almış çelik için `iridescence`, lake için `clearcoat`, değerli taş için `ior`.
5. **Fotoğrafçı gibi ışık.** Metal yalnızca yansıttığı kadar iyidir. Karanlık bir odada eksen dışı bir yumuşak kutu (softbox) ve iki ince şerit ışık; bu küçük stüdyoyu `PMREMGenerator.fromScene` ile ortam haritasına pişir (`scene.environment`). İmleç `scene.environmentRotation`'ı döndürür, nesne değil stüdyo döner. Cam yalnızca ortamı yansıtır; doğrudan ışıklar camdan çıkarılır, yoksa sahte bir parlak nokta çıkar.
6. **Kamerayı kaydırma yönetir.** Sayfa bölümlerine iliştirilmiş bir ipucu listesi (cue) yaz: her ipucunun kaydırma konumu ve çekimi (çerçeve, açı, kayma, patlatma, zaman ölçeği). Motor iki ipucu arasında karıştırır ve sonuca her kare yumuşakça yaklaşır. Kadrajı uzaklıkla değil boyutla ver ("ekranda 52 mm sığsın"); aynı ipucu telefonda da monitörde de çalışır.
7. **Kamera önünde sök.** Patlatılmış görünüm (exploded view) asıl çekimdir. Her parçanın bir kalkış yönü ve sırası vardır; üstteki parçalar ilk ayrılır, son döner (sıraya göre gecikme, sonra yumuşatılmış ilerleme). Etiketler: 3B noktaları her kare ekrana iz düşür, iki düzgün sütunda kılavuz çizgileriyle diz. **Plan modu:** tek düğme bütün yüzeyleri kenar çizgilerine çevirir; videonun değil geometrinin olduğunu kanıtlar.
8. **Nabız ver.** Anahtar kare (keyframe) yazma, benzet (simüle et). Tek saat bütün hareketli parçaları sürer, hiçbir şey eşzamandan kaymaz: `zaman += dt * zamanOlcegi`. Yakın planda zaman ölçeğini 1/12'ye düşür: ek görüntü olmadan gerçek ağır çekim. Ses: Web Audio ile süzgeçli gürültü patlamalarından tık ve vuruş, ses dosyası yok; olaylar vuruşta tetiklenir. Basılı tut etkileşimi ilerleme halkasıyla; aynı dokunuş sesi ve telefon eğimini açar, çünkü tarayıcılar ikisini de kullanıcı hareketine bağlar.
9. **Film gibi bitir, hafif gönder.** Kısa son işleme zinciri: çok örnekli kenar yumuşatma (MSAA) ve HDR → yüksek eşikli bloom (yalnızca parıltılar) → ACES ton eşleme → hafif gren. Uyarlanır kalite: telefonda piksel oranı tavanı (kaynak 1,75 diyor; oyun paketi 1,5), kare hızı 40'ın altına düşerse önce çözünürlüğü, sonra bloom'u indir. Takılma olmasın: gölgelendiricileri yükleme ekranının arkasında `compileAsync` ile derle, ağır eklentileri sayfa boşa çıkınca kur.

## Bilinen tuzaklar (kaynağın deneyimi)
| Belirti | Çözüm |
|---|---|
| Yapışkan bölümler yapışmıyor | Sarmalayıcıda `overflow-x: clip` |
| Yuvarlak parçalar içi dışına çıkmış çiziliyor | Lathe profilini saat yönünün tersine çiz |
| Camın ortasında sıcak nokta | Cam yalnızca ortamı yansıtır, üstüne toplamalı karıştırılır |
| Metin belirmeleri rastgele kaçıyor | Belirmeyi kaydırma konumundan sür; gözlemci (IntersectionObserver) ağır GPU karelerinde atlıyor |
| Ekran görüntüleri yalan söylüyor | Başsız tarayıcı 3B'yi ~1 kare/sn çiziyor; hareketi gerçek telefonda değerlendir |

## Bizim eklediklerimiz (kaynakta yok)
- **Hareket azaltma:** `prefers-reduced-motion` açıksa kamera ipuçları atlamalı geçer, sürekli rAF döngüsü durur, sahne tek bir iyi kareye sabitlenir (denetim T38, T39).
- **WebGL yoksa:** aynı kadrajın durağan görüntüsü ve metin; sayfa 3B olmadan da okunur. Tek tuval, T37 (WebGL bağlam sınırı) ile de uyumlu.
- **Erişilebilirlik:** basılı tut etkileşimi klavyeyle de yapılır (boşluk tuşu), ilerleme ekran okuyucuya söylenir; ses varsayılan kapalı, ilk dokunuşla açılır ve kapatılabilir.
- **Ölçüm:** 8. adımdaki `page_audit.py` durağan kareleri ve düzeni ölçer; hareket ve kare hızı başsız tarayıcıda ölçülemez, `UNMEASURABLE` yazılır ve kullanıcıdan gerçek cihazda bakması istenir.
- **Kurulum:** `three` ve çerçeve paketleri kullanıcıya sorulmadan kurulmaz; kaynaktaki `npx …@latest` komutu çalıştırılmaz, sürüm sabitlenerek önerilir.
- **Doğrulanmamış iddialar:** "tüm site ~320 kB", "kahraman video 20 MB+", 0,05 mm bevel etkisi ve sayısal ipucu değerleri kaynağın beyanıdır; projede ölçülmeden kullanıcıya söz verilmez. API adları (`anisotropy`, `iridescence`, `environmentRotation`, `compileAsync`) yeni three.js sürümlerine aittir; projedeki sürümde var mı diye bakılır.

## Brief kalıbı (kendi sözlerimizle)
Ajana ya da modele 3B sahne yaptırırken bir yönetmen gibi yaz: nesne ve gerçek ölçüleri, fiil, beş vuruşluk kaydırma hikâyesi, malzeme (yüzey ve kenar), stüdyo ışığı, kamera ipuçları, patlatma sırası, etiketler, plan modu, ses, son işleme, uyarlanır kalite ve yukarıdaki erişilebilirlik maddeleri. Bitince her bölümün durağan karesine bak ve kusuru düzelt; hareketi kullanıcı telefonda görür.

## Kaynak
"Build 3D websites that run live", 9 adımlık 14 sayfalık PDF rehber, @uijonah / Parallel Studios (lisansı belirtilmemiş; yalnızca yöntem fikri alındı, metin ve kod kopyalanmadı). Kullanıcının indirdiği kopyadan okundu (7 Aralık 2026), metin `pdftotext` ile çıkarıldı; görseller incelenemedi (`pdftoppm` yok). Özgünlüğü doğrulanmadı.

# Web sitesi ve web uygulaması kontrol listesi

Ekran ve etkileşim kontrollerini tarayıcı paneliyle ana sohbet yapar (#32 izniyle); ajan verilen ekran görüntüsüne ve `page_audit.py` çıktısına dayanır. Görsel tasarım ve WCAG ölçümleri `uzman-tasarim` → `references/denetim.md`'de; burada tekrarlanmaz.

| Kontrol | Nasıl | Önem | Kaynak |
|---|---|---|---|
| Konsol hatası, düşen ağ isteği ("başarılı" görünüp düşen istek) | Gezerken konsol ve ağ kaydı | Yüksek | anthropics/skills webapp-testing (Apache-2.0) |
| Kırık bağlantı, 404, derin bağlantı | Sitedeki bağlantılar; her rotayı doğrudan aç | Yüksek | keşif sezgisi |
| Form doğrulama | Her alana geçersiz ve sınır değer; `required`, `minlength`, `min/max/step`, `type`, `pattern`; boş isteğe bağlı alan geçerlidir | Yüksek | MDN Form validation |
| İstemci doğrulaması güvenlik değildir | `novalidate` ile gönder; sunucu da reddediyor mu (belirti → inceleyici) | Yüksek | MDN Form validation |
| Hata mesajı | Açık, alanın yanında, yalnızca renge bağlı değil, ekran okuyucuya duyuruluyor | Orta | MDN; W3C WAI |
| Yükleme, boş, hata durumu | Sıfır öğe, ağ yok, yavaş ağ, işlemi yarıda kesme | Yüksek | keşif sezgisi |
| Mobil ve tarayıcı | 320 px genişlik, %200 yakınlaştırma, en az iki tarayıcı motoru | Orta | MDN Testing introduction |
| Hızlı erişilebilirlik geçişi | Sayfa başlığı, alt metin, başlık sırası, kontrast, metin büyütme, klavye ve odak, form etiketi, hareketli içerik, altyazı, stilsiz sıra | Yüksek | W3C WAI "Easy Checks" (kapsamlı değil) |
| Performans | Core Web Vitals "iyi" eşikleri: LCP ≤ 2,5 sn, INP ≤ 200 ms, CLS ≤ 0,1; sayfa yüklerinin 75. yüzdeliğinde, mobil ve masaüstü ayrı. INP, FID'in yerini aldı. Ölçemiyorsan sayı yazma | Orta | web.dev/articles/vitals (son güncelleme 31 Ekim 2024) |
| İş mantığı | İş akışını atlatma (adım atlama), kullanım sınırı, dosya yükleme | Orta | OWASP WSTG BUSL (CC BY-SA 4.0) |
| Hata sayfası bilgi sızdırıyor mu | Bilerek hata üret: yığın izi, dosya yolu, sürüm görünüyor mu (belirti → inceleyici) | Orta | OWASP WSTG ERRH |
| Sayfa dili ve başlığı | `<html lang>`, anlamlı `<title>` | Orta | WCAG 3.1.1, 2.4.2 |
| Üçüncü taraf içerik | Dış `<script>`, `<iframe>`, yazı tipi; hukuk tarafı için `uzman-hukuk` | Orta | MDN üçüncü taraf çerezler |

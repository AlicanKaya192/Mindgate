# Keşif testi: turlar, uç durumlar, yargı ölçütleri

Kaynak fikir: mahdavipanah/exploratory-testing-skill (MIT; yöntem Hendrickson ve Whittaker'a dayanıyor, kitaplar okunmadı). 8 Aralık 2026'da okundu, kendi cümlelerimizle.

## Görev (charter)
"<Özellik>'i <risk>'e karşı <tur> ile keşfet." 2–5 görev, olasılık × etki sırasıyla. Her görevin sonunda: ne çalıştı, ne bilinmiyor.

## Turlar (görev başına bir tane)
| Tur | Ne yapılır | Tarayıcısız ajan yapabilir mi |
|---|---|---|
| Kılavuz | Belgedeki (README, yardım, arayüz metni) her iddiayı sırayla dene | Evet (CLI, belge); web için merkez |
| En değerli akış | Kullanıcının ürünü kullanma nedeni olan ana akışı baştan sona yürü | CLI evet; web merkez |
| Veriyi izle | Bir veriyi girişten çıktıya kadar takip et (kaydet → aç → dışa aktar → geri al) | Çoğunlukla evet |
| Kötü girdi | Geçersiz, boş, çok uzun, yanlış biçimli girdi ver | Evet |
| Takıntılı | Aynı işlemi tekrar tekrar ve art arda yap | CLI evet; web merkez |
| Sabotajcı | Bağımlılığı, dosyayı, ağı, izni kaldır | Kısmen (eksik dosya, salt okunur klasör) |
| Arka sokak | En az kullanılan özellikleri gez | Evet |
| Çöp toplayıcı | Her ekranı/komutu sırayla bir kez aç | Evet |

## Sezgisel uç durumlar
- **Sayı:** 0, 1, çok; sayfa sınırı ve +1; boş liste.
- **Boyut ve biçim:** sınır uzunluğu ve +1; sessiz kesilme; aynı verinin farklı biçimleri (tarih, büyük/küçük harf, baştaki/sondaki boşluk, kodlama); bozuk biçim.
- **Karakter:** ASCII dışı harf, emoji, kesme işareti, uzun ad, Türkçe `İ ı` (büyük-küçük harf dönüşümü ve sıralama), sağdan sola metin.
- **Zaman:** işlemi yarıda kesme (Ctrl-C, ağ kopması), yarım kalan kayıt, saat dilimi, gün/ay sınırı.
- **Tarayıcı (merkez yapar):** geri/ileri/yenile (kayıt sırasında da), iki sekmede aynı kayıt, çift tıklama ve Enter ile çift gönderim, derin bağlantıyı doğrudan açma, oturum düşmesi, yapıştırma, dar pencere ve %200 yakınlaştırma, yalnızca klavye.
- **Durum:** durum × olay tablosu; olayı yanlış durumda ya da iki kez tetikle.
- **Ortam:** temiz kurulum, eksik yapılandırma dosyası, salt okunur klasör, boşluklu ve Türkçe karakterli yol.

## Yargı ölçütleri (bir davranış neye göre yanlış?)
| Ölçüt | Soru |
|---|---|
| İddia | README, yardım metni ya da arayüz bunu söylüyor mu? |
| Amaç | Kullanıcı bu ürünü ne için kullanıyor; bu davranış o amaca hizmet ediyor mu? |
| Ürün içi tutarlılık | Aynı ürünün başka yerinde aynı şey farklı mı davranıyor? |
| Kullanıcı beklentisi | Makul bir kullanıcı ne beklerdi? |
| Standart | Platform, dil ya da sektör alışkanlığına aykırı mı (ör. çıkış kodu, kısayol)? |
| Benzer ürünler | Aynı işi yapan yaygın araçlar ne yapıyor? |
| Geçmiş | Önceki sürüm ne yapıyordu; değişiklik bilinçli mi? |
| Açıklanabilirlik | Davranışı açıklayabiliyor musun? Açıklayamıyorsan açık soru. |

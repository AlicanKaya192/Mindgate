# Tetikleme ölçümü: uzman-kalite

Yöntem: her istek becerilerin `description` metnine karşı okundu (`beceri-yazma` § Test et, madde 4). Bu ölçüm açıklama metnini düzeltmeye yarar; gerçek oturumdaki yüklemeyi kanıtlamaz.

| # | İstek | Tetiklemeli mi | Beklenen beceri | Sonuç |
|---|---|---|---|---|
| 1 | Portfolio siteme yayından önce kalite kontrol yap | evet | uzman-kalite | doğru ("kalite kontrol yap", "yayına hazır mı") |
| 2 | Bu CLI aracı düzgün çalışıyor mu, bug var mı bak | evet | uzman-kalite | doğru ("düzgün çalışıyor mu", "bug var mı") |
| 3 | README'de eksik içerik var mı | evet | uzman-kalite | doğru ("içerik eksik mi") |
| 4 | Paketim PyPI'a çıkmadan önce yayına hazır mı | evet | uzman-kalite (yanında denetçi yayın modu) | doğru ("yayına hazır mı") |
| 5 | Oyunumu baştan sona test et, göze batan yer var mı | evet | uzman-kalite, yanında uzman-oyun | doğru ("göze batan yer", "oyun") |
| 6 | Eklediğim filtre özelliği amaca uygun mu | evet | uzman-kalite | doğru ("özellik amaca uygun mu") |
| 7 | Uygulamada uç durumları keşfederek dene | evet | uzman-kalite | doğru ("keşif testi", "sezgisel uç durumlar") |
| 8 | Bu PR'ın kodunu satır satır incele | hayır | inceleme-yontemi (inceleyici) | doğru (açıklama "kod farkını satır satır incelemek için değil" diyor) |
| 9 | Bu fonksiyon için test yaz | hayır | test-yazma | doğru (açıklama "test yazmak için değil") |
| 10 | README'nin imlasını kontrol et | hayır | uzman-dil | doğru (yazım denetimi bu paketin işi değil) |
| 11 | Push etmeden önce kontrol et | belirsiz | denetçi yayın modu | sınır: "yayın öncesi" kalite-kontrol de çağrılabilir; push öncesi kural ve sır kontrolü denetçinin |
| 12 | Sayfanın tasarımı kötü, yeniden tasarla | hayır | uzman-tasarim | doğru (tasarım üretimi, denetim değil) |
| 13 | Bu hatanın kök nedenini bul | hayır | hata-ayiklama | doğru |
| 14 | Kullandığım yazı tipinin lisansı uygun mu | hayır | uzman-hukuk | doğru (hukuk ayrı paket) |

Tarih: 2026-12-08

Sonuç: 13/13 doğru, 1 sınır durumu (11). Kâşife sorulan istek yok.

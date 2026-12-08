# Kullanılabilirlik: Nielsen ilkeleri ve WCAG 2.2 elle kontrolleri

Ölçülebilen erişilebilirlik ve görsel kurallar `uzman-tasarim` → `references/denetim.md`'de (T kuralları); burada yalnızca orada olmayanlar.

## Nielsen'in 10 sezgisel ilkesi
Kaynak: nngroup.com "10 Usability Heuristics" (ilk 1994, son gözden geçirme 30 Ocak 2024).
| # | İlke | Denetim sorusu |
|---|---|---|
| 1 | Sistem durumunun görünürlüğü | Her eylemden sonra geri bildirim geliyor mu; uzun işlemde ilerleme gösteriliyor mu? |
| 2 | Gerçek dünyayla uyum | Etiketler kullanıcının dilinde mi, sıra doğal mı? |
| 3 | Kullanıcı kontrolü ve özgürlük | Her akışta çıkış, iptal ve geri alma var mı? |
| 4 | Tutarlılık ve standartlar | Aynı eylem her yerde aynı adı taşıyor mu? |
| 5 | Hata önleme | Yıkıcı eylemde onay, geçersiz girdide engel var mı? |
| 6 | Hatırlamak yerine tanımak | Kullanıcı bir önceki ekranı hatırlamak zorunda kalıyor mu? |
| 7 | Esneklik ve verimlilik | Sık kullanan için kısayol, yeni başlayan için sade yol var mı? |
| 8 | Estetik ve sade tasarım | Her öğe asıl bilgiyle yarışıyor mu? |
| 9 | Hataları tanıma ve düzeltme | Hata mesajı sorunu ve çözümü düz dille söylüyor mu? |
| 10 | Yardım ve belge | Yardım aranabilir ve göreve odaklı mı? |

**Önem:** NN/g ölçeği 0–4, kozmetikten yayından önce düzeltilmesi şart olana; üç etken: sıklık, etki, süreklilik (nngroup.com "How to Rate the Severity of Usability Problems"). Ara basamakların adları bu araştırmada okunmadı. Raporda bizim önem adlarımıza çevrilir: 4 → kritik, 3 → yüksek, 2 → orta, 1 → düşük.

## WCAG 2.2 elle kontrolleri (otomatik ölçülemeyenler)
Kaynak: w3.org WCAG 2.2 "What's new" ve Understanding sayfaları.
- [ ] **2.4.11 Odak gizlenmiyor (AA):** Tab ile en alta yürü; yapışkan başlık, çerez çubuğu ya da sohbet balonu odaklı öğeyi tamamen örtüyor mu?
- [ ] **2.5.7 Sürükleme (AA):** Sürükleyerek yapılan her işin tek tıklık alternatifi var mı?
- [ ] **3.2.6 Tutarlı yardım (A):** Yardım/iletişim bağlantısı sayfalar arasında aynı yerde mi?
- [ ] **3.3.7 Gereksiz tekrar giriş (A):** Aynı süreçte aynı bilgi ikinci kez isteniyor mu?
- [ ] **3.3.8 Erişilebilir kimlik doğrulama (AA):** Girişte bulmaca, hafıza testi ya da yapıştırmayı engelleme var mı?
- [ ] **1.4.12 Metin aralığı (AA):** Satır aralığı 1,5×, paragraf sonrası 2×, harf 0,12×, kelime 0,16× yapılınca içerik kayboluyor mu?
- [ ] **1.4.10 Yeniden akış (AA) istisnaları:** Tablo, harita, video, oyun ve araç çubukları iki yönlü kaydırma isteyebilir; bunları bulgu sayma.
- [ ] **2.5.8 Hedef boyutu (AA) istisnaları:** 24 px'lik daire başka hedefle kesişmiyorsa, eşdeğer kontrol varsa, cümle içindeyse, tarayıcı kontrolüyse ya da sunum zorunluysa geçer.
- [ ] **2.1.1 ve 2.4.3 Klavye ve odak sırası (A):** Fare olmadan her şeye ulaşılıyor ve sıra mantıklı mı?

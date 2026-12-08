# Kişisel veri: GDPR ve KVKK

Hukuki görüş değildir. D = 8 Aralık 2026'da kaynağında okundu; DY = doğrulanmadı.

## Önce: veri toplanıyor mu?
Sayfada ya da uygulamada `<form>`, `mailto:`, kayıt, giriş, analytics script'i, dış `<iframe>`/`<script>` (YouTube, sosyal medya, harita), çerez listele (tarayıcı geliştirici araçları > Application > Cookies; bunu ana sohbet yapar). Hiçbiri yoksa bildirim ve onay yükümlülüğü büyük olasılıkla doğmaz; barındırma (hosting) günlükleri ayrı bir soru (DY).

## Kapsam
| Konu | Öz | Durum | Kaynak |
|---|---|---|---|
| GDPR bölgesel kapsam (m.3) | AB'deki bir işletmenin faaliyetiyle ilgili işleme (yeri fark etmez); AB dışındaki sorumlu AB'deki kişilere mal/hizmet sunuyor ya da davranışlarını izliyorsa | D (gdpr.eu, tek kaynak) | gdpr.eu article-3 |
| GDPR kişisel/ev faaliyeti istisnası (m.2(2)(c)) | Tamamen kişisel ya da ev faaliyeti kapsam dışı; herkese açık bir web sitesinin buna girip girmediği uzmana soru | D (gdpr.eu) | gdpr.eu article-2 |
| KVKK tanımlar (m.3) | Kişisel veri: kimliği belirli ya da belirlenebilir gerçek kişiye ilişkin her bilgi; işleme: elde etmeden silmeye her işlem; açık rıza: belirli konuda, bilgilendirmeye dayalı, özgür iradeyle | D | mevzuat.gov.tr, 6698 |
| KVKK işleme şartları (m.5) | Ana kural açık rıza; istisnalar: kanunda öngörülme, hayati, sözleşme, hukuki yükümlülük, alenileştirme, hakkın tesisi, meşru menfaat | D | aynı |
| KVKK kişisel faaliyet muafiyeti (m.28) | Tamamen kişisel ya da aile faaliyeti, üçüncü kişiye verilmeden ve veri güvenliğine uyularak işleme kapsam dışı | D | aynı |
| VERBİS kaydı ve muafiyet eşikleri | Kurul kararında; okunamadı | DY | — |

## Bildirim ve onay
| Kontrol | Nasıl | Önem | Durum | Kaynak |
|---|---|---|---|---|
| Gizlilik bildirimi (GDPR m.13) | Veri toplanıyorsa toplama anında: kimlik ve iletişim, amaç ve hukuki dayanak, alıcılar, üçüncü ülke aktarımı, saklama süresi, haklar, şikâyet hakkı | Yüksek | D | gdpr.eu/privacy-notice |
| KVKK aydınlatma (m.10) | Veri elde edilirken: veri sorumlusunun kimliği, amaç, aktarım alıcıları ve amacı, toplama yöntemi ve hukuki sebep, m.11 hakları. Aydınlatma ile açık rıza ayrı yapılır (Tebliğ, metni açılmadı) | Yüksek | D (Tebliğ kısmen) | mevzuat.gov.tr, 6698 |
| Çerez onayı | Zorunlu olmayan çerez ve script onaydan önce yüklenmez; zorunlu çerezler onaysız olabilir ama açıklanır; geri çekmek vermek kadar kolay; onay kaydı | Yüksek | D (gdpr.eu); EDPB raporu kısmen | gdpr.eu/cookies |
| Çerez bandı tasarımı | Önceden işaretli kutu geçersiz; kabul düğmesinin olduğu katmanda reddet de olmalı; çerez duvarında rıza özgür sayılmaz | Orta | kısmen (EDPB Ocak 2023 raporu, PDF okunamadı) | edpb.europa.eu |
| Üçüncü taraf gömme | YouTube, sosyal medya, analytics izleme ve çerez ekleyebilir; onay ve bildirim kapsamına girer | Orta | D | MDN üçüncü taraf çerezler |
| KVKK çerez rehberi | Okunamadı | — | DY | — |

Kişisel veri örneklerini (ad, e-posta, IP) rapora kopyalama; yalnızca alanın adını ve yerini yaz (#18).

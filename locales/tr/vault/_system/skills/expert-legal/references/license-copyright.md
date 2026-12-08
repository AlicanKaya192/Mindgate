# Lisans, telif ve üçüncü taraf varlıklar

Hukuki görüş değildir. Durum sütunu: D = 8 Aralık 2026'da kaynağında okundu; DY = doğrulanmadı; Ç = bizim çıkarımımız.

## Proje lisansı ve SPDX
| Kontrol | Nasıl | Önem | Durum | Kaynak |
|---|---|---|---|---|
| Kökte LICENSE var | `LICENSE*` dosyası | Yüksek | Ç (lisanssız kodun hakları konusundaki genel kanı kaynağında okunmadı) | choosealicense.com |
| Lisans alanı LICENSE ile aynı | `pyproject.toml` `license` alanı SPDX ifadesi (ör. `MIT`, `GPL-3.0-or-later`, `MIT AND (Apache-2.0 OR BSD-2-Clause)`, özel için `LicenseRef-…`); eski tablo biçimi (`file`/`text`) kullanımdan kalktı | Orta | D | packaging.python.org writing-pyproject-toml |
| `license-files` | Kök dizine göre glob; her desen en az bir dosyayla eşleşmeli; dağıtım arşivine girer | Orta | D | aynı |
| Eski SPDX adları | `GPL-3.0`, `AGPL-3.0` ve `+` işleci eski; `-only` / `-or-later` kullanılır | Orta | D | spdx.org/licenses |

## Bağımlılıklar
| Kontrol | Nasıl | Önem | Durum | Kaynak |
|---|---|---|---|---|
| Lisans listesi | Python: `pip show <paket>` ya da ortamda kuruluysa `pip-licenses`; Node: `package.json` + `npm ls` (kurulum gerektiren araç izinle) | Yüksek | Ç | — |
| MIT | Telif ve izin bildirimi dağıtımda korunur | Yüksek | D | opensource.org/license/mit |
| Apache-2.0 | Lisans kopyası; değiştirilen dosyada değişiklik notu; bağımlılığın NOTICE dosyası varsa içeriği taşınır | Yüksek | D | opensource.org/license/apache-2-0 |
| GPL-3.0 | Birleştirilip dağıtılan bütün eser GPL-3.0 olur (5c); nesne kodu dağıtılırsa kaynak sunulur (6). MIT projeye GPL bağımlılığı riski | Kritik | D | opensource.org/licenses/gpl-3.0 |
| AGPL-3.0 | Değiştirilmiş sürüm ağ üzerinden sunuluyorsa kullanıcılara kaynak teklifi (13) | Kritik | D | opensource.org/license/agpl-v3 |
| Uyum matrisi | Lisans çiftlerinin uyumu kaynakta tablo olarak okunmadı; şüpheli çift uzmana soru | Orta | DY | — |

## Kopyalanan kod
- Kaynak URL'si ve lisansı yorumda var mı (`Grep` ile "Source:", "Copied from", "stackoverflow").
- Kaynağın lisansı proje lisansıyla uyumlu mu (GPL kod MIT projeye girmez). Ç; GPL tarafı D.

## Varlıklar
| Kontrol | Nasıl | Önem | Durum | Kaynak |
|---|---|---|---|---|
| Yazı tipi (OFL-1.1) | Lisans ve telif bildirimi dağıtımla gelir; tek başına satılmaz; değiştirilmiş sürümde ayrılmış yazı tipi adı kullanılmaz | Yüksek | D | opensource.org/license/ofl-1-1 |
| Görsel, ikon, ses | `CREDITS.md`/`ASSETS.md`: her dosyanın kaynağı ve lisansı | Yüksek | Ç | — |
| CC BY 4.0 | Uygun atıf: yaratıcı adı, telif bildirimi, lisans bildirimi, garanti reddi bildirimi, materyale bağlantı; lisansa bağlantı; değişiklik yapıldıysa belirtilir. Başlık 4.0'da zorunlu değil | Yüksek | D | creativecommons.org/licenses/by/4.0 |
| NC | Öncelikli amacı ticari avantaj ya da parasal karşılık olmayan kullanım; "gelir getiriyor mu" değil "öncelikli amaç ne" sorusu. Sınır durumu uzmana | Yüksek | D | creativecommons.org (by-nc deed) |
| ND | Birebir kopya paylaşılır; değiştirilmiş, uyarlanmış sürüm dağıtılmaz; yalnızca biçim değiştirmek değişiklik sayılmaz | Orta | D | creativecommons.org (by-nc-nd deed) |
| Veri seti | Lisansı veri setinin kendi sayfasında; CC 4.0 veritabanı haklarını da kapsar | Yüksek | kısmen | creativecommons.org/faq |
| Marka, logo, ekran görüntüsü | Sahibinin marka kurallarına bakılır; "bağlantılı değildir" notu | Orta | DY | — |

En sık hata: LICENSE yok; GPL/AGPL bağımlılığı fark edilmeden alınmış; dağıtımda üçüncü taraf bildirimleri yok; internetten alınan varlığın kaydı yok.

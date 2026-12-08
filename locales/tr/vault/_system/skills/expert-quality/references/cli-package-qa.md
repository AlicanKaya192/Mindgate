# Python paketi ve CLI aracı kontrol listesi

Paket kurulumu ve ağ isteği gerektiren adımlar her seferinde kullanıcının izniyle, geçici klasörde ve ana sohbetçe yapılır. Ajan yalnızca yerel çalışma ağacında çalıştırır.

## Paket
| Kontrol | Nasıl | Önem | Kaynak |
|---|---|---|---|
| Temiz ortamda kurulum | Yeni sanal ortam, kur, import, README'deki ilk örneği çalıştır (izinle, geçici klasörde) | Yüksek | pypa packaging tutorial |
| Derleme çıktısı | wheel ve sdist adı ve sürümü doğru; LICENSE arşivde | Orta | pypa |
| Metadata | `name`, `version`, `requires-python`, sınıflandırıcılar, `[project.urls]`, `readme`, `license` | Orta | pypa |
| Sürüm tutarlılığı | README, paket sürümü, git etiketi ve değişiklik günlüğü aynı sürümü söylüyor mu | Orta | çıkarım |
| README komutları | Her kod bloğunu geçici kopyada aynen çalıştır | Yüksek | çıkarım (README iddiası yargı ölçütü) |

## CLI
| Kontrol | Nasıl | Önem | Kaynak |
|---|---|---|---|
| Yardım | Her alt komutta `--help` ve `-h`; argümansız çalışınca kısa yardım ve örnek | Yüksek | cli-guidelines |
| Sürüm | `--version` var; `-v` sürüm değil | Orta | cli-guidelines |
| Hatalı argüman | Anlaşılır mesaj ve öneri; stderr'e; sıfırdan farklı çıkış kodu | Yüksek | cli-guidelines |
| Başarı | Çıkış kodu 0; ana çıktı stdout, günlük ve hata stderr | Yüksek | cli-guidelines |
| Renk | Boruya yönlendirince, `NO_COLOR` doluysa ya da `TERM=dumb` iken renksiz | Düşük | cli-guidelines |
| Kesme | Ctrl-C hemen çıkar, hata dökümü göstermez, yarım dosya bırakmaz | Orta | cli-guidelines |
| Sırlar | Parola ya da anahtar bayrakla istenmiyor | Orta | cli-guidelines |
| Windows | Boşluklu ve Türkçe karakterli yol; CRLF; konsol kodlaması | Orta | keşif sezgisi |

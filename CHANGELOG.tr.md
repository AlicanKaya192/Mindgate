<div align="right">
  <b>Türkçe</b> · <a href="./CHANGELOG.md">English</a>
</div>

# Değişiklik günlüğü

## v1.4.0 — Kısa talimatlar, çalışma tercihleri, izinsiz yerel önizleme

Mindgate v1.4.0 global talimatları ve vault şemasını kısaltıyor, ilgili kuralları konuya göre birleştiriyor.
Kullanıcının herhangi bir sohbette söylediği kalıcı istekler artık bir çalışma tercihleri dosyasında duruyor; açılış
hook'u bu dosyayı alt sohbetler ve proje sohbetleri dahil her sohbete basıyor. Site kapısı yerel önizleme adreslerini
sormadan geçiriyor; `uzman-tasarim` kaydırmayla ilerleyen sahne, canlı grafik ve SVG illüstrasyon için yeni başvuru
dosyaları kazandı. Değişikliklerin çıkış noktası Claude Opus 5.6 ile Sonnet 5.6'nın yayımlanması; dayanakları
Anthropic'in Opus 5.6 istem rehberi ve Claude Code belgeleri (gerekçe son iki maddede). Bağımsız bir karşı görüş
incelemesi 6, kırmızı takım 3 sorun buldu; hepsi giderildi. Güncellemeniz önerilir; bu sürüm kural ve tercih şablon
dosyalarını değiştirdiği için kurulu vault'unuzda bu dosyalarda yerel değişiklik varsa önce yedek alın.

- **Daha kısa talimatlar, daha az kural başlığı.** Global talimatlar 87 satırdan 56'ya, vault şeması 115 satırdan 78'e
  indi; iki dilde de büyük harfli vurgu olmadan, sade dille. Ayrıntı `sema-ayrinti.md`'de kalıyor. İlgili kurallar
  konuya göre birleşti (örneğin #19 ve #20 #22'ye; #27, #33, #35 ve #42 #32'ye; #14 ve #49 #46'ya); açılış listesinde
  48 yerine 27 etkin kural var. Birleşen satır silinmez: `[#X ile birleşti]` diye işaretlenir, metni kalır. #16 ve
  #29'u hook'lar zorlar; listeye girmezler. Kırmızı çizgiler çekirdekte kalıyor.
- **Çalışma tercihleri** (`kurallar/calisma-tercihleri.md`, İngilizcesi `rules/working-preferences.md`): kullanıcının
  herhangi bir sohbette verdiği kalıcı tercihler buraya yazılır; açılış hook'u dosyayı alt sohbet ve proje sohbeti de
  dahil her sohbete tam metin basar. Üç genel maddeyle gelir: beni bekleme, yerel önizleme izinsiz, kısa onay
  soruları. Yazma kapısı her yazımda sorar.
- **Site kapısı: yerel önizleme izinsiz.** `http://` ya da `https://` ile `localhost`, `127.x`, `*.localhost` ya da
  `::1` adresine izin verilir. `*.test`, `0.0.0.0` ve isimle başlatılan önizleme (`launch.json` komutu çalışır) yine
  sorulur; toplu çağrıda adressiz bir eylem varsa izin verilmez; `javascript:`, `data:`, `blob:` ve `vbscript:` her
  zaman web dışı adres sayılır.
- **Tasarım becerisine ekler.** `uzman-tasarim` üç başvuru dosyası kazandı: kaydırmayla sürülen sahne, canvas ve WebGL
  yaşam döngüsü, elle yazılan SVG illüstrasyon; ayrıca eleştiri döngüsünde hedef puan, başkasının arayüzünü
  denetlerken kök neden ve öncelik kuralı, üç yapay zekâ izi maddesi ve köşe dili notu. `yayin` artık web yayınında
  sayfanın varlıklarının da yüklendiğine bakıyor. Fikirler MengTo/Skills'ten (MIT), kendi cümlelerimizle; kod
  alınmadı.
- **Talimatlar ve kurallar neden değişti:** Claude Opus 5.6 ve Sonnet 5.6, 21 Aralık 2026'da çıktı. Anthropic'in
  "Prompting Claude Opus 5.6" rehberine göre model ajan işlerinde gerektiğinden temkinli olabiliyor: küçük bir yan
  etki için durabiliyor ya da başka bir ajanın uyarısını kural sayıp işi yarım bırakabiliyor
  (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6). Rehber API
  uygulamaları için yazılmış; Claude Code ise kendi istemini kendisi kuruyor. Ama Mindgate'in kuralları her oturumda
  `CLAUDE.md` ve hook'larla yükleniyor ve onay istenmesini söylüyor; model de bunlara harfiyen uyup kullanıcıyı
  bekletiyordu. Claude Code belgeleri (https://code.claude.com/docs/en/memory,
  https://code.claude.com/docs/en/best-practices) her `CLAUDE.md` dosyasının 200 satırın altında tutulmasını
  öneriyor; uzun dosyanın uyumu düşürdüğünü, çelişen iki talimattan birinin gelişigüzel seçilebildiğini, vurgu
  yığmanın modeli kuralı fazla uygulamaya ittiğini söylüyor ve istisnasız kuralları hook'a bırakıyor. Bu yüzden
  global talimatlar 87 satırdan 56'ya, vault şeması 115 satırdan 78'e, açılışta gösterilen etkin kural listesi 48'den
  27'ye indi ve büyük harfli vurgular kalktı.
- **Çalışma tercihleri dosyası neden var:** Ana sohbette söylenen kalıcı bir istek ("beni bekleme") alt sohbete ve
  proje sohbetine geçmiyordu, çünkü Claude'un kendi hafızası klasöre göre ayrı tutuluyor. Dosya her sohbete basıldığı
  için istek bir kez söylenir.

## v1.3.0 — Kalite kontrol, sunum ve diyagram, yenilenen pano

Mindgate v1.3.0 bir kalite kontrol ajanı ve yeni beceriler getiriyor; bunların arasında `sunum`, `diyagram` ve `yayin`
var. Pano yeni bir görünüm kazandı; veri setleri daha az ve daha küçük, çünkü yapıtın yükleme deposu en çok 5.000 dosya
tutuyor. İki düzeltme ayrıca öne çıkıyor: komut kapısı, kayda "hayır" denmiş bir sohbet kaydı yeniden açmadan önce artık
soruyor; Windows'ta kurucu, CRLF satır sonlarıyla klonlanan depoda isteğe bağlı kuralları artık buluyor ve Türkçe
kurulum da düzeliyor. Güncellemeniz önerilir; asıl nedeni bu iki düzeltme.

- **Yeni beceri: sunum** (`sunum`, İngilizce kurulumda `slides`): bağımlılıksız tek bir HTML sunum üretir. Sabit boyutlu
  16:9 sahne pencereye bütün olarak ölçeklenir. Yoğunluk konuşmacı destekli ya da okumalık olarak seçilir; soyut
  seçenekler yerine her biri gerçek bir ilk slayt olan üç stil önizlemesi gösterilir. PPTX dosyası çevrilebilir. Her
  slayt, taşma ve binme için görüntü olarak denetlenir. Bir siteye yayımlama, dosya silme ve paket kurma yalnızca
  kullanıcı onayıyla yapılır. Yöntem zarazhangrui/frontend-slides'tan (MIT) yakından uyarlandı; sahne iskeleti bu
  projenin kendi yazımı.
- **Yeni beceri: diyagram** (`diyagram`, İngilizce kurulumda `diagram`): tek dosya HTML/SVG çizer. Önce anlam örüntüsünü
  adlandırır, türü sonra seçer; çizmeden önce planı yazar. Altı ok kuralı ve bir karmaşıklık bütçesi çizimi sade tutar.
  Kod deposunun mimarisinde her kutu ve ok koddan bir kanıta dayanır; doğrulanamayanlar ayrı listelenir. Mermaid,
  draw.io gibi diyagramlar yeniden çizilir, neyin birleştirildiği ya da çıkarıldığı listelenir. Sorulmadan hiçbir şey
  dışarı gönderilmez. Kaynaklar: cathrynlavery/diagram-design (MIT); kanıta dayalı mimari diyagramı fikri
  tt-a1i/archify'dan.
- **`uzman-tasarim` genişledi:** brife yüzey modu yazılır (ikna, işlet, okut, deneyim); tasarım token'ları tek
  kaynakta durur, başka bir araca gidecekse W3C DTCG biçiminde; uydurmak zorunda kalınan olgular `data-assumed` ile
  işaretlenir ve teslim raporunda listelenir; sağdan sola (RTL) düzeyleri eklendi. Hareket kaynağına kesinti, sürükleme
  ve jest, koreografi, hareket performansı ve mobil web bölümleri girdi (emilkowalski/skills, MIT). `NOTICE.md` bütün
  kaynakları listeler.
- **`pano` yeni bir görünüm kazandı; veri setleri daha az ve daha küçük.** Pano claude.ai'de bir yapıt (artifact)
  olarak bulunur ve her güncelleme veriyi yeni bir dosya olarak yükler. Yapıtın yükleme deposu en çok 5.000 dosya ya
  da 1 GB tutar. Depo dolunca yükleme durur ve pano güncellenmeyi bırakır. Panoyu düzenli kullanan herkes bir gün bu
  sınıra ulaşır. Token maliyeti (`cost`) ve keşifler (`discoveries`, gündemdeki projeler ve öneriler) veri setleri ve
  akış istatistikleri kaldırıldı, kayıt günlüğü son 30 günü gösterir. Akış sekmesi kalıyor. Yeni: projeler için "Proje
  durumu" tablosu; push edilmemiş commit'ler ve nottaki son sürümün etiketinin olup olmadığı yerel git'ten okunur, ağa
  çıkılmaz.
- **Daha az yükleme; depo dolarsa da bir çıkış yolu.** Sohbet sonu hatırlatması aynı sohbete artık en çok 3 saatte bir
  gelir. Her güncelleme depoya dosya ekler; atlanan bir güncellemeyi sonraki hatırlatma ya da gece görevi yakalar. Depo
  yine de dolarsa `pano` becerisi yeni, temiz bir pano açmayı ve adresini `dashboard_check.py set-url` ile yazmayı
  anlatır. Eski panoyu kullanıcı kendisi siler.
- **Yeni ajan: kalite kontrol** (`kalite-kontrol`, İngilizce kurulumda `quality-control`) ve iki yeni beceri. Kullanıcıya
  dönük bir şey teslim ya da yayından önce ajan projeyi bütün olarak, onu kullanacak kişinin gözüyle denetler ve ciddiyet
  sırasına göre kanıta dayalı rapor verir; hiçbir şeyi düzeltmez, web araçları yoktur. `uzman-kalite` denetim
  yöntemini taşır: keşif testi, web ve CLI/paket kontrol listeleri, içerik eksikleri ve kullanılabilirlik.
  `uzman-hukuk` lisans ve telif, kişisel veri ve AB Yapay Zekâ Yasası şeffaflık riskine bakar; hukuki görüş değil, risk
  denetimidir. `orkestrasyon` ve beceri kaydı bunları listeler.
- **`uzman-tasarim` 3B ürün sitesi kaynağı kazandı:** kaydırmayla giden kameralı canlı three.js sahnesi
  (`references/3b-urun-sitesi.md`), en sık iki kodlama tuzağıyla; `uzman-frontend` buna yönlendirir.
- **`pano`:** `ArtifactData` yoksa güncelleme `claude-artifacts` araçlarıyla da yapılabilir (ilk yayın ve sayfa yazımı bu
  yolla denenmedi). Değişen kopyaları ana oturum siler, alt ajan silmez; kullanıcı isterse güncellemelerde silmeyi
  atlayıp haftada bir onayla temizleyebilir; alt ajan ya da zamanlanmış görev asla silmez.
- **Kural #48 artık ders ve proje raporlarını da kapsar.**
- **Yeni kural #49:** rapor ya da belge üreten yardımcı araçlar (Markdown'dan Word ya da PDF'e derleyiciler,
  dönüştürücüler, kapak ve numara basıcılar) ve testleri projenin git deposunun dışında kalır: `.gitignore`'a girer,
  README ve gönderilerde anılmaz.

- **Komut kapısı, kayda "hayır" denmiş bir sohbetin kaydı yeniden açmasından önce sorar.** Kullanıcı kayıt sorusuna
  (#43) "hayır" deyince sohbet kayıtsız kalır ve vault'a yalnızca okuyan komutlar girer. Şimdiye kadar
  `session_mode.py set <sohbet> recorded` komutu geçiyordu; böyle bir sohbet kaydı kendi kendine açabiliyordu. Kapı
  artık kullanıcıya soruyor ve çıkan pencere, onayın yalnızca kullanıcı sohbette kaydı açmayı istediyse verilmesini
  söylüyor. Henüz cevap vermemiş sohbet ve zamanlanmış görev kaydı yine cevapla açar.
- **Kural #22'nin bir istisnası var ve geçici dosyaların nereye gideceğini söylüyor.** Bir test, aynı çalıştırmada
  kendi açtığı `_system/output/test_*` deneme klasörünü (Türkçe kurulumda `_sistem/cikti/test_*`; git dışı, yalnızca
  testin az önce yazdığı dosyalar) sormadan silebilir; yoksa eski veri sonraki çalıştırmaya sızar ve test yanlışlıkla
  geçebilir. İstisna başka hiçbir klasörü ve test olmayan kodu kapsamaz. Geçici dosya projeye ya da vault'a değil
  scratchpad'e yazılır; Claude'un kendi açtığı geçici dosya da izinsiz silinmez; aynı adlı klasör varsa "temiz başlamak
  için" silinmez, yeni bir ad seçilir. `gorev-yazma` bunu kısıt satırında taşır.
- **Kural #13:** PowerShell betiği `-ExecutionPolicy Bypass` bayrağıyla çalıştırılmaz.
- **Kurucu: Windows'ta isteğe bağlı kurallar.** `setup/installer_lib.py` içinde isteğe bağlı kurallar başlığı, satır
  sonunda satır başı karakteri (`\r`) olduğunda eşleşmiyordu. Windows'ta `core.autocrlf=true` ile klonlanan depoda
  isteğe bağlı kurallar (9 ve 17) bulunamıyor ve geçersiz sayılıyordu; Türkçe kurulum da bozuluyordu. Başlık artık CRLF
  satır sonlarıyla da bulunuyor; bir test hem İngilizce hem Türkçe kurallar dosyasını sınıyor.
- **`haber` ajanı her alan adını izinli listeyle denetler.** Her WebFetch ya da başka web aracı çağrısından önce ajan
  hedef adresin alan adını görev metnindeki izinli listeyle birebir karşılaştırır. Alt alan adı (örneğin
  `www.edpb.europa.eu`) listede ayrıca yazılı değilse izinli değildir. Eşleşme yoksa ajan çağrıyı yapmaz, alan adını
  raporda önerilen ek alan adı olarak yazar.
- **Beceri ekleri** (`hata-ayiklama`, `test-yazma`, `beceri-yazma`, `baglam-yonetimi`, `uzman-mimari`):
  - `hata-ayiklama` kırmızı komut kapısıyla başlar: kullanıcının gördüğü belirtiyi her seferinde aynı veren, hızlı biten
    tek bir komut; o komut kırmızı olmadan kod okunmaz ve kuram kurulmaz, aynı komut yeşile dönünce düzeltme biter.
    Ayrıca tek hipotez yerine olasılığa göre sıralanmış, çürütülebilir 3 ila 5 hipotez istenir ve bunlar teker teker
    sınanır.
  - `test-yazma` kaçınılacak üç kalıp sayar: totolojik test (beklenen değer sınanan kodla aynı yoldan hesaplanır),
    yatay dilim (önce bütün testler, sonra bütün kod) ve gerçekleştirmeye bağlı test.
  - `beceri-yazma` boş cümle sınaması ekler: her cümle için, o olmadan model farklı davranır mı? Davranmazsa silinir.
  - `baglam-yonetimi` devir notuna "Yüklenecek beceriler" bölümü ekler.
  - `uzman-mimari` modüller için silme sınaması ekler: karmaşıklık modülle birlikte kayboluyorsa modül yalnızca çağrıyı
    iletiyordur; çağıranlara yayılıyorsa modül kalır.

  `NOTICE.md` burada kullanılan mattpocock/skills fikirlerini (`writing-for-agents`, `handoff`) artık anıyor.
- **`stil` Windows'ta, başka biçimlerle ve Whisper olmadan.** Başsız tarayıcı Bash'ten başlatılınca çıktı vermeden
  kapanırsa ("Failed to launch the browser process", kod 0) render komutu PowerShell'den çalıştırılır. Stil bölümleri
  her biçim için (yatay, dikey, kare) ayrı bir yerleşim yazılmasını ister: ilk denemede yalnızca referansın biçimine
  göre yazılan bir istem, dikey videonun alt %40'ını boş bıraktı. Whisper kurulu değilse beceri yine durup sorar;
  kullanıcı onaylarsa kayıttaki duraklardan (ffmpeg `silencedetect`) cümle düzeyinde zamanlama alır ve ölçülen sınırları
  raporda tablo olarak verir.
- **Yeni beceri: yayın** (`yayin`, İngilizce kurulumda `release`): bir yazılım projesinin yeni sürümünü yayımlamanın
  adımları. Sürüm numarası tek yerde durur, sürüm notunda yer tutucu olmaz; etiket adı, sürüm dosyası ve not aynı
  sürümü söylemelidir. Etiketten önce son CI çalışması yeşil olmalı (CI yerel çalıştırmadan daha kapsamlıdır) ve
  doğrulama ile paket duman testi temiz bir klonda çalışır. Push, etiket ve yayın yalnızca kullanıcının açık sözüyle
  yapılır (kural #46); bir onay sonraki sürüme geçmez. Yayından sonra iş akışı çalışması, GitHub sürümünün taslak durumu
  ile dosyaları ve paket dizinindeki sürüm denetlenir. Adımlar kendi yayınlarımızdan çıktı, dış kaynaktan alınmadı.
- **Arama ölçümü kaçan soruyu numarasıyla yazar.** `search_eval.py` her kaçırmanın yanına soru metnini basıyordu. Soruyu
  alıntılayan bir rapor haftalık özete kopyalanıyor ve sonraki ölçümde bu kopya doğru notun önüne geçiyordu. Satır artık
  `Q07 → expected …` biçiminde; metin basılmaz.
- **`pano`:** İngilizce arayüzde, bekleyen kaç iş olduğunu söyleyen başlık "1 item is" yerine ham çoğul kalıbını
  (`{n|item is|items are}`) gösteriyordu; artık çözülüyor. Ayrıca değişen bir veri seti yüklenemediyse
  `dashboard_check.py save` hiç çalıştırılmaz; sohbet sonu hatırlatması o veri seti yüklenene kadar durur.

## v1.2.2 — Güvenlik güncellemesi: beceri dosyalarındaki hook'lar

**Güncellemeniz önerilir.** Bir beceri (`SKILL.md`) ya da ajan tanımı, ön bilgisinde (frontmatter) `hooks:` alanı
taşıyabilir. Böyle bir hook, beceri ya da ajan etkinken her araç çağrısında `settings.json`'a uğramadan komut
çalıştırır; kapılar da sağlık raporu da bunu görmüyordu.

- **Yazma kapısı sorar:** bir yazma, beceri ya da ajan tanımının ön bilgisine `hooks:` koyuyorsa. Kapsam: her
  `SKILL.md`; vault'un `_sistem/beceriler/` ya da `_sistem/ajanlar/` klasörlerinin, her asistanın evindeki (`~/.claude`,
  `~/.codex`, `~/.gemini`, `~/.agents`) `skills/` ya da `agents/` klasörünün ve bir projenin `.claude/skills/` ya da
  `.claude/agents/` klasörünün altındaki her `.md`. Düzenlemede yeni metindeki girintisiz bir `hooks:` satırı yeter.
  Gövdedeki `hooks:` (ör. kod bloğundaki girintili bir örnek) sorulmaz.
- **Mod 4 ve 5, her yerde son sürüm:** yalnızca kullanıcı "Mod 4" ya da "Mod 5" deyince açılan iki yeni mod. Kurul Mod 3 kurulu; fark ana sohbetin modelidir: Fable'ın (4) ya da Mythos'un (5) en son sürümü, kullanıcının onayıyla geçilir (erişim yoksa Opus'ta kalınır ve söylenir; Mythos alt ajan olamaz). Modeller artık sürümsüz takma adla verilir (`opus`, `sonnet`, `haiku`, `fable`); kullanıcı sabitlemediyse yeni sürüm kendiliğinden kullanılır. Kural #28, `orkestrasyon`, `gorev-yazma`, global talimatlar ve şema tabloları güncellendi.
- **`health.py` var olanları gösterir:** yeni *Hooks in skill and agent definitions* denetimi vault'un ve her asistanın
  evindeki beceri ve ajan tanımlarını tarar. `hooks:` taşıyan tanım hatadır, dosya adı ayrıntıda görünür; okunamayan
  dosya uyarıdır.

**Nasıl güncellenir:** aşağıdaki v1.2.0 adımlarını izleyin, sonra `health.py`'yi bir kez çalıştırıp yeni denetime bakın.
Bir dosya adı görünürse o beceriyi ya da ajanı yeniden kullanmadan önce dosyayı açın; hook'ların yeri `settings.json`.

**Bu sürümde ayrıca**

- **Tasarım denetimi daha çok şey ölçüyor** (`expert-design`, `page_audit.py`): yer tutucu metin ve boş görünen başlık
  ya da düğme, 3 katına uzayınca taşan başlık, tam ekran bölüm yüksekliği (`--section-threshold`), eşit olmayan sol ve
  sağ boşluk, yüklenmemiş ya da boyutsuz görsel, sınırı aşan WebGL bağlamı (`--webgl-limit`, varsayılan 4) ve
  `prefers-reduced-motion: reduce` altındaki ek ölçümde durmayan animasyon ve rAF döngüsü. Sayfa ağırlığı Resource
  Timing'den okunur; ölçülemeyen `UNMEASURABLE` diye yazılır.
- **Yapay zekâ izi listesi yerine ne yapılacağını söylüyor** (`expert-design`, Türkçe kurulumda `uzman-tasarim`):
  `references/yapay-zeka-izi.md`'deki her işaret artık düzeltmesini taşır; yeni **D** işaretleri yüzey, simge, metin,
  grafik, açılış bölümü, hareket ve temizlenmiş ekranın düştüğü şablonu kapsar. Akış, var olan ekranın ne kadar
  değişeceğine önce karar verir; yön bir karakter ve tek imza ayrıntısı adlandırır, gerçek markayı korur; arayüz metnine
  beş kural daha; `references/gorsel-zanaat.md`'ye grafik ve sayı kartı bölümü. unslop'tan uyarlandı (Damir
  Sokolovsky, CC BY 4.0); metin yeniden yazıldı, kodu, sayısal değerleri ve mutlak yasakları alınmadı. Atıf
  `NOTICE.md`'de.
- **Kurmadan beceri dizininde arama** (`external-source-review`, yeni 0. adım): önce kendi becerilerine bak, yalnızca
  izinle ve tarayıcıdan ara, dizinin kurulum aracını çalıştırma; kurulum sayısı ve yıldız okuma sırasını belirler,
  güvenliği değil. Karardan önce adayın `SKILL.md` dosyası okunur.
- **Yeni beceri: marka içeriği ve reklam** (`expert-brand-content`, Türkçe kurulumda `uzman-marka-icerigi`): gönderi
  ve karusel, ürün çekim briefi, UGC senaryosu, reklam açısı ve test planı, reklam raporu okuma. Önce girdi envanteri
  ve iddia defteri gelir; hiçbir şey uydurulmaz, hiçbir şey yayınlanmaz. `scripts/ad_metrics.py` bir CSV'den harcama,
  dönüşüm, gelir, CPA ve ROAS hesaplar, biçim tahmin etmez: para birimi ve atıf sütunu ya adıyla verilir ya da yok
  diye beyan edilir; karışık para birimi ve bozuk hücre reddedilir, birebir aynı satırlar da `--count-duplicates`
  verilmedikçe. `uzman-icerik` marka metni için artık bu beceriyi gösterir.
- **Yeni beceri: oyun geliştirme** (`expert-game`, Türkçe kurulumda `uzman-oyun`): motoru proje dosyalarından bulur
  (Godot, Unity, Unreal, Phaser, PixiJS, three.js, Bevy, pygame, LÖVE, Defold, Ebitengine, Roblox), sonra yalnızca
  gereken disiplin (oyun hissi, kamera, seviye tasarımı, yapay zekâ, prosedürel üretim, kayıt, diyalog, girdi,
  arayüz, ses, gölgelendirici, fizik, performans), tür ve iş akışı (game jam, prototip, Steam, itch.io, oyun belgesi)
  dosyalarını okur. Doğrulama merdiveni çalıştırılanı yalnızca denetlenenden ve doğrulanmayandan ayırır; eğlence, his
  ve ses kullanıcının kararıdır. Fikirler ve eşikler kendi cümlelerimizle uyarlandı; metin ya da kod alınmadı. Atıf
  `NOTICE.md`'de.
- **Kural #48: kullanıcının adıyla yayımlanan metin yazar ve dil kurumundan geçer.** Yorum yanıtı, gönderi ya da README
  ana sohbetin tek başına yazdığı metin olmaz: doğrulanmış iddialar listelenir, `yazar` ajanı `uzman-icerik` ile
  yazar, `dil-kurumu` ajanı yazımı ve yapay zekâ izini denetler, son metindeki her iddia kaynağıyla yeniden
  karşılaştırılır. Claude metni yayımlamaz. İngilizce ve Türkçe eklendi.
- **Temiz kod: en küçük tam değişiklik ve güncel API yöntemi** (`temiz-kod`): yazmadan önce değişikliğin uzanması
  gereken her yer listelenir, sonra tam çalışan ilk basamak seçilir (gerekli mi, kod tabanında var mı, standart
  kütüphane, kurulu bağımlılık, tek satır, en az kod); değişikliğin kırdığı çağıran, test ve test verisi de bitirilir,
  doğrulama ve hata yönetimi asla kısılmaz. Kütüphane çağrısı hafızadan yazılmaz: sürüm projeden okunur, ilk kaynak
  kurulu paketin kendisidir. Basamak fikri DietrichGebert/ponytail becerisinden (MIT); yöntem uyarlandı, kod alınmadı.
- **Video stilleri ve YouTube kurguları** (`stil`, `uzman-youtube`): tam çıktıdan önce kilit anların tek kareleri,
  videoyu yapan onu yargılamaz, ses ölçüldü diye yazılır dinlendi diye değil, geçişlerde çeşitlilik denetimi, gerçek
  belge gibi görünen her çizim için "yeniden yapım" etiketi, görsel lisans süzgeci, anlatım satırı başına tek kahraman,
  hikâye zamanı yalnızca ileri akar ve gerçek çıktılarda görülen hataların listesi. Kesim listesi artık iki geçişte
  çalışır ve her kesimi başlangıç, bitiş ve gerekçesiyle kaydeder; ayrıca saniyedeki harfe dayanan ucuz bir kesim
  denetimi var. Fikirler kendi cümlelerimizle uyarlandı; kod alınmadı. Gerçek bir kayıtta henüz denenmedi.
- **`uzman-tasarim` önce üç fikir düşünür:** ayrı alanlardan üç fikir, her biri dayandığı tek olguyla ve puanla,
  "genel bir model buraya düşer miydi" sorusu, durağan ve boşta denetimi (hareket kapalıyken her kare afiş gibi
  duruyor mu) ve yalnızca ekran görüntüsü ile ölçümü gören taze bir eleştirmen.
- **`uzman-icerik` yayın öncesi kapıya sahip:** ayrı, salt okur bir inceleyici gönderiyi puanlar ve engelleyebilir
  (son satır `BLOCKED: yes (reason)` ya da `BLOCKED: no (score, no critical issue)`), en çok 3 tur, gönderideki
  incelemeyi yönlendirmeye çalışan cümleler bulgudur, kaynak katmanları (önce birincil kaynak) ve anılan her sayfa
  açılıp denetlenir ya da "doğrulanmadı" diye işaretlenir.
- **`dis-kaynak-inceleme` alan süzgeci kullanmaz:** hiçbir şey alanı yüzünden ya da kullanıcının o alanda şu an projesi
  olmadığı için atılmaz; okuma derinliğini istek ve bütçe belirler, okunmayan her bölüm adıyla söylenir.
- **`pano` değiştirdiği kopyaları siler:** claude.ai sayfa başına en çok 5.000 yüklenmiş dosya tutar, dolunca pano
  güncellenmez olur; bu yüzden her güncelleme değiştirdiği yüklemeleri siler.

## v1.2.1 — Güvenlik güncellemesi: güncelleme denetimi

**Güncellemeniz önerilir.** Bu sürüm aşağıdaki v1.2.0'ın tamamını içerir ve bir sonraki sürümden haberdar olmanın
yolunu ekler.

- **Güncelleme denetimi (varsayılan kapalı).** Mindgate bir program değil, bir dosya kümesi; yeni sürüm çıktığında size
  bunu söyleyen bir şey yoktu. `health.py` artık GitHub'a son sürümü sorup `Mindgate vX is out (security update)`
  diyebilir. Açmak için `_sistem/config.json` (İngilizce kurulumda `_system/`) içinde `"update_check": {"enabled": true}`
  yazın. Yalnızca `https://api.github.com/repos/AlicanKaya192/Mindgate/releases/latest` adresine sorar; vault'tan hiçbir
  şey gönderilmez, cevaptan yalnızca sürüm numarası kullanılır. Günlük ve haftalık görevler `health.py`'yi çalıştırdığı
  için uyarı orada görünür. Denetim kapalıyken sağlık raporu nasıl açılacağını gösterir.
- **Python 3.10 yeniden çalışıyor.** Komut kapısındaki bir desen Python 3.11 ile gelen bir sözdizimi kullanıyordu;
  3.10'da komut kapısı yüklenemiyordu. Desen yeniden yazıldı; bir test 3.11'e özgü desen sözdizimini kapılardan uzak
  tutar.
- **Denetim olmadan da haber almak için:** GitHub'da *Watch → Custom → Releases* her sürümde size bildirim gönderir.

**Nasıl güncellenir:** aşağıdaki v1.2.0 adımlarını izleyin. Kurucu `config.json` dosyasının üzerine yazmaz; güncelleme
denetimini kullanmak için sürümdeki `vault/_system/config.json` içinden `update_check` bölümünü kendi dosyanıza ekleyin
(düzenlemek sorulur; bu bilerek böyle).

## v1.2.0 — Güvenlik güncellemesi

**Güncellemeniz önerilir.** Bu sürüm komut, yazma ve site kapılarını sıkılaştırır. Aynı sınama girdilerinde komut
kapısının sessiz kaldığı kabuk komutu 72'de 68'den 72'de 7'ye indi; en yavaş kapı kararı 123 sn'den 1 sn'nin altına
indi.

### Ne değişti

**Tek savunma kümesi.** `common.DEFENSE_SET` kapıların dayandığı dosyaları sayar: Claude Code, Codex CLI, Gemini CLI
ve Antigravity'nin hook ve izin ayarları, vault'un `.claude/settings*.json` dosyaları, her `.claude/launch.json`,
global ve kurulu talimatlar, öbür asistanların talimat dosyaları, zamanlanmış görevler, `_system/` içindeki vault
betikleri ve `config.json`, ajan tanımları (vault ve her asistan), git kancaları, kara liste, kurallar, talimatların
asıl kopyası ve vault şeması. Yazma kapısı da komut kapısı da buradan okur.

**Komut kapısı**
- Savunma dosyasına kabukla yazma sorulur (yönlendirme, `sed -i`, `tee`, `Set-Content`, kopyalama ve taşıma hedefi,
  dosyayı yazmak için açan Python kodu, vault'un kendi `_system/` betiği olmayan bir Python betiğine argüman olarak
  verilen savunma yolu). Okumak, vault betiği çalıştırmak, `git add` ve `git commit` sessiz kalır.
- Kabuktan ağa çıkış sorulur, gerekçede adres görünür: `curl`, `wget`, `Invoke-WebRequest`, `Invoke-RestMethod`,
  `Start-BitsTransfer`, `certutil -urlcache`; `nc`, `telnet`, `ssh`, `sftp`, `ftp`; uzak yollu `scp` ve `rsync`;
  .NET ağ sınıfları; node, deno ya da bun'a verilen ağ kodu; Python ağ modülleri ve indirme aracı geçen
  `os.system`/`subprocess` çağrıları; tarayıcıda adres açma; `git clone`, `git remote add/set-url`, adresli
  `git pull/push/fetch`; `gh api`.
- İndirileni yorumlayıcıya bağlamak reddedilir; borunun arasına başka komut girse de, yorumlayıcı stdin'den okusa da
  (`| py -`), süreç ikamesiyle (`bash <(curl …)`) ve çözülen base64'le de.
- Gizlenmiş komut adları açılır: ada serpiştirilmiş tırnak ya da ters bölü (`"r""m"`, `c''url`, `r\m`), öndeki
  atamalar ve önekler (`HUSKY=0`, `command`, `env`, `sudo -E`, `nohup`). `$(…)` ya da ters tırnakla hesaplanan ad
  sorulur. `eval "…"` ve `Start-Process … -ArgumentList '…'` içindeki komutlar da öbürleri gibi denetlenir.
- 20.000 karakteri geçen komut, hiçbir desen çalışmadan sorulur; kayıtsız sohbette reddedilir. Dakikalarca geri izleyen
  desenler yeniden yazıldı.
- Commit kancasını atlama (`--no-verify`, `-n`, `core.hooksPath`) sorulur.
- Daha fazla silme sorulur: `Clear-Content`, `: > dosya`, `truncate`, `$_.Delete()`, `git checkout -- <yol>`,
  `git restore <yol>`, `git worktree remove`, `robocopy /purge`, `rsync --delete`, `tar --remove-files`, `eval`,
  hedefi önde yazılmış `Remove-Item <hedef> -Recurse`, Python `os.replace`/`shutil.move`.
- Süreç öldürmenin başka yolları reddedilir: `kill $(pgrep …)`, `… | xargs kill`, `spps -Name`, `.Kill()`, WMI ve CIM.
- Sır gösteren komutlar sorulur: `gh auth token`, `git credential`, `cmdkey`, bütün ortamı basma, adı sır gibi olan
  değişkeni basma, jokerle eşleşen sır dosyası.
- Kalıcılık ve yürütme politikası sorulur: `reg add`, Run anahtarı, `Set-ExecutionPolicy`, `-ExecutionPolicy Bypass`,
  `setx`, `git push +ref`.
- Paket kurulumu sorulur (`pip`, `pipx`, `uv`, `npm`, `pnpm`, `yarn`, `bun`, `winget`, `choco`, `scoop`).
- Yama uygulama (`git apply`, `git am`) ve vault dosyasını geçici klasöre taşıma sorulur.
- Terminal aracı (`mcp__terminal__run_in_terminal`) Bash ve PowerShell gibi denetlenir.
- Kapı yardımcı modüllerini yükleyemezse çökmek yerine sorar (öbür asistanlarda reddeder).

**Yazma kapısı**
- Savunma dosyasını değiştirmek sorulur (asistan soramıyorsa reddedilir); gerekçe hangi savunma olduğunu söyler.
- `_system/` altına standart kütüphane modülü adıyla dosya (`json.py`, `re.pyc`, `json/` klasörü) yazılması reddedilir.
- Kapı yardımcı modüllerini yükleyemezse sorar (öbür asistanlarda reddeder).

**Site kapısı**
- `WebSearch` bir sayfa gibi sorulur; gerekçede sorgu görünür.
- Kesin saldırı izi bilinen bir siteyi ya da çok kullanıcılı barındırmayı (`github.io`, `pages.dev`, `medium.com` …)
  artık kara listeye kendiliğinden yazmaz: tek bir sayfa bütün siteyi kalıcı engellemesin; karar kullanıcının.
- Yardımcı modül yüklenemezse kara liste reddi dışındaki her karar sorulur, kara listeye hiçbir şey yazılmaz.

**Bütün kapılar** kendi klasörlerini içe aktarma yolunun sonuna koyar; `_system/` içindeki bir dosya standart
kütüphaneyi gölgeleyemez. `hook_io.py` yalnızca standart kütüphaneye dayanır; başka bir yardımcı bozuk olsa da cevap
verebilir.

**Sağlık denetimi** (`health.py`): güvenlik hook'ları ve eşleştiricileri (komut kapısı için terminal aracı, site
kapısı için `WebSearch`), ayar dosyalarındaki geniş izin kalıpları, standart kütüphane adlı betik, kapı betiklerinde
commit edilmemiş değişiklik, commit kancasının bütünlüğü (`core.hooksPath`, sır taraması).

**Kurucu**: Claude Code hook şablonu komut kapısının eşleştiricisine `mcp__terminal__run_in_terminal`, site
kapısınınkine `WebSearch` ekler.

**Kurallar**: #28 ajanın kullanıcıya nasıl anılacağını söyler: rolü, modeli ve eforuyla, örneğin
"Yazılımcı Agent (Opus 5.5, Yüksek) yaptı".

### Fark edecekleriniz

`pip install`, `npm install`, `curl` ve `git clone` artık sorulur. `_system/config.json`, bir kapı betiği, bir ajan
tanımı ya da kurallar dosyasını düzenlemek sorulur. Web araması sorulur.

### Nasıl güncellenir

Kurucu var olan dosyaların üzerine yazmaz; var olan kurulum elle güncellenir:

1. Son sürümü alın (Mindgate klasörünüzde `git pull` ya da sürümü indirin).
2. Claude Code'u kapatın. Sürümdeki bütün `vault/_system/*.py` dosyalarını vault'unuzun `_system/` klasörüne
   (Türkçe kurulumda `_sistem/`; betik adları iki dilde de aynı) kopyalayın. Oturum içinde yazma kapısı her dosya
   için sorar; bu bilerek böyle.
3. `~/.claude/settings.json` içinde var olan Mindgate hook'larına iki araç adını ekleyin: komut kapısının
   eşleştiricisi `Bash|PowerShell|mcp__terminal__run_in_terminal` olur, site kapısının PreToolUse eşleştiricisi
   `WebFetch|WebSearch|` ile başlar. Kaldırıp yeniden kurmak da aynısını yapar.
4. İsteğe bağlı: #28'in yeni metnini `locales/tr/vault/rules/general-rules.md` dosyasından alın (İngilizce:
   `vault/rules/general-rules.md`).
5. Vault'ta `py -3 -I _sistem/health.py` (İngilizce kurulumda `_system/health.py`) çalıştırın: "Security hooks and
   their matchers" satırı ok demeli.

### Bilinen sınırlar

- Dosyayı dolaylı yazan bir betik (yol betiğin içinde, `py arac.py`) komut kapısından geçer; `health.py` kapı
  betiklerindeki commit edilmemiş değişikliği sonradan gösterir.
- Değişkende tutulan ya da dizgi birleştirerek kurulan yol veya komut adı çözülmez.
- Okuma araçları hiçbir kapıdan geçmez. Web araması yalnızca Claude Code'da denetlenir.

## v1.1.0

`v1.1.0` etiketine bakın.

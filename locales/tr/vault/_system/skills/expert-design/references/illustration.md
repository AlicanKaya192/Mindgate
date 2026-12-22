# İllüstrasyon (SVG sahne kartı)

Bir sayfa, boş ekran, hata ekranı ya da sunum için elle yazılan SVG illüstrasyon. Görüntü üretim servisi gerekmez; ajan SVG'yi kendisi yazar.

## Stil tarifi (her stil için bir kez yazılır)
- **Tek cümle görünüm:** "kalın dış çizgi, düz dolgu, sağ alta düşen blok gölge" gibi.
- **Palet:** ölçülmüş 4–7 renk, rolleriyle (zemin, ana figür, vurgu, çizgi). Palet dışı renk kullanılmaz.
- **Çizgi ve dolgu:** çizgi kalınlıkları (dış ve iç ayrı), uç ve birleşim biçimi, dolgu türü (düz, tarama, doku).
- **Oranlar:** figürün kart içindeki payı, baş-gövde oranı, kenar boşluğu.
- **Süs ve kompozisyon:** kaç süs öğesi, nereye; ana figür tek odak.
- **Hata listesi:** bu stilde en sık görülen 5–8 bozukluk.
- **Doğrulama listesi:** bitirmeden bakılacaklar (aşağıda).

## SVG sözleşmesi
- Sabit tuval (ör. 480×360 `viewBox`); her `id` kart adıyla öneklenir, aynı sayfadaki iki kart çakışmaz.
- `<script>`, dış `<image>`, dış yazı tipi ve satır içi olay özniteliği yok; renk yalnızca paletten.
- Erişilebilirlik: `role="img"` ve `<title>`; süs ise `aria-hidden="true"`.

## El ve figür kontrolü
- El için sağ-sol ve avuç-sırt kararı önce yazılır; başparmak yönü buna göre seçilir. Parmaklar ayrı renklerle geçici olarak boyanıp sayılır, sonra asıl renge dönülür.
- Çizgiler birbirine teğet geçmez: ya açıkça kesişir ya da arada boşluk kalır. Figür kart kenarına teğet durmaz.

## Eleştiri döngüsü
- Kart bir örnekle yan yana çizilip görüntüye bakılır; ayrıntı yakınlaştırılarak (ör. 8 kat) incelenir.
- 4–5 ölçüt, her biri 0–2 (ör. stile uyum, okunurluk, el ve oran, kompozisyon, temizlik). Hedef eşik baştan yazılır; eşiğe ulaşılmadıysa en düşük ölçütten düzeltilir. Puan yuvarlanmaz.
- Mümkünse iki ayrı değerlendirme alınır, düşük olan geçerlidir (`degerlendirme-yontemi`).

## Ne zaman kullanılmaz
- Gerçek fotoğraf ya da ürün görüntüsü gerekiyorsa; marka kimliği başka bir illüstrasyon dili istiyorsa (`uzman-marka-icerigi`).

Fikir kaynağı: MengTo/Skills (MIT, Meng To) `illustration-*` becerileri ve ortak zanaat notu; 22 Aralık 2026'da okundu (iki stil tam, kalanların başı), yöntem kendi cümlelerimizle yazıldı, örnek SVG, kit ve betik alınmadı. Kaynağın "kör jüride ticari paketlere yakın puan" beyanı doğrulanmadı.

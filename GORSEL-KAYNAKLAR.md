# Gümüşhacıköy Hafızası · Görsel Kaynak Araştırması

21 Aralık 2026 · Wikimedia Commons sonuçları API üzerinden doğrulanmıştır. Sarışaban tarafı için bkz. `sarisaban/GORSEL-KAYNAKLAR.md`.

## Amaç ve yöntem

Yol haritasındaki hedeflere (yapı kayıtları, arşiv, yerleşim profilleri) künyeli görsel bulmak. Wikimedia Commons verileri 21 Aralık 2026 tarihinde API ile tarandı:

- `action=query&list=categorymembers&cmtitle=Category:Gümüşhacıköy`
- `action=query&list=search&srsearch=Gümüşhacıköy` (dosya alan adı)
- `action=query&prop=imageinfo&iiprop=extmetadata` (lisans teyidi)

Aşağıdaki tabloda **doğrulandı** yazan lisanslar dosya sayfalarından okundu.

## Deponun şu anki görsel durumu

- Görselli arşiv kayıtları: `content/arsiv/gumushacikoy-2016/` (GHK-F-0001, CC BY-SA 4.0, Emreozgul68), `content/arsiv/saat-kulesi-2017/` (GHK-F-0002, CC BY-SA 4.0, Mushat29), `content/arsiv/hasan-duman-myo-2017/` (GHK-F-0003, CC BY-SA 4.0, 23necmettin).
- `static/` altında görsel yok; `resources/_gen/` yalnızca derleme çıktısı.
- Şablon hattı: arşiv kaydı sayfa bundle'ı + `image` alanı → `layouts/partials/archive-image.html` → WebP `q82`.
- **Not:** `layouts/single.html` görseli yalnızca `arsiv` bölümünde basar (`archive-detail` partial'ı). `miras` ve `yerlesimler` sayfalarına görsel eklemek için ya bu sayfaları arşiv kaydına bağlanır ya da tek şablonuna küçük bir görsel bloğu eklenir.

## Commons'ta doğrulanmış dosyalar

| Dosya | Lisans | Üretici | Önerilen kullanım |
| --- | --- | --- | --- |
| [Gümüşhacıköy Saat Kulesi (2017)](https://commons.wikimedia.org/wiki/File:G%C3%BCm%C3%BC%C5%9Fhac%C4%B1k%C3%B6y_Saat_Kulesi_2017-03-26_08.43.51_1793979737.jpg) | CC BY-SA 4.0 | Mushat29 · Wiki Loves Monuments Türkiye yüklemesi | Yayınlandı: GHK-F-0002 (`arsiv/saat-kulesi-2017`), `miras/bedesten-ve-saat-kulesi` sayfasına bağlı |
| [Gümüşhacıköy Hasan Duman MYO](https://commons.wikimedia.org/wiki/File:G%C3%BCm%C3%BC%C5%9Fhac%C4%B1k%C3%B6y_Hasan_Duman_MYO.jpg) | CC BY-SA 4.0 | 23necmettin | Yayınlandı: GHK-F-0003 (`arsiv/hasan-duman-myo-2017`) — ilçe merkezi güncel görünüm |
| [İlçe konum haritası](https://commons.wikimedia.org/wiki/File:Amasya_location_G%C3%BCm%C3%BC%C5%9Fhac%C4%B1k%C3%B6y.png) | CC BY-SA 4.0 | Batuhan duz | Yerleşim sayfalarında konum şeması |
| [Amasya ilçe haritası](https://commons.wikimedia.org/wiki/File:Amasya_districts.png) | Kamu malı (PD) | Rarelibra | Ana sayfa / ilçe tanıtımında il ölçeğinde harita |

Kapsam uyarısı: Commons `Category:Gümüşhacıköy` şu anda yalnızca 3 dosya içeriyor; "Haliliye Medresesi" araması dosya alanında **0 sonuç** veriyor. Yani Commons tek başına arşivi beslemez — yerel katkı kanalı birincil kaynak olmayı sürdürür.

## Elle incelenecek kaynak kuyruğu

Doğrulanmadı; sırayla bakılması önerilir:

1. **Wiki Loves Monuments Türkiye arşivi** — Saat Kulesi fotoğrafı bu akımdan geldi. Gümüşhacıköy anıt listesindeki diğer yapılar (Bedesten, Köprülü Mehmet Paşa Camii, Haliliye Medresesi, Maden Camii) için gezgin fotoğrafları olabilir; Commons'ta koordinat/liste bazlı arama gerekir.
2. **Commons'taki gazete taramaları** — `Milliyet 1930-02-26` ve `Ulus 1935` PDF'lerinde Gümüşhacıköy haber kayıtları geçiyor. İlgili sayfa taraması arşiv kaydı yapılabilir; telif durumu her dosyanın Commons sayfasından ayrıca değerlendirilmeli.
3. **Kültür Portalı** — `kulturportali.gov.tr` bedesten kaydında görsel var; yayıncı kurumdan yazılı izin alınmalı (yol haritasındaki izin süreci işler).
4. **Kaymakamlık ve Amasya İl Kültür ve Turizm Müdürlüğü** — resmî tanıtım görselleri; aynı izin süreci.
5. **salt research (saltonline.org)** — 19. yüzyıl Amasya/Anadolu fotoğrafları ve yayınları; lisans kayıt bazında değişiyor, bazı içerikler açık erişimli.
6. **Osmanlı Arşivi / Cumhuriyet Arşivi** — belge görüntüleri başvuruyla; sarısaban tarafındaki tasfiye talepname künyeleriyle uyumlu yöntem.
7. **Yerel koleksiyon sahipleri** — katkı çağrısı kanalı; Commons yalnızca tamamlayıcı.

## Lisans notları

- **CC BY**: atıf yeterli. **CC BY-SA**: türetilmiş kopya (WebP yeniden boyutlandırma dahil) aynı lisansla paylaşılmalı; statik sitede mevcut künye/figcaption deseni bunu karşılıyor.
- Yeni her fotoğraf README'deki deseni izler: sayfa bundle'ı + `arsivNo`, `license`, `licenseURL`, `sources` alanları; orijinal ve izin belgesi depo dışında tutulur.

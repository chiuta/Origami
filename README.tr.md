# ORIGAMI — Kâğıt Katlama Sanatı

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.1.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı (2.0.1). Katlama diyagramları şematiktir; ileri düzey modeller için yayımlanmış bir diyagramla karşılaştırın.

**Çevrimdışı:** evet, tam. Dış istek yok; kılavuz, animasyonlar ve alıştırma bölümü ağ olmadan çalışır.

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Tek bir HTML dosyasında çevrimdışı origami kılavuzu: katlama sembolleri, teknikler, temel formlar ve adım adım 30 model.

**Canlı:** https://chiuta.github.io/Origami/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

ORIGAMI, Rumence etkileşimli bir kılavuzdur: kısa bir tarihçe girişi, Yoshizawa–Randlett gösteriminin sembolleri, 5 bileşik teknik, 8 temel form ve şematik SVG diyagramları ile adım adım açıklamaları olan 30 modellik bir katalog. Sunucu ve hesap gerektirmeden tek bir `index.html` dosyasından açılır.

## Özellikler

Kodda ve tarayıcıda (Chromium, Playwright) doğrulandı:
- **2.0.0'da yeni:** animasyonlu katlamalar, kendi modellerinizin adım adım kaydı (yerel olarak `origami-mine` içinde saklanır), yazdırılabilir sayfa (liste veya ızgara, bağımsız HTML indirme), zorluk yıldızları, sıralama ve çocuk modu.
- 30 modelden oluşan katalog; düzeye (başlangıç / orta / ileri) ve türe (geleneksel-popüler / hareketli / modüler) göre filtrelenebilir, aksan işaretleri olmadan aranabilir (örneğin "palarie", "Pălărie" sonucunu bulur).
- Adım görüntüleyici (SVG diyagramı + metin); Geri / İleri düğmeleri, ilerleme çubuğu ve sol/sağ oklarla gezinme; Esc kapatır.
- Pencere odağı hapseder (Tab / Shift+Tab), açıkken sayfanın geri kalanını engeller ve kapanınca odağı modelin kartına geri verir.
- "Tamamlandı olarak işaretle" (yerel olarak saklanır, aşağıya bakın).
- Yazdırma: görüntüleyiciden modelin yalnızca geçerli adımı değil, tüm adımları yazdırılır.
- Her model kaynak bilgisini gösterir (geleneksel / bilinen yazar / "doğrulanmamış").
- İlerleme: "Tamamlanan: N / 30" sayacı, Tümü / Yapılacak / Tamamlanan filtresi, "Bana bir model seç" düğmesi (geçerli filtredeki henüz tamamlanmamışlar arasından rastgele seçer), sonuç olmadığında "Filtreleri sıfırla" düğmesi.
- Görüntüleyici her model için son görülen adımı hatırlar ("N. adımdan devam edildi"); Home / End ilk / son adıma atlar; `/` tuşu odağı aramaya taşır.
- "İlerlemeyi dışa aktar" / "İlerlemeyi içe aktar": `origami-progres.json` dosyasına yedek (tamamlanan modeller ve son görülen adım); içe aktarmada yalnızca geçerli ORIGAMI dosyaları kabul edilir, bilinmeyen modeller yok sayılır ve mevcut ilerleme silinmez.
- İleri düzey modeller için görüntüleyici bir not gösterir: diyagramlar şematiktir, adım metni önceliklidir, deneme kâğıdı önerilir ve yayımlanmış bir diyagramla karşılaştırma tavsiye edilir.
- `prefers-reduced-motion` ayarına uyar; mobil uyumlu yerleşim (390 px'te test edildi, yatay kaydırma yok).

## Yeni özellikler (v1.1.0, 14 Ekim 2026)

### Aralıklı tekrarla alıştırma
Yeni "Alıştırma" bölümü (menü → Alıştırma): **katlama sembolleri, bileşik teknikler, temel formlar ve sözlük** için **ön/arka** bilgi kartları (ön = "Katlama sembolü: …", "Teknik: …", "Temel form: …", "Sözlük: …"; arka = uygulamadaki açıklama). Kendinizi "Tekrar / Zor / İyi / Kolay" ile değerlendirirsiniz (1–4 tuşları; Boşluk yanıtı gösterir); algoritma **SM-2**'dir (Woźniak, 1990), günde en fazla 20 yeni kart, istatistiklerle (vakti gelen, yeni, olgun, akılda tutma) ve destenin `.fff.json` olarak dışa aktarımıyla. fff-kit'in `srs` modülünü kullanır; kartlar dış kaynaklardan değil, uygulamanın metinlerinden oluşturulur.
- **Depolama:** ilerleme `localStorage` içinde (`fff.origami.srs.origami` ve `fff.origami.srs.__decks` anahtarları) yalnızca bu tarayıcıda tutulur; "Şeffaflık" → "Sil" bölümünden silinebilir.
- **Sınırlar:** kartlar katlama becerisini değil, *sözcük dağarcığını ve gösterimi* sınar; modeller (30 tane) kart değildir. Dosya kit olmadan kullanılırsa (`fff-kit/build.mjs remove` sonrasında), bölüm bir ileti gösterir ve kılavuzun geri kalanı normal çalışır.

### Şeffaflık ve yedekleme (fff-kit)

Gösterilen sürüme (`v 1.1.0 · 2026-10-14`) tıklamak (veya Enter) "Şeffaflık" penceresini açar: bildirilen ağ sunucuları (0 dış istek), boyutlarıyla yerel depolama anahtarları, kullanılan API'ler, dosyanın boyutu ve SHA-256 değeri (indirilmiş bir dosya için denetleyiciyle) ve uygulama verilerinin bir `.fff.json` dosyasına **yedeği** (isteğe bağlı olarak parolayla şifreli, AES-GCM 256 / PBKDF2; parola geri alınamaz), onaylı içe aktarma ve uygulama verilerinin silinmesi. Kit (`fff-kit`, modüller: core, label, bundle, srs) `index.html` içine yapıştırılmıştır, ağ isteği yapmaz ve mevcut verileri değiştirmez; onsuz uygulama aynı şekilde çalışır. Yedek ayrıca alıştırma ilerlemesini ve mevcut `origami-done` / `origami-step` anahtarlarını da içerir. Kit'in metinleri 8 dildedir (ro, en, fr, it, es, pt, hu, de); **fr/it/es/pt/hu/de çevirileri otomatiktir ve anadili konuşanlarca doğrulanmamıştır**. Uygulamanın kendi arayüzü Rumence kalır.

## Animasyonlu diyagramlar ve zorluk filtreleri (kodda denetlendi)

- **Animasyonlu diyagramlar:** 2.0.0'dan beri 30 modelin her biri animasyonlu bir katlamaya sahiptir: "▶ Katlamayı canlandır" düğmesi bir adımın şekli ile sonrakinin şekli arasında ara değerleme yapar, "Sonraki adıma geçişi canlandır" ise "İleri" düğmesinde bunu otomatik yapar. 30 modeldeki 187 adım geçişinin tümünün başlangıç ve bitiş şekli vardır, dolayısıyla hepsi canlandırılabilir. `prefers-reduced-motion` ayarına uyar (bu ayarla adım yalnızca değişir). Animasyon, ana hattın şematik bir ara değerlemesidir; kâğıdın fiziksel simülasyonu değildir.
- **Zorluk filtreleri:** Başlangıç / Orta / İleri çipleri (15 / 11 / 4 model); tür filtresi, arama ve Tümü / Yapılacak / Tamamlanan ile birleştirilebilir; zorluğa veya süreye göre sıralama; zorluk kartlarda işaretlidir.
- Bu iki madde için hiçbir şey eklenmesi gerekmez; bu sürüm yalnızca belgelendirir.

## Kullanım kılavuzu

1. Sayfayı açın ve üst menüden bir bölüm seçin (mobilde ☰ düğmesi).
2. İlk modelden önce "Katlama sembolleri" ve "Bileşik teknikler" bölümlerini okuyun.
3. "Temel formlar" bölümünde her adım şeridini yatay kaydırın (fare, parmak veya odak verdikten sonra klavye ile).
4. "Modeller" bölümünde ada göre arayın veya düzey ve türe göre filtreleyin.
5. Bir modele basın; diyagramı ve metni izleyin, adımlar arasında "İleri →" ile veya sağ okla ilerleyin.
6. Sonunda "Tamamlandı olarak işaretle" düğmesine basın; kart "Tamamlandı ✓" işaretini alır.
7. Kâğıt kopya için görüntüleyicide ⎙ düğmesine basın.

## Gizlilik ve ağ

- Yerel depolama (v1.1.0'da eklendi): aralıklı tekrarlı alıştırma ilerlemesini `fff.origami.srs.origami` ve `fff.origami.srs.__decks` anahtarlarında tutar.
- Yerel depolama: `localStorage` kullanılır; anahtarlar `origami-done` ("tamamlandı" işaretli modeller) ve `origami-step` (model başına son görülen adım). Tarayıcı depolamayı engellerse uygulama onsuz çalışır.
- Ağ: dış çağrı yoktur (kodda başka sunuculardan `fetch`, betik, yazı tipi veya görsel bulmadım). Sayfa ayrıca dış bağlantıları ve kaynakları yasaklayan bir Content-Security-Policy içerir (betik karma ile, betikler için `'unsafe-inline'` yok).
- Tarayıcı izinleri: hiçbirini istemez. Telemetri veya hesap içermez.

## Sınırlar ve uyarılar

- Talimatlar öğretici yeniden kurgulardır ve diyagramlar ölçekli çizimler değil, şematiktir. 30 modelin her birini kâğıt üzerinde fiziksel olarak doğrulayamadım; bazı adımlar yaklaşıktır (açılar, oranlar) ve kitaplardaki sürümlerden farklı olabilir. İleri düzey modeller için bir origami kitabıyla karşılaştırın.
- "Geleneksel / popüler", yaygın dolaşımdaki bir model demektir. Kaynak bilgisi görüntüleyicide gösterilir: yazar biliniyorsa (örneğin Sonobe modülü — Mitsunobu Sonobe; "Toshie's Jewel" — Toshie Takahama) adı verilir, kökeni doğrulanmamışsa bu açıkça belirtilir.
- Bazı modeller (yelpaze, 6 köşeli yıldız) basit bir kare olmayan kâğıt kullanır; "tek kare, kesik yok" klasik kuralına uymazlar. "Banknot halkası": gerçek parayı katlamadan önce kâğıt üzerinde alıştırma yapın ve yerel mevzuatı kontrol edin.
- Diyagramlar "dağ" için noktalı çizgiyi kullanır; kitaplarda genellikle çizgi-nokta çizgisi kullanılır.
- Tema `prefers-color-scheme` ayarını izler (otomatik koyu mod).

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirip bir tarayıcıda açın; internet gerektirmez.

## Geçmiş / Değişiklik günlüğü


### 2.0.1 — 2026-10-27

Yalnızca metin: README, animasyonlu diyagramların ve zorluk filtrelerinin tam olarak neyi kapsadığını belirtir (kodda denetlendi), Durum / Çevrimdışı satırları. Bkz. CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dokunma hedefleri ve en küçük metin boyutu.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, clickjacking koruması

### 14 Ekim 2026 (v1.1.0)
- Aralıklı tekrarlı "Alıştırma" bölümü (fff-kit `srs`); fff-kit (Şeffaflık + yedekleme). Model kataloğu ve diyagramlar değişmedi.

### 12 Ekim 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: Mobilde sayfa yüklenirken artık alıştırma paneline atlamaz (odak ve kaydırma konumu geri yüklenir); metin ≥ 12 px; diyagramlar zaten ölçeklenir (adım şeridi yatay kayar).

- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösterilir

### 11 Ekim 2026 (üçüncü kayıt)
- İlerlemenin dışa/içe aktarımı (JSON), test edildi: dışa aktarma, yerel silme, içe aktarma, geçersiz dosya.
- İleri düzey modeller için görüntüleyicide diyagramların şematik doğası hakkında not.

### 11 Ekim 2026
- Yeni: ilerleme sayacı, durum filtresi, "Bana bir model seç", son adımdan devam, Home/End, `/` kısayolu, filtre sıfırlama; betik için karmalı CSP. README: koyu modun var olduğu düzeltildi. Ekran görüntüsü güncellendi.
- Erişilebilirlik: kart başlıkları (semboller, teknikler, modeller, ipuçları) artık `h2` bölümlerinin altında `h3` (axe: 0 ihlal).
- Turna: 6. adım (taç yaprağı katı) iki diyagrama bölündü (başvuru kıvrımlarıyla kaldırma ve "taç yaprağı" sonucu), böylece modelin artık 14 adımı var; Şapka: kenar katlaması kâğıdın ön ve arka yüzünde ayrı ayrı ayrıntılandırıldı (5 adım).
- Diyagramlar şematik kalır; çok kısa modeller (örneğin Balık, 4 adım) uzatılmadı.

## Lisans

MIT — LICENSE dosyasına bakın.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## Özet

ORIGAMI, tek dosyalı, çevrimdışı, Rumence bir origami kılavuzudur: gösterim sembolleri, 5 bileşik teknik, 8 temel form ve şematik SVG diyagramlı adım adım 30 model. Ağ isteği yapmaz, telemetrisi yoktur ve localStorage içinde yalnızca bir "tamamlandı" kontrol listesi saklar. Adım görüntüleyici klavyeyle erişilebilirdir (odak hapsi, Esc, ok tuşları) ve bir modelin tüm adımlarını yazdırır. Talimatlar öğretici yeniden kurgulardır ve hepsi kâğıt üzerinde doğrulanmamıştır; model kaynak bilgisi uygulamada gösterilir, kökeni doğrulanamayan yerlerde "doğrulanmamış" yazar.

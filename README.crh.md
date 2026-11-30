# ORIGAMI — Kâğıt Katlama San'atı

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.1.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit (2.0.1). Katlama çizgileri şematiktir; ilerlemiş modeller içün neşir etilgen bir çizge ile deñeştirip baqıñız.

**Oflayn:** evet, tam. Tış soraular yoq; qılavuz, animatsiyalar ve alıştırma bölümi ağsız çalışa.

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bir tek HTML dosyasında oflayn origami qılavuzı: katlama işaretleri, teknikler, esas bazalar ve 30 adım-adım model.

**Canlı:** https://chiuta.github.io/Origami/

![Ekran körünişi](screenshot.en.png)

## Bu nedir

ORIGAMI — Romen tilindeki interaktiv bir qılavuzdır: qısqa tarihiy kirişüv, Yoshizawa–Randlett yazuvınıñ işaretleri, 5 qarışıq teknika, 8 baza ve şematik SVG çizgileri ile adım-adım tasvirli 30 modelniñ kataloğı. Bir tek `index.html` dosyasından açıla, serversiz ve hesapsız.

## İmkânlar

Kodda ve brauzerde (Chromium, Playwright) teşkerilgen:
- **2.0.0 versiyasında yeni:** animatsiyalı katlamalar, öz modelleriñizniñ adım-adım yazılması (yerinde `origami-mine` içinde saqlana), basılabilir yapraq (cedvel yaki ızgara, ayrı HTML olaraq indirme), zorluq yıldızları, tizüv ve çocuq rejimi.
- 30 modelniñ kataloğı; daraja (başlanğıç / orta / ilerlemiş) ve tür (an'aneviy-meşhur / areketli / modullı) boyunca süzülebile; diakritiksiz qıdıruv ile (meselâ "palarie" "Pălărie" tapa).
- Adım körsetüvçisi (SVG çizgi + metin), Keri / Ileri tüymeleri, ilerleme çubuğı ve sol/sağ oqlar ile yürüv; Esc onı yapa.
- Diyalog fokusnı tuta (Tab / Shift+Tab), açıq olğanda sayfanıñ qalğanını blokirleyip, yapılğanda fokusnı modelniñ kartına qaytara.
- "Bitirilgen olaraq işaretle" (yerinde saqlana, aşağıya baqıñız).
- Basma: körsetüvçiden modelniñ bütün adımları basıla, tek cari adım dep degil.
- Er model öz atıfını köstere (an'aneviy / belli müellif / "teşkerilmegen").
- İlerleme: "Bitirilgen: N / 30" sayğıcı, Hepsi / Yapılacaq / Bitirilgen süzgeci, "Maña model saylap ber" tüymesi (cari süzgeçte älâ bitirilmegenler arasında tesadüfiy saylay), netice olmağanda "Süzgeçlerni sıfırla" tüymesi.
- Körsetüvçi er model içün soñki körülgen adımnı hatırlay ("N adımından devam etildi"); Home / End birinci / soñki adımğa atlay; `/` tuşı fokusnı qıdıruvğa köçüre.
- "İlerlemeni ihraç et" / "İlerlemeni ithal et": `origami-progres.json` dosyasında yedek (bitirilgen modeller ve soñki körülgen adım); ithalda tek doğru ORIGAMI dosyaları qabul etile, belgisiz modeller ihmal etile ve bar olğan ilerleme silinmey.
- İlerlemiş daraja modelleri içün körsetüvçi bir añdatma köstere: çizgiler şematik, adım metni ög, alıştırma kâğıdı tevsiye etile ve neşir etilgen çizge ile deñeştirmek.
- `prefers-reduced-motion` ayarını hürmet ete; mobil içün uyğun taslama (390 px'te sınalğan, ufuqiy çevirme yoq).

## Yañı imkânlar (v1.1.0, 14 oktyabr 2026)

### Aralıqlı tekrarlama ile alıştırma
Yañı "Alıştırma" bölümi (menyu → Alıştırma): **katlama işaretleri, qarışıq teknikler, bazalar ve luğat** içün **ögü/arqası** kartları (ögü = "Katlama işareti: …", "Teknika: …", "Baza: …", "Luğat: …"; arqası = ilovadaki tarif). "Yañıdan / Zor / Yahşı / Añsat" (1–4 tuşları; Boşluq cevapnı köstere) ile özüñiz bahalaysıñız; algoritm **SM-2** (Woźniak, 1990), künde eñ çoq 20 yañı kart, istatistika (vaqtı kelgen, yañı, olğunlaşqan, saqlanuv) ve destenıñ `.fff.json` içine ihracı ile. fff-kit'niñ `srs` modulini qullana; kartlar ilovanıñ metinlerinden yaratıla, tış menbalardan degil.
- **Saqlav:** ilerleme `localStorage` içinde (`fff.origami.srs.origami` ve `fff.origami.srs.__decks` açarları), tek bu brauzerde saqlana; "Şeffaflıq" → "Sil" ile silinebile.
- **Sınırlar:** kartlar *luğat ve yazuvnı* sına, katlama maaretini degil; modeller (30 tane) kart degil. Dosya kitsiz qullanılsa (`fff-kit/build.mjs remove` soñra), bölüm bir mesaj köstere ve qılavuznıñ qalğanı adetiy çalışa.

### Şeffaflıq ve yedek (fff-kit)

Körsetilgen versiyağa (`v 1.1.0 · 2026-10-14`) bir basuv (yaki Enter) "Şeffaflıq" penceresini aça: bildirilgen ağ hostları (0 tış sorau), yerli saqlav açarları ölçüleri ile, qullanılğan API'ler, dosyanıñ ölçüsi ve SHA-256 (indirilgen dosya içün teşkerüvçi ile) ve ilovanıñ malümatınıñ `.fff.json` dosyasına **yedegi** (ihtiyariy olaraq parol ile şifrelengen, AES-GCM 256 / PBKDF2; parolni tiklep olmay), tasdıqlama ile ithal ve ilovanıñ malümatınıñ silinmesi. Kit (`fff-kit`, modullar: core, label, bundle, srs) `index.html` içine yapıştırılğan, ağ soraularını yapmay ve bar olğan malümatnı deñiştirmey; onsız ilova aynı çalışa. Yedek ayrıca alıştırma ilerlemesini ve bar olğan `origami-done` / `origami-step` açarlarını da içine ala. Kitniñ metinleri 8 tilde (ro, en, fr, it, es, pt, hu, de); **fr/it/es/pt/hu/de tercimeleri avtomatik olıp ana tilli qullanıcılar tarafından teşkerilmegen**. İlovanıñ öz arayüzi Romen tilinde qala.

## Animatsiyalı çizgiler ve zorluq süzgeçleri (kodda teşkerilgen)

- **Animatsiyalı çizgiler:** 2.0.0 versiyasından berli 30 modelniñ er biri animatsiyalı katlamağa saip: "▶ Katlamanı animatsiyala" tüymesi bir adımnıñ şekli ile soñkisi arasında interpolatsiya yapa, "Soñki adımğa keçüvni animatsiyala" ise "Ileri" basqanda bunı avtomatik yapa. 30 modeldeki 187 adım keçüviniñ ekisi de başlanğıç ve soñ şekline saip, yani ğayrısı animatsiyalanabile. `prefers-reduced-motion` ayarını hürmet ete (onıñ ile adım tek deñişe). Animatsiya konturnıñ şematik interpolatsiyasıdır, kâğıtnıñ fizik simulyatsiyası degil.
- **Zorluq süzgeçleri:** Başlanğıç / Orta / İlerlemiş çipleri (15 / 11 / 4 model), tür süzgeci, qıdıruv ve Hepsi / Yapılacaq / Bitirilgen ile birleştirilebile; zorluq yaki vaqıt boyunca tizüv; zorluq kartlarda işaretlengen.
- Bu eki mesele içün hiç bir şey ilâve etilmeli degil; bu versiya olarnı tek belgeley.

## Qullanıcı qılavuzı

1. Sayfanı açıñız ve üst menyudan bir bölüm saylañız (mobilde ☰ tüymesi).
2. Birinci modelden evel "Katlama işaretleri" ve "Qarışıq teknikler" bölümlerini oquñız.
3. "Bazalar" bölümünde er adım şeridini ufuqiy çevirip baqıñız (sıçan, barmaq yaki fokus bergen soñ klaviatura ile).
4. "Modeller" bölümünde ad boyunca qıdırıñız yaki daraja ve tür boyunca süziñiz.
5. Bir modelge basıñız; çizgini ve metinni ızlañız ve adımlar boyunca "Ileri →" ile yaki sağ oq ile yürüñiz.
6. Soñunda "Bitirilgen olaraq işaretle" basıñız; kart "Bitirilgen ✓" belgisini ala.
7. Kâğıt nüsha içün körsetüvçide ⎙ basıñız.

## Mahremiyet ve ağ

- Yerli saqlav (v1.1.0'da ilâve etilgen): aralıqlı tekrarlama ile alıştırma ilerlemesini `fff.origami.srs.origami` ve `fff.origami.srs.__decks` açarlarında saqlay.
- Yerli saqlav: `localStorage` qullanıla; `origami-done` ("bitirilgen" işaretlengen modeller) ve `origami-step` (er model içün soñki körülgen adım) açarları ile. Brauzer saqlavnı blokirlese, ilova onsız çalışa.
- Ağ: tış çağırımlar yoq (kodda `fetch`, skriptler, şriftler yaki başqa hostlardan resimler tapmadım). Sayfa ayrıca tış baylanışlarnı ve resurslarnı yasaq etken Content-Security-Policy (skript hash boyunca, skriptler içün `'unsafe-inline'` yoq) ihtiva ete.
- Brauzer ruhsetleri: er hangi birini soramay. Telemetriya yaki hesap yoq.

## Sınırlar ve añdatmalar

- Talimatlar didaktik reqonstruktsiyalardır, çizgiler ise şematik olıp masştablı çizme degil. 30 modelniñ eri birini kâğıtta fizik olaraq teşkerip olmadım; bazı adımlar yaqınlaştırılğan (açılar, nisbetler) ve kitaplardaki versiyalardan farqlı ola bilir. İlerlemiş modeller içün origami kitabı ile deñeştirip baqıñız.
- "An'aneviy / meşhur" halq arasında yayılğan modelni añlata. Atıf körsetüvçide kösterile: müellif belli olğan yerde (meselâ Sonobe moduli — Mitsunobu Sonobe; "Toshie's Jewel" — Toshie Takahama) onıñ adı yazıla, çıqışı teşkerilmegen yerde bu açıq aytıla.
- Bazı modeller (yelpüvç, 6 uçlı yıldız) oyğun kare olmağan kâğıt qullana; olar "bir kare, kesmey" klassik qaidesine uymay. "Banknot yüzügi": kâğıtta alıştırıñız ve hakiqiy pul katlağanğa qadar yerli qanunnı teşkeriñiz.
- Çizgilerde "dağ" içün noqtalı çizgi qullanıla; kitaplarda adetince tire–noqta çizgisi qullanıla.
- Tema `prefers-color-scheme` ayarına uya (avtomatik qaranğı rejim).

## Yerinde / oflayn çalıştırma

`index.html` indiriñiz ve brauzerde açıñız; internet kerek degil.

## Tarih / Deñişiklikler jurnalı


### 2.0.1 — 2026-10-27

Tek metin: README animatsiyalı çizgiler ve zorluq süzgeçleri neni qaplağanını aynı olaraq körsete (kodda teşkerilgen), Vaziyet / Oflayn satırları. CHANGELOG.md'ge baqıñız.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: sezgi hedefleri ve eñ küçük metin ölçüsi.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteratsiya, clickjacking'den qorçalav

### 14 oktyabr 2026 (v1.1.0)
- Aralıqlı tekrarlama ile "Alıştırma" bölümi (fff-kit `srs`); fff-kit (Şeffaflıq + yedek). Modeller kataloğı ve çizgiler deñişmedi.

### 12 oktyabr 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: Mobilde sayfa yüklengende alıştırma panelinge artıq sıçramay (fokus ve çevirme mevqii tiklene); metin ≥ 12 px; çizgiler allaqaçan masştablana (adım şeridi ufuqiy çevirile).

- 1.0.0 — 2026-10-12: versiya ve soñki yañartma tarihı ilovada körsetile

### 11 oktyabr 2026 (üçünci yazma)
- İlerlemeniñ ihracı/ithalı (JSON), sınalğan: ihraç, yerli silüv, ithal, yañlış dosya.
- İlerlemiş modeller içün körsetüvçide çizgilerniñ şematik olğanı aqqında añdatma.

### 11 oktyabr 2026
- Yañı: ilerleme sayğıcı, vaziyet süzgeci, "Maña model saylap ber", soñki adımdan devam, Home/End, `/` qısqa yolı, süzgeçlerni sıfırlama; skript içün hash'li CSP. README: qaranğı rejim bar olğanı tüzetildi. Ekran körünişi yañartıldı.
- Erişilebilirlik: kart başlıqları (işaretler, teknikler, modeller, tavsiyeler) endi `h2` bölümleriniñ altında `h3` (axe: 0 ihlâl).
- Turna: 6-ncı adım (yapraq katlaması) eki çizgige bölündi (añlatma qıvrımları ile köterme ve "yapraq" neticesi), şuña köre modelde endi 14 adım bar; Şapqa: kenar katlaması kâğıtnıñ ög ve arqa yüzünde ayrı tasvirlendi (5 adım).
- Çizgiler şematik qala; pek qısqa modeller (meselâ 4 adımlı Balıq) uzatılmadı.

## Lisenziya

MIT — LICENSE dosyasına baqıñız.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf

## Hulâsa

ORIGAMI — bir dosyalı, oflayn, Romen tilindeki origami qılavuzıdır: yazuv işaretleri, 5 qarışıq teknika, 8 baza ve şematik SVG çizgili 30 adım-adım model. Ağ soraularını yapmay, telemetriyası yoq ve localStorage'da tek "bitirilgen" kontrol cedvelini saqlay. Adım körsetüvçisine klaviatura ile erişilebile (fokus tutuv, Esc, oq tuşları) ve modelniñ bütün adımlarını bastıra. Talimatlar didaktik reqonstruktsiyalardır ve er biri kâğıtta teşkerilmegen; modelniñ atfı ilovada köstere, çıqışı teşkerilip olmağan yerde "teşkerilmegen" dep yazıla.

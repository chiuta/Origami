# ORIGAMI — Arti i palosjes së letrës

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.1.3 · **Përditësimi i fundit:** 22 nëntor 2026

**Statusi:** i qëndrueshëm (2.0.1). Diagramet e palosjes janë skematike; për modelet e avancuara krahasoni me një diagram të botuar.

**Offline:** po, i plotë. Pa kërkesa të jashtme; udhëzuesi, animacionet dhe seksioni i praktikës funksionojnë pa rrjet.

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Udhëzues origami offline në një skedar të vetëm HTML: simbolet e palosjes, teknikat, bazat themelore dhe 30 modele hap pas hapi.

**Drejtpërdrejt:** https://chiuta.github.io/Origami/

![Screenshot](screenshot.en.png)

## Çfarë është

ORIGAMI është një udhëzues interaktiv në rumanisht: një hyrje e shkurtër historike, simbolet e notacionit Yoshizawa–Randlett, 5 teknika të përbëra, 8 baza dhe një katalog me 30 modele me diagrame skematike SVG dhe përshkrime hap pas hapi. Hapet nga një skedar i vetëm `index.html`, pa server dhe pa llogari.

## Veçoritë

Verifikuar në kod dhe në shfletues (Chromium, Playwright):
- **E re në 2.0.0:** palosje të animuara, regjistrim hap pas hapi i modeleve tuaja (ruhet lokalisht në `origami-mine`), fletë e printueshme (listë ose rrjetë, shkarkim i pavarur HTML), yje vështirësie, renditje dhe modalitet për fëmijë.
- Katalog me 30 modele, i filtrueshëm sipas nivelit (fillestar / i mesëm / i avancuar) dhe llojit (tradicional-popullor / veprimi / modular), me kërkim pa diakritikë (për shembull «palarie» gjen «Pălărie»).
- Shikuesi i hapave (diagram SVG + tekst), me butonat Mbrapa / Para, shiritin e progresit dhe lëvizje me shigjetat majtas/djathtas; Esc e mbyll.
- Dritarja e dialogut e kap fokusin (Tab / Shift+Tab), bllokon pjesën tjetër të faqes gjatë kohës që është e hapur dhe e kthen fokusin te karta e modelit kur mbyllet.
- «Shëno si të përfunduar» (ruhet lokalisht, shih më poshtë).
- Printimi: nga shikuesi printohen të gjithë hapat e modelit, jo vetëm hapi aktual.
- Çdo model shfaq atribuimin e tij (tradicional / autor i njohur / «i paverifikuar»).
- Progresi: numëruesi «Të përfunduara: N nga 30», filtri Të gjitha / Për t'u bërë / Të përfunduara, butoni «Zgjidh një model për mua» (zgjedh rastësisht ndër ato që nuk janë përfunduar ende në filtrin aktual), butoni «Rivendos filtrat» kur nuk ka rezultate.
- Shikuesi kujton hapin e fundit të parë për çdo model («Vazhduar nga hapi N»); Home / End kalojnë te hapi i parë / i fundit; tasti `/` e çon fokusin te kërkimi.
- «Eksporto progresin» / «Importo progresin»: kopje rezervë në skedarin `origami-progres.json` (modelet e përfunduara dhe hapi i fundit i parë); gjatë importit pranohen vetëm skedarë të vlefshëm ORIGAMI, modelet e panjohura shpërfillen dhe progresi ekzistues nuk fshihet.
- Për modelet e nivelit të avancuar, shikuesi shfaq një shënim: diagramet janë skematike, teksti i hapit ka përparësi, rekomandohet letër praktike dhe krahasimi me një diagram të botuar.
- Respekton `prefers-reduced-motion`; paraqitje e përshtatshme për celular (testuar në 390 px, pa lëvizje horizontale).

## Veçori të reja (v1.1.0, 14 tetor 2026)

### Praktikë me përsëritje të shpërndarë
Seksion i ri «Praktikë» (menu → Praktikë): karta **përpara/prapa** për **simbolet e palosjes, teknikat e përbëra, bazat dhe fjalorthin** (përpara = «Simboli i palosjes: …», «Teknika: …», «Baza: …», «Fjalorthi: …»; prapa = përshkrimi nga aplikacioni). Vetëvlerësoheni me «Përsëri / Vështirë / Mirë / Lehtë» (tastet 1–4; Space shfaq përgjigjen); algoritmi është **SM-2** (Woźniak, 1990), maksimumi 20 karta të reja në ditë, me statistika (për t'u përsëritur, të reja, të pjekura, mbajtja) dhe eksport të paketës në `.fff.json`. Përdor modulin `srs` të fff-kit; kartat krijohen nga tekstet e aplikacionit, jo nga burime të jashtme.
- **Ruajtja:** progresi ruhet në `localStorage` (çelësat `fff.origami.srs.origami` dhe `fff.origami.srs.__decks`), vetëm në këtë shfletues; mund të fshihet nga «Transparenca» → «Fshi».
- **Kufizime:** kartat testojnë *fjalorin dhe notacionin*, jo aftësinë e palosjes; modelet (të 30-at) nuk janë karta. Nëse skedari përdoret pa paketën (pas `fff-kit/build.mjs remove`), seksioni shfaq një mesazh dhe pjesa tjetër e udhëzuesit funksionon normalisht.

### Transparenca dhe kopja rezervë (fff-kit)

Një klikim (ose Enter) mbi versionin e shfaqur (`v 1.1.0 · 2026-10-14`) hap dritaren «Transparenca»: hostet e deklaruara të rrjetit (0 kërkesa të jashtme), çelësat e ruajtjes lokale me madhësitë, API-të e përdorura, madhësia dhe SHA-256 e skedarit (me një kontrollues për një skedar të shkarkuar) dhe **kopja rezervë** e të dhënave të aplikacionit në një skedar `.fff.json` (opsionalisht e enkriptuar me fjalëkalim, AES-GCM 256 / PBKDF2; fjalëkalimi nuk mund të rikuperohet), importi me konfirmim dhe fshirja e të dhënave të aplikacionit. Paketa (`fff-kit`, modulet: core, label, bundle, srs) është ngjitur në `index.html`, nuk bën kërkesa rrjeti dhe nuk ndryshon të dhënat ekzistuese; pa të, aplikacioni funksionon njësoj. Kopja rezervë përfshin gjithashtu progresin e praktikës dhe çelësat ekzistues `origami-done` / `origami-step`. Tekstet e paketës janë në 8 gjuhë (ro, en, fr, it, es, pt, hu, de); **përkthimet fr/it/es/pt/hu/de janë automatike dhe nuk janë verifikuar nga folës amtarë**. Ndërfaqja e vet e aplikacionit mbetet në rumanisht.

## Diagrame të animuara dhe filtra vështirësie (kontrolluar në kod)

- **Diagrame të animuara:** që nga 2.0.0 secili nga 30 modelet ka një palosje të animuar: butoni «▶ Animo palosjen» interpolon midis formës së një hapi dhe të tjetrit, ndërsa «Animo kalimin te hapi tjetër» e bën këtë automatikisht te «Para». Të 187 kalimet e hapave në 30 modelet kanë një formë fillestare dhe një përfundimtare, kështu që të gjitha mund të animohen. Respekton `prefers-reduced-motion` (me të, hapi thjesht ndryshon). Animacioni është një interpolim skematik i konturit, jo një simulim fizik i letrës.
- **Filtra vështirësie:** çipat Fillestar / I mesëm / I avancuar (15 / 11 / 4 modele), të kombinueshëm me filtrin e llojit, kërkimin dhe Të gjitha / Për t'u bërë / Të përfunduara; renditje sipas vështirësisë ose kohës; vështirësia e shënuar në karta.
- Për këto dy pika nuk duhet shtuar asgjë; ky version vetëm i dokumenton.

## Udhëzues për përdoruesin

1. Hapni faqen dhe zgjidhni një seksion nga menuja e sipërme (në celular, butoni ☰).
2. Lexoni «Simbolet e palosjes» dhe «Teknikat e përbëra» përpara modelit të parë.
3. Te «Bazat» lëvizni çdo shirit hapash horizontalisht (me mouse, me gisht ose me tastierë, pasi t'i jepni fokus).
4. Te «Modelet» kërkoni sipas emrit ose filtroni sipas nivelit dhe llojit.
5. Shtypni një model; ndiqni diagramin dhe tekstin dhe kaloni nëpër hapa me «Para →» ose me shigjetën djathtas.
6. Në fund shtypni «Shëno si të përfunduar»; karta merr shenjën «Përfunduar ✓».
7. Për një kopje në letër, shtypni ⎙ te shikuesi.

## Privatësia dhe rrjeti

- Ruajtja lokale (shtuar në v1.1.0): praktika me përsëritje të shpërndarë e ruan progresin në çelësat `fff.origami.srs.origami` dhe `fff.origami.srs.__decks`.
- Ruajtja lokale: përdoret `localStorage`, me çelësat `origami-done` (modelet e shënuara «të përfunduara») dhe `origami-step` (hapi i fundit i parë për çdo model). Nëse shfletuesi e bllokon ruajtjen, aplikacioni funksionon pa të.
- Rrjeti: nuk ka thirrje të jashtme (nuk gjeta në kod asnjë `fetch`, skripte, shkronja ose imazhe nga hoste të tjerë). Faqja përfshin gjithashtu një Content-Security-Policy (skript sipas hash-it, pa `'unsafe-inline'` për skriptet) që ndalon lidhjet dhe burimet e jashtme.
- Lejet e shfletuesit: nuk kërkon asnjë. Nuk përmban telemetri ose llogari.

## Kufizime dhe paralajmërime

- Udhëzimet janë rindërtime didaktike, ndërsa diagramet janë skematike, jo vizatime në shkallë. Nuk munda të verifikoj fizikisht çdo model nga të 30-at në letër; disa hapa janë të përafërt (kënde, përmasa) dhe mund të ndryshojnë nga versionet në libra. Për modelet e avancuara, krahasoni me një libër origami.
- «Tradicional / popullor» do të thotë një model në qarkullim popullor. Atribuimi shfaqet te shikuesi: ku autori është i njohur (për shembull moduli Sonobe — Mitsunobu Sonobe; «Toshie's Jewel» — Toshie Takahama) ai ose ajo emërtohet, dhe ku prejardhja nuk është verifikuar, thuhet shprehimisht.
- Disa modele (ventagli, ylli me 6 cepa) përdorin letër që nuk është një katror i thjeshtë; ato nuk ndjekin rregullin klasik «një katror, pa prerje». «Unaza me kartëmonedhë»: praktikoni në letër dhe kontrolloni legjislacionin vendas përpara se të paloseni para të vërteta.
- Diagramet përdorin vijën me pika për «mal»; në libra zakonisht përdoret vija pikë–viza.
- Tema ndjek `prefers-color-scheme` (modalitet i errët automatik).

## Ekzekutimi lokalisht / offline

Shkarkoni `index.html` dhe hapeni në një shfletues; nuk kërkon internet.

## Historiku / Ditari i ndryshimeve


### 2.0.1 — 2026-10-27

Vetëm tekst: README tregon saktësisht çfarë mbulojnë diagramet e animuara dhe filtrat e vështirësisë (kontrolluar në kod), rreshtat Statusi / Offline. Shih CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 përsëritje, mbrojtje kundër clickjacking

### 14 tetor 2026 (v1.1.0)
- Seksioni «Praktikë» me përsëritje të shpërndarë (fff-kit `srs`); fff-kit (Transparenca + kopje rezervë). Katalogu i modeleve dhe diagramet nuk ndryshuan.

### 12 tetor 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: Në celular faqja nuk kalon më te paneli i praktikës gjatë ngarkimit (fokusi dhe pozicioni i lëvizjes rivendosen); teksti ≥ 12 px; diagramet tashmë shkallëzohen (shiriti i hapave lëviz horizontalisht).

- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion

### 11 tetor 2026 (hyrja e tretë)
- Eksport/import i progresit (JSON), testuar: eksport, fshirje lokale, import, skedar i pavlefshëm.
- Shënim te shikuesi për modelet e avancuara, mbi natyrën skematike të diagrameve.

### 11 tetor 2026
- E re: numërues progresi, filtër statusi, «Zgjidh një model për mua», vazhdim nga hapi i fundit, Home/End, shkurtorja `/`, rivendosje filtrash; CSP me hash për skriptin. README: korrigjuar se modaliteti i errët ekziston. Pamja e ekranit u përditësua.
- Aksesueshmëria: titujt e kartave (simbole, teknika, modele, këshilla) tani janë `h3` nën seksionet `h2` (axe: 0 shkelje).
- Krani: hapi 6 (palosja petal) u nda në dy diagrame (ngritja me palosjet referuese dhe rezultati «petal»), kështu modeli tani ka 14 hapa; Kapela: palosja e strehës detajohet veçmas në pjesën e përparme dhe të pasme të letrës (5 hapa).
- Diagramet mbeten skematike; modelet shumë të shkurtra (për shembull Peshku, 4 hapa) nuk u zgjatën.

## Licenca

MIT — shih skedarin LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakti: alexio@trom.tf

## Përmbledhje

ORIGAMI është një udhëzues origami offline në rumanisht, në një skedar të vetëm: simbole notacioni, 5 teknika të përbëra, 8 baza dhe 30 modele hap pas hapi me diagrame skematike SVG. Nuk bën kërkesa rrjeti, nuk ka telemetri dhe ruan në localStorage vetëm një listë kontrolli të «përfunduarave». Shikuesi i hapave është i aksesueshëm me tastierë (kapje fokusi, Esc, shigjeta) dhe printon të gjithë hapat e një modeli. Udhëzimet janë rindërtime didaktike dhe nuk janë verifikuar të gjitha në letër; atribuimi i modeleve shfaqet në aplikacion, me «i paverifikuar» aty ku prejardhja nuk u konfirmua.

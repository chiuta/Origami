# ORIGAMI — O Artă le Hârtiyako Pherdimos

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.1.3 · **Verdini nevo-kerdini:** 2026-11-22

**Stare:** stabilo (2.0.1). E diagrame le pherdimasko si sheme; le leshe modelenge maj zoralenge, dikh ando publikuimo diagram.

**Bi rețeaua (offline):** va, sasto. Nane ni jekh cerinț inđe katar avri; o ghid, le animații thaj e secția anda practica kerén buti bi rețeaua.

Limbi le interfațake: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ghid origami bi rețeaua ando jekh HTML fișier: simboluri le pherdimasko, tehnici, fundamentale baze thaj 30 modelia pas-pas.

**Pe linie:** https://chiuta.github.io/Origami/

![Fotografia le ekranosko](screenshot.en.png)

## So si

ORIGAMI si jekh interactivo ghid ando rumunikani limba: jekh cinutno istoriko pașipen, o simboluri le notațiyake Yoshizawa–Randlett, 5 tehnici kompuse, 8 baze thaj jekh katalog le 30 modelenqo e sheme SVG-diagramenca thaj e pas-pas fenimasa. Putrel pe katar jekh `index.html` fișier, bi server thaj bi kont.

## Funcții

Verificuime ando kod thaj ando browser (Chromium, Playwright):
- **Nevo ando 2.0.0:** animuime pherdimata, pas-pas cirdipen le tiro korkoro modelengo (rakhlo ando than ando `origami-mine`), printabilo lil (lista vaj rețea, standalone HTML descărcare), stele le zorales, sortuimo thaj jekh rejim vaś le chavore.
- Katalog le 30 modelengo, filtrabilo pal nivelo (začimo / mijlocesko / avansato) thaj tipo (tradiționalo-populaŕo / akțiune / modularo), cu cautare bi diacritice (sar misal «palarie» arakhel «Pălărie»).
- Dikhipen le pasengo (SVG diagram + text), cu butoane Palal / Aver, jekh bara le progresoskiri thaj navigare cu săgețile stînga/dreapta; Esc phandel les.
- O dialog dikhel o fokus (Tab / Shift+Tab), phandel o aver than la lehkate sar si putardo thaj boldel o fokus pe kartela le modelosqi kana phandel pes.
- «Sema sar kerdo» (rakhlo than-than, dikh tele).
- Printare: katar o dikhipen printuin sa o pasa le modelosqe, na numai o akanutno pas.
- Sakone modelo sikavel piro autoriato (tradiționalo / autoro dikhlo / «neverificuime»).
- Progres: contor «Kerdo: N anda 30», filtro Sa / Te kerel / Kerdo, buton «Alos mange jekh modelo» (alol la întâmplare maškar e modele ci kerde ando akanutno filtro), buton «Resetuin e filtre» kana nane rezultate.
- O dikhipen zakeřel o ultimo pas dikhlo vaś sakone modelo («Rotimo katar pasul N»); Home / End džan ko angluno / ko ultimo pas; o klavișa `/` mutinel o fokus ko cautare.
- «Export progres» / «Import progres»: backup ando fișier `origami-progres.json` (e modele kerde thaj o ultimo pas dikhlo); ko import lel pes numai valide ORIGAMI fișiere, o nepindžardo modelia si ignoruime thaj o progres so si nane kerdino.
- Vaś o modele le avansato nivelosqe, o dikhipen sikavel jekh notă: e diagrame si sheme, o text le pasengo si maj but, si sfatuime hârtiya vaś exercițiu thaj ghinipen cu publikuimo diagram.
- Respektil `prefers-reduced-motion`; layout phirdo vaś mobil (testuime pe 390 px, bi orizontalo scroll).

## Nevo funcții (v1.1.0, 14 oktombri 2026)

### Practica cu repetare le thaneskiri
Neva secția «Practica» (meniu → Practica): **angluni/palutni** flashcard-urya vaś **o simboluri le pherdimasko, tehnicile kompuse, e baze thaj o glosar** (angluni = «Simbol pherdimasko: …», «Tehnica: …», «Baza: …», «Glosar: …»; palutni = o fenimos andar e aplikație). Tu korkoro thos pe tut cu «Pale / Zuralo / Šukar / Ušor» (klavișe 1–4; Spațiu sikavel o ghosipen); o algoritmo si **SM-2** (Woźniak, 1990), maxim 20 neve kartele sakone dive, cu statistici (thaj te dikhel, neve, matura, reținere) thaj export le deckosko ando `.fff.json`. Kerel buti cu o modul `srs` le fff-kit; e kartele si kerde andar e texte le aplikațiyake, na andar e avre surse.
- **Rakhipen:** o progres si rakhlo ando `localStorage` (e chei `fff.origami.srs.origami` thaj `fff.origami.srs.__decks`), numai ande kado browser; šaj si šindo katar «Transparență» → «Šin».
- **Limite:** e kartele testuin o *vocabular thaj o notație*, na o dikhipen le pherdimasko; e modelia (le 30) nane kartele. Te si phirdo o fișier bi kit (palal `fff-kit/build.mjs remove`), e secția sikavel jekh mesaj thaj o aver ghid kerel buti normalo.

### Transparență thaj backup (fff-kit)

Jekh click (vaj Enter) pe o versiya sikavdi (`v 1.1.0 · 2026-10-14`) putrel o fereastra «Transparență»: o hostia le rețeaske declaruime (0 cerințe avri), e chei le lokalo rakhipnaske cu mărimi, o API-uri phirdine, e mărime thaj SHA-256 le fișieroskiri (cu jekh verificatori vaś descărcuime fișier) thaj o **backup** le datenqo le aplikațiyako ando `.fff.json` fișier (opțional criptuime cu parola, AES-GCM 256 / PBKDF2; e parola nane šaj te si bichado palpale), import cu confirmare thaj šindipen le datenqo le aplikațiyako. O kit (`fff-kit`, moduli: core, label, bundle, srs) si thodo ando `index.html`, nane kerel ni jekh cerinț ando rețea thaj na paruvel e daten so si; bi leste e aplikație kerel buti sa jekh. O backup cuprinde vi o progres le practicako thaj e chei so si `origami-done` / `origami-step`. E texte le kitoske si ando 8 limbi (ro, en, fr, it, es, pt, hu, de); **e traduceri fr/it/es/pt/hu/de si automate thaj na verificuime katar dzene so rakǎren e limba sar develeskiri**. O interfața le aplikațiyako korkori ačhol ando rumunikano.

## Animuime diagrame thaj filtre le zorales (verificuime ando kod)

- **Animuime diagrame:** katar 2.0.0 sakone anda e 30 modelia si cu animuime pherdimos: o buton «▶ Animuin o pherdimos» interpoluin maškar o forma le jekhe pasosko thaj le averesko, thaj «Animuin o mișcare ko aver pas» kerel les automat ko «Aver». Sa e 187 trecerya le pasenqe ande 30 modelia si cu jekh angluno thaj jekh palutno forma, adaleske šaj te si animuime sa. Respektil `prefers-reduced-motion` (cu leste o pas paruvel pes numai). O animații si jekh schematiko interpolare le conturoskiri, na fizikalo simulare le hârtiyaki.
- **Filtre le zorales:** e chipsurya Začimo / Mijlocesko / Avansato (15 / 11 / 4 modelia), kombinabila cu o filtro pal tipo, cautare thaj Sa / Te kerel / Kerdo; sortuipen pal zor vaj vreme; e zor si sikavdi pe e kartele.
- Nane trobul te si thodo khanči vaś kadala duj punkte; kadi versiya dokumentil len numai.

## Ghid le xasnitoriskiro

1. Putar e pagina thaj alos jekh secția andar o meniu opral (pe mobil, o buton ☰).
2. Genin «Simboluri le pherdimasko» thaj «Tehnici kompuse» angla o angluno modelo.
3. Ando «Baze» cir sakone benda le pasengiri orizontalo (cu o mouse, o angušt vaj e klaviatura, palal so delas lake fokus).
4. Ando «Modelia» cauta pal o nav vaj filtruin pal nivelo thaj tipo.
5. Mek pe jekh modelo; ker pal o diagram thaj o text thaj džan prekal o pasa cu «Aver →» vaj cu săgeata dreapta.
6. Ando agor mek pe «Sema sar kerdo»; e kartela lel o semn «Kerdo ✓».
7. Vaś jekh kopiya pe hârtiya, mek pe ⎙ ando dikhipen.

## Privatipen thaj rețea

- Lokalo rakhipen (thodo ando v1.1.0): e practica cu repetare le thaneskiri rakhel piro progres ande e chei `fff.origami.srs.origami` thaj `fff.origami.srs.__decks`.
- Lokalo rakhipen: si xasnisardo `localStorage`, cu e chei `origami-done` (e modelia sema «kerde») thaj `origami-step` (o ultimo pas dikhlo vaś sakone modelo). Te o browser phandel o rakhipen, e aplikație kerel buti bi leste.
- Rețea: nane avre vilimata avri (me na arakhlem `fetch`, scripturya, fonturya vaj imagini katar avre hosturya ando kod). E pagina cuprinde vi jekh Content-Security-Policy (script pal hash, bi `'unsafe-inline'` vaś scripturya) so phandel e avre legaturi thaj resursurya avri.
- Permisiuni le browserosqe: nane roći ni jekh. Nane telemetriya vaj kont.

## Limite thaj avisuri

- E instrucții si didaktikane reconstrucții, thaj e diagrame si sheme, na desenuri ando scara. Me ni šaklem te verificuiv fizikalo sakone anda e 30 modelia pe hârtiya; nekobor pasa si aproximativa (ungle, proporții) thaj šaj si alag katar e versii ande e cărți. Vaś o avansato modele, tel o comparare cu jekh origami carte.
- «Tradiționalo / populaŕo» merel jekh modelo ando populaŕo circulație. O autoriato si sikado ando dikhipen: kaj o autoro si pindžardo (sar misal o modulo Sonobe — Mitsunobu Sonobe; «Toshie's Jewel» — Toshie Takahama) si anglisarda lesko nav, thaj kaj o proveniența nane verificuime, phenel pes eksplicit.
- Nekobor modelia (o legănătoro, e stea cu 6 vârfuri) xasnin hârtiya so nane jekh simplo pătrat; na kerén pal o klasiko regula «jekh pătrat, bi šindipena». «Inelo anda banknote»: exersuin pe hârtiya thaj verificuin o lokalo legislație angla te pherdes lovenge čačipnasa.
- E diagrame xasnin e punktuime linii vaś «munte»; ande e cărți si xasnisardi sine e linii punkt-ceřta.
- E temă džal pal `prefers-color-scheme` (automato dark mode).

## Phirdipen lokalo / bi rețeaua

Descarcuin `index.html` thaj putar les ando browser; nane trobul internet.

## Istoriya / Changelog


### 2.0.1 — 2026-10-27

Numai text: README phenel exact so cuprinde e animuime diagrame thaj e filtre le zorales (verificuime ando kod), rindurya Stare / Bi rețeaua. Dikh CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: ținte tactile thaj minimum mărime le textosqiri.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iterații, apărare katar clickjacking

### 14 oktombri 2026 (v1.1.0)
- Secția «Practica» cu repetare le thaneskiri (fff-kit `srs`); fff-kit (Transparență + backup). O katalog le modelenqo thaj e diagrame na paruvde.

### 12 oktombri 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: Pe mobil e pagina na prasal maj ko panou le practicako kana loadil (o fokus thaj e pozițiya le scrollosqi si boldine); text ≥ 12 px; e diagrame si scalil (o benda le pasengiri scrollil orizontalo).

- 1.0.0 — 2026-10-12: e versiya thaj e data le ultimone nevo-kerdipnaski si sikade ando aplikație

### 11 oktombri 2026 (trito ciklo)
- Export/import le progresoskiro (JSON), testuime: export, lokalo šindipen, import, nevalido fișier.
- Notă ando dikhipen vaś o avansato modele, pal e shematiko natura le diagramenqiri.

### 11 oktombri 2026
- Nevo: contor le progresoskiro, filtro pal stare, «Alos mange jekh modelo», rotipen katar o ultimo pas, Home/End, o shortcut `/`, reset le filtrenqo; CSP cu hash vaś o script. README: korektuime kaj o dark mode si. Screenshot nevo-kerdo.
- Accesibilitate: e titluri le kartelengo (simboluri, tehnici, modelia, sfaturi) si akana `h3` tel e secții `h2` (axe: 0 violații).
- Cocoră: pasul 6 (petal fold) sas čhindo ande duj diagrame (o ušťardipen cu e referința pherdimata thaj o rezultat «petala»), adaleske o modelo si akana 14 pasa; Pălărie: o pherdimos le marginengo si detaliuime alag pe angluni thaj palutni rig le hârtiyako (5 pasa).
- E diagrame ačhon schematike; fečora cinutne modelia (sar misal Mačho, 4 pasa) na sas lungime.

## Licența

MIT — dikh o fișier LICENSE.

## Autoro

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Rezumat

ORIGAMI si jekh ghid origami ando jekh fișier, bi rețeaua, ando rumunikani limba: simboluri le notațiyake, 5 tehnici kompuse, 8 baze thaj 30 modelia pas-pas cu sheme SVG-diagrame. Na kerel ni jekh cerinț ando rețea, nane telemetriya thaj rakhel ando localStorage numai jekh lista «kerdo». O dikhipen le pasengo si accesibilo katar klaviatura (capcana de fokus, Esc, săgeți) thaj printuil sa o pasa le modelosqe. E instrucții si didaktikane reconstrucții thaj ni sa si verificuime pe hârtiya; o autoriato le modelengo si sikado ando aplikație, cu «neverificuime» kaj e proveniența na sas šaj te si confirmuime.

# ORIGAMI — La arto de paperfaldado

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.1.3 · **Lasta ĝisdatigo:** 2026-11-22

**Stato:** stabila (2.0.1). La faldaj diagramoj estas skemaj; por altnivelaj modeloj kontrolu laŭ publikigita diagramo.

**Senrete:** jes, komplete. Neniuj eksteraj petoj; la gvidilo, la animacioj kaj la sekcio de ekzercado funkcias sen reto.

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Senreta gvidilo pri origamio en unu HTML-dosiero: faldaj simboloj, teknikoj, fundamentaj bazoj kaj 30 modeloj paŝo post paŝo.

**Rete:** https://chiuta.github.io/Origami/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

ORIGAMI estas interaga gvidilo en la rumana lingvo: mallonga historia enkonduko, la simboloj de la notacio Yoshizawa–Randlett, 5 komplekslaj teknikoj, 8 bazoj kaj katalogo de 30 modeloj kun skemaj SVG-diagramoj kaj paŝo-post-paŝaj priskriboj. Ĝi malfermiĝas el unu dosiero `index.html`, sen servilo kaj sen konto.

## Funkcioj

Kontrolitaj en la kodo kaj en la retumilo (Chromium, Playwright):
- **Nova en 2.0.0:** animitaj faldoj, paŝo-post-paŝa registrado de viaj propraj modeloj (konservataj loke en `origami-mine`), presebla folio (listo aŭ krado, memstara HTML-elŝuto), steloj de malfacileco, ordigo kaj infana reĝimo.
- Katalogo de 30 modeloj, filtrebla laŭ nivelo (komencanto / meznivela / altnivela) kaj tipo (tradicia-populara / aga / modula), kun serĉo sen diakritaj signoj (ekzemple "palarie" trovas "Pălărie").
- Paŝa spektilo (SVG-diagramo + teksto), kun butonoj Reen / Antaŭen, progresostrio kaj navigado per la maldekstra/dekstra sagoj; Esc fermas ĝin.
- La dialogo kaptas la fokuson (Tab / Shift+Tab), blokas la reston de la paĝo dum ĝi estas malfermita kaj redonas la fokuson al la karto de la modelo post la fermo.
- "Marki kiel farita" (konservata loke, vidu sube).
- Presado: el la spektilo presiĝas ĉiuj paŝoj de la modelo, ne nur la nuna paŝo.
- Ĉiu modelo montras sian atribuon (tradicia / konata aŭtoro / "nekontrolita").
- Progreso: nombrilo "Faritaj: N el 30", filtrilo Ĉiuj / Farotaj / Faritaj, butono "Elektu modelon por mi" (elektas hazarde inter la ankoraŭ nefaritaj en la nuna filtrilo), butono "Rekomenci filtrilojn" kiam ne ekzistas rezultoj.
- La spektilo memoras la lastan viditan paŝon por ĉiu modelo ("Daŭrigite de paŝo N"); Home / End saltas al la unua / lasta paŝo; la klavo `/` movas la fokuson al la serĉo.
- "Eksporti progreson" / "Importi progreson": sekurkopio en la dosiero `origami-progres.json` (la faritaj modeloj kaj la lasta vidita paŝo); dum importo oni akceptas nur validajn ORIGAMI-dosierojn, nekonataj modeloj estas ignorataj kaj la ekzistanta progreso ne estas forigata.
- Por modeloj de altnivela, la spektilo montras noton: la diagramoj estas skemaj, la teksto de la paŝoj havas prioritaton, oni rekomendas ekzerc-paperon kaj komparon kun publikigita diagramo.
- Respektas `prefers-reduced-motion`; kompaktaparata aranĝo (testita je 390 px, sen horizontala rulumado).

## Novaj funkcioj (v1.1.0, 14 oktobro 2026)

### Ekzercado kun interspacigita ripetado
Nova sekcio "Ekzercado" (menuo → Ekzercado): **antaŭ/malantaŭ** memorkartoj pri la **faldaj simboloj, komplekslaj teknikoj, bazoj kaj glosaro** (antaŭo = "Falda simbolo: …", "Tekniko: …", "Bazo: …", "Glosaro: …"; malantaŭo = la priskribo el la aplikaĵo). Vi mem taksas vin per "Denove / Malfacile / Bone / Facile" (klavoj 1–4; Spaco montras la respondon); la algoritmo estas **SM-2** (Woźniak, 1990), maksimume 20 novaj kartoj tage, kun statistikoj (ripetendaj, novaj, maturaj, retenado) kaj eksporto de la kartaro al `.fff.json`. Ĝi uzas la modulon `srs` de fff-kit; la kartoj estas kreitaj el la tekstoj de la aplikaĵo, ne el eksteraj fontoj.
- **Konservado:** la progreso estas tenata en `localStorage` (ŝlosiloj `fff.origami.srs.origami` kaj `fff.origami.srs.__decks`), nur en ĉi tiu retumilo; ĝi povas esti forigita el "Travidebleco" → "Forigi".
- **Limoj:** la kartoj testas *vortprovizon kaj notacion*, ne faldokapablon; la modeloj (la 30) ne estas kartoj. Se la dosiero estas uzata sen la ilaro (post `fff-kit/build.mjs remove`), la sekcio montras mesaĝon kaj la resto de la gvidilo funkcias normale.

### Travidebleco kaj sekurkopio (fff-kit)

Alklako (aŭ Enter) sur la montrata versio (`v 1.1.0 · 2026-10-14`) malfermas la fenestron "Travidebleco": la deklaritaj retaj gastigantoj (0 eksteraj petoj), la lokaj konservaj ŝlosiloj kun grandoj, la uzataj API-oj, la grando kaj SHA-256 de la dosiero (kun kontrolilo por elŝutita dosiero) kaj la **sekurkopio** de la datumoj de la aplikaĵo al `.fff.json`-dosiero (laŭvole ĉifrita per pasvorto, AES-GCM 256 / PBKDF2; la pasvorto ne estas rehavebla), importo kun konfirmo kaj forigo de la datumoj de la aplikaĵo. La ilaro (`fff-kit`, moduloj: core, label, bundle, srs) estas algluita en `index.html`, faras neniujn retajn petojn kaj ne ŝanĝas ekzistantajn datumojn; sen ĝi la aplikaĵo funkcias same. La sekurkopio ankaŭ ampleksas la progreson de ekzercado kaj la ekzistantajn ŝlosilojn `origami-done` / `origami-step`. La tekstoj de la ilaro estas en 8 lingvoj (ro, en, fr, it, es, pt, hu, de); **la tradukoj fr/it/es/pt/hu/de estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj**. La propra interfaco de la aplikaĵo restas en la rumana.

## Animitaj diagramoj kaj filtriloj de malfacileco (kontrolitaj en la kodo)

- **Animitaj diagramoj:** ekde 2.0.0 ĉiu el la 30 modeloj havas animitan faldon: la butono "▶ Animi la faldon" interpolas inter la formo de unu paŝo kaj la sekva, kaj "Animi la transiron al la sekva paŝo" faras tion aŭtomate je "Antaŭen". Ĉiuj 187 paŝtransiroj en la 30 modeloj havas komencan kaj finan formon, do ĉiuj povas esti animitaj. Ĝi respektas `prefers-reduced-motion` (kun ĝi la paŝo simple ŝanĝiĝas). La animacio estas skema interpolado de la konturo, ne fizika simulado de la papero.
- **Filtriloj de malfacileco:** la ĉipoj Komencanto / Meznivela / Altnivela (15 / 11 / 4 modeloj), kombineblaj kun la tipa filtrilo, la serĉo kaj Ĉiuj / Farotaj / Faritaj; ordigo laŭ malfacileco aŭ tempo; malfacileco markita sur la kartoj.
- Nenio devas esti aldonita pri ĉi tiuj du punktoj; ĉi tiu versio nur dokumentas ilin.

## Uzogvidilo

1. Malfermu la paĝon kaj elektu sekcion el la supra menuo (en poŝtelefono, la butono ☰).
2. Legu "Faldajn simbolojn" kaj "Komplekslajn teknikojn" antaŭ la unua modelo.
3. En "Bazoj" rulumu ĉiun strion de paŝoj horizontale (per muso, fingro aŭ klavaro, post doni al ĝi fokuson).
4. En "Modeloj" serĉu laŭ nomo aŭ filtru laŭ nivelo kaj tipo.
5. Premu modelon; sekvu la diagramon kaj la tekston kaj moviĝu tra la paŝoj per "Antaŭen →" aŭ per la dekstra sago.
6. Fine premu "Marki kiel farita"; la karto ricevas la markon "Farita ✓".
7. Por papera kopio, premu ⎙ en la spektilo.

## Privateco kaj reto

- Loka konservado (aldonita en v1.1.0): la ekzercado kun interspacigita ripetado tenas sian progreson en la ŝlosiloj `fff.origami.srs.origami` kaj `fff.origami.srs.__decks`.
- Loka konservado: oni uzas `localStorage`, kun la ŝlosiloj `origami-done` (la modeloj markitaj "faritaj") kaj `origami-step` (la lasta vidita paŝo por modelo). Se la retumilo blokas konservadon, la aplikaĵo funkcias sen ĝi.
- Reto: ne ekzistas eksteraj alvokoj (mi trovis neniun `fetch`, skriptojn, tiparojn aŭ bildojn de aliaj gastigantoj en la kodo). La paĝo ankaŭ enhavas Content-Security-Policy (skripto laŭ haketo, sen `'unsafe-inline'` por skriptoj), kiu malpermesas eksterajn konektojn kaj rimedojn.
- Permesoj de la retumilo: ĝi petas neniun. Ĝi enhavas nek telemetrion nek konton.

## Limoj kaj avertoj

- La instrukcioj estas didaktaj rekonstruoj, kaj la diagramoj estas skemaj, ne skalaj desegnoj. Mi ne povis fizike kontroli ĉiun el la 30 modeloj sur papero; kelkaj paŝoj estas proksimumaj (anguloj, proporcioj) kaj povas diferenci de la versioj en libroj. Por la altnivelaj modeloj komparu kun origamia libro.
- "Tradicia / populara" signifas modelon en populara cirkulado. La atribuo estas montrata en la spektilo: kie la aŭtoro estas konata (ekzemple la modulo Sonobe — Mitsunobu Sonobe; "Toshie's Jewel" — Toshie Takahama) li aŭ ŝi estas nomata, kaj kie la deveno ne estis kontrolita, tio estas dirita eksplicite.
- Kelkaj modeloj (ventumilo, 6-pinta stelo) uzas paperon, kiu ne estas simpla kvadrato; ili ne sekvas la klasikan regulon "unu kvadrato, sen tranĉoj". "Banknota ringo": ekzercu sur papero kaj kontrolu la lokan leĝaron antaŭ ol faldi realan monon.
- La diagramoj uzas la punktitan linion por "monto"; en libroj kutime oni uzas la strek-punktan linion.
- La etoso sekvas `prefers-color-scheme` (aŭtomata malhela reĝimo).

## Loka funkciigo / senrete

Elŝutu `index.html` kaj malfermu ĝin en retumilo; ĝi ne bezonas interreton.

## Historio / Ŝanĝoprotokolo


### 2.0.1 — 2026-10-27

Nur teksto: README precize diras, kion kovras la animitaj diagramoj kaj la filtriloj de malfacileco (kontrolite en la kodo), linioj Stato / Senrete. Vidu CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma teksta grandeco.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracioj, protekto kontraŭ klaketrabado (clickjacking)

### 14 oktobro 2026 (v1.1.0)
- Sekcio "Ekzercado" kun interspacigita ripetado (fff-kit `srs`); fff-kit (Travidebleco + sekurkopio). La katalogo de modeloj kaj la diagramoj ne ŝanĝiĝis.

### 12 oktobro 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: En poŝtelefono la paĝo ne plu saltas al la ekzercpanelo dum ŝargo (la fokuso kaj la rulpozicio estas restarigitaj); teksto ≥ 12 px; la diagramoj jam adaptiĝas (la strio de paŝoj rulumiĝas horizontale).

- 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo

### 11 oktobro 2026 (tria enskribo)
- Eksporto/importo de progreso (JSON), testita: eksporto, loka forigo, importo, nevalida dosiero.
- Noto en la spektilo por altnivelaj modeloj, pri la skema naturo de la diagramoj.

### 11 oktobro 2026
- Nova: progresa nombrilo, stata filtrilo, "Elektu modelon por mi", daŭrigo de la lasta paŝo, Home/End, la ŝparvojo `/`, rekomenco de filtriloj; CSP kun haketo por la skripto. README: korektite, ke malhela reĝimo ekzistas. Ekrankopio ĝisdatigita.
- Alirebleco: la titoloj de la kartoj (simboloj, teknikoj, modeloj, konsiloj) nun estas `h3` sub la sekcioj `h2` (axe: 0 malobservoj).
- Gruo: paŝo 6 (petala faldo) estis dividita en du diagramojn (la levo kun la referencaj faldlinioj kaj la rezulto "petalo"), do la modelo nun havas 14 paŝojn; Ĉapelo: la faldado de la rando estas detaligita aparte sur la antaŭo kaj malantaŭo de la papero (5 paŝoj).
- La diagramoj restas skemaj; tre mallongaj modeloj (ekzemple la Fiŝo, 4 paŝoj) ne estis plilongigitaj.

## Licenco

MIT — vidu la dosieron LICENSE.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo

ORIGAMI estas unudosiera, senreta gvidilo pri origamio en la rumana lingvo: notaciaj simboloj, 5 komplekslaj teknikoj, 8 bazoj kaj 30 modeloj paŝo post paŝo kun skemaj SVG-diagramoj. Ĝi faras neniujn retajn petojn, havas nenian telemetrion kaj konservas en localStorage nur liston de "faritaj". La paŝa spektilo estas alirebla per klavaro (fokuskaptilo, Esc, sagoj) kaj presas ĉiujn paŝojn de modelo. La instrukcioj estas didaktaj rekonstruoj kaj ne ĉiuj estis kontrolitaj sur papero; la atribuo de la modeloj estas montrata en la aplikaĵo, kun "nekontrolita" kie la deveno ne povis esti konfirmita.

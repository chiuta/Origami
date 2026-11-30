# ORIGAMI — umenie skladania papiera

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.1.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná (2.0.1). Diagramy skladania sú schematické; pri pokročilých modeloch ich porovnajte s publikovaným diagramom.

**Offline:** áno, úplne. Žiadne externé požiadavky; sprievodca, animácie a časť s precvičovaním fungujú bez siete.

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Offline sprievodca origami v jedinom súbore HTML: symboly skladania, techniky, základné bázy a 30 modelov krok za krokom.

**Naživo:** https://chiuta.github.io/Origami/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

ORIGAMI je interaktívny sprievodca v rumunčine: krátky historický úvod, symboly notácie Yoshizawa–Randlett, 5 zložených techník, 8 báz a katalóg 30 modelov so schematickými diagramami SVG a opismi krok za krokom. Otvára sa z jediného súboru `index.html`, bez servera a bez účtu.

## Funkcie

Overené v kóde a v prehliadači (Chromium, Playwright):
- **Novinka v 2.0.0:** animované zloženia, zaznamenávanie vlastných modelov krok za krokom (ukladá sa lokálne do `origami-mine`), tlačiteľný hárok (zoznam alebo mriežka, stiahnutie ako samostatný HTML), hviezdičky obtiažnosti, zoraďovanie a detský režim.
- Katalóg 30 modelov, filtrovateľný podľa úrovne (začiatočník / stredný / pokročilý) a typu (tradičné-populárne / pohyblivé / modulárne), s vyhľadávaním bez diakritiky (napríklad „palarie“ nájde „Pălărie“).
- Zobrazovač krokov (diagram SVG + text) s tlačidlami Späť / Ďalej, ukazovateľom priebehu a navigáciou šípkami vľavo/vpravo; Esc ho zavrie.
- Dialóg zachytáva fokus (Tab / Shift+Tab), počas otvorenia blokuje zvyšok stránky a pri zatvorení vráti fokus na kartu modelu.
- „Označiť ako hotové“ (ukladá sa lokálne, pozri nižšie).
- Tlač: zo zobrazovača sa tlačia všetky kroky modelu, nielen aktuálny krok.
- Každý model zobrazuje svoje pripísanie autorstva (tradičný / známy autor / „neoverené“).
- Postup: počítadlo „Hotovo: N z 30“, filter Všetky / Na urobenie / Hotové, tlačidlo „Vyber mi model“ (náhodne vyberie spomedzi ešte nehotových v aktuálnom filtri), tlačidlo „Obnoviť filtre“, keď nie sú žiadne výsledky.
- Zobrazovač si pamätá posledný videný krok každého modelu („Pokračovanie od kroku N“); Home / End skočia na prvý / posledný krok; kláves `/` presunie fokus na vyhľadávanie.
- „Exportovať postup“ / „Importovať postup“: záloha v súbore `origami-progres.json` (hotové modely a posledný videný krok); pri importe sa prijímajú iba platné súbory ORIGAMI, neznáme modely sa ignorujú a existujúci postup sa nemaže.
- Pri modeloch pokročilej úrovne zobrazovač ukáže poznámku: diagramy sú schematické, prednosť má text krokov, odporúča sa cvičný papier a porovnanie s publikovaným diagramom.
- Rešpektuje `prefers-reduced-motion`; rozloženie vhodné pre mobily (testované pri 390 px, bez vodorovného posúvania).

## Nové funkcie (v1.1.0, 14. októbra 2026)

### Precvičovanie s rozloženým opakovaním
Nová časť „Precvičovanie“ (menu → Precvičovanie): kartičky **predná/zadná strana** pre **symboly skladania, zložené techniky, bázy a slovník** (predná strana = „Symbol skladania: …“, „Technika: …“, „Báza: …“, „Slovník: …“; zadná strana = popis z aplikácie). Sami sa hodnotíte tlačidlami „Znova / Ťažké / Dobré / Ľahké“ (klávesy 1–4; Medzerník ukáže odpoveď); algoritmus je **SM-2** (Woźniak, 1990), najviac 20 nových kartičiek denne, so štatistikou (na opakovanie, nové, zrelé, udržanie) a exportom balíka do `.fff.json`. Používa modul `srs` z fff-kit; kartičky sa tvoria z textov aplikácie, nie z externých zdrojov.
- **Ukladanie:** postup sa uchováva v `localStorage` (kľúče `fff.origami.srs.origami` a `fff.origami.srs.__decks`), iba v tomto prehliadači; dá sa vymazať cez „Transparentnosť“ → „Vymazať“.
- **Obmedzenia:** kartičky preverujú *slovník a notáciu*, nie zručnosť skladania; modely (tých 30) nie sú kartičky. Ak sa súbor používa bez súpravy (po `fff-kit/build.mjs remove`), časť zobrazí správu a zvyšok sprievodcu funguje normálne.

### Transparentnosť a záloha (fff-kit)

Kliknutie (alebo Enter) na zobrazenú verziu (`v 1.1.0 · 2026-10-14`) otvorí okno „Transparentnosť“: deklarované sieťové hostiteľské servery (0 externých požiadaviek), kľúče lokálneho úložiska s veľkosťami, použité API, veľkosť a SHA-256 súboru (s kontrolou pre stiahnutý súbor) a **záloha** údajov aplikácie do súboru `.fff.json` (voliteľne zašifrovaná heslom, AES-GCM 256 / PBKDF2; heslo sa nedá obnoviť), import s potvrdením a vymazanie údajov aplikácie. Súprava (`fff-kit`, moduly: core, label, bundle, srs) je vložená do `index.html`, nevykonáva sieťové požiadavky a nemení existujúce údaje; bez nej aplikácia funguje rovnako. Záloha zahŕňa aj postup precvičovania a existujúce kľúče `origami-done` / `origami-step`. Texty súpravy sú v 8 jazykoch (ro, en, fr, it, es, pt, hu, de); **preklady fr/it/es/pt/hu/de sú automatické a neoverili ich rodení hovoriaci**. Vlastné rozhranie aplikácie zostáva v rumunčine.

## Animované diagramy a filtre obtiažnosti (overené v kóde)

- **Animované diagramy:** od 2.0.0 má každý z 30 modelov animované zloženie: tlačidlo „▶ Animovať zloženie“ interpoluje medzi tvarom jedného kroku a nasledujúceho a „Animovať prechod na ďalší krok“ to robí automaticky pri „Ďalej“. Všetkých 187 prechodov medzi krokmi v 30 modeloch má východiskový a koncový tvar, takže sa dajú animovať všetky. Rešpektuje `prefers-reduced-motion` (s ním sa krok jednoducho zmení). Animácia je schematická interpolácia obrysu, nie fyzikálna simulácia papiera.
- **Filtre obtiažnosti:** čipy Začiatočník / Stredný / Pokročilý (15 / 11 / 4 modely), kombinovateľné s filtrom typu, vyhľadávaním a Všetky / Na urobenie / Hotové; zoraďovanie podľa obtiažnosti alebo času; obtiažnosť je vyznačená na kartách.
- Pre tieto dva body netreba nič pridávať; táto verzia ich len dokumentuje.

## Používateľská príručka

1. Otvorte stránku a v hornom menu vyberte časť (na mobile tlačidlo ☰).
2. Pred prvým modelom si prečítajte „Symboly skladania“ a „Zložené techniky“.
3. V „Bázach“ posúvajte každý pás krokov vodorovne (myšou, prstom alebo klávesnicou po presunutí fokusu na ňu).
4. V „Modeloch“ vyhľadávajte podľa názvu alebo filtrujte podľa úrovne a typu.
5. Stlačte model; sledujte diagram a text a medzi krokmi sa pohybujte tlačidlom „Ďalej →“ alebo šípkou vpravo.
6. Na konci stlačte „Označiť ako hotové“; karta dostane značku „Hotovo ✓“.
7. Pre papierovú kópiu stlačte ⎙ v zobrazovači.

## Súkromie a sieť

- Lokálne úložisko (pridané vo v1.1.0): precvičovanie s rozloženým opakovaním uchováva svoj postup v kľúčoch `fff.origami.srs.origami` a `fff.origami.srs.__decks`.
- Lokálne úložisko: používa sa `localStorage` s kľúčmi `origami-done` (modely označené ako „hotové“) a `origami-step` (posledný videný krok podľa modelu). Ak prehliadač úložisko blokuje, aplikácia funguje bez neho.
- Sieť: žiadne externé volania (v kóde som nenašiel `fetch`, skripty, písma ani obrázky z iných hostiteľov). Stránka obsahuje aj Content-Security-Policy (skript podľa hashu, bez `'unsafe-inline'` pre skripty), ktorá zakazuje externé pripojenia a zdroje.
- Povolenia prehliadača: nežiada žiadne. Neobsahuje telemetriu ani účet.

## Obmedzenia a upozornenia

- Pokyny sú didaktické rekonštrukcie a diagramy sú schematické, nie výkresy v mierke. Nemohol som fyzicky overiť každý z 30 modelov na papieri; niektoré kroky sú približné (uhly, proporcie) a môžu sa líšiť od verzií v knihách. Pri pokročilých modeloch porovnajte s knihou o origami.
- „Tradičný / populárny“ znamená model v ľudovom obehu. Pripísanie autorstva sa zobrazuje v zobrazovači: tam, kde je autor známy (napríklad modul Sonobe — Mitsunobu Sonobe; „Toshie's Jewel“ — Toshie Takahama), je uvedený, a tam, kde pôvod nebol overený, sa to výslovne uvádza.
- Niektoré modely (vejár, 6-cípa hviezda) používajú papier, ktorý nie je jednoduchý štvorec; nedodržiavajú klasické pravidlo „jeden štvorec, bez strihania“. „Prsteň z bankovky“: precvičte si to na papieri a pred skladaním skutočných peňazí si overte miestnu legislatívu.
- Diagramy používajú bodkovanú čiaru pre „horu“; v knihách sa zvyčajne používa čiarkovaná čiara s bodkou.
- Motív sleduje `prefers-color-scheme` (automatický tmavý režim).

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači; internet nie je potrebný.

## História / Zoznam zmien


### 2.0.1 — 2026-10-27

Iba text: README presne uvádza, čo pokrývajú animované diagramy a filtre obtiažnosti (overené v kóde), riadky Stav / Offline. Pozri CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dotykové ciele a minimálna veľkosť textu.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu

### 14. októbra 2026 (v1.1.0)
- Časť „Precvičovanie“ s rozloženým opakovaním (fff-kit `srs`); fff-kit (Transparentnosť + záloha). Katalóg modelov a diagramy sa nezmenili.

### 12. októbra 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: Na mobile stránka pri načítaní už neskáče na panel precvičovania (fokus a poloha posúvania sa obnovujú); text ≥ 12 px; diagramy sa už škálujú (pás krokov sa posúva vodorovne).

- 1.0.0 — 2026-10-12: v aplikácii sa zobrazuje verzia a dátum poslednej aktualizácie

### 11. októbra 2026 (tretí záznam)
- Export/import postupu (JSON), otestované: export, lokálne vymazanie, import, neplatný súbor.
- Poznámka v zobrazovači pri pokročilých modeloch o schematickosti diagramov.

### 11. októbra 2026
- Nové: počítadlo postupu, filter stavu, „Vyber mi model“, pokračovanie od posledného kroku, Home/End, skratka `/`, obnovenie filtrov; CSP s hashom pre skript. README: opravené, že tmavý režim existuje. Snímka obrazovky aktualizovaná.
- Prístupnosť: nadpisy kariet (symboly, techniky, modely, tipy) sú teraz `h3` pod sekciami `h2` (axe: 0 porušení).
- Žeriav: krok 6 (lupeňové zloženie) sa rozdelil na dva diagramy (zdvihnutie s pomocnými ohybmi a výsledok „lupeň“), takže model má teraz 14 krokov; Klobúk: skladanie okraja je podrobne opísané osobitne na prednej a zadnej strane papiera (5 krokov).
- Diagramy zostávajú schematické; veľmi krátke modely (napríklad Ryba, 4 kroky) sa nepredlžovali.

## Licencia

MIT — pozri súbor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie

ORIGAMI je offline sprievodca origami v rumunčine v jedinom súbore: symboly notácie, 5 zložených techník, 8 báz a 30 modelov krok za krokom so schematickými diagramami SVG. Nevykonáva sieťové požiadavky, nemá telemetriu a v localStorage uchováva iba kontrolný zoznam „hotové“. Zobrazovač krokov je ovládateľný klávesnicou (zachytenie fokusu, Esc, šípky) a tlačí všetky kroky modelu. Pokyny sú didaktické rekonštrukcie a nie všetky boli overené na papieri; pripísanie autorstva modelov sa zobrazuje v aplikácii, s označením „neoverené“ tam, kde sa pôvod nepodarilo potvrdiť.

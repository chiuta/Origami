# ORIGAMI — Umění skládání papíru

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.1.3 · **Poslední aktualizace:** 22. 11. 2026

**Stav:** stabilní (2.0.1). Skládací diagramy jsou schematické; u pokročilých modelů porovnávejte s publikovaným diagramem.

**Offline:** ano, kompletně. Žádné externí požadavky; průvodce, animace i sekce procvičování fungují bez sítě.

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Offline průvodce origami v jediném souboru HTML: symboly skládání, techniky, základní tvary a 30 modelů krok za krokem.

**Živě:** https://chiuta.github.io/Origami/

![Screenshot](screenshot.en.png)

## Co to je

ORIGAMI je interaktivní průvodce v rumunštině: stručný historický úvod, symboly notace Yošizawa–Randlett, 5 složených technik, 8 základních tvarů a katalog 30 modelů se schematickými diagramy SVG a popisy krok za krokem. Otevírá se z jediného souboru `index.html`, bez serveru a bez účtu.

## Funkce

Ověřeno v kódu a v prohlížeči (Chromium, Playwright):
- **Novinka ve verzi 2.0.0:** animovaná skládání, nahrávání vlastních modelů krok za krokem (ukládá se lokálně v `origami-mine`), tisknutelný list (seznam nebo mřížka, samostatné stažení HTML), hvězdičky obtížnosti, řazení a dětský režim.
- Katalog 30 modelů, filtrovatelný podle úrovně (začátečník / středně pokročilý / pokročilý) a typu (tradiční-oblíbený / akční / modulární), s vyhledáváním bez diakritiky (například „palarie“ najde „Pălărie“).
- Prohlížeč kroků (diagram SVG + text) s tlačítky Zpět / Další, ukazatelem postupu a navigací šipkami vlevo/vpravo; Esc jej zavře.
- Dialog zachytává fokus (Tab / Shift+Tab), po dobu otevření blokuje zbytek stránky a při zavření vrací fokus na kartu modelu.
- „Označit jako hotové“ (uloženo lokálně, viz níže).
- Tisk: z prohlížeče se tisknou všechny kroky modelu, nejen aktuální krok.
- Každý model zobrazuje svou atribuci (tradiční / známý autor / „neověřeno“).
- Postup: počítadlo „Hotovo: N z 30“, filtr Vše / K udělání / Hotovo, tlačítko „Vyber mi model“ (vybírá náhodně z dosud nehotových v aktuálním filtru), tlačítko „Obnovit filtry“, když nejsou žádné výsledky.
- Prohlížeč si pamatuje poslední zobrazený krok každého modelu („Pokračování od kroku N“); Home / End skočí na první / poslední krok; klávesa `/` přesune fokus na vyhledávání.
- „Exportovat postup“ / „Importovat postup“: záloha do souboru `origami-progres.json` (hotové modely a poslední zobrazený krok); při importu se přijímají pouze platné soubory ORIGAMI, neznámé modely se ignorují a stávající postup se nemaže.
- U modelů pokročilé úrovně prohlížeč zobrazuje poznámku: diagramy jsou schematické, text kroku má přednost, doporučuje se cvičný papír a porovnání s publikovaným diagramem.
- Respektuje `prefers-reduced-motion`; rozvržení vhodné pro mobily (testováno na 390 px, bez vodorovného posouvání).

## Nové funkce (v1.1.0, 14. října 2026)

### Procvičování s rozloženým opakováním
Nová sekce „Procvičování“ (nabídka → Procvičování): kartičky **líc/rub** pro **symboly skládání, složené techniky, základní tvary a slovníček** (líc = „Symbol skládání: …“, „Technika: …“, „Základní tvar: …“, „Slovníček: …“; rub = popis z aplikace). Sami se hodnotíte tlačítky „Znovu / Těžké / Dobré / Snadné“ (klávesy 1–4; mezerník zobrazí odpověď); algoritmus je **SM-2** (Woźniak, 1990), nejvýše 20 nových kartiček denně, se statistikami (k opakování, nové, zralé, udržení) a exportem balíčku do `.fff.json`. Používá modul `srs` z fff-kit; kartičky se vytvářejí z textů aplikace, nikoli z externích zdrojů.
- **Ukládání:** postup se uchovává v `localStorage` (klíče `fff.origami.srs.origami` a `fff.origami.srs.__decks`), pouze v tomto prohlížeči; lze jej smazat v „Transparentnost“ → „Smazat“.
- **Omezení:** kartičky zkoušejí *slovní zásobu a notaci*, nikoli dovednost skládání; modely (těch 30) kartičkami nejsou. Pokud se soubor používá bez sady (po `fff-kit/build.mjs remove`), sekce zobrazí zprávu a zbytek průvodce funguje normálně.

### Transparentnost a záloha (fff-kit)

Kliknutí (nebo Enter) na zobrazenou verzi (`v 1.1.0 · 2026-10-14`) otevře okno „Transparentnost“: deklarované síťové hostitele (0 externích požadavků), klíče lokálního úložiště s velikostmi, použitá API, velikost a SHA-256 souboru (s kontrolou stažného souboru) a **zálohu** dat aplikace do souboru `.fff.json` (volitelně šifrovanou heslem, AES-GCM 256 / PBKDF2; heslo nelze obnovit), import s potvrzením a smazání dat aplikace. Sada (`fff-kit`, moduly: core, label, bundle, srs) je vložena do `index.html`, nedělá žádné síťové požadavky a nemění existující data; bez ní aplikace funguje stejně. Záloha zahrnuje také postup v procvičování a stávající klíče `origami-done` / `origami-step`. Texty sady jsou v 8 jazycích (ro, en, fr, it, es, pt, hu, de); **překlady fr/it/es/pt/hu/de jsou automatické a rodilými mluvčími neověřené**. Vlastní rozhraní aplikace zůstává v rumunštině.

## Animované diagramy a filtry obtížnosti (ověřeno v kódu)

- **Animované diagramy:** od verze 2.0.0 má každý z 30 modelů animované skládání: tlačítko „▶ Animovat skládání“ interpoluje mezi tvarem jednoho kroku a dalšího a „Animovat přechod na další krok“ to dělá automaticky při „Další“. Všech 187 přechodů mezi kroky ve 30 modelech má počáteční a koncový tvar, takže všechny lze animovat. Respektuje `prefers-reduced-motion` (s ním se krok jednoduše změní). Animace je schematická interpolace obrysu, nikoli fyzikální simulace papíru.
- **Filtry obtížnosti:** čipy Začátečník / Středně pokročilý / Pokročilý (15 / 11 / 4 modely), kombinovatelné s filtrem typu, vyhledáváním a Vše / K udělání / Hotovo; řazení podle obtížnosti nebo času; obtížnost vyznačená na kartách.
- Pro tyto dva body není třeba nic přidávat; tato verze je pouze dokumentuje.

## Uživatelská příručka

1. Otevřete stránku a vyberte sekci v horní nabídce (na mobilu tlačítkem ☰).
2. Před prvním modelem si přečtěte „Symboly skládání“ a „Složené techniky“.
3. V „Základních tvarech“ posouvejte každý pás kroků vodorovně (myší, prstem nebo klávesnicí po přesunutí fokusu).
4. V „Modelech“ vyhledávejte podle názvu nebo filtrujte podle úrovně a typu.
5. Stiskněte model; sledujte diagram a text a mezi kroky se pohybujte tlačítkem „Další →“ nebo pravou šipkou.
6. Na konci stiskněte „Označit jako hotové“; karta získá odznak „Hotovo ✓“.
7. Pro papírovou kopii stiskněte v prohlížeči ⎙.

## Soukromí a síť

- Lokální úložiště (přidáno ve v1.1.0): procvičování s rozloženým opakováním uchovává svůj postup v klíčích `fff.origami.srs.origami` a `fff.origami.srs.__decks`.
- Lokální úložiště: používá se `localStorage` s klíči `origami-done` (modely označené jako „hotové“) a `origami-step` (poslední zobrazený krok každého modelu). Pokud prohlížeč úložiště zablokuje, aplikace funguje bez něj.
- Síť: neexistují žádná externí volání (v kódu jsem nenašel žádné `fetch`, skripty, písma ani obrázky z jiných hostitelů). Stránka také obsahuje Content-Security-Policy (skript podle hashe, bez `'unsafe-inline'` pro skripty), která zakazuje externí spojení a zdroje.
- Oprávnění prohlížeče: žádná nevyžaduje. Neobsahuje telemetrii ani účet.

## Omezení a upozornění

- Návody jsou didaktické rekonstrukce a diagramy jsou schematické, nikoli výkresy v měřítku. Nemohl jsem fyzicky ověřit každý z 30 modelů na papíře; některé kroky jsou přibližné (úhly, proporce) a mohou se lišit od verzí v knihách. U pokročilých modelů porovnávejte s knihou o origami.
- „Tradiční / oblíbený“ znamená model v běžném oběhu. Atribuce se zobrazuje v prohlížeči: kde je autor znám (například modul Sonobe — Mitsunobu Sonobe; „Toshie's Jewel“ — Toshie Takahama), je uveden jménem, a kde původ nebyl ověřen, je to výslovně uvedeno.
- Některé modely (vějíř, 6cípá hvězda) používají papír, který není prostý čtverec; neřídí se klasickým pravidlem „jeden čtverec, žádné střihy“. „Prsten z bankovky“: cvičte na papíru a před skládáním skutečných peněz si ověřte místní právní předpisy.
- Diagramy používají tečkovanou čáru pro „horu“; v knihách se obvykle používá čerchovaná čára.
- Motiv se řídí `prefers-color-scheme` (automatický tmavý režim).

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; nevyžaduje internet.

## Historie / Seznam změn


### 2.0.1 — 2026-10-27

Pouze text: README přesně uvádí, co animované diagramy a filtry obtížnosti pokrývají (ověřeno v kódu), řádky Stav / Offline. Viz CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dotyková místa a minimální velikost textu.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu

### 14. října 2026 (v1.1.0)
- Sekce „Procvičování“ s rozloženým opakováním (fff-kit `srs`); fff-kit (Transparentnost + záloha). Katalog modelů a diagramy se nezměnily.

### 12. října 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: Na mobilu už stránka při načtení neskáče na panel procvičování (fokus a pozice posouvání se obnovují); text ≥ 12 px; diagramy se již škálují (pás kroků se posouvá vodorovně).

- 1.0.0 — 2026-10-12: v aplikaci se zobrazuje verze a datum poslední aktualizace

### 11. října 2026 (třetí záznam)
- Export/import postupu (JSON), otestováno: export, lokální smazání, import, neplatný soubor.
- Poznámka v prohlížeči u pokročilých modelů o schematičnosti diagramů.

### 11. října 2026
- Nové: počítadlo postupu, filtr stavu, „Vyber mi model“, pokračování od posledního kroku, Home/End, zkratka `/`, obnovení filtrů; CSP s hashem pro skript. README: opraveno, že tmavý režim existuje. Screenshot aktualizován.
- Přístupnost: názvy karet (symboly, techniky, modely, tipy) jsou nyní `h3` pod sekcemi `h2` (axe: 0 porušení).
- Jeřáb: krok 6 (lupenový sklad) byl rozdělen na dva diagramy (zvednutí s referenčními záhyby a výsledek „lupen“), model má nyní 14 kroků; Klobouk: skládání okraje je podrobně rozepsáno zvlášť na líci a rubu papíru (5 kroků).
- Diagramy zůstávají schematické; velmi krátké modely (například Ryba, 4 kroky) nebyly prodlouženy.

## Licence

MIT — viz soubor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Souhrn

ORIGAMI je offline průvodce origami v rumunštině v jediném souboru: symboly notace, 5 složených technik, 8 základních tvarů a 30 modelů krok za krokem se schematickými diagramy SVG. Nevytváří žádné síťové požadavky, nemá telemetrii a v localStorage ukládá pouze seznam „hotových“. Prohlížeč kroků je přístupný z klávesnice (zachycení fokusu, Esc, šipky) a tiskne všechny kroky modelu. Návody jsou didaktické rekonstrukce a nebyly všechny ověřeny na papíře; atribuce modelů se zobrazuje v aplikaci, s „neověřeno“ tam, kde nebylo možné původ potvrdit.

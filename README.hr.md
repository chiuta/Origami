# ORIGAMI — umijeće savijanja papira

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.1.3 · **Posljednje ažuriranje:** 2026-11-22

**Status:** stabilna (2.0.1). Dijagrami savijanja su shematski; za napredne modele usporedite ih s objavljenim dijagramom.

**Izvan mreže:** da, potpuno. Bez vanjskih zahtjeva; vodič, animacije i odjeljak za vježbu rade bez mreže.

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Vodič za origami izvan mreže u jednoj HTML datoteci: simboli savijanja, tehnike, temeljne baze i 30 modela korak po korak.

**Uživo:** https://chiuta.github.io/Origami/

![Snimka zaslona](screenshot.en.png)

## Što je to

ORIGAMI je interaktivni vodič na rumunjskom jeziku: kratak povijesni uvod, simboli notacije Yoshizawa–Randlett, 5 složenih tehnika, 8 baza i katalog od 30 modela sa shematskim SVG dijagramima i opisima korak po korak. Otvara se iz jedne datoteke `index.html`, bez poslužitelja i bez računa.

## Značajke

Provjereno u kodu i u pregledniku (Chromium, Playwright):
- **Novo u 2.0.0:** animirani pregibi, snimanje vlastitih modela korak po korak (pohranjuje se lokalno u `origami-mine`), list za ispis (popis ili mreža, preuzimanje kao samostalni HTML), zvjezdice težine, sortiranje i dječji način rada.
- Katalog od 30 modela, koji se može filtrirati po razini (početnik / srednji / napredni) i vrsti (tradicionalni-popularni / pokretni / modularni), s pretraživanjem bez dijakritika (na primjer, „palarie” pronalazi „Pălărie”).
- Preglednik koraka (SVG dijagram + tekst) s gumbima Natrag / Dalje, trakom napretka i navigacijom strelicama lijevo/desno; Esc ga zatvara.
- Dijalog zadržava fokus (Tab / Shift+Tab), blokira ostatak stranice dok je otvoren i pri zatvaranju vraća fokus na karticu modela.
- „Označi kao gotovo” (sprema se lokalno, vidi u nastavku).
- Ispis: iz preglednika ispisuju se svi koraci modela, a ne samo trenutni korak.
- Svaki model prikazuje svoje autorstvo (tradicionalni / poznati autor / „neprovjereno”).
- Napredak: brojač „Gotovo: N od 30”, filtar Svi / Za napraviti / Gotovi, gumb „Odaberi mi model” (nasumično bira među još nedovršenima u trenutnom filtru), gumb „Poništi filtre” kad nema rezultata.
- Preglednik pamti zadnji viđeni korak za svaki model („Nastavljeno od koraka N”); Home / End skaču na prvi / zadnji korak; tipka `/` premješta fokus na pretraživanje.
- „Izvezi napredak” / „Uvezi napredak”: sigurnosna kopija u datoteci `origami-progres.json` (gotovi modeli i zadnji viđeni korak); pri uvozu prihvaćaju se samo ispravne ORIGAMI datoteke, nepoznati modeli se zanemaruju, a postojeći napredak se ne briše.
- Za modele naprednog stupnja preglednik prikazuje napomenu: dijagrami su shematski, tekst koraka ima prednost, preporučuje se papir za vježbu i usporedba s objavljenim dijagramom.
- Poštuje `prefers-reduced-motion`; raspored prilagođen mobilnim uređajima (testirano na 390 px, bez vodoravnog pomicanja).

## Nove značajke (v1.1.0, 14. listopada 2026.)

### Vježba s razmaknutim ponavljanjem
Novi odjeljak „Vježba” (izbornik → Vježba): kartice **prednja/stražnja strana** za **simbole savijanja, složene tehnike, baze i pojmovnik** (prednja strana = „Simbol savijanja: …”, „Tehnika: …”, „Baza: …”, „Pojmovnik: …”; stražnja strana = opis iz aplikacije). Sami se ocjenjujete s „Ponovno / Teško / Dobro / Lako” (tipke 1–4; Razmaknica prikazuje odgovor); algoritam je **SM-2** (Woźniak, 1990), najviše 20 novih kartica dnevno, sa statistikom (za ponavljanje, nove, zrele, zadržavanje) i izvozom špila u `.fff.json`. Koristi modul `srs` iz fff-kit; kartice se stvaraju iz tekstova aplikacije, a ne iz vanjskih izvora.
- **Pohrana:** napredak se čuva u `localStorage` (ključevi `fff.origami.srs.origami` i `fff.origami.srs.__decks`), samo u ovom pregledniku; može se obrisati iz „Transparentnost” → „Obriši”.
- **Ograničenja:** kartice provjeravaju *rječnik i notaciju*, a ne vještinu savijanja; modeli (njih 30) nisu kartice. Ako se datoteka koristi bez kompleta (nakon `fff-kit/build.mjs remove`), odjeljak prikazuje poruku, a ostatak vodiča radi normalno.

### Transparentnost i sigurnosna kopija (fff-kit)

Klik (ili Enter) na prikazanu verziju (`v 1.1.0 · 2026-10-14`) otvara prozor „Transparentnost”: deklarirani mrežni poslužitelji (0 vanjskih zahtjeva), ključevi lokalne pohrane s veličinama, korištena sučelja API, veličina i SHA-256 datoteke (s provjerom za preuzetu datoteku) te **sigurnosna kopija** podataka aplikacije u datoteku `.fff.json` (po želji šifrirana lozinkom, AES-GCM 256 / PBKDF2; lozinka se ne može povratiti), uvoz uz potvrdu i brisanje podataka aplikacije. Komplet (`fff-kit`, moduli: core, label, bundle, srs) zalijepljen je u `index.html`, ne šalje mrežne zahtjeve i ne mijenja postojeće podatke; bez njega aplikacija radi jednako. Sigurnosna kopija uključuje i napredak vježbe te postojeće ključeve `origami-done` / `origami-step`. Tekstovi kompleta su na 8 jezika (ro, en, fr, it, es, pt, hu, de); **prijevodi fr/it/es/pt/hu/de su automatski i nisu provjereni od izvornih govornika**. Vlastito sučelje aplikacije ostaje na rumunjskom.

## Animirani dijagrami i filtri težine (provjereno u kodu)

- **Animirani dijagrami:** od 2.0.0 svaki od 30 modela ima animirani pregib: gumb „▶ Animiraj pregib” interpolira između oblika jednog koraka i sljedećeg, a „Animiraj prijelaz na sljedeći korak” to radi automatski pri „Dalje”. Svih 187 prijelaza između koraka u 30 modela ima početni i završni oblik, pa se svi mogu animirati. Poštuje `prefers-reduced-motion` (uz njega se korak jednostavno promijeni). Animacija je shematska interpolacija obrisa, a ne fizikalna simulacija papira.
- **Filtri težine:** čipovi Početnik / Srednji / Napredni (15 / 11 / 4 modela), koji se mogu kombinirati s filtrom vrste, pretraživanjem i Svi / Za napraviti / Gotovi; sortiranje po težini ili vremenu; težina je označena na karticama.
- Za ove dvije točke ne treba ništa dodavati; ova verzija ih samo dokumentira.

## Korisnički vodič

1. Otvorite stranicu i odaberite odjeljak iz gornjeg izbornika (na mobitelu, gumb ☰).
2. Prije prvog modela pročitajte „Simboli savijanja” i „Složene tehnike”.
3. U „Bazama” vodoravno pomičite svaku traku koraka (mišem, prstom ili tipkovnicom, nakon što joj date fokus).
4. U „Modelima” pretražujte po nazivu ili filtrirajte po razini i vrsti.
5. Pritisnite model; pratite dijagram i tekst te se krećite kroz korake s „Dalje →” ili desnom strelicom.
6. Na kraju pritisnite „Označi kao gotovo”; kartica dobiva oznaku „Gotovo ✓”.
7. Za papirnatu kopiju pritisnite ⎙ u pregledniku.

## Privatnost i mreža

- Lokalna pohrana (dodano u v1.1.0): vježba s razmaknutim ponavljanjem čuva svoj napredak u ključevima `fff.origami.srs.origami` i `fff.origami.srs.__decks`.
- Lokalna pohrana: koristi se `localStorage`, s ključevima `origami-done` (modeli označeni kao „gotovi”) i `origami-step` (zadnji viđeni korak po modelu). Ako preglednik blokira pohranu, aplikacija radi bez nje.
- Mreža: nema vanjskih poziva (u kodu nisam našao `fetch`, skripte, fontove ni slike s drugih poslužitelja). Stranica također sadrži Content-Security-Policy (skripta po hashu, bez `'unsafe-inline'` za skripte) koja zabranjuje vanjske veze i resurse.
- Dopuštenja preglednika: ne traži nijedno. Ne sadrži telemetriju ni račun.

## Ograničenja i upozorenja

- Upute su didaktičke rekonstrukcije, a dijagrami su shematski, a ne crteži u mjerilu. Nisam mogao fizički provjeriti svaki od 30 modela na papiru; neki koraci su približni (kutovi, proporcije) i mogu se razlikovati od verzija u knjigama. Za napredne modele usporedite s knjigom o origamiju.
- „Tradicionalni / popularni” znači model u narodnoj uporabi. Autorstvo je prikazano u pregledniku: gdje je autor poznat (na primjer, modul Sonobe — Mitsunobu Sonobe; „Toshie's Jewel” — Toshie Takahama) naveden je, a gdje podrijetlo nije provjereno, to je izričito rečeno.
- Neki modeli (lepeza, šesterokraka zvijezda) koriste papir koji nije običan kvadrat; ne slijede klasično pravilo „jedan kvadrat, bez rezanja”. „Prsten od novčanice”: vježbajte na papiru i provjerite lokalno zakonodavstvo prije savijanja pravog novca.
- Dijagrami koriste točkastu liniju za „planinu”; u knjigama se obično koristi crta–točka linija.
- Tema prati `prefers-color-scheme` (automatski tamni način rada).

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; internet nije potreban.

## Povijest / Dnevnik promjena


### 2.0.1 — 2026-10-27

Samo tekst: README točno navodi što obuhvaćaju animirani dijagrami i filtri težine (provjereno u kodu), retci Status / Izvan mreže. Vidi CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: ciljevi dodira i najmanja veličina teksta.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracija, zaštita od clickjackinga

### 14. listopada 2026. (v1.1.0)
- Odjeljak „Vježba” s razmaknutim ponavljanjem (fff-kit `srs`); fff-kit (Transparentnost + sigurnosna kopija). Katalog modela i dijagrami nisu se promijenili.

### 12. listopada 2026. (v1.0.0)
- 1.2.2 — 2026-10-22: Na mobitelu stranica pri učitavanju više ne skače na ploču vježbe (fokus i položaj pomicanja se vraćaju); tekst ≥ 12 px; dijagrami se već skaliraju (traka koraka pomiče se vodoravno).

- 1.0.0 — 2026-10-12: verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji

### 11. listopada 2026. (treći unos)
- Izvoz/uvoz napretka (JSON), testirano: izvoz, lokalno brisanje, uvoz, neispravna datoteka.
- Napomena u pregledniku za napredne modele, o shematskoj prirodi dijagrama.

### 11. listopada 2026.
- Novo: brojač napretka, filtar statusa, „Odaberi mi model”, nastavak od zadnjeg koraka, Home/End, prečac `/`, poništavanje filtara; CSP s hashom za skriptu. README: ispravljeno da tamni način rada postoji. Snimka zaslona ažurirana.
- Pristupačnost: naslovi kartica (simboli, tehnike, modeli, savjeti) sada su `h3` ispod odjeljaka `h2` (axe: 0 povreda).
- Ždral: korak 6 (savijanje latice) podijeljen je na dva dijagrama (podizanje s referentnim pregibima i rezultat „latica”), pa model sada ima 14 koraka; Šešir: savijanje oboda detaljno je opisano zasebno na prednjoj i stražnjoj strani papira (5 koraka).
- Dijagrami ostaju shematski; vrlo kratki modeli (na primjer, Riba, 4 koraka) nisu produljivani.

## Licenca

MIT — vidi datoteku LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak

ORIGAMI je vodič za origami na rumunjskom jeziku u jednoj datoteci, izvan mreže: simboli notacije, 5 složenih tehnika, 8 baza i 30 modela korak po korak sa shematskim SVG dijagramima. Ne šalje mrežne zahtjeve, nema telemetriju i u localStorage čuva samo popis „gotovo”. Preglednik koraka dostupan je tipkovnicom (zadržavanje fokusa, Esc, tipke sa strelicama) i ispisuje sve korake modela. Upute su didaktičke rekonstrukcije i nisu sve provjerene na papiru; autorstvo modela prikazuje se u aplikaciji, s oznakom „neprovjereno” gdje se podrijetlo nije moglo potvrditi.

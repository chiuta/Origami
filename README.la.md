# ORIGAMI — Ars plicandi chartam

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.1.3 · **Ultima renovatio:** 2026-11-22

**Status:** stabilis (2.0.1). Schemata plicandi sunt schematica; ad exemplaria provectiora cum schemate edito confer.

**Sine retiaculo:** ita, integre. Nullae petitiones externae; ductus, animationes et pars exercitationis sine retiaculo operantur.

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ductus origami sine retiaculo in uno plicatorio HTML: signa plicandi, artificia, fundamenta et 30 exemplaria gradatim descripta.

**In directo:** https://chiuta.github.io/Origami/

![Imago tabulae](screenshot.en.png)

## Quid sit

ORIGAMI est ductus interactivus Romanice scriptus: brevis introductio historica, signa notationis Yoshizawa–Randlett, 5 artificia composita, 8 fundamenta et index 30 exemplarium cum schematibus SVG schematicis et descriptionibus gradatim. Ex uno plicatorio `index.html` aperitur, sine servitore et sine ratione.

## Facultates

In codice et in navigatro (Chromium, Playwright) probatae:
- **Novum in 2.0.0:** plicae animatae, gradatim recordatio exemplarium tuorum (localiter in `origami-mine` servata), pagina imprimenda (index vel craticula, onerata HTML per se stans), stellae difficultatis, ordinatio et modus puerorum.
- Index 30 exemplarium, secundum gradum (incipiens / medius / provectus) et genus (traditum-populare / actuosum / modulare) colabilis, cum quaestione sine diacriticis (exempli gratia "palarie" invenit "Pălărie").
- Spectator graduum (schema SVG + textus), cum bullis Retro / Porro, linea progressus et navigatione sagittis sinistra/dextra; Esc eum claudit.
- Dialogus focum tenet (Tab / Shift+Tab), reliquam paginam dum apertus est obstruit et, cum clauditur, focum ad chartulam exemplaris reddit.
- "Nota ut factum" (localiter servatur, vide infra).
- Impressio: ex spectatore omnes gradus exemplaris imprimuntur, non solum gradus praesens.
- Quodque exemplar auctorem suum ostendit (traditum / auctor notus / "non verificatum").
- Progressus: numerator "Facta: N ex 30", colum Omnia / Agenda / Facta, bulla "Elige mihi exemplar" (casu inter nondum facta in colo praesenti eligit), bulla "Colum reice" cum nulla sunt resultata.
- Spectator ultimum gradum visum pro quoque exemplari meminit ("Resumptum a gradu N"); Home / End ad primum / ultimum gradum saliunt; clavis `/` focum ad quaestionem movet.
- "Progressum exporta" / "Progressum importa": copia tuta in plicatorio `origami-progres.json` (exemplaria facta et ultimus gradus visus); in importatione solum plicatoria ORIGAMI valida accipiuntur, exemplaria ignota neglegentur et progressus exstans non deletur.
- Pro exemplaribus gradus provecti spectator notam ostendit: schemata sunt schematica, textus graduum praevalet, charta exercitationis commendatur et comparatio cum schemate edito.
- `prefers-reduced-motion` observat; dispositio ad telephona apta (probata ad 390 px, sine volutatione horizontali).

## Novae facultates (v1.1.0, 14 octobris 2026)

### Exercitatio cum repetitione intervallata
Nova pars "Exercitatio" (tabula → Exercitatio): chartulae mnemonicae **anterior/posterior** de **signis plicandi, artificiis compositis, fundamentis et glossario** (anterior = "Signum plicandi: …", "Artificium: …", "Fundamentum: …", "Glossarium: …"; posterior = descriptio ex applicatione). Te ipse aestimas per "Iterum / Difficile / Bene / Facile" (claves 1–4; Spatium responsum ostendit); algorithmus est **SM-2** (Woźniak, 1990), summum 20 novae chartulae per diem, cum statisticis (debitae, novae, maturae, retentio) et exportatione fasciculi in `.fff.json`. Modulo `srs` ex fff-kit utitur; chartulae ex textibus applicationis creantur, non ex fontibus externis.
- **Repositio:** progressus in `localStorage` servatur (claves `fff.origami.srs.origami` et `fff.origami.srs.__decks`), in hoc solo navigatro; ex "Perspicuitate" → "Dele" deleri potest.
- **Limites:** chartulae *vocabularium et notationem* probant, non peritiam plicandi; exemplaria (illa 30) chartulae non sunt. Si plicatorium sine instrumento adhibetur (post `fff-kit/build.mjs remove`), pars nuntium ostendit et reliquus ductus ut solet operatur.

### Perspicuitas et copia tuta (fff-kit)

Pulsus (vel Enter) in versione ostensa (`v 1.1.0 · 2026-10-14`) fenestram "Perspicuitas" aperit: hospites retis declarati (0 petitiones externae), claves repositionis localis cum magnitudinibus, API adhibitae, magnitudo et SHA-256 plicatorii (cum verificatore pro plicatorio onerato) et **copia tuta** datorum applicationis in plicatorium `.fff.json` (optione cum tessera cryptata, AES-GCM 256 / PBKDF2; tessera recuperari non potest), importatio cum confirmatione et deletio datorum applicationis. Instrumentum (`fff-kit`, moduli: core, label, bundle, srs) in `index.html` inseritur, nullas petitiones retis facit et data exstantia non mutat; sine eo applicatio eodem modo operatur. Copia tuta etiam progressum exercitationis et claves exstantes `origami-done` / `origami-step` continet. Textus instrumenti sunt in 8 linguis (ro, en, fr, it, es, pt, hu, de); **versiones fr/it/es/pt/hu/de automaticae sunt et a locutoribus nativis non verificatae**. Interfacies propria applicationis Romanica manet.

## Schemata animata et colum difficultatis (in codice probata)

- **Schemata animata:** inde a 2.0.0 omnia 30 exemplaria plicam animatam habent: bulla "▶ Plicam animare" inter formam unius gradus et sequentis interpolat, et "Transitum ad gradum sequentem animare" id sponte facit in "Porro". Omnes 187 transitus graduum in 30 exemplaribus formam initialem et finalem habent, itaque omnes animari possunt. `prefers-reduced-motion` observat (eo posito, gradus simpliciter mutatur). Animatio est interpolatio schematica ambitus, non simulatio physica chartae.
- **Colum difficultatis:** globuli Incipiens / Medius / Provectus (15 / 11 / 4 exemplaria), cum colo generis, quaestione et Omnia / Agenda / Facta coniungibiles; ordinatio secundum difficultatem vel tempus; difficultas in chartulis notata.
- Nihil his duobus punctis addendum est; haec versio ea tantum documentis mandat.

## Ductus usus

1. Paginam aperi et partem ex tabula superiore elige (in telephono, bulla ☰).
2. "Signa plicandi" et "Artificia composita" ante primum exemplar lege.
3. In "Fundamentis" quamque seriem graduum horizontaliter volve (mure, digito vel claviatura, postquam ei focum dedisti).
4. In "Exemplaribus" secundum nomen quaere vel secundum gradum et genus cola.
5. Exemplar preme; schema et textum sequere et per gradus per "Porro →" vel sagitta dextra procede.
6. In fine preme "Nota ut factum"; chartula signum "Factum ✓" accipit.
7. Pro exemplari impresso, preme ⎙ in spectatore.

## Secretum et retiaculum

- Repositio localis (in v1.1.0 addita): exercitatio cum repetitione intervallata progressum suum in clavibus `fff.origami.srs.origami` et `fff.origami.srs.__decks` servat.
- Repositio localis: `localStorage` adhibetur, cum clavibus `origami-done` (exemplaria "facta" notata) et `origami-step` (ultimus gradus visus pro exemplari). Si navigator repositionem obstruit, applicatio sine ea operatur.
- Retiaculum: nullae sunt vocationes externae (in codice nullum `fetch`, nulla scripta, litterarum formae aut imagines ex aliis hospitibus inveni). Pagina etiam Content-Security-Policy continet (scriptum per hash, sine `'unsafe-inline'` pro scriptis), quae nexus et res externas vetat.
- Permissiones navigatri: nullam petit. Nec telemetriam nec rationem continet.

## Limites et monita

- Instructiones sunt reconstructiones didacticae, et schemata sunt schematica, non descriptiones ad scalam. Singula ex 30 exemplaribus in charta physice verificare non potui; quidam gradus approximati sunt (anguli, proportiones) et a versionibus in libris differre possunt. Pro exemplaribus provectis cum libro origami confer.
- "Traditum / populare" exemplar in usu populari significat. Auctor in spectatore ostenditur: ubi auctor notus est (exempli gratia modulus Sonobe — Mitsunobu Sonobe; "Toshie's Jewel" — Toshie Takahama) nominatur, et ubi origo non est verificata, id expresse dicitur.
- Quaedam exemplaria (flabellum, stella sex punctorum) charta utuntur quae simplex quadratum non est; regulam classicam "unum quadratum, sine sectionibus" non sequuntur. "Anulus ex nummis chartaceis": in charta exerce et legislationem localem inspice antequam pecuniam veram plicas.
- Schemata lineam punctatam pro "monte" adhibent; in libris linea ex lineolis et punctis plerumque adhibetur.
- Thema `prefers-color-scheme` sequitur (modus obscurus automaticus).

## Localiter / sine retiaculo currere

`index.html` onera et in navigatro aperi; interrete non eget.

## Historia / Index mutationum


### 2.0.1 — 2026-10-27

Textus tantum: README accurate dicit quid schemata animata et colum difficultatis comprehendant (in codice probatum), lineae Status / Sine retiaculo. Vide CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: areae tactus et minima magnitudo textus.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterationes, tutela contra clickjacking

### 14 octobris 2026 (v1.1.0)
- Pars "Exercitatio" cum repetitione intervallata (fff-kit `srs`); fff-kit (Perspicuitas + copia tuta). Index exemplarium et schemata non mutata sunt.

### 12 octobris 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: In telephono pagina in onere ad tabulam exercitationis non iam salit (focus et positio volutationis restituuntur); textus ≥ 12 px; schemata iam scalam accommodant (series graduum horizontaliter volvitur).

- 1.0.0 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur

### 11 octobris 2026 (tertia inscriptio)
- Exportatio/importatio progressus (JSON), probata: exportatio, deletio localis, importatio, plicatorium invalidum.
- Nota in spectatore pro exemplaribus provectis, de natura schematica schematum.

### 11 octobris 2026
- Novum: numerator progressus, colum status, "Elige mihi exemplar", resumptio ab ultimo gradu, Home/End, compendium `/`, reiectio colorum; CSP cum hash pro scripto. README: correctum modum obscurum existere. Imago tabulae renovata.
- Accessibilitas: tituli chartularum (signa, artificia, exemplaria, consilia) nunc sunt `h3` sub partibus `h2` (axe: 0 violationes).
- Grus: gradus 6 (plica petali) in duo schemata divisus est (elevatio cum plicis referentiae et eventus "petalum"), itaque exemplar nunc 14 gradus habet; Pileus: plicatio marginis seorsim in anteriore et posteriore parte chartae describitur (5 gradus).
- Schemata schematica manent; exemplaria brevissima (exempli gratia Piscis, 4 gradus) non sunt prolongata.

## Licentia

MIT — vide plicatorium LICENSE.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf

## Summarium

ORIGAMI est ductus origami Romanice scriptus, in uno plicatorio et sine retiaculo: signa notationis, 5 artificia composita, 8 fundamenta et 30 exemplaria gradatim cum schematibus SVG schematicis. Nullas petitiones retis facit, telemetriam non habet, et in localStorage solum indicem "factorum" servat. Spectator graduum per claviaturam accessibilis est (captura foci, Esc, sagittae) et omnes gradus exemplaris imprimit. Instructiones sunt reconstructiones didacticae nec omnes in charta verificatae sunt; auctor exemplarium in applicatione ostenditur, cum "non verificatum" ubi origo confirmari non potuit.

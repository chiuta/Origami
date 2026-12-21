# ORIGAMI — Sztuka składania papieru

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.1.3 · **Ostatnia aktualizacja:** 22.11.2026

**Status:** stabilna (2.0.1). Diagramy składania są schematyczne; w przypadku zaawansowanych modeli porównuj z opublikowanym diagramem.

**Offline:** tak, w pełni. Żadnych zewnętrznych żądań; przewodnik, animacje i sekcja ćwiczeń działają bez sieci.

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Przewodnik po origami offline w jednym pliku HTML: symbole składania, techniki, podstawowe bazy i 30 modeli krok po kroku.

**Na żywo:** https://chiuta.github.io/Origami/

![Screenshot](screenshot.en.png)

## Czym jest

ORIGAMI to interaktywny przewodnik w języku rumuńskim: krótkie wprowadzenie historyczne, symbole notacji Yoshizawy–Randletta, 5 technik złożonych, 8 baz i katalog 30 modeli ze schematycznymi diagramami SVG oraz opisami krok po kroku. Otwiera się z jednego pliku `index.html`, bez serwera i bez konta.

## Funkcje

Zweryfikowano w kodzie i w przeglądarce (Chromium, Playwright):
- **Nowość w 2.0.0:** animowane złożenia, nagrywanie krok po kroku własnych modeli (zapisywane lokalnie w `origami-mine`), arkusz do druku (lista lub siatka, samodzielny plik HTML do pobrania), gwiazdki trudności, sortowanie i tryb dziecięcy.
- Katalog 30 modeli, z filtrem poziomu (początkujący / średniozaawansowany / zaawansowany) i typu (tradycyjny-popularny / akcyjny / modułowy), z wyszukiwaniem bez znaków diakrytycznych (na przykład „palarie” znajdzie „Pălărie”).
- Przeglądarka kroków (diagram SVG + tekst) z przyciskami Wstecz / Dalej, paskiem postępu i nawigacją strzałkami lewo/prawo; Esc ją zamyka.
- Okno dialogowe przechwytuje fokus (Tab / Shift+Tab), blokuje resztę strony, gdy jest otwarte, i przy zamknięciu zwraca fokus na kartę modelu.
- „Oznacz jako ukończone” (zapisywane lokalnie, patrz niżej).
- Drukowanie: z przeglądarki drukowane są wszystkie kroki modelu, nie tylko bieżący krok.
- Każdy model pokazuje swoją atrybucję (tradycyjny / znany autor / „niezweryfikowane”).
- Postęp: licznik „Ukończono: N z 30”, filtr Wszystkie / Do zrobienia / Ukończone, przycisk „Wybierz dla mnie model” (losuje spośród jeszcze nieukończonych w bieżącym filtrze), przycisk „Resetuj filtry”, gdy nie ma wyników.
- Przeglądarka zapamiętuje ostatnio oglądany krok każdego modelu („Wznowiono od kroku N”); Home / End przeskakują do pierwszego / ostatniego kroku; klawisz `/` przenosi fokus na wyszukiwanie.
- „Eksportuj postęp” / „Importuj postęp”: kopia zapasowa w pliku `origami-progres.json` (ukończone modele i ostatnio oglądany krok); przy imporcie przyjmowane są tylko prawidłowe pliki ORIGAMI, nieznane modele są ignorowane, a istniejący postęp nie jest usuwany.
- Dla modeli na poziomie zaawansowanym przeglądarka wyświetla uwagę: diagramy są schematyczne, tekst kroku ma pierwszeństwo, zaleca się papier do ćwiczeń i porównanie z opublikowanym diagramem.
- Respektuje `prefers-reduced-motion`; układ przyjazny dla urządzeń mobilnych (testowany przy 390 px, bez przewijania poziomego).

## Nowe funkcje (v1.1.0, 14 października 2026)

### Ćwiczenia z powtórkami rozłożonymi w czasie
Nowa sekcja „Ćwiczenia” (menu → Ćwiczenia): fiszki **awers/rewers** dla **symboli składania, technik złożonych, baz i słowniczka** (awers = „Symbol składania: …”, „Technika: …”, „Baza: …”, „Słowniczek: …”; rewers = opis z aplikacji). Oceniasz się sam przyciskami „Jeszcze raz / Trudne / Dobre / Łatwe” (klawisze 1–4; spacja pokazuje odpowiedź); algorytm to **SM-2** (Woźniak, 1990), maksymalnie 20 nowych fiszek dziennie, ze statystykami (do powtórki, nowe, dojrzałe, retencja) i eksportem talii do `.fff.json`. Korzysta z modułu `srs` z fff-kit; fiszki powstają z tekstów aplikacji, a nie z zewnętrznych źródeł.
- **Przechowywanie:** postęp jest zapisywany w `localStorage` (klucze `fff.origami.srs.origami` i `fff.origami.srs.__decks`), tylko w tej przeglądarce; można go usunąć w „Przejrzystość” → „Usuń”.
- **Ograniczenia:** fiszki sprawdzają *słownictwo i notację*, a nie umiejętność składania; modele (te 30) nie są fiszkami. Jeśli plik jest używany bez zestawu (po `fff-kit/build.mjs remove`), sekcja wyświetla komunikat, a reszta przewodnika działa normalnie.

### Przejrzystość i kopia zapasowa (fff-kit)

Kliknięcie (lub Enter) na wyświetlanej wersji (`v 1.1.0 · 2026-10-14`) otwiera okno „Przejrzystość”: zadeklarowane hosty sieciowe (0 żądań zewnętrznych), klucze pamięci lokalnej z rozmiarami, używane API, rozmiar i SHA-256 pliku (z narzędziem do sprawdzania pobranego pliku) oraz **kopię zapasową** danych aplikacji do pliku `.fff.json` (opcjonalnie szyfrowaną hasłem, AES-GCM 256 / PBKDF2; hasła nie można odzyskać), import z potwierdzeniem i usuwanie danych aplikacji. Zestaw (`fff-kit`, moduły: core, label, bundle, srs) jest wklejony do `index.html`, nie wykonuje żadnych żądań sieciowych i nie zmienia istniejących danych; bez niego aplikacja działa tak samo. Kopia zapasowa obejmuje także postęp ćwiczeń oraz istniejące klucze `origami-done` / `origami-step`. Teksty zestawu są w 8 językach (ro, en, fr, it, es, pt, hu, de); **tłumaczenia fr/it/es/pt/hu/de są automatyczne i niezweryfikowane przez rodzimych użytkowników języka**. Własny interfejs aplikacji pozostaje po rumuńsku.

## Animowane diagramy i filtry trudności (sprawdzone w kodzie)

- **Animowane diagramy:** od wersji 2.0.0 każdy z 30 modeli ma animowane złożenie: przycisk „▶ Animuj złożenie” interpoluje między kształtem jednego kroku a następnego, a „Animuj przejście do następnego kroku” robi to automatycznie przy „Dalej”. Wszystkie 187 przejść między krokami w 30 modelach ma kształt początkowy i końcowy, więc wszystkie można animować. Respektuje `prefers-reduced-motion` (przy nim krok po prostu się zmienia). Animacja jest schematyczną interpolacją konturu, a nie fizyczną symulacją papieru.
- **Filtry trudności:** chipy Początkujący / Średniozaawansowany / Zaawansowany (15 / 11 / 4 modele), łączone z filtrem typu, wyszukiwaniem i Wszystkie / Do zrobienia / Ukończone; sortowanie według trudności lub czasu; trudność oznaczona na kartach.
- W tych dwóch punktach nic nie trzeba dodawać; ta wersja jedynie je dokumentuje.

## Instrukcja użytkownika

1. Otwórz stronę i wybierz sekcję z górnego menu (na telefonie przyciskiem ☰).
2. Przed pierwszym modelem przeczytaj „Symbole składania” i „Techniki złożone”.
3. W „Bazach” przewijaj każdy pasek kroków poziomo (myszą, palcem lub klawiaturą, po nadaniu mu fokusu).
4. W „Modelach” szukaj po nazwie lub filtruj według poziomu i typu.
5. Naciśnij model; śledź diagram i tekst oraz przechodź między krokami przyciskiem „Dalej →” lub strzałką w prawo.
6. Na końcu naciśnij „Oznacz jako ukończone”; karta otrzyma znacznik „Ukończono ✓”.
7. Aby uzyskać kopię papierową, naciśnij ⎙ w przeglądarce.

## Prywatność i sieć

- Pamięć lokalna (dodana w v1.1.0): ćwiczenia z powtórkami rozłożonymi w czasie zapisują swój postęp w kluczach `fff.origami.srs.origami` i `fff.origami.srs.__decks`.
- Pamięć lokalna: używany jest `localStorage` z kluczami `origami-done` (modele oznaczone jako „ukończone”) i `origami-step` (ostatnio oglądany krok każdego modelu). Jeśli przeglądarka blokuje pamięć, aplikacja działa bez niej.
- Sieć: nie ma żadnych wywołań zewnętrznych (w kodzie nie znalazłem żadnych `fetch`, skryptów, czcionek ani obrazów z innych hostów). Strona zawiera także Content-Security-Policy (skrypt według skrótu, bez `'unsafe-inline'` dla skryptów), która zabrania zewnętrznych połączeń i zasobów.
- Uprawnienia przeglądarki: nie żąda żadnych. Nie zawiera telemetrii ani konta.

## Ograniczenia i ostrzeżenia

- Instrukcje są dydaktycznymi rekonstrukcjami, a diagramy są schematyczne, a nie rysunkami w skali. Nie mogłem fizycznie sprawdzić na papierze każdego z 30 modeli; niektóre kroki są przybliżone (kąty, proporcje) i mogą się różnić od wersji z książek. W przypadku modeli zaawansowanych porównuj z książką o origami.
- „Tradycyjny / popularny” oznacza model w powszechnym obiegu. Atrybucja jest wyświetlana w przeglądarce: tam, gdzie autor jest znany (na przykład moduł Sonobe — Mitsunobu Sonobe; „Toshie's Jewel” — Toshie Takahama), jest wymieniony z nazwiska, a tam, gdzie pochodzenia nie zweryfikowano, jest to wyraźnie zaznaczone.
- Niektóre modele (wachlarz, gwiazda 6-ramienna) używają papieru, który nie jest zwykłym kwadratem; nie stosują się do klasycznej zasady „jeden kwadrat, bez cięć”. „Pierścień z banknotu”: ćwicz na papierze i sprawdź lokalne przepisy, zanim zaczniesz składać prawdziwe pieniądze.
- Diagramy używają linii kropkowanej dla „góry”; w książkach zwykle stosuje się linię kreska–kropka.
- Motyw podąża za `prefers-color-scheme` (automatyczny tryb ciemny).

## Uruchamianie lokalnie / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie wymaga internetu.

## Historia / Dziennik zmian


### 2.0.1 — 2026-10-27

Tylko tekst: README dokładnie podaje, co obejmują animowane diagramy i filtry trudności (sprawdzone w kodzie), wiersze Status / Offline. Zobacz CHANGELOG.md.
### 1.2.4 — 2026-10-22

fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem

### 14 października 2026 (v1.1.0)
- Sekcja „Ćwiczenia” z powtórkami rozłożonymi w czasie (fff-kit `srs`); fff-kit (Przejrzystość + kopia zapasowa). Katalog modeli i diagramy nie uległy zmianie.

### 12 października 2026 (v1.0.0)
- 1.2.2 — 2026-10-22: Na urządzeniach mobilnych strona nie przeskakuje już po załadowaniu do panelu ćwiczeń (fokus i pozycja przewijania są przywracane); tekst ≥ 12 px; diagramy już się skalują (pasek kroków przewija się poziomo).

- 1.0.0 — 2026-10-12: w aplikacji wyświetlana jest wersja i data ostatniej aktualizacji

### 11 października 2026 (trzeci wpis)
- Eksport/import postępu (JSON), przetestowane: eksport, usuwanie lokalne, import, nieprawidłowy plik.
- Uwaga w przeglądarce dla modeli zaawansowanych, o schematyczności diagramów.

### 11 października 2026
- Nowe: licznik postępu, filtr statusu, „Wybierz dla mnie model”, wznawianie od ostatniego kroku, Home/End, skrót `/`, resetowanie filtrów; CSP ze skrótem dla skryptu. README: poprawiono, że tryb ciemny istnieje. Zrzut ekranu zaktualizowany.
- Dostępność: tytuły kart (symbole, techniki, modele, wskazówki) są teraz `h3` pod sekcjami `h2` (axe: 0 naruszeń).
- Żuraw: krok 6 (złożenie płatka) został podzielony na dwa diagramy (uniesienie z liniami pomocniczymi i wynik „płatek”), więc model ma teraz 14 kroków; Kapelusz: składanie ronda jest szczegółowo opisane osobno na przedniej i tylnej stronie papieru (5 kroków).
- Diagramy pozostają schematyczne; bardzo krótkie modele (na przykład Ryba, 4 kroki) nie zostały wydłużone.

## Licencja

MIT — zobacz plik LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Podsumowanie

ORIGAMI to jednoplikowy, offline'owy przewodnik po origami w języku rumuńskim: symbole notacji, 5 technik złożonych, 8 baz i 30 modeli krok po kroku ze schematycznymi diagramami SVG. Nie wykonuje żądań sieciowych, nie ma telemetrii i przechowuje w localStorage wyłącznie listę „ukończonych”. Przeglądarka kroków jest dostępna z klawiatury (przechwytywanie fokusu, Esc, strzałki) i drukuje wszystkie kroki modelu. Instrukcje są dydaktycznymi rekonstrukcjami i nie wszystkie zostały zweryfikowane na papierze; atrybucja modeli jest wyświetlana w aplikacji, z oznaczeniem „niezweryfikowane” tam, gdzie nie udało się potwierdzić pochodzenia.

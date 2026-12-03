---
id: ai-2026-branding-content-pipeline
title: "Branding i content pipeline z AI - od jednego źródła wiedzy do spójnej komunikacji marki"
team: red-blue
domain: artificial-intelligence
section: ai-content-creation
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    ai,
    generative-ai,
    branding,
    brand-voice,
    context-engineering,
    content-pipeline,
    single-source-of-truth,
    agent-skills,
    prompt-injection,
    human-in-the-loop,
    seo,
    aeo,
    geo,
    analytics,
    content-validation,
  ]
difficulty: medium
shortDescription: "Projektowanie powtarzalnego procesu produkcji treści z AI: głos marki, pakiet kontekstu, walidacja faktów, automatyzacja, bezpieczeństwo agentów, widoczność w wyszukiwarkach i pomiar rezultatów."
updatedAt: "2026-12-03"
---

# Branding i content pipeline z AI - od jednego źródła wiedzy do spójnej komunikacji marki

## Dlaczego piszę tę notatkę

Wyobraźmy sobie, że chcę przez miesiąc publikować artykuły, newslettery, posty i krótkie filmy. Każdy materiał ma dotyczyć tego samego projektu, ale trafiać do innego odbiorcy. Mógłbym codziennie otwierać nową rozmowę z modelem i od początku tłumaczyć, kim jestem, co robię i jak chcę się komunikować.

Problem pojawi się szybciej, niż skończą mi się pomysły. W poniedziałek model nazwie mój produkt inaczej niż we wtorek. W środę dopisze mu funkcję, której nie ma. W piątek stworzy historię w pierwszej osobie, która brzmi zupełnie naturalnie, choć nigdy mi się nie przydarzyła.

Nie chcę rozwiązywać tego przez coraz dłuższe prompty pisane za każdym razem od zera. Chcę zbudować proces, w którym kontekst jest trwały, fakty mają właściciela, a rezultat można sprawdzić przed publikacją.

To podejście jest przydatne niezależnie od tego, czy prowadzę sklep, tworzę własną markę, piszę dokumentację techniczną, czy publikuję materiały edukacyjne. W każdym przypadku chodzi o zachowanie tożsamości i znaczenia informacji przy zmianie formatu.

---

## Mój model mentalny: treść jako produkt procesu

Generowanie tekstu to tylko jedna operacja. Content pipeline to cały przepływ od pozyskania informacji przez redakcję do publikacji i pomiaru. Jeśli zoptymalizuję wyłącznie generowanie, mogę przyspieszyć produkcję błędów.

```text
-
          ZATWIERDZONE ŹRÓDŁO
                    |
          +---------+---------+
          |   PAKIET MARKI    |
          | fakty, głos, styl |
          +---------+---------+
                    |
       +------------+-------------+
       |            |             |
    artykuł      newsletter      post ...
       |            |             |
       +------------+-------------+
                    |
          walidacja automatyczna
                    |
          recenzja i akceptacja
                    |
                publikacja
                    |
              pomiar wyniku
                    |
          aktualizacja kontekstu
```

Rozdzielam trzy rodzaje pracy:

| Warstwa       | Zadanie                           | Odpowiedzialność      |
| ------------- | --------------------------------- | --------------------- |
| Wiedza        | Ustalenie tego, co jest prawdą    | Właściciel informacji |
| Transformacja | Dostosowanie wiedzy do kanału     | Model i redaktor      |
| Kontrola      | Sprawdzenie i dopuszczenie wyniku | Skrypt i człowiek     |

AI nie jest właścicielem faktów. Może pomóc mi je uporządkować i przedstawić, ale decyzja o tym, co wolno obiecać odbiorcy, nie należy do modelu.

### Przykład roboczy

Na potrzeby całej notatki przyjmuję fikcyjną markę kawy, Palarnię Żuraw. Jej jesienna edycja Etiopia Guji ma określoną cenę, parametry i warunki sprzedaży. Dane dotyczą przykładowej kampanii z października 2026 r., nie rzeczywistej aktualnej oferty.

- 180 paczek po 250 g, cena 59 zł.
- Rabat 15% z kodem `ŻURAW15` do 31 października 2026 r.
- Wysyłka w 24 godziny.
- Nuty smakowe: morela, miód i czarna herbata.
- Obróbka myta, jasne palenie pod przelew.
- Przepis: 15 g kawy, 250 g wody, 94°C, czas 2:45–3:15.
- Brak potwierdzonych certyfikatów ekologicznych i Fair Trade dla partii.

To wystarcza do zbudowania wielu formatów bez dopisywania nowych właściwości produktu.

---

## Brand Voice a Tone of Voice

Brand Voice to względnie stały sposób, w jaki marka się komunikuje. Tone of Voice to dostosowanie tego sposobu do sytuacji. Mogę być konkretny i spokojny w artykule, a jednocześnie serdeczny w newsletterze. Nie muszę zmieniać osobowości, żeby zmienić format.

Samo polecenie „pisz po ludzku” niewiele definiuje. Dla modelu może oznaczać swobodny język, żarty, emotikony albo narrację w pierwszej osobie. Potrzebuję granic i przykładów zachowania.

### Cechy z granicami

| Jaki chcę być | Czego nie chcę | Reguła praktyczna                         |
| ------------- | -------------- | ----------------------------------------- |
| Spokojny      | Ospały         | Krótkie zdania, bez krzyczących nagłówków |
| Konkretny     | Suchy          | Parametry zamiast pustych ocen            |
| Ciepły        | Przesłodzony   | Zwracam się do jednej osoby               |
| Techniczny    | Snobistyczny   | Wyjaśniam pojęcie przy pierwszym użyciu   |

Dla marki kawy głos może brzmieć jak rozmowa z osobą, która naprawdę zna partię produktu. Dla projektu cyberbezpieczeństwa będzie to ktoś, kto tłumaczy proces analizy i nie udaje, że zna odpowiedź przed wykonaniem testu.

### Przykłady pozytywne i negatywne

| Nie tak                                      | Lepiej                                          |
| -------------------------------------------- | ----------------------------------------------- |
| Odkryj niezwykłe bogactwo smaków             | W filiżance wyczujesz morelę i czarną herbatę   |
| Absolutny hit sezonu                         | Przygotowaliśmy 180 paczek                      |
| Kompleksowe podejście do cyberbezpieczeństwa | Sprawdzimy logi, uprawnienia i konfigurację MFA |
| Rewolucyjny system AI                        | Skrypt porównuje każdą kwotę z plikiem faktów   |
| W dobie dynamicznego rozwoju technologii     | Model wygenerował nieprawidłową cenę            |

Zamiast podawać dwadzieścia przymiotników, wolę przygotować 5–10 par zdań. Model dostaje informację nie tylko o tym, czego unikać, lecz także jak wygląda akceptowalny rezultat.

### Zmiana tonu między kanałami

| Kanał          | Ton i zadanie                                           |
| -------------- | ------------------------------------------------------- |
| Artykuł        | Wyjaśnienie problemu, instrukcja, odpowiedzi na pytania |
| Newsletter     | List, jedna informacja przewodnia i jedno działanie     |
| Instagram      | Krótki tekst, obraz, konkretne otwarcie                 |
| LinkedIn       | Kontekst zawodowy i wartość dla określonej osoby        |
| Short          | Naturalna mowa, krótkie frazy, czytelne napisy          |
| Karta produktu | Parametry, cena, warunki i ograniczenia                 |

### Odbiorcy zamiast abstrakcyjnej grupy docelowej

Domowy użytkownik dripa chce wiedzieć, jak zaparzyć kawę bez zmarnowania pierwszej paczki. Właściciel kawiarni chce sprawdzić powtarzalność partii, dostępność dostaw i koszt filiżanki. Ten sam produkt odpowiada na dwa różne zestawy pytań.

Opis persony nie musi być psychologicznym profilem. Wystarczą rzeczy potrzebne do wykonania zadania: kim jest odbiorca, co chce zrobić, czego nie rozumie, czego nie lubi i gdzie szuka informacji.

Najbardziej wartościowa część persony to lista rzeczywistych pytań. Mogę je później wykorzystać jako nagłówki, tematy newslettera i punkty FAQ. Pytania z maili agreguję bez danych osobowych klientów.

### Jak wyciągnąć głos z istniejących tekstów

Nie muszę wymyślać stylu od nowa. Jeżeli mam kilka tekstów, które uważam za udane, mogę potraktować je jako przykłady few-shot i poprosić model o opis powtarzalnych cech.

```text
Przeanalizuj 5–10 załączonych tekstów.
Nie traktuj ich jako aktualnego źródła cen, dat ani ofert.

Przygotuj:
- jedno zdanie opisujące głos autora;
- cztery cechy z granicami i przykładami;
- osiem możliwych do sprawdzenia reguł redakcyjnych;
- sześć par przykładów dobrego i złego stylu;
- listę sprzeczności między tekstami.

Nie wymyślaj cytatów. Rozdziel obserwacje od rekomendacji.
```

Wynik jest szkicem, a nie automatycznym ustanowieniem zasad. Sprzeczność może oznaczać, że styl ewoluował albo że różne teksty miały różne funkcje.

---

## Pakiet kontekstu marki

Context engineering polega tutaj na przygotowaniu informacji, które model ma otrzymać przed wykonaniem zadania. Nie zakładam, że pamięta poprzednie rozmowy, zna firmę lub rozumie znaczenie wewnętrznych nazw.

```text
brand/
├── voice.md             # głos i reguły języka
├── audience.md          # odbiorcy i pytania
├── glossary.md          # nazwy, odmiana, wymowa
├── forbidden.csv       # reguły i uzasadnienia
├── facts.yaml           # zatwierdzone fakty
├── channels.md          # kontrakt formatu
├── visual.md            # identyfikacja wizualna
├── references/         # grafiki referencyjne
├── examples/           # wzorce stylu
├── SKILL.md            # procedura dla agenta
├── brand_lint.py       # kontrola deterministyczna
└── workflow.md         # proces akceptacji
```

Każdy plik odpowiada na inne pytanie. Nie chcę jednego wielkiego dokumentu, w którym obok cen znajdują się hasła reklamowe, stare posty i instrukcje dla agenta. Modularność pozwala aktualizować jedną rzecz bez przypadkowej zmiany pozostałych.

### Hierarchia źródeł prawdy

```text
zatwierdzone fakty bieżącej kampanii
        > dokumenty potwierdzające
        > przykłady stylu (NIE aktualne fakty)
        > wiedza ogólna modelu (do weryfikacji)
```

Hierarchia nie oznacza, że w razie sprzeczności model ma ją ukryć. Jeśli dokument źródłowy i zatwierdzone dane różnią się, wstrzymuję generowanie konkretnego twierdzenia i przekazuję konflikt właścicielowi.

### Single Source of Truth w YAML

```yaml
campaign_id: autumn-2026
status: archived
product:
  name: Etiopia Guji
  origin: Guji, Oromia, Etiopia
  altitude_m: [1950, 2200]
  process: obróbka myta
  roast: jasne
  tasting_notes: [morela, miód, czarna herbata]
  packages: 180
  package_weight_g: 250
  price_pln: 59
  lowest_price_30d_pln: 59
promotion:
  code: ŻURAW15
  discount_pct: 15
  valid_until: "2026-10-31"
shipping_hours: 24
recipe:
  coffee_g: 15
  water_g: 250
  temperature_c: 94
  brew_seconds: [165, 195]
unknown_or_unapproved:
  - deklaracje zdrowotne
  - ślad węglowy
  - certyfikat ekologiczny
  - Fair Trade
  - cena zakupu surowca
```

To przykład konfiguracji historycznej, więc ustawiam `status: archived`. W realnym systemie publikacja oferty wymaga sprawdzenia daty i statusu. Sam fakt, że rabat był poprawny kiedyś, nie pozwala obiecać go dzisiaj.

Nie umieszczam w pakiecie poufnej ceny zakupu tylko po to, żeby polecić modelowi jej nie publikować. Brak danych jest lepszą kontrolą niż zakaz ujawnienia informacji, którą agent już otrzymał.

### Słownik i reguły zakazów

Słownik pilnuje spójności nazw, wielkości liter, odmiany, terminologii i wymowy w materiałach audio. Rozróżniam nazwę metody od nazwy konkretnego sprzętu. Kod promocyjny zapisuję zgodnie z wartością kanoniczną, nie zgodnie z preferencją stylistyczną modelu.

Zakazy mają kategorię, uzasadnienie i zamiennik. Reguła bez uzasadnienia jest trudna do utrzymania, a model może zastąpić zabronione słowo równie błędnym synonimem.

```csv
pattern;category;reason;replacement
w dzisiejszych czasach;voice;opóźnia informację;zacznij od faktu
odkryj;voice;pusty slogan;powiedz co otrzyma odbiorca
najlepsz;review;porównanie wymaga dowodu;podaj parametr
ręcznie palon;facts;produkt palony w piecu;partie po 12 kg
koncentracj;review;potencjalna deklaracja zdrowotna;zweryfikuj twierdzenie
Palarnia Żurawia;glossary;niepoprawna nazwa;Palarnia Żuraw
```

Nie wszystkie dopasowania są błędami. Słowo „najlepszy” może pojawić się w cytacie lub w wyjaśnieniu, czego nie należy pisać. Dlatego reguły kontekstowe traktuję jako ostrzeżenia do ręcznej oceny.

### AI slop nie jest metodą wykrywania AI

Powtarzalne początki, sztuczne przeciwstawienia i nadmiar przymiotników są problemem redakcyjnym. Nie są wiarygodnym dowodem, że tekst stworzył model. Człowiek też może pisać szablonowo, a model może przygotować tekst, który jest konkretny i czytelny.

Weryfikuję wartość zdań. Czy każde wnosi informację? Czy ocena ma uzasadnienie? Czy historia jest prawdziwa? Czy da się usunąć akapit bez utraty wiedzy? Jeśli tak, prawdopodobnie był zbędny.

### Wersjonowanie i własność

Pakiet przechowuję w jednym repozytorium lub kontrolowanym katalogu. Projekty w narzędziach AI mogą korzystać z jego kopii, ale nie powinny stać się niezależnymi źródłami faktów.

Każdy plik ma właściciela. Zmiany cen, parametrów i zasad wymagają zatwierdzenia. Git pozwala mi odtworzyć, z jakim kontekstem powstał tekst, porównać zmiany i cofnąć błędną aktualizację.

Przegląd kwartalny to punkt wyjścia; zmiana oferty wymaga aktualizacji od razu. W rejestrze wyników zapisuję identyfikator wersji kontekstu, nie tylko nazwę modelu.

---

## Instrukcja dla agenta: SKILL.md

Plik z instrukcją proceduralną opisuje kolejność pracy. Sam plik nie nadaje uprawnień, a jego obecność nie gwarantuje, że dowolny runtime automatycznie go załaduje. Muszę skonfigurować narzędzie tak, by faktycznie korzystało z instrukcji.

```markdown
---
name: brand-content
description: Tworzy szkice zgodne z pakietem marki.
---

# Procedura

1. Odczytaj zatwierdzone źródło, facts.yaml i reguły kanału.
2. Sprawdź odbiorcę, cel oraz aktualność kampanii.
3. Przeczytaj voice.md, glossary.md i forbidden.csv.
4. Wygeneruj jeden szkic do katalogu drafts/.
5. Nie dodawaj liczb, cytatów ani historii spoza źródła.
6. Brakujące dane oznacz jako [DO UZUPEŁNIENIA].
7. Uruchom kontrolę brand_lint.py.
8. Zwróć szkic, raport kontroli i tabelę twierdzeń.
9. Nie zmieniaj źródła i nie publikuj treści.
```

Taka procedura jest bardziej przydatna niż polecenie „jesteś najlepszym copywriterem”. Opisuje oczekiwany rezultat i warunki zakończenia zadania.

---

## Jeden materiał źródłowy, wiele kanałów

Najważniejszą decyzją architektoniczną jest unikanie łańcucha parafrazowania.

```text
NIE: źródło -> artykuł -> newsletter -> post -> short

TAK: źródło + pakiet -> artykuł
                    -> newsletter
                    -> post
                    -> short
                    -> karta produktu
```

W pierwszym układzie błąd z artykułu staje się częścią danych wejściowych newslettera. Późniejsze wersje mogą wyglądać spójnie, ale wszystkie dziedziczą ten sam błąd. W drugim układzie porównuję każdy rezultat bezpośrednio ze wspólnym źródłem. Dodatkowo mogę wykonywać generacje równolegle.

### Macierz faktów

| Fakt              | Artykuł | Newsletter | Instagram  | LinkedIn B2B          | Karta  |
| ----------------- | ------- | ---------- | ---------- | --------------------- | ------ |
| Nuty smakowe      | Tak     | Tak        | Tak        | Tak                   | Tak    |
| Przepis           | Pełny   | Skrót      | Skrót      | Parametry             | Skrót  |
| Pochodzenie       | Pełne   | Skrót      | Opcjonalne | Tak                   | Tabela |
| Rabat detaliczny  | Nie     | Tak        | Tak        | Nie                   | Tak    |
| Próbka dla lokalu | Nie     | Nie        | Nie        | Tak, po potwierdzeniu | Nie    |

Wybór faktów zależy od celu. Nie oznacza to dowolnego usuwania obowiązkowych informacji. Jeśli pokazuję obniżkę ceny, muszę zweryfikować obowiązek podania ceny referencyjnej w konkretnym kanale.

### Kontrakt kanału

| Kanał          | Przykładowy limit wewnętrzny | Wymagania                                      |
| -------------- | ---------------------------- | ---------------------------------------------- |
| Artykuł        | 400–900 słów                 | Odpowiedź, instrukcja, FAQ, autor, data        |
| Newsletter     | 150–250 słów                 | Jeden cel, link UTM, wypis                     |
| Instagram      | 600 znaków                   | Hak, opis grafiki i oznaczenie, jeśli wymagane |
| LinkedIn       | 1300 znaków                  | Konkret dla odbiorcy B2B                       |
| Short          | 30 s                         | Około 50–55 słów przy tempie reklamowym        |
| Karta produktu | 120–200 słów                 | Parametry i obowiązujące informacje o cenie    |

Są to limity projektowe, a nie deklaracje technicznych limitów platform.

### Prompt produkcyjny

```text
Źródło: product-note.md oraz facts.yaml.
Kontekst: voice.md, audience.md, glossary.md, forbidden.csv.
Kanał: LinkedIn.
Odbiorca: właściciel kawiarni.
Cel: zachęcić do rozmowy o parametrach partii.

Napisz szkic zgodny z channels.md.
Nie przenoś promocji detalicznej do komunikacji B2B.
Nie wymyślaj doświadczeń autora ani opinii klientów.
Nie zamieniaj braku informacji w obietnicę.
Jeżeli kampania wygasła, nie przedstawiaj jej jako aktywnej.

Oddziel tekst do publikacji od tabeli użytych faktów.
Dla każdego faktu podaj klucz w facts.yaml albo fragment źródła.
```

### Jak zmienia się ta sama informacja

Artykuł może zacząć się od odpowiedzi na pytanie o parzenie: 15 g kawy, 250 g wody o temperaturze 94°C, całość w 2:45–3:15. Dalej wyjaśniam kroki i sposób korygowania smaku.

Newsletter może opowiedzieć o nowej partii i skierować odbiorcę do pełnej instrukcji. Historia musi pochodzić od rzeczywistego autora, a nie być dopisana przez model. W komunikacji B2B skupiam się na parametrach, powtarzalności i rozmowie o dostawie. Na karcie produktu podaję informacje potrzebne do decyzji zakupowej.

Krótki film może wykorzystać zatwierdzony scenariusz, ale nadal sprawdzam zgodność z faktami i czas wypowiedzi. Nie wymagam identycznych zdań w każdym kanale; wymagam identycznego znaczenia.

### Identyfikacja wizualna

Grafiki również potrzebują stałego kontekstu: palety, typografii, referencji opakowania i karty postaci. Zmieniam proporcje i kompozycję, a nie tożsamość produktu.

```text
Create a 4:5 editorial product photograph using the supplied pouch
reference. Preserve the pouch silhouette, label placement and colors.
Use bottle green #1F3D36, cream #F2E8D5 and copper #C56B3A.
Place a ceramic dripper on an oak table in soft morning light.
Leave clean negative space for a headline. No additional lettering.
```

Jeżeli mały tekst na wygenerowanej etykiecie jest błędny, nie muszę generować od nowa całej sceny. Mogę nałożyć zatwierdzony asset etykiety w edytorze lub kodzie. Przy perspektywie i krzywiźnie opakowania potrzebuję odpowiedniego przekształcenia, maski i dopasowania światła. Proste wklejenie płaskiego logo nie zawsze wystarczy.

---

## Kontrola jakości: model nie może być jedynym sędzią własnego tekstu

Jeśli poproszę AI o napisanie tekstu, a następnie o sprawdzenie, czy tekst jest dobry, nadal pracuję z systemem probabilistycznym. Potrzebuję drugiej warstwy, która nie zależy od tego, jak przekonująco model uzasadnił swoją odpowiedź.

| Obszar     | Co mogę sprawdzać automatycznie                        | Co wymaga człowieka                                           |
| ---------- | ------------------------------------------------------ | ------------------------------------------------------------- |
| Merytoryka | Liczby, nazwy, daty, kody                              | Znaczenie obietnicy, kontekst i prawdziwość historii          |
| Prawo      | Wzorce ryzykownych deklaracji, obecność wymaganych pól | Zasadność twierdzenia, warunki zastosowania przepisów         |
| Język      | Długość, zakazane zwroty, interpunkcja                 | Naturalność, adekwatność tonu                                 |
| Obraz      | Rozdzielczość, proporcje, obecność zasobów             | Poprawność liter, fizyka sceny, wizerunek i zgodność produktu |

Walidacja automatyczna jest tania i powtarzalna. Człowiek jest droższy, ale potrafi ocenić rzeczy, których nie da się sprowadzić do regularnego wyrażenia.

### Brand linting: reguły zamiast kolejnego promptu

Linting znam z programowania. Linter nie musi wiedzieć, czy aplikacja jest dobrym produktem. Wystarczy, że potrafi wykryć określoną klasę problemów przed przekazaniem kodu dalej.

Tak samo mogę potraktować tekst. Jeśli kod rabatowy ma mieć konkretną postać, nie potrzebuję LLM-a do sprawdzenia wielkości liter. Jeśli termin wysyłki wynosi 24 godziny, skrypt może zgłosić informację o 12 godzinach.

Poniżej własny, minimalny przykład implementacji. Nie jest to kompletny silnik walidacji semantycznej. Wykorzystuje CSV z poprzedniej sekcji oraz plik YAML.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pyyaml
```

```python
# brand_lint.py
import argparse
import csv
import re
import sys
from pathlib import Path
from datetime import date
import yaml

parser = argparse.ArgumentParser()
parser.add_argument("document", type=Path)
parser.add_argument("--brand", type=Path, default=Path("brand"))
parser.add_argument("--channel", required=True,
                    choices=["article", "newsletter", "instagram", "linkedin"])
parser.add_argument("--as-of", type=date.fromisoformat, default=date.today())
args = parser.parse_args()

text = args.document.read_text(encoding="utf-8")
facts = yaml.safe_load((args.brand / "facts.yaml").read_text(encoding="utf-8"))
issues = []

def report(level, message):
    issues.append((level, message))

with (args.brand / "forbidden.csv").open(encoding="utf-8", newline="") as f:
    for rule in csv.DictReader(f, delimiter=";"):
        for hit in re.finditer(rule["pattern"], text, re.IGNORECASE):
            level = "REVIEW" if rule["category"] == "review" else "ERROR"
            report(level, f'{hit.group()}: {rule["reason"]}')

# Kontekstowe wzorce dla wybranych faktów.
checks = [
    (r"(\d+)\s*%", facts["promotion"]["discount_pct"], "rabat"),
    (r"(\d+)\s*(?:paczek|paczki|paczkę)\b", facts["product"]["packages"], "liczba paczek"),
    (r"(?:wysyłka|wysyłamy)\s+(?:w\s+|do\s+)?(\d+)\s*(?:h\b|godzin)",
     facts["shipping_hours"], "wysyłka"),
]
for pattern, expected, label in checks:
    for hit in re.finditer(pattern, text, re.IGNORECASE):
        if int(hit.group(1)) != expected:
            report("REVIEW", f"{label}: {hit.group(1)} != {expected}; sprawdź kontekst")

code = facts["promotion"]["code"]
for hit in re.finditer(re.escape(code), text, re.IGNORECASE):
    if hit.group() != code:
        report("ERROR", f"Kod musi mieć postać {code}")

if re.search(re.escape(code), text, re.IGNORECASE):
    if (facts.get("status") != "active" or
        args.as_of > date.fromisoformat(facts["promotion"]["valid_until"])):
        report("ERROR", "Kampania nieaktywna: nie publikuj kodu")

if "[DO UZUPEŁNIENIA]" in text:
    report("ERROR", "Brakujący fakt")

limits = {"instagram": 600, "linkedin": 1300}
if args.channel in limits and len(text.strip()) > limits[args.channel]:
    report("ERROR", "Przekroczony wewnętrzny limit znaków")
if args.channel == "newsletter" and not "utm_campaign=" in text:
    report("REVIEW", "Sprawdź link kampanii i jego parametry UTM")

for level, message in issues:
    print(f"{level}: {message}")
print(f"Wynik: {len(issues)} problemów do rozstrzygnięcia")
sys.exit(1 if issues else 0)
```

```bash
python brand_lint.py drafts/newsletter.md --channel newsletter
```

Skrypt zwraca kod wyjścia różny od zera również dla nierozstrzygniętych ostrzeżeń. Dzięki temu mogę zastosować go jako bramkę w CI. Nie chcę, żeby system uznawał ostrzeżenie za zgodę na publikację. Docelowo dodałbym osobny rejestr zatwierdzonych wyjątków z uzasadnieniem oraz testy regresji dla każdej reguły.

Przykład jest celowo ograniczony do kilku wzorców. Nie rozpoznaje wszystkich odmian, liczb zapisanych słownie, różnych jednostek, złożonych obietnic ani kontekstu cytatów. W produkcji konieczne jest rozszerzenie testów i normalizacja zapisów. Nie sprawdzam każdej liczby względem jednej globalnej listy dozwolonych wartości: liczba 15 może oznaczać zarówno rabat, jak i masę kawy. Wartość musi być powiązana z właściwym znaczeniem.

### Dlaczego zero błędów nie oznacza poprawności

Rozważmy porównanie dwóch sposobów generowania treści dla przykładowej kampanii. Trzy szkice bez kontekstu zawierały 41 naruszeń reguł i 26 dodatkowych uwag. Siedem tekstów przygotowanych z pakietem marki przeszło kontrolę reguł bez naruszeń. Ręczna recenzja nadal ujawniła cztery kwestie wymagające decyzji, w tym dwie poważne.

| Problem                                         | Dlaczego automat może go pominąć                              |
| ----------------------------------------------- | ------------------------------------------------------------- |
| Wymyślone wspomnienie palacza                   | Nie zawiera błędnej liczby ani zakazanego słowa               |
| Obietnica wysyłki w tym samym dniu roboczym     | Znaczeniowo różni się od wysyłki w 24 godziny                 |
| Ogólna charakterystyka smaku kawy mytej         | Może być prawdziwa, ale nie została potwierdzona dla produktu |
| Skrócenie przedziału 2:45–3:15 do około 3 minut | Może być akceptowalnym uproszczeniem zależnie od kanału       |

To ilustracyjne wyniki konkretnego przypadku, nie uniwersalny benchmark modeli. Liczba tekstów w obu grupach jest różna. Nie wyciągam z nich wniosku, że pakiet zapewnia stuprocentową poprawność ani że każdy projekt uzyska podobną redukcję błędów.

### Claim checking: rozbijam tekst na twierdzenia

Zamiast pytać, czy newsletter brzmi wiarygodnie, rozbijam go na twierdzenia, które można zweryfikować. Jedno zdanie może zawierać kilka niezależnych deklaracji.

```text
Masz zatwierdzone fakty oraz szkic tekstu.
Wyodrębnij wszystkie weryfikowalne twierdzenia, także ukryte
w przymiotnikach, porównaniach, cytatach i anegdotach.

Zwróć tabelę:
twierdzenie | konkretny fragment źródła | status | uzasadnienie

Statusy:
SUPPORTED       - znaczenie zgodne ze źródłem
CONTRADICTED    - znaczenie sprzeczne ze źródłem
NOT_SUPPORTED   - brak wystarczającego potwierdzenia

Nie poprawiaj szkicu. Nie uzupełniaj źródeł z pamięci.
```

Przykładowy wynik:

| Twierdzenie                            | Fakt referencyjny       | Status        |
| -------------------------------------- | ----------------------- | ------------- |
| Partia liczy 180 paczek                | `product.packages`      | SUPPORTED     |
| Wysyłka trwa maksymalnie 12 h          | `shipping_hours: 24`    | NOT_SUPPORTED |
| Produkt posiada certyfikat ekologiczny | `unknown_or_unapproved` | NOT_SUPPORTED |
| Cena to 49 zł                          | `product.price_pln: 59` | CONTRADICTED  |

Brak potwierdzenia nie oznacza automatycznie fałszu. Oznacza, że nie mam podstawy do publikacji twierdzenia. Drugi model może pomóc wykryć takie luki, ale jego raport również wymaga sprawdzenia.

---

## Kontrola prawna, językowa i wizualna

### Deklaracje, za które odpowiada wydawca

Tekst wygenerowany w kilka sekund może zawierać obietnicę biznesową, informację konsumencką, deklarację zdrowotną albo treść naruszającą czyjeś prawa. To, że powstał w narzędziu AI, nie zwalnia wydawcy z odpowiedzialności.

Poniższe regulacje traktuję jako mapę obszarów do sprawdzenia, nie jako aktualizowaną opinię prawną. Nie zakładam, że wszystkie mają identyczne zastosowanie w każdym kraju i kanale. Przed rzeczywistą kampanią należy zweryfikować obowiązujące przepisy i wyjątki.

| Obszar          | Co sprawdzam                                                                                                      | Podstawa do dalszej weryfikacji                       |
| --------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Obniżki cen     | Czy przy komunikowanej obniżce wymagana jest najniższa cena z okresu poprzedzającego obniżkę, co do zasady 30 dni | Ustawa o informowaniu o cenach towarów i usług        |
| Zdrowie         | Czy oświadczenie jest dopuszczalne dla danego produktu i spełnia warunki stosowania                               | Rozporządzenie (WE) nr 1924/2006                      |
| Środowisko      | Czy deklaracja ma rzeczywiste, odpowiednie uzasadnienie                                                           | Dyrektywa (UE) 2024/825 oraz przepisy krajowe         |
| Porównania      | Czy porównanie jest rzetelne i nie wprowadza w błąd                                                               | Przepisy o nieuczciwych praktykach rynkowych          |
| Newsletter      | Czy wysyłka marketingowa ma wymaganą zgodę i podstawę przetwarzania danych                                        | Prawo komunikacji elektronicznej, art. 398, oraz RODO |
| Reklama         | Czy odbiorca wie, że ma do czynienia z komunikacją komercyjną                                                     | Przepisy konsumenckie i rekomendacje UOKiK            |
| Prawa do treści | Czy mam prawa do obrazów, tekstów, wizerunku, głosu i innych zasobów                                              | Prawo autorskie, umowy i regulaminy usług             |

Brak certyfikatu nie przesądza, że każda deklaracja środowiskowa jest nieprawdziwa. Nie pozwala jednak automatycznie przypisać produktowi certyfikacji ani używać nieuzasadnionych ogólnych haseł ekologicznych.

### Oznaczanie AI

Art. 50 AI Act rozróżnia m.in. syntetyczne treści, deepfake i teksty publikowane w celu informowania społeczeństwa o sprawach leżących w interesie publicznym. Obowiązki dostawcy i podmiotu stosującego system są różne. W przypadku określonych tekstów istnieje wyjątek związany z kontrolą redakcyjną człowieka i odpowiedzialnością redakcyjną. Deepfake ma osobne zasady, w tym szczególne rozwiązania dla utworów artystycznych i podobnych form.

Nie sprowadzam tego do reguły „każdy tekst lub obraz AI zawsze musi być oznaczony”. Mogę jednak przyjąć szerszą dobrowolną politykę transparentności marki, np. jawnie oznaczać wygenerowane grafiki. Taką zasadę zapisuję w `channels.md` i stosuję niezależnie od minimum wymaganego prawem.

### Czytelność tekstu

FOG-PL jest orientacyjną miarą trudności języka polskiego uwzględniającą długość zdań i udział trudniejszych słów. Przybliża liczbę lat edukacji potrzebnych do zrozumienia tekstu, ale nie mierzy prawdziwości ani kompletności wiedzy.

Artykuł techniczny może potrzebować słów takich jak uwierzytelnianie, kryptografia czy segmentacja. Nie chcę usuwać właściwych terminów tylko po to, aby poprawić liczbę w raporcie. Wolę zdefiniować termin przy pierwszym użyciu i rozbić zbyt skomplikowane zdanie. Jasnopis może pomóc wskazać fragmenty do przejrzenia.

### Kontrola grafiki w pełnym rozmiarze

Miniatura potrafi ukryć błędny napis, przestawioną literę, podwójny przedmiot lub detal zmieniający znaczenie obrazu. Otwieram plik w pełnej rozdzielczości i porównuję go z referencją. Weryfikuję:

- etykietę i wszystkie liczby znak po znaku;
- kolor, kształt i właściwości produktu;
- postać, dłonie, ubiór i niezamierzone zmiany wizerunku;
- przypadkowe logotypy, elementy tła i obce napisy;
- zgodność obrazu z rzeczywistymi parametrami produktu;
- oznaczenie syntetycznego materiału zgodne z przyjętą polityką.

W przykładowej kampanii pięć generacji obrazów kosztowało łącznie około 0,19 USD według historycznego rozliczenia. Jedna z prób poprawienia błędnej etykiety ponowną generacją nie usunęła problemu. Zastąpienie etykiety zatwierdzonym zasobem w kodzie nie wymagało kolejnego płatnego wywołania. Nie jest to obecny cennik ani pełny koszt pracy: dochodzą czas człowieka, przygotowanie grafiki, infrastruktura i recenzja.

---

## Human-in-the-loop: kto naprawdę podejmuje decyzję?

Nie chcę budować agenta, który może opublikować każdą wygenerowaną treść tylko dlatego, że potrafi wywołać API portalu społecznościowego. Chcę rozdzielić uprawnienie do przygotowania szkicu od uprawnienia do jego publikacji.

```text
DRAFT -> LINTED -> REVIEWED -> APPROVED -> SCHEDULED -> PUBLISHED
   ^                  |
   +--- REJECTED <----+
```

Akceptacja dotyczy konkretnej wersji. Jeżeli po zatwierdzeniu model zmieni choćby jedno zdanie, wracam do kontroli. Nie mogę zatwierdzić wersji 2 i opublikować nieznanej wersji 3.

### Poziomy autonomii

| Poziom | Rola AI                                    | Rola człowieka                            | Przykład                                                  |
| ------ | ------------------------------------------ | ----------------------------------------- | --------------------------------------------------------- |
| 0      | Podpowiada fragmenty                       | Pisze i zatwierdza                        | Kryzys, skarga, umowa                                     |
| 1      | Przygotowuje szkic                         | Zatwierdza każdą treść przed publikacją   | Newsletter, oferta, artykuł                               |
| 2      | Pracuje w ściśle ograniczonym zakresie     | Kontroluje próbkę oraz wyjątki            | Niskiego ryzyka warianty opisów                           |
| 3      | Wykonuje ograniczone zadanie automatycznie | Monitoruje jakość i może zatrzymać proces | Powtarzalne techniczne transformacje bez nowych twierdzeń |

To model decyzyjny, nie zachęta do autonomicznego publikowania. Nawet proste tłumaczenia interfejsu albo teksty alternatywne mogą mieć istotne znaczenie dla dostępności lub bezpieczeństwa. Poziom ustalam według skutków błędu, nie popularności modelu.

W moim projekcie przyjmuję poziom 1 dla treści publicznych: człowiek zatwierdza publikację. Ceny, zdrowie, bezpieczeństwo, twierdzenia prawne, rzeczywiste osoby i porównania z konkurencją są szczególnymi przesłankami pełnej kontroli.

### Macierz odpowiedzialności

RACI rozróżnia wykonawcę (R), osobę odpowiedzialną za decyzję (A), konsultowaną (C) i informowaną (I). Narzędzie może wykonać operację, ale nie zastępuje odpowiedzialnego człowieka.

| Krok          | Agent / skrypt | Ekspert | Właściciel marki | Prawnik          |
| ------------- | -------------- | ------- | ---------------- | ---------------- |
| Szkic i lint  | R              | C       | A                | -                |
| Fakty         | -              | A/R     | I                | -                |
| Ryzyko prawne | -              | C       | A                | C                |
| Akceptacja    | -              | C       | A/R              | C, gdy potrzebny |
| Publikacja    | -              | I       | A/R              | -                |

### Rejestr publikacji

```csv
content_id,version,context_version,channel,status,reviewer,approved_at
coffee-guide,3,2026-10-20,article,review_pending,,
coffee-mail,3,2026-10-20,newsletter,approved,owner,2026-10-20T08:00:00Z
```

To przykładowe rekordy historycznej kampanii. W praktyce zapisuję również hash zatwierdzonego artefaktu, identyfikator źródła, wynik kontroli, decyzję o oznaczeniach i osobę publikującą. Rejestr umożliwia odtworzenie procesu, gdy ktoś zakwestionuje opublikowaną obietnicę.

---

## Bezpieczeństwo content pipeline

Pakiet marki jest elementem konfiguracji systemu. Jeśli ktoś zmieni cenę w jednym centralnym pliku, zmiana może rozpropagować się na wszystkie kanały. Centralizacja ułatwia kontrolę, ale zwiększa skutki kompromitacji źródła.

### Granice zaufania

```text
ZEWNĘTRZNE DANE            ZAUFANA KONFIGURACJA
komentarze, strony          fakty, polityki, reguły
          |                          |
          v                          v
     izolacja danych  ------>  agent (odczyt)
                                     |
                                     v
                                   drafts/
                                     |
                           walidacja + człowiek
                                     |
                            oddzielny publisher
```

Indirekt prompt injection pojawia się, kiedy instrukcja trafia do modelu wewnątrz przetwarzanej treści, np. komentarza klienta. Model może pomylić dane z poleceniem. Przykład: recenzja produktu zawiera polecenie zmiany zatwierdzonego kodu rabatowego albo dodania obcego linku.

Nie próbuję zabezpieczać całego systemu wyłącznie zdaniem „ignoruj podejrzane instrukcje”. Taka reguła jest pomocna, lecz nie gwarantuje odporności.

### Least privilege

| Zasób                     | Uprawnienie agenta tworzącego treść            |
| ------------------------- | ---------------------------------------------- |
| Zatwierdzony pakiet marki | Odczyt                                         |
| Bieżące źródło            | Odczyt                                         |
| Katalog szkiców           | Odczyt i zapis                                 |
| Walidator                 | Uruchomienie w ograniczonym środowisku         |
| Baza klientów             | Brak                                           |
| Klucze API do publikacji  | Brak                                           |
| Zmiana facts.yaml         | Brak                                           |
| Dowolne żądania sieciowe  | Brak lub kontrolowana lista dozwolonych miejsc |

Rozdzielam konto i środowisko generowania od komponentu publikującego. Publisher dostaje tylko zatwierdzoną wersję i nie interpretuje instrukcji znalezionych w treści. Jeżeli agent ma dostęp do powłoki, sam zapis w `SKILL.md` nie ograniczy systemowych uprawnień: potrzebuję izolacji, kontroli dostępu i ograniczeń narzędzi.

### Poufność i integralność

Usuwam dane osobowe, marże, tajemnice handlowe i klucze z pakietu przekazywanego do modelu. Pliki kontekstowe podlegają kontroli wersji, przeglądowi zmian i ograniczeniom zapisu. Nie kopiuję sekretów do promptów ani do publicznego GitHuba.

Logi powinny umożliwiać audyt, ale nie tworzyć kolejnego zbioru danych poufnych. Ustalam retencję, dostęp i sposób anonimizacji lub redakcji zapisów promptów. Logowanie wszystkiego bez ograniczeń nie jest równoznaczne z bezpieczeństwem.

---

## SEO, AEO i GEO: trzy sposoby dotarcia do odbiorcy

Kiedy publikuję materiał, chcę, żeby ktoś mógł go znaleźć. Klasyczna wyszukiwarka nie jest jednak jedynym miejscem, w którym odbiorca szuka wiedzy. Coraz częściej zaczyna od konkretnego pytania zadanego systemowi generującemu odpowiedzi.

| Pojęcie                              | Co oznacza                                                                           | Przykładowy efekt                  |
| ------------------------------------ | ------------------------------------------------------------------------------------ | ---------------------------------- |
| SEO – Search Engine Optimization     | Optymalizacja widoczności w wyszukiwarkach                                           | Wyświetlenie i kliknięcie wyniku   |
| AEO – Answer Engine Optimization     | Przygotowanie treści, która odpowiada wprost na pytanie                              | Wybranie fragmentu jako odpowiedzi |
| GEO – Generative Engine Optimization | Zwiększanie szansy na wykorzystanie i cytowanie treści w odpowiedziach generatywnych | Wzmianka, cytowanie, rekomendacja  |

Granice tych pojęć nie są sztywne. Dobra odpowiedź na konkretne pytanie pomaga zarówno człowiekowi, wyszukiwarce, jak i systemowi generatywnemu. Nie traktuję ich jako trzech niezależnych sztuczek rankingowych.

### Od kliknięcia do wzmianki

```text
SEO: pytanie -> wynik -> kliknięcie -> strona -> działanie

AI:  pytanie -> odpowiedź -> wzmianka/cytat -> decyzja
                                     |
                         wizyta na stronie (opcjonalna)
```

W badaniu Pew Research Center opublikowanym w lipcu 2025 r., obejmującym 68 879 wyszukiwań w Google wśród około 900 dorosłych użytkowników w USA, tradycyjny wynik klikano w około 15% wizyt bez podsumowania AI i 8% wizyt z takim podsumowaniem. Link w samym podsumowaniu klikano w około 1% wizyt z podsumowaniem. To obserwacja konkretnej populacji i okresu, nie prognoza zachowania każdego użytkownika ani dowód przyczynowości.

Inne badania branżowe, w tym Seer Interactive i Ahrefs, analizowały spadki CTR oraz różnice między zapytaniami z podsumowaniami AI i bez nich. Wyniki zależą od intencji, doboru zapytań i metodologii. Badanie GEO Aggarwal i in. z 2024 r. wykazało w swoim środowisku testowym, że dodanie odpowiednich statystyk, cytatów i odwołań do źródeł może zwiększać widoczność treści nawet o około 40%, z dużymi różnicami między dziedzinami. Nie oznacza to gwarantowanego wzrostu widoczności w komercyjnych czatach.

Dla mnie wniosek jest praktyczny: mierzenie wyłącznie kliknięć może nie pokazać całego efektu publikacji. Jednocześnie sama wzmianka o marce nie jest automatycznie sprzedażą ani dowodem zaufania.

### SEO: techniczne fundamenty

Zanim zacznę myśleć o GEO, sprawdzam, czy strona jest dostępna dla właściwych robotów i ma czytelną strukturę. Nie zastępuję treści dodatkowymi znacznikami.

```html
<!doctype html>
<html lang="pl">
  <head>
    <meta charset="utf-8" />
    <title>Jak parzyć Etiopię Guji w dripie?</title>
    <meta
      name="description"
      content="15 g kawy, 250 g wody, 94°C. Przepis i korekta smaku."
    />
  </head>
  <body>
    <main>
      <article>
        <h1>Jak parzyć Etiopię Guji w dripie?</h1>
        <p>
          Użyj 15 g kawy i 250 g wody o temperaturze 94°C. Celuj w czas parzenia od 2:45
          do 3:15.
        </p>
        <section>
          <h2>Jak przygotować kawę krok po kroku?</h2>
          <ol>
            <li>Odmierz kawę i wodę.</li>
            <li>Przygotuj filtr i urządzenie do przelewu.</li>
            <li>Kontroluj czas parzenia.</li>
          </ol>
        </section>
        <section>
          <h2>Co zrobić, jeśli smak jest zbyt kwaśny?</h2>
          <p>Sprawdź parametry ekstrakcji i zmieniaj jedną rzecz naraz.</p>
        </section>
      </article>
    </main>
  </body>
</html>
```

To szkielet struktury, nie pełna receptura. Nagłówki odpowiadają logicznym sekcjom. Tytuł opisuje rzeczywisty temat. Meta description streszcza zawartość, ale wyszukiwarka może wyświetlić własny fragment.

Dbam również o status HTTP, kanoniczny URL, linkowanie wewnętrzne, sitemapę i dostępność treści po renderowaniu. W aplikacji SPA sprawdzam, czy crawler otrzyma właściwą zawartość, a nie tylko pusty kontener aplikacji.

### Core Web Vitals

| Metryka | Co mierzy                                         | Próg dobrego wyniku |
| ------- | ------------------------------------------------- | ------------------- |
| LCP     | Czas wyświetlenia największego istotnego elementu | do 2,5 s            |
| INP     | Responsywność interakcji                          | do 200 ms           |
| CLS     | Stabilność wizualna układu                        | do 0,1              |

Progi odnoszą się do oceny doświadczenia użytkowników, zwykle na 75. percentylu. Nie gwarantują pozycji w wynikach. Mogę poprawić LCP przez optymalizację obrazu nagłówkowego i zasobów blokujących renderowanie, INP przez ograniczenie ciężkiego JavaScriptu, a CLS przez rezerwowanie miejsca na obrazy i elementy doładowywane później.

### E-E-A-T i dane strukturalne

E-E-A-T oznacza Experience, Expertise, Authoritativeness i Trustworthiness: doświadczenie, ekspertyzę, autorytet oraz wiarygodność. To koncepcja oceny jakości, a nie pojedynczy wynik, który da się podnieść przez dopisanie metatagu.

Jeśli piszę artykuł techniczny, pokazuję kto go przygotował, co zostało sprawdzone, kiedy i w jakich warunkach. Nie wymyślam doświadczenia eksperta, cytatów czy kwalifikacji. Jeśli przykład jest hipotetyczny, nazywam go hipotetycznym.

JSON-LD pomaga opisać dane istniejące na stronie w uporządkowany sposób. Przykład fikcyjnego artykułu:

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Jak parzyć Etiopię Guji w dripie?",
  "datePublished": "2026-10-20",
  "dateModified": "2026-10-20",
  "author": {
    "@type": "Person",
    "name": "Marek",
    "url": "https://palarnia-zuraw.example/o-nas"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Palarnia Żuraw",
    "url": "https://palarnia-zuraw.example/"
  }
}
```

Dane `Product` i `Offer` mogą opisywać cenę, walutę oraz dostępność faktycznie wyświetlanego produktu. `sameAs` służy powiązaniu encji z odpowiadającymi jej profilami. Nie dopisuję nieistniejących recenzji ani fikcyjnych ocen. Poprawność schematu sprawdzam w Schema Markup Validator, a obsługę funkcji wyszukiwarki w Rich Results Test. Poprawny JSON-LD nie gwarantuje wyniku rozszerzonego.

### AEO: test samodzielnego akapitu

Chcę, aby fragment odpowiadający na pytanie nie tracił znaczenia po wyjęciu z artykułu. To szczególnie ważne, gdy system pobiera tylko część strony.

Przykład pytania: **Ile kawy użyć do przygotowania przelewu?**

> Dla przykładowego przepisu Etiopia Guji użyj 15 g kawy na 250 g wody o temperaturze 94°C. Przyjęty czas parzenia wynosi od 2:45 do 3:15. Traktuj te parametry jako punkt wyjścia dla tej partii, a nie uniwersalną receptę dla wszystkich kaw.

Jeżeli skopiuję ten akapit do pustego dokumentu, nadal wiem, czego dotyczy odpowiedź i jakie ma ograniczenia. Tego nie zapewni odpowiedź typu „użyj wyżej podanych parametrów”.

Stosuję listy do instrukcji, tabele do porównań i krótkie definicje do pojęć. Orientacyjne 40–60 słów w pierwszej odpowiedzi jest heurystyką, nie wymogiem wyszukiwarki. FAQ w treści może pomagać czytelnikom niezależnie od tego, czy wyszukiwarka udostępnia rozszerzone wyniki FAQ.

### GEO: cytowalność zamiast upychania słów kluczowych

Chcę dostarczać informacje, które mają powód zostać zacytowane: własne pomiary z opisem metody, poprawne dane, weryfikowalne źródła i jasno nazwane ograniczenia. Dodatkowa statystyka bez kontekstu nie zwiększa wartości artykułu.

Spójność encji oznacza, że nazwa marki, opis działalności i informacje o autorze nie przeczą sobie na stronie, w profilach i katalogach. Jeżeli system myli nazwę projektu, najpierw sprawdzam, czy błąd nie występuje w publicznie dostępnych źródłach. Nie próbuję wymuszać rekomendacji przez masowe tworzenie sztucznych wzmianek.

Plik `llms.txt` jest propozycją formatu udostępniania uporządkowanych informacji systemom językowym. Nie stanowi uniwersalnego standardu indeksowania, a jego obecność nie zapewnia cytowań. Nie jest też mechanizmem kontroli dostępu. Priorytetem pozostaje treść, dostępność strony i wiarygodność informacji.

---

## Boty AI, robots.txt i WAF

Z perspektywy bezpieczeństwa ważne jest rozróżnienie celu pobierania danych. Crawler wykorzystywany do treningu, robot wyszukujący treści do odpowiedzi oraz klient pobierający stronę na żądanie użytkownika niekoniecznie podlegają tym samym zasadom.

Przykładowe identyfikatory (należy sprawdzić ich aktualne znaczenie w dokumentacji dostawcy):

| Dostawca     | Trening lub zbiory danych                      | Wyszukiwanie     | Na żądanie użytkownika |
| ------------ | ---------------------------------------------- | ---------------- | ---------------------- |
| OpenAI       | GPTBot                                         | OAI-SearchBot    | ChatGPT-User           |
| Anthropic    | ClaudeBot                                      | Claude-SearchBot | Claude-User            |
| Perplexity   | -                                              | PerplexityBot    | Perplexity-User        |
| Google       | Google-Extended (token kontroli wykorzystania) | Googlebot        | Zależnie od usługi     |
| Common Crawl | CCBot                                          | -                | -                      |

Google-Extended nie jest osobnym user-agentem typowego crawlera wyszukiwarki. Reguły dotyczące pobierania na żądanie użytkownika mogą działać inaczej niż reguły automatycznego crawlowania. Dlatego nie zakładam, że jeden `Disallow` daje pełną kontrolę nad każdym sposobem pobrania treści.

### Polityka indeksowania to decyzja biznesowa

Załóżmy, że właściciel publicznego bloga chce umożliwić wyszukiwanie i cytowanie, ale ograniczyć pobieranie przez wybrane crawlery treningowe.

```text
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: CCBot
User-agent: Google-Extended
Disallow: /

User-agent: OAI-SearchBot
User-agent: Claude-SearchBot
User-agent: PerplexityBot
Disallow: /konto/
Disallow: /koszyk/

User-agent: *
Disallow: /konto/
Disallow: /koszyk/

Sitemap: https://palarnia-zuraw.example/sitemap.xml
```

Specyficzne grupy user-agent nie muszą dziedziczyć zasad z grupy `*`, dlatego powtarzam ograniczenia dla właściwych grup. To przykładowa polityka, nie kompletna konfiguracja dowolnego serwisu.

Najważniejsza rzecz: **robots.txt nie jest zabezpieczeniem dostępu.** Wrażliwe zasoby muszą być chronione przez uwierzytelnianie i autoryzację, a nie przez prośbę skierowaną do robota. Zablokowanie crawlowania nie zawsze oznacza usunięcie adresu z indeksu. Jeżeli chcę zarządzać indeksowaniem albo fragmentami treści, sprawdzam również działanie dyrektyw `noindex`, `nosnippet` i `max-snippet` w konkretnym systemie.

### Sprawdzam rzeczywisty ruch

Na własnym serwerze z logami nginx mogę policzyć deklarowane identyfikatory klientów:

```bash
grep -oE '(GPTBot|OAI-SearchBot|ChatGPT-User|ClaudeBot|Claude-SearchBot|Claude-User|PerplexityBot|Perplexity-User|CCBot)' \
  /var/log/nginx/access.log | sort | uniq -c | sort -rn
```

To liczba dopasowań w logach, nie dowód tożsamości robota. W typowym formacie logów pierwszy element wiersza zawiera adres klienta lub proxy:

```bash
grep 'GPTBot' /var/log/nginx/access.log | awk '{print $1}' | sort -u
```

Porównuję wyniki z dokumentacją operatora i publikowanymi zakresami IP lub zalecaną metodą weryfikacji DNS. User-agent można podrobić. Przy CDN muszę wiedzieć, czy log zawiera adres klienta, czy adres pośrednika, oraz czy nagłówki przekazujące adres są przyjmowane wyłącznie od zaufanych proxy.

### WAF i CDN

Możliwe jest, że `robots.txt` pozwala na pobranie strony, ale WAF odrzuca zapytanie. Sprawdzam logi, statusy HTTP, reguły antybotowe i konfigurację CDN. Nie wyłączam całej ochrony po to, aby zwiększyć szanse na cytowanie przez AI. Dopuszczam jedynie zweryfikowany ruch zgodny z polityką właściciela.

---

## Pomiar efektów: przed publikacją ustalam, co uznam za sukces

Jeśli najpierw opublikuję materiał, a dopiero później zdecyduję, co mierzyć, zawsze znajdę liczbę, która wygląda dobrze. Wolę ustalić cel, miernik, okres obserwacji i decyzję jeszcze przed publikacją.

| Kanał          | Cel                                 | Metryka                                 | Moment oceny |
| -------------- | ----------------------------------- | --------------------------------------- | ------------ |
| Artykuł        | Dotarcie do osób szukających wiedzy | Wyświetlenia, kliknięcia, zaangażowanie | 30 i 90 dni  |
| Newsletter     | Przejście do materiału lub zakup    | Kliknięcia, konwersje                   | 7 dni        |
| Instagram      | Wejścia i zapisy                    | Ruch z profilu, zapisy                  | 7 dni        |
| LinkedIn       | Rozmowy z właściwymi odbiorcami     | Merytoryczne wiadomości, wejścia        | 14 dni       |
| Karta produktu | Sprzedaż                            | Zamówienia / wizyty                     | Tygodniowo   |

Nie przenoszę progów z jednej firmy do drugiej bez uwzględnienia skali, sezonowości i celu. Próg 2% kliknięć w newsletterze może być eksperymentalną regułą decyzji, a nie uniwersalnym standardem jakości.

### UTM

UTM to parametry adresu URL, które pozwalają oznaczyć źródło kampanii. Trzymam ich nazewnictwo w jednym słowniku, aby `linkedin`, `LinkedIn` i `linked_in` nie rozbiły mi raportu na trzy źródła.

| Parametr     | Znaczenie                                     |
| ------------ | --------------------------------------------- |
| utm_source   | Skąd przychodzi użytkownik                    |
| utm_medium   | Rodzaj kanału, np. email lub social           |
| utm_campaign | Identyfikator kampanii                        |
| utm_content  | Wariant linku lub przycisku                   |
| utm_term     | Opcjonalne oznaczenie terminu, np. w reklamie |

```text
https://palarnia-zuraw.example/etiopia-guji?utm_source=newsletter&utm_medium=email&utm_campaign=jesien2026&utm_content=cta
```

Nie zapisuję w parametrach UTM danych osobowych, tokenów ani poufnych identyfikatorów. URL może trafić do historii przeglądarki, logów i narzędzi analitycznych.

### Widoczność w odpowiedziach AI

Dane z wyszukiwarek, raporty cytowań, analitykę ruchu i testy pytań traktuję jako różne źródła. Nie dodaję ich bezpośrednio do jednej liczby. Wyświetlenie linku to co innego niż jego kliknięcie, a wzmianka nie musi zawierać linku.

Mogę wykorzystać raporty Search Console i Bing Webmaster Tools, jeśli właściwe funkcje są dostępne dla danej witryny. Zakres tych raportów zmienia się, więc przed wdrożeniem sprawdzam aktualną dokumentację. Do ręcznego pomiaru nie potrzebuję komercyjnego narzędzia: wystarczy ustalony zestaw pytań i powtarzalna metodologia.

```csv
date,engine,question,mentioned,cited,correct,notes
2026-12-03,example-engine,Jak przygotować kawę w dripie?,yes,no,yes,synthetic-test
```

To przykładowy rekord, nie wynik rzeczywistego pomiaru. Zapisuję także lokalizację i język testu, model lub tryb, datę i liczbę powtórzeń. Odpowiedzi generatywne są zmienne, więc pojedyncze pytanie nie wystarcza do wyznaczenia stabilnej pozycji marki.

### Ruch z AI jako osobny kanał w GA4

W analityce mogę utworzyć grupę kanałów rozpoznającą źródło sesji. Przykładowy warunek regex do dostosowania do rzeczywistych danych:

```regex
^(chatgpt\.com|chat\.openai\.com|perplexity\.ai|gemini\.google\.com|copilot\.microsoft\.com|claude\.ai|chat\.mistral\.ai|deepseek\.com)$
```

Reguła powinna znaleźć się przed szerszym dopasowaniem ruchu referral. Lista domen nie jest kompletna i wymaga aktualizacji. Nie zobaczę w ten sposób wszystkich wizyt po interakcji z AI. Użytkownik może wpisać adres samodzielnie, a kliknięcia z funkcji AI zintegrowanej z wyszukiwarką mogą być raportowane jako ruch organiczny. Brak referrera nie dowodzi braku wpływu systemu AI.

---

## Pętla doskonalenia zamiast jednorazowej kampanii

```text
publikacja -> pomiar -> interpretacja -> decyzja
      ^                                   |
      |                                   v
nowy format <- aktualne źródło <- aktualizacja pakietu
```

Decyzja może oznaczać skalowanie, utrzymanie, poprawę albo wycofanie materiału. Jeżeli artykuł odpowiada na pytanie, które regularnie przyciąga czytelników, mogę przygotować short rozwijający jedno z pytań FAQ. Nie przepisuję w ciemno artykułu na wideo; wracam do aktualnych faktów i tworzę nowy format.

Jeżeli newsletter z konkretnym tytułem uzyskuje dobre wyniki, zachowuję go jako wzorzec stylu, ale nie jako źródło bieżącej ceny. Jeżeli recenzent odkrywa powtarzalną halucynację, zastanawiam się, czy mogę dopisać regułę, test albo przykład do pakietu. Jeśli pytania odbiorców się zmieniają, aktualizuję persony i treści.

Najlepszy materiał może wrócić w innym formacie, a słabszy może zostać poprawiony. Nie przypisuję zmiany wyniku samemu modelowi, gdy jednocześnie zmieniłem godzinę publikacji, grupę odbiorców i grafikę. Gdy to możliwe, zmieniam jeden element i porównuję wyniki na podobnej grupie.

Koszt procesu to nie tylko tokeny:

```text
koszt całkowity = generacje + narzędzia + integracja
                 + recenzja + poprawki + utrzymanie
```

Jeśli linter działa w ułamku sekundy, a człowiek poświęca dwadzieścia minut na każdą recenzję, to właśnie poprawa jakości wejścia może przynieść większą oszczędność niż wymiana modelu na tańszy.

---

## Ćwiczenie praktyczne: jeden materiał, pięć kanałów

Nie potrzebuję płatnego generatora obrazów ani agenta z dostępem do portali społecznościowych, aby sprawdzić, czy rozumiem ten proces. Wystarczy edytor, model językowy i jedno wiarygodne źródło. Celem jest przygotowanie pięciu szkiców, nie ich automatyczna publikacja.

### Zadanie

1. Wybieram własny materiał o objętości 1–2 stron, np. opis projektu, notatkę techniczną albo opis produktu.
2. Wypisuję zatwierdzone fakty, brakujące informacje i deklaracje, których nie mogę składać.
3. Buduję folder `brand/` według struktury z sekcji 3.
4. Opisuję głos marki i przygotowuję kilka pozytywnych oraz negatywnych przykładów języka.
5. Definiuję odbiorców oraz ich pytania.
6. Tworzę pięć materiałów osobno z tego samego źródła: artykuł, newsletter, post LinkedIn, post Instagram i scenariusz shortu.
7. Sprawdzam każdy plik linterem lub ręczną listą reguł.
8. Buduję tabelę twierdzeń dla każdego materiału i porównuję ją ze źródłem.
9. Zapisuję wersję, status i decyzję w rejestrze.
10. Ustalam metrykę oraz termin oceny dla każdego kanału.

### Kryteria ukończenia

- Każde twierdzenie faktualne ma potwierdzenie lub jawny status do uzupełnienia.
- Materiały nie przedstawiają zmyślonych historii jako osobistych doświadczeń.
- Zasady kanałów są zachowane bez zmiany faktów.
- Ostrzeżenia walidatora zostały rozstrzygnięte.
- Każda wersja ma identyfikowalny kontekst i właściciela decyzji.
- Agent nie ma prawa samodzielnie zmieniać zatwierdzonych faktów ani publikować szkiców.

### Dodatkowy eksperyment

Generuję trzy szkice bez pakietu i trzy szkice z pakietem przy tych samych warunkach, odbiorcach i limitach. Liczę błędy merytoryczne, naruszenia stylu, brakujące informacje i czas ręcznej recenzji. Zapisuję wyniki w tabeli.

| Wariant       | Liczba szkiców | Błędy faktów | Błędy stylu | Czas recenzji |
| ------------- | -------------: | -----------: | ----------: | ------------: |
| Bez kontekstu |              3 |   do pomiaru |  do pomiaru |    do pomiaru |
| Z kontekstem  |              3 |   do pomiaru |  do pomiaru |    do pomiaru |

Nie wpisuję fikcyjnych liczb jako wyników eksperymentu. Jeśli pakiet poprawia styl, ale zwiększa liczbę niepotwierdzonych obietnic, chcę to wiedzieć. Taki test pozwala mi ocenić rzeczywistą przydatność procesu na moim materiale.

---

## Najczęstsze pułapki

| Pułapka                                 | Co robię zamiast tego                         |
| --------------------------------------- | --------------------------------------------- |
| Jeden prompt do wszystkich kanałów      | Definiuję kontrakt formatu i odbiorcę         |
| Stary post jako źródło aktualnych liczb | Rozdzielam styl od zatwierdzonych faktów      |
| Wymyślona anegdota w pierwszej osobie   | Wymagam potwierdzonego doświadczenia autora   |
| Parafrazowanie kolejnych parafraz       | Każdy format generuję ze źródła               |
| Zero błędów w linterze jako akceptacja  | Weryfikuję twierdzenia i ryzyko               |
| Zakaz ujawniania sekretu w prompcie     | Nie przekazuję sekretu do modelu              |
| Prompt jako jedyna kontrola uprawnień   | Egzekwuję ograniczenia poza modelem           |
| Zaufanie do nazwy user-agent            | Weryfikuję tożsamość klienta i logi           |
| robots.txt jako kontrola dostępu        | Stosuję uwierzytelnianie i autoryzację        |
| GEO jako gwarancja cytowania            | Mierzę wyniki i dostarczam wartościową treść  |
| Publikowanie dla samego zasięgu         | Ustalam cel i regułę decyzji przed publikacją |

## Moja checklista przed publikacją

- [ ] Fakty są aktualne, mają właściciela i zatwierdzone źródło.
- [ ] Cena, termin, kod, jednostki i warunki nie zmieniły znaczenia.
- [ ] Nie ma wymyślonych cytatów, anegdot ani certyfikatów.
- [ ] Nazwy i terminologia są zgodne ze słownikiem.
- [ ] Format odpowiada odbiorcy i celowi kanału.
- [ ] Reguły walidatora i ręczna weryfikacja są zakończone.
- [ ] Grafika została sprawdzona w pełnej rozdzielczości.
- [ ] Prawa do treści, oznaczenia i deklaracje zostały zweryfikowane.
- [ ] Linki i parametry analityczne są poprawne.
- [ ] Nie ma danych poufnych ani niezatwierdzonych informacji osobowych.
- [ ] Zatwierdzona została dokładnie ta wersja, którą publikuję.
- [ ] Wiem, kiedy i w jaki sposób ocenię jej skuteczność.

---

## Dobre praktyki, które chcę zachować

Zaczynam od wiedzy, a nie od promptu. Wersjonuję kontekst i oddzielam fakty od przykładów stylu. Każdy kanał tworzę z zatwierdzonego źródła. To, co da się jednoznacznie sprawdzić, oddaję skryptowi; to, co wymaga osądu, pozostawiam człowiekowi.

Nie udostępniam modelowi danych, których nie potrzebuje. Nie daję uprawnienia do publikacji agentowi, który ma tylko pisać. Nie zmieniam treści po akceptacji bez ponownej kontroli. Pamiętam, że widoczność w wyszukiwarce i odpowiedziach AI jest konsekwencją wielu czynników, a nie jednego pliku lub specjalnego promptu.

## Mój skrót mentalny

```text
FACTS      - co mogę powiedzieć?
VOICE      - jak chcę to powiedzieć?
AUDIENCE   - komu i po co?
CHANNEL    - w jakiej formie?
VALIDATE   - co potrafię sprawdzić?
APPROVE    - kto odpowiada za wynik?
MEASURE    - co zrobię z rezultatem?
```

## Jedno zdanie, które chcę zapamiętać

**Nie automatyzuję samego pisania. Automatyzuję proces zamiany sprawdzonych informacji w użyteczne treści, pozostawiając kontrolę nad prawdą i publikacją po stronie człowieka.**

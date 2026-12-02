---
id: osint-2026-foundations
title: "OSINT bez zgadywania - od pierwszego tropu do zweryfikowanego ustalenia"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "reconnaissance",
    "intelligence-cycle",
    "search-operators",
    "wayback-machine",
    "cdx",
    "exiftool",
    "metadata",
    "ach",
    "opsec",
    "verification",
    "digital-evidence",
    "cti",
    "fraud",
    "cognitive-bias",
  ]
difficulty: beginner
shortDescription: "Praktyczne podstawy białego wywiadu: planowanie, hipotezy, wyszukiwarki, archiwa WWW, ocena narzędzi, weryfikacja informacji i dokumentowanie dowodów."
updatedAt: "2026-12-02"
---

# OSINT bez zgadywania - od pierwszego tropu do zweryfikowanego ustalenia

## Dlaczego piszę tę notatkę

Wyobraźmy sobie, że dostaję wiadomość ze spółdzielni mieszkaniowej. Od przyszłego miesiąca mam przelewać czynsz na inny rachunek. Dokument wygląda znajomo, ma właściwy nagłówek i podpis prezesa. W metadanych PDF znajduję nawet nazwisko osoby, która kiedyś pracowała w administracji.

Mam nazwisko. Mam dokument. Mam nawet potencjalny motyw. Czy właśnie rozwiązałem sprawę?

Nie. Mam jedynie pierwszą wersję wydarzeń, która wydaje mi się przekonująca. Co gorsza, jeżeli zacznę traktować tę wersję jako prawdziwą, każda następna informacja będzie przechodziła przez filtr mojego własnego przekonania.

Chcę nauczyć się prowadzić poszukiwania tak, żeby na końcu nie tylko mieć odpowiedź, ale również potrafić wyjaśnić, skąd ona się wzięła, co mogłoby ją podważyć i gdzie kończy się moja wiedza.

**Mój model mentalny: wyszukiwarka dostarcza tropy, a analityk dostarcza odpowiedź wraz z podstawą, na której można ją obronić.**

---

# Dane to jeszcze nie wywiad

Open-source intelligence (OSINT), czyli biały wywiad, polega na przekształcaniu publicznie dostępnych informacji w wiedzę odpowiadającą na konkretną potrzebę określonego odbiorcy we właściwym czasie. Publicznie dostępne nie musi oznaczać darmowe: niektóre rejestry czy zbiory komercyjne wymagają opłaty lub spełnienia warunków dostępu.

Jeżeli pobiorę sto dokumentów, ale nie potrafię odpowiedzieć na pytanie, dla którego je pobrałem, wykonałem pracę kolekcjonera danych, niekoniecznie analityka.

Podręcznik NATO z 2001 r. opisuje cztery poziomy przetwarzania informacji:

```text
OSD       surowy dokument, wpis, zdjęcie
  |
  v
OSIF      uporządkowana informacja
  |
  v
OSINT     analiza odpowiadająca na konkretne pytanie
  |
  v
OSINT-V   ustalenie zweryfikowane dodatkowym źródłem lub metodą
```

Na przykład zapis daty rejestracji domeny jest daną. Lista dat z rejestru i archiwum jest uporządkowaną informacją. Ocena przedziału, w którym uruchomiono serwis, odpowiada już na pytanie wywiadowcze. Dodatkowe, niezależne potwierdzenie podnosi wiarygodność ustalenia.

Nie mylę też użyteczności informacji z jej aktualnością. Odpowiedź dostarczona po podjęciu decyzji może być ciekawa historycznie, ale nie spełnić celu zadania.

## Rodziny wywiadu

| Obszar         | Charakter źródła           | Przykład jawnego materiału            |
| -------------- | -------------------------- | ------------------------------------- |
| HUMINT         | Źródła osobowe             | Opublikowany wywiad                   |
| SIGINT         | Sygnały                    | Jawne dane AIS i ADS-B                |
| IMINT / GEOINT | Obrazy i dane przestrzenne | Mapy, zdjęcia satelitarne             |
| FININT         | Informacje finansowe       | Rejestry firm, publiczny blockchain   |
| SOCMINT        | Media społecznościowe      | Publiczne komunikaty i wpisy          |
| CTI            | Informacje o zagrożeniach  | Raporty kampanii, domeny, certyfikaty |

Granice nie są sztywne. Jedna analiza może korzystać z kilku rodzajów źródeł. W SOC mogę zacząć od domeny z alertu phishingowego, a skończyć na ocenie, czy publiczne raporty wskazują na znaną kampanię. W antyfraudzie pytanie może dotyczyć autentyczności komunikatu lub istnienia kontrahenta.

Biały wywiad istniał na długo przed internetem: monitoring audycji BBC od 1939 r., amerykański FBMS od 1941 r., Open Source Center w 2005 r. i późniejsze śledztwa Bellingcat. Zmieniają się nośniki, ale potrzeba oceny informacji pozostaje.

---

# Cykl wywiadowczy - nie zaczynam od narzędzia

```text
PYTANIE / DECYZJA
        |
        v
    KIEROWANIE
        |
        v
     ZBIERANIE
        |
        v
   PRZETWARZANIE
        |
        v
       ANALIZA
        |
        v
  ROZPOWSZECHNIANIE
        |
        +---- nowe pytania ----> KIEROWANIE
```

Cykl wywiadowczy składa się z pięciu etapów. Kierowanie ustala odbiorcę, pytanie i termin. Zbieranie dobiera źródła. Przetwarzanie porządkuje, tłumaczy i zabezpiecza materiał. Analiza sprawdza hipotezy oraz niepewność. Rozpowszechnianie przekazuje wynik w formie użytecznej dla odbiorcy.

Jeżeli na etapie analizy pojawia się nowe pytanie, wracam do planowania. Nie oznacza to, że muszę od razu rozszerzyć zakres całej sprawy.

## Karta zadania przed pierwszym kliknięciem

Zamiast polecenia „znajdź wszystko o firmie”, wolę pytanie „czy firma prowadziła działalność pod deklarowanym adresem przed 2024 r.?”. Drugie pytanie ma wyraźny zakres czasowy i da się wskazać źródło, które pomoże je rozstrzygnąć.

Przykład karty dla fikcyjnej spółdzielni:

```yaml
case_id: ZORZA-01
recipient: zarzad_spoldzielni
decision: czy_ostrzec_mieszkancow
question: czy_komunikat_o_zmianie_rachunku_jest_autentyczny
inputs:
  - suspicious_notice.pdf
  - sender_domain
hypotheses:
  H1: dokument_przygotowala_byla_pracownica
  H2: wykorzystano_publiczny_szablon
  H3: komunikat_jest_autentyczny
scope: publiczne_zrodla_bez_kontaktu_z_nadawca
sources: [metadata, public_documents, archives, official_notices]
time_budget_minutes: 120
stop_when: odpowiedz_z_poziomem_pewnosci_lub_koniec_budzetu
output: facts_inferences_hypotheses_gaps
```

Dobre pytanie jest konkretne, sprawdzalne, osadzone w czasie, związane z decyzją odbiorcy i proporcjonalne do potrzeb. Hipoteza musi dać się obalić. Nie pomijam zwyczajnej możliwości, że dokument jest prawdziwy, tylko dlatego, że podejrzewam oszustwo.

Kończę, gdy mam wystarczającą odpowiedź, nowe źródła nie zmieniają oceny, kończy się budżet lub dalsze działania wychodzą poza zakres. Wynik „nie udało się ustalić”, z opisem sprawdzonych źródeł, jest pełnoprawnym wynikiem.

## Dobieram źródło do pytania

| Punkt wyjścia               | Pierwsze źródła                                   |
| --------------------------- | ------------------------------------------------- |
| Firma                       | Rejestry, oficjalne komunikaty, archiwa           |
| Domena                      | Rejestr domen, archiwa, publiczne bazy techniczne |
| Dokument                    | Metadane, wyszukiwarki, archiwalne wersje         |
| Wydarzenie                  | Publikacja pierwotna, archiwa, niezależne relacje |
| Zdjęcie publicznego obiektu | Pierwotna publikacja, mapy, publiczne fotografie  |

Nie muszę sprawdzać każdego możliwego źródła. Każdy pivot powinien odpowiadać na konkretne pytanie lub rozróżniać hipotezy.

---

# Pasywny, półpasywny i aktywny recon

To, że nie uruchamiam skanera portów, nie oznacza jeszcze, że nie pozostawiam śladów.

| Działanie                                  | Kto może zobaczyć zapytanie | Klasyfikacja robocza                               |
| ------------------------------------------ | --------------------------- | -------------------------------------------------- |
| Wyszukiwarka lub archiwum                  | Operator usługi             | Pasywny                                            |
| WHOIS / crt.sh                             | Operator rejestru lub bazy  | Pasywny względem celu                              |
| Pytanie do usługi AI                       | Dostawca AI                 | Pasywny względem celu, ryzyko ujawnienia kontekstu |
| Pobranie PDF ze strony badanej organizacji | Serwer organizacji          | Półpasywny                                         |
| Skanowanie portów lub katalogów            | Badany system               | Aktywny                                            |
| Kontakt z człowiekiem                      | Odbiorca                    | Aktywny                                            |

Ten podział można powiązać z PTES oraz taktyką Reconnaissance (TA0043) MITRE ATT&CK, np. T1593, T1596, T1594 i T1595. Jest to mapa zachowań, a nie automatyczna klasyfikacja legalności.

Pasywność jest relacją względem celu, a nie gwarancją anonimowości. Nawet jeśli badana organizacja nie otrzymuje mojego ruchu, dostawca wyszukiwarki może poznać treść zapytania. W pracy analitycznej rozdzielam profile przeglądarki i nie przekazuję poufnego kontekstu do przypadkowych usług.

## Dostępność nie oznacza dowolności wykorzystania

Rozróżniam trzy pytania: czy mogę uzyskać informację, czy mam podstawę do jej przetwarzania i czy rzeczywiście potrzebuję jej do zadania. W tym kontekście istotne są m.in. art. 6, 9 i 14 RODO oraz art. 267 i 190a KK. Publiczny charakter danych nie znosi sam w sobie obowiązków wynikających z RODO. Przykłady Bisnode i Clearview AI ilustrują różnicę między możliwością pobrania informacji a prawem do jej masowego przetwarzania. Sprawy amerykańskie dotyczące scrapingu nie rozstrzygają obowiązków wynikających z prawa UE.

Powyższe przepisy traktuję jako mapę ryzyk, a nie indywidualną opinię prawną. Przed zastosowaniem ich do konkretnej sprawy sprawdzam aktualne brzmienie i kontekst prawny.

Zdjęcia mogą ujawniać znacznie więcej niż zamierzony temat fotografii, a publiczne aktywności w aplikacjach fitness mogą odsłaniać wrażliwy kontekst. To istotny argument za minimalizacją publikowanych danych i świadomym OPSEC.

---

# Wyszukiwarka - narzędzie do stawiania pytań

Wyniki wyszukiwania zależą od indeksu, języka, lokalizacji, ustawień i czasu. Podsumowanie AI nie zastępuje źródłowej strony. Zapisuję rzeczywiste zapytanie i datę, a nie tylko link do wyniku.

Poniższe zestawienie odzwierciedla stan dokumentacji i działania operatorów z 2 listopada 2026 r. Nie zakładam, że wszystkie zachowają się identycznie w przyszłości.

| Operator             | Przykład                             | Znaczenie                                             |
| -------------------- | ------------------------------------ | ----------------------------------------------------- |
| `"fraza"`            | `"rejestr umów"`                     | Dopasowanie frazy, również w części metadanych strony |
| `site:`              | `site:gov.pl`                        | Ograniczenie do domeny lub prefiksu                   |
| `-`                  | `"cyberbezpieczeństwo" -szkolenie`   | Wykluczenie                                           |
| `filetype:`          | `filetype:pdf`                       | Typ dokumentu                                         |
| `before:`            | `before:2025-01-01`                  | Ograniczenie daty według indeksu                      |
| `after:`             | `after:2024-01-01`                   | Ograniczenie daty według indeksu                      |
| `after:` + `before:` | `after:2024-01-01 before:2025-01-01` | Zakres dat                                            |

Operatory `intitle:`, `inurl:`, `intext:`, `OR`, `*` i `AROUND(n)` traktuję jako mniej przewidywalne. Testuję ich działanie na znanych wynikach. Cudzysłów nie gwarantuje identyczności znak po znaku, a data indeksu nie musi odpowiadać dacie powstania dokumentu.

## Buduję zapytanie krok po kroku

```text
"Ogłoszenie Zarządu"
site:smzorza.example "Ogłoszenie Zarządu"
site:smzorza.example filetype:pdf "Ogłoszenie Zarządu"
site:smzorza.example filetype:pdf "Ogłoszenie Zarządu" before:2020-01-01
```

Domena `.example` jest fikcyjna; zapytania ilustrują metodę, nie prowadzą do rzeczywistej spółdzielni. Każdy krok dodaje jedno ograniczenie. Gdy przestaję otrzymywać wyniki, mogę sprawdzić, które ograniczenie okazało się zbyt restrykcyjne.

W przypadku języka polskiego uwzględniam odmianę, znaki diakrytyczne, skróty nazw podmiotów i dawne nazwy. W przypadku dokumentów z numerami sprawdzam wariant ze spacjami i bez nich. To samo dotyczy transliteracji nazw w innych alfabetach.

## Indeksy nie są identyczne

Google, Bing, Yandex, Brave, Mojeek i Marginalia mają różne indeksy. DuckDuckGo, Kagi czy Startpage mogą korzystać z cudzych wyników w różnym stopniu. Dwa interfejsy wykorzystujące ten sam indeks nie muszą dostarczać niezależnych informacji.

Tryb klasycznych wyników i tryb dosłowny Google (odpowiednio `udm=14`, `tbs=li:1`) pomagają kontrolować sposób wyszukiwania, ale nie gwarantują kompletności ani pełnej powtarzalności.

Stare poradniki wymieniają `cache:`, `related:` i parametr `num=100`. Ich działanie zmieniało się lub zostało wycofane. To samo dotyczy zamknięcia Bing Search API. Nie buduję workflow opartego wyłącznie na pojedynczym dostawcy.

## Dokumenty i źródła urzędowe

```text
site:gov.pl filetype:pdf "plan zamówień publicznych"
site:gov.pl filetype:pdf "cyberbezpieczeństwa"
site:uodo.gov.pl filetype:pdf "decyzja" "kara"
site:gov.pl/attachment "sprawozdanie"
```

Brak rozszerzenia w URL nie przesądza o formacie. `robots.txt` nie jest mechanizmem kontroli dostępu. Przybliżona liczba wyników nie jest liczbą wszystkich istniejących dokumentów.

Jeżeli istnieje oficjalne API, wolę strukturę JSON od parsowania wyglądu strony. Przykładowe zapytania z kodowaniem parametrów przez curl:

```bash
curl -G 'https://api.dane.gov.pl/1.4/search' \
  --data-urlencode 'q=cyberbezpieczeństwo' --data 'per_page=3'
curl -G 'https://api.sejm.gov.pl/eli/acts/search' \
  --data-urlencode 'title=cyberbezpieczeństwa' --data 'limit=3'
```

BIP, ELI, Monitor Polski i Dziennik Ustaw są różnymi punktami wejścia do dokumentów. Powyższych zapytań nie wykonywałem w ramach pisania notatki.

---

# Metadane - zapis pola, nie tożsamość autora

```bash
exiftool -a -G1 suspicious_notice.pdf
pdfinfo suspicious_notice.pdf
```

`-a` pozwala zobaczyć również powtarzające się tagi, `-G1` pokazuje grupę metadanych. Warto porównać pola autora, tytułu, narzędzia, dat utworzenia i modyfikacji z innym dokumentem. Analizuję kopię, zachowując oryginał.

Metadane można zmienić; mogą pochodzić z szablonu, ustawień aplikacji lub wcześniejszej wersji. Pole Author nie jest dowodem tożsamości osoby, która stworzyła aktualną treść. Data utworzenia może odzwierciedlać zegar komputera, a nie moment publikacji.

W analizie obrazów podobne ograniczenia dotyczą detekcji klonów, ELA i analizy luminancji. Powtarzające się wzory, ponowna kompresja i obróbka mogą powodować anomalie bez celowego fałszerstwa. Wynik wizualizacji jest wskazówką do sprawdzenia, nie werdyktem.

---

# Archiwa WWW - internet ma historię, ale nie pełną pamięć

| Archiwum        | Sposób działania / zastosowanie                                      |
| --------------- | -------------------------------------------------------------------- |
| Wayback Machine | Kopie z crawlera i zapisów na żądanie, kalendarz, Changes, URLs, CDX |
| Common Crawl    | Próbkowy crawl, surowe pliki WARC                                    |
| Arquivo.pt      | Wyszukiwanie w treści archiwalnych stron                             |
| archive.today   | Zapis na żądanie, dodatkowa weryfikacja integralności                |
| Ghostarchive    | Zapis na żądanie, również niektóre materiały wideo                   |

Archiwa mają różną dostępność, zasięg i ograniczenia. Według stanu z listopada 2026 r. Memento TimeTravel został wyłączony, a MemGator pozostaje alternatywą do samodzielnego uruchomienia. Status tych usług wymaga ponownego sprawdzenia przed użyciem.

Brak kopii nie dowodzi braku strony. Robot mógł nie odwiedzić adresu, otrzymać przekierowanie, zostać zablokowany lub nie zapisać zależnych zasobów. Pierwsza kopia mówi, kiedy archiwum odnotowało stronę, nie kiedy ją założono.

## CDX API - praca na indeksie kopii

```bash
curl -G 'https://web.archive.org/cdx/search/cdx' \
  --data-urlencode 'url=sekurak.pl' \
  --data 'output=json' --data 'limit=10' \
  --data 'fl=timestamp,original,statuscode,digest'
```

| Parametr               | Znaczenie                                        |
| ---------------------- | ------------------------------------------------ |
| `url`                  | Adres lub wzorzec                                |
| `from`, `to`           | Zakres znaczników czasu                          |
| `filter`               | Filtr pola, np. statusu HTTP                     |
| `collapse=digest`      | Redukcja sąsiednich rekordów o tym samym skrócie |
| `collapse=timestamp:4` | Grupowanie sąsiednich rekordów według roku       |
| `fl`                   | Wybór kolumn                                     |
| `limit`                | Ograniczenie odpowiedzi                          |

Przykład wyszukania kopii z określonego okresu:

```bash
curl -G 'https://web.archive.org/cdx/search/cdx' \
  --data-urlencode 'url=sekurak.pl' \
  --data 'from=2012' --data 'to=2013' \
  --data 'filter=statuscode:200' --data 'collapse=digest' \
  --data 'fl=timestamp,original,statuscode,digest' --data 'output=json'
```

Filtr 200 jest użyteczny przy szukaniu treści, ale może ukryć historię przekierowań. Dlatego nie stosuję go automatycznie do każdej analizy. Kod 429, 503 czy 504 oznacza problem zapytania lub dostępności, nie brak materiału. Ograniczam zakres i liczbę ponowień.

Adres z `id_` pozwala uzyskać wersję bez standardowego paska Wayback. Zapisany digest CDX opisuje archiwizowaną treść; własny SHA-256 pobranego pliku dokumentuje konkretną kopię, którą zachowałem. To nie są zamienne identyfikatory.

## Archiwum może być zbiorem danych

Przykład analizy historycznej: zestawienie 15 kopii NewsGuard AI Tracking Center pokazało zmianę liczby monitorowanych witryn z 138 w czerwcu 2023 r. do 3749 w listopadzie 2026 r. W tym okresie zmieniła się jednak definicja kategorii. Nie mogę interpretować całego wzrostu jako wzrostu tego samego zjawiska bez sprawdzenia metodologii.

---

# Narzędzie przyspiesza metodę, nie zastępuje jej

Katalogi takie jak OSINT Framework, Bellingcat Toolkit, IntelTechniques, Awesome OSINT i Cyber Detective służą do odkrywania możliwych narzędzi. Wybieram je według zadania, nie liczby gwiazdek na GitHubie.

| Typ           | Przykłady                       | Co kontroluję                         |
| ------------- | ------------------------------- | ------------------------------------- |
| Przeglądarka  | SingleFile, archiwa             | Uprawnienia rozszerzeń, jakość kopii  |
| Usługa online | Rejestry, crt.sh, wyszukiwarki  | Ujawnienie zapytań, limity, regulamin |
| Konsola       | ExifTool, WHOIS, własne skrypty | Wersję, zależności, wejście i wyjście |

Przed użyciem pytam, czy projekt jest utrzymywany, ile kosztuje, czego wymaga, co wysyła, jaką ma trafność i jakie ograniczenia prawne lub licencyjne obowiązują. Warto pamiętać, że gwiazdki, ostatni push i zmiana README nie dowodzą utrzymania funkcjonalnego kodu. Przykładami są twint, SpiderFoot i Photon. Ceny Maltego, Hunchly, Shodan i innych narzędzi są jedynie migawką z 2 listopada, nie aktualnym cennikiem.

ExifTool przy lokalnym odczycie pliku nie musi wysyłać go do sieci. Narzędzia sieciowe oraz agregatory mogą ujawniać zapytania operatorom i zewnętrznym platformom. Przed automatyzacją sprawdzam dokumentację oraz przepływ danych.

Testuję narzędzie na własnym kontrolowanym przypadku o znanej odpowiedzi. Porównuję trafienia, braki i fałszywe alarmy z ręczną metodą, zapisując wersję, parametry i czas. Narzędzie, którego nie umiem zweryfikować, nie staje się podstawą mojego wniosku.

---

# Weryfikacja - trzy linki nie oznaczają trzech źródeł

```text
-
                PIERWOTNA PUBLIKACJA
                 /       |       \
                A        B        C

     trzy adresy, jedno pochodzenie informacji
```

Szukam autora pierwotnej publikacji, daty i tego, skąd autor zna daną informację. Niezależność polega na odmiennym pochodzeniu materiału, nie odmiennym adresie URL.

Dobrym przykładem jest materiał z gry Arma 3 przedstawianego jako autentyczny film wojskowy. Odnalezienie wcześniejszej wersji zmienia interpretację filmu, którego popularność sama w sobie nie jest dowodem. Innym przykładem jest sprawa uszkodzenia domu w Wyrykach: pierwsze doniesienia i późniejsza ocena prokuratury różniły się. Nie zamieniam pierwszego nagłówka w fakt.

## AI nie jest weryfikatorem

Model może pomóc uporządkować notatki, zaproponować alternatywne hipotezy lub przetłumaczyć tekst. Nie może zastąpić sprawdzenia, czy cytowane źródło istnieje i rzeczywiście potwierdza twierdzenie. Modele mogą błędnie przypisywać zdjęcia do innych wydarzeń, a generatywne „wyostrzanie” materiału może zmieniać jego treść. Wygenerowany detal nie jest odzyskanym dowodem.

## Błędy poznawcze

| Pułapka           | Co robię zamiast tego                                 |
| ----------------- | ----------------------------------------------------- |
| Confirmation bias | Szukam dowodu sprzecznego z własną wersją             |
| Anchoring         | Zapisuję alternatywy przed oceną pierwszego tropu     |
| Availability bias | Nie utożsamiam łatwości znalezienia z wartością       |
| Mirror imaging    | Nie zakładam, że inni działają według moich motywacji |
| Satisficing       | Sprawdzam, czy pierwsza pasująca wersja jest jedyną   |
| Echo              | Ustalam wspólne pochodzenie powtarzanych informacji   |

Błędna identyfikacja osób może mieć realne konsekwencje, czego przykładem była internetowa pomyłka podczas śledztwa w Bostonie w 2013 r. Podobieństwo, wspólne nazwisko lub pewny ton nie są wystarczającym dowodem tożsamości.

---

# ACH - analiza konkurencyjnych hipotez

Analysis of Competing Hypotheses, opisana przez R. J. Heuera, odwraca kierunek myślenia. Nie liczę, ile informacji mogę dopasować do ulubionej teorii. Szukam tych, które pozwalają odrzucić alternatywne wyjaśnienia.

```text
HIPOTEZY H1 / H2 / H3
          |
          v
      MACIERZ DOWODÓW
          |
          v
     SZUKANIE SPRZECZNOŚCI
          |
          v
     OCENA WRAŻLIWOŚCI
          |
          v
     WNIOSEK + LUKI + WARUNKI ZMIANY
```

Osiem kroków ACH: definiuję hipotezy, zbieram dowody również w postaci uzasadnionych braków, buduję macierz, ograniczam znaczenie elementów nierozróżniających hipotez, szukam sprzeczności, sprawdzam zależność wniosku od pojedynczego dowodu, raportuję alternatywy i wskazuję, co zmieni ocenę.

Nie jest to mechaniczna suma punktów. Dowody różnią się wiarygodnością i mogą pochodzić z tego samego źródła. Brak oczekiwanego materiału jest istotny tylko wtedy, gdy rzeczywiście można było go oczekiwać i wykryć.

## System admiralicji

| Kod | Wiarygodność źródła   | Kod | Wiarygodność informacji  |
| --- | --------------------- | --- | ------------------------ |
| A   | Całkowicie wiarygodne | 1   | Niezależnie potwierdzona |
| B   | Zwykle wiarygodne     | 2   | Prawdopodobnie prawdziwa |
| C   | Dość wiarygodne       | 3   | Możliwe, że prawdziwa    |
| D   | Zwykle niewiarygodne  | 4   | Wątpliwa                 |
| E   | Niewiarygodne         | 5   | Nieprawdopodobna         |
| F   | Nie można ocenić      | 6   | Nie można ocenić         |

A2 i F2 to inne sytuacje mimo identycznej oceny informacji. Nowe źródło bez historii nie jest automatycznie niewiarygodne; może być niemożliwe do oceny.

## Prawdopodobieństwo a pewność

Skala PHIA porządkuje język prawdopodobieństwa: 0–5% znikoma szansa, 10–20% bardzo mało prawdopodobne, 25–35% mało prawdopodobne, 40–50% realna możliwość, 55–75% prawdopodobne, 80–90% bardzo prawdopodobne, 95–100% prawie pewne. Przerwy między zakresami są celowe. To słownik komunikowania ocen, nie sposób wyliczania ich z liczby linków.

Pewność (niska, średnia, wysoka) określa jakość podstaw oceny. Mogę uznać hipotezę za prawdopodobną przy niskiej pewności, gdy materiał jest ograniczony. Nie udaję precyzji statystycznej tam, gdzie jej nie mam.

---

# Dokumentowanie - dowód powinien przetrwać zniknięcie strony

Według Berkeley Protocol istotne jest zachowanie URL, HTML i pełnego zrzutu strony oraz skrótu przy pozyskaniu. W praktyce zapisuję czas w UTC i dbam o synchronizację zegara.

```text
ŹRÓDŁO -> POZYSKANIE -> ORYGINALNA KOPIA + SHA-256
                              |
                              v
                         DZIENNIK UTC
                              |
                              v
                    ANALIZA NA KOPII ROBOCZEJ
                              |
                              v
                         RAPORT Z ID DOWODU
```

Przykładowa struktura projektu:

```text
case-001/
  task.yaml
  originals/
  working/
  screenshots/
  evidence.jsonl
  hashes.sha256
  report.md
```

Lokalne wyliczenie skrótu (macOS):

```bash
shasum -a 256 originals/notice.pdf > hashes.sha256
shasum -a 256 -c hashes.sha256
```

SHA-256 pozwala wykryć zmianę zachowanego pliku. Sam w sobie nie potwierdza autorstwa ani prawdziwości treści. Zachowuję pełny skrót, a skrót skrócony stosuję wyłącznie do prezentacji.

Przykład rekordu (szablon, nie rzeczywisty dowód):

```json
{
  "id": "E01",
  "requested_url": "https://example.org/notice.pdf",
  "final_url": "https://example.org/notice.pdf",
  "acquired_utc": "2026-12-02T10:00:00Z",
  "tool": "browser",
  "http_status": 200,
  "sha256": "<full-computed-hash>",
  "path": "originals/notice.pdf",
  "observation": "Document retrieved",
  "collector": "analyst"
}
```

Zapisuję również wersję narzędzia, kontekst znalezienia, ewentualne przekierowania i błędy. Publiczne archiwizowanie nie zawsze jest właściwe, gdy może ujawnić informacje o badaniu.

## Czas - cztery różne zegary

| Źródło                  | Co oznacza data                   |
| ----------------------- | --------------------------------- |
| PDF CreateDate          | Deklarowany czas utworzenia pliku |
| Wayback timestamp       | Czas wykonania kopii UTC          |
| WordPress date/date_gmt | Data przypisana publikacji w CMS  |
| WHOIS created           | Data wpisu rejestracyjnego domeny |
| HTTP Date               | Czas odpowiedzi serwera           |

Nie dopisuję strefy czasowej do danych, które jej nie zawierają, bez sprawdzenia dokumentacji. W raporcie rozróżniam czas zdarzenia, publikacji, archiwizacji i własnego pozyskania.

---

# Case study - pismo, które wyglądało prawdziwie

Wyobraźmy sobie fikcyjną sprawę oszustwa. Spółdzielnia Zorza otrzymuje zgłoszenie dotyczące zmiany rachunku. Pismo zawiera presję czasu, brak telefonu i kontakt w obcej domenie. To sygnały ostrzegawcze, ale nie rozstrzygnięcie.

Metadane pliku wskazują dawną pracownicę, Word 2016 i datę 28 października 2026 r. W archiwalnym wzorze z 2019 r. występuje identyczny autor i tytuł. Podpis należy do prezesa, który nie pełni już funkcji. Dodatkowo ten sam fikcyjny rachunek występuje w piśmie dotyczącym innej spółdzielni.

| Dowód                           | H1: była pracownica      | H2: użycie publicznego wzoru | H3: autentyczne pismo |
| ------------------------------- | ------------------------ | ---------------------------- | --------------------- |
| Autor w metadanych              | Zgodny                   | Zgodny                       | Zgodny                |
| Stary publiczny wzór            | Neutralny                | Zgodny                       | Zgodny                |
| Nieaktualny podpis              | Zgodny                   | Zgodny                       | Sprzeczny             |
| Obca domena kontaktu            | Zgodny                   | Zgodny                       | Sprzeczny             |
| Ten sam rachunek w innym piśmie | Osłabia prostą wersję H1 | Zgodny                       | Sprzeczny             |

Najważniejszy wniosek: metadane nie rozróżniają hipotez. Powszechne użycie wzoru podważa przypisanie autorstwa, a współdzielony rachunek wspiera hipotezę szerszej kampanii. Nie wyklucza jednak logicznie każdego możliwego udziału byłej pracownicy.

Ocena na podstawie przedstawionych dowodów: wysoka pewność, że pismo nie pochodzi od spółdzielni; średnia pewność co do kampanii obejmującej kilka osiedli. Nie ustalono tożsamości sprawcy. Fikcyjny rachunek użyty w ćwiczeniu ma błędną sumę kontrolną; poprawna suma kontrolna prawdziwego rachunku nie potwierdza jego właściciela.

Rozdzielam cztery rodzaje zdań:

- **Fakt:** archiwalny dokument zawiera takie samo pole autora.
- **Wniosek:** dokument prawdopodobnie wykorzystuje publiczny wzór.
- **Hipoteza:** pismo jest częścią szerszej kampanii.
- **Luka:** nie ustalono osoby odpowiedzialnej za przygotowanie pisma.

---

# Case study - kiedy naprawdę wystartował Sekurak?

Kiedy strona faktycznie zaczęła działać? To pytanie, na które nie wystarczy jeden timestamp. Poniższa oś czasu zestawia trzy różne rodzaje danych historycznych: rejestrację domeny, kopie archiwalne oraz datę deklarowaną przez system CMS.

| Data                 | Źródło    | Co ustalono                               |
| -------------------- | --------- | ----------------------------------------- |
| 05.11.2012           | WHOIS     | Rejestracja domeny                        |
| 30.12.2012 06:36 UTC | Wayback   | Zaślepka hostingu                         |
| 28.01.2013 21:10 UTC | WordPress | Deklarowana data najstarszego wpisu w API |
| 30.01.2013 18:38 UTC | Wayback   | Nadal zaślepka, ten sam digest            |
| 05.02.2013 04:44 UTC | Wayback   | Działający serwis z wpisami               |

```text
rejestracja domeny ---- zaślepka ---- zaślepka | ??? | działający serwis
                                              ^     ^
                                       30.01 18:38  05.02 04:44 UTC
```

Przedział między ostatnią zaślepką i pierwszą kopią serwisu jest udokumentowanym przedziałem przejścia widocznego w archiwum. Nie ustala dokładnego dnia i nie wyklucza wcześniejszej krótkotrwałej dostępności lub publikacji pod inną nazwą. Najstarsza data wpisu jest deklaracją CMS; mogła zostać ustawiona wcześniej niż publiczne uruchomienie strony.

Zapytanie do publicznego API WordPressa trafia bezpośrednio na badany serwer, w odróżnieniu od zapytania do CDX. Źródła reprezentują różne metody obserwacji, choć treść archiwum i CMS może mieć wspólne pochodzenie. To ważne przy ocenie niezależności.

Przykładowa forma raportu:

**Wniosek:** obserwowane przejście od zaślepki do serwisu nastąpiło między 30 stycznia a 5 lutego 2013 r. **Pewność:** wysoka co do obserwacji archiwalnych, z ograniczeniami dotyczącymi dokładnego momentu publicznego startu. **Luki:** brak ciągłych zapisów i brak sprawdzenia wcześniejszej publikacji pod inną nazwą.

---

# Ćwiczenie praktyczne - historia własnej strony

Wybieram własną domenę albo publiczny serwis, którego historię mogę analizować bez zbierania danych osobowych. Pytanie: kiedy w dostępnych archiwach pojawiła się pierwsza wersja zawierająca właściwą treść?

1. Tworzę kartę zadania i co najmniej dwie hipotezy.
2. Sprawdzam datę domeny w rejestrze, jeśli jest dostępna.
3. Odczytuję najstarsze rekordy CDX i porównuję digesty.
4. Zapisuję ostatnią zaślepkę i pierwszą kopię z treścią.
5. Porównuję inne jawne źródło, np. publiczny komunikat o starcie.
6. Zachowuję kopie, URL, czas UTC i pełne SHA-256.
7. Piszę wniosek, określam pewność i wskazuję luki.

Nie kończę ćwiczenia, gdy znajdę najstarszą datę. Kończę, gdy potrafię wyjaśnić, co dokładnie ta data oznacza i czego nie dowodzi.

---

# Najczęstsze pułapki

- Zbieranie informacji bez pytania i odbiorcy.
- Traktowanie nazwiska w metadanych jako dowodu autorstwa.
- Przyjęcie pierwszej pasującej hipotezy jako faktu.
- Uznawanie liczby wyników wyszukiwarki za pełną listę.
- Mylenie daty rejestracji domeny, publikacji i archiwizacji.
- Wnioskowanie o nieistnieniu strony na podstawie braku kopii.
- Liczenie przedruków jako niezależnych potwierdzeń.
- Używanie martwych operatorów i nieutrzymywanych narzędzi.
- Ujawnianie kontekstu sprawy zewnętrznym usługom.
- Traktowanie generatywnego wyostrzania jako odzyskania dowodu.
- Zapisywanie jedynie linku bez kopii, czasu i integralności.
- Przedstawianie braku danych jako rozstrzygnięcia.

# Dobre praktyki, które chcę zachować

- Najpierw pytanie, odbiorca, zakres i kryterium zakończenia.
- Co najmniej dwie konkurencyjne hipotezy.
- Najpierw metoda ręczna, potem automatyzacja.
- Test narzędzia na znanym przypadku i zapis jego wersji.
- Sprawdzenie pochodzenia informacji, nie tylko jej popularności.
- Rozdzielenie faktu, wniosku, hipotezy i luki.
- Oddzielna ocena źródła, informacji i pewności analitycznej.
- Zachowanie oryginału, UTC, SHA-256 i kontekstu pozyskania.
- Minimalizacja danych i świadomy wybór punktów kontaktu.
- Wskazanie informacji, która mogłaby zmienić ocenę.

# Mój mentalny skrót

```text
O CO PYTAM?
  -> Co może rozstrzygnąć pytanie?
  -> Jakie inne wyjaśnienie pasuje?
  -> Skąd pochodzi informacja?
  -> Co może ją podważyć?
  -> Czy ktoś odtworzy mój tok ustaleń?
  -> Czego nadal nie wiem?
```

# Jedno zdanie, które chcę zapamiętać

**Dobry OSINT nie polega na znalezieniu informacji, która pasuje do mojej teorii, tylko na zbudowaniu odpowiedzi, która przetrwa próbę jej podważenia.**

---

## Źródła i dalsza nauka

- Tomasz Turba, Narzędziownik OSINT 3.0 Revolutions, sesja 1/12, Listopad 3, 2026, Securitum.
- [Narzędziownik OSINT](https://osint.sekurak.pl/)
- [MITRE ATT&CK – Reconnaissance](https://attack.mitre.org/tactics/TA0043/)
- [Wayback Machine](https://web.archive.org/)
- [Common Crawl](https://commoncrawl.org/)
- [ExifTool](https://exiftool.org/)
- [Bellingcat Toolkit](https://bellingcat.gitbook.io/toolkit)
- R. J. Heuer, Psychology of Intelligence Analysis, 1999; Berkeley Protocol on Digital Open Source Investigations; NATO OSINT Handbook (2001).

Dane historyczne i stan usług odnoszą się do listopada 2026 r. Dostępność operatorów, limity i ceny warto sprawdzić przed użyciem. Komendy i szablony mają charakter edukacyjny; nie stanowią zapisu moich własnych testów.

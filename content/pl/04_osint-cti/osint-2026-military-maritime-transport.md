---
id: osint-2026-military-maritime-transport
title: "OSINT militarny, morski i transportowy - od obserwacji do zweryfikowanego dowodu"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "military-osint",
    "maritime-osint",
    "transport-osint",
    "geoint",
    "imagery-intelligence",
    "ais",
    "imo",
    "mmsi",
    "mid",
    "nmea",
    "sog",
    "cog",
    "ads-b",
    "mode-s",
    "icao",
    "mlat",
    "squawk",
    "gnss",
    "gps-spoofing",
    "jamming",
    "uic",
    "luhn",
    "satellite-imagery",
    "sentinel-1",
    "sentinel-2",
    "sar",
    "copernicus",
    "stac",
    "geojson",
    "gis",
    "qgis",
    "openstreetmap",
    "google-earth",
    "remote-sensing",
    "resolution",
    "metadata",
    "exiftool",
    "c2pa",
    "virin",
    "invid",
    "reverse-image-search",
    "chronolocation",
    "digital-evidence",
    "sha256",
    "chain-of-custody",
    "utc",
    "ach",
    "verification",
    "source-validation",
    "data-quality",
    "correlation",
    "attribution",
    "disinformation",
    "confirmation-bias",
    "opsec",
    "cti",
    "python",
    "csv",
    "json",
    "timeline",
    "risk-analysis",
    "sanctions-compliance",
    "equasis",
    "gisis",
    "fact-checking",
  ]
difficulty: intermediate
shortDescription: "Analiza archiwalnych danych transportowych i obrazów satelitarnych, identyfikatory AIS i ADS-B, walidacja metadanych, korelacja niezależnych źródeł oraz raportowanie niepewności."
updatedAt: "2026-12-21"
---

# OSINT militarny, morski i transportowy - od obserwacji do zweryfikowanego dowodu

## Dlaczego piszę tę notatkę

Na mapie pojawia się statek, który przez kilka godzin nie nadaje pozycji. W mediach społecznościowych ktoś publikuje nagranie pojazdów i twierdzi, że pochodzi z dzisiaj. Na zdjęciu satelitarnym widać zmianę względem poprzedniej sceny. Każda z tych informacji może być wartościowa, ale żadna nie wyjaśnia samodzielnie, co się wydarzyło.

Interesuje mnie proces analityczny pozwalający przekształcić takie sygnały w udokumentowane ustalenia. W pracy z transportem dochodzi ważny problem: obiekt zmienia położenie, identyfikatory mogą być nieaktualne, a źródła mają różne opóźnienia i dokładność. To, co wygląda jak kompletna trasa na mapie, często jest jedynie wizualizacją niepełnego zbioru punktów.

Te same kompetencje przydają się w analizie ryzyka łańcucha dostaw, badaniu incydentów infrastrukturalnych, weryfikacji doniesień medialnych oraz dokumentowaniu zdarzeń historycznych. W tej notatce ćwiczenia dotyczą danych syntetycznych i archiwalnych obserwacji cywilnych. Nie rekonstruuję bieżących ruchów jednostek wojskowych ani nie prognozuję ich położenia.

## Mindset

### Cztery poziomy ustalenia

| Poziom        | Przykład                                                                         |
| ------------- | -------------------------------------------------------------------------------- |
| Obserwacja    | Archiwum zawiera rekord z określonym czasem i identyfikatorem                    |
| Deklaracja    | Nadawca zgłasza określoną nazwę i port docelowy                                  |
| Hipoteza      | Dane mogą dotyczyć tego samego statku co wcześniejsza publikacja                 |
| Potwierdzenie | Niezależne dokumenty i rejestr pozwalają potwierdzić tożsamość w badanym okresie |

Nie utożsamiam czterech poziomów. Jeżeli serwis wyświetla pole destination, potwierdzam istnienie deklaracji celu, a nie faktyczne dotarcie do niego. Jeżeli komunikat opisuje zdarzenie, ustalam, kto go wydał i na jakiej podstawie.

### Analiza militarna a analiza biznesowa

W klasycznej analizie kontrahenta wiele danych zmienia się stosunkowo wolno. W analizie konfliktów dochodzi celowe wprowadzanie w błąd, szybka utrata aktualności danych, selektywna publikacja oraz znacznie większy koszt błędnej interpretacji. Nawet autentyczne zdjęcie może zostać użyte w fałszywym kontekście.

Dlatego traktuję historyczne materiały militarne jako przedmiot weryfikacji informacji, nie źródło bieżącej wiedzy operacyjnej. Zwracam uwagę na rozróżnienie kategorii, typu, wariantu i egzemplarza. Rozpoznanie ogólnej klasy obiektu nie przesądza o jego właścicielu, funkcji ani udziale w zdarzeniu.

### Niezależność źródeł

Pięć artykułów powielających jeden komunikat prasowy nie daje pięciu niezależnych potwierdzeń. Dwie mapy AIS mogą korzystać z tych samych odbiorników. Dwa algorytmy analizujące identyczne zdjęcie dzielą ograniczenia tego materiału.

Dla każdego źródła zapisuję pochodzenie, czas pozyskania, deklarowaną dokładność i zależności od innych źródeł. Niezależność dotyczy procesu powstania danych, a nie liczby domen internetowych.

```mermaid
flowchart TD
    A[Pytanie analityczne] --> B[Archiwalne źródła]
    B --> C[Zachowanie oryginałów]
    C --> D[Normalizacja czasu i identyfikatorów]
    D --> E[Ocena jakości danych]
    E --> F[Hipotezy konkurencyjne]
    F --> G[Raport: ustalenia i luki]
```

## Recon - źródła i materiały wizualne

### Rodziny źródeł

| Źródło                        | Wartość                              | Ograniczenie                                     |
| ----------------------------- | ------------------------------------ | ------------------------------------------------ |
| Komunikaty instytucji         | Oficjalna wersja zdarzenia           | Nie muszą zawierać całej wiedzy instytucji       |
| Archiwalne zdjęcia i filmy    | Dowód wyglądu sceny                  | Selektywny kadr, błędna data                     |
| Rejestry cywilnego transportu | Historia identyfikatorów i podmiotów | Opóźniona aktualizacja                           |
| AIS i ADS-B                   | Zarejestrowana telemetria            | Brak pełnego pokrycia i gwarancji autentyczności |
| Satelity                      | Niezależna obserwacja powierzchni    | Rozdzielczość, chmury, odstępy czasowe           |
| Mapy i archiwa kartograficzne | Kontekst przestrzenny                | Niejednolita aktualność                          |

Katalogi dokumentujące historyczne straty sprzętu, np. Oryx, ilustrują różnicę między liczbą udokumentowanych przypadków a rzeczywistą skalą zjawiska. Wymóg dowodu wizualnego ogranicza zbiór do tego, co zostało opublikowane i rozpoznane; nie eliminuje błędów klasyfikacji lub duplikatów.

### Stare materiały w nowym kontekście

Autentyczność filmu i prawdziwość podpisu to dwa osobne problemy. Materiał z defilady, symulatora lub dawnego wydarzenia może otrzymać nową datę i zupełnie inną narrację. W fact-checkingu sprawdzam najwcześniejszą odnalezioną kopię, nie zakładam jednak, że jest to pierwsza publikacja w historii.

Weryfikacja obejmuje porównanie klatek z archiwalnymi publikacjami, opisów, znaków wodnych i kontekstu wydarzenia. InVID-WeVerify pomaga wydzielać klatki do analizy, a wyszukiwarki obrazów mogą wskazać wcześniejsze wersje. Brak wyniku wyszukiwania nie dowodzi nowości materiału.

Na własnym, niesensytywnym nagraniu mogę wydzielić klatki lokalnie:

```bash
mkdir -p frames
ffmpeg -i demo.mp4 -vf fps=1/10 frames/frame-%04d.png
```

Polecenie zapisuje klatkę co około dziesięć sekund. Przy krótkim zdarzeniu taki interwał może pominąć istotną scenę. Kopie robocze przechowuję oddzielnie od oryginału.

### Metadane, VIRIN i C2PA

EXIF może zawierać czas wykonania zdjęcia, model aparatu i parametry ekspozycji. XMP i IPTC mogą opisywać autora, prawa i historię publikacji. Wszystkie te informacje wymagają oceny pochodzenia. Eksport zdjęcia z serwisu może usunąć metadane.

VIRIN (Visual Information Record Identification Number) jest identyfikatorem materiałów wizualnych stosowanym w amerykańskim systemie dokumentacji. Może zawierać deklarowaną datę, kod służby, identyfikator autora i numer obrazu. Data w identyfikatorze, data wykonania i data publikacji nie muszą być jednakowe.

C2PA opisuje pochodzenie oraz deklarowaną historię modyfikacji pliku za pomocą podpisanego manifestu. Weryfikuję podpis, integralność powiązania z plikiem i zaufanie do wystawcy. Poprawny podpis nie dowodzi prawdziwości opisu zdarzenia, a brak manifestu nie oznacza fałszerstwa.

```bash
exiftool -G1 -a -s demo.jpg
shasum -a 256 demo.jpg
```

Na Linuksie alternatywą drugiego polecenia jest `sha256sum demo.jpg`. Hash dokumentuje integralność konkretnej kopii, ale nie jej autentyczność przed pozyskaniem.

## Analysis - OSINT morski

### Jak działa AIS

Automatic Identification System jest systemem wymiany informacji pomiędzy jednostkami pływającymi i stacjami brzegowymi. Wykorzystuje radio VHF. Informacje pochodzą z urządzeń pokładowych, systemów nawigacyjnych i pól wprowadzanych przez człowieka. Odbiorniki naziemne i satelitarne przekazują część komunikatów agregatorom.

```mermaid
flowchart LR
    A[Transponder i czujniki] --> B[Komunikat AIS]
    B --> C[Odbiorniki]
    C --> D[Agregator]
    D --> E[Archiwum]
    E --> F[Analiza jakości]
```

Na każdym etapie występują ograniczenia. Zasięg zależy od warunków propagacji i anten, częstotliwość nadawania zależy od klasy urządzenia i statusu jednostki, satelity nie odbierają wszystkich wiadomości, a dostawca może filtrować lub opóźniać dane. Dla AIS klasy A raporty pozycji w ruchu często pojawiają się w odstępach rzędu kilku sekund, lecz nie należy stosować tego jako uniwersalnej gwarancji kompletności archiwum.

### Pola dynamiczne i deklarowane

| Pole                | Znaczenie                        | Pułapka                                    |
| ------------------- | -------------------------------- | ------------------------------------------ |
| Latitude, longitude | Raportowana pozycja              | Błąd GNSS lub danych                       |
| SOG                 | Speed over ground, w węzłach     | Nie jest prędkością względem wody          |
| COG                 | Course over ground               | Nie musi pokrywać się z orientacją kadłuba |
| Heading             | Kierunek dziobu                  | Może być niedostępny                       |
| Navigational status | Status nawigacyjny               | Może być nieaktualny                       |
| Draught             | Zanurzenie                       | Pole deklarowane, nie pomiar ładunku       |
| Destination i ETA   | Deklarowany cel i czas przybycia | Mogą pochodzić z poprzedniego rejsu        |

Jeden węzeł odpowiada jednej mili morskiej na godzinę, czyli 1,852 km/h. Nie mieszam jednostek w raporcie. Status „under way” przy niskiej SOG może wynikać z różnych przyczyn i sam nie jest dowodem nieprawidłowości.

### IMO, MMSI, nazwa i bandera

IMO jest trwałym identyfikatorem statku objętego systemem numeracji IMO. W klasycznym formacie zawiera siedem cyfr, z których ostatnia jest cyfrą kontrolną. Zmiana nazwy, właściciela lub bandery nie powoduje sama w sobie zmiany numeru IMO.

MMSI to dziewięciocyfrowy identyfikator stacji morskiej. W typowym MMSI statku pierwsze trzy cyfry stanowią MID, związany z administracją nadającą identyfikator. Inne klasy stacji mają odmienne formaty. MMSI może zmienić się przy zmianie rejestracji, a jego poprawna składnia nie dowodzi własności ani tożsamości.

| Identyfikator | Charakter                                                 |
| ------------- | --------------------------------------------------------- |
| IMO           | Zasadniczo stały dla statku objętego systemem             |
| MMSI          | Związany ze stacją radiową i przydziałem administracyjnym |
| Call sign     | Znak wywoławczy, może się zmieniać                        |
| Nazwa         | Deklarowana nazwa, możliwe powtórzenia i zmiany           |
| Bandera       | Rejestracja, niekoniecznie kraj właściciela               |

Equasis oraz IMO GISIS służą do weryfikacji danych rejestrowych. Historia identyfikatorów powinna być interpretowana na dzień analizowanego zdarzenia, a nie wyłącznie według bieżącej karty jednostki.

### Walidacja numeru IMO

Pierwszych sześć cyfr mnożę kolejno przez 7, 6, 5, 4, 3 i 2. Ostatnia cyfra sumy powinna być zgodna z cyfrą kontrolną. Używam syntetycznego przykładu, który nie jest przypisaniem numeru do realnego statku.

```python
def valid_imo(value: str) -> bool:
    value = value.strip()
    if len(value) != 7 or not value.isascii() or not value.isdigit():
        return False
    total = sum(int(d) * w for d, w in zip(value[:6], range(7, 1, -1)))
    return total % 10 == int(value[-1])

assert valid_imo("1234567")
assert not valid_imo("1234568")
assert not valid_imo("123456")
assert not valid_imo("ABC4567")
```

Dla cyfr 123456 suma wynosi 77. Cyfra kontrolna to 7. Algorytm wykrywa część pomyłek przy przepisywaniu, ale nie sprawdza istnienia numeru w rejestrze. Skopiowany prawidłowy identyfikator nadal przejdzie test.

### NMEA i struktura komunikatów AIS

Komunikaty AIS mogą być przekazywane w zdaniach NMEA, np. AIVDM. Zawierają zakodowany payload oraz sumę kontrolną zdania. Wieloczęściowe komunikaty wymagają poprawnego złożenia przed interpretacją. Wiadomości pozycyjne klasy A (typy 1–3) różnią się od wiadomości statycznych i dotyczących rejsu (typ 5). Brak nazwy w rekordzie pozycji jest więc normalny.

Dekoder odpowiada za interpretację formatu, a nie ustalenie prawdziwości komunikatu. Rozdzielam błąd składni, niedostępność pola i sprzeczność merytoryczną. Brak wartości nie powinien być zamieniany na zero: zero może mieć poprawne znaczenie fizyczne.

### Luki w danych i anomalie

Luka w danych może wynikać z pokrycia odbiorników, awarii, przerwy w eksporcie, filtracji lub braku transmisji. Niespójność pozycji może wynikać z wadliwego pomiaru, błędu dekodowania, pomyłki identyfikatora lub manipulacji sygnałem. Żadna z tych przyczyn nie jest automatycznie potwierdzona.

Nie interpoluję brakujących obserwacji tak, jakby były pomiarami. Jeżeli wizualizuję hipotetyczne połączenie punktów, oznaczam je jako interpolację. W raporcie rozdzielam liczbę rekordów od liczby faktycznie niezależnych obserwacji: wiele stacji może odebrać tę samą wiadomość.

### Historyczny przypadek Yi Peng 3

W listopadzie 2024 r. doszło do uszkodzenia dwóch podmorskich kabli na Bałtyku. W publikacjach dotyczących sprawy pojawiał się masowiec Yi Peng 3. To użyteczny przykład ograniczeń danych historycznych: fragment archiwum AIS omawianego przypadku rozpoczynał się już po raportowanym czasie uszkodzeń. Zawierał informacje o późniejszym zachowaniu jednostki, ale nie dokumentował samego momentu zdarzenia.

Nie można z takiego zbioru samodzielnie wyprowadzić wniosku o przyczynie uszkodzeń, zamiarze załogi ani odpowiedzialności prawnej. Do ustalenia mechanizmu uszkodzenia potrzebne są inne dowody, m.in. oględziny infrastruktury i ustalenia właściwych organów.

To samo podejście stosuję do incydentów ICT: korelacja czasu zdarzenia z aktywnością użytkownika nie jest wystarczającym dowodem, że to użytkownik wywołał incydent.

## Analysis - lotnictwo i kolej

### ADS-B i Mode S

Automatic Dependent Surveillance–Broadcast pozwala statkom powietrznym rozgłaszać dane identyfikacyjne i parametry lotu. „Dependent” oznacza zależność od pokładowego źródła informacji nawigacyjnej. Mode S jest systemem nadzoru wykorzystującym selektywne adresowanie transponderów; ADS-B wykorzystuje m.in. rozszerzone komunikaty Mode S na częstotliwości 1090 MHz.

W archiwach cywilnych można spotkać adres ICAO, callsign, wysokość, prędkość względem ziemi i inne parametry. Ich dostępność zależy od komunikatu oraz źródła danych. Callsign nie jest tym samym co rejestracja samolotu, a rejestracja nie zawsze identyfikuje konkretny lot.

Adres ICAO ma 24 bity i często jest prezentowany jako sześć znaków szesnastkowych. Poprawność formatu to jedynie pierwszy test. Adres może być niepoprawnie skonfigurowany lub zmieniony zgodnie z odpowiednimi procedurami.

### MLAT i jakość danych

Multilateracja (MLAT) wyznacza pozycję na podstawie różnic czasu dotarcia sygnału do zsynchronizowanych odbiorników. Nie jest identyczna z pozycją nadaną przez ADS-B. Geometria odbiorników, synchronizacja i jakość sygnału wpływają na wynik.

| Parametr            | Interpretacja                              |
| ------------------- | ------------------------------------------ |
| NIC                 | Kategoria integralności nawigacyjnej       |
| NACp                | Kategoria dokładności pozycji              |
| Squawk              | Kod transpondera, nie trwały identyfikator |
| Barometric altitude | Wysokość wynikająca z pomiaru ciśnienia    |
| Geometric altitude  | Wysokość wyznaczana geometrycznie          |

Niski wskaźnik jakości może mieć wiele przyczyn. Nie jest automatycznym dowodem zagłuszania. Wysoki wskaźnik jakości nie wyklucza manipulacji. Dane z różnych metod lokalizacji nie powinny być traktowane jako jednakowo dokładne.

### Transport lądowy i numeracja UIC

W europejskim transporcie kolejowym stosuje się dwunastocyfrowe numery pojazdów (EVN), powszechnie określane jako numery UIC. Kod zawiera informacje klasyfikacyjne i cyfrę kontrolną. Szczegółowe znaczenie segmentów zależy od rodzaju pojazdu i właściwego systemu numeracji.

Cyfra kontrolna jest obliczana metodą zbliżoną do algorytmu Luhna: kolejne cyfry jedenastocyfrowego prefiksu mnoży się naprzemiennie przez 2 i 1, sumuje cyfry iloczynów, a następnie dobiera cyfrę do najbliższej wielokrotności dziesięciu.

```python
def valid_evn(value: str) -> bool:
    digits = value.replace(" ", "").replace("-", "")
    if len(digits) != 12 or not digits.isascii() or not digits.isdigit():
        return False
    total = 0
    for i, char in enumerate(digits[:11]):
        product = int(char) * (2 if i % 2 == 0 else 1)
        total += product // 10 + product % 10
    return (-total) % 10 == int(digits[-1])

assert valid_evn("21 81 2471 217 3")
assert not valid_evn("21 81 2471 217 4")
```

Numer pojazdu kolejowego nie jest numerem przesyłki. Nie potwierdza zawartości wagonu ani jego przyszłego przeznaczenia. Podobnie ogólne mapy infrastruktury opisują istniejące elementy sieci, a nie rzeczywiste wykorzystanie przez konkretny transport.

## Analysis - GEOINT, mapy i satelity

### Obraz optyczny kontra radarowy

Sentinel-2 wykorzystuje obrazowanie wielospektralne w świetle odbitym. Wybrane pasma mają rozmiar piksela 10 m, inne 20 lub 60 m. Sentinel-1 wykorzystuje radar z syntetyczną aperturą (SAR), który nie zależy od światła słonecznego i może obserwować powierzchnię przez większość zachmurzenia.

| Właściwość      | Optyka                                              | SAR                                  |
| --------------- | --------------------------------------------------- | ------------------------------------ |
| Źródło sygnału  | Promieniowanie odbite                               | Własny sygnał radarowy               |
| Noc             | Zwykle brak użytecznego obrazu w świetle widzialnym | Możliwa obserwacja                   |
| Chmury          | Mogą zasłaniać teren                                | Zwykle nie blokują obserwacji        |
| Interpretacja   | Barwa i tekstura                                    | Rozpraszanie, geometria, polaryzacja |
| Typowe problemy | Cienie, chmury, mgła                                | Speckle, layover, cień radarowy      |

Rozmiar piksela nie zawsze jest równy rzeczywistej zdolności rozdzielczej sensora. Przy pikselu 10 m obszar piksela na płaskim terenie odpowiada około 100 m². Nie oznacza to możliwości identyfikacji każdego obiektu o tej wielkości. Jasny punkt radarowy może odpowiadać silnemu odbiciu, ale nie musi oznaczać konkretnego rodzaju obiektu.

### Czas, chmury i brak obserwacji

Scena satelitarna jest próbką czasową. Jeżeli obraz z poniedziałku pokazuje stan A, a z piątku stan B, zmiana nastąpiła pomiędzy obserwacjami — pod warunkiem porównywalności scen. Nie znam dokładnej godziny tylko dlatego, że oba pliki mają precyzyjne znaczniki czasu.

Zachmurzenie całej sceny nie odpowiada koniecznie zachmurzeniu obszaru zainteresowania. Scena z małym globalnym zachmurzeniem może być bezużyteczna lokalnie. Brak sceny optycznej nie jest dowodem braku zdarzenia. W analizie historycznej dokumentuję również obserwacje nieudane i powód ich odrzucenia.

### STAC i katalogowanie obrazów

SpatioTemporal Asset Catalog to standard opisu zasobów geoprzestrzennych. Item opisuje konkretny zasób, Collection grupę zasobów, a Asset odsyła do pliku lub usługi. Pola `datetime`, `geometry`, `bbox` i metadane sensora pomagają określić, czy scena odpowiada pytaniu badawczemu.

Przykład lokalnego odczytu metadanych zapisanej wcześniej sceny cywilnej:

```bash
jq '{id, datetime: .properties.datetime, cloud_cover: .properties["eo:cloud_cover"], assets: (.assets | keys)}' scene.json
```

Copernicus Browser, katalogi STAC, Google Earth Pro i Esri Wayback oferują różne sposoby przeglądania materiałów archiwalnych. QGIS pozwala analizować zapisane warstwy offline. Przy mozaikach rozróżniam datę wydania warstwy i datę pozyskania konkretnego kafla. Mozaika może łączyć obrazy z różnych dni.

### Metadane czasu i chronologia

Znacznik czasu bez strefy jest niepełny. EXIF może wskazywać lokalny czas aparatu, serwis datę publikacji, a archiwum czas odbioru. Normalizuję czas do UTC, ale zachowuję oryginalną wartość oraz informację, czy strefa była jawna czy założona. Nie przypisuję arbitralnie strefy do nieznanego znacznika.

Przykład: `2025-01-18T14:30:00+01:00` oznacza `2025-01-18T13:30:00Z`, natomiast identyczna godzina z offsetem `-05:00` oznacza `19:30Z`. Różnica wynosi sześć godzin. W badaniu historycznej fotografii cywilnej niezgodność oświetlenia z deklarowaną porą jest wskazówką do sprawdzenia, nie samodzielnym dowodem sfałszowania czasu.

### GNSS: jamming i spoofing

Jamming polega na zakłócaniu odbioru sygnału nawigacyjnego. Spoofing polega na dostarczaniu fałszywych informacji nawigacyjnych w taki sposób, aby odbiornik mógł wyznaczyć błędną pozycję lub czas. Są to różne mechanizmy, choć oba mogą prowadzić do niewiarygodnej telemetrii.

Zewnętrzne mapy jakości GNSS oraz raporty instytucjonalne są przydatne do retrospektywnej oceny zjawiska w skali regionu. Pokazują jednak zwykle pośrednie wskaźniki i nie pozwalają samodzielnie stwierdzić, kto odpowiada za zakłócenia. Nie przypisuję wszystkich anomalii GPS do celowej działalności.

## Validation - dowody i hipotezy

### Analiza hipotez konkurencyjnych (ACH)

W Analysis of Competing Hypotheses sprawdzam, które obserwacje są sprzeczne z poszczególnymi wyjaśnieniami. Nie ograniczam się do zbierania potwierdzeń pierwszej intuicji. Poniższy przykład dotyczy fikcyjnego cywilnego archiwum transportowego.

| Dowód                                              | H1: błąd eksportu | H2: brak transmisji                       | H3: błąd identyfikacji |
| -------------------------------------------------- | ----------------- | ----------------------------------------- | ---------------------- |
| W archiwum A brak rekordów                         | Zgodne            | Zgodne                                    | Możliwe                |
| Niezależne archiwum B zawiera komunikaty           | Zgodne            | Sprzeczne z całkowitym brakiem transmisji | Do oceny               |
| Rejestr potwierdza identyfikator w badanym okresie | Neutralne         | Neutralne                                 | Osłabia hipotezę       |
| Brak danych o konfiguracji odbiornika A            | Nieznane          | Nieznane                                  | Neutralne              |

Nie liczę mechanicznie plusów i minusów. Jeden silny dowód może mieć większą wartość niż kilka słabych. Zależne obserwacje nie powinny wielokrotnie zwiększać pewności.

### Model rekordu dowodowego

Jedna obserwacja powinna mieć własny identyfikator i ślad pochodzenia. Warto rozdzielić czas zdarzenia od czasu zebrania materiału oraz precyzję od pewności interpretacji.

```yaml
observation_id: OBS-001
source_id: ARCHIVE-A
source_type: historical-civil-transport-record
observed_at: "2025-01-10T12:00:00Z"
collected_at: "2026-12-21T09:00:00Z"
time_precision: minute
claim: "Archiwum zawiera rekord identyfikatora DEMO-01"
confidence: high
limitations:
  - "Nie potwierdzono tożsamości nadawcy poza zbiorem demonstracyjnym"
  - "Brak informacji o kompletności archiwum"
```

W rzeczywistym raporcie dodaję URI źródła, hash oryginalnego pliku i odnośnik do zapisanej kopii. Nie umieszczam danych osobowych autora, jeżeli nie są potrzebne do ustalenia.

### Poziomy pewności i sprzeczności

Wysoka pewność oznacza mocne i adekwatne dowody, nie absolutną nieomylność. Średnia oznacza wiarygodne przesłanki z istotnymi ograniczeniami. Niska oznacza hipotezę wymagającą dalszej weryfikacji. „Nieustalone” jest pełnoprawnym wynikiem. Nie przypisuję procentów bez uzasadnionej metody kalibracji.

W przypadku sprzeczności nie wybieram wersji powtarzanej przez największą liczbę portali. Rozdzielam znaczenie użytych określeń, sprawdzam źródło pierwotne i dokumentuję niewyjaśnioną różnicę. Przykładowo „przybył” może oznaczać wejście do portu, rozpoczęcie postoju lub zakończenie odprawy. Dwa różne dni nie muszą być błędem, jeśli opisują inne zdarzenia.

## Mini-lab - kontrola jakości archiwum cywilnego

### Cel i dane syntetyczne

Ćwiczenie nie wymaga internetu ani zewnętrznych bibliotek. Analizuję fikcyjne rekordy z dwóch archiwów, normalizuję czas, wykrywam duplikaty oraz ustalam, czy w zbiorze istnieje luka. Nie obliczam położenia obiektu ani nie rekonstruuję trasy. Wynik pozwala stwierdzić, czego nie wiem o kompletności zbioru.

```python
from datetime import datetime, timezone

rows = [
    ("A", "DEMO-01", "2025-01-10T10:00:00Z"),
    ("A", "DEMO-01", "2025-01-10T11:00:00+01:00"),
    ("A", "DEMO-01", "2025-01-10T10:10:00Z"),
    ("A", "DEMO-01", "2025-01-10T11:00:00Z"),
    ("B", "DEMO-01", "2025-01-10T10:35:00Z"),
]

def utc(value):
    dt = datetime.fromisoformat(value.replace("Z", "+00:00"))
    if dt.tzinfo is None:
        raise ValueError("Nieznana strefa czasowa")
    return dt.astimezone(timezone.utc)

def source_times(rows, source, object_id):
    return sorted({utc(t) for s, obj, t in rows
                   if s == source and obj == object_id})

def gaps(times, threshold_minutes=30):
    return [(a, b, (b-a).total_seconds()/60)
            for a, b in zip(times, times[1:])
            if (b-a).total_seconds() > threshold_minutes*60]

a = source_times(rows, "A", "DEMO-01")
b = source_times(rows, "B", "DEMO-01")
assert len(a) == 3
assert len(gaps(a)) == 1
assert gaps(a)[0][2] == 50
assert a[1] < b[0] < a[2]
assert utc("2025-01-10T11:00:00+01:00") == a[0]
try:
    utc("2025-01-10T11:00:00")
except ValueError:
    pass
else:
    raise AssertionError("Brak strefy powinien zostać odrzucony")
print("A: 3 unikalne czasy; 1 luka o długości 50 minut")
print("B: zawiera rekord w czasie luki A")
print("Wniosek: luka w A nie potwierdza całkowitego braku transmisji")
```

### Interpretacja wyników

Archiwum A zawiera cztery wiersze, ale tylko trzy unikalne znaczniki po normalizacji. Zdefiniowany próg 30 minut jest arbitralnym parametrem ćwiczenia, nie uniwersalną definicją anomalii. Między 10:10 a 11:00 występuje luka 50 minut. Archiwum B zawiera rekord wewnątrz tego przedziału. Jeśli B rzeczywiście pochodzi z niezależnego pomiaru, osłabia to hipotezę całkowitego braku transmisji. W syntetycznym zbiorze deduplikacja po czasie jest celowym uproszczeniem; produkcyjnie uwzględniam identyfikator wiadomości, typ komunikatu, źródło i payload.

## Fix - raportowanie i zastosowanie w CTI

### Raport, który można zweryfikować

Raport zaczynam od pytania, zakresu czasowego i najważniejszych ustaleń. Następnie przedstawiam źródła, metodę normalizacji, ograniczenia i hipotezy odrzucone. Wniosek nie może wykraczać poza materiał dowodowy. Jeśli badanie nie pozwala ustalić przyczyny zdarzenia, zapisuję to jawnie.

W analizie ryzyka dostawców transportowych weryfikuję przede wszystkim dokumenty przewozowe, deklaracje kontrahenta i historię rejestrową. W przypadku potencjalnych nieprawidłowości sankcyjnych wynik OSINT stanowi przesłankę do dalszej oceny compliance, nie automatyczną decyzję o naruszeniu prawa. Bieżące ustalenia prawne i status sankcji wymagają sprawdzenia oficjalnych źródeł na dzień decyzji.

### OPSEC i minimalizacja danych

Pracuję na publicznych materiałach historycznych i danych demonstracyjnych. Rozdzielam zbieranie materiału od jego publikacji. W kontekście wojskowym szczególnie ważna jest ocena, czy zestawienie pozornie niewinnych danych nie ujawnia bieżących informacji operacyjnych. Nie publikuję wrażliwych lokalizacji ani aktualnych tras jednostek. Szczegółowe zasady prawne dotyczące fotografowania i rozpowszechniania informacji wymagają odrębnej weryfikacji aktualnych przepisów.

## Lessons learned

- Mapa jest wizualizacją zbioru, a nie kompletnym zapisem rzeczywistości.
- Prawidłowa cyfra kontrolna potwierdza format, nie tożsamość.
- Autentyczne zdjęcie może zawierać fałszywy kontekst.
- Radar i optyka mają różne ograniczenia; nie zastępują się bezwarunkowo.
- Brak obserwacji i obserwacja braku to odmienne stwierdzenia.
- Wartość analizy wynika z jakości i niezależności dowodów, a nie liczby narzędzi.

## Mini-checklist

- [ ] Zdefiniowałem pytanie analityczne i zakres historyczny.
- [ ] Określiłem klasę danych i ich wrażliwość.
- [ ] Zapisałem źródła pierwotne.
- [ ] Rozróżniłem czas zdarzenia, publikacji i pozyskania.
- [ ] Zachowałem oryginalne znaczniki czasu.
- [ ] Znormalizowałem znane strefy do UTC.
- [ ] Nie zgaduję nieznanej strefy czasowej.
- [ ] Zabezpieczyłem oryginały oraz SHA-256.
- [ ] Oddzieliłem dane deklarowane od pomiarowych.
- [ ] Zweryfikowałem format identyfikatorów.
- [ ] Nie utożsamiam poprawnego formatu z autentycznością.
- [ ] Uwzględniłem historię zmian identyfikatorów.
- [ ] Sprawdziłem zależności pomiędzy źródłami.
- [ ] Wykonałem deduplikację według uzasadnionych reguł.
- [ ] Udokumentowałem luki w archiwum.
- [ ] Nie przedstawiam interpolacji jako pomiaru.
- [ ] Uwzględniłem jakość i pokrycie sensorów.
- [ ] Sprawdziłem rozdzielczość oraz datę obrazów.
- [ ] Rozróżniłem datę mozaiki od daty pozyskania obrazu.
- [ ] Sprawdziłem alternatywne hipotezy.
- [ ] Zapisałem sprzeczności i ograniczenia.
- [ ] Każdy istotny wniosek ma poziom pewności.
- [ ] Zminimalizowałem dane osobowe i informacje wrażliwe.
- [ ] Raport odróżnia obserwacje, deklaracje i wnioski.
- [ ] Inny analityk może sprawdzić tok ustaleń na zachowanych danych.

**Dobry analityk OSINT nie jest tym, który potrafi narysować najbardziej przekonującą mapę. Jest tym, który potrafi wykazać, które jej elementy są obserwacjami, które interpretacją, a których nadal nie da się potwierdzić.**

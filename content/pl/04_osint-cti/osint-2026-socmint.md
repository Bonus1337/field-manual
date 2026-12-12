---
id: osint-2026-socmint
title: "SOCMINT - analiza mediów społecznościowych, chronologia i wykrywanie skoordynowanych działań"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "socmint",
    "social-media",
    "disinformation",
    "fact-checking",
    "digital-evidence",
    "source-validation",
    "chronolocation",
    "timeline",
    "snowflake",
    "utc",
    "timezone",
    "twitter",
    "facebook",
    "instagram",
    "threads",
    "tiktok",
    "telegram",
    "discord",
    "youtube",
    "reddit",
    "bluesky",
    "mastodon",
    "whopostedwhat",
    "graph-tips",
    "intelligence-x",
    "tweetedat",
    "unfurl",
    "instaloader",
    "osintgram",
    "social-blade",
    "exolyt",
    "tgstat",
    "youtube-data-tools",
    "mw-metadata",
    "arctic-shift",
    "wayback-machine",
    "cdx",
    "singlefile",
    "archivebox",
    "auto-archiver",
    "yt-dlp",
    "gallery-dl",
    "sha256",
    "phash",
    "pdq",
    "jaccard",
    "minhash",
    "coordination",
    "cib",
    "fimi",
    "coortweet",
    "qut-toolkit",
    "network-analysis",
    "gephi",
    "bot-detection",
    "false-positives",
    "changedetection-io",
    "rss-bridge",
    "api",
    "opsec",
    "python",
    "dsa",
    "privacy",
  ]
difficulty: intermediate
shortDescription: "Praktyczna metodyka SOCMINT: wyszukiwanie publicznych treści, rekonstrukcja czasu z identyfikatorów, archiwizacja dowodów, analiza relacji i koordynacji oraz weryfikacja hipotez o automatyzacji i pochodzeniu kampanii."
updatedAt: "2026-12-12"
---

# SOCMINT - analiza mediów społecznościowych, chronologia i wykrywanie skoordynowanych działań

## Dlaczego piszę tę notatkę

Wyobrażam sobie, że dostaję na komunikatorze film przedstawiający rzekome skażenie wody w mieście. Kilkanaście kont udostępnia identyczne ostrzeżenie, a lokalny kanał ma już tysiące wyświetleń. Czy materiał jest prawdziwy? Czy konta działają razem? Czy za wszystkim stoi jeden operator?

To trzy odrębne pytania. Mogę udowodnić, że film pochodzi sprzed kilku lat, a jednocześnie nie wiedzieć, kto zmienił jego opis. Mogę wykryć powtarzalny schemat publikacji, nie mając podstaw do nazwania kont botami.

SOCMINT (Social Media Intelligence) rozumiem jako uporządkowany proces pozyskiwania, zabezpieczania i interpretowania informacji z mediów społecznościowych. Interesuje mnie nie tylko treść pojedynczej publikacji, ale jej kontekst, historia zmian, relacje z innymi publikacjami i sposób rozpowszechniania.

W przeciwieństwie do statycznego dokumentu wpis może zostać edytowany lub usunięty jeszcze podczas analizy. Liczniki się zmieniają, nazwa konta nie jest trwała, a wyszukiwarka pokazuje jedynie fragment rzeczywistości. Dlatego pierwszym krokiem po znalezieniu istotnego materiału jest jego zabezpieczenie.

## Mindset

### SOCMINT a klasyczny OSINT

| Obszar            | Klasyczny OSINT              | SOCMINT                                            |
| ----------------- | ---------------------------- | -------------------------------------------------- |
| Jednostka analizy | Dokument, rejestr, witryna   | Wpis, konto, komentarz, relacja                    |
| Czas życia        | Często lata                  | Niekiedy godziny lub minuty                        |
| Dostęp            | Indeksy i publiczne rejestry | Algorytmy, logowanie, API, ograniczenia regionalne |
| Autorstwo         | Wydawca dokumentu            | Konto niekoniecznie odpowiadające jednej osobie    |
| Czas              | Data podana w dokumencie     | Czas serwera, ID, czas interfejsu                  |
| Skala             | Pojedyncze dokumenty         | Setki lub tysiące interakcji                       |

Nie zakładam, że popularność jest miarą prawdziwości. Nie zakładam również, że wynik wyszukiwania jest pełną listą wszystkich publikacji. Brak wyniku może oznaczać brak indeksacji, ograniczenie dostępu albo usunięcie treści.

### Cztery poziomy wnioskowania

1. **Obserwacja:** kilka kont opublikowało ten sam materiał.
2. **Koordynacja:** istnieją powtarzalne, niezależne przesłanki wspólnego działania.
3. **Automatyzacja:** sposób działania może wskazywać na wykorzystanie programu lub harmonogramu.
4. **Atrybucja:** istnieją dowody pozwalające przypisać operację konkretnemu podmiotowi.

Nie przeskakuję z pierwszego poziomu na czwarty. Koordynacja może być autentyczna: kampania społeczna, komunikat instytucji albo zaplanowana publikacja redakcji. Automatyzacja również nie musi być szkodliwa.

### Przypadek: fałszywy wybuch przy Pentagonie

22 maja 2023 r. w mediach społecznościowych pojawił się obraz rzekomego wybuchu w pobliżu Pentagonu. Informację powielały konta informacyjne, również podszywające się pod rozpoznawalne marki. Służby zdementowały doniesienia. W trakcie obiegu fałszywki odnotowano krótkotrwałe wahanie indeksu S&P 500.

Istotny jest mechanizm: z linków zachowanych w artykułach można odczytać identyfikatory usuniętych wpisów i odtworzyć czas ich utworzenia. Najstarszy odnaleziony wpis nie jest jednak dowodem, że właśnie tam powstał obraz. Analiza przywoływana przez ABC/Cyabra nie potwierdziła koordynacji kont rozpowszechniających fałszywkę. Rywalizacja agregatorów o szybkość publikacji stanowi alternatywne wyjaśnienie.

Inny przykład zastosowania SOCMINT to wsparcie działań w sprawie osoby zaginionej. Informacje z publicznych źródeł mogą uzupełnić zgłoszenie przekazane policji. Nie zastępują jednak pracy służb; w sytuacji zagrożenia życia nie odkładam zgłoszenia na czas samodzielnego śledztwa.

## Recon

### Pytanie badawcze i zakres

Zaczynam od decyzji, którą analiza ma wspierać. Przykładowo: czy komunikat przypisywany urzędowi rzeczywiście pojawił się na jego oficjalnym kanale? Czy ten sam film był publikowany wcześniej? Czy obserwowany wzrost aktywności jest naturalny?

Ustalam zakres czasowy, platformy, język, słowa kluczowe i sposób pozyskania danych. Analizuję publiczne komunikaty, instytucje i materiały kampanii; nie potrzebuję danych prywatnych operatorów kont do ustalenia przebiegu obiegu informacji.

Dostęp dzielę na cztery warstwy: publiczne indeksowane treści, publiczne treści dostępne po zalogowaniu, autoryzowany dostęp badawczy lub API oraz materiały prywatne pozostające poza zakresem. Nie utożsamiam ściany logowania z brakiem treści.

### Wyszukiwanie na platformach

| Platforma           | Przydatne źródła                                        | Ograniczenia                                         |
| ------------------- | ------------------------------------------------------- | ---------------------------------------------------- |
| X                   | Wyszukiwanie zaawansowane, cytaty, publiczne wpisy      | Logowanie, zmienność operatorów, niepełna indeksacja |
| Facebook            | Publiczne strony, przejrzystość strony, Meta Ad Library | Filtry bywają niedokładne, transmisje mogą znikać    |
| Instagram / Threads | Publiczne treści, informacje o koncie, wyszukiwarki     | Nie wszystkie konta są indeksowane                   |
| TikTok              | Publiczne filmy, opisy, metadane                        | Czas ID może poprzedzać publikację                   |
| LinkedIn            | Publiczne wpisy organizacji, identyfikatory publikacji  | Ściana logowania, ograniczenia API                   |
| Telegram            | Publiczne kanały, wiadomości, przekazania               | Edycje bez pełnej historii, luki w numeracji         |
| Discord             | Wyszukiwanie na serwerze, do którego mam dostęp         | Nie jest globalną wyszukiwarką wszystkich serwerów   |
| YouTube             | Kanały, RSS, Data API, miniatury                        | Data widoczna na ekranie może nie być datą UTC       |
| Reddit              | Publiczne wątki, komentarze, archiwa                    | Kopie archiwalne nie muszą być kompletne             |
| Bluesky / Mastodon  | Publiczne API i wyszukiwanie                            | Zakres indeksacji, federacja, różnice instancji      |
| WhatsApp            | Własny lub udostępniony za zgodą eksport rozmowy        | Brak publicznego indeksu prywatnych czatów           |

Przykładowe zapytania do wyszukiwarek dla fikcyjnego komunikatu instytucji:

```text
site:x.com "komunikat testowy" "wodociągi"
site:facebook.com "komunikat testowy"
site:instagram.com/p/ "komunikat testowy"
site:t.me "komunikat testowy"
```

Na X przydatne są operatory `from:`, `since:`, `until:`, `lang:`, `filter:media`, `-filter:replies` oraz `min_faves:`. Filtr popularności pomaga znaleźć wzmacniacze, ale usuwa z próby mało popularne wpisy, wśród których może znajdować się wcześniejsza publikacja. Na Discordzie operatory `in:`, `before:`, `after:` i `has:link` pozwalają zawęzić analizę materiałów z dostępnego kanału.

W Telegramie publiczny podgląd `t.me/s/` może udostępniać znaczniki `<time datetime>` z czasem maszynowym. Numer wiadomości porządkuje wpisy wewnątrz jednego kanału, nie pomiędzy kanałami.

### Narzędzia dobieram do pytania, nie odwrotnie

| Narzędzie                                       | Zastosowanie                                       |
| ----------------------------------------------- | -------------------------------------------------- |
| WhoPostedWhat, Intelligence X Tools, graph.tips | Generatory zapytań i filtrów                       |
| Instaloader, Osintgram                          | Analiza dostępnych materiałów Instagramu           |
| Exolyt, Social Blade, HypeAuditor               | Statystyki i trendy, nie dowód automatyzacji       |
| TGStat, Telegram Tracker, Telepathy Community   | Analiza publicznych kanałów i ich treści           |
| YouTube Data Tools, MW Metadata                 | Metadane filmów, kanałów i publicznych interakcji  |
| Social Searcher, OSINT Combine                  | Wyszukiwanie wieloplatformowe                      |
| Arctic Shift, reveddit                          | Archiwalne dane Reddita, z ograniczeniami pokrycia |
| WhatsAnalyze                                    | Analiza eksportu rozmowy udostępnionego do badania |
| TweetedAt, Unfurl                               | Interpretacja identyfikatorów i adresów URL        |

Dostępność narzędzi szybko się zmienia. CrowdTangle, stare generatory zapytań Facebooka i cache wyszukiwarek to przykłady rozwiązań, na których nie warto budować trwałego procesu bez sprawdzenia aktualnego stanu. Wersja narzędzia, data testu, dostępność API i źródło danych powinny być elementem dokumentacji.

### Historia profilu i publikacji

Nazwa wyświetlana, pseudonim i awatar mogą się zmienić. Stały identyfikator konta pomaga odróżnić zmianę nazwy od utworzenia nowego konta. Dla oficjalnego profilu instytucji zapisuję zarówno jego adres, nazwę, jak i identyfikator, jeśli platforma go udostępnia.

Metryczki kont, takie jak Page Transparency czy About this account, dostarczają dodatkowego kontekstu: daty utworzenia, zmian nazwy i czasem przybliżonego kraju. Lokalizacja wywnioskowana z adresów IP może być myląca. Nie jest dowodem obywatelstwa ani miejsca zamieszkania operatora.

Usunięta publikacja może pozostawić cytat, odpowiedź, adres URL lub kopię w archiwum. Luka numeracji może oznaczać usunięcie albo niedostępność treści, ale nie odtwarza jej zawartości.

Do wyszukiwania kopii oficjalnego komunikatu można wykorzystać Wayback Machine i CDX API. Przykład z domeną demonstracyjną (nie zwróci rzeczywistych materiałów):

```bash
curl -sG 'https://web.archive.org/cdx/search/cdx' \
  --data-urlencode 'url=example.org/komunikat' \
  --data-urlencode 'output=json' \
  --data-urlencode 'fl=timestamp,statuscode,digest'
```

Zapis `200` wskazuje odpowiedź HTTP, ale nie gwarantuje obecności oczekiwanej treści. Kopia może przedstawiać ekran logowania. Najstarsza wiarygodna kopia wyznacza granicę: materiał istniał najpóźniej w chwili jej wykonania.

## Exploit / Analysis

W tym kontekście exploit oznacza wykorzystanie dostępnych informacji do sprawdzenia hipotezy, a nie przełamywanie zabezpieczeń platformy.

### Snowflake - czas zapisany w identyfikatorze

Snowflake to sposób tworzenia identyfikatorów, w których część bitów reprezentuje czas od określonej epoki. Pozostałe bity pozwalają rozróżnić obiekty tworzone w tej samej jednostce czasu. Nie wszystkie platformy stosują identyczny format.

| Platforma                | Przeliczenie numerycznego ID | Jednostka    |
| ------------------------ | ---------------------------- | ------------ |
| X                        | `(id >> 22) + 1288834974657` | ms Unix      |
| Discord                  | `(id >> 22) + 1420070400000` | ms Unix      |
| TikTok                   | `id >> 32`                   | sekundy Unix |
| Instagram                | `(id >> 23) + 1314220021721` | ms Unix      |
| LinkedIn (ID publikacji) | `id >> 22`                   | ms Unix      |

Wzory dotyczą odpowiednich typów identyfikatorów, nie dowolnej liczby znalezionej w adresie. Instagram używa też krótkich kodów, które nie są bezpośrednio dziesiętnymi ID. Starsze identyfikatory i zmiany formatu wymagają osobnej weryfikacji. W TikToku czas utworzenia ID może różnić się od czasu publicznego udostępnienia filmu.

Przykład lokalny w Pythonie, na syntetycznych identyfikatorach:

```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

EPOCH = datetime(1970, 1, 1, tzinfo=timezone.utc)

def decode_id(platform, value):
    n = int(value)
    if n < 0:
        raise ValueError('ID musi być nieujemne')
    formulas = {
        'x': lambda n: (n >> 22) + 1288834974657,
        'discord': lambda n: (n >> 22) + 1420070400000,
        'tiktok': lambda n: (n >> 32) * 1000,
        'instagram': lambda n: (n >> 23) + 1314220021721,
        'linkedin': lambda n: n >> 22,
    }
    return EPOCH + timedelta(milliseconds=formulas[platform](n))

reference = datetime(2026, 12, 12, 18, 30, tzinfo=timezone.utc)
ms = int(reference.timestamp() * 1000)
synthetic_id = str((ms - 1288834974657) << 22)
result = decode_id('x', synthetic_id)
assert result == reference
print(result.isoformat())
print(result.astimezone(ZoneInfo('Europe/Warsaw')).isoformat())
```

Oczekiwany wynik: `18:30 UTC` i `19:30 CET`. To test rachunku, nie potwierdzenie istnienia wpisu. W realnej analizie zestawiam wynik z `created_at`, metadanymi lub wiarygodną kopią.

**Pułapka Excela:** identyfikatory przechowuję jako tekst. Excel zachowuje jedynie 15 cyfr znaczących w polu numerycznym, a ID Snowflake często ma 19 cyfr. Utrata końcówki może zmienić tożsamość obiektu. W pandas jawnie używam `dtype={'post_id': 'string'}`.

### Chronologia i strefy czasowe

Rozdzielam co najmniej cztery czasy:

- czas zdarzenia przedstawionego w materiale,
- czas utworzenia lub publikacji wpisu,
- czas edycji albo ponownego udostępnienia,
- czas pozyskania dowodu.

Godzina ze zrzutu ekranu może być wyświetlana w strefie oglądającego. W listopadzie 19:38 w Londynie odpowiada 20:38 w Warszawie. Jeśli porównam ją bez normalizacji z wpisem wyświetlonym w Warszawie o 20:31, odwrócę kolejność zdarzeń.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

london = datetime(2026, 11, 18, 19, 38,
                  tzinfo=ZoneInfo('Europe/London'))
print(london.astimezone(ZoneInfo('UTC')).isoformat())
print(london.astimezone(ZoneInfo('Europe/Warsaw')).isoformat())
```

W tabeli zachowuję oryginalną wartość, źródło strefy i wartość UTC. Nie zgaduję strefy, jeśli jej nie znam. Przy zmianach czasu lokalna godzina może wystąpić dwukrotnie lub nie wystąpić wcale; wtedy potrzebuję dodatkowego kontekstu.

Repost, cytat, przekazanie i zrzut ekranu to różne typy relacji. ID cytatu opisuje moment jego utworzenia, nie czas oryginału. W przypadku edycji X kolejne wersje mogą otrzymywać odrębne ID; Telegram może pokazywać fakt edycji bez pierwotnego tekstu. Facebook może pozwalać na antydatowanie niektórych publikacji stron. Dlatego oś czasu powinna uwzględniać historię wersji.

### Koordynacja, CIB i FIMI

CIB (Coordinated Inauthentic Behavior) dotyczy skoordynowanego nieautentycznego zachowania, w którym istotny jest sposób działania sieci, nie wyłącznie poglądy publikujących. FIMI (Foreign Information Manipulation and Interference) opisuje manipulację informacyjną i ingerencję o zagranicznym charakterze. Samo wykrycie klastra nie pozwala ustalić zagranicznego pochodzenia.

| Sygnał                            | Interpretacja                        | Alternatywne wyjaśnienie           |
| --------------------------------- | ------------------------------------ | ---------------------------------- |
| Wspólny popularny link            | Słaby                                | Naturalny obieg wiadomości         |
| Publikacje w krótkim oknie        | Wymaga porównania z tłem             | Pilny news lub alert               |
| Powtarzalny tekst i unikalny link | Mocniejszy, szczególnie wielokrotnie | Gotowy szablon kampanii            |
| Zbliżone daty utworzenia kont     | Sygnał wspierający                   | Rejestracja uczestników wydarzenia |
| Powtarzalne parametry kampanii    | Możliwy wspólny proces dystrybucji   | Legalna analityka marketingowa     |
| Wspólna infrastruktura            | Wymaga dodatkowych dowodów           | CDN, współdzielony hosting         |
| Regularne odstępy publikacji      | Możliwe planowanie lub automatyzacja | Harmonogram redakcyjny             |

Analizuję pary kont udostępniające ten sam obiekt w krótkim oknie, np. 60 sekund. Wartość okna nie jest uniwersalnym progiem. Porównuję 10, 30, 60 i 120 sekund oraz ruch organiczny z podobnego okresu. Powtarzalność relacji w kolejnych falach jest bardziej użyteczna niż pojedyncza para.

CooRTweet i QUT Coordination Network Toolkit wspierają badania sieci koordynacji. Gephi pomaga wizualizować graf, ale położenie węzłów na wizualizacji nie stanowi dowodu. Krawędź musi mieć zdefiniowany typ i wagę.

### Normalizacja i podobieństwo treści

SHA-256 identyfikuje identyczne bajtowo pliki, nie wszystkie wizualne kopie. pHash i PDQ pozwalają porównywać podobieństwo obrazów, TMK i vPDQ wspierają analizę wideo. Tekst można porównać przez n-gramy, Jaccard lub MinHash. Progi zależą od danych; krótkie, pospolite frazy generują wiele fałszywych trafień.

Nie usuwam wszystkich parametrów URL bez zastanowienia. `src`, `utm_source` i inne znaczniki mogą ujawnić sposób dystrybucji, natomiast niektóre parametry identyfikują zupełnie inny zasób. Zachowuję pełny URL jako dowód, a osobno tworzę klucz porównawczy.

```python
import re
import unicodedata
from urllib.parse import urlsplit, parse_qsl, urlencode, urlunsplit

def tokens(text):
    text = unicodedata.normalize('NFKC', text).casefold()
    return set(re.findall(r'\w+', text))

def jaccard(a, b):
    x, y = tokens(a), tokens(b)
    return len(x & y) / len(x | y) if x | y else 0.0

def comparison_url(url):
    p = urlsplit(url)
    known_tracking = {'src', 'utm_source', 'utm_medium', 'utm_campaign'}
    kept = [(k, v) for k, v in parse_qsl(p.query, keep_blank_values=True)
            if k not in known_tracking]
    return urlunsplit((p.scheme, p.netloc, p.path, urlencode(kept), p.fragment))

print(jaccard('Komunikat TESTOWY!', 'komunikat testowy'))
print(comparison_url('https://example.org/news?id=5&src=k01'))
```

To uproszczona normalizacja do kontrolowanego zbioru danych, nie uniwersalny kanonikalizator adresów. Wynik podobieństwa nie mierzy prawdziwości informacji.

### Lokalna analiza współdzielenia linków

Poniższy przykład działa wyłącznie na fikcyjnych rekordach. Nie pobiera danych z platform ani nie profiluje osób. Porównuje zdarzenia według czasu, grupuje je po znormalizowanym adresie i liczy pary różnych kont.

```python
from collections import defaultdict, Counter
from itertools import combinations
from datetime import datetime

rows = [
    ('test-a', '2026-12-12T18:00:00+00:00', 'https://example.org/alert?src=a'),
    ('test-b', '2026-12-12T18:00:20+00:00', 'https://example.org/alert?src=b'),
    ('test-c', '2026-12-12T18:00:45+00:00', 'https://example.org/alert?src=c'),
    ('test-d', '2026-12-12T18:08:00+00:00', 'https://example.org/alert?src=d'),
]

groups = defaultdict(list)
for account, timestamp, url in rows:
    groups[comparison_url(url)].append((account, datetime.fromisoformat(timestamp)))

for window in (10, 30, 60, 120):
    edges = Counter()
    for events in groups.values():
        for (a, t1), (b, t2) in combinations(events, 2):
            if a != b and abs((t1 - t2).total_seconds()) <= window:
                edges[tuple(sorted((a, b)))] += 1
    print(window, dict(edges))
```

Kod korzysta z funkcji `comparison_url` z poprzedniego bloku. Dla okna 60 sekund otrzymam trzy krawędzie pomiędzy A, B i C. D nie znajdzie się w tym klastrze, choć udostępnił ten sam link. To ważne: próg czasowy wpływa na obraz sieci. W większych zbiorach zamiast wszystkich kombinacji zastosowałbym sortowanie i przesuwne okno.

### Dlaczego detektor botów nie jest wyrocznią

Wynik klasyfikatora może być zależny od języka, rodzaju konta i danych treningowych. Botometer i inne narzędzia mogą mieć ograniczony lub historyczny dostęp do danych. Badania nad detekcją botów opisują znaczące błędy zarówno w kierunku fałszywych alarmów, jak i przeoczeń.

Konto aktywne przez całą dobę może należeć do redakcji pracującej zmianowo. Konto z domyślnym awatarem może być zwykłym nowym użytkownikiem. Wspólny tekst może pochodzić z przycisku udostępniania. Dlatego opisuję mierzalne zachowanie, a nie przypisuję kontu etykiety na podstawie pojedynczej cechy.

Przykłady kampanii omawianych w analizach branżowych to Doppelganger (klony witryn medialnych), Pravda/Portal Kombat (wspólna infrastruktura publikacyjna), Storm-1516 (powtarzalne wzorce treści i znane wcześniej konta źródłowe) oraz Overload/Matryoshka (serie podobnie zachowujących się kont). Każdy przypadek wymaga osobnego materiału dowodowego; podobieństwo do znanej kampanii nie jest atrybucją.

## Validation

### Zabezpieczanie dowodów

Minimalny pakiet obejmuje URL, kopię strony i pełny zrzut ekranu z kontekstem czasowym. W miarę potrzeb zachowuję pliki multimedialne, dane maszynowe, informacje o pozyskaniu i sumy kontrolne. Takie podejście odpowiada ogólnym zasadom Berkeley Protocol on Digital Open Source Investigations.

SingleFile zapisuje stronę w jednym HTML; ArchiveBox pozwala utrzymywać własne archiwum, a auto-archiver Bellingcat automatyzuje zapis materiałów z kolejki. yt-dlp i gallery-dl mogą zachować dostępne multimedia oraz metadane. Publiczne archiwum jest kopią pomocniczą, nie zastępuje mojego zapisu.

```bash
# W katalogu dowodów zawierającym już zapisane pliki
# macOS: shasum; na Linuksie można użyć sha256sum

date -u +%Y-%m-%dT%H:%M:%SZ > acquired_utc.txt
shasum -a 256 wpis.html zrzut.png acquired_utc.txt > SHA256SUMS
shasum -a 256 -c SHA256SUMS
```

Hash pozwala wykryć zmianę pliku od momentu jego obliczenia. Nie dowodzi, że treść była prawdziwa w chwili zapisu, ani że zrzut nie został zmanipulowany wcześniej. Oryginały trzymam oddzielnie od kopii roboczych. Nie przesyłam poufnych adresów ani materiałów do publicznego archiwum.

### Arkusz analityczny

| Pole                          | Znaczenie                             |
| ----------------------------- | ------------------------------------- |
| platform, post_id, account_id | Identyfikacja obiektu (ID jako tekst) |
| original_url, comparison_url  | Oryginał i klucz grupowania           |
| published_utc, displayed_time | Czas maszynowy i widok interfejsu     |
| event_time, edited_utc        | Czas zdarzenia i edycji, jeśli znany  |
| acquired_utc                  | Czas pozyskania                       |
| relation_type, parent_id      | Typ relacji i obiekt nadrzędny        |
| source, evidence_file, sha256 | Pochodzenie oraz zapis                |
| role, confidence, notes       | Rola w obiegu, pewność i ograniczenia |

Oddzielam fakty od interpretacji. Przykładowy wpis YAML dla fikcyjnego alertu:

```yaml
finding_id: F-001
observation: "Trzy konta opublikowały ten sam link w 45 sekund"
source: synthetic_dataset.csv
window_seconds: 60
confidence: high
interpretation: "Kandydat na klaster współdzielenia linków"
limitations:
  - "Brak próby kontrolnej"
  - "Brak dowodu wspólnego operatora"
  - "Brak dowodu automatyzacji"
```

### Monitoring i ograniczenia dostępu

changedetection.io, RSS-Bridge, Visualping i Distill mogą wspierać monitorowanie zmian publicznych stron oraz komunikatów instytucji. RSS jest dobrym źródłem, kiedy platforma oferuje go bezpośrednio. Zapisuję zmiany treści i datę ich wykrycia, pamiętając, że moment wykrycia nie jest momentem publikacji.

API mają limity, różne opóźnienia indeksacji i zasady dostępu. X API, Meta Content Library oraz TikTok Research API reprezentują odmienne modele dostępu; DSA przewiduje również ścieżki dostępu dla badaczy. Nie zakładam, że uprawnienia instytucjonalne są dostępne każdemu. Aktualne warunki sprawdzam w dokumentacji dostawcy przed uruchomieniem zbierania.

Publiczny charakter informacji nie usuwa obowiązków ochrony danych. Zakres, retencję i dostęp do zebranego materiału dobieram do celu analizy. Nie wykorzystuję zamkniętych rozmów ani danych z wycieków jako substytutu publicznych źródeł.

## Mini-lab - jeden wątek na dwóch platformach

Poniższy przypadek jest fikcyjny. W mieście Odrzanów krąży ostrzeżenie o skażonej wodzie i film przedstawiający zatłoczony szpital. Redakcja chce ustalić kolejność publikacji i sprawdzić, czy materiał rzeczywiście dotyczy miasta.

| Czas UTC          | Obserwacja                                                       |
| ----------------- | ---------------------------------------------------------------- |
| 19:31:07          | Najwcześniejszy odnaleziony wpis mikrobloga, link z `src=a0`     |
| 19:38             | Film na publicznym kanale komunikatora                           |
| 19:39:31          | Kanał publikuje link z `src=tg`                                  |
| 19:40:03–19:40:35 | Seria 12 wpisów z podobnym tekstem i odrębnymi parametrami `src` |
| 19:44:12          | Kopia archiwalna najwcześniejszego odnalezionego wpisu           |
| 19:47             | Odpowiedź zachowująca odniesienie do tego wpisu                  |

Wszystkie czasy dotyczą 18 listopada 2026 r. W Warszawie należy dodać godzinę. Zrzut z Londynu pokazujący 19:38 nie dowodzi, że kanał opublikował materiał przed wpisem o 20:31 czasu polskiego.

W scenariuszu wyszukiwanie obrazem klatki z filmu prowadzi do materiału o sezonie grypowym z 14 marca 2019 r., opublikowanego przez fikcyjny portal z innego miasta. Oznacza to, że obraz nie dokumentuje deklarowanego bieżącego zdarzenia. Nie oznacza automatycznie, że sama informacja o wodzie jest nieprawdziwa: tę weryfikuję niezależnie u wodociągów i właściwych instytucji.

Zbiór zawiera także serię kont założonych tego samego dnia, publikujących zbliżony tekst i link w krótkim przedziale, a następnie kolejną falę aktywności. Wspólne parametry dystrybucji, podobieństwo tekstu i powtarzalność dostarczają przesłanek koordynacji. Nie ustalają jednak, czy konta prowadzi program, jedna osoba, czy kilka osób.

```mermaid
graph LR
 A[Najwcześniejszy znaleziony wpis] --- L[Wspólny link]
 B[Kanał publiczny] --- L
 C[Klaster kont] --- L
 D[Starszy materiał wideo] --- A
 E[Komunikat instytucji] --> F[Weryfikacja twierdzenia]
```

Graf przedstawia wspólne obiekty i relacje analityczne, nie dowód bezpośredniego sterowania kontami. Rola źródła, wzmacniacza i weryfikatora powinna być opisana niezależnie od popularności.

**Zadanie:** odtwórz oś czasu, porównaj okna koordynacji, wskaż co najmniej dwie alternatywne hipotezy i przygotuj krótki raport. W raporcie rozdziel wynik weryfikacji filmu, wynik weryfikacji ostrzeżenia oraz ocenę koordynacji. Nie przypisuj nieznanemu operatorowi tożsamości ani motywu.

## Fix / Defensive perspective

SOCMINT przydaje się także w SOC i komunikacji kryzysowej. Organizacja może monitorować publiczne wzmianki o własnej marce, fałszywe komunikaty i podszywanie się pod oficjalne kanały. Największą wartością jest możliwość szybkiej weryfikacji i przekazania odpowiednim osobom materiału dowodowego.

Przy podejrzanej kampanii najpierw zabezpieczam dowody, następnie kontaktuję się z właścicielem komunikatu niezależnym kanałem, a później zgłaszam naruszenia platformie lub odpowiedniemu zespołowi. Nie powielam niesprawdzonych twierdzeń jako faktów. Jeśli publikuję sprostowanie, wskazuję źródło i zakres zweryfikowanego ustalenia.

Własne profile instytucji powinny mieć kontrolę dostępu, MFA, udokumentowanych administratorów i oficjalne kanały komunikacji wskazane na stronie organizacji. Przy incydencie ważna jest również historia zmian i dostęp do logów administracyjnych. To rozszerzenie defensywne metodyki SOCMINT, nie dowód wynikający z samej obserwacji publicznej.

## Lessons learned

- Najpierw zabezpieczam materiał, potem go analizuję.
- ID i czas maszynowy są lepszą podstawą chronologii niż sam zrzut.
- Najwcześniejszy odnaleziony wpis nie jest równoznaczny z pierwszym istniejącym wpisem.
- Koordynacja nie jest automatyzacją, a automatyzacja nie jest atrybucją.
- Wspólny link może wskazywać kampanię albo naturalny obieg informacji.
- Materiał archiwalny może dowodzić wcześniejszego istnienia filmu, ale nie każdej tezy dotyczącej bieżącego zdarzenia.
- Każde ograniczenie dostępu wpływa na reprezentatywność wniosków.

## Mini-checklist

- [ ] Zdefiniowałem pytanie i decyzję wspieraną przez analizę.
- [ ] Wyznaczyłem zakres platform i okres.
- [ ] Udokumentowałem zapytania wyszukiwawcze.
- [ ] Zapisałem tryb i ograniczenia dostępu.
- [ ] Zachowałem oryginalne adresy URL.
- [ ] Identyfikatory przechowuję jako tekst.
- [ ] Zabezpieczyłem kopie istotnych publikacji.
- [ ] Zapisałem czas pozyskania w UTC.
- [ ] Obliczyłem sumy SHA-256 plików dowodowych.
- [ ] Rozdzieliłem czas zdarzenia i czas publikacji.
- [ ] Zweryfikowałem strefy czasowe.
- [ ] Porównałem czas z ID z innym źródłem.
- [ ] Uwzględniłem edycje i reposty.
- [ ] Odróżniłem najstarszą kopię od pierwotnej publikacji.
- [ ] Sprawdziłem pochodzenie multimediów.
- [ ] Zachowałem parametry oryginalnych linków.
- [ ] Deduplikacja nie usunęła informacji o obiegu.
- [ ] Jawnie określiłem okno koordynacji.
- [ ] Porównałem kilka progów czasowych.
- [ ] Rozważyłem naturalny obieg informacji jako hipotezę.
- [ ] Nie utożsamiam koordynacji z botami.
- [ ] Nie przypisuję kampanii bez dodatkowych dowodów.
- [ ] Każde istotne ustalenie ma źródło i poziom pewności.
- [ ] Ograniczyłem zbieranie i retencję do celu analizy.
- [ ] Raport zawiera luki, alternatywy i dalsze kroki.

## Narzędzia i dokumentacja

- [TweetedAt](https://oduwsdl.github.io/tweetedat/) i [Unfurl](https://github.com/RyanDFIR/unfurl) - interpretacja czasu i URL.
- [WhoPostedWhat](https://www.whopostedwhat.com/) i [Intelligence X Tools](https://intelx.io/tools) - wyszukiwanie.
- [Meta Ad Library](https://www.facebook.com/ads/library/) - publiczne reklamy.
- [YouTube Data Tools](https://ytdt.digitalmethods.net/) i [MW Metadata](https://mattw.io/youtube-metadata/) - analiza wideo.
- [Wayback Machine](https://web.archive.org/) - kopie historyczne.
- [SingleFile](https://github.com/gildas-lormeau/SingleFile), [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) i [auto-archiver](https://github.com/bellingcat/auto-archiver) - zabezpieczanie materiałów.
- [CooRTweet](https://github.com/nicolarighetti/CooRTweet) - badania koordynacji.
- [Gephi](https://gephi.org/) - grafy relacji.
- [changedetection.io](https://github.com/dgtlmoon/changedetection.io) - monitoring zmian.
- Berkeley Protocol on Digital Open Source Investigations (ONZ, HR/PUB/20/2) - metodologia dowodowa.

Dostępność usług, wersje i aktualne zasady korzystania wymagają sprawdzenia przed użyciem. Przykłady kodu służą ilustracji metody na danych demonstracyjnych.

---

**Dobry analityk SOCMINT nie myli szybkości rozchodzenia się informacji z dowodem jej prawdziwości, a podobieństwa zachowań z dowodem wspólnego sprawcy.**

---
id: osint-2026-corporate-antifraud
title: "OSINT firmowy i antyfraud - od weryfikacji kontrahenta do wykrywania oszustw"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "corporate-osint",
    "antifraud",
    "fraud",
    "due-diligence",
    "kyb",
    "kyc",
    "aml",
    "third-party-risk",
    "vendor-risk",
    "ceidg",
    "krs",
    "crbr",
    "regon",
    "nip",
    "vat",
    "vies",
    "bdo",
    "companies-house",
    "opencorporates",
    "handelsregister",
    "bundesanzeiger",
    "infogreffe",
    "registro-imprese",
    "zefix",
    "creditsafe",
    "sanctions-screening",
    "opensanctions",
    "ofac",
    "beneficial-ownership",
    "link-analysis",
    "rejestr-io",
    "aleo",
    "street-view",
    "whois",
    "rdap",
    "dns",
    "certificate-transparency",
    "crt-sh",
    "wayback-machine",
    "urlscan",
    "builtwith",
    "securitytrails",
    "reverse-image-search",
    "tineye",
    "yandex",
    "review-analysis",
    "opineo",
    "ceneo",
    "trustpilot",
    "phishing",
    "bec",
    "invoice-fraud",
    "scamadviser",
    "safe-browsing",
    "cert-polska",
    "knf",
    "digital-evidence",
    "sha256",
    "source-validation",
    "false-positives",
    "incident-response",
  ]
difficulty: beginner
shortDescription: "Weryfikacja przedsiębiorstw w rejestrach krajowych i zagranicznych, screening sankcyjny, analiza powiązań i infrastruktury internetowej oraz praktyczne metody wykrywania oszustw i zabezpieczania dowodów."
updatedAt: "2026-12-10"
---

# OSINT firmowy i antyfraud - od weryfikacji kontrahenta do wykrywania oszustw

## Why I write this note

Wyobrażam sobie sytuację, w której dostaję fakturę od dostawcy. Nazwa firmy się zgadza, NIP jest prawidłowy, strona wygląda profesjonalnie, a wiadomość zawiera stopkę, którą znam z wcześniejszej korespondencji. Zmienił się tylko numer rachunku. Czy mam wystarczająco dużo informacji, żeby zaakceptować przelew?

Właśnie w tym miejscu OSINT przestaje być dla mnie zbieraniem ciekawostek o przedsiębiorstwach, a staje się elementem podejmowania decyzji. Nie chodzi o znalezienie maksymalnej liczby rekordów. Chodzi o sprawdzenie, czy mogę zaufać konkretnej deklaracji i czy ryzyko planowanego działania jest akceptowalne.

Przy analizie kontrahenta oddzielam istnienie podmiotu, jego sytuację gospodarczą, umocowanie osoby reprezentującej firmę, powiązanie domeny z podmiotem oraz autoryzację konkretnej transakcji. Poprawny wynik jednego sprawdzenia nie zastępuje pozostałych.

## Mindset - deklaracja kontra źródło

Strona przedsiębiorstwa informuje mnie o tym, co przedsiębiorstwo chce komunikować. Rejestr urzędowy informuje mnie o tym, co zostało w nim zarejestrowane. Żadne z tych źródeł nie opisuje automatycznie całej rzeczywistości.

| Rodzaj źródła | Przykład | Zastosowanie | Ograniczenie |
|---|---|---|---|
| Pierwotne | KRS, CEIDG, wykaz VAT | Identyfikacja prawna i status | Aktualność i zakres wpisu |
| Wtórne | rejestr.io, Aleo, OpenCorporates | Szybka nawigacja i powiązania | Opóźnienia, błędna agregacja |
| Deklaratywne | Oferta, stopka, strona firmy | Co podmiot twierdzi | Treść może być skopiowana |
| Techniczne | RDAP, DNS, CT, archiwa | Historia infrastruktury | Nie dowodzi własności prawnej |
| Reputacyjne | Opinie, scoring, ostrzeżenia | Wskazówki dotyczące ryzyka | Niepełność i manipulacja |

Źródło pierwotne jest pierwotne w odniesieniu do określonej informacji. KRS może potwierdzić wpis dotyczący reprezentacji, ale nie potwierdzi, że konkretna wiadomość pochodzi od członka zarządu. Certyfikat TLS może potwierdzić zabezpieczenie połączenia z określoną domeną, ale nie uczciwość sklepu.

Mój proces wygląda tak:

```text
Pytanie biznesowe
    -> identyfikacja podmiotu
    -> rejestry i status
    -> screening sankcyjny
    -> powiązania i historia
    -> infrastruktura oraz oferta
    -> weryfikacja transakcji
    -> decyzja / eskalacja / brak rozstrzygnięcia
```

Na początku określam, czy sprawdzam zakup konsumencki, nowego dostawcę, zmianę rachunku, czy podejrzenie podszycia. Od tego zależy głębokość analizy. Nie zbieram danych prywatnych osób, które nie są potrzebne do ustalenia biznesowego.

## Recon - polskie rejestry przedsiębiorstw

### CEIDG

Centralna Ewidencja i Informacja o Działalności Gospodarczej jest punktem wyjścia przy jednoosobowej działalności gospodarczej. Sprawdzam nazwę, identyfikatory, status, datę rozpoczęcia, rodzaje działalności (PKD) i dostępne informacje o zmianach. Zawieszenie działalności nie oznacza usunięcia wpisu. Sam fakt odnalezienia przedsiębiorcy nie wystarcza.

Jeżeli kontrahent deklaruje wieloletnie doświadczenie, a wpis jest świeży, zapisuję rozbieżność. Być może wcześniej prowadził działalność w innej formie albo przejął markę. Nie zamieniam daty rejestracji w automatyczny werdykt o oszustwie.

### KRS i eKRS

Krajowy Rejestr Sądowy wykorzystuję przede wszystkim do weryfikacji spółek i innych podmiotów podlegających wpisowi. Interesuje mnie nie tylko nazwa, ale też skład organów, sposób reprezentacji, siedziba, kapitał oraz historia zmian.

Odpis aktualny przedstawia bieżący stan wpisów. Odpis pełny (zupełny) pozwala odtworzyć także wpisy wykreślone. To istotne, kiedy badam zmianę nazwy, zarządu lub siedziby. Sprawdzam również dokumenty finansowe, jeżeli są dostępne i adekwatne do rodzaju podmiotu.

Sposób reprezentacji ma znaczenie praktyczne: jeżeli do złożenia określonego oświadczenia potrzebne jest współdziałanie dwóch członków zarządu, sam fakt, że nadawca wiadomości jest jednym z nich, nie rozstrzyga kwestii uprawnienia do podpisania umowy. Trzeba uwzględnić także ewentualne pełnomocnictwa.

### CRBR - kto sprawuje kontrolę?

Centralny Rejestr Beneficjentów Rzeczywistych służy analizie osób fizycznych sprawujących kontrolę nad podmiotami objętymi obowiązkiem zgłoszenia. Beneficjent rzeczywisty nie musi być członkiem zarządu. Kontrola może wynikać z udziałów, praw głosu lub innych uprawnień, również pośrednich.

Porównuję dostępne informacje z KRS. Rozbieżność może wynikać z odmiennej funkcji obu rejestrów, aktualizacji danych albo złożonej struktury własności. Jeżeli nie mam dostępu do wymaganych danych, zapisuję ograniczenie, a nie domniemanie ukrywania właściciela.

### Biała lista VAT i weryfikacja rachunku

Wykaz podatników VAT wykorzystuję do sprawdzenia statusu podatnika oraz rachunku wskazanego do rozliczenia. Istotna jest data, na którą wykonuję sprawdzenie. Zapisuję wynik i identyfikator zapytania, jeżeli jest dostępny.

Jeżeli rachunek z faktury nie zgadza się z danymi dostawcy, wstrzymuję operację do wyjaśnienia. Brak rachunku w wykazie może mieć uzasadnienie związane z rodzajem podmiotu, rachunku lub transakcji. Nie jest samodzielnym dowodem oszustwa. Tak samo obecność rachunku nie dowodzi, że nowe polecenie płatności zostało rzeczywiście wydane przez kontrahenta.

### REGON, rejestr zastawów i BDO

REGON pozwala zestawić nazwę, adres, rodzaj działalności i identyfikatory z pozostałymi dokumentami. Rozbieżność PKD może wskazywać na potrzebę dodatkowego wyjaśnienia, ale przedsiębiorstwo może zmieniać zakres działalności.

Rejestr zastawów może być istotny przy ocenie obciążeń majątku i większych kontraktach. Zastaw jest zabezpieczeniem zobowiązania, a nie dowodem niewypłacalności. BDO jest przydatne tam, gdzie działalność związana z produktami lub odpadami powoduje obowiązek wpisu; najpierw ustalam, czy taki obowiązek w ogóle występuje.

| Źródło | Pytanie, na które szukam odpowiedzi |
|---|---|
| CEIDG | Czy przedsiębiorca figuruje w ewidencji i jaki ma status? |
| KRS | Kto reprezentuje podmiot i jak zmieniał się wpis? |
| CRBR | Kto sprawuje kontrolę, w zakresie dostępnych danych? |
| Wykaz VAT | Czy status i rachunek odpowiadają transakcji? |
| REGON | Czy identyfikatory i dane działalności są spójne? |
| Rejestr zastawów | Czy występują istotne zabezpieczenia majątkowe? |
| BDO | Czy podmiot ma wymagany wpis środowiskowy? |

### Identyfikatory zamiast dopasowywania samej nazwy

Nazwa handlowa może różnić się od pełnej nazwy prawnej. Niektóre firmy używają kilku marek, inne mają bardzo podobne nazwy. Zamiast porównywać wyłącznie ciągi znaków, buduję kartę podmiotu z NIP, REGON, KRS (jeśli dotyczy), jurysdykcją oraz źródłem i datą każdej informacji.

**Rozszerzenie praktyczne:** suma kontrolna NIP pozwala wykryć część błędów wprowadzania danych. Nie jest sprawdzeniem istnienia firmy.

```python
def valid_nip(value: str) -> bool:
    nip = value.strip().replace('-', '').replace(' ', '')
    if len(nip) != 10 or not nip.isascii() or not nip.isdigit():
        return False
    weights = (6, 5, 7, 2, 3, 4, 5, 6, 7)
    checksum = sum(int(n) * w for n, w in zip(nip[:9], weights)) % 11
    return checksum != 10 and checksum == int(nip[-1])

assert valid_nip('1234567890') is False
```

Poprawna suma kontrolna oznacza wyłącznie poprawność formalną numeru. Nie mówi, czy został nadany ani czy osoba posługująca się nim jest uprawniona do reprezentacji podmiotu.

## Recon - rejestry zagraniczne

Przy zagranicznym kontrahencie zaczynam od jurysdykcji wynikającej z dokumentów i oficjalnego identyfikatora. Nazwa witryny, język oferty oraz końcówka domeny nie przesądzają o kraju rejestracji.

| Jurysdykcja | Źródło | Co sprawdzam |
|---|---|---|
| UE | [European e-Justice](https://e-justice.europa.eu) / BRIS | Dostęp do informacji z rejestrów krajowych |
| Wielka Brytania | [Companies House](https://find-and-update.company-information.service.gov.uk) | Numer spółki, dyrektorzy, historia wpisów, dokumenty |
| Niemcy | [Handelsregister](https://www.handelsregister.de) | Wpisy rejestrowe, reprezentacja, prokury |
| Niemcy | [Bundesanzeiger](https://www.bundesanzeiger.de) | Dostępne publikacje i sprawozdania; zakres zależny od okresu i obowiązków |
| Francja | [Infogreffe](https://www.infogreffe.fr) | SIREN, dokument Kbis, siedziba i zarząd |
| Włochy | [Registro Imprese](https://www.registroimprese.it) | Dane rejestrowe, REA, organy i udziały w dostępnym zakresie |
| Szwajcaria | [Zefix](https://www.zefix.ch) | Oficjalna nazwa i siedziba |

Wielka Brytania jest dobrym przykładem, dlaczego nie wyciągam wniosków tylko z adresu rejestrowego. Wiele podmiotów korzysta z usług profesjonalnego biura rejestrowego. To nie jest to samo co faktyczna siedziba operacyjna. W przypadku sprawozdań uwzględniam obowiązki danego typu spółki, jej wielkość i okres rozliczeniowy.

### VIES, OpenCorporates i Creditsafe

[VIES](https://ec.europa.eu/taxation_customs/vies/) służy sprawdzeniu ważności numeru VAT dla transakcji wewnątrzunijnych. Wynik negatywny może wymagać ponowienia zapytania lub wyjaśnienia statusu rejestracji. Nie jest oceną zdolności kredytowej ani potwierdzeniem uprawnień osoby kontaktowej.

[OpenCorporates](https://opencorporates.com) pomaga odnaleźć podmioty w wielu jurysdykcjach. Trafienie w agregatorze traktuję jako wskazanie rejestru, do którego powinienem sięgnąć. [Creditsafe](https://www.creditsafe.com) dostarcza komercyjnych raportów i ocen ryzyka kredytowego; scoring jest rezultatem modelu, a nie samodzielnym dowodem nieuczciwości.

## Validation - screening sankcyjny

Weryfikacja sankcyjna odpowiada na pytanie o możliwą zgodność podmiotu lub jego właścicieli z wpisami na właściwych listach. Nie jest to zwykłe wyszukiwanie identycznych nazwisk. Liczy się jurysdykcja, program sankcyjny, tożsamość podmiotu oraz zakres obowiązujących ograniczeń.

| Źródło | Rola |
|---|---|
| [EU Sanctions Map](https://sanctionsmap.eu) | Programy sankcyjne i odnośniki do aktów prawnych |
| [EU FSF](https://webgate.ec.europa.eu/fsd/fsf) | Dane z unijnej listy sankcji finansowych |
| [ONZ](https://search.sanctions.un.org) | Skonsolidowana lista ONZ |
| [OFAC](https://sanctionssearch.ofac.treas.gov) | Listy sankcyjne USA, w tym SDN |
| [UK Sanctions List](https://www.gov.uk/government/publications/the-uk-sanctions-list) | Brytyjskie wpisy sankcyjne |
| [Ministerstwo Finansów](https://www.gov.pl/web/finanse) | Informacje dotyczące sankcji w Polsce; należy sprawdzić także właściwą krajową listę MSWiA |
| [OpenSanctions](https://www.opensanctions.org) | Agregacja list i wyszukiwanie kandydatów |

Nie zakładam, że lista ONZ zastępuje listy krajowe ani że sprawdzenie jednej listy wystarcza. Nie zakładam też, że sam dolarowy charakter rozliczenia rozstrzyga zastosowanie wszystkich sankcji USA. Zakres obowiązków wymaga oceny właściwych przepisów i okoliczności transakcji.

### Exact match i fuzzy match

Dopasowanie rozmyte pomaga odnaleźć nazwy zapisane w innym alfabecie, z inną transliteracją lub literówką. Wiąże się jednak z false positives. Porównuję dostępne identyfikatory podmiotów, jurysdykcję, aliasy i pozostałe dane identyfikacyjne istotne dla rozstrzygnięcia. Brak danych nie jest podstawą do odrzucenia alertu.

| Wynik | Dalsze działanie |
|---|---|
| Brak dopasowania | Zapisuję zakres i datę screeningu, bez gwarancji braku sankcji |
| Potencjalne dopasowanie | Przekazuję do ręcznej weryfikacji |
| Wykluczone dopasowanie | Dokumentuję konkretną sprzeczność |
| Potwierdzony wpis | Eskaluję do odpowiedzialnej funkcji przed realizacją operacji |

Własność i kontrola mogą mieć znaczenie także wtedy, gdy sama spółka nie figuruje na liście. PEP (osoba zajmująca eksponowane stanowisko polityczne) nie jest synonimem osoby objętej sankcjami. To odrębne zagadnienia compliance. Screening OSINT nie zastępuje procedury AML ani formalnej oceny prawnej.

## Recon - mapa powiązań biznesowych

Agregatory takie jak rejestr.io i Aleo przyspieszają analizę publicznych powiązań przedsiębiorstw. Ich wynik sprawdzam w dokumentach rejestrowych. Zależy mi nie tylko na tym, że relacja wystąpiła, ale też kiedy była aktualna.

```mermaid
graph LR
    A[Spółka A] -->|wspólny adres rejestrowy| B[Spółka B]
    A -->|udziałowiec według rejestru| C[Spółka C]
    A -->|deklarowana witryna| D[Domena A]
    B -->|deklarowana witryna| E[Domena B]
```

To fikcyjna mapa. Każda krawędź wymaga źródła, typu relacji i daty. Nie mieszam aktualnego powiązania z historycznym ani relacji kapitałowej ze współdzieleniem infrastruktury.

Wspólny adres kancelarii lub coworkingu jest zwykle słabym łącznikiem. Wspólne organy, daty rejestracji i udokumentowana kontrola mogą wskazywać silniejsze powiązanie biznesowe, ale nie dowodzą przestępstwa. Street View pomaga ocenić deklaracje dotyczące publicznej placówki przedsiębiorstwa. Zapisuję datę panoramy; brak szyldu na starym zdjęciu nie dowodzi braku działalności.

## Recon - ślad techniczny przedsiębiorstwa

Analiza infrastruktury odpowiada na inne pytania niż KRS. Chcę wiedzieć, czy witryna ma historię zgodną z deklaracjami, czy domena pasuje do oficjalnych danych kontrahenta i czy obserwowane związki mają alternatywne wyjaśnienie.

### RDAP i WHOIS

WHOIS oraz RDAP udostępniają informacje rejestracyjne domen. RDAP daje ustrukturyzowany wynik, co ułatwia zapis i porównania. Część pól może być ukryta ze względów prywatności. Nie traktuję tego jako wskaźnika oszustwa.

**Rozszerzenie praktyczne:** przykładowy odczyt danych publicznej domeny demonstracyjnej, bez skanowania infrastruktury.

```bash
curl --fail --silent --show-error --location \
  'https://rdap.org/domain/example.com' > rdap.json
jq '{ldhName, status, events}' rdap.json
```

Zdarzenia rejestracji, aktualizacji oraz wygaśnięcia nie są równoważne. Data rejestracji domeny nie mówi, od kiedy istnieje przedsiębiorstwo. Domena mogła zostać kupiona po rebrandingu, przejęta lub wcześniej należeć do innego podmiotu.

### Certificate Transparency i crt.sh

Logi CT pozwalają sprawdzić publicznie zarejestrowane certyfikaty. Certyfikat potwierdza pewien etap procesu wystawienia dla domeny, a nie ciągłą dostępność witryny ani tożsamość prowadzącego ją przedsiębiorstwa.

```bash
curl --fail --silent --show-error \
  'https://crt.sh/?q=example.com&output=json' > ct.json
jq -r '.[] | [.entry_timestamp, .not_before, .common_name] | @tsv' ct.json
```

`entry_timestamp` i `not_before` oznaczają różne momenty. Wynik może obejmować powtórzenia i certyfikaty dotyczące wielu nazw. Nie utożsamiam wystawcy certyfikatu z operatorem witryny.

### Wayback Machine i trzy osie czasu

Archiwum pozwala porównać wcześniejsze wersje witryny: ofertę, nazwę marki, regulamin czy dane kontaktowe. Najstarsza odnaleziona kopia wskazuje, że określona treść istniała najpóźniej w danym momencie. Nie musi odpowiadać dacie powstania strony.

```bash
curl --fail --silent --show-error --get \
  'https://web.archive.org/cdx/search/cdx' \
  --data-urlencode 'url=example.com/' \
  --data-urlencode 'output=json' \
  --data-urlencode 'filter=statuscode:200' \
  --data-urlencode 'fl=timestamp,original,statuscode' \
  --data-urlencode 'limit=10'
```

Zestawiam daty rejestracji firmy, rejestracji domeny, najwcześniejszego odnalezionego certyfikatu i kopii archiwalnej. Jeżeli historia nie pasuje do deklarowanego stażu, pytam o poprzednie domeny lub zmianę formy działalności. Brak zrzutu nie dowodzi, że witryna nie istniała.

### urlscan.io, BuiltWith i SecurityTrails

| Narzędzie | Co wnosi | Pułapka |
|---|---|---|
| urlscan.io | Żądania przeglądarki, zasoby, przekierowania i zrzut witryny | Publiczna publikacja adresu może ujawnić dane |
| BuiltWith | Technologie, platformy i identyfikatory analityczne | Wspólny dostawca lub skopiowany kod może tworzyć pozorne związki |
| SecurityTrails | Historyczne dane DNS | Wspólny hosting lub CDN nie dowodzi wspólnej własności |

Najpierw korzystam z już istniejących wyników. Nie wysyłam do publicznego skanera linków zawierających tokeny sesyjne, dane klientów, wewnętrzne nazwy hostów czy unikalne adresy z korespondencji. Uruchomienie skanu oznacza, że infrastruktura zewnętrzna może odwiedzić adres. Widoczność wyników zależy od konfiguracji usługi.

### DNS jako kontekst, nie werdykt

```bash
dig example.com A +short
dig example.com AAAA +short
dig example.com MX +short
dig example.com TXT +short
```

To odczyt publicznych rekordów DNS. Rekordy pocztowe pomagają zrozumieć konfigurację domeny, natomiast same nie potwierdzają autentyczności otrzymanej wiadomości. W przypadku incydentu analizuję również oryginalne nagłówki i wyniki uwierzytelnienia wiadomości. Wspólny adres IP może wynikać z hostingu współdzielonego, a zmiana IP z normalnej migracji.

## Exploit - gdzie zawodzi zaufanie do oferty

### Skopiowane treści i fotografie

Oszustwo może wykorzystywać prawdziwe dane rejestrowe skopiowane z istniejącego przedsiębiorstwa. Dlatego sprawdzam, czy treść oferty i strona faktycznie są powiązane z podmiotem, którego dane widzę.

Wyszukuję charakterystyczne zdanie z publicznej oferty w cudzysłowie. Jeśli znajduję podobną treść, porównuję daty, kontekst i możliwość legalnej dystrybucji materiałów marketingowych. Zdjęcia produktów i publiczne grafiki firmowe sprawdzam w TinEye lub innym silniku odwrotnego wyszukiwania obrazów. Yandex Images może zwrócić odmienny zestaw wyników. Nie potrzebuję identyfikacji biometrycznej osób, żeby ocenić, czy grafika została wykorzystana w wielu ofertach.

Zdjęcie stockowe może być używane zgodnie z licencją. Dopiero zestawienie go z deklaracją, że przedstawia własny zakład produkcyjny albo konkretny produkt, daje pytanie do weryfikacji. Data indeksacji obrazu nie musi być datą jego wykonania.

### Opinie i ceny

Opineo, Trustpilot i Ceneo są pomocne przy porównaniu ocen oraz cen. Zwracam uwagę na rozkład publikacji, powtarzalność fraz, udział opinii bez treści i reakcje firmy na reklamacje. Nagły przyrost ocen może wynikać z kampanii marketingowej, dlatego nie traktuję go samodzielnie jako dowodu kupowania recenzji.

Porównując ceny, upewniam się, że chodzi o ten sam model produktu, jego stan, dostępność, koszt wysyłki i warunki zwrotu. Bardzo niska cena może być sygnałem ryzyka, ale może też wynikać z promocji lub wyprzedaży.

## Exploit - cztery schematy oszustw

| Schemat | Co powinno zwrócić uwagę | Reakcja |
|---|---|---|
| Fałszywy sklep | Niezwykła cena, niespójne dane, podejrzana płatność | Niezależna weryfikacja sprzedawcy i warunków |
| Podszycie pod dostawcę | Podobna domena, skopiowana stopka, presja | Kontakt znanym kanałem, analiza wiadomości |
| Zmiana rachunku | Nowe dane płatności w fakturze lub e-mailu | Wstrzymanie i potwierdzenie zmiany |
| Fikcyjna inwestycja | Gwarantowany zysk, pilność, kontakt przez komunikator | Sprawdzenie uprawnień i ostrzeżeń regulatora |

### Business Email Compromise (BEC)

W BEC nadawca wykorzystuje zaufanie do istniejącej relacji biznesowej, często w kontekście faktur, płatności i zmian danych bankowych. Może używać podobnej domeny albo przejętego prawdziwego konta. Dlatego poprawne SPF, DKIM lub DMARC nie wykluczają oszustwa dokonanego z przejętej skrzynki.

Najważniejszą kontrolą jest niezależna weryfikacja zmiany danych płatniczych. Nie dzwonię na numer podany w wiadomości, która informuje o zmianie. Korzystam z wcześniej potwierdzonego kontaktu lub danych z umowy. Zapisuję osobę potwierdzającą, czas i zakres potwierdzenia. W przypadku płatności o podwyższonym ryzyku stosuję dodatkową akceptację zgodnie z procedurą organizacji.

### Ostrzeżenia i scoring

Lista ostrzeżeń publicznych KNF pomaga wykryć problemy związane z działalnością na rynku finansowym. Nie zastępuje sprawdzenia właściwych zezwoleń i rejestrów. Brak ostrzeżenia nie oznacza autoryzacji inwestycji.

Google Safe Browsing oraz Scamadviser dostarczają dodatkowych wskazówek. Nowa witryna phishingowa może nie figurować jeszcze w bazach. Uczciwa nowa firma może mieć niski scoring z powodu krótkiej historii domeny. Nie traktuję żadnego z tych narzędzi jako certyfikatu bezpieczeństwa.

## Validation - ocena hipotez i dowodów

**Rozszerzenie praktyczne:** stosuję prostą macierz obserwacji, alternatywnych wyjaśnień i dalszych działań. W ten sposób oddzielam stopień pewności od wpływu na decyzję biznesową.

| Obserwacja | Alternatywna hipoteza | Kolejny krok |
|---|---|---|
| Domena zarejestrowana niedawno | Rebranding | Potwierdzić ją oficjalnym kanałem firmy |
| Dane KRS są zgodne | Podszycie pod realny podmiot | Sprawdzić reprezentację i kanał kontaktu |
| Wspólny adres wielu spółek | Biuro rejestrowe | Zbadać dokumenty relacji gospodarczych |
| Nowy rachunek | Zwykła zmiana banku | Potwierdzić niezależnie i sprawdzić wykaz VAT |
| Wiele podobnych opinii | Kampania pozyskiwania recenzji | Porównać okresy i inne źródła |
| Alert sankcyjny po nazwie | Inny podmiot o podobnej nazwie | Porównać identyfikatory i eskalować |

Nie sumuję arbitralnie punktów za czerwone flagi. Dwa źródła kopiujące ten sam rekord nie stanowią dwóch niezależnych potwierdzeń. Jeden bezpośrednio potwierdzony problem z autoryzacją płatności może być ważniejszy od dziesięciu słabych sygnałów reputacyjnych.

## Mini-lab - czy zaakceptować zmianę rachunku?

Poniższy przypadek jest fikcyjny. Nie zawiera danych rzeczywistego kontrahenta ani działających adresów podejrzanych witryn.

Firma Alfa-Test współpracuje z dostawcą od kilku lat. Otrzymuje fakturę na 48 250 zł i wiadomość z informacją o nowym rachunku. Nadawca prosi o zapłatę przed końcem dnia. Na fakturze widnieje nazwa znanego dostawcy, ale domena kontaktowa różni się od tej zapisanej w umowie.

Dane ćwiczeniowe:

| Źródło | Wynik symulowany |
|---|---|
| Rejestr | Podmiot istnieje i jest aktywny |
| Umowa | Kontakt w domenie `dostawca.example` |
| E-mail | Nadawca w domenie `dostawca-nowy.example` |
| RDAP | Nowa domena powstała 6 dni temu |
| Archiwum | Brak kopii nowej witryny |
| Wykaz VAT | Nowy rachunek wymaga wyjaśnienia |
| Potwierdzenie telefoniczne | Dostawca nie potwierdza zmiany |

Najpierw formułuję hipotezy: autoryzowana zmiana, błąd administracyjny albo podszycie. Następnie zabezpieczam wiadomość, porównuję dokumenty i kontaktuję się z dostawcą przez wcześniej zweryfikowany kanał. W tej symulacji brak potwierdzenia zmiany oznacza, że płatności nie należy realizować. Nie muszę ustalać tożsamości sprawcy, aby zapobiec stracie.

Przykładowy zapis ustalenia:

```yaml
case_id: LAB-FRAUD-001
fictional: true
question: "Czy zmiana rachunku została autoryzowana?"
status: hold_payment
observations:
  - id: E01
    source: "oryginalna wiadomość"
    finding: "domena nadawcy różni się od domeny z umowy"
    confidence: high
  - id: E02
    source: "kontakt z dostawcą znanym kanałem"
    finding: "brak potwierdzenia zmiany rachunku"
    confidence: high
conclusion: "Nie potwierdzono autoryzacji zmiany. Eskalować podejrzenie BEC."
next_action: "Zabezpieczyć dowody i przekazać do zespołu IR"
```

Ćwiczenie mogę rozszerzyć o scenariusz, w którym dostawca potwierdza legalną zmianę domeny. Wtedy muszę zaktualizować hipotezę i nadal zweryfikować sam rachunek. To test odporności na confirmation bias: nie próbuję udowodnić oszustwa za wszelką cenę.

## Fix - zabezpieczenie materiału i zgłaszanie

W przypadku podejrzenia oszustwa najpierw ograniczam możliwość poniesienia kolejnych strat. Jeżeli przelew już wykonano, nie czekam na zakończenie OSINT: kontaktuję się z bankiem i uruchamiam właściwą procedurę incydentową. Możliwość zatrzymania lub odzyskania środków nie jest gwarantowana.

Zachowuję oryginalny e-mail wraz z nagłówkami (np. EML), fakturę, dane transakcji, adresy URL, znaczniki czasu, zrzuty i odpowiedzi rejestrów. Materiały przechowuję w kontrolowanym miejscu z ograniczeniem dostępu. Zrzut wiadomości nie zastępuje jej oryginału.

**Rozszerzenie praktyczne:** integralność lokalnie zabezpieczonych plików mogę sprawdzać za pomocą SHA-256.

```bash
# macOS: uruchomić w katalogu z kopiami dowodowymi
shasum -a 256 podejrzana-wiadomosc.eml faktura.pdf > SHA256SUMS.txt
shasum -a 256 -c SHA256SUMS.txt
```

Hash pozwala wykryć późniejszą zmianę pliku względem zapisanego skrótu. Sam nie dowodzi prawdziwości zawartości ani czasu pozyskania. Zapisuję osobno źródło, czas UTC i osobę odpowiedzialną za zabezpieczenie.

### Gdzie zgłaszać?

| Kanał | Zastosowanie |
|---|---|
| [CERT Polska](https://incydent.cert.pl) | Phishing, podejrzane wiadomości i incydenty cyberbezpieczeństwa |
| Bank i Policja | Podejrzenie przestępstwa, nieautoryzowana lub oszukańcza płatność |
| [KNF](https://www.knf.gov.pl) | Podejrzenie nieuprawnionej działalności na rynku finansowym |
| [UOKiK](https://uokik.gov.pl) | Praktyki mogące naruszać zbiorowe interesy konsumentów |
| [Dyżurnet.pl](https://dyzurnet.pl) | Nielegalne treści internetowe zgodnie z zakresem działania zespołu; zwykły phishing kieruję do CERT Polska |
| [FTC](https://reportfraud.ftc.gov) | Zgłoszenia oszustw konsumenckich związanych z USA |
| Brytyjski portal zgłaszania oszustw | Sprawy dotyczące Wielkiej Brytanii; aktualny kanał sprawdzam na oficjalnych stronach policji |
| [IC3](https://www.ic3.gov) | Przestępstwa internetowe, szczególnie z powiązaniem z USA |

Zgłoszenie do zagranicznego portalu nie zastępuje zawiadomienia właściwych organów w Polsce. Nie publikuję pełnej faktury, numerów rachunków ani danych osobowych w publicznych postach. W zgłoszeniu odróżniam fakt od podejrzenia i dołączam materiał zgodny z zakresem kanału.

## Fix - raport dla osoby podejmującej decyzję

Raport powinien zawierać cel, zakres, jednoznaczny identyfikator podmiotu, źródła i daty, obserwacje, sprzeczności, ograniczenia oraz rekomendowane działania. Jeżeli badam dostawcę ICT, wyniki OSINT są jednym z elementów oceny ryzyka, a nie kompletnym audytem bezpieczeństwa lub zgodności regulacyjnej.

| Pole | Przykład fikcyjny |
|---|---|
| Cel | Zweryfikować autoryzację nowych danych płatniczych |
| Ustalenie | Zmiana nie została potwierdzona przez kontrahenta |
| Dowody | E01, E02, oryginał faktury |
| Ograniczenie | Brak dostępu do logów skrzynki dostawcy |
| Ryzyko | Możliwa utrata środków wskutek BEC |
| Rekomendacja | Wstrzymać płatność, eskalować do IR i finansów |

Nie kończę raportu zdaniem „firma jest bezpieczna”. Wolę napisać, że w określonym zakresie i na konkretną datę nie stwierdzono danej rozbieżności albo że wymagane sprawdzenia zostały wykonane. To precyzyjniejszy opis rzeczywistego stanu wiedzy.

## Lessons learned

- Prawdziwe dane rejestrowe można wykorzystać w fałszywej ofercie.
- Status podatkowy nie jest oceną uczciwości ani autoryzacji transakcji.
- Dopasowanie sankcyjne wymaga rozstrzygnięcia tożsamości i zakresu ograniczeń.
- Wspólny adres, IP lub dostawca technologii nie dowodzi wspólnego właściciela.
- Historia domeny jest historią domeny, nie całego przedsiębiorstwa.
- Brak wpisu w bazie ostrzeżeń nie oznacza braku zagrożenia.
- Najskuteczniejszą reakcją na niepotwierdzoną zmianę rachunku może być zwykłe wstrzymanie płatności i kontakt z dostawcą znanym kanałem.

## Mini-checklist

- [ ] Określiłem decyzję, której ma służyć analiza.
- [ ] Ustaliłem pełną nazwę prawną i jurysdykcję.
- [ ] Zweryfikowałem identyfikatory podmiotu.
- [ ] Sprawdziłem status CEIDG lub KRS albo właściwego rejestru.
- [ ] Sprawdziłem zasady reprezentacji.
- [ ] Porównałem aktualne dane z historią wpisów.
- [ ] Sprawdziłem dostępne dane beneficjentów rzeczywistych, jeśli dotyczy.
- [ ] Zweryfikowałem VAT i rachunek, jeśli dotyczy.
- [ ] Sprawdziłem VIES dla właściwej transakcji unijnej.
- [ ] Zweryfikowałem dodatkowe rejestry adekwatne do działalności.
- [ ] Określiłem właściwy zakres screeningu sankcyjnego.
- [ ] Udokumentowałem rozstrzygnięcie potencjalnych dopasowań.
- [ ] Zweryfikowałem istotne powiązania w źródłach pierwotnych.
- [ ] Zapisałem daty analizowanych danych i panoram.
- [ ] Sprawdziłem publiczną historię domeny w RDAP lub WHOIS.
- [ ] Porównałem certyfikaty i kopie archiwalne.
- [ ] Nie potraktowałem wspólnej infrastruktury jako dowodu własności.
- [ ] Sprawdziłem spójność publicznej oferty, cen i grafik.
- [ ] Oceniłem wzorzec opinii, a nie tylko średnią ocenę.
- [ ] Sprawdziłem adekwatne ostrzeżenia regulatorów i bazy zagrożeń.
- [ ] Potwierdziłem zmianę rachunku niezależnym kanałem, jeśli wystąpiła.
- [ ] Zabezpieczyłem oryginalny materiał i jego integralność.
- [ ] Oddzieliłem obserwacje od hipotez i wniosków.
- [ ] Zapisałem ograniczenia, alternatywne wyjaśnienia i poziom pewności.
- [ ] Określiłem decyzję, właściciela dalszych działań i potrzebę eskalacji.

## Dokumentacja i narzędzia

Punkty wejścia do rejestrów oraz narzędzi, których użyteczność zależy od celu analizy. Dostępność, zakres danych i warunki korzystania mogą się zmieniać.

| Obszar | Linki |
|---|---|
| Polska | [CEIDG](https://aplikacja.ceidg.gov.pl/CEIDG/CEIDG.Public.UI/Search.aspx), [PRS](https://prs.ms.gov.pl), [CRBR](https://crbr.podatki.gov.pl), [VAT](https://www.podatki.gov.pl/wykaz-podatnikow-vat-wyszukiwarka/), [REGON](https://wyszukiwarkaregon.stat.gov.pl), [BDO](https://bdo.mos.gov.pl), [Rejestr zastawów](https://www.gov.pl/web/sprawiedliwosc/rejestr-zastawow) |
| Powiązania | [rejestr.io](https://rejestr.io), [Aleo](https://aleo.com), [Google Maps](https://www.google.com/maps) |
| Infrastruktura | [RDAP](https://rdap.org), [who.is](https://who.is), [crt.sh](https://crt.sh), [Wayback Machine](https://web.archive.org), [urlscan.io](https://urlscan.io), [BuiltWith](https://builtwith.com), [SecurityTrails](https://securitytrails.com) |
| Obrazy i reputacja | [TinEye](https://tineye.com), [Yandex Images](https://yandex.com/images), [Opineo](https://www.opineo.pl), [Ceneo](https://www.ceneo.pl), [Trustpilot](https://pl.trustpilot.com), [Scamadviser](https://www.scamadviser.com), [Google Safe Browsing](https://transparencyreport.google.com/safe-browsing/search) |

## Model mentalny

Nie szukam jednej strony, która powie mi, czy kontrahent jest uczciwy. Szukam zestawu niezależnych źródeł odpowiadających na konkretne pytania i sprawdzam, czy uzyskane odpowiedzi są wystarczające do podjęcia decyzji. Jeżeli nie są, wstrzymuję działanie albo przekazuję sprawę do właściwej osoby.

**Dobry analityk antyfraudowy nie musi wiedzieć wszystkiego o oszuście. Musi wiedzieć wystarczająco dużo, żeby nie pomylić wiarygodnej historii z autoryzowaną transakcją.**

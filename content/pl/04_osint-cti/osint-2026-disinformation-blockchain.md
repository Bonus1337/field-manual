---
id: osint-2026-disinformation-blockchain
title: "Analiza dezinformacji i kryptowalut - od fałszywej reklamy do śladu w blockchainie"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "disinformation",
    "misinformation",
    "malinformation",
    "fact-checking",
    "social-engineering",
    "fraud",
    "antifraud",
    "deepfake",
    "false-authority",
    "social-proof",
    "fomo",
    "verification",
    "digital-evidence",
    "chain-of-custody",
    "sha256",
    "exif",
    "c2pa",
    "synthid",
    "google-lens",
    "tineye",
    "yandex",
    "invid-weverify",
    "forensically",
    "meta-ad-library",
    "google-ads-transparency",
    "wayback-machine",
    "archive-today",
    "rdap",
    "whois",
    "crt-sh",
    "urlscan",
    "passive-dns",
    "criminal-ip",
    "blockchain",
    "bitcoin",
    "ethereum",
    "tron",
    "bnb-chain",
    "solana",
    "usdt",
    "erc20",
    "utxo",
    "gas",
    "transaction-hash",
    "mempool-space",
    "etherscan",
    "tronscan",
    "bscscan",
    "solscan",
    "blockchair",
    "arkham",
    "walletexplorer",
    "chainabuse",
    "address-labeling",
    "attribution",
    "wallet-clustering",
    "coinjoin",
    "monero",
    "kyc",
    "python",
    "incident-response",
    "cert-polska",
    "confidence-level",
  ]
difficulty: intermediate
shortDescription: "Metodyka analizy kampanii dezinformacyjnych i oszustw inwestycyjnych: weryfikacja reklam, multimediów i domen, podstawy blockchaina, dokumentowanie transakcji oraz ocena siły dowodów i granic atrybucji."
updatedAt: "2026-12-14"
---

# Analiza dezinformacji i kryptowalut - od fałszywej reklamy do śladu w blockchainie

## Dlaczego piszę tę notatkę

Wyobrażam sobie reklamę, w której znana osoba poleca platformę inwestycyjną. Kliknięcie prowadzi do artykułu przypominającego popularny portal informacyjny. W komentarzach ludzie chwalą się wypłatami, a konsultant zapewnia, że wystarczy niewielka wpłata, żeby zacząć zarabiać.

Każdy z tych elementów mogę analizować osobno. Mogę zweryfikować wypowiedź, sprawdzić domenę, zabezpieczyć reklamę i zbadać publiczny zapis transakcji. Najważniejsza jest jednak relacja między tymi elementami: czy mam dowody, że dotyczą tej samej kampanii?

W analizie oszustw inwestycyjnych spotykają się socjotechnika, SOCMINT, wizualny OSINT, analiza infrastruktury i blockchain intelligence. Nie wystarczy znać eksplorator transakcji. Muszę jeszcze wiedzieć, dlaczego interesuje mnie dany adres i co łączy go z badaną ofertą.

## Mindset

### Dezinformacja, misinformacja i malinformacja

Nie każda fałszywa wiadomość jest celowym kłamstwem. Klasyfikacja zależy zarówno od prawdziwości materiału, jak i od intencji związanej z jego wykorzystaniem.

| Kategoria         | Treść     | Intencja                                | Przykład                                                                 |
| ----------------- | --------- | --------------------------------------- | ------------------------------------------------------------------------ |
| Dezinformacja     | Fałszywa  | Celowe wprowadzenie w błąd              | Podrobiony komunikat o rzekomej inwestycji państwowej                    |
| Misinformacja     | Fałszywa  | Brak ustalonego zamiaru oszukania       | Udostępnienie błędnego wykresu w przekonaniu, że jest prawdziwy          |
| Malinformacja     | Prawdziwa | Wykorzystanie w celu wyrządzenia szkody | Publikacja autentycznej prywatnej korespondencji w szkodliwym kontekście |
| Zwykła informacja | Prawdziwa | Brak szkodliwej intencji                | Rzetelny komunikat instytucji                                            |

Fałszywy autorytet nie jest osobną kategorią prawdziwości. To mechanizm zwiększający wiarygodność przekazu: marka portalu, wizerunek eksperta, logo instytucji czy przejęte konto.

Intencji nie odczytam bezpośrednio ze zrzutu ekranu. Mogę potwierdzić fałszywość twierdzenia, ale nie zawsze mogę ustalić, czy osoba udostępniająca treść wiedziała, że jest nieprawdziwa. Przy nieustalonej intencji pozostawiam kategorię otwartą.

### Mechanizm fałszywego autorytetu

Oszustwo często nie wymaga zbudowania nowej reputacji. Wykorzystuje reputację, która już istnieje. Znane nazwisko obniża czujność, klon portalu nadaje przekazowi pozór niezależnego potwierdzenia, a komentarze tworzą wrażenie społecznej akceptacji.

```mermaid
flowchart LR
    A[Zaufana osoba lub instytucja] --> B[Podszycie lub manipulacja]
    B --> C[Pozorna wiarygodność]
    C --> D[Decyzja o wpłacie]
```

| Sygnał                           | Co weryfikuję                                             |
| -------------------------------- | --------------------------------------------------------- |
| Pilność i ograniczona dostępność | Czy ograniczenie ma rzeczywiste uzasadnienie              |
| Cytat eksperta                   | Czy istnieje oryginalny wywiad i czy zgadza się kontekst  |
| Znany portal                     | Czy adres należy do rzeczywistego wydawcy                 |
| Entuzjastyczne komentarze        | Czy istnieją niezależne, wiarygodne potwierdzenia         |
| Zrzuty zysków                    | Czy pokazują rzeczywiste dane, a nie tylko interfejs      |
| Gwarancja wysokiego zysku        | Czy oferta ma możliwy do zweryfikowania podmiot i warunki |

Prawdziwy certyfikat TLS nie potwierdza uczciwości firmy. Prawdziwe zdjęcie celebryty nie oznacza jego zgody na reklamę. Nawet rzeczywista niewielka wypłata nie potwierdza wypłacalności całej platformy.

### Twierdzenie zamiast oskarżenia

Zamiast zapisać „to na pewno oszust”, formułuję obserwację, którą inny analityk może sprawdzić: reklama o określonym identyfikatorze kierowała w danym dniu do domeny wskazanej w materiale; domena przedstawiała się jako określona marka; strona zawierała instrukcję płatności.

Rozdzielam cztery warstwy: dane źródłowe, obserwację, interpretację i wniosek. Zapis transakcji jest danymi. Stwierdzenie, że konkretny adres otrzymał określoną kwotę, jest obserwacją. Hipoteza, że adres pełni funkcję zbiorczą, jest interpretacją. Przypisanie go operatorowi wymaga dodatkowego dowodu.

| Pewność          | Znaczenie                                                             |
| ---------------- | --------------------------------------------------------------------- |
| Potwierdzone     | Dowód pierwotny lub niezależne źródła wspierają konkretne twierdzenie |
| Prawdopodobne    | Kilka spójnych przesłanek, ale brakuje rozstrzygającego potwierdzenia |
| Możliwe          | Pojedyncza przesłanka albo heurystyka                                 |
| Niezweryfikowane | Informacja zebrana, której jeszcze nie sprawdzono                     |

Pewność nadaję pojedynczym twierdzeniom, nie całej sprawie. Potwierdzony transfer nie podnosi automatycznie pewności ustalenia tożsamości.

### Metoda 5W

- **Who:** kto opublikował materiał i czy konto jest autentyczne?
- **When:** kiedy opublikowano materiał i kiedy nastąpiło opisywane zdarzenie?
- **Where:** na jakiej platformie i domenie występuje przekaz?
- **Why:** jaki może być cel publikacji i na czym opieram tę hipotezę?
- **What:** jakie twierdzenie badam i jakimi dowodami mogę je zweryfikować?

## Recon

### Zabezpieczanie reklamy i publikacji

Zaczynam od utrwalenia publicznie dostępnej treści. Reklama może zostać wyłączona, strona zmieniona, a konto usunięte. Sam link nie wystarcza do odtworzenia zawartości.

Zapisuję pełny URL, identyfikator reklamy, datę i godzinę pozyskania w UTC, nazwę reklamodawcy, widoczną kreację oraz dostępne informacje o emisji. W Meta Ad Library i Google Ads Transparency Center sprawdzam zakres informacji dostępnych dla danej reklamy. Nie zakładam, że biblioteka pokazuje wszystkie reklamy ani pełne dane o finansującym.

Przykładowe źródła:

| Narzędzie                                                                   | Zastosowanie                                               |
| --------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [Meta Ad Library](https://www.facebook.com/ads/library/)                    | Reklamodawcy, kreacje i informacje o emisji                |
| [Google Ads Transparency Center](https://adstransparency.google.com/)       | Reklamy i informacje o reklamodawcach                      |
| [Google Fact Check Explorer](https://toolbox.google.com/factcheck/explorer) | Wyszukiwanie opublikowanych weryfikacji                    |
| [Demagog](https://demagog.org.pl/)                                          | Fact-checking i kontekst polskojęzyczny                    |
| [Wayback Machine](https://web.archive.org/)                                 | Historyczne wersje stron                                   |
| archive.today                                                               | Dodatkowe kopie archiwalne, wymagające własnej weryfikacji |

Nie loguję się do podejrzanej platformy ani nie dokonuję wpłaty w celu sprawdzenia jej działania. Do analizy wystarczą istniejące publiczne materiały oraz dowody przekazane przez poszkodowanego.

### Weryfikacja obrazu, wideo i cytatu

Wyszukiwanie obrazem w Google Lens, TinEye lub Yandex pozwala znaleźć wcześniejsze zastosowania fotografii. Dla nagrania korzystam z klatek kluczowych, np. z InVID-WeVerify. Cytat wyszukuję jako dokładną frazę, a następnie porównuję z oryginalną publikacją.

Nie utożsamiam daty publikacji filmu z datą nagrania. Porównuję szyldy, język, pogodę, elementy otoczenia i ciągłość wypowiedzi. Sprawdzam, czy materiał nie został wykadrowany, skrócony lub opatrzony nowym opisem.

```mermaid
flowchart TD
    A[Materiał] --> B[Zabezpieczenie kopii]
    B --> C[Wyszukiwanie wcześniejszych wersji]
    C --> D[Porównanie treści i kontekstu]
    D --> E[Twierdzenie z poziomem pewności]
```

Metadane EXIF bywają usuwane podczas publikacji. Ich brak nie dowodzi manipulacji. Najstarsza odnaleziona kopia nie musi być oryginałem, a brak dopasowania w wyszukiwarce nie dowodzi, że obraz jest nowy.

### Deepfake i ograniczenia detektorów

W przypadku nagrania reklamowego najpierw sprawdzam, czy osoba rzeczywiście wygłosiła przypisywane jej słowa. Szukam pełnego nagrania na oficjalnym kanale i porównuję wypowiedź z reklamą. Nienaturalny ruch ust, niespójny dźwięk czy błędy tła mogą być sygnałami, lecz nie są warunkiem wystąpienia deepfake'u.

| Narzędzie lub mechanizm                              | Rola w analizie                                                     |
| ---------------------------------------------------- | ------------------------------------------------------------------- |
| Hive Moderation, AI or Not, Illuminarty, Sightengine | Probabilistyczne klasyfikatory treści                               |
| Forensically (29a.ch/photo-forensics)                | Ręczna analiza cech obrazu                                          |
| InVID-WeVerify                                       | Ekstrakcja klatek i weryfikacja multimediów                         |
| Content Credentials / C2PA                           | Informacje o pochodzeniu i historii materiału, jeśli są dostępne    |
| SynthID                                              | Znakowanie obsługiwanych treści generowanych przez narzędzia Google |
| GPTZero                                              | Probabilistyczna ocena tekstu, nie dowód autorstwa                  |

Kompresja, skalowanie i zrzuty ekranu wpływają na klasyfikację. Wynik 90% nie jest automatycznie 90-procentowym prawdopodobieństwem fałszu w badanej populacji. Brak danych C2PA nie świadczy o fałszerstwie, a obecność informacji o pochodzeniu nie potwierdza prawdziwości przedstawionego zdarzenia.

## Analysis

### Infrastruktura domenowa

Jeśli reklama prowadzi do witryny przypominającej portal informacyjny, sprawdzam rzeczywistą domenę, a nie wyświetlany logotyp. Interesuje mnie historia rejestracji, certyfikaty, publiczne archiwa i zaobserwowane przekierowania.

| Pytanie                               | Źródło                                        |
| ------------------------------------- | --------------------------------------------- |
| Kiedy utworzono domenę?               | RDAP, WHOIS, dns.pl dla domen .pl             |
| Jakie certyfikaty odnotowano?         | Certificate Transparency, crt.sh              |
| Jak wyglądała witryna?                | Wayback Machine, istniejące wyniki urlscan.io |
| Jak zmieniała się infrastruktura?     | Pasywny DNS, Criminal IP                      |
| Czy domenę już zgłoszono?             | Lista ostrzeżeń CERT Polska                   |
| Czy podmiot ma ostrzeżenia nadzorcze? | Lista ostrzeżeń publicznych KNF               |

Wspólne IP może wynikać z hostingu współdzielonego lub CDN. Wspólny identyfikator analityczny może stanowić przesłankę powiązania, ale również pochodzić ze skopiowanego szablonu. Rejestracja domeny nie mówi automatycznie, kto ją obsługuje.

W przypadku usług archiwizujących i skanujących korzystam przede wszystkim z istniejących publicznych zapisów. Nie przesyłam do publicznego skanera adresów zawierających tokeny sesyjne, dane ofiary ani prywatne identyfikatory.

### Łańcuch dowodowy kampanii

```mermaid
flowchart LR
    A[Reklama] --> B[Strona i domena]
    B --> C[Udokumentowany adres płatności]
    C --> D[Publiczny zapis transakcji]
    D --> E[Ustalenie lub luka]
```

Każda krawędź wymaga odrębnego uzasadnienia. Reklamę łączę z witryną poprzez zapis adresu docelowego. Witrynę z adresem płatności poprzez zachowany dokument lub instrukcję. Transakcję z adresem poprzez dane konkretnej sieci. Etykieta usługi jest dodatkową informacją spoza blockchaina, a nie kolejnym polem protokołu.

Fałszywe platformy inwestycyjne mogą prezentować w panelu fikcyjne salda, powoływać się na konsultantów i żądać dodatkowych opłat przy wypłacie. Zdarzenie w interfejsie nie jest równoznaczne z transakcją on-chain. Z perspektywy poszkodowanego żądanie kolejnej wpłaty w celu odzyskania środków jest powodem do wstrzymania płatności i zgłoszenia sprawy.

## Blockchain fundamentals

### Czym jest blockchain?

Publiczny blockchain jest współdzielonym rejestrem, którego stan jest uzgadniany przez uczestników sieci. Bloki zawierają dane transakcji i odwołania kryptograficzne do poprzednich bloków. Bitcoin wykorzystuje Proof of Work, a Ethereum Proof of Stake. Mechanizmy konsensusu różnią się, ale dla analityka wspólna jest możliwość niezależnej kontroli publicznych zapisów.

Transakcja jest podpisywana, rozpowszechniana w sieci i może zostać włączona do bloku. Kolejne potwierdzenia lub finalizacja zwiększają pewność utrwalenia. Transakcja oczekująca w mempoolu nie jest jeszcze potwierdzonym wpisem w blockchainie. Czas bloku nie musi odpowiadać dokładnemu momentowi podpisania transakcji.

| Pojęcie                 | Znaczenie                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| Adres                   | Identyfikator używany w danej sieci; nie jest nazwiskiem                                  |
| Portfel                 | Narzędzie zarządzające kluczami i podpisywaniem transakcji; może obsługiwać wiele adresów |
| Klucz prywatny          | Sekret pozwalający autoryzować operacje, których wymaga dany mechanizm                    |
| Transaction hash / TXID | Identyfikator transakcji                                                                  |
| Sieć                    | Odrębny rejestr z własnym stanem i zasadami                                               |
| Token                   | Aktywo reprezentowane np. przez stan kontraktu                                            |
| Fee / gas               | Koszt wykonania lub włączenia transakcji                                                  |
| Nonce                   | Licznik transakcji konta w modelu Ethereum                                                |

Do odczytu publicznych transakcji nie potrzebuję klucza prywatnego, seed phrase ani podłączania własnego portfela. Weryfikacja publicznego adresu nie wymaga podpisania żadnej operacji.

### Sieć, token i adres

USDT może występować w różnych sieciach. Symbol tokena nie identyfikuje jednoznacznie aktywa, a format adresu EVM nie identyfikuje jednoznacznie sieci.

| Sieć      | Typowy format adresu | Eksplorator   | Natywna jednostka opłat |
| --------- | -------------------- | ------------- | ----------------------- |
| Bitcoin   | m.in. 1…, 3…, bc1…   | mempool.space | BTC                     |
| Ethereum  | 0x…                  | Etherscan     | ETH                     |
| Tron      | T… (Base58Check)     | Tronscan      | TRX / zasoby sieci      |
| BNB Chain | 0x…                  | BscScan       | BNB                     |
| Solana    | Base58               | Solscan       | SOL                     |

Ten sam adres tekstowy 0x… może mieć zupełnie inną historię na Ethereum i BNB Chain. Identyfikuję sieć z dokumentacji płatności i danych transakcji, nie tylko po prefiksie. Dla tokena sprawdzam również adres kontraktu oraz liczbę miejsc dziesiętnych. Sama poprawność składni adresu nie dowodzi jego własności.

### Bitcoin i model UTXO

Bitcoin nie przechowuje sald w taki sam sposób jak Ethereum. Transakcja zużywa wcześniejsze niewydane wyjścia (Unspent Transaction Outputs) i tworzy nowe wyjścia. Jeżeli wartość zużytych wejść przekracza kwotę płatności, reszta może wrócić jako osobne wyjście.

Przykład edukacyjny: wejścia 0,8 BTC i 0,4 BTC; wyjścia 1 BTC i 0,19 BTC. Różnica 0,01 BTC jest opłatą, nie trzecim wyjściem transakcji.

```mermaid
flowchart LR
    A[Wejście 0.8 BTC] --> T[Transakcja]
    B[Wejście 0.4 BTC] --> T
    T --> C[Wyjście 1 BTC]
    T --> D[Wyjście 0.19 BTC]
```

```python
from decimal import Decimal

inputs = [Decimal("0.8"), Decimal("0.4")]
outputs = [Decimal("1.0"), Decimal("0.19")]
fee = sum(inputs) - sum(outputs)
assert fee == Decimal("0.01")
print(f"Fee: {fee} BTC")
```

Do obliczeń używam satoshi lub Decimal, a nie float. Nie zakładam, że większe wyjście jest płatnością, a mniejsze resztą. Wspólne wejścia i identyfikacja change są heurystykami; transakcje współtworzone przez wielu uczestników mogą je podważyć.

### Ethereum: konta, kontrakty i tokeny

Ethereum wykorzystuje model kont. Zewnętrznie kontrolowane konto może wysłać transakcję do innego konta lub kontraktu. Transfer tokena ERC-20 jest zmianą stanu kontraktu, której standardowym śladem jest zdarzenie Transfer.

W eksploratorze rozróżniam:

- wartość natywnego ETH w transakcji;
- wywołanie kontraktu oraz dane wejściowe;
- status wykonania;
- logi zdarzeń i transfery tokenów;
- wewnętrzne wywołania widoczne w śladach wykonania, które nie są niezależnymi podpisanymi transakcjami;
- koszt gas.

Transakcja z wartością 0 ETH może przenosić tokeny. Z kolei sama obecność logu o nazwie Transfer nie oznacza, że token jest autentycznym USDT. Weryfikuję kontrakt i status wykonania. Dla zwykłego transferu ERC-20 opłata jest oddzielna od przesyłanej kwoty tokena; mogą istnieć mechanizmy sponsorowania kosztów.

Praktyczne rozszerzenie: konwersja wartości zapisanej w jednostkach bazowych tokena o sześciu miejscach dziesiętnych.

```python
from decimal import Decimal

raw_value = 250_500_000
decimals = 6
amount = Decimal(raw_value) / (Decimal(10) ** decimals)
assert amount == Decimal("250.5")
print(amount)
```

Nie przyjmuję liczby decimals na podstawie samej nazwy tokena.

### Eksploratory i narzędzia analityczne

| Narzędzie                                 | Zakres                                          |
| ----------------------------------------- | ----------------------------------------------- |
| [mempool.space](https://mempool.space/)   | Bitcoin, bloki, wejścia, wyjścia i opłaty       |
| [Blockchair](https://blockchair.com/)     | Eksploracja wielu sieci                         |
| [Etherscan](https://etherscan.io/)        | Ethereum, kontrakty i transfery tokenów         |
| [Tronscan](https://tronscan.org/)         | Tron                                            |
| [BscScan](https://bscscan.com/)           | BNB Chain                                       |
| [Solscan](https://solscan.io/)            | Solana                                          |
| OKLink, Blockchain.com Explorer           | Eksploratory wielosieciowe                      |
| Arkham Intelligence                       | Etykiety i wizualizacja informacji o podmiotach |
| WalletExplorer                            | Heurystyczne klastry adresów Bitcoin            |
| Tokenview, AMLCrypto                      | Wizualizacje i pomocnicze oceny ryzyka          |
| Blockonomics, Zerion                      | Informacje o płatnościach BTC lub aktywach EVM  |
| [Chainabuse](https://www.chainabuse.com/) | Zgłoszenia nadużyć związanych z adresami        |

Eksplorator jest interfejsem do danych sieci, a nie organem potwierdzającym tożsamość. Wynik narzędzia analitycznego traktuję jako materiał do walidacji. Dostępność funkcji, warunki dostępu i jakość etykiet mogą zmieniać się w czasie.

## Validation

### Dokumentowanie przepływu środków

W analizie incydentu zaczynam od udokumentowanej transakcji poszkodowanego lub publicznej instrukcji płatności. Zapisuję sieć, identyfikator transakcji, czas UTC, kwotę, jednostkę, status i źródło. Każdy kolejny wniosek musi mieć własny rekord dowodowy.

Typowe obserwacje to zbieranie wpłat na wspólnym adresie, kolejne przekazania, rozdzielenie wartości na kilka wyjść i kontakt z usługami obsługującymi różne aktywa. Są to wzorce występujące także w legalnych operacjach giełd, portfeli i procesorów płatniczych. Nie stanowią samodzielnego dowodu prania pieniędzy.

Jeżeli analiza obejmuje salda mieszane, nie przypisuję automatycznie całej wypłaty jednej wcześniejszej wpłacie. Kwoty, kolejność i relacje transakcyjne opisuję osobno od hipotez o pochodzeniu środków. Nie utożsamiam liczby adresów wpłacających z liczbą poszkodowanych.

### Etykiety adresów i atrybucja

Name Tag lub Label to adnotacja nadana przez eksplorator albo podmiot analityczny. Nie pochodzi bezpośrednio z protokołu Bitcoin czy Ethereum. Może bazować na publicznej deklaracji usługi, dokumentach organów, obserwacjach i grupowaniu adresów.

| Podstawa                        | Jak ją interpretuję                                                     |
| ------------------------------- | ----------------------------------------------------------------------- |
| Etykieta eksploratora           | Informacja przypisana przez konkretny serwis, wymagająca sprawdzenia    |
| Etykieta firmy analitycznej     | Wniosek oparty na jej metodologii, niekoniecznie jawnej                 |
| Powtarzalny wzorzec aktywności  | Własna obserwacja; może wspierać hipotezę o funkcji adresu              |
| Potwierdzenie usługi lub organu | Mocniejsza podstawa w zakresie konkretnego adresu, okresu i twierdzenia |

W raporcie podaję źródło etykiety, datę jej odczytu i zakres niezależnego potwierdzenia. Dwie platformy korzystające z tej samej bazy etykiet nie są dwoma niezależnymi źródłami.

Przykładowy poprawny zapis: „Eksplorator oznacza adres jako związany z giełdą. Nie uzyskano niezależnego potwierdzenia ani danych pozwalających ustalić klienta tej usługi”.

### Pseudonimowość i granice widoczności

Publiczny blockchain może pokazać adresy, kwoty, opłaty, czasy i relacje transakcyjne. Nie ujawnia automatycznie imienia, nazwiska, lokalizacji, intencji ani legalności działania. Klucz może być zarządzany przez usługę powierniczą dla wielu klientów.

CoinJoin podważa założenie o wspólnym właścicielu wszystkich wejść. Miksery utrudniają przypisanie konkretnego wejścia konkretnemu wyjściu, a systemy nastawione na prywatność, takie jak Monero, ograniczają dostępność publicznych informacji o odbiorcach, wydatkach i kwotach. Przejście do innej sieci lub wewnętrznego rejestru giełdy również może tworzyć lukę dowodową.

Kontakt z narzędziem prywatności nie oznacza przestępstwa. W miejscu, w którym dane przestają pozwalać na wiarygodną rekonstrukcję, oznaczam lukę. Nie konstruuję brakującej ścieżki na podstawie samych podobnych kwot lub czasu.

KYC (Know Your Customer) należy do warstwy danych usługi, a nie publicznego blockchaina. Ustalenie klienta giełdy wymaga odpowiedniego potwierdzenia przez usługę lub właściwe organy.

### Przykłady i lekcje analityczne

Przypadek ruchu dużego zasobu BTC w listopadzie 2020 r. pokazuje różnicę między obserwacją transferu a przypisaniem go sprawie Silk Road. Doniesienie o transakcji i odrębna informacja o przejęciu środków nie wystarczą bez dowodu łączącego oba zdarzenia.

Ruchy środków związanych z Mt. Gox pokazują, że etykieta znanego adresu nie nadaje automatycznie etykiety wszystkim nowym odbiorcom. Przypadek włamania do Bybit w 2025 r. ilustruje z kolei znaczenie rozdzielenia ustaleń on-chain od atrybucji opublikowanej przez organy ścigania oraz ograniczenia śledzenia po kontakcie z usługami zwiększającymi prywatność.

W sprawach dotyczących zmanipulowanych materiałów politycznych stosuję tę samą zasadę. Podrobiony komunikat, klon portalu albo wykres wygenerowany przez AI mogę ocenić na podstawie oryginalnego źródła i danych pierwotnych. Nie przypisuję jednak autorstwa kampanii na podstawie samej treści. W przypadku rzekomego wycieku korespondencji niepotwierdzona autentyczność oznacza, że nie mogę jeszcze zaklasyfikować materiału jako malinformacji.

Przytoczone przypadki są ilustracjami metodyki, nie własnymi wynikami dochodzeń. Nie wykorzystuję historycznych sald ani dat spłat jako informacji o aktualnym stanie środków.

### Integralność dowodów

Praktyczne rozszerzenie: lokalny katalog sprawy z oryginałami, kopiami roboczymi i rejestrem pozyskania.

```bash
mkdir -p case/originals case/working
# Po zapisaniu materiału jako case/originals/ad.png:
date -u '+%Y-%m-%dT%H:%M:%SZ'
shasum -a 256 case/originals/ad.png > case/SHA256SUMS
shasum -a 256 -c case/SHA256SUMS
```

SHA-256 pozwala sprawdzić, czy bajty pliku nie zmieniły się względem zapisanego skrótu. Nie potwierdza prawdziwości fotografii ani czasu jej utworzenia. Zapisuję oddzielnie czas pozyskania, źródło, metodę, identyfikator dowodu i informację o osobie odpowiedzialnej. Oryginałów nie edytuję, a kopię zapasową przechowuję w kontrolowanym miejscu.

## Mini-lab

### Fikcyjna kampania i karta ustaleń

Scenariusz autorski, z danymi syntetycznymi. Nie wymaga wykonywania transakcji ani odwiedzania rzeczywistych podejrzanych witryn.

Reklama przypisuje znanej osobie rekomendację platformy inwestycyjnej. Zachowana kopia wskazuje fikcyjną domenę `investment.example`. W panelu widnieje 500 USDT zysku, a użytkownik posiada potwierdzenie wpłaty 250 USDT w Ethereum. Dane demonstracyjne oznaczam jako E01-E05; adresy A i B są symbolami, nie rzeczywistymi adresami.

| Dowód | Zawartość                                                | Pytanie                                 |
| ----- | -------------------------------------------------------- | --------------------------------------- |
| E01   | Zapis reklamy i jej URL                                  | Czy znam źródło przekazu?               |
| E02   | Oryginalny wywiad                                        | Czy przypisany cytat rzeczywiście padł? |
| E03   | Kopia strony z instrukcją płatności                      | Czy wskazano sieć i token?              |
| E04   | Syntetyczny zapis potwierdzonego transferu 250 USDT do A | Co rzeczywiście przesłano?              |
| E05   | Symulowana etykieta adresu B jako usługi                 | Czy istnieje niezależne potwierdzenie?  |

W zadaniu zapisuję osobno twierdzenia: zgodność reklamy z wywiadem, powiązanie strony z instrukcją płatności, potwierdzenie transferu oraz brak podstaw do ustalenia operatora. Wyliczam kwotę w jednostkach bazowych, a saldo z panelu pozostawiam jako niezweryfikowaną deklarację.

Przykład rejestru dowodów:

```yaml
case_id: LAB-001
evidence_id: E04
synthetic: true
network: ethereum
asset: USDT-demo
amount: "250.00"
transaction_hash: null
recipient: A
status: confirmed-in-fixture
claim: "W danych ćwiczenia zapisano transfer 250 jednostek tokena."
confidence: confirmed-within-fixture
limitations:
  - "Nie jest to rzeczywista transakcja."
  - "Brak dowodu tożsamości odbiorcy."
```

Oczekiwany rezultat: raport, w którym potrafię odróżnić zapis wpłaty od deklarowanego zysku, reklamę od oryginalnej wypowiedzi oraz etykietę adresu od tożsamości jego użytkownika.

### Dodatkowe ćwiczenia

Na publicznej, nieszkodliwej transakcji BTC odczytuję wejścia, wyjścia i opłatę. W publicznym eksploratorze Ethereum wybieram oznaczony adres instytucji i opisuję zakres etykiety. W oficjalnej bibliotece reklam wybieram publiczną reklamę i wypełniam 5W. Na końcu porównuję opublikowany fact-check z pierwotnym źródłem twierdzenia.

## Fix / Defensive perspective

### Zgłoszenie i reakcja

W razie podejrzenia oszustwa priorytetem jest zatrzymanie dalszych płatności i zabezpieczenie dowodów, a nie samodzielna atrybucja. Jeżeli środki zostały już wysłane, nie czekam na zakończenie analizy, żeby powiadomić właściwe podmioty.

| Odbiorca                                 | Co przekazuję                                                |
| ---------------------------------------- | ------------------------------------------------------------ |
| Policja lub prokuratura                  | Opis zdarzenia, potwierdzenia płatności, chronologia, dowody |
| [CERT Polska](https://incydent.cert.pl/) | Podejrzana domena, URL, zrzuty i kontekst                    |
| NASK                                     | Materiały dotyczące dezinformacji, źródła i weryfikacja      |
| KNF                                      | Informacje o podejrzanej ofercie inwestycyjnej i podmiocie   |
| Giełda lub emitent tokena                | Sieć, adres, TXID i kontekst incydentu                       |
| Platforma reklamowa                      | Identyfikator reklamy, reklamodawca i powód zgłoszenia       |
| Bank lub operator płatności              | Informacje o płatności oraz podejrzeniu oszustwa             |

Niektóre tokeny mogą mieć mechanizmy blokowania środków przez emitenta, ale nie jest to gwarancja odzyskania pieniędzy. Publiczna transakcja BTC lub ETH nie daje analitykowi możliwości cofnięcia płatności. Nie przekazuję nikomu seed phrase ani nie płacę za rzekome odblokowanie lub odzyskanie środków.

### Raportowanie

Raport końcowy zawiera cel analizy, zakres źródeł, oś czasu, listę dowodów, ustalenia z poziomami pewności, alternatywne wyjaśnienia, luki i rekomendowane działania. Nie publikuję danych poszkodowanych. Przy ocenie prawnej i identyfikowaniu sprawcy korzystam z kompetencji właściwych organów.

## Lessons learned

Najważniejszą lekcją jest dla mnie rozdzielenie warstwy perswazji, infrastruktury i płatności. Każda wymaga innej metody weryfikacji. Autentyczne multimedia mogą mieć fałszywy opis, poprawnie zarejestrowana domena może przedstawiać fałszywą ofertę, a prawdziwa transakcja nie potwierdza uczciwości odbiorcy.

Blockchain ułatwia kontrolę zdarzeń finansowych, ale nie usuwa problemu jakości informacji. Nadal muszę ocenić źródło etykiety, ograniczenia heurystyk i możliwość alternatywnego wyjaśnienia. Raport ma przedstawiać to, co mogę obronić, a nie najbardziej przekonującą historię.

## Mini-checklist

- [ ] Zdefiniowałem sprawdzalne pytanie badawcze.
- [ ] Oddzieliłem prawdziwość treści od intencji autora.
- [ ] Zidentyfikowałem mechanizm fałszywego autorytetu.
- [ ] Wypełniłem 5W.
- [ ] Zachowałem reklamę, URL i czas pozyskania.
- [ ] Sprawdziłem dostępne dane reklamodawcy.
- [ ] Poszukałem pierwotnego cytatu lub nagrania.
- [ ] Oddzieliłem czas publikacji od czasu zdarzenia.
- [ ] Nie potraktowałem wyniku detektora AI jako dowodu.
- [ ] Zweryfikowałem rzeczywistą domenę i jej historię.
- [ ] Nie utożsamiłem wspólnego hostingu ze wspólnym operatorem.
- [ ] Udokumentowałem każde powiązanie reklamy ze stroną i płatnością.
- [ ] Ustaliłem właściwą sieć.
- [ ] Zweryfikowałem token i jego kontrakt.
- [ ] Zapisałem TXID, kwotę, jednostkę i czas.
- [ ] Sprawdziłem status transakcji.
- [ ] Rozróżniłem transfer natywnej monety od transferu tokena.
- [ ] Nie utożsamiłem adresu z osobą.
- [ ] Opisałem źródło oraz datę etykiety.
- [ ] Oznaczyłem heurystyki jako hipotezy.
- [ ] Nie uzupełniłem luk niepotwierdzonymi powiązaniami.
- [ ] Zabezpieczyłem oryginały oraz skróty SHA-256.
- [ ] Przypisałem poziom pewności każdemu istotnemu ustaleniu.
- [ ] Wskazałem alternatywne wyjaśnienia i ograniczenia.
- [ ] Przygotowałem zakres zgłoszenia do odpowiednich podmiotów.

**Dobry analityk nie musi wiedzieć, kto stoi za każdym adresem. Musi potrafić udowodnić, gdzie kończą się jego ustalenia, a zaczynają hipotezy.**

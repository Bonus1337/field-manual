---
id: osint-2026-darknet-cti
title: "Cyberprzestępczość i darknet - od obserwacji zagrożenia do raportu CTI"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "darknet",
    "dark-web",
    "deep-web",
    "surface-web",
    "tor",
    "onion-routing",
    "onion-services",
    "ed25519",
    "base32",
    "sha3-256",
    "socks5",
    "dns",
    "https",
    "vpn",
    "i2p",
    "hyphanet",
    "opsec",
    "fingerprinting",
    "virtualization",
    "tails",
    "whonix",
    "qubes-os",
    "snapshots",
    "network-isolation",
    "phishing",
    "onion-location",
    "openpgp",
    "gnupg",
    "gpg4win",
    "keepassxc",
    "key-fingerprint",
    "digital-signatures",
    "digital-evidence",
    "chain-of-custody",
    "sha256",
    "utc",
    "cti",
    "threat-intelligence",
    "ransomware",
    "infostealer",
    "initial-access",
    "raas",
    "maas",
    "data-breach",
    "credential-exposure",
    "combo-list",
    "data-minimization",
    "admiralty-code",
    "tlp",
    "attribution",
    "correlation",
    "confirmation-bias",
    "verification",
    "ioc",
    "soc",
    "csirt",
    "incident-response",
    "cert-polska",
    "gdpr",
    "python",
    "have-i-been-pwned",
    "ransomware-live",
    "threat-monitoring",
  ]
difficulty: intermediate
shortDescription: "Techniczne podstawy Tora, bezpieczna analiza informacji o cyberprzestępczości, weryfikacja dowodów, korelacja śladów i raportowanie zagrożeń dla organizacji."
updatedAt: "2026-12-18"
---

# Cyberprzestępczość i darknet - od obserwacji zagrożenia do raportu CTI

## Dlaczego piszę tę notatkę

Wyobrażam sobie sytuację, w której zespół SOC otrzymuje informację o rzekomej sprzedaży dostępu do infrastruktury organizacji. W ogłoszeniu znajduje się nazwa firmy, deklarowana data włamania i opis danych. Czy oznacza to, że mamy potwierdzony incydent? Nie. Czy możemy zignorować informację? Również nie.

Właśnie w tej przestrzeni pomiędzy ignorowaniem sygnału a przedwczesnym ogłoszeniem wycieku znajduje się praca analityka Cyber Threat Intelligence (CTI). Nie interesuje mnie samo znalezienie sensacyjnego wpisu. Interesuje mnie możliwość zweryfikowania jego związku z organizacją i przekazania ustaleń osobom, które mogą ograniczyć ryzyko.

Darknet stanowi jedno ze źródeł informacji, obok telemetrii bezpieczeństwa, komunikatów CERT, publicznych raportów i danych z systemów organizacji. Nie jest magicznym miejscem, w którym każda informacja jest prawdziwa. Występują w nim podszycia, oszustwa, wielokrotnie sprzedawane stare dane oraz celowe manipulacje reputacją.

## Mindset

### Obserwacja nie jest uczestnictwem

Zakres mojej pracy wyznacza pytanie badawcze: czy istnieje wiarygodny sygnał zagrożenia dla określonej organizacji? Nie muszę kupować danych, kontaktować się ze sprzedawcą, logować się na ujawnione poświadczenia ani pobierać pełnych zbiorów danych osobowych, aby przygotować użyteczny raport.

Rozdzielam cztery warstwy:

| Warstwa       | Przykład                                                                                |
| ------------- | --------------------------------------------------------------------------------------- |
| Obserwacja    | W określonym czasie widoczny był wpis zawierający nazwę firmy                           |
| Deklaracja    | Autor wpisu twierdzi, że posiada dostęp do VPN                                          |
| Hipoteza      | Organizacja mogła utracić kontrolę nad poświadczeniami                                  |
| Potwierdzenie | Właściciel systemu stwierdził nieautoryzowaną aktywność na podstawie własnej telemetrii |

Każda warstwa ma inny ciężar dowodowy. Nie zamieniam słowa „twierdzi” na „udowodniono” tylko dlatego, że informacja pojawiła się w kilku agregatorach. Mogą one kopiować to samo źródło.

### Surface web, deep web, darknet i dark web

| Pojęcie     | Znaczenie                                             | Przykład                                  |
| ----------- | ----------------------------------------------------- | ----------------------------------------- |
| Surface web | Publiczna część WWW dostępna dla wyszukiwarek         | Strona przedsiębiorstwa                   |
| Deep web    | Zasoby nieindeksowane przez zwykłe wyszukiwarki       | Poczta, intranet, dokumenty za logowaniem |
| Darknet     | Sieć nakładkowa wymagająca specjalnego oprogramowania | Tor, I2P                                  |
| Dark web    | Usługi WWW działające wewnątrz darknetów              | Witryny onion                             |

Brak indeksowania nie oznacza nielegalności. Tor może służyć ochronie prywatności, dostępowi do mediów i komunikacji sygnalistów. Z kolei cyberprzestępczość nie ogranicza się do darknetu: informacje pojawiają się także na zwykłych stronach i w komunikatorach.

## Recon - techniczne podstawy Tora

### Onion routing

Tor wywodzi się z badań nad ochroną komunikacji. Sieć wykorzystuje przekaźniki i warstwowe szyfrowanie, aby ograniczyć wiedzę pojedynczego uczestnika o całym połączeniu.

```mermaid
flowchart LR
    A[Klient Tor] --> B[Guard]
    B --> C[Middle]
    C --> D[Exit]
    D --> E[Publiczna witryna HTTPS]
```

W typowym połączeniu do publicznego Internetu guard zna adres klienta, ale nie docelowy serwis. Przekaźnik środkowy zna sąsiednie węzły obwodu. Exit łączy się z serwisem docelowym, lecz nie otrzymuje bezpośrednio adresu klienta. Serwis widzi adres wyjściowy.

Warstwowe szyfrowanie Tora nie zastępuje TLS. Na odcinku między exit a publiczną witryną ochronę treści zapewnia HTTPS, jeśli jest poprawnie używany. Obserwator dysponujący informacjami z wielu punktów sieci może próbować korelować ruch. Tor nie gwarantuje anonimowości wobec każdego przeciwnika.

### SOCKS a VPN

Tor udostępnia aplikacjom proxy SOCKS. Przenosi strumienie TCP, a nie dowolne pakiety IP. Typowe lokalne porty to 9050 dla usługi Tor i 9150 dla Tor Browser, zależnie od konfiguracji.

| Mechanizm          | Ograniczenie                                                                                 |
| ------------------ | -------------------------------------------------------------------------------------------- |
| SOCKS              | Aplikacja musi korzystać z proxy; inne procesy mogą łączyć się bezpośrednio                  |
| Rozwiązywanie nazw | Lokalny resolver może ujawnić zapytania DNS, jeśli aplikacja nie przekazuje nazw przez proxy |
| UDP i ICMP         | Nie są zwykłymi strumieniami obsługiwanymi przez Tor                                         |
| VPN                | Przenosi zaufanie do operatora VPN, nie eliminuje identyfikacji przez aplikacje              |
| HTTPS              | Chroni treść połączenia, nie ukrywa wszystkich metadanych                                    |

Dla analityka ważniejszy od liczby warstw pośredniczących jest model zagrożeń. Logowanie do prywatnego konta, szkodliwy dokument albo błędna konfiguracja mogą zniweczyć korzyści płynące z ochrony transportu.

### Usługi onion

W przypadku usługi onion klient i serwer budują obwody wewnątrz Tora. Punkty wprowadzające pomagają zestawić połączenie, a rendezvous point umożliwia komunikację bez zwykłego węzła wyjściowego. W typowej architekturze obie strony wykorzystują własne obwody.

Adres onion v3 zawiera zakodowane dane związane z kluczem publicznym usługi. Nie jest nazwą domenową przydzielaną przez klasycznego rejestratora DNS.

| Element                 |                Rozmiar |
| ----------------------- | ---------------------: |
| Klucz publiczny Ed25519 |               32 bajty |
| Suma kontrolna          |                2 bajty |
| Wersja (0x03)           |                 1 bajt |
| Razem                   |              35 bajtów |
| Kodowanie Base32        | 56 znaków przed .onion |

Suma kontrolna to pierwsze dwa bajty SHA3-256 obliczonego z ciągu `.onion checksum`, klucza publicznego i bajtu wersji. Adresy v2 miały 16 znaków i nie są już wspierane przez współczesny Tor.

### Lokalna walidacja adresu onion

Sprawdzenie formatu i sumy kontrolnej nie wymaga połączenia z siecią. Poniższy skrypt nie odwiedza żadnej witryny. Obsługuje także niepoprawne znaki, zamiast przerywać działanie wyjątkiem.

```python
import base64
import binascii
import hashlib
import hmac
import re


def onion_ok(address: str) -> bool:
    label = address.strip().lower().removesuffix(".onion")
    if not re.fullmatch(r"[a-z2-7]{56}", label):
        return False
    try:
        raw = base64.b32decode(label.upper())
    except (ValueError, binascii.Error):
        return False
    key, checksum, version = raw[:32], raw[32:34], raw[34:]
    expected = hashlib.sha3_256(
        b".onion checksum" + key + version
    ).digest()[:2]
    return version == b"\x03" and hmac.compare_digest(checksum, expected)


# Syntetyczny wektor testowy, nie działająca usługa onion.
key = bytes(range(32))
version = b"\x03"
checksum = hashlib.sha3_256(b".onion checksum" + key + version).digest()[:2]
label = base64.b32encode(key + checksum + version).decode().lower()
address = label + ".onion"
assert onion_ok(address)
assert not onion_ok("!" + address[1:])
assert not onion_ok("a" * 16 + ".onion")
assert not onion_ok(base64.b32encode(key + bytes([checksum[0] ^ 1, checksum[1]]) + version).decode())
print("4 testy walidacji: OK")
```

Poprawna suma kontrolna potwierdza strukturę identyfikatora, a nie reputację, dostępność czy tożsamość właściciela. Klon również może mieć całkowicie poprawny adres v3. Co więcej, dwubajtowa suma kontrolna nie jest dowodem autentyczności.

Adres publicznej, legalnej usługi potwierdzam u jej właściciela: na oficjalnej stronie HTTPS, w nagłówku `Onion-Location` albo w autentycznym podpisanym komunikacie. Porównuję wszystkie znaki, a nie jedynie początek i koniec.

```bash
# Publiczna strona projektu Tor; tylko odczyt nagłówków HTTP.
curl -sI https://www.torproject.org | grep -i '^onion-location:'
```

Brak nagłówka nie jest dowodem oszustwa. Organizacja może publikować adres inną metodą.

### Alternatywne sieci

I2P wykorzystuje mechanizmy określane jako garlic routing i jest nastawiony przede wszystkim na komunikację wewnątrz własnej sieci. Hyphanet, wcześniej Freenet, koncentruje się na rozproszonym przechowywaniu treści. Hornet jest przykładem akademickiej architektury anonimowej komunikacji, a nie odpowiednikiem gotowego środowiska badawczego Tor.

Nie zakładam, że narzędzia lub mechanizmy identyfikacji usług z jednej sieci automatycznie działają w drugiej.

## OPSEC - środowisko badawcze

### Izolacja zamiast obietnic anonimowości

| Rozwiązanie | Charakterystyka                                                            | Ograniczenie                                                    |
| ----------- | -------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Tor Browser | Przeglądarka z mechanizmami ograniczania fingerprintingu i izolacji witryn | Nie izoluje automatycznie całego hosta                          |
| Tails       | System live z amnezją i opcjonalną zaszyfrowaną pamięcią trwałą            | Nie eliminuje błędów użytkownika ani ryzyka na poziomie sprzętu |
| Whonix      | Rozdzielenie Workstation i Gateway                                         | Wymaga poprawnej konfiguracji wirtualizacji                     |
| Qubes OS    | Kompartmentalizacja środowisk pracy                                        | Wymaga zgodnego sprzętu i umiejętności administracyjnych        |

W laboratorium oddzielam host, środowisko analizy i magazyn dowodów. Utrzymuję aktualne oprogramowanie, nie udostępniam wrażliwych katalogów hosta i nie otwieram nieznanych plików. Snapshot ułatwia przywrócenie środowiska, ale nie zastępuje kopii dowodów ani nie cofa ewentualnego wycieku informacji.

Tor Browser posiada poziomy Standard, Safer oraz Safest. Safest domyślnie wyłącza JavaScript na wszystkich stronach, a Safer ogranicza go między innymi na stronach bez HTTPS. Większe ograniczenia mogą powodować utratę funkcjonalności witryn. Nie instaluję przypadkowych rozszerzeń ani nie traktuję trybu prywatnego jako pełnej izolacji.

Mosty Tor i transporty takie jak obfs4, Snowflake czy WebTunnel są mechanizmami przeciwdziałania blokowaniu dostępu do sieci. Nie są gwarancją niewykrywalności ani zamiennikiem kontroli bezpieczeństwa organizacji. Korzystanie z VPN również nie eliminuje ryzyka identyfikacji i dodaje kolejny podmiot, któremu trzeba zaufać.

### OpenPGP, podpisy i ciągłość klucza

OpenPGP pozwala szyfrować dane i weryfikować podpisy cyfrowe. GnuPG jest jedną z implementacji tego standardu. Gpg4win, GPG Suite i Seahorse zapewniają różne interfejsy do pracy z kluczami.

W analizie CTI szczególnie interesuje mnie fingerprint klucza i poprawność podpisu, a nie dowolnie ustawiona nazwa użytkownika w certyfikacie. Dwa identyczne klucze publiczne opublikowane w różnych miejscach mogą być zwykłą kopią. Poprawnie podpisane, niezależne komunikaty stanowią silniejszy dowód kontroli nad tym samym kluczem, lecz nadal nie dowodzą tożsamości konkretnej osoby.

Przykład weryfikacji podpisu legalnego pakietu oprogramowania, gdy klucz i jego odcisk zostały niezależnie potwierdzone u wydawcy:

```bash
gpg --import publisher-public.asc
gpg --fingerprint
gpg --verify release.sig release.tar.gz
```

Komunikat o poprawnym podpisie oznacza zgodność podpisu z danymi i kluczem. Nie oznacza automatycznie, że klucz należy do deklarowanego wydawcy. Nie poświadczam obcych kluczy ani nie publikuję takich poświadczeń bez uzasadnienia.

KeePassXC może służyć do zabezpieczenia sekretów organizacji oraz informacji o kluczach. Operacje podpisywania wykonuje GnuPG, a nie menedżer haseł. Kopie kluczy prywatnych i certyfikaty unieważnienia wymagają osobnej polityki dostępu, szyfrowania i kopii zapasowych.

## Recon - ekosystem cyberprzestępczości

### Źródła informacji

| Kategoria                          | Wartość dla analityka                    | Ryzyko interpretacyjne                           |
| ---------------------------------- | ---------------------------------------- | ------------------------------------------------ |
| Fora                               | Obserwacje trendów i deklaracji sprawców | Podszycia, nieaktualne informacje                |
| Rynki przestępcze                  | Informacja o typach oferowanych zasobów  | Oszustwa, recykling danych                       |
| Serwisy wyciekowe ransomware       | Deklaracje dotyczące ofiar               | Presja na ofiarę, fałszywe przypisania           |
| Komunikatory                       | Informacje o kampaniach i ich zmianach   | Kopiowane komunikaty, fałszywe kanały            |
| Pastebiny i serwisy wymiany plików | Sygnały o publikacji informacji          | Brak kontekstu i danych o pochodzeniu            |
| Logi infostealerów                 | Sygnały o ekspozycji poświadczeń         | Wrażliwe dane, możliwość nieuprawnionego dostępu |

Do monitoringu organizacji wykorzystuję przede wszystkim autoryzowane i publiczne źródła defensywne: komunikaty CERT, raporty dostawców CTI, agregatory deklarowanych ofiar ransomware oraz sprawdzenia ekspozycji własnej domeny w Have I Been Pwned po potwierdzeniu uprawnień.

Agregator ransomware.live zbiera informacje o deklarowanych ofiarach. Wpis w takim agregatorze nie jest niezależnym potwierdzeniem włamania. Jeśli trzy źródła powtarzają jeden komunikat grupy, mam jedno pierwotne twierdzenie i trzy ścieżki jego dystrybucji.

Wyszukiwarki onion i narzędzia crawlujące mają niepełne indeksy, a ich wyniki mogą zawierać niebezpieczne lub nielegalne treści. Automatyczne pobieranie wszystkiego jest sprzeczne z minimalizacją danych. W tym workflow korzystam z raportów, metadanych i kontrolowanych zbiorów szkoleniowych zamiast bezpośredniego eksplorowania rynków.

### Słownik analityka

| Termin         | Znaczenie dla CTI                                                        |
| -------------- | ------------------------------------------------------------------------ |
| Combo list     | Zbiór par login–hasło, często pochodzący z wielu wcześniejszych wycieków |
| Fullz          | Określenie zestawu danych osobowych i finansowych                        |
| Logs           | Dane skradzione przez infostealery, np. poświadczenia i tokeny sesji     |
| Initial access | Deklaracja posiadania dostępu do infrastruktury organizacji              |
| Dump / DB      | Zrzut bazy danych                                                        |
| Escrow         | Pośrednictwo w rozliczeniu transakcji                                    |
| Vouch          | Poręczenie reputacji konta przez innych użytkowników                     |
| RaaS           | Ransomware as a Service                                                  |
| MaaS           | Malware as a Service                                                     |
| Exit scam      | Zniknięcie operatora z powierzonymi środkami                             |
| Exclusive      | Deklarowana wyłączność, której nie można przyjąć na wiarę                |

Słownik służy klasyfikacji ryzyka, nie ocenie opłacalności zakupu. Przykładowo informacja o logach infostealera wskazuje na możliwą kompromitację urządzenia i sesji, podczas gdy stary dump może wymagać innego zakresu reakcji.

## Analysis - od deklaracji do hipotezy

### Anatomia ogłoszenia

W raporcie rozdzielam wskazany podmiot, deklarowany rodzaj zasobu, datę publikacji, deklarowaną datę pozyskania danych i dostępne metadane. Nie zakładam, że opis zasobu jest prawdziwy.

| Pytanie                      | Dlaczego ma znaczenie                                    |
| ---------------------------- | -------------------------------------------------------- |
| Kogo wskazuje wpis?          | Nazwa może należeć do innego podmiotu lub dostawcy       |
| Jaki zasób jest deklarowany? | Różne rodzaje danych wymagają różnych działań ochronnych |
| Kiedy opublikowano wpis?     | Umożliwia odtworzenie chronologii                        |
| Jak stara jest informacja?   | Pozwala odróżnić nowy incydent od recyklingu             |
| Co potwierdzono niezależnie? | Oddziela dowody od marketingu sprawcy                    |
| Czego nie wiemy?             | Ułatwia zaplanowanie działań SOC                         |

Reputacja konta jest jedynie cechą źródła. Konta mogą być przejmowane, a poręczenia koordynowane. Nie przekładam wieku konta ani rangi forum na pewność wystąpienia incydentu.

### Chronologia i recykling danych

Przechowuję osobno czas obserwacji, publikacji, deklarowanego zdarzenia i najnowszy znany czas powstania danych. Jeśli wpis z grudnia zawiera informacje aktualne tylko do sierpnia, możliwe jest wykorzystanie starego zbioru. Nie oznacza to jednak, że włamanie nastąpiło w sierpniu: najnowszy znacznik czasu stanowi co najwyżej przesłankę dotyczącą wieku zawartości.

| Zdarzenie                     | Przykładowy czas UTC              |
| ----------------------------- | --------------------------------- |
| Najnowszy potwierdzony rekord | 2026-08-11T12:00:00Z              |
| Deklarowane pozyskanie danych | grudzień 2026, bez dokładnej daty |
| Publikacja wpisu              | 2026-12-17T08:00:00Z              |
| Obserwacja przez SOC          | 2026-12-18T10:00:00Z              |

Hipotezy obejmują nową kompromitację, stary wyciek, dane pochodzące od dostawcy i całkowicie fałszywy wpis. Nie wybieram jednej tylko dlatego, że jest najbardziej alarmująca.

### Skala Admiralicji

Admiralty Code ocenia osobno wiarygodność źródła oraz prawdopodobieństwo prawdziwości konkretnej informacji.

| Kod źródła | Znaczenie            | Kod informacji | Znaczenie                |
| ---------- | -------------------- | -------------- | ------------------------ |
| A          | W pełni wiarygodne   | 1              | Niezależnie potwierdzona |
| B          | Zwykle wiarygodne    | 2              | Prawdopodobnie prawdziwa |
| C          | Dość wiarygodne      | 3              | Możliwe, że prawdziwa    |
| D          | Zwykle niewiarygodne | 4              | Wątpliwa                 |
| E          | Niewiarygodne        | 5              | Mało prawdopodobna       |
| F          | Nie da się ocenić    | 6              | Nie da się ocenić        |

F3 może oznaczać nieznane źródło przekazujące możliwą, ale niepotwierdzoną informację. F6 jest odpowiedniejsze, jeśli nie mam podstaw nawet do oceny prawdopodobieństwa. Kod nie jest automatycznym wynikiem liczbowym ani odpowiednikiem priorytetu incydentu.

Informacja o istnieniu wpisu i informacja o rzeczywistym włamaniu mogą otrzymać różne oceny. Do każdej dołączam uzasadnienie oraz wskazuję, jakie nowe dane zmieniłyby ocenę.

### TLP - zasady dystrybucji

Traffic Light Protocol określa dopuszczalny zakres dalszego przekazywania informacji.

| Oznaczenie       | Zakres                                                        |
| ---------------- | ------------------------------------------------------------- |
| TLP:RED          | Wyłącznie wskazani odbiorcy                                   |
| TLP:AMBER+STRICT | Wewnątrz organizacji odbiorcy, zgodnie z potrzebą wiedzy      |
| TLP:AMBER        | Organizacja odbiorcy i jej klienci, zgodnie z potrzebą wiedzy |
| TLP:GREEN        | W obrębie właściwej społeczności, bez kanałów publicznych     |
| TLP:CLEAR        | Bez ograniczeń wynikających z TLP                             |

TLP nie jest klasyfikacją tajności, podstawą prawną przetwarzania danych ani oceną ich wiarygodności. TLP:CLEAR nie uchyla prawa autorskiego czy ochrony danych osobowych. Odbiorca nie rozszerza samodzielnie zakresu dystrybucji ponad ustalenia nadawcy.

## Validation - dowody i granice atrybucji

### Zabezpieczanie dowodów cyfrowych

Dla dopuszczalnego materiału zapisuję identyfikator sprawy, źródło, czas obserwacji w UTC, osobę pozyskującą dowód oraz jego skrót SHA-256. Zrzut ekranu dokumentuje stan widoczny w danym momencie; nie dowodzi prawdziwości treści. Skrót dokumentuje integralność pliku od momentu jego obliczenia, nie autentyczność strony.

```bash
# Linux; pliki z fikcyjnego ćwiczenia.
date -u +'%Y-%m-%dT%H:%M:%SZ' > observed-at.txt
sha256sum observation.txt observed-at.txt > SHA256SUMS
sha256sum -c SHA256SUMS
# macOS: shasum -a 256 observation.txt observed-at.txt
```

Chain of custody obejmuje również transfer, osoby mające dostęp, miejsce przechowywania i ewentualne wykonanie kopii. Oryginał zachowuję bez zmian, a analizę przeprowadzam na kopii roboczej. W raporcie nie umieszczam pełnych danych osobowych ani poświadczeń. Jeżeli potrzebny jest zanonimizowany wycinek, oznaczam go jako osobny artefakt z własnym skrótem.

Skrót adresu e-mail nie musi być anonimowy: wartości z niewielkiej lub przewidywalnej przestrzeni da się odgadnąć. Minimalizacja danych nie polega więc wyłącznie na zastąpieniu ich funkcją hash.

### Korelacja nie jest atrybucją

W publicznych raportach o kampaniach mogą występować aliasy, odciski kluczy, identyfikatory kont oraz adresy kryptowalut. Współwystępowanie tych elementów nie oznacza automatycznie, że należą do jednego człowieka.

| Sygnał                                             | Siła i ograniczenie                            |
| -------------------------------------------------- | ---------------------------------------------- |
| Podobny awatar lub styl                            | Słaba przesłanka; łatwa do skopiowania         |
| Identyczny identyfikator w dwóch komunikatach      | Powiązanie tekstowe; możliwe kopiowanie        |
| Podpisy niezależnych komunikatów tym samym kluczem | Silniejsza przesłanka wspólnej kontroli klucza |
| Wspólny adres kryptowalutowy                       | Może wskazywać wspólną usługę lub pośrednika   |

Możliwe są przejęcia kont, współdzielone klucze i wspólne zasoby infrastrukturalne. Nawet potwierdzenie kontroli klucza nie ustala tożsamości osoby fizycznej. Nie próbuję identyfikować prywatnych osób na podstawie takich przesłanek. Dla ochrony organizacji zwykle ważniejsze jest ustalenie powiązania kampanii z jej zasobami.

### Hipotezy konkurencyjne

| Hipoteza            | Co mogłoby ją wspierać                          | Co mogłoby ją osłabiać                           |
| ------------------- | ----------------------------------------------- | ------------------------------------------------ |
| Nowa kompromitacja  | Niezależne anomalie w telemetrii organizacji    | Brak zgodności deklaracji z architekturą systemu |
| Recykling danych    | Zgodność z wcześniej udokumentowanym incydentem | Potwierdzone dane utworzone po starym wycieku    |
| Incydent dostawcy   | Wspólny kontekst systemu zewnętrznego           | Potwierdzenie innego źródła danych               |
| Fałszywa deklaracja | Sprzeczności i brak niezależnego potwierdzenia  | Wiarygodne dowody z systemów organizacji         |

Brak alertu nie jest dowodem braku incydentu. Może oznaczać brak retencji, pokrycia telemetrii lub właściwej detekcji. W raporcie zaznaczam, jakie źródła sprawdzono i jaki okres rzeczywiście obejmują.

## Fix - monitoring i reakcja organizacji

### Zakres monitoringu

Zaczynam od listy zasobów należących do organizacji: jej oficjalnej nazwy i wariantów, domen, publicznych systemów, zakresów IP i nazw produktów. Ustalam właścicieli zasobów, aby odróżnić rzeczywiste trafienie od przypadkowej zbieżności nazw. Dane dotyczące osób ograniczam do niezbędnego zakresu wynikającego z celu monitoringu.

```mermaid
flowchart TD
    A[Zatwierdzone źródło CTI] --> B[Normalizacja i deduplikacja]
    B --> C[Powiązanie z własnymi zasobami]
    C --> D[Ocena wiarygodności i wpływu]
    D --> E[Weryfikacja przez SOC]
    E --> F{Potwierdzony incydent?}
    F -->|Tak| G[Incident Response]
    F -->|Nie lub brak danych| H[Dalsza analiza lub monitoring]
    G --> I[Raport i działania naprawcze]
    H --> I
```

Priorytet zależy od potencjalnego wpływu i ekspozycji, nie tylko od pewności źródła. Mało wiarygodny sygnał o aktywnym dostępie do krytycznego systemu nadal może uzasadniać pilną weryfikację.

### Co sprawdzam w SOC

| Deklaracja        | Działania we własnym środowisku                                                        |
| ----------------- | -------------------------------------------------------------------------------------- |
| Dostęp do VPN     | Historia uwierzytelnień, sesje, anomalie MFA, stan kont                                |
| Logi infostealera | Alerty EDR, stan urządzenia, ekspozycja sesji i poświadczeń                            |
| Baza klientów     | Audyt dostępu do bazy, eksporty, transfery, zakres danych                              |
| Ransomware        | Alerty EDR, nieoczekiwane operacje na plikach, konta uprzywilejowane, dostępność kopii |
| Dane dostawcy     | Kontakt z właścicielem relacji, zakres usług i potwierdzenie incydentu                 |

Reset hasła nie musi unieważnić wszystkich tokenów sesyjnych. Reakcja na podejrzenie kradzieży sesji powinna uwzględniać mechanizmy unieważniania sesji, analizę urządzenia i zakres dostępu. Działania zmieniające stan systemu wykonuje właściwy zespół według procedur IR.

### Raport CTI i eskalacja

Raport ma pozwolić odbiorcy podjąć decyzję bez konieczności przeglądania przestępczych serwisów. Zawiera krótkie streszczenie, daty, źródło, oddzielone twierdzenia, ustalenia, niepewności, ocenę Admiralicji, TLP i rekomendowane działania. Wskaźniki zapisuję w postaci nieklikalnej, gdy ich otwarcie mogłoby być niebezpieczne.

```yaml
case_id: CTI-LAB-018
classification: "TLP:AMBER+STRICT"
observed_at: "2026-12-18T10:00:00Z"
asset: "example.org"
source_type: "fikcyjny alert z agregatora"
claim: "Autor deklaruje dostęp do systemu organizacji."
verified:
  - "Nazwa domeny występuje w zapisanej obserwacji."
not_verified:
  - "Istnienie dostępu"
  - "Data pozyskania poświadczeń"
  - "Tożsamość autora"
assessment: "F3"
assessment_reason: "Brak historii źródła; deklaracja możliwa, niepotwierdzona."
recommended_actions:
  - "Sprawdzić telemetrię uwierzytelniania we własnym środowisku."
  - "Zweryfikować stan wskazanego zasobu z właścicielem."
status: "pending-validation"
```

W zależności od rodzaju zdarzenia i obowiązków organizacji informację przekazuje się wewnętrznemu SOC/CSIRT, właściwemu CSIRT, CERT Polska, inspektorowi ochrony danych lub organom ścigania. Publicznym kanałem zgłoszeń CERT Polska jest https://incydent.cert.pl/.

Artykuł 33 RODO przewiduje zgłoszenie naruszenia ochrony danych osobowych organowi nadzorczemu bez zbędnej zwłoki, w miarę możliwości w ciągu 72 godzin od stwierdzenia naruszenia, chyba że jest mało prawdopodobne, aby skutkowało ryzykiem naruszenia praw lub wolności osób. Sam wpis w agregatorze nie jest automatycznie stwierdzeniem naruszenia. Nie oznacza to też, że można dowolnie odwlekać jego ocenę. Właściwe osoby powinny niezwłocznie ustalić fakty i odpowiednie obowiązki zgłoszeniowe.

## Mini-lab - defensywna analiza fikcyjnego alertu

### Scenariusz

Ćwiczenie jest samodzielne i wykorzystuje wyłącznie dane syntetyczne. Organizacja Example ma domenę example.org. Otrzymuje trzy alerty: dwa dotyczą tej samej deklaracji o wycieku, a trzeci odrębnej deklaracji o dostępie. Nie ma informacji potwierdzającej kompromitację. Zadaniem jest deduplikacja, zachowanie pochodzenia i przygotowanie kolejki analitycznej.

```python
from collections import defaultdict
from datetime import datetime
import hashlib
import json

alerts = [
    {"id": "A1", "origin": "claim-01", "source": "feed-a", "asset": "example.org", "kind": "dump", "time": "2026-12-18T08:00:00+00:00"},
    {"id": "A2", "origin": "claim-01", "source": "feed-b", "asset": "EXAMPLE.ORG", "kind": "dump", "time": "2026-12-18T09:00:00+00:00"},
    {"id": "A3", "origin": "claim-02", "source": "feed-a", "asset": "example.org", "kind": "initial-access", "time": "2026-12-18T10:00:00+00:00"},
    {"id": "A4", "origin": "claim-03", "source": "feed-a", "asset": "other.example", "kind": "dump", "time": "2026-12-18T10:00:00+00:00"},
]

owned = {"example.org"}
groups = defaultdict(list)
for alert in alerts:
    asset = alert["asset"].lower().rstrip(".")
    if asset not in owned:
        continue
    groups[(asset, alert["origin"], alert["kind"])].append(alert)

queue = []
for (asset, origin, kind), items in sorted(groups.items()):
    canonical = json.dumps(items, sort_keys=True, ensure_ascii=False).encode()
    queue.append({
        "asset": asset,
        "origin": origin,
        "kind": kind,
        "observations": len(items),
        "feeds": sorted({a["source"] for a in items}),
        "first_seen": min(items, key=lambda a: datetime.fromisoformat(a["time"]))["time"],
        "sha256": hashlib.sha256(canonical).hexdigest(),
        "confirmed_incident": False,
        "priority": "urgent-review" if kind == "initial-access" else "review",
    })

assert len(queue) == 2
assert sum(q["observations"] for q in queue) == 3
assert queue[0]["feeds"] == ["feed-a", "feed-b"]
assert all(not q["confirmed_incident"] for q in queue)
assert sum(q["priority"] == "urgent-review" for q in queue) == 1
print(json.dumps(queue, indent=2))
print("5 testów kolejki CTI: OK")
```

Wynik powinien zawierać dwie sprawy dotyczące własnej domeny, a nie trzy incydenty. Pierwsza sprawa zachowuje oba źródła dystrybucji, jednak wspólny identyfikator pierwotnego twierdzenia nie pozwala traktować ich jako niezależnego potwierdzenia.

To deterministyczna symulacja, nie produkcyjny system CTI. W rzeczywistości identyfikator pierwotnego źródła może być nieznany; deduplikacja wymaga weryfikacji, a automatyczny priorytet musi uwzględniać krytyczność zasobów.

### Zadanie dla czytelnika

1. Uruchom walidator adresu onion na syntetycznych danych.
2. Uruchom symulację kolejki i sprawdź, dlaczego drugi feed nie potwierdza incydentu.
3. Dodaj alert wskazujący inną domenę i sprawdź filtr zakresu.
4. Zapisz wynik jako artefakt, oblicz SHA-256 i zanotuj czas UTC.
5. Przygotuj raport CTI z oceną F3 lub F6 i uzasadnieniem.
6. Wypisz trzy hipotezy oraz potrzebną do ich rozstrzygnięcia telemetrię.
7. Wskaż, komu wolno przekazać raport zgodnie z wybranym TLP.

Kryterium ukończenia nie jest znalezienie sprawcy. Jest nim poprawne oddzielenie obserwacji od deklaracji, zachowanie pochodzenia informacji i zaplanowanie defensywnej weryfikacji.

## Lessons learned

- Tor chroni wybrane elementy komunikacji, ale nie usuwa ryzyka błędów aplikacyjnych i operacyjnych.
- Poprawny adres onion nie gwarantuje autentyczności deklarowanego właściciela.
- Podpis cyfrowy potwierdza związek danych z kluczem, a nie automatycznie tożsamość człowieka.
- Kilka kopii tego samego twierdzenia nie stanowi kilku niezależnych dowodów.
- Data publikacji wycieku i data powstania danych to różne informacje.
- Skala Admiralicji ocenia wiarygodność, TLP ogranicza dystrybucję, a priorytet IR wynika z ryzyka.
- Raport powinien dawać odbiorcy możliwość działania, a nie powielać marketing cyberprzestępców.

## Mini-checklist

- [ ] 1.  Określiłem pytanie badawcze i zakres zasobów.
- [ ] 2.  Korzystam z zatwierdzonych źródeł defensywnych.
- [ ] 3.  Oddzieliłem środowisko analizy od hosta i produkcji.
- [ ] 4.  Oprogramowanie środowiska jest aktualne.
- [ ] 5.  Nie otwieram nieznanych plików ani aktywnych treści.
- [ ] 6.  Nie używam ujawnionych poświadczeń.
- [ ] 7.  Nie pobieram pełnych zbiorów danych osobowych.
- [ ] 8.  Adres legalnej usługi potwierdziłem u właściciela.
- [ ] 9.  Odróżniam walidację formatu onion od autentyczności.
- [ ] 10. Zapisałem źródło i czas obserwacji UTC.
- [ ] 11. Zabezpieczyłem dopuszczalne dowody i SHA-256.
- [ ] 12. Rozdzieliłem oryginały od kopii roboczych.
- [ ] 13. Oddzieliłem deklaracje od potwierdzonych faktów.
- [ ] 14. Sprawdziłem zgodność wskazanego zasobu z zakresem.
- [ ] 15. Rozróżniłem czas publikacji od wieku danych.
- [ ] 16. Uwzględniłem możliwość recyklingu starego wycieku.
- [ ] 17. Sprawdziłem zależności między źródłami informacji.
- [ ] 18. Oceniłem wiarygodność źródła i informacji osobno.
- [ ] 19. Nie utożsamiam korelacji z atrybucją.
- [ ] 20. Zapisałem alternatywne hipotezy i ograniczenia.
- [ ] 21. Zminimalizowałem dane w raporcie.
- [ ] 22. Nadałem właściwe oznaczenie TLP.
- [ ] 23. Wskazałem działania weryfikacyjne dla SOC.
- [ ] 24. Ustaliłem ścieżkę eskalacji i właściciela sprawy.
- [ ] 25. Udokumentowałem decyzję oraz warunki aktualizacji oceny.

## Further reading

- Tor Project: https://www.torproject.org/
- Specyfikacje protokołu Tor: https://spec.torproject.org/
- Tails: https://tails.net/
- Whonix: https://www.whonix.org/
- Qubes OS: https://www.qubes-os.org/
- GnuPG: https://gnupg.org/
- KeePassXC: https://keepassxc.org/
- FIRST Traffic Light Protocol: https://www.first.org/tlp/
- Have I Been Pwned: https://haveibeenpwned.com/
- CERT Polska: https://cert.pl/

**Dobry analityk CTI nie mierzy skuteczności liczbą znalezionych ogłoszeń. Mierzy ją jakością dowodów, trafnością oceny zagrożenia i tym, czy organizacja potrafi na jego ustaleniach oprzeć właściwą reakcję.**

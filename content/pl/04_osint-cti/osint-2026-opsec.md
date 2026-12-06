---
id: osint-2026-opsec
title: "OPSEC w OSINT - jak prowadzić analizę, nie stając się jej przedmiotem"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "opsec",
    "operations-security",
    "threat-modeling",
    "identity-protection",
    "sock-puppets",
    "account-security",
    "account-recovery",
    "credential-reuse",
    "keepassxc",
    "have-i-been-pwned",
    "fingerprinting",
    "browser-fingerprinting",
    "browser-profiles",
    "cookies",
    "local-storage",
    "ip-address",
    "dns",
    "dns-leak",
    "webrtc",
    "stun",
    "ice",
    "browserleaks",
    "cover-your-tracks",
    "vpn",
    "tor",
    "tor-browser",
    "tails",
    "whonix",
    "qubes-os",
    "grapheneos",
    "sandboxing",
    "virtualization",
    "virtualbox",
    "vmware",
    "network-isolation",
    "snapshots",
    "tracking-links",
    "url-shorteners",
    "link-previews",
    "metadata",
    "exiftool",
    "mat2",
    "digital-evidence",
    "data-minimization",
    "ai-privacy",
  ]
difficulty: beginner
shortDescription: "Bezpieczeństwo operacyjne analityka OSINT: model zagrożeń, korelacja tożsamości, ślady sieciowe, izolacja środowiska, bezpieczna analiza źródeł i audyt własnych zabezpieczeń."
updatedAt: "2026-12-06"
---

# OPSEC w OSINT - jak prowadzić analizę, nie stając się jej przedmiotem

## Dlaczego piszę tę notatkę

Wyobraźmy sobie, że analizuję podejrzaną wiadomość dotyczącą zmiany numeru rachunku bankowego. Chcę dowiedzieć się, skąd pochodzi dokument, czy domena nadawcy jest wiarygodna i czy ktoś wcześniej opublikował podobne ostrzeżenie.

Kopiuję link do komunikatora, żeby zachować go na później. Otwieram dokument na prywatnym laptopie. Fragment wiadomości przekazuję do narzędzia AI, żeby szybciej uporządkować informacje.

Zanim jeszcze sformułowałem pierwszy wniosek, mogłem już ujawnić informacje o swoim środowisku, treści sprawy i zainteresowaniu konkretnym materiałem. Nawet podgląd linku może spowodować połączenie z zewnętrznym serwerem.

Właśnie dlatego OPSEC nie traktuję jako dodatku do OSINT-u. To część procesu analitycznego, którą muszę uwzględnić przed rozpoczęciem zbierania informacji.

**Mój model mentalny: nie wystarczy wiedzieć, jakie informacje mogę zdobyć o badanym podmiocie. Muszę również rozumieć, jakie informacje ujawniam podczas ich zdobywania.**

---

# OPSEC - bezpieczeństwo procesu, nie pojedynczego narzędzia

Operations Security (OPSEC) to podejście polegające na identyfikowaniu informacji istotnych dla bezpieczeństwa, rozpoznawaniu sposobów ich ujawnienia i ograniczaniu ryzyka wynikającego z takiego ujawnienia.

W OSINT nie chodzi wyłącznie o ukrycie adresu IP. Mogę mieć dobrze skonfigurowany tunel sieciowy, a mimo to przypadkowo udostępnić własne dane, zalogować się do prywatnego konta lub wysłać poufny dokument do zewnętrznej usługi.

Bezpieczeństwo operacyjne obejmuje również ochronę zgromadzonych materiałów, celu analizy i osób, których dotyczą ustalenia.

## Co chronię i przed kim

| Zasób | Przykładowy skutek ujawnienia |
| --- | --- |
| Tożsamość analityka | Powiązanie aktywności zawodowej z życiem prywatnym |
| Cel i zakres sprawy | Ujawnienie pytań, hipotez lub zainteresowania źródłem |
| Źródła i materiały | Utrata poufności dokumentów lub danych osób trzecich |
| Wyniki i metodyka | Przedwczesne ujawnienie ustaleń lub sposobu pozyskania danych |

Nie każdy obserwator ma dostęp do tych samych informacji.

| Obserwator | Co może zaobserwować |
| --- | --- |
| Operator odwiedzanej strony | Żądania HTTP, adres wyjściowy IP, nagłówki, dane sesji |
| Platformy i reklamodawcy | Identyfikatory, zachowania i informacje o przeglądarce |
| Brokerzy danych i posiadacze wycieków | Powiązania adresów e-mail, telefonów i innych identyfikatorów |
| Osoby w otoczeniu | Ekran, urządzenie, współdzielone pliki lub dostęp fizyczny |

Zanim rozpocznę analizę, ustalam, jakie informacje są potrzebne do wykonania zadania, a których ujawnienie nie przynosi żadnej korzyści. Nie zakładam, że każdy odwiedzany serwis jest wrogi. Nie zakładam również, że jest zaufany tylko dlatego, że wygląda profesjonalnie.

## Proporcjonalność zabezpieczeń

| Poziom ryzyka | Przykład | Punkt wyjścia |
| --- | --- | --- |
| Rutynowy | Analiza publicznych komunikatów | Aktualne oprogramowanie, menedżer haseł, osobny profil roboczy |
| Podwyższony | Podejrzane załączniki, wrażliwy kontekst sprawy | Dedykowane środowisko VM, ograniczony dostęp do danych hosta |
| Wysoki | Możliwe zagrożenie dla osób lub szczególnie wrażliwe materiały | Odrębne urządzenie lub system, formalna ocena ryzyka i procedura przerwania pracy |

Poziom ryzyka wynika z potencjalnych konsekwencji, nie z liczby narzędzi, które potrafię uruchomić. Wysokie ryzyko nie oznacza automatycznie, że powinienem kontynuować analizę przy użyciu bardziej skomplikowanego systemu. Czasami właściwą decyzją jest przekazanie zadania zespołowi posiadającemu odpowiednie środki ochrony.

Przykładowa karta oceny dla fikcyjnej sprawy:

```yaml
case_id: ZORZA-02
purpose: weryfikacja_autentycznosci_komunikatu
risk_level: elevated
protected_assets:
  - private_accounts
  - source_documents
  - investigation_notes
workspace: dedicated_vm
external_ai: prohibited_for_original_documents
stop_when:
  - unexpected_network_activity
  - accidental_disclosure
  - suspected_environment_compromise
```

To przykład organizacyjny, nie uniwersalny standard klasyfikacji ryzyka.

---

# Korelacja tożsamości - pojedynczy ślad nie musi wystarczyć

Adres e-mail, numer telefonu, nazwa użytkownika i zdjęcie profilowe mogą występować w różnych zbiorach danych. Każdy element osobno ma ograniczoną wartość identyfikacyjną. Ich połączenie może jednak wskazywać na wspólnego właściciela.

```text
KONTO A ---- wspólny identyfikator ---- KONTO B
   |                                      |
   +--------- publiczne dane -------------+
                     |
              możliwe powiązanie
```

Takie powiązanie jest hipotezą, a nie automatycznym dowodem tożsamości. Popularny nick może być używany przez wiele osób, a zdjęcie może zostać skopiowane. Z punktu widzenia ochrony własnych danych nie chcę jednak niepotrzebnie tworzyć takich zależności.

## Konta robocze i odzyskiwanie dostępu

Konto operacyjne to konto przeznaczone do określonej działalności analitycznej. Termin sock puppet odnosi się do konta działającego pod przybraną tożsamością; nie każde konto służbowe lub badawcze jest sock puppetem. W zwykłej pracy preferuję zatwierdzone konta organizacyjne i nie wykorzystuję cudzej tożsamości.

W audycie własnych kont sprawdzam przede wszystkim uprawnienia, właściciela, cel, sposób odzyskiwania dostępu i miejsce przechowywania poświadczeń. Konta używane w pracy nie powinny przypadkowo uzyskiwać dostępu do danych prywatnych. Przybrana tożsamość wymaga dodatkowej oceny podstawy prawnej i zasad platformy.

Odzyskiwanie dostępu to część powierzchni ataku. Jeżeli kilka usług można zresetować za pośrednictwem jednej skrzynki pocztowej, przejęcie tej skrzynki może prowadzić do przejęcia kolejnych kont. Nie oceniam bezpieczeństwa konta wyłącznie na podstawie siły jego hasła.

## Ponowne użycie danych

| Sygnał | Ryzyko |
| --- | --- |
| Powtarzające się hasło | Credential stuffing po wycieku jednej usługi |
| Wspólny adres odzyskiwania | Zależność bezpieczeństwa wielu kont od jednej skrzynki |
| Nick lub awatar | Możliwość powiązania publicznych profili |
| Godziny aktywności i styl wypowiedzi | Dodatkowe, probabilistyczne przesłanki korelacji |

Have I Been Pwned (HIBP) może pomóc w sprawdzeniu, czy własny adres pojawił się w znanych zbiorach naruszeń. Brak wyniku nie dowodzi, że dane nigdy nie wyciekły. Samo zapytanie do usługi również oznacza przekazanie jej informacji, dlatego nie wpisuję tam bez potrzeby poufnych identyfikatorów sprawy.

## KeePassXC - poświadczenia poza dziennikiem analizy

KeePassXC to lokalny menedżer haseł wykorzystujący zaszyfrowaną bazę KDBX. Pozwala przechowywać dane logowania i generować unikalne hasła.

Tworzę bazę, ustawiam silne hasło główne i opcjonalnie rozważam plik klucza przechowywany niezależnie od bazy. Każdy wpis opisuje usługę i konto, do którego mam uprawnienia. Nie wklejam haseł do raportów, screenshotów ani zwykłych plików Markdown. W dzienniku wystarczy identyfikator wpisu i informacja o wykonanej zmianie.

Wyłączam niepotrzebną synchronizację, a kopię zapasową bazy przechowuję w kontrolowanym miejscu. Zaszyfrowana baza nie chroni przed każdym zagrożeniem, zwłaszcza gdy jest odblokowana na przejętym komputerze. Utrata hasła głównego lub wymaganego pliku klucza może uniemożliwić odzyskanie danych.

---

# Ślady sieciowe i przeglądarkowe

## IP, DNS i WebRTC

| Mechanizm | Rola | Ryzyko dla prywatności |
| --- | --- | --- |
| IP | Adres używany do komunikacji sieciowej | Powiązanie połączenia z siecią wyjściową i czasem |
| DNS | Tłumaczenie nazw domen na dane potrzebne do połączenia | Ujawnienie odpytywanych nazw resolverowi |
| WebRTC | Komunikacja czasu rzeczywistego w przeglądarce | Ujawnienie informacji o dostępnych ścieżkach sieciowych |

Adres IP nie jest jednoznacznym identyfikatorem człowieka. Wiele urządzeń może korzystać ze wspólnego adresu publicznego. Mimo tego adres i znacznik czasu mogą mieć znaczenie w zestawieniu z innymi danymi.

DNS to osobna warstwa komunikacji. Fakt, że strona wyświetla oczekiwany adres wyjściowy, nie przesądza o tym, którędy przesłano zapytanie DNS. Szyfrowany DNS ogranicza widoczność zapytań dla części obserwatorów, ale wybrany resolver nadal uczestniczy w ich obsłudze.

WebRTC (Web Real-Time Communication) służy między innymi rozmowom audio i wideo. Mechanizm ICE poszukuje możliwych ścieżek połączenia; STUN pomaga ustalić adres widoczny z zewnątrz. Dostępne informacje zależą od przeglądarki, uprawnień, konfiguracji sieci i sposobu tunelowania. Nie każde użycie WebRTC oznacza wyciek rzeczywistego IP.

## Fingerprinting, cookies i local storage

Fingerprinting opiera się na zestawie cech środowiska, np. rozdzielczości, strefie czasowej, czcionkach, wersji przeglądarki i wynikach renderowania Canvas. Cookies oraz local storage pozwalają natomiast zapisywać identyfikatory i stan aplikacji.

| Mechanizm | Co zapamiętuje lub obserwuje |
| --- | --- |
| Cookie | Dane sesji lub identyfikator zapisany przez serwis |
| Local storage | Dane przechowywane przez aplikację dla danego originu |
| Fingerprint | Zestaw obserwowalnych właściwości środowiska |
| Korelacja | Zależności między sesjami, kontami i innymi sygnałami |

Wyczyszczenie cookies nie musi usunąć innych danych witryny ani zmienić odcisku przeglądarki. Tryb prywatny ogranicza część lokalnego zapisu historii, ale nie jest mechanizmem pełnej anonimowości.

## Profile przeglądarki jako warstwa higieny

Firefox udostępnia menedżer profili pod adresem `about:profiles`. Profil roboczy umożliwia oddzielenie historii, sesji i ustawień od codziennego przeglądania. Sprawdzam aktywny profil przed otwarciem materiałów i nie włączam automatycznej synchronizacji danych prywatnych do środowiska służbowego.

Profil nie stanowi bariery bezpieczeństwa na poziomie systemu operacyjnego. Jeżeli aplikacja wykorzysta podatność przeglądarki lub uzyska dostęp do plików użytkownika, sama separacja profili może nie wystarczyć.

---

# VPN, Tor i systemy izolujące - różne problemy, różne rozwiązania

VPN tworzy tunel pomiędzy urządzeniem a dostawcą usługi. Jeśli ruch jest prawidłowo kierowany przez tunel, serwis docelowy widzi adres wyjściowy VPN. Zaufanie nie znika: zmienia się podmiot uczestniczący w obsłudze połączenia. VPN nie usuwa cookies, nie zabezpiecza przed błędami logowania ani nie zastępuje HTTPS.

Tor wykorzystuje sieć przekaźników. Typowe połączenie do zwykłej strony internetowej przebiega przez węzeł wejściowy, pośredni i wyjściowy. Tor Browser dodatkowo ogranicza część mechanizmów śledzenia przeglądarkowego. Nie gwarantuje to anonimowości wobec każdego przeciwnika. Logowanie do konta identyfikującego użytkownika pozostaje ujawnieniem tożsamości wobec usługi. HTTPS nadal ma znaczenie dla ochrony treści połączenia.

## Tails

Tails to system live zaprojektowany z myślą o prywatności. Jego domyślna architektura ogranicza trwałe zapisy na lokalnym dysku i kieruje obsługiwany ruch internetowy przez Tor. Opcjonalny magazyn trwały zmienia sposób przechowywania wybranych danych. Tryb live nie usuwa śladów znajdujących się już na innych urządzeniach, usługach lub serwerach.

Wybór takiego systemu wiąże się z koniecznością sprawdzenia kompatybilności sprzętu i sposobu zabezpieczenia potrzebnych materiałów. Brak trwałego zapisu nie jest tym samym co bezpieczna archiwizacja dowodów.

## Whonix

Whonix rozdziela funkcję bramy sieciowej od stacji roboczej. W standardowej architekturze Workstation korzysta z Gateway jako pośrednika w dostępie do sieci Tor.

```text
Whonix-Workstation
        |
  sieć wirtualna
        |
Whonix-Gateway
        |
      Tor
        |
    Internet
```

Rozdzielenie funkcji ogranicza część ryzyka wynikającego z bezpośredniego dostępu stacji roboczej do internetu. Zależność od hypervisora i jego konfiguracji pozostaje. Dodanie nieprzewidzianej ścieżki sieciowej może naruszyć zakładany model izolacji. Inna maszyna wirtualna wykorzystująca bramę nie uzyskuje automatycznie wszystkich zabezpieczeń Whonix-Workstation. Dlatego nie traktuję samodzielnych modyfikacji topologii jako gotowego, zweryfikowanego rozwiązania.

## Qubes OS

Qubes OS wykorzystuje izolację zadań w domenach wirtualnych nazywanych qubes. Poszczególne aplikacje i obszary działalności mogą działać w odrębnych środowiskach. Funkcje sieciowe są oddzielone od domeny administracyjnej dom0, która standardowo nie ma dostępu do internetu.

Typowy podział obejmuje domenę obsługującą sprzęt sieciowy (`sys-net`), domenę zapory (`sys-firewall`) i domeny aplikacyjne. DisposableVM pozwala wykonywać jednorazowe zadania bez zachowywania normalnego stanu roboczego tej maszyny po jej zamknięciu. Dane wcześniej wyeksportowane lub wysłane do sieci nie znikają w ten sposób.

Wdrożenie wymaga zgodnego sprzętu z obsługą wirtualizacji, odpowiedniej ilości RAM i miejsca na dysku. 16 GB RAM jest rozsądnym punktem odniesienia z materiału, nie gwarancją wydajności każdej konfiguracji. Przed instalacją sprawdzam wymagania projektu. Wysoki poziom izolacji nie zastępuje aktualizacji ani bezpiecznego zarządzania kopiami zapasowymi.

## GrapheneOS

GrapheneOS to utwardzony system mobilny bazujący na AOSP. Wykorzystuje między innymi izolację aplikacji, mechanizmy ochrony pamięci, szyfrowanie danych i kontrolę uprawnień. Działa na urządzeniach wspieranych przez projekt; materiał wskazuje obsługiwane modele Pixel.

Oddzielny profil użytkownika pozwala ograniczyć przypadkowy dostęp aplikacji roboczych do danych prywatnych. Sandboxed Google Play umożliwia korzystanie z usług Google jako zwykłych aplikacji w sandboxie, bez przyznawania im tradycyjnych uprawnień systemowych. Nie oznacza to, że usługi przestają komunikować się z dostawcą.

System pobieram z oficjalnego źródła i stosuję procedurę weryfikacji projektu. Instaluję potrzebne aplikacje, przeglądam ich uprawnienia do kontaktów, lokalizacji i sieci oraz uwzględniam ograniczenia dostępu do schowka wynikające z systemu. Nie zakładam, że każda z tych funkcji jest dostępna jako identyczny przełącznik dla każdej aplikacji.

## Porównanie

| Rozwiązanie | Główna funkcja | Koszt wejścia | Ograniczenie |
| --- | --- | --- | --- |
| VPN | Tunelowanie ruchu | Niski | Zaufanie do dostawcy i konfiguracji |
| Tor Browser | Prywatność ruchu przeglądarkowego | Niski | Nie usuwa skutków ujawnienia danych przez użytkownika |
| Tails | Sesja live | Średni | Trwałość danych wymaga osobnego planu |
| Whonix | Rozdzielenie bramy i stacji roboczej | Średni | Zależność od wirtualizacji i konfiguracji |
| Qubes OS | Kompartmentalizacja środowiska | Wysoki | Wymagania sprzętowe i złożoność |
| GrapheneOS | Utwardzone środowisko mobilne | Średni | Ograniczona lista wspieranego sprzętu |

Koszt wejścia oznacza tutaj nakład konfiguracji i nauki, nie cenę licencji. Nie istnieje jeden system najlepszy dla każdego modelu zagrożeń.

---

# Izolacja maszyny wirtualnej

VirtualBox i VMware pozwalają uruchomić odrębny system gościa. W środowisku badawczym sprawdzam przede wszystkim ustawienia sieci, folderów współdzielonych, schowka i przeciągania plików.

| Tryb sieci | Charakterystyka |
| --- | --- |
| NAT | Gość może inicjować połączenia przez hosta; nie jest to pełna izolacja od LAN |
| Bridged | Gość funkcjonuje jako urządzenie w sieci lokalnej |
| Host-only | Komunikacja z hostem i potencjalnie innymi gośćmi w tej sieci |
| Internal | Komunikacja między maszynami w danej sieci wewnętrznej |
| Odłączona karta | Brak komunikacji przez tę kartę sieciową |

Dla nieznanych dokumentów, które nie wymagają internetu, odłączenie sieci jest prostym sposobem ograniczenia niepotrzebnych połączeń. Nie zakładam, że tryb NAT lub host-only automatycznie chroni hosta. Wyłączam zbędne integracje i aktualizuję system gościa oraz hypervisor.

Snapshot umożliwia powrót do wcześniejszego stanu maszyny. Nie jest kopią zapasową materiału dowodowego ani gwarancją usunięcia skutków działania, które wyszły poza VM. Dysk o stałym rozmiarze także nie zapewnia sam w sobie dodatkowej izolacji lub szyfrowania.

---

# Bezpieczna praca ze źródłami

## Link nie jest tylko tekstem

```text
https://example.org/notice?utm_source=newsletter&gclid=DEMO
```

Parametry UTM opisują zazwyczaj źródło lub kampanię marketingową. `gclid` i `fbclid` są przykładami identyfikatorów związanych z kliknięciami. Nie każdy parametr identyfikuje konkretną osobę, ale link może zawierać również unikalne tokeny przypisane odbiorcy.

Skracacz URL ukrywa bezpośredni adres docelowy. Rozwinięcie skrótu przez zewnętrzny serwis nie jest neutralne: operator może otrzymać pełny link, w tym zawarte w nim tokeny.

Podgląd linku w komunikatorze może wywołać żądanie przed ręcznym otwarciem strony. W zależności od aplikacji pobranie odbywa się z urządzenia użytkownika albo infrastruktury dostawcy. Nie zakładam, że adres pozostanie nieodwiedzony tylko dlatego, że jeszcze w niego nie kliknąłem.

W fikcyjnym przykładzie zapisuję oryginalny URL jako tekst w kontrolowanym dzienniku. Nie usuwam parametrów z egzemplarza dowodowego; zmodyfikowany adres jest odrębnym materiałem. Niektóre parametry są funkcjonalnie niezbędne, więc ich usuwanie może zmienić treść odpowiedzi serwera.

## Dokumenty i obrazy

PDF, DOCX oraz arkusze kalkulacyjne mogą zawierać zewnętrzne odwołania, aktywne elementy lub osadzone obiekty. To, czy aplikacja nawiąże połączenie przy otwarciu, zależy od formatu, implementacji i ustawień. Dokument nie musi być klasycznym malware, aby wywołać niepożądaną komunikację.

Nieznane pliki analizuję w dedykowanym środowisku bez prywatnych sesji i niepotrzebnego dostępu do sieci. Nie włączam makr ani zewnętrznych zasobów tylko dlatego, że dokument prosi o ich aktywację.

Metadane zdjęć i dokumentów mogą zawierać dane urządzenia, lokalizację, autora lub znaczniki czasu. Analiza metadanych nie przesądza o autentyczności pliku. Dane mogą pochodzić z szablonu albo zostać zmienione.

Przykład lokalnego odczytu metadanych własnego zdjęcia testowego:

```bash
exiftool -a -G1 -s test.jpg
exiftool -gps:all test.jpg
```

ExifTool pozwala odczytywać metadane, a MAT2 służy do ograniczania metadanych w obsługiwanych formatach. Czyszczenie wykonuję wyłącznie na kopii przeznaczonej do udostępnienia, nie na oryginale dowodowym. Usunięcie metadanych nie usuwa informacji widocznych w treści obrazu lub dokumentu.

Integralność pliku mogę udokumentować skrótem SHA-256:

```bash
# Linux
sha256sum test.jpg

# macOS
shasum -a 256 test.jpg
```

Hash pozwala porównać bajty dwóch egzemplarzy. Nie dowodzi prawdziwości obrazu, tożsamości autora ani daty wykonania zdjęcia. Komendy są przykładami do samodzielnego ćwiczenia, nie zapisem przeprowadzonego testu.

---

# AI jako dodatkowa granica zaufania

Jeśli przekazuję dokument do zewnętrznego modelu AI, jego zawartość może opuścić moje środowisko. Z perspektywy OPSEC istotne jest nie tylko to, czy model wykorzystuje dane do treningu, lecz także retencja, logowanie, dostęp operatora, podwykonawcy oraz warunki danego planu.

```text
materiał źródłowy
       |
 ocena poufności
       |
 minimalizacja danych
       |
 decyzja o dopuszczalności usługi
       |
 analiza zatwierdzonego zakresu
```

Nie przesyłam poświadczeń, kluczy API ani materiału zawierającego dane, do których dostawca nie powinien uzyskać dostępu. Przygotowując kopię do analizy, sprawdzam zarówno treść, jak i metadane. Sama zamiana nazwiska na inicjały może być niewystarczająca, jeżeli reszta dokumentu pozwala ustalić tożsamość.

Lokalne przetwarzanie może ograniczyć ujawnianie danych zewnętrznym dostawcom, ale wymaga sprawdzenia, czy aplikacja rzeczywiście działa lokalnie i czy jej integracje nie wysyłają materiałów na zewnątrz. To dodatkowe rozwinięcie modelu granic zaufania, nie gwarancja wynikająca z samego słowa „lokalny”.

---

# Walidacja własnego środowiska

## Ćwiczenie 1 - audyt własnych kont

Celem jest sprawdzenie bezpieczeństwa kont, którymi zarządzam, a nie wyszukiwanie danych obcych osób. Tworzę inwentaryzację usług, właścicieli, uprawnień, metod odzyskiwania i stanu uwierzytelniania. Weryfikuję, czy hasła są unikalne oraz czy skrzynki odzyskiwania mają odpowiednie zabezpieczenia. W razie wykrycia wycieku zmieniam zagrożone poświadczenia i sprawdzam aktywne sesje.

Przykładowy rekord z fikcyjnymi danymi:

```yaml
account_id: LAB-01
service: example.org
owner: test_team
purpose: training
credential_storage: keepassxc
password_unique: true
recovery_reviewed: true
review_status: completed
```

Rekord nie zawiera hasła ani numeru telefonu. Dane potrzebne do odzyskiwania dostępu przechowuję w odpowiednio chronionym magazynie.

## Ćwiczenie 2 - pomiar prywatności przeglądarki

Do oceny własnego środowiska można wykorzystać EFF Cover Your Tracks oraz BrowserLeaks. Pierwsze narzędzie pomaga ocenić mechanizmy śledzenia i fingerprinting, drugie oferuje testy różnych właściwości przeglądarki oraz połączenia, m.in. WebRTC. Są to zewnętrzne usługi, które same otrzymują dane testowe.

W kontrolowanym środowisku z danymi testowymi zapisuję stan początkowy, sprawdzam wynik po pojedynczej zmianie konfiguracji i dokumentuję różnicę. Wynik nie jest certyfikatem anonimowości. Test pokazuje tylko właściwości, które udało się zmierzyć w danej konfiguracji i danym momencie.

| Pole dziennika | Przykładowa wartość |
| --- | --- |
| Test | Browser fingerprint baseline |
| Środowisko | Testowa VM |
| Zakres | Canvas, cookies, DNS, WebRTC |
| Wynik | Do uzupełnienia po pomiarze |
| Ograniczenia | Wynik zależny od wersji i konfiguracji |

Nie wpisuję rzeczywistych adresów publicznych ani innych identyfikatorów środowiska do ogólnodostępnej notatki. Zrzuty wyników przechowuję w dokumentacji kontrolowanej.

---

# Co robię, kiedy zabezpieczenie zawiedzie

Pomyłka nie musi oznaczać kompromitacji całego środowiska, ale nie powinienem jej ignorować. Jeżeli podejrzany załącznik został otwarty na niewłaściwym urządzeniu albo nieplanowana usługa otrzymała poufne dane, wstrzymuję analizę i ustalam zakres zdarzenia. W razie podejrzenia kompromitacji stosuję obowiązującą procedurę reagowania na incydenty.

Zapisuję czas, wykonane działanie, potencjalnie ujawnione dane oraz informacje potrzebne do oceny skutków. Nie usuwam bezmyślnie logów ani materiałów, które mogą być potrzebne zespołowi IR. Jeżeli ujawniono poświadczenia, ich unieważnienie lub zmiana może być konieczna. Sama zmiana konfiguracji nie cofa informacji, które wcześniej trafiły do zewnętrznego odbiorcy.

To praktyczne rozwinięcie zasady dyscypliny operacyjnej: procedura ma obejmować również sytuacje, w których coś poszło niezgodnie z planem.

---

# Lessons learned - błędy, których chcę unikać

| Błąd | Co robię zamiast tego |
| --- | --- |
| Wybieram narzędzie przed oceną ryzyka | Najpierw określam zasoby, obserwatorów i konsekwencje |
| VPN traktuję jako pełną anonimowość | Rozróżniam tunelowanie od bezpieczeństwa kont i aplikacji |
| NAT uznaję za odcięcie od hosta | Weryfikuję faktyczne granice sieci |
| Hasła zapisuję w dzienniku | Używam menedżera poświadczeń |
| Podgląd linku traktuję jako pasywny tekst | Uwzględniam możliwość automatycznych żądań |
| Czyszczę oryginalny dokument | Zachowuję oryginał, pracuję na kopii |
| Wysyłam cały materiał do AI | Oceniam poufność i ograniczam zakres danych |
| Dobry wynik testera uznaję za gwarancję | Dokumentuję, co rzeczywiście sprawdzono |

---

# Mini-checklista OPSEC

## Przed rozpoczęciem

- [ ] Zdefiniowałem cel i zakres analizy.
- [ ] Określiłem chronione zasoby oraz poziom ryzyka.
- [ ] Wiem, które środowisko jest przeznaczone do zadania.
- [ ] Sprawdziłem aktualizacje systemu i narzędzi.
- [ ] Zweryfikowałem ustawienia sieci oraz niepotrzebne integracje VM.
- [ ] Sprawdziłem uprawnienia, poświadczenia i odzyskiwanie kont roboczych.
- [ ] Ustaliłem, gdzie zapisuję materiały i kopie zapasowe.
- [ ] Wiem, kiedy muszę przerwać analizę.

## Podczas pracy

- [ ] Nie mieszam danych i sesji prywatnych z roboczymi.
- [ ] Uwzględniam zewnętrzne zasoby, przekierowania i automatyczne podglądy.
- [ ] Nie otwieram nieznanych załączników w prywatnym środowisku.
- [ ] Zachowuję oryginały dowodowe i pracuję na kopiach.
- [ ] Nie przekazuję poufnych materiałów do niezatwierdzonych usług AI.
- [ ] Dokumentuję istotne zmiany i nieoczekiwane zdarzenia.

## Po zakończeniu

- [ ] Zachowałem wymagane materiały w kontrolowanym magazynie.
- [ ] Sprawdziłem, czy raport nie ujawnia zbędnych danych.
- [ ] Zabezpieczyłem dziennik i poświadczenia.
- [ ] Oceniłem ewentualne incydenty i przekazałem je zgodnie z procedurą.
- [ ] Zakończyłem pracę środowiska zgodnie z zasadami retencji.

---

# Narzędzia i dokumentacja do samodzielnej nauki

| Narzędzie | Oficjalny punkt startowy |
| --- | --- |
| KeePassXC | https://keepassxc.org/ |
| Have I Been Pwned | https://haveibeenpwned.com/ |
| Firefox | https://support.mozilla.org/ |
| BrowserLeaks | https://browserleaks.com/ |
| EFF Cover Your Tracks | https://coveryourtracks.eff.org/ |
| Tor Project | https://www.torproject.org/ |
| Tails | https://tails.net/ |
| Whonix | https://www.whonix.org/ |
| Qubes OS | https://www.qubes-os.org/ |
| GrapheneOS | https://grapheneos.org/ |
| VirtualBox | https://www.virtualbox.org/ |
| ExifTool | https://exiftool.org/ |
| MAT2 | https://0xacab.org/jvoisin/mat2 |

Adresy są punktami startowymi do dokumentacji, nie wynikiem bieżących testów dostępności. Wymagania sprzętowe, nazwy opcji, wspierane wersje i polityki usług mogą się zmieniać.

---

# Co zabieram z tej notatki

OPSEC opiera się na trzech rzeczach: proporcjonalności zabezpieczeń, kontrolowaniu granic między środowiskami i konsekwentnym przestrzeganiu procedur. Narzędzia pomagają realizować te zasady, ale same nie podejmują za mnie decyzji o tym, jakie dane mogę ujawnić.

Nie oceniam swojego bezpieczeństwa po liczbie zainstalowanych systemów ani po pojedynczym wyniku testu przeglądarki. Oceniam je po tym, czy rozumiem przepływ informacji i potrafię rozpoznać sytuację, w której moje założenia przestały obowiązywać.

**Dobry analityk OSINT nie tylko potrafi znaleźć ślady. Rozumie również konsekwencje pozostawiania własnych.**

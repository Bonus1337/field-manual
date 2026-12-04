---
id: osint-2026-lab
title: "Laboratorium OSINT - izolacja środowiska, OPSEC i ochrona dowodów"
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
    "fingerprinting",
    "virtualization",
    "virtualbox",
    "vmware",
    "wsl",
    "network-isolation",
    "snapshots",
    "digital-evidence",
    "metadata",
    "exiftool",
    "mat2",
    "sha256",
    "keepassxc",
    "veracrypt",
  ]
difficulty: beginner
shortDescription: "Jak zbudować odseparowane środowisko OSINT, ograniczyć ujawnianie danych, bezpiecznie pracować z materiałami i zachować integralność dowodów."
updatedAt: "2026-12-04"
---

# Laboratorium OSINT - izolacja środowiska, OPSEC i ochrona dowodów

## Dlaczego piszę tę notatkę

Wyobraźmy sobie, że analizuję podejrzany e-mail. Pobieram załącznik, otwieram stronę wskazaną w wiadomości, sprawdzam metadane dokumentu i zapisuję wyniki. Wszystko robię na tym samym komputerze, na którym mam prywatną pocztę, zapisane hasła i dostęp do dokumentów służbowych.

Z perspektywy analityka zebrałem materiał. Z perspektywy bezpieczeństwa właśnie połączyłem potencjalnie niebezpieczne źródło z całym swoim środowiskiem pracy.

Nawet zwykłe otwarcie strony może ujawnić informacje o mojej przeglądarce. Dokument może zawierać odwołanie do zewnętrznego zasobu, a wykonanie kopii pliku bez zapisania jego pochodzenia utrudni późniejsze odtworzenie ustaleń.

Chcę zbudować środowisko, w którym pomyłka nie oznacza automatycznie narażenia prywatnych danych, a zakończenie sprawy nie wymaga czyszczenia całego komputera.

**Mój model mentalny: laboratorium OSINT ma chronić analityka, jego środowisko i materiał dowodowy. Nie jest narzędziem gwarantującym anonimowość.**

---

# Model zagrożeń - zanim wybiorę narzędzia

OPSEC (Operations Security) to w tym kontekście świadoma kontrola informacji ujawnianych podczas pracy. Zanim utworzę maszynę wirtualną, określam, jakie dane i zasoby chcę chronić.

| Zasób                           | Przykładowe zagrożenie                      | Mechanizm ochrony                      |
| ------------------------------- | ------------------------------------------- | -------------------------------------- |
| Prywatna tożsamość analityka    | Korelacja sesji, kont i danych przeglądarki | Rozdzielenie środowisk pracy           |
| Host i prywatne pliki           | Malware, dostęp przez foldery współdzielone | Izolacja VM, ograniczenie integracji   |
| Materiał dowodowy               | Przypadkowa modyfikacja lub usunięcie       | Oryginał, kopia robocza, SHA-256       |
| Poufność sprawy                 | Wyciek metadanych lub zapytań               | Kontrola przepływu danych, szyfrowanie |
| Informacja o otwarciu dokumentu | Canarytoken lub zewnętrzny zasób            | Analiza offline                        |

Canarytoken jest znacznikiem, którego użycie może wygenerować powiadomienie. Przykładowo dokument odwołujący się do zewnętrznego zasobu może ujawnić moment jego otwarcia. Nie musi to oznaczać wykonania złośliwego kodu.

Rozróżniam więc trzy problemy: kto widzi moje działania, do czego może uzyskać dostęp pobrany materiał i czy potrafię później udowodnić integralność własnych ustaleń.

---

# Fingerprinting - usunięcie cookies nie usuwa wszystkich śladów

Przeglądarka udostępnia stronom wiele informacji potrzebnych do prawidłowego działania aplikacji. Zestawienie tych właściwości może umożliwiać rozpoznawanie środowiska pomimo braku zalogowanego konta.

| Cecha                          | Co opisuje                                                 |
| ------------------------------ | ---------------------------------------------------------- |
| User-Agent                     | Rodzinę przeglądarki i informacje o systemie               |
| Język i strefa czasowa         | Ustawienia regionalne                                      |
| Rozdzielczość i głębia kolorów | Właściwości ekranu                                         |
| Czcionki                       | Dostępne zasoby środowiska                                 |
| Canvas i WebGL                 | Charakterystykę renderowania grafiki                       |
| Audio                          | Właściwości przetwarzania dźwięku                          |
| Rozszerzenia                   | Potencjalnie obserwowalne zmiany zachowania przeglądarki   |
| Adres IP                       | Sieciowy punkt wyjścia, niezależny od odcisku przeglądarki |

Fingerprint nie jest pewnym identyfikatorem konkretnej osoby. Może się zmieniać, a wiele osób może mieć podobne konfiguracje. Mimo to korelacja kilku cech pozwala łączyć sesje z określonym prawdopodobieństwem.

Tryb incognito ogranicza utrwalanie części danych lokalnie, ale nie ukrywa automatycznie adresu IP ani właściwości urządzenia przed odwiedzaną stroną. VPN zmienia sieciowy punkt wyjścia, ale sam w sobie nie usuwa fingerprintu.

## Mechanizmy ochrony prywatności

Firefox udostępnia ustawienie `privacy.resistFingerprinting` w `about:config`. Tor Browser stosuje mechanizmy ograniczające różnice między użytkownikami. Żadne z tych rozwiązań nie daje gwarancji nierozpoznawalności.

Do poznania danych ujawnianych przez własną przeglądarkę przydają się Cover Your Tracks, AmIUnique i BrowserLeaks. Testuję na środowisku testowym, pamiętając, że operator testera również otrzymuje dane z przeglądarki. Nie instaluję przypadkowych rozszerzeń tylko dlatego, że deklarują ochronę prywatności.

---

# Profile przeglądarki - separacja danych aplikacji

| Co rozdziela osobny profil | Czego sam profil nie rozdziela |
| -------------------------- | ------------------------------ |
| Cookies i sesje            | Adresu IP                      |
| Zalogowane konta           | Sprzętu i systemu operacyjnego |
| Historię i zakładki        | Plików dostępnych dla systemu  |
| Ustawienia i rozszerzenia  | Pozostałych aplikacji hosta    |

W Firefoksie otwieram `about:profiles`, tworzę nowy profil, np. `sprawa-A`, i uruchamiam go w osobnym oknie. Inny motyw pomaga rozpoznać, w którym profilu pracuję.

Przykład uruchomienia z terminala, jeżeli Firefox jest dostępny w PATH:

```bash
firefox -P sprawa-A -no-remote
```

Rozszerzenie Multi-Account Containers pozwala dodatkowo rozdzielać konteksty sesji wewnątrz jednego profilu. Kontener przeglądarki nie jest jednak kontenerem systemowym ani maszyną wirtualną.

**Profil porządkuje pracę. VM ogranicza dostęp do pozostałego środowiska. To dwie różne warstwy ochrony.**

---

# Wirtualizacja - gdzie przebiega granica zaufania

Maszyna wirtualna (VM) posiada własny system operacyjny oraz wirtualne zasoby: procesor, pamięć, dysk i kartę sieciową. Hypervisor zarządza tymi zasobami i izolacją gości.

| Typ hypervisora | Charakterystyka                                                                     | Przykłady                      |
| --------------- | ----------------------------------------------------------------------------------- | ------------------------------ |
| Typ 1           | Warstwa wirtualizacji działająca bezpośrednio na sprzęcie lub zintegrowana z jądrem | ESXi, Hyper-V, KVM             |
| Typ 2           | Wirtualizacja uruchamiana w środowisku systemu hosta                                | VirtualBox, VMware Workstation |

Klasyfikacja jest uproszczona, szczególnie w przypadku KVM i rozwiązań korzystających z mechanizmów wirtualizacji systemu hosta. Dla mojego labu ważniejsza jest konfiguracja granic dostępu niż sama etykieta typu hypervisora.

## Windows i macOS

| Platforma | Rozwiązanie        | Uwagi                                                 |
| --------- | ------------------ | ----------------------------------------------------- |
| Windows   | VMware Workstation | Klasyczne środowisko do pracy z VM                    |
| Windows   | VirtualBox         | Elastyczna konfiguracja sieci i snapshotów            |
| Windows   | Hyper-V            | Rozwiązanie dostępne w odpowiednich edycjach Windows  |
| macOS     | VMware Fusion      | Wirtualizacja z uwzględnieniem architektury procesora |
| macOS     | VirtualBox         | Obsługa gości zależy od architektury i wersji         |
| macOS     | UTM                | Wirtualizacja ARM i emulacja innych architektur       |
| macOS     | Parallels Desktop  | Komercyjna alternatywa                                |

Na Apple Silicon wybieram obrazy ARM64, np. Debian lub Ubuntu arm64. Obraz x86-64 wymaga emulacji, jeśli narzędzie ją obsługuje. Emulacja może być znacznie wolniejsza od natywnej wirtualizacji. Na Macu z Intelem typowym wyborem pozostaje obraz x86-64.

Nie przywiązuję architektury labu do konkretnej wersji produktu ani cennika. Warunki licencyjne, funkcje i dostępność klonowania mogą się zmieniać.

## Co osłabia izolację

| Integracja                     | Ryzyko                                                   |
| ------------------------------ | -------------------------------------------------------- |
| Shared Clipboard               | Przeniesienie treści między hostem a gościem             |
| Drag and Drop                  | Niekontrolowany transfer plików                          |
| Shared Folders                 | Dostęp gościa do danych hosta                            |
| Guest Additions / VMware Tools | Dodatkowe komponenty i powierzchnia ataku                |
| Sieć                           | Możliwość komunikacji z hostem, LAN lub internetem       |
| VM escape                      | Wykorzystanie błędu pozwalającego przekroczyć granicę VM |

Wyłączam zbędne integracje i aktualizuję hypervisor. Sam fakt uruchomienia pliku w VM nie przesądza o bezpieczeństwie hosta. Maszyna wirtualna może też być rozpoznawana przez aplikacje i złośliwe oprogramowanie.

---

# WSL 2 - wygodny Linux, ale nie środowisko do ryzykownych plików

WSL 2 pozwala uruchamiać środowisko Linux w Windows z wykorzystaniem wirtualizacji. Jest przydatny do lokalnego przetwarzania danych, skryptów i narzędzi CLI.

```powershell
wsl --install
wsl --list --online
wsl --install -d Debian
wsl -l -v
wsl --update
```

Instalacja wymaga odpowiedniej wersji Windows i aktywnej wirtualizacji sprzętowej. Po pierwszej instalacji może być konieczny restart. Polecenie `wsl -l -v` pozwala sprawdzić, czy dystrybucja korzysta z WSL 2.

## Eksport i import środowiska

```powershell
wsl --export Debian baza.tar
wsl --import sprawa-A C:\wsl\sprawa-A baza.tar --version 2
```

Eksport daje kopię systemu plików dystrybucji, którą mogę wykorzystać jako punkt wyjścia dla kolejnego środowiska. Nie jest to snapshot działającej maszyny z pełnym stanem pamięci.

```powershell
wsl --unregister sprawa-A
```

`--unregister` usuwa dystrybucję wraz z jej danymi. Przed wykonaniem polecenia zabezpieczam potrzebne materiały.

## Ograniczenie integracji z Windowsem

W domyślnej konfiguracji WSL może udostępniać dyski Windows w `/mnt/c`, uruchamiać programy hosta oraz korzystać z integracji sieciowej i GUI.

Przykładowy plik `/etc/wsl.conf`:

```ini
[automount]
enabled=false

[interop]
enabled=false
appendWindowsPath=false
```

Następnie w PowerShell:

```powershell
wsl --shutdown
```

Te ustawienia ograniczają część integracji, ale nie czynią WSL odpowiednikiem niezależnego labu malware. Nieznane, potencjalnie niebezpieczne pliki analizuję w dedykowanej VM o odpowiednio ograniczonej komunikacji.

---

# Architektura laboratorium

```text
HOST - prywatne środowisko
  |
  +-- HYPERVISOR
       |
       +-- VM bazowa
       |    czysty system, narzędzia, snapshot
       |    brak pracy na materiałach sprawy
       |
       +-- VM robocza (klon)
       |    analiza jawnych źródeł i dokumentacja
       |    kontrolowane połączenie sieciowe
       |
       +-- VM do ryzykownych materiałów
            brak współdzielonych folderów i schowka
            domyślnie odłączona sieć
            środowisko jednorazowe
```

VM bazowa jest punktem odniesienia. Aktualizuję system, instaluję sprawdzone narzędzia i zapisuję czysty stan. Nie zapisuję w niej materiałów spraw ani aktywnych sesji użytkowników.

Klon roboczy służy do zwykłej analizy. Ryzykowne materiały trafiają do oddzielnego środowiska. Nie przenoszę podejrzanego pliku bezpośrednio z VM do prywatnego katalogu dokumentów.

## Snapshot, klon i backup

| Mechanizm    | Zastosowanie                             | Ograniczenie                                     |
| ------------ | ---------------------------------------- | ------------------------------------------------ |
| Snapshot     | Powrót do zapisanego stanu VM            | Zależy od plików maszyny i nie zastępuje backupu |
| Full clone   | Niezależna kopia VM                      | Większe zapotrzebowanie na dysk                  |
| Linked clone | Kopia korzystająca z dysku bazowego      | Zależność od oryginalnego środowiska             |
| Backup       | Odtworzenie danych po utracie środowiska | Wymaga osobnego przechowywania i weryfikacji     |

Jeżeli cofnę snapshot po zakończeniu analizy, mogę utracić również jej wyniki. Najpierw zabezpieczam potrzebne dowody i notatki. Preferuję pełne klony dla dłuższych spraw.

---

# Sieć w VM - NAT nie oznacza pełnej izolacji

| Tryb            | Komunikacja                                                       | Zastosowanie                                          |
| --------------- | ----------------------------------------------------------------- | ----------------------------------------------------- |
| NAT             | Gość wychodzi do sieci przez mechanizm translacji                 | Zwykłe przeglądanie stron                             |
| Bridged         | Gość funkcjonuje jako urządzenie w LAN                            | Zadania wymagające bezpośredniej komunikacji lokalnej |
| Host-only       | Gość komunikuje się z hostem i potencjalnie innymi VM w tej sieci | Kontrolowana komunikacja lokalna                      |
| Internal        | Komunikacja pomiędzy VM w wydzielonej sieci                       | Zamknięte ćwiczenia wielomaszynowe                    |
| Odłączona karta | Brak komunikacji przez tę kartę                                   | Lokalna analiza nieznanych plików                     |

Nazwy i szczegóły trybów zależą od hypervisora. NAT zwykle ogranicza niezamówione połączenia przychodzące, ale nie uniemożliwia gościowi inicjowania połączeń z siecią lokalną. Host-only nie jest pełnym odseparowaniem od hosta.

VPN na hoście i VPN w gościu mają różny zakres działania. O tym, jaki ruch rzeczywiście przechodzi przez tunel, decydują trasy, DNS i konfiguracja klienta. Nie zakładam, że sama ikona aktywnego VPN potwierdza objęcie całego ruchu tunelem.

Do ćwiczeń z plikami, które nie wymagają internetu, najprostszą granicą jest odłączenie wszystkich kart sieciowych VM i wyłączenie pozostałych kanałów integracji.

---

# Buduję własne laboratorium

## VirtualBox

1. Tworzę VM z obrazem instalacyjnym Linuxa odpowiednim dla procesora. Na początek przydzielam 4 GB RAM i 40 GB dysku.
2. Konfiguruję NAT na czas aktualizacji i instalacji narzędzi.
3. W ustawieniach General / Advanced wyłączam Shared Clipboard i Drag and Drop.
4. W Shared Folders usuwam niepotrzebne udziały.
5. Aktualizuję system i ograniczam zbędne usługi.
6. Tworzę snapshot `czysty`.
7. Tworzę pełny klon i sprawdzam ustawienia integracji oraz sieci przed pracą.

## VMware Workstation / Fusion

Tworzę VM z obrazu ISO, przydzielam zasoby, ustawiam Network Adapter i wyłączam funkcje kopiowania, przeciągania oraz współdzielonych folderów w opcjach izolacji gościa. Następnie zapisuję czysty snapshot i przygotowuję niezależną kopię roboczą, jeśli używana wersja obsługuje pełne klonowanie.

Nazwy i dostępność opcji mogą różnić się między produktami i wydaniami. Nie traktuję ścieżek menu jako uniwersalnych.

---

# Narzędzia - każde ma konkretną rolę

| Zadanie                | Narzędzia                                 |
| ---------------------- | ----------------------------------------- |
| Odczyt metadanych      | ExifTool                                  |
| Czyszczenie kopii      | MAT2                                      |
| Integralność           | sha256sum, hashdeep, Get-FileHash         |
| Archiwizacja WWW       | SingleFile, ArchiveBox, Wayback Machine   |
| Notatki                | Obsidian, CherryTree, Joplin              |
| Zrzuty ekranu          | Flameshot, Greenshot, narzędzia systemowe |
| Przechowywanie haseł   | KeePassXC                                 |
| Szyfrowanie materiałów | VeraCrypt, Cryptomator                    |
| Kontrola połączeń      | WireGuard, OpenVPN, Tor Browser           |

Nie instaluję wszystkich narzędzi z listy. Wybieram minimalny zestaw, który pozwala mi pozyskać materiał, udokumentować jego pochodzenie, przeprowadzić analizę i zachować wynik.

---

# Metadane - odczyt i przygotowanie kopii do udostępnienia

## ExifTool

```bash
exiftool foto.jpg
exiftool -gps:all foto.jpg
exiftool -r -csv katalog > meta.csv
```

Pierwsze polecenie odczytuje metadane, drugie ogranicza wynik do grupy GPS, a trzecie eksportuje dane z katalogu do CSV. Metadane mogą zawierać daty, informacje o urządzeniu, współrzędne lub dane aplikacji. Ich obecność nie dowodzi automatycznie prawdziwości zapisanych wartości.

Jeżeli przygotowuję kopię JPEG do publikacji:

```bash
cp foto.jpg kopia.jpg
exiftool -all= kopia.jpg
exiftool kopia.jpg
```

ExifTool może zachować kopię zapasową `kopia.jpg_original`. Nie udostępniam jej razem z oczyszczonym plikiem. Usuwanie tagów nie usuwa danych widocznych w obrazie ani wszystkich możliwych śladów w innych formatach plików.

## MAT2

```bash
mat2 --show plik.pdf
mat2 plik.pdf
mat2 --show plik.cleaned.pdf
```

MAT2 tworzy oczyszczoną wersję obsługiwanego pliku. Porównuję jej wygląd i metadane z oryginałem. Oczyszczona kopia jest pochodną materiału, nie zastępuje dowodu źródłowego.

**Oryginał służy do zachowania dowodu. Kopia robocza służy do analizy. Kopia oczyszczona służy do udostępniania.**

---

# Hashowanie - co naprawdę potwierdza SHA-256

Hash jest skrótem obliczonym z zawartości pliku. Pozwala sprawdzić, czy późniejsza kopia ma tę samą zawartość bajtową co wcześniej zahashowany materiał, pod warunkiem że mogę zaufać zapisanemu skrótowi.

Linux:

```bash
sha256sum plik.pdf > plik.pdf.sha256
sha256sum -c plik.pdf.sha256
```

macOS:

```bash
shasum -a 256 plik.pdf > plik.pdf.sha256
shasum -a 256 -c plik.pdf.sha256
```

PowerShell:

```powershell
Get-FileHash plik.pdf -Algorithm SHA256
```

Wiele plików z użyciem hashdeep:

```bash
hashdeep -r -c sha256 katalog > hashe.txt
```

Hash nie dowodzi, kto stworzył dokument, kiedy faktycznie powstał ani czy jego treść jest prawdziwa. Nie zastępuje też rejestru pochodzenia materiału. Jeżeli ktoś może podmienić zarówno plik, jak i zapisany skrót, sama zgodność nie wystarcza.

Przykładowy rekord dowodowy (wartości do uzupełnienia):

```yaml
case_id: ZORZA-02
evidence_id: E001
source: "https://example.org/notice.pdf"
acquired_at_utc: "YYYY-MM-DDTHH:MM:SSZ"
filename: notice.pdf
sha256: "<obliczony_skrót>"
method: browser_download
notes: "Oryginał zachowany, analiza na kopii roboczej."
```

Po modyfikacji kopii obliczam nowy hash. Różnica skrótów po usunięciu metadanych jest oczekiwanym wynikiem, nie dowodem naruszenia oryginału.

---

# Archiwizacja stron - link nie jest dowodem stanu strony

Strona może zostać zmieniona między rozpoczęciem analizy a przygotowaniem raportu. Dlatego zachowuję lokalną kopię, datę pozyskania i adres źródłowy.

| Narzędzie       | Zastosowanie                                          |
| --------------- | ----------------------------------------------------- |
| SingleFile      | Zapis strony do lokalnego pliku HTML                  |
| ArchiveBox      | Lokalna organizacja archiwum stron                    |
| Wayback Machine | Dostęp do zewnętrznych archiwów i zapis jawnych stron |

```bash
archivebox add 'https://example.org'
```

Zapis publicznej strony na żądanie:

```text
https://web.archive.org/save/https://example.org
```

Zewnętrzne archiwum otrzymuje adres zapisywanej strony. Nie przekazuję tam prywatnych paneli, linków zawierających tokeny dostępu ani poufnych materiałów. Lokalny zapis HTML może nie zachować wszystkich elementów dynamicznych i nie musi być bezpieczny do ponownego otwarcia online.

Zrzut ekranu uzupełniam adresem i czasem UTC. Hash zapisanej kopii pomaga wykryć późniejsze zmiany, lecz nie potwierdza autentyczności treści na serwerze.

---

# Przechowywanie haseł i materiałów

## KeePassXC

Tworzę lokalną zaszyfrowaną bazę `.kdbx` przeznaczoną do pracy nad sprawą. Ustawiam długą frazę hasłową i korzystam z generatora unikalnych haseł. Opcjonalny plik klucza przechowuję oddzielnie i uwzględniam go w planie odtworzenia dostępu.

W bazie zapisuję tylko potrzebne dane kont. Nie umieszczam haseł w zwykłych notatkach, skryptach ani publicznym repozytorium.

## VeraCrypt

Kontener VeraCrypt przechowuje zaszyfrowane dane, a po zamontowaniu zachowuje się jak dostępny systemowi dysk.

1. Wybieram Create Volume i tworzenie zaszyfrowanego kontenera plikowego.
2. Wybieram standardowy wolumin oraz lokalizację, np. `sprawa-A.hc`.
3. Ustawiam rozmiar, parametry szyfrowania (np. AES) i długą frazę hasłową.
4. Kończę tworzenie kontenera, wykonując czynności wymagane przez kreator.
5. Montuję kontener na czas pracy, a po zakończeniu odmontowuję go.

Szyfrowanie chroni dane w stanie zamkniętym. Zamontowany kontener może być dostępny dla procesów mających odpowiednie uprawnienia. Nie montuję magazynu wszystkich spraw w VM przeznaczonej do ryzykownych plików. Backup zaszyfrowanego magazynu przechowuję oddzielnie.

---

# Praktyka - dwa kontrolowane ćwiczenia

## Ćwiczenie 1: czy mój lab rzeczywiście rozdziela środowiska?

Tworzę bazową VM, instaluję system, wykonuję aktualizacje i konfiguruję pełny klon. Na hoście i w gościu sprawdzam adresy interfejsów oraz konfigurację tras. Przykładowe polecenia w Linuxie:

```bash
ip addr
ip route
```

Porównuję adres prywatny z publicznym, korzystając w razie potrzeby z zaufanej usługi sprawdzającej adres IP. W NAT różne adresy prywatne mogą nadal prowadzić do tego samego publicznego adresu wyjściowego.

Sprawdzam na nieszkodliwym tekście i pliku testowym, czy schowek, przeciąganie i foldery współdzielone są wyłączone. Następnie odłączam kartę sieciową i weryfikuję brak aktywnej trasy do internetu. Nie używam prawdziwego malware do sprawdzania podstawowej konfiguracji.

## Ćwiczenie 2: czy potrafię zachować oryginał?

Na własnym zdjęciu testowym wykonuję:

```bash
mkdir -p evidence working
cp foto.jpg evidence/foto.jpg
sha256sum evidence/foto.jpg > evidence.sha256
cp evidence/foto.jpg working/foto.jpg
exiftool working/foto.jpg
mat2 working/foto.jpg
sha256sum working/foto.cleaned.jpg
sha256sum -c evidence.sha256
```

Oczekiwany rezultat: oryginał przechodzi weryfikację, a kopia oczyszczona jest oddzielnym artefaktem. Sprawdzam metadane i wygląd obu wersji. Na macOS zastępuję `sha256sum` przez `shasum -a 256`.

Ćwiczenie pozwala sprawdzić proces bez narażania danych z rzeczywistej sprawy. Polecenia są przykładami do samodzielnego wykonania, nie zapisem przeprowadzonego testu.

---

# Dobieram środowisko do ryzyka

| Scenariusz                         | Proponowany setup                                       |
| ---------------------------------- | ------------------------------------------------------- |
| Szybkie sprawdzenie jawnego źródła | VM robocza z NAT i czystym punktem powrotu              |
| Dłuższa analiza                    | Dedykowany pełny klon, notatki i osobny profil          |
| Podejrzany dokument                | Oddzielna VM bez sieci i zbędnych integracji            |
| Ćwiczenie komunikacji kilku VM     | Wydzielona sieć Internal bez połączenia z produkcją     |
| Udostępnienie materiału            | Sprawdzona kopia pochodna, kontrola metadanych i treści |

Nie każda analiza wymaga rozbudowanego środowiska. Poziom izolacji dobieram do możliwych konsekwencji błędu, a nie do liczby zainstalowanych narzędzi.

# Najczęstsze błędy

- Utożsamianie incognito, VPN lub profilu przeglądarki z pełną anonimowością.
- Pozostawienie współdzielonego schowka i folderów w VM do analizy plików.
- Traktowanie NAT jako zapory uniemożliwiającej dostęp do LAN.
- Używanie WSL jako pełnego sandboxa dla nieznanego kodu.
- Praca bezpośrednio w VM bazowej.
- Cofanie snapshotu przed zabezpieczeniem wyników.
- Czyszczenie metadanych oryginału dowodowego.
- Przekazywanie poufnych adresów i dokumentów publicznym usługom.
- Traktowanie zgodnego hasha jako dowodu prawdziwości informacji.
- Przechowywanie dowodów wyłącznie w jednorazowym środowisku.

# Mini-checklista

## Przed rozpoczęciem

- [ ] Określiłem ryzyko, zasoby i potrzebny poziom izolacji.
- [ ] Używam aktualnego hypervisora i systemu gościa.
- [ ] Pracuję na klonie, nie na bazowej VM.
- [ ] Sprawdziłem sieć, schowek i foldery współdzielone.
- [ ] Mam miejsce na bezpieczne przechowanie dowodów.

## W trakcie analizy

- [ ] Zapisuję źródło, czas pozyskania i SHA-256 materiału.
- [ ] Analizuję kopię zamiast modyfikować oryginał.
- [ ] Nie otwieram ryzykownych plików na hoście.
- [ ] Kontroluję, jakie dane przekazuję zewnętrznym usługom.

## Po zakończeniu

- [ ] Weryfikuję integralność oryginałów.
- [ ] Sprawdzam kopie przeznaczone do udostępnienia.
- [ ] Zabezpieczam notatki, dowody i kopie zapasowe.
- [ ] Odmontowuję zaszyfrowane kontenery.
- [ ] Dopiero potem usuwam lub przywracam środowisko robocze.

# Mój mentalny skrót

```text
CO CHRONIĘ?
  -> Co może ujawnić moje środowisko?
  -> Gdzie przebiega granica zaufania?
  -> Czy materiał potrzebuje dostępu do sieci?
  -> Czy zachowałem oryginał i jego pochodzenie?
  -> Czy mogę odtworzyć wynik po usunięciu VM?
```

# Jedno zdanie, które chcę zapamiętać

**Dobrze przygotowane laboratorium OSINT pozwala mi badać materiał bez niepotrzebnego narażania własnego środowiska i zakończyć analizę bez utraty dowodów.**

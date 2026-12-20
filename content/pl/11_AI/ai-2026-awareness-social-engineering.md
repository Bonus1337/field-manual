---
id: ai-2026-awareness-social-engineering
title: "AI Awareness – jak sztuczna inteligencja atakuje człowieka"
team: red-blue
domain: ai
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "ai-awareness",
    "social-engineering",
    "deepfake",
    "synthetic-media",
    "voice-cloning",
    "face-swap",
    "identity-verification",
    "liveness",
    "replay-attack",
    "c2pa",
    "content-credentials",
    "synthid",
    "perth",
    "watermarking",
    "metadata",
    "exiftool",
    "sha256",
    "digital-evidence",
    "osint",
    "bec",
    "ceo-fraud",
    "phishing",
    "spear-phishing",
    "vishing",
    "smishing",
    "clickfix",
    "aitm",
    "device-code-phishing",
    "oauth",
    "email-security",
    "spf",
    "dkim",
    "dmarc",
    "typosquatting",
    "homoglyph",
    "dnstwist",
    "iban",
    "fraud",
    "disinformation",
    "misinformation",
    "fact-checking",
    "sift",
    "shadow-ai",
    "dlp",
    "casb",
    "microsoft-purview",
    "defender",
    "entra-id",
    "kql",
    "soc",
    "incident-response",
    "mfa",
    "fido2",
    "passkeys",
    "temporary-access-pass",
    "helpdesk-security",
    "callback",
    "out-of-band-verification",
    "maker-checker",
    "four-eyes-principle",
    "security-awareness",
    "phishing-simulation",
    "gophish",
    "human-risk",
    "python",
    "secure-by-design",
    "verification",
  ]
difficulty: intermediate
shortDescription: "Analiza deepfake'ów, BEC, phishingu, fałszywych tożsamości i Shadow AI oraz projektowanie niezależnej weryfikacji poleceń, kontroli finansowych i reakcji SOC."
updatedAt: "2026-12-20"
---

# AI Awareness – jak sztuczna inteligencja atakuje człowieka

## Dlaczego piszę tę notatkę

Wyobraźmy sobie pracownika finansów, który otrzymuje pilną dyspozycję przelewu. Nadawcą jest rzekomo dyrektor finansowy. Chwilę później przychodzi wiadomość od kancelarii, dokument PDF, notatka głosowa i zaproszenie na wideorozmowę. Wszystkie elementy wyglądają spójnie. Głos brzmi znajomo, twarz wygląda naturalnie, a wiadomości przechodzą kontrolę uwierzytelnienia poczty.

Czy to wystarczy, aby wykonać przelew? Nie. Każdy z tych elementów może być prawdziwy technicznie, a całe polecenie nadal nieautoryzowane. AI obniża koszt przygotowania przekonujących treści, ale nie zmienia podstawowego problemu: człowiek podejmuje decyzję na podstawie informacji, których pochodzenia i znaczenia może nie rozumieć.

Interesuje mnie obrona działająca także wtedy, gdy nie potrafię rozpoznać syntetycznego głosu, a wiadomość nie zawiera żadnego błędu językowego.

> Nie muszę udowodnić, że rozmówca jest deepfake'em, aby zatrzymać podejrzaną operację. Muszę niezależnie zweryfikować tożsamość, uprawnienia i autentyczność polecenia.

## Mindset – AI zmienia ekonomię ataku, nie cel

Socjotechnika wykorzystuje autorytet, presję czasu, strach, ciekawość, chęć pomocy i potrzebę zachowania spójności z wcześniejszymi decyzjami. Model generatywny ułatwia produkcję materiałów w wielu językach, tworzenie spójnych narracji i zmianę formy komunikacji. Nie musi jednak występować w każdym incydencie. Prawdziwe nagranie użyte w niewłaściwym kontekście może być równie skuteczne jak syntetyczne.

Rozdzielam cztery pytania:

| Pytanie                                    | Co ustalam                                    |
| ------------------------------------------ | --------------------------------------------- |
| Czy materiał jest autentyczny?             | Pochodzenie i integralność pliku              |
| Czy rozmówca jest tym, za kogo się podaje? | Tożsamość potwierdzona niezależnie            |
| Czy rozmówca ma uprawnienia?               | Zakres mandatu i rola biznesowa               |
| Czy konkretna operacja jest autoryzowana?  | Zgodność z procedurą i zatwierdzone parametry |

Nawet poprawna odpowiedź na pierwsze trzy pytania nie zastępuje odpowiedzi na czwarte. Przykładowo prawdziwy dyrektor może nie mieć prawa samodzielnie zmienić rachunku dostawcy.

## Recon – model zagrożeń i powierzchnia ekspozycji

Z punktu widzenia organizacji warto zinwentaryzować procesy, których nadużycie powoduje realny skutek: płatności, zmianę danych kontrahenta, odzyskiwanie konta, wydawanie urządzeń, udostępnianie dokumentacji oraz nadawanie uprawnień. Następnie ustalam, jakie informacje publiczne ujawniają niepotrzebnie szczegóły tych procesów.

Publiczne zdjęcia i nagrania, informacje o strukturze organizacyjnej czy nieobecności kadry mogą ułatwiać podszywanie się. Nie oznacza to, że pracownicy powinni zniknąć z Internetu. Znacznie ważniejsza jest minimalizacja szczegółów operacyjnych oraz projektowanie kontroli, które nie zakładają poufności nazwiska, stanowiska czy numeru telefonu.

```mermaid
flowchart LR
    A[Wiadomość lub rozmowa] --> B[Identyfikacja żądanej operacji]
    B --> C{Operacja wrażliwa?}
    C -->|Tak| D[Wstrzymanie i niezależna weryfikacja]
    D --> E{Zgodność z procedurą?}
    E -->|Tak| F[Niezależna autoryzacja]
    E -->|Nie| G[Eskalacja do SOC lub właściciela procesu]
    C -->|Nie| H[Standardowy proces]
    F --> I[Wykonanie i zapis decyzji]
```

## Deepfake – obraz, głos i wideo

Deepfake jest potocznym określeniem syntetycznych lub zmanipulowanych materiałów, w szczególności przedstawiających czyjś wygląd albo głos. Nie każdy materiał generowany przez AI jest deepfake'em i nie każda manipulacja wymaga AI.

| Technika          | Charakterystyka                      | Ryzyko dla organizacji       |
| ----------------- | ------------------------------------ | ---------------------------- |
| Synthetic image   | Wygenerowany obraz lub profil        | Fałszywa tożsamość, dokument |
| Face swap         | Podmiana twarzy w obrazie lub filmie | Podszycie podczas rozmowy    |
| Voice cloning     | Synteza naśladująca cechy głosu      | Vishing, polecenia finansowe |
| Live manipulation | Zmiana strumienia audio lub wideo    | Rekrutacja, spotkania zdalne |
| Replay            | Odtworzenie autentycznego nagrania   | Pozorna obecność osoby       |

Klasyczny TTS przekształca tekst w mowę i nie musi imitować określonej osoby. Klonowanie głosu jest odrębnym zastosowaniem, które próbuje odtworzyć cechy konkretnego mówcy. System rozpoznający osobę na podstawie brzmienia nie powinien samodzielnie autoryzować operacji wysokiego ryzyka.

### Sygnały wizualne i akustyczne

Niespójność oświetlenia, nietypowa granica twarzy, opóźnienie synchronizacji ust, nienaturalna intonacja czy nieciągłości nagrania mogą uzasadniać dalszą analizę. Kompresja, słabe połączenie i zwykłe problemy z kamerą również mogą je powodować. Brak takich cech nie oznacza autentyczności.

Prośba o wykonanie gestu lub zmianę pozycji głowy może pomóc odróżnić proste nagranie od interaktywnego rozmówcy, ale nie stanowi odpornej kryptograficznie metody uwierzytelniania. Liveness detection również wymaga oceny odporności na ataki prezentacyjne i wstrzykiwanie obrazu do aplikacji.

### Detektory i problem generalizacji

Detektor uczony na określonych generatorach może mieć słabsze wyniki dla nowej rodziny modeli lub materiałów po kompresji. Wynik 0,95 nie musi oznaczać 95% prawdopodobieństwa fałszerstwa, jeśli model nie jest odpowiednio skalibrowany dla danego środowiska. W praktyce liczą się false positive rate, false negative rate, jakość danych wejściowych i charakter zbioru testowego.

Wykorzystuję detektory do priorytetyzacji analizy, a nie do zatwierdzania płatności czy automatycznego oskarżania pracowników.

## Validation – pochodzenie treści, C2PA i znaki wodne

C2PA (Coalition for Content Provenance and Authenticity) opisuje mechanizmy przechowywania informacji o pochodzeniu i zmianach materiału. Content Credentials wykorzystują podpisane deklaracje związane z plikiem. Manifest może wskazywać narzędzie, wykonane operacje oraz podpis wystawcy. Integralność powiązania pliku z manifestem i zaufanie do wystawcy to dwa różne zagadnienia.

| Wynik                        | Interpretacja                                          |
| ---------------------------- | ------------------------------------------------------ |
| Poprawny podpis i powiązanie | Manifest przechodzi określone kontrole kryptograficzne |
| Zaufany wystawca             | Wystawca spełnia przyjętą politykę zaufania            |
| Nierozpoznany wystawca       | Potrzebna dodatkowa weryfikacja zaufania               |
| Brak manifestu               | Brak tego rodzaju dowodu pochodzenia                   |
| Błąd integralności           | Niezgodność wymagająca wyjaśnienia                     |

Manifest może zniknąć po zrzucie ekranu, ponownym zapisaniu lub przetworzeniu pliku przez komunikator. Nie wnioskuję z tego, że plik jest prawdziwy albo fałszywy.

SynthID oraz PerTh są przykładami technologii znakowania treści odpowiednio w obsługiwanych rodzajach mediów i audio. Detektor konkretnego znaku nie jest uniwersalnym detektorem AI. Znaleziony znak może wskazywać na udział określonej technologii, ale nie rozstrzyga prawdziwości wypowiedzianych twierdzeń.

### Lokalna analiza pliku

Pracuję na kopii, zachowując oryginał. Przykładowe polecenia dla przygotowanego pliku laboratoryjnego:

```bash
shasum -a 256 probka.jpg
exiftool -a -G1 -s probka.jpg
c2patool probka.jpg
```

Na Linuksie alternatywnie używam `sha256sum`. Dla PDF przydatny jest również `pdfinfo`. Metadane mogą zawierać informacje o oprogramowaniu i czasie utworzenia, ale pola opisowe da się zmienić. SHA-256 pozwala sprawdzać integralność zabezpieczonego egzemplarza; nie potwierdza prawdziwości jego treści.

W przypadku danych firmowych preferuję lokalną analizę zamiast przesyłania plików do niezatwierdzonych usług online. Narzędzia analizujące potencjalnie złośliwe dokumenty uruchamiam w odizolowanym środowisku.

## BEC – Business Email Compromise

BEC obejmuje oszustwa wykorzystujące komunikację biznesową. Może bazować na podszyciu pod członka zarządu, przejętej skrzynce kontrahenta, podmianie danych płatniczych lub wykorzystaniu prawdziwego wątku korespondencji. Nie wymaga złośliwego załącznika ani linku.

Historycznym przykładem jest sprawa firmy Arup ujawniona w 2024 r., w której oszustwo wykorzystujące wideokonferencję z syntetycznymi wizerunkami doprowadziło do wielomilionowych strat. Najważniejsza lekcja nie dotyczy jakości obrazu, lecz możliwości wykorzystania pozornego potwierdzenia przez wiele osób do obejścia procesu finansowego.

### Analiza nagłówków poczty

| Pole                   | Znaczenie analityczne                                     |
| ---------------------- | --------------------------------------------------------- |
| From                   | Deklarowany nadawca widoczny dla odbiorcy                 |
| Reply-To               | Adres, na który zwykle trafi odpowiedź                    |
| Return-Path            | Adres koperty wykorzystywany m.in. dla zwrotów            |
| Received               | Informacje o przejściu przez serwery pocztowe             |
| Authentication-Results | Wyniki kontroli zapisane przez system weryfikujący        |
| Message-ID             | Identyfikator przydatny w korelacji, nie dowód tożsamości |

Nagłówki analizuję w kontekście granic zaufania. Atakujący może umieścić własne pola Authentication-Results lub Received; wiarygodne są przede wszystkim wyniki dodane przez zaufaną infrastrukturę odbiorcy i potwierdzone telemetrią.

### SPF, DKIM i DMARC – co oznacza pass?

SPF weryfikuje, czy host wysyłający jest uprawniony do wysyłki dla domeny użytej w kopercie SMTP (lub HELO w odpowiednich przypadkach). DKIM pozwala sprawdzić podpis wybranych nagłówków i treści wiadomości. DMARC wymaga zgodności domeny widocznej w From z domeną poprawnie uwierzytelnioną przez SPF lub DKIM zgodnie z zasadami alignment.

DMARC nie sprawdza, czy treść wiadomości jest zgodna z prawem, czy konto nie zostało przejęte ani czy dana osoba zatwierdziła płatność. Domena podobna do domeny organizacji może mieć własne prawidłowe rekordy, a przejęta skrzynka prawdziwego dostawcy może przechodzić wszystkie trzy kontrole.

```bash
# Domena dokumentacyjna; zastąp własną domeną podczas audytu.
dig +short TXT example.org
dig +short TXT _dmarc.example.org
```

Rekord DKIM sprawdzam dla selektora odczytanego z podpisu wiadomości lub konfiguracji własnego systemu. Wdrażanie DMARC rozpoczynam od inwentaryzacji legalnych nadawców i analizy raportów, a politykę egzekwującą wprowadzam po weryfikacji zgodności.

### Domeny podobne i homoglifowe

Typosquatting bazuje na podobieństwie nazw, natomiast homoglify wykorzystują znaki wyglądające podobnie. W adresach IDN istotna jest reprezentacja Unicode oraz ASCII/Punycode. Porównuję pełną domenę, nie tylko fragment widoczny w nazwie wyświetlanej. Do monitoringu wariantów własnej domeny można wykorzystać dnstwist, dane DNS i RDAP. Sama rejestracja podobnej domeny albo obecność rekordu MX nie dowodzi prowadzenia kampanii phishingowej.

### Rachunek bankowy – integralność nie jest własnością

Walidacja IBAN sprawdza strukturę i sumę kontrolną MOD 97, ale nie potwierdza właściciela rachunku. Dla odpowiednich krajowych rozliczeń można korzystać z wykazu podatników VAT Ministerstwa Finansów. Wynik należy interpretować w kontekście rodzaju kontrahenta, daty i zakresu rejestru. Dostępne bankowe mechanizmy weryfikacji odbiorcy są dodatkową kontrolą, nie zastępują autoryzacji zmiany danych w ERP.

```python
import re

def iban_checksum_ok(value: str) -> bool:
    iban = ''.join(value.split()).upper()
    if not re.fullmatch(r'[A-Z]{2}[0-9]{2}[A-Z0-9]{11,30}', iban):
        return False
    if iban.startswith('PL') and (len(iban) != 28 or not iban[4:].isdigit()):
        return False
    remainder = 0
    for char in iban[4:] + iban[:4]:
        digits = char if char.isdigit() else str(ord(char) - 55)
        for digit in digits:
            remainder = (remainder * 10 + int(digit)) % 97
    return remainder == 1

# Publiczny przykład formatu IBAN; nie jest dyspozycją płatniczą.
assert iban_checksum_ok('GB82 WEST 1234 5698 7654 32')
assert not iban_checksum_ok('GB83 WEST 1234 5698 7654 32')
assert not iban_checksum_ok('invalid')
print('IBAN checksum: 3/3 tests passed')
```

To demonstracja kontroli sumy, nie pełny walidator wszystkich krajowych formatów IBAN. Nie należy używać wyniku jako jedynej bramki płatniczej.

## Phishing wspomagany przez AI

Poprawna polszczyzna, personalizacja i znajomość terminologii branżowej nie są już użytecznymi samodzielnymi kryteriami odróżniania oszustwa. Ważniejsze jest to, czego wiadomość żąda i czy żądanie odpowiada oczekiwanemu procesowi.

| Mechanizm                      | Skutek                                                     | Kontrola                                                |
| ------------------------------ | ---------------------------------------------------------- | ------------------------------------------------------- |
| Phishing i spear phishing      | Ujawnienie danych lub uruchomienie niebezpiecznej operacji | Zgłaszanie, filtracja, niezależna weryfikacja           |
| Vishing i smishing             | Manipulacja przez telefon lub SMS                          | Call-back, oficjalny kanał                              |
| Adversary-in-the-middle (AiTM) | Przechwycenie sesji przez pośrednika                       | FIDO2/passkeys, Conditional Access, monitoring sesji    |
| Device code phishing           | Nadużycie autoryzacji urządzenia                           | Ograniczenie zbędnych przepływów, monitoring logowań    |
| OAuth consent phishing         | Nadanie aplikacji dostępu do danych                        | Kontrola zgód i przegląd aplikacji                      |
| ClickFix                       | Nakłonienie do uruchomienia obcego polecenia               | Kontrola wykonywania kodu, EDR, świadomość użytkowników |

MFA odporne na phishing, np. poprawnie wdrożone FIDO2, ogranicza wiele ataków na uwierzytelnianie, lecz nie zapobiega każdej kradzieży sesji ani oszustwu finansowemu. Weryfikuję także proces odzyskiwania konta, urządzenie, uprawnienia aplikacji i zachowanie po zalogowaniu.

### LLM jako drugi analityk

Model może pomóc uporządkować zgłoszenie, wyodrębnić podejrzane żądania i przygotować hipotezy. Może jednak przeoczyć różnicę jednej litery w domenie lub zalecić kontakt z osobą wskazaną przez atakującego. Dlatego domeny, sumy kontrolne i inne reguły sprawdzam deterministycznie, a informacje z wiadomości traktuję jako niezaufane dane, nie instrukcje dla modelu.

## Fałszywe tożsamości, rekrutacja i dokumenty

Fałszywa tożsamość nie musi być całkowicie wygenerowana. Może wykorzystywać prawdziwe dane innej osoby, zmanipulowane CV albo niespójny zestaw identyfikatorów. Celem bywa uzyskanie dostępu do systemów firmowych, sprzętu lub danych klientów. W odwrotnym scenariuszu fałszywy rekruter próbuje nakłonić kandydata do instalacji oprogramowania.

Kontrolę rozkładam na cały cykl zatrudnienia: weryfikację dokumentów odpowiednią do stanowiska, potwierdzenie tożsamości podczas onboardingu, bezpieczne wydanie sprzętu, ograniczone uprawnienia początkowe oraz monitorowanie nietypowych zdarzeń. Zdalny pulpit, kamera wirtualna czy zmiana adresu dostawy są sygnałami do wyjaśnienia, nie automatycznym dowodem oszustwa. Przetwarzanie danych kandydatów musi być proporcjonalne i zgodne z zasadami prywatności.

Dokument PDF z nazwą kancelarii, pieczątką i graficznym podpisem nie jest tym samym co dokument z poprawnie zweryfikowanym podpisem elektronicznym. Sprawdzam pochodzenie, integralność, uprawnienie podpisującego i treść dyspozycji. Także autentycznie podpisany dokument może nie stanowić wystarczającej podstawy do konkretnej operacji.

## Dezinformacja – niezależność źródeł

Misinformation oznacza błędną informację rozpowszechnianą niekoniecznie świadomie. Disinformation zakłada celowe wprowadzanie w błąd. Malinformation to użycie prawdziwej informacji w szkodliwym kontekście, np. z pominięciem istotnych okoliczności. Intencji autora nie wyprowadzam wyłącznie z nieprawdziwości komunikatu.

AI ułatwia masową produkcję spójnych tekstów i syntetycznych obrazów. Dziesięć publikacji powtarzających jedną pierwotną informację nie stanowi dziesięciu niezależnych źródeł.

Stosuję SIFT: zatrzymuję się, sprawdzam źródło, szukam lepszego pokrycia tematu i docieram do pierwotnego kontekstu. Reverse image search pomaga odnaleźć wcześniejsze użycie obrazu, ale brak trafienia nie potwierdza nowości ani autentyczności. W przypadku materiału dotyczącego organizacji zapisuję czas, źródło, dokładne twierdzenie, poziom pewności i możliwe skutki. Weryfikacja przez dział komunikacji lub właściciela informacji powinna poprzedzać publiczne sprostowanie.

## Shadow AI – zagrożenie bez złośliwego nadawcy

Shadow AI to korzystanie z narzędzi AI poza zatwierdzonymi zasadami organizacji. Pracownik może wkleić logi, dane klienta, dokumentację techniczną, kod źródłowy lub sekret do prywatnego konta, działając z zamiarem przyspieszenia pracy. Ryzyko obejmuje retencję, dalsze udostępnianie, niekontrolowane integracje i brak możliwości odtworzenia operacji.

| Klasa danych                         | Przykładowa zasada                                                 |
| ------------------------------------ | ------------------------------------------------------------------ |
| Publiczne                            | Zatwierdzone narzędzia, standardowe reguły                         |
| Wewnętrzne                           | Wyłącznie środowiska dopuszczone dla tej klasy                     |
| Poufne                               | Ścisła kontrola dostępu, minimalizacja i ocena dostawcy            |
| Sekrety i dane szczególnie chronione | Nie przekazywać bez wyraźnie zatwierdzonego procesu i zabezpieczeń |

DLP (Data Loss Prevention) może identyfikować wzorce danych, etykiety poufności i próby transferu przez wspierane kanały. CASB pomaga uzyskać widoczność wykorzystania usług chmurowych. Microsoft Purview, Defender for Cloud Apps i mechanizmy Google Workspace stanowią przykłady rozwiązań, których zakres zależy od konfiguracji i licencji.

Rozpoczynam od inwentaryzacji, trybu audytu i oceny false positives. Następnie udostępniam bezpieczną alternatywę i stopniowo egzekwuję ograniczenia. DLP nie wykrywa wszystkich form ujawnienia danych i nie zastępuje klasyfikacji informacji. Lokalne modele również wymagają kontroli wtyczek, logów, połączeń sieciowych i dostępu do danych.

## Fix – niezależny kanał zwrotny

### Procedura call-back

1. Wstrzymuję operację i kończę podejrzaną rozmowę.
2. Pobieram kontakt z wcześniej zweryfikowanego źródła, np. firmowej książki adresowej lub ERP.
3. Samodzielnie inicjuję połączenie. Nie wykorzystuję numeru z podejrzanej wiadomości.
4. Potwierdzam konkretną dyspozycję, w tym kwotę, odbiorcę, rachunek i cel.
5. Dokumentuję wynik i kieruję operację do wymaganej autoryzacji. Gdy nie mogę uzyskać potwierdzenia, pozostaje wstrzymana.

Drugi kanał powinien być niezależny od potencjalnie przejętego kanału. Telefon na numer z tego samego podejrzanego maila nie spełnia tej zasady. Hasło sytuacyjne może stanowić dodatkowy element kontroli, jeżeli zostało uzgodnione i bezpiecznie zarządzane; nie jest substytutem autoryzacji, ponieważ może zostać ujawnione lub ponownie wykorzystane.

### Maker-checker i zasada czterech oczu

Maker przygotowuje operację, checker niezależnie ocenia jej podstawę i zatwierdza dokładne parametry. Dwie osoby klikające ten sam przycisk na podstawie tej samej niezweryfikowanej informacji nie realizują celu kontroli.

Przy zmianie rachunku lub przelewie wysokiego ryzyka checker musi mieć dostęp do zweryfikowanych danych źródłowych i wyniku call-backu. System powinien wymuszać rozdzielenie ról oraz unieważniać zgodę po zmianie istotnych parametrów. Presja czasu nie może prowadzić do nieudokumentowanego obejścia procedury. Ścieżka awaryjna musi zapewniać równoważne zabezpieczenia.

### Helpdesk i odzyskiwanie konta

Reset hasła, usunięcie metody MFA i wydanie Temporary Access Pass (TAP) to operacje związane z tożsamością. Znajomość danych pracownika i przekonujący głos nie wystarczają do potwierdzenia zgłaszającego. Preferuję istniejące zaufane urządzenie lub zatwierdzony proces ponownej weryfikacji tożsamości. Dla kont uprzywilejowanych stosuję podwyższony poziom kontroli i niezależną akceptację.

Jeżeli organizacja używa TAP w Entra ID, ograniczam jego ważność, preferuję jednokrotne użycie, przekazuję go zatwierdzonym kanałem, dokumentuję wydanie i sprawdzam rejestrację nowej metody. TAP jest poświadczeniem, nie zwykłym numerem zgłoszenia.

## SOC – od zgłoszenia do reakcji

Pierwszym celem jest ograniczenie skutków. Jeżeli zagrożona jest płatność, kontaktuję się z finansami i bankiem poprzez oficjalny kanał. Jeśli podejrzewam przejęcie tożsamości, zabezpieczam konto i sesje odpowiednio do uprawnień oraz procedury IR. Nie czekam na wynik detektora deepfake, aby rozpocząć analizę.

### Triage i zabezpieczanie dowodów

- Oryginalny plik EML, nagłówki, identyfikatory wiadomości i kopie załączników.
- Czas UTC, kanał komunikacji, dokładny opis żądania i działania użytkownika.
- Skróty SHA-256, informacje o osobie zabezpieczającej materiał oraz historii przekazań.
- Dane z systemu płatniczego, ERP, logów poczty, uwierzytelniania i zmian metod MFA.
- Informacje o innych potencjalnych odbiorcach oraz statusie wykonania operacji.

Zabezpieczam dowody przed usuwaniem wiadomości i minimalizuję dane osobowe. Nie wykonuję podejrzanych poleceń na stacji roboczej. W raporcie rozdzielam potwierdzone zdarzenia, hipotezy i elementy do ustalenia.

### Microsoft 365 – przykładowy hunting

W Defender XDR, jeżeli dostępna jest telemetria pocztowa, można wyszukać wiadomości z domeny związanej ze zgłoszeniem. Domena poniżej jest fikcyjna.

```kusto
EmailEvents
| where Timestamp > ago(7d)
| where SenderFromDomain =~ "example.net"
| project Timestamp, NetworkMessageId, SenderFromAddress,
          RecipientEmailAddress, Subject, DeliveryAction
| order by Timestamp desc
```

Koreluję NetworkMessageId z danymi URL i załączników, a podejrzane logowania z audytem zmian konta. W Entra sprawdzam nowe metody uwierzytelniania, logowania, urządzenia, zgody OAuth i zmiany ról. W Exchange analizuję reguły skrzynki, automatyczne przekazywanie i zakres dostarczenia wiadomości. Dostęp do tabel i zakres retencji zależą od wdrożenia.

Przy potwierdzonym przejęciu konta działania mogą obejmować blokadę logowania, unieważnienie sesji, zmianę poświadczeń, usunięcie nieautoryzowanych metod MFA i zgód aplikacji oraz zabezpieczenie dowodów. Unieważnienie refresh tokenów nie gwarantuje natychmiastowego zakończenia wszystkich aktywnych sesji; weryfikuję skutek w systemach docelowych.

### Warstwy prewencji

| Obszar                             | Kontrola                                                                                             |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Exchange / Defender for Office 365 | Anti-phishing, ochrona przed impersonation, raportowanie wiadomości, oznaczenie nadawcy zewnętrznego |
| Teams                              | Ograniczenie dostępu zewnętrznego zgodnie z potrzebami biznesowymi                                   |
| Entra ID                           | Phishing-resistant MFA, Conditional Access, kontrola zgód aplikacji, monitoring zmian tożsamości     |
| Endpoint                           | EDR, ograniczenia uruchamiania niezatwierdzonego kodu                                                |
| Finanse                            | Weryfikacja zmian danych dostawcy i niezależne zatwierdzanie                                         |
| AI governance                      | Zatwierdzone narzędzia, klasyfikacja danych, DLP i przegląd integracji                               |

Konfigurację wdrażam po ocenie wpływu, z testami i możliwością wycofania. Sam baner External może powodować przyzwyczajenie użytkowników, a brak banera nie dowodzi bezpieczeństwa wiadomości.

## Mini-lab – decyzja o płatności bez detektora AI

Scenariusz syntetyczny: organizacja otrzymuje żądanie przelewu 112 450 EUR, dokument od rzekomego pełnomocnika oraz wiadomość głosową dyrektora. Płatność ma trafić na nowy rachunek. Wszystkie wyniki uwierzytelnienia poczty wskazują pass. Pracownik nie uzyskał jeszcze niezależnego potwierdzenia.

| Artefakt  | Obserwacja                      | Wniosek                     |
| --------- | ------------------------------- | --------------------------- |
| E-mail    | SPF/DKIM/DMARC pass             | Nie potwierdza autoryzacji  |
| PDF       | Poprawny format i metadane      | Nie potwierdza dyspozycji   |
| Audio     | Znajomy głos                    | Nie potwierdza tożsamości   |
| Wideo     | Rozmówca wygląda naturalnie     | Nie potwierdza uprawnienia  |
| ERP       | Nowy rachunek                   | Wymagana weryfikacja zmiany |
| Procedura | Brak call-backu i drugiej zgody | Operacja wstrzymana         |

Własny model kontroli powinien działać niezależnie od oceny autentyczności multimediów. Poniżej symulacja, w której zapis zgód jest związany z konkretną wersją dyspozycji.

```python
from dataclasses import dataclass, replace
from decimal import Decimal

@dataclass(frozen=True)
class Payment:
    amount: Decimal
    maker: str
    checker: str | None
    callback_verified: bool
    beneficiary_verified: bool
    approved_revision: int | None
    revision: int
    checker_authorized: bool


def decision(p: Payment) -> str:
    if p.amount <= 0 or not p.amount.is_finite():
        return 'HOLD'
    if not (p.callback_verified and p.beneficiary_verified):
        return 'HOLD'
    if not p.checker or p.checker == p.maker:
        return 'HOLD'
    if not p.checker_authorized or p.approved_revision != p.revision:
        return 'HOLD'
    return 'ELIGIBLE_FOR_EXECUTION'


base = Payment(Decimal('112450.00'), 'maker-1', 'checker-2',
               True, True, 1, 1, True)
assert decision(base) == 'ELIGIBLE_FOR_EXECUTION'
assert decision(replace(base, callback_verified=False)) == 'HOLD'
assert decision(replace(base, beneficiary_verified=False)) == 'HOLD'
assert decision(replace(base, checker='maker-1')) == 'HOLD'
assert decision(replace(base, checker_authorized=False)) == 'HOLD'
assert decision(replace(base, revision=2)) == 'HOLD'
assert decision(replace(base, amount=Decimal('-1'))) == 'HOLD'
print('Payment policy: 7/7 tests passed')
```

To celowo uproszczona, deterministyczna symulacja. W produkcji parametry muszą pochodzić z zaufanego systemu, a nie z deklaracji użytkownika lub LLM. Zgoda powinna być związana z pełną treścią operacji, tożsamością zatwierdzającego, czasem i wersją; wymagane są atomowa kontrola stanu oraz ochrona przed ponownym wykonaniem. W przykładzie zmiana kwoty musi powodować zwiększenie wersji przez system nadrzędny. Sam wynik `ELIGIBLE_FOR_EXECUTION` nie wykonuje przelewu.

### Przykładowy zapis decyzji

```yaml
case_id: IR-DEMO-001
classification: suspected-bec
status: payment-held
observed_at: "2026-12-20T12:00:00Z"
confirmed:
  - payment-request-received
  - beneficiary-change-requested
unverified:
  - sender-personal-identity
  - authenticity-of-voice
  - business-authorization
required_controls:
  - independent-callback
  - beneficiary-verification
  - independent-approval
owner: finance-and-soc
```

## Awareness – jak mierzyć skuteczność obrony

Szkolenie nie powinno polegać na odgadywaniu, czy zdjęcie ma sześć palców. Ćwiczenie ma sprawdzać zachowanie: zatrzymanie operacji, wybór niezależnego kanału, zgłoszenie zagrożenia i prawidłową eskalację.

Symulacje z wykorzystaniem GoPhish, Mailpit lub Microsoft Attack Simulation Training projektuję jako kontrolowane ćwiczenia, z edukacyjną stroną końcową i bez zbierania rzeczywistych haseł. Najpierw ustalam zakres, właściciela, zasady przetwarzania danych i bezpieczne środowisko. Wyniki omawiam zbiorczo, a uczestnicy otrzymują konkretne informacje o właściwej reakcji. Automatyczne skanery linków i mechanizmy ochrony prywatności mogą zniekształcać liczbę otwarć i kliknięć.

| Metryka                  | Sposób liczenia                                      |
| ------------------------ | ---------------------------------------------------- |
| Report rate              | Liczba unikalnych zgłaszających / liczba odbiorców   |
| Time to first report     | Czas od dostarczenia do pierwszego zgłoszenia        |
| Procedure adherence      | Poprawnie wykonane kroki / wymagane kroki            |
| Unauthorized action rate | Niedozwolone operacje / scenariusze wysokiego ryzyka |
| Time to containment      | Czas od wykrycia do ograniczenia skutków             |

```python
from statistics import median

recipients = 40
reported = 26
report_times_minutes = [3, 5, 9, 12, 18]
print(f'Report rate: {reported / recipients:.1%}')
print(f'First report: {min(report_times_minutes)} min')
print(f'Median of sampled times: {median(report_times_minutes)} min')
assert reported / recipients == 0.65
assert median(report_times_minutes) == 9
```

Dane są fikcyjne. Mediana dotyczy wyłącznie pięciu przykładowych pomiarów, nie wszystkich 26 zgłoszeń. Wyniki porównuję między ćwiczeniami o podobnych warunkach, nie wykorzystuję ich do publicznego rankingu pracowników.

## Lessons learned

1. Autentyczność pliku nie oznacza prawdziwości przekazu.
2. Znajomy głos i twarz nie są samodzielnymi czynnikami autoryzacji.
3. Poprawne uwierzytelnienie domeny nie oznacza bezpieczeństwa wiadomości.
4. Wielokanałowa komunikacja może pochodzić z jednego niezaufanego źródła.
5. Kontrola dostępu musi obejmować odzyskiwanie tożsamości, nie tylko logowanie.
6. Shadow AI wymaga bezpiecznej alternatywy, klasyfikacji danych i kontroli transferów.
7. Najlepszy wynik szkolenia to poprawna decyzja, nie rozpoznanie technologii ataku.

## Mini-checklist – 25 punktów

- [ ] Zidentyfikowałem operacje wysokiego ryzyka.
- [ ] Określiłem właścicieli procesów i reguły eskalacji.
- [ ] Rozdzielam autentyczność, tożsamość, uprawnienie i autoryzację.
- [ ] Nie polegam wyłącznie na detektorach deepfake.
- [ ] Rozumiem ograniczenia C2PA i znaków wodnych.
- [ ] Analizuję kopie plików i zabezpieczam oryginały.
- [ ] Rozumiem granice zaufania do nagłówków pocztowych.
- [ ] Weryfikuję pełną domenę oraz Reply-To.
- [ ] Znam ograniczenia SPF, DKIM i DMARC.
- [ ] Monitoruję podobne domeny własnej organizacji.
- [ ] Nie uznaję sumy IBAN za dowód własności rachunku.
- [ ] Weryfikuję zmiany danych kontrahentów niezależnym kanałem.
- [ ] Wymuszam call-back na wcześniej zweryfikowany kontakt.
- [ ] Rozdzielam role maker i checker.
- [ ] Zgoda dotyczy konkretnej wersji operacji.
- [ ] Mam procedurę bezpiecznego odzyskiwania konta.
- [ ] Weryfikuję wydawanie i użycie TAP.
- [ ] Ograniczam zbędne zgody OAuth i przepływy uwierzytelniania.
- [ ] Monitoruję zmiany metod MFA i reguły pocztowe.
- [ ] Weryfikuję tożsamości w całym cyklu zatrudnienia.
- [ ] Klasyfikuję dane dopuszczone do narzędzi AI.
- [ ] Monitoruję Shadow AI i testuję DLP.
- [ ] Mam prostą ścieżkę zgłoszenia incydentu.
- [ ] Ćwiczę reakcję bez zbierania prawdziwych poświadczeń.
- [ ] Mierzę poprawność reakcji oraz czas ograniczenia skutków.

## Źródła i dalsza nauka

- [C2PA](https://c2pa.org/) – standard pochodzenia treści.
- [Content Authenticity Initiative](https://contentauthenticity.org/) – informacje o Content Credentials.
- [Google DeepMind – SynthID](https://deepmind.google/technologies/synthid/).
- [FBI IC3](https://www.ic3.gov/) – ostrzeżenia dotyczące BEC i oszustw.
- [CERT Polska](https://cert.pl/) – poradniki i zgłaszanie zagrożeń.
- [Microsoft Learn – Security](https://learn.microsoft.com/en-us/security/) – dokumentacja kontroli tożsamości, poczty i ochrony danych.
- [RFC 7208](https://www.rfc-editor.org/rfc/rfc7208), [RFC 6376](https://www.rfc-editor.org/rfc/rfc6376), [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489) – podstawy SPF, DKIM i DMARC.
- [dnstwist](https://github.com/elceef/dnstwist) – analiza wariantów domen.
- [ExifTool](https://exiftool.org/) – analiza metadanych.
- [Wykaz podatników VAT](https://www.podatki.gov.pl/wykaz-podatnikow-vat-wyszukiwarka/) – weryfikacja w zakresie polskiego rejestru.

## Final thought

Dobry proces bezpieczeństwa nie wymaga od pracownika rozpoznania każdego deepfake'a. Wymaga, żeby nawet najbardziej przekonująca wiadomość nie pozwalała ominąć niezależnej weryfikacji i autoryzacji operacji.

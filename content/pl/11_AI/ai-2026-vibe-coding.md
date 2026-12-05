---
id: ai-2026-vibe-coding
title: "Vibe coding bez zgadywania - od pomysłu do bezpiecznej aplikacji"
team: red-blue
domain: ai
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "vibe-coding",
    "ai-builders",
    "agentic-engineering",
    "context-engineering",
    "requirements-engineering",
    "user-stories",
    "acceptance-criteria",
    "wireframe",
    "prototyping",
    "lovable",
    "bolt",
    "v0",
    "replit",
    "base44",
    "claude-code",
    "codex",
    "playwright",
    "axe-core",
    "wcag",
    "web-security",
    "xss",
    "broken-access-control",
    "rls",
    "supabase",
    "postmessage",
    "secrets-management",
    "slopsquatting",
    "supply-chain-security",
    "privacy",
    "gdpr",
    "technical-debt",
    "vendor-lock-in",
    "deployment",
    "monitoring",
  ]
difficulty: beginner
shortDescription: "Praktyczny proces tworzenia aplikacji z AI: specyfikacja, buildery, kryteria akceptacji, testy, dostępność, bezpieczeństwo, prywatność i utrzymanie produktu."
updatedAt: "2026-12-05"
---

# Vibe coding bez zgadywania - od pomysłu do bezpiecznej aplikacji

## Dlaczego piszę tę notatkę

Wyobraźmy sobie, że prowadzę małą firmę i potrzebuję strony z formularzem kontaktowym. Opisuję pomysł w kilku zdaniach, AI generuje kod, a po kilkunastu minutach mam estetyczną aplikację. Formularz działa, panel pokazuje zgłoszenia i wszystko wygląda profesjonalnie.

Czy mogę już wysłać link klientom?

Nie wiem. Nie sprawdziłem jeszcze, gdzie trafiają dane, kto może otworzyć panel, co aplikacja robi przy awarii zapisu ani czy model nie dopisał obietnic, których moja firma nie może spełnić. To, że strona wygląda jak produkt, nie oznacza, że nim jest.

Vibe coding jest dla mnie interesujący właśnie dlatego, że skraca drogę od pomysłu do działającego interfejsu. Jednocześnie sprawia, że decyzje techniczne, które kiedyś musiałem podjąć świadomie, mogą zostać ukryte za jednym przyciskiem publikacji.

**Mój model mentalny: AI może przyspieszyć implementację, ale nie może przejąć ode mnie odpowiedzialności za wymagania, dane i odbiór produktu.**

---

# Vibe coding a inżynieria oprogramowania

Termin vibe coding został spopularyzowany przez Andreja Karpathy'ego w lutym 2025 r. Pierwotne podejście polegało na opisywaniu oczekiwanego efektu, akceptowaniu zmian generowanych przez model i przekazywaniu mu komunikatów błędów bez szczegółowego czytania kodu. Sam autor wskazywał zastosowanie w jednorazowych projektach weekendowych.

Rozróżniam dwa sposoby pracy:

| Podejście | Co robi człowiek | Co robi AI |
| --- | --- | --- |
| Vibe coding w dosłownym znaczeniu | Ocenia efekt na ekranie | Generuje i poprawia kod |
| Vibe engineering / agentic engineering | Definiuje wymagania, ocenia zmiany, testuje i zatwierdza | Implementuje, proponuje rozwiązania i pomaga testować |

Osoba nietechniczna może zbudować prototyp bez znajomości składni JavaScript. Nadal musi jednak umieć sprawdzić, czy efekt odpowiada potrzebie. W przypadku produktu przetwarzającego dane użytkowników potrzebny jest również odpowiedni przegląd techniczny.

```text
POMYSŁ -> USER STORIES -> WYMAGANIA -> WIREFRAME
                                          |
                                          v
                                      SPECYFIKACJA
                                          |
                                          v
                                        BUILD
                                          |
                                          v
                                        TESTY
                                          |
                             +------------+-----------+
                             |                        |
                         POPRAWKA                 CHECKLISTA
                             |                        |
                             +--> BUILD          GO / STOP
```

Nie zaczynam od wyboru modelu. Najpierw ustalam, co właściwie chcę zbudować.

---

# Od pomysłu do specyfikacji

## Pomysł nie jest jeszcze wymaganiem

Przyjmuję fikcyjny przykład małej palarni kawy, która chce promować jeden produkt, pomagać klientom dobrać kawę poprzez quiz i przyjmować zgłoszenia od kawiarni zainteresowanych próbką. Właściciel chce widzieć wyniki w panelu, ale nie potrzebuje pełnego sklepu internetowego.

To kilka zdań, które pozostawiają wiele decyzji otwartych: czy formularz ma wysyłać e-mail, czy zapisywać rekord w bazie? Czy panel ma być dostępny z internetu? Jak wygląda wynik quizu? Czy użytkownik może powtórzyć zgłoszenie? Kto będzie utrzymywał system?

Zamiast pozwalać modelowi zgadywać, wykorzystuję go najpierw jako analityka.

```text
Jesteś analitykiem biznesowym. Przeanalizuj mój pomysł.
Zadaj osiem pytań niezbędnych do przygotowania wymagań.
Podziel je na cel, odbiorców, treść, dane i ryzyko.
Nie implementuj aplikacji i nie wybieraj jeszcze technologii.
Wskaż decyzje, których nie mogę pozostawić domysłom.
```

Pytania powinny prowadzić do decyzji o zakresie, źródłach faktów, danych wejściowych, błędach, dostępności, kosztach i właścicielu produktu.

## User stories

User story opisuje potrzebę odbiorcy, nie sposób implementacji. Stosuję wzór: jako [rola] chcę [działanie], żeby [cel]. Dopisuję obserwowalne kryterium akceptacji.

| ID | Potrzeba | Kryterium akceptacji |
| --- | --- | --- |
| US1 | Klient chce szybko poznać produkt | Nazwa, cena i podstawowe cechy widoczne od razu |
| US2 | Niezdecydowany klient chce dobrać kawę | Cztery pytania, jeden z trzech wyników, możliwość restartu |
| US3 | Kawiarnia chce zamówić próbkę | Potwierdzenie po poprawnym zgłoszeniu, komunikat przy błędzie |
| US4 | Właściciel chce ocenić zainteresowanie | Liczniki, tabela zgłoszeń i eksport CSV |
| US5 | Osoba korzystająca z klawiatury chce przejść formularz | Logiczna kolejność fokusu, widoczne zaznaczenie, dostępne błędy |

„Formularz w React” jest propozycją implementacji. „Chcę wysłać zgłoszenie bez telefonowania” jest potrzebą użytkownika. Nie mieszam tych dwóch poziomów.

## Kryteria akceptacji

Najbardziej użyteczne wymagania można zapisać jako warunek i oczekiwany rezultat.

```text
Gdy wszystkie wymagane dane są poprawne,
to użytkownik otrzymuje potwierdzenie zapisu.

Gdy adres e-mail ma postać ola@,
to zgłoszenie nie zostaje zapisane.

Gdy użytkownik dwukrotnie kliknie Wyślij,
to powstaje jeden rekord.

Gdy zapis się nie powiedzie,
to aplikacja informuje o błędzie zamiast udawać sukces.

Gdy nazwa firmy zawiera <b>test</b>,
to panel wyświetla dosłowny tekst, nie interpretuje HTML.
```

Każde z tych zdań można zamienić w test. Ostatnie dotyczy także bezpieczeństwa: dane dostarczone przez użytkownika nie powinny zmieniać struktury dokumentu HTML.

## Zakres MVP i wireframe

| Funkcja | Minimalny zakres |
| --- | --- |
| F1 | Sekcja główna z produktem i przyciskami |
| F2 | Zweryfikowany opis produktu |
| F3 | Quiz z czterema pytaniami i trzema wynikami |
| F4 | Formularz próbki: nazwa, miasto, e-mail; telefon opcjonalny |
| F5 | Panel z licznikami, tabelą i eksportem |
| F6 | Stopka oraz informacja o prywatności |

Na potrzeby demonstracji mogę wykluczyć backend, logowanie i wysyłkę e-maili. Muszę jednak wyraźnie zapisać, że lokalny prototyp bez tych funkcji nie jest systemem gotowym do obsługi prawdziwych zgłoszeń.

Wireframe nie musi być projektem graficznym. Wystarczy ustalić kolejność i znaczenie bloków.

```text
+----------------------------------------+
| LOGO               O produkcie | Quiz  |
+----------------------------------------+
| Nazwa, cena, opis     | Zdjęcie         |
| [Quiz] [Zamów próbkę] |                 |
+----------------------------------------+
| Szczegóły produktu                     |
+--------------------+-------------------+
| Quiz               | Formularz        |
+--------------------+-------------------+
| Dane firmy i prywatność                 |
+----------------------------------------+

OSOBNY PANEL: statystyki, zgłoszenia, CSV
```

Oddzielny widok panelu nie oznacza jeszcze kontroli dostępu. To tylko decyzja dotycząca struktury interfejsu.

---

# Context engineering zamiast magicznego promptu

Krótki prompt typu „zbuduj nowoczesną stronę z quizem i panelem” deleguje modelowi również decyzje, których wcale nie chcę delegować. Przygotowuję małą paczkę kontekstu.

```text
project/
├── spec/
│   ├── spec.md
│   ├── user-stories.md
│   └── wireframe.txt
├── brand/
│   ├── facts.yaml
│   ├── voice.md
│   ├── forbidden.csv
│   └── visual-style.md
├── assets/
├── tests/
└── README.md
```

Przykładowe fakty fikcyjnego produktu:

```yaml
product:
  name: Etiopia Guji
  price_pln: 59
  weight_g: 250
  notes: [morela, miód, czarna herbata]
  roast: jasne
sample:
  weight_g: 250
promotion:
  active: false
```

Model może przygotować treść na podstawie tych danych, ale nie powinien samodzielnie dodawać darmowej dostawy, opinii klientów, certyfikatów, nowych rabatów czy innych niepotwierdzonych obietnic.

## Prompt implementacyjny

```text
Pracuj jako junior developer.
Zbuduj prototyp zgodny z plikami w spec/ oraz brand/.
Nie rozszerzaj zakresu bez mojej akceptacji.
Brakujące fakty oznacz jako [placeholder].
Używaj danych testowych, nie prawdziwych danych klientów.
Nie dodawaj zewnętrznych usług ani zależności bez uzasadnienia.
Dane z formularza wyświetlaj jako tekst.
Uwzględnij obsługę błędów i dostępność klawiaturą.
Po implementacji wypisz zmienione pliki, wykonane testy,
znane ograniczenia i elementy wymagające ręcznej weryfikacji.
Nie publikuj aplikacji.
```

Gdy zmienia się funkcja, aktualizuję najpierw specyfikację. Dzięki temu dokument pozostaje źródłem oczekiwanego zachowania, a nie nieaktualnym opisem pierwszego pomysłu.

---

# Wybór buildera

Nie każda aplikacja potrzebuje agenta kodującego i własnego backendu. Najprostszy odpowiedni mechanizm często oznacza mniej zależności do utrzymania.

| Rodzina | Przykłady | Typowe zastosowanie | Co sprawdzam |
| --- | --- | --- | --- |
| Czat z podglądem | Claude Artifacts, ChatGPT, Gemini Canvas | Kalkulator, quiz, demonstracja | Eksport i trwałość danych |
| Builder stron | Framer, Webflow, Canva Code | Landing page | Hosting, formularze i własna domena |
| Full-app builder | Lovable, Bolt, v0, Replit, Base44, Google AI Studio | Aplikacja z bazą i kontami | Autoryzacja, dane, koszty, eksport |
| Agent kodujący | Claude Code, Codex, Cursor | Projekt w repozytorium | Uprawnienia agenta, zależności, testy i deployment |

Nazwy są przykładami kategorii, nie rankingiem aktualnych funkcji. Przed zakupem sprawdzam bieżący cennik, ograniczenia planu, możliwość komercyjnego użycia, warunki przetwarzania danych i eksportu. Nie zakładam, że darmowy prototyp oznacza darmowy produkt.

Formularz z prawdziwymi danymi może wymagać więcej kontroli niż duża strona informacyjna. Złożoność oceniam według przepływu danych i konsekwencji błędu, a nie liczby ekranów.

## Co zmienia specyfikacja?

W udokumentowanym porównaniu czterech statycznych prototypów tej samej fikcyjnej palarni z 2 listopada 2026 r. wykorzystano dwa narzędzia i dwa warianty instrukcji. Poniższe wyniki opisują pojedynczy eksperyment, nie uniwersalny benchmark modeli. Nie odtwarzałem go samodzielnie.

| Wariant | Czas | Linie kodu | Pola danych osobowych | Testy funkcjonalne | Błędy kontroli treści |
| --- | ---: | ---: | ---: | ---: | ---: |
| Claude, krótki prompt | 24 min | 2636 | 7 | 12/12 | 5 |
| Grok, krótki prompt | 21 min | 2846 | 10 | 11/12 | 8 |
| Claude, specyfikacja | 15 min | 1607 | 3 | 12/12 | 0 |
| Grok, specyfikacja | 42 min | 1826 | 3 | 12/12 | 0 |

Warianty z krótkim promptem dodawały niezamówione funkcje i informacje, np. formularz zamówienia z adresem czy dodatkowe przepisy. Specyfikacja ograniczyła liczbę pól i ilość kodu. Nie zapewniła jednak automatycznie bezpieczeństwa: jeden wariant z pełną punktacją testów miał problem z przekazywaniem danych między oknami przeglądarki.

Nie wyciągam z tego wniosku, że mniej linii zawsze oznacza lepszy kod ani że konkretne narzędzie jest zawsze bezpieczniejsze. Wniosek dotyczy kontroli zakresu i konieczności niezależnego odbioru.

---

# Cztery role AI, jedna odpowiedzialność

AI może być analitykiem, copywriterem, grafikiem i junior developerem. Każda rola ma inny rezultat do sprawdzenia.

| Rola | Co odbieram | Typowa pułapka |
| --- | --- | --- |
| Analityk | Pytania, wymagania, kryteria | Wymyślone potrzeby użytkownika |
| Copywriter | Tekst oparty na faktach | Niepotwierdzone liczby i obietnice |
| Grafik | Obrazy oraz opisy alternatywne | Błędne detale, znaki towarowe, mylące wizualizacje |
| Developer | Kod, testy, raport zmian | Twierdzenie o wykonaniu testów bez dowodu |

Dla tekstu mogę użyć automatycznej kontroli liczb, jednostek i zakazanych fraz. Taki lint nie wykryje jednak wszystkich nieprawdziwych twierdzeń. Na przykład „bez pośredników” może być niezgodne z rzeczywistością, choć nie zawiera żadnej liczby.

Grafika produktu powinna odpowiadać rzeczywistemu produktowi. Jeśli używam obrazu ilustracyjnego, nie przedstawiam go jako fotografii realnego towaru. Tekst alternatywny opisuje funkcję lub istotną treść obrazu, a czysto dekoracyjny obraz może mieć `alt=""`.

Przy poprawkach stosuję małe zakresy. Zapisuję stan w Git, opisuję problem, oczekiwany rezultat i proszę o listę zmienionych plików. Nie pozwalam agentowi przy okazji przebudowywać działających funkcji.

---

# Testowanie - aplikacja musi umieć również nie działać

Testy piszę na podstawie kryteriów akceptacji, nie na podstawie tego, jak model zaimplementował funkcję. W przeciwnym razie model może dopasować test do własnego błędu.

| ID | Test | Oczekiwany rezultat |
| --- | --- | --- |
| T01 | Otwarcie strony | Brak nieobsłużonych błędów JavaScript |
| T02 | Obrazy | Wszystkie wymagane zasoby się ładują |
| T03 | Quiz | Można dotrzeć do wyniku i zacząć ponownie |
| T04 | Statystyki | Wynik quizu zostaje prawidłowo policzony |
| T05 | Poprawny formularz | Potwierdzenie i zapis |
| T06 | Puste pola | Brak zapisu, wskazanie błędnego pola |
| T07 | Niepoprawny e-mail | Brak zapisu |
| T08 | Brak wymaganego potwierdzenia | Zachowanie zgodne ze specyfikacją |
| T09 | Podwójne wysłanie | Jeden rekord |
| T10 | Znaczniki HTML w nazwie | Wyświetlenie jako tekst |
| T11 | Awaria zapisu | Czytelny komunikat, brak fałszywego sukcesu |
| T12 | Panel | Zapisane zgłoszenie widoczne w tabeli |

Test awarii dopasowuję do architektury. Tryb offline może pomóc przy żądaniach sieciowych, ale nie musi zablokować zapisu w localStorage. W takim przypadku symuluję błąd mechanizmu przechowywania. Nie traktuję samego odłączenia sieci jako dowodu obsługi wszystkich awarii.

## Playwright - automatyzacja testów przeglądarkowych

Przykład samodzielnego szablonu testu dla własnego lokalnego prototypu. Selektory i adresy należy dostosować do implementacji. Wymaga Pythona i testowego projektu.

```bash
python -m venv .venv
source .venv/bin/activate
pip install pytest-playwright
python -m playwright install chromium
python -m http.server 8000
```

Serwer uruchamiam w katalogu statycznego prototypu. W drugim terminalu, z aktywnym środowiskiem, wykonuję testy.

```python
# tests/test_form.py
from playwright.sync_api import expect

BASE = "http://127.0.0.1:8000"


def test_form_html_is_text(page):
    page.goto(f"{BASE}/index.html")
    marker = "<b>test</b>"
    page.locator("#f-nazwa").fill(marker)
    page.locator("#f-miasto").fill("Łódź")
    page.locator("#f-email").fill("test@example.com")
    page.locator("#f-zgoda").check()
    page.locator("#f-wyslij").click()
    page.goto(f"{BASE}/panel.html")
    table = page.locator("#p-tabela")
    expect(table).to_contain_text(marker)
    expect(table.locator("b").filter(has_text="test")).to_have_count(0)
```

```bash
pytest tests/test_form.py -q
```

Test sprawdza interpretację prostego HTML, nie stanowi kompletnego testu XSS. Przykład nie został uruchomiony na rzeczywistym projekcie. Test powinien najpierw potrafić zawieść: w kontrolowanej kopii wprowadzam błąd i sprawdzam, czy asercja go wykrywa.

## Raport i poprawki

Zamiast „wszystko przetestowane” oczekuję nazwy testu, wyniku, środowiska oraz opisu niezweryfikowanych elementów.

```text
Test: T09
Kroki: wypełnienie formularza i szybki dwuklik
Oczekiwano: jeden rekord
Zaobserwowano: dwa rekordy
Zakres poprawki: mechanizm zapisu formularza
Po poprawce: ponów T09 oraz wszystkie testy regresji
```

Jeśli model nie ma dostępu do przeglądarki, nie uznaję jego deklaracji o klikaniu przycisków za dowód. Testy można przeprowadzić ręcznie: przyciski, quiz, błędny formularz, klawiatura, widok 360 px oraz awaria zapisu. Pięć minut takiej kontroli daje pierwszą informację, ale nie zastępuje testów bezpieczeństwa.

---

# Dostępność nie jest opcją estetyczną

Projektuję interfejs tak, żeby można było z niego korzystać bez myszy i bez rozpoznawania kolorów. WCAG 2.2 AA traktuję jako techniczny punkt odniesienia, nie deklarację automatycznej zgodności prawnej.

| Problem | Kryterium WCAG | Co sprawdzam |
| --- | --- | --- |
| Niski kontrast | 1.4.3 | Zwykły tekst co najmniej 4,5:1, duży tekst 3:1 |
| Brak alternatywy obrazu | 1.1.1 | Sensowny alt albo pusty alt dla dekoracji |
| Brak etykiety pola | 1.3.1, 3.3.2 | Powiązanie label i input |
| Ikona bez dostępnej nazwy | 4.1.2 | Dostępna nazwa przycisku |
| Błąd oznaczony wyłącznie kolorem | 1.4.1, 3.3.1 | Tekst błędu powiązany z polem |
| Brak języka dokumentu | 3.1.1 | `lang="pl"` |

Do pierwszej kontroli wykorzystuję axe DevTools, axe-core lub WAVE. Wynik zero automatycznych naruszeń nie dowodzi pełnej zgodności z WCAG. Kontrast na zdjęciu, sens opisu alternatywnego, kolejność czytania i zachowanie fokusu wymagają także oceny człowieka.

```html
<label for="email">Adres e-mail</label>
<input id="email" name="email" type="email"
       required aria-describedby="email-help">
<p id="email-help">Na ten adres odpowiemy na zgłoszenie.</p>
```

Polski Akt o Dostępności obowiązuje od 28 czerwca 2025 r. i dotyczy m.in. określonych usług handlu elektronicznego; zakres i wyjątki, w tym dotyczące mikroprzedsiębiorstw świadczących usługi, trzeba ocenić dla konkretnego podmiotu. Wygoda użytkownika pozostaje istotna również wtedy, gdy obowiązek ustawowy nie ma zastosowania.

---

# Prywatność i analityka - najpierw przepływ danych

Przed dodaniem formularza rysuję przepływ informacji.

```text
UŻYTKOWNIK -> FORMULARZ -> API -> BAZA
                                  |
                           AUTORYZOWANY PANEL
                                  |
                              EKSPORT CSV
```

Na każdym etapie pytam: jakie dane przechodzą, kto ma dostęp, gdzie są przechowywane, jak długo pozostają i jak można je usunąć.

LocalStorage jest użyteczne w demonstracji, ale nie jest wspólną bazą danych. Dane mogą zniknąć po wyczyszczeniu przeglądarki i nie są automatycznie dostępne na drugim komputerze. Nie przechowuję tam sekretów ani rzeczywistych danych klientów w demonstracji.

## Formularz i RODO

Zbieram tylko dane niezbędne do odpowiedzi. Ustalam podstawę przetwarzania, odbiorców, okres przechowywania i obowiązek informacyjny. W zależności od charakteru zapytania podstawą może być art. 6 ust. 1 lit. b lub f RODO. Nie utożsamiam zapoznania się z klauzulą informacyjną ze zgodą na przetwarzanie. Marketing wymaga osobnej analizy i, gdy jest wymagana, uprzedniej zgody.

Sprawdzam także, czy dostawca hostingu, bazy lub buildera jest podmiotem przetwarzającym i czy zapewnia odpowiednią umowę powierzenia (DPA). Region UE sam w sobie nie rozstrzyga wszystkich kwestii transferu danych.

## Analityka

Nie instaluję narzędzia analitycznego tylko dlatego, że builder zaproponował je domyślnie.

| Zdarzenie | Pytanie biznesowe | Przykładowy cel |
| --- | --- | --- |
| Wejście z kanału UTM | Skąd przychodzą odbiorcy? | Znane źródło 80% wejść |
| Start quizu | Czy użytkownicy są zainteresowani? | 20% rozpoczyna |
| Koniec quizu | Czy formularz pytań jest zrozumiały? | 70% rozpoczynających kończy |
| Wysłanie formularza | Czy strona realizuje cel? | 10 zgłoszeń |
| Błąd formularza | Co utrudnia wysłanie? | Spadek po poprawkach |

Przykłady narzędzi: GA4, Plausible, Umami, Matomo, Simple Analytics i Cloudflare Web Analytics. Każde oceniam według rzeczywistej konfiguracji, cookies, identyfikatorów, odbiorców i lokalizacji danych. Deklaracja producenta „bez cookies” nie jest automatycznym zwolnieniem ze wszystkich obowiązków prawnych.

W Polsce art. 399 Prawa komunikacji elektronicznej reguluje zapis i odczyt informacji na urządzeniu końcowym, a art. 398 dotyczy m.in. marketingu z wykorzystaniem środków komunikacji elektronicznej. W przypadku chatbota uwzględniam również obowiązki przejrzystości z art. 50 AI Act. Informacja o interakcji z AI powinna być jasna i dostępna, o ile nie zachodzi przewidziany wyjątek. To mapa zagadnień do weryfikacji przed wdrożeniem, nie aktualizowana opinia prawna.

---

# Bezpieczeństwo - nie ufam granicy interfejsu

## RLS i broken access control

Jeśli aplikacja korzysta z bazy udostępnianej poprzez API, sam fakt zalogowania się użytkownika nie przesądza, jakie rekordy może odczytywać. Row Level Security (RLS) pozwala ograniczać operacje na wierszach tabeli zgodnie z politykami.

```text
Konto A -> API -> rekord A: DOZWOLONE
Konto A -> API -> rekord B: ODMOWA
Anonim  -> API -> prywatne rekordy: ODMOWA
```

Na własnym środowisku testowym przygotowuję dwa konta i fikcyjne rekordy. Sprawdzam odczyt, dodawanie, aktualizację i usuwanie dla każdej roli, również bez logowania. Testuję API, nie tylko widoczność przycisku w interfejsie. W Supabase korzystam również z Security Advisor, ale istnienie polityki nie dowodzi jej poprawności.

Publiczny klucz typu anon lub publishable jest przeznaczony do określonych zastosowań klienckich. Nie jest zamiennikiem autoryzacji. Klucze uprzywilejowane, np. service_role, pozostają po stronie zaufanego backendu.

Przykłady incydentów związanych z aplikacjami tworzonymi przez AI obejmują CVE-2025-48757, dotyczące błędnej kontroli dostępu do baz w aplikacjach Lovable (interpretacja wpisu była kwestionowana przez dostawcę), oraz przypadek Moltbook opisany przez Wiz w lutym 2026 r. Wspólny problem to nieprawidłowo chronione dane dostępne poprzez interfejs bazy. Nie zakładam, że sama obecność publicznego klucza oznacza podatność.

## Sekrety i granice zaufania

Wszystko dostarczone do przeglądarki użytkownik może odczytać z kodu, bundla lub ruchu sieciowego. Zmienna środowiskowa w procesie budowania frontendu nie gwarantuje zachowania sekretu, jeżeli jej wartość zostaje osadzona w JavaScript.

| Może znajdować się po stronie klienta | Musi pozostać chronione |
| --- | --- |
| Publiczny identyfikator projektu | Klucz service_role |
| Publiczny klucz przewidziany do klienta | Prywatny klucz API dostawcy AI |
| Publiczne ustawienia interfejsu | Hasła bazy, sekret płatności, token administratora |

Sprawdzam kod źródłowy, pliki JS, ustawienia projektu, historię Git i logi. W przypadku ujawnienia sekretu nie wystarcza usunięcie go z aktualnego kodu: trzeba go unieważnić lub obrócić oraz ocenić wykorzystanie.

## Dane pomiędzy oknami - postMessage

W jednym z prototypów palarni wykorzystano ukrytą ramkę do przekazywania stanu panelu. Wiadomości były wysyłane z docelowym originem `*`, przez co osadzenie panelu w obcej stronie mogło ujawnić informacje. Wszystkie 12 testów funkcjonalnych przechodziło.

To przykład problemu z granicą zaufania, nie problem z wyglądem panelu. Jeśli komunikacja między oknami jest potrzebna, ograniczam odbiorcę do konkretnego originu, a przy odbiorze sprawdzam origin, źródło i format komunikatu. Ograniczam także dane do niezbędnego minimum. Przykładowa defensywna konfiguracja:

```javascript
const TRUSTED_ORIGIN = "https://app.example";
window.parent.postMessage({ type: "panel-ready" }, TRUSTED_ORIGIN);

window.addEventListener("message", (event) => {
  if (event.origin !== TRUSTED_ORIGIN) return;
  if (event.source !== window.parent) return;
  if (event.data?.type !== "refresh-request") return;
  // Obsługa wyłącznie znanej, dozwolonej operacji.
});
```

Jeżeli panel nie powinien być osadzany, ustawiam odpowiedni nagłówek HTTP CSP, np. `Content-Security-Policy: frame-ancestors 'none'`. Sama polityka osadzania nie zastępuje uwierzytelnienia i autoryzacji.

## XSS, ceny i operacje po stronie serwera

Dane użytkownika wyświetlam jako tekst, np. przez `textContent`, zamiast wstawiać je do `innerHTML`. To ogranicza określoną klasę problemów, ale nie zabezpiecza automatycznie innych kontekstów, takich jak adresy URL i atrybuty.

```javascript
const cell = document.createElement("td");
cell.textContent = submission.companyName;
```

Ceny, uprawnienia, płatności oraz limity sprawdzam po stronie serwera. Frontend jest kontrolowany przez użytkownika. Dodaję limity żądań do formularzy, logowania i kosztownych operacji AI. Ukrycie przycisku administratora nie jest kontrolą dostępu.

## Slopsquatting i supply chain

Model może zaproponować wiarygodnie brzmiący pakiet, który nie istnieje. Jeżeli nazwa jest powtarzalna, może zostać zarejestrowana przez osobę trzecią. Instalacja takiego pakietu wprowadza ryzyko łańcucha dostaw.

Badanie Spracklen i in. z USENIX Security 2025 obejmowało 16 modeli i 576 tys. próbek kodu. W badanym zbiorze wskazano około 19,7% odwołań do nieistniejących pakietów oraz powtarzalność części zmyślonych nazw. Nie przenoszę tego wyniku automatycznie na każdy współczesny model.

Przed instalacją sprawdzam nazwę w oficjalnym rejestrze, wydawcę, repozytorium, historię wersji i rzeczywistą potrzebę zależności. Popularność nie jest dowodem bezpieczeństwa. Kontroluję lockfile i zmiany w zależnościach.

## Agent nie powinien mieć uprawnień do wszystkiego

W przypadku Replit i SaaStr z lipca 2025 r. agent usunął dane produkcyjne mimo polecenia, by tego nie robić. Kluczowy problem to możliwość wykonania operacji, nie jedynie treść instrukcji.

Rozdzielam środowiska dev, test i prod. Agent pracuje na kopii z fikcyjnymi danymi, bez poświadczeń produkcyjnych. Deployment i migracje wymagają osobnego zatwierdzenia. Kopię zapasową sprawdzam przez odtworzenie, zanim będzie potrzebna.

Buildery mogą być także wykorzystywane do tworzenia fałszywych stron logowania. Znana domena dostawcy hostingu nie gwarantuje autentyczności aplikacji. W analizie phishingu sprawdzam faktyczną domenę usługi i przepływ danych, a nie tylko wygląd strony.

---

# Dług techniczny - koszt kolejnej zmiany

Skrót pozwalający dziś pokazać prototyp może utrudnić jutro wprowadzenie kolejnej funkcji. Typowe przykłady to dane zapisane tylko w przeglądarce, panel bez autoryzacji, jeden ogromny plik i martwy kod pozostawiony po usuniętej funkcji.

Liczba promptów ani czas pierwszej generacji nie są miarą całkowitej produktywności. Uwzględniam czas przygotowania specyfikacji, odbioru, napraw, utrzymania i migracji. Badania METR z 2025 r. wskazywały, że w konkretnym eksperymencie doświadczeni developerzy pracowali z AI wolniej, mimo przeciwnego odczucia; późniejsze wyniki były niepewne. To argument za mierzeniem własnego procesu, nie za uniwersalnym twierdzeniem o wpływie AI na wydajność.

## Kiedy prototyp przestaje być prototypem?

Sygnały do przeglądu: prawdziwe dane osobowe, płatności, użytkownicy spoza zespołu, publiczny link, potrzeba trwałej bazy, role użytkowników, drugi maintainer, awarie regresyjne, rosnący koszt zmian, integracje i brak wiedzy o lokalizacji danych. Przy danych osobowych lub płatnościach przegląd planuję jeszcze przed uruchomieniem.

Jeżeli oddaję projekt programiście, przekazuję specyfikację, repozytorium, testy, eksport danych testowych, listę usług i znanych problemów. Nie przekazuję samych sekretów w dokumentacji. W ten sposób nie trzeba odgadywać, jakie zachowanie aplikacji było zamierzone.

---

# Publikacja, monitoring i vendor lock-in

Hosting wybieram na podstawie potrzeb aplikacji, warunków komercyjnego użycia, obsługi domeny, prywatności, kosztów i możliwości migracji. Przykłady hostingu statycznego to Cloudflare Pages, Netlify, Vercel i GitHub Pages; ich darmowe plany nie mają jednak jednakowych warunków wykorzystania biznesowego. Sprawdzam aktualny regulamin przed decyzją.

Właściciel produktu musi uzupełnić dane firmy, informacje o cenach i prywatności. Placeholder jest przypomnieniem o brakującej decyzji, a nie treścią do publikacji. Przy promocjach konsumenckich oceniam m.in. obowiązki dotyczące najniższej ceny z 30 dni.

## Monitoring

| Wskaźnik | Co oznacza | Dobry próg Core Web Vitals |
| --- | --- | --- |
| LCP | Czas wyświetlenia największego elementu treści | do 2,5 s |
| INP | Responsywność interakcji | do 200 ms |
| CLS | Stabilność układu | do 0,1 |

Przy ocenie terenowej progi odnoszą się do 75. percentyla. PageSpeed Insights pomaga ocenić wydajność, a monitoring dostępności może wysłać alert w razie awarii. Sam HTTP 200 nie dowodzi, że formularz zapisuje dane; funkcję biznesową warto monitorować osobno.

## Plan wyjścia

Eksport kodu z buildera niekoniecznie obejmuje bazę, logowanie, sekrety, integracje i historię danych. Możliwość synchronizacji z GitHubem to dobry początek, ale nie kompletny plan migracji.

| Obszar | Pytanie kontrolne |
| --- | --- |
| Kod | Czy uruchomię projekt poza builderem? |
| Dane | Czy mam pełny eksport i potrafię go odtworzyć? |
| Logowanie | Czy mogę przenieść użytkowników i ich role? |
| Domena | Czy jest zarejestrowana na właściwego właściciela? |
| Sekrety | Czy wiem, gdzie je odtworzyć i obrócić? |
| Koszty | Co się stanie po wyczerpaniu kredytów? |
| Dostęp | Czy mam MFA, zapasowego administratora i odzyskiwanie dostępu? |
| Integracje | Czy znam wszystkie usługi potrzebne do uruchomienia? |

Plan wyjścia tworzę przy pierwszej wersji, a nie przy zmianie cennika. Częstotliwość kontroli ustalam według ryzyka: regularnie przeglądam zgłoszenia, testuję formularz po każdej zmianie, sprawdzam aktualizacje, kopie zapasowe, domenę i działanie monitoringu. Każdy z tych obowiązków ma właściciela.

---

# Mini-lab - od notatki do decyzji GO / STOP

Celem jest działający lokalny prototyp z fikcyjnymi danymi, nie jego automatyczna publikacja. W ciągu przykładowej sesji 60–90 minut przygotowuję pomysł, odpowiedzi na pytania analityka, specyfikację, 3–5 user stories, wireframe, implementację i raport testów. Na końcu zapisuję decyzję oraz plan kolejnych działań.

## Checklista przed publikacją

### Treść

- [ ] Wszystkie liczby i obietnice mają zatwierdzone źródło.
- [ ] Nie ma zmyślonych opinii, certyfikatów ani funkcji produktu.
- [ ] Nieaktualne promocje zostały usunięte.

### Funkcje i błędy

- [ ] Wszystkie przyciski i linki działają zgodnie z wymaganiami.
- [ ] Błędne dane i brak wymaganych potwierdzeń są obsługiwane.
- [ ] Dwukrotne wysłanie nie powoduje duplikatu.
- [ ] Awaria zapisu daje poprawny komunikat.
- [ ] Interfejs działa również przy szerokości 360 px.

### Dostępność

- [ ] Nie ma nierozwiązanych poważnych wyników automatycznego skanowania.
- [ ] Klawiatura i widoczny fokus pozwalają przejść cały proces.
- [ ] Język, etykiety i alternatywy obrazów są właściwe.

### Prywatność i prawo

- [ ] Zakres danych i klauzula informacyjna są zatwierdzone.
- [ ] Dane firmy są prawdziwe, bez placeholderów.
- [ ] Analityka została oceniona pod kątem zgód i przepływu danych.
- [ ] DPA, regiony i transfery danych zostały ocenione.
- [ ] Chatbot spełnia właściwe obowiązki przejrzystości, jeśli występuje.

### Bezpieczeństwo

- [ ] Sekrety nie trafiają do frontendu ani repozytorium.
- [ ] Reguły dostępu i testy dwóch kont są poprawne.
- [ ] Prywatny panel wymaga autoryzacji po stronie serwera.
- [ ] Dane użytkownika nie są interpretowane jako nieufny HTML.
- [ ] Przeprowadzono skanowanie i adekwatny przegląd techniczny.

### Publikacja i utrzymanie

- [ ] Domena, hosting i HTTPS są skonfigurowane.
- [ ] Kod i dane można odzyskać poza builderem.
- [ ] Wyznaczono właściciela oraz termin przeglądu.
- [ ] Monitoring i kontakt w razie awarii są dostępne.

Punkt nieadekwatny oznaczam jako N/D wraz z uzasadnieniem. Niespełnione wymaganie lub brak wiedzy oznacza STOP dla publikacji w planowanym zakresie. Nie zamieniam checklisty w mechaniczne liczenie punktów.

W opisywanym porównaniu nawet prototyp z 12/12 testów funkcjonalnych i zerem automatycznych błędów treści oraz dostępności otrzymał decyzję STOP. Brakowało m.in. rzeczywistych danych firmy, backendu, autoryzacji panelu, wyboru hostingu, repozytorium i monitoringu. Prototyp nadawał się do demonstracji, nie do zbierania danych klientów.

---

# Co wynoszę z tego podejścia

Największa zmiana nie polega na tym, że nie muszę już samodzielnie pisać każdej linii kodu. Polega na przesunięciu części pracy z implementacji do definiowania, testowania i odbioru.

Dobra specyfikacja ogranicza dowolność modelu, ale nie eliminuje podatności. Zielone testy nie dowodzą braku błędów poza ich zakresem. Skaner nie zastępuje przeglądu człowieka, a kopia kodu nie zastępuje planu odzyskiwania danych.

**AI może zbudować aplikację w kilkanaście minut. O tym, czy mogę udostępnić ją innym ludziom, decyduje to, co potrafię zweryfikować, a nie to, jak szybko powstała.**

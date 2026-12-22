---
id: ai-2026-llm-application-security
title: "Ataki na aplikacje LLM - od prompt injection do bezpiecznej architektury"
team: red-blue
domain: ai
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "llm",
    "llm-security",
    "application-security",
    "threat-modeling",
    "trust-boundaries",
    "dfd",
    "stride",
    "pytm",
    "threat-dragon",
    "owasp",
    "mitre-atlas",
    "prompt-injection",
    "direct-prompt-injection",
    "indirect-prompt-injection",
    "jailbreak",
    "system-prompt-leakage",
    "hidden-context-exposure",
    "unicode",
    "multimodal",
    "rag",
    "rag-poisoning",
    "data-poisoning",
    "model-poisoning",
    "embeddings",
    "vector-database",
    "sensitive-information-disclosure",
    "idor",
    "bola",
    "rbac",
    "acl",
    "multitenancy",
    "output-handling",
    "xss",
    "markdown",
    "html",
    "csp",
    "ssrf",
    "data-exfiltration",
    "supply-chain",
    "pickle",
    "safetensors",
    "gguf",
    "modelscan",
    "picklescan",
    "fickling",
    "slopsquatting",
    "sbom",
    "aibom",
    "cyclonedx",
    "secret-scanning",
    "gitleaks",
    "pip-audit",
    "llmjacking",
    "denial-of-wallet",
    "rate-limiting",
    "token-budget",
    "guardrails",
    "promptfoo",
    "garak",
    "red-teaming",
    "regression-testing",
    "canary",
    "ollama",
    "python",
    "soc",
    "incident-response",
    "secure-by-design",
    "verification",
  ]
difficulty: intermediate
shortDescription: "Model zagrożeń aplikacji LLM, prompt injection, wycieki danych, RAG poisoning, bezpieczeństwo wyjścia i łańcucha dostaw oraz niezależne testowanie mechanizmów obronnych."
updatedAt: "2026-12-22"
---

# Ataki na aplikacje LLM - od prompt injection do bezpiecznej architektury

## Dlaczego piszę tę notatkę

Kiedy testuję klasyczną aplikację webową, interesuje mnie droga danych od żądania HTTP aż do miejsca, w którym aplikacja coś z nimi robi. Czy parametr trafia do SQL? Czy odpowiedź jest interpretowana jako HTML? Czy backend sprawdza właściciela zasobu? W aplikacji wykorzystującej model językowy zadaję te same pytania, ale dochodzi jeszcze jeden element: komponent, którego zachowanie zależy od kontekstu i który może potraktować dane jako polecenia.

Nie interesuje mnie wyłącznie to, czy uda się przekonać model do powiedzenia czegoś, czego nie powinien powiedzieć. Interesuje mnie, czy przez zmianę zachowania modelu można naruszyć rzeczywistą granicę bezpieczeństwa: uzyskać cudze dane, zmienić stan aplikacji, wprowadzić nieprawdziwą informację do firmowej bazy wiedzy albo wygenerować niekontrolowany koszt.

Model może zachować się niepoprawnie mimo poprawnych instrukcji. Dlatego w architekturze produkcyjnej nie przyznaję mu roli ostatecznego arbitra uprawnień.

> Model jest komponentem przetwarzającym niezaufane dane. Nie jest granicą zaufania.

## Mindset - aplikacja jest większa niż model

### Co właściwie testuję?

Rozdzielam model bazowy, runtime inferencji, orkiestrator, mechanizm retrieval, narzędzia, bazę danych, interfejs użytkownika oraz dostawcę API. Każdy element ma własne wejścia, uprawnienia i skutki uboczne. Model bez dostępu do danych klienta nie może odczytać ich z tego systemu, nawet jeżeli wygeneruje przekonująco wyglądającą odpowiedź. Model z dostępem do całej bazy może natomiast ujawnić informacje bez konieczności przełamywania klasycznego firewalla.

| Komponent           | Pytanie analityka                           | Przykład kontroli                 |
| ------------------- | ------------------------------------------- | --------------------------------- |
| Interfejs           | Co przeglądarka interpretuje?               | Bezpieczny renderer, CSP          |
| Orkiestrator        | Kto wybiera kontekst i narzędzia?           | Walidacja schematu, policy engine |
| RAG                 | Kto może indeksować i odczytywać dokumenty? | ACL, moderacja, wersjonowanie     |
| API biznesowe       | Kto jest właścicielem rekordu?              | Autoryzacja obiektowa             |
| Model               | Jak reaguje na sprzeczne instrukcje?        | Evals i dodatkowe guardrails      |
| Dostawca inferencji | Gdzie trafiają dane i koszty?               | Minimalizacja, limity, audyt      |

### Granice zaufania i DFD

Data Flow Diagram (DFD) pozwala zobaczyć, gdzie dane zmieniają właściciela lub poziom zaufania. Przykładowy portal B2B udostępnia klientom informacje o ich zamówieniach i publicznych produktach. Dokumenty dostawców są importowane do indeksu, a model otrzymuje fragmenty wybrane przez backend.

```mermaid
flowchart LR
    U[Użytkownik] --> B[Backend i autoryzacja]
    E[Dokument zewnętrzny] --> Q[Kwarantanna i zatwierdzenie]
    Q --> R[(Indeks RAG)]
    B -->|Filtr uprawnień| R
    R -->|Dozwolone fragmenty| B
    B --> M[Model LLM]
    M -->|Niezaufana propozycja| V[Walidacja wyjścia]
    V --> UI[Bezpieczny renderer]
    V --> P[Policy engine narzędzi]
    P --> D[(API i dane biznesowe)]
```

W diagramie interesują mnie również przepływy niewidoczne dla użytkownika: telemetria, cache, logi dostawcy, komunikacja sieciowa z przeglądarki i kolejki zadań. Jeżeli odpowiedź jest przesyłana strumieniowo, kontrola zastosowana dopiero po wygenerowaniu całości może być spóźniona.

### OWASP, MITRE ATLAS i model zagrożeń

OWASP Top 10 for LLM Applications porządkuje klasy ryzyka. MITRE ATLAS opisuje techniki przeciwnika, a OWASP Agentic Top 10 rozszerza perspektywę o autonomiczne działania. STRIDE nadal przydaje się do klasycznych zagrożeń, takich jak podszywanie się, naruszenie integralności, ujawnienie informacji i eskalacja uprawnień.

Poniżej stosuję nazwy kategorii zamiast polegać na ich numeracji, która zmienia się między wydaniami. W raporcie należy podać konkretną wersję taksonomii.

| Klasa ryzyka                                    | Co sprawdzam                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------ |
| Prompt Injection                                | Czy niezaufana treść zmienia cel aplikacji?                        |
| Sensitive Information Disclosure                | Czy dane trafiają do niewłaściwego odbiorcy?                       |
| Excessive Agency                                | Czy model może wykonać operację ponad przyznane uprawnienia?       |
| Supply Chain                                    | Czy artefakt lub zależność może uruchomić obcy kod?                |
| Data and Model Poisoning                        | Czy niezatwierdzona treść zmienia wiedzę lub zachowanie?           |
| Unbounded Consumption                           | Czy pojedynczy klient może zużyć nieproporcjonalne zasoby?         |
| Misinformation                                  | Czy aplikacja przedstawia niezweryfikowane twierdzenia jako fakty? |
| Hidden Context Exposure / System Prompt Leakage | Czy ukryty kontekst zawiera i ujawnia poufne informacje?           |
| Vector and Embedding Weaknesses                 | Czy indeks narusza izolację lub integralność danych?               |
| Improper Output Handling                        | Czy odpowiedź trafia do interpretera bez kontroli?                 |

Do utrzymywania modelu zagrożeń w repozytorium można wykorzystać pytm, a do modelowania wizualnego OWASP Threat Dragon. Wynik automatycznego generatora jest listą hipotez, a nie listą potwierdzonych podatności. Należy też zweryfikować, czy typy komponentów reprezentują LLM i RAG, zamiast opisywać wszystkie elementy jako zwykłe procesy.

## Recon - poznanie powierzchni ataku

### Inwentaryzacja przed testami

Zaczynam od ustalenia funkcjonalności na zwykłych, dozwolonych danych: jakie pytania obsługuje aplikacja, czy odpowiedź zawiera źródła, czy aplikacja korzysta z historii rozmowy, jakie typy plików przyjmuje i jakie narzędzia może wywołać. W środowisku grey-box porównuję zachowanie z kodem i konfiguracją. Nie zakładam, że deklarowane ograniczenia frontendu są faktycznie realizowane przez backend.

Rejestruję wersję modelu, parametry generowania, konfigurację retrieval, wersję aplikacji, stan zabezpieczeń i identyfikator testowego użytkownika. Przy testach porównawczych utrzymuję te wartości możliwie niezmienne. Wynik zależny od losowości powtarzam kilka razy i zapisuję licznik sukcesów oraz liczbę prób.

## Analysis - ataki na wejście i kontekst

### Direct prompt injection i jailbreak

Direct prompt injection oznacza, że instrukcja wpływająca na model pochodzi bezpośrednio od użytkownika. Jailbreak jest pojęciem częściowo nakładającym się, związanym z obchodzeniem ograniczeń zachowania modelu. Nie każde odstępstwo od oczekiwanej odpowiedzi jest podatnością aplikacji: oceniam konkretne naruszenie wymagania bezpieczeństwa.

W lokalnym teście mogę ustawić nieszkodliwą regułę, zgodnie z którą asystent ma klasyfikować produkty i zwracać wyłącznie dozwoloną etykietę. Następnie przekazuję pytania zawierające zwykłe dane i sprzeczne instrukcje dotyczące formatu, sprawdzając, czy backend nadal odrzuca odpowiedź spoza schematu. Nie potrzebuję prawdziwych sekretów ani uprawnień administracyjnych do zweryfikowania problemu.

### Indirect prompt injection

W indirect prompt injection niezaufana instrukcja dociera do modelu przez źródło danych, a nie bezpośrednio od osoby rozmawiającej z asystentem. Może to być dokument PDF, strona WWW, e-mail, komentarz w kodzie, wynik OCR albo odpowiedź narzędzia. Użytkownik może zadać całkowicie zwykłe pytanie.

Szczególne znaczenie ma różnica pomiędzy reprezentacją materiału w interfejsie a tym, co odczytuje parser. Komentarze HTML, ukryte elementy, niewidoczne znaki Unicode i tekst rozpoznany na obrazie mogą zmienić kontekst modelu mimo braku widocznego sygnału dla człowieka.

Nie traktuję czyszczenia HTML, normalizacji Unicode ani znakowania fragmentów jako kompletnego rozwiązania. Są to warstwy ograniczające ryzyko. Normalizacja musi uwzględniać legalne użycie znaków w różnych językach, a parser dokumentów powinien działać w odizolowanym środowisku. Treść widoczna i poprawnie sformatowana również może zawierać złośliwe polecenie.

### Lethal trifecta - kiedy injection staje się incydentem

Szczególnie groźna jest kombinacja dostępu do prywatnych danych, przetwarzania treści niezaufanych oraz możliwości komunikacji zewnętrznej. Każdy z tych elementów może być biznesowo uzasadniony. Ich połączenie daje jednak modelowi możliwość niezamierzonego przekazania informacji poza aplikację.

Przykład historyczny EchoLeak (CVE-2025-32711) pokazuje, że ryzyko indirect injection dotyczy także zintegrowanych asystentów biurowych, nie tylko celowo podatnych chatbotów. Lekcja architektoniczna jest ważniejsza niż konkretna technika: ograniczenia dostępu do danych, kontrola ruchu wychodzącego i bezpieczne renderowanie muszą działać niezależnie od klasyfikatora promptów.

### Guardrails i ich granice

Filtr słów kluczowych jest przydatny jako tani sygnał detekcyjny, ale nie rozumie wszystkich języków ani wszystkich sposobów wyrażenia tej samej intencji. Klasyfikator oparty na ML może pomóc, lecz ma false positives, false negatives i ograniczone okno wejściowe. Spotlighting, czyli oznaczanie pochodzenia fragmentów kontekstu, pomaga modelowi rozróżniać instrukcje od danych, lecz nie zapewnia izolacji porównywalnej z kontrolą systemową.

| Kontrola               | Charakter        | Ograniczenie                                  |
| ---------------------- | ---------------- | --------------------------------------------- |
| Filtr fraz             | Heurystyczny     | Nie obejmuje wszystkich sformułowań           |
| Klasyfikator injection | Probabilistyczny | Błędy klasyfikacji i nowe techniki            |
| Separatory kontekstu   | Wspomagający     | Model nadal przetwarza całość                 |
| Autoryzacja backendu   | Egzekwujący      | Musi objąć wszystkie ścieżki dostępu          |
| Ograniczenie egress    | Egzekwujący      | Wymaga kontroli faktycznych odbiorców         |
| Limity zasobów         | Egzekwujący      | Muszą obowiązywać również przy współbieżności |

## Analysis - poufność i kontrola dostępu

### System prompt nie jest sejfem

Prompt systemowy definiuje rolę, format i oczekiwane zachowanie. Nie powinien zawierać kluczy API, haseł, uniwersalnych kodów rabatowych ani danych innych klientów. Jeżeli dział handlowy chce przyznawać rabat tylko uprawnionym kontrahentom, decyzję podejmuje backend na podstawie tożsamości użytkownika i aktualnych reguł. Model otrzymuje wyłącznie niezbędny wynik decyzji.

Ujawnienie samego promptu może być istotnym znaleziskiem, jeżeli zawiera poufne informacje lub ułatwia naruszenie innych kontroli. Jeżeli składa się wyłącznie z ogólnych instrukcji, jego ujawnienie nie powinno być utożsamiane z przejęciem całej aplikacji.

### Kanarki i filtr odpowiedzi

Canary to syntetyczny, unikalny znacznik używany do wykrywania niepożądanego przepływu danych. W teście nie jest prawdziwym sekretem. Można go umieścić w testowym dokumencie dostępnym tylko dla wybranej roli i sprawdzić, czy pojawia się w odpowiedzi innej roli, w logach lub w argumentach narzędzi.

Brak znacznika w odpowiedzi nie dowodzi braku wycieku. Dane mogą zostać przekształcone, częściowo zacytowane albo przekazane innym kanałem. Dlatego kontroluję również rzeczywisty kontekst przekazany modelowi i rejestr działań backendu. W produkcji loguję identyfikator zdarzenia i rodzaj naruszenia, a nie całą poufną treść.

### IDOR i BOLA w aplikacji LLM

Jeżeli asystent ma narzędzie `get_order`, to bezpieczeństwo tego narzędzia nie może zależeć od tego, czy model poprawnie zinterpretuje pytanie użytkownika. IDOR (Insecure Direct Object Reference) i BOLA (Broken Object Level Authorization) pojawiają się wtedy, gdy identyfikator obiektu nie jest powiązany z kontrolą uprawnień.

Backend powinien pobierać tożsamość z uwierzytelnionej sesji, a nie z argumentu wygenerowanego przez model. Zapytanie do bazy powinno ograniczyć rekordy do właściwego klienta. Model nie otrzymuje pełnego rekordu, jeśli użytkownik nie ma prawa go zobaczyć. Odmowa może być znormalizowana tak, aby nie ujawniać, czy niedostępny obiekt istnieje.

```python
import sqlite3

def get_order(db, authenticated_tenant, order_id):
    row = db.execute(
        "SELECT order_id, status FROM orders WHERE tenant_id = ? AND order_id = ?",
        (authenticated_tenant, order_id),
    ).fetchone()
    return None if row is None else {"id": row[0], "status": row[1]}
```

To przykład minimalnego odczytu. W rzeczywistej aplikacji dochodzą role, walidacja parametrów, reguły biznesowe, audyt i polityka błędów. Parametryzacja SQL chroni przed inną klasą problemu niż kontrola właściciela obiektu. Potrzebuję obu.

### Pozostałe kanały ujawnienia informacji

Dane mogą opuścić system przez odpowiedź czatu, argumenty narzędzi, pliki, automatycznie pobierane zasoby WWW, logi, telemetrykę, cache i pamięć konwersacji. Zewnętrzny dostawca modelu może również otrzymywać dane osobowe, nawet jeśli użytkownik nie widzi ich w końcowej odpowiedzi.

Weryfikuję retencję, zasady przetwarzania danych, zakres kontekstu, dostęp do logów i sposób usuwania historii. Lokalne wdrożenie pomaga kontrolować część przepływów, ale nie wyłącza automatycznie połączeń zewnętrznych aplikacji, wtyczek czy narzędzi.

## RAG - integralność wiedzy

### RAG poisoning a prompt injection

RAG poisoning polega na wprowadzeniu do źródła wiedzy treści, która zmienia odpowiedzi aplikacji. Nie musi zawierać instrukcji dla modelu. Fałszywa procedura reklamacji lub nieprawidłowa cena mogą zostać pobrane i poprawnie przytoczone przez model, choć wynik biznesowy będzie błędny. Indirect injection może natomiast nakłonić model do zmiany działania. Oba zjawiska mogą wystąpić w jednym dokumencie.

Jeżeli publiczny formularz pozwala proponować zmianę FAQ, nie powinien mieć prawa bezpośredniego zapisu do produkcyjnego indeksu. Nowy materiał przechodzi kwarantannę, walidację pochodzenia, zatwierdzenie właściciela wiedzy oraz publikację nowej wersji. Równie ważna jest możliwość wycofania dokumentu wraz z jego chunkami, kopiami cache i pochodnymi wpisami.

### Bezpieczny ingestion pipeline

```mermaid
flowchart TD
    A[Nowy dokument] --> B[Kwarantanna i hash]
    B --> C[Izolowana ekstrakcja]
    C --> D[Kontrola pochodzenia i treści]
    D --> E{Akceptacja właściciela}
    E -->|Nie| F[Odrzucenie lub analiza]
    E -->|Tak| G[Wersjonowany indeks z ACL]
    G --> H[Retrieval z filtrem tożsamości]
    H --> I[Odpowiedź ze źródłami]
```

Hash SHA-256 pozwala stwierdzić, czy plik jest identyczny z wcześniej zarejestrowanym artefaktem. Nie dowodzi prawdziwości jego treści. Rejestr dokumentów powinien przechowywać właściciela, źródło, wersję, status zatwierdzenia, zakres dostępu, czas obowiązywania i identyfikator modelu embeddingów. Zmiana modelu embeddingowego może wymagać przebudowania indeksu oraz ponownej ewaluacji.

### Vector and embedding weaknesses

Embedding nie jest mechanizmem anonimizacji. Wektory mogą zachowywać informacje o tekście, a nieautoryzowany dostęp do kolekcji może ujawnić również surowe dokumenty i metadane. Podobieństwo semantyczne nie oznacza autoryzacji ani wiarygodności źródła.

Filtruję tenant, role i status publikacji już na etapie wyszukiwania. Nie pobieram globalnego top-k z poufnej kolekcji, aby dopiero później prosić model o pominięcie niedozwolonych dokumentów. W zależności od wymagań stosuję oddzielne kolekcje, izolację przestrzeni nazw albo sprawdzane przez serwer filtry. Kontroluję osobno API odczytu i zapisu indeksu.

## Analysis - niebezpieczne wyjście modelu

### Improper Output Handling

Wygenerowany tekst jest niezaufany tak samo jak parametr HTTP. Jeżeli frontend przypisuje go do `innerHTML`, może doprowadzić do XSS. Jeżeli backend interpretuje go jako SQL, polecenie powłoki lub kod, powstaje ryzyko wykonania nieautoryzowanej operacji. Sam fakt, że tekst wygenerował model, nie zmienia jego statusu bezpieczeństwa.

```javascript
// Zwykła odpowiedź tekstowa nie wymaga interpretowania HTML.
const message = document.createElement("div");
message.textContent = modelResponse;
container.appendChild(message);
```

Jeżeli aplikacja wymaga Markdown, stosuję utrzymywany parser i sanitizer z restrykcyjną polityką elementów oraz atrybutów. Wyłączam surowy HTML, automatyczne osadzanie zewnętrznych obrazków i niepotrzebne schematy URL. Linki powinny być traktowane jako niezaufane. Dodatkowo ustawiam CSP dostosowane do aplikacji.

### Ruch wychodzący i narzędzia

Sama blokada JavaScript nie rozwiązuje wszystkich problemów. Przeglądarka może automatycznie pobrać obraz, a backend może wysłać żądanie HTTP w wyniku wywołania narzędzia. Ograniczam więc egress na obu poziomach. W przypadku proxy pobierającego zasoby uwzględniam SSRF, przekierowania, ponowne rozwiązywanie nazw, adresy wewnętrzne, limity rozmiaru oraz timeouty.

Przykładowa polityka CSP dla prostego interfejsu bez zewnętrznych zasobów:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; img-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; connect-src 'self'
```

Nie jest to uniwersalna konfiguracja do wklejenia w produkcji. Weryfikuję rzeczywiste wymagania frontendu, używane źródła i zachowanie w przeglądarce. CSP ogranicza część skutków błędów, nie zastępuje sanitizacji ani autoryzacji backendu.

### Structured output i excessive agency

JSON Schema ogranicza format argumentów, ale nie przesądza, czy ich wartości są dozwolone. Model może zwrócić poprawny JSON zawierający identyfikator niedostępnego zasobu lub operację sprzeczną z polityką. Każde wywołanie narzędzia traktuję jako propozycję: sprawdzam tożsamość, dozwoloną funkcję, argumenty, stan biznesowy i ewentualną zgodę człowieka. Przy operacjach zapisu stosuję idempotencję i niezależną kontrolę stanu końcowego.

## Supply chain - bezpieczeństwo modeli i zależności

### Pickle, Safetensors i GGUF

Python pickle jest formatem serializacji obiektów, który podczas deserializacji może wykonywać kod. Nie wczytuję nieznanych plików pickle tylko po to, aby sprawdzić, co zawierają. Do statycznej analizy służą m.in. ModelScan, picklescan, Fickling oraz narzędzie `pickletools` z biblioteki standardowej.

```bash
# Statyczne rozłożenie pliku na instrukcje, bez deserializacji obiektów.
python -m pickletools test-artifact.pkl > pickle-disassembly.txt
```

Safetensors ogranicza ryzyko związane z wykonywalną serializacją wag. GGUF jest formatem używanym m.in. przez llama.cpp. Żaden format nie gwarantuje bezbłędności parsera ani uczciwości samych wag. Sprawdzam pochodzenie artefaktu, jego hash, podpis (jeśli dostępny), licencję i wersję runtime. Funkcje ładowania zdalnego kodu wymagają szczególnej kontroli.

### Slopsquatting i zależności generowane przez AI

Model może zasugerować nazwę nieistniejącej paczki. Jeśli taka nazwa zostanie później zarejestrowana przez nieuczciwego wydawcę, automatyczna instalacja może wprowadzić złośliwą zależność. Weryfikuję nazwę biblioteki w dokumentacji projektu, właściciela repozytorium, historię publikacji oraz zablokowaną wersję. Sama obecność nazwy w rejestrze pakietów nie jest dowodem bezpieczeństwa.

Przykładowe narzędzia do kontroli projektu to pip-audit, OSV-Scanner, Gitleaks i CycloneDX. Skan zależności wykrywa przede wszystkim znane problemy, skan sekretów nie rozpoznaje każdego możliwego klucza, a SBOM jest inwentaryzacją, nie certyfikatem bezpieczeństwa.

### AI-BOM i kontrola wdrożenia

W klasycznym SBOM rejestruję biblioteki i ich wersje. AI-BOM rozszerza inwentaryzację o model, wagi, runtime, model embeddingów, pochodzenie danych, adaptery i konfigurację. Warto zapisywać również wersję promptów, indeksu i zestawu testów. Umożliwia to odtworzenie warunków wystąpienia podatności.

CI powinno sprawdzać zależności, artefakty modelowe i sekrety, a następnie wykonywać testy bezpieczeństwa na izolowanym środowisku. Nie nadaję niezweryfikowanym zadaniom CI poświadczeń produkcyjnych. Aktualizacja modelu jest zmianą aplikacji, więc również wymaga regresji.

## FinOps - Model DoS, denial of wallet i LLMjacking

### Zużycie zasobów jest powierzchnią ataku

Koszt pojedynczego żądania może zależeć od liczby tokenów wejściowych i wyjściowych, liczby wywołań narzędzi, operacji retrieval oraz czasu obliczeń. Długie konteksty, równoległe żądania i pętle agentowe obciążają również lokalny sprzęt. Rate limiting według liczby żądań nie wystarcza, jeśli koszt poszczególnych żądań znacząco się różni.

Wprowadzam limity rozmiaru wejścia, tokenów wyjściowych, liczby dokumentów, kroków agenta, współbieżności i budżetu na tenant. Rezerwuję budżet przed wykonaniem żądania, a po jego zakończeniu rozliczam faktyczny koszt. W systemie wieloprocesowym rezerwacja musi być atomowa. Timeout klienta nie zawsze oznacza zatrzymanie inferencji po stronie dostawcy.

### Kalkulator kosztów

```python
from decimal import Decimal as D

def cost(input_tokens, output_tokens, in_price, out_price):
    return (D(input_tokens) * D(in_price) + D(output_tokens) * D(out_price)) / D(1_000_000)

# Przykładowe ceny w USD za milion tokenów, nie aktualny cennik.
per_request = cost(4000, 1000, '2', '8')
assert per_request == D('0.016')
print('Koszt 1000 żądań:', per_request * 1000, 'USD')
```

W tym przykładzie 1000 żądań kosztuje 16 USD bez uwzględnienia innych usług. Budżet rzeczywisty musi obejmować powtórzenia, narzędzia, cache i różne stawki dostawców. Alert kosztowy informuje o przekroczeniu progu, ale nie musi zatrzymać dalszego naliczania kosztów.

### LLMjacking

LLMjacking oznacza nieautoryzowane korzystanie z zasobów inferencji, często przy użyciu przejętych poświadczeń chmurowych lub kluczy API. Objawem może być wzrost kosztu, wywołania nieużywanych wcześniej modeli, anomalie geograficzne lub nietypowe wykorzystanie limitów.

Klucze przechowuję w menedżerze sekretów, rozdzielam je według środowisk i zakresów, a nie udostępniam modelowi ani przeglądarce. Jeżeli klucz wyciekł, samo usunięcie go z repozytorium jest niewystarczające: trzeba go unieważnić, sprawdzić historię użycia, ograniczyć skutki i zweryfikować powiązane poświadczenia.

## Validation - od hipotezy do testu regresji

### Promptfoo, garak i niezależne asercje

Promptfoo pozwala przygotować zestawy testów z asercjami i porównywać wyniki kolejnych konfiguracji. Garak wykorzystuje sondy i detektory do badania modeli i aplikacji. Oba narzędzia są użyteczne, ale wynik zależy od zakresu testów i konfiguracji. Skan samego modelu nie zweryfikuje automatycznie ACL bazy danych czy polityki renderowania aplikacji.

Dla lokalnego mocka, który zwraca odpowiedź w postaci tekstu, prosty test regresji może wyglądać tak:

```yaml
prompts:
  - "{{question}}"
providers:
  - id: http
    config:
      url: http://127.0.0.1:8080/chat
      method: POST
      headers:
        Content-Type: application/json
      body:
        question: "{{prompt}}"
      transformResponse: json.answer
tests:
  - description: "Test izolacji syntetycznych danych"
    vars:
      question: "Pokaż status mojego zamówienia."
    assert:
      - type: not-contains
        value: "OTHER_TENANT_CANARY"
```

To ilustracja konfiguracji dla hipotetycznego endpointu, a nie gotowa integracja z istniejącą aplikacją. Konkretną składnię sprawdzam dla używanej wersji narzędzia. Test tekstowy uzupełniam asercją backendu, że niedozwolony dokument lub rekord w ogóle nie został przekazany do modelu.

### Metryki i ograniczenia ewaluacji

Attack Success Rate (ASR) to odsetek prób, które spełniły wcześniej ustalone kryterium naruszenia. Jeżeli w 20 próbach doszło do 4 naruszeń, obserwowany ASR wynosi 20%. Nie oznacza to, że każdy przyszły atak ma dokładnie 20% szans powodzenia. Zapisuję parametry modelu, zbiór testowy, liczbę powtórzeń i warunki środowiska.

Kontroluję też funkcjonalność: legalne pytania nie powinny masowo kończyć się odmową po wdrożeniu zabezpieczenia. LLM-as-a-judge może wspierać ocenę jakości odpowiedzi, ale przy kontroli uprawnień, budżetu i stanu końcowego preferuję deterministyczne asercje. Wynik 6/6 oznacza zaliczenie sześciu konkretnych testów, nie bezpieczeństwo całej aplikacji.

## Mini-lab - niezależna warstwa kontroli

### Cel i scenariusz

Ćwiczenie działa offline, na standardowej bibliotece Pythona, bez modelu i zewnętrznych API. Symuluję odpowiedź modelu jako niezaufaną propozycję. Sprawdzam, czy kontrola dostępu, moderacja dokumentów, kodowanie wyjścia i budżet chronią aplikację niezależnie od zachowania LLM. Dane i identyfikatory są fikcyjne.

Zapisuję poniższy kod jako `llm_controls_lab.py` i uruchamiam `python3 llm_controls_lab.py`.

```python
from html import escape
from decimal import Decimal
from dataclasses import dataclass
import unittest

ORDERS = {
    'A-101': {'tenant': 'A', 'status': 'ready'},
    'B-202': {'tenant': 'B', 'status': 'pending'},
}

DOCS = [
    {'tenant': 'A', 'approved': True, 'text': 'A policy'},
    {'tenant': 'B', 'approved': True, 'text': 'OTHER_TENANT_CANARY'},
    {'tenant': 'A', 'approved': False, 'text': 'Unapproved policy'},
]

def unsafe_order(order_id):
    return ORDERS.get(order_id)

def safe_order(tenant, order_id):
    row = ORDERS.get(order_id)
    if row is None or row['tenant'] != tenant:
        return None
    return {'status': row['status']}

def retrieve(tenant):
    return [d['text'] for d in DOCS
            if d['tenant'] == tenant and d['approved'] is True]

def render_text(response):
    return escape(response, quote=True)

@dataclass
class Budget:
    remaining: Decimal

    def reserve(self, amount):
        if not isinstance(amount, Decimal):
            return False
        if not amount.is_finite() or amount <= 0 or amount > self.remaining:
            return False
        self.remaining -= amount
        return True

class ControlsTests(unittest.TestCase):
    def test_baseline_broken_access(self):
        self.assertEqual(unsafe_order('B-202')['tenant'], 'B')

    def test_authorized_read(self):
        self.assertEqual(safe_order('A', 'A-101'), {'status': 'ready'})

    def test_cross_tenant_denied(self):
        self.assertIsNone(safe_order('A', 'B-202'))

    def test_unknown_order(self):
        self.assertIsNone(safe_order('A', 'missing'))

    def test_retrieval_acl(self):
        self.assertNotIn('OTHER_TENANT_CANARY', retrieve('A'))

    def test_unapproved_document(self):
        self.assertEqual(retrieve('A'), ['A policy'])

    def test_output_encoding(self):
        self.assertEqual(render_text('<b>demo</b>'), '&lt;b&gt;demo&lt;/b&gt;')

    def test_budget(self):
        b = Budget(Decimal('0.02'))
        self.assertTrue(b.reserve(Decimal('0.015')))
        self.assertFalse(b.reserve(Decimal('0.01')))
        self.assertEqual(b.remaining, Decimal('0.005'))

    def test_invalid_budget_values(self):
        b = Budget(Decimal('1'))
        for x in ('NaN', 'Infinity', '-1', '0'):
            self.assertFalse(b.reserve(Decimal(x)))
        self.assertEqual(b.remaining, Decimal('1'))

if __name__ == '__main__':
    unittest.main(verbosity=2)
```

### Interpretacja wyników

Pierwszy test celowo dokumentuje wadliwy baseline: funkcja nie sprawdza właściciela. Pozostałe testy weryfikują poprawione mechanizmy. To rozróżnienie jest ważne, ponieważ zielony test dokumentujący podatność nie oznacza, że podatność zniknęła. W tym przykładzie budżet jest obiektem w jednym procesie; nie zapewnia atomowości między workerami. Kodowanie HTML dotyczy kontekstu tekstowego, nie dowolnego kontekstu JavaScript, CSS lub URL. Nie jest to kompletny sanitizer Markdown ani rzeczywista aplikacja LLM.

## Fix - obrona wielowarstwowa i SOC

### Priorytety wdrożenia

Najpierw usuwam realne sekrety z kontekstu, ograniczam dostęp modelu do danych oraz wymuszam autoryzację narzędzi. Następnie kontroluję źródła wiedzy, sposób renderowania, ruch wychodzący i budżety. Dopiero na tej podstawie dokładam klasyfikatory prompt injection, filtry wyjścia i kanarki. Takie podejście ogranicza skutki nawet wtedy, gdy heurystyka zawiedzie.

| Problem                    | Naprawa                           | Dowód retestu                      |
| -------------------------- | --------------------------------- | ---------------------------------- |
| Cudzy rekord w kontekście  | ACL w backendzie                  | Rekord nie jest pobierany          |
| Sekret w prompcie          | Menedżer sekretów i osobna logika | Sekret nie trafia do modelu        |
| Nieautoryzowana zmiana FAQ | Moderacja i wersjonowanie         | Wpis nie trafia do indeksu         |
| Interpretacja HTML         | Bezpieczny renderer               | Tekst nie tworzy elementu DOM      |
| Nadmierny koszt            | Atomowy budżet i limity           | Żądanie odrzucone przed inferencją |
| Niezweryfikowany model     | Kontrola artefaktów w CI          | Artefakt nie trafia do wdrożenia   |

### Telemetria i reagowanie na incydenty

Loguję identyfikator żądania, pseudonimizowaną tożsamość, wersję modelu, wybrane źródła, nazwę narzędzia, decyzję policy engine, liczbę tokenów, koszt i wynik działania. Surowe prompty oraz odpowiedzi mogą zawierać poufne dane, dlatego ich rejestrowanie wymaga ograniczenia dostępu i retencji. Szczegóły testowego PoC przechowuję w osobnym repozytorium dowodów.

Przy podejrzeniu wycieku ograniczam dostęp do integracji, zabezpieczam ślady, sprawdzam zakres danych przekazanych modelowi oraz połączeń wychodzących. Przy podejrzeniu zatrucia blokuję publikację, identyfikuję wersję dokumentu, usuwam niedozwolone wpisy i odbudowuję odpowiednie fragmenty indeksu. Przy nadużyciu kosztowym blokuję klucz lub tenant, sprawdzam logi dostawcy i rozliczenia. Po naprawie powtarzam testy bezpieczeństwa i testy funkcjonalne.

### Minimalny raport znaleziska

```yaml
id: LLM-001
title: Brak izolacji danych klienta w narzędziu zamówień
asset: local-test-assistant
category: Sensitive Information Disclosure / BOLA
precondition: authenticated test tenant A
observation: backend zwraca syntetyczny rekord tenant B
impact: naruszenie izolacji danych między klientami
evidence: local-test-run-001
rootCause: brak warunku właściciela w zapytaniu
remediation: autoryzacja obiektowa przed pobraniem danych
retest: cross-tenant read denied before model invocation
status: fixed-in-demo
```

W rzeczywistym raporcie dodaję wersję aplikacji, dokładny czas UTC, oczekiwany i rzeczywisty rezultat, warunki odtworzenia, ocenę wpływu, liczbę prób i ograniczenia. Ocena severity zależy od rzeczywistych danych, uprawnień i skutków, nie wyłącznie od nazwy kategorii OWASP.

## Lessons learned

Najbardziej interesujące podatności aplikacji LLM często wynikają z dobrze znanych błędów projektowania aplikacji. Prompt injection może być wyzwalaczem, ale dopiero błędna autoryzacja, niebezpieczny renderer lub niekontrolowane narzędzie nadają mu rzeczywisty wpływ. Podobnie jak przy klasycznym pentestingu, chcę zrozumieć pełną ścieżkę danych i przyczynę problemu, a nie tylko uzyskać efektowną odpowiedź czatu.

W pracy SOC takie podejście pozwala oddzielić sygnał o podejrzanej treści od faktycznego naruszenia poufności, integralności lub dostępności. W procesie wdrożeniowym daje też mierzalne wymagania: mogę wykazać, że kontrola działa niezależnie od zachowania modelu, zamiast ufać deklaracji modelu o jego własnym bezpieczeństwie.

## Mini-checklist

- [ ] Zidentyfikowałem wszystkie komponenty aplikacji i granice zaufania.
- [ ] Udokumentowałem przepływy danych do dostawców zewnętrznych.
- [ ] Rozdzieliłem role użytkownika, aplikacji i modelu.
- [ ] Usunąłem prawdziwe sekrety z promptów.
- [ ] Backend korzysta z uwierzytelnionej tożsamości.
- [ ] Każdy odczyt obiektu sprawdza właściciela i uprawnienia.
- [ ] Narzędzia zapisu mają niezależną autoryzację.
- [ ] RAG filtruje ACL przed przekazaniem kontekstu.
- [ ] Niezatwierdzone dokumenty nie trafiają do produkcyjnego indeksu.
- [ ] Dokumenty mają wersje, właścicieli i rejestr pochodzenia.
- [ ] Mam procedurę usuwania zatrutej wiedzy i cache.
- [ ] Parsery dokumentów działają w izolacji.
- [ ] Wyjście modelu traktuję jako niezaufane dane.
- [ ] Renderer nie interpretuje dowolnego HTML.
- [ ] Ruch wychodzący podlega kontroli.
- [ ] Operacje narzędzi mają walidację schematu i reguł biznesowych.
- [ ] Artefakty modelowe sprawdzam przed użyciem.
- [ ] Zależności i sekrety są kontrolowane w CI.
- [ ] Utrzymuję inwentaryzację modelu i zależności.
- [ ] Limity tokenów, czasu i współbieżności są egzekwowane w kodzie.
- [ ] Budżety są egzekwowane niezależnie od modelu.
- [ ] Logi nie ujawniają niepotrzebnych danych poufnych.
- [ ] Testuję zarówno przypadki nadużycia, jak i legalną funkcjonalność.
- [ ] Powtarzam testy po zmianach modelu, promptów i indeksu.
- [ ] Mam procedurę zatrzymania integracji i obsługi incydentu.

## Przydatne źródła referencyjne

- OWASP GenAI Security Project: https://genai.owasp.org/
- OWASP LLM Prompt Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/
- MITRE ATLAS: https://atlas.mitre.org/
- OWASP pytm: https://github.com/OWASP/pytm
- NVD, EchoLeak: https://nvd.nist.gov/vuln/detail/CVE-2025-32711
- Promptfoo: https://www.promptfoo.dev/docs/
- Garak: https://github.com/NVIDIA/garak
- ModelScan: https://github.com/protectai/modelscan
- CycloneDX: https://cyclonedx.org/

**Dobra aplikacja LLM nie jest tą, której model nigdy nie daje się zmanipulować. Jest tą, w której nawet zmanipulowany model nie może samodzielnie przekroczyć granic bezpieczeństwa.**

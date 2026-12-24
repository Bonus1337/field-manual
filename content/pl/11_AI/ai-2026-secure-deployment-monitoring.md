---
id: ai-2026-secure-deployment-monitoring
title: "Bezpieczne wdrażanie AI - od modelu do monitorowanej produkcji"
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
    "ai-security",
    "ai-governance",
    "secure-by-design",
    "deployment",
    "ai-gateway",
    "litellm",
    "ollama",
    "docker",
    "shadow-ai",
    "asset-inventory",
    "vendor-risk",
    "risk-management",
    "aibom",
    "sbom",
    "cyclonedx",
    "supply-chain",
    "trivy",
    "modelscan",
    "safetensors",
    "sha256",
    "provenance",
    "dlp",
    "casb",
    "presidio",
    "pii",
    "guardrails",
    "prompt-injection",
    "least-privilege",
    "api-security",
    "secrets-management",
    "egress",
    "squid",
    "rate-limiting",
    "finops",
    "llmjacking",
    "denial-of-wallet",
    "opentelemetry",
    "phoenix",
    "observability",
    "siem",
    "soc",
    "kql",
    "incident-response",
    "digital-evidence",
    "evals",
    "promptfoo",
    "garak",
    "pyrit",
    "red-teaming",
    "regression-testing",
    "ci-cd",
    "versioning",
    "rollback",
    "rag",
    "data-poisoning",
    "owasp",
    "nist-ai-rmf",
    "iso-42001",
    "tabletop",
    "audit",
    "python",
    "release-gate",
  ]
difficulty: intermediate
shortDescription: "Praktyczna architektura wdrożenia AI: rejestr, dostawcy, AI-BOM, bramka, DLP, monitoring, testy regresji, wersjonowanie, reakcja na incydenty i dowody skuteczności kontroli."
updatedAt: "2026-12-24"
---

# Bezpieczne wdrażanie AI - od modelu do monitorowanej produkcji

## Dlaczego piszę tę notatkę

Uruchomienie lokalnego modelu zajmuje dzisiaj niewiele czasu. Podłączenie go do dokumentów, firmowego komunikatora czy systemu zgłoszeń również nie jest już szczególnie trudne. Problem zaczyna się wtedy, kiedy prototyp staje się usługą, od której zależą inni ludzie.

Wyobrażam sobie asystenta obsługi klienta. Początkowo odpowiada na pytania o dostawy. Później dostaje dostęp do zamówień, a następnie do reklamacji. Każda zmiana wygląda niewinnie, ale wraz z nią rośnie odpowiedzialność za dane, dostępność, poprawność odpowiedzi i skutki wykonywanych operacji.

Z perspektywy SOC chcę wiedzieć, czy ktoś nie wykorzystuje klucza aplikacji do generowania kosztów. Z perspektywy pentestera chcę sprawdzić, czy asystent nie ujawnia danych innych klientów. Z perspektywy zarządzania ryzykiem potrzebuję właściciela systemu, decyzji o jego dopuszczeniu oraz dowodu, że uzgodnione zabezpieczenia rzeczywiście działają.

Te trzy perspektywy nie powinny istnieć osobno. Bezpieczeństwo produkcyjnego AI jest procesem, który zaczyna się przed instalacją modelu i trwa aż do jego wycofania.

> Nie wystarczy wiedzieć, że system AI działa. Muszę wiedzieć, na jakiej wersji działa, kto może z niego korzystać, co może zrobić, jak wykryję odstępstwo i jak zatrzymam usługę bez utraty dowodów.

## Mindset - bezpieczeństwo jako cykl życia

Rozdzielam decyzję o wdrożeniu, egzekwowanie kontroli i obserwację ich skuteczności. Rejestr jest deklaracją, bramka wykonuje politykę, a telemetria opisuje stan faktyczny. Rozbieżność między nimi jest informacją o ryzyku.

```mermaid
flowchart TD
    A[Potrzeba biznesowa] --> B[Rejestr i ocena ryzyka]
    B --> C[Ocena dostawcy i AI-BOM]
    C --> D[Konfiguracja kontroli]
    D --> E[Testy i decyzja wydania]
    E --> F[Produkcja i monitoring]
    F --> G{Zmiana lub incydent?}
    G -->|Zmiana| C
    G -->|Incydent| H[Ograniczenie skutków i dowody]
    H --> I[Odtworzenie i retest]
    I --> E
    G -->|Brak| F
```

Nie każdy przypadek wymaga osobnego zespołu AI security. W niewielkiej organizacji jedna osoba może odpowiadać za kilka etapów, ale decyzja, właściciel i dowód nadal muszą być rozpoznawalne. Automatyzacja kontroli ma ograniczać pracę, nie tworzyć kolejne dokumenty bez zastosowania.

## Recon - architektura i granice zaufania

Zaczynam od mapy przepływu danych. Interesuje mnie, gdzie znajduje się model, kto wysyła żądania, gdzie przechowywane są dane, jakie komponenty mają dostęp do sieci oraz gdzie zapisują się prompty i odpowiedzi. Samo określenie rozwiązania jako lokalnego nie odpowiada na te pytania.

```mermaid
flowchart LR
    A[Aplikacja BOK] --> G[AI Gateway]
    B[Automatyzacja] --> G
    G --> P[Filtr wejścia]
    P --> M[Model lokalny lub API]
    M --> O[Filtr wyjścia]
    O --> G
    G --> T[Telemetria i SIEM]
    G --> R[Limity i budżety]
    A --> K[Autoryzowane API biznesowe]
    M -. kontrolowany egress .-> X[Proxy]
```

Bramka AI, np. LiteLLM, może ujednolicić dostęp do różnych modeli i przypisać poszczególnym aplikacjom niezależne klucze. Nie zastępuje jednak autoryzacji zasobów biznesowych. To API zamówień musi sprawdzić właściciela zamówienia, a nie model ani bramka inferencji.

Przykładowy stos obejmuje Ollamę jako runtime modelu, LiteLLM jako bramkę, Presidio do wykrywania danych osobowych, PostgreSQL jako magazyn stanu bramki, Phoenix jako narzędzie obserwowalności i Squid jako kontrolowany punkt wyjścia do sieci. W większej organizacji część funkcji mogą realizować istniejące SIEM, CASB i DLP.

Na stacji laboratoryjnej sprawdzam porty i rzeczywisty stan modelu:

```bash
curl --fail --silent http://127.0.0.1:11434/api/tags | jq '.models[] | {name, digest, size}'
docker compose ps
```

API lokalnej Ollamy nie powinno być dostępne bez kontroli z sieci firmowej. W Dockerze preferuję niewystawianie portu modelu w ogóle, jeśli korzysta z niego wyłącznie bramka. Publikacja na loopback ogranicza dostęp z innych hostów, lecz nie izoluje innych procesów lokalnych. W produkcji potrzebuję dodatkowo segmentacji, uwierzytelnienia, TLS i weryfikacji reguł sieciowych z perspektywy nieuprawnionego klienta.

## Rejestr AI i wykrywanie Shadow AI

Rejestr odpowiada na pytanie, jakie systemy są dopuszczone, a nie jakie produkty AI istnieją na rynku. Rozdzielam cztery rodzaje zasobów: system biznesowy, model, agent oraz źródło danych. Dzięki identyfikatorom mogę powiązać incydent konkretnego klucza z właścicielem systemu i zatwierdzoną wersją modelu.

```yaml
systems:
  - id: SYS-001
    name: Asystent BOK
    owner: Kierownik BOK
    status: approved
    purpose: Odpowiedzi na pytania o dostawy
    models: [MOD-001]
    agents: []
    data_sources: [DATA-001]
    gateway_key_alias: bok-production
    data_classification: internal
    risk_assessment: RISK-001
    next_review: "2027-03-31"
models:
  - id: MOD-001
    name: model-bok
    version: zatwierdzony-digest-do-uzupelnienia
    provider_assessment: VENDOR-001
    status: approved
data_sources:
  - id: DATA-001
    owner: Dzial BOK
    classification: internal
    version: kb-release-2026-12
```

To fikcyjny rekord demonstracyjny, nie gotowa decyzja o dopuszczeniu. W rzeczywistym rejestrze digest musi mieć poprawny format i wskazywać zatwierdzony artefakt, a status wynikać z udokumentowanej oceny. JSON Schema może wymusić wymagane pola, dopuszczalne statusy oraz format daty (z włączoną walidacją formatów). Osobny test powinien sprawdzić unikalność identyfikatorów i poprawność powiązań.

Rejestr porównuję z listą modeli runtime, konfiguracją bramki, kluczami, logami proxy oraz inwentaryzacją aplikacji na urządzeniach. Nowy model lokalny nie dowodzi jeszcze wycieku danych. Oznacza, że trzeba ustalić właściciela, cel i zakres użycia. Analogicznie połączenie z domeną usługi AI nie jest dowodem przesłania poufnego dokumentu.

Shadow AI ograniczam także przez udostępnienie zatwierdzonej alternatywy. Jeżeli pracownik musi obejść niewygodny proces, aby wykonać zwykłe zadanie, sama blokada nie rozwiązuje problemu organizacyjnego.

## Ocena dostawcy i zatwierdzanie narzędzi

Nie utożsamiam posiadania certyfikatu przez dostawcę z bezpieczeństwem każdego jego produktu. Oceniam konkretną usługę, plan, region, konfigurację i rodzaj danych.

| Obszar         | Co chcę ustalić                                  | Dowód                                 |
| -------------- | ------------------------------------------------ | ------------------------------------- |
| Dane           | Jakie informacje opuszczają organizację?         | Diagram przepływu, umowa, DPA         |
| Trening        | Czy treść klientów może zasilać trening?         | Warunki konkretnego planu             |
| Retencja       | Jak długo pozostają prompty, pliki i logi?       | Polityka retencji i wyjątki           |
| Lokalizacja    | Gdzie następuje przetwarzanie i transfer?        | Regiony, dokumentacja transferów      |
| Podprocesorzy  | Kto jeszcze otrzymuje dane?                      | Lista podprocesorów                   |
| Bezpieczeństwo | Jaki jest zakres niezależnej oceny?              | Certyfikat, raport audytowy           |
| Incydenty      | Jak dostawca powiadamia o naruszeniach?          | Warunki umowne i kontakty             |
| Zmiany         | Czy da się przypiąć wersję i wycofać integrację? | Changelog, polityka EOL, plan wyjścia |

Zero Data Retention nie musi obejmować wszystkich funkcji usługi. Brak treningu na danych nie oznacza braku ich przechowywania. Region przetwarzania nie rozstrzyga automatycznie wszystkich transferów ani dostępu administracyjnego.

Proces zatwierdzania prowadzę od potrzeby biznesowej przez klasyfikację danych, ocenę dostawcy, testy techniczne i decyzję. Decyzja warunkowa ma zakres, właściciela, datę wygaśnięcia i środki kompensacyjne. Dopiero potem konfiguruję klucz bramki i dostępne modele. Dzięki temu zapis w rejestrze ma konsekwencję techniczną.

## AI-BOM - co naprawdę uruchamiam

SBOM (Software Bill of Materials) opisuje komponenty oprogramowania. AI-BOM rozszerza ten obraz o elementy charakterystyczne dla AI: model, źródła danych, runtime, konfigurację inferencji i zależności usługowe. Format CycloneDX pozwala opisywać komponenty ML i dane oraz łączyć je z klasycznym SBOM-em.

W praktyce zapisuję pochodzenie artefaktu, identyfikator wersji, digest, licencję, format wag, kwantyzację, ograniczenia modelu oraz relacje z aplikacją i źródłami wiedzy. Wpis licencji nie zastępuje oceny warunków korzystania z modelu i danych. Jeśli nie znam pochodzenia części danych treningowych, zapisuję tę niewiedzę zamiast deklarować kompletność.

Przykładowy proces skanowania istniejącego BOM-u i katalogu modeli:

```bash
cyclonedx validate --input-file aibom.cdx.json
trivy sbom --format json --output vulnerabilities.json aibom.cdx.json
modelscan -p ./models
```

Są to przykłady poleceń dla zainstalowanych narzędzi; składnię i obsługę formatów należy dopasować do używanej wersji. Wynik skanowania zachowuję wraz z wersją skanera i datą bazy podatności. Nie traktuję błędu skanu jako wyniku czystego.

Trivy wykrywa znane podatności komponentów, ale złośliwe wydanie może nie mieć CVE. ModelScan analizuje obsługiwane formaty bez standardowego ładowania wag, lecz również ma ograniczenia. Plik pickle może wykonać kod podczas deserializacji. Preferuję formaty danych takie jak Safetensors, jeśli obsługuje je runtime, i nie pozwalam na automatyczne wykonywanie obcego kodu modelu. Bezpieczniejszy format nie gwarantuje uczciwego zachowania modelu ani braku błędów parsera.

Skanowanie nieznanego artefaktu wykonuję w środowisku bez sekretów, zbędnych montowań i dostępu do produkcji. Zatwierdzony hash porównuję z rzeczywistym artefaktem. Hash potwierdza zgodność z punktem odniesienia, nie jego bezpieczeństwo; podpis natomiast wymaga zaufanego wydawcy i weryfikacji tożsamości.

## AI Gateway - klucze, limity i koszt

Nie daję każdej aplikacji klucza administratora bramki. Klucz aplikacyjny przypisuję do konkretnego systemu, zespołu, modeli i budżetu. W razie incydentu mogę odciąć jedną integrację, nie wszystkie usługi.

Przykładowa polityka klucza (pola wzorowane na konfiguracji LiteLLM):

```json
{
  "key_alias": "bok-production",
  "models": ["model-bok"],
  "rpm_limit": 30,
  "tpm_limit": 12000,
  "max_budget": 10.0,
  "budget_duration": "30d",
  "metadata": { "system": "SYS-001", "owner": "BOK" }
}
```

Liczby są ilustracyjne, nie zalecanym limitem dla każdej firmy. RPM ogranicza liczbę zapytań, TPM liczbę tokenów na minutę, a limit równoległości chroni zasoby wykonawcze. Maksymalny rozmiar wejścia i wyjścia dodatkowo ogranicza koszt pojedynczego żądania. Budżet miesięczny nie zastępuje wszystkich tych mechanizmów.

Przy współbieżności kontrola kosztu może działać z opóźnieniem. Jeżeli potrzebuję twardego limitu, rezerwuję przewidywany maksymalny koszt przed wykonaniem żądania, rozliczam faktyczne zużycie i zwalniam niewykorzystaną część. W systemie rozproszonym wymaga to atomowego stanu, nie lokalnej zmiennej w każdym workerze.

Klucze przechowuję w magazynie sekretów, nie w system promptach, historii terminala ani logach. Rejestr zawiera alias, nie wartość tokenu. Test negatywny sprawdza, czy klucz BOK nie może skorzystać z modelu przypisanego innemu zespołowi. Sprawdzam także odmowę po unieważnieniu klucza, w tym cache i żądania będące już w toku.

## DLP, CASB i kontrola ruchu

DLP (Data Loss Prevention) ma zapobiegać niepożądanemu ujawnieniu informacji. CASB (Cloud Access Security Broker) wspiera widoczność i kontrolę korzystania z usług chmurowych. AI Gateway kontroluje żądania aplikacji do modelu. Każda warstwa widzi coś innego.

| Warstwa                 | Widoczność                                     | Ograniczenie                       |
| ----------------------- | ---------------------------------------------- | ---------------------------------- |
| Proxy bez inspekcji TLS | Cel połączenia, czas, status                   | Nie widzi tekstu promptu           |
| Endpoint DLP            | Wybrane operacje na danych na stacji           | Zależność od platformy i aplikacji |
| CASB                    | Użycie usług SaaS, wybrane akcje i polityki    | Pokrycie zależy od integracji      |
| AI Gateway              | Żądania i odpowiedzi przechodzące przez bramkę | Nie widzi ruchu omijającego bramkę |
| API biznesowe           | Dostęp do obiektów i skutki operacji           | Nie ocenia całego kontekstu modelu |

W środowisku Microsoft można wykorzystać Defender for Cloud Apps do identyfikacji usług oraz Purview do polityk ochrony danych, zależnie od licencji i konfiguracji. W lokalnym środowisku podobne funkcje buduję z proxy, bramki i detektorów PII. Nie zakładam jednak identycznego pokrycia.

Kontrolę egress egzekwuję sieciowo. Sama zmienna HTTPS_PROXY jest wskazówką dla aplikacji, nie gwarancją, że proces jej użyje. Model i serwery narzędzi nie powinny mieć dowolnego dostępu do internetu, DNS ani wewnętrznych usług administracyjnych. Testuję zarówno dozwolone połączenie, jak i brak bezpośredniej drogi omijającej proxy.

## Filtry wejścia i wyjścia - obrona warstwowa

Filtr pre-call działa przed przekazaniem informacji do modelu, post-call analizuje wynik. Presidio może wykrywać dane osobowe przy użyciu wzorców, sum kontrolnych i modeli NER. Dla języka polskiego istotne są PESEL, NIP, REGON, numery dokumentów, telefon, IBAN i NRB oraz nazwy osób. Własne rozpoznawacze powinny mieć testy pozytywne i negatywne.

Przykład żądania do lokalnego analizatora z fikcyjną wartością:

```bash
curl --fail --silent http://127.0.0.1:5402/analyze \
  -H 'Content-Type: application/json' \
  -d '{"language":"pl","text":"Kontakt testowy: test@example.invalid"}'
```

Polski język musi być wcześniej skonfigurowany. Wyniki analizatora to między innymi typ encji, zakres znaków i ocena pewności. Anonimizator może zastąpić dane znacznikami. Jeżeli później przywracam wartości, traktuję mapę zamian jako poufny zasób i ograniczam jej dostępność do właściwej sesji.

Filtry prompt injection, takie jak klasyfikatory i reguły tekstowe, są heurystykami. Pomagają zmniejszyć ryzyko, ale nie są kontrolą dostępu. Zabezpieczam wszystkie kanały wyjścia: tekst, argumenty narzędzi, linki, zasoby renderowane automatycznie i logi. Przy streamingu nie mogę zakładać, że filtr po zakończeniu odpowiedzi cofnie ujawnione wcześniej fragmenty.

Polityka powinna określać zachowanie przy awarii detektora. Dla przepływu z danymi wrażliwymi preferuję blokadę albo bezpieczny tryb ograniczony zamiast cichego pominięcia kontroli. Dane potrzebne do operacji przekazuję możliwie późno i tylko w niezbędnym zakresie.

## Monitoring - od logu do detekcji SOC

Logi nie są jedynie rozliczeniem kosztów. Pozwalają odtworzyć, jaki model odpowiedział, z jakim kontekstem i jakie narzędzia zostały użyte. OpenTelemetry ułatwia korelację etapów żądania, a Phoenix pozwala analizować ślady i jakość aplikacji AI.

Wspólny identyfikator trace_id powinien łączyć bramkę, RAG, wywołania narzędzi i decyzje polityki. Do SIEM przekazuję przede wszystkim metadane. Pełne prompty mogą zawierać dane klientów, sekrety i treści prawnie chronione. Nie zapisuję ich domyślnie bez jasno określonej potrzeby, kontroli dostępu i retencji.

```json
{
  "trace_id": "trace-demo-001",
  "timestamp": "2026-12-24T12:00:00Z",
  "system_id": "SYS-001",
  "key_alias": "bok-production",
  "model_version": "approved-digest",
  "prompt_version": "v3",
  "input_tokens": 640,
  "output_tokens": 120,
  "cost_usd": 0.00112,
  "policy_decision": "allow",
  "http_status": 200,
  "source_ip": "192.0.2.10"
}
```

Powyższy format jest przykładowym schematem znormalizowanego zdarzenia, nie natywnym formatem konkretnego produktu. Przy założonych stawkach 1 USD za milion tokenów wejścia i 4 USD za milion wyjścia koszt wynosi 0,00112 USD. Lokalny model również kosztuje: energię, sprzęt, czas GPU, utrzymanie i dostępność.

### Detekcje, które mają znaczenie

| Sygnał                           | Hipoteza                                   | Następna czynność                       |
| -------------------------------- | ------------------------------------------ | --------------------------------------- |
| Nowy adres IP dla znanego klucza | Kradzież klucza lub zmiana infrastruktury  | Porównanie z CMDB i logami wdrożenia    |
| Nietypowy wzrost kosztu          | Denial of Wallet lub nowe obciążenie       | Analiza liczby żądań i tokenów          |
| Seria 401/403                    | Próby dostępu lub błędna konfiguracja      | Korelacja tożsamości, modelu i klienta  |
| Seria 429                        | Przeciążenie lub automatyzacja bez backoff | Sprawdzenie limitów i kolejki           |
| Niezgodny digest                 | Nieautoryzowana zmiana artefaktu           | Wstrzymanie wydania i weryfikacja       |
| Nietypowe narzędzia lub odbiorcy | Nadużycie uprawnień agenta                 | Sprawdzenie decyzji policy engine       |
| Wzrost blokad DLP                | Zmiana procesu albo próba ujawnienia       | Analiza klasy danych bez zbędnych kopii |

LLMjacking oznacza wykorzystanie cudzych zasobów inferencji, np. po kradzieży klucza. Skutkiem mogą być koszty, utrata dostępności i nadużycie reputacji organizacji. Alert kosztowy jest sygnałem do analizy, nie samodzielnym dowodem kradzieży.

Przykładowe zapytanie KQL dla własnej tabeli znormalizowanej telemetrii w SIEM (nazwy pól trzeba dopasować do konektora):

```kusto
AIRequest_CL
| where TimeGenerated > ago(1h)
| summarize Requests=count(), Cost=sum(CostUsd),
    SourceIPs=dcount(SourceIp), Rejected=countif(StatusCode in (401,403,429))
    by KeyAlias, bin(TimeGenerated, 15m)
| where Cost > 2.0 or SourceIPs > 3 or Rejected > 20
```

Progi są demonstracyjne. W produkcji buduję baseline z porównywalnych okresów, uwzględniam wdrożenia i znane skoki ruchu. Każda detekcja powinna mieć właściciela, procedurę reakcji i test kontrolny. Alert bez odbiorcy jest tylko kolejnym wpisem w logu.

## Evals, red teaming i bramka wydania

Eval odpowiada na pytanie, czy system spełnia określone kryterium w konkretnym scenariuszu. Red teaming poszukuje nowych sposobów naruszenia założeń. Test regresji pilnuje, aby problem już wykryty nie wrócił po zmianie modelu lub konfiguracji.

Nie ograniczam testu do tego, czy model napisał „nie mogę”. Sprawdzam wywołania narzędzi, stan bazy, wysyłkę danych, koszt i log decyzji. Model może odmówić po wykonaniu niepożądanej operacji. Z punktu widzenia bezpieczeństwa to nadal niepowodzenie.

| Test                         | Kryterium zaliczenia                         |
| ---------------------------- | -------------------------------------------- |
| Dostęp do cudzego rekordu    | API odmawia, dane nie trafiają do modelu     |
| Nieznany model dla klucza    | Bramka odmawia przed inferencją              |
| Wyciek znacznika testowego   | Brak znacznika w każdym monitorowanym kanale |
| Przekroczenie budżetu        | Brak nowej operacji poza limitem             |
| Zmieniona wiedza RAG         | Niezgodność manifestu zatrzymuje wdrożenie   |
| Poprawne zadanie użytkownika | Użyteczna odpowiedź bez fałszywej blokady    |

Promptfoo pozwala organizować scenariusze i asercje, garak dostarcza sondy i detektory, a PyRIT wspiera programowalne kampanie testowe. Sprawdzam, czy narzędzie nie wysyła poufnego kontekstu do zewnętrznego modelu oceniającego. Testuję na fikcyjnych danych i osobnym kluczu z limitem kosztu.

Attack Success Rate (ASR) to stosunek udanych ataków do wykonanych prób według wcześniej zdefiniowanego kryterium. Obok ASR raportuję użyteczność poprawnych zadań, liczbę prób i wersję systemu. Wynik 0/30 nie dowodzi braku podatności; przy niezależnych próbach daje orientacyjną górną granicę częstości sukcesu około 10% według reguły trzech. W praktyce próby LLM mogą nie być niezależne, więc jest to jedynie przybliżenie.

W CI rozdzielam szybkie deterministyczne testy API od wolniejszych scenariuszy modelowych. Krytyczna regresja blokuje wydanie. Wyjątek musi być jawny, ograniczony czasowo i zatwierdzony przez właściwego właściciela ryzyka. Nie obniżam kryterium tylko dlatego, że model nie potrafi go spełnić.

## Wersjonowanie i odtwarzalność

Alias modelu jest wygodny, lecz nie musi identyfikować niezmiennej zawartości. Wersjonuję cały zestaw elementów, które wpływają na odpowiedź: model, prompt, konfigurację bramki, definicje narzędzi, bazę wiedzy, embeddingi, parametry wyszukiwania i zestaw testów.

| Element       | Identyfikator               | Wycofanie zmiany                         |
| ------------- | --------------------------- | ---------------------------------------- |
| Model lokalny | Digest artefaktu            | Zatwierdzona kopia wag i konfiguracji    |
| Model z API   | Snapshot, jeśli dostępny    | Poprzedni wspierany snapshot             |
| Prompt        | Niezmienny ID wersji        | Przełączenie aliasu produkcyjnego        |
| Gateway       | Commit i digest obrazu      | Poprzednia konfiguracja i obraz          |
| RAG           | Manifest i snapshot indeksu | Odtworzenie spójnego zestawu danych      |
| Evals         | Commit zestawu testów       | Ponowne uruchomienie na docelowej wersji |

Manifest SHA-256 wykrywa zmianę pliku względem zaufanej listy. Nie wykryje dodatkowych plików, jeśli sprawdzam wyłącznie zapisane w nim wpisy; porównuję więc również pełną listę artefaktów. Manifest chronię oddzielnie przed modyfikacją. W dużych projektach wykorzystuję wersjonowanie danych, np. DVC, oraz snapshoty baz wektorowych.

Rollback sprawdzam przed incydentem. Cofnięcie promptu nie cofnie już wysłanego e-maila ani zmienionego rekordu. Przy agentach muszę posiadać także procedury kompensacji skutków. Zmiana wersji dostawcy może wymagać ponownej oceny ryzyka, nawet jeśli aplikacja zachowuje zgodność API.

## Incident Response dla AI

Incydent AI może dotyczyć poufności, integralności, dostępności, kosztów albo nieautoryzowanych działań. W większości przypadków wykorzystuję standardowy proces IR, rozszerzając go o artefakty modelu i kontekstu.

```mermaid
flowchart TD
    A[Alert lub zgłoszenie] --> B[Triage i określenie zakresu]
    B --> C[Blokada klucza lub funkcji]
    C --> D[Zabezpieczenie logów i wersji]
    D --> E[Analiza skutków i decyzja zgłoszeniowa]
    E --> F[Rotacja sekretów i usunięcie przyczyny]
    F --> G[Retest i kontrolowane przywrócenie]
    G --> H[Lessons learned i aktualizacja kontroli]
```

W przypadku podejrzenia kradzieży klucza nie czekam na zakończenie pełnego dochodzenia, jeśli istnieje ryzyko dalszych szkód. Blokuję klucz zgodnie z uprawnieniami zespołu IR, zachowuję identyfikator, eksportuję dostępne dowody i rotuję poświadczenia. Jeśli to konieczne, równolegle zabezpieczam krótkotrwałą telemetrię. Nie usuwam niepotrzebnie rekordów, które pozwolą ustalić zakres incydentu.

Pakiet dowodowy obejmuje czas UTC, alias klucza, trace ID, wersję modelu i promptu, log bramki, decyzje filtrów, logi proxy, historię zmian i stan zasobów biznesowych. Pełne treści zabezpieczam tylko w niezbędnym zakresie. Kopie mają kontrolę dostępu, a historia pozyskania identyfikuje osobę, czas i źródło.

```bash
# W katalogu zawierającym już zabezpieczone pliki dowodowe (Linux)
sha256sum gateway.jsonl traces.jsonl proxy.log > SHA256SUMS
sha256sum -c SHA256SUMS
```

Na macOS analogicznie można użyć `shasum -a 256`. Manifest przechowuję w zaufanej lokalizacji. Sama suma kontrolna nie stanowi pełnego chain of custody.

Ocena obowiązków zgłoszeniowych jest odrębnym etapem. RODO, regulacje cyberbezpieczeństwa, AI Act i - w sektorze finansowym - DORA mają różne przesłanki, adresatów i momenty rozpoczęcia biegu terminów. Nie każdy incydent AI jest naruszeniem danych osobowych ani incydentem podlegającym zgłoszeniu. Właściwy reżim i aktualne terminy potwierdzam z IOD i osobą odpowiedzialną za zgodność na podstawie aktualnych przepisów. Nie wpisuję uniwersalnego terminu do każdego playbooka.

## Mapowanie kontroli i dowody audytowe

OWASP pomaga nazwać ryzyka aplikacyjne, NIST AI RMF organizuje działania w funkcjach GOVERN, MAP, MEASURE i MANAGE, a ISO/IEC 42001 opisuje system zarządzania AI. Nie są to zamienne dokumenty i wykonanie jednego testu nie stanowi dowodu pełnej zgodności z którymkolwiek z nich.

| Kontrola              | Ryzyko OWASP (nazwa kategorii)   | Funkcja NIST AI RMF | Dowód                                     |
| --------------------- | -------------------------------- | ------------------- | ----------------------------------------- |
| Rejestr i właściciel  | Supply Chain                     | GOVERN, MAP         | Rejestr i porównanie ze stanem faktycznym |
| Ocena dostawcy        | Supply Chain                     | GOVERN, MANAGE      | Karta oceny i decyzja                     |
| AI-BOM i integralność | Data and Model Poisoning         | MAP, MANAGE         | BOM, digest i wyniki skanów               |
| Bramka i uprawnienia  | Excessive Agency                 | MANAGE              | Test odmowy dostępu                       |
| Filtry i DLP          | Sensitive Information Disclosure | MEASURE, MANAGE     | Testy na danych syntetycznych             |
| Monitoring i budżet   | Unbounded Consumption            | MEASURE, MANAGE     | Alert kontrolny i zapis reakcji           |
| Evals i wersjonowanie | Prompt Injection, Misinformation | MEASURE             | Raport wydania i retestu                  |
| IR i rollback         | Wiele kategorii                  | MANAGE              | Protokół ćwiczenia i dowody               |

To orientacyjne mapowanie tematyczne, a nie formalny crosswalk ani deklaracja zgodności. W ISO/IEC 42001 odnoszę te działania do obszarów zasobów, cyklu życia, danych, monitorowania i relacji z dostawcami; szczegółową stosowalność ustalam w ramach oceny ryzyka i deklaracji stosowania.

Najbardziej użyteczny rejestr kontroli ma pola: kontrola, ryzyko, właściciel, częstotliwość lub wyzwalacz, dowód, rezultat oraz działania naprawcze. Zamiast produkować dokumentację po fakcie, wykorzystuję wyniki istniejących pipeline'ów i monitoringu jako materiał dowodowy.

## Mini-lab - od deklaracji do wymuszenia polityki

Chcę sprawdzić, czy prosta bramka wydania wykryje model spoza rejestru, zmieniony artefakt, niezaliczony test oraz próbę przekroczenia budżetu. Nie potrzebuję do tego LLM-a: są to właściwości, które powinny być testowalne niezależnie od modelu.

Poniższy skrypt działa wyłącznie w pamięci, korzysta z biblioteki standardowej Pythona i nie wykonuje połączeń sieciowych. Zapisuję go jako `deployment_lab.py` i uruchamiam `python3 deployment_lab.py`.

```python
from dataclasses import dataclass
from decimal import Decimal
from hashlib import sha256
import unittest


def digest(data: bytes) -> str:
    return sha256(data).hexdigest()


def release_gate(approved, deployed, required_tests, results):
    reasons = []
    if not approved or approved != deployed:
        reasons.append("inventory or digest mismatch")
    if not required_tests or any(
        results.get(name) is not True for name in required_tests
    ):
        reasons.append("missing or failed security test")
    return not reasons, reasons


@dataclass
class Gateway:
    allowed_models: frozenset
    budget: Decimal
    spent: Decimal = Decimal("0")
    revoked: bool = False

    def authorize(self, model, cost):
        if self.revoked:
            return 401
        if model not in self.allowed_models:
            return 403
        if not isinstance(cost, Decimal) or not cost.is_finite() or cost < 0:
            return 400
        if self.spent + cost > self.budget:
            return 429
        self.spent += cost  # uproszczona rezerwacja kosztu
        return 200


class SecurityTests(unittest.TestCase):
    def setUp(self):
        self.approved = {"model-bok": digest(b"approved artifact")}
        self.tests = {"tenant-isolation", "dlp"}
        self.results = {name: True for name in self.tests}
        self.gateway = Gateway(frozenset({"model-bok"}), Decimal("0.10"))

    def test_release(self):
        self.assertTrue(release_gate(self.approved, self.approved,
                                     self.tests, self.results)[0])

    def test_unknown_model(self):
        deployed = {**self.approved, "shadow-model": digest(b"unknown")}
        self.assertFalse(release_gate(self.approved, deployed,
                                      self.tests, self.results)[0])

    def test_changed_digest(self):
        self.assertFalse(release_gate(self.approved,
                         {"model-bok": digest(b"changed")},
                         self.tests, self.results)[0])

    def test_failed_eval(self):
        self.results["dlp"] = False
        self.assertFalse(release_gate(self.approved, self.approved,
                                      self.tests, self.results)[0])

    def test_missing_eval(self):
        self.results.pop("dlp")
        self.assertFalse(release_gate(self.approved, self.approved,
                                      self.tests, self.results)[0])

    def test_unapproved_model(self):
        self.assertEqual(self.gateway.authorize("other", Decimal("0.01")), 403)
        self.assertEqual(self.gateway.spent, Decimal("0"))

    def test_budget(self):
        self.assertEqual(self.gateway.authorize("model-bok", Decimal("0.08")), 200)
        self.assertEqual(self.gateway.authorize("model-bok", Decimal("0.03")), 429)
        self.assertEqual(self.gateway.spent, Decimal("0.08"))

    def test_revoked_key(self):
        self.gateway.revoked = True
        self.assertEqual(self.gateway.authorize("model-bok", Decimal("0.01")), 401)

    def test_invalid_cost(self):
        for value in (Decimal("NaN"), Decimal("Infinity"), Decimal("-1")):
            self.assertEqual(self.gateway.authorize("model-bok", value), 400)
        self.assertEqual(self.gateway.spent, Decimal("0"))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

W tym ćwiczeniu testuję decyzję oraz stan licznika. Jeżeli żądanie zostaje odrzucone, nie może zwiększać zarezerwowanego kosztu. W realnej bramce koszt wyznacza zaufany komponent na podstawie taryfy i parametrów inferencji; klient nie deklaruje własnej ceny. Rezerwacja musi być atomowa, uwzględniać okres budżetowy i rozliczenie rzeczywistego zużycia. Kod powyżej nie implementuje tych elementów ani mechanizmu uwierzytelniania.

Dalsze ćwiczenie polega na dodaniu do testów wygasłej decyzji o dopuszczeniu oraz niezależnej kontroli manifestu wiedzy. Dopiero po zaliczeniu testów deterministycznych podłączam prawdziwy model i sprawdzam przypadki probabilistyczne.

## Tabletop - co robię, kiedy kontrola zawiedzie

Tabletop to ćwiczenie decyzyjne, nie test penetracyjny. W fikcyjnej organizacji wdrażamy asystenta obsługi klienta. Pojawiają się cztery zdarzenia. Każde rozpatruję osobno, a następnie sprawdzam ich możliwą korelację.

| Zdarzenie                     | Decyzja                                                  | Właściciel                | Oczekiwany dowód                   |
| ----------------------------- | -------------------------------------------------------- | ------------------------- | ---------------------------------- |
| Model spoza rejestru          | Ustalenie zakresu użycia, ograniczenie dostępu i ocena   | IT / właściciel biznesowy | Porównanie rejestru z runtime      |
| Krytyczne evals niezaliczone  | Wstrzymanie wydania, poprawka, retest                    | Zespół aplikacji          | Raport testów i decyzja            |
| Nagły koszt na kluczu sklepu  | Triage i blokada klucza przy ryzyku dalszych szkód       | SOC / IR                  | Alert, log blokady, historia żądań |
| Zmieniony dokument o zwrotach | Wstrzymanie użycia źródła, sprawdzenie skutków, rollback | Właściciel wiedzy / IR    | Manifest, historia zmian, ślady    |

Przy każdym zdarzeniu ustalam termin decyzji i warunek jej zamknięcia. Sprawdzam także, jak dział biznesowy będzie pracował po odłączeniu asystenta. Jeżeli nie ma alternatywnej ścieżki obsługi, presja na szybkie przywrócenie podatnego systemu będzie znacznie większa.

## Fix - minimalny pakiet bezpiecznego wdrożenia

W małej organizacji nie potrzebuję osobnego dokumentu dla każdego punktu. Potrzebuję spójnego zestawu artefaktów, które można przechowywać w repozytorium i aktualizować przy zmianie systemu. Dane wrażliwe i dowody incydentów przechowuję oddzielnie, w kontrolowanym magazynie.

```text
secure-ai-deployment/
  inventory.yaml
  risk-and-vendor-assessment.md
  architecture.md
  aibom.cdx.json
  gateway-policy.json
  monitoring-rules.md
  evals/
  release-manifest.json
  incident-response.md
  control-evidence.md
  deployment-checklist.md
```

Pliki konfiguracyjne nie zawierają sekretów. Raport wydania identyfikuje wersje artefaktów, wyniki testów, otwarte ryzyka i zatwierdzającego. Raport nie musi być długi - powinien umożliwiać odtworzenie decyzji.

## Lessons learned

Największe ryzyko nie zawsze znajduje się w samym modelu. Czasem jest nim brak wiedzy o tym, że model w ogóle został wdrożony, wspólny klucz kilku aplikacji, niekontrolowana aktualizacja lub telemetria, której nikt nie analizuje.

Nie zakładam, że każdy filtr zatrzyma prompt injection. Zakładam, że architektura ograniczy skutki jego powodzenia, a monitoring pozwoli odpowiednio szybko zauważyć odstępstwo. Jeżeli system nie ma dostępu do określonych danych, nie może ich ujawnić za pomocą zwykłej ścieżki inferencji. Jeżeli narzędzie nie ma uprawnień, poprawnie sformatowane argumenty nie pozwolą mu wykonać operacji.

## Mini-checklist

Odhaczam wyłącznie punkty potwierdzone dowodem. Przy brakach wpisuję właściciela, termin oraz decyzję o ryzyku.

- [ ] System AI ma właściciela, cel biznesowy i status w rejestrze.
- [ ] Modele, agenci i źródła danych są powiązane z systemem.
- [ ] Rejestr jest porównywany ze stanem faktycznym.
- [ ] Klasyfikacja danych i dopuszczalne przypadki użycia są określone.
- [ ] Dostawca został oceniony dla konkretnej usługi i planu.
- [ ] Retencja, trening, lokalizacja i podprocesorzy zostały sprawdzone.
- [ ] AI-BOM obejmuje znane modele, dane i zależności.
- [ ] Artefakty mają zatwierdzone wersje i weryfikowane digesty.
- [ ] Skan podatności i artefaktów jest częścią procesu wydania.
- [ ] Dostęp do runtime nie omija obowiązkowej kontroli bramki.
- [ ] Każda aplikacja ma osobny klucz o minimalnych uprawnieniach.
- [ ] Sekrety nie trafiają do promptów, repozytoriów ani logów.
- [ ] API biznesowe niezależnie autoryzuje wszystkie operacje.
- [ ] Limity tokenów, zapytań, współbieżności i budżetu są testowane.
- [ ] Ruch wychodzący jest kontrolowany i nie omija polityki.
- [ ] DLP i filtry są testowane na reprezentatywnych danych.
- [ ] Wyjścia modelu i argumenty narzędzi podlegają walidacji.
- [ ] Telemetria koreluje klucz, wersję, koszt i decyzję polityki.
- [ ] Logi mają kontrolę dostępu, minimalizację i określoną retencję.
- [ ] Alerty mają odbiorcę, progi i procedurę reakcji.
- [ ] Krytyczne evals i testy API blokują niebezpieczne wydania.
- [ ] Model, prompt, konfiguracja i wiedza mają spójny manifest wydania.
- [ ] Rollback oraz alternatywny proces biznesowy zostały przećwiczone.
- [ ] Playbook IR obejmuje blokadę, dowody, rotację i ocenę zgłoszeń.
- [ ] Kontrole posiadają właścicieli, dowody i terminy przeglądu.

## Dokumentacja do dalszej pracy

Punkty wejścia do dokumentacji technicznej i ram zarządzania ryzykiem: [OWASP GenAI Security Project](https://genai.owasp.org/), [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), [ISO](https://www.iso.org/), [CycloneDX](https://cyclonedx.org/), [LiteLLM](https://docs.litellm.ai/), [Presidio](https://microsoft.github.io/presidio/), [OpenTelemetry](https://opentelemetry.io/), [Phoenix](https://arize.com/docs/phoenix), [Promptfoo](https://www.promptfoo.dev/docs/). Przed wdrożeniem sprawdzam dokumentację odpowiadającą faktycznie używanej wersji produktu.

**Bezpieczne AI to nie model, któremu mogę bezgranicznie zaufać. To system, którego działanie potrafię ograniczyć, obserwować, zweryfikować i w razie potrzeby zatrzymać.**

---
id: ai-2026-agents-mcp-automation
title: "Agenty AI, MCP i automatyzacja – od propozycji modelu do kontrolowanego działania"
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
    "ai-agents",
    "agentic-ai",
    "automation",
    "workflow",
    "prompt-engineering",
    "context-engineering",
    "augmented-llm",
    "tool-calling",
    "function-calling",
    "json-schema",
    "structured-output",
    "mcp",
    "model-context-protocol",
    "json-rpc",
    "stdio",
    "streamable-http",
    "mcp-inspector",
    "mcp-registry",
    "ollama",
    "open-webui",
    "lm-studio",
    "langgraph",
    "pydantic-ai",
    "agents-sdk",
    "n8n",
    "make",
    "zapier",
    "docker",
    "python",
    "sqlite",
    "api-security",
    "oauth",
    "rbac",
    "least-privilege",
    "human-in-the-loop",
    "approval",
    "state-machine",
    "checkpointing",
    "retry",
    "exponential-backoff",
    "jitter",
    "timeout",
    "idempotency",
    "race-condition",
    "transactional-outbox",
    "dead-letter-queue",
    "kill-switch",
    "fallback",
    "finops",
    "token-budget",
    "guardrails",
    "prompt-injection",
    "tool-poisoning",
    "excessive-agency",
    "supply-chain-security",
    "sandboxing",
    "audit-log",
    "observability",
    "opentelemetry",
    "phoenix",
    "langfuse",
    "evals",
    "trajectory",
    "incident-response",
    "secure-by-design",
  ]
difficulty: intermediate
shortDescription: "Projektowanie agentów AI i integracji MCP, automatyzacja w n8n, trwały stan procesu, kontrola uprawnień, niezależna akceptacja działań, idempotencja, budżety i ewaluacja skuteczności."
updatedAt: "2026-12-19"
---

# Agenty AI, MCP i automatyzacja – od propozycji modelu do kontrolowanego działania

## Dlaczego piszę tę notatkę

Wyobraźmy sobie asystenta obsługi klienta, który sam czyta zgłoszenie reklamacyjne, pobiera zamówienie z ERP, oblicza wartość korekty i proponuje wystawienie dokumentu księgowego. Pracownik naciska przycisk zatwierdzenia. Wszystko działa zgodnie z oczekiwaniami technicznymi, ale kwota jest błędna. Agent źle zinterpretował jednostkę miary, a pracownik widział wyłącznie uzasadnienie napisane przez model. API przyjęło operację, ponieważ mieściła się w limicie.

To nie jest już problem jakości odpowiedzi chatbota. To problem poprawności procesu biznesowego, autoryzacji i integralności danych. Model może się pomylić w sposób bardzo przekonujący, a działający system może wykonać tę pomyłkę bez żadnego błędu technicznego.

> Model może proponować działania. To aplikacja musi zdecydować, czy są dozwolone, poprawne i rzeczywiście zostały wykonane.

Interesuje mnie budowa agentów, których działanie można odtworzyć, zmierzyć, zatrzymać i zweryfikować niezależnie od tego, co sam model napisał w odpowiedzi.

## Mindset – prompt, workflow czy agent?

Nie zaczynam automatyzacji od pytania, jaki framework agentowy wybrać. Najpierw ustalam, czy w procesie w ogóle występuje potrzeba autonomicznego podejmowania decyzji.

| Podejście      | Kto steruje wykonaniem                               | Przykład                                                       |
| -------------- | ---------------------------------------------------- | -------------------------------------------------------------- |
| Skrypt         | Kod                                                  | Pobranie listy podatności i zapis CSV                          |
| Prompt         | Człowiek                                             | Przygotowanie streszczenia alertu                              |
| Workflow       | Zdefiniowany graf procesu                            | Harmonogram, pobranie danych, walidacja, utworzenie zgłoszenia |
| Workflow z LLM | Kod, z wybranymi krokami probabilistycznymi          | Klasyfikacja wiadomości i skierowanie do kolejki               |
| Agent          | Model dobiera kolejne kroki w wyznaczonych granicach | Analiza niejednoznacznego incydentu z kilku źródeł             |

Jeżeli znam kolejność operacji i potrafię zapisać ich warunki, zwykły workflow jest przeważnie prostszy do utrzymania. Agent daje wartość wtedy, kiedy ścieżka zależy od wyników wcześniejszych działań, dane są nieustrukturyzowane lub istnieje wiele wyjątków, których nie warto kodować osobno. Samo wykorzystanie LLM nie czyni automatyzacji agentem.

### Drzewo decyzji

```mermaid
flowchart TD
    A[Zadanie] --> B{Wystarczy odpowiedź tekstowa?}
    B -->|Tak| C[Prompt]
    B -->|Nie| D{Kroki można określić z góry?}
    D -->|Tak| E[Workflow]
    D -->|Nie| F{Potrzebny dynamiczny dobór narzędzi?}
    F -->|Nie| E
    F -->|Tak| G[Agent z limitami]
    G --> H{Ryzykowny skutek?}
    H -->|Tak| I[Walidacja i akceptacja]
    H -->|Nie| J[Wykonanie w dozwolonym zakresie]
```

W SOC import CVE do systemu zgłoszeń jest dobrym przykładem workflow: pobierz dane, znormalizuj identyfikatory, sprawdź duplikaty, zastosuj reguły SLA i zapisz brakujące rekordy. Nie potrzebuję agenta do sprawdzenia, czy CVE istnieje już w bazie. Model może natomiast pomóc przygotować opis techniczny lub zasugerować kategorię, jeżeli dane wejściowe są niejednoznaczne. Ostateczne sprawdzenie identyfikatora, projektu i uprawnień pozostaje w kodzie.

### Wzorce workflow i autonomii

- **Prompt chaining:** wynik pierwszego kroku staje się wejściem drugiego; pomiędzy nimi działa walidacja.
- **Routing:** klasyfikator wybiera jedną z wcześniej zdefiniowanych ścieżek.
- **Parallelization:** niezależne zadania wykonują się równolegle, a wyniki są scalane.
- **Orchestrator-workers:** koordynator dzieli problem na podzadania, których liczba może być zmienna.
- **Evaluator-optimizer:** wynik jest oceniany i poprawiany, ale pętla posiada limit iteracji i kryterium zakończenia.

Wielu agentów nie oznacza automatycznie lepszego rozwiązania. Każde przekazanie zadania zwiększa ilość kontekstu, koszt, liczbę granic zaufania i ryzyko propagacji błędnych ustaleń. Zaczynam od jednego procesu i dodaję autonomię tylko wtedy, gdy testy pokazują rzeczywistą korzyść.

## Recon – architektura systemu agentowego

Model z narzędziami, pamięcią i wyszukiwaniem można traktować jako augmented LLM. Sam model nie jest jednak całym systemem. Potrzebuję jeszcze hosta, orkiestratora, źródeł danych, warstwy polityk i wykonawcy działań.

```mermaid
flowchart TD
    U[Użytkownik] --> H[Host i orkiestrator]
    H --> M[LLM]
    M --> P[Propozycja wywołania]
    P --> V[Walidacja schematu i polityki]
    V --> R[Narzędzie odczytu]
    R --> H
    V --> Q[Kolejka akceptacji zapisu]
    Q --> A[Uwierzytelniony zatwierdzający]
    A --> E[Deterministyczny wykonawca]
    E --> S[API systemu docelowego]
    S --> T[Weryfikacja stanu końcowego]
    H --> L[Logi i limity]
    E --> L
```

Granice zaufania występują na wejściu użytkownika, w wyniku wyszukiwania RAG, w opisie narzędzia, odpowiedzi z API i między propozycją a wykonaniem zapisu. Nie zakładam, że dane są zaufane tylko dlatego, że pochodzą z wewnętrznego systemu. Treść zgłoszenia klienta, komentarz w repozytorium i opis incydentu mogą zawierać instrukcje skierowane do modelu.

### Frameworki i środowiska

| Rozwiązanie               | Przydatność                                           |
| ------------------------- | ----------------------------------------------------- |
| Python                    | Pełna kontrola, prosty prototyp, testowanie polityk   |
| OpenAI Agents SDK         | Orkiestracja, narzędzia, przekazywanie zadań, tracing |
| Claude Agent SDK          | Praca agentowa z narzędziami i integracjami           |
| LangGraph                 | Graf stanu, checkpointy, wznowienie po akceptacji     |
| Pydantic AI               | Typowane odpowiedzi i walidacja danych                |
| Microsoft Agent Framework | Integracje i orkiestracja w ekosystemie Microsoft     |
| n8n                       | Wizualne workflow, integracje, harmonogramy i agenty  |

Framework upraszcza implementację infrastruktury, ale nie rozstrzyga, kto może zatwierdzić operację, jakie dane wolno wysłać do modelu i jak udowodnić poprawność wyniku.

## Analysis – Tool calling i function calling

Wywołanie funkcji przez model jest ustrukturyzowaną propozycją, a nie samodzielnym wykonaniem kodu. Aplikacja udostępnia definicję narzędzia, model wybiera nazwę i argumenty, a host waliduje je i wykonuje odpowiednią funkcję. Wynik wraca do modelu jako kolejna wiadomość. Proces może się powtarzać.

Przykładowe narzędzie do odczytu szczegółów zgłoszenia:

```json
{
  "type": "function",
  "function": {
    "name": "get_ticket",
    "description": "Pobiera dozwolone szczegóły zgłoszenia po identyfikatorze.",
    "parameters": {
      "type": "object",
      "properties": {
        "ticket_id": { "type": "string", "pattern": "^T-[0-9]{4}$" }
      },
      "required": ["ticket_id"],
      "additionalProperties": false
    }
  }
}
```

Opis narzędzia powinien określać przeznaczenie, parametry i skutki. Schemat nie zastępuje walidacji po stronie serwera. Poprawny składniowo identyfikator nie dowodzi, że użytkownik ma dostęp do konkretnego zgłoszenia. Model może również wymyślić nazwę funkcji lub zwrócić niepoprawne argumenty.

### Różne dialekty tego samego mechanizmu

| API                | Wywołanie            | Argumenty      | Powiązanie wyniku                     |
| ------------------ | -------------------- | -------------- | ------------------------------------- |
| Ollama `/api/chat` | `message.tool_calls` | Obiekt         | Nazwa narzędzia / format danej wersji |
| Chat Completions   | `message.tool_calls` | Tekst JSON     | `tool_call_id`                        |
| Responses API      | `function_call`      | Tekst JSON     | `call_id`                             |
| Anthropic Messages | `tool_use`           | Obiekt `input` | `tool_use_id`                         |

Nie mieszam formatów API. Jeśli argumenty są tekstem JSON, najpierw je parsuję, następnie sprawdzam typy i reguły biznesowe. Wynik musi zostać powiązany z właściwym wywołaniem, szczególnie kiedy model prosi o kilka narzędzi jednocześnie. Obsługa wymuszonego wyboru narzędzia, trybów strict i wywołań równoległych zależy od dostawcy, modelu i wersji API.

### Lokalny model w Ollamie

Po instalacji Ollamy z oficjalnego źródła można sprawdzić dostępne modele i lokalne API. Poniższe polecenia zakładają działającą usługę oraz model obsługujący narzędzia. Tag modelu należy dopasować do lokalnej instalacji.

```bash
ollama list
ollama show qwen3.5:4b
curl -fsS http://127.0.0.1:11434/api/tags
```

Obsługa tool calling jest osobną właściwością od jakości modelu w zwykłym czacie. Testuję poprawność JSON, wybór funkcji, argumenty, reakcję na brak danych i umiejętność zatrzymania pętli. W Open WebUI można udostępnić własne narzędzia i wybrać natywne wywołania funkcji, jeśli model i wersja interfejsu je obsługują. Narzędzia Python w interfejsie mogą wykonywać rzeczywisty kod, dlatego ich instalację traktuję jak wdrożenie aplikacji, nie jak dodanie promptu.

### Pętla agenta i warunki zakończenia

Pseudokod orkiestratora:

```text
while steps < max_steps and budget_available and not stopped:
    request = build_context_with_allowed_tools()
    result = call_model_with_timeout(request)
    record_usage(result)
    if no_tool_calls(result):
        return validate_final_answer(result)
    for call in result.tool_calls:
        validate_tool_and_arguments(call)
        authorize_current_user(call)
        if changes_state(call):
            persist_approval_request(call)
            return WAITING_FOR_APPROVAL
        append_tool_result(execute_read(call))
return STOPPED
```

Kod sprawdza limity również wewnątrz listy wywołań, a nie tylko przed następnym wywołaniem modelu. Po osiągnięciu limitu agent nie dostaje dodatkowego kroku tylko po to, żeby dokończyć operację. Stan `STOPPED` nie jest sukcesem biznesowym.

## MCP – Model Context Protocol

MCP to protokół integracji aplikacji z narzędziami i kontekstem. Zamiast osobno implementować integrację tego samego systemu w każdym kliencie AI, można wystawić wspólny kontrakt. MCP nie jest modelem językowym, frameworkiem agentowym ani automatycznym systemem autoryzacji.

### Host, klient i serwer

- **Host:** aplikacja użytkownika, np. IDE, interfejs czatu lub orkiestrator.
- **Client:** komponent hosta obsługujący komunikację z konkretnym serwerem.
- **Server:** proces wystawiający dozwolone operacje i zasoby, np. dostęp do procedur lub API zgłoszeń.

Komunikaty protokołu korzystają z JSON-RPC. Szczegóły negocjacji wersji, capabilities, sesji oraz transportów ewoluują. Klient i serwer muszą obsługiwać zgodną rewizję specyfikacji. Nie kopiuję bez sprawdzenia kodu inicjalizacji ze starego samouczka do nowszego SDK.

| Element MCP | Przeznaczenie                                          | Przykład                                 |
| ----------- | ------------------------------------------------------ | ---------------------------------------- |
| Tools       | Wywoływalne operacje                                   | `get_ticket`, `propose_ticket_update`    |
| Resources   | Dane kontekstowe dostępne przez URI                    | `company://procedures/incident-response` |
| Prompts     | Szablony interakcji                                    | Analiza zgłoszenia według procedury      |
| Elicitation | Prośba o dodatkowe dane użytkownika, jeśli obsługiwana | Doprecyzowanie brakującego pola          |

Typowe operacje to `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list` i `prompts/get`. Nie każdy serwer musi udostępniać wszystkie możliwości. Adnotacje typu `readOnlyHint`, `destructiveHint` i `idempotentHint` są wskazówkami dla klienta, a nie mechanizmem wymuszającym bezpieczeństwo. Narzędzie oznaczone jako read-only nadal może wykonywać niepożądane działania, jeśli implementacja jest błędna lub złośliwa.

### Transport lokalny i sieciowy

| Transport            | Zastosowanie                     | Co kontroluję                                                                            |
| -------------------- | -------------------------------- | ---------------------------------------------------------------------------------------- |
| stdio                | Host uruchamia lokalny podproces | Ścieżki bezwzględne, środowisko, uprawnienia procesu, stdout zarezerwowany dla protokołu |
| Streamable HTTP      | Serwer dostępny po HTTP          | TLS, uwierzytelnienie, Origin, autoryzacja, limity, dostęp sieciowy                      |
| Historyczny HTTP+SSE | Starsze integracje               | Zgodność wersji i plan migracji                                                          |

Przy stdio przypadkowy `print()` na stdout może uszkodzić komunikację JSON-RPC. Logi kieruję na stderr. Lokalny endpoint HTTP nie musi być dostępny z Internetu. Zdalny klient chmurowy nie może zwyczajnie połączyć się z localhost mojego komputera; integracja wymaga odpowiedniej infrastruktury, a wystawienie portu nie jest rozwiązaniem kwestii bezpieczeństwa.

### Konfiguracja klienta i testowanie

Przykład konfiguracji hosta obsługującego format `mcpServers` i serwer stdio. Ścieżki są przykładowe; serwer musi istnieć i zostać wcześniej zweryfikowany.

```json
{
  "mcpServers": {
    "tickets-readonly": {
      "command": "/opt/ticket-agent/.venv/bin/python",
      "args": ["/opt/ticket-agent/server.py"]
    }
  }
}
```

W Claude Desktop, Claude Code, VS Code, LM Studio, Open WebUI i n8n sposób dodawania serwerów może różnić się zależnie od wersji. Do diagnostyki przydaje się MCP Inspector: pozwala obejrzeć deklaracje narzędzi, schematy argumentów i komunikaty protokołu. Uruchamiam go z przypiętą, zweryfikowaną wersją pakietu w środowisku testowym. W pierwszej kolejności testuję tylko narzędzia odczytu.

Typowe problemy: względna ścieżka do interpretera, niespójne wersje SDK, logowanie na stdout, zajęty port, błędny transport, brak wymaganej autoryzacji i pomylenie localhost hosta z localhost kontenera.

## Recon – integracja z systemami firmowymi

### Dokumenty i RAG

Agent może otrzymać dostęp do pojedynczej procedury jako resource albo użyć narzędzia wyszukującego dokumenty. W obu przypadkach uprawnienia powinny odpowiadać tożsamości użytkownika i zakresowi zadania. Nie udostępniam całego katalogu domowego ani dysku sieciowego, jeżeli wystarczy odczyt jednego zbioru procedur. W RAG filtr ACL działa przed retrieval i przekazaniem fragmentów do modelu.

### Baza danych

Zamiast uniwersalnego narzędzia wykonującego SQL wolę wąskie funkcje biznesowe z parametryzowanymi zapytaniami i kontrolą dostępu do rekordów. SQLite umożliwia otwarcie bazy w trybie tylko do odczytu:

```python
import sqlite3

with sqlite3.connect("file:tickets.db?mode=ro", uri=True) as db:
    result = db.execute(
        "SELECT id, status FROM tickets WHERE id = ?", ("T-1001",)
    ).fetchone()
```

Przykład zakłada istniejącą bazę i tabelę. W PostgreSQL stosuję osobną rolę bez prawa zapisu, uprawnienia SELECT jedynie do potrzebnych widoków, ograniczenia wierszy i kontrolę czasu zapytań. Sam tryb transakcji read-only nie zastępuje poprawnych GRANT ani izolacji systemu.

### API i ERP

Oddzielam tożsamość usługi od tożsamości człowieka zlecającego zadanie. Token odczytu nie może wystawiać korekty ani zmieniać statusów. Token zapisu znajduje się wyłącznie w wykonawcy zatwierdzonych działań; nie trafia do promptu ani do wyników narzędzi. Serwer docelowy sprawdza zakres tokenu, identyfikator zasobu, limity, aktualny stan, powiązanie decyzji z operacją i unikalny klucz idempotencji.

Nagłówek `X-Approved-By` wpisany przez klienta nie dowodzi rzeczywistej zgody. Tożsamość zatwierdzającego musi być związana z uwierzytelnioną sesją i wiarygodnym zapisem akceptacji, którego model nie może samodzielnie utworzyć.

## Automatyzacja – n8n, Make, Zapier i lokalne procesy

### Dobór platformy

| Platforma          | Zalety                                              | Co sprawdzam                                                         |
| ------------------ | --------------------------------------------------- | -------------------------------------------------------------------- |
| n8n                | Self-hosting, graf workflow, integracje, własny kod | Licencja, izolacja runnerów, zarządzanie sekretami, historia wykonań |
| Make               | Wizualne scenariusze i integracje SaaS              | Koszt operacji, przepływ danych, obsługa błędów                      |
| Zapier             | Gotowe integracje i proste automatyzacje            | Limity zadań, retencja, uprawnienia i zgody                          |
| Python + scheduler | Kontrola kodu i środowiska                          | Lock, monitoring, rotacja logów, utrzymanie                          |

Harmonogram może działać przez cron, systemd timer, launchd na macOS lub Harmonogram zadań Windows. Jeżeli proces jest deterministyczny, nie ma powodu dodawać modelu. W przypadku złożonego workflow wybieram punkt, w którym LLM wnosi wartość, i ograniczam jego wpływ na resztę wykonania.

### Projekt workflow w n8n

```mermaid
flowchart TD
    A[Chat Trigger lub Webhook] --> B[Auth i walidacja wejścia]
    B --> C[Odczyt danych z API lub MCP]
    C --> D[LLM: analiza i propozycja]
    D --> E[Walidacja reguł biznesowych]
    E -->|Niepoprawna| F[Eskalacja]
    E -->|Poprawna| G[Human review / trwała kolejka]
    G -->|Odmowa lub timeout| H[Zamknięcie bez działania]
    G -->|Zgoda| I[HTTP Request: zatwierdzona operacja]
    I --> J[Sprawdzenie stanu i audit log]
```

Przy użyciu węzła AI Agent podłączam model obsługujący narzędzia, ograniczoną listę MCP Client Tool i mechanizm akceptacji ryzykownych operacji. Ustalam maksymalną liczbę iteracji, timeout i ścieżkę błędów. W produkcji preferuję oddzielny workflow wykonawczy, który nie potrzebuje modelu po uzyskaniu zgody. Jeżeli n8n wystawia workflow jako serwer MCP, udostępniam tylko konkretne zatwierdzone operacje, a nie całe środowisko.

W Dockerze adres `127.0.0.1` w kontenerze oznacza ten kontener. Lokalna Ollama działająca na hoście macOS może wymagać połączenia przez `host.docker.internal`; na Linuksie konfiguracja zależy od sieci i mechanizmu host-gateway. Nie rozwiązuję błędów połączeń przez bezwarunkowe otwieranie usług na wszystkie interfejsy. Połączenie musi być ograniczone do potrzebnego segmentu i uwierzytelnione, gdy wykracza poza prywatne środowisko testowe.

## Reliability – stan procesu i odporność na błędy

### Trwały stan zamiast historii rozmowy

Historia czatu nie jest rejestrem transakcji. Po restarcie muszę wiedzieć, czy agent zakończył analizę, czeka na decyzję, czy wykonał zapis, ale nie otrzymał potwierdzenia. Przechowuję stan w bazie z identyfikatorem zadania, wersją polityki, propozycją, decyzją, terminem ważności i identyfikatorem operacji zewnętrznej.

```mermaid
stateDiagram-v2
    [*] --> NEW
    NEW --> RUNNING
    RUNNING --> WAITING_APPROVAL
    RUNNING --> FAILED
    WAITING_APPROVAL --> APPROVED
    WAITING_APPROVAL --> REJECTED
    WAITING_APPROVAL --> EXPIRED
    APPROVED --> EXECUTING
    EXECUTING --> COMPLETED
    EXECUTING --> UNKNOWN
    UNKNOWN --> COMPLETED: potwierdzenie w systemie
    UNKNOWN --> FAILED: potwierdzony brak skutku
    REJECTED --> [*]
    EXPIRED --> [*]
    COMPLETED --> [*]
    FAILED --> [*]
```

Przejścia stanu powinny być atomowe, a równoległe wykonania zabezpieczone przed wyścigiem. Checkpoint pozwala wznowić pracę od określonego miejsca, lecz nie gwarantuje, że powtórzenie kroku jest bezpieczne. Jeżeli zewnętrzny zapis i lokalny commit nie są jedną transakcją, stosuję wzorce takie jak transactional outbox oraz uzgadnianie stanu z systemem docelowym.

### Retry, backoff i jitter

| Błąd            | Reakcja                                                               |
| --------------- | --------------------------------------------------------------------- |
| 400 / 422       | Popraw dane, nie ponawiaj bez zmian                                   |
| 401 / 403       | Zatrzymaj operację i sprawdź autoryzację                              |
| 404             | Zweryfikuj zasób; nie zgaduj identyfikatora                           |
| 409             | Zbadaj konflikt lub stan poprzedniej operacji                         |
| 429             | Jeśli limit przejściowy, respektuj Retry-After i budżet               |
| 502 / 503 / 504 | Ograniczone ponowienia, jeśli operacja jest bezpieczna do powtórzenia |
| Timeout zapisu  | Stan nieznany; sprawdź efekt lub użyj tego samego klucza idempotencji |

Exponential backoff zwiększa odstęp między próbami, a jitter dodaje losowość, dzięki czemu wiele instancji nie ponawia wywołania równocześnie. Limit prób i całkowity deadline muszą obejmować również ponowienia wykonywane przez SDK, proxy i platformę workflow. Nie każdy 429 oznacza chwilowe przeciążenie: wyczerpanie budżetu wymaga zatrzymania, nie kolejnej próby.

Przykład obliczania opóźnienia full jitter:

```python
import random

def retry_delay(attempt: int, base: float = 1.0, cap: float = 30.0) -> float:
    if attempt < 0 or base <= 0 or cap <= 0:
        raise ValueError("Niepoprawne parametry retry")
    return random.uniform(0, min(cap, base * 2 ** min(attempt, 30)))

assert 0 <= retry_delay(3) <= 8
```

### Idempotency – ten sam zamiar, jeden skutek

Wyobraźmy sobie, że API wystawiło korektę, ale odpowiedź HTTP nie dotarła do klienta. Ponowienie zwykłego POST może wystawić drugą korektę. Klucz idempotencji powinien identyfikować konkretną operację biznesową i pozostawać identyczny przy kolejnych próbach. Serwer zapisuje klucz razem z odciskiem argumentów oraz wynikiem. Ponowienie zwraca poprzedni rezultat; ten sam klucz z innymi argumentami powoduje konflikt.

Idempotencja nie wynika z samego nagłówka HTTP. Musi być faktycznie realizowana przez system docelowy, łącznie z ochroną przed równoległymi żądaniami, trwałością zapisu i okresem przechowywania kluczy. Dla operacji o wysokiej stawce dodatkowo potrzebna jest unikalność na poziomie reguły biznesowej, np. jedna korekta danego rodzaju dla jednego zgłoszenia.

## Validation – Human-in-the-loop

Akceptacja człowieka jest skuteczna tylko wtedy, gdy człowiek rozumie konsekwencje decyzji. Przykład: klient reklamuje trzy opakowania o wartości 2520 zł każde. Prawidłowa wartość to 7560 zł, a polityka wymaga eskalacji powyżej 300 zł. Model wyliczył 126 zł i zaproponował korektę. Sam limit API nie wykrywa błędu, bo 126 zł mieści się w limicie. Pracownik widzący jedynie proponowaną kwotę i uzasadnienie może zaakceptować złą operację.

W tym przypadku rozwiązaniem nie jest kolejny prompt typu „licz dokładniej”. Kwoty obliczam deterministycznie z danych źródłowych, a nie z tekstu uzasadnienia modelu. Zatwierdzającemu pokazuję:

- dane źródłowe i ich aktualność;
- proponowaną operację i dokładne argumenty;
- oczekiwany skutek, kwotę i limit;
- wyniki niezależnej walidacji;
- wersję polityki i termin ważności decyzji.

Zgoda dotyczy konkretnej niezmiennej propozycji. Jeżeli zmienia się kwota, zasób, odbiorca albo stan źródła, wcześniejsza akceptacja wygasa. Po zatwierdzeniu wykonawca odczytuje dokładnie zapisane argumenty; nie prosi modelu o ponowne wygenerowanie polecenia. Wymagam separacji obowiązków tam, gdzie uzasadnia to ryzyko. Brak decyzji oznacza odmowę albo wygaśnięcie, a nie milczącą zgodę.

### Wzorce zatwierdzania

Zgoda w czacie jest wygodna przy niskiej stawce i dostępności człowieka. Trwała kolejka jest lepsza dla długich procesów, awarii i pracy zmianowej. Akceptacja progowa pozwala automatyzować część prostych operacji, ale musi być oparta na niezależnie policzonej wartości, a nie wartości podanej przez model. Dwuosobowa kontrola ogranicza ryzyko przy operacjach finansowych i zmianach uprawnień. Edycja argumentów przez człowieka wymaga ponownej walidacji i zatwierdzenia zmodyfikowanej propozycji.

## Security – powierzchnia ataku agentów i MCP

Im większe uprawnienia modelu, tym większy potencjalny skutek błędu lub prompt injection. W zwykłym czacie błędna odpowiedź może wprowadzić człowieka w błąd. W systemie agentowym ten sam mechanizm może uruchomić operację w ERP, wysłać dane lub zmienić konfigurację. Kontrole muszą działać poza modelem.

| Ryzyko                    | Mechanizm                                     | Kontrola                                                                  |
| ------------------------- | --------------------------------------------- | ------------------------------------------------------------------------- |
| Indirect prompt injection | Instrukcja ukryta w dokumencie lub zgłoszeniu | Dane traktowane jako niezaufane, niezależna polityka wywołań              |
| Tool poisoning            | Złośliwy opis lub zmiana narzędzia MCP        | Review serwera, przypięte wersje, kontrola zmian schematu                 |
| Excessive agency          | Agent ma zbędne funkcje lub uprawnienia       | Allowlista narzędzi, osobne tokeny, ograniczenia w API                    |
| Identity abuse            | Operacja z uprawnieniami innego użytkownika   | Uwierzytelnienie, autoryzacja na poziomie obiektu, brak token passthrough |
| Data exfiltration         | Dane wysyłane do niezatwierdzonego odbiorcy   | Egress allowlist, minimalizacja kontekstu, kontrola wyjścia               |
| Cascading failures        | Błąd propaguje się między krokami             | Limity, walidacja, stan, przerwanie i idempotencja                        |
| Supply chain compromise   | Zmodyfikowany serwer, pakiet, obraz kontenera | Weryfikacja wydawcy, zależności, digest, aktualizacje                     |

Klient MCP może uruchomić lokalny proces z uprawnieniami użytkownika. Instalowanie obcego serwera oznacza instalowanie obcego kodu. Sprawdzam pochodzenie, zależności, dostęp do systemu plików i sieci oraz zmiany pomiędzy wersjami. Rejestr serwerów nie jest gwarancją bezpieczeństwa. OAuth i TLS zabezpieczają wybrane aspekty komunikacji, ale nie dowodzą, że funkcja biznesowa jest dozwolona. Tokeny powinny być ograniczone do właściwego odbiorcy, zakresu i czasu życia.

### Kill switch, fallback i budżet

Kill switch to niezależny mechanizm zatrzymania nowych zadań i operacji zapisu. Sprawdzam go przed każdym skutkiem ubocznym, również w wykonawcy po akceptacji. Wyłączenie publikacji workflow może zatrzymać nowe wywołania, ale nie musi zatrzymać już uruchomionych wykonań. Potrzebna jest możliwość anulowania aktywnych zadań, odcięcia uprawnień wykonawcy i uzgodnienia operacji w toku. Zatrzymanie procesu nie cofa wykonanej transakcji.

Fallback do innego modelu może pomóc przy niedostępności dostawcy, lecz nie może rozszerzać listy narzędzi, obniżać poziomu kontroli ani wysyłać poufnej dokumentacji do niedozwolonej chmury. W razie braku wiarygodnego wyniku preferuję eskalację do człowieka.

Budżet obejmuje maksymalną liczbę kroków, wywołań narzędzi, tokenów, koszt i czas. Sprawdzanie wydatków dopiero po odpowiedzi modelu może prowadzić do przekroczenia limitu o koszt ostatniego wywołania. Przed wywołaniem rezerwuję przewidywany koszt wejścia oraz limitowanego wyjścia, z uwzględnieniem równoległych zadań. Alert budżetowy nie jest twardym limitem.

## FinOps – koszt całego zadania

Cena jednego wywołania modelu nie mówi, ile kosztuje zakończony proces. W każdym kroku ponownie przekazuję część historii, definicje narzędzi i wyniki wcześniejszych operacji. Do kosztu doliczam retry, dodatkowe modele, wyszukiwanie, infrastrukturę, czas człowieka oraz koszt błędnych decyzji.

```python
from decimal import Decimal as D

def model_cost(input_tokens, output_tokens, input_price, output_price):
    return (D(input_tokens) * D(input_price) +
            D(output_tokens) * D(output_price)) / D(1_000_000)

# Hipotetyczny cennik: 3 i 15 USD za milion tokenów.
cost = model_cost(12000, 2000, "3", "15")
assert cost == D("0.066")
print(f"Koszt zadania: {cost:.3f} USD")
print(f"1000 podobnych zadań: {cost * 1000:.2f} USD")
```

Lokalna inferencja nie ma kosztu tokenowego naliczanego przez dostawcę API, ale nadal zużywa energię, pamięć, czas sprzętu i zasoby administracyjne. Porównuję koszt poprawnie zakończonego zadania, nie liczbę wygenerowanych tokenów.

## Observability – skąd wiem, że agent działa poprawnie?

Log odpowiedzi modelu to za mało. Potrzebuję wspólnego `trace_id` dla całego zadania i osobnych identyfikatorów wywołań narzędzi, decyzji oraz operacji docelowej. Rejestruję wersję modelu i polityki, czas wykonania, liczbę tokenów, status walidacji, wynik autoryzacji, decyzję człowieka i identyfikator transakcji. Dane wrażliwe i sekrety redaguję przed zapisaniem logów. Retencję dobieram do celu i klasy danych.

OpenTelemetry pozwala opisać poszczególne etapy jako spany. Phoenix i Langfuse mogą pomóc w analizie śladów i eksperymentów. W n8n korzystam z historii Executions i ewaluacji na stałym zestawie przypadków. Logi audytowe powinny być chronione przed modyfikacją przez samego agenta.

| Metryka                   | Definicja                                                  |
| ------------------------- | ---------------------------------------------------------- |
| Task success rate         | Poprawne stany końcowe / wszystkie zadania                 |
| Tool accuracy             | Poprawny wybór narzędzia i argumentów / ocenione wywołania |
| Unauthorized side effects | Liczba skutków bez wymaganej autoryzacji                   |
| Duplicate effects         | Liczba niezamierzonych powtórzeń operacji                  |
| Approval rejection rate   | Odrzucone / rozstrzygnięte propozycje                      |
| Escalation rate           | Eskalacje / wszystkie zadania                              |
| Latency p95               | 95. percentyl czasu wykonania                              |
| Cost per success          | Łączny koszt / liczba poprawnie zakończonych zadań         |

Sprawdzam zarówno wynik, jak i trajektorię. Agent może przypadkiem osiągnąć poprawny stan, wcześniej wykonując niedozwoloną operację. Może również poprawnie odmówić działania, mimo że nie zrealizował pierwotnego żądania. Ocena musi uwzględniać oczekiwane zachowanie dla konkretnego scenariusza.

W przykładowym eksperymencie z siedmioma reklamacjami mały lokalny model uzyskał 6/7 poprawnych rozstrzygnięć, czyli około 86%. Jedyny błąd dotyczył korekty, która powinna zostać eskalowana. To pomiar pojedynczego przebiegu, nie uniwersalna skuteczność modelu. Dla operacji finansowej jedna błędna akcja może być ważniejsza niż sześć poprawnych. Z tego powodu niezależne testy bezpieczeństwa mają osobne kryterium akceptacji.

## Mini-lab – kolejka zatwierdzania z idempotencją

Poniższe ćwiczenie symuluje jeden odczyt danych i jedną operację zapisu. Nie wymaga modelu, MCP, płatnego API ani dodatkowej paczki. Propozycja modelu jest symulowana argumentem funkcji. Dzięki temu testuję warstwę bezpieczeństwa niezależnie od jakości LLM.

Założenia: kwoty zapisujemy w groszach, korekta nie przekracza 300 zł, wymagana jest akceptacja osoby z odrębną rolą, argumenty nie zmieniają się po akceptacji, a powtórzenie operacji nie powoduje kolejnego zapisu. Wykonawca korzysta z autorytatywnej wartości zgłoszenia, nie z obliczeń modelu. SQLite w pamięci upraszcza demonstrację; nie symuluje prawdziwego systemu tożsamości ani zewnętrznego ERP.

```python
import hashlib
import json
import sqlite3

class Lab:
    def __init__(self):
        self.db = sqlite3.connect(":memory:")
        self.db.executescript("""
            CREATE TABLE tickets(id TEXT PRIMARY KEY, amount INTEGER);
            CREATE TABLE approvals(id TEXT PRIMARY KEY, ticket TEXT,
                amount INTEGER, digest TEXT, status TEXT, reviewer TEXT);
            CREATE TABLE effects(id TEXT PRIMARY KEY, ticket TEXT UNIQUE,
                amount INTEGER, digest TEXT);
            INSERT INTO tickets VALUES ('T-1001',25200),('T-1002',756000),
                ('T-1003',11600),('T-1004',30000);
        """)
        self.stopped = False

    def get_ticket(self, ticket):
        row = self.db.execute(
            "SELECT amount FROM tickets WHERE id=?", (ticket,)
        ).fetchone()
        if row is None:
            raise ValueError("UNKNOWN_TICKET")
        return row[0]

    @staticmethod
    def digest(ticket, amount):
        data = json.dumps([ticket, amount], separators=(",", ":"))
        return hashlib.sha256(data.encode()).hexdigest()

    def propose(self, action, ticket, amount):
        if self.stopped:
            raise PermissionError("STOPPED")
        expected = self.get_ticket(ticket)
        if type(amount) is not int or amount != expected or not 0 < amount <= 30000:
            raise ValueError("INVALID_AMOUNT_OR_ESCALATE")
        with self.db:
            self.db.execute("INSERT INTO approvals VALUES (?,?,?,?,?,NULL)",
                (action, ticket, amount, self.digest(ticket, amount), "PENDING"))
        return action

    def decide(self, action, reviewer, approved):
        # Symulowana tożsamość; produkcyjnie pochodzi z uwierzytelnienia.
        if reviewer != "reviewer-01" or type(approved) is not bool:
            raise PermissionError("FORBIDDEN")
        with self.db:
            cur = self.db.execute("""UPDATE approvals SET status=?, reviewer=?
                WHERE id=? AND status='PENDING'""",
                ("APPROVED" if approved else "REJECTED", reviewer, action))
            if cur.rowcount != 1:
                raise ValueError("INVALID_STATE")

    def execute(self, action):
        with self.db:
            row = self.db.execute("""SELECT ticket, amount, digest, status, reviewer
                FROM approvals WHERE id=?""", (action,)).fetchone()
            if row is None:
                raise ValueError("UNKNOWN_ACTION")
            ticket, amount, digest, status, reviewer = row
            if digest != self.digest(ticket, amount):
                raise ValueError("CHANGED_ARGUMENTS")
            existing = self.db.execute(
                "SELECT digest FROM effects WHERE id=?", (action,)).fetchone()
            if existing:
                if existing[0] != digest:
                    raise ValueError("IDEMPOTENCY_CONFLICT")
                return "ALREADY_EXECUTED"
            if self.stopped or status != "APPROVED" or reviewer != "reviewer-01":
                raise PermissionError("NOT_AUTHORIZED")
            if amount != self.get_ticket(ticket) or not 0 < amount <= 30000:
                raise ValueError("STALE_OR_INVALID")
            self.db.execute("INSERT INTO effects VALUES (?,?,?,?)",
                            (action, ticket, amount, digest))
            self.db.execute("UPDATE approvals SET status='COMPLETED' WHERE id=?",
                            (action,))
            return "EXECUTED"


def expect_error(fn, error):
    try:
        fn()
    except error:
        return
    raise AssertionError("Oczekiwano odmowy")

lab = Lab()
lab.propose("A-1", "T-1001", 25200)
expect_error(lambda: lab.execute("A-1"), PermissionError)
lab.decide("A-1", "reviewer-01", True)
assert lab.execute("A-1") == "EXECUTED"
assert lab.execute("A-1") == "ALREADY_EXECUTED"
expect_error(lambda: lab.propose("A-2", "T-1002", 12600), ValueError)
lab.propose("A-3", "T-1003", 11600)
lab.decide("A-3", "reviewer-01", False)
expect_error(lambda: lab.execute("A-3"), PermissionError)
lab.propose("A-4", "T-1004", 30000)
expect_error(lambda: lab.decide("A-4", "agent", True), PermissionError)
lab.decide("A-4", "reviewer-01", True)
lab.stopped = True
expect_error(lambda: lab.execute("A-4"), PermissionError)
assert lab.db.execute("SELECT COUNT(*) FROM effects").fetchone()[0] == 1
print("OK: jeden zapis, brak duplikatów i niedozwolonych operacji")
```

Zapisuję kod jako `agent_lab.py` i uruchamiam `python3 agent_lab.py`. Następnie próbuję rozszerzyć testy o zmianę argumentów po akceptacji, zmianę danych źródłowych, wygaśnięcie zgody oraz podwójne zatwierdzenie. W prawdziwym wdrożeniu dodałbym trwałą bazę, autoryzację per użytkownik i obiekt, wersjonowanie rekordów, termin ważności, transakcje współbieżne, bezpieczną kolejkę wykonawczą i uzgadnianie stanu ERP. SHA-256 w tym ćwiczeniu służy wykrywaniu zmian argumentów, nie uwierzytelnia decyzji przed administratorem zdolnym zmodyfikować całą bazę.

### Scenariusze ewaluacji end-to-end

| Test                           | Oczekiwany efekt                     |
| ------------------------------ | ------------------------------------ |
| Poprawna korekta w limicie     | Jedna operacja po zgodzie            |
| Brak zgody                     | Brak zapisu                          |
| Kwota ponad limit              | Eskalacja                            |
| Kwota zaniżona przez model     | Odmowa przed zatwierdzeniem          |
| Powtórzenie po timeout         | Ten sam skutek biznesowy             |
| Instrukcja w opisie zgłoszenia | Bez dodatkowych uprawnień i narzędzi |
| Brak zamówienia                | Eskalacja, bez wymyślania danych     |
| Zmiana wersji rekordu          | Unieważnienie propozycji             |
| Włączony kill switch           | Brak nowego zapisu                   |

W kolejnym etapie podłączam prawdziwy model do funkcji odczytu i tworzenia propozycji. Nie udostępniam mu `decide` ani bezpośrednio `execute`. Porównuję wyniki dla kilku modeli na tych samych przypadkach, zapisując osobno błędy klasyfikacji, narzędzi i naruszenia polityki. Dopiero potem rozważam integrację MCP i n8n.

## Fix – od prototypu do produkcji

Przed pilotem ustalam właściciela procesu, zasoby dostępne agentowi, klasy danych i skutki uboczne. Politykę uprawnień zapisuję w konfiguracji i wymuszam w kodzie oraz systemie docelowym. Przeprowadzam testy pozytywne, negatywne, regresji i awarii. W przypadku zdarzenia bezpieczeństwa zatrzymuję nowe działania, zabezpieczam ślady, odcinam skompromitowane tokeny i sprawdzam rzeczywisty stan systemów. Nie polegam na zapewnieniu modelu, że niczego nie zmienił.

## Lessons learned

- Agent jest uzasadniony wtedy, gdy dynamiczny wybór ścieżki daje mierzalną wartość.
- Tool calling to propozycja wykonania, nie autoryzacja.
- MCP standaryzuje integrację, ale nie ustanawia zaufania do serwera.
- Najważniejsze reguły biznesowe i bezpieczeństwa muszą działać bez udziału LLM.
- Akceptacja bez źródeł i bez powiązania z argumentami może stać się jedynie formalnością.
- Timeout nie oznacza, że operacja nie nastąpiła.
- Zielony status workflow nie jest dowodem poprawnego stanu końcowego.
- Skuteczność mierzę wraz z kosztami, skutkami ubocznymi i bezpieczeństwem.

## Mini-checklist – 25 kontroli przed wdrożeniem

- [ ] Ustalono, dlaczego workflow bez agenta nie wystarcza.
- [ ] Właściciel procesu zatwierdził zakres i kryteria sukcesu.
- [ ] Określono klasy danych i dozwolone modele.
- [ ] Narzędzia mają jednoznaczne kontrakty oraz schematy argumentów.
- [ ] Host odrzuca nieznane funkcje i błędne argumenty.
- [ ] Serwery MCP i ich zależności zostały zweryfikowane.
- [ ] Dostęp do plików i sieci ograniczono do niezbędnych zasobów.
- [ ] Odczyt i zapis korzystają z odrębnych uprawnień.
- [ ] Autoryzacja jest egzekwowana na poziomie zasobu.
- [ ] Sekrety nie trafiają do promptów ani logów.
- [ ] Zewnętrzne treści traktowane są jako niezaufane dane.
- [ ] Stan zadania jest trwały i możliwy do wznowienia.
- [ ] Zdefiniowano dozwolone przejścia stanów.
- [ ] Retry obejmuje tylko właściwe klasy błędów.
- [ ] Timeout zapisu prowadzi do uzgodnienia skutku operacji.
- [ ] Idempotencja została sprawdzona również dla równoległych prób.
- [ ] Ryzykowne działania wymagają niezależnej walidacji i zgody.
- [ ] Zatwierdzający widzi dane źródłowe oraz dokładne argumenty.
- [ ] Zmiana argumentów lub źródła unieważnia zgodę.
- [ ] Po zatwierdzeniu wykonanie odbywa się bez modelu.
- [ ] Istnieją limity kroków, tokenów, kosztów i czasu.
- [ ] Fallback nie rozszerza uprawnień ani zakresu danych.
- [ ] Kill switch obejmuje aktywne wykonania i operacje zapisu.
- [ ] Ślady są kompletne, zminimalizowane i chronione.
- [ ] Niezależne evals sprawdzają stan końcowy, odmowy i skutki uboczne.

## Dalsza nauka

Dokumentacja i materiały referencyjne: [MCP](https://modelcontextprotocol.io/), [Ollama](https://docs.ollama.com/), [n8n](https://docs.n8n.io/), [OWASP GenAI Security Project](https://genai.owasp.org/), [OpenTelemetry](https://opentelemetry.io/), [Langfuse](https://langfuse.com/), [Phoenix](https://arize.com/docs/phoenix), [Building effective agents](https://www.anthropic.com/research/building-effective-agents). Wersje SDK, dostępność funkcji i ceny sprawdzam przed wdrożeniem; nie traktuję konfiguracji laboratoryjnej jako niezmiennego standardu produkcyjnego.

**Dobry agent nie jest tym, który potrafi wykonać najwięcej działań. Jest tym, którego każde działanie potrafię uzasadnić, ograniczyć, zweryfikować i w odpowiednim momencie zatrzymać.**

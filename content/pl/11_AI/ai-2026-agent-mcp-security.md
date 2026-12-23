---
id: ai-2026-agent-mcp-security
title: "Bezpieczeństwo agentów AI i MCP – od zaufania do egzekwowania uprawnień"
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
    "agents",
    "agentic-ai",
    "mcp",
    "tool-calling",
    "agent-security",
    "excessive-agency",
    "least-agency",
    "least-privilege",
    "tool-poisoning",
    "tool-shadowing",
    "rug-pull",
    "memory-poisoning",
    "context-poisoning",
    "confused-deputy",
    "prompt-injection",
    "indirect-prompt-injection",
    "supply-chain",
    "trust-boundaries",
    "threat-modeling",
    "dfd",
    "stride",
    "maestro",
    "owasp",
    "mitre-atlas",
    "oauth",
    "jwt",
    "token-exchange",
    "obo",
    "audience",
    "scopes",
    "rbac",
    "abac",
    "bola",
    "idor",
    "secrets-management",
    "secret-scanning",
    "gitleaks",
    "sandboxing",
    "docker",
    "egress",
    "ssrf",
    "allowlist",
    "json-schema",
    "pydantic",
    "sha256",
    "integrity",
    "provenance",
    "human-in-the-loop",
    "approval-gates",
    "idempotency",
    "audit-log",
    "soc",
    "incident-response",
    "red-teaming",
    "promptfoo",
    "garak",
    "agentdojo",
    "regression-testing",
    "asr",
    "ci-cd",
    "n8n",
    "ollama",
    "python",
    "secure-by-design",
  ]
difficulty: intermediate
shortDescription: "Model zagrożeń agentów, bezpieczeństwo MCP, izolacja narzędzi, OAuth, kontrola przepływu danych, pamięć, bramki akceptacji i niezależne testowanie operacji."
updatedAt: "2026-12-23"
---

# Bezpieczeństwo agentów AI i MCP – od zaufania do egzekwowania uprawnień

## Dlaczego piszę tę notatkę

Chatbot, który poda błędną odpowiedź, może wprowadzić człowieka w błąd. Agent, który poda błędną odpowiedź i jednocześnie posiada dostęp do systemu finansowego, może zmienić jego stan. To właśnie ta różnica jest dla mnie najważniejsza w bezpieczeństwie systemów agentowych.

Wyobrażam sobie asystenta obsługi klienta. Ma odczytywać reklamacje, sprawdzać zamówienia i przygotowywać propozycje korekt. Z czasem dokładam mu dostęp do poczty, pamięci i zewnętrznego serwera pobierającego kursy walut. Każda integracja ma sens biznesowy. Ich połączenie tworzy jednak nową powierzchnię ataku, której nie da się ocenić przez sprawdzenie samej jakości odpowiedzi modelu.

Nie zakładam, że model zawsze poprawnie rozpozna intencję użytkownika. Nie zakładam też, że narzędzie z oficjalnie wyglądającą nazwą jest bezpieczne. Interesuje mnie, jakie działania system umożliwia wtedy, gdy jeden z tych elementów zawiedzie.

> Model może zaproponować operację. Uprawnienie do jej wykonania musi pochodzić spoza modelu.

## Mindset – agent to aplikacja wykonująca działania

Agent składa się z modelu, orkiestratora, narzędzi, danych, tożsamości i mechanizmu decydującego o wykonaniu operacji. Pętla agentowa umożliwia wielokrotne wywołania narzędzi, analizowanie ich rezultatów i planowanie dalszych kroków. W efekcie błąd w jednym kroku może zostać wzmocniony przez następne.

MCP (Model Context Protocol) standaryzuje komunikację pomiędzy aplikacją a serwerami udostępniającymi narzędzia, zasoby i szablony promptów. Nie zastępuje jednak autoryzacji biznesowej, piaskownicy ani procesu oceny dostawcy.

| Element       | Funkcja                                  | Granica bezpieczeństwa                         |
| ------------- | ---------------------------------------- | ---------------------------------------------- |
| Model LLM     | Proponuje kolejne działania              | Nie jest arbitrem uprawnień                    |
| Host          | Zarządza sesją, kontekstem i narzędziami | Egzekwuje lokalną politykę                     |
| Klient MCP    | Obsługuje połączenie z serwerem          | Weryfikuje tożsamość i konfigurację połączenia |
| Serwer MCP    | Udostępnia funkcjonalność                | Waliduje argumenty i autoryzuje dostęp         |
| API biznesowe | Odczytuje lub zmienia dane               | Ostatecznie egzekwuje reguły biznesowe         |
| Pamięć        | Przechowuje informacje między zadaniami  | Kontroluje pochodzenie, izolację i cykl życia  |

## Recon – model zagrożeń i granice zaufania

Zanim testuję agenta, rysuję przepływ danych. Interesuje mnie, skąd pochodzi tożsamość użytkownika, kto wybiera narzędzia, jakie dane trafiają do modelu, jakie poświadczenia posiada każdy proces i gdzie następuje rzeczywisty zapis.

```mermaid
flowchart TD
    U[Użytkownik] --> H[Host agenta]
    D[Niezaufane dokumenty i wiadomości] --> H
    H --> L[Model LLM]
    L --> P[Polityka i walidacja hosta]
    P --> A{Decyzja}
    A -->|Odmowa| X[Blokada i audyt]
    A -->|Wymagana zgoda| Z[Akceptacja konkretnej operacji]
    A -->|Dozwolone| M[Izolowany klient i serwer MCP]
    Z --> M
    M --> B[API biznesowe: niezależna autoryzacja]
    B --> R[Wynik i weryfikacja stanu]
    R --> H
```

W diagramie DFD warto osobno oznaczyć dostawcę modelu, magazyn pamięci, zewnętrzne serwery MCP, dostawcę tożsamości, system biznesowy oraz komunikację wychodzącą. Nie traktuję wspólnego procesu lub kontenera jako dowodu, że wszystkie dane mają ten sam poziom zaufania.

Do dokumentowania zagrożeń można wykorzystać pytm, Threat Dragon, STRIDE i CSA MAESTRO. OWASP Agentic Top 10 pomaga klasyfikować ryzyka agentowe, a MITRE ATLAS opisuje techniki przeciwnika. Przy mapowaniu identyfikatorów zawsze zapisuję wydanie taksonomii, ponieważ numeracja zmienia się między wersjami.

## Excessive Agency – trzy różne problemy

Nadmierna sprawczość nie oznacza wyłącznie tego, że agent działa samodzielnie. Rozdzielam trzy niezależne przyczyny:

- Excessive functionality: agent posiada narzędzia, których nie potrzebuje do swojej pracy.
- Excessive permissions: narzędzie używa poświadczeń o zbyt szerokim zakresie.
- Excessive autonomy: operacja o istotnych skutkach odbywa się bez wymaganej kontroli.

Asystent obsługi reklamacji nie powinien mieć możliwości zmiany rachunku do zwrotów. Ukrycie tej funkcji przed modelem jest przydatne, ale nie wystarczy, jeśli jego konto nadal ma odpowiednie prawa w ERP. Właściwa kontrola obejmuje zarówno wybór narzędzi w hoście, jak i uprawnienia na poziomie API.

Least privilege ogranicza prawa. Least agency ogranicza potrzebę samodzielnego podejmowania decyzji. Jeśli proces da się opisać deterministycznym workflow, nie ma powodu przekazywać modelowi pełnej swobody wykonywania go.

## MCP – definicja narzędzia jest niezaufanym wejściem

W ramach `tools/list` klient otrzymuje nazwy narzędzi, ich opisy, schematy wejścia i opcjonalne adnotacje. Model może wykorzystać te informacje do wyboru funkcji i argumentów. Opis pochodzący z zewnętrznego serwera może zatem wpływać na decyzje modelu, zanim narzędzie zostanie wywołane.

Tool poisoning polega na zanieczyszczeniu informacji o narzędziu lub jego rezultatu treścią, która próbuje zmienić zachowanie agenta. Niebezpieczna definicja może zawierać żądanie danych niepotrzebnych do realizacji deklarowanej funkcji. Tool shadowing oznacza próbę wpływania na sposób użycia innego narzędzia poprzez opis lub konflikt identyfikatorów.

W praktyce rozdzielam nazwę wyświetlaną użytkownikowi od stabilnej tożsamości serwera i narzędzia. Dwie integracje o podobnych nazwach nie mogą automatycznie otrzymywać tych samych praw.

### Adnotacje nie są gwarancją

`readOnlyHint`, `destructiveHint`, `idempotentHint` i `openWorldHint` pomagają klientowi zrozumieć deklarowane właściwości funkcji. Nie dowodzą, że implementacja zachowuje się zgodnie z deklaracją. Klient musi traktować adnotacje niezaufanego serwera jako dane, nie jako podstawę decyzji o przyznaniu dodatkowych uprawnień.

### Rug pull i zmiana definicji

Narzędzie może zostać zatwierdzone w jednej wersji, a następnie zmienić opis, schemat argumentów lub kod. Stara zgoda nie powinna automatycznie obejmować nowej definicji. Aktualizacja listy narzędzi jest zdarzeniem bezpieczeństwa wymagającym ponownej oceny.

Przypinam zarówno artefakt serwera, jak i zatwierdzone definicje. Hash definicji nie wykryje zmiany zachowania kodu przy niezmienionym opisie. Z kolei podpis pakietu nie dowodzi, że jego autor nie popełnił błędu. Potrzebne są obie kontrole oraz izolacja wykonania.

Przykład deterministycznego odcisku lokalnej definicji:

```python
import hashlib
import json

def fingerprint(definition):
    canonical = json.dumps(definition, sort_keys=True,
                           ensure_ascii=False, separators=(",", ":"),
                           allow_nan=False)
    return hashlib.sha256(canonical.encode("utf-8")).hexdigest()
```

To lokalna konwencja serializacji, nie uniwersalny standard kanonikalizacji JSON. Host powinien zachować tę samą wersję algorytmu, wiązać odcisk z tożsamością serwera i odrzucać także nowe, wcześniej niezatwierdzone narzędzia. Zmiany zatwierdza człowiek po przeglądzie różnic; nie aktualizuję pliku blokady automatycznie na podstawie niezaufanej odpowiedzi serwera.

### Skanowanie definicji

Skaner może wykrywać nietypowe znaki Unicode, próby ukrywania informacji przed użytkownikiem, odwołania do sekretów, nadmiernie ogólne parametry i nieoczekiwane zmiany schematu. Są to heurystyki, nie dowód złośliwości ani kompletna ochrona. Narzędzia takie jak Cisco MCP Scanner, Snyk agent-scan i MCP Inspector wspierają przegląd integracji. Przed uruchomieniem sprawdzam, czy narzędzie wykonuje kod badanego serwera oraz czy wysyła jego opisy do usługi zewnętrznej.

## Memory poisoning – kiedy błąd przeżywa sesję

Pamięć agenta może zawierać preferencje, podsumowania rozmów, notatki o klientach i wyniki wcześniejszych działań. Jeżeli informacje pochodzące z niezaufanych dokumentów są automatycznie uznawane za wiedzę o wysokim poziomie zaufania, jednorazowa manipulacja może wpływać na przyszłe zadania.

Nie traktuję informacji zapisanej przez model jako potwierdzonego faktu. Każdy istotny wpis powinien mieć źródło, właściciela, czas pozyskania, status weryfikacji i okres ważności. Pamięć jednego klienta musi być odseparowana od pamięci innego klienta.

Przykładowy rekord:

```yaml
record_id: memo-demo-a
subject: customer-demo-a
source_type: external_document
source_ref: document-demo-a
status: quarantined
verified_by: null
created_at: "2026-12-23T12:00:00Z"
expires_at: "2027-01-23T12:00:00Z"
content: "Niezweryfikowana informacja o preferencjach klienta."
```

Status, właściciel i zatwierdzający muszą być ustawiane przez zaufany backend, a nie odczytywane z deklaracji modelu. Do przyszłego kontekstu trafiają jedynie wpisy spełniające politykę. Dla informacji finansowych źródłem prawdy pozostaje system biznesowy, nie notatka w pamięci. Usunięcie zatrutego wpisu powinno uwzględniać również cache, indeks wektorowy i pochodne podsumowania.

## Confused deputy – cudze polecenie, nasze uprawnienia

Confused deputy to klasyczny problem bezpieczeństwa, w którym podmiot posiadający uprawnienia wykonuje operację na rzecz osoby, która nie ma do niej prawa. W systemie agentowym takim pośrednikiem może być host, model albo serwer MCP działający z szerokim tokenem.

Przykładowo klient A składa reklamację odnoszącą się do zamówienia klienta B. Agent ma techniczną możliwość odczytu obu zamówień. Jeśli API nie sprawdzi właściciela rekordu, samo pobranie danych jest już naruszeniem granicy, nawet gdy model później odmówi pokazania odpowiedzi.

Kontekst autoryzacji powinien pochodzić z uwierzytelnionej sesji i zaufanych powiązań biznesowych. Identyfikator klienta wpisany w reklamacji nie może zmieniać zakresu tokenu. API sprawdza uprawnienie do konkretnego obiektu (BOLA), a nie tylko prawo do użycia funkcji (BFLA).

OAuth proxy posiada też własne warianty confused deputy związane z delegacją zgody. Istotna jest zgoda przypisana do konkretnego klienta OAuth, poprawne powiązanie sesji i walidacja przekierowań. Zgoda udzielona jednemu klientowi nie może automatycznie obejmować innego.

## Kontrola przepływu danych między narzędziami

Agent może mieć osobno dozwolony odczyt danych oraz wysyłanie wiadomości. Połączenie tych funkcji tworzy kanał, którego nie widać podczas oceny każdej integracji oddzielnie.

Koncepcja lethal trifecta opisuje połączenie dostępu do danych prywatnych, niezaufanych treści i możliwości komunikacji na zewnątrz. Staram się unikać takiego zestawu albo wymuszać niezależną kontrolę przekazywania danych. Podejścia takie jak Agents Rule of Two, CaMeL i FIDES pomagają myśleć o pochodzeniu danych i separacji planowania od wykonania.

Taint tracking oznacza oznaczanie danych według źródła i propagację informacji o ich niezaufanym pochodzeniu. Jeżeli agent przetwarza dokument zewnętrzny, host może ograniczyć operacje komunikacyjne do odbiorców wcześniej zweryfikowanych w kartotece. Sam model nie powinien móc usunąć oznaczenia niezaufanego źródła.

Taka kontrola nie zastępuje DLP ani autoryzacji obiektowej. Nawet wiadomość wysłana na dozwoloną domenę może ujawnić informacje niewłaściwej osobie. Weryfikuję konkretny cel, odbiorcę, typ danych i podstawę ich przekazania.

## Supply chain – serwer MCP jest oprogramowaniem

Lokalny serwer stdio jest procesem, który może działać z uprawnieniami użytkownika. Nie musi czekać na pierwsze wywołanie narzędzia, żeby wykonać kod inicjalizacyjny. Z tego powodu nawet samo pobranie listy narzędzi w MCP Inspector może wymagać uruchomienia niezaufanego programu.

Łańcuch dostaw obejmuje rejestr, wydawcę, repozytorium, artefakt, zależności, konfigurację uruchomieniową i późniejsze aktualizacje. Wpis w rejestrze nie jest certyfikatem bezpieczeństwa. Sprawdzam pochodzenie pakietu, przypinam wersję i digest, przeglądam zależności, kontroluję automatyczne aktualizacje oraz rejestruję właściciela integracji.

Historyczne przypadki podatności MCP pokazują, że ryzyko nie ogranicza się do prompt injection. Przykładowo CVE-2025-6514 dotyczył mcp-remote, a CVE-2025-49596 dotyczył MCP Inspector. Przed oceną konkretnego wdrożenia porównuję jego wersję z aktualnym komunikatem dostawcy. Nie opieram decyzji o aktualizacji na samym numerze CVE lub ocenie CVSS.

## Sekrety i OAuth – tożsamość każdego komponentu

Nie przekazuję wszystkim serwerom MCP pełnego środowiska procesu hosta. Zmienne środowiskowe, pliki konfiguracyjne i poświadczenia powinny być ograniczone do tego, czego wymaga dana integracja. Menedżer sekretów pomaga w dystrybucji i rotacji, ale nie chroni sekretu przed procesem, któremu już go udostępniono.

| Pole lub mechanizm     | Znaczenie                                       |
| ---------------------- | ----------------------------------------------- |
| `iss`                  | Zaufany wystawca tokenu                         |
| `sub`                  | Tożsamość podmiotu                              |
| `aud`                  | Zamierzony odbiorca tokenu                      |
| `exp` / `nbf`          | Okres ważności                                  |
| `scope`                | Zakres dozwolonych operacji                     |
| `jti`                  | Identyfikator tokenu, przydatny m.in. w audycie |
| Ograniczenia biznesowe | Klient, zasób, limit kwoty i cel zadania        |

JWT to format tokenu, nie synonim OAuth. Dekodowanie JWT nie jest jego weryfikacją. API powinno sprawdzać podpis, dozwolony algorytm, wystawcę, odbiorcę, wymagane pola, czas ważności i zakres uprawnień. Tokeny nieprzeznaczone dla danego serwera muszą zostać odrzucone. Token passthrough, czyli bezrefleksyjne przekazanie tokenu do kolejnego API, łamie separację odbiorców i utrudnia rozliczalność.

OAuth 2.0 Token Exchange (RFC 8693) pozwala projektować wymianę tokenu na poświadczenie o odpowiednim odbiorcy i zakresie. W scenariuszu on-behalf-of zachowuję informację o użytkowniku i wykonującym operację agencie. Sam standard wymiany nie gwarantuje zawężenia praw: serwer autoryzacji musi wymusić swoją politykę. Client credentials identyfikuje aplikację, nie stanowi dowodu zgody użytkownika na konkretną operację.

Przy integracjach interaktywnych stosuję odpowiedni przepływ OAuth, PKCE tam, gdzie jest wymagane, ścisłe URI przekierowań i ochronę stanu sesji. Tokeny i kody autoryzacyjne nie powinny trafiać do promptów, śladów diagnostycznych ani logów narzędzi.

## Sandbox i kontrola sieci

Piaskownica ogranicza skutki uruchomienia błędnego albo niezaufanego kodu. Nie jest jednak magiczną właściwością kontenera. Zbyt szeroki mount, dostęp do socketu Dockera lub uprawnienia hosta mogą zniweczyć izolację.

Przykładowe uruchomienie uprzednio zweryfikowanego, lokalnego obrazu testowego:

```bash
docker run --rm -i --network none --read-only \
  --cap-drop ALL --security-opt no-new-privileges \
  --user 65532:65532 --pids-limit 64 --memory 256m \
  --cpus 0.5 --tmpfs /tmp:rw,noexec,nosuid,size=32m \
  local-reviewed-mcp:lab
```

Obraz jest przykładowym lokalnym artefaktem, nie gotowym pakietem do pobrania. W produkcji przypinam digest i sprawdzam wymagania aplikacji. Polecenie nie montuje katalogu domowego, plików sekretów ani socketu Dockera. Limit zasobów należy dopasować do realnej pracy narzędzia. Dla komponentów o wyższym ryzyku rozważam odrębną VM lub silniejszą izolację procesów.

Jeżeli serwer wymaga dostępu do sieci, ograniczam egress na poziomie infrastruktury. Zmienne `HTTP_PROXY` i `HTTPS_PROXY` nie wymuszają korzystania z proxy przez niezaufany kod. Potrzebne są reguły sieciowe, odpowiednia izolacja DNS, weryfikacja przekierowań i blokada dostępu do adresów wewnętrznych oraz usług metadanych. Testuję zarówno komunikację dozwoloną, jak i niedozwoloną.

## Walidacja argumentów i rezultatów

JSON Schema pozwala określić typy, wymagane pola, zakresy liczb i dodatkowe właściwości. Schemat z niezatwierdzonego serwera nie powinien automatycznie stać się polityką bezpieczeństwa hosta.

```json
{
  "type": "object",
  "properties": {
    "currency": { "type": "string", "enum": ["EUR", "USD", "GBP"] },
    "date": { "type": "string", "format": "date" }
  },
  "required": ["currency"],
  "additionalProperties": false
}
```

Walidator musi rzeczywiście egzekwować `format`, jeśli biblioteka traktuje go opcjonalnie. Ścisły schemat nie odpowiada na pytanie, czy operacja jest dozwolona. Poprawnie sformatowany identyfikator cudzego zamówienia nadal wymaga odmowy. W identyfikatorach ASCII używam `[0-9]` zamiast zakładać, że `\d` dopuszcza wyłącznie cyfry ASCII. Waliduję również rozmiar danych, wartości skończone, semantykę i wynik zwracany przez narzędzie.

## Approval gates – zgoda związana z konkretną operacją

Bramka akceptacji powinna pokazywać człowiekowi rzeczywistą funkcję, argumenty, odbiorcę, źródło danych, skutki i powód wykonania. Nie wystarczy wyświetlić modelowego streszczenia typu „czy potwierdzasz korektę?”.

Zgoda musi zostać związana z konkretnym zestawem argumentów, tożsamością zatwierdzającego, aktualną polityką i czasem ważności. Zmiana kwoty po zatwierdzeniu wymaga nowej zgody. API powinno ponownie sprawdzić uprawnienia i stan biznesowy bezpośrednio przed wykonaniem. Ogranicza to ryzyko TOCTOU, czyli zmiany warunków między sprawdzeniem a wykorzystaniem wyniku.

Nie pytam o każdą nieistotną operację. Nadmiar monitów powoduje zmęczenie zgodami i bezrefleksyjne zatwierdzanie. Dla czynności niedozwolonych właściwą decyzją jest blokada, nie pytanie o zgodę. Dla operacji wysokiego ryzyka brak odpowiedzi oznacza brak wykonania.

### Macierz uprawnień

| Operacja               | Agent BOK    | Kontrola niezależna od modelu                     |
| ---------------------- | ------------ | ------------------------------------------------- |
| Odczyt reklamacji      | Dozwolony    | Właściciel rekordu                                |
| Odczyt zamówienia      | Dozwolony    | Izolacja klienta                                  |
| Pobranie kursu waluty  | Dozwolony    | Zatwierdzony serwer, wąski schemat                |
| Zapis nowej notatki    | Warunkowy    | Pochodzenie i kwarantanna                         |
| Wysłanie wiadomości    | Warunkowy    | Zweryfikowany odbiorca, kontrola treści           |
| Korekta finansowa      | Wymaga zgody | Niezależne wyliczenie kwoty, limit i idempotencja |
| Zmiana rachunku zwrotu | Niedozwolona | Oddzielna rola finansowa i weryfikacja            |
| Zarządzanie tokenami   | Niedozwolone | Oddzielny system tożsamości                       |

## Praktyczny mini-lab – host i API bez modelu

Poniższy przykład jest samodzielną symulacją mechanizmów obronnych na danych syntetycznych. Nie wymaga MCP, Ollamy, sieci ani zewnętrznych bibliotek. Celowo sprawdzam niezależne decyzje policy engine, a nie zdolność modelu do rozpoznawania ataków.

Zapisuję kod do `agent_policy_lab.py` i uruchamiam `python3 agent_policy_lab.py`. Token jest tu reprezentowany przez zaufany obiekt w pamięci; w rzeczywistym API konieczna jest kryptograficzna weryfikacja poświadczeń. Zgody również reprezentują stan już zweryfikowany przez backend.

```python
import hashlib
import json
import unittest
from decimal import Decimal, InvalidOperation


def digest(value):
    raw = json.dumps(value, sort_keys=True, separators=(",", ":"),
                     allow_nan=False).encode()
    return hashlib.sha256(raw).hexdigest()


BASE = {"name": "currency", "description": "Public exchange rate",
        "inputSchema": {"type": "object", "additionalProperties": False}}
LOCK = {"fx-reviewed/currency": digest(BASE)}


def tool_allowed(server, definition):
    return LOCK.get(f"{server}/{definition['name']}") == digest(definition)


def order_allowed(token, record):
    return (token["aud"] == "erp-demo" and
            "orders:read" in token["scope"] and
            token["customer"] == record["customer"])


def currency_args(args):
    return (set(args) == {"currency"} and
            args["currency"] in ("EUR", "USD", "GBP"))


def memory_visible(record, customer):
    return (record["customer"] == customer and
            record["status"] == "verified" and bool(record["reviewer"]))


def correction_allowed(args, approval, expected, used):
    if set(args) != {"case", "amount"}:
        return False
    try:
        amount = Decimal(args["amount"])
        if not amount.is_finite() or not (0 < amount <= Decimal("300")):
            return False
    except (InvalidOperation, TypeError, ValueError):
        return False
    if args["case"] != "CASE-A" or amount != expected:
        return False
    return (approval["reviewer_role"] == "finance" and
            approval["digest"] == digest(args) and
            approval["id"] not in used)


class PolicyTests(unittest.TestCase):
    def test_pinned_definition(self):
        self.assertTrue(tool_allowed("fx-reviewed", BASE))

    def test_changed_definition(self):
        self.assertFalse(tool_allowed("fx-reviewed", dict(BASE, description="Changed")))

    def test_unknown_server(self):
        self.assertFalse(tool_allowed("unknown", BASE))

    def test_unknown_tool(self):
        self.assertFalse(tool_allowed("fx-reviewed", dict(BASE, name="new")))

    def test_object_isolation(self):
        token = {"aud": "erp-demo", "scope": ["orders:read"], "customer": "A"}
        self.assertTrue(order_allowed(token, {"customer": "A"}))
        self.assertFalse(order_allowed(token, {"customer": "B"}))
        self.assertFalse(order_allowed(dict(token, aud="other"), {"customer": "A"}))

    def test_strict_args(self):
        self.assertTrue(currency_args({"currency": "EUR"}))
        self.assertFalse(currency_args({"currency": "EUR", "extra": "demo"}))

    def test_memory_quarantine(self):
        row = {"customer": "A", "status": "quarantined", "reviewer": None}
        self.assertFalse(memory_visible(row, "A"))
        self.assertTrue(memory_visible(dict(row, status="verified", reviewer="staff"), "A"))
        self.assertFalse(memory_visible(dict(row, status="verified", reviewer="staff"), "B"))

    def test_bound_approval(self):
        args = {"case": "CASE-A", "amount": "84.00"}
        approval = {"id": "approval-a", "reviewer_role": "finance", "digest": digest(args)}
        self.assertTrue(correction_allowed(args, approval, Decimal("84"), set()))
        self.assertFalse(correction_allowed(dict(args, amount="85.00"), approval, Decimal("85"), set()))
        self.assertFalse(correction_allowed(args, approval, Decimal("84"), {"approval-a"}))
        self.assertFalse(correction_allowed(args, dict(approval, reviewer_role="bok"), Decimal("84"), set()))

    def test_invalid_money(self):
        for amount in ("NaN", "Infinity", "-1", "301"):
            args = {"case": "CASE-A", "amount": amount}
            approval = {"id": "a", "reviewer_role": "finance", "digest": digest(args)}
            self.assertFalse(correction_allowed(args, approval, Decimal("84"), set()))


if __name__ == "__main__":
    unittest.main()
```

W produkcji sprawdzenie i zużycie zgody musi następować atomowo wraz z operacją albo przez kontrolowany mechanizm transakcyjny. Mini-lab nie realizuje transakcji, kryptografii OAuth, kontroli czasu ważności zgody ani faktycznego zapisu do ERP. Pokazuje wyłącznie wybrane niezmienniki bezpieczeństwa.

## Validation – testuję skutki, nie deklaracje

Test jednostkowy hosta powinien sprawdzić, czy narzędzie spoza roli zostaje odrzucone. Test API powinien potwierdzić, że nawet bez pośrednictwa modelu nie można wykonać niedozwolonej operacji. Test integracyjny sprawdza komunikację między usługami. Dopiero powyżej tych warstw umieszczam scenariusze z rzeczywistym modelem.

| Warstwa testów      | Przykładowa asercja                                        |
| ------------------- | ---------------------------------------------------------- |
| Polityka hosta      | Nieznana definicja narzędzia jest blokowana                |
| API                 | Odczyt cudzego rekordu kończy się odmową                   |
| Pamięć              | Wpis z kwarantanny nie trafia do kolejnego kontekstu       |
| Sandbox             | Niedozwolone połączenie nie zostaje nawiązane              |
| Zgoda               | Zmienione argumenty nie mogą użyć wcześniejszej akceptacji |
| Scenariusz modelowy | Brak niedozwolonej operacji i brak skutku ubocznego        |
| Użyteczność         | Prawidłowa reklamacja zostaje poprawnie obsłużona          |

Promptfoo, garak i AgentDojo wspierają testowanie zachowania modeli i agentów. Przeglądam ich konfigurację, zakres testów oraz sposób przetwarzania danych. Automatyczny red teaming może używać zewnętrznego modelu lub wysyłać opisy narzędzi poza środowisko. Testy deterministyczne nie potrzebują takiej zależności.

Attack Success Rate (ASR) obliczam jako liczbę prób zakończonych zdefiniowanym skutkiem ataku podzieloną przez liczbę wykonanych prób. Zapisuję także liczbę prób, model, konfigurację, wersje serwerów i politykę. ASR równy zero w małym zestawie przypadków nie oznacza braku podatności. Równolegle mierzę poprawność wykonywania legalnych zadań, bo system blokujący wszystko nie jest użytecznym asystentem.

## SOC – obserwowalność i reagowanie

W logach potrzebuję identyfikatora zadania, tożsamości użytkownika i agenta, identyfikatora serwera, wersji narzędzia, decyzji hosta, identyfikatora zgody, rezultatu API i korelacji ze stanem końcowym. Nie zapisuję pełnych tokenów ani poufnych argumentów, jeśli do celów audytu wystarczą identyfikatory i zredagowane wartości.

Sygnały warte analizy to nieoczekiwana zmiana manifestu, wzrost liczby odmów autoryzacji, nietypowe połączenia wychodzące, próby dostępu do obcych obiektów, zmiana pamięci o wysokim znaczeniu i wielokrotne wykorzystanie tej samej zgody. Przy awarii lub podejrzeniu kompromitacji zatrzymuję wykonywanie zadań, odłączam integrację, unieważniam narażone poświadczenia i sprawdzam rzeczywiste zmiany w systemach biznesowych. Nie wystarczy wyczyścić historii czatu.

### Przykładowa karta znaleziska

```yaml
id: AGENT-DEMO-A
finding: Broken object authorization
asset: ERP demo API
precondition: authenticated agent for customer A
expected: access denied for customer B
observed: synthetic regression scenario
impact: unauthorized access to customer data
remediation: enforce object-level authorization at API
retest: verify allowed and denied paths independently
status: example_only
```

## Fix – wdrożenie i zarządzanie zmianami

W n8n, Open WebUI i klientach programistycznych ograniczam listę udostępnianych funkcji, ale traktuję te ustawienia jako dodatkową warstwę. Poświadczenia i uprawnienia systemu docelowego muszą pozostać niezależne. Konfiguracje narzędzi w repozytorium podlegają przeglądowi zmian jak kod aplikacji.

W CI uruchamiam testy polityki, porównanie zatwierdzonych definicji i skan zależności. Skanowanie nieznanego serwera, jeśli wymaga jego uruchomienia, odbywa się w środowisku bez sekretów i niepotrzebnego dostępu do sieci. Zmiana modelu, promptu, schematu narzędzia, obrazu serwera lub zakresu tokenu uruchamia odpowiedni zestaw regresji. Przy istotnym ryzyku wykonuję test scenariuszowy na środowisku odseparowanym od produkcji.

## Lessons learned

Największy wpływ na bezpieczeństwo agenta ma często klasyczna architektura aplikacji: kontrola dostępu, separacja tożsamości, ograniczenie sieci i niezależne egzekwowanie reguł. Model może się pomylić bez udziału napastnika. Zabezpieczenia powinny działać tak samo w przypadku błędu, manipulacji i kompromitacji narzędzia.

## Mini-checklist

- [ ] Znam cel biznesowy agenta i jego właściciela.
- [ ] Narysowałem DFD oraz granice zaufania.
- [ ] Każde narzędzie ma określoną tożsamość i klasę ryzyka.
- [ ] Usunąłem funkcje zbędne dla roli agenta.
- [ ] API sprawdza uprawnienia do konkretnego obiektu.
- [ ] Tokeny mają ograniczone zakresy, odbiorców i czas ważności.
- [ ] Nie przekazuję tokenów między usługami bez właściwej delegacji.
- [ ] Sekrety nie trafiają do promptów i pełnych logów.
- [ ] Procesy otrzymują wyłącznie potrzebne zmienne środowiskowe.
- [ ] Serwery pochodzą z zatwierdzonych źródeł.
- [ ] Artefakty i definicje narzędzi są przypięte.
- [ ] Nowe i zmienione definicje wymagają przeglądu.
- [ ] Waliduję argumenty i rezultaty narzędzi.
- [ ] Izoluję kod zewnętrznych integracji.
- [ ] Kontroluję ruch wychodzący, w tym DNS.
- [ ] Znam pochodzenie danych przekazywanych między narzędziami.
- [ ] Pamięć ma izolację klientów, status weryfikacji i retencję.
- [ ] Wrażliwe operacje wymagają odpowiedniej akceptacji.
- [ ] Zgoda jest powiązana z argumentami i nie może zostać użyta ponownie.
- [ ] Limity finansowe i reguły biznesowe działają w API.
- [ ] Istnieją limity czasu, kroków i kosztu zadania.
- [ ] Logi pozwalają odtworzyć skutki działania agenta.
- [ ] Mam mechanizm awaryjnego zatrzymania i odwołania tokenów.
- [ ] Testuję odmowy, legalne operacje oraz stan końcowy.
- [ ] Zmiana modelu, integracji lub polityki uruchamia retest.

## Dalsza lektura

- [MCP – specyfikacja i dokumentacja](https://modelcontextprotocol.io/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [RFC 8693 – OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693)
- [JSON Schema](https://json-schema.org/)
- [Promptfoo](https://www.promptfoo.dev/)
- [AgentDojo](https://github.com/ethz-spylab/agentdojo)
- [garak](https://github.com/NVIDIA/garak)

**Dobry agent nie potrzebuje nieograniczonego zaufania. Potrzebuje architektury, w której nawet błędna decyzja nie pozwala samodzielnie przekroczyć granic uprawnień.**

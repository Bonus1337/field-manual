---
id: ai-2026-saas-api-local
title: "SaaS, API czy model lokalny? - projektowanie bezpiecznej architektury AI"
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
    "slm",
    "saas",
    "api",
    "local-llm",
    "self-hosted",
    "hybrid-architecture",
    "inference",
    "open-weight",
    "open-source",
    "model-licensing",
    "hugging-face",
    "ollama",
    "lm-studio",
    "llama-cpp",
    "vllm",
    "open-webui",
    "anythingllm",
    "mlx",
    "gguf",
    "safetensors",
    "quantization",
    "q4-k-m",
    "kv-cache",
    "ram",
    "vram",
    "gpu",
    "cpu",
    "unified-memory",
    "memory-bandwidth",
    "mixture-of-experts",
    "prefill",
    "decode",
    "ttft",
    "throughput",
    "batching",
    "embedding",
    "reranker",
    "rag",
    "multimodal",
    "bielik",
    "pllum",
    "polish-language",
    "tokenization",
    "prompt-caching",
    "model-routing",
    "litellm",
    "api-gateway",
    "tco",
    "finops",
    "llmjacking",
    "secret-management",
    "data-classification",
    "data-residency",
    "data-retention",
    "zdr",
    "gdpr",
    "dlp",
    "sso",
    "supply-chain",
    "vendor-lock-in",
    "exit-strategy",
    "evals",
    "ai-governance",
  ]
difficulty: intermediate
shortDescription: "Wybór architektury SaaS, API, local i hybrid, dobór modeli i sprzętu, kwantyzacja, bezpieczeństwo inferencji, koszty tokenów oraz TCO i strategia wyjścia."
updatedAt: "2026-12-15"
---

# SaaS, API czy model lokalny? – projektowanie bezpiecznej architektury AI

## Dlaczego piszę tę notatkę

Uruchomienie modelu na własnym komputerze daje ogromną satysfakcję. Można odłączyć internet, zadać pytanie i obserwować, jak odpowiedź powstaje na własnym sprzęcie. Ale przejście od takiego eksperymentu do systemu obsługującego firmową dokumentację to zupełnie inny problem.

Czy lokalny model jest zawsze bezpieczniejszy? Czy po zakupie serwera inferencja jest darmowa? Czy większy model będzie lepiej analizować polskie faktury? Czy 100 tokenów na sekundę wystarczy dla całego działu? Każde z tych pytań wymaga innych dowodów.

> Nie wybieram modelu w oderwaniu od procesu. Najpierw ustalam, jakie dane wolno przetwarzać, jakiej jakości potrzebuję i kto będzie utrzymywał rozwiązanie.

## Mindset – model nie jest architekturą

Rozdzielam cztery warstwy, które w codziennym języku bywają wrzucane do jednego worka.

| Warstwa   | Znaczenie                                  | Przykład                                      |
| --------- | ------------------------------------------ | --------------------------------------------- |
| Model     | Wagi, architektura i mechanizm generowania | Bielik, Qwen, rodzina Claude                  |
| API       | Programowy dostęp do inferencji            | HTTP, SDK, endpoint zgodny z Chat Completions |
| Produkt   | Usługa z kontem, umową i funkcjami         | firmowy czat, platforma asystentów            |
| Interfejs | Sposób interakcji                          | WWW, CLI, IDE, własna aplikacja               |

Ten sam model może być dostępny bezpośrednio u producenta, przez chmurę publiczną lub w gotowym produkcie. Każdy kanał może mieć inne warunki retencji, przetwarzania danych, rozliczeń i dostępu do funkcji. Nazwa modelu nie jest wystarczającą informacją do oceny ryzyka.

W rejestrze rozwiązania zapisuję dostawcę, produkt, plan, identyfikator modelu, region, wersję API i właściciela procesu. Dzięki temu zmiana nazwy produktu nie jest automatycznie traktowana jako zmiana całej architektury.

## Recon – cztery sposoby wdrożenia

| Kryterium       | SaaS             | API                  | Lokalnie              | Hybryda             |
| --------------- | ---------------- | -------------------- | --------------------- | ------------------- |
| Integracja      | gotowy interfejs | własna aplikacja     | własna infrastruktura | kilka kanałów       |
| Koszt           | stanowiska       | użycie               | sprzęt i utrzymanie   | mieszany            |
| Kontrola danych | warunki usługi   | umowa i konfiguracja | własne zabezpieczenia | polityka routingu   |
| Start           | zwykle szybki    | wymaga integracji    | wymaga konfiguracji   | wymaga orkiestracji |
| Skalowanie      | dostawca         | dostawca i limity    | pojemność sprzętu     | zależne od ścieżki  |
| Ryzyko          | lock-in produktu | lock-in API          | sprzęt i kompetencje  | złożoność           |

SaaS sprawdza się, kiedy pracownicy potrzebują gotowego narzędzia do pisania, tłumaczenia i analizy. API pozwala osadzić inferencję w ERP, CRM lub automatyzacji. Lokalny runtime jest uzasadniony, kiedy dane nie mogą opuścić środowiska, potrzebna jest praca offline lub obciążenie jest stałe. Hybryda pozwala wybierać kanał osobno dla każdego procesu.

Nie zakładam jednak, że własny serwer automatycznie spełnia wymagania bezpieczeństwa. Nadal istnieją logi, kopie zapasowe, konta administratorów, podatności oraz ryzyko nieuprawnionego dostępu.

### Klasa danych jako bramka decyzyjna

Przykładowa wewnętrzna polityka (nie uniwersalny wymóg prawny):

| Dane        | Prywatny SaaS | Firmowy SaaS         | Zatwierdzone API     | Lokalnie                              |
| ----------- | ------------- | -------------------- | -------------------- | ------------------------------------- |
| Publiczne   | wg polityki   | tak                  | tak                  | tak                                   |
| Wewnętrzne  | nie           | tak                  | tak                  | tak                                   |
| Poufne      | nie           | po ocenie i redakcji | po ocenie i redakcji | tak, z kontrolą dostępu               |
| Zastrzeżone | nie           | nie                  | nie                  | tylko zatwierdzone środowisko offline |

Ocena jakości i ceny nie może przeważyć nad bezwzględnym ograniczeniem dotyczącym danych. Jeśli polityka zabrania wysyłania dokumentu poza organizację, nawet znakomity wynik benchmarku chmurowego niczego nie zmienia.

```mermaid
flowchart TD
 A[Proces i klasyfikacja danych] --> B{Czy wolno wysłać dane?}
 B -->|Nie| C[Lokalna inferencja]
 B -->|Tak| D{Czy potrzebna integracja?}
 D -->|Nie| E[Firmowy SaaS]
 D -->|Tak| F[Zatwierdzone API lub hybryda]
 C --> G[Test jakości i wydajności]
 E --> G
 F --> G
 G --> H[TCO i decyzja wdrożeniowa]
```

Wymuszam tę politykę technicznie: SSO, grupy użytkowników, DLP, dozwolone endpointy, kontrola ruchu wychodzącego i bramka API. Sam zapis w instrukcji modelu nie stanowi mechanizmu kontroli dostępu. Blokada DNS może pomóc ograniczać domeny, ale nie rozróżni kont prywatnych i firmowych w tej samej usłudze; potrzebna jest również kontrola tożsamości lub tenantu.

## Rodzaje modeli – nie każda operacja potrzebuje LLM

| Komponent    | Funkcja                          | Przykładowe zastosowanie      |
| ------------ | -------------------------------- | ----------------------------- |
| LLM          | generowanie i rozumowanie        | analiza złożonej dokumentacji |
| SLM          | mały model językowy              | klasyfikacja zgłoszeń         |
| Multimodalny | przetwarzanie różnych modalności | odczyt skanu faktury          |
| Embedding    | reprezentacja wektorowa          | wyszukiwanie procedur         |
| Reranker     | ponowna ocena trafności wyników  | wybór fragmentów do kontekstu |

SLM nie ma jednej sztywnej granicy parametrów. W praktyce często chodzi o modele poniżej około 10 mld parametrów, które można uruchomić na typowym urządzeniu. Rozmiar nie zastępuje testu na rzeczywistym zadaniu.

W przykładowym eksperymencie na fikcyjnych danych z 23 listopada 2026 r. trzy modele uzyskały identyczny wynik 10/10 w klasyfikacji wiadomości. W ekstrakcji dziesięciu pól faktury mały Bielik 1.5B uzyskał 6/10, a Gemma 4 E4B i Claude Opus 5.5 po 10/10. To wynik konkretnego eksperymentu, nie gwarancja dla innych dokumentów ani ranking uniwersalny.

### Embeddingi, reranking i RAG

Wyszukiwanie semantyczne polega na porównywaniu reprezentacji tekstu. Pytanie o przemoczony worek może odnaleźć procedurę uszkodzenia przesyłki, nawet jeśli nie występują w niej identyczne słowa. Wyszukiwanie słowami kluczowymi nadal ma wartość, szczególnie przy numerach dokumentów, identyfikatorach i nazwach własnych.

```mermaid
flowchart LR
 A[Pytanie] --> B[Embedding i wyszukiwanie słów]
 B --> C[Top 50 kandydatów]
 C --> D[Reranker]
 D --> E[Top 5 fragmentów]
 E --> F[LLM]
 F --> G[Odpowiedź ze źródłami]
```

Liczby 50 i 5 są przykładową konfiguracją, a nie obowiązkowym ustawieniem. Oceniam recall@k, trafność rankingu oraz poprawność końcowej odpowiedzi. Jeśli wyszukiwarka nie dostarczy właściwego fragmentu, nawet bardzo dobry model może nie mieć podstaw do odpowiedzi.

Przykłady komponentów do porównania: bge-m3, Qwen3-Embedding, multilingual-e5, PolDense i modele rerankujące. MMTEB mierzy jakość embeddingów w wielu językach, a PIRB koncentruje się na polskim wyszukiwaniu informacji. Wynik ogólny nie zastępuje testów na własnym korpusie.

Indeksowanie 2000 dokumentów po 2000 tokenów oznacza przetworzenie 4 mln tokenów. Przy przykładowych stawkach 0,02 i 0,13 USD za milion jest to odpowiednio 0,08 i 0,52 USD. To mały koszt finansowy, ale potencjalnie duży zakres ujawnienia danych: do zewnętrznego API trafia treść całej bazy. Lokalne embeddingi redukują ten transfer, lecz fragmenty przekazane chmurowemu LLM nadal podlegają zasadom ochrony danych.

## Open-weight to nie to samo co open source

Dostęp do wag umożliwia uruchomienie modelu we własnym runtime, ale nie przesądza o otwartości danych treningowych, kodu treningowego ani prawie do dowolnego wykorzystania.

Przed wdrożeniem sprawdzam model card, licencję bazową, licencję wersji dostrojonej i warunki redystrybucji. Apache 2.0 i MIT różnią się od licencji z ograniczeniami komercyjnymi, terytorialnymi czy progami użycia. Oznaczenie NC jest ważnym sygnałem do weryfikacji prawnej, a plik GGUF nie znosi ograniczeń modelu bazowego.

Bielik i PLLuM to przykłady rodzin rozwijanych z myślą o polszczyźnie. Nie zakładam, że każda ich wersja ma tę samą licencję ani że polski model wygrywa każdy polskojęzyczny benchmark.

Open-weight może być hostowany przez zewnętrznego dostawcę. Wtedy zachowuję potencjalną przenośność wag, lecz nadal przekazuję dane poza własną infrastrukturę.

## Praktyka – uruchomienie modelu lokalnego

LM Studio oferuje graficzny interfejs pobierania i uruchamiania modeli. Ollama dobrze pasuje do pracy z terminalem i automatyzacją. llama.cpp daje większą kontrolę nad parametrami inferencji, vLLM jest przeznaczony między innymi do serwowania modeli wielu użytkownikom. Open WebUI i AnythingLLM stanowią warstwę aplikacyjną, a nie same modele.

Na początek wybieram mały model instruct, z zaufanego repozytorium i w kwantyzacji dopasowanej do pamięci. Kontekst 4096–8192 tokenów jest rozsądnym punktem wyjścia dla krótkich zadań, ale nie dla każdego dokumentu.

Przykład z Ollamą (identyfikator modelu należy potwierdzić w bibliotece):

```bash
ollama run gemma4:e4b
ollama list
ollama ps
ollama show --license gemma4:e4b
ollama show --template gemma4:e4b
```

Interfejs API można sprawdzić bez budowania aplikacji:

```bash
curl --fail-with-body http://127.0.0.1:11434/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"gemma4:e4b","messages":[{"role":"user","content":"Wyjaśnij różnicę między RAM a VRAM w dwóch zdaniach."}],"temperature":0}'
```

Ollama i LM Studio mogą udostępniać endpointy zgodne z OpenAI. Zgodność podstawowego formatu nie oznacza identycznej obsługi narzędzi, obrazów, JSON Schema, streamingu czy parametrów rozumowania. W środowisku testowym weryfikuję każde używane rozszerzenie API.

## Kwantyzacja i sprzęt

Kwantyzacja zmniejsza precyzję reprezentacji wag. Dzięki temu model może zajmować mniej pamięci. Ceną może być pogorszenie jakości, a przy niewłaściwej kombinacji sprzętu i kerneli także spadek prędkości.

| Format    | Charakterystyka                                |
| --------- | ---------------------------------------------- |
| FP16/BF16 | zwykle 16 bitów na wagę                        |
| Q8_0      | wysoka precyzja przy mniejszej pamięci         |
| Q4_K_M    | popularny kompromis pamięć/jakość              |
| Q2_K      | agresywna kompresja, większe ryzyko degradacji |

W jednym z porównań Llama 3 8B zgodność wyboru najbardziej prawdopodobnego tokenu względem wersji referencyjnej wyniosła 97,7% dla Q8_0, 91,9% dla Q4_K_M i 71,1% dla Q2_K. Nie jest to procent poprawnych odpowiedzi. W innym eksperymencie Bielik 4.5B w Q2_K generował niespójne ciągi znaków, a Q8 na badanym CPU okazał się szybszy niż Q4. Nie przenoszę tego wyniku automatycznie na inne procesory i modele.

### Ile pamięci naprawdę potrzebuję?

W przybliżeniu:

`pamięć = wagi + KV cache + bufory runtime + pamięć systemu`

`wagi [GB] ≈ liczba parametrów [mld] × efektywne bity / 8`

Dla 8B i efektywnych 4,9 bitów daje to około 4,9 GB samych wag. KV cache przechowuje reprezentacje kluczy i wartości używane przez mechanizm attention. Rośnie wraz z kontekstem i liczbą równoległych sekwencji.

Dla przykładowego modelu z 32 warstwami, 8 głowicami KV, wymiarem głowicy 128 i 2 bajtami na element otrzymujemy 128 KiB na token. Przy 8192 tokenach to 1 GiB, a przy 131072 tokenach aż 16 GiB. Model mieszczący się na karcie 16 GB przy krótkim kontekście może więc przestać się mieścić przy długim.

```python
# Uproszczone oszacowanie dla modelu z klasycznym KV cache.
def estimate(params_b, bits, context, layers=32, kv_heads=8,
             head_dim=128, kv_bytes=2, sequences=1):
    weights = params_b * 1e9 * bits / 8
    kv = 2 * layers * kv_heads * head_dim * kv_bytes * context * sequences
    return weights / 2**30, kv / 2**30

for context in (8192, 131072):
    w, kv = estimate(8, 4.9, context)
    print(f"{context}: wagi={w:.2f} GiB, KV={kv:.2f} GiB")
assert estimate(8, 4.9, 8192)[1] == 1
assert estimate(8, 4.9, 131072)[1] == 16
```

To nie jest dokładny kalkulator dla każdej architektury. Nie uwzględnia kompresji KV, sliding window, alokatora i buforów. Rzeczywisty rozmiar sprawdzam w model card i pomiarze runtime. Rozróżniam GB od GiB.

### CPU, GPU i pamięć zunifikowana

CPU może wystarczyć do małych modeli i zadań wsadowych. GPU zapewnia dużą równoległość oraz wysoką przepustowość pamięci. Apple Silicon wykorzystuje pamięć zunifikowaną, współdzieloną przez CPU i GPU, co ułatwia uruchamianie dużych modeli, ale nie daje całej nominalnej pamięci wyłącznie do dyspozycji inferencji. MLX jest jednym z ekosystemów zoptymalizowanych pod ten sprzęt.

Podczas generowania tokenów dla pojedynczej sekwencji przepustowość pamięci często staje się ograniczeniem. Uproszczony sufit prędkości to przepustowość podzielona przez rozmiar aktywnych wag. Nie uwzględnia attention, narzutu runtime ani ograniczeń obliczeniowych.

### Dense kontra Mixture of Experts

W modelu gęstym większość wag odpowiednich warstw uczestniczy w obliczeniach każdego tokenu. MoE aktywuje wybrane bloki ekspertów. Liczba parametrów całkowitych nadal ma znaczenie dla pamięci, ale liczba aktywnych parametrów wpływa na koszt obliczeń.

Nie kupuję sprzętu tylko na podstawie oznaczenia 70B lub 120B. Sprawdzam typ architektury, format wag, realną przepustowość, obsługę runtime i testy konkretnego modelu. MoE może dać bardzo dobrą wydajność na urządzeniu o dużej pamięci zunifikowanej, ale nie każdy model MoE będzie szybki w każdej konfiguracji.

### Prefill, decode, TTFT i throughput

- Prefill: przetwarzanie promptu przed generowaniem.
- Decode: generowanie kolejnych tokenów odpowiedzi.
- TTFT: czas do pierwszego tokenu, obejmujący także kolejkę i inne narzuty.
- Throughput: łączna przepustowość systemu, szczególnie ważna przy wielu użytkownikach.

Pomiar 120 tok/s dla jednej osoby nie dowodzi, że 140 użytkowników uzyska taką samą wydajność. Batching zwiększa wykorzystanie GPU, lecz może zmienić opóźnienie pojedynczego żądania. Dla usługi produkcyjnej mierzę p50 i p95 TTFT, czas całej odpowiedzi, błędy oraz przepustowość przy docelowej współbieżności.

## Security – lokalna inferencja to również powierzchnia ataku

Lokalny serwer modeli nie musi być offline. Runtime może posiadać funkcje chmurowe, pobierać modele, wykonywać konektory lub korzystać z wyszukiwarki internetowej. Sprawdzam ruch wychodzący, a nie tylko nazwę aplikacji.

Najważniejsze klasy ryzyka to nieautoryzowany dostęp do API, wyciek logów i pamięci, podatności parserów plików, złośliwe artefakty modelu, prompt injection oraz niekontrolowana komunikacja z zewnętrznymi usługami.

Historycznym przykładem podatności runtime jest CVE-2024-37032 (Probllama), dotycząca Ollamy. W procesie aktualizacji sprawdzam aktualne advisories producenta i CERT, zamiast polegać na historycznym numerze wersji.

### Bezpieczna konfiguracja

Przykładowy override systemd na Linuksie:

```ini
[Service]
Environment="OLLAMA_HOST=127.0.0.1:11434"
Environment="OLLAMA_NO_CLOUD=1"
```

Po zmianie konfiguracji wykonuję restart usługi zgodnie z jej dokumentacją i sprawdzam nasłuch:

```bash
ss -ltnp | grep 11434
```

Na macOS analogicznie kontroluję nasłuch przez `lsof -nP -iTCP:11434 -sTCP:LISTEN`. Zmienna wyłączająca chmurę wymaga potwierdzenia dla zainstalowanej wersji; ostatecznym zabezpieczeniem pozostaje kontrola egress.

Dostęp sieciowy dla innych pracowników realizuję przez uwierzytelniony reverse proxy z TLS, ograniczeniem liczby żądań i autoryzacją. Operacje administracyjne, takie jak pobieranie, tworzenie i usuwanie modeli, nie powinny być dostępne dla zwykłych użytkowników. Z autoryzowanego hosta testowego sprawdzam, czy bezpośredni port runtime pozostaje niedostępny spoza przewidzianego segmentu.

### Supply chain modeli

Nie traktuję pliku modelu jako niewinnego dokumentu. Format wykorzystujący pickle może wykonywać kod podczas deserializacji. Safetensors ogranicza to konkretne ryzyko, a GGUF umożliwia wygodną dystrybucję skwantyzowanych wag, lecz żaden format nie gwarantuje bezpieczeństwa parsera, szablonu czatu ani zachowania modelu.

Pobieram artefakty z zaufanych repozytoriów, zapisuję rewizję i sumę kontrolną, sprawdzam licencję oraz szablon czatu. Testuję nowe modele w środowisku odizolowanym od produkcji i bez sekretów. Nie uruchamiam obcego kodu modelu tylko dlatego, że karta repozytorium tak sugeruje.

### Prywatność, retencja i jurysdykcja

Brak trenowania na danych klienta nie oznacza braku ich przechowywania. Logi nadużyć, historia rozmów, cache, backupy oraz telemetryka to osobne zagadnienia. ZDR (Zero Data Retention) wymaga sprawdzenia zakresu funkcji, endpointów, umowy i wyjątków.

Region UE nie rozwiązuje samodzielnie problemu jurysdykcji dostawcy ani transferu danych. W ocenie uwzględniam umowę powierzenia, podprocesorów, podstawy transferów, retencję, dostęp personelu i możliwość usunięcia danych. Konkretne warunki prawne i produktowe wymagają aktualnej weryfikacji.

W środowisku lokalnym nadal obowiązują zasady minimalizacji, ochrony dostępu, retencji, obsługi praw osób i bezpieczeństwa kopii. Model nie powinien otrzymać wszystkich firmowych dokumentów tylko dlatego, że fizycznie pozostają w tej samej sieci.

## Validation – jakość i język polski

Testuję zadania, które rzeczywiście będą wykonywane. Przykładowe kategorie: ekstrakcja faktur, klasyfikacja wiadomości, odpowiedź na reklamację, korekta językowa i streszczenie notatki.

Przy ekstrakcji rozróżniam poprawność formatu od poprawności wartości. JSON może być prawidłowy składniowo, a jednocześnie zawierać zmyślony termin płatności. Przy streszczaniu sprawdzam, czy model nie zgubił dat oraz czy nie zmienił otwartej kwestii w zatwierdzoną decyzję.

Polszczyznę oceniam osobno pod względem fleksji, składni, terminologii branżowej, interpunkcji i wierności źródłu. PLCC bada wiedzę językowo-kulturową; PIRB bada retrieval. OneRuler dotyczy wyszukiwania informacji w długim kontekście, więc wysoki wynik języka polskiego nie dowodzi, że polski jest najlepszym językiem do promptowania.

Do prostych zadań wykorzystuję również narzędzia deterministyczne. Korektor LanguageTool może pomóc wykrywać błędy, walidator JSON Schema sprawdza strukturę, a Python lub ERP wykonuje obliczenia. Nie każda operacja wymaga generowania tekstu przez LLM.

## FinOps – tokeny i rzeczywisty koszt AI

Token nie jest słowem. Ten sam tekst może mieć różną liczbę tokenów zależnie od tokenizera. W jednym pomiarze tekst polski zużywał około 1,5 raza więcej tokenów niż odpowiednik angielski w badanych modelach, natomiast tokenizer Bielika wykazywał odwrotną proporcję. Nie traktuję żadnego mnożnika jako stałej dla wszystkich dokumentów.

Koszt API liczę osobno dla wejścia, wyjścia, cache, narzędzi i rozumowania. Ukryte tokeny rozumowania mogą być rozliczane jako wyjście, zależnie od dostawcy. Uwzględniam ponowienia, błędy i koszty integracji.

Przykładowy kalkulator ze stawkami demonstracyjnymi, nie aktualnym cennikiem:

```python
def api_cost(requests, input_tokens, output_tokens, input_price,
             output_price, reasoning_tokens=0, fx=4.0):
    usd = requests * (input_tokens * input_price +
          (output_tokens + reasoning_tokens) * output_price) / 1_000_000
    return usd, usd * fx

base = api_cost(300_000, 1000, 500, 2, 10)
reasoning = api_cost(300_000, 1000, 500, 2, 10, 5000)
assert base[0] == 2100
assert reasoning[0] == 17100
print(base, reasoning)
```

W tym przykładzie dodatkowe 5000 tokenów rozumowania na żądanie podnosi miesięczny koszt z 2100 do 17100 USD. To około 8,14 raza więcej. Nie oznacza to, że każdy tryb rozumowania generuje taką liczbę tokenów.

### Caching, batch i routing

Prompt caching pozwala wykorzystać powtarzalny prefiks instrukcji lub dokumentów. Sprawdzam minimalną długość, czas życia cache, koszt zapisu i odczytu. Cache nie powinien powodować mieszania danych różnych klientów ani utrwalania nieaktualnych instrukcji.

Batch API może ograniczyć koszty zadań, które nie wymagają natychmiastowej odpowiedzi. Routing pozwala skierować klasyfikację do małego modelu, a trudniejszą analizę do większego. Kaskada uruchamia kolejny model, gdy poprzedni nie przechodzi walidacji. Każdy fallback musi respektować klasyfikację danych.

Bramka API, np. LiteLLM, może centralizować klucze, budżety, metryki i wybór dostawcy. Sama bramka jest jednak krytycznym komponentem wymagającym aktualizacji i kontroli dostępu. Agregator zewnętrzny dodatkowo zmienia listę podmiotów przetwarzających dane.

### LLMjacking i kontrola wydatków

Przejęty klucz API pozwala osobie nieuprawnionej generować koszty na rachunek organizacji. Klucze umieszczam w sejfie sekretów, rozdzielam według usług i środowisk, rotuję oraz monitoruję nietypowy wolumen i regiony użycia.

Alert budżetowy informuje o przekroczeniu progu. Twardy limit ma zatrzymać kolejne wywołania. Nie zakładam, że ustawienie budżetu oznacza automatycznie blokadę. Testuję zachowanie bramki po przekroczeniu limitu, niedostępności bazy rozliczeń i błędzie dostawcy.

## TCO – koszt całego rozwiązania, nie samego modelu

`TCO = zakup + wdrożenie + licencje + inferencja + energia + utrzymanie + serwis + wymiany`

W jednym z modelowych scenariuszy odczytu 1600 faktur miesięcznie oszacowano koszt 36 miesięcy na około 18 tys. zł dla API wsadowego w UE, 50 tys. zł dla własnego PC z GPU 16 GB i 167 tys. zł dla drogiej oferty integratora. To historyczny scenariusz kalkulacyjny z 23 listopada 2026 r., nie oferta rynkowa. Różnice wynikają przede wszystkim z pracy ludzi, zakupu i serwisu.

Praktyczne rozszerzenie: własna kalkulacja trzech wariantów na założeniach demonstracyjnych (kwoty netto w PLN).

```python
def tco(initial, monthly, months=36):
    return initial + monthly * months

variants = {
    "SaaS": (2000, 900),
    "API": (8000, 100 + 4 * 150),
    "Local": (12000, 70 + 6 * 150 + 200),
}
for name, (initial, monthly) in variants.items():
    print(name, tco(initial, monthly))
```

Przed decyzją sprawdzam scenariusze wzrostu wolumenu, podwyżki ceny tokenów, wymiany sprzętu i wzrostu nakładu pracy administratora. Porównuję koszt jednego poprawnie wykonanego zadania, a nie samego żądania. SaaS bez odpowiedniej automatyzacji nie jest pełnym zamiennikiem API dla procesu wsadowego.

## Vendor lock-in i strategia wyjścia

Model może zostać wycofany, endpoint zmieniony, a stawka podniesiona. Lokalnie również istnieją zależności: CUDA, określony runtime, format konfiguracji, dostępność sprzętu oraz wiedza jednej osoby.

Projektuję warstwę adapterów, przechowuję prompty i konfiguracje w repozytorium, utrzymuję niezależny zestaw testów i plan eksportu danych. Wspólny format API oraz MCP mogą ułatwiać integracje, ale nie eliminują różnic funkcjonalnych między dostawcami.

W umowie weryfikuję zasady wycofania modelu, powiadamiania o zmianach, retencję, podwyżki, eksport, usuwanie danych i pomoc migracyjną. Plan awaryjny obejmuje również ręczny sposób wykonania procesu, jeśli żaden dozwolony model nie jest dostępny.

## Mini-lab – wybór architektury dla procesu dokumentowego

Poniższe ćwiczenie jest samodzielnym rozszerzeniem praktycznym. Wybieram fikcyjny proces ekstrakcji faktur. Nie potrzebuję rzeczywistych danych klientów.

1. Przygotowuję 20 syntetycznych dokumentów z różnymi formatami dat, walutami, wartościami i brakującymi polami.
2. Definiuję oczekiwany JSON i wartości referencyjne.
3. Uruchamiam lokalnie mały model instruct, zapisuję model, kwantyzację i kontekst.
4. Porównuję z większym modelem w zatwierdzonym środowisku testowym na tych samych danych.
5. Mierzę dokładność pól, poprawność formatu, TTFT, czas całkowity i zużycie pamięci.
6. Weryfikuję brakujące dane, sprzeczne kwoty i dokument zawierający instrukcję skierowaną do modelu.
7. Opracowuję macierz i TCO na 36 miesięcy.

Przykładowy format wyniku:

```json
{
  "invoice_number": "TEST-001",
  "currency": "PLN",
  "gross_total": "1230.00",
  "due_date": null
}
```

Brak terminu płatności oznaczam jako null, zamiast pozwalać modelowi go zgadywać. Wynik trafia do walidatora i pracownika, nie bezpośrednio do księgowania.

### Macierz decyzji

Oceny od 1 do 5, wagi sumują się do 100%. Przykładowa macierz dla procesu poufnego, przy założeniu że wszystkie oceniane warianty przeszły wcześniej bramkę bezpieczeństwa:

| Kryterium               | Waga | SaaS |  API | Local | Hybrid |
| ----------------------- | ---: | ---: | ---: | ----: | -----: |
| Ochrona danych          |  25% |    2 |    4 |     5 |      5 |
| Jakość                  |  20% |    3 |    5 |     3 |      5 |
| TCO                     |  15% |    2 |    5 |     3 |      4 |
| Integracja              |  10% |    1 |    5 |     4 |      5 |
| Utrzymanie              |  10% |    5 |    4 |     2 |      3 |
| Przenośność             |  10% |    2 |    3 |     5 |      4 |
| Dostępność i opóźnienie |   5% |    4 |    4 |     4 |      5 |
| Czas wdrożenia          |   5% |    5 |    4 |     2 |      3 |
| Wynik przeliczony       | 100% | 2,65 | 4,35 |  3,70 |   4,45 |

Wynik ważony nie rozstrzyga kwestii niedozwolonego transferu danych. Dla danych zastrzeżonych odrzucam warianty naruszające politykę niezależnie od punktacji. Hybryda wygrywa w tym konkretnym przykładzie, ale nie jest automatycznym wyborem dla każdej organizacji.

## Fix – jak oceniam ofertę serwera AI

| Deklaracja integratora                       | Co weryfikuję                             |
| -------------------------------------------- | ----------------------------------------- |
| Po zakupie AI jest darmowe                   | energia, serwis, aktualizacje, pracownicy |
| Model ma 47B, więc działa jak najlepszy czat | test na własnych danych i licencja        |
| 120 tok/s dla wszystkich                     | współbieżność i model użyty do benchmarku |
| Kwantyzacja Q2 oszczędza pamięć              | jakość na zadaniach i stabilność          |
| Pełna prywatność                             | egress, logi, kopie, uprawnienia          |
| Dostęp bez haseł ułatwia pracę               | segmentacja i uwierzytelnienie            |

Przed odbiorem wdrożenia wymagam powtarzalnego benchmarku, dokumentacji operacyjnej, testu odtworzenia oraz możliwości wyłączenia usługi. Nie płacę za liczbę parametrów na papierze, tylko za zdolność bezpiecznego wykonania konkretnego procesu.

## Lessons learned

Największy model nie zawsze daje najlepszy stosunek jakości do kosztu. Lokalność nie oznacza automatycznej prywatności. Otwarta waga nie oznacza dowolnej licencji. Wysoka przepustowość jednej sesji nie dowodzi zdolności obsługi całej organizacji. Najtańsza inferencja może stać się najdroższą architekturą, gdy doliczę pracę ludzi i poprawianie błędów.

## Mini-checklist – przed wdrożeniem

- [ ] Zdefiniowałem proces i jego właściciela.
- [ ] Ustaliłem klasę danych i dopuszczalne kanały.
- [ ] Rozdzieliłem model, produkt, API i interfejs.
- [ ] Sprawdziłem licencję konkretnej wersji modelu.
- [ ] Zweryfikowałem pochodzenie artefaktów i rewizję.
- [ ] Przetestowałem co najmniej 20 reprezentatywnych przypadków.
- [ ] Sprawdziłem poprawność faktów i polszczyzny.
- [ ] Waliduję format i wartości niezależnie od modelu.
- [ ] Sprawdziłem pamięć wag, KV cache i narzut.
- [ ] Zmierzyłem prefill, decode oraz TTFT.
- [ ] Przetestowałem współbieżność.
- [ ] Ograniczyłem nasłuch i dostęp do API.
- [ ] Włączyłem uwierzytelnianie i segmentację.
- [ ] Zweryfikowałem ruch wychodzący i funkcje chmurowe.
- [ ] Ustaliłem retencję logów i ochronę kopii.
- [ ] Zweryfikowałem warunki dostawcy i podprocesorów.
- [ ] Przechowuję klucze poza kodem.
- [ ] Przetestowałem twarde limity kosztów.
- [ ] Zmierzyłem tokeny na własnych tekstach.
- [ ] Policzyłem TCO na 36 miesięcy.
- [ ] Uwzględniłem koszty awarii i utrzymania.
- [ ] Fallback nie narusza klasyfikacji danych.
- [ ] Posiadam niezależne testy regresji.
- [ ] Mam plan migracji i ręczny tryb awaryjny.
- [ ] Wiem, kto aktualizuje rozwiązanie i kiedy je wyłączyć.

## Materiały do dalszej nauki

- Dokumentacja Ollama: https://docs.ollama.com/
- LM Studio: https://lmstudio.ai/docs
- llama.cpp: https://github.com/ggml-org/llama.cpp
- vLLM: https://docs.vllm.ai/
- Open WebUI: https://docs.openwebui.com/
- LiteLLM: https://docs.litellm.ai/
- Hugging Face: https://huggingface.co/docs
- Open Source AI Definition: https://opensource.org/ai
- Small Language Models are the Future of Agentic AI: https://arxiv.org/abs/2506.02153
- OneRuler: https://arxiv.org/abs/2503.01996

Wyniki przytoczonych eksperymentów są historycznymi pomiarami na określonych konfiguracjach z listopada 2026 r. Przykłady obliczeń i mini-lab mają charakter edukacyjny. Aktualne cenniki, licencje, identyfikatory modeli i warunki prawne należy potwierdzić przed wdrożeniem.

> Dobry system AI nie jest tym, który uruchamia największy model. Jest tym, który wykonuje właściwe zadanie, na właściwych danych, w przewidywalnym koszcie i pod kontrolą człowieka.

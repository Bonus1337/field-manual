---
id: ai-2026-law-ethics-governance
title: "AI bez lukru - prawo, odpowiedzialność i bezpieczeństwo wdrażania AI"
team: red-blue
domain: artificial-intelligence
section: ai-governance
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "ai-act",
    "ai-literacy",
    "governance",
    "gdpr",
    "shadow-ai",
    "human-oversight",
    "bias",
    "deepfake",
    "raci",
    "adkar",
    "risk-management",
    "compliance",
  ]
difficulty: medium
shortDescription: "Praktyczny model myślenia o odpowiedzialnym wykorzystaniu AI: od klasyfikacji ryzyka i przejrzystości, przez ochronę danych, kontrolę decyzji i stronniczość, aż po politykę AI, odpowiedzialność za wdrożenie i zarządzanie zmianą."
updatedAt: "2026-10-22"
---

# AI bez lukru - prawo, odpowiedzialność i bezpieczeństwo wdrażania AI

## Po co robię tę notatkę

Bo przez długi czas pytanie o AI brzmiało:

> Co jeszcze można tym zautomatyzować?

Dzisiaj równie ważne jest inne:

> Kto poniesie konsekwencje, kiedy ten system zrobi coś źle?

Jeżeli używam modelu do poprawienia e-maila, ryzyko może być niewielkie.

Jeżeli tym samym modelem oceniam kandydatów, przygotowuję decyzję kredytową, odpowiadam klientom albo pozwalam agentowi zmieniać dane w systemie produkcyjnym, sytuacja wygląda zupełnie inaczej.

Model może być ten sam.

Zmieniają się **zastosowanie, dane, uprawnienia i koszt błędu**.

Chcę rozumieć:

- kiedy AI jest tylko narzędziem wspierającym pracownika,
- kiedy jego zastosowanie staje się regulacyjnie ryzykowne,
- co rzeczywiście trzeba oznaczać jako wygenerowane przez AI,
- dlaczego firmowa licencja nie rozwiązuje automatycznie problemu poufności,
- jak zaprojektować nadzór człowieka, który jest czymś więcej niż przyciskiem „Zatwierdź”,
- skąd bierze się dyskryminacja modeli,
- jak ograniczać Shadow AI bez udawania, że problem nie istnieje,
- oraz jak wdrażać rozwiązania AI, za które ktoś realnie odpowiada.

**Najważniejszy model: ryzyko AI nie mieszka wyłącznie w modelu. Mieszka w całym procesie, w którym ten model działa.**

---

# AI Act - prawo patrzy na zastosowanie

Najłatwiej popełnić błąd, próbując przypisać jeden poziom ryzyka do nazwy modelu.

> ChatGPT jest bezpieczny. Ten drugi model jest ryzykowny.

Nie.

Z punktu widzenia AI Act istotne jest przede wszystkim **przeznaczenie systemu i kontekst jego użycia**.

```text
TEN SAM MODEL
     |
     +--> szkic e-maila                  --> zazwyczaj niskie ryzyko
     |
     +--> chatbot obsługujący klientów   --> obowiązki przejrzystości
     |
     +--> selekcja kandydatów            --> możliwe wysokie ryzyko
     |
     +--> zakazane praktyki oceny ludzi  --> niedopuszczalne zastosowanie
```

Nie da się więc ocenić zgodności AI na podstawie informacji: „firma korzysta z Gemini” albo „używamy lokalnego LLM”.

Trzeba poznać proces.

## Cztery praktyczne poziomy

### Niedopuszczalne zastosowania

To obszar zakazanych praktyk, określonych w art. 5 AI Act.

Należą do nich między innymi określone formy manipulacji wykorzystującej podatności ludzi, scoring społeczny, pewne zastosowania rozpoznawania emocji w pracy i edukacji oraz określone zastosowania identyfikacji i kategoryzacji biometrycznej.

Ważne: **nie każda analiza sentymentu tekstu jest rozpoznawaniem emocji w rozumieniu AI Act**. Liczą się definicje, technologia, kontekst i ewentualne wyjątki.

### Wysokie ryzyko

Typowe obszary to:

- filtrowanie CV i ocena kandydatów,
- ocena pracowników, decyzje o awansach i przydziale zadań,
- określone oceny zdolności kredytowej,
- niektóre systemy związane z edukacją, usługami podstawowymi i infrastrukturą krytyczną.

Nie oznacza to automatycznego zakazu.

Oznacza, że system może wymagać znacznie silniejszych mechanizmów kontroli, dokumentowania i nadzoru.

### Ryzyko związane z przejrzystością

Przykłady: chatbot kontaktujący się z klientem, syntetyczny głos, deepfake i określone publikacje tworzone przez AI.

Odbiorca powinien dostać zrozumiałą informację o charakterze interakcji lub treści w sytuacjach wskazanych w art. 50.

### Minimalne ryzyko

Szkice notatek, tłumaczenia, poprawianie stylu, streszczenia czy inne rutynowe zadania biurowe.

Ale minimalne ryzyko w jednej klasyfikacji **nie oznacza braku obowiązków wynikających z RODO, tajemnicy przedsiębiorstwa albo polityki bezpieczeństwa**.

---

# Role: kto tworzy, kto wdraża, kto korzysta

AI Act rozróżnia role uczestników ekosystemu.

**Dostawca** rozwija system AI albo wprowadza go do obrotu lub oddaje do użytku pod własną nazwą lub znakiem towarowym.

**Podmiot stosujący** używa systemu pod swoją kontrolą w ramach działalności zawodowej lub organizacyjnej.

Istnieją również importerzy, dystrybutorzy i osoby, na które system oddziałuje.

Przykład:

```text
DOSTAWCA MODELU / USŁUGI
           |
           v
FIRMA WDRAŻAJĄCA ASYSTENTA
           |
           v
PRACOWNIK / KLIENT / KANDYDAT
```

Warto rozdzielić **dostawcę modelu** od **dostawcy całego systemu**. Firma, która buduje własną usługę na cudzym API, może pełnić rolę dostawcy systemu AI.

Ale nie każda konfiguracja modelu lub samo wklejenie danych do czatu automatycznie zmienia podmiot stosujący w dostawcę. W przypadku istotnej modyfikacji, własnej marki czy zmiany przeznaczenia trzeba ocenić konkretne warunki prawne, zwłaszcza art. 25.

Pytania, od których chcę zaczynać:

1. Co jest produktem: model, aplikacja czy kompletny proces?
2. Kto udostępnia system i pod czyją marką?
3. Kto decyduje o zastosowaniu i ma nad nim kontrolę?
4. Czy ktoś zmienił przeznaczenie systemu?
5. Kogo dotyczą wyniki i decyzje?

**Ta sama organizacja może być podmiotem stosującym w jednym procesie, a dostawcą w innym.**

---

# AI Literacy - szkolenie musi pasować do roli

Kompetencje AI to nie umiejętność napisania efektownego prompta.

To zdolność rozpoznania, kiedy narzędzie jest użyteczne, kiedy może się pomylić, jakie dane może dostać i kiedy trzeba eskalować problem.

Artykuł 4 AI Act wprowadza wymóg podejmowania środków wspierających kompetencje AI osób korzystających z systemów w organizacji.

Nie wyobrażam sobie realizowania tego jednym kursem dla wszystkich.

Księgowość, HR, marketing, developerzy i SOC mają inne zagrożenia.

| Rola                  | Co musi rozumieć                                            | Sensowny dowód                         |
| --------------------- | ----------------------------------------------------------- | -------------------------------------- |
| Każdy pracownik       | granice modelu, klasy danych, zgłaszanie błędów             | krótki test scenariuszowy              |
| Użytkownik w procesie | sprawdzanie wyników, halucynacje, zależność od źródeł       | zadanie na rzeczywistym przypadku      |
| HR                    | stronniczość, profilowanie, ocena kandydatów                | analiza przypadku                      |
| Marketing             | deepfake, oznaczanie treści, wizerunek                      | poprawna decyzja publikacyjna          |
| IT / security         | integracje, logi, retencja, uprawnienia, dostawcy           | przegląd narzędzia i jego konfiguracji |
| Właściciel procesu    | nadzór, wyjątki, eskalacja, wskaźniki                       | próbna eskalacja                       |
| Zarząd                | odpowiedzialność, apetyt na ryzyko, polityka i finansowanie | zatwierdzona decyzja                   |

Samo wysłanie zaproszenia na webinar nie udowadnia, że organizacja świadomie zarządza kompetencjami.

Warto mieć datę, zakres, wersję materiału, grupę docelową i dowód wykonania ćwiczenia.

**AI awareness jest początkiem. Kompetencja oznacza umiejętność zastosowania wiedzy w swoim procesie.**

---

# Art. 50 - maszyna wykrywa, człowiek rozumie

Najprostszy błąd:

> Wszystko, co dotknęło AI, trzeba oznaczyć.

To zbyt duże uproszczenie.

Trzeba odróżnić **oznaczanie techniczne** od **informowania człowieka**.

```text
GENERATOR AI
    |
    +--> techniczny znacznik pochodzenia
    |    (np. metadane / watermark)
    |
    v
PODMIOT PUBLIKUJĄCY
    |
    +--> ocena kontekstu i obowiązku ujawnienia
    |
    v
ODBIORCA
         rozumie, czym jest oglądana treść
```

C2PA / Content Credentials pomagają dokumentować pochodzenie i historię zmian pliku. Istnieją też inne mechanizmy, jak niewidoczne znaki wodne.

Nie można jednak zakładać, że:

- każde narzędzie zapisze metadane,
- platforma społecznościowa je zachowa,
- sam znacznik techniczny zawsze zastąpi widoczne ujawnienie,
- detektor tekstu AI jest dowodem autorstwa.

## Chatbot i voicebot

Jeżeli system rozmawia bezpośrednio z człowiekiem i zachodzą przesłanki art. 50, informacja powinna być zrozumiała odpowiednio wcześnie.

Przykład:

> Rozmawiasz z asystentem AI. W razie potrzeby możesz skontaktować się z konsultantem.

Nie chowam tej informacji w regulaminie na trzydziestej stronie.

## Deepfake - liczy się pozór autentyczności

Przy ocenie deepfake'a sprawdzam:

1. Czy obraz, dźwięk lub wideo powstały lub zostały zmodyfikowane przez AI?
2. Czy przypominają istniejące osoby, przedmioty, miejsca, podmioty lub zdarzenia?
3. Czy mogą sprawiać fałszywe wrażenie autentyczności?

Przykłady:

- Człowiek jako rycerz walczący ze smokiem: odbiorca zwykle rozumie fikcję.
- Realistyczne zdjęcie tej samej osoby w zrujnowanym biurze: może wyglądać jak prawdziwa dokumentacja zdarzenia.
- Syntetyczna twarz prezesa rekomendującego produkt: może sugerować autentyczne poparcie.

Oznaczenie nie rozwiązuje wszystkiego.

**Etykieta AI nie legalizuje wykorzystania cudzego wizerunku ani reklamy wprowadzającej w błąd.**

## Tekst to osobny przypadek

Nie każdy e-mail, opis produktu czy poprawiony przez AI post wymaga etykiety na gruncie art. 50.

Ważne są warunki dotyczące treści publikowanej w celu informowania społeczeństwa o sprawach interesu publicznego i wyjątek związany z ludzką kontrolą lub odpowiedzialnością redakcyjną.

Nie sprowadzałbym tego do mechanicznego testu słów kluczowych.

Pytam:

- czy AI wygenerowało lub zmanipulowało tekst,
- jaki jest cel publikacji,
- czy chodzi o sprawę interesu publicznego,
- kto wykonał kontrolę redakcyjną,
- kto bierze odpowiedzialność za wynik.

**Decyzję o oznaczeniu trzeba umieć uzasadnić, a nie tylko kliknąć „AI modified”.**

---

# Karta decyzji publikacyjnej - mała rzecz, duża wartość

Chcę mieć prosty ślad:

```yaml
material_id: PUB-2026-014
rodzaj: video
narzedzie: generator-ai
zakres_uzycia: syntetyczny_glos_lektora
czy_deepfake: do_oceny
czy_interes_publiczny: false
czy_wymaga_oznaczenia: do_oceny
zgody_i_licencje: zweryfikowane
kontrola_redakcyjna: wlasciciel_publikacji
dowod: screenshot_po_publikacji
```

To nie jest magiczny formularz zgodności.

To sposób, żeby po trzech miesiącach nie zastanawiać się:

> Kto to opublikował i dlaczego uznał, że etykieta nie była potrzebna?

Jeżeli treść przygotowuje agencja albo freelancer, umowa powinna rozstrzygać, kto ujawnia użyte systemy, kto pozyskuje zgody, kto nanosi oznaczenie i kto sprawdza finalny efekt po publikacji.

---

# RODO i poufność - nie pytaj tylko, co model pamięta

Wklejenie danych do AI nie jest neutralnym technicznie kopiuj-wklej.

To przekazanie treści do konkretnego systemu, który może mieć własną infrastrukturę, retencję, logi, integracje i podwykonawców.

```text
PRACOWNIK
   |
   +--> prompt
   +--> załącznik
   +--> historia rozmowy
   |
   v
USŁUGA AI
   |
   +--> model
   +--> logi / retencja
   +--> integracje / subprocessors
   +--> lokalizacja przetwarzania
   |
   v
WYNIK / EKSPORT / DALSZA PUBLIKACJA
```

Cztery pytania:

1. **Co wklejam?** Dane osobowe, tajemnicę przedsiębiorstwa, kod, dane klientów?
2. **Komu przekazuję?** Jakiej usłudze, na jakim planie i z jakimi warunkami?
3. **Co się z tym dzieje?** Retencja, dostęp administratorów, trening, logi, eksport?
4. **Czy wolno mi to zrobić?** Podstawa przetwarzania, umowy, zasady firmy, obowiązki sektorowe?

## Konto prywatne, biznesowe i API

To nie są trzy różne poziomy magii. To trzy konfiguracje relacji z dostawcą.

| Obszar                           | Konto prywatne                  | Plan firmowy / API            |
| -------------------------------- | ------------------------------- | ----------------------------- |
| Kontrola organizacji             | często bardzo mała              | możliwa zależnie od produktu  |
| Wykorzystanie danych do treningu | zależy od ustawień i regulaminu | zwykle odrębne warunki        |
| Retencja                         | zależna od usługi               | może mieć opcje konfiguracji  |
| SSO / logi / audyt               | często ograniczone              | często dostępne               |
| Powierzenie danych               | nie należy go zakładać          | wymaga sprawdzenia dokumentów |

Nie wolno więc zakładać, że **„enterprise = żadne dane nigdzie nie są zapisywane”**.

Przed wdrożeniem czytam warunki konkretnego planu.

## RODO - pytania, które nie znikają

- Jaka jest podstawa prawna przetwarzania?
- Czy wszystkie dane są potrzebne?
- Czy możliwa jest pseudonimizacja lub anonimizacja?
- Kto jest administratorem, a kto procesorem?
- Czy obowiązuje umowa powierzenia?
- Gdzie są transferowane dane i na jakiej podstawie?
- Jaki jest okres retencji?
- Czy trzeba wykonać DPIA?
- Czy osoba ma być poinformowana o wykorzystaniu AI?
- Czy nie wchodzimy w obszar zautomatyzowanego podejmowania decyzji z art. 22 RODO?

I ważna rzecz: model wytrenowany na danych osobowych nie staje się automatycznie anonimowy tylko dlatego, że nie pokazuje tych danych wprost.

## Tajemnica przedsiębiorstwa i prawa do wyniku

To dwa osobne problemy:

> Czy wolno mi wkleić dane wejściowe?

oraz:

> Czy wolno mi użyć, opublikować i sprzedać wynik?

Prawa autorskie, licencje danych źródłowych, podobieństwo do cudzych utworów i możliwość uzyskania ochrony prawnej dla wyników generatywnych wymagają osobnej analizy.

**Zgoda na użycie narzędzia nie oznacza zgody na przekazanie mu dowolnych danych.**

---

# Human oversight - podpis człowieka nie naprawia decyzji

„Człowiek zatwierdził” brzmi dobrze w procedurze.

Tylko co to właściwie znaczy?

Jeżeli człowiek nie ma czasu, kompetencji, danych albo prawa do odmowy, to jego udział może być wyłącznie dekoracją.

## Human in the Loop

```text
AI przygotowuje wynik
         |
         v
CZŁOWIEK SPRAWDZA
     /       \
  AKCEPTUJ  ODRZUĆ / POPRAW
     |
     v
  WYKONANIE
```

Dobre do decyzji, których koszt błędu jest wysoki, szczególnie gdy wykonanie akcji może być trudne do cofnięcia.

## Human on the Loop

```text
AGENT --> działania --> logi i metryki
                            |
                            v
                         CZŁOWIEK
                            |
                            v
                      STOP / ESKALACJA
```

Dobre tam, gdzie operacji jest wiele, ale organizacja ma skuteczny monitoring i możliwość zatrzymania systemu.

## Human out of the Loop

Pełna autonomia.

Nie traktuję jej jako celu samego w sobie.

Pytam przede wszystkim:

> Czy potrafię wykryć nieprawidłową decyzję odpowiednio wcześnie i ograniczyć jej skutki?

## Trzy pułapki

**Automation bias** - model wielokrotnie działa poprawnie, więc człowiek przestaje go kwestionować.

**Approval fatigue** - dziesiątki próśb o zgodę powodują bezrefleksyjne klikanie „Allow”.

**Pozorna możliwość zatrzymania** - w dokumentacji istnieje kill switch, ale nikt nie wie, jak go użyć lub nie ma uprawnień.

Nadzór działa tylko wtedy, gdy człowiek może realnie:

- poznać ograniczenia modelu,
- zobaczyć niepewność i istotne dane źródłowe,
- odrzucić wynik,
- skorygować decyzję,
- eskalować problem,
- zatrzymać system.

**Human oversight nie jest etykietą organizacyjną. To zdolność do skutecznej interwencji.**

---

# Odpowiedzialność i eskalacja - każdy etap musi mieć właściciela

Gdy chatbot wymyśli zasadę zwrotów, to klient nie musi wiedzieć, jaki model wygenerował odpowiedź.

Patrzy na firmę, która mu to przekazała.

Gdy ranking AI staje się de facto podstawą decyzji, formalny udział człowieka nie musi rozwiązać problemu zautomatyzowanego decydowania.

Dlatego buduję ścieżkę eskalacji:

```text
UŻYTKOWNIK
   |
   v
WŁAŚCICIEL PROCESU
   |
   v
IT / SECURITY / IOD / COMPLIANCE
   |
   v
OSOBA UPRAWNIONA DO WSTRZYMANIA WDROŻENIA
```

Dla każdego poziomu powinny istnieć:

- osoba albo funkcja odpowiedzialna,
- kanał kontaktu,
- czas reakcji,
- zakres decyzji,
- prawo do wstrzymania procesu.

Przykładowa karta:

```yaml
use_case: UC-2026-014
proces: szkice_odpowiedzi_na_reklamacje
nadzor:
  tryb: human_in_the_loop
  wlasciciel: kierownik_obslugi
  zatwierdzenie: przed_wyslaniem_do_klienta
  eskalacja: security_oraz_compliance
  stop_conditions:
    - ujawnienie_danych_innego_klienta
    - niepotwierdzona_obietnica_finansowa
    - brak_wymaganych_zrodel
logowanie:
  - identyfikator_sprawy
  - wersja_systemu
  - zaakceptowany_wynik
  - osoba_zatwierdzajaca
```

Nie muszę przechowywać każdego prompta w nieskończoność. Muszę dobrać zakres logowania do ryzyka, retencji i wymogów prywatności.

---

# AI Bias - dyskryminacja nie musi być wpisana do prompta

Model nie musi mieć jawnej instrukcji:

> Dyskryminuj określoną grupę.

Wystarczy, że uczy się z historycznych decyzji, które same były stronnicze.

Albo że system działa dobrze dla większości użytkowników, lecz źle dla grupy, której prawie nie było w danych testowych.

## Skąd bierze się bias

```text
DANE HISTORYCZNE
       |
       v
DOBÓR PRÓBY I ETYKIETY
       |
       v
MODEL / METRYKA OPTYMALIZACJI
       |
       v
PROGI I REGUŁY BIZNESOWE
       |
       v
INTERFEJS / DECYZJA CZŁOWIEKA
```

Przykłady:

- system rekrutacyjny odtwarza historyczne preferencje pracodawcy,
- model ocenia podobne CV inaczej po zmianie imienia,
- system gorzej rozpoznaje mowę określonej grupy użytkowników,
- chatbot jest niedostępny dla osoby korzystającej z czytnika ekranu,
- firma zastępuje tradycyjny kanał kontaktu rozwiązaniem, z którego część klientów nie może korzystać.

Nie wystarczy zmierzyć jednej średniej skuteczności.

## Jak testować

1. Zdefiniować, które grupy i sytuacje mogą być poszkodowane.
2. Zbudować porównywalne przypadki testowe.
3. Zmieniać jeden istotny parametr naraz tam, gdzie to możliwe.
4. Porównać wyniki oraz błędy dla poszczególnych grup.
5. Sprawdzić, czy system pozwala zakwestionować lub poprawić decyzję.
6. Powtórzyć test po zmianie modelu, promptu, danych lub progu.

Przy niektórych testach trzeba przetwarzać informacje o grupach wrażliwych. Tego nie robi się bez podstawy prawnej i środków ochrony.

**Fairness nie oznacza, że model będzie się mylił równie często wobec wszystkich. Oznacza świadome wykrywanie i ograniczanie niesprawiedliwych skutków.**

---

# Dostępność - bezpieczeństwo także dla użytkownika, który nie pasuje do „średniej”

Łatwo stworzyć świetnego chatbota dla osoby, która:

- sprawnie pisze po polsku,
- ma nowy telefon,
- dobrze rozumie komunikaty,
- potrafi opisać problem jednym promptem.

Ale co z klientem bez smartfona? Z osobą z niepełnosprawnością? Z kimś, kto pisze z błędami albo potrzebuje kontaktu z człowiekiem?

W testach sprawdzam nie tylko poprawność odpowiedzi, ale też to, czy użytkownik **w ogóle może wejść do procesu i go zakończyć**.

Praktyczne pytania:

- Czy system działa z klawiaturą i czytnikiem ekranu?
- Czy komunikaty AI są czytelne?
- Czy istnieje alternatywny kanał?
- Czy użytkownik rozumie, jak poprawić błędną decyzję?
- Czy model radzi sobie z mniej typowym językiem i sposobem komunikacji?

**System, który działa dla 90% użytkowników, może nadal wykluczać dokładnie tych, którzy najbardziej potrzebują pomocy.**

---

# Shadow AI - gdy oficjalnie nie ma narzędzia, ale praca musi być zrobiona

Shadow AI to używanie narzędzi AI bez wiedzy lub zgody organizacji.

Najczęściej nie zaczyna się od złej intencji.

Zaczyna się od sytuacji:

> Potrzebuję podsumowania tych dokumentów na jutro, a firma nie dała mi żadnego narzędzia.

Pracownik otwiera prywatny czat.

Wkleja dane.

Dostaje wynik.

Zadanie zostało wykonane.

A organizacja może nie wiedzieć, gdzie trafiły informacje.

```text
BRAK OFICJALNEGO NARZĘDZIA
             |
             v
PRYWATNE KONTO / NIEZNANA WTYCZKA
             |
             v
DANE FIRMOWE POZA KONTROLOWANYM PROCESEM
             |
             v
BRAK WIDOCZNOŚCI, RETENCJI I AUDYTU
```

## Dlaczego samo blokowanie nie wystarcza

Jeśli nie rozwiązuję rzeczywistej potrzeby, pracownik znajdzie obejście.

Dlatego potrzebuję dwóch rzeczy jednocześnie:

**Kontroli technicznych**, np. wykrywania znanych aplikacji, wtyczek, transferów, logowań i ruchu do usług AI - odpowiednio do możliwości i prawa.

**Rozwiązania organizacyjnego**, czyli zatwierdzonych narzędzi, prostego katalogu dozwolonych zastosowań oraz szybkiej drogi zgłoszenia nowego narzędzia.

Ważne: sam wpis domeny AI w logu nie dowodzi, że użytkownik wysłał poufny dokument. To hipoteza do dalszej weryfikacji, nie gotowy dowód incydentu.

---

# Rejestr narzędzi - bez inwentaryzacji nie ma zarządzania

Nie da się kontrolować systemu, o którego istnieniu organizacja nie wie.

Rejestr powinien opisywać **konkretne narzędzie, plan, zastosowanie i właściciela**, a nie tylko nazwę producenta.

| Pole                   | Po co                                                |
| ---------------------- | ---------------------------------------------------- |
| Nazwa i plan           | różne wersje mogą mieć inne warunki                  |
| Use case               | ryzyko zależy od zastosowania                        |
| Właściciel             | ktoś odpowiada za przegląd                           |
| Klasa danych           | wiadomo, co może trafić do systemu                   |
| Lokalizacja / retencja | ścieżka i czas przetwarzania                         |
| Dostawca i umowy       | zgodność kontraktowa                                 |
| Status                 | zatwierdzone, ograniczone, zablokowane, do przeglądu |
| Data przeglądu         | decyzja nie jest wieczna                             |

Przykład:

```yaml
id: NARZ-007
nazwa: asystent_notatek
plan: firmowy
wlasciciel: dzial_operacyjny
zastosowanie: streszczenia_spotkan_wewnetrznych
klasa_danych: wewnetrzne
status: warunkowo_zatwierdzone
warunki:
  - bez_nagran_zawierajacych_dane_wrazliwe
  - konta_sluzbowe
  - weryfikacja_retencji
przeglad: 2027-01-22
```

---

# Klasyfikacja danych - pracownik musi wiedzieć, co wolno wkleić

Zasada „uważaj na dane” niczego nie rozstrzyga.

Potrzebuję macierzy decyzji.

| Klasa danych          | Przykłady                                            | Reguła wyjściowa                                           |
| --------------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| Publiczne             | opublikowany regulamin, oferta                       | narzędzie zatwierdzone, zwykle dopuszczalne                |
| Wewnętrzne            | robocza instrukcja, wewnętrzne notatki               | tylko wskazane plany i konta                               |
| Poufne                | kod, kontrakty, dane operacyjne klientów             | odrębna zgoda, analiza dostawcy i zabezpieczeń             |
| Szczególnie chronione | dane wrażliwe, sekrety, klucze, krytyczne informacje | domyślna blokada, wyjątki tylko według formalnej procedury |

To **przykładowa polityka**, a nie uniwersalny zapis prawa. Ostateczna macierz zależy od organizacji i rodzaju informacji.

Dobre podejście:

```text
JAKA TO KLASA DANYCH?
           |
           v
CZY NARZĘDZIE JEST DOPUSZCZONE DLA TEJ KLASY?
           |
      TAK / NIE
       |     |
       v     v
     UŻYJ  ANONIMIZUJ / ZMIEŃ NARZĘDZIE / ZGŁOŚ WYJĄTEK
```

---

# Polityka AI - nie piszę dokumentu, którego nikt nie umie zastosować

Polityka pełna sformułowań „należy zachować szczególną ostrożność” niewiele daje.

Dobra polityka odpowiada pracownikowi wprost:

1. Czy zasady dotyczą mojej pracy?
2. Z jakich narzędzi mogę korzystać?
3. Jakich danych nie mogę przekazać?
4. Kto odpowiada za sprawdzenie wyniku?
5. Jakie operacje wymagają zatwierdzenia?
6. Kiedy trzeba ujawnić udział AI?
7. Jak zgłosić błąd lub nowe narzędzie?
8. Kto jest właścicielem polityki i kiedy ją aktualizujemy?

Zapis ogólny:

> Nie wprowadzaj danych wrażliwych do AI.

Zapis operacyjny:

> Przed przekazaniem pliku sprawdź klasę danych. Do narzędzi z listy A wolno przesyłać tylko dane publiczne i wewnętrzne. Dane z klasy „poufne” wymagają zatwierdzenia właściciela informacji i narzędzia z listy B. Sekrety dostępowe są niedozwolone.

Drugi zapis da się sprawdzić.

## Zatwierdzanie narzędzia

```text
ZGŁOSZENIE
    |
    v
OPIS ZASTOSOWANIA I DANYCH
    |
    v
OCENA RYZYKA I DOSTAWCY
    |
    v
WARUNKI UŻYCIA / DECYZJA
    |
    v
WPIS DO REJESTRU
    |
    v
OKRESOWY PRZEGLĄD
```

Nie każde narzędzie musi przechodzić ten sam ciężki proces.

Dla prostego zastosowania z publicznymi danymi może wystarczyć szybka ścieżka. Narzędzia przetwarzające dane poufne lub wpływające na prawa ludzi wymagają głębszej oceny.

## Ocena dostawcy

Sprawdzam:

- trening modeli na danych klienta,
- retencję danych i logów,
- podwykonawców oraz lokalizację przetwarzania,
- SSO / MFA / RBAC,
- szyfrowanie,
- funkcje eksportu i usunięcia danych,
- audyty, certyfikacje i raporty,
- zasady obsługi incydentów,
- wersjonowanie modeli i informowanie o zmianach,
- prawa do wejścia i wyniku.

ISO/IEC 42001 daje ramy systemowego zarządzania AI. Traktuję je jako model ciągłego doskonalenia, nie jako gwarancję braku błędów.

```text
PLAN --> DO --> CHECK --> ACT
  ^                         |
  +-------------------------+
```

---

# RACI - kto naprawdę odpowiada za wdrożenie

Jedna z najbardziej klasycznych sytuacji:

> IT mówi, że decyzję podjął biznes. Biznes mówi, że narzędzie zatwierdziło IT. Security dowiaduje się po wdrożeniu.

To nie jest problem modelu.

To jest problem odpowiedzialności.

RACI rozdziela:

- **R - Responsible:** wykonuje zadanie,
- **A - Accountable:** ostatecznie odpowiada za zadanie i decyzję,
- **C - Consulted:** konsultuje się z nim przed decyzją,
- **I - Informed:** otrzymuje informację.

Dla każdego zadania powinno istnieć **jedno jednoznaczne A**, choć wykonawców R może być więcej.

Przykładowy RACI:

| Zadanie                    | Biznes | IT  | Security | IOD / Compliance | Zarząd |
| -------------------------- | ------ | --- | -------- | ---------------- | ------ |
| Opis potrzeby i celu       | A/R    | C   | C        | C                | I      |
| Analiza architektury       | C      | A/R | C        | C                | I      |
| Ocena bezpieczeństwa       | C      | R   | A        | C                | I      |
| Ocena danych osobowych     | C      | C   | C        | A/R              | I      |
| Decyzja o uruchomieniu     | A      | R   | C        | C                | I      |
| Monitoring jakości procesu | A/R    | R   | C        | C                | I      |
| Poważna eskalacja          | R      | R   | R        | C                | A      |

To model przykładowy, który trzeba dostosować do realnych kompetencji i uprawnień.

**Jeśli nikt nie ma litery A, to wdrożenie ma problem jeszcze przed pierwszym promptem.**

---

# Zarządzanie zmianą - ludzie nie adoptują narzędzi dlatego, że mają konto

Najłatwiej kupić licencje.

Dużo trudniej sprawić, by technologia pomagała w rzeczywistym procesie.

Firma może mieć 500 kont i 50 aktywnych użytkowników.

Ale może też mieć 500 aktywnych użytkowników, którzy produkują dwa razy więcej błędów.

Sama aktywność nie wystarcza.

## ADKAR

Model ADKAR pomaga rozumieć zmianę z perspektywy pracownika:

**Awareness** - rozumiem, dlaczego zmiana jest potrzebna.

**Desire** - chcę w niej uczestniczyć.

**Knowledge** - wiem, jak korzystać z rozwiązania.

**Ability** - potrafię faktycznie wykonać zadanie.

**Reinforcement** - mam powód i warunki, żeby utrwalić nowe zachowanie.

```text
WIEM PO CO
    |
    v
CHCĘ
    |
    v
WIEM JAK
    |
    v
POTRAFIĘ
    |
    v
UŻYWAM POPRAWNIE I STALE
```

Wdrożenie, które kończy się na „Knowledge”, czyli webinarze o funkcjach, pomija połowę problemu.

## Pilotaż

Zaczynam od ograniczonego procesu.

Przykład:

- jeden zespół,
- 5-15 osób,
- właściciel procesu,
- mieszana grupa entuzjastów i sceptyków,
- cel mierzony przed i po wdrożeniu,
- zabezpieczenia,
- regularne przeglądy błędów.

## Co mierzę

Nie tylko:

> Ile osób kliknęło w AI?

Ale:

- aktywację i częstotliwość użycia,
- zakończenie zadania,
- oszczędzony czas,
- poprawność wyników,
- liczbę poprawek,
- reklamacje i eskalacje,
- koszt narzędzi,
- satysfakcję użytkowników,
- przypadki niewłaściwego użycia.

```text
LICENCJE
   |
   v
AKTYWNI UŻYTKOWNICY
   |
   v
POWTARZALNE KORZYSTANIE
   |
   v
POPRAWNIE WYKONANE ZADANIA
   |
   v
REALNA WARTOŚĆ DLA PROCESU
```

Nie chcę skalować wdrożenia, jeśli rośnie użycie, ale równocześnie spada jakość.

## Plan 30-60-90

**0-30 dni:** ustalić proces, zmierzyć baseline, określić ryzyka, wybrać grupę.

**31-60 dni:** prowadzić pilotaż, zbierać wyniki, poprawiać zasady i szkolenia.

**61-90 dni:** ocenić efekty i zdecydować: skalować, poprawić lub zatrzymać.

Ambasador AI nie musi być najlepszym prompt engineerem. Ważniejsze, żeby umiał pomagać współpracownikom i rozumiał ich pracę.

---

# Praktyczny proces wdrożenia - od pomysłu do kontroli

Chcę mieć jeden spójny schemat, do którego można wrócić niezależnie od dostawcy i modelu.

```text
POTRZEBA BIZNESOWA
       |
       v
USE CASE I WŁAŚCICIEL
       |
       v
DANE + PRZEPŁYWY + ROLE
       |
       v
AI ACT + RODO + SECURITY REVIEW
       |
       v
RACI + POLITYKA + NADZÓR
       |
       v
PILOTAŻ + AI LITERACY
       |
       v
JAKOŚĆ + METRYKI + INCYDENTY
       |
       v
DECYZJA: SCALE / CHANGE / STOP
       |
       v
CYKLICZNY PRZEGLĄD
```

## Checklist przed uruchomieniem

- [ ] Znam problem i umiem zdefiniować poprawny wynik.
- [ ] Wiem, czy AI w ogóle daje przewagę nad prostszą automatyzacją.
- [ ] Znam właściciela procesu i użytkowników.
- [ ] Znam dostawcę systemu, plan i warunki.
- [ ] Zmapowałem przepływ i klasy danych.
- [ ] Oceniłem ryzyko zastosowania oraz właściwe obowiązki.
- [ ] Zweryfikowałem RODO, retencję i umowy.
- [ ] Ustaliłem uprawnienia narzędzia / agenta.
- [ ] Określiłem, co sprawdza człowiek.
- [ ] Jest ścieżka eskalacji i możliwość zatrzymania systemu.
- [ ] Potrafię udowodnić, kto zaakceptował wdrożenie.
- [ ] Przeszkoliłem ludzi w ich rzeczywistych rolach.
- [ ] Zaplanowałem mierzenie jakości, nie tylko liczby promptów.
- [ ] Narzędzie znalazło się w rejestrze.
- [ ] Wyznaczyłem datę ponownej oceny.

---

# Najważniejsze pułapki

- Mylenie ryzyka modelu z ryzykiem konkretnego zastosowania.
- Zakładanie, że każdy tekst wygenerowany przez AI wymaga identycznego oznaczenia.
- Traktowanie znaczników C2PA jako niezawodnego detektora prawdziwości.
- Uznawanie planu firmowego za automatyczną gwarancję zgodności z RODO.
- Zakładanie, że model lokalny nie stwarza żadnego ryzyka.
- Budowanie systemu HR na bazie historycznie stronniczych decyzji.
- Uznawanie klikniętego przycisku „Approve” za rzeczywisty nadzór.
- Zakazywanie wszystkich narzędzi AI bez zapewnienia pracownikom alternatyw.
- Tworzenie polityki, której nie da się zastosować do codziennej pracy.
- Brak właściciela, rejestru, logów albo ścieżki eskalacji.
- Skalowanie wdrożenia wyłącznie na podstawie liczby aktywnych kont.
- Traktowanie certyfikatu lub standardu jako substytutu działających zabezpieczeń.

---

# Dobre praktyki

- Oceniać AI na poziomie **use case'u**, nie samej nazwy modelu.
- Rozdzielać rolę dostawcy modelu, dostawcy systemu i podmiotu stosującego.
- Oznaczać treści na podstawie kontekstu, przepisów i odpowiedzialności za publikację.
- Projektować dostęp do danych według ich klasy i potrzeb procesu.
- Dokumentować dostawcę, plan, retencję i warunki wykorzystania danych.
- Mierzyć bias na rzeczywistych scenariuszach i grupach użytkowników.
- Dopasowywać nadzór człowieka do kosztu błędu i odwracalności decyzji.
- Nadawać właścicielom procesu realne prawo do zatrzymania systemu.
- Tworzyć krótkie, egzekwowalne polityki i procedury zatwierdzania.
- Prowadzić rejestr narzędzi i przeglądać go po istotnych zmianach.
- Szkolenia AI Literacy projektować dla konkretnych ról.
- Zaczynać od pilotażu i mierzyć zarówno korzyści, jak i szkody.

---

# Mój skrót myślowy

Przy klasycznych aplikacjach pytam:

> Jakie dane system przetwarza, jakie funkcje udostępnia i kto ma do nich dostęp?

Przy AI muszę dołożyć kolejne pytania:

> Jak powstaje wynik? Jaką wagę przypisuje mu człowiek? Jakie decyzje lub działania uruchamia? Czy system jest uczciwy dla różnych użytkowników? Czy potrafię rozpoznać i zatrzymać błąd?

Model może być technicznie bardzo dobry.

A cały proces może być źle zaprojektowany.

Dlatego **AI governance nie jest dodatkiem do wdrożenia. Jest częścią jego architektury**.

---

# Jedno zdanie, które chcę sobie zostawić

**Im więcej decyzji i działań oddajemy AI, tym bardziej potrzebujemy nie tylko lepszych modeli, ale też lepszych danych, jasnej odpowiedzialności, skutecznej kontroli i ludzi, którzy wiedzą, kiedy powiedzieć systemowi „stop”.**

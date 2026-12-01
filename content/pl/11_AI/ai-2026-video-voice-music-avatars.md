---
id: ai-2026-video-voice-music-avatars
title: "Wideo AI bez zgadywania - od storyboardu po głos, dźwięk i publikację"
team: red-blue
domain: artificial-intelligence
section: ai-content-creation
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "generative-ai",
    "video-generation",
    "storyboard",
    "shot-list",
    "ffmpeg",
    "text-to-speech",
    "voice-cloning",
    "dubbing",
    "lip-sync",
    "whisper",
    "asr",
    "subtitles",
    "accessibility",
    "music-generation",
    "audio-mixing",
    "avatars",
    "deepfake",
    "social-engineering",
    "c2pa",
    "ai-act",
    "human-in-the-loop",
  ]
difficulty: medium
shortDescription: "Praktyczny proces produkcji wideo z AI: scenariusz, storyboard, selektywna animacja, synteza mowy, dubbing, napisy, miks dźwięku, cyfrowi prezenterzy, ochrona tożsamości, pochodzenie treści i kontrola publikacji."
updatedAt: "2026-12-01"
---

# Wideo AI bez zgadywania - od storyboardu po głos, dźwięk i publikację

## Dlaczego piszę tę notatkę

W poprzedniej notatce zastanawiałem się, jak stworzyć spójną kampanię wizualną, nie pozwalając modelowi wymyślać produktu od nowa przy każdej generacji obrazu.

Wyobraźmy sobie teraz, że mam już te grafiki. Opakowanie się zgadza, marka ma własną identyfikację wizualną, a na kilku materiałach pojawia się fikcyjna baristka. Chcę z tego wszystkiego złożyć krótki film.

Mógłbym wrzucić obrazy do generatora wideo, opisać jesienny poranek, poprosić o przyjemny głos i muzykę, a później liczyć na to, że wszystko będzie do siebie pasowało.

Ale co, jeśli logo zmieni się w połowie ujęcia? Jeśli lektor potrzebuje więcej czasu na przeczytanie angielskiego tłumaczenia niż polskiego oryginału? Jeśli napisy z pełnym przekonaniem wyświetlą nieistniejący kod rabatowy? Jeśli ośmiosekundowa generacja zawiera sześć dobrych sekund i niezamówione przejście do innej sceny na końcu?

Nieruchomy obraz musi być poprawny w jednym momencie. Wideo musi zachować poprawność przez setki klatek, kilka ścieżek dźwiękowych i wszystkie wersje językowe.

**Problemem nie jest już tylko jakość obrazu. Dochodzi ciągłość, synchronizacja, tożsamość i kontrola nad ostateczną publikacją.**

Chcę zrozumieć:

- Jak z briefu powstaje scenariusz, storyboard, lista ujęć i oś czasu.
- Kiedy potrzebuję modelu wideo, a kiedy wystarczy zwykły ruch kamery.
- Jak zachować wygląd produktu i postaci w kolejnych klatkach.
- Jak łączą się TTS, klonowanie głosu, ASR, dubbing i lip-sync.
- Dlaczego model transkrypcji może popełnić błąd mimo wysokiej pewności.
- Jak połączyć narrację, muzykę i efekty, nie tracąc zrozumiałości mowy.
- Co zmienia się, kiedy cyfrowy prezenter reprezentuje prawdziwego człowieka.
- Dlaczego pochodzenie materiału, zgoda i zatwierdzenie publikacji są odrębnymi mechanizmami kontroli.

**Mój model mentalny: AI generuje poszczególne zasoby, a proces produkcji decyduje o tym, jak je połączyć i czy można je bezpiecznie opublikować.**

Notatka powstała na podstawie szóstej sesji szkolenia Tomasza Turby _Narzędziownik AI 3.0 Revolutions – Wideo, głos, muzyka i awatary_ (15 października 2026 r.). Pomiary i koszty pochodzą z demonstracji szkoleniowej, a nie z mojego własnego benchmarku. Dostępność modeli, rankingi, ceny, warunki licencyjne i informacje prawne przedstawiam w historycznym kontekście szkolenia (głównie 14 października 2026 r.). Przykładowy kod i szablony są adaptacjami edukacyjnymi, a nie oryginalnymi skryptami ze szkolenia.

---

# Wideo to proces produkcji, a nie prompt

Kontynuuję przykład fikcyjnej marki kawy specialty Palarnia Żuraw i fikcyjnej baristki Oli z poprzedniej sesji.

Podczas demonstracji szkoleniowej powstała pionowa reklama trwająca 33,6 sekundy, z polską i angielską narracją, muzyką, efektami dźwiękowymi, napisami i oznaczeniem wykorzystania AI.

Najciekawsza nie jest sama reklama. Ciekawsze jest to, ile różnych decyzji trzeba było podjąć, zanim mogła powstać.

```text
-
                  BRIEF + BRAND KIT
                         |
                         v
                     SCENARIUSZ
                         |
                         v
                     STORYBOARD
                         |
                         v
                    LISTA UJĘĆ
                         |
            +------------+------------+
            |            |            |
          OBRAZY        GŁOS        MUZYKA
          WIDEO        DIALOG       EFEKTY
            |            |            |
            +------------+------------+
                         |
                         v
                    OŚ MONTAŻU
                         |
                         v
                   NAPISY + MIKS
                         |
                         v
                 KONTROLA JAKOŚCI
                      I PRAW
                         |
                         v
                AKCEPTACJA CZŁOWIEKA
                         |
                         v
                     PUBLIKACJA
```

Model językowy może pomóc mi napisać scenariusz. Model obrazu przygotuje kadry storyboardu. Model wideo ożywi wybrane ujęcie. Model audio wygeneruje głos. FFmpeg połączy te zasoby według określonych czasów.

Żadne z tych narzędzi nie musi odpowiadać za cały projekt.

Podział odpowiedzialności ma znaczenie. To ja definiuję brief, decyduję, co przechodzi kontrolę jakości, i zatwierdzam publikację. Mogę zautomatyzować znaczną część pracy pomiędzy tymi etapami bez oddawania tych decyzji w ciemno.

---

# Brief, scenariusz, storyboard i shot list to różne rzeczy

Każdy z tych czterech dokumentów odpowiada na inne pytanie.

| Dokument   | Na jakie pytanie odpowiada?        | Przykład                                            |
| ---------- | ---------------------------------- | --------------------------------------------------- |
| Brief      | Dlaczego to robię?                 | Promocja sezonowej kawy                             |
| Scenariusz | Co i kiedy się wydarzy?            | Pokazanie produktu, oferta lektora, plansza końcowa |
| Storyboard | Jak będzie wyglądało każde ujęcie? | Sześć reprezentatywnych nieruchomych kadrów         |
| Shot list  | Jak wyprodukuję konkretne ujęcie?  | Obraz źródłowy, czas, ruch, narzędzie i koszt       |

Storyboard nie musi być kosztownym filmem. Jeden reprezentatywny obraz na ujęcie pozwala mi ocenić historię wizualną, zanim zapłacę za animację.

## Brief wideo do ponownego wykorzystania

Tak wygląda moja adaptacja procesu ze szkolenia:

```yaml
project: autumn_coffee_short
brand: "Palarnia Żuraw"
fictional_brand: true
format: "9:16"
resolution: "1080x1920"
frame_rate: 30
target_duration_seconds: 34
channels: [shorts, reels]
message: "Seasonal specialty coffee edition"
references:
  product: references/packshot.png
  character: references/ola-character-sheet.png
  brand: brand.md
languages: [pl, en]
constraints:
  - preserve_product_label_and_logo
  - do_not_invent_product_claims
  - keep_music_separate_from_dialogue
  - reserve_space_for_captions
  - identify_fictional_brand_and_ai_content
approval: campaign_owner
```

Warunki oferty trzymałbym w zatwierdzonym briefie, zamiast pozwalać modelowi językowemu wymyślać rabat lub obietnicę dotyczącą wysyłki.

W tej fikcyjnej kampanii oferta obejmuje 15% rabatu z kodem `ŻURAW15` do 31 października i wysyłkę w ciągu 24 godzin. W prawdziwej kampanii to fakty wymagające akceptacji biznesowej, a nie zmienne kreatywne.

## W krótkim filmie każda sekunda ma swoje zadanie

Prezentacja dzieli reklamę na hak, obietnicę, dowód, ofertę i planszę końcową.

| Orientacyjny czas | Zadanie                                           |
| ----------------- | ------------------------------------------------- |
| 0-3 s             | Dać odbiorcy powód, żeby przestał przewijać feed  |
| 3-13 s            | Przedstawić produkt i jego wartość                |
| 13-20 s           | Pokazać konkretny szczegół lub demonstrację       |
| 20-29 s           | Wyjaśnić ofertę                                   |
| 29-34 s           | Pozostawić widoczną markę, ofertę i oznaczenie AI |

Nie traktuję tego jako jedynej możliwej struktury shorta. Tutorial lub materiał edukacyjny o incydentach bezpieczeństwa ma inne cele niż reklama.

Istotne jest to, żeby każdy fragment miał określone zadanie.

## Budżet słów ustalam przed generowaniem głosu

W trzydziestosekundowym filmie nie zmieszczę całej strony narracji.

Podczas szkolenia zmierzono następujące tempo mowy:

| Głos                   | Liczba słów | Zmierzony czas mowy | Słowa na sekundę |
| ---------------------- | ----------: | ------------------: | ---------------: |
| Lektor PL              |          40 |              20,7 s |             1,93 |
| Lektor EN              |          46 |              21,9 s |             2,10 |
| Ola, generowany dialog |          12 |               5,4 s |             2,23 |

Praktycznym punktem wyjścia są około dwa słowa na sekundę dla polskiego lektora reklamowego, z dodatkowym czasem na pauzy. Około 55 słów na 30 sekund to użyteczne założenie planistyczne, a nie uniwersalny limit.

```text
BUDŻET SŁÓW = DOSTĘPNY CZAS MOWY x ZMIERZONE TEMPO MÓWIENIA
```

Odejmuję czas przewidziany na dialog, pauzy i końcową planszę bez lektora. Nie oddaję narratorowi każdej sekundy filmu.

Angielska narracja ze szkolenia była dłuższa, mimo że przekazywała zasadniczo tę samą wiadomość. Dlatego lokalizacja wymaga decyzji dotyczących czasu, a nie tylko tłumaczenia.

## Mój prompt do scenariusza

```text
Write a short vertical commercial based on the approved brief.

Target duration: 30-35 seconds.
Narration budget: at most 55 words, including room for pauses
and a separate speaking character.

Return a table with:
start time | end time | image/action | narration/dialogue |
sound | on-screen copy

Give the opening three seconds a clear purpose.
Keep the offer consistent with the brief.
Do not invent product claims or discounts.
Reserve four seconds for the closing card.
Use existing brand and character references.
Suggest three alternative opening hooks.

Do not generate any media yet.
```

Ostatnia instrukcja jest celowa. Chcę sprawdzić plan, zanim rozpocznie się generowanie.

---

# Buduję oś czasu przed generowaniem zasobów

Case study wykorzystuje sześć ujęć. Poniższa tabela odtwarza oś czasu na podstawie scenariusza i listy ujęć ze szkolenia (slajdy 14-16).

| Ujęcie | Oś czasu    | Długość | Cel                | Plan produkcji                             |
| ------ | ----------- | ------: | ------------------ | ------------------------------------------ |
| A      | 0,0-5,8 s   |   5,8 s | Produkt przy oknie | Istniejący obraz, animacja lub ruch kamery |
| B      | 5,8-9,0 s   |   3,2 s | Detal etykiety     | Poziomy ruch na nieruchomym obrazie        |
| C      | 9,0-13,6 s  |   4,6 s | Palenie kawy       | Generowany ruch lub wariant z obrazem      |
| D      | 13,6-19,6 s |   6,0 s | Ola mówi           | Image-to-video z natywnym dialogiem        |
| E      | 19,6-29,6 s |  10,0 s | Oferta             | Powolny odjazd z istniejącej grafiki       |
| F      | 29,6-33,6 s |   4,0 s | Plansza końcowa    | Grafika renderowana programowo             |

Warto odróżnić eksperymenty generacyjne od ostatecznego montażu. Slajd podsumowujący opisuje cztery nieruchome obrazy z ruchem kamery, jeden generowany klip z dialogiem i planszę końcową. Szczegółowa lista ujęć i oś czasu opisują również klipy Kling dla A i C. Zachowuję obie informacje, zamiast zakładać, jak dokładnie wyglądał finalny wybór zasobów bez dostępu do filmu i skryptu montażowego.

Ogólny wniosek pozostaje ten sam: lista ujęć pozwala mi porównać kosztowną animację z tańszą, deterministyczną alternatywą.

```text
0,0     5,8   9,0    13,6     19,6          29,6  33,6
 |--- A --| B |-- C --|--- D ---|----- E ------|-- F --|
 produkt  logo palenie  dialog        oferta    plansza
```

Shot list jest również czytelnym maszynowo kontraktem dla agenta. Powinna zawierać zasób źródłowy, zamierzony ruch, czas docelowy, wybrane narzędzie, przewidywany koszt i status kontroli jakości.

Przykładowy CSV:

```csv
id,source,duration_s,operation,tool,review_status
A,window.png,5.8,push_in,ffmpeg,pending
B,label.png,3.2,pan_right,ffmpeg,pending
C,roasting.png,4.6,stirring_motion,video_model,pending
D,ola-start.png,6.0,spoken_dialogue,video_model,pending
E,offer.png,10.0,pull_out,ffmpeg,pending
F,endcard.png,4.0,fade_in,ffmpeg,pending
```

To mój przykładowy plan produkcji, a nie stwierdzenie, że podczas szkolenia użyto dokładnie tych nazw plików lub operacji.

---

# Pięć sposobów na ożywienie obrazu

Poziom kontroli zależy od informacji, jakie dostarczam modelowi na wejściu.

| Metoda                | Wejście                                | Najlepsze zastosowanie                        |
| --------------------- | -------------------------------------- | --------------------------------------------- |
| Text-to-video         | Opis tekstowy                          | Eksploracja nowej sceny                       |
| Image-to-video        | Zatwierdzona klatka startowa           | Spójność produktu i postaci                   |
| First and last frame  | Dwie klatki docelowe                   | Kontrolowane przejścia i odsłanianie produktu |
| Reference-based video | Referencje produktu, postaci lub stylu | Spójna tożsamość wizualna                     |
| Video-to-video        | Istniejące nagranie                    | Zmiana lub edycja gotowej sceny               |

Jeżeli mam już poprawny obraz produktu, zaczynając od samego tekstu, pozbywam się wartościowych informacji.

```text
SAM TEKST                  KLATKA STARTOWA + OPIS RUCHU
    |                                  |
    v                                  v
MODEL WYMYŚLA SCENĘ         ZATWIERDZONY WYGLĄD POCZĄTKOWY
    |                                  |
    v                                  v
MODEL GENERUJE RUCH          MODEL GENERUJE RUCH
    |                                  |
    +--------------+-------------------+
                   v
             KONTROLA KAŻDEGO UJĘCIA
```

Obraz początkowy ogranicza wygląd pierwszej klatki, ale nie blokuje każdego kolejnego piksela. Generator wideo nadal może zmienić tekst, szczegóły twarzy lub geometrię produktu.

**Referencja ogranicza niejednoznaczność, ale nie eliminuje potrzeby walidacji.**

## Słownik ruchów kamery

| Wyrażenie                      | Zamierzony ruch                    |
| ------------------------------ | ---------------------------------- |
| `slow push-in` / `dolly in`    | Najazd na obiekt                   |
| `pull-out` / `dolly out`       | Odjazd odsłaniający kontekst       |
| `slow pan left` / `pan right`  | Obrót widoku w poziomie            |
| `tracking shot` / `truck left` | Jazda kamery wzdłuż obiektu        |
| `orbit around the subject`     | Zmiana kąta widzenia wokół obiektu |
| `handheld, subtle shake`       | Symulacja nagrania z ręki          |
| `locked-off camera`            | Stabilny, nieruchomy kadr          |

W krótkim ujęciu wolę jeden jasno opisany ruch kamery. Jeżeli postać już mówi i porusza rękami, dodawanie szybkiej orbity, zmiany światła i ruchomego tła może utrudnić kontrolę efektu.

---

# Prompt wideo opisuje zmianę w czasie

W procesie image-to-video duża część opisu wyglądu znajduje się już w klatce startowej.

Skupiam się na:

- Bohaterze i istniejącym otoczeniu.
- Akcji i kolejności jej elementów.
- Ruchu kamery.
- Cechach wyglądu, które mają pozostać niezmienne.
- Dokładnym dialogu, jeśli jest potrzebny.
- Warunkach dotyczących dźwięku.

Przykładowy prompt dla fikcyjnej baristki:

```text
Use the supplied start frame of the fictional barista.
Preserve her face, apron, logo, counter and the existing composition.

She raises the cup slightly, looks toward the camera and speaks
in Polish with calm, natural delivery:
"Ta kawa pachnie morelą i miodem. Parzę ją w dripie, bez cukru."

Use a nearly stationary camera with a gentle forward movement.
Keep the light and background stable throughout the shot.
Natural steam above the cup.

Audio: dialogue and quiet cafe ambience only. No music.
Do not introduce a second shot, transition, extra person or new text.
```

Muzykę trzymam osobno, ponieważ gotowy film potrzebuje jednej spójnej ścieżki muzycznej. Jeśli każdy klip zawiera własną muzykę, cięcia mogą powodować nagłe zmiany podkładu.

Zakaz dodawania przejścia jest wymaganiem, a nie dowodem, że model się do niego zastosuje.

## Co faktycznie pokazało szkolenie

Mówiące ujęcie powstało z klatki startowej Nano Banana 2 i modelu Veo 3.1 Lite. Ośmiosekundowa generacja kosztowała 0,598 USD, a klatka startowa dodatkowo 0,039 USD. Generowanie wideo trwało 56 sekund.

Model pod koniec dodał niezamówione przejście. W okolicach 7,6 sekundy dwa obrazy nałożyły się na siebie, a emblemat fartucha i tło uległy zmianie. Dialog skończył się już około 5,4 sekundy.

Rozwiązaniem nie była kolejna kosztowna generacja. W montażu pozostawiono pierwsze sześć sekund.

```text
WYGENEROWANY KLIP: 8 SEKUND
|----------- poprawne ---------|--- niechciane przejście ---|
0                              6                            8
|---------- zachowaj ----------|---------- odrzuć ----------|
```

To samo podejście dotyczy ujęć produktowych. W prezentacji porównano Seedance 2.0 Mini i Kling 2.6 przy tej samej klatce startowej i instrukcji ruchu.

| Model             | Koszt 5 s | Czas generacji | Zaobserwowany kompromis                                              |
| ----------------- | --------: | -------------: | -------------------------------------------------------------------- |
| Seedance 2.0 Mini | 0,972 USD |          122 s | Wyraźniejszy ruch kamery, błędy tekstu etykiety                      |
| Kling 2.6         | 0,903 USD |          197 s | Słabszy ruch, lepsze zachowanie dużych napisów, rozmyty drobny tekst |

W tym porównaniu na szkoleniu wybrano Kling zamiast Seedance, ponieważ zmiana nazwy produktu była większym problemem niż niedostateczny ruch kamery.

To znacznie lepsze kryterium wyboru niż pytanie, który film wygląda bardziej efektownie.

**Model osiągający lepsze wyniki w ogólnych rankingach jakości wizualnej nadal może być złym wyborem dla mojego konkretnego zasobu.**

---

# Nie każde ujęcie wymaga modelu wideo

Jeśli chcę powoli oddalić kamerę od plakatu, nie potrzebuję modelu wymyślającego setki klatek. Zwykły edytor wideo może przesuwać obszar widoczny na oryginalnym obrazie.

Takie rozwiązanie często nazywa się efektem Kena Burnsa.

```text
ZATWIERDZONY OBRAZ
      |
      v
KADROWANIE + ZOOM + POZYCJA W CZASIE
      |
      v
KLATKI WIDEO

Bez generatywnego odtwarzania etykiety produktu.
```

Poniżej przykład FFmpeg, zaadaptowany z ujęcia E ze szkolenia. Obraz wejściowy powinien już mieć pionowe proporcje i odpowiednią rozdzielczość.

```bash
ffmpeg -loop 1 -framerate 30 -i offer.png \
  -vf "scale=4320:7680,zoompan=z='1.12-0.12*on/299':x='iw/2-iw/zoom/2':y='ih/2-ih/zoom/2':d=1:s=1080x1920:fps=30" \
  -frames:v 300 -c:v libx264 -pix_fmt yuv420p -crf 16 \
  shot-E.mp4
```

Powstaje dziesięciosekundowy klip w 30 klatkach na sekundę, przechodzący od powiększenia 1,12x do pierwotnego kadru. Powiększenie obrazu roboczego ma ułatwić płynne wykonywanie niewielkich ruchów, ale nie odzyskuje brakujących szczegółów.

Sprawdzam kadrowanie i faktyczny wynik, zamiast traktować komendę jako gwarancję poprawnego kadru.

| Potrzeba                                       | Preferowane rozwiązanie                  |
| ---------------------------------------------- | ---------------------------------------- |
| Powolny zoom na zatwierdzonym zdjęciu produktu | FFmpeg lub edytor                        |
| Ruch poziomy wzdłuż etykiety                   | FFmpeg lub edytor                        |
| Plansza końcowa z dokładnym tekstem            | Pillow, HTML lub edytor                  |
| Naturalnie mówiąca postać                      | Generowanie wideo lub prawdziwe nagranie |
| Nalewanie cieczy lub ruch maszyny              | Model wideo lub prawdziwe nagranie       |

Renderowanie lokalne ma koszt obliczeniowy, ale nie generuje dodatkowej opłaty za API wideo.

**Płacę za generatywny ruch wtedy, kiedy rzeczywiście coś musi się poruszyć wewnątrz sceny.**

---

# Wybieram modele według zadania i kosztu

Szkolenie przedstawiało stan modeli wideo z października 2026 r. Traktuję go jako historyczne porównanie, a nie stałą rekomendację.

| Rodzina narzędzi                   | Zastosowanie omawiane podczas szkolenia                                     |
| ---------------------------------- | --------------------------------------------------------------------------- |
| Veo                                | Natywny dialog i generowanie audiowizualne                                  |
| Wan                                | Generowanie wideo, wcześniejsze wersje z otwartymi wagami dostępne lokalnie |
| MiniMax / Hailuo                   | Ruch postaci i mimika                                                       |
| Seedance                           | Dłuższe ujęcia, referencje, edycja wideo                                    |
| Kling                              | Ruch postaci, lip-sync i edycja                                             |
| Runway / Luma                      | Procesy produkcji i montażu                                                 |
| LTX-2                              | Lokalne generowanie wideo z otwartymi wagami                                |
| Leonardo, fal, Freepik, Higgsfield | Dostęp do wielu modeli przez platformy lub API                              |

W zestawieniu Artificial Analysis wykorzystanym na szkoleniu MiniMax H3 i Seedance 2.5 dzielił zaledwie jeden punkt Elo, podczas gdy podane ceny API wynosiły odpowiednio 4,80 oraz 34,12 USD za minutę generowanego wideo.

Nie jest to dowód równoważnej jakości przy każdym zadaniu. Pokazuje jednak, że cena i miejsce w zbiorczym rankingu mogą się znacznie rozmijać.

Porównuję modele na tej samej zatwierdzonej klatce startowej, z tym samym ruchem i tymi samymi kryteriami akceptacji. Nieudane próby również wliczam w koszt produkcji.

---

# Oś montażu jest źródłem prawdy

Finalny short powstaje z niezależnych ścieżek.

```text
OBRAZ     [ A ][ B ][ C ][  D  ][       E       ][ F ]
GŁOS      [ lektor     ][ Ola  ][ lektor        ]
MUZYKA    [--------- ciszej pod mową ---------------]
EFEKTY    [deszcz][nalewanie][torba]              [kubek]
NAPISY    [ tekst ][tekst][tekst][ tekst ][ tekst ]
OZNACZENIE[--------------- etykieta AI -------------]
```

Dokładny czas wynika ze scenariusza i pomiarów audio. Nie powinien być definiowany niezależnie w kilku niepowiązanych plikach.

Przy pierwszym filmie najprostszym rozwiązaniem może być edytor, np. DaVinci Resolve, CapCut, Premiere lub Descript. Przy dziesięciu wersjach językowych rozważyłbym proces oparty na kodzie, wykorzystujący FFmpeg, Remotion albo renderowanie z HTML, np. przez HyperFrames.

Podczas szkolenia złożono warianty PL i EN, z napisami wypalonymi w obrazie i bez nich, przy pomocy skryptu Python liczącego mniej niż 300 linii oraz FFmpeg. Montaż trwał według prezentacji około trzech minut na CPU. Oryginalnego skryptu nie ma w dostarczonych slajdach, więc nie odtwarzam tutaj jego implementacji ani wydajności.

## Podstawowa inspekcja techniczna

Przed połączeniem klipów potrzebuję znać ich długość, rozdzielczość, liczbę klatek na sekundę i parametry audio.

```bash
ffprobe -v error -show_format -show_streams -of json shot-D.mp4
```

Mogę wyodrębnić klatki do przygotowania planszy podglądowej lub osobnej inspekcji:

```bash
mkdir -p review
ffmpeg -i shot-D.mp4 -vf fps=2 review/frame-%04d.png
```

Próbkowanie dwóch klatek na sekundę jest szybką metodą przeglądu, a nie wyczerpującą walidacją. Podejrzane momenty i krytyczny tekst sprawdzam w oryginalnym materiale klatka po klatce.

Aby zachować poprawny fragment klipu:

```bash
ffmpeg -i shot-D.mp4 -t 6 -c:v libx264 -c:a aac shot-D-trim.mp4
```

Sprawdzam również zakończenie dźwięku, ponieważ wizualnie poprawne cięcie może uciąć sylabę lub stworzyć słyszalną nieciągłość.

## Osiem rzeczy, które sprawdzam w generowanym wideo

- Niezamówione cięcia, przejścia i zdublowane sceny.
- Dłonie, palce i przedmioty zmieniające kształt.
- Tekst, logo, ceny i etykiety produktów.
- Fizyczną wiarygodność pary, cieczy, tkanin i ruchu.
- Ruch ust, wymowę i zrozumiałość mowy.
- Ciągłość stroju, oświetlenia i otoczenia.
- Tożsamość produktu i niezatwierdzone obietnice.
- Artefakty audio i niechcianą muzykę wygenerowaną przez model.

Nie zatwierdzam filmu tylko dlatego, że pierwsza klatka wygląda poprawnie.

---

# Głos jest osobnym zasobem produkcyjnym

Rozróżniam pięć operacji, które często wrzuca się do jednego worka pod nazwą głos AI.

| Operacja                           | Wejście                           | Wyjście                               |
| ---------------------------------- | --------------------------------- | ------------------------------------- |
| TTS (Text-to-Speech)               | Tekst pisany                      | Nagranie mowy                         |
| ASR (Automatic Speech Recognition) | Audio                             | Transkrypcja i znaczniki czasu        |
| Klonowanie głosu                   | Autoryzowane próbki głosu i tekst | Mowa przypominająca głos referencyjny |
| Dubbing                            | Istniejąca mowa i język docelowy  | Zastępczy dialog                      |
| Lip-sync                           | Audio i materiał wizualny         | Ruch ust dopasowany do mowy           |

Te operacje rozwiązują różne problemy. Dobre tłumaczenie nie gwarantuje dobrego dubbingu. Naturalny głos nie gwarantuje poprawnej wymowy. Poprawny plik audio nie oznacza jeszcze, że ruch ust będzie do niego pasował.

## Generuję narrację w całości

Na szkoleniu wykorzystano Dialogue v3 z głosem bibliotecznym o nazwie George. Jedna generacja polskiej narracji dała 20,9 sekundy dźwięku i kosztowała według prezentacji 0,1346 USD. W tym konkretnym sposobie korzystania z API pięciosekundowa próba kosztowała tyle samo.

Całą narrację można wygenerować w jednym przebiegu, żeby zachować spójny sposób mówienia, a następnie podzielić ją na podstawie znaczników czasu uzyskanych z ASR.

```text
ZATWIERDZONY SCENARIUSZ
       |
       v
TTS: CAŁA NARRACJA
       |
       v
ASR: ZNACZNIKI CZASU SŁÓW
       |
       v
KONTROLA + PODZIAŁ NA FRAZY
       |
       v
UMIESZCZENIE FRAZ NA OSI CZASU
```

Unikam w ten sposób generowania każdego zdania w nieco innym tonie. Zależy to jednak od modelu rozliczeń i konkretnej usługi głosowej. Nie zakładam, że każdy dostawca pobiera stałą opłatę za żądanie.

## Jak sterować głosem, żeby model nie przeczytał polecenia na głos

Model mowy może potraktować zwykłą wskazówkę dotyczącą sposobu czytania jako tekst do wypowiedzenia. Niektóre modele obsługują specjalne znaczniki ekspresji.

```text
[softly] Październik. Pierwsza kawa, zanim obudzi się miasto.
[pause] Jesienna edycja Palarni Żuraw.
```

Znaczniki takie jak `[whispers]`, `[sighs]` czy `[laughs]` zależą od konkretnego modelu. Sprawdzam dokumentację i odsłuchuję wynik, zamiast zakładać, że dowolny tekst w nawiasach kwadratowych jest poprawną instrukcją.

Liczby zapisuję w formie, w jakiej chcę je usłyszeć. Polski lektor może powiedzieć `piętnaście procent`, podczas gdy zatwierdzony tekst na grafice będzie zawierał `15%`.

Prowadzę słownik wymowy nazw produktów, skrótów, dat i kodów promocyjnych. Nazwa, która brzmi naturalnie po polsku, może zostać zupełnie inaczej przeczytana przez angielskiego lektora.

---

# Klonowanie głosu - tożsamość wielokrotnego użytku, a nie kolejny plik audio

Klonowanie głosu różni się od wyboru zwykłego syntetycznego głosu z biblioteki. Wynik ma odtwarzać cechy konkretnego mówcy.

Na szkoleniu rozróżniono klonowanie natychmiastowe i profesjonalne:

| Właściwość            | Klon natychmiastowy                                      | Klon profesjonalny                                                                            |
| --------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Materiał referencyjny | Krótka, czysta próbka; przykład ze szkolenia: 1-2 minuty | Większy, zweryfikowany zbiór; wskazówka ze szkolenia: minimum 30 minut, najlepiej 1-3 godziny |
| Przygotowanie         | Zazwyczaj szybkie                                        | Trening i weryfikacja mogą trwać kilka godzin                                                 |
| Jakość                | Podobieństwo głosu, potencjalnie słabsza intonacja       | Wierniejsze odwzorowanie                                                                      |
| Autoryzacja           | Wymagane prawa i zgoda zgodnie z warunkami dostawcy      | Mogą obowiązywać dodatkowe kontrole tożsamości i własności głosu                              |

Są to przykłady zależne od dostawcy, a nie minima techniczne obowiązujące każdy system klonowania. Prezentacja wskazuje, że profesjonalne klonowanie w ElevenLabs wymaga, aby mówca sam utworzył i zweryfikował swój klon. Sama zgoda na to, aby ktoś inny to zrobił, nie wystarcza w tym procesie.

Przy zwykłej narracji marketingowej mogę w ogóle nie potrzebować klonu. Licencjonowany głos z biblioteki często jest prostszym rozwiązaniem produkcyjnym.

## Perspektywa bezpieczeństwa

Głos może pełnić funkcję nieformalnego sygnału tożsamości. Ludzie często ufają prośbie, ponieważ rozpoznają rozmówcę. AI osłabia wiarygodność tego sygnału.

Ta sama technologia, która służy do lokalizacji i narracji, może ułatwiać podszywanie się pod kierownictwo, członków rodziny lub osoby publiczne.

Dlatego w modelu zagrożeń rozróżniam nagrania, modele głosu, dane dostępowe oraz możliwość generowania nowych wypowiedzi. Dostęp do firmowego modelu głosu nie jest tym samym co dostęp do zwykłego pliku MP3.

---

# Dubbing to problem synchronizacji równie mocno jak problem językowy

Przetłumaczone zdanie może być dłuższe od oryginału. Może wymagać innych pauz, akcentów i wymowy. Jeśli widać twarz osoby mówiącej, nowy dźwięk musi także pasować do obrazu.

Proces dubbingu przedstawiony podczas szkolenia można zapisać w następujący sposób:

```text
ORYGINALNE AUDIO
      |
      v
TRANSKRYPCJA ZE ZNACZNIKAMI CZASU
      |
      v
KOREKTA TRANSKRYPCJI I TERMINOLOGII
      |
      v
TŁUMACZENIE Z OGRANICZENIAMI CZASOWYMI
      |
      v
SYNTEZA AUTORYZOWANEGO GŁOSU DOCELOWEGO
      |
      v
DOPASOWANIE DŁUGOŚCI FRAZ, TEMPA I PAUZ
      |
      v
LIP-SYNC LUB PRZETŁUMACZONE NAPISY
      |
      v
KONTROLA PRZEZ OSOBĘ ZNAJĄCĄ OBA JĘZYKI
```

Są dwa ogólne sposoby na uzyskanie zsynchronizowanej mowy.

| Podejście             | Natywne generowanie audiowizualne       | Osobny etap lip-sync                      |
| --------------------- | --------------------------------------- | ----------------------------------------- |
| Dane wejściowe        | Klatka startowa i instrukcja dialogu    | Istniejące zasoby wizualne i audio        |
| Zaleta                | Mowa i ekspresja powstają razem         | Niezależna kontrola głosu i języka        |
| Ograniczenie          | Ograniczona długość klipu i wybór głosu | Dodatkowe artefakty wokół ust i twarzy    |
| Przykład ze szkolenia | Veo 3.1 Lite                            | Narzędzia takie jak HeyGen, Hedra i sync. |

W angielskim wariancie reklamy kawy zastąpiono lektora, ale Ola zachowała oryginalną polską wypowiedź z angielskimi napisami. Wymiana samego dźwięku pozostawiłaby ruch ust odpowiadający polskiej mowie.

To całkowicie uzasadniona decyzja montażowa. Nie muszę korzystać z każdej dostępnej funkcji AI tylko dlatego, że istnieje.

## Lokalne przetwarzanie mowy

Jeśli materiał źródłowy zawiera poufne informacje, lokalna inferencja może być bardziej odpowiednią architekturą.

| Narzędzie omawiane podczas szkolenia | Główna funkcja                                |
| ------------------------------------ | --------------------------------------------- |
| faster-whisper                       | Lokalna transkrypcja ze znacznikami czasu     |
| Piper                                | Lekka synteza mowy na CPU                     |
| Kokoro                               | Kompaktowy model syntezy mowy                 |
| XTTS v2                              | Wielojęzyczna synteza mowy i klonowanie głosu |
| Fish Speech                          | Wielojęzyczna synteza mowy i klonowanie głosu |

Sprawdzam licencję konkretnych wag modelu i wybranego głosu, a nie tylko repozytorium kodu źródłowego. W szczególności możliwość pobrania modelu nie oznacza automatycznie prawa do komercyjnego wykorzystania.

---

# ASR - model może się mylić mimo wysokiej pewności

Automatic Speech Recognition zamienia dźwięk na tekst. Może również dostarczyć informacje czasowe niezbędne do synchronizacji napisów i podziału narracji.

Podczas szkolenia wykorzystano faster-whisper z modelem `small`, uruchomionym lokalnie na CPU. Transkrypcja polskiej narracji zajęła około 7,4 sekundy. Model pobrano wcześniej.

Poniżej moja przykładowa minimalna implementacja:

```python
import json
from faster_whisper import WhisperModel

model = WhisperModel("small", device="cpu", compute_type="int8")
segments, info = model.transcribe(
    "narrator-pl.mp3",
    language="pl",
    word_timestamps=True,
)

result = []
for segment in segments:
    result.append({
        "start": segment.start,
        "end": segment.end,
        "text": segment.text.strip(),
        "words": [
            {
                "word": w.word,
                "start": w.start,
                "end": w.end,
                "probability": w.probability,
            }
            for w in (segment.words or [])
        ],
    })

with open("transcript.json", "w", encoding="utf-8") as f:
    json.dump(result, f, ensure_ascii=False, indent=2)
```

Model może potrzebować dostępu do sieci przy pierwszym pobraniu. W środowisku offline przygotowuję zależności i wagi wcześniej oraz korzystam z zatwierdzonej lokalnej ścieżki do modelu.

Wynikiem jest transkrypcja ze znacznikami czasu, a nie zatwierdzony plik napisów.

## Confidence nie jest miarą prawdziwości

W prezentacji udokumentowano kilka błędów transkrypcji:

| Zatwierdzony tekst | Wynik ASR        |                             Podana pewność |
| ------------------ | ---------------- | -----------------------------------------: |
| Guji               | Gudzi            |                                       0,67 |
| świeżo palona      | Świeżopalona     |                                       0,93 |
| partiach           | partyach         |                                       0,58 |
| Z kodem ŻURAW 15   | Skodem żura w 15 | 0,95 / 0,87 dla wybranych błędnych tokenów |
| autumn edition     | autumn addition  |                                       0,57 |
| Parzę              | Parze            |                                       0,72 |

Filtr confidence, który kierowałby do ręcznej kontroli tylko słowa o niskiej pewności, pominąłby część istotnych błędów.

Szczególnie problematyczny jest kod rabatowy. Transkrypcja może brzmieć mniej więcej poprawnie, a jednocześnie zawierać kod, którego nie da się wykorzystać.

Oddzielam problem rozpoznawania mowy od problemu syntezy. Jeśli ASR błędnie zapisze poprawnie wymówione słowo, poprawiam transkrypcję. Jeśli TTS źle je wymówi, poprawiam generowanie głosu lub instrukcję wymowy. To dwa różne rodzaje poprawek.

**Transkrypcja o wysokiej pewności jest materiałem do walidacji, a nie dowodem, że zawarta w niej informacja jest poprawna.**

## WER - co właściwie mierzy ta metryka?

Word Error Rate porównuje referencyjną transkrypcję z wynikiem rozpoznawania mowy.

```text
WER = (podstawienia + usunięcia + wstawienia) / liczba słów w referencji
```

Przykładowo `fifteen percent` i `15%` mogą przekazywać to samo znaczenie, ale podczas porównywania tokenów wygenerować pozorną różnicę.

Na szkoleniu zmierzono WER przed normalizacją zapisu liczb i po niej:

| Nagranie   | Surowy WER | WER po normalizacji |
| ---------- | ---------: | ------------------: |
| Lektor PL  |      35,0% |               18,9% |
| Lektor EN  |      21,7% |                7,1% |
| Dialog Oli |       8,3% |                8,3% |

Audio nie stało się bardziej zrozumiałe dlatego, że zmieniła się procedura pomiarowa. Porównanie zaczęło lepiej odpowiadać zamierzonemu znaczeniu.

Zachowuję identyczne reguły normalizacji między eksperymentami, a krytyczne tokeny sprawdzam niezależnie. Jedna błędna nazwa produktu, kwota przelewu czy kod rabatowy może mieć większe znaczenie niż kilka różnic w pisowni lub interpunkcji.

---

# Napisy są interfejsem, a nie tylko transkrypcją

Dobre napisy muszą być poprawne, czytelne, zsynchronizowane i widoczne w rzeczywistym środowisku publikacji.

Na szkoleniu przywołano wytyczne Netflix dotyczące tekstu synchronizowanego z czasem jako użyteczny profesjonalny punkt odniesienia:

| Parametr                              | Przykładowa wartość referencyjna |
| ------------------------------------- | -------------------------------- |
| Znaki w jednej linii                  | Do 42                            |
| Liczba linii                          | Do 2                             |
| Tempo czytania PL, dorośli            | Do 17 znaków/s                   |
| Tempo czytania EN (US), dorośli       | Do 20 znaków/s                   |
| Tempo czytania PL, dzieci             | Do 13 znaków/s                   |
| Czas wyświetlania pojedynczego napisu | Około 5/6 s do 7 s               |

To wartości z wytycznych stylistycznych, a nie uniwersalne wymagania każdej platformy społecznościowej.

W pomiarach szkoleniowych polski short osiągnął maksymalnie 14,3 znaku na sekundę, a angielski 17,2.

## Mierzę tempo czytania

```text
CPS = LICZBA ZNAKÓW / CZAS WYŚWIETLANIA W SEKUNDACH
```

Jeśli przykładowy napis zawiera 30 znaków i jest wyświetlany przez dwie sekundy, tempo czytania wynosi 15 znaków na sekundę.

Jeśli napis przekracza przyjętą wartość docelową, mogę podzielić go na granicy sensownej frazy, wydłużyć czas wyświetlania, jeśli to możliwe, albo zmienić sformułowanie bez zmiany znaczenia.

## SRT i napisy wypalone w obrazie

Plik SRT oddziela tekst od pikseli obrazu.

```srt
1
00:00:00,400 --> 00:00:01,600
Październik.

2
00:00:25,000 --> 00:00:28,500
Z kodem ŻURAW15 masz 15% rabatu.
```

To przykładowy plik z dwoma napisami, a nie pełna transkrypcja reklamy.

| Osobny plik SRT                                          | Napisy wypalone w obrazie                                        |
| -------------------------------------------------------- | ---------------------------------------------------------------- |
| Można poprawić bez ponownego kodowania filmu             | Zawsze widoczne w wyrenderowanym obrazie                         |
| Widz lub platforma mogą wybrać ścieżkę                   | Twórca kontroluje dokładny wygląd                                |
| Przydatne dla dostępności i indeksowania przez platformę | Przydatne przy automatycznym odtwarzaniu bez dźwięku i w feedzie |
| Platforma kontroluje sposób prezentacji                  | Każda poprawka wymaga kolejnego renderowania                     |

Tam, gdzie to możliwe, dostarczam zarówno film bez wypalonych napisów z poprawionym SRT, jak i wersję z widocznymi napisami.

Przykładowo FFmpeg z filtrem subtitles i odpowiednimi fontami może przygotować wariant z napisami:

```bash
ffmpeg -i short-pl.mp4 -vf "subtitles=short-pl.srt" \
  -c:v libx264 -crf 18 -c:a copy short-pl-captioned.mp4
```

Sprawdzam polskie znaki diakrytyczne, obsługę fontów, pozycję, kontrast i końcowy kadr. Ta prosta komenda nie stosuje automatycznie układu napisów zgodnego z identyfikacją marki.

## Strefy bezpieczne w pionowym wideo

Film 9:16 niekoniecznie jest wyświetlany jako prostokąt, którego nic nie zasłania. Platformy społecznościowe nakładają nazwy kont, opisy, przyciski i elementy sterowania odtwarzaniem.

Grafika na slajdzie 51 przedstawia orientacyjne zajęte obszary: 12% od góry, 20-25% od dołu i 15% przy prawej krawędzi.

```text
+-------------------+
| GÓRNE UI          |
|-------------------|
|               | P |
| STREFA        | R |
| BEZPIECZNA    | A |
|   NAPISY      | W |
|               | A |
|-------------------|
| DOLNE UI          |
+-------------------+
```

Te wartości są pomocą przy planowaniu, a nie specyfikacją platform. Przed publikacją sprawdzam rzeczywisty film w docelowej aplikacji.

---

# Lokalizacja to więcej niż tłumaczenie

Angielska wersja reklamy ze szkolenia pokazuje kilka różnych problemów lokalizacyjnych.

| Element                | Decyzja                                                                          |
| ---------------------- | -------------------------------------------------------------------------------- |
| Marka                  | Zachować Żuraw, przetłumaczyć opisowe słowo na Roastery                          |
| Wymowa                 | Sprawdzić, jak angielski lektor wypowiada polską nazwę marki                     |
| Data                   | Zastosować format znany docelowej grupie odbiorców                               |
| Kupon                  | Zachować rzeczywisty działający kod, uwzględnić dostępność znaków na klawiaturze |
| Mówiąca postać         | Oryginalny polski dialog z angielskimi napisami                                  |
| Oznaczenie AI          | Przetłumaczyć etykietę na język odbiorcy                                         |
| Tekst wewnątrz grafiki | Ponownie wyrenderować zasób, jeśli wymaga zlokalizowanego tekstu                 |

Kod rabatowy `ŻURAW15` to dobry przykład. Angielskojęzyczny użytkownik może mieć problem z wpisaniem litery `Ż`. Kampania projektowana dla kilku rynków mogłaby wykorzystywać zatwierdzony kod ASCII, np. `ZURAW15`, ale nie mogę po cichu zmienić istniejącego kodu w napisach i zakładać, że będzie działał.

## Dostępność jest częścią dostarczenia materiału

Napisy pomagają osobom głuchym i niedosłyszącym, osobom oglądającym bez dźwięku oraz odbiorcom nieznającym języka oryginału.

Podczas sesji omówiono kryteria WCAG 2.2: 1.2.2 (napisy do nagrań, poziom A) i 1.2.5 (audiodeskrypcja nagrań, poziom AA), a także polskie wymagania dostępności cyfrowej oraz wdrożenia Europejskiego Aktu o Dostępności.

Zakres zastosowania zależy od organizacji, produktu, usługi i kontekstu publikacji. Przy produkcji materiału podlegającego regulacjom niezależnie weryfikuję właściwe wymagania prawne.

Nawet jeśli konkretny obowiązek dotyczący dostępności nie ma zastosowania, chcę, żeby istotne informacje były dostępne bez polegania wyłącznie na dźwięku lub kolorze. Sprawdzam poprawność napisów, kontrast i to, czy należy opisać znaczące dźwięki inne niż mowa.

---

# Muzyka to osobna ścieżka, a nie dekoracja generowana przy każdym ujęciu

Generator wideo nie powinien decydować o całym podkładzie dźwiękowym. Chcę jednego spójnego kierunku muzycznego, który przetrwa cięcia i będzie wspierał przekaz.

Opisuję muzykę za pomocą kilku konkretnych zmiennych:

- Cel i długość.
- Gatunek oraz instrumentarium.
- Tempo w BPM.
- Nastrój i intensywność.
- Miejsce na narrację.
- To, czy dopuszczam wokal.

Przykładowy prompt:

```text
Instrumental background for a calm autumn coffee advertisement.
Soft acoustic guitar, brushed percussion, restrained upright bass
and occasional piano notes. Around 84 BPM. Warm and intimate.
Keep the arrangement sparse enough for clear spoken narration.
No vocals, no dramatic transitions, no imitation of a named artist.
```

Na szkoleniu Music v1 wygenerował 60-sekundowy utwór instrumentalny, z którego wykorzystano 33,6 sekundy. Generacja kosztowała 1,046 USD i trwała 15 sekund. Muzyka odpowiadała za około 21% całkowitych raportowanych wydatków na generacje.

Podczas sesji jako punkt wyjścia zasugerowano około 84 BPM dla spokojnego przykładu i 110-125 BPM dla bardziej energicznych montaży. Właściwe tempo zależy od rytmu historii.

## Kategorie narzędzi muzycznych

Prezentacja omawia Suno, Udio, ElevenLabs Music, Google Lyria, Leonardo Music v1 oraz lokalną rodzinę modeli ACE-Step. Ich dostępność, ceny, licencje i sytuacja prawna odpowiadały stanowi z października 2026 r.

Nie wyciągam wniosków o własnych prawach na podstawie samego faktu zawarcia przez dostawcę umowy z wytwórnią płytową. Zakres praw do treningu, prawa do wynikowego audio, warunki subskrypcji i roszczenia osób trzecich to osobne kwestie.

Przy małym projekcie licencjonowana biblioteka muzyki stockowej lub odpowiedni lokalny model mogą okazać się lepszym rozwiązaniem niż płatna generacja muzyki. Porównuję faktyczne warunki.

---

# Efekty dźwiękowe budują miejsce, zanim zacznę je opisywać

Odbiorca może usłyszeć deszcz albo kubek stawiany na drewnianym stole, zanim dowie się czegokolwiek o marce.

Na szkoleniu wygenerowano cztery osobne efekty:

| Efekt                      | Wygenerowana długość | Podany koszt | Zastosowanie na osi czasu |
| -------------------------- | -------------------: | -----------: | ------------------------- |
| Delikatny deszcz           |                 10 s |    0,030 USD | Atmosfera otwarcia        |
| Nalewanie kawy             |                  4 s |    0,012 USD | Pokazanie produktu        |
| Szelest papierowej torebki |                  2 s |    0,006 USD | Ujęcie etykiety           |
| Stuknięcie kubka o drewno  |                  1 s |    0,003 USD | Plansza końcowa           |

Łączny koszt wyniósł 0,051 USD. Istotną decyzją produkcyjną było oddzielne przygotowanie efektów, dzięki czemu mogę je umieszczać, regulować ich poziom, przycinać lub usuwać bez ponownego generowania obrazu.

Dobry prompt efektu dźwiękowego opisuje zdarzenie i perspektywę akustyczną, a nie całą filmową scenę.

```text
A single ceramic cup gently placed on a wooden table.
Close, dry recording. No voices, music or additional impacts.
```

Podczas odsłuchu zwracam uwagę na przypadkową muzykę, niechciane głosy, nagłe zakończenia i nienaturalny pogłos.

---

# Miks dźwięku - odbiorca nie powinien walczyć z muzyką

Narracja, dialog, muzyka i efekty wymagają niezależnych poziomów głośności.

Ściszenie muzyki przez cały film działa, ale może pozostawić podkład niepotrzebnie cichy podczas przerw w mowie. Bardziej elastycznym rozwiązaniem jest ducking.

```text
GŁOS ---------------------------> FINALNY MIKS
   |                                ^
   v                                |
STEROWANIE SIDECHAIN                |
   |                                |
   v                                |
MUZYKA ---> KONTROLOWANE ŚCISZENIE --+
```

Kiedy pojawia się mowa, kompresor sidechain obniża poziom muzyki. Kiedy mowa ustaje, muzyka stopniowo wraca do poprzedniego poziomu.

Na szkoleniu zaprezentowano filtr FFmpeg `sidechaincompress` z progiem 0,03, współczynnikiem ratio 8, czasem attack 20 ms i release 400 ms.

Poniżej zaadaptowany przykład dla wcześniej zsynchronizowanej ścieżki narracji i muzyki. Narracja zostaje rozdzielona tak, żeby mogła sterować kompresorem, a jednocześnie pozostać częścią wynikowego miksu.

```bash
ffmpeg -i voice.wav -i music.wav \
  -filter_complex "[0:a]asplit=2[voice][key];\
[1:a][key]sidechaincompress=threshold=0.03:ratio=8:attack=20:release=400[bed];\
[voice][bed]amix=inputs=2:duration=first:normalize=0[mix]" \
  -map "[mix]" -c:a pcm_s24le mix.wav
```

Rzeczywiste tłumienie zależy od poziomów sygnałów i ustawień kompresora. Nie zakładam, że skopiowanie tych parametrów zawsze da określoną redukcję w decybelach. Odsłuchuję całość i sprawdzam, czy nie ma przesterowania.

## LUFS, True Peak i normalizacja

To różne pomiary.

| Pomiar          | Do czego go wykorzystuję                                    |
| --------------- | ----------------------------------------------------------- |
| Integrated LUFS | Postrzegana głośność całego materiału                       |
| dBTP            | Szacowany rzeczywisty szczyt odtworzonego przebiegu sygnału |
| RMS             | Energia sygnału w określonym oknie pomiarowym               |

W demonstracji przyjęto cel dla wideo społecznościowego w okolicach -14 LUFS i True Peak poniżej -1 dBTP. Surowy miks miał -18,4 LUFS. Po normalizacji wynik wynosił -14,3 LUFS. Szczyt po kodowaniu AAC osiągnął -0,6 dBTP. Pokazuje to, dlaczego potrzebuję ponownego pomiaru po kodowaniu, zamiast zakładać, że docelowy poziom szczytowy został zachowany po kompresji.

Wartość -14 LUFS jest celem produkcyjnym dla tego zastosowania, a nie referencją emisyjną EBU R128 ani uniwersalnym wymaganiem platform.

Mogę sprawdzić wyeksportowany plik przy pomocy FFmpeg:

```bash
ffmpeg -hide_banner -i short-pl.mp4 -vn \
  -af ebur128=peak=true -f null -
```

Wstępny przebieg normalizacji:

```bash
ffmpeg -i mix.wav -af loudnorm=I=-14:TP=-1.5:LRA=11 \
  -ar 48000 normalized.wav
```

Jeśli zależy mi na precyzyjnej powtarzalności, wykorzystuję zmierzone wartości w dwuprzebiegowym procesie normalizacji głośności, koduję materiał końcowy i mierzę ponownie właśnie ten plik. Dodatkowy margines szczytowy w przykładzie jest adaptacją, a nie gwarancją, że kodek nie spowoduje przekroczenia wartości docelowej.

**Waliduję plik, który otrzyma odbiorca, a nie jedynie pośredni plik WAV.**

---

# Podcasty - transkrypcja może stać się interfejsem do edycji

Te same elementy sprawdzają się również poza krótkimi materiałami wideo.

Na szkoleniu opisano cztery przydatne zastosowania: czyszczenie nagranej mowy, edycję poprzez transkrypcję, generowanie syntetycznych rozmów na podstawie dokumentów oraz przekształcanie odcinków w podsumowania i krótkie klipy.

```text
NAGRANY ODCINEK
       |
       v
CZYSZCZENIE AUDIO + TRANSKRYPCJA
       |
       +--> EDYCJA PRZEZ TRANSKRYPCJĘ
       +--> ROZDZIAŁY I OPIS
       +--> CYTATY I KRÓTKIE KLIPY
       |
       v
KONTROLA Z ORYGINALNYM NAGRANIEM
```

Narzędzia takie jak Adobe Podcast Enhance i Descript mogą pomóc przy usuwaniu szumu, pogłosu i edycji. NotebookLM Audio Overview reprezentuje inną kategorię: syntetyczni prezenterzy omawiają dostarczone dokumenty.

Rozróżniam czyszczenie prawdziwego wywiadu od generowania rozmowy, która nigdy się nie odbyła. Jeżeli głosy należą do syntetycznych rozmówców, słuchacz powinien mieć świadomość tej różnicy. Sprawdzam twierdzenia i cytaty w dokumentach źródłowych, zanim potraktuję wygenerowaną dyskusję jako materiał edukacyjny.

---

# Cyfrowi prezenterzy - co właściwie tworzę?

Awatar nie jest jedną konkretną technologią. Konsekwencje prawne i bezpieczeństwa zależą od tego, czyjej twarzy i czyjego głosu używam.

| Kategoria                       | Źródło tożsamości                                       | Główna kwestia                                                           |
| ------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------ |
| Digital twin (cyfrowy bliźniak) | Nagrania prawdziwej osoby                               | Wyraźna autoryzacja i kontrola dalszego wykorzystania                    |
| Photo avatar                    | Dostarczony obraz i mowa                                | Prawa do obrazu i audio                                                  |
| Awatar biblioteczny             | Licencjonowany prezenter udostępniony przez usługę      | Zakres licencji platformy                                                |
| Fikcyjna postać                 | Wygenerowana twarz i syntetyczny głos                   | Transparentność i możliwe podobieństwo do prawdziwych osób               |
| Live avatar                     | Interaktywny prezenter działający w czasie rzeczywistym | Uwierzytelnianie, prywatność i mechanizmy kontroli w czasie rzeczywistym |

Prezentacja zestawia te uzasadnione zastosowania z podszywaniem się pod osobę bez autoryzacji. Nieautoryzowane podszywanie się jest istotnym scenariuszem nadużycia, ale sama zgoda nie rozstrzyga, czy materiał spełnia definicję deepfake'u z AI Act.

Ola jest przykładem fikcyjnej postaci. Produkcja rozpoczyna się od karty postaci, następnie powstaje zatwierdzona klatka startowa, a na końcu animowana wypowiedź. W przykładzie nie ma zidentyfikowanej prawdziwej baristki, której wizerunek celowo sklonowano.

Wynik nadal wygląda jak człowiek polecający produkt. Powstaje więc problem transparentności, jeżeli odbiorcy potraktują to jako autentyczną rekomendację.

## Gdzie wykorzystałbym awatar

Cykliczne szkolenia wewnętrzne, wielojęzyczne wyjaśnienia procedur, często aktualizowane materiały onboardingowe i prototypowe filmy są rozsądnymi zastosowaniami.

Znacznie ostrożniej podchodzę do komunikacji kryzysowej, wypowiedzi kierownictwa, przeprosin, wrażliwych decyzji i rzekomych opinii klientów. W tych sytuacjach ważne jest zaufanie do rzeczywistego zaangażowania człowieka, a nie tylko sprawne przekazanie informacji.

Nie używałbym syntetycznego prezentera do stworzenia fałszywego dowodu, że prawdziwy klient poleca produkt.

---

# Platforma awatarów jest systemem bezpieczeństwa tożsamości

Z perspektywy cyberbezpieczeństwa cyfrowy bliźniak członka kierownictwa jest wrażliwym zasobem produkcyjnym. Przejęcie konta może zmienić legalne narzędzie komunikacyjne w kanał podszywania się pod tę osobę.

Pytania dotyczące wyboru dostawcy przedstawione podczas szkolenia przekładam na mapę mechanizmów kontroli:

| Obszar                    | Mechanizm, który chcę zweryfikować                                          |
| ------------------------- | --------------------------------------------------------------------------- |
| Rejestracja postaci       | Weryfikacja tożsamości i udokumentowana autoryzacja osoby                   |
| Dostęp                    | Dostęp oparty na rolach, SSO i ograniczone uprawnienia do generowania       |
| Akceptacja                | Kontrola scenariuszy przed generowaniem wrażliwych komunikatów              |
| Audyt                     | Logi pokazujące, kto, co i kiedy wygenerował                                |
| Przechowywanie            | Szyfrowanie, lokalizacja danych, retencja i zobowiązania dotyczące usuwania |
| Wykorzystanie do treningu | Umowne ograniczenia wykorzystania nagrań do treningu modeli dostawcy        |
| Pochodzenie treści        | Dostępne mechanizmy oznaczania, watermarkingu i Content Credentials         |
| Zakończenie współpracy    | Usunięcie nagrań źródłowych, modeli pochodnych oraz potwierdzenie usunięcia |

FAQ dostawcy nie zastępuje egzekwowalnych warunków umowy.

## Zgoda powinna być na tyle konkretna, żeby można było ją egzekwować

Zgoda na nagranie pracownika w filmie szkoleniowym nie jest automatycznie zgodą na tworzenie nieograniczonej syntetycznej wersji tego pracownika.

Dokumentacja zgody i autoryzacji powinna obejmować:

```yaml
subject: identified_person
permitted_techniques:
  - video_avatar
  - voice_clone
purpose: internal_training
channels: [intranet, lms]
languages: [pl, en, de]
validity_months: 24
script_approval: required
prohibited_contexts:
  - political_endorsement
  - personal_testimonials
  - crisis_statements
revocation_process: documented
retention_and_deletion: contractually_defined
ai_disclosure: required_for_this_workflow
consent_evidence: signed_record_or_verified_recording
```

To checklista planistyczna w YAML, a nie umowa prawna. Na szkoleniu omawiano również wynagrodzenie, miejsce przetwarzania danych i prawa po zakończeniu współpracy. Przed rejestracją awatara zadbałbym o weryfikację rzeczywistej umowy i podstawy przetwarzania danych osobowych.

Organizacja powinna mieć techniczną możliwość zatrzymania generowania, gdy autoryzacja wygaśnie lub zostanie wycofana. Pisemna obietnica ma ograniczoną wartość, jeśli model pozostaje dostępny bezterminowo.

---

# Prawa, zgoda i transparentność to osobne pytania

Krótki film może podlegać kilku niezależnym obszarom regulacji prawnych.

W prezentacji wskazano następujące kategorie w kontekście polskim i unijnym:

| Obszar                              | Odniesienie prawne omawiane podczas szkolenia                                                                      |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Wizerunek                           | Art. 81 ustawy o prawie autorskim i prawach pokrewnych                                                             |
| Głos                                | Ochrona dóbr osobistych na podstawie art. 23 i 24 Kodeksu cywilnego                                                |
| Artystyczne wykonanie               | Prawa artystów wykonawców, w tym art. 85 i 86 ustawy o prawie autorskim i prawach pokrewnych                       |
| Dane biometryczne                   | RODO, w szczególności art. 9 przy przetwarzaniu danych biometrycznych w celu jednoznacznego zidentyfikowania osoby |
| Muzyka i nagrania dźwiękowe         | Prawo autorskie, prawa pokrewne i właściwe warunki licencyjne                                                      |
| Oznaczanie materiałów syntetycznych | AI Act, w szczególności art. 3 pkt 60 i art. 50                                                                    |

Te odniesienia stanowią mapę tematów ze szkolenia, a nie rozstrzygnięcie, że każdy przepis ma zastosowanie do każdego filmu. Nie każde nagranie głosu lub zdjęcie stanowi dane biometryczne szczególnej kategorii. Znaczenie ma konkretny cel i sposób techniczny przetwarzania.

## Co sprawia, że materiał jest deepfake'em?

Na szkoleniu wyjaśniono definicję z AI Act poprzez trzy łącznie występujące elementy:

```text
OBRAZ / AUDIO / WIDEO WYGENEROWANE LUB ZMIENIONE PRZEZ AI
                       +
PODOBIEŃSTWO DO ISTNIEJĄCEJ OSOBY, PRZEDMIOTU,
MIEJSCA, PODMIOTU LUB ZDARZENIA
                       +
FAŁSZYWY POZÓR AUTENTYCZNOŚCI LUB PRAWDZIWOŚCI
                       |
                       v
             DEEPFAKE W ROZUMIENIU AI ACT
```

Rzeczywista ocena zależy od definicji prawnej i kontekstu. Fikcyjna syntetyczna postać nie staje się automatycznie deepfake'em w rozumieniu rozporządzenia tylko dlatego, że wygląda realistycznie.

Podobnie zgoda prawdziwej osoby nie znosi automatycznie obowiązku oznaczenia, jeśli ten ma zastosowanie.

## Oznaczanie przez dostawcę i ujawnienie przez podmiot stosujący AI

Prezentacja omawia art. 50 AI Act poprzez dwie osobne odpowiedzialności: oznaczanie w formacie nadającym się do odczytu maszynowego przez dostawców odpowiednich systemów generujących treści syntetyczne oraz ujawnianie deepfake'ów przez podmioty stosujące takie systemy. Jako ogólną datę rozpoczęcia stosowania wymogów transparentności wskazuje 2 sierpnia 2026 r. Omawia również konkretne przepisy przejściowe i sposób traktowania dzieł artystycznych lub fikcyjnych.

Daty i zmieniające się odniesienia legislacyjne ze slajdów traktuję jako historyczne informacje szkoleniowe, a nie niezależnie zweryfikowany aktualny stan prawa. Zanim oprę na nich rzeczywistą decyzję dotyczącą zgodności, sprawdzam tekst skonsolidowany rozporządzenia, przepisy przejściowe, właściwe wytyczne i ewentualne wyjątki.

Przydatne źródła pierwotne do takiej weryfikacji:

- [Rozporządzenie (UE) 2024/1689 (AI Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Rozporządzenie (UE) 2016/679 (RODO)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

Platforma może też nakładać własne zasady, niezależne od obowiązków ustawowych. Podczas sesji omówiono mechanizmy oznaczania realistycznych treści syntetycznych w YouTube i TikToku. Przy przesyłaniu materiału sprawdzam aktualne zasady publikacji konkretnej platformy.

W fikcyjnej kampanii kawy wybrano oznaczenie AI widoczne przez cały film, informację na planszy końcowej o fikcyjnym charakterze marki oraz ujawnienie wykorzystania AI w szczegółach publikacji.

---

# C2PA - pochodzenie treści to nie to samo co prawda

Najciekawszy eksperyment dotyczący pochodzenia treści w prezentacji nie dotyczy skuteczności detekcji. Dotyczy tego, co stało się z oryginalnymi metadanymi podczas zwykłej produkcji.

Oryginalny klip Veo zawierał podpisany manifest C2PA, wskazujący Google jako podpisującego i dokumentujący generatywne utworzenie materiału oraz zastosowanie znaku wodnego SynthID.

Po montażu przy pomocy FFmpeg końcowy short nie zawierał już oryginalnego manifestu C2PA.

```text
ORYGINALNY WYGENEROWANY KLIP
   |-- podpisany manifest C2PA
   |-- osadzony znak wodny (według manifestu)
   |
   v
PRZYCIĘCIE + KOMPOZYCJA + PONOWNE KODOWANIE
   |
   v
KOŃCOWY FILM
   |-- brak oryginalnego manifestu C2PA w przykładzie szkoleniowym
   |-- brak manifestu nie rozstrzyga o zachowaniu znaku wodnego
   |-- widoczne oznaczenie zachowane w pikselach obrazu
```

Nie chodzi o to, że każda edycja musi niszczyć wszystkie informacje o pochodzeniu materiału. Edytor obsługujący takie informacje może zachować manifest lub utworzyć nowy. Inne procesy mogą go usunąć.

Osadzony znak wodny także różni się od podpisanego manifestu. Na szkoleniu opisano SynthID jako sygnał osadzony w treści i projektowany z myślą o odporności na pewne modyfikacje. Nie zakładam, że przetrwał określoną edycję, jeśli tego nie sprawdziłem.

Poprawny podpis może potwierdzić określone deklaracje i elementy łańcucha pochodzenia. Nie dowodzi jednak, że zdarzenie przedstawione w filmie faktycznie miało miejsce.

Tam, gdzie to uzasadnione, zachowuję oryginalne zasoby i manifesty oraz prowadzę osobną dokumentację projektu. Widoczne oznaczenie pozostaje ważne, ponieważ odbiorca może nigdy nie zajrzeć do metadanych.

---

# Deepfake - weryfikuję prośbę, a nie twarz

W prezentacji omówiono oszustwa płatnicze wspomagane AI, podszywanie się pod bliskich w nagłych sytuacjach i fałszywe reklamy inwestycyjne. Jeden z przykładów dotyczy pracownika Arup w Hongkongu, który w 2024 r. autoryzował przelewy po fałszywym spotkaniu wideo.

Najważniejszy wniosek z perspektywy bezpieczeństwa jest taki, że samo połączenie wideo nie powinno być traktowane jako wystarczające uwierzytelnienie transakcji finansowej.

```text
NIEOCZEKIWANA PROŚBA O PIENIĄDZE, DANE LUB DOSTĘP
                      |
                      v
CZY PROŚBA PASUJE DO AUTORYZOWANEGO PROCESU?
                      |
                      v
WERYFIKACJA OSOBNYM, ZAUFANYM KANAŁEM
                      |
                      v
WYMAGANE AKCEPTACJE / KONTROLE TRANSAKCJI
                      |
              +-------+-------+
              |               |
         POTWIERDZONO    NIEPOTWIERDZONE
              |               |
              v               v
      ZWYKŁA PROCEDURA  STOP + ESKALACJA
```

Korzystam ze znanego wcześniej numeru kontaktowego, a nie numeru podanego w podejrzanej wiadomości. Przelewy wysokiego ryzyka wymagają odpowiedniej niezależnej akceptacji. Sztuczną presję czasu i prośby o zachowanie tajemnicy traktuję jako powody do dodatkowej kontroli.

Przy weryfikacji w rodzinie lub organizacji może pomóc wcześniej uzgodniona dodatkowa metoda, ale sekret wielokrotnego użytku nie zastępuje autoryzacji transakcji i niezależnej weryfikacji.

Anomalie wizualne lub dźwiękowe mogą wzmacniać podejrzenia. Automatyczne detektory również mogą dawać wyniki fałszywie dodatnie i fałszywie ujemne. Mój proces bezpieczeństwa musi działać nawet wtedy, kiedy podszywanie się wygląda i brzmi przekonująco.

W kontekście polskich oszustw inwestycyjnych na szkoleniu wskazano [serwis zgłaszania incydentów CERT Polska](https://incydent.cert.pl/) oraz usługę Bezpiecznie w sieci w mObywatelu.

**Przekonująca twarz lub znajomy głos nie są mechanizmem autoryzacji.**

---

# Koszty produkcji - liczę również odrzucone generacje

Na szkoleniu podano koszt 4,95 USD za 14 wywołań API wykonanych podczas produkcji wideo i eksperymentów. W tej kwocie nie uwzględniono obrazów wygenerowanych wcześniej, podczas sesji 5.

| Kategoria zasobu                  |                     Podany wydatek lub stawka |
| --------------------------------- | --------------------------------------------: |
| Eksperymenty Kling dla ujęć A i C |                                 2 x 0,903 USD |
| Porównanie Seedance               |                                     0,972 USD |
| Dialog Veo                        |                                     0,598 USD |
| Dwie nowe klatki startowe         |                                 2 x 0,039 USD |
| Lektor PL i EN                    |                           Około 2 x 0,135 USD |
| Dodatkowa próba lektora           |                               Około 0,135 USD |
| Muzyka                            |                                     1,046 USD |
| Cztery efekty dźwiękowe           |                                     0,051 USD |
| Lokalna transkrypcja i montaż     | Brak dodatkowej opłaty za generację przez API |

Zaokrąglone pozycje w przybliżeniu odtwarzają podany wydatek. Oryginalny manifest byłby źródłem dokładnych opłat.

Według prezentacji około 68% wydatków przypadło na cztery generacje wideo, a 21% na muzykę.

Interesuje mnie koszt zaakceptowanego rezultatu, a nie tylko reklamowana cena jednej generacji. Tani model wymagający wielu nieudanych prób może w ostatecznym rozrachunku kosztować więcej.

## Mój rejestr źródeł

Dokumentacja produkcji powinna zawierać tyle informacji, żebym później mógł odpowiedzieć na pytanie, skąd pochodził zasób, ile kosztował i dlaczego można było go wykorzystać.

```yaml
asset_id: shot-D
asset_type: synthetic_dialogue_video
source: references/ola-start.png
provider: Leonardo
model: Veo 3.1 Lite
generated_on: "2026-10-14"
reported_cost_usd: 0.598
generated_duration_s: 8
selected_duration_s: 6
identity: fictional_character
prompt_file: prompts/shot-D.txt
license_evidence: to_be_verified_and_archived
original_manifest: retain_if_available
review:
  unexpected_transition: removed_in_edit
  pronunciation: verify_against_script
  disclosure: required_by_project_brief
  approval: pending
```

Ten przykład adaptuje dane generacji ze szkolenia, pozostawiając dowody licencyjne i akceptację jako kwestie nierozstrzygnięte. Nie oznaczyłbym licencji jako zweryfikowanej tylko dlatego, że znam dostawcę i rodzaj subskrypcji.

Przy prawdziwych projektach zachowuję plan i warunki obowiązujące w momencie generowania, prompt, pliki źródłowe, koszty, wynik kontroli i identyfikator zasobu. Rozróżniam również prawo do komercyjnego wykorzystania muzyki od ewentualnego prawa do wyłączności lub rejestracji jej w systemach Content ID.

---

# Katalog produkcyjny do ponownego wykorzystania

Szkolenie zawiera starter pack z oddzielnym briefem, scenariuszem, listą ujęć, rejestrem źródeł i checklistą publikacji. Własną implementację uporządkowałbym w następujący sposób:

```text
video-project/
├── brief-video.md
├── brand.md
├── script.md
├── shotlist.csv
├── references/
│   ├── packshot.png
│   └── character-sheet.png
├── prompts/
├── assets/
│   ├── original/
│   ├── video/
│   ├── voice/
│   ├── music/
│   └── effects/
├── captions/
│   ├── transcript.json
│   ├── short-pl.srt
│   └── short-en.srt
├── manifest.json
├── sources.md
├── review.md
├── scripts/
│   ├── transcribe.py
│   └── render.py
└── out/
    ├── short-pl.mp4
    ├── short-en.mp4
    └── loudness.json
```

Proces oparty na kodzie to opcjonalne podejście do produkcji. Nie muszę pisać agenta, żeby stworzyć pierwszy film.

Kiedy automatyzuję proces, chcę mieć jedną nadrzędną oś czasu, jawnie zatwierdzone referencje, walidację każdego zasobu, budżet generowania egzekwowany poza promptem, ograniczoną liczbę ponowień i etap akceptacji publikacji.

Agent nie powinien publikować pliku tylko dlatego, że renderowanie się powiodło.

---

# Ćwiczenie praktyczne - jeden short, dwie wersje językowe

Chcę wziąć zatwierdzony produkt lub temat edukacyjny i zamienić go w film trwający 30-45 sekund.

Ćwiczenie źródłowe wymaga pionowego pliku MP4, napisów, listy zasobów i dokumentacji kontroli jakości. Rozszerzam je do procesu dwujęzycznego, żeby przećwiczyć problemy lokalizacji omawiane podczas sesji.

## Mój proces

Najpierw definiuję jeden przekaz i grupę odbiorców. Przygotowuję brief, zatwierdzony scenariusz i storyboard. Planuję około 55-80 słów dla shorta trwającego 30-45 sekund, dostosowując budżet do rzeczywiście zmierzonego czasu mowy.

Następnie decyduję, które dwa lub trzy ujęcia naprawdę wymagają generowanego ruchu. Dla pozostałych korzystam z istniejących nieruchomych obrazów, deterministycznego ruchu kamery i renderowanej planszy końcowej.

Generuję lub nagrywam narrację, wybieram licencjonowaną muzykę i przygotowuję dwa lub trzy odpowiednie efekty dźwiękowe. Transkrybuję audio i poprawiam tekst na podstawie zatwierdzonego scenariusza.

Potem synchronizuję ujęcia, napisy i dźwięk. Eksportuję film 1080 x 1920 z wybraną liczbą klatek na sekundę, sprawdzam zrozumiałość mowy oraz mierzę końcową głośność i wartości szczytowe.

Dla drugiej wersji językowej osobno sprawdzam wymowę marki, synchronizację, napisy, warunki oferty, tekst na grafikach i oznaczenia. Nie zakładam, że oś czasu z pierwszego języka będzie odpowiednia bez zmian.

Na końcu uzupełniam rejestr źródeł, weryfikuję prawa i autoryzację oraz uzyskuję akceptację przed publikacją.

Możliwy jest też wariant bez płatnych API: wykorzystanie istniejących zatwierdzonych obrazów, ruchu kamery w lokalnym edytorze, odpowiednio licencjonowanych zasobów głosowych i muzycznych oraz lokalnej transkrypcji.

## Moja checklista akceptacji

- [ ] Pierwsze trzy sekundy mają jasno określony cel.
- [ ] Przekaz i ewentualna oferta są zgodne z zatwierdzonym briefem.
- [ ] Nie ma niechcianych przejść ani zdublowanych przedmiotów.
- [ ] Produkt, logo i istotny tekst pozostają spójne.
- [ ] Sprawdzono nazwy, daty, liczby i wymowę.
- [ ] Napisy są poprawne i zsynchronizowane.
- [ ] Sprawdzono tempo czytania i strefy bezpieczne.
- [ ] Końcowy zakodowany plik spełnia przyjęte cele głośności i wartości szczytowych.
- [ ] Oznaczenie AI jest widoczne tam, gdzie jest wymagane lub zostało wybrane dla transparentności.
- [ ] Prawa do zasobów dźwiękowych i wizualnych są udokumentowane.
- [ ] Wymagane zgody na wykorzystanie wizerunku i głosu prawdziwych osób są udokumentowane.
- [ ] Rejestr źródeł i końcowa akceptacja są kompletne.

Ćwiczenie nie kończy się wtedy, kiedy film dobrze wygląda w edytorze. Kończy się wtedy, kiedy plik przeznaczony do publikacji przejdzie te kontrole.

---

# Najczęstsze pułapki

- Proszenie generatora wideo o całą reklamę zamiast zaplanowania poszczególnych ujęć.
- Płacenie za generowanie wideo przed sprawdzeniem storyboardu.
- Traktowanie każdego ruchu kamery jako zadania dla generatywnego AI.
- Zakładanie, że poprawna klatka startowa gwarantuje poprawną klatkę końcową.
- Wybieranie efektownego klipu mimo zniekształconych informacji o produkcie.
- Pozwalanie każdemu klipowi na generowanie własnej, niepowiązanej muzyki w tle.
- Pisanie narracji bez budżetu słów i czasu.
- Zakładanie, że znaczniki głosowe działają identycznie w każdym modelu TTS.
- Zastępowanie dialogu bez uwzględnienia widocznego ruchu ust.
- Akceptowanie wyniku ASR tylko ze względu na wysoką pewność modelu.
- Porównywanie WER przy niespójnych zasadach normalizacji.
- Traktowanie napisów jako dosłownej transkrypcji bez ograniczeń czytelności.
- Umieszczanie rabatu lub oznaczenia pod interfejsem platformy.
- Tłumaczenie słów bez lokalizacji dat, wymowy i tekstu na grafikach.
- Normalizowanie pośredniego pliku audio bez kontroli końcowego eksportu AAC.
- Zakładanie, że płatny plan AI rozwiązuje wszystkie kwestie komercyjnych praw do muzyki.
- Traktowanie zgody na nagranie jako zgody na utworzenie cyfrowego bliźniaka.
- Przekonanie, że zgoda automatycznie usuwa obowiązki oznaczania treści syntetycznych.
- Zakładanie, że metadane pochodzenia przetrwają każdą edycję.
- Traktowanie znajomego głosu jako wystarczającej autoryzacji wrażliwej transakcji.
- Pomijanie nieudanych generacji przy obliczaniu budżetu projektu.

---

# Dobre praktyki, które chcę zachować

- Definiować brief i kryteria akceptacji przed jakąkolwiek generacją.
- Używać storyboardów z nieruchomych obrazów do taniej kontroli decyzji wizualnych.
- Oddzielać tożsamość produktu od ruchu, który chcę stworzyć.
- Wykorzystywać deterministyczną edycję tam, gdzie ruch nie wymaga tworzenia nowej zawartości sceny.
- Sprawdzać generowane wideo na całej jego długości.
- Zachowywać narrację, muzykę i efekty jako osobne edytowalne ścieżki.
- Generować spójną wypowiedź i dzielić ją na podstawie sprawdzonych znaczników czasu.
- Walidować krytyczne nazwy i liczby w zatwierdzonych źródłach.
- Sprawdzać tempo czytania napisów i rzeczywisty interfejs publikacji.
- Traktować każdą wersję językową jako osobno weryfikowany materiał.
- Mierzyć końcowe zakodowane audio i pozostawiać odpowiedni margines wartości szczytowych.
- Dokumentować warunki dostawców, pochodzenie zasobów i koszty generowania.
- Chronić dostęp do awatarów i modeli głosu prawdziwych osób jako wrażliwe uprawnienie.
- Weryfikować prośby wysokiego ryzyka za pomocą niezależnego kanału.
- Zachować akceptację człowieka jako rzeczywisty mechanizm kontroli, z możliwością odrzucenia publikacji.

---

# Mój skrót myślowy

Zanim zacznę produkować kolejny film z AI, chcę zadać sobie sześć pytań:

```text
1. CO CHCĘ PRZEKAZAĆ?
       jeden przekaz, zatwierdzony scenariusz, czas

2. CO MUSI POZOSTAĆ BEZ ZMIAN?
       tożsamość, produkt, logo, deklaracje

3. CO NAPRAWDĘ WYMAGA GENERATYWNEGO RUCHU?
       akcja wewnątrz sceny vs zwykły ruch kamery

4. CO ODBIORCA MUSI USŁYSZEĆ I PRZECZYTAĆ?
       wyraźna mowa, poprawione napisy, kontrolowany dźwięk

5. KOGO LUB CO REPREZENTUJĘ?
       prawa, tożsamość, autoryzacja, transparentność

6. JAKIE MAM DOWODY PRZED PUBLIKACJĄ?
       kontrola pliku, źródła, koszty, zgody, akceptacja
```

To ten sam model mentalny, którego używałem przy generowaniu obrazów, rozszerzony o czas, dźwięk i tożsamość.

Model może stworzyć ruch, mowę lub muzykę. Nie może jednak na nowo definiować tego, czym jest produkt, co obiecuje marka ani na co zezwolił prawdziwy człowiek.

---

# Jedno zdanie, które chcę zapamiętać

**Dobre wideo AI nie jest jedną efektowną generacją. To ciąg kontrolowanych decyzji o tym, co się porusza, co musi pozostać zgodne z prawdą, co słyszy odbiorca i co potrafię zweryfikować przed publikacją.**

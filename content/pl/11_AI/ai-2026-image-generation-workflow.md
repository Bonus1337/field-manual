---
id: ai-2026-image-generation-workflow
title: "Grafika AI bez zgadywania - od briefu do gotowego obrazu"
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
    "image-generation",
    "prompt-engineering",
    "visual-brief",
    "image-editing",
    "inpainting",
    "outpainting",
    "reference-images",
    "brand-consistency",
    "comfyui",
    "ai-agents",
    "mcp",
    "content-credentials",
    "c2pa",
    "ai-act",
    "copyright",
    "human-in-the-loop",
  ]
difficulty: medium
shortDescription: "Praktyczne podejście do tworzenia grafiki z AI: brief, referencje, kompozycja i światło, edycja bez niszczenia reszty kadru, spójne kampanie, automatyzacja agentowa, kontrola kosztów, przygotowanie do druku i bezpieczna publikacja."
updatedAt: "2026-11-02"
---

# Grafika AI bez zgadywania - od briefu do gotowego obrazu

## Po co robię tę notatkę

W generowaniu grafiki jest pewna pułapka, w którą bardzo łatwo wpaść.

Wpisuję do modelu: _„Zrób mi profesjonalną reklamę kawy”_. Dostaję ładny obraz. Patrzę na niego i myślę, że prawie o to chodziło. Więc poprawiam. Potem jeszcze raz. I jeszcze raz. Po kilkunastu próbach obraz nadal jest ładny, ale opakowanie ma inne logo, etykieta zawiera nieistniejący tekst, a na pionowej wersji reklamy nie ma miejsca na nagłówek.

Problem niekoniecznie leży w słabym modelu.

**Problem polega na tym, że nie powiedziałem mu, jakie decyzje może podjąć sam, a czego absolutnie nie powinien ruszać.**

Chcę traktować generowanie grafiki nie jako losowanie atrakcyjnych obrazków, ale jako proces projektowy. Taki, w którym umiem zaplanować wynik, zachować spójność między kolejnymi plikami, rozpoznać błędy, poprawić pojedynczy detal i przygotować plik do publikacji.

W praktyce oznacza to zrozumienie kilku rzeczy:

- czym różni się brief wizualny od promptu,
- dlaczego obraz referencyjny często daje więcej niż dodatkowe trzy akapity opisu,
- jak sterować kadrem, perspektywą, światłem i głębią ostrości,
- kiedy ponownie generować obraz, a kiedy edytować tylko jego fragment,
- jak utrzymać jeden produkt, jedną postać i jeden styl w wielu formatach,
- jak kontrolować agentów korzystających z generatorów przez API,
- jak nie popsuć projektu podczas eksportu lub przygotowania do druku,
- co sprawdzić przed wykorzystaniem materiału w reklamie.

**Mój mental model: model generuje piksele, ale to człowiek definiuje, jaki rezultat jest poprawny.**

---

# Najpierw proces, potem obraz

Wyobraźmy sobie małą palarnię kawy. Firma ma gotowe opakowanie i chce przygotować jesienną kampanię: baner na stronę, post na Instagram i relację. Wszystkie trzy materiały mają pokazywać _ten sam produkt_, a nie trzy podobne paczki wymyślone przez model.

Najprostsza ścieżka wygląda tak:

```text
POTRZEBA / CEL
     |
     v
BRIEF WIZUALNY
     |
     v
REFERENCJE PRODUKTU I MARKI
     |
     v
PROMPT GRAFICZNY
     |
     v
GENEROWANIE WARIANTÓW
     |
     v
WYBÓR + EDYCJA
     |
     v
SKŁAD TEKSTU I KONTROLA
     |
     v
EKSPORT + PUBLIKACJA
```

Generowanie jest tutaj tylko jednym z etapów. Zwykle największe oszczędności osiągam _przed_ pierwszym wywołaniem modelu: gdy mam ustalone wymagania oraz materiały odniesienia.

Jeśli nie wiem, jak ma wyglądać poprawny wynik, nie mam też podstaw, żeby go ocenić. Mogę jedynie stwierdzić, czy mi się podoba.

A to dwie zupełnie różne rzeczy.

## Brief to nie prompt

**Brief** opisuje potrzebę i ograniczenia projektu. **Prompt** tłumaczy je na język konkretnej sceny i obrazu.

Brief odpowiada na pytania: _po co, dla kogo, gdzie to trafi, co musi być i czego nie wolno zmieniać?_

Prompt odpowiada: _co ma być widoczne, gdzie ma stać kamera, skąd pada światło, jak są ustawione obiekty i jaki ma być efekt wizualny?_

Przykład prostego pliku `brief.md`:

```yaml
projekt: jesienna_kampania_kawy
cel: promocja limitowanej edycji w sklepie online
odbiorca: osoby kupujace kawe specialty do domu
kanaly:
  - strona: "16:9"
  - instagram_post: "4:5"
  - instagram_story: "9:16"
produkt:
  nazwa: "Palarnia Żuraw - Etiopia Guji"
  referencja: "references/packshot.png"
marka:
  primary: "#1F3D36"
  secondary: "#F2E8D5"
  accent: "#C56B3A"
nastroj: "spokojny, mglisty, jesienny poranek"
musi_byc:
  - oryginalne opakowanie i etykieta
  - czytelna nazwa produktu
  - wolna przestrzen na naglowek
nie_moze_byc:
  - zmiany logo i gramatury
  - dopisanych parametrow produktu
  - cudzych logotypow
teksty:
  naglowek: "JESIENNA EDYCJA"
  podtytul: "ETIOPIA GUJI · ŚWIEŻO PALONA"
akceptacja: "wlasciciel projektu przed publikacja"
```

Widać tu bardzo ważny podział. Kolor opakowania, nazwa, etykieta i logo są _stałe_. Tło, pora dnia, rekwizyty, ujęcie i proporcje mogą się zmieniać.

To nie jest kosmetyczna różnica. To fundament spójnej kampanii.

---

# Co model dopowie, jeśli zostawię mu zbyt dużo swobody

Wystarczy krótki prompt:

```text
Coffee advertisement.
```

Co dostanę? Najpewniej jakiś obraz związany z kawą. Nie wiem jednak, czy będzie to kawiarnia, filiżanka, paczka ziaren, ilustracja czy reklama zupełnie nieistniejącej marki.

Dodam kilka słów:

```text
A bag of specialty coffee on a wooden table in a cozy cafe,
autumn mood, professional product photography.
```

Jest lepiej, ale nadal nie określiłem produktu. Model może więc wymyślić markę, gramaturę, kraj pochodzenia, skład czy slogan. Może nawet wpisać na etykiecie tekst, który miał być tylko informacją o kroju pisma, np. `sans serif`.

**Grafika może wyglądać przekonująco i jednocześnie przedstawiać nieprawdziwe dane.**

To szczególnie niebezpieczne przy produktach. Ładne opakowanie nie oznacza wiernego opakowania.

Dlatego ważne są dwa mechanizmy:

1. Dostarczam _rzeczywisty_ packshot lub etykietę jako referencję.
2. Wyraźnie wskazuję, które elementy mają pozostać niezmienne.

Jeśli liczy się bezbłędna typografia, cena, warunki promocji lub tekst prawny, bezpieczniej jest dodać te elementy później w edytorze albo kodzie niż polegać wyłącznie na literach wygenerowanych jako piksele.

---

# Anatomia dobrego promptu graficznego

Nie potrzebuję magicznej formuły złożonej z `masterpiece, 8k, ultra quality`.

Wolę potraktować prompt jak krótkie zlecenie dla fotografa. Fotograf też nie będzie wiedział, co zrobić, jeśli powiem tylko „ma być profesjonalnie”. Muszę mu opisać scenę.

Praktyczny prompt rozbijam na **siedem pól oraz krótkie ograniczenia**:

| Pole         | Co kontroluje                             | Przykład                                        |
| ------------ | ----------------------------------------- | ----------------------------------------------- |
| Obiekt       | Co dokładnie ma być pokazane i zachowane  | Paczka kawy ze zdjęcia referencyjnego           |
| Scena        | Otoczenie i rekwizyty                     | Dębowy stół przy oknie, październikowy poranek  |
| Kompozycja   | Rozmieszczenie elementów                  | Produkt w lewej 1/3, wolna przestrzeń po prawej |
| Kamera       | Kąt, ogniskowa i przysłona                | `eye level, 50 mm, f/2.8`                       |
| Światło      | Skąd pada, jaka jest jego twardość        | Miękkie światło z okna z lewej strony           |
| Styl i kolor | Medium, nastrój, paleta                   | Fotografia naturalna, zieleń, krem, miedź       |
| Tekst        | Dokładne brzmienie, umiejscowienie i krój | `"JESIENNA EDYCJA"` w prawej części             |
| Ograniczenia | Czego nie dodawać lub nie zmieniać        | Bez dodatkowych napisów; etykieta bez zmian     |

Kolejność służy przede wszystkim **mojej czytelności i łatwości iterowania**. Nie muszę wierzyć, że samo przestawienie akapitów magicznie poprawia jakość modelu.

## Przykład kompletnego promptu

```text
Lifestyle product photograph for an autumn campaign of a Polish
specialty coffee roastery.

Subject: Use the exact coffee pouch from reference image 1.
Preserve the pouch shape, logo, label layout, product name,
all letters, and colors as in the reference.

Setting: A light oak table by a window on a misty October morning.
Place a white ceramic V60 dripper and a glass server next to the pouch.
Add a few dry maple leaves as subtle props.

Composition: The pouch stands upright in the left third of the image,
facing the camera. Leave the right half calm and uncluttered as
negative space for a headline.

Camera: Eye level, 50 mm lens, f/2.8, shallow depth of field,
focus on the product label.

Lighting: Soft diffused daylight coming from the window on the left,
gentle shadows and warm highlights.

Color palette: Bottle green, cream, copper, natural oak.
Style: Realistic, natural, unretouched product photography.

Do not invent new branding, packaging details or product claims.
Do not add any text outside the original label.
```

Celowo nie dodaję tutaj nagłówka. Zostawiam na niego _negative space_, żeby później móc nałożyć prawidłowy tekst i zmieniać go bez ponownego generowania całego zdjęcia.

Zauważam też, że zamiast pisać „profesjonalne zdjęcie”, podałem parametry, które opisują spodziewany wygląd.

## Dlaczego angielski często bywa praktyczny

Wiele modeli bardzo dobrze rozumie angielskie nazwy fotograficzne i precyzyjne konstrukcje przestrzenne. Prompt po angielsku może też mieć inną, czasami korzystniejszą tokenizację niż odpowiednik po polsku.

Nie jest to jednak uniwersalne prawo. Liczba tokenów i jakość zależą od tokenizera oraz modelu; nie ma sensu zakładać stałego przelicznika dla każdego języka. Jeśli projekt zawiera polskie napisy, sprawdzam je znak po znaku niezależnie od języka promptu.

**Dobrą praktyką jest używanie języka, w którym konkretny model najlepiej wykonuje dane zadanie, a nie kurczowe trzymanie się jednej reguły.**

---

# Kompozycja - gdzie ma patrzeć odbiorca

Wygenerowanie pięknego obrazu nie wystarczy, jeśli najważniejszy produkt jest w przypadkowym miejscu.

Kompozycja decyduje, co użytkownik zauważy najpierw i czy materiał w ogóle będzie nadawał się do wykorzystania w konkretnym kanale.

Przydatne sformułowania:

```text
rule of thirds             # reguła trójpodziału
centered composition       # centralne położenie obiektu
negative space on the right # wolne miejsce po prawej
leading lines              # linie kierujące wzrok
close-up                   # bliskie ujęcie
wide shot                  # szeroki plan
```

**Negative space** jest szczególnie użyteczne w reklamach. Nie oznacza błędu czy „pustego obrazu”. To celowo zostawiony obszar na nagłówek, CTA albo element interfejsu.

Jeśli od początku planuję umieścić napis po prawej, nie ustawiam tam najważniejszego elementu produktu. Dzięki temu nie muszę później wybierać pomiędzy zasłonięciem etykiety a nieczytelnym hasłem.

## Kamera - te same przedmioty, inne znaczenie

| Parametr                                 | Efekt, którego oczekuję                         |
| ---------------------------------------- | ----------------------------------------------- |
| `eye level, straight-on, 50 mm`          | Neutralne, naturalne ujęcie produktu            |
| `camera directly above, top-down, 35 mm` | Widok z góry, np. flat lay                      |
| `low angle, 24 mm wide lens`             | Mocniejsza perspektywa i wyolbrzymienie obiektu |
| `85 mm portrait lens`                    | Perspektywa często korzystna dla portretów      |
| `100 mm macro, shallow depth of field`   | Duże zbliżenie na detal                         |
| `f/1.8, shallow depth of field`          | Mocno rozmyte tło                               |
| `f/8, everything sharp`                  | Większa głębia ostrości                         |

Są to **wskazówki wizualne dla generatora**, a nie gwarancja fizycznie wiernej symulacji konkretnego aparatu. Model potrafi zignorować nietypowy kąt albo wytworzyć obraz niespójny optycznie.

Przykładowo, przy widoku z dołu paczki stojącej na stole łatwo o rezultat, w którym model i tak pokaże produkt z przodu. Kadr z góry lub makro zwykle łatwiej opisać jednoznacznie.

## Światło - sposób na zmianę nastroju bez zmiany produktu

To jedna z najbardziej niedocenianych części promptu. Ten sam przedmiot można pokazać jako codzienny, przytulny albo ekskluzywny, zmieniając tylko oświetlenie.

```text
large soft window light, overcast, low contrast
```

Miękkie światło z okna: łagodne cienie, spokojny efekt. Przydatne w katalogu czy naturalnej fotografii produktu.

```text
hard direct sun through blinds, crisp striped shadows
```

Twarde światło: mocniejszy kontrast, wyraziste cienie i bardziej charakterystyczny klimat.

```text
golden hour backlight, warm rim light, glowing steam
```

Światło kontrowe o złotej godzinie: ciepło, nastrój, widoczny kontur obiektu.

```text
low-key lighting, one narrow spotlight, deep black background
```

Niski klucz: ciemna scena i jeden dominujący punkt światła, często dobrze pasujący do produktów premium.

Ale trzeba uważać na fizykę sceny. Jeśli cień sugeruje, że słońce świeci z prawej, a w prompcie ustawiłem okno po lewej, powstaje wizualna sprzeczność. To ważniejsze niż sam efekt „wow”.

---

# Styl - nie mylę techniki z przymiotnikiem

„Ładna grafika” niczego nie wyjaśnia. Za to „dwukolorowy linoryt z nierównym tuszem” daje modelowi konkretny kierunek.

| Styl                  | Fragment promptu                                                       |
| --------------------- | ---------------------------------------------------------------------- |
| Wektor / ikona        | `flat vector, geometric shapes, thick outlines, no gradients`          |
| Linoryt               | `two-color linocut print, carved texture, uneven ink`                  |
| Glina / plastelina 3D | `3D clay render, matte plasticine, soft global illumination`           |
| Akwarela              | `loose watercolor, wet-on-wet, visible paper grain`                    |
| Realistyczny produkt  | `natural product photography, realistic materials, gentle reflections` |

I ważne rozróżnienie: **obraz wyglądający jak wektor nie musi być plikiem wektorowym**. Jeśli potrzebuję prawdziwego SVG z edytowalnymi kształtami, muszę wygenerować lub odtworzyć odpowiedni format, a nie tylko dopisać do promptu `vector`.

Styl najlepiej ustalić na poziomie całej kampanii. Jeśli każdy plik powstaje z inną estetyką, odbiorca może nawet nie zauważyć, że to jedna marka.

---

# Referencje - pokazuję zamiast opisywać

Własne zdjęcie referencyjne często rozwiązuje problem, którego nie da się wygodnie opisać samymi słowami.

Warto myśleć o referencjach w trzech kategoriach:

```text
CO?       --> produkt / etykieta / postać
JAK?      --> paleta / technika / styl
GDZIE?    --> szkic rozmieszczenia obiektów
```

**Referencja produktu** mówi, jak dokładnie wygląda paczka. **Referencja stylu** pokazuje fakturę, sposób rysowania i kolorystykę. **Referencja kompozycyjna** może być nawet prostym szkicem z kilku prostokątów, które określają położenie produktu, kubka i miejsca na tekst.

Przykładowy zestaw:

```text
references/
├── packshot.png         # rzeczywista paczka i etykieta
├── logo.svg             # wzorcowy znak
├── brand-palette.md     # kolory i typografia
├── composition.png      # szkic układu
└── character-sheet.png  # postać w kilku ujęciach
```

Gdy podaję wiele obrazów, nazywam ich role jawnie:

```text
Reference image 1 is the product: preserve its geometry and label.
Reference image 2 defines the illustration style, not the product.
Reference image 3 defines only the composition and text placement.
```

Nie zakładam, że model zawsze sam rozpozna, która referencja jest ważniejsza. Limity liczby referencji i mechanizm ich ważenia różnią się w zależności od modelu, API i platformy.

## Seed nie zastępuje referencji

_Seed_ to ziarno losowości. Przy tym samym modelu, konfiguracji, seedzie i warunkach wykonania może pomagać w odtwarzaniu podobnego obrazu.

Ale to nie jest uniwersalna gwarancja identyczności. Zmiana wersji modelu, samplera, implementacji lub parametrów może zmienić wynik. W wielu usługach chmurowych i tak nie mam pełnej kontroli nad tym procesem.

Przy spójności marki bardziej ufam **rzeczywistym plikom wzorcowym** niż nadziei, że powtórzenie seeda zachowa logo i twarz postaci.

---

# Iterowanie - jedna zmiana naraz

To zasada, którą łatwo zignorować, bo teoretycznie szybciej jest poprosić model o pięć poprawek w jednym zdaniu.

Tylko co zrobię, jeśli po takiej operacji obraz będzie gorszy? Nie będę wiedział, która zmiana spowodowała problem.

Dlatego robię tak:

1. Generuję kilka wariantów z jednego promptu.
2. Wybieram najlepszy punkt wyjścia.
3. W następnej iteracji zmieniam **jeden parametr**: światło, kadr, tło albo rekwizyt.
4. Zapisuję wersję promptu, model i rezultat.
5. Gdy obraz jest prawie gotowy, przechodzę do **edycji**, zamiast wciąż generować od zera.

```text
v1 --> produkt poprawny, zły kadr
        |
        +-- zmieniam tylko kompozycję --> v2
                                          |
                                          +-- poprawiam tylko światło --> v3
                                                                            |
                                                                            +-- usuwam łyżkę --> final
```

Nie trzeba tego traktować dogmatycznie. Gdy cała kompozycja jest zła, lepiej przepisać prompt niż ratować obraz serią kosztownych operacji.

---

# Edycja obrazu - zmień tylko to, czego potrzebuję

W generowaniu obrazów odróżniam cztery podstawowe operacje:

| Operacja                   | Co robi                                        | Praktyczne użycie                                   |
| -------------------------- | ---------------------------------------------- | --------------------------------------------------- |
| **Inpainting**             | Wypełnia albo zmienia zaznaczony fragment      | Zmiana jednego rekwizytu, usunięcie błędnego napisu |
| **Outpainting**            | Dogenerowuje scenę poza istniejącym kadrem     | Rozszerzenie poziomego obrazu do szerszego banera   |
| **Background replacement** | Podmienia tło                                  | Produkt z białego packshotu w scenie lifestyle      |
| **Object removal**         | Usuwa wskazany obiekt i rekonstruuje otoczenie | Usunięcie przypadkowej łyżki lub liścia             |

## Inpainting - mój pierwszy wybór przy drobnej poprawce

Załóżmy, że obraz jest dobry, ale biały dripper obok kawy chcę zamienić na kawiarkę.

Najpierw maskuję obszar, na którym znajduje się dripper. Dopiero później podaję instrukcję:

```text
Edit the reference image. Preserve the coffee pouch, label,
table, camera framing, lighting and all other elements.

Change only the masked area: replace the white V60 dripper
with a small silver moka pot in the same position and scale.

Do not add text or modify the product.
```

Zasada jest prosta: **konkretnie opisuję zmianę i równie konkretnie opisuję, co ma pozostać stałe**.

Nie oznacza to, że model rzeczywiście zachowa inne piksele. Czasem edycja wybranego fragmentu wpływa na cień, odbicie, twarz lub drobne elementy poza maską. Dlatego wynik sprawdzam, zamiast zakładać, że polecenie `change only` jest techniczną gwarancją.

## Outpainting - rozszerzanie świata poza obrazem

Mam dobre poziome zdjęcie produktu i potrzebuję szerszego kadru z miejscem na slogan. Nie muszę wyrzucać całego obrazu.

Rozszerzam płótno i proszę o kontynuację tła:

```text
Extend the existing room naturally to the right.
Continue the window, wall, light direction and perspective.
Keep the original product area unchanged.
Leave uncluttered negative space on the right.
```

Ważny detal: _outpainting_ nie zawsze rozwiąże konwersję 16:9 do 9:16. Często lepiej od początku zaplanować osobny pionowy kadr, bo pionowa kompozycja ma inne priorytety niż pozioma.

## Wymiana tła - patrzę na cienie i odbicia

Produkt wycięty z białego tła może wyglądać realistycznie dopiero wtedy, gdy otoczenie do niego pasuje.

Kontroluję:

- czy kierunek cienia zgadza się z kierunkiem światła,
- czy produkt faktycznie „stoi” na powierzchni,
- czy odbicie nie sugeruje innego materiału niż stół,
- czy krawędzie nie mają białej poświaty po wycięciu,
- czy model nie przerysował etykiety.

**Ładnie podmienione tło z nielogicznym odbiciem nadal wygląda sztucznie.**

## Jak sprawdzić, co model zmienił

Mogę porównać dwa obrazy wizualnie albo skryptem. Na przykład w Pythonie:

```python
from PIL import Image, ImageChops

before = Image.open("before.png").convert("RGB")
after = Image.open("after.png").convert("RGB")

if before.size != after.size:
    raise ValueError("Obrazy muszą mieć identyczne wymiary")

difference = ImageChops.difference(before, after)
difference.save("difference.png")
```

Mapa różnic pokaże, gdzie zmieniły się piksele. Nie powie jednak sama, czy zmiana była poprawna. Kompresja, inny format lub ponowny rendering mogą wywołać różnice w wielu miejscach. To narzędzie do inspekcji, nie automatyczna wyrocznia.

---

# Spójna marka to zestaw rzeczy, których modelowi nie wolno wymyślać

Najbardziej odczuwam to przy kampaniach zawierających kilka materiałów. Jeden obraz można dopracować ręcznie. Dziesięć materiałów powstających niezależnie bardzo szybko zacznie się rozjeżdżać.

Dlatego oddzielam **Brand Kit** od pojedynczego promptu.

```text
campaign/
├── brief.md
├── brand.md
├── prompt-template.md
├── references/
│   ├── logo.svg
│   ├── label.png
│   ├── packshot.png
│   └── character-sheet.png
├── prompts/
│   ├── banner.md
│   ├── post.md
│   └── story.md
└── output/
```

`brand.md` zawiera kolory HEX, typografię, wymagany sposób prezentacji logo, zasady używania etykiety i stałe elementy stylu.

`brief.md` określa cel konkretnej kampanii.

`prompt-template.md` opisuje wspólny blok marki i produktu, który będzie kopiowany bez zmian do każdego formatu.

Dzięki temu mogę zmienić porę roku albo scenę, a nie muszę za każdym razem od nowa definiować wyglądu opakowania.

## Ta sama postać w wielu ujęciach

W generowaniu ludzi jest jeszcze trudniej. Model potrafi zachować ogólny typ urody, ale przy kolejnych obrazach zmienić oczy, fryzurę czy proporcje twarzy.

Praktycznym rozwiązaniem jest _character sheet_, czyli karta postaci. Przygotowuję jedną postać z kilku ujęć:

- twarz na wprost,
- profil lub widok 3/4,
- pełna sylwetka,
- neutralne tło i równomierne oświetlenie.

Opisuję cechy charakterystyczne: fryzurę, piegi, ubranie, dodatki, proporcje. Następnie karta postaci jest referencją przy kolejnych scenach.

Przykład:

```text
Use the same fictional character from reference image 1.
Preserve her facial structure, freckles, hairstyle,
small nose piercing and dark green apron.

Place her behind a coffee counter, holding the exact
coffee pouch from reference image 2.

Natural lifestyle photograph, 85 mm portrait look,
soft daylight. Do not change the brand label.
```

Jeśli postać ma wracać przez długi czas, mogę rozważyć rozwiązania do utrwalania tożsamości postaci w konkretnym narzędziu. Sam tekst i jedna referencja nie zawsze wystarczą.

---

# Format projektuję przed generowaniem

Kadr jest częścią projektu, a nie tylko rozmiarem pliku.

| Proporcje | Przykładowe zastosowanie            | Przykładowy rozmiar |
| --------- | ----------------------------------- | ------------------- |
| 16:9      | Baner, prezentacja, miniatura wideo | 1920 × 1080         |
| 1:1       | Awatar, kafel, wybrany format posta | 1080 × 1080         |
| 4:5       | Post pionowy w feedzie              | 1080 × 1350         |
| 9:16      | Story i krótki materiał pionowy     | 1080 × 1920         |

Te rozmiary są przykładami, nie uniwersalnymi wymaganiami każdej platformy.

Jeśli wygeneruję baner 16:9, a później brutalnie przytnę go do 9:16, mogę odciąć paczkę, twarz albo CTA. Dlatego każdą wersję projektuję z myślą o osobnej kompozycji i _safe area_, czyli miejscu, którego nie zasłoni interfejs aplikacji.

Wspólne pozostają produkt, kolory i styl. Zmienia się to, **jak układam elementy w kadrze**.

---

# Wybór narzędzia - nie szukam jednego zwycięzcy

Łatwo wpaść w wyścig rankingów: dziś model A, jutro model B, za tydzień zupełnie inna wersja.

Ale przy prawdziwym projekcie pytam o coś innego:

> Czy narzędzie umie zachować moją referencję, poprawić dokładnie ten fragment, obsłużyć potrzebny format i zrobić to w rozsądnej cenie oraz na właściwych warunkach?

## Kategorie narzędzi

| Potrzeba                                     | Przykładowe podejście                                 |
| -------------------------------------------- | ----------------------------------------------------- |
| Pojedyncza grafika i edycja rozmową          | ChatGPT, Gemini lub inny czat z generatorem obrazu    |
| Wiele modeli w jednym miejscu, praca seryjna | Leonardo.Ai, Higgsfield, podobne platformy agregujące |
| Moodboard i silny kierunek artystyczny       | Midjourney                                            |
| Grafika z typografią i praca wektorowa       | Ideogram, Recraft oraz klasyczny edytor               |
| E-commerce, wycinanie tła, szybkie mockupy   | Canva, Photoroom                                      |
| Kontrola nad danymi i własnym workflow       | ComfyUI z odpowiednim modelem lokalnym                |
| Upscaling i większe formaty                  | Dedykowane upscalery, np. Topaz, lub funkcje platform |
| Wymagania dotyczące licencjonowania danych   | Analiza warunków konkretnej oferty, np. Adobe Firefly |

Nazwy, limity referencji, dostępność modeli, licencje i ceny szybko się zmieniają. Nie zapisuję ich na stałe jako „najlepszy model 2026”, tylko weryfikuję przed wyborem narzędzia do projektu.

**Najlepszy model w ślepym teście estetyki nie musi być najlepszy do wiernej rekonstrukcji etykiety z polskim tekstem.**

## Lokalnie: ComfyUI

ComfyUI pozwala budować procesy generowania obrazów z węzłów. Zamiast ukrytej sekwencji działań w serwisie internetowym mam widoczny graf:

```text
MODEL + ENCODER
       |
       v
PROMPT / NEGATIVE PROMPT
       |
       v
SAMPLER + SEED + PARAMETRY
       |
       v
DEKODOWANIE OBRAZU
       |
       v
UPSCALE / EDIT / SAVE
```

Można rozbudować to o maskowanie, ControlNet, LoRA, referencje albo przetwarzanie wsadowe - w zależności od modelu i dostępnych komponentów.

To daje możliwość utrzymania bardziej powtarzalnego procesu, ale wymaga sprzętu i kontroli zależności.

Istotne są pamięć dostępna akceleratorowi, wielkość modelu, rozdzielczość, liczba kroków i rodzaj workflow. Sam fakt, że model działa lokalnie, nie oznacza, że każda generacja będzie szybka albo idealnie deterministyczna.

Co ważne: **lokalne przetwarzanie danych działa tylko wtedy, gdy cały workflow rzeczywiście jest lokalny**. Wtyczka korzystająca z zewnętrznego API może nadal wysłać plik poza komputer.

---

# Agent graficzny - od jednego promptu do procesu

Przy jednym obrazie mogę działać ręcznie. Ale jeśli mam wygenerować kilkanaście formatów, pilnować nazw plików, limitów kosztu i sprawdzania tekstu, sens zaczyna mieć agent lub zwykły skrypt.

Rozdzielam trzy elementy:

- **Harness**: środowisko, w którym agent planuje kroki, korzysta z narzędzi, sprawdza wyniki i wykonuje poprawki.
- **MCP / CLI / API**: sposób wywoływania generatora i innych operacji.
- **Skill**: zapisane instrukcje, zasady projektu i warunki zakończenia zadania.

To nie jest to samo. Samo podłączenie MCP nie sprawia, że generator staje się dokładny, a sama pętla agenta nie gwarantuje, że zadanie zostanie wykonane poprawnie.

## Przykładowy przepływ

```text
AGENT
  |
  +--> przeczytaj brief.md i brand.md
  |
  +--> sprawdź, czy istnieją referencje
  |
  +--> zbuduj trzy prompty z jednego szablonu
  |
  +--> wywołaj generator przez API / MCP
  |
  +--> sprawdź obrazy i napisy
  |
  +--> popraw tylko błędne fragmenty
  |
  +--> przygotuj eksport
  |
  +--> zapisz raport kosztów i pliki
  |
  v
CZŁOWIEK ZATWIERDZA PUBLIKACJĘ
```

## Instrukcja dla agenta, która ma sens

```markdown
# Graphic Campaign Assistant

Before generating:

- Read brief.md and brand.md.
- Confirm the product packshot and label references exist.
- Never invent product claims, pricing, legal text or branding.
- Preserve the product and brand blocks unchanged.

Generation:

- Create one primary composition first.
- Use the selected output as an additional reference for variants.
- Change only the layout and scene required for each channel.

Validation:

- Inspect every image.
- Compare visible text character by character with the brief.
- Verify package label, logo, product shape and brand colors.
- Report uncertain details instead of inventing them.

Limits:

- Maximum two correction rounds per output.
- Maximum campaign budget: 3 USD.
- Stop and ask for approval if the budget or reference rules fail.

Deliver:

- Final PNG files in the agreed dimensions.
- Prompts, model identifiers, costs and change log.
- No automatic publication.
```

To są reguły procesu, a nie zaklęcia. Agent powinien mieć technicznie egzekwowane limity, jeśli narzędzie je udostępnia. Sam tekst `budget: 3 USD` może zostać zignorowany albo źle zinterpretowany.

**Limit kosztu, liczba iteracji i uprawnienie do publikacji powinny być kontrolowane także poza samym promptem agenta.**

## MCP nie zawsze daje pełne możliwości API

To ciekawa pułapka integracyjna. Platforma może oferować bogate API do generowania, edycji, referencji i rozliczeń, a serwer MCP udostępniać jedynie kilka wybranych operacji.

Dlatego przed automatyzacją sprawdzam:

- jakie narzędzia rzeczywiście wystawia serwer,
- czy obsługuje obrazy referencyjne,
- czy można kontrolować rozmiar, format i jakość,
- czy zwraca koszt operacji oraz identyfikator zadania,
- czy pozwala pobrać pliki lokalnie,
- jakie ma uprawnienia i limity.

Jeśli MCP czegoś nie potrafi, czasem lepiej użyć bezpośrednio API. Jeśli zadanie jest proste, nie muszę budować agenta - wystarczy skrypt.

Klucze API trzymam w menedżerze sekretów albo zmiennych środowiskowych, a nie w treści promptu, repozytorium czy pliku z notatką.

---

# Tekst na obrazie - największy problem bywa najmniejszą literą

Modele są coraz lepsze w generowaniu typografii, również po polsku. Ale „coraz lepiej” nie oznacza „bezbłędnie”.

Model może zamienić `PALONA` na `PAŁONA`, dopisać nieistniejącą linię albo połączyć dwie litery na etykiecie. Z daleka będzie to wyglądało normalnie.

Przyjmuję praktyczną zasadę:

**Tło i scenę może przygotować model. Krytyczny tekst powinien być zweryfikowany lub złożony osobno.**

| Rodzaj tekstu                               | Preferowana metoda                           |
| ------------------------------------------- | -------------------------------------------- |
| Krótki, dekoracyjny nagłówek                | Generator, ale z kontrolą znak po znaku      |
| Logo i nazwa marki                          | Oryginalny plik / referencja, potem kontrola |
| Cena i termin promocji                      | Edytor lub kod                               |
| Regulamin, zastrzeżenia prawne, mały druk   | Edytowalny tekst poza obrazem                |
| Długie akapity, tabelki, infografiki danych | Kod, SVG, HTML/CSS lub narzędzie projektowe  |

Przykład: generuję tło z pustym miejscem na hasło. Potem nakładam tekst w HTML/CSS i renderuję całość do PNG za pomocą Playwrighta. Gdy zmienia się rabat, edytuję jeden zapis, a nie generuję całą grafikę jeszcze raz.

To jest bardziej przewidywalne, szczególnie przy wielu rozmiarach i wersjach językowych.

## Infografika to nie tylko grafika

Przy prostej infografice z kilkoma ikonami generator potrafi stworzyć bardzo dobry wizualnie materiał.

Ale przy dwudziestu elementach, liczbach, zależnościach i wykresach łatwo o fałszywe dane. Generator obrazu może narysować słupek o wysokości, która nie odpowiada przypisanej mu wartości.

Jeśli dane mają znaczenie, generuję wykres z prawdziwych danych. AI może pomóc zaprojektować styl, ale nie powinno samodzielnie wymyślać geometrii danych.

---

# Rozdzielczość, upscaling i druk

Widziałem już wystarczająco dużo materiałów, które na ekranie wyglądały świetnie, a po wydrukowaniu stawały się rozmazane.

Bo plik `1920 × 1080` nie staje się nagle materiałem drukarskim tylko dlatego, że model dopisał `8K` w nazwie.

## Piksele, DPI/PPI i rzeczywisty rozmiar

Dla druku oglądanego z bliska często przyjmuje się około **300 PPI** w finalnym rozmiarze. W przypadku większych plakatów oglądanych z odległości dopuszczalna może być mniejsza gęstość, np. 100–150 PPI - zależnie od techniki druku i wymagań drukarni.

Wzór jest prosty:

```text
wymagane piksele = (rozmiar w cm / 2.54) × PPI
```

Przykładowo, szerokość 15 cm przy 300 PPI wymaga około 1772 pikseli.

**Podniesienie wartości DPI w metadanych nie doda brakujących detali.** Do zwiększenia liczby pikseli potrzebuję przeskalowania; upscaler AI może dodać pozorną szczegółowość, ale może też zmienić napisy, logo i fakturę produktu.

## Przygotowanie do drukarni

Sprawdzam osobno:

- finalne wymiary i liczbę pikseli,
- spady i margines bezpieczeństwa,
- wymagany format pliku,
- profil ICC i sposób konwersji RGB/CMYK,
- czcionki, wektory i jakość małego tekstu,
- czy potrzebny jest proof lub wydruk próbny.

Spad nie jest ozdobnikiem. Jeśli grafika ma dochodzić do samej krawędzi po docięciu, musi wychodzić poza linię cięcia. Wielkość spadu ustalam według wymagań drukarni.

Nie wykonuję automatycznej konwersji RGB do CMYK przypadkowym profilem i nie zakładam, że kolory pozostaną identyczne. Zwłaszcza ciemne zielenie, miedź i kolory nasycone mogą wyglądać inaczej po wydruku.

---

# Licencje, wizerunek i autentyczność - ostatnia kontrola przed publikacją

Dwie kwestie łatwo ze sobą pomylić:

> Czy mogę wygenerować taki obraz?

oraz

> Czy mam prawo użyć go publicznie i komercyjnie w takim kontekście?

To nie jest to samo.

Przed publikacją interesują mnie co najmniej cztery obszary.

## Licencja narzędzia

Sprawdzam, czy konkretny plan pozwala na komercyjne wykorzystanie, czy pliki i prompty są publiczne, jak dostawca przetwarza przesyłane dane, czy korzysta z nich do trenowania modeli oraz jakie są zasady odpowiedzialności za potencjalne roszczenia.

Darmowa wersja usługi nie musi gwarantować prywatności projektu. Wewnętrzna kampania lub produkt przed premierą nie powinny automatycznie trafiać do publicznej galerii.

## Wizerunek i znaki towarowe

Jeśli korzystam ze zdjęcia prawdziwej osoby, sprawdzam podstawę jego użycia, wymagane zgody, prawa do fotografii i zasady przetwarzania danych. Szczególnej ostrożności wymaga wykorzystywanie rozpoznawalnych osób w reklamie.

Wygenerowana, fikcyjna twarz również nie powinna udawać rzeczywistego klienta składającego prawdziwą rekomendację produktu.

To samo dotyczy logo. Model może spontanicznie umieścić znak podobny do istniejącego. Dlatego przed publikacją oglądam cały kadr, nie tylko główny produkt.

## Rzetelność reklamy

Mogę umieścić prawdziwą paczkę kawy na wygenerowanym stole w jesiennym wnętrzu. To przedstawienie sceny.

Nie powinienem jednak dopisywać nieprawdziwych cech produktu, udawać nieistniejących certyfikatów, wymyślać rekomendacji klientów ani sugerować działania, którego produkt nie posiada.

**Scena może być fikcyjna. Właściwości oferowanego produktu muszą pozostać prawdziwe.**

## Oznaczanie treści i AI Act

Nie przyjmuję zasady, że _każdy obraz po jakiejkolwiek edycji AI musi mieć wielki napis „AI generated”_. Obowiązki zależą od rodzaju treści, roli podmiotu, charakteru manipulacji i kontekstu publikacji.

Kluczowe rozróżnienie to:

```text
TECHNICZNE OZNACZENIE POCHODZENIA
        (np. C2PA / watermark)
                     |
                     v
     OCENA KONTEKSTU PUBLIKACJI
                     |
                     v
   CZY POTRZEBNE JEST UJAWNIENIE
         ZROZUMIAŁE DLA ODBIORCY?
```

C2PA / Content Credentials to mechanizmy dokumentowania pochodzenia i niektórych zmian w pliku. Nie są uniwersalnym wykrywaczem prawdy. Metadane mogą zostać usunięte, a brak manifestu nie dowodzi, że obraz nie powstał przy udziale AI.

W szczególności oceniam sytuacje, w których realistyczny obraz lub wideo mogą zostać odebrane jako dokumentacja prawdziwego zdarzenia albo autentyczne zachowanie konkretnej osoby. Takie materiały mogą wymagać ujawnienia zgodnie z art. 50 AI Act oraz innymi właściwymi przepisami.

Nie oceniam jednak obowiązku oznaczenia wyłącznie na podstawie tego, czy obraz _wygląda realistycznie_. Znaczenie mają też ustawowe definicje deepfake, konkretne zastosowanie, wyjątki i odpowiedzialność publikującego.

---

# Human in the Loop - publikacja nie może być ślepym „Approve”

To część procesu, której automatyzacja nie powinna po prostu omijać.

Model może stworzyć grafikę. Agent może sprawdzić tekst i zrobić poprawkę. Ale przed publikacją ktoś musi sprawdzić rzeczy, których model może nie rozumieć: faktyczne właściwości produktu, aktualność oferty, zgodność reklamy z warunkami, reputację marki i właściwy kontekst.

Prosta karta kontroli:

| Pytanie                                  | Co sprawdzam                                 |
| ---------------------------------------- | -------------------------------------------- |
| Czy produkt jest prawdziwy?              | Opakowanie, wariant, nazwa, gramatura        |
| Czy logo i etykieta są zgodne?           | Porównanie z oryginalną referencją           |
| Czy tekst jest poprawny?                 | Każda litera, polskie znaki, liczby, terminy |
| Czy scena jest wiarygodna?               | Światło, cienie, odbicia, perspektywa        |
| Czy format jest odpowiedni?              | Proporcje, kadr, wolna przestrzeń, safe area |
| Czy cena i obietnice są prawdziwe?       | Porównanie z zatwierdzoną ofertą             |
| Czy wykorzystanie jest dozwolone?        | Licencja, prawa do materiałów i wizerunku    |
| Czy wymaga oznaczenia?                   | Kontekst, przepisy i rodzaj treści           |
| Czy plik nadaje się do publikacji/druku? | Rozdzielczość, spady, profil, rozmiar        |
| Kto zatwierdził?                         | Konkretny właściciel publikacji              |

Zapisanie osoby akceptującej i wersji pliku jest proste, a pozwala odtworzyć decyzję później.

---

# Ćwiczenie praktyczne - jedna kampania, trzy grafiki

Najlepiej sprawdzić to na małym projekcie, w którym od początku mam jeden produkt i kilka formatów.

**Cel:** przygotować komplet dla fikcyjnej palarni, bez zmiany wyglądu opakowania.

**Dane wejściowe:** packshot, logo, paleta kolorów, nazwa kawy i hasło promocyjne.

**Wyniki:** baner 16:9, post 4:5 i story 9:16.

## Przebieg

Najpierw tworzę `brief.md` i `brand.md`. Dopiero potem przygotowuję prompt główny, w którym produkt jest po lewej, a po prawej jest miejsce na hasło. Generuję kilka propozycji, wybieram jedną i sprawdzam etykietę.

Następnie wykorzystuję wybrany obraz oraz packshot jako referencje do pionowych formatów. Nie robię zwykłego cropa. Zmieniam kompozycję dla feedu i relacji, zachowując produkt, paletę i nastrój.

Jeśli model doda nieprawidłowy element, poprawiam **tylko ten element**. Hasła, rabaty i mały tekst składam osobno. Na końcu wykonuję kontrolę porównawczą wszystkich trzech materiałów.

Za sukces uznam nie to, że trzy obrazy są „ładne”, ale że odbiorca rozpoznaje tę samą markę, produkt nie został przeinaczony, tekst jest poprawny, a każdy plik nadaje się do swojego kanału.

---

# Najczęstsze pułapki

- Zaczynanie od generatora bez celu i briefu.
- Pisanie `professional, 8k, masterpiece` zamiast opisywania kadru.
- Traktowanie wygenerowanego opakowania jako dowodu, że jego dane są prawdziwe.
- Zmienianie pięciu parametrów w jednej iteracji.
- Poleganie wyłącznie na seedzie w wieloformatowej kampanii.
- Zakładanie, że inpainting na pewno zachowa resztę obrazu co do piksela.
- Dopisywanie cen, regulaminów i drobnego druku bezpośrednio przez generator.
- Przycianie poziomego banera do pionowego story bez ponownego zaplanowania kompozycji.
- Uznawanie nazwy „vector” w prompcie za gwarancję pliku SVG.
- Wysyłanie poufnych packshotów do usługi bez sprawdzenia zasad przetwarzania.
- Zakładanie, że MCP udostępnia wszystkie funkcje API.
- Ustawianie limitu kosztu wyłącznie w promptcie, bez technicznej kontroli.
- Mylenie C2PA z dowodem, że obraz jest prawdziwy lub fałszywy.
- Publikowanie bez sprawdzenia etykiety, tekstu, wizerunku i licencji.

---

# Dobre praktyki, które chcę stosować

- Zanim wygeneruję pierwszy obraz, zapisuję cel, kanał, format i ograniczenia.
- Stałe elementy produktu i marki przechowuję w osobnych plikach.
- Używam referencji obiektu, stylu i kompozycji, każdej do określonego zadania.
- Opisuję kamerę i światło konkretnie, zamiast używać pustych przymiotników.
- Zmieniam jedną rzecz na iterację i zapisuję wersje promptów.
- Gdy obraz jest prawie gotowy, wybieram edycję zamiast pełnej regeneracji.
- Używam kodu lub edytora dla krytycznej typografii.
- Projektuję osobną kompozycję dla każdego formatu.
- W agentach kontroluję budżet, liczbę prób, uprawnienia i ścieżkę akceptacji.
- Przy lokalnych workflow sprawdzam, czy żaden węzeł nie wysyła danych do zewnętrznego API.
- Przed drukiem sprawdzam piksele, spady, kolory i wymagania drukarni.
- Przed publikacją oceniam licencję, prawa do materiałów, zgodność reklamy i oznaczenia AI.

---

# Mój skrót myślowy

Kiedyś patrzyłem na generowanie grafiki jak na rozmowę z modelem:

> Napiszę coś, zobaczę wynik, najwyżej poproszę o poprawkę.

Dużo bardziej praktyczne jest myślenie procesowe:

```text
BRIEF       --> czego potrzebuję?
REFERENCJE  --> czego nie wolno zmieniać?
PROMPT      --> jak ma wyglądać scena?
GENEROWANIE --> jakie warianty mam do wyboru?
EDYCJA      --> co konkretnie poprawić?
KONTROLA    --> czy wynik jest zgodny z wymaganiami?
EKSPORT     --> czy plik nadaje się do użycia?
AKCEPTACJA  --> kto bierze za niego odpowiedzialność?
```

Im więcej elementów projektu oddzielę od przypadkowego generowania, tym łatwiej będzie mi zachować spójność i kontrolować koszt.

Największy skok jakości nie musi wynikać z przesiadki na kolejny model. Czasem wystarczy dobry packshot, prosty szkic kompozycyjny, jedna poprawka w inpaintingu i tekst nałożony poza generatorem.

---

# Jedno zdanie, które chcę sobie zostawić

**Dobra grafika AI nie zaczyna się od słowa „wygeneruj”, tylko od decyzji, co ma się znaleźć na obrazie, co musi pozostać prawdziwe i po czym poznam, że wynik faktycznie nadaje się do użycia.**

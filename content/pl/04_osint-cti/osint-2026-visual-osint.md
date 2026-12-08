---
id: osint-2026-visual-osint
title: "Wizualny OSINT - od cyfrowego śladu do zweryfikowanego ustalenia"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "visual-osint",
    "verification",
    "digital-evidence",
    "false-positives",
    "identity-correlation",
    "username",
    "transliteration",
    "sherlock",
    "maigret",
    "reverse-image-search",
    "google-lens",
    "bing-visual-search",
    "tineye",
    "image-hashing",
    "phash",
    "dhash",
    "sha256",
    "wayback-machine",
    "metadata",
    "exif",
    "iptc",
    "xmp",
    "exiftool",
    "c2pa",
    "synthid",
    "content-credentials",
    "image-forensics",
    "ela",
    "forensically",
    "ffmpeg",
    "ffprobe",
    "invid-weverify",
    "ocr",
    "tesseract",
    "whisper",
    "geoint",
    "geolocation",
    "chronolocation",
    "openstreetmap",
    "geoportal",
    "street-view",
    "mapillary",
    "suncalc",
    "opsec",
    "data-minimization",
    "disinformation",
    "source-validation",
  ]
difficulty: beginner
shortDescription: "Weryfikacja publicznych źródeł, wyszukiwanie obrazem, analiza metadanych i nagrań, geolokalizacja publicznych obiektów oraz ocena siły dowodów bez pochopnych wniosków."
updatedAt: "2026-12-08"
---

# Wizualny OSINT - od cyfrowego śladu do zweryfikowanego ustalenia

## Dlaczego piszę tę notatkę

W OSINT bardzo łatwo pomylić znalezienie informacji z jej potwierdzeniem. Wyszukiwarka zwraca zdjęcie podobne do mojego materiału, narzędzie pokazuje kilkanaście kont o identycznej nazwie, a metadane wskazują konkretną datę. Każdy z tych wyników wygląda przekonująco. Żaden nie musi być prawdziwy.

Interesuje mnie przede wszystkim proces przechodzenia od obserwacji do ustalenia, które inny analityk może niezależnie sprawdzić. Nie chcę budować jak najobszerniejszego profilu człowieka. Chcę odpowiedzieć na konkretne pytanie, na przykład czy fotografia sprzedawana redakcji rzeczywiście dokumentuje deklarowane wydarzenie, czy została wcześniej opublikowana albo czy konto podszywa się pod organizację.

W tej notatce ćwiczenia dotyczą własnych kont, fikcyjnych danych i publicznych obiektów. Rozdzielam autentyczność pliku, prawdziwość opisu, autorstwo oraz tożsamość osoby. To cztery różne problemy.

## Mindset - dopasowanie to nie dowód

Historyczne śledztwo dotyczące Silk Road dobrze ilustruje różnicę między wskazówką a dowodem. Analiza publicznych wpisów dała śledczym kierunek poszukiwań, natomiast materiał zabezpieczony z urządzeń i infrastruktury pozwolił budować znacznie silniejsze ustalenia. Wcześniejsza hipoteza dotycząca innej osoby okazała się błędna. Wniosek nie brzmi więc: jeden pseudonim wystarcza do identyfikacji. Brzmi: hipotezę trzeba poddać weryfikacji, również poza OSINT.

| Pojęcie     | Co oznacza w praktyce                             |
| ----------- | ------------------------------------------------- |
| Obserwacja  | To, co rzeczywiście znajduje się w materiale      |
| Hipoteza    | Możliwe wyjaśnienie obserwacji                    |
| Łącznik     | Informacja wspierająca związek między źródłami    |
| Sprzeczność | Informacja podważająca proponowany związek        |
| Ustalenie   | Wniosek z opisanym zakresem, podstawą i pewnością |
| Luka        | Informacja, której nie udało się potwierdzić      |

Przykład: dwa profile używają tej samej grafiki. Obserwacja jest prawdziwa, ale hipoteza o wspólnym właścicielu nie musi być prawdziwa. Grafika może pochodzić z banku zdjęć albo zostać skopiowana. Nawet zgodność kilku cech nie oznacza niezależnych dowodów, jeżeli wszystkie zostały skopiowane z jednego źródła.

### Identyfikatory i ich ograniczenia

Imię i nazwisko nie jest kluczem unikalnym. Pseudonimy mogą być współdzielone, adresy e-mail i numery telefonów zmieniać właścicieli, a awatary mogą być kopiowane. Wewnętrzny identyfikator konta może być stabilniejszy niż nazwa wyświetlana, ale identyfikuje konto na platformie, niekoniecznie osobę obsługującą konto. Różnice transliteracji, znaki diakrytyczne i warianty pisowni powodują również fałszywe wyniki negatywne.

Weryfikując własne zasoby lub oficjalne konta organizacji, zapisuję nazwę, datę obserwacji i źródło potwierdzające przynależność. Oficjalna strona odsyłająca do konta jest wartościowszym źródłem niż zgodność samego loginu. Dodatkowo sprawdzam, czy link nie prowadzi do przejętego lub nieaktualnego profilu.

Nie wykorzystuję procedur odzyskiwania hasła jako pasywnego źródła: mogą wywoływać powiadomienia i ingerować w działanie konta. Publiczna dostępność informacji nie oznacza nieograniczonego prawa do ich dalszego przetwarzania.

## Recon - automatyczne wyniki wymagają ręcznej kontroli

Sherlock i Maigret automatyzują sprawdzanie dostępności adresów profili. Mechanizm opiera się na regułach charakterystycznych dla serwisu: odpowiedzi HTTP, przekierowaniu albo treści strony. Reguła może się zdezaktualizować.

```text
Nazwa konta -> szablon adresu -> odpowiedź HTTP -> reguła -> kandydat
                                                              |
                                                     ręczna kontrola
```

HTTP 200 nie oznacza istnienia profilu. Serwis może zwrócić stronę błędu z kodem sukcesu (soft 404). CAPTCHA, WAF, geoblokada, zawieszenie konta lub zmiana interfejsu mogą dawać mylące odpowiedzi. Istnieją także dopasowania poprawne technicznie, ale błędne merytorycznie: adres istnieje, lecz należy do innego podmiotu.

W jednym z eksperymentów cztery losowe pseudonimy zwracały powtarzalny zestaw około 11-12 trafień. Dla publicznej nazwy organizacji ręczny przegląd ujawnił zarówno fantomowe profile, jak i rzeczywiste konta innych użytkowników. To obserwacja z konkretnego pomiaru, nie uniwersalny wskaźnik skuteczności narzędzia.

### Kontrola negatywna na własnym środowisku

Na lokalnym serwerze testowym przygotowuję dwa adresy: prawdziwą stronę profilu oraz stronę nieistniejącego profilu, która zwraca HTTP 200. Następnie sprawdzam różnicę w treści:

```bash
curl -s -i http://localhost:8000/profile/test
curl -s -i http://localhost:8000/profile/nonexistent
```

Jeżeli oba zwracają ten sam status, wiem, że sama kontrola kodu HTTP jest niewystarczająca. Ten prosty test pozwala zrozumieć źródło false positives bez zbierania danych innych osób.

### Macierz weryfikacji

| Werdykt       | Znaczenie                                                           |
| ------------- | ------------------------------------------------------------------- |
| Potwierdzone  | Istnieją niezależne, wiarygodne podstawy dla konkretnego ustalenia  |
| Prawdopodobne | Część informacji jest zgodna, ale pozostaje istotna luka            |
| Wykluczone    | Materiał zawiera rozstrzygającą sprzeczność lub wynik jest fantomem |
| Brak danych   | Źródło nie pozwala rozstrzygnąć pytania                             |

Nie zamieniam podobieństw w sztuczny procent pewności. Szukam również informacji, które mogłyby obalić moją hipotezę. Różny język czy godziny aktywności nie stanowią same w sobie dowodu rozłączności: ludzie podróżują, używają wielu języków, a konta bywają obsługiwane zespołowo.

## Reverse image search - trzy różne problemy

Wyszukiwanie obrazem może oznaczać poszukiwanie kopii pliku, podobnej treści albo porównywanie cech biometrycznych twarzy. Nie traktuję tych kategorii zamiennie. Weryfikacja obrazu nie wymaga identyfikowania przedstawionego człowieka.

| Narzędzie          | Typ zastosowania                         | Ograniczenie                                                             |
| ------------------ | ---------------------------------------- | ------------------------------------------------------------------------ |
| TinEye             | Kopie i przekształcenia obrazu           | Niepełny indeks, data indeksacji nie jest datą wykonania                 |
| Google Lens        | Obiekty, tekst i wizualne dopasowania    | Podobny wynik może przedstawiać inny obiekt                              |
| Bing Visual Search | Wyszukiwanie wizualne i fragmenty obrazu | Inny zakres indeksu i dostępnych funkcji                                 |
| Yandex Images      | Alternatywny indeks obrazów              | Odmienny zakres źródeł i ryzyko przekazywania plików zewnętrznej usłudze |
| Wayback Machine    | Historyczna wersja publicznej strony     | Brak kopii nie oznacza braku publikacji                                  |

Usługi biometrycznego wyszukiwania twarzy to odrębna kategoria, obarczona ryzykiem błędnej identyfikacji oraz przetwarzania danych szczególnej kategorii. Wynik podobieństwa nie dowodzi tożsamości. W moim workflow weryfikacji publicznych materiałów nie potrzebuję takich usług.

### Hash kryptograficzny a perceptual hash

SHA-256 służy do sprawdzania integralności bajtów. Zmiana jednego bajtu może całkowicie zmienić wynik. Perceptual hashing służy natomiast do przybliżonego porównywania treści wizualnej, np. po zmianie rozdzielczości lub ponownej kompresji.

- aHash wykorzystuje porównanie jasności z wartością średnią.
- dHash bazuje na różnicach jasności sąsiednich pikseli.
- pHash wykorzystuje cechy częstotliwościowe obrazu.

Odległość Hamminga określa liczbę różnych bitów. Mała odległość oznacza podobieństwo według konkretnego algorytmu, nie identyczność obrazu. Kadrowanie, odbicie lustrzane i znaczna zmiana kompozycji mogą zmienić hash percepcyjny.

Przykład lokalny (własna fotografia obiektu publicznego):

```bash
python -m pip install Pillow ImageHash
```

```python
from PIL import Image, ImageOps
import imagehash

with Image.open('obiekt.jpg') as img:
    original = imagehash.phash(img)
    mirrored = imagehash.phash(ImageOps.mirror(img))
    resized = imagehash.phash(img.resize((640, 480)))
    print('original:', original)
    print('mirror distance:', original - mirrored)
    print('resize distance:', original - resized)
```

To eksperyment do samodzielnego wykonania, nie gotowy wynik benchmarku. Wymiary w przykładzie mogą zmienić proporcje obrazu, co również wpływa na porównanie.

### Przygotowanie kadru i historia publikacji

Jeśli analizuję publiczny materiał prasowy przedstawiający budynek lub produkt, mogę przygotować kopie robocze z różnymi kadrami. Oddzielam właściwy obiekt od ramek, podpisów i elementów interfejsu, które mogą dominować w wyszukiwaniu. Porównuję wyniki kilku indeksów, także dla wersji odbitej, jeżeli podejrzewam ponowne wykorzystanie materiału. Zachowuję oryginalny plik bez zmian.

Najstarsza odnaleziona kopia nie musi być pierwszą publikacją. Największa kopia nie musi być oryginałem: może być powiększona programowo. Zapisuję osobno datę indeksacji, datę publikacji i deklarowaną datę wykonania. Najwcześniejsza wiarygodna publikacja pozwala powiedzieć, że obraz istniał najpóźniej w tym momencie.

Przykład z fact-checkingu: materiał opisany jako powódź w Nysie był wcześniej publikowany w kontekście powodzi w Lizbonie w 2022 roku. Odnalezienie starszego nagrania podważa nowy opis, nawet jeżeli sam film nie był cyfrowo zmanipulowany.

## Exploit - gdzie zawodzi zaufanie do obrazu

### Autentyczne zdjęcie, fałszywy kontekst

Prawdziwy obraz można przypisać do innego miejsca, daty albo wydarzenia. To nie jest problem, który rozwiąże wyłącznie detektor deepfake. Weryfikuję twierdzenie o obrazie, nie tylko obraz.

### Obrazy generowane przez AI

Brak starszej kopii w internecie nie dowodzi, że fotografia jest autentyczna. Może być nowa, prywatna, zmodyfikowana lub wygenerowana. Modele generatywne mogą mieszać elementy rzeczywistości: oznakowanie drogowe, architekturę i napisy. Takie niespójności uzasadniają dalsze badanie, ale pojedynczy artefakt nie wystarcza do rozstrzygnięcia.

C2PA i Content Credentials opisują pochodzenie oraz historię przekształceń za pomocą podpisanych deklaracji. SynthID stanowi przykład znakowania treści generowanych przez AI. Prawidłowy podpis świadczy o określonej deklaracji pochodzenia i integralności podpisanych danych, nie gwarantuje prawdziwości przedstawionej sceny. Brak podpisu lub znaku wodnego nie rozstrzyga niczego: platforma mogła usunąć metadane albo obraz mógł zostać ponownie zapisany.

Detektory AI dają wynik zależny od zbioru testowego i rodzaju generatora. Nie stosuję ich wyniku jako automatycznego werdyktu.

## Validation - metadane zdjęć i filmów

| Rodzina | Co może zawierać                                             |
| ------- | ------------------------------------------------------------ |
| EXIF    | Parametry ekspozycji, model urządzenia, czas, GPS, miniaturę |
| IPTC    | Opis redakcyjny, autora, prawa, słowa kluczowe               |
| XMP     | Dane edycji, informacje aplikacji i urządzeń                 |
| C2PA    | Podpisane deklaracje pochodzenia i zmian                     |

Metadane to dane zapisane w pliku, nie niezależny dowód dotyczący świata. Można je modyfikować i kopiować. Zegar urządzenia może być niepoprawny. Brak pola może wynikać z kompresji, ustawień prywatności albo normalnego działania platformy.

### ExifTool - odczyt na kopii roboczej

```bash
exiftool -a -G1 -s obiekt.jpg
exiftool -a -G1 -s -time:all obiekt.jpg
exiftool -a -G1 -s -Make -Model -Software -ImageSize obiekt.jpg
exiftool -b -ThumbnailImage obiekt.jpg > miniatura.jpg
```

`-a` uwzględnia powtarzające się tagi, `-G1` pokazuje grupę, `-s` zwraca techniczne nazwy tagów, a `-b` pozwala wyodrębnić dane binarne. Jeśli plik nie zawiera miniatury, wyjście może być puste.

Miniatura może przechowywać wcześniejszy kadr, mimo że właściwy obraz został przycięty. To ważne zarówno dla analizy autentyczności, jak i ochrony prywatności przed publikacją własnych plików.

### Pułapki czasu

`DateTimeOriginal` często nie zawiera strefy czasowej. `OffsetTimeOriginal` może dostarczyć przesunięcia, jeżeli zostało zapisane. Daty QuickTime bywają interpretowane jako UTC lub czas lokalny zależnie od urządzenia i narzędzia. `FileModifyDate` dotyczy systemu plików, nie musi określać chwili wykonania fotografii.

```bash
ffprobe -v error -show_entries format_tags=creation_time,encoder -of json film.mp4
exiftool -G1 -s -CreateDate film.mp4
exiftool -G1 -s -api QuickTimeUTC -CreateDate film.mp4
```

Porównanie interpretacji nie pozwala automatycznie ustalić poprawnej strefy. Zapisuję surowe wartości oraz przyjęte założenie, a czas potwierdzam innym źródłem.

### Co pozostaje po przesłaniu pliku

Media społecznościowe i komunikatory często zmniejszają rozdzielczość oraz usuwają metadane podczas wysyłania zdjęcia. Przesłanie jako dokument może zachować oryginał. Zachowanie zależy od aplikacji, wersji i sposobu udostępnienia. Najlepiej wykonać kontrolowany test na własnym pliku zamiast ufać stałej tabeli właściwości platform.

### Analiza kompresji i forensics

ELA (Error Level Analysis) wskazuje różnice powstałe podczas ponownej kompresji JPEG. Może pomóc wytypować fragment do zbadania, lecz jasny obszar nie jest automatycznie dowodem montażu. Tekst, kontrastowe krawędzie, wielokrotne zapisy i programy edycyjne wpływają na wynik. Forensically udostępnia między innymi analizę szumu, klonów i poziomów błędu. Brak wykrytych śladów nie dowodzi braku edycji.

## Film jako zbiór obserwacji

Nagranie może zawierać wiele ujęć, tekst, dźwięk i metadane. Analizuję te warstwy oddzielnie. Klatka kluczowa kodeka nie jest synonimem zmiany sceny. Pierwsza służy dekodowaniu, druga opisuje zmianę treści wizualnej.

```bash
ffprobe -v error -select_streams v:0 -skip_frame nokey \
  -show_entries frame=pts_time -of csv=p=0 film.mp4
mkdir -p klatki
ffmpeg -i film.mp4 -vf "fps=1/3" klatki/frame_%04d.jpg
ffmpeg -i film.mp4 -vf "select='gt(scene,0.3)'" \
  -fps_mode vfr klatki/scene_%04d.jpg
```

Próg `0.3` to punkt startowy. Dwie ciemne sceny mogą się zmienić bez przekroczenia progu. Dlatego porównuję automatyczną selekcję z próbkowaniem okresowym i ręcznym przeglądem. InVID-WeVerify może pomóc wyodrębniać klatki do fact-checkingu publicznych filmów.

Czas publikacji filmu w serwisie, czas przesłania i czas nagrania nie muszą się pokrywać. Nie przedstawiam daty zwróconej przez platformę jako daty wydarzenia. Napisy i transkrypcja (np. Whisper) pomagają przeszukiwać treść nagrania, ale mogą zawierać błędy nazw i liczb.

### OCR - tekst jest kolejnym źródłem hipotez

```bash
tesseract publiczny_plakat.jpg stdout -l pol --psm 11
```

Model językowy OCR musi odpowiadać tekstowi. Polski model może nadal pomylić znak diakrytyczny, cyfrę albo literę. `--psm 11` służy wykrywaniu rozproszonego tekstu. Nieczytelne fragmenty oznaczam jako niepewne, nie uzupełniam ich z wyobraźni. Rozmycie nie gwarantuje skutecznej redakcji danych w publikowanych materiałach.

## GEOINT - weryfikacja publicznych obiektów i wydarzeń

Geolokalizacja wizualna polega na stopniowym sprawdzaniu zgodności obrazu z rzeczywistym otoczeniem. W tej notatce stosuję ją do publicznych zabytków, infrastruktury dostępnej publicznie i materiałów prasowych, nie do ustalania prywatnego miejsca pobytu osoby.

Przy sprawdzaniu deklarowanego miejsca interesuje mnie układ obiektów, geometria dróg, architektura, oznakowanie i wzajemne położenie elementów. Jedna podobna fasada nie wystarcza. Trzy zgodności mogą być użyteczną zasadą roboczą, ale powinny rzeczywiście być niezależne. Jeżeli wszystkie wynikają z tego samego powtarzalnego projektu budynku, ich wartość jest ograniczona.

| Źródło                                 | Rola w weryfikacji                                     |
| -------------------------------------- | ------------------------------------------------------ |
| OpenStreetMap                          | Geometria i opis publicznych obiektów                  |
| Google Street View / Apple Look Around | Porównanie wyglądu publicznego miejsca                 |
| Mapillary                              | Dodatkowe fotografie terenowe, nierówne pokrycie       |
| Geoportal                              | Ortofotomapy, dane przestrzenne i materiały archiwalne |
| Copernicus Browser                     | Obserwacje zmian przestrzennych w różnych terminach    |

Każda mapa ma datę oraz ograniczenia. Brak obiektu w bazie OSM nie oznacza, że nie istnieje w terenie. Panorama sprzed kilku lat może nie pokazać nowego szyldu lub remontu. Przy obrazie generowanym przez AI zgodność z wyglądem jednego elementu nie przesądza nawet o istnieniu całej sceny.

### Chronolokalizacja - przedział zamiast pozornej dokładności

Data wiarygodnej publikacji daje górną granicę czasu wykonania obrazu. Widoczny element o udokumentowanej dacie powstania może dawać dolną granicę. Przykładowo zdjęcie publicznego pomnika odsłoniętego w maju i udostępnione w lipcu najprawdopodobniej przedstawia stan z tego przedziału, o ile nie jest wizualizacją lub montażem.

Cienie, pogoda i stan roślinności mogą wspierać interpretację, lecz ich użyteczność zależy od geometrii sceny, daty i jakości materiału. SunCalc pozwala sprawdzać położenie Słońca dla znanego miejsca i czasu. Nie wyprowadzam dokładnej godziny z jednego niepewnego pomiaru cienia.

AI może zaproponować hipotezę o miejscu, ale pewnie wypowiedziana nazwa miasta nie jest potwierdzeniem. Model może również wymyślić brakujący fragment obrazu. Rekonstrukcja zasłoniętej twarzy nie odtwarza wiarygodnie prawdziwego wyglądu człowieka.

## Mini-lab - czy zdjęcie nadaje się do publikacji?

Przyjmuję fikcyjny scenariusz redakcyjny. Dostaję fotografię publicznego obiektu opisaną jako aktualną, a zadaniem jest ocena jej pochodzenia i kontekstu. Nie badam prywatnego życia autora.

Przygotowuję własną fotografię i jej kopię po zmianie rozmiaru. Zachowuję oryginał, liczę SHA-256, porównuję metadane i hash percepcyjny, następnie analizuję różnicę między deklaracją a tym, co faktycznie potrafię udowodnić.

```bash
mkdir -p evidence working
cp obiekt.jpg evidence/original.jpg
shasum -a 256 evidence/original.jpg > evidence/sha256.txt
exiftool -a -G1 -s evidence/original.jpg > working/metadata.txt
```

W Linuksie alternatywą jest `sha256sum`. Hash potwierdza zgodność z zapisanym stanem pliku, nie jego autentyczność ani autorstwo.

Fikcyjny przykład z fotografią hali: pełnowymiarowa kopia z wcześniejszej publikacji stanowi mocną przesłankę dotyczącą pochodzenia. Pięć zgodnych cech publicznej infrastruktury wspiera opis sceny. Zegar urządzenia wskazuje 14:31, lecz bez informacji o strefie nie stanowi podstawy do podania dokładnej godziny. Stockowy awatar konta nie dowodzi, kto wykonał fotografię. Prawa do zdjęcia pozostają odrębnym pytaniem, które wymaga potwierdzenia dokumentacją licencyjną lub dodatkowymi materiałami od dostawcy.

| Pytanie                                | Przykładowy wynik             | Ograniczenie                       |
| -------------------------------------- | ----------------------------- | ---------------------------------- |
| Czy pliki przedstawiają tę samą scenę? | Zgodne cechy wizualne         | Kopia może być przekształcona      |
| Czy deklaracja czasu jest wiarygodna?  | Częściowa zgodność            | Brak strefy zegara urządzenia      |
| Czy obraz był już publikowany?         | Znaleziona wcześniejsza kopia | Nie musi być pierwszą publikacją   |
| Czy dostawca posiada prawa?            | Brak danych                   | Potrzebne potwierdzenie licencyjne |

Decyzja: nie traktuję technicznego podobieństwa ani wczesnej publikacji jako automatycznego dowodu autorstwa. Zwracam się do dostawcy o potwierdzenie praw i oryginalne materiały, jeśli są potrzebne do decyzji.

## Fix - jak dokumentuję ustalenia

Zamiast listy linków tworzę tabelę dowodową. Każda obserwacja ma źródło, datę pozyskania i opis ograniczeń. Oryginały przechowuję oddzielnie od kopii roboczych. Nie usuwam metadanych z oryginału, lecz sprawdzam je w kopii przeznaczonej do udostępnienia.

```yaml
case_id: FM-VISUAL-001
question: "Czy publiczna fotografia odpowiada deklarowanemu wydarzeniu?"
artifact: evidence/original.jpg
sha256: "<uzupelnij rzeczywistym hashem>"
acquired_at_utc: "<uzupelnij czasem pozyskania>"
observations:
  - claim: "Zgodnosc wygladu publicznego obiektu"
    source: "publiczna dokumentacja obiektu"
    confidence: medium
limitations:
  - "Niepotwierdzona data wykonania"
  - "Brak dokumentu licencyjnego"
conclusion: "Wymagana dodatkowa weryfikacja"
```

Przy publikacji materiałów sprawdzam także tło, odbicia, widoczne dokumenty, ekran urządzenia, miniaturę i metadane. W publicznej wersji raportu pozostawiam tylko informacje potrzebne do wyjaśnienia ustalenia. Szczegóły osobowe niepotrzebne do celu pomijam. Zbieranie informacji o osobach i rozpoznawanie biometryczne wymagają odrębnej oceny prawnej; nie utożsamiam publicznej dostępności z dopuszczalnością dowolnego przetwarzania.

W przypadku materiałów dotyczących wykorzystywania dzieci właściwą ścieżką jest oficjalne zgłoszenie, np. program Europolu Trace an Object, bez publikowania domysłów lub danych ofiar w mediach społecznościowych.

## Lessons learned

- Wynik wyszukiwarki jest kandydatem, nie ustaleniem.
- Identyfikator konta nie jest automatycznie identyfikatorem osoby.
- Podobieństwo obrazu nie dowodzi autorstwa ani tożsamości.
- Najstarsza odnaleziona publikacja nie musi być pierwszą.
- Metadane mogą być prawdziwe, zmienione, usunięte albo źle zinterpretowane.
- SHA-256 i perceptual hash odpowiadają na różne pytania.
- Autentyczność techniczna materiału nie oznacza prawdziwości opisu.
- Narzędzia forensics i AI wspierają hipotezy, nie zastępują dowodów.
- Brak danych jest pełnoprawnym wynikiem analizy.
- Zakres ustaleń powinien wynikać z pytania, a nie z liczby dostępnych narzędzi.

## Mini-checklist

- [ ] Zdefiniowałem pytanie i zakres analizy.
- [ ] Rozdzieliłem autorstwo, pochodzenie, kontekst i prawa do materiału.
- [ ] Zachowałem oryginał pliku.
- [ ] Obliczyłem i zapisałem SHA-256.
- [ ] Zapisałem datę pozyskania i źródło.
- [ ] Pracuję na kopiach roboczych.
- [ ] Sprawdziłem ograniczenia narzędzi i ryzyko false positives.
- [ ] Zweryfikowałem wyniki ręcznie.
- [ ] Poszukałem sprzeczności z hipotezą.
- [ ] Rozdzieliłem kopie obrazu od podobnych obrazów.
- [ ] Porównałem daty publikacji i indeksacji.
- [ ] Sprawdziłem EXIF, IPTC, XMP i dostępne informacje o pochodzeniu.
- [ ] Uwzględniłem niepewność strefy czasowej.
- [ ] Sprawdziłem, czy plik mógł być ponownie skompresowany.
- [ ] Zweryfikowałem odczyt OCR wzrokowo.
- [ ] Porównałem klatki filmu także ręcznie, jeśli dotyczy.
- [ ] Sprawdziłem zgodność deklarowanego publicznego miejsca w niezależnych źródłach.
- [ ] Oddzieliłem obserwacje od interpretacji.
- [ ] Zapisałem poziom pewności i luki.
- [ ] Usunąłem zbędne dane z kopii przeznaczonej do publikacji.
- [ ] Potrafię wyjaśnić podstawę każdego istotnego wniosku.
- [ ] Zakończyłem analizę, gdy odpowiedziałem na pytanie w granicach dostępnych dowodów.

## Dokumentacja i narzędzia

- [Sherlock](https://github.com/sherlock-project/sherlock) i [Maigret](https://github.com/soxoj/maigret) - mechanizmy dopasowań profili i ich ograniczenia.
- [TinEye](https://tineye.com/) i [Google Lens](https://lens.google/) - weryfikacja publicznych obrazów.
- [ExifTool](https://exiftool.org/) - dokumentacja tagów i poleceń.
- [ImageHash](https://github.com/JohannesBuchner/imagehash) - lokalne porównywanie obrazów.
- [FFmpeg](https://ffmpeg.org/documentation.html), [Tesseract](https://github.com/tesseract-ocr/tesseract) - analiza nagrań i OCR.
- [C2PA](https://c2pa.org/) - standard pochodzenia treści.
- [Forensically](https://29a.ch/photo-forensics/) - narzędzia analizy obrazu.
- [Geoportal](https://www.geoportal.gov.pl/), [OpenStreetMap](https://www.openstreetmap.org/) - publiczne dane przestrzenne.

## Model mentalny

Nie oceniam jakości OSINT liczbą znalezionych kont, zdjęć ani współrzędnych. Oceniam ją tym, czy potrafię odpowiedzieć na postawione pytanie, wskazać źródła, wykluczyć błędne hipotezy i uczciwie nazwać to, czego nie wiem.

**Dobry analityk nie wygrywa tym, że znalazł najbardziej przekonujące dopasowanie. Wygrywa tym, że potrafił sprawdzić, czy nie jest ono przypadkowe.**

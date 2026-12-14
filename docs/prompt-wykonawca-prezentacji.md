# Prezentacja projektu „Lotnisko Północ”

Przygotuj kompletną prezentację po polsku na 15 minut dla prowadzącego i grupy na kierunku AI. Zrób całą prezentację w jednym przebiegu. Trzej autorzy występują po 5 minut. Wybierz przykłady, które dobrze się opowiada przy schemacie i dają materiał do rozmowy z prowadzącym.

## Podstawa

Pracuj w repozytorium `airport-project`. Otwórz aktualny `output/pdf/lotnisko-polnoc.pdf` z `main`. W wersji z 1 grudnia 2026 r. dokument ma 46 stron fizycznych i 19 rozdziałów. Pobierz dane formalne z aktualnej strony tytułowej, a logo z `images/logo-pwr.png`. Wykorzystaj wybrane rysunki z `figures/`, np. plan lotniska, rzut wielokierunkowej obserwacji przejścia i rzut punktu kontroli bagażu. Jeżeli pełny rysunek jest za gęsty, wybierz fragment albo przerysuj go prościej na podstawie raportu.

Wymagania prowadzącego obejmują omówienie scenariuszy zagrożeń, wymagań i uzasadnienia doboru sprzętu oraz zastosowań AI. Dla głównych przykładów poprowadź słuchacza od obserwowanego zdarzenia przez dobór urządzenia do informacji dla operatora i jego reakcji. Na slajdzie zostaw jedno istotne ograniczenie lub przenieś je do notatek, jeśli pomaga w odpowiedzi na pytania.

## Podział po 5 minut

| Slajd i czas | Prowadzący | Co ma wybrzmieć |
|---|---|---|
| 1 · 1:00 | **Aleksander Łyskawa** | Tytuł i prosty plan z trzema miejscami: terminal, ogrodzenie i kontrola bagażu. Wprowadź problem krótkim pytaniem o to, skąd operator wie, czy zdarzenie wymaga reakcji. |
| 2 · 2:10 | Aleksander | Przykład kontroli dostępu przy drzwiach technicznych. Pokaż, jakie uprawnienie jest potrzebne, co robi czytnik i kontroler oraz jak działa mechaniczne wyjście. Dla wymagania podaj jeden konkretny przykład urządzenia z raportu. |
| 3 · 1:50 | Aleksander | Wymagania dla obrazu i zapisu. Na prostym zestawieniu pokaż, do czego służą kamery stałe, termowizja i kamera obrotowa. Jedna liczba, np. 7 dni zapisu dla 14 kamer, wystarczy do zilustrowania doboru. W notatkach zaznacz niezależność sygnalizacji pożarowej od monitoringu. |
| 4 · 1:30 | **Jakub Gilewicz** | Gdzie w projekcie działa AI. Schemat „obraz → wykrycie i śledzenie → reguła miejsca lub ruchu → ocena operatora”. Wyjaśnij różnicę między wykrywaniem obiektu a ustawioną przez człowieka regułą. |
| 5 · 1:40 | Jakub | Ruch pod prąd przy wyjściu z kontroli. Pokaż plan z kierunkiem ruchu i czterema widokami. Wyjaśnij zgłoszenie do operatora oraz ograniczenie przy zasłoniętym obrazie. Wyszukiwanie po kolorze ubrania przedstaw krótko jako osobną czynność wykonywaną przez operatora po zdarzeniu. |
| 6 · 1:50 | Jakub | Naruszenie ogrodzenia. Na uproszczonym planie pokaż, jak termowizja wspiera wykrywanie, a operator korzysta z kamery obrotowej, by ocenić sytuację. Wyjaśnij reakcję patrolu i ograniczenie działania w trudnych warunkach. |
| 7 · 2:00 | **Michał Klamecki** | Los jednej tacy, którą skierowano do dodatkowej kontroli. Porównaj obraz 3D ze skanera CT, automatyczne wskazanie podejrzanego miejsca i badanie śladów z wymazówki (ETD). Decyzję o skierowaniu tacy do kontroli dodatkowej podejmuje operator. |
| 8 · 1:30 | Michał | Co się dzieje po utracie zasilania. Pokaż, które funkcje są podtrzymywane i jak przewidziano kontrolowane zatrzymanie skanera. Powiąż dobrany sprzęt z wymaganiem ciągłości pracy. |
| 9 · 1:30 | Michał | Jak sprawdzilibyśmy projekt. Wybierz dwie konkretne próby z raportu, np. alarmy analityki w kilku warunkach i zachowanie systemu po zaniku prądu. Zakończ jednym zdaniem o tym, gdzie analityka pomaga, a za które decyzje odpowiada człowiek. |

Rozdziały źródłowe dla Aleksandra to **1–5**, dla Jakuba **6–12**, a dla Michała **13–19**. Przejścia między osobami wlicz w 15 minut. Przygotuj po jednym zdaniu przekazania głosu. Slajdy zapasowe do pytań są opcjonalne i pozostają poza limitem czasu.

## Język, skład i weryfikacja

- Białe tło, czarna typografia i najwyżej jeden stonowany kolor do wyróżnienia strzałek lub obszarów. Jeden czytelny krój bezszeryfowy i duże podpisy. Jeden temat na slajd. Na pierwszym slajdzie użyj przesłanego logo i nazwisk autorów. Używaj rysunków z projektu, prostych schematów i zbliżeń zamiast ozdobnych zdjęć.
- Zastępuj kody pomieszczeń ich nazwami. Mów „drzwi techniczne”, „stanowisko operatora” i „punkt kontroli bagażu”. Skrót lub ID dodaj tylko wtedy, gdy pomaga wskazać element na rysunku. Zostaw długie listy urządzeń i obliczenia w raporcie.
- Rozróżnij wykrywanie w kamerze, regułę, wyszukiwanie w nagraniach i decyzję operatora. Podobieństwo ubioru pomaga znaleźć fragment nagrania. Zawartość bagażu ocenia operator na podstawie obrazu ze skanera. Wyniki obliczeń przedstaw jako wartości dla przyjętych założeń, a próby odbiorowe jako planowane. Weryfikuj modele i liczby w bieżącym PDF-ie. Podaj rozdział lub rysunek źródłowy w notatkach do slajdu.
- Wyrenderuj slajdy i obejrzyj każdy w trybie pełnoekranowym lub na podglądzie o podobnym rozmiarze. Sprawdź czytelność etykiet na planach, kompletność polskich znaków i sumę czasów. Notatki powinny dawać konkretne zdania do powiedzenia i wskazywać, co pokazać na ilustracji.

## Pliki końcowe

- `output/prezentacja/lotnisko-polnoc.pptx` z edytowalnymi slajdami i notatkami prelegentów.
- `output/prezentacja/lotnisko-polnoc.pdf` z tych samych slajdów, jako kopia do wyświetlenia.
- `output/prezentacja/scenariusz.md` z numerem slajdu, osobą, czasem i podpowiedziami do mówienia, żeby zespół mógł przećwiczyć wystąpienie bez otwierania PowerPointa.

Zapisz pliki prezentacji w repozytorium. Zachowaj istniejące źródła i PDF raportu. Jeżeli zespół zleci publikację, dodaj wyłącznie pliki prezentacji do osobnego commita, aby współautorzy łatwo znaleźli i zrecenzowali materiał.

# Rozdziały 1–5 „Lotniska Północ” do omówienia z PDF-u

Pracuj w `/Users/aleklyskawa/Desktop/airport-project` na aktualnej kopii roboczej. Wystąpienie odbędzie się przez przewijanie raportu PDF. Przebuduj część I tak, żeby można było wskazać na ekranie każde omawiane miejsce, urządzenie lub etap reakcji. Wykonaj poprawki w LaTeX-u, przygotuj rysunki i zbuduj aktualny PDF.

## Układ stron

Zacznij każdy rozdział od tytułu i dużej grafiki, zanim pojawi się opis. **Jedna główna grafika na stronę.** Plan lotniska, rzut terminalu, zbliżenie, ilustracja poglądowa i schemat systemu mają dostać własne strony, jeśli są używane jako osobne widoki. Na stronie grafiki mogą być tytuł, podpis i legenda. Kolejny widok pokaż na kolejnej stronie. **Liczba stron jest dowolna.** Wykorzystaj dostępną powierzchnię, aby podpisy dało się odczytać z końca sali przy wyświetleniu całej strony.

W całym fragmencie stosuj pełne nazwy, np. „drzwi techniczne (DT1)”. Każdy zachowany kod miejsca, scenariusza lub linii podpisz na właściwym rysunku albo objaśnij w legendzie. W tekście dodaj klikalne odsyłacze do odpowiednich rysunków, szczególnie gdy opis jest na innej stronie. Zachowaj białe tło, czarne podpisy, czytelne strzałki i spójne kolory stref. Szczegóły techniczne potrzebne do obrony mogą zostać w tekście lub dalszych rozdziałach.

## Co pokazać

- **Rozdział 1 — orientacja.** Osobne strony z planem lotniska z góry, uproszczonym rzutem terminalu i istniejącą ilustracją poglądową. Podpisz drogę pasażera, strefy terminalu, płytę, ogrodzenie i wjazd służbowy.
- **Rozdział 2 — scenariusze zagrożeń.** Daj osobny duży rzut terminalu dla S1 i S2 oraz osobny duży rzut terenu dla S4 i S5. Zaznacz obszar pobytu w holu przy drzwiach technicznych, kierunek ruchu pod prąd, ogrodzenie i odcinek za bramą. S3 przedstaw jako wyszukiwanie w nagraniach po zdarzeniu. Pod każdym przypadkiem w tekście wyjaśnij, co pojawia się na ekranie operatora, jak sprawdza zdarzenie i kiedy reaguje.
- **Rozdział 3 — monitoring i AI.** Rozdziel duże widoki kamer w terminalu i na terenie. Zachowaj schemat czterech kierunków ujęć na osobnej stronie. Pokaż, gdzie algorytm wykrywa zdarzenie i gdzie dyżurny ocenia obraz. Zachowaj bilans 14 kamer i siedmiu dni zapisu.
- **Rozdział 4 — kontrola dostępu.** Pokaż na dużym rzucie przejścia personelu. Osobno pokaż zbliżenie na DT1 z kierunkiem wejścia na kartę i mechanicznym wyjściem. Jeśli omawiasz bramę i furtkę, pokaż je na osobnej stronie.
- **Rozdział 5 — pożar.** Zacznij od dużego schematu „czujka lub ostrzegacz → centrala → sygnalizatory i reakcja personelu”. Jeżeli pokazujesz drogę z holu na plac, daj jej osobny rzut i oznacz jako przebieg koncepcyjny do potwierdzenia.

## Odbiór

Sprawdź położenia w `figures/src/site.tex` i rozdz. 8, scenariusze w rozdz. 11, a punkt kontroli bagażu w rozdz. 13. Zachowaj poprawkę S1 po stronie holu przy DT1. Korzystaj z istniejących źródeł TikZ i ilustracji. Zakres edycji obejmuje rozdziały 1–5 i ich grafiki. Zachowaj treść strony tytułowej i rozdziałów 6–19, a spis treści pozwól przeliczyć automatycznie.

Zbuduj `output/pdf/lotnisko-polnoc.pdf`. Obejrzyj każdą stronę części I w trybie dopasowania całej strony do okna. Sprawdź czytelność podpisów, zgodność oznaczeń z tekstem i klikalne odsyłacze. Jeśli etykiety są za małe, wydziel kolejną stronę. Na koniec podaj ścieżkę PDF-u i fizyczne strony najważniejszych grafik. Zapisz wynik lokalnie do odbioru.

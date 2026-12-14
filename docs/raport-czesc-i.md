# Raport dla orkiestratora. Przebudowa części I

**23 listopada 2026.** Część I została przebudowana w LaTeX-u i sprawdzona w PDF-ie. Zakres obejmuje tytuł, spis treści i rozdziały 1–5. Część II jest podstawą planu. Część III nadal wymaga przebudowy.

## Poprawki po odbiorze

- **DT1 — rozdziały 4 i 5.** KD01 i KD02 umożliwiają przejście z placu do korytarza. Zwykłe wejście przez DT1 z korytarza do holu Z-AS wymaga karty z odrębnym uprawnieniem do Z-AS. Kontrolę przeniesiono na stronę korytarza. Od strony holu przyjęto mechaniczne wyjście przez DT1 do korytarza, a dalej przez KD02 i KD01 na plac, bez karty, PIN-u, zasilania ani sieci. Scenariusz pożarowy ma potwierdzić włączenie DT1 do tej drogi, przebieg, kierunek otwierania i przepustowość.
- **DT1 — uzgodnienie dla autora II.** Na rzucie F2 zachować położenie DT1. Uzgodnić adnotację o stronie czytnika oraz kierunkach kontroli i mechanicznego wyjścia. Kierunek ewakuacji nanieść po potwierdzeniu scenariusza pożarowego. W rozdziale 8 rozróżnić oba kierunki i zachować KT07 oraz strefę S1 po stronie holu. Uzgodnić próbę odmowy przy karcie z uprawnieniami KD01/KD02 bez uprawnienia do Z-AS oraz próbę mechanicznego wyjścia przy zaniku zasilania i łączności.
- **S4 — rozdziały 2 i 3.** L1 i L2 są granicami odniesienia dla ostrzeżenia i alarmu. Perimeter Defender działa na strefach detekcji, a SOC weryfikuje alarm ręcznie i w razie potrzeby ustawia kadr PTZ1. Autor II ma uzgodnić przypisanie stref i reguł do obu zdarzeń, rzeczywisty zasięg detekcji oraz wariant automatycznego prowadzenia PTZ1. Ustalenia trzeba odzwierciedlić w rozdziałach 6, 8 i 11 oraz na rysunkach, których dotyczą. [Instrukcja AXIS Perimeter Defender](https://help.axis.com/en-us/axis-perimeter-defender)
- **Odsyłacze — rozdziały 1, 3 i 4.** Odesłania prowadzą po nazwie do rysunków „Plan sytuacyjny” i „Terminal” w rozdziale 8, zgodnie z podpisami Rysunku 3 i Rysunku 4 w PDF-ie.
- **Weryfikacja poprawki.** `make pdf` i `git diff --check` przeszły. Końcowy `build/main.log` jest bez ostrzeżeń. Porównano zawartość PDF-u sprzed i po korekcie oraz obejrzano zmienione strony fizyczne 3, 4, 5, 7 i 9, w tym tabelę KD i odsyłacze. Dokument liczy 41 stron. Sumy kontrolne potwierdziły zachowanie planów, rozdziałów 6–18 i wspólnego składu. Treść podrozdziału o retencji jest identyczna z wersją sprzed poprawki.

## Stan początkowy i zakres zmian

- Start na `main`, HEAD `33d927bf966fff1c71fed50ec777a0c2ea613a1a`, ze zmianą części II `0e5633a`. W sprawdzonych katalogach repozytorium i nadrzędnych brak właściwego `AGENTS.md`. Początkowy `git status` wykazał zmieniony główny PDF (44 strony), dwa nieśledzone prompty części I i nieśledzoną kopię Overleaf. Stan plików zapisano w sumach SHA-256. Początkowy PDF zachowano w `/private/tmp/airport-part-i-baseline/lotnisko-polnoc-przed.pdf`.
- Zredagowano `sections/01-assumptions.tex` do `sections/05-fire.tex` oraz stronę tytułową w `main.tex`. Pola danych formalnych zachowują wartości z `metadata.tex`. W aktualnym PDF-ie spis treści przeliczono automatycznie.
- Do `sources` w `data/design.json` dodano tylko `S-ACS-LIC`. Eksport odtworzył bibliografię i rejestr urządzeń oraz zmienił znacznik sumy modelu w `generated/design-data.tex`. Dane modelu R1, jego makra merytoryczne i wcześniejsze źródła mają te same wartości.
- Wynik zapisano w `output/pdf/lotnisko-polnoc.pdf`. Porównano sumy plików rozdziałów 6–18, rysunków i ich źródeł, wspólnego stylu, README i ilustracji oraz zastanych nieśledzonych plików. Zgodność potwierdzono również dla zawartości `main.tex` poza blokiem tytułu i związanym z nim dawnym komentarzem. Zachowano dopisane w trakcie pracy przekazanie `docs/handoff-orkiestrator-czesc-i.md`.

## Przyjęty plan i liczby

- F1 i F2 obejrzano jako rysunki. Ich edytowalne pliki to `figures/src/fig-site.tex` i `figures/src/fig-terminal.tex`, ze wspólną geometrią i położeniami w `figures/src/site.tex`. Zestawienia nowej koncepcji są w rozdziałach 6–12. Obszar rysunku SITE ma 700 × 272 m. Opis części I korzysta z terminalu 60 × 30 m, stref Z-LS, Z-KB z PK1, Z-AS i Z-OP oraz odcinka OG1 o długości 300 m z wjazdem B1. Parkingu użyto wyłącznie jako kontekstu F1.
- W rozdziale 2 ujęto S1, S2, S4 i S5 jako zgłoszenia do oceny. S3 służy analizie nagrań po zdarzeniu. Próg 120 s przy DT1 jest założeniem scenariusza S1. Obserwację PATH1 opisano jako cztery kierunki ujęcia. Optyka KT03 i termowizji pozostaje opisana obliczeniowo w rozdziałach 10 i 11.
- W rozdziale 3 zestawiono KT01–KT08, KP01–KP03 i PTZ1. Dla 12 kamer pozostawiono profil zgodny z rozdziałem 7. Dziesięć strumieni po 6 Mb/s i dwa po 2 Mb/s dają 64 Mb/s zapisu. Siedem dni oznacza 4,8384 TB danych oraz 6,048 TB użytkowej pojemności z rezerwą 25%, w jednostkach dziesiętnych. Przyjęto przydział 8 TB użytkowych na nagrania bazowe. Każda dodatkowa kamera CT zapisująca stale przy 6 Mb/s zwiększa potrzebę o 0,4536 TB bez rezerwy i 0,567 TB z rezerwą. Przykłady z jedną i dwiema takimi kamerami dają odpowiednio 6,615 i 7,182 TB z rezerwą. Przykłady nie ustalają docelowej liczby kamer CT.
- W terminalu przyjęto po jednym kontrolerze i czytniku od strony dostępu dla każdego z sześciu przejść. KD03 i KD04 wymagają karty i PIN-u. Pozostałe przejścia terminalu korzystają z karty z uprawnieniem do danego przejścia, a na DT1 z odrębnym uprawnieniem do Z-AS. Wyjście w kierunku powrotnym jest mechaniczne. Powiązanie obrazu z konkretnymi drzwiami przyjęto dla KT07 przy DT1. SSWiN obejmuje dozór wejść, ruch w zamkniętym zapleczu i korytarzu, sabotaż oraz napad w SOC. SSP opisano funkcjonalnie, z lokalnym panelem i zasilaniem rezerwowym oraz jako przykład rodziny SATEL ACSP.

## Kompilacja

- `make pdf` zakończyło się poprawnie. PDF ma 41 stron fizycznych. Tytuł zajmuje stronę 1, spis stronę 2, a rozdziały 1–5 strony 3–9. Rozdział 6 zaczyna się od fizycznej strony 10, oznaczonej numerem 9 w stopce. Numeracja spisu odpowiada stopkom.

## Oględziny PDF-u

- Wyrenderowano i obejrzano strony fizyczne 1–10, w tym wszystkie tabele części I i przejście do rozdziału 6. Sprawdzono czytelność tytułu, spisu, polskich znaków, równania, odsyłaczy tekstowych i cytowań. W końcowym `build/main.log` brak ostrzeżeń LaTeX-a i komunikatów o przepełnieniu lub niedopełnieniu ramek. Dotychczasowy nagłówek wspólny wciąż pokazuje etykietę R1. Za decyzję o zmianie tego nagłówka odpowiada orkiestrator.

## Kontrola rachunku i oznaczeń

- Niezależny rachunek dziesiętny odtworzył 4,8384 TB, 6,048 TB oraz oba przyrosty dla kamery CT. Podgląd i odczyt pominięto w objętości zapisu. Listę 12 kamer porównano z tabelą rozdziału 8. Sześć przejść sprawdzono na F2 i w źródle TikZ, a opisy zdarzeń zestawiono z rozdziałem 11.

## Kontrola zakresu

- W rozdziałach 1–5 wyszukano odwołania do dawnej geometrii, stare identyfikatory i makra ilościowe R1. `git diff --check` przeszedł. Walidacja włączona w `make pdf` dotyczy modelu R1. Sprawdzenia nowego planu i rachunku przeprowadzono niezależnie.

## Zależności dla autora II

- Uzupełnić oznaczenia przejść na F2 według poniższej mapy. Współrzędne są środkami symboli KD w układzie T z `figures/src/site.tex`.

| ID | Punkt T [m] | Kierunek kontroli wejścia |
|---|---:|---|
| KD01 | (42, 0) | plac przed terminalem → wejście pracowników |
| KD02 | (42, 10) | wejście pracowników → korytarz techniczny |
| KD03 | (44, 7.5) | wejście pracowników → SOC |
| KD04 | (50, 14.5) | korytarz → IT z N0 |
| KD05 | (50, 24.5) | korytarz → zaplecze techniczne |
| DT1 | (40, 24.6) | korytarz techniczny → hol Z-AS |

- **B1, rozdz. 6, 7, 9, 11 i 12.** A1210 obsługuje jedno przejście przewodowe i do dwóch czytników OSDP. Uzgodnić odrębne sterowanie i zdarzenia bramy oraz furtki, sposób wyboru przejścia ze wspólnego czytnika na każdej stronie i zachowanie przy pracy lokalnej. Wariant z drugim A1210 i odrębnymi czytnikami oznacza dodatkowy port PoE+ w SP1, 30 W przydziału na porcie, do 25,5 W obciążenia urządzenia według modelu części II i dodatkową licencję. W rozdziale 9 doprecyzować rozróżnienie portu Ethernet kontrolera i przewodów OSDP czytników w T6. W S5 zweryfikować możliwość korelacji stanu bramy, reguły następstwa obiektów i zdarzeń KD. Do tego czasu operator porównuje obraz z rejestrem. [Karta A1210](https://www.axis.com/dam/public/69/69/1e/datasheet-axis-a1210-network-door-controller-en-US-509586.pdf) · [Instrukcja Object Analytics](https://help.axis.com/en-us/axis-object-analytics)
- **S4 i PTZ1, rozdz. 6, 8 i 11.** Katalogowe progi DRI opisują teoretyczną widoczność celu, a Perimeter Defender ma odrębne warunki działania. Zweryfikować zasięg S4 dla wybranego trybu aplikacji. Dla wariantu z kalibracją instrukcja podaje między innymi wymaganie dotyczące udziału sylwetki w wysokości obrazu. Zweryfikować także parę KP01–PTZ1 zgodnie z wymaganiami dotyczącymi wspólnego pola i położenia PTZ przed początkiem strefy detekcji kamery stałej. F1 umieszcza KP01 przy terminalu, a PTZ1 przy B1. Ujednolicić deklaracje w rozdz. 6 i 11, w tym obsługę zdarzeń KP02 przy użyciu zapamiętanej pozycji. Przyjęta w części I weryfikacja ręczna działa bez automatycznego prowadzenia. [Karta Q1972-E](https://www.axis.com/dam/public/7c/6e/e4/datasheet-axis-q1972-e-thermal-camera-en-US-555471.pdf) · [Instrukcja Perimeter Defender](https://help.axis.com/en-us/axis-perimeter-defender)
- **Kadry i porty, rozdz. 7, 10 i 11.** W S2 ocenić działanie KT03 przy zasłonięciu stóp, bo obliczenie w rozdziale 10 dotyczy obrazu górnej części ciała. Potwierdzić kadr KP03 dla L3 w poprzek drogi serwisowej. Axis określa P3265-LVE jako PoE klasy 3. Przydział 30 W w tabeli SP1 można nazwać założeniem z zapasem lub skorygować wspólnie z rozdziałem 12. Sprawdzić też rezerwę przełącznika N0 według faktycznej metody przydziału mocy na port i zgodność portu T8504-R z wymaganiami IEEE 802.3bt klasy 6 dla PTZ1. P3265-LVE pozostaje modelem odniesienia. Axis wskazuje modele następcze, więc ewentualna zmiana urządzenia wymaga wspólnego sprawdzenia optyki, profilu i PoE. [Wsparcie P3265-LVE](https://www.axis.com/products/axis-p3265-lve/support) · [Karta PTZ1](https://www.axis.com/dam/public/fd/a5/0c/datasheet-axis-q6355-le-ptz-camera-en-US-555456.pdf) · [Karta T8504-R](https://www.axis.com/dam/public/89/81/ca/datasheet-axis-t8504-r-industrial-poe-switch-en-US-308120.pdf)
- **Odsyłacze i interfejsy, rozdz. 6, 8 i 9.** Ujednolicić oznaczenia F1 i F2 z podpisami rysunków w PDF-ie. Stwierdzenie o obrazie wnętrza PK1 w rozdziale 6 uzależnić od doboru kamer CT przez autora III. W rozdziale 9 określić trasy SSP jako przyszły dobór. Rozdział 5 części I opisuje obszary ochrony, własne obwody SSP i ich funkcje bez tras instalacyjnych.

## Zależności dla autora III

- **Kontrola bagażu i retencja.** W rozdziałach 13–18 brakuje jeszcze opisu kontroli bagażu CT/ETD i doboru kamer nad CT. Ustalić ich liczbę, pola obserwacji, profil zapisu i uzasadniony okres przechowywania. Końcowy bilans połączyć z rozdziałami 3 i 7 oraz uwzględnić zasilanie, porty, licencje i ochronę nagrań. Sprawdzić osobno utratę łączności z VMS, awarię samego NAS i utratę PoE. Zapis na karcie wymaga działającej kamery, nośnika i odpowiedniej konfiguracji VMS. [Instrukcja AXIS Camera Station Pro](https://help.axis.com/en-us/axis-camera-station-pro#failover-recording)
- **Rozdz. 13, autonomia.** Oprzeć dobór centralnego UPS i UPS w SP1/SP2 na rozdziale 12 oraz ostatecznym wariancie B1. Porzucić bilans przewodu G01. Dla SSP ustalić odbiory SATEL ACSP, w tym czujki, ręczne ostrzegacze i sygnalizatory, według obszarów z rozdziału 5. Dla SSWiN ustalić czujki otwarcia i ruchu, napad, sygnalizację i nadzór instalacji. Dobrać baterie po określeniu rzeczywistego obciążenia obu central w dozorze i alarmie oraz uzgodnieniu wymaganego czasu podtrzymania. Dotychczasowe liczby elementów, bilanse pętli i akumulatory opisują R1.
- **Rozdz. 14, materiały.** Stare listy 8 kamer i 5 kontrolerów zastąpić doborami z części I/II, z rozliczeniem CT i B1 po ich uzgodnieniu. Bazowo 12 kamer Axis plus 6 kontrolerów terminalu i 1 kontroler polowy B1 w modelu części II daje 19 licencji Core Device przy serwerze na sprzęcie niezależnym. Uwzględnić osobno licencje Perimeter Defender na KP01/KP02 i opcjonalnego PTZ Autotracking, nośniki lokalne, światłowody, szafy oraz napęd i furtkę. [Zasady licencji AXIS Camera Station Pro](https://help.axis.com/en-us/axis-camera-station-pro-installation-and-migration-guide#license-needs)
- **Rozdz. 15–17, procedury, prywatność i próby.** Zamienić AI1, C08 i C01–C04 na procedury i próby dla właściwych scenariuszy S1–S5, KD01–KD05 i DT1 oraz przyjętych przejść B1. Uwzględnić obsługę nagrań z CT i wyszukiwania S3, rozdział zadań w PK1 i SOC, lokalną pracę SSP i SSWiN oraz swobodne wyjście. Plan prób dla nowej koncepcji oprzeć na jej danych. Obecny opis automatycznego sprawdzania, lista wejść SSWiN i część prób nadal korzystają z R1.

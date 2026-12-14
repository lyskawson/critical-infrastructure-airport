# Wykonawca części I projektu lotniska

Pracujesz w repozytorium `/Users/aleklyskawa/Desktop/airport-project`. Przebuduj technicznie i zredaguj po polsku część użytkownika: stronę tytułową, spis treści oraz rozdziały 1–5. Dopasuj ją do nowej części II przygotowanej przez współautora. Wykonaj zmiany w plikach, sprawdź wynik i przekaż raport orkiestratorowi.

## Cel i granice

Projekt ma przedstawiać ciekawą, przemyślaną koncepcję technologii bezpieczeństwa lotniska. Wyjaśniaj cel rozwiązania, miejsce zastosowania, działanie, przykładowy sprzęt i oprogramowanie, reakcję operatora oraz istotne ograniczenie. Zachowaj podstawowe obliczenia pomagające ocenić wybór. Ogranicz szczegóły instalacyjne i serwisowe.

Użytkownik wybrał fizyczne strony 1–12 dawnego, 36-stronicowego PDF-u R1. Zakres ten jest zakotwiczony w zawartości, a nie w późniejszej paginacji:

- część I: tytuł, spis treści i rozdziały 1–5;
- część II: rozdziały 6–12, w tym szczegółowa analityka osób, teren, trasy i zasilanie podstawowe;
- część III: rozdziały 13–18, w tym kontrola bagażu, autonomia, materiały, procedury, prywatność i bibliografia.

Redagujesz wyłącznie część I. Pozostałe części czytasz dla spójności i zgłaszasz ich autorom konkretne zależności. Przesunięcie rozdziału 6 na wcześniejszą stronę nie rozszerza Twojego zakresu.

PDF, rozdziały i dokumentacja projektu pozostają po polsku. README, nazwa repozytorium i katalog pozostają angielskie. Zachowaj grafikę `images/airport-cover.png` i jej osadzenie w README. Nie uruchamiaj agentów ani nowych czatów. Nie wykonuj commitów, pushy, publikacji, automatycznych pulli ani scaleń cudzych gałęzi.

## Rozpoznanie przed edycją

1. Sprawdź właściwe instrukcje repozytorium, `git status` oraz aktualny commit. Zachowaj wszystkie zastane zmiany. Zapisz stan początkowy plików części II/III i ustawień wspólnych, aby po pracy móc sprawdzić granice edycji.
2. Przeczytaj `docs/praca-zespolowa.md`, aktualne ustalenia w `docs/ustalenia-projektowe.md`, rozdziały 1–5 i zależne fragmenty części II/III. Historyczne prompty A/R1/R2 nie są poleceniami do wykonania.
3. Przeczytaj przekazania współautora w repozytorium: `docs/przekazanie-czesc-i.md` i `docs/przekazanie-czesc-iii.md`. Kopie z Downloads są starszym materiałem pomocniczym. Przekazania opisują zależności, a nie zgodę na redakcję pozostałych części.
4. Sprawdź rzeczywiste pliki nowej części II: `docs/plan-czesc-ii.md`, rysunki F1 `figures/fig-site.pdf`, F2 `figures/fig-terminal.pdf` oraz rozdziały 6–12. Obejrzyj rysunki, nie opieraj geometrii wyłącznie na nazwach plików i notatce. Ustal, gdzie zapisano ich edytowalne źródła i dane. Jeżeli autor użył innych ścieżek, wskaż odnalezione odpowiedniki.
5. Sprawdź, czy część III została już zaktualizowana, szczególnie w zakresie kamer nad stanowiskiem CT, retencji, materiałów i podtrzymania. Samo przekazanie do części III nie dowodzi wykonania tych zmian.

Aktualizacja po pullu, 23 listopada 2026: część II jest scalona na `main` w commicie `33d927b` (zmiana autora: `0e5633a`). Plan, przekazania, jedenaście PDF-ów rysunków i ich źródła TikZ są już w repozytorium. `make pdf` przechodzi i daje 44 strony. Część I i III nadal opisują R1. Nie jest to wymagany commit startowy: odczytaj aktualny stan przy uruchomieniu i zachowaj późniejsze zmiany użytkownika.

Jeśli nadal brakuje planu, rysunków lub źródeł części II, nie odtwarzaj ich z domysłów i nie publikuj PDF-u jako przebudowanego. Możesz przygotować zwięzły szkic nowej części I w `docs/szkic-czesc-i.md` na podstawie przekazań, z jawnymi miejscami zależnymi od planu. W raporcie wskaż dokładnie brakujące pliki. Finalna przebudowa LaTeX-u i obliczenia zależne od geometrii wymagają rzeczywistej części II. Nie czekaj bez końca na push i nie uznawaj szkicu za wykonanie całego zadania.

## Wspólny plan wynikający z przekazania

Poniższe dane traktuj jako opis współautora do porównania z jego rzeczywistymi plikami:

- Terminal 60 × 30 m, płyta postojowa, droga kołowania, fragment pasa oraz wybrany odcinek ogrodzenia `OG1` o długości 300 m. Nie wyprowadzaj z tego rozmiaru całego lotniska.
- Strefy: `Z-LS` landside, `Z-KB` kontrola z punktem `PK1`, `Z-AS` airside, `Z-OP` obszar operacyjny. Wyjaśnij polskie znaczenia i funkcje tych oznaczeń.
- Terminal obejmuje hol landside, pas kontroli, hol airside i zaplecze techniczne: korytarz z `DT1`, IT z `N0`, SOC, zaplecze oraz wejście pracowników. Dawne pomieszczenia R101–R107 i terminal T0 24 × 16 m nie są nowym planem.
- Wjazd służbowy `B1` w `OG1` zastępuje dawny `G01`; parking A02 nie należy do nowego zakresu ochrony. Parking narysowany na F1 jest wyłącznie kontekstem, więc nie dopisuj dla niego dawnych kamer i bilansów. Nie naprawiaj przy okazji historycznej geometrii bramy G01. Rozdział 8 i `figures/src/site.tex` opisują obszar rysunku SITE 700 × 272 m, nie całkowite wymiary lotniska.
- `KT01`, `KT02`: hol landside; `KT03`–`KT06`: cztery kierunki PATH1 na wyjściu z `PK1` do holu airside; `KT07`: drzwi `DT1`; `KT08`: hol airside.
- `KP01`, `KP02`: obserwacja termowizyjna ogrodzenia; `KP03`: linia `L3` przy `B1`; `PTZ1`: kamera obrotowa przy `B1`. Razem jest to 12 kamer opisanych przez część II.
- Scenariusze: S1 — pozostawanie przy `DT1`; S2 — ruch pod prąd przy `PK1`; S3 — wyszukiwanie osoby w nagraniach; S4 — naruszenie `OG1`; S5 — nieuprawniony ruch przez `B1`. Potwierdź szczegóły w rozdziale 11.

Nie zamieniaj mechanicznie każdego starego ID na nowe. Dawne i nowe punkty nie mają tych samych lokalizacji ani wszystkich funkcji. Przy rozbieżności przekazania z rysunkiem lub tekstem ustal jednoznaczne powiązanie; nierozstrzygniętą sprzeczność zgłoś jako zależność. Nie przeprojektowuj sam części II.

## Zakres zmian w rozdziałach

### Rozdział 1 Założenia obiektu

Krótko przedstaw funkcję lotniska, nowy układ terminalu i granice opracowania. Oprzyj opis na F1/F2. Oddziel wnętrze terminalu, kontrolę bagażu i wybrany fragment terenu operacyjnego. Nie opisuj tego jako pełnej ochrony pasa ani systemu kierowania ruchem lotniczym.

Usuń z bieżącego opisu nieaktualną geometrię R1, ochronę parkingu A02, ręczny G01 i ograniczenie do jednego scenariusza AI. Nie przenoś dawnej obsady, wysokości, klasyfikacji pożarowej i warunków środowiskowych na nowy obiekt bez uzasadnienia. Przyjmuj tylko założenia potrzebne do koncepcji; nie wymyślaj danych formalnych uczelni i autorów. Rozdziel zadania SOC, operatora kontroli bagażu i służby operacyjnej.

### Rozdział 2 Zagrożenia i cele ochrony

Zastąp rozbudowane uzasadnienia wykonawcze krótką tabelą: zdarzenie, miejsce, technologia, reakcja i ograniczenie. Powiąż ją z S1–S5 i z zagrożeniami dostępu, włamania, pożaru oraz awarii IT/energii.

S3 jest narzędziem wyjaśniania incydentu, a nie samodzielnym zagrożeniem. Dla S1 uwzględnij kontekst: czas przy drzwiach technicznych ma inne znaczenie niż oczekiwanie w kolejce. Nietypowy ubiór sam w sobie nie jest zagrożeniem. Nie nazywaj zwykłej listy ryzyk obliczoną macierzą, jeżeli nie definiujesz ocen i skali. Własne progi oraz cele wyraźnie oznacz jako założenia, nie wyniki prób.

### Rozdział 3 CCTV i rola analityki

Zorganizuj opis według funkcji: obraz widzialny w terminalu, kilka kierunków przejścia, termowizja granicy i PTZ do weryfikacji. Zwięźle uzasadnij przykładowe modele zgodne z częścią II. Nie przypisuj wszystkim kamerom rozdzielczości, kodeka, poboru mocy ani funkcji dawnego P3265-LVE.

Zamień stare tabele C01–C08 i pełne obliczenia piramid 3D na krótkie zestawienie nowych kamer, zadań i powiązania z planem. Obliczenie użyteczności obrazu dla KT03 już znajduje się w rozdziale 10, a termowizji w 11: krótko objaśnij cel jakościowy i odeślij do tych obliczeń, bez ich powielania. Nie deklaruj pełnego pokrycia ani identyfikacji człowieka bez podstawy. Cztery ujęcia PATH1 mają odpowiadać intencji prowadzącego obserwacji osoby z kilku stron; nie uzasadniaj na siłę krętej trasy. Szczegóły przejścia pozostają w rozdziale 10.

Krótko rozróżnij detekcję osoby, regułę czasu lub kierunku, wyszukiwanie po atrybutach wyglądu oraz śledzenie obiektu. Opisz pomoc dla operatora. Szczegółowe karty S1–S5 pozostają w rozdziale 11; nie powielaj ich i nie obiecuj rozpoznawania zamiarów, emocji, pewnej tożsamości ani automatycznego śledzenia między wszystkimi kamerami na żywo.

Przelicz retencję ze wzoru `S = suma bitrate × czas / 8`, z prawidłowymi jednostkami, rezerwą oraz pojemnością użytkową. Rozdział 7 przyjmuje 10 strumieni obrazu widzialnego po 6 Mb/s i dwa termowizyjne po 2 Mb/s, łącznie 64 Mb/s ciągłego zapisu. Przy siedmiu dniach daje to 4,8384 TB, a z rezerwą 25% 6,048 TB w jednostkach dziesiętnych. Potwierdź rachunek samodzielnie i użyj tych samych jawnych założeń. Drugiego strumienia podglądu i odczytu nagrań z tabeli pasma nie doliczaj do zapisywanej objętości. Jeżeli profile trzeba zmienić po sprawdzeniu sprzętu, wskaż również zmianę potrzebną w bilansie części II, zamiast wprowadzać dwie sprzeczne wersje. Dwanaście kamer z części II nie obejmuje ewentualnych dodatkowych kamer części III nad CT. Jeżeli ich liczba nie jest ustalona, podaj zakres wyniku, wpływ jednej dodatkowej kamery i zależność do domknięcia; nie ogłaszaj ostatecznego bilansu całego lotniska.

Sprawdź, które kamery rzeczywiście obsługują zapis lokalny i przy jakim zasilaniu. Nie utożsamiaj RAID z kopią zapasową ani utraty LAN z utratą PoE. Nie przenoś ograniczeń i wyników starego C08 na nowe kamery.

### Rozdział 4 Kontrola dostępu i SSWiN

Zachowaj kartę kryptograficzną oraz PIN w wybranych strefach. Wyjaśnij krótko ochronę karta–czytnik i czytnik–kontroler, bez instrukcji personalizacji kluczy i adresowania magistral. Biometria może pojawić się jako krótko oceniony wariant, bez dodawania jej do projektu.

Przygotuj jednoznaczną tabelę nowych przejść zgodną z F2: wejście pracowników, wejście do korytarza, SOC, IT, zaplecze i `DT1`, z uwzględnieniem rzeczywistego układu. Podaj ID, strony przejścia, metodę dostępu, sposób wyjścia i powiązanie z CCTV. Zachowaj znaczenie `DT1`; nie nadpisuj go nową numeracją. Nie kopiuj liczby czterech drzwi, pięciu kontrolerów i sześciu czytników z R1. Rozdziały 7 i 12 przyjmują sześć kontrolerów terminalu oraz oddzielny kontroler B1 w SP1. Dopasuj do tego tabelę przejść, jeśli potwierdza ją F2. Gdy potrzebna byłaby inna liczba lub wyposażenie, wskaż konkretny wpływ na liczbę portów i zasilanie do uzgodnienia z autorem II.

Dla `B1` uwzględnij opisany przez autora części II napęd i furtkę, kartę z PIN w obu kierunkach oraz lokalne sterowanie. Zweryfikuj rozdzielenie sterowania bramą i furtką, liczbę obsługiwanych przejść i rolę wspólnego czytnika. Nie przedstawiaj nieustalonego rozwiązania jako gotowego do wdrożenia. Rozróżnij kontrolę przejazdu od swobodnego wyjścia ludzi. Wyjście ewakuacyjne ma pozostać niezależne od karty, PIN-u, analityki i LAN. Zależności zasilania przekazuj do części II/III; nie przebudowuj ich bilansów.

SSWiN dostosuj do nowych pomieszczeń na poziomie koncepcji: ochrona wejść, ruch po zamknięciu, sabotaż i napad w SOC. Nie uzbrajaj czujek ruchu w stale użytkowanym pomieszczeniu. Usuń nieaktualną pełną listę 15 wejść i dawne lokalizacje PIR. Nie dodawaj kolejnych protokołów integracyjnych bez potwierdzenia ich obsługi.

### Rozdział 5 Sygnalizacja pożarowa

Zachowaj krótki opis funkcji SSP, rodzaju elementów, alarmowania i niezależności od IT. Możesz pozostawić rodzinę urządzeń jako przykład, jeśli jej przydatność jest potwierdzona. Usuń szczegółową numerację adresów, stare współrzędne, listę kabli pętli i wyliczenia pokrycia pomieszczeń R101–R107.

Nie przenoś 11 czujek, ośmiu sygnalizatorów, trzech ROP ani dawnej baterii jako doboru dla terminalu 60 × 30 m. Podaj funkcjonalne obszary ochrony i czytelny schemat przyczyna–skutek. Dokładny dobór nie jest warunkiem napisania koncepcji; nie zastępuj go pozornie dokładnymi liczbami.

Powiąż opis wyjść z nową listą przejść KD. Nie kopiuj wniosku R1 o DSO, transmisji do straży lub klasyfikacji budynku bez aktualnych założeń i sprawdzenia właściwych źródeł. Nie trzeba rozwijać analizy prawnej ponad potrzeby koncepcji. Nie deklaruj zgodności z normą na podstawie własnego promienia kontrolnego. Obliczenia podtrzymania pozostają w części III; przekaż jej autorowi zmienione założenia i urządzenia.

## Redakcja i pliki wspólne

Pisz naturalnym, rzeczowym polskim językiem akademickim. Wyjaśniaj skrót przy pierwszym użyciu, łącz technologię z konkretną potrzebą. Stosuj krótkie akapity; tabele zostaw dla porównań i zestawień. Usuń z części I instrukcje dla wykonawców, wzmianki o pakietach A/B/C, odbiorach agentów i wewnętrzne etykiety wersji, które nie pomagają czytelnikowi. Warunki i ograniczenia umieszczaj przy właściwym rozwiązaniu. Nie zastępuj treści serią pustych zapewnień o bezpieczeństwie.

Nie musisz zachować dokładnie 12 stron ani sztucznie wyrównywać objętości trzech autorów. Daj więcej miejsca CCTV i KD, a mniej szczegółom instalacyjnym SSP. Zachowaj główne rozdziały 1–5 i ich kolejność.

Edytuj przede wszystkim:

- `sections/01-assumptions.tex`;
- `sections/02-risk.tex`;
- `sections/03-cctv.tex`;
- `sections/04-access-intrusion.tex`;
- `sections/05-fire.tex`;
- fragment strony tytułowej w `main.tex`, jeżeli wymaga dopasowania do koncepcji.

Nie zmieniaj globalnej preambuły, fontów, marginesów, nagłówków, stopek ani formatowania całego dokumentu. Nie redaguj rozdziałów 6–18. Automatyczna zmiana spisu treści i numerów stron jest dopuszczalna. Nie zmieniaj kolejności włączeń pozostałych rozdziałów. Zastane problemy wspólnego składu zgłoś orkiestratorowi.

Część II świadomie pozostawia `data/design.json` i eksporty jako materiał pomocniczy R1. Nowa geometria jest w `figures/src/site.tex`, a nowe zestawienia i obliczenia bezpośrednio w rozdziałach 6–12. `sources` w JSON pozostaje źródłem wspólnej bibliografii. Zastosuj w części I ten sam poziom opracowania: krótkie jawne tabele i obliczenia nowej koncepcji, bez migracji całego JSON, geometrii i walidatora oraz bez tworzenia drugiego pełnego rejestru. Usuń z własnych rozdziałów wywołania makr R1, które zwracałyby nieaktualne pokoje, kamery lub ilości. Nie zmieniaj globalnych wartości takich jak `\CameraCount` i `\StorageNeed`, bo inne, jeszcze nieprzebudowane rozdziały wykorzystują je dla R1. Nie nadpisuj makr lokalnymi sztuczkami. Wspólne źródło geometrii i rysunki części II pozostaw bez zmian; jeżeli nowe oznaczenia drzwi wymagają uzupełnienia F2, przekaż dokładną mapę autorowi II.

Dopuszczalne są minimalne uzupełnienia wspólnego rejestru źródeł i wynikające z nich regenerowanie bibliografii, bez redakcji treści części III. Nie edytuj ręcznie plików generowanych. Każdą inną potrzebną zmianę wspólnego modelu zapisz jako konkretną zależność do uzgodnienia; nie rozszerzaj po cichu zakresu. Pozostałe rozdziały mogą jeszcze zawierać R1 — zgłoś ich miejsca i właściciela, zamiast je przepisywać.

Twierdzenia o funkcjach produktów sprawdzaj w aktualnej dokumentacji producentów. Rozróżniaj funkcję podstawową, opcję i licencję. Dla ewentualnych twierdzeń prawnych korzystaj z aktualnych źródeł urzędowych. Zachowaj identyfikatory nowych źródeł dodanych przez autora części II. Nie twórz fikcyjnych testów, pomiarów, integracji ani potwierdzeń skuteczności ML.

## Weryfikacja i przekazanie

Po edycji:

1. Skompiluj dokument poleceniem `make pdf`; wynik to `output/pdf/lotnisko-polnoc.pdf`, log ostatniego przebiegu to `build/main.log`. Rysunki PDF są w repozytorium i wystarczają po zwykłym pullu. `make figures` służy do ich odtworzenia po zmianie źródeł TikZ; nie regeneruj ich bez potrzeby. Sam pull nie przebudowuje głównego PDF-u. Eksport uruchamiany przez `make pdf` nadal dotyczy R1 i bibliografii. Nie omijaj błędów przez osłabienie walidatora. Zielony walidator R1 nie potwierdza poprawności nowej koncepcji. Oceń ostrzeżenia z końcowego `build/main.log`, bo przejściowe ostrzeżenia o nowych cytowaniach mogą zniknąć po automatycznych kolejnych przebiegach latexmk.
2. Sprawdź obliczenia retencji niezależnie, listę kamer, przejść oraz zgodność nazw z F1/F2 i S1–S5. Dla części I wyszukaj pozostałości starej geometrii, ID i makr. Historyczne notatki mogą pozostać.
3. Wyrenderuj i obejrzyj tytuł, spis oraz wszystkie strony rozdziałów 1–5. Sprawdź tabele, odsyłacze, polskie znaki i granicę z rozdziałem 6. Przejrzyj log kompilacji i `git diff --check`.
4. Porównaj zakres diffu ze stanem początkowym. Potwierdź brak redakcji części II/III i zmian globalnego stylu. Dodatkowe testy uruchamiaj tylko wtedy, gdy zmieniono dane lub narzędzia, których dotyczą. Nie pisz testów odtwarzających same zmiany stylistyczne.
5. Zapisz zwięzły raport `docs/raport-czesc-i.md`: stan początkowy, zmienione pliki, przyjęty plan i oznaczenia, założenia/liczby, wykonane kontrole oraz konkretne zależności dla autora II i III. Oddziel problemy części I od zastanych niespójności innych części.

Zwróć ścieżkę PDF-u i raportu, opis najważniejszych zmian oraz pozostałe zależności. Jeżeli przygotowałeś tylko szkic z powodu brakujących plików, powiedz to wprost. Nie ogłaszaj całego projektu gotowym, kiedy ukończyłeś tylko część I. Nie przebudowuj ZIP-u Overleaf, chyba że jest niezbędny do odtworzenia sprawdzonej wersji lub użytkownik zleci końcowe pakowanie.

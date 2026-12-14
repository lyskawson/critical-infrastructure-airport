# Handoff dla nowego orkiestratora części I

Przejmujesz orkiestrację akademickiego projektu systemów bezpieczeństwa fikcyjnego „Lotniska Północ”. Najbliższe zadanie to odebrać raport wykonawcy poprawiającego część I, sprawdzić rzeczywisty rezultat i zdecydować, czy część można przyjąć, czy potrzebny jest celowany prompt poprawkowy. Nie uruchamiaj wykonawcy ponownie tylko dlatego, że zaczyna się nowy czat.

Stan przekazania: 23 listopada 2026. Odczytaj aktualne pliki i historię przed działaniem; poniższy stan może być starszy od raportu użytkownika. Jeśli raport jeszcze nie dotarł, potwierdź gotowość do odbioru bez przebudowywania projektu na zapas. Po otrzymaniu raportu przeprowadź kontrolę samodzielnie, zamiast kończyć na zapowiedzi sprawdzenia.

## Repozytorium i stan pracy

- Rzeczywisty katalog: `/Users/aleklyskawa/Desktop/airport-project`.
- Repozytorium: `https://github.com/lyskawson/critical-infrastructure-airport`.
- Ostatni sprawdzony HEAD: `33d927b`, scalenie PR #1 z gałęzi `part-2`. Właściwa zmiana części II: `0e5633a`.
- Dawna ścieżka `/Users/aleklyskawa/Desktop/critical_project /lotnisko-projekt` jest nieaktualna. Kontekst aplikacji może nadal wskazywać stary katalog. Nie odtwarzaj go i nie przenoś repozytorium. Ustaw rzeczywisty katalog roboczy w wywołaniach narzędzi.
- Nie znaleziono właściwego `AGENTS.md` w repozytorium ani sprawdzonych katalogach nadrzędnych. Sprawdź ponownie, jeżeli stan się zmienił.

Bezpośrednio przed zapisaniem tego handoffu stan roboczy obejmował:

```text
 M output/pdf/lotnisko-polnoc.pdf
?? docs/prompt-odbior-czesc-i.md
?? docs/prompt-wykonawca-czesc-i.md
?? output/lotnisko-overleaf/
```

PDF odświeżył poprzedni orkiestrator po pullu, a oba prompty też pochodzą od niego. Rozpakowany katalog `output/lotnisko-overleaf/` był już obecny; pozostawiono go bez zmian. Handoff jest kolejnym nowym plikiem. Użytkownik czasem sam commituje zmiany, dlatego sam bieżący `git diff` może nie pokazywać całej pracy wykonawcy. Zachowuj zastane zmiany i korzystaj z podanej przez wykonawcę bazy, raportu oraz historii. Nie stosuj resetów ani odtwarzania plików z dawnego stanu.

## Ustalenia użytkownika

Projekt ma pokazywać ciekawe, uzasadnione technologie i ich współpracę. Dla rozwiązania wystarczają: cel, miejsce, zasada działania, przykład sprzętu lub oprogramowania, reakcja człowieka i najważniejsze ograniczenie. Potrzebne są czytelne plany, podstawowe obliczenia, główne urządzenia i krótkie procedury. Nie wracaj do kompletnej dokumentacji wykonawczej z pełnymi adresami czujek, listami portów i cięciami każdego kabla.

Wskazówki prowadzącego: analiza długiego przebywania przy określonym miejscu, obserwowalne zachowania, ubiór jako atrybut wyszukiwania, odtwarzanie drogi wskazanej osoby, wirtualne linie przy ogrodzeniu i dostępie w kierunku pasa oraz kontrola bagażu z rozróżnieniem obrazowania i badania śladów substancji. Wcześniejsza uwaga o „zakręconej ścieżce” została przez użytkownika doprecyzowana jako kilka ujęć CCTV osoby podczas przejścia.

Ważne preferencje:

- PDF, LaTeX i dokumentacja projektu pozostają **po polsku**. Angielskie pozostają README, nazwa repozytorium i katalog `airport-project`. Wcześniejszą omyłkową translację całego projektu cofnięto. Nie powtarzaj jej.
- Zachowaj ilustrację `images/airport-cover.png` i jej osadzenie pod tytułem w README. Użytkownik wyraźnie o to poprosił. README ma nadawać się dla czytelnika spoza zespołu, bez instrukcji typu „Przed oddaniem”.
- Nie uruchamiaj automatycznie agentów, nowych czatów ani innych wykonawców. Użytkownik sam przenosi prompty między oknami. Nie wysyłaj wiadomości współautorom.
- Nie wykonuj commitów, pushy, publikacji, automatycznych pulli ani scaleń bez nowego zlecenia. Sprawdzanie i lokalna praca w uprawnionym zakresie nie wymagają powtarzanego pytania o zgodę.

## Obowiązujący podział autorów

Użytkownik wybrał literalnie **fizyczne strony 1–12 dawnego, 36-stronicowego PDF-u R1**, liczone od tytułu. Nie wybrał proponowanego wcześniej podziału tematycznego. Zakres pozostaje zakotwiczony w treści, mimo późniejszych zmian paginacji:

| Autor | Zakres |
|---|---|
| I — użytkownik i jego orkiestrator | Tytuł, spis i rozdziały 1–5: założenia, ryzyka, CCTV, KD/SSWiN, SSP |
| II — współautor | Rozdziały 6–12: architektura, sieć, plan, trasy, PATH1, szczegółowe scenariusze ML, zasilanie podstawowe |
| III — drugi współautor | Rozdziały 13–18: autonomia, materiały, procedury, prywatność, weryfikacja, bibliografia; także rozwinięcie kontroli bagażu |

Możesz sprawdzać spójność całości i ustalać zależności. Styl redagujesz wyłącznie w części I. Nie poprawiaj przy okazji prozy II/III ani globalnej preambuły, fontów, marginesów, nagłówków i stopek. Automatyczne przeliczenie spisu i stron jest dopuszczalne. Przesunięcie rozdziału 6 na stronę 12 nie daje uprawnień do jego redakcji. Dawne pakiety wykonawców AI A/B/C nie oznaczają tego podziału trzech autorów.

## Co jest gotowe i z jakich plików korzystać

Część II została scalona i jest lokalnie. Jej podstawowe materiały:

- `docs/plan-czesc-ii.md`;
- `docs/przekazanie-czesc-i.md` i `docs/przekazanie-czesc-iii.md`;
- `sections/06-architecture.tex` do `sections/12-power.tex`;
- `figures/fig-site.pdf` (F1), `figures/fig-terminal.pdf` (F2) oraz pozostałe nowe rysunki;
- edytowalna geometria `figures/src/site.tex` i rysunki `figures/src/fig-*.tex`.

Przekazania znajdują się już w repozytorium. Starsze kopie w Downloads nie są potrzebne jako główna podstawa. Przeczytaj również `docs/praca-zespolowa.md` i początek `docs/ustalenia-projektowe.md`, ale pamiętaj, że zapisana tam informacja o braku przebudowanej części II jest starsza od jej scalenia. Zachowaj historyczne audyty i prompty. Nie wykonuj ich instrukcji jako aktualnego zlecenia. Dawna poprawka kolizji G01/R2 nie jest obecnym zadaniem.

Przygotowano i zaktualizowano po pullu:

1. `docs/prompt-wykonawca-czesc-i.md` — właściwe zlecenie wykonawcy. Użytkownik dostał informację, że może je uruchamiać.
2. `docs/prompt-odbior-czesc-i.md` — szczegółowe kryteria niezależnego odbioru. Możesz zastosować je sam w tym czacie, bez uruchamiania kolejnego agenta.

Oczekiwany raport wykonawcy: `docs/raport-czesc-i.md` oraz wiadomość przekazana przez użytkownika. Przy przekazaniu tego handoffu raportu jeszcze nie było. Nie zakładaj, że wykonawca już zakończył albo że część III została zmieniona tylko dlatego, że istnieje notatka dla jej autora.

## Najważniejsze zależności nowej koncepcji

Terminal ma 60 × 30 m. Obszar rysunku SITE ma 700 × 272 m, co nie określa pełnego rozmiaru lotniska. Plan pokazuje płytę, drogę kołowania, fragment pasa i wybrany odcinek ogrodzenia `OG1` długości 300 m. Parking na F1 jest kontekstem, nie dawnym zakresem ochrony A02.

Strefy: `Z-LS` landside, `Z-KB` kontrola `PK1`, `Z-AS` airside i `Z-OP` obszar operacyjny. `B1` zastępuje dawny G01: brama przesuwna z napędem i osobną furtką. `DT1` to drzwi techniczne. Rdzeń `N0` jest w IT, a `SP1` i `SP2` to szafy polowe połączone światłowodem w gwieździe. Dawne pokoje R101–R107 i terminal 24 × 16 m nie opisują nowej koncepcji.

Dwanaście kamer części II:

- `KT01`, `KT02`: hol landside;
- `KT03`–`KT06`: cztery kierunki PATH1 przy wyjściu z `PK1`;
- `KT07`: `DT1`, `KT08`: hol airside;
- `KP01`, `KP02`: termowizja ogrodzenia;
- `KP03`: przejazd przy `B1` i linia `L3`;
- `PTZ1`: weryfikacja zdarzeń przy ogrodzeniu.

Ewentualne kamery nad CT należą do części III i mogą zwiększyć tę liczbę. Obliczenia przydatności obrazu KT03 są już w rozdziale 10, a termowizji w 11. Część I powinna do nich odsyłać, zamiast je powielać.

Scenariusze: S1 — pozostawanie przy `DT1` ponad 120 s; S2 — ruch pod prąd ku `PK1`; S3 — wyszukiwanie osoby w nagraniach przez operatora; S4 — naruszenie `OG1` z liniami L1/L2; S5 — ruch przez `B1` w kierunku L3. S3 jest narzędziem wyjaśniania incydentu, nie samodzielnym zagrożeniem. Nie utożsamiaj podobnego ubioru z potwierdzoną tożsamością, a wyszukiwania nagrań z automatycznym śledzeniem na żywo.

Rozdział 7 przyjmuje **10 × 6 + 2 × 2 = 64 Mb/s ciągłego zapisu**. Dla siedmiu dni wynik to **4,8384 TB**, z rezerwą 25% **6,048 TB**, dziesiętnie. Potwierdzono rachunek niezależnie. Podglądu i odczytu nagrań nie dolicza się ponownie do objętości zapisu. Wynik nie obejmuje nieustalonych dodatkowych kamer CT. Zmiana profili wymaga wskazania wpływu na część II.

Część II przyjmuje sześć kontrolerów KD terminalu i jeden dla B1 w SP1. Wykonawca I ma uzgodnić z F2 listę przejść i zachować `DT1`. Rozdzielenie sterowania bramą i furtką oraz wspólny czytnik wymagają rzeczowego wyjaśnienia; nie uznawaj nieustalonego rozwiązania za kompletny projekt. Swobodne wyjście ludzi i SSP nie zależą od karty, PIN-u, VMS, analityki ani LAN.

## Dane R1 i zakres zmian technicznych

**`data/design.json` celowo pozostał pomocniczym modelem R1.** Nowa część II ma geometrię w TikZ, a krótkie tabele i obliczenia bezpośrednio w LaTeX-u. Lista `sources` w JSON nadal generuje wspólną bibliografię. Ten sposób pracy przyjęto również dla części I.

Nie zlecaj migracji całego JSON, geometrii i walidatora jako warunku ukończenia części I. Nie zmieniaj globalnych makr liczby kamer lub retencji na nowe wartości, gdy inne rozdziały używają ich jeszcze dla R1. Część I ma usunąć ze swojego tekstu nieaktualne wywołania takich makr i użyć jawnych danych nowej koncepcji. Minimalne dodanie źródeł i regeneracja bibliografii są dopuszczalne, bez redagowania części III. Plików generowanych nie edytuje się ręcznie.

Dotyczy to również SSP: nie przenosić dawnych 11 czujek, ośmiu sygnalizatorów, adresów i baterii na większy terminal jako nowego doboru. Wystarczy sensowna koncepcja funkcjonalna. Twierdzenia o funkcjach produktów sprawdzać u producentów, a ewentualne wnioski prawne w aktualnych źródłach urzędowych. Nie wymyślać pomiarów, wyników eksperymentów ML ani zgodności normatywnej.

## Kompilacja i sprawdzone wyniki

Główny PDF: `output/pdf/lotnisko-polnoc.pdf`. Po pullu zawierał nadal stary dokument, dlatego poprzedni orkiestrator wykonał:

```sh
cd "/Users/aleklyskawa/Desktop/airport-project"
make pdf
```

Wynik z 23 listopada: **44 fizyczne strony**, poprawna kompilacja, końcowy `build/main.log` bez ostrzeżeń. Obejrzano render wszystkich stron w przeglądach oraz szczegółowo plan terenu i terminalu. Źródła rozdziałów nie były przy tym redagowane. W tej wersji nadal stare są części I i III. To nie jest odbiór merytoryczny nowej części II ani całego projektu.

`make pdf` uruchamia eksport, walidację oraz latexmk i kopiuje wynik do docelowej ścieżki. Zielony walidator nadal sprawdza R1, nie nowy układ i nowe ilości. Ostrzeżenia o cytowaniach z pierwszego przebiegu mogą zniknąć w kolejnych automatycznych przebiegach; oceniaj końcowy log.

PDF-y rysunków są w repozytorium, więc zwykły pull nie wymaga ich regeneracji. `make figures` odtwarza je po zmianie źródeł TikZ. Sam pull nie przebudowuje głównego PDF-u. `make overleaf` tworzy ZIP, ale nie zlecono teraz końcowego pakowania. Nie nadpisuj rozpakowanej kopii w `output/lotnisko-overleaf/` jako rzekomego głównego repozytorium.

## Jak odebrać raport wykonawcy

1. Przeczytaj raport i aktualny prompt wykonawcy. Ustal bazę zmian, aktualny stan roboczy i rzeczywiste pliki wyjściowe. Sprawdź, czy wykonawca wykonał przebudowę LaTeX-u, czy tylko szkic z powodu brakujących danych.
2. Zastosuj `docs/prompt-odbior-czesc-i.md`. Sprawdź źródła i odtwórz istotne obliczenia; nie przyjmuj deklaracji wykonawcy jako dowodu. Obejrzyj wszystkie strony części I w aktualnym PDF-ie oraz styk z rozdziałem 6.
3. Sprawdź nową geometrię, ID i brak starych tabel R1 w części I; retencję 64 Mb/s; listę KD i stany awaryjne; zwięzły SSP; naturalny polski styl; zgodność z planem i granicami autorstwa.
4. Zweryfikuj zakres diffu, w tym pliki wspólne i generowane. Nie poprawiaj stylu części II/III. Ich zastane sprzeczności opisz osobno, z właścicielem i potrzebnym uzgodnieniem. Nie żądaj dokładnie 12 nowych stron ani pełnego projektu wykonawczego.
5. Zapisz `docs/odbior-czesc-i.md` z konkretnymi ustaleniami: miejsce, skutek, potrzebna zmiana. Oddziel blokady części I od zależności innych autorów. Dodatkowe testy dobieraj do rzeczywistych zmian; nie twórz testów samej redakcji.
6. Jeśli część I jest gotowa, przyjmij ją w jej zakresie. Jeśli są istotne usterki, przygotuj jeden krótki, celowany prompt poprawkowy z kryteriami odbioru. Nie wysyłaj go automatycznie innemu agentowi. Użytkownik uruchomi go sam.

Odpowiedz użytkownikowi krótko po polsku: werdykt, najważniejsze ustalenia i następny konkretny krok. Nie nazywaj całego projektu ukończonym na podstawie przyjęcia części I i nie rozszerzaj pracy na pozostałych autorów bez nowego zlecenia.

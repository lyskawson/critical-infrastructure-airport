# Odbiór części I projektu lotniska

Sprawdź rezultat wykonawcy pracującego według `docs/prompt-wykonawca-czesc-i.md` w repozytorium `/Users/aleklyskawa/Desktop/airport-project`. Przeprowadź niezależny przegląd i zapisz `docs/odbior-czesc-i.md`. Nie redaguj rozdziałów ani wspólnego modelu podczas tego odbioru. Nie uruchamiaj agentów, nowych czatów, commitów, pushy ani publikacji.

## Podstawa i granice

Przeczytaj właściwe instrukcje repozytorium, prompt wykonawcy, `docs/raport-czesc-i.md`, `docs/praca-zespolowa.md`, `docs/plan-czesc-ii.md`, `docs/przekazanie-czesc-i.md`, `docs/przekazanie-czesc-iii.md` i rzeczywiste rysunki F1/F2. Część II została scalona w `33d927b`; ustal, czy po tym commicie były dalsze zmiany. Obejrzyj odpowiednie strony PDF-u oraz źródła; raport wykonawcy jest opisem jego pracy, a nie dowodem wykonania kontroli.

Zakres użytkownika to tytuł, spis i rozdziały 1–5, odpowiadające fizycznym stronom 1–12 dawnego PDF-u R1. Nowa paginacja nie przesuwa tej granicy. Rozdziały 6–12 należą do autora II, a 13–18 do autora III. Projekt ma być koncepcją technologiczną po polsku. README, nazwy repozytorium i katalogu pozostają angielskie; grafika w README ma być zachowana.

Sprawdź stan roboczy i porównaj wynik ze wskazanym w raporcie stanem początkowym. Nie zakładaj, że aktualny `git diff` obejmuje całość pracy: użytkownik mógł już ją zacommitować. Gdy nie da się odtworzyć zakresu zmian, wskaż tę konkretną lukę w odbiorze.

## Kontrole merytoryczne

1. **Nowy obiekt.** Czy opis odpowiada rzeczywistemu planowi części II: terminal 60 × 30 m, strefy `Z-LS`, `Z-KB`/`PK1`, `Z-AS`, `Z-OP`, `OG1` i `B1`? Czy z bieżącego opisu usunięto terminal 24 × 16 m, ochronę parkingu A02 i G01? Kontekstowy parking na F1 może pozostać. Nie wymagaj usuwania ich z historycznych dokumentów. Nie przypisuj całemu lotnisku wymiaru znanego wyłącznie dla terminalu.
2. **CCTV.** Czy zadania kamer `KT01`–`KT08`, `KP01`–`KP03`, `PTZ1` są zgodne z planem? Czy rozróżniono obraz widzialny, termowizję i PTZ? Czy kilka kierunków PATH1 odpowiada nowemu położeniu przejścia? Czy opis jakości obrazu korzysta z nowej geometrii i odsyła do obliczeń w rozdziałach 10/11, zamiast powtarzać obliczenia R1 lub tworzyć zbędny duplikat?
3. **Retencja.** Przelicz ją samodzielnie z podanych bitrate, czasu, rezerwy i pojemności użytkowej. Sprawdź jednostki i zakres liczby kamer. Punktem odniesienia z rozdziału 7 jest 10 × 6 + 2 × 2 = 64 Mb/s zapisu: dla siedmiu dni 4,8384 TB, z rezerwą 25% 6,048 TB. Nie doliczaj strumieni podglądu i odczytu do pojemności nagrań. Dwanaście kamer części II nie oznacza automatycznie końcowej liczby z kamerami części III nad CT. Niezamknięte uzgodnienie może pozostać zależnością, ale wynik nie może być opisany jako ostateczny bilans wszystkich kamer. Zweryfikuj też twierdzenia o zapisie lokalnym i jego zasilaniu.
4. **Analityka i ryzyka.** Czy część I krótko wprowadza S1–S5 bez kopiowania kart z rozdziału 11? Czy S3 opisano jako narzędzie operatora? Czy odróżniono obserwowalne zdarzenie od oceny zamiarów, wyszukiwanie wyglądu od tożsamości oraz nagrania od śledzenia na żywo? Czy progi są jawnymi założeniami?
5. **KD i SSWiN.** Czy nowa lista przejść odpowiada F2 i zachowuje `DT1`? Czy liczby drzwi, kontrolerów i czytników wynikają z tej listy i odpowiadają przyjętym w części II sześciu kontrolerom terminalu oraz jednemu B1? Ewentualną zmianę trzeba wskazać wraz z wpływem na część II. Czy rozdzielono bramę, furtkę, uwierzytelnianie i swobodne wyjście? Czy opis awarii LAN i zasilania jest spójny? Czy SSWiN odnosi się do nowych funkcji pomieszczeń?
6. **SSP.** Czy jest to zwięzła koncepcja, a nie dawna tabela adresów dla nieistniejących pomieszczeń? Czy nie przeniesiono dawnych ilości i baterii bez uzasadnienia? Czy alarmowanie i wyjścia pozostają niezależne od analityki/IT? Czy wnioski prawne, o ile pozostawiono je w tekście, mają właściwe aktualne podstawy i założenia?
7. **Źródła i granice funkcji.** Sprawdź kluczowe twierdzenia w źródłach pierwotnych. Zwróć uwagę na opcjonalne licencje, właściwe modele i niepotwierdzone integracje. Nie wymagaj dowodu pełnej zgodności wykonawczej od koncepcji akademickiej; wymagaj, żeby tekst takiej zgodności bezpodstawnie nie deklarował.

## Redakcja i zakres zmian

Oceń, czy czytelnik rozumie, jakie technologie wybrano, gdzie działają, dlaczego są przydatne i co robi operator. Zgłaszaj konkretne fragmenty wymagające poprawy, bez narzucania kolejnej pełnej redakcji dla samych preferencji stylistycznych. W części I nie powinny zostać instrukcje dla agentów, opisy dawnych pakietów ani niepotrzebny żargon implementacyjny. Nie wymagaj dokładnie 12 nowych stron.

Sprawdź, czy wykonawca nie zmienił stylu części II/III, globalnych fontów, marginesów, nagłówków lub stopek. Minimalne uzupełnienia źródeł i automatyczna zmiana paginacji/spisu są dopuszczalne; wskaż inne zmiany wspólne. Nie traktuj błędu zastanego w części II/III jako uprawnienia do jego samodzielnego poprawienia.

## Kontrole techniczne i wynik

Sprawdź źródła, log kompilacji i wynikowy PDF. Jeżeli potrzebujesz własnej kompilacji, użyj osobnego katalogu roboczego i zachowaj dostarczone pliki. Obejrzyj wszystkie strony części I, tabele, polskie znaki, odsyłacze i przejście do rozdziału 6. Wyszukaj stare makra/ID w części I. Sprawdź zakres eksportu: JSON i makra globalne świadomie pozostają materiałem R1, a nowa koncepcja korzysta z geometrii TikZ i jawnych tabel w rozdziałach. Nie wymagaj migracji całego modelu w odbiorze części I. Poprawny walidator R1 nie jest kontrolą nowej geometrii ani nowych ilości. `make pdf` odświeża główny PDF; `make figures` jest potrzebne po zmianie źródeł TikZ, a nie po każdym pullu. Nie uruchamiaj całej serii dawnych testów bez związku ze zmianami.

W raporcie podaj:

- werdykt: **przyjęta**, **wymaga poprawek** albo **tylko szkic — brak części II**;
- ustalenia blokujące przyjęcie części I, każde ze wskazaniem pliku/miejsca, skutku i konkretnej poprawki;
- osobno zależności dla autorów II/III oraz zastane problemy globalne;
- wykonane kontrole i ścieżkę sprawdzonego PDF-u, o ile powstał.

Jeżeli nie ma istotnych ustaleń, powiedz to jasno. Nie twórz problemów dla wydłużenia raportu. Nie nazywaj całego projektu ukończonym na podstawie odbioru pierwszej części. Raport przekaż użytkownikowi; nie wysyłaj wiadomości innym autorom.

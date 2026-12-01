# Scenariusz prezentacji „Lotnisko Północ”

**15:00 łącznie.** Aleksander Łyskawa 5:00, Jakub Gilewicz 5:00, Michał Klamecki 5:00.
Przekazania głosu mieszczą się w czasie slajdów 5 i 10. Czasy przy wskazówkach liczymy od początku danego slajdu.

| Slajd | Osoba | Czas | Od początku wystąpienia |
| ---: | --- | ---: | --- |
| 1 | Aleksander Łyskawa | 0:45 | 0:00–0:45 |
| 2 | Aleksander Łyskawa | 0:45 | 0:45–1:30 |
| 3 | Aleksander Łyskawa | 1:15 | 1:30–2:45 |
| 4 | Aleksander Łyskawa | 1:00 | 2:45–3:45 |
| 5 | Aleksander Łyskawa | 1:15 | 3:45–5:00 |
| 6 | Jakub Gilewicz | 0:40 | 5:00–5:40 |
| 7 | Jakub Gilewicz | 0:55 | 5:40–6:35 |
| 8 | Jakub Gilewicz | 1:15 | 6:35–7:50 |
| 9 | Jakub Gilewicz | 1:30 | 7:50–9:20 |
| 10 | Jakub Gilewicz | 0:40 | 9:20–10:00 |
| 11 | Michał Klamecki | 0:50 | 10:00–10:50 |
| 12 | Michał Klamecki | 1:25 | 10:50–12:15 |
| 13 | Michał Klamecki | 1:15 | 12:15–13:30 |
| 14 | Michał Klamecki | 1:00 | 13:30–14:30 |
| 15 | Michał Klamecki | 0:30 | 14:30–15:00 |

## 1. Lotnisko Północ

**Aleksander Łyskawa** · **0:45** · 0:00–0:45 wystąpienia

**0:00–0:25** — Zadaj pytanie z dołu slajdu i zostaw chwilę na zastanowienie.

„Skąd operator wie, czy zdarzenie wymaga reakcji? Wyobraźcie sobie, że zaczynamy zmianę na lotnisku. Pracownik chce wejść przez drzwi techniczne. Później podróżny zawróci w przejściu, a na linii bagażowej pojawi się taca, którą trzeba sprawdzić.”

**0:25–0:45** — Przejdź do planu po zdaniu o zmianie.

„Na tych przykładach pokażemy, co odczytuje urządzenie, jaką informację dostaje operator i kto podejmuje decyzję. Najpierw zorientujmy się, gdzie dzieją się te sytuacje.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, strona tytułowa, rozdz. 1 i 2. Logo z images/logo-pwr.png. Kolejność zdarzeń to ilustracja fikcyjnej zmiany.

## 2. Trzy miejsca jednej zmiany

**Aleksander Łyskawa** · **0:45** · 0:45–1:30 wystąpienia

**0:00–0:27** — Pokaż terminal, następnie zaznaczony w nim punkt kontroli oraz ogrodzenie biegnące na prawo od budynku.

„Rysunek pokazuje fikcyjny port regionalny. Od strony drogi wchodzimy do terminalu. Wewnątrz pasażer przechodzi przez punkt kontroli bagażu do holu po kontroli. Płyta postojowa leży za terminalem, a wyróżniony odcinek ogrodzenia zaczyna się przy budynku.”

**0:27–0:45** — Wróć do terminalu. Zapowiedz pierwszy przypadek.

„Zaczynamy przed otwarciem odprawy. Pracownik wszedł już do korytarza technicznego i chce przejść do holu po kontroli. Czy karta, którą otworzył pierwsze drzwi, wystarczy i tutaj?”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 1 i rozdz. 8, rys. 3 i 4. Na slajdzie wycinek oryginalnego rysunku figures/fig-site.pdf. Położenie punktu bagażu wewnątrz terminalu na podstawie rys. 4.

## 3. Karta otwiera konkretne przejście

**Aleksander Łyskawa** · **1:15** · 1:30–2:45 wystąpienia

**0:00–0:25** — Prześledź górną strzałkę na schemacie.

„Dostęp do korytarza to dopiero pierwszy krok. Na tych drzwiach potrzebne jest uprawnienie do holu po kontroli. Pracownik przykłada imienną kartę kryptograficzną do czytnika od strony korytarza. Przy wejściu do pomieszczeń nadzoru i IT projekt przewiduje również PIN.”

**0:25–0:51** — Wskaż urządzenia po prawej w kolejności działania.

„Czytnik HID Signo 40K uwierzytelnia kartę. Kontroler AXIS A1210 sprawdza uprawnienie do przejścia, zwalnia zaczep po zgodzie i zapisuje wynik próby. Zasilony kontroler może sprawdzać lokalnie zapisane uprawnienia również wtedy, gdy chwilowo straci połączenie z serwerem.”

**0:51–1:15** — Wskaż dolną strzałkę. Przejdź do wymuszonego otwarcia.

„Z holu do korytarza wyjście działa mechanicznie, bez karty, prądu i sieci. Kierunek otwierania i użycie tych drzwi w ewakuacji wymagają potwierdzenia w scenariuszu pożarowym. Co jednak zobaczy dyżurny, jeśli ktoś spróbuje otworzyć drzwi siłą?”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 4 i 5. Rys. 4 w rozdz. 8 lokalizuje drzwi DT1 między korytarzem a holem.

## 4. Co dyżurny widzi przy wymuszonym otwarciu?

**Aleksander Łyskawa** · **1:00** · 2:45–3:45 wystąpienia

**0:00–0:27** — Na zbliżeniu rzutu wskaż drzwi i kamerę od strony holu.

„Kontroler zgłasza wymuszone albo przedłużone otwarcie. Dyżurny odczytuje nazwę przejścia, czas i stan drzwi. Ma też rejestr prób dostępu i kadr z kamery od strony holu. Te źródła pozwalają mu sprawdzić, czy ktoś rzeczywiście wymusił wejście.”

**0:27–1:00** — Przejdź wzrokiem przez trzy kroki po prawej.

„Jeżeli obraz i rejestr wyjaśniają zdarzenie, dyżurny zapisuje ocenę. Jeśli sytuacja nadal budzi wątpliwości, wysyła patrol, który sprawdza drzwi na miejscu. W tym przypadku zgłoszenie zaczęło się od stanu drzwi, a kamera pomaga je wyjaśnić. Innych kadrów będziemy potrzebowali w przejściu i przy ogrodzeniu.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 2, 4 i 16. Fragment rys. 4 („Terminal”) z drzwiami DT1 i kamerą KT07, figures/fig-terminal.pdf.

## 5. Jaki obraz pomoże operatorowi?

**Aleksander Łyskawa** · **1:15** · 3:45–5:00 wystąpienia

**0:00–0:32** — Pokaż trzy typy kamer w kolejności od góry.

„Kamera stała daje powtarzalny widok drzwi albo przejścia. W terminalu przykładem jest AXIS P3265-LVE. Kadr dobieramy tak, by ocenić sylwetkę i kierunek ruchu. Przy ogrodzeniu termowizja pomaga dostrzec obiekt także w ciemności. Kamerą obrotową operator zmienia kadr i przybliża wybrany fragment.”

**0:32–0:57** — Wskaż blok z retencją.

„Dla czternastu kamer przyjęliśmy siedem dni ciągłego zapisu. Przy przyjętych przepływnościach i rezerwie daje to około 7,18 terabajta. Stąd przydział 8 terabajtów pojemności użytkowej. Nagranie pozwala odtworzyć też to, co zdarzyło się tuż przed zgłoszeniem.”

**0:57–1:15** — Przypomnij o pożarze i przekaż głos Jakubowi.

„Sygnalizacja pożarowa działa lokalnie i niezależnie od monitoringu. Dyżurny reaguje od razu na alarm z panelu. Jakub pokaże teraz, co się zmienia, gdy pierwsze zgłoszenie przychodzi z kamery.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 3 („Kamery i cele obrazu”, „Zapis ciągły i retencja”) i rozdz. 5.

## 6. Podróżny zawraca po kontroli

**Jakub Gilewicz** · **0:40** · 5:00–5:40 wystąpienia

**0:00–0:22** — Wskaż na przekroju balustradę i sylwetki. Po pytaniu zostaw krótką pauzę.

„Odprawa już trwa. Podróżny wychodzi z kontroli, zatrzymuje się i zawraca. Czy operator ma dostać alarm już wtedy, gdy kamera zobaczy człowieka? W tym miejscu kamera widzi ludzi przez cały czas.”

**0:22–0:40** — Wskaż kadr kamery nad balustradą. Przejdź do schematu analityki.

„Dobieramy kadr tak, by dało się śledzić ruch i zobaczyć górną część ciała nad balustradą. Z tego obrazu da się odczytać, jak osoba się przesuwa. Dopiero reguła określi, który ruch jest istotny.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 10, rys. 6b, i rozdz. 11, scenariusz S2. Przekrój z oryginalnego figures/fig-path1.pdf. Cel projektu dla obrazu wynosi co najmniej 250 px/m na długości balustrad.

## 7. Kiedy detekcja staje się zgłoszeniem?

**Jakub Gilewicz** · **0:55** · 5:40–6:35 wystąpienia

**0:00–0:27** — Poprowadź wzrok przez obraz, detekcję i śledzenie.

„Model wykrywa w klatce człowieka lub pojazd. Śledzenie łączy położenia tego samego obiektu w kolejnych klatkach jednej kamery. W ten sposób wyznaczamy przebieg ruchu. Gdy ktoś znika za przeszkodą, śledzenie może się przerwać.”

**0:27–0:55** — Wskaż regułę, stanowisko operatora i wróć do zawracającej osoby.

„Człowiek wyznacza linię i wybiera kierunek, który ma wywołać zgłoszenie. Ta reguła wykorzystuje ruch wykrytego obiektu. Gdy warunek jest spełniony, system zarządzania obrazem pokazuje operatorowi zdarzenie i znacznik nagrania. Teraz nanieśmy tę regułę na rzut przejścia.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 6 i 11, rys. 7 („Przetwarzanie od obrazu do decyzji operatora”).

## 8. Cztery ujęcia jednego przejścia

**Jakub Gilewicz** · **1:15** · 6:35–7:50 wystąpienia

**0:00–0:28** — Najpierw pokaż zwykły kierunek ku holowi, potem strzałkę powrotu i cztery kamery.

„Zwykły ruch prowadzi od stanowisk do holu po kontroli. Reguła działa na kamerze od strony holu. Śledzony punkt przy stopach musi przeciąć linię w stronę stanowisk. Pozostałe kamery dają widok z tyłu i z obu boków, więc można sprawdzić, co naprawdę się stało.”

**0:28–0:58** — Przejdź do sekwencji zgłoszenia po prawej.

„Operator dostaje zdarzenie wysokiego priorytetu, dwa kadry oraz klip z chwilą przed zdarzeniem i po nim. Ocenia przebieg ruchu i kontaktuje się z kierownikiem zmiany kontroli. To kierownik decyduje o zatrzymaniu osoby i ewentualnej ponownej kontroli.”

**0:58–1:15** — Wróć do linii w poprzek przejścia.

„W tłoku bagaż lub inna osoba mogą zasłonić stopy. Dodatkowe kamery pomagają operatorowi przy ocenie, a zgłoszenie wciąż zależy od widoku z kamery od strony holu.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 10, rys. 6a, oraz rozdz. 11, scenariusz S2. Fragment oryginalnego figures/fig-path1.pdf. Reakcja w rozdz. 16.

## 9. Ruch przy ogrodzeniu po zmroku

**Jakub Gilewicz** · **1:30** · 7:50–9:20 wystąpienia

**0:00–0:30** — Wskaż kamery po obu stronach, linię zbliżania i ogrodzenie.

„Przenieśmy się na zewnątrz. Po zmroku ktoś zbliża się od strony publicznej. Dwie kamery termowizyjne obserwują odcinek z przeciwnych końców. Projekt przyjmuje AXIS Q1972-E z obiektywem 19 milimetrów. Przy założonych odległościach daje on więcej pikseli na odległym obiekcie.”

**0:30–1:04** — Pokaż przejście od planu do trzech kroków reakcji.

„Samo zbliżenie daje ostrzeżenie. Naruszenie przy ogrodzeniu daje alarm ze znacznikiem miejsca na mapie. Operator sprawdza obraz i korzysta ze zbliżenia kamery obrotowej AXIS Q6355-LE. Po potwierdzeniu wysyła patrol. Patrol weryfikuje sytuację na miejscu. W razie zagrożenia terenu operacyjnego o ruchu w tym rejonie decyduje służba operacyjna.”

**1:04–1:30** — Zwróć uwagę na warunki, w których sygnał będzie słabszy.

„Gęsta mgła, ulewny deszcz i mały kontrast termiczny mogą pogorszyć wykrywanie. Zasięg trzeba sprawdzić w próbach. Do oceny alarmu zakładamy ręczną weryfikację, a współpracę termowizji z automatycznym prowadzeniem kamery trzeba potwierdzić przy odbiorze.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 11, scenariusz S4 i rys. 9–10, oraz rozdz. 16. Wycinek oryginalnego figures/fig-perimeter.pdf. Automatyczne prowadzenie jako wariant do uzgodnienia w rozdz. 3, plan próby w rozdz. 18.

## 10. Po zdarzeniu operator wraca do nagrań

**Jakub Gilewicz** · **0:40** · 9:20–10:00 wystąpienia

**0:00–0:28** — Przejdź po trzech krokach. Podaj przykład dwóch podobnych kurtek przy bloku z wynikami.

„Po zgłoszeniu pozostawionego bagażu operator może podać zakres czasu, kamery i kolor kurtki. Dostaje klipy uporządkowane według podobieństwa. Dwie osoby w podobnym ubraniu mogą dać podobny wynik, więc operator sprawdza ujęcia i ich kolejność. Wyszukiwanie uruchamia ręcznie po zdarzeniu, w zapisanym materiale.”

**0:28–0:40** — Przekaż głos Michałowi.

„Skoro mowa o bagażu, Michał pokaże, jak wygląda decyzja operatora przy jednej tacy skierowanej do dodatkowej kontroli.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 10 i 11, scenariusz S3 („Wyszukiwanie osoby w nagraniach”), oraz rozdz. 17.

## 11. Jedna taca skręca do dodatkowej kontroli

**Michał Klamecki** · **0:50** · 10:00–10:50 wystąpienia

**0:00–0:25** — Na rzucie przesuń wzrok od podania tacy przez skaner do odbioru.

„Wróćmy do terminalu. Podróżny kładzie bagaż na tacy, a taśma przewozi ją do skanera. Zwykle po ocenie przez operatora taca trafia na odbiór. W naszym przykładzie algorytm wskazał miejsce w bagażu i operator nadal ma wątpliwość.”

**0:25–0:50** — Pokaż odgałęzienie od taśmy i stół kontroli dodatkowej.

„Operator kieruje tę tacę do sprawdzenia. Pracownik otworzy bagaż w obecności właściciela i obejrzy wskazane miejsce. Gdy trzeba zbadać próbkę, skorzysta z detektora śladów. Każda z tych czynności dostarcza innej informacji.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 13, rys. 12 i „Obieg bagażu”, oraz rozdz. 16. Na slajdzie oryginalny rzut punktu kontroli z figures/fig-pk1.pdf.

## 12. Co mówi skaner, a co mówi wymazówka?

**Michał Klamecki** · **1:25** · 10:50–12:15 wystąpienia

**0:00–0:30** — Pokaż po lewej obraz i trzy wymiary.

„Projekt przyjmuje skaner HI-SCAN 6040 CTiX. Tomografia pokazuje kształt i gęstość przedmiotów. Operator może obracać obraz. Jeśli rzeczy zachodzą na siebie, obejrzenie ich z innej strony ułatwia wyjaśnienie tego, co na płaskim rzucie się zlewa. To powód wyboru CT dla tej linii.”

**0:30–0:56** — Wskaż zaznaczenie podejrzanego miejsca na środkowej ilustracji.

„Algorytm skanera zaznacza obszar do obejrzenia. Operator ocenia obraz i decyduje, czy zwolnić tacę, czy ją skierować do dodatkowej kontroli. W naszym przykładzie podejmuje tę drugą decyzję.”

**0:56–1:25** — Wskaż próbkę po prawej. Zakończ przejściem do zaniku energii.

„IONSCAN 600 analizuje wymaz, czyli próbkę z powierzchni. Wynik dotyczy śladów substancji z zaprogramowanej listy. Gdy sprawdzenie wyjaśnia sytuację, pracownik zwalnia bagaż. Jeśli podejrzenie się utrzymuje, wstrzymuje wydanie i uruchamia procedurę. Kolejna taca jest już w tunelu, gdy nagle gaśnie zasilanie.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 13 („RTG czy CT”, „Trzy metody, trzy pytania”), rozdz. 15 i 16. Ilustracje na slajdzie są schematami metod.

## 13. Prąd znika, taca zostaje w tunelu

**Michał Klamecki** · **1:15** · 12:15–13:30 wystąpienia

**0:00–0:31** — Pokaż wiersze z terminalem, terenem i bateriami urządzeń.

„Centralny UPS Eaton utrzymuje sieć, monitoring, zapis, stanowisko operatora i kontrolery drzwi. W warunkach przyjętych w raporcie szacunek wynosi 45,6 minuty wobec celu 30 minut. Szafy terenowe mają lokalne UPS-y, a centrale alarmowe i detektor śladów korzystają z własnych baterii.”

**0:31–0:57** — Prześledź schemat u dołu od wstrzymania podawania do ponownego badania.

„Skaner ma osobny obwód bez podtrzymania roboczego. Kierownik zatrzymuje podawanie tac i ruch podróżnych. Taca z tunelu zachowuje status niesprawdzonej. Po powrocie prądu skaner przechodzi test startowy, a taca jest badana ponownie.”

**0:57–1:15** — Wskaż osobny obwód i przejdź do próby odbiorowej.

„Sposób kontrolowanego wyłączenia komputera skanera trzeba potwierdzić z producentem. Cały przebieg sprawdzilibyśmy z tacą pozostawioną w tunelu i systemem pod obciążeniem.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 14–16. Szacunek 45,6 min z krzywej Eaton 5PX1500IRT2UG2 z dwoma modułami baterii, przy 1076 W obciążenia projektowego (rozdz. 12).

## 14. Dwie próby przed odbiorem

**Michał Klamecki** · **1:00** · 13:30–14:30 wystąpienia

**0:00–0:30** — Wskaż lewą kolumnę. Porównaj normalne przejście z ruchem pod prąd.

„Odtwarzamy zwykły ruch i ruch pod prąd. Robimy to w dzień i w nocy, z bagażem i z ruchem grupowym. Niezależny obserwator oznacza przejścia na nagraniu. Porównujemy je ze zgłoszeniami. Liczymy trafienia, fałszywe alarmy i pominięcia, a także mierzymy opóźnienie.”

**0:30–1:00** — Wskaż prawą kolumnę. Przy ostatnim zdaniu przejdź do podsumowania.

„Potem symulujemy zanik zasilania przy obciążeniu projektowym. Sprawdzamy, czy UPS-y osiągają co najmniej 30 minut, jak zatrzymuje się kontrola i czy taca po wznowieniu trafia do ponownego badania. To są próby planowane. Ich wyniki pokażą, czy dobór sprzętu i ustawienia reguł spełniają cele projektu.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 18, tabela „Próby odbiorowe”. Rozdz. 11 podaje dla S2 cele precision i recall co najmniej 0,90 i p95 opóźnienia do 2 s. Rozdz. 16 opisuje przywrócenie pracy.

## 15. Skąd operator wie, kiedy reagować?

**Michał Klamecki** · **0:30** · 14:30–15:00 wystąpienia

**0:00–0:21** — Wskaż po kolei drzwi, ruch i tacę. Wróć do pytania z otwarcia.

„Przy drzwiach dyżurny zestawia stan przejścia z zapisem dostępu i obrazem. Przy ruchu pod prąd sprawdza klip, a kierownik zmiany podejmuje decyzję. Przy tacy operator ocenia obraz CT i w razie potrzeby kieruje bagaż do dodatkowej kontroli.”

**0:21–0:30** — Zakończ jednym zdaniem z dołu slajdu.

„Analityka wskazuje, co sprawdzić, a człowiek decyduje o reakcji i dopuszczeniu bagażu.”

**Źródła w raporcie i repozytorium**

- „Lotnisko Północ”, rozdz. 4, 11, 13 i 16. Podsumowanie ról w trzech przypadkach z prezentacji.

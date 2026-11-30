# Przekazanie: część III → części I i II

Część III (rozdz. 13–19) przeszła na plan z części II. Nowy rozdz. 13 opisuje kontrolę bagażu podręcznego, więc dawne rozdz. 13–18 mają teraz numery 14–19. W rozdz. 10–12 zmieniono tylko numery odwołań: czas podtrzymania jest w rozdz. 14, plan prób w rozdz. 18.

## Nowe urządzenia

| ID | Miejsce | Uwagi |
|---|---|---|
| `KT09` | ściana północna `PK1`, T (4,5; 19,6), kierunek 335° | stoły podania, wejście do CT, odbiór, maska na monitorze operatora CT |
| `KT10` | ściana północna `PK1`, T (39,5; 19,6), kierunek 205° | kontrola dodatkowa i ETD |
| CT | linia w `PK1`, x 12,5–15,8 | HI-SCAN 6040 CTiX, 2,8 kVA, osobny obwód 3 × 4 mm², bez UPS |
| ETD | kontrola dodatkowa | IONSCAN 600, bateria 1 h, poza siecią CCTV |

Rysunek `figures/fig-pk1.pdf` pokazuje wnętrze `PK1` w układzie T.

## Liczby zaktualizowane w częściach I i II

Zmiany naniesiono 1 grudnia 2026 w rozdz. 3, 6, 7, 8, 10, 11, 12 oraz na rysunkach sieci, architektury i terminalu.

| Miejsce | Było | Jest (14 kamer) |
|---|---|---|
| Rozdz. 3, retencja | 6,048 TB z zapasem | 7,182 TB, mieści się w 8 TB (rozdz. 3 już podaje ten wariant) |
| Rozdz. 6, warstwa czujników | dwanaście kamer | czternaście kamer |
| Rozdz. 7, PoE N0 | 252 W, 314 W z zapasem | 273 W, 341 W z zapasem, 17 z 24 portów |
| Rozdz. 7, port NAS | 128 Mb/s, 160 z zapasem | 152 Mb/s, 190 z zapasem |
| Rozdz. 7, port serwera VMS | 138 Mb/s, 173 z zapasem | 162 Mb/s, 203 z zapasem |
| Rozdz. 12, centralny UPS | 1076 W | bez zmian, obwiednia N0 zawiera pełny budżet PoE |

Kamery KT09 i KT10 należą do VLAN 10 i mają tory miedziane z `N0` jak pozostałe kamery terminalu.

## Założenia części III do uzgodnienia

- SSP: 36 czujek, 10 ROP, 12 sygnalizatorów (bilans baterii w rozdz. 14). Część I nie rozmieszcza elementów SSP. Po rozmieszczeniu bilans trzeba powtórzyć.
- SSWiN: sześć czujek PIR w części technicznej, jak w R1.
- KD: siedem kontrolerów A1210 (sześć przejść terminalu i `B1`), osiem czytników. Drugi kontroler dla `B1` (rozdz. 4) dodaje licencję i port PoE+ w `SP1`.
- UPS DIN w `SP1` i `SP2`: model niewybrany. Wymaganie: co najmniej 195 W, 30 min przy 156 W, zakres temperatur szafy zewnętrznej.

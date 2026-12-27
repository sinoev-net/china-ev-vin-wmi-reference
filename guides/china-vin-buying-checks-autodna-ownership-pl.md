# Sprawdzanie chińskich EV i PHEV po L-VIN przed zakupem w Polsce i UE (2026)

Dlaczego raporty **autoDNA** lub **carVertical** bywają puste dla aut sprowadzonych z Chin oraz co dokładnie sprawdza [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_buying_checks_pl) w bazach z Chin kontynentalnych.

Operatorem serwisu jest `SHINENUX HONGKONG COMPANY LIMITED` (Hong Kong BRN `76773348`).

## 1. Dlaczego europejskie bazy nie widzą historii sprzed eksportu

- **autoDNA** i **carVertical** odpytują polskie **CEP** oraz europejskie i amerykańskie rejestry ubezpieczeniowe dopiero po pierwszej rejestracji poza Chinami.
- Samochód elektryczny lub PHEV z Chin ma **17-znakowy numer L-VIN** (norma ISO 3779, pierwszy znak `L`) i przed wywozem był ubezpieczany wyłącznie u chińskich towarzystw.
- Pusty raport w bazie europejskiej oznacza brak wpisów po imporcie, a nie bezwypadkową przeszłość w Chinach.

Zestawienie i pełne porównanie: [Alternatywa autoDNA dla EV z Chin](https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=vin_buying_checks_pl) oraz [Dekoder 17-znakowego L-VIN z Chin](https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=vin_buying_checks_pl).

## 2. Co sprawdza SinoEV VIN w podziale na pakiety

| Pakiet | Zakres weryfikacji w Chinach kontynentalnych | Najważniejsze zastosowania |
| :--- | :--- | :--- |
| **Basic (bezpłatny)** | Wersja wyposażenia na rynek chiński, architektura napędu (EV, PHEV, EREV, benzyna), pojemność baterii kWh, chemia ogniw (LFP lub NMC) i deklarowany zasięg CLTC | Wykrycie mniejszej baterii, wersji flotowej lub błędnego rocznika przed zaliczką |
| **Plus** | Szkody komunikacyjne, szkody całkowite, zalania, daty pierwszej i ostatniej polisy OC w Chinach, **liczba przerejestrowań w Chinach**, użycie prywatne vs flotowe oraz oficjalne **akcje przywoławcze SAMR** | Weryfikacja historii szkodowej, zmian właściciela i wezwań bezpieczeństwa dla każdego potwierdzonego napędu |
| **Pro (EV, PHEV, EREV)** | Wszystko z pakietu Plus plus chmurowe dane BMS z okresu eksploatacji w Chinach: **SOH baterii (%)**, liczba cykli ładowania, udział szybkiego ładowania DC oraz alerty przyspieszonego zużycia | Wykrycie wyeksploatowanych baterii z chińskiego taxi (np. BYD, Hongqi E-QM5, Zeekr, Geely, Chery PHEV) |

- Porównanie pakietów: [Plany Basic, Plus i Pro](https://www.sinoev.net/vin/plans?utm_source=github&utm_campaign=vin_buying_checks_pl)
- Granice prefiksów H-VIN (`HXM`, `HLX`, `HJN`) sprawdzanych ręcznie przez `support@sinoev.net`: [Pomoc i zasady zwrotów](https://www.sinoev.net/vin/help?utm_source=github&utm_campaign=vin_buying_checks_pl)

## 3. Nowy kod WMI `LNN` (Chery Fulwin T9, Fulwin A8L, Jetour Shanhai L7 Plus)

W praktycznych zapytaniach eksportowych pojawia się prefiks **`LNN`** przypisany do **Chery Automobile Co., Ltd.** (obok `LVV` i `LVT`):

- Potwierdzone warianty PHEV obejmują m.in. **Chery Fulwin T9** (19 kWh Gotion High-Tech, ogniwa trójskładnikowe), **Chery Fulwin A8L** (18,67 kWh LFP Gotion High-Tech) oraz **Jetour Shanhai L7 Plus**.
- Strony referencyjne: [Dekoder WMI LNN](https://www.sinoev.net/vin/wmi/lnn?utm_source=github&utm_campaign=vin_buying_checks_pl) oraz [Wszystkie kody Chery VIN](https://www.sinoev.net/vin/brands/chery?utm_source=github&utm_campaign=vin_buying_checks_pl).

## 4. Najczęstsze modele sprawdzane przed importem

- [Zeekr 7X China VIN Check](https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=vin_buying_checks_pl)
- [Zeekr 9X China VIN Check](https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=vin_buying_checks_pl)
- [Auta spalinowe i hybrydowe z Chin](https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=vin_buying_checks_pl)
- [Szkody, zalanie i szkoda całkowita w Chinach](https://www.sinoev.net/vin/topics/chinese-ev-accident-flood-total-loss-check?utm_source=github&utm_campaign=vin_buying_checks_pl)

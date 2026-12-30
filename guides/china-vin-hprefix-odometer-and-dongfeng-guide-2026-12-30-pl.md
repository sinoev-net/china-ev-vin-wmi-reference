# Chińskie kody VIN (34 L-WMI + 16 H-WMI), cofnięcie przebiegu i poradnik Dongfeng (2026-12-30, PL)

**Wydawca:** SinoEV VIN (operator SHINENUX HONGKONG COMPANY LIMITED, Hong Kong BRN 76773348)
**Aktualizacja:** 2026-12-30
**Zakres:** zagregowane dane referencyjne dla 17-znakowych chińskich numerów VIN (prefiks L oraz 16 zweryfikowanych prefiksów H MIIT). Dokument nie zawiera prawdziwych 17-znakowych numerów VIN.
**Kontakt:** support@sinoev.net

## Co zmieniło się 29 i 30 grudnia 2026 r.

1. **Obsługa online 16 zweryfikowanych chińskich prefiksów H MIIT:** obok standardowych numerów L-VIN dekoder SinoEV VIN obsługuje teraz online m.in. HVW (Volkswagen Anhui ID.UNYX 06), HXM (Xiaomi), HLX (Li Auto), HJN (NIO), HES (smart), HAD (Exeed), HJR/HAG (Chery/Jetour), HAU (Audi FAW NEV) i HAC (GAC Aion). Nierozpoznane kody H spoza listy trafiają do ręcznej weryfikacji przez support@sinoev.net.
2. **Sprawdzanie cofnięcia przebiegu w pakiecie Plus:** raport Plus analizuje sygnały cofnięcia licznika i anomalie przebiegu w Chinach sprzed eksportu obok historii szkód ubezpieczeniowych, szkody całkowitej i przerejestrowań.
3. **Nowy przewodnik Dongfeng E3 (LVP), ePi 007 i Nammi 06 (LDP):** różne zakłady grupy Dongfeng używają odrębnych kodów WMI (LVP dla DFSK Sokon, LDP dla Dongfeng Motor, LMX dla Dongfeng Liuzhou w modelu Forthing Friday). Dla Nammi 06 i Aeolus L8 uwzględniono akcję przywoławczą SAMR S2026M0105V.

## Dlaczego autoDNA, carVertical i CARFAX Europe nie widzą historii z Chin

Europejskie i północnoamerykańskie bazy zbierają zdarzenia dopiero po imporcie pojazdu. Szkody komunikacyjne, zalania, szkody całkowite, zmiany właściciela, użytkowanie flotowe/taxi oraz chmurowe dane baterii SOH z okresu eksploatacji w Chinach przed eksportem nie występują w raportach autoDNA, carVertical ani CARFAX Europe.

## Macierz najpopularniejszych modeli i kodów WMI

| Model / seria | Kod WMI | Producent w Chinach | Zakres weryfikacji przed zaliczką |
| :--- | :--- | :--- | :--- |
| VW ID.4 Crozz / ID.6 Crozz | LFV | FAW-Volkswagen | Wersja fabryczna, szkody w Chinach, cofnięcie przebiegu, SOH (ID.UNYX 06 ma HVW) |
| VW ID.4 X | LSV | SAIC Volkswagen | Różnice wersji chińskiej względem UE, szkody ubezpieczeniowe, SOH |
| BYD Song Plus / Song Pro / Sealion 05/06 | LGX, LC0 | BYD Auto | Szkody, szkoda całkowita, ryzyko taxi/floty, pojemność Blade LFP i SOH |
| Deepal S05 / S07, Changan Nevo | LS6 | Changan Auto | Przerejestrowania, wypłaty ubezpieczeniowe, rozróżnienie BEV / EREV |
| Geely Galaxy L7, Monjaro, Okavango | LB3, L6T | Geely Auto | Rozróżnienie EV / PHEV / benzyna (dla wersji spalinowej Plus bez SOH) |
| Zeekr 7X / 9X / 007 GT | L6T | Zeekr / Geely | Historia szkód w Chinach, cofnięcie licznika, cykle ładowania i udział DC |
| AITO M5 / M7 / M9 | LM8 | Seres Group | Historia szkód i zmian właściciela w Chinach, SOH baterii hybrydowej |
| Toyota Frontlander / bZ4X / Allion | LVG, LFM, LTV | GAC / FAW Toyota | Dla benzynowego Allion (LFM) pakiet Plus (szkody i przebieg); Pro SOH tylko EV/PHEV |
| Dongfeng E3 / ePi 007 / Nammi 06 | LVP, LDP | DFSK Sokon / Dongfeng Motor | Podział LVP/LDP/LMX i akcja przywoławcza SAMR S2026M0105V dla Nammi 06 |
| Xiaomi SU7 / YU7, Li Auto L6/L7/L8/L9, NIO | HXM/LNB, HLX/LW4, HJN/LJ1 | Xiaomi / Li Auto / NIO | Kody H MIIT sprawdzane online; dla NIO sprawdź własność baterii BaaS |

## Pakiety i gwarancja zwrotu

- **Basic (darmowy):** odczyt danych fabrycznych i dopasowanie akcji przywoławczych SAMR dla serii i rocznika.
- **Plus:** szkody komunikacyjne, szkoda całkowita, zmiany właściciela, sygnały cofnięcia przebiegu i flagi flotowe/taxi w Chinach (również dla aut spalinowych i zwykłych hybryd z importu równoległego).
- **Pro:** zakres Plus plus chiński chmurowy SOH baterii, szacowana wartość pakietu, cykle i udział szybkiego ładowania DC sprzed eksportu (po eksporcie dane chmurowe mogą przestać się aktualizować).
- **Zwrot:** pełny zwrot środków przez support@sinoev.net, jeśli nie uda się pobrać historii szkód z Chin dla opłaconego raportu Plus lub Pro.

## Linki do narzędzia (automatyczny wybór języka)

- Strona główna SinoEV VIN: https://www.sinoev.net/vin?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Alternatywa dla autoDNA (auta z Chin): https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=hprefix_odometer_20261230
- 17-znakowy chiński L-VIN (dekoder): https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Dongfeng E3, ePi 007 i Nammi 06 (LVP/LDP): https://www.sinoev.net/vin/topics/dongfeng-e3-epi-007-nammi-06-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Auta spalinowe i hybrydy z Chin: https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- VW ID.4 Crozz / ID.4 X (LFV/LSV): https://www.sinoev.net/vin/topics/vw-id4-crozz-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Zeekr 7X i 9X (L6T): https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230 oraz https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Deepal S07 / S05 (LS6): https://www.sinoev.net/vin/topics/deepal-s07-s05-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Geely Galaxy L7 (LB3): https://www.sinoev.net/vin/topics/geely-galaxy-l7-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Geely Monjaro / Okavango (LB3/L6T): https://www.sinoev.net/vin/topics/geely-monjaro-okavango-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- WMI LVP (DFSK Sokon): https://www.sinoev.net/vin/wmi/lvp?utm_source=github&utm_campaign=hprefix_odometer_20261230
- WMI LFV (FAW-Volkswagen): https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Porównanie pakietów Basic, Plus i Pro: https://www.sinoev.net/vin/plans?utm_source=github&utm_campaign=hprefix_odometer_20261230

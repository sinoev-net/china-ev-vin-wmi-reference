# Sprawdzanie chińskiego L-VIN w Polsce: 31 kodów WMI i 4 kontrole przed zaliczką (PL, v1.5, 2026)

Aktualizacja: `2026-12-26` | Licencja: `CC-BY-4.0` | Operator: **SinoEV VIN** (`SHINENUX HONGKONG COMPANY LIMITED`, HK BRN `76773348`, `support@sinoev.net`).

Raporty carVertical, autoDNA oraz CARFAX Europe odczytują standardowy format 17 znaków chińskiego numeru VIN z literą `L`, ale nie łączą się z chińskimi ubezpieczycielami ani fabryczną telemetrią baterii SOH sprzed eksportu.

## 4 główne kontrole przed wpłatą zaliczki

- Brak rekordów w CARFAX dla chińskiego VIN: https://www.sinoev.net/vin/topics/carfax-no-records-china-vin?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226
- Wypadki, zalania i szkody całkowite w Chinach: https://www.sinoev.net/vin/topics/chinese-ev-accident-flood-total-loss-check?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226
- Cofnięty licznik przebiegu przed eksportem: https://www.sinoev.net/vin/topics/chinese-ev-odometer-rollback-check?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226
- Dokładna wersja wyposażenia, cena MSRP, bateria i SOH: https://www.sinoev.net/vin/topics/china-vin-exact-trim-msrp-battery-check?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226

## Najczęściej sprawdzane prefixy WMI w Polsce i UE (maskowane: `LGX******S*******`)

| WMI | Producent i modele | Link |
| --- | --- | --- |
| `LGX` | BYD Yuan PLUS, Sealion 06/07, Song PLUS, Dolphin | https://www.sinoev.net/vin/wmi/lgx?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LC0` | Fangchengbao Bao 5, Ti7, Denza, Song Pro DM-i | https://www.sinoev.net/vin/wmi/lc0?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `L6T` | Zeekr 001, 007 GT, 9X, 8X, Lynk & Co 900 | https://www.sinoev.net/vin/wmi/l6t?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LB3` | Geely EX5 EM-i, Galaxy M7, Boyue L | https://www.sinoev.net/vin/wmi/lb3?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LSJ` | SAIC MG4 EV, MG5, MG ZS EV | https://www.sinoev.net/vin/wmi/lsj?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LS6` | Deepal S05, S07, G318, Changan Nevo Q05/Q07 | https://www.sinoev.net/vin/wmi/ls6?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LS4` | Changan UNI-Z, CS75 Plus | https://www.sinoev.net/vin/wmi/ls4?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LMG` | GAC Motor / Trumpchi GS3, GS8, M8, E9 | https://www.sinoev.net/vin/wmi/lmg?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LFZ` | Leapmotor C10, C16, B10 | https://www.sinoev.net/vin/wmi/lfz?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `L1N` | XPeng G9, G7, G6, GX | https://www.sinoev.net/vin/wmi/l1n?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LTV` / `LVG` | FAW/GAC Toyota bZ3X, bZ4X, Frontlander, Levin | https://www.sinoev.net/vin/wmi/ltv?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 · https://www.sinoev.net/vin/wmi/lvg?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LVH` / `LHG` | Honda Ye S7, CR-V, e:NS1, e:NP1 | https://www.sinoev.net/vin/wmi/lvh?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 · https://www.sinoev.net/vin/wmi/lhg?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LRW` | Tesla Shanghai (Model 3, Model Y) | https://www.sinoev.net/vin/wmi/lrw?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |
| `LFV` / `LSV` | VW ID.4 CROZZ, ID.4 X, ID.7 Vizzion | https://www.sinoev.net/vin/wmi/lfv?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 · https://www.sinoev.net/vin/wmi/lsv?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 |

Pozostałe aktywne prefixy (`LS5`, `LVV`, `LVT`, `LM8`, `LW4`, `LNB`, `LJ1`, `LNA`, `LGW`, `LDP`, `LBV`, `LE4`, `LZW`, `LFP`) dostępne są pod https://www.sinoev.net/vin?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226.

Marki: https://www.sinoev.net/vin/brands/byd?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 · https://www.sinoev.net/vin/brands/zeekr?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 · https://www.sinoev.net/vin/brands/deepal?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226 · https://www.sinoev.net/vin/brands/toyota?utm_source=huggingface&utm_campaign=vin_pl_v15_20261226.

Dodatek Firefox (`v1.0.1`): https://addons.mozilla.org/addon/sinoev-vin-china-ev-decoder/ · Remote MCP (`v5.2.0`): `https://www.sinoev.net/api/vin/mcp`.

# 17-Digit China VIN Decoder & Verified WMI+VDS Prefix Reference (2026)

Any passenger vehicle manufactured in mainland China for domestic sale or parallel export carries a 17-character Vehicle Identification Number (VIN) under ISO 3779 and China GB 16735. Almost all China-built vehicles start with **L** (World Manufacturer Identifier `LA` to `LZ` and `L0` to `L9`), while 16 verified China MIIT new-energy codes start with **H** (`HVW`, `HXM`, `HLX`, `HJN`, `HES`, `HAD`, `HJR`, `HAG`, `HAU`, `HAC`, `HGL`, `HGS`, `HGX`, `HJ4`, `HLJ`, `H3V`).

Mainland China domestic insurance claims, flood or total-loss declarations, odometer rollback signals, and cloud EV battery State of Health (SOH) logs are not queried by CARFAX Europe, AutoCheck, carVertical, or autoDNA before export.

Online pre-check & full lookup tool: [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vds_ref_2026)

---

## 1. 17-Character China VIN Position Guide (Positions 1 to 17)

| Positions | Section | What It Encodes & How to Verify |
| :--- | :--- | :--- |
| 1 to 3 | WMI (World Manufacturer Identifier) | Identifies China assembly (`L` or verified MIIT `H` prefixes) and manufacturer (`LGX` BYD Auto, `LC0` BYD Auto Industry, `LFV` FAW-VW, `LSV` SAIC-VW, `HVW` VW Anhui, `L6T` / `LB3` Geely & Zeekr). |
| 4 to 8 | VDS (Vehicle Descriptor Section) | Encodes model platform, body style, restraint system, and motor or battery architecture. Combined with positions 1 to 3, the 8-character prefix maps to the factory model line. |
| 9 | Check Digit or Manufacturer Position | Mathematical ISO 3779 check digit (`0` to `9` or `X`) or China domestic/export manufacturer position used to detect transcription errors from listing photos. |
| 10 | Model Year Code | Standard ISO 3779 production-year letter or digit (letters `I`, `O`, `Q`, `U`, `Z` and digit `0` are omitted). |
| 11 | Assembly Plant Code | Identifies the specific mainland China assembly facility within the manufacturer network. |
| 12 to 17 | VIS Serial Number | Unique 6-digit chassis sequence linking mainland China insurance policies, workshop claims, SAMR recalls, and cloud BMS telemetry. |

---

## 2. Position 10 ISO Model Year Code Table (2020 to 2027)

| Position 10 Code | ISO Model Year | Pre-Export Verification Note |
| :--- | :--- | :--- |
| `L` | 2020 | Compare encoded year against mainland China first-insurance policy date |
| `M` | 2021 | Compare encoded year against mainland China first-insurance policy date |
| `N` | 2022 | Compare encoded year against mainland China first-insurance policy date |
| `P` | 2023 | Compare encoded year against mainland China first-insurance policy date |
| `R` | 2024 | Compare encoded year against mainland China first-insurance policy date |
| `S` | 2025 | Compare encoded year against mainland China first-insurance policy date |
| `T` | 2026 | Compare encoded year against mainland China first-insurance policy date |
| `V` | 2027 | Compare encoded year against mainland China first-insurance policy date |

---

## 3. Verified 8-Character WMI+VDS Prefix Reference (Positions 1 to 8)

All prefixes below list observed 8-character structural codes (positions 1 to 8) from SinoEV export VDS records, never full 17-character customer VINs.

| Brand | WMI | 8-Char Prefix (Pos 1 to 8) | Model | Powertrain | Observed Export Reference Specs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| BYD | `LGX` | `LGXCF6CD` | BYD Seal | EV | 160 kW, 520 km WLTP (510 km CLTC) |
| BYD | `LGX` | `LGXCD4C4` | BYD Seal U | PHEV | 26.6 kWh, 160 km CLTC (77 km WLTP) |
| BYD | `LGX` | `LGXCE4CC` | BYD Seagull (Dolphin Surf) | EV | 38.88 kWh, 405 km CLTC (322 km WLTP) |
| BYD | `LGX` | `LGXCE4DB` | BYD Yuan Plus (Atto 3) | EV | 150 kW |
| BYD | `LGX` | `LGXCE4CB` | BYD Song Plus | EV | 71.7 kWh, 135 kW |
| BYD | `LGX` | `LGXEK1C4` | BYD Yangwang U8 | EREV | 530 kW |
| BYD | `LC0` | `LC0CF4CD` | BYD Tang | EV | 86.4 kWh, 530 km WLTP, 328 kW |
| BYD | `LC0` | `LC0CF6CD` | BYD Han | EV | 521 km WLTP, 180 kW |
| Denza (BYD) | `LC0` | `LC0DH4CD` | Denza N7 | EV | 91.3 kWh, 702 km CLTC, 257 kW |
| Denza (BYD) | `LC0` | `LC0DF6CD` | Denza Z9 | EV | 100 kWh, 630 km CLTC, 710 kW |
| BYD | `LC0` | `LC0CE4DB` | BYD Yuan Plus | EV | 49.92 kWh, 430 km CLTC, 150 kW |
| VW China (FAW-VW) | `LFV` | `LFVVB9E6` | Volkswagen ID.4 Crozz | EV | 168 kW |
| VW China (FAW-VW) | `LFV` | `LFVTB9E6` | Volkswagen ID.4 | EV | 561 km WLTP, 125 kW |
| VW China (FAW-VW) | `LFV` | `LFVNA90K` | Volkswagen e-Bora | EV | 40 kWh, 100 kW |
| VW China (SAIC-VW) | `LSV` | `LSVFA6E9` | Volkswagen ID.3 | EV | 125 kW |
| VW China (SAIC-VW) | `LSV` | `LSVAX60E` | Volkswagen e-Lavida | EV | 100 kW |
| VW Anhui | `HVW` | `HVWJA1ER` | Volkswagen ID. UNYX | EV | 170 kW |
| Geely | `L6T` | `L6TE21SB` | Geely EX5 | EV | 160 kW |
| Geely | `L6T` | `L6T78CNW` | Geely Galaxy E5 | EV | 68.39 kWh, 610 km CLTC, 160 kW |
| Zeekr | `L6T` | `L6TBX201` | Zeekr X | EV | 447 km WLTP, 200 kW |
| Zeekr | `L6T` | `L6TZA1S5` | Zeekr 7X | EV | 610 km WLTP, 310 kW |
| Zeekr | `L6T` | `L6TDC202` | Zeekr 001 | EV | 400 kW |
| Zeekr | `L6T` | `L6TZC2S5` | Zeekr 7GT | EV | 652 km WLTP, 310 kW |
| Zeekr | `L6T` | `L6T795ND` | Zeekr 9X | PHEV | 458 kW |
| Geely | `LB3` | `LB377U2W` | Geely Geometry C | EV | SUV |
| Geely | `LB3` | `LB3P11SD` | Geely Starray EM-i | PHEV | SUV |
| Geely | `LB3` | `LB37852D` | Geely Monjaro | ICE | 188 kW |
| Deepal | `LS6` | `LS6CME0P` | Deepal S05 | EV | 485 km WLTP, 200 kW |
| Deepal | `LS6` | `LS6C3E0M` | Deepal S07 | EV | 467 km WLTP, 160 kW |
| Avatr | `LS6` | `LS6J3G0Y` | Avatr 07 | EV | 82.16 kWh, 610 km CLTC, 440 kW |
| XPeng | `L1N` | `L1NNSGHA` | XPeng G6 | EV | 68.5 kWh, 625 km CLTC (525 km WLTP), 218 kW |
| XPeng | `L1N` | `L1NSPGHB` | XPeng P7i | EV | 576 km WLTP, 203 kW |
| XPeng | `L1N` | `L1NNSGHB` | XPeng G9 | EV | 230 kW |
| Toyota (FAW) | `LFM` | `LFMKP14T` | Toyota bZ4X (FAW) | EV | 590 km WLTP, 150 kW |
| Toyota (FAW) | `LFM` | `LFMCU1BR` | Toyota Corolla Cross (FAW) | HEV | 115 kW |
| Toyota (GAC) | `LVG` | `LVGD3135` | Toyota bZ4X (GAC) | EV | 50.3 kWh, 590 km WLTP, 150 kW |
| Toyota (GAC) | `LVG` | `LVGD3DF6` | Toyota bZ3X (GAC) | EV | 164 kW |
| AITO (Seres) | `LM8` | `LM8C7C69` | Seres M5 (AITO M5) | EV | SUV |
| AITO (Seres) | `LM8` | `LM8F7E99` | AITO M7 | EREV | 230 kW |
| AITO (Seres) | `LM8` | `LM8F7G1B` | AITO M9 | EREV | 365 kW |
| Leapmotor | `LFZ` | `LFZ63AN5` | Leapmotor C10 | EV | 425 km WLTP, 160 kW |
| Leapmotor | `LFZ` | `LFZ63AV5` | Leapmotor C16 | EV | 74.9 kWh, 580 km CLTC, 215 kW |
| MG (SAIC) | `LSJ` | `LSJWH409` | MG4 EV | EV | 64 kWh, 350 km WLTP, 147 kW |
| MG (SAIC) | `LSJ` | `LSJA2439` | MG EHS | PHEV | 119 kW |
| Tesla Shanghai | `LRW` | `LRW3E7FS` | Tesla Model 3 | EV | 634 km CLTC (440 km WLTP), 188 kW |
| Tesla Shanghai | `LRW` | `LRWYGCFJ` | Tesla Model Y | EV | 593 km CLTC, 220 kW |
| Chery | `LNN` | `LNNABDBF` | Chery FX (Omoda E5) | EV | 150 kW |
| Chery | `LNN` | `LNNBBDAT` | Chery Tiggo 7 Pro | PHEV | SUV |
| Jaecoo | `LVV` | `LVVDD21B` | Jaecoo 7 | ICE | SUV |
| Dongfeng & Voyah | `LDP` | `LDP43A96` | Dongfeng Box (Nammi) | EV | 42.3 kWh, 310 km WLTP, 70 kW |
| Voyah | `LDP` | `LDP95C96` | Voyah Courage | EV | 81 kWh, 650 km CLTC (446 km WLTP), 160 kW |
| Kia China | `LJD` | `LJD2BA1F` | Kia EV5 | EV | 160 kW |
| Xiaomi | `HXM` | `HXMM3A08` | Xiaomi SU7 | EV | Sedan |
| Xiaomi | `HXM` | `HXML2A02` | Xiaomi YU7 | EV | 101.7 kWh, 705 km CLTC, 365 kW |
| Li Auto | `HLX` | `HLX32B14` | Li Auto L6 | EREV | 168 kW |
| Li Auto | `HLX` | `HLX33B12` | Li Auto L7 | EREV | 348 kW |
| NIO | `HJN` | `HJNNADMG` | NIO EL6 | EV | 396 km WLTP, 360 kW |
| NIO | `HJN` | `HJNNCDKH` | NIO ET5 | EV | 75 kWh, 585 km CLTC (451 km WLTP), 360 kW |

---

## 4. Direct Lookup & Reference Pages on SinoEV VIN

- [Free 17-Digit China VIN Decoder & Pre-Check](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vds_ref_2026)
- [17-Digit China L-VIN Decoding Guide](https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=vds_ref_2026)
- [BYD China VIN Decoder (LGX & LC0)](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vds_ref_2026)
- [LGX BYD Auto WMI Reference](https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=vds_ref_2026)
- [Volkswagen China VIN Decoder (LFV, LSV & HVW)](https://www.sinoev.net/vin/brands/volkswagen?utm_source=github&utm_campaign=vds_ref_2026)
- [LFV FAW-Volkswagen WMI Reference](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vds_ref_2026)
- [Video Walkthrough (YouTube, 2:44, 6-Language Captions): 17-Digit China L-VIN Decode & History Check (BYD LGX, VW ID.4 LFV, Zeekr 7X)](https://www.youtube.com/watch?v=pA2d_Co5xYk)

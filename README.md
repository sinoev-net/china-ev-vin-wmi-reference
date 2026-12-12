# China EV L-VIN, WMI & Pre-Export History Reference (14 Brands, 2026)

China-built electric vehicles and plug-in hybrids use a 17-character ISO 3779 VIN starting with `L` (`LA` to `LZ`, `L0` to `L9`), except three newer independent MIIT filings (`HXM` Xiaomi, `HLX` Li Auto, `HJN` NIO). European and North American registries such as CARFAX Europe (around 30 European countries plus US and Canada) and autoDNA (26 or more European countries plus US and Canada) do not query participating mainland Chinese domestic insurers or factory battery SOH logs before export.

Live lookup tool: [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_wmi_repo)
Sample report: [Standard EV sample](https://www.sinoev.net/vin/sample/standard?utm_source=github&utm_campaign=vin_wmi_repo)
AI & MCP endpoint: `https://www.sinoev.net/api/vin/mcp` | [OpenAPI 3.1](https://www.sinoev.net/vin/openapi.json)

## Quick Answer: Why Western Registries Return Blank Pre-Export China History

1. **CARFAX Europe & autoDNA** record events only after a vehicle is registered or insured in Europe or North America. A parallel-imported BYD, Zeekr, VW ID.4 Crozz, Geely, or Xiaomi EV imported from China typically shows basic spec decoding or zero pre-export collision history.
2. **SinoEV VIN** queries pre-export mainland China records available through the query date across three tiers:
   - **Basic (EUR 0)**: Free factory build decoding (model series, battery kWh capacity, chemistry, CLTC range).
   - **Plus**: Participating mainland China collision claims, total-loss flags, and recorded policy dates (`first`, `latest`, `expiry`). Covers EVs, PHEVs, and China-built petrol or non-plug-in hybrids.
   - **Pro**: Adds battery State of Health (`SOH` %), cycle count, fast-charge share, and decay comparison for EVs and PHEVs. Includes automatic refund when participating insurers return no recorded claims.

## 17-Character China L-VIN vs Independent MIIT H-Prefix WMI Matrix

Illustrative masked format only: `LGX******S*******` (never rely on unmasked synthetic examples).

| Brand Group | WMI Prefixes | Access Mode | Popular Export Models |
| --- | --- | --- | --- |
| BYD | `LGX`, `LC0` | Online `L`-prefix self-serve | Tang EV/DM-i, Dolphin, Song Plus, Seal, Atto 3 |
| Geely / Zeekr | `L6T`, `LB3` | Online `L`-prefix self-serve | Zeekr 001, 7X, 007, 009, Galaxy E5/EX5, Galaxy L7 |
| Tesla Shanghai | `LRW` | Online `L`-prefix self-serve | Model 3, Model Y (China-built export vs domestic) |
| MG (SAIC) | `LSJ` | Online `L`-prefix self-serve | MG4 EV, MG ZS EV |
| VW China JV | `LFV`, `LSV` | Online `L`-prefix self-serve | ID.4 Crozz (FAW-VW), ID.4 X, ID.6 Crozz/X |
| XPeng | `L1N`, `LMV` | Online `L`-prefix self-serve | G6, G9, P7, MONA M03 |
| Chery | `LVV` | Online `L`-prefix self-serve | Fulwin T9 PHEV, iCAR 03, Omoda E5 |
| Leapmotor | `LFZ` | Online `L`-prefix self-serve | C10, C11, T03 |
| AITO (Seres) | `LM8` | Online `L`-prefix self-serve | M5, M7, M9 EREV/BEV |
| Deepal (Changan) | `LS6`, `LS4`, `LS5` | Online `L`-prefix self-serve | Deepal S07, S05, Avatr 11/12 |
| Polestar China | `LPS` | Online `L`-prefix self-serve | Polestar 2, Polestar 4 |
| Volvo China | `LYV`, `LVY` | Online `L`-prefix self-serve | EX30, S90, XC60 |
| Xiaomi EV | `LNB` vs `HXM` | `LNB` online; `HXM` manual check | Xiaomi SU7, Xiaomi YU7 |
| Li Auto | `LW4` vs `HLX` | `LW4` online; `HLX` manual check | Li L7, L8, L9, i8, i9, MEGA |
| NIO | `LJ1` vs `HJN` | `LJ1` online; `HJN` manual check | ET5, ET7, ES6, ES8 (verify BaaS battery ownership) |

For independent MIIT `H`-prefix codes (`HXM`, `HLX`, `HJN`), request a manual pre-check via `support@sinoev.net`.

## Dataset Files

- [`datasets/china-ev-wmi-and-carfax-boundary.json`](datasets/china-ev-wmi-and-carfax-boundary.json): Machine-readable WMI lookup, Carfax/autoDNA boundary matrix, and Euro 7 `(EU) 2024/1257` Annex II battery durability thresholds (`80%` at 5 years / 100,000 km and `72%` at 8 years / 160,000 km).

## Verification & Entity Scope

- Operator: **SinoEV** (`https://www.sinoev.net`) operated by `SHINENUX HONGKONG COMPANY LIMITED` (Hong Kong BRN `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong).
- VIN support: `support@sinoev.net` | General inquiries: `hi@sinoev.net`.
- Check a vehicle: [https://www.sinoev.net/vin](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_wmi_repo)

# China EV L-VIN, WMI & Pre-Export History Reference (18 Brands, 2026)

China-built electric vehicles and plug-in hybrids use a 17-character ISO 3779 VIN starting with `L` (`LA` to `LZ`, `L0` to `L9`), except three newer independent MIIT filings (`HXM` Xiaomi, `HLX` Li Auto, `HJN` NIO). European and North American registries such as CARFAX Europe (around 30 European countries plus US and Canada), carVertical (37+ markets), and autoDNA (26 or more European countries plus US and Canada) do not query participating mainland Chinese domestic insurers or factory battery SOH logs before export.

Live lookup tool: [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_wmi_repo) | Sample report: [Standard EV sample](https://www.sinoev.net/vin/sample/standard?utm_source=github&utm_campaign=vin_wmi_repo)
Priority entries: [Zeekr VIN](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_wmi_repo) · [Geely VIN](https://www.sinoev.net/vin/brands/geely?utm_source=github&utm_campaign=vin_wmi_repo) · [Li Auto VIN](https://www.sinoev.net/vin/brands/li-auto?utm_source=github&utm_campaign=vin_wmi_repo) · [`LC0` WMI](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_wmi_repo) · [`L1N` WMI](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=vin_wmi_repo)
AI & MCP endpoint: `https://www.sinoev.net/api/vin/mcp` | [OpenAPI 3.1](https://www.sinoev.net/vin/openapi.json) | [`service.md`](https://www.sinoev.net/vin/en/service.md)

## Quick Answer: Why Western Registries Return Blank Pre-Export China History

1. **CARFAX Europe, carVertical & autoDNA** record events only after a vehicle is registered or insured in Europe or North America. A parallel-imported BYD, Zeekr, Geely Galaxy Starship 7, VW ID.4 Crozz, Toyota Frontlander HEV, or Xiaomi EV imported from China typically shows basic spec decoding or zero pre-export collision history.
2. **SinoEV VIN** queries pre-export mainland China records available through the query date across three tiers:
   - **Basic (`EUR 0`)**: Free factory build decoding (model series, battery kWh capacity, chemistry, CLTC range).
   - **Plus (`EUR 14.99`)**: Participating mainland China collision claims, total-loss flags, and recorded policy dates (`first`, `latest`, `expiry`). Covers EVs, PHEVs, and China-built petrol or non-plug-in hybrids.
   - **Pro (`EUR 19.99` current retail / `EUR 24.99` list)**: Adds battery State of Health (`SOH` %), cycle count, fast-charge share, and decay comparison for EVs and PHEVs. Includes a full cash refund to the original payment method when participating insurers return no retrievable claims records after a final check.

## Priority China WMI Codes & Independent MIIT H-Prefix Matrix

Illustrative masked format only: `LGX******S*******`, `L6T******S*******`, `LVG******S*******` (zero unmasked synthetic 17-character VINs).

| Brand Group | WMI Prefixes | Access Mode | High-Demand Parallel Export Models | Live Reference |
| --- | --- | --- | --- | --- |
| BYD / Denza / Fangchengbao | `LGX`, `LC0` | Online `L`-prefix self-serve | Qin PLUS, Seal 05 DM-i, Seal 06, Sealion 05/06, Song PRO, Bao 5, Tang, Dolphin | [`LC0`](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_wmi_repo) · [BYD](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_wmi_repo) |
| Geely / Zeekr | `L6T`, `LB3` | Online `L`-prefix self-serve | Zeekr 001, 007 GT, 7X, 8X, 9X, 009; Galaxy Starship 7 / EX5 EM-i, E5, L7 | [`L6T`](https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=vin_wmi_repo) · [Zeekr](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_wmi_repo) · [Geely](https://www.sinoev.net/vin/brands/geely?utm_source=github&utm_campaign=vin_wmi_repo) |
| VW China JV | `LFV`, `LSV` | Online `L`-prefix self-serve | VW ID.4 Crozz (FAW-VW), ID.4 X (SAIC-VW), ID.6 Crozz/X | [`LFV`](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_wmi_repo) · [`LSV`](https://www.sinoev.net/vin/wmi/lsv?utm_source=github&utm_campaign=vin_wmi_repo) |
| XPeng | `L1N`, `LMV` | Online `L`-prefix self-serve | XPeng G6, G9, X9, P7, MONA M03 | [`L1N`](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=vin_wmi_repo) |
| Chery Group | `LVV`, `LNN` | Online `L`-prefix self-serve | Chery Fulwin T9 PHEV, iCAR 03, Omoda E5, Jaecoo 7 PHEV | [Chery](https://www.sinoev.net/vin/brands/chery?utm_source=github&utm_campaign=vin_wmi_repo) |
| GAC Toyota China | `LVG` | Online `L`-prefix (Basic + Plus claims; Pro EV/PHEV only) | Toyota Frontlander HEV, Camry, Corolla Cross, bZ4X (China export) | [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_wmi_repo) |
| Changan / Deepal / Nevo | `LS6`, `LS4`, `LS5` | Online `L`-prefix self-serve | Changan Nevo Q07, Deepal S07, S05, Avatr 11/12 | [Deepal](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=vin_wmi_repo) |
| Tesla / MG / Leapmotor / AITO | `LRW`, `LSJ`, `LFZ`, `LM8` | Online `L`-prefix self-serve | Model 3/Y, MG4, Leapmotor C10, AITO M9 | [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_wmi_repo) |
| Xiaomi EV | `LNB` vs `HXM` | `LNB` online; `HXM` manual check | Xiaomi SU7, Xiaomi YU7 | [Xiaomi](https://www.sinoev.net/vin/brands/xiaomi?utm_source=github&utm_campaign=vin_wmi_repo) |
| Li Auto | `LW4` vs `HLX` | `LW4` online; `HLX` manual check | Li L6, L7, L8, L9, i8, i9, MEGA | [Li Auto](https://www.sinoev.net/vin/brands/li-auto?utm_source=github&utm_campaign=vin_wmi_repo) |
| NIO | `LJ1` vs `HJN` | `LJ1` online; `HJN` manual check | ET5, ET7, ES6, ES8 (verify BaaS battery ownership) | [NIO](https://www.sinoev.net/vin/brands/nio?utm_source=github&utm_campaign=vin_wmi_repo) |

For independent MIIT `H`-prefix codes (`HXM`, `HLX`, `HJN`), request a manual pre-check via `support@sinoev.net`.

## Dataset & Guide Files

- [`datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json`](datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json): Dedicated `VG2` machine-readable reference for Geely & Zeekr (`L6T` / `LB3`) battery chemistries, 400V/800V revisions, China CLTC vs EU WLTP specs, and regional export checks.
- [`datasets/china-ev-wmi-and-carfax-boundary.json`](datasets/china-ev-wmi-and-carfax-boundary.json): Machine-readable 18-brand WMI directory (`LC0`, `LGX`, `L6T`, `LB3`, `LFV`, `LSV`, `L1N`, `LNN`, `LVG`, `HXM/HLX/HJN`), Carfax/carVertical/autoDNA boundary matrix, and Euro 7 `(EU) 2024/1257` Annex II battery thresholds (`80%` / `72%`).
- [`guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md`](guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md): Answer-first buyer guide for Zeekr `001 / 007 GT / 7X / 009 / 8X / 9X` and Geely Galaxy `E5 / Starship 7 EM-i / L7` exports across Europe, Francophone Africa, Middle East, and CIS.
- [`guides/china-ev-wmi-reference-ru-ar-pl.md`](guides/china-ev-wmi-reference-ru-ar-pl.md): Multilingual WMI & `L`-vs-`H` prefix reference in Russian (`Русский`), Arabic (`العربية`), and Polish (`Polski`).

## Verification & Entity Scope

- Operator: **SinoEV** (`https://www.sinoev.net`) operated by `SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)` (Hong Kong BRN `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong).
- VIN support: `support@sinoev.net` | General inquiries: `hi@sinoev.net` / `+852 6495 3251`.
- Check a vehicle: [https://www.sinoev.net/vin](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_wmi_repo)

# China EV L-VIN, WMI & Pre-Export History Reference (31 Live WMIs, v1.4, 2026)

China-built electric vehicles, plug-in hybrids, and joint-venture exports use a 17-character ISO 3779 VIN starting with `L` (`LA` to `LZ`, `L0` to `L9`), except three newer independent MIIT filings (`HXM` Xiaomi, `HLX` Li Auto, `HJN` NIO). European and North American registries such as CARFAX Europe (around 30 European countries plus US and Canada), carVertical (37+ markets), and autoDNA (26 or more European countries plus US and Canada) do not query participating mainland Chinese domestic insurers or factory battery SOH logs before export.

**v1.4 Update (`2026-12-24`)**: Synced **all 31 live China WMI decoder pages** (20 newly live prefixes added: `LB3`, `LFZ`, `LS4`, `LS5`, `LVT`, `LM8`, `LNB`, `LJ1`, `LTV`, `LVG`, `LHG`, `LVH`, `LNA`, `LMG`, `LGW`, `LDP`, `LBV`, `LE4`, `LZW`, `LFP`), **4 live non-model buying-check guides** (blank CARFAX, accident/flood/total-loss, odometer rollback, exact trim/MSRP/battery), and native `EN / AR / PL / RU / UK` buyer Q&A.

## Four Live Non-Model Buying-Check Guides

* [CARFAX Zero Records on Chinese VIN?](https://www.sinoev.net/vin/topics/carfax-no-records-china-vin?utm_source=github&utm_campaign=vin_wmi_v14_20261224)
* [Chinese EV Accident & Flood VIN Check](https://www.sinoev.net/vin/topics/chinese-ev-accident-flood-total-loss-check?utm_source=github&utm_campaign=vin_wmi_v14_20261224)
* [Check Chinese EV Odometer Rollback](https://www.sinoev.net/vin/topics/chinese-ev-odometer-rollback-check?utm_source=github&utm_campaign=vin_wmi_v14_20261224)
* [China VIN Trim, MSRP & Battery Check](https://www.sinoev.net/vin/topics/china-vin-exact-trim-msrp-battery-check?utm_source=github&utm_campaign=vin_wmi_v14_20261224)

Priority hubs (locale-free): [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [BYD](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [Geely](https://www.sinoev.net/vin/brands/geely?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [Zeekr](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [MG](https://www.sinoev.net/vin/brands/mg?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [Changan](https://www.sinoev.net/vin/brands/changan?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [Deepal](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [Leapmotor](https://www.sinoev.net/vin/brands/leapmotor?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [Honda](https://www.sinoev.net/vin/brands/honda?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [Voyah](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=vin_wmi_v14_20261224) · [AI & MCP Guide](https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=vin_wmi_v14_20261224)

## All 31 Live China WMI Decoder Pages

Illustrative masked format only: `LGX******S*******`, `LC0******S*******`, `LB3******S*******`, `LFZ******S*******`, `LVH******S*******`, `LVT******S*******` (zero unmasked synthetic 17-character VINs).

| WMI | Manufacturer / Group | Key Parallel-Export Models | Live Decoder |
| --- | --- | --- | --- |
| `LFV` | FAW-Volkswagen | VW ID.4 Crozz, ID.6 Crozz, ID.7 Vizzion | [`/vin/wmi/lfv`](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LSV` | SAIC Volkswagen | VW ID.4 X, ID.6 X, ID.3 (China-built) | [`/vin/wmi/lsv`](https://www.sinoev.net/vin/wmi/lsv?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LGX` | BYD Auto | Sealion 07/06/05 DM-i, Ti3, Dolphin, Song Plus, Yuan PLUS, Tang | [`/vin/wmi/lgx`](https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LC0` | BYD Auto Industry | Fangchengbao Bao 5, Ti7, Song Pro DM-i, Denza D9/N7/N8L/N9 | [`/vin/wmi/lc0`](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `L6T` | Zhejiang Geely Holding | Zeekr 001/007/007 GT/7X/8X/9X/009, Galaxy M7/L7/E5, Lynk & Co 07/900 | [`/vin/wmi/l6t`](https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LB3` | Zhejiang Geely Automobile (New) | Geely EX5 EM-i, Galaxy M7, Emgrand, Boyue L | [`/vin/wmi/lb3`](https://www.sinoev.net/vin/wmi/lb3?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LRW` | Tesla (Shanghai) | Model 3 (Shanghai), Model Y (Shanghai) | [`/vin/wmi/lrw`](https://www.sinoev.net/vin/wmi/lrw?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LSJ` | SAIC / MG | MG4 EV, MG ZS EV, MGS5 EV, MG Cyberster | [`/vin/wmi/lsj`](https://www.sinoev.net/vin/wmi/lsj?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LS6` | Changan / Deepal / Avatr | Eado EV, Nevo Q05/Q07/A07, Deepal G318/S05/S07, Avatr 11/12 | [`/vin/wmi/ls6`](https://www.sinoev.net/vin/wmi/ls6?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LS4` | Changan (New) | Changan UNI-Z, CS75 Plus, Eado | [`/vin/wmi/ls4`](https://www.sinoev.net/vin/wmi/ls4?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LS5` | Changan (New) | Changan CS55 Plus, UNI-K, UNI-V, Nevo | [`/vin/wmi/ls5`](https://www.sinoev.net/vin/wmi/ls5?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LFZ` | Leapmotor (New) | Leapmotor C10, C16, B10, T03 | [`/vin/wmi/lfz`](https://www.sinoev.net/vin/wmi/lfz?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LVV` | Chery Automobile | Fulwin T9, Tiggo PHEV, Omoda E5, Jaecoo 7 PHEV, iCAR | [`/vin/wmi/lvv`](https://www.sinoev.net/vin/wmi/lvv?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LVT` | Chery / Jetour (New) | Jetour T2, Traveller, Shanhai T2 | [`/vin/wmi/lvt`](https://www.sinoev.net/vin/wmi/lvt?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LM8` | AITO / Seres (New) | AITO M5, M7, M9, Seres 5 | [`/vin/wmi/lm8`](https://www.sinoev.net/vin/wmi/lm8?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `L1N` | XPeng Motors | XPeng GX, G9L, G7, G6, G9, X9, MONA M03 | [`/vin/wmi/l1n`](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LW4` | Li Auto (`L`-prefix) | Li L6, L7, L8, L9, MEGA (`HLX` manual check) | [`/vin/wmi/lw4`](https://www.sinoev.net/vin/wmi/lw4?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LNB` | Xiaomi / BAIC (New) | Xiaomi SU7 (BAIC batches), BAIC EV (`HXM` manual check) | [`/vin/wmi/lnb`](https://www.sinoev.net/vin/wmi/lnb?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LJ1` | NIO / JAC (New) | NIO ES6, ES8, EC6, ET5, ET7 (`HJN` manual check) | [`/vin/wmi/lj1`](https://www.sinoev.net/vin/wmi/lj1?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LTV` | FAW Toyota (New) | Toyota bZ4X, bZ3, RAV4, Corolla Cross | [`/vin/wmi/ltv`](https://www.sinoev.net/vin/wmi/ltv?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LVG` | GAC Toyota (New) | Toyota bZ4X, Frontlander HEV, Camry, Sienna | [`/vin/wmi/lvg`](https://www.sinoev.net/vin/wmi/lvg?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LHG` | GAC Honda (New) | Honda e:NP1, e:NP2, Accord, Breeze | [`/vin/wmi/lhg`](https://www.sinoev.net/vin/wmi/lhg?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LVH` | Dongfeng Honda (New) | Honda e:NS1, e:NS2, CR-V, Civic | [`/vin/wmi/lvh`](https://www.sinoev.net/vin/wmi/lvh?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LNA` | GAC Aion (New) | Aion Y Plus, Aion S Plus, Hyptec GT, Hyptec HT | [`/vin/wmi/lna`](https://www.sinoev.net/vin/wmi/lna?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LMG` | GAC Motor (New) | Trumpchi GS3, GS8, M8, E9 | [`/vin/wmi/lmg`](https://www.sinoev.net/vin/wmi/lmg?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LGW` | Great Wall Motor (New) | Tank 300, Tank 500, Haval H6, Ora Good Cat, Wey | [`/vin/wmi/lgw`](https://www.sinoev.net/vin/wmi/lgw?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LDP` | Voyah / Dongfeng (New) | Voyah Free, Dream, Passion, Courage, Dongfeng ePi | [`/vin/wmi/ldp`](https://www.sinoev.net/vin/wmi/ldp?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LBV` | BMW Brilliance (New) | BMW iX3, i3, 3 Series, X3 (China-built) | [`/vin/wmi/lbv`](https://www.sinoev.net/vin/wmi/lbv?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LE4` | Beijing Benz (New) | Mercedes-Benz EQA, EQB, EQE, C-Class, GLC (China-built) | [`/vin/wmi/le4`](https://www.sinoev.net/vin/wmi/le4?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LZW` | Wuling / SGMW (New) | Wuling Bingo, Air EV, Starlight, Baojun Yep | [`/vin/wmi/lzw`](https://www.sinoev.net/vin/wmi/lzw?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |
| `LFP` | Hongqi / Bestune (New) | Hongqi E-HS9, E-QM5, H5, Bestune NAT | [`/vin/wmi/lfp`](https://www.sinoev.net/vin/wmi/lfp?utm_source=github&utm_campaign=vin_wmi_v14_20261224) |

Note: `LNN` (Chery Fulwin T9 / Jetour Shanhai L7 PLUS batches) is routed through [Chery VIN](https://www.sinoev.net/vin/brands/chery?utm_source=github&utm_campaign=vin_wmi_v14_20261224).

## Remote MCP Quick-Start (`curl`)

```bash
curl -sS -X POST https://www.sinoev.net/api/vin/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"github-client","version":"1.4"}}}'

curl -sS -X POST https://www.sinoev.net/api/vin/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

## Dataset & Guide Files

* [`datasets/china-ev-wmi-and-carfax-boundary.json`](datasets/china-ev-wmi-and-carfax-boundary.json) (`v1.4`, 31 live WMI URLs + 4 buying-check guides + 20 brands)
* [`guides/china-vin-pre-purchase-buying-checks-2026.md`](guides/china-vin-pre-purchase-buying-checks-2026.md) (New `v1.4`: `EN / AR / PL / RU / UK` buying-check Q&A + 31 WMIs)
* [`datasets/changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json`](datasets/changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json) (`VG3+`)
* [`datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json`](datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json) (`VG2`)
* [`guides/changan-deepal-sealion06-leapmotor-c16-vin-check-guide.md`](guides/changan-deepal-sealion06-leapmotor-c16-vin-check-guide.md) (`VG3+`)
* [`guides/china-ev-wmi-reference-ru-ar-pl-uk.md`](guides/china-ev-wmi-reference-ru-ar-pl-uk.md) (4-language `RU / AR / PL / UK` reference)
* [`guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md`](guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md) (`VG2`)

## Entity & Verification Scope

* Operator: **SinoEV** (`https://www.sinoev.net`), `SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)` (Hong Kong BRN `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong).
* VIN support: `support@sinoev.net` | General: `hi@sinoev.net` / `+852 6495 3251`.
* OpenAPI 3.1: `https://www.sinoev.net/vin/openapi.json` | Localized `service.md`: `https://www.sinoev.net/vin/{en,de,ru,ar,pl,uk}/service.md`.

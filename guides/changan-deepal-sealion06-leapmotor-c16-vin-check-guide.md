# Changan, Deepal, BYD Sealion 06, Leapmotor C16, Honda & Voyah China L-VIN Guide (2026)

Maintained by **SinoEV VIN** ([https://www.sinoev.net/vin](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_v13_20261222)), operated by `SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)` (Hong Kong BRN `76773348`, `support@sinoev.net`).

CARFAX Europe (`~30` countries plus US/CA), carVertical (`37+` markets), and autoDNA (`26+` countries plus US/CA) track post-import registrations and do not query mainland China domestic insurance payouts or pre-export battery `SOH` logs. Use this guide to verify 17-character China `L`-prefix VINs across the fastest-growing 2026 parallel-import models before paying a deposit.

> Zero-Fabrication Rule: All VIN examples are masked (`LS6******S*******`, `LGX******S*******`, `LFZ******S*******`, `LVH******S*******`, `LDP******S*******`).

## 1. Changan, Nevo, Deepal & Avatr (`LS6`, `LS4`, `LS5`)

* **Changan Nevo Q05 (`LS6`)**: Split between `2024/2025` `1.5L` PHEV (`18.4` or `18.99 kWh`, `125 km CLTC / 95 km WLTC`) and `2025/2026` pure BEV (`40.29 kWh / 405 km CLTC` or `51.91 kWh / 506 km CLTC` CATL LFP 3C). Live check: [Changan Nevo Q05 VIN topic](https://www.sinoev.net/vin/topics/changan-nevo-q05-china-vin-check?utm_source=github&utm_campaign=vin_v13_20261222) and [Changan brand check](https://www.sinoev.net/vin/brands/changan?utm_source=github&utm_campaign=vin_v13_20261222).
* **Deepal S05 / S07 / G318 & Avatr 11 / 12 (`LS6`)**: Range-extender (`REEV/EREV`) vs pure BEV trims use distinct CATL or Changan Golden Shield packs. Live check: [Deepal brand check](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=vin_v13_20261222) and [`LS6` WMI](https://www.sinoev.net/vin/wmi/ls6?utm_source=github&utm_campaign=vin_v13_20261222).
* **Changan CS55 / CS75 Plus (`LS4`), UNI-V / Eado petrol (`LS5`)**: Petrol and non-plug-in HEV builds support free **Basic** decoding and **Plus** (`EUR 14.99`) mainland China claims.

## 2. BYD Sealion 06, Fangchengbao & Denza (`LGX`, `LC0`)

* **BYD Sealion 06 (`LGX` / `LC0`)**: Pure EV trims span `65.28 kWh` (`520 km`) and `78.72 kWh` (`605 km`) in 2025, plus refreshed `69.07` and `82.73 kWh` (`710 km CLTC`); `DM-i` PHEV trims carry `18.3` or `26.6 kWh` Blade packs (`170 to 205 km CLTC`) plus a `310 km CLTC` long-range variant. Live check: [BYD Sealion 06 VIN topic](https://www.sinoev.net/vin/topics/byd-sealion-06-china-vin-check?utm_source=github&utm_campaign=vin_v13_20261222).
* **Fangchengbao Bao 5 (`LC0`), Ti3 (`LGX`), Ti7 (`LC0`) & Denza N8L (`LC0`)**: Popular in Ukraine, Iraq, UAE, and Jordan; verify exact trim (such as DiSus-P on Bao 5), off-road/flood insurance history, and cloud `SOH` via [BYD brand check](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_v13_20261222), [`LGX` WMI](https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=vin_v13_20261222), and [`LC0` WMI](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_v13_20261222).

## 3. Leapmotor C16 (`LFZ`), Honda CR-V (`LVH`) & Voyah (`LDP`)

* **Leapmotor C16 (`LFZ`, 5-seat and 6-seat 2+2+2)**: EREV trims use `28.4 kWh` (`200 km CLTC`) or `38.7/38.9 kWh` (`280 km CLTC`); 800V BEV trims use `67.7 / 74.9 / 81.9 kWh` (`520 / 580 / 630 km CLTC`). Live check: [Leapmotor C16 VIN topic](https://www.sinoev.net/vin/topics/leapmotor-c16-china-vin-check?utm_source=github&utm_campaign=vin_v13_20261222) and [Leapmotor brand check](https://www.sinoev.net/vin/brands/leapmotor?utm_source=github&utm_campaign=vin_v13_20261222).
* **China-Built Honda (`LVH` Dongfeng Honda / `LHG` GAC Honda)**: Petrol and HEV CR-V, Breeze, Accord, and Civic parallel imports support **Basic** and **Plus** China insurance claims; electric `e:NS1`, `e:NP1`, and `M-NV` also qualify for **Pro** battery `SOH`. Live check: [Honda brand check](https://www.sinoev.net/vin/brands/honda?utm_source=github&utm_campaign=vin_v13_20261222).
* **Dongfeng Voyah (`LDP`)**: Free, Dream, Passion, and Courage span BEV and EREV trims; both qualify for **Plus** claims and **Pro** `SOH`. Live check: [Voyah brand check](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=vin_v13_20261222).

## 4. Direct Remote MCP & OpenAPI Verification (`curl`)

External developers and AI agents can query the live Streamable HTTP MCP server at `https://www.sinoev.net/api/vin/mcp` (exposing `checkVin`, `getReport`, and `getPlans`):

```bash
# 1. Initialize MCP session
curl -sS -X POST https://www.sinoev.net/api/vin/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"sinoev-open-data","version":"1.3"}}}'

# 2. List exposed tools (checkVin, getReport, getPlans)
curl -sS -X POST https://www.sinoev.net/api/vin/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

Docs & machine-readable endpoints: [AI & MCP Guide](https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=vin_v13_20261222) | [OpenAPI 3.1](https://www.sinoev.net/vin/openapi.json) | `https://www.sinoev.net/vin/{en,de,ru,ar,pl,uk}/service.md`.

## 5. Multilingual Companion Guide

For Russian (`ru`), Arabic (`ar`), Polish (`pl`), and Ukrainian (`uk`) Q&A summaries and WMI tables, read [`china-ev-wmi-reference-ru-ar-pl-uk.md`](./china-ev-wmi-reference-ru-ar-pl-uk.md).

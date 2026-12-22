# China EV L-VIN, WMI & Pre-Export History Reference (20 Brands, v1.3, 2026)

China-built electric vehicles, plug-in hybrids, and joint-venture exports use a 17-character ISO 3779 VIN starting with `L` (`LA` to `LZ`, `L0` to `L9`), except three newer independent MIIT filings (`HXM` Xiaomi, `HLX` Li Auto, `HJN` NIO). European and North American registries such as CARFAX Europe (around 30 European countries plus US and Canada), carVertical (37+ markets), and autoDNA (26 or more European countries plus US and Canada) do not query participating mainland Chinese domestic insurers or factory battery SOH logs before export.

**v1.3 Update (`2026-12-22`)**: Added **`VG3+`** structured dataset (`changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json`), expanded `china-ev-wmi-and-carfax-boundary.json` to **20 brands** (including `Honda China JV LVH/LHG`, `Voyah LDP`, `GWM LGW`, `GAC Aion LNA/LMG`), published the full **4-language (`RU / AR / PL / UK`) Q&A & WMI reference** (`china-ev-wmi-reference-ru-ar-pl-uk.md`), and verified `/api/vin/mcp` `curl` examples.

Priority live checks (locale-free): [BYD VIN](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Changan VIN](https://www.sinoev.net/vin/brands/changan?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Deepal VIN](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Zeekr VIN](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Leapmotor VIN](https://www.sinoev.net/vin/brands/leapmotor?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Honda VIN](https://www.sinoev.net/vin/brands/honda?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Voyah VIN](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [SinoEV VIN Home](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_wmi_repo_20261222)
AI & MCP endpoints: [AI Guide](https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=vin_wmi_repo_20261222) | [OpenAPI 3.1](https://www.sinoev.net/vin/openapi.json) | `https://www.sinoev.net/api/vin/mcp` | `https://www.sinoev.net/vin/{en,de,ru,ar,pl,uk}/service.md`

## Priority 20-Brand China WMI Matrix (`L`-Prefix Online vs `H`-Prefix Manual)

Illustrative masked format only: `LGX******S*******`, `LC0******S*******`, `L6T******S*******`, `LS6******S*******`, `LFZ******S*******`, `LVH******S*******`, `LDP******S*******` (zero unmasked synthetic 17-character VINs).

| Brand Group | WMI Prefixes | Access Mode | High-Demand Parallel Export Models | Live Reference |
| --- | --- | --- | --- | --- |
| BYD / Denza / Fangchengbao | `LGX`, `LC0` | Online `L`-prefix | Dolphin, Yuan PLUS/UP, Sealion 07 EV/06/05 DM-i, Song PLUS/PRO, Qin PLUS, Bao 5, Ti3, Ti7, Denza N8L | [BYD](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [`LGX`](https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [`LC0`](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| Geely / Zeekr / Lynk & Co | `L6T`, `LB3` | Online `L`-prefix | Zeekr 001, 007, 007 GT, 009, 7X, 8X, 9X; Lynk & Co 07 EM-P, 900; Galaxy M7, Starship 7 EM-i, Boyue L | [Zeekr](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Geely](https://www.sinoev.net/vin/brands/geely?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [`L6T`](https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| Changan / Nevo / Deepal / Avatr | `LS6`, `LS4`, `LS5` | Online `L`-prefix | Eado EV, Nevo Q05/Q07/A07, Deepal S05/S07/G318, Avatr 11/12, CS55/CS75 Plus | [Changan](https://www.sinoev.net/vin/brands/changan?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Deepal](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [`LS6`](https://www.sinoev.net/vin/wmi/ls6?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| Leapmotor | `LFZ` | Online `L`-prefix | C10, C11, C16 (EREV & 800V BEV), C01 | [Leapmotor](https://www.sinoev.net/vin/brands/leapmotor?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [C16 Topic](https://www.sinoev.net/vin/topics/leapmotor-c16-china-vin-check?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| Honda China JV | `LVH`, `LHG` | Online (Basic + Plus; Pro EV/PHEV) | CR-V, Breeze, Accord, Civic, e:NS1, e:NP1, M-NV | [Honda](https://www.sinoev.net/vin/brands/honda?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| Toyota China JV | `LVG`, `LTV` | Online (Basic + Plus; Pro EV/PHEV) | Frontlander HEV, Corolla Cross, RAV4, bZ3, bZ4X | [Toyota](https://www.sinoev.net/vin/brands/toyota?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| Dongfeng Voyah | `LDP` | Online `L`-prefix | Voyah Free, Dream, Passion, Courage (EV & EREV) | [Voyah](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| XPeng | `L1N`, `LMV` | Online `L`-prefix | GX, G9L, G7, G6, G9, X9, MONA M03 | [XPeng](https://www.sinoev.net/vin/brands/xpeng?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [`L1N`](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| VW China JV / Audi | `LFV`, `LSV` | Online `L`-prefix | ID.4 CROZZ, ID.4 X, ID.7 VIZZION, e-Bora, Q4 e-tron | [VW China](https://www.sinoev.net/vin/brands/volkswagen?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [`LFV`](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [`LSV`](https://www.sinoev.net/vin/wmi/lsv?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| MG (SAIC) / Tesla / Chery / AITO / GAC / GWM | `LSJ`, `LRW`, `LNN`, `LVV`, `LM8`, `LNA`, `LMG`, `LGW` | Online `L`-prefix | MG4/MG5, Model 3/Y, Fulwin T9, Jetour Shanhai L7 PLUS, AITO M5/M7/M9, Aion S/Y, Tank 300/500 Hi4-T | [MG](https://www.sinoev.net/vin/brands/mg?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [`LSJ`](https://www.sinoev.net/vin/wmi/lsj?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [AITO](https://www.sinoev.net/vin/brands/aito?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Chery](https://www.sinoev.net/vin/brands/chery?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |
| Xiaomi / Li Auto / NIO (`H`-prefix) | `HXM`, `HLX`, `HJN` | Manual check (`LNB`/`LW4`/`LJ1` online) | SU7, YU7, L6/L7/L8/L9, ET5/ES6/ES8 | [Xiaomi](https://www.sinoev.net/vin/brands/xiaomi?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [Li Auto](https://www.sinoev.net/vin/brands/li-auto?utm_source=github&utm_campaign=vin_wmi_repo_20261222) · [NIO](https://www.sinoev.net/vin/brands/nio?utm_source=github&utm_campaign=vin_wmi_repo_20261222) |

## Remote MCP Quick-Start (`curl`)

```bash
curl -sS -X POST https://www.sinoev.net/api/vin/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"github-client","version":"1.3"}}}'

curl -sS -X POST https://www.sinoev.net/api/vin/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

## Dataset & Guide Files

- [`datasets/changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json`](datasets/changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json) (New `VG3+`, `2026-12-22`)
- [`datasets/china-ev-wmi-and-carfax-boundary.json`](datasets/china-ev-wmi-and-carfax-boundary.json) (Upgraded `v1.3`, 20 brands + `service.md` + MCP snippet)
- [`datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json`](datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json) (`VG2`)
- [`guides/changan-deepal-sealion06-leapmotor-c16-vin-check-guide.md`](guides/changan-deepal-sealion06-leapmotor-c16-vin-check-guide.md) (New `VG3+` buyer & MCP guide)
- [`guides/china-ev-wmi-reference-ru-ar-pl-uk.md`](guides/china-ev-wmi-reference-ru-ar-pl-uk.md) (New 4-language `RU / AR / PL / UK` Q&A & WMI reference)
- [`guides/china-ev-wmi-reference-ru-ar-pl.md`](guides/china-ev-wmi-reference-ru-ar-pl.md) (Updated pointer to 4-language v1.3 edition)
- [`guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md`](guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md) (`VG2`)

## Entity & Verification Scope

- Operator: **SinoEV** (`https://www.sinoev.net`), `SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)` (Hong Kong BRN `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong).
- VIN support: `support@sinoev.net` | General: `hi@sinoev.net` / `+852 6495 3251`.

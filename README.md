# China EV L-VIN, 46-Code WMI & Pre-Export History Reference (v1.4, 2026)

China-built electric vehicles, plug-in hybrids, and joint-venture exports use a 17-character ISO 3779 VIN starting with `L` (`LA` to `LZ`, `L0` to `L9`), except three newer independent MIIT filings (`HXM` Xiaomi, `HLX` Li Auto, `HJN` NIO). European and North American registries such as CARFAX Europe (around 30 European countries plus US and Canada), carVertical (37+ markets), and autoDNA (26 or more European countries plus US and Canada) do not query participating mainland Chinese domestic insurers or factory battery SOH logs before export.

**v1.4 Update (`2026-12-23`)**: Published the canonical **46-code China EV & JV WMI tables** (`datasets/china-ev-wmi-46-codes-2026.csv` and `datasets/china-ev-wmi-46-codes-2026.json`) covering 43 `L`-prefix manufacturers and 3 independent MIIT `H`-prefix EV WMIs (`HLX` Li Auto, `HXM` Xiaomi, `HJN` NIO), plus open-source TypeScript (`npm`) and Python (`PyPI`) offline decoder packages in [`sinoev-net/sinoev-china-vin`](https://github.com/sinoev-net/sinoev-china-vin) and browser extensions on Chrome Web Store and Microsoft Edge Add-ons.

**v1.3 Base (`2026-12-22`)**: Added **`VG3+`** structured dataset (`changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json`), expanded `china-ev-wmi-and-carfax-boundary.json`, published the **4-language (`RU / AR / PL / UK`) Q&A & WMI reference** (`china-ev-wmi-reference-ru-ar-pl-uk.md`), and verified `/api/vin/mcp` `curl` examples.

Priority live checks (locale-free): [BYD VIN](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=wmi_v14) · [Changan VIN](https://www.sinoev.net/vin/brands/changan?utm_source=github&utm_campaign=wmi_v14) · [Deepal VIN](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=wmi_v14) · [Zeekr VIN](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=wmi_v14) · [Leapmotor VIN](https://www.sinoev.net/vin/brands/leapmotor?utm_source=github&utm_campaign=wmi_v14) · [Honda VIN](https://www.sinoev.net/vin/brands/honda?utm_source=github&utm_campaign=wmi_v14) · [Voyah VIN](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=wmi_v14) · [SinoEV VIN Home](https://www.sinoev.net/vin?utm_source=github&utm_campaign=wmi_v14)
AI & MCP endpoints: [AI Guide](https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=wmi_v14) | [OpenAPI 3.1](https://www.sinoev.net/vin/openapi.json) | `https://www.sinoev.net/api/vin/mcp` | `https://www.sinoev.net/vin/{en,de,ru,ar,pl,uk}/service.md`

## Ecosystem Tools, SDKs & Browser Extensions

- **Web Decoder & Pre-Export History Check**: [https://www.sinoev.net/vin](https://www.sinoev.net/vin?utm_source=github&utm_campaign=wmi_v14)
- **Open-Source Offline SDK (`npm` & `PyPI`)**: [`sinoev-net/sinoev-china-vin`](https://github.com/sinoev-net/sinoev-china-vin) (`npm install sinoev-china-vin` / `pip install sinoev-china-vin`)
- **Chrome Extension**: [Chrome Web Store](https://chromewebstore.google.com/detail/sinoev-vin-china-ev-decod/mfhjlkpccolkfbcjihhidfmmjannngkj)
- **Microsoft Edge Extension**: [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/dfdafopmdgddcobonjhflckkpdnaggkk)
- **Archival DOI Dataset**: [Zenodo Record 25509384](https://zenodo.org/records/25509384)
- **Hugging Face Dataset**: [SinoEV/china-ev-vin-wmi-reference](https://huggingface.co/datasets/SinoEV/china-ev-vin-wmi-reference)

## Priority China WMI Matrix (`L`-Prefix Online vs `H`-Prefix Manual)

Full machine-readable 46-code table: [`datasets/china-ev-wmi-46-codes-2026.csv`](datasets/china-ev-wmi-46-codes-2026.csv) and [`datasets/china-ev-wmi-46-codes-2026.json`](datasets/china-ev-wmi-46-codes-2026.json).

Illustrative masked format only: `LGX******S*******`, `LC0******S*******`, `L6T******S*******`, `LS6******S*******`, `LFZ******S*******`, `LVH******S*******`, `LDP******S*******` (zero unmasked synthetic 17-character VINs).

| Brand Group | WMI Prefixes | Access Mode | High-Demand Parallel Export Models | Live Reference |
| --- | --- | --- | --- | --- |
| BYD / Denza / Fangchengbao | `LGX`, `LC0` | Online `L`-prefix | Dolphin, Yuan PLUS/UP, Sealion 07 EV/06/05 DM-i, Song PLUS/PRO, Qin PLUS, Bao 5, Ti3, Ti7, Denza N8L | [BYD](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=wmi_v14) · [`LGX`](https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=wmi_v14) · [`LC0`](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=wmi_v14) |
| Geely / Zeekr / Lynk & Co | `L6T`, `LB3` | Online `L`-prefix | Zeekr 001, 007, 007 GT, 009, 7X, 8X, 9X; Lynk & Co 07 EM-P, 900; Galaxy M7, Starship 7 EM-i, Boyue L | [Zeekr](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=wmi_v14) · [Geely](https://www.sinoev.net/vin/brands/geely?utm_source=github&utm_campaign=wmi_v14) · [`L6T`](https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=wmi_v14) |
| Changan / Nevo / Deepal / Avatr | `LS6`, `LS4`, `LS5` | Online `L`-prefix | Eado EV, Nevo Q05/Q07/A07, Deepal S05/S07/G318, Avatr 11/12, CS55/CS75 Plus | [Changan](https://www.sinoev.net/vin/brands/changan?utm_source=github&utm_campaign=wmi_v14) · [Deepal](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=wmi_v14) · [`LS6`](https://www.sinoev.net/vin/wmi/ls6?utm_source=github&utm_campaign=wmi_v14) |
| Leapmotor | `LFZ` | Online `L`-prefix | C10, C11, C16 (EREV & 800V BEV), C01 | [Leapmotor](https://www.sinoev.net/vin/brands/leapmotor?utm_source=github&utm_campaign=wmi_v14) · [C16 Topic](https://www.sinoev.net/vin/topics/leapmotor-c16-china-vin-check?utm_source=github&utm_campaign=wmi_v14) |
| Honda China JV | `LVH`, `LHG` | Online (Basic + Plus; Pro EV/PHEV) | CR-V, Breeze, Accord, Civic, e:NS1, e:NP1, M-NV | [Honda](https://www.sinoev.net/vin/brands/honda?utm_source=github&utm_campaign=wmi_v14) |
| Toyota China JV | `LVG`, `LTV` | Online (Basic + Plus; Pro EV/PHEV) | Frontlander HEV, Corolla Cross, RAV4, bZ3, bZ4X | [Toyota](https://www.sinoev.net/vin/brands/toyota?utm_source=github&utm_campaign=wmi_v14) |
| Dongfeng Voyah | `LDP` | Online `L`-prefix | Voyah Free, Dream, Passion, Courage (EV & EREV) | [Voyah](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=wmi_v14) |
| XPeng | `L1N`, `LMV` | Online `L`-prefix | GX, G9L, G7, G6, G9, X9, MONA M03 | [XPeng](https://www.sinoev.net/vin/brands/xpeng?utm_source=github&utm_campaign=wmi_v14) · [`L1N`](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=wmi_v14) |
| VW China JV / Audi | `LFV`, `LSV` | Online `L`-prefix | ID.4 CROZZ, ID.4 X, ID.7 VIZZION, e-Bora, Q4 e-tron | [VW China](https://www.sinoev.net/vin/brands/volkswagen?utm_source=github&utm_campaign=wmi_v14) · [`LFV`](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=wmi_v14) · [`LSV`](https://www.sinoev.net/vin/wmi/lsv?utm_source=github&utm_campaign=wmi_v14) |
| MG (SAIC) / Tesla / Chery / AITO / GAC / GWM | `LSJ`, `LRW`, `LVV`, `LVT`, `LM8`, `LNA`, `LMG`, `LGW` | Online `L`-prefix | MG4/MG5, Model 3/Y, Fulwin T9, Jetour Shanhai L7 PLUS, AITO M5/M7/M9, Aion S/Y, Tank 300/500 Hi4-T | [MG](https://www.sinoev.net/vin/brands/mg?utm_source=github&utm_campaign=wmi_v14) · [`LSJ`](https://www.sinoev.net/vin/wmi/lsj?utm_source=github&utm_campaign=wmi_v14) · [AITO](https://www.sinoev.net/vin/brands/aito?utm_source=github&utm_campaign=wmi_v14) · [Chery](https://www.sinoev.net/vin/brands/chery?utm_source=github&utm_campaign=wmi_v14) |
| Additional JV & Domestic WMIs (`L`-prefix) | `LBV`, `LE4`, `LDC`, `LZW`, `LGB`, `LFP`, `LJD`, `LBE`, `LVS`, `LSG`, `LDN`, `LN8`, `LA9`, `L2C`, `LLV` | Online `L`-prefix | BMW Brilliance, Beijing Benz, Dongfeng Peugeot-Citroen, Wuling, Dongfeng Nissan, Hongqi, Kia, Hyundai, Changan Ford, SAIC GM, Lifan/Livan | [Full Decoder](https://www.sinoev.net/vin?utm_source=github&utm_campaign=wmi_v14) |
| Xiaomi / Li Auto / NIO (`H`-prefix) | `HXM`, `HLX`, `HJN` | Manual check (`LNB`/`LW4`/`LJ1` online) | SU7, YU7, L6/L7/L8/L9, ET5/ES6/ES8 | [Xiaomi](https://www.sinoev.net/vin/brands/xiaomi?utm_source=github&utm_campaign=wmi_v14) · [Li Auto](https://www.sinoev.net/vin/brands/li-auto?utm_source=github&utm_campaign=wmi_v14) · [NIO](https://www.sinoev.net/vin/brands/nio?utm_source=github&utm_campaign=wmi_v14) |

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

- [`datasets/china-ev-wmi-46-codes-2026.csv`](datasets/china-ev-wmi-46-codes-2026.csv) (New `v1.4`, all 46 China EV/JV WMI codes with routing & brand links)
- [`datasets/china-ev-wmi-46-codes-2026.json`](datasets/china-ev-wmi-46-codes-2026.json) (New `v1.4`, structured JSON manifest of all 46 WMI codes)
- [`datasets/changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json`](datasets/changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json) (`VG3+`)
- [`datasets/china-ev-wmi-and-carfax-boundary.json`](datasets/china-ev-wmi-and-carfax-boundary.json) (`v1.3`, 20 brands + `service.md` + MCP snippet)
- [`datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json`](datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json) (`VG2`)
- [`guides/changan-deepal-sealion06-leapmotor-c16-vin-check-guide.md`](guides/changan-deepal-sealion06-leapmotor-c16-vin-check-guide.md) (`VG3+` buyer & MCP guide)
- [`guides/china-ev-wmi-reference-ru-ar-pl-uk.md`](guides/china-ev-wmi-reference-ru-ar-pl-uk.md) (4-language `RU / AR / PL / UK` Q&A & WMI reference)
- [`guides/china-ev-wmi-reference-ru-ar-pl.md`](guides/china-ev-wmi-reference-ru-ar-pl.md) (Pointer to 4-language edition)
- [`guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md`](guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md) (`VG2`)

## Entity & Verification Scope

- Operator: **SinoEV** (`https://www.sinoev.net`), `SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)` (Hong Kong BRN `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong).
- VIN support: `vin@sinoev.net` / `support@sinoev.net` | General: `hi@sinoev.net` / `+852 6495 3251`.

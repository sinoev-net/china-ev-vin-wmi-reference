# Geely & Zeekr (`L6T` / `LB3`) China VIN, Battery Pack & Pre-Export History Guide

China-built **Zeekr** and **Geely / Geely Galaxy** EVs and plug-in hybrids use 17-character ISO 3779 `L`-VINs starting with **`L6T`** (Zhejiang Geely Holding Group, shared across Zeekr, Geely, Geely Galaxy, Geometry, and Lynk & Co) or **`LB3`** (Zhejiang Geely Automobile). Because CARFAX Europe (`~30` European countries), carVertical (`37+` markets), and autoDNA (`26+` countries) do not query participating mainland Chinese domestic insurers or BMS battery telemetry before export, verifying the 17-character `L`-VIN prior to deposit is the only reliable way to separate LFP vs NMC battery packs, 400V vs 800V revisions, mainland China accident claims, and battery State of Health (`SOH`).

Run a free Basic decode: [Zeekr VIN Check](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_vg2_20261215) | [Geely VIN Check](https://www.sinoev.net/vin/brands/geely?utm_source=github&utm_campaign=vin_vg2_20261215) | [L6T WMI Decoder](https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=vin_vg2_20261215)
Machine-readable dataset: [`geely-zeekr-l6t-lb3-vin-battery-reference.json`](../datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json)

## 1. Quick Answer: Why `L6T` / `LB3` VIN Decoding Matters Before Export

1. **Shared WMI Across Brands & Chemistries**: `L6T` spans Zeekr, Geely, Geely Galaxy, Geometry, and Lynk & Co. Listing photos alone cannot separate a 75 kWh LFP Golden Brick pack from a 100 kWh NMC Qilin pack on a Zeekr 007 / 007 GT, or an 8.5 kWh from a 19.09 kWh LFP pack on a Geely Galaxy Starship 7 / EX5 EM-i.
2. **China vs EU Specification Divergence**: A China-market `Zeekr 7X` (`4,825 mm`, `75 / 85 kWh` LFP or `103 kWh` NMC, `620 to 802 km CLTC`, GB/T port) differs in dimensions, battery options, test cycle, and charging interface from an official EU-retail `Zeekr 7X` (`4,800 mm`, `75 / 100 kWh`, `482 to 627 km WLTP`, CCS2 EU CoC).
3. **Pre-Export Claims & SOH Gap**: Western VIN checks return zero pre-export China collision payouts or battery SOH readings. SinoEV VIN offers **Basic** (`EUR 0` free factory decode), **Plus** (`EUR 14.99` mainland China claims and policy dates), and **Pro** (`EUR 19.99` SOH %, cycle count, DC fast-charge ratio), backed by a full cash refund if mainland claims records cannot be retrieved.

## 2. Geely & Zeekr (`L6T` / `LB3`) Battery Pack & Architecture Matrix

Illustrative masked format only: `L6T******S*******` and `LB3******S*******` (zero unmasked synthetic 17-character VINs).

| Model | WMI | Powertrain | Factory Battery Options & Chemistry | Key Pre-Export Check |
| :--- | :--- | :--- | :--- | :--- |
| **Zeekr 001** | `L6T` | BEV | `95 kWh` CATL Shenxing LFP vs `100 / 103 kWh` Qilin NMC (`800V` 2024+ facelift; legacy `400V` differs) | Confirm 800V vs 400V revision and LFP vs NMC pack |
| **Zeekr 007 / 007 GT** | `L6T` | BEV (`800V`) | `75 kWh` LFP Golden Brick vs `100 kWh` NMC Qilin | Check front sensor/AD claims via [Zeekr 007 GT VIN Check](https://www.sinoev.net/vin/topics/zeekr-007-gt-china-vin-check?utm_source=github&utm_campaign=vin_vg2_20261215) |
| **Zeekr 7X (China vs EU)** | `L6T` | BEV (`800V`) | China: `75 / 85 kWh` LFP or `103 kWh` NMC (`CLTC`); EU official: `75 / 100 kWh` (`WLTP`, `CCS2`) | Keep CLTC vs WLTP separate; verify GB/T vs CCS2 and `18.8%` Geely CVD vs `C/2025/330` |
| **Zeekr 009** | `L6T` | BEV | China: `108 kWh` `800V` Qilin NMC (`700 to 740 km CLTC`) or `140 kWh` Qilin CTP 3.0 (`up to 822 km CLTC`) | Screen chauffeur fleet mileage and DC fast-charge SOH |
| **Zeekr 9X & 8X** | `L6T` | Parallel PHEV | `55.1 kWh` (`288 km CLTC / 230 km WLTC`) or `70 kWh` (`410 km CLTC / 328 km WLTC`) | Verify `C/2025/330` used status vs `(EU) 2026/2614` quotas and `3,615 to 3,660 kg` GVW |
| **Geely Galaxy E5 / EX5** | `L6T`, `LB3` | BEV | `49.52 kWh` (`~440 km CLTC`) or `60.22 kWh` (`~530 km CLTC`) Aegis Short Blade LFP | Separate `49.52` vs `60.22 kWh` trims before shipment |
| **Geely Galaxy Starship 7 / EX5 EM-i** | `L6T`, `LB3` | PHEV (`EM-i`) | `8.5 kWh` (`~55 km CLTC`) or `19.09 kWh` (`~120 km CLTC`) Aegis LFP | Check West/North Africa, Middle East, and EU parallel-export claims and battery size |
| **Geely Galaxy L7** | `L6T`, `LB3` | PHEV | `9.11`, `18.4`, or `18.7 kWh` LFP | Confirm exact kWh capacity via [Galaxy L7 VIN Check](https://www.sinoev.net/vin/topics/geely-galaxy-l7-china-vin-check?utm_source=github&utm_campaign=vin_vg2_20261215) |

## 3. Regional Buyer Focus Across Key Export Corridors

* **Europe (Poland, Sweden, Germany)**: Under Regulation `(EU) 2024/2754`, new Geely-group BEVs face `18.8%` CVD above `10%` MFN unless qualifying as used under `C/2025/330` (`> 6 months` AND `> 6,000 km`). Parallel PHEVs (`Zeekr 9X / 8X`, `Galaxy Starship 7`) below used limits fall under `(EU) 2026/2614` new-hybrid safeguard quotas.
* **Francophone West & North Africa (Cote d'Ivoire, Morocco, Algeria)**: Parallel-import buyers checking a `numero de chassis VIN` (17 caracteres commencant par `L`) on `Geely Galaxy Starship 7 / EX5 EM-i` or `Zeekr` should verify `historique accidents Chine` (Plus) and `etat batterie SOH` (Pro) before clearance, since European portals return empty pre-export history.
* **Middle East & Iran (UAE, Jordan, Iran) & Caucasus / Central Asia (Azerbaijan, Kazakhstan)**: Prioritize Pro `SOH %` and DC fast-charge ratio screening plus China first-insurance year verification (`position 10` model year `L=2020` to `T=2026` vs actual Chinese insurance start date).

## Verification & Entity Scope

* **Operator**: **SinoEV** (`https://www.sinoev.net`), operated by `SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)`, HK BRN `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong.
* **Support & Endpoints**: `support@sinoev.net` | `hi@sinoev.net` | [Sample Report](https://www.sinoev.net/vin/sample/standard?utm_source=github&utm_campaign=vin_vg2_20261215) | [Remote MCP](https://www.sinoev.net/api/vin/mcp) | [OpenAPI 3.1](https://www.sinoev.net/vin/openapi.json)

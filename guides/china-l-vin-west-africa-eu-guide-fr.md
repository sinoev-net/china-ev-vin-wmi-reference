# Vérification d'un numéro VIN chinois (L-VIN) pour l'Afrique de l'Ouest et l'Europe (FR, v1.5, 2026)

Mise à jour : `2026-12-26` | Licence : `CC-BY-4.0` | Opérateur : **SinoEV VIN** (`SHINENUX HONGKONG COMPANY LIMITED`, HK BRN `76773348`, `support@sinoev.net`).

Les rapports Carfax, carVertical et autoDNA décodent le format 17 caractères des véhicules fabriqués en Chine (`L`-VIN), mais ne consultent ni les sinistres d'assurance en Chine continentale, ni les inondations, ni le kilométrage d'origine, ni l'état SOH de la batterie haute tension avant exportation. En fin décembre 2026, la demande francophone couvre à la fois l'Afrique de l'Ouest (Burkina Faso, Côte d'Ivoire, Ghana, Nigeria) et la France (`MG4`, `Toyota Levin`, `Corolla`, `bZ3X`, `Deepal S05`, `Changan`).

## 4 contrôles essentiels avant de verser un acompte

- Rapport Carfax vierge sur un VIN chinois : https://www.sinoev.net/vin/topics/carfax-no-records-china-vin?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226
- Accidents, inondations et épaves déclarées en Chine : https://www.sinoev.net/vin/topics/chinese-ev-accident-flood-total-loss-check?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226
- Fraude au compteur kilométrique avant export : https://www.sinoev.net/vin/topics/chinese-ev-odometer-rollback-check?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226
- Finition d'usine, prix catalogue Chine (MSRP), batterie et SOH : https://www.sinoev.net/vin/topics/china-vin-exact-trim-msrp-battery-check?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226

## Préfixes WMI fréquents (exemples masqués `LTV******S*******`)

| WMI | Constructeur et modèles suivis | Lien direct |
| --- | --- | --- |
| `LTV` / `LVG` | FAW/GAC Toyota (Levin, Corolla, bZ3X, bZ4X, Frontlander HEV) | https://www.sinoev.net/vin/wmi/ltv?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin/wmi/lvg?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 |
| `LSJ` | SAIC / MG (MG4 EV, MG5, MG ZS EV) | https://www.sinoev.net/vin/wmi/lsj?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 |
| `LS6` / `LS4` | Changan et Deepal (S05, S07, G318, UNI-Z, Nevo Q05/Q07) | https://www.sinoev.net/vin/wmi/ls6?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin/wmi/ls4?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 |
| `LGX` / `LC0` | BYD (Song PLUS, Sealion 06/07, Yuan PLUS, Tang, Song L DM-i, Bao 5) | https://www.sinoev.net/vin/wmi/lgx?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin/wmi/lc0?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 |
| `L6T` / `LB3` | Zeekr (001, 007 GT, 9X) et Geely (EX5 EM-i, Galaxy M7) | https://www.sinoev.net/vin/wmi/l6t?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin/wmi/lb3?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 |
| `LVH` / `LHG` | Honda Chine (Ye S7, CR-V, e:NS1, e:NP1) | https://www.sinoev.net/vin/wmi/lvh?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin/wmi/lhg?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 |
| `LFZ` | Leapmotor (C10, C16, B10) | https://www.sinoev.net/vin/wmi/lfz?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 |
| `L1N` | XPeng (G9, G7, GX) | https://www.sinoev.net/vin/wmi/l1n?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 |

Marques : https://www.sinoev.net/vin/brands/toyota?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin/brands/changan?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin/brands/deepal?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin/brands/byd?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226 · https://www.sinoev.net/vin?utm_source=huggingface&utm_campaign=vin_fr_v15_20261226

Extension Firefox (`v1.0.1`) : https://addons.mozilla.org/addon/sinoev-vin-china-ev-decoder/ · MCP v5.2.0 : `https://www.sinoev.net/api/vin/mcp`.

# China EV 32-WMI Reference & Live Topic Index (2026: EN / RU / UK / PL)

Maintained by SHINENUX HONGKONG COMPANY LIMITED (BRN 76773348, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong). Contact: hi@sinoev.net. Used China-origin vehicles only.

This index links public ISO 3779 WMI reference guides and mainland China pre-export history topics for buyers checking 17-character China L-prefix VINs (`^L[A-HJ-NPR-Z0-9]{16}$`) when European or North American decoders (Carfax, carVertical, autoDNA) return no domestic Chinese claims, flood, mileage rollback, ownership transfer, or pre-export battery SOH data.

## Core Live Topic Guides (Locale-Free Auto-Routing)

| Topic | Language Scope | URL |
| :--- | :--- | :--- |
| autoDNA Alternative for Chinese EVs | EN / RU / UK / PL / AR / DE | https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=gh_vin_index_20261228 |
| Zeekr 7X China VIN & Battery SOH Check | EN / RU / UK / PL / AR / DE | https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=gh_vin_index_20261228 |
| Zeekr 9X China VIN & Battery SOH Check | EN / RU / UK / PL / AR / DE | https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=gh_vin_index_20261228 |
| China ICE & Hybrid Parallel-Export VIN Check | EN / RU / UK / PL / AR / DE | https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=gh_vin_index_20261228 |
| 17-Digit China VIN Starting with L Decode | EN / RU / UK / PL / AR / DE | https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=gh_vin_index_20261228 |
| Chery & Jetour WMI LNN Decoder (Fulwin T9 / A8L / Shanhai L7 Plus) | EN / RU / UK / PL / AR / DE | https://www.sinoev.net/vin/wmi/lnn?utm_source=github&utm_campaign=gh_vin_index_20261228 |

## RU / UK / PL Native Summaries

### RU: Проверка китайских авто по 17-значному L-VIN (2026)
Западные базы (Carfax, carVertical, autoDNA) не подключаются к страховым реестрам материкового Китая. На странице https://www.sinoev.net/vin?utm_source=github&utm_campaign=gh_vin_index_20261228 доступна бесплатная расшифровка комплектации L-VIN (Basic), проверка ДТП, затопления, тотала, переходов права собственности и скрутки пробега (Plus с полным возвратом при отсутствии страховых записей), а также доэкспортный облачный SOH батареи (Pro, рекомендуется дополнить локальным OBD-тестом). Независимые коды MIIT на H (HXM, HLX, HJN) проверяются вручную бесплатно.

### UK: Перевірка VIN китайських авто (L-VIN, SOH, ДТП)
Європейські бази не бачать китайських страхових виплат та сервісної історії до експорту. Безкоштовна перевірка комплектації за L-VIN та платні звіти з ДТП, підтоплення, скрученого пробігу і доекспортного SOH батареї (включно з Zeekr 7X, Zeekr 9X, Chery LNN) доступні на https://www.sinoev.net/vin?utm_source=github&utm_campaign=gh_vin_index_20261228.

### PL: Sprawdzanie chińskich aut po numerze L-VIN (2026)
Bazy Carfax, carVertical oraz autoDNA nie pobierają szkód ubezpieczeniowych z Chin kontynentalnych. Sprawdź specyfikację fabryczną bezpłatnie (Basic), historię szkód, zalania i korekt licznika w Chinach (Plus z pełnym zwrotem przy braku wpisów) oraz chmurowy SOH baterii sprzed eksportu (Pro, do uzupełnienia lokalnym testem OBD) pod adresem https://www.sinoev.net/vin?utm_source=github&utm_campaign=gh_vin_index_20261228.

## Tooling & Boundaries
- Live VIN checker: https://www.sinoev.net/vin?utm_source=github&utm_campaign=gh_vin_index_20261228
- OpenAPI specification: https://www.sinoev.net/vin/openapi.json
- Remote MCP endpoint: https://www.sinoev.net/api/vin/mcp
- Independent MIIT H-prefix codes (HXM Xiaomi, HLX Li Auto, HJN NIO) require manual pre-check via support@sinoev.net.
- Never fabricates 17-character live VINs; documentation is reference-only and describes used vehicles.

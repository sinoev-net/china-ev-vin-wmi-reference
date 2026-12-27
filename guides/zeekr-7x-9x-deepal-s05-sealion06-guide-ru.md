# Проверка китайских L-VIN перед покупкой: Deepal S05, Zeekr 7X и 9X, BYD Sealion 06, ДВС и гибриды (2026)

Публикация: **SinoEV VIN** (оператор SHINENUX HONGKONG COMPANY LIMITED, HK BRN 76773348, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong; поддержка: `support@sinoev.net`).

Западные сервисы (Carfax, carVertical, autoDNA) не запрашивают страховые выплаты внутри материкового Китая и не видят облачный SOH батареи до экспорта. Все примеры приведены в виде масок WMI без реальных 17-значных VIN.

## Сводная таблица проверки (2026)

| Модель | WMI | Силовая установка и батареи | Тарифы SinoEV VIN | Что проверять до оплаты |
| :--- | :--- | :--- | :--- | :--- |
| Deepal S05 | `LS6` | REEV (EREV) или чистый EV (CATL / Changan) | Basic, Plus, Pro | Тип привода, производитель ячеек, ДТП в КНР и SOH |
| Zeekr 7X | `L6T` | КНР 2025/2026: 75/85 кВт·ч LFP или 100/103 кВт·ч NMC (605 до 802 км CLTC) | Basic, Plus, Pro | Отличия версии КНР (GB/T, без CoC) от ЕС (CCS2, WLTP), ДТП и SOH |
| Zeekr 9X | `L6T` | PHEV: 55,1 кВт·ч (Max/Ultra) или 70 кВт·ч (Ultra/Hyper) CATL Freevoy | Basic, Plus, Pro | Точная батарея, полная масса 3 615 до 3 660 кг (> 3 500 кг кат. B в ЕС), ДТП и SOH |
| BYD Sealion 06 | `LGX` / `LC0` | EV (65,28/78,72/69,07/82,73 кВт·ч) и DM-i PHEV (18,3/26,6 кВт·ч) | Basic, Plus, Pro | Ревизия батареи Blade LFP, ДТП в КНР и облачный SOH |
| Geely Boyue L | `LB3` / `L6T` | Бензин 1.5T / 2.0T (ДВС) | Только Basic и Plus | Расшифровка и ДТП в КНР (Pro EV SOH не применим к ДВС) |
| Toyota Levin HEV | `LVG` | Обычный гибрид 1.8L без внешней зарядки | Только Basic и Plus | Комплектация, парк и выплаты КНР (Pro EV SOH не применим к HEV) |
| Changan UNI-K iDD | `LS5` / `LS4` | PHEV 1.5T (30,74 кВт·ч 2022 / 28,39 кВт·ч 2023+ LFP) | Basic, Plus, Pro | Год ревизии LFP, страховые случаи и облачный SOH |

## Границы тарифов и возврат

- **Basic (бесплатно)**: заводская комплектация, привод и ёмкость батареи по 17-значному L-VIN.
- **Plus**: страховые ДТП, затопления, тотал, даты ОСАГО и смена владельцев в Китае (подходит также для бензиновых и обычных HEV авто).
- **Pro**: дополнительно облачный SOH %, циклы и доля быстрых зарядок DC до экспорта (только для EV, PHEV и EREV; после вывоза обновления могут остановиться).
- **Возврат средств**: полный возврат оплаты, если страховую историю КНР невозможно получить.

## Официальные страницы

- [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_focus_20261227)
- [Deepal S07 и S05](https://www.sinoev.net/vin/topics/deepal-s07-s05-china-vin-check?utm_source=github&utm_campaign=vin_focus_20261227)
- [Zeekr 7X](https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=vin_focus_20261227)
- [Zeekr 9X](https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=vin_focus_20261227)
- [BYD Sealion 06](https://www.sinoev.net/vin/topics/byd-sealion-06-china-vin-check?utm_source=github&utm_campaign=vin_focus_20261227)
- [ДВС, HEV и PHEV из Китая](https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=vin_focus_20261227)

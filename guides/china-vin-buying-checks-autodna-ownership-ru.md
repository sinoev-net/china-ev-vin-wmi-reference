# Предэкспортная проверка авто из Китая по 17-значному L-VIN (2026)

Почему **autoDNA**, **CARFAX** и **carVertical** не показывают историю машин из КНР и какие проверки в материковом Китае закрывает [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_buying_checks_ru).

Оператор сервиса: `SHINENUX HONGKONG COMPANY LIMITED` (Гонконг, BRN `76773348`).

## 1. Почему западные базы выдают пустой отчёт

- **CARFAX Europe**, **autoDNA** и **carVertical** опрашивают реестры Европы, США и Канады после постановки на учёт за рубежом, но не подключены к страховым компаниям КНР и китайской облачной телеметрии BMS.
- Подавляющее большинство автомобилей китайской сборки имеют **17-значный L-VIN** по стандарту ISO 3779 (отдельные независимые H-префиксы `HXM`, `HLX`, `HJN` проверяются вручную по запросу на `support@sinoev.net`).

Подробно: [Альтернатива autoDNA для EV из Китая](https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=vin_buying_checks_ru) и [Расшифровка 17-значного китайского L-VIN](https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=vin_buying_checks_ru).

## 2. Тарифы Basic, Plus и Pro: что реально проверяется в КНР

| Тариф | Что проверяется внутри материкового Китая | Кому подходит |
| :--- | :--- | :--- |
| **Basic (бесплатно)** | Внутренняя комплектация КНР, тип привода (EV, PHEV, EREV, ДВС), ёмкость тяговой батареи кВт·ч, химия (LFP/NMC) и паспортный запас CLTC | Проверка реальной батареи и года выпуска до внесения задатка |
| **Plus** | ДТП, затопление, тотал, даты первого и последнего полисов в КНР, **число перерегистраций владельца в Китае**, признак такси/корпоративного парка и **официальные отзывы SAMR** | Подходит для любых подтверждённых авто из КНР, включая бензиновые модели и обычные гибриды |
| **Pro (EV, PHEV, EREV)** | Всё из Plus плюс облачные данные BMS за период эксплуатации в Китае: **SOH батареи (%)**, циклы зарядки и доля быстрых зарядок DC | Оценка реального остатка батареи и выявление машин после парков и агрегаторов |

- Сравнение пакетов и условия возврата средств при отсутствии записей: [Тарифы SinoEV VIN](https://www.sinoev.net/vin/plans?utm_source=github&utm_campaign=vin_buying_checks_ru)

## 3. Код WMI `LNN` (Chery Fulwin T9, Fulwin A8L, Jetour Shanhai L7 Plus)

В реальных запросах параллельного импорта вместе с `LVV` и `LVT` встречается заводской префикс **`LNN`** компании **Chery Automobile Co., Ltd.**:

- Охватывает гибриды PHEV **Chery Fulwin T9** (19 кВт·ч Gotion High-Tech), **Chery Fulwin A8L** (18,67 кВт·ч LFP Gotion High-Tech) и **Jetour Shanhai L7 Plus**.
- Справочники: [Декодер WMI LNN](https://www.sinoev.net/vin/wmi/lnn?utm_source=github&utm_campaign=vin_buying_checks_ru) и [Все WMI и модели Chery](https://www.sinoev.net/vin/brands/chery?utm_source=github&utm_campaign=vin_buying_checks_ru).

## 4. Тематические руководства

- [Проверка Zeekr 7X из Китая по VIN](https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=vin_buying_checks_ru)
- [Проверка Zeekr 9X из Китая по VIN](https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=vin_buying_checks_ru)
- [Проверка ДВС и гибридов параллельного экспорта КНР](https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=vin_buying_checks_ru)

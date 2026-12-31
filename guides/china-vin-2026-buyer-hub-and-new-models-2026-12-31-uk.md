# Довідник перевірки китайського VIN 2026: нові моделі, коди L та H, перевірка батареї SOH і пробігу

Практичний орієнтир для покупців та імпортерів в Україні перед купівлею вживаного електромобіля або гібрида з Китаю. Порожня відповідь у Carfax, autoDNA чи carVertical для 17-значного китайського VIN-коду не означає, що автомобіль не мав ДТП, затоплення чи скрученого пробігу в материковому Китаї.

## Поточне покриття SinoEV VIN (оновлення 2026-12-31)

- **35 кодів виробників (WMI) з префіксом L**: зокрема `LGX` і `LC0` (BYD), `L6T` і `LB3` (Zeekr та Geely), `LS6` (Changan та Deepal), `LFV` (FAW-Volkswagen), `LVG` (GAC Toyota), `LFM` (FAW Toyota), `LVH` (Dongfeng Honda), `LJD` (Kia EV5), `LVP` (DFSK) і `LNN` (Chery).
- **16 нових китайських WMI-кодів із префіксом H** за реєстром MIIT (зокрема `HVW`, `HXM`, `HLX`, `HJN`).
- **Перевірка скрученого пробігу (тариф Plus)**, страхові випадки в Китаї, позначки затоплення та повної загибелі (total loss), відклики SAMR і хмарний показник стану батареї `SOH` до експорту.

## Ключові довідкові сторінки (без мовного префікса)

| Тема | Посилання |
| :--- | :--- |
| Головний інструмент перевірки китайського VIN | https://www.sinoev.net/vin?utm_source=github&utm_campaign=gh_vin_20261231 |
| Розшифрування 17-значного VIN Китаю на L | https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=gh_vin_20261231 |
| Перевірка ДТП, затоплення та тоталу | https://www.sinoev.net/vin/topics/chinese-ev-accident-flood-total-loss-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Альтернатива autoDNA для китайських EV | https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=gh_vin_20261231 |
| Бензинові та гібридні авто з Китаю | https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Паралельний імпорт Honda та Toyota з Китаю | https://www.sinoev.net/vin/topics/china-parallel-import-honda-toyota-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Volkswagen ID.4 Crozz (LFV) | https://www.sinoev.net/vin/topics/vw-id4-crozz-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Deepal S07 і S05 (LS6) | https://www.sinoev.net/vin/topics/deepal-s07-s05-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Zeekr 7X (L6T) | https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Zeekr 9X (L6T) | https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Zeekr 007 GT | https://www.sinoev.net/vin/topics/zeekr-007-gt-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Geely Galaxy L7 | https://www.sinoev.net/vin/topics/geely-galaxy-l7-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Geely Monjaro та Okavango | https://www.sinoev.net/vin/topics/geely-monjaro-okavango-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Geely Starray EM-i | https://www.sinoev.net/vin/topics/geely-starray-em-i-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| BYD Han L і Tang L | https://www.sinoev.net/vin/topics/byd-han-l-tang-l-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| AITO M5, M7 і M9 | https://www.sinoev.net/vin/topics/aito-m5-m7-m9-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Avatr 07 | https://www.sinoev.net/vin/topics/avatr-07-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Kia EV5 (LJD) | https://www.sinoev.net/vin/topics/kia-ev5-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |
| Сторінка WMI LJD (Kia) | https://www.sinoev.net/vin/wmi/ljd?utm_source=github&utm_campaign=gh_vin_20261231 |
| Dongfeng E3, ePi 007 і Nammi 06 | https://www.sinoev.net/vin/topics/dongfeng-e3-epi-007-nammi-06-china-vin-check?utm_source=github&utm_campaign=gh_vin_20261231 |

## Межі даних і прозорість

- Хмарний `SOH` відображає телеметрію до експорту та не замінює діагностику BMS і перевірку ізоляції високої напруги під час огляду авто.
- Ремонт за готівку поза офіційними сервісами та страховими мережами Китаю може не відображатися у страхових базах.
- У довіднику не публікуються повні реальні 17-значні VIN-номери з міркувань приватності.
- Оператор сервісу SinoEV: SHINENUX HONGKONG COMPANY LIMITED (Hong Kong BRN 76773348). Контакт: `hi@sinoev.net`.

# Китайские VIN-коды (34 L-WMI + 16 H-WMI), проверка скрутки пробега и гид по Dongfeng (2026-12-30, RU)

**Издатель:** SinoEV VIN (оператор SHINENUX HONGKONG COMPANY LIMITED, Hong Kong BRN 76773348)
**Обновлено:** 2026-12-30
**Охват:** агрегированные данные по китайским 17-значным VIN (L-префикс и 16 проверенных H-префиксов MIIT). Реальные 17-значные VIN-номера не публикуются.
**Поддержка:** support@sinoev.net

## Что нового с 29 по 30 декабря 2026 года

1. **Онлайн-проверка 16 проверенных китайских H-префиксов MIIT:** помимо стандартных 17-значных L-VIN, онлайн-декодер SinoEV VIN теперь напрямую принимает HVW (Volkswagen Anhui ID.UNYX 06), HXM (Xiaomi), HLX (Li Auto), HJN (NIO), HES (smart), HAD (Exeed), HJR/HAG (Chery/Jetour), HAU (Audi FAW NEV), HAC (GAC Aion) и ещё 6 подтверждённых кодов MIIT. Нераспознанные H-префиксы вне списка по-прежнему проверяются вручную через support@sinoev.net.
2. **Проверка скрутки пробега в тарифе Plus:** тариф Plus проверяет не только страховые ДТП, тотал и смену владельцев в материковом Китае, но и признаки скрутки пробега и аномалии одометра до экспорта.
3. **Новый гид по Dongfeng E3 (LVP), ePi 007 и Nammi 06 (LDP):** отдельные заводы группы Dongfeng используют разные WMI (LVP у DFSK Sokon, LDP у Dongfeng Motor, LMX у Dongfeng Liuzhou для Forthing Friday). Для Nammi 06 и Aeolus L8 учтено уведомление об отзыве SAMR S2026M0105V (внутренние аварийные ручки и логика наружных полускрытых ручек).

## Почему Carfax, Автотека и autoDNA не заменяют проверку китайской истории

Carfax Europe и autoDNA фиксируют события только после импорта в Европу или Северную Америку. До вывоза из Китая страховые выплаты, пометки о затоплении и тотале, перерегистрации, работа в такси и доэкспортный облачный SOH батареи остаются вне европейских баз.

## Сводная матрица самых востребованных моделей и WMI (без придуманных VIN)

| Модель / семейство | Код WMI | Производитель в КНР | Что проверять до задатка |
| :--- | :--- | :--- | :--- |
| VW ID.4 Crozz / ID.6 Crozz | LFV | FAW-Volkswagen | Комплектация, китайские ДТП, скрутка пробега, облачный SOH (ID.UNYX 06 идёт с HVW) |
| VW ID.4 X | LSV | SAIC Volkswagen | Отличия китайской версии от европейской, страховые выплаты, SOH |
| BYD Song Plus / Song Pro / Sealion 05/06 | LGX, LC0 | BYD Auto | ДТП, тотал, коммерческая эксплуатация (такси), ёмкость Blade LFP и SOH |
| Deepal S05 / S07, Changan Nevo | LS6 | Changan Auto | Смена владельца, страховые случаи, точный тип установки (BEV / EREV) |
| Geely Galaxy L7, Monjaro, Okavango | LB3, L6T | Geely Auto | Разница BEV / PHEV / бензин (для бензинового Monjaro доступен Plus, без SOH) |
| Zeekr 7X / 9X / 007 GT | L6T | Zeekr / Geely | Страховая история КНР, скрутка пробега, циклы зарядки и доля DC |
| AITO M5 / M7 / M9 | LM8 | Seres Group | История ДТП и перерегистраций в Китае, SOH гибридной батареи |
| Toyota Frontlander / bZ4X / Allion | LVG, LFM, LTV | GAC / FAW Toyota | Для бензинового Allion (LFM) доступен Plus (ДТП и пробег); Pro SOH только для EV/PHEV |
| Dongfeng E3 / ePi 007 / Nammi 06 | LVP, LDP | DFSK Sokon / Dongfeng Motor | Разделение заводов LVP/LDP/LMX и отзыв SAMR S2026M0105V на Nammi 06 |
| Xiaomi SU7 / YU7, Li Auto L6/L7/L8/L9, NIO | HXM/LNB, HLX/LW4, HJN/LJ1 | Xiaomi / Li Auto / NIO | Проверка H-кодов MIIT напрямую онлайн; для NIO обязательно сверять аренду батареи BaaS |

## Тарифы и границы

- **Basic (бесплатно):** расшифровка заводских характеристик и проверка отзывов SAMR по модели и году выпуска.
- **Plus:** страховые ДТП, тотал, история перерегистраций, проверка скрутки пробега и риска такси в Китае (подходит также для бензиновых и неплагин-гибридных авто параллельного импорта).
- **Pro:** всё из Plus плюс облачный SOH батареи, оценка остаточной стоимости блока, циклы зарядки и доля быстрой DC-зарядки за период работы авто в Китае (после экспорта облако может перестать обновляться).
- **Гарантия возврата:** полный возврат денежных средств через support@sinoev.net, если по оплаченному Plus/Pro не удаётся получить страховую историю из Китая.

## Прямые ссылки на проверку (автовыбор языка)

- Главная SinoEV VIN: https://www.sinoev.net/vin?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Dongfeng E3, ePi 007 и Nammi 06 (LVP/LDP): https://www.sinoev.net/vin/topics/dongfeng-e3-epi-007-nammi-06-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- 17-значный китайский L-VIN (структура и расшифровка): https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Альтернатива autoDNA для авто из Китая: https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Бензиновые и гибридные авто из Китая: https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- VW ID.4 Crozz / ID.4 X (LFV/LSV): https://www.sinoev.net/vin/topics/vw-id4-crozz-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Deepal S07 / S05 (LS6): https://www.sinoev.net/vin/topics/deepal-s07-s05-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Geely Monjaro / Okavango (LB3/L6T): https://www.sinoev.net/vin/topics/geely-monjaro-okavango-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Geely Galaxy L7 (LB3): https://www.sinoev.net/vin/topics/geely-galaxy-l7-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- AITO M5 / M7 / M9 (LM8): https://www.sinoev.net/vin/topics/aito-m5-m7-m9-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Zeekr 7X и 9X (L6T): https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230 и https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Справочник WMI LVP (DFSK Sokon): https://www.sinoev.net/vin/wmi/lvp?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Справочник WMI LFV (FAW-Volkswagen): https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=hprefix_odometer_20261230
- Тарифы Basic, Plus и Pro: https://www.sinoev.net/vin/plans?utm_source=github&utm_campaign=hprefix_odometer_20261230

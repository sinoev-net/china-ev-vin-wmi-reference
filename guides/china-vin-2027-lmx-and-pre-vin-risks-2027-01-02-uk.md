# China EV L-VIN & H-Prefix Technical Reference (2027-01-02, Ukrainian)

Технічний довідник SinoEV VIN для перевірки 17-значного китайського VIN-коду (префікс L та підтверджені префікси H): заводська батарея, відкликання SAMR, історія страхових випадків у Китаї (ДТП, підтоплення, тотал, скручений пробіг) і хмарний SOH тягової батареї.

## Чому Carfax, autoDNA і carVertical повертають порожню історію?

Західні сервіси фіксують реєстрацію та страхові записи у США й Європі. Для автомобілів, зібраних та експлуатованих у материковому Китаї, страхові виплати, кампанії SAMR і комерційна експлуатація зберігаються лише у внутрішніх китайських джерелах.

| Параметр перевірки | Carfax / autoDNA / carVertical | SinoEV VIN (Basic / Plus / Pro) |
| :--- | :--- | :--- |
| Розшифровка WMI і батареї (kWh) | Відсутня або часткова для авто з КНР | Безкоштовно (Basic), 36 L-WMI та 16 H-WMI |
| Офіційні відкликання SAMR у Китаї | Немає доступу | Безкоштовний збіг партій (Basic): BYD, Zeekr, Geely |
| ДТП, підтоплення, тотал, скручений пробіг у КНР | Немає записів із КНР | Пакет Plus (повне повернення коштів без записів) |
| Хмарний SOH батареї та частка DC-зарядки | Недоступно | Пакет Pro для сумісних EV і PHEV |

## Найпопулярніші китайські префікси WMI (за реальними перевірками)

- `LGX` і `LC0`: BYD та Fangchengbao (увага: `LVV` належить Chery, а не BYD).
- `L6T` і `LB3`: Geely, Zeekr і Lynk & Co (відокремлено від Volvo China `LYV`, smart `HES` і Polestar `LPS`).
- `LFV` і `LSV`: FAW-Volkswagen (зокрема ID.4 Crozz) та SAIC Volkswagen.
- `LS6`: Changan, Deepal (S05, S07) і Avatr.
- `LFM`, `LVG`, `LVH`: Toyota та Honda китайської збірки (`LFM` FAW Toyota, `LVG` GAC Toyota, `LVH` Dongfeng Honda).
- `LMX`: Dongfeng Liuzhou Motor / Forthing (додано у січні 2027).
- `LNN`, `LVV`, `LVT`: Chery та Jetour.
- `LM8`: AITO та Seres.
- `LDP` і `LVP`: Dongfeng, Voyah і Seres 3.

## Прямі довідкові посилання (SinoEV VIN)

- Головна сторінка перевірки China VIN: https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_uk_20270102
- Розшифровка 17-значного китайського VIN на L: https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=vin_uk_20270102
- Ризики купівлі вживаного китайського авто до отримання VIN: https://www.sinoev.net/vin/topics/used-chinese-car-buying-risks-before-vin?utm_source=github&utm_campaign=vin_uk_20270102
- Перевірка ДТП, підтоплення і тоталу у Китаї: https://www.sinoev.net/vin/topics/chinese-ev-accident-flood-total-loss-check?utm_source=github&utm_campaign=vin_uk_20270102
- Альтернатива autoDNA для китайських електромобілів: https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=vin_uk_20270102
- Паралельний імпорт Honda та Toyota з Китаю: https://www.sinoev.net/vin/topics/china-parallel-import-honda-toyota-vin-check?utm_source=github&utm_campaign=vin_uk_20270102
- Бензинові та гібридні авто з Китаю (ICE/PHEV/HEV): https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=vin_uk_20270102
- Моделі та WMI-декодери:
  - VW ID.4 Crozz (`LFV`): https://www.sinoev.net/vin/topics/vw-id4-crozz-china-vin-check?utm_source=github&utm_campaign=vin_uk_20270102
  - BYD Song Plus (`LGX`): https://www.sinoev.net/vin/topics/byd-song-plus-china-vin-check?utm_source=github&utm_campaign=vin_uk_20270102
  - Deepal S07 / S05 (`LS6`): https://www.sinoev.net/vin/topics/deepal-s07-s05-china-vin-check?utm_source=github&utm_campaign=vin_uk_20270102
  - Zeekr 7X (`L6T`): https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=vin_uk_20270102
  - Zeekr 9X (`L6T`): https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=vin_uk_20270102
  - `LMX` (Dongfeng Forthing): https://www.sinoev.net/vin/wmi/lmx?utm_source=github&utm_campaign=vin_uk_20270102
  - `LFM` (FAW Toyota): https://www.sinoev.net/vin/wmi/lfm?utm_source=github&utm_campaign=vin_uk_20270102
  - `LVG` (GAC Toyota): https://www.sinoev.net/vin/wmi/lvg?utm_source=github&utm_campaign=vin_uk_20270102
  - `LVH` (Dongfeng Honda): https://www.sinoev.net/vin/wmi/lvh?utm_source=github&utm_campaign=vin_uk_20270102
  - `LGX` (BYD Auto): https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=vin_uk_20270102
  - `LC0` (BYD Auto Industry): https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_uk_20270102
  - `L6T` (Geely / Zeekr): https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=vin_uk_20270102
  - `LFV` (FAW-VW): https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_uk_20270102
  - `LS6` (Changan / Deepal / Avatr): https://www.sinoev.net/vin/wmi/ls6?utm_source=github&utm_campaign=vin_uk_20270102
  - Відкликання BYD (SAMR): https://www.sinoev.net/vin/brands/byd/recalls?utm_source=github&utm_campaign=vin_uk_20270102
  - Відкликання Zeekr (SAMR): https://www.sinoev.net/vin/brands/zeekr/recalls?utm_source=github&utm_campaign=vin_uk_20270102
  - Відкликання Geely (SAMR): https://www.sinoev.net/vin/brands/geely/recalls?utm_source=github&utm_campaign=vin_uk_20270102

Оператор: SHINENUX HONGKONG COMPANY LIMITED (BRN 76773348). Дані носять довідковий характер для звірки префіксів WMI та партій SAMR; виконання сервісних робіт підтверджуйте в офіційного дилера.

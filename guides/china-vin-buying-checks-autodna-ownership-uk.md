# Перевірка китайських електромобілів і PHEV за L-VIN перед купівлею в Україні (2026)

Чому **autoDNA**, **CARFAX** та **carVertical** не показують історію автомобілів із Китаю до експорту та які саме дані перевіряє [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_buying_checks_uk).

Оператор сервісу: `SHINENUX HONGKONG COMPANY LIMITED` (Hong Kong BRN `76773348`).

## 1. Де закінчується покриття західних баз

- **CARFAX Europe**, **autoDNA** і **carVertical** читають реєстри США, Канади та європейських країн після ввезення, але не підключені до страхових баз материкового Китаю і китайської хмарної телеметрії BMS.
- Практично кожен легковий автомобіль китайської збірки має **17-значний VIN на літеру L** за ISO 3779 (за винятком окремих H-кодів `HXM`, `HLX`, `HJN`, що перевіряються вручну через `support@sinoev.net`).

Детальне порівняння: [Альтернатива autoDNA для EV з Китаю](https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=vin_buying_checks_uk) та [Розшифровка 17-значного L-VIN із Китаю](https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=vin_buying_checks_uk).

## 2. Що входить у тарифи Basic, Plus та Pro

| Тариф | Джерела всередині материкового Китаю | Які ризики закриває перед оплатою завдатку |
| :--- | :--- | :--- |
| **Basic (безкоштовно)** | Заводська комплектація КНР, тип силової установки (EV, PHEV, EREV, ДВЗ), ємність батареї в кВт·год, хімія (LFP чи NMC) і пробіг CLTC | Захист від підміни батареї меншої ємності, комплектації або модельного року |
| **Plus** | Страхові випадки ДТП, підтоплення, тотальні списання, дати першого та останнього полісів ОСАЦВ у КНР, **кількість перереєстрацій власників у Китаї**, ознака комерційного парку чи таксі та **відкликання SAMR** | Перевірка прихованих кузовних ремонтів, частої зміни власників і сервісних кампаній для всіх підтверджених типів приводу |
| **Pro (EV, PHEV, EREV)** | Усі дані Plus плюс перед-експортні хмарні журнали BMS: **SOH батареї (%)**, кількість циклів зарядки та частка швидких зарядок DC | Виявлення зношених батарей після корпоративного використання чи таксі (можливість зупинки хмарних оновлень після експорту враховано) |

- Порівняння тарифів та гарантія повного повернення коштів без записів: [Тарифи SinoEV VIN](https://www.sinoev.net/vin/plans?utm_source=github&utm_campaign=vin_buying_checks_uk)
- Перевірка ДТП, підтоплень і тоталу: [Гід щодо ДТП і тоталу в КНР](https://www.sinoev.net/vin/topics/chinese-ev-accident-flood-total-loss-check?utm_source=github&utm_campaign=vin_buying_checks_uk)

## 3. Код WMI `LNN` (Chery Fulwin T9, Fulwin A8L, Jetour Shanhai L7 Plus)

Окрім кодів `LVV` та `LVT`, на гібридах Chery Group зустрічається префікс **`LNN`** (`Chery Automobile Co., Ltd.`):

- Підтверджені моделі включають **Chery Fulwin T9** (батарея 19 кВт·год Gotion High-Tech), **Chery Fulwin A8L** (18,67 кВт·год LFP Gotion High-Tech) та **Jetour Shanhai L7 Plus** PHEV.
- Довідники: [Декодер WMI LNN](https://www.sinoev.net/vin/wmi/lnn?utm_source=github&utm_campaign=vin_buying_checks_uk) та [Сторінка Chery VIN](https://www.sinoev.net/vin/brands/chery?utm_source=github&utm_campaign=vin_buying_checks_uk).

## 4. Суміжні сценарії перед покупкою

- [Перевірка Zeekr 7X за китайським VIN](https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=vin_buying_checks_uk)
- [Перевірка Zeekr 9X за китайським VIN](https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=vin_buying_checks_uk)
- [Перевірка ДВЗ та гібридів паралельного імпорту з КНР](https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=vin_buying_checks_uk)

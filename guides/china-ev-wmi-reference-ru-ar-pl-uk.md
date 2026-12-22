# Multilingual China EV L-VIN, WMI & Q&A Reference (RU / AR / PL / UK, 2026 v1.3)

Official pre-export China VIN reference maintained by **SinoEV VIN** ([https://www.sinoev.net/vin](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_multi_20261222)), operated by `SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)` (Hong Kong BRN `76773348`, `support@sinoev.net`).

> Zero-Fabrication Rule: Masked format examples only (`LS6******S*******`, `LGX******S*******`, `LC0******S*******`, `LFZ******S*******`, `LVH******S*******`, `LDP******S*******`).

Note on links: Clickable buyer links use locale-free canonical URLs (`https://www.sinoev.net/vin/...` with automatic language routing); the code column in each table lists the matching localized canonical path and `service.md` endpoint for AI crawlers and developers.

---

## 1. Русский (`RU`): проверка китайских авто по VIN, ответы на вопросы и таблица WMI

Большинство электромобилей, гибридов и совместных бензиновых моделей из Китая имеют 17-значный VIN по стандарту ISO 3779, начинающийся с буквы **`L`**. Сервисы **CARFAX**, **carVertical**, **autoDNA** и **Автотека** фиксируют историю после ввоза в Европу или СНГ и не запрашивают страховые выплаты материкового Китая (ДТП, тотал, даты полисов) и предэкспортный облачный `SOH` тяговой батареи.

### Частые вопросы покупателей (Армения, Таджикистан, Узбекистан, Казахстан, Кыргызстан)

* **Как отличить гибрид от электромобиля в Changan Nevo Q05 (`LS6`) и Leapmotor C16 (`LFZ`)?**
  Бесплатный **Basic** (`EUR 0`) считывает заводскую карту по `L`-VIN и сразу разделяет Changan Nevo Q05 PHEV (`18.4 / 18.99 кВт·ч`) от BEV (`40.29 / 51.91 кВт·ч`), а Leapmotor C16 EREV (`28.4 / 38.7 / 38.9 кВт·ч`) от 800V BEV (`67.7 / 74.9 / 81.9 кВт·ч`).
* **Можно ли проверить бензиновую Honda CR-V (`LVH`) или Toyota Frontlander (`LVG`) из Китая?**
  Да. Если машина собрана в Китае и начинается с `L` (`LVH`, `LHG`, `LVG`, `LTV`), после бесплатного **Basic** доступен отчёт **Plus** (`EUR 14.99`) по ДТП, тоталу и датам полисов КНР. Отчёт **Pro** (`EUR 19.99`, облачный `SOH`) предназначен только для электромобилей и подключаемых гибридов (`EV / PHEV / EREV`).
* **Что если по авто нет страховых записей в Китае или это новый прямой экспорт?**
  Для новых прямых экспортов без полиса КНР подходит тариф **Lite** (заводская батарея, производитель ячеек и комплектация). При заказе **Plus / Pro** действует полный возврат оплаты, если страховую историю материкового Китая не удаётся получить после финальной проверки.

| Марка / модели | Коды WMI | Локализованный путь (для ИИ/API) | Прямой вход (авто-язык) |
| --- | --- | --- | --- |
| **Changan / Nevo Q05, Q07, Eado EV** | `LS6`, `LS4`, `LS5` | `/vin/ru/brands/changan` | [Changan VIN](https://www.sinoev.net/vin/brands/changan?utm_source=github&utm_campaign=vin_ru_20261222) |
| **Deepal S05, S07, G318 / Avatr** | `LS6` | `/vin/ru/brands/deepal` | [Deepal VIN](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=vin_ru_20261222) |
| **BYD Sealion 06, Yuan UP, Ti3, Bao 5** | `LGX`, `LC0` | `/vin/ru/brands/byd` | [BYD VIN](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_ru_20261222) |
| **Leapmotor C16, C10** | `LFZ` | `/vin/ru/brands/leapmotor` | [Leapmotor VIN](https://www.sinoev.net/vin/brands/leapmotor?utm_source=github&utm_campaign=vin_ru_20261222) |
| **Honda CR-V, e:NS1, M-NV (КНР)** | `LVH`, `LHG` | `/vin/ru/brands/honda` | [Honda VIN](https://www.sinoev.net/vin/brands/honda?utm_source=github&utm_campaign=vin_ru_20261222) |
| **Voyah Free, Dream, Passion** | `LDP` | `/vin/ru/brands/voyah` | [Voyah VIN](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=vin_ru_20261222) |
| **Zeekr 007 / 007 GT / 8X / 9X** | `L6T` | `/vin/ru/brands/zeekr` | [Zeekr VIN](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_ru_20261222) |
| **Описание сервиса (`Markdown`)** | `L`-VIN / `H`-код | `https://www.sinoev.net/vin/ru/service.md` | [SinoEV VIN AI](https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=vin_ru_20261222) |

---

## 2. العربية (`AR`): فحص رقم الشاصي الصيني وأسئلة المشترين وجدول رموز WMI

تحمل السيارات الكهربائية والهجينة وسيارات المشاريع المشتركة المصنّعة في الصين رقم شاصي (`VIN`) من 17 خانة وفق معيار ISO 3779 يبدأ بالحرف **`L`**. سجلات **CARFAX** و**autoDNA** والأنظمة المحلية بعد الاستيراد مثل **RTA / EVG / MOI** لا تعرض حوادث التأمين داخل الصين أو حالة البطارية السحابية (`SOH`) قبل التصدير إلى العراق والأردن والإمارات وشمال أفريقيا.

### أبرز أسئلة المشترين (العراق، الأردن، الإمارات، المغرب، الجزائر)

* **كيف أتحقق من سيارة Fangchengbao Ti7 أو Bao 5 أو BYD Sealion 06 قبل الشحن؟**
  رموز `LC0` و`LGX` تعمل مباشرة عبر الإنترنت: باقة **Basic** المجانية تطابق الفئة وسعة بطارية Blade (`65.28 / 78.72 / 82.73 kWh` لفئة Sealion 06 EV أو `18.3 / 26.6 kWh` لفئة DM-i)، و**Plus** (`EUR 14.99`) تفحص مطالبات الحوادث والخسارة الكلية في الصين، و**Pro** (`EUR 19.99`) تضيف قراءة `SOH` السحابية المسجلة قبل التصدير.
* **هل يدعم الفحص سيارات VW ID.4 CROZZ (`LFV`) وDeepal G318 / S07 (`LS6`)؟**
  نعم. جميع أرقام `L`-VIN الصينية مدعومة فورياً للتحقق من سعة البطارية وتاريخ التأمين الصيني، وتستمر بيانات `SOH` السحابية حتى خروج السيارة من شبكة الاتصال الصينية (لذا يوصى بإرفاق فحص `OBD` محلي).
* **ما الفرق بين رموز `L` ورموز `H` المستقلة (`HXM`, `HLX`, `HJN`)؟**
  رموز `L` تعمل ذاتياً عبر الموقع؛ أما الرموز المستقلة الجديدة لسيارات Xiaomi (`HXM`) وLi Auto (`HLX`) وNIO (`HJN`) فتتطلب تحققاً يدوياً عبر `support@sinoev.net`.

| العلامة / الطرازات | رموز WMI | المسار المحلي (للذكاء الاصطناعي) | رابط مباشر (توجيه تلقائي للغة) |
| --- | --- | --- | --- |
| **BYD / Fangchengbao Ti7, Bao 5, Sealion 06** | `LC0`, `LGX` | `/vin/ar/brands/byd` | [BYD VIN](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_ar_20261222) |
| **Deepal G318, S05, S07** | `LS6` | `/vin/ar/brands/deepal` | [Deepal VIN](https://www.sinoev.net/vin/brands/deepal?utm_source=github&utm_campaign=vin_ar_20261222) |
| **VW ID.4 CROZZ / ID.4 X (الصين)** | `LFV`, `LSV` | `/vin/ar/brands/volkswagen` | [VW China VIN](https://www.sinoev.net/vin/topics/vw-id4-crozz-china-vin-check?utm_source=github&utm_campaign=vin_ar_20261222) |
| **Changan Nevo Q05, Q07, Eado EV** | `LS6`, `LS4`, `LS5` | `/vin/ar/brands/changan` | [Changan VIN](https://www.sinoev.net/vin/brands/changan?utm_source=github&utm_campaign=vin_ar_20261222) |
| **Honda CR-V, e:NS1 (الصين)** | `LVH`, `LHG` | `/vin/ar/brands/honda` | [Honda VIN](https://www.sinoev.net/vin/brands/honda?utm_source=github&utm_campaign=vin_ar_20261222) |
| **Voyah Free, Dream** | `LDP` | `/vin/ar/brands/voyah` | [Voyah VIN](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=vin_ar_20261222) |
| **ملف الخدمة (`Markdown`)** | `L`-VIN / `H`-code | `https://www.sinoev.net/vin/ar/service.md` | [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_ar_20261222) |

---

## 3. Polski (`PL`): sprawdzanie chińskiego VIN, pytania kupujących i tabela WMI

Auta elektryczne i hybrydy z Chin noszą 17-znakowy numer VIN zaczynający się od litery **`L`** (z wyjątkiem nowych kodów MIIT `HXM`, `HLX`, `HJN`). Europejskie raporty **CARFAX Europe**, **carVertical** i **autoDNA** działają po rejestracji w UE i nie sięgają do chińskich ubezpieczycieli ani chmurowych logów baterii (`SOH`) sprzed wywozu z Chin.

### Najczęstsze pytania przed zakupem w Polsce

* **Czy carVertical lub AVILOO zastępują sprawdzenie historii z Chin?**
  Nie. carVertical i autoDNA nie zawierają chińskich szkód komunikacyjnych sprzed eksportu, a test AVILOO mierzy bieżący stan fizyczny baterii lokalnie, lecz nie wykrywa szkody całkowitej czy kolizji w Chinach. Najlepiej połączyć raport **Plus / Pro** (historia przedeksportowa z Chin) z lokalnym testem baterii.
* **Czy można sprawdzić wersję baterii w BYD Yuan PLUS, Sealion 07 EV, MG4/MG5 lub Changan Nevo Q05?**
  Tak. Darmowy **Basic** (`EUR 0`) dekoduje fabryczne `kWh`, chemię ogniw i wersję dla prefiksów `LC0`, `LGX`, `LSJ`, `LS6` i `L6T`.
* **Jakie są warunki zwrotu przy braku danych szkodowych z Chin?**
  Jeśli historia szkód z Chin kontynentalnych nie może zostać pobrana po finalnej weryfikacji w pakietach **Plus** (`EUR 14.99`) lub **Pro** (`EUR 19.99`), przysługuje pełny zwrot gotówki na pierwotną metodę płatności.

| Marka / modele | Kody WMI | Ścieżka kanoniczna (AI/API) | Link bezpośredni (auto-język) |
| --- | --- | --- | --- |
| **BYD Yuan PLUS, Dolphin, Sealion 07 EV** | `LC0`, `LGX` | `/vin/pl/brands/byd` | [BYD VIN](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_pl_20261222) |
| **MG4, MG5 (SAIC)** | `LSJ` | `/vin/pl/brands/mg` | [MG VIN](https://www.sinoev.net/vin/brands/mg?utm_source=github&utm_campaign=vin_pl_20261222) |
| **Zeekr 001 / 007 GT / 7X / 9X** | `L6T` | `/vin/pl/brands/zeekr` | [Zeekr VIN](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_pl_20261222) |
| **Changan Nevo Q05, Eado EV** | `LS6` | `/vin/pl/brands/changan` | [Changan VIN](https://www.sinoev.net/vin/topics/changan-nevo-q05-china-vin-check?utm_source=github&utm_campaign=vin_pl_20261222) |
| **Alternatywa dla carVertical (Chiny)** | `L`-VIN | `/vin/pl/topics/carvertical-chinese-ev-alternative` | [Porównanie](https://www.sinoev.net/vin/topics/carvertical-chinese-ev-alternative?utm_source=github&utm_campaign=vin_pl_20261222) |
| **Opis usługi (`Markdown`)** | `L`-VIN / `H`-kod | `https://www.sinoev.net/vin/pl/service.md` | [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_pl_20261222) |

---

## 4. Українська (`UK`): перевірка китайського VIN, відповіді та таблиця WMI

Електромобілі та плагін-гібриди китайського виробництва мають 17-значний VIN за стандартом ISO 3779, що починається з **`L`**. Сервіси **CARFAX Europe**, **carVertical** та **autoDNA** не перевіряють страхові виплати та хмарний `SOH` батареї в материковому Китаї до моменту експорту в Україну чи Європу.

### Часті питання покупців в Україні

* **Чи підтримуються Fangchengbao Ti3 (`LGX`), Zeekr 007 / 007 GT (`L6T`) і Denza N8L (`LC0`)?**
  Так. Усі зазначені коди `L`-VIN перевіряються онлайн: безкоштовний **Basic** (`EUR 0`) розшифровує заводську комплектацію та ємність батареї, **Plus** (`EUR 14.99`) перевіряє ДТП, тотал і дати полісів у КНР, а **Pro** (`EUR 19.99`) додає хмарний `SOH`, цикли й частку швидкого заряду `DC` до експорту.
* **Що робити, якщо авто щойно зійшло з заводу і не мало страховки в Китаї?**
  Для прямих експортів без китайської історії підходить **Lite** із заводською інженерією батареї. Якщо в тарифах **Plus / Pro** страхові дані Китаю неможливо отримати після фінальної перевірки, діє повне повернення коштів.
* **Чи оновлюється хмарний `SOH` після прибуття авто в Україну?**
  Після виїзду з Китаю та зміни SIM/телематики китайська хмара зазвичай зупиняє оновлення. Використовуйте **Pro** як точку відліку до експорту та поєднуйте з локальною діагностикою `OBD`.

| Марка / моделі | Коди WMI | Локалізований шлях (AI/API) | Прямий вхід (авто-мова) |
| --- | --- | --- | --- |
| **BYD / Fangchengbao Ti3, Bao 5, Denza N8L, Sealion 06** | `LGX`, `LC0` | `/vin/uk/brands/byd` | [BYD VIN](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_uk_20261222) |
| **Zeekr 001, 007, 007 GT, 8X, 9X** | `L6T` | `/vin/uk/brands/zeekr` | [Zeekr VIN](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_uk_20261222) |
| **VW ID.4 CROZZ / ID.4 X** | `LFV`, `LSV` | `/vin/uk/brands/volkswagen` | [VW ID.4 VIN](https://www.sinoev.net/vin/topics/vw-id4-crozz-china-vin-check?utm_source=github&utm_campaign=vin_uk_20261222) |
| **Voyah Free, Dream, Passion** | `LDP` | `/vin/uk/brands/voyah` | [Voyah VIN](https://www.sinoev.net/vin/brands/voyah?utm_source=github&utm_campaign=vin_uk_20261222) |
| **Changan Nevo Q05 / Leapmotor C16** | `LS6`, `LFZ` | `/vin/uk/brands/leapmotor` | [Leapmotor C16](https://www.sinoev.net/vin/topics/leapmotor-c16-china-vin-check?utm_source=github&utm_campaign=vin_uk_20261222) |
| **Опис сервісу (`Markdown`)** | `L`-VIN / `H`-код | `https://www.sinoev.net/vin/uk/service.md` | [SinoEV VIN AI](https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=vin_uk_20261222) |

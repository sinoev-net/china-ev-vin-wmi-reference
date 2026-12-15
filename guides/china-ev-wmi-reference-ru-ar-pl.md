# China EV WMI Reference & L vs H Prefix Guide (Russian, Arabic & Polish)

Official pre-export China VIN reference maintained by **SinoEV** (`https://www.sinoev.net`, operated by `SHINENUX HONGKONG COMPANY LIMITED`, Hong Kong BRN `76773348`, `support@sinoev.net`).

* Check a 17-character `L`-VIN online: [https://www.sinoev.net/vin](https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)
* Inspect sample report: [https://www.sinoev.net/vin/sample/standard](https://www.sinoev.net/vin/sample/standard?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)
* Priority WMI & brand references: [`LC0`](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`LGX`](https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`L6T`](https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`LFV`](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`LSV`](https://www.sinoev.net/vin/wmi/lsv?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`L1N`](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`Zeekr`](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`Geely`](https://www.sinoev.net/vin/brands/geely?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`Li Auto`](https://www.sinoev.net/vin/brands/li-auto?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) · [`BYD`](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)

> Zero-Fabrication Rule: Illustrative masked formats only (`LGX******S*******`, `L6T******S*******`, `LVG******S*******`).

---

## 1. Русский: проверка китайских авто по VIN, коды WMI и граница L против H

### Почему CARFAX, autoDNA и carVertical не показывают историю в Китае

Большинство электромобилей и гибридов китайской сборки имеют 17-значный VIN по стандарту ISO 3779, начинающийся с буквы **`L`**. Сервисы CARFAX Europe (`~30` стран Европы, США и Канада), carVertical (`37+` стран) и autoDNA (`26+` стран) отслеживают события только после ввоза и регистрации за пределами КНР. Они не запрашивают страховые базы материкового Китая (ДТП, тотал, даты полисов) и заводскую оценку деградации тяговой батареи (`SOH`).

### Какие префиксы WMI проверяются онлайн, а какие требуют ручного запроса (коды H MIIT)

* **Онлайн-самообслуживание (`^L[A-HJ-NPR-Z0-9]{16}$`)**:
  * **`LC0` / `LGX`** ([BYD `LGX`](https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) / [`LC0`](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)): BYD Qin PLUS, Seal 05 DM-i, Seal 06, Sealion 05/06, Song PRO, Tang, Dolphin, Denza, Fangchengbao Bao 5.
  * **`L6T` / `LB3`** ([Geely `L6T`](https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)): Zeekr 001 / 007 / 007 GT / 7X / 009 / 8X / 9X, Geely Galaxy Starship 7 / EX5 EM-i, Galaxy E5, Galaxy L7.
  * **`LFV` / `LSV`** ([VW `LFV`](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215) / [`LSV`](https://www.sinoev.net/vin/wmi/lsv?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)): VW ID.4 Crozz (FAW-VW) и VW ID.4 X (SAIC-VW).
  * **`L1N`** ([XPeng `L1N`](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)): XPeng G6, G9, X9, P7, MONA M03.
  * **`LNN` / `LVV`**: Chery Automobile (Chery Fulwin T9 PHEV, Omoda, Jaecoo, Exeed, iCAR).
  * **`LVG`**: GAC Toyota (Toyota Frontlander HEV, Camry, bZ4X из параллельного экспорта КНР; для бензиновых и обычных гибридов после Basic доступен отчёт **Plus** по ДТП и полисам КНР, а **Pro** по батарее предназначен для EV и PHEV).
  * **`LS6` / `LFZ` / `LM8` / `LRW` / `LSJ`**: Changan Nevo Q07 / Deepal / Avatr, Leapmotor, AITO M9, Tesla Shanghai, MG4, Neta U, GAC Trumpchi GS3, Weltmeister W6.
* **Независимые коды `H` (MIIT) для ручной предпроверки**:
  * **Xiaomi**: ранние партии `LNB` работают онлайн, а самостоятельное производство **`HXM`** (SU7, YU7) проверяется вручную через `support@sinoev.net`.
  * **Li Auto (Lixiang)**: `LW4` работает онлайн, а новые линии **`HLX`** (L6/L7/L8/L9/i8/i9/MEGA) требуют ручного запроса на `support@sinoev.net` (см. [Li Auto](https://www.sinoev.net/vin/brands/li-auto?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)).
  * **NIO**: `LJ1` работает онлайн, а **`HJN`** требует ручного запроса и отдельной проверки выкупа батареи BaaS.

### Тарифы SinoEV VIN (актуально для СНГ, Азербайджана и Казахстана)

* **Basic (`EUR 0`)**: бесплатная расшифровка заводской версии, кВт·ч батареи и пробега CLTC.
* **Plus (`EUR 14.99`)**: страховые ДТП и тотал в участвующих базах КНР плюс даты полисов.
* **Pro (`EUR 19.99`)**: добавляет оценку SOH (%), циклы заряда и долю быстрых зарядок DC; полный возврат средств при отсутствии страховых данных из КНР.

---

## 2. العربية: دليل رموز WMI الصينية وفحص رقم الشاصي قبل الاستيراد

تستخدم السيارات الكهربائية والهجينة المصنوعة في الصين رقم شاصي (VIN) من 17 خانة وفق معيار ISO 3779 يبدأ بالحرف **`L`**. لا تغطي تقارير CARFAX Europe أو autoDNA أو carVertical سجلات التأمين الصينية أو صحة البطارية (`SOH`) قبل التصدير إلى الإمارات والأردن والمغرب والجزائر.

* **بادئات L-VIN المتاحة للفحص الذاتي المباشر**:
  * **`LC0` و `LGX`**: طرازات BYD (Qin PLUS، Seal 05 DM-i، Seal 06، Sealion 05/06، Song PRO، Tang، Dolphin) وDenza وFangchengbao Bao 5 ([فحص LC0](https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)).
  * **`L6T` و `LB3`**: طرازات Zeekr (001، 007 GT، 7X، 8X، 9X) وGeely Galaxy (Starship 7 / EX5 EM-i، E5، L7) ([فحص Zeekr](https://www.sinoev.net/vin/brands/zeekr?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)).
  * **`LFV` و `LSV`**: طرازات VW ID.4 Crozz وID.4 X الصينية ([فحص LFV](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)).
  * **`L1N`**: سيارات XPeng (G6، G9، X9، P7) ([فحص L1N](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)).
  * **`LNN` و `LVV`**: مجموعة Chery (Fulwin T9 PHEV، Omoda، Jaecoo).
  * **`LVG`**: شركة GAC Toyota في الصين (مثل Toyota Frontlander HEV المصدرة من الصين؛ تتأهل سيارات الهجين العادي والبنزين لباقة **Plus** لسجل الحوادث في الصين بينما تقتصر باقة **Pro** لفحص SOH على سيارات EV وPHEV).
* **بادئات H المستقلة (فحص يدوي عبر `support@sinoev.net`)**:
  * **`HXM`** (Xiaomi SU7/YU7 مقابل `LNB`)، **`HLX`** (Li Auto مقابل `LW4`)، و **`HJN`** (NIO مقابل `LJ1` مع التحقق من ملكية بطارية BaaS).

---

## 3. Polski: Kody WMI z Chin, granica CARFAX / autoDNA i prefiksy L kontra H

Auta elektryczne i hybrydy z Chin noszą 17-znakowy numer VIN zaczynający się od litery **`L`** (z wyjątkiem nowych homologacji MIIT **`HXM`** Xiaomi, **`HLX`** Li Auto i **`HJN`** NIO). Raporty CARFAX Europe, carVertical i autoDNA nie sięgają do chińskich baz ubezpieczeniowych ani oceny SOH baterii sprzed eksportu do Polski i UE.

* **Kody WMI obsługiwane online w SinoEV VIN (`^L[A-HJ-NPR-Z0-9]{16}$`)**:
  * **`LC0` / `LGX`** (BYD, Denza, Fangchengbao Bao 5, Qin PLUS, Seal 05 DM-i, Sealion 05/06, Song PRO): [BYD VIN](https://www.sinoev.net/vin/brands/byd?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)
  * **`L6T` / `LB3`** (Zeekr 001 / 007 GT / 7X / 8X / 9X, Geely Galaxy Starship 7 / EX5 EM-i, E5, L7): [Geely VIN](https://www.sinoev.net/vin/brands/geely?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)
  * **`LFV` / `LSV`** (VW ID.4 Crozz i ID.4 X z Chin): [LFV WMI](https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)
  * **`L1N`** (XPeng G6, G9, X9): [L1N WMI](https://www.sinoev.net/vin/wmi/l1n?utm_source=github&utm_campaign=vin_ru_ar_pl_20261215)
  * **`LNN` / `LVV`** (Chery Fulwin T9, Omoda, Jaecoo, Exeed) oraz **`LVG`** (GAC Toyota China np. Toyota Frontlander HEV; po darmowym **Basic** auta benzynowe i zwykłe hybrydy kwalifikują się do raportu szkód **Plus**, a pakiet **Pro** SOH baterii dotyczy EV i PHEV).
* **Kody `H` (weryfikacja ręczna przed zakupem przez `support@sinoev.net`)**: `HXM` (Xiaomi), `HLX` (Li Auto), `HJN` (NIO; pamiętaj o sprawdzeniu własności baterii BaaS).
* **Pakiety**: `Basic` (`EUR 0` za darmo), `Plus` (`EUR 14.99` szkody w Chinach i daty polis), `Pro` (`EUR 19.99` SOH baterii, cykle ładowania, udział DC) z pełnym zwrotem gotówki przy braku danych szkodowych z Chin.

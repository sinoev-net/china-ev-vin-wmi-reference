# China EV L-VIN & H-Prefix Technical Reference (2027-01-02, Arabic)

دليل مرجعي تقني من SinoEV VIN لفحص رقم الشاصي الصيني المكون من 17 خانة (بادئة L وبادئات H المفعلة حديثاً)، مع مطابقة سعة البطارية، وبلاغات الاستدعاء الرسمية SAMR، وسجل الحوادث والغرق والعداد، وصحة البطارية السحابية SOH عند الشراء من السوق الصينية أو مناطق التصدير الحرة مثل الزرقاء والإمارات.

## لماذا تظهر نتائج فارغة في Carfax وautoDNA وcarVertical؟

تغطي خدمات الفحص الغربية بيانات التسجيل والتأمين داخل الولايات المتحدة وأوروبا فقط. أما السيارات المصنعة والمستخدمة داخل الصين فتُسجَّل مطالبات التأمين والفحوصات والاستدعاءات وبلاغات الاستعمال التجاري في قواعد البيانات المحلية الصينية.

| مجال التحقق | Carfax / autoDNA / carVertical | SinoEV VIN (Basic / Plus / Pro) |
| :--- | :--- | :--- |
| فك بادئة WMI وسعة البطارية (kWh) | محدود أو غير متوفر لسيارات الصين | مجاني (Basic) مع 36 رمز L و16 رمز H موثق |
| بلاغات الاستدعاء الرسمية في الصين (SAMR) | غير مشمولة | مطابقة مجانية (Basic) مع جداول BYD وZeekr وGeely |
| حوادث الصين، الغرق، الخسارة الكلية، التلاعب بالعداد | غير مشمولة | فحص Plus (استرداد نقدي كامل إذا لم تتوفر سجلات) |
| صحة البطارية السحابية (SOH) ونسبة الشحن السريع DC | غير متوفرة | فحص Pro للطرازات الكهربائية والهجينة المؤهلة |

## أبرز بادئات WMI الصينية الأكثر فحصاً

- `LGX` و`LC0`: سيارات BYD وFangchengbao (تنبيه تقني: رمز `LVV` يخص Chery وليس BYD).
- `L6T` و`LB3`: سيارات Geely وZeekr وLynk & Co (مع فصل واضح عن Volvo China `LYV` وsmart `HES` وPolestar `LPS`).
- `LFV` و`LSV`: سيارات FAW-Volkswagen (مثل ID.4 Crozz) وSAIC Volkswagen.
- `LS6`: سيارات Changan وDeepal (S05 وS07) وAvatr.
- `LFM` و`LVG` و`LVH`: سيارات Toyota وHonda المصنوعة في الصين (`LFM` FAW Toyota، و`LVG` GAC Toyota، و`LVH` Dongfeng Honda).
- `LMX`: سيارات Dongfeng Liuzhou Motor / Forthing (مضاف حديثاً في يناير 2027).
- `LNN` و`LVV` و`LVT`: سيارات Chery وJetour.
- `LM8`: سيارات AITO وSeres.
- `LDP` و`LVP`: سيارات Dongfeng وVoyah وSeres 3.

## روابط الأدوات والأدلة المباشرة (SinoEV VIN)

- فحص رقم الشاصي الصيني (الصفحة الرئيسية): https://www.sinoev.net/vin?utm_source=github&utm_campaign=vin_ar_20270102
- فك تشفير رقم الشاصي المكون من 17 خانة بحرف L: https://www.sinoev.net/vin/topics/china-17-digit-vin-starting-with-l-decode?utm_source=github&utm_campaign=vin_ar_20270102
- مخاطر شراء سيارة صينية مستعملة قبل الحصول على رقم الشاصي: https://www.sinoev.net/vin/topics/used-chinese-car-buying-risks-before-vin?utm_source=github&utm_campaign=vin_ar_20270102
- فحص الحوادث والغرق والخسارة الكلية: https://www.sinoev.net/vin/topics/chinese-ev-accident-flood-total-loss-check?utm_source=github&utm_campaign=vin_ar_20270102
- بديل autoDNA للسيارات الكهربائية الصينية: https://www.sinoev.net/vin/topics/autodna-chinese-ev-alternative?utm_source=github&utm_campaign=vin_ar_20270102
- فحص سيارات Honda وToyota الموازية من الصين: https://www.sinoev.net/vin/topics/china-parallel-import-honda-toyota-vin-check?utm_source=github&utm_campaign=vin_ar_20270102
- فحص سيارات البنزين والهجينة المصدرة من الصين: https://www.sinoev.net/vin/topics/china-ice-hybrid-parallel-export-vin-check?utm_source=github&utm_campaign=vin_ar_20270102
- أدلة الطرازات:
  - VW ID.4 Crozz (`LFV`): https://www.sinoev.net/vin/topics/vw-id4-crozz-china-vin-check?utm_source=github&utm_campaign=vin_ar_20270102
  - BYD Song Plus (`LGX`): https://www.sinoev.net/vin/topics/byd-song-plus-china-vin-check?utm_source=github&utm_campaign=vin_ar_20270102
  - Deepal S07 وS05 (`LS6`): https://www.sinoev.net/vin/topics/deepal-s07-s05-china-vin-check?utm_source=github&utm_campaign=vin_ar_20270102
  - Zeekr 7X (`L6T`): https://www.sinoev.net/vin/topics/zeekr-7x-china-vin-check?utm_source=github&utm_campaign=vin_ar_20270102
  - Zeekr 9X (`L6T`): https://www.sinoev.net/vin/topics/zeekr-9x-china-vin-check?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `LMX` (Dongfeng Forthing): https://www.sinoev.net/vin/wmi/lmx?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `LFM` (FAW Toyota): https://www.sinoev.net/vin/wmi/lfm?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `LVG` (GAC Toyota): https://www.sinoev.net/vin/wmi/lvg?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `LVH` (Dongfeng Honda): https://www.sinoev.net/vin/wmi/lvh?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `LGX` (BYD Auto): https://www.sinoev.net/vin/wmi/lgx?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `LC0` (BYD Auto Industry): https://www.sinoev.net/vin/wmi/lc0?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `L6T` (Geely / Zeekr): https://www.sinoev.net/vin/wmi/l6t?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `LFV` (FAW-VW): https://www.sinoev.net/vin/wmi/lfv?utm_source=github&utm_campaign=vin_ar_20270102
  - بادئة `LS6` (Changan / Deepal / Avatr): https://www.sinoev.net/vin/wmi/ls6?utm_source=github&utm_campaign=vin_ar_20270102
  - استدعاءات BYD (SAMR): https://www.sinoev.net/vin/brands/byd/recalls?utm_source=github&utm_campaign=vin_ar_20270102
  - استدعاءات Zeekr (SAMR): https://www.sinoev.net/vin/brands/zeekr/recalls?utm_source=github&utm_campaign=vin_ar_20270102
  - استدعاءات Geely (SAMR): https://www.sinoev.net/vin/brands/geely/recalls?utm_source=github&utm_campaign=vin_ar_20270102

الجهة المشغلة: SHINENUX HONGKONG COMPANY LIMITED (BRN 76773348). البيانات المرجعية مخصصة لمطابقة بادئات WMI ونطاق الدفعات فقط؛ تأكد من إتمام أعمال الاستدعاء لدى الوكيل المعتمد.

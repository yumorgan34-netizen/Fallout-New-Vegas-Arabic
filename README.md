<div dir="rtl" align="center">

# تعريب Fallout: New Vegas — فول آوت: نيو فيغاس

تعريب عربي لِـ Fallout: New Vegas (نسخة Steam): نصوص اللعبة بالعربية، مع ضبط عرض النص العربي واتجاهه.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Fallout-New-Vegas-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0**](https://github.com/yumorgan34-netizen/Fallout-New-Vegas-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Fallout-New-Vegas-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Fallout-New-Vegas-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

رحلة في صحراء نيو فيغاس: قوائم وحوار وأسماء ووصف، مع ضبط عرض النص العربي واتجاهه.

| | |
|---|---|
| **اللعبة** | Fallout: New Vegas |
| **المعرّف على Steam** | [22380](https://store.steampowered.com/app/22380) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.0 — 2026-12-25 |
| **حجم الحزمة** | 41.4 م.ب |
| **صيغة التوزيع** | حزمة ZIP — برنامج تثبيت + ملفات ترجمة |

## ما الذي يشمله

- القوائم والإعدادات وشاشات اللعب.
- الحوار والرسائل والتنبيهات.
- أسماء الشخصيات والأماكن والأسلحة والأدوات وأوصافها.

## قبل التثبيت

- نسخة أصلية من **Fallout: New Vegas** على Steam (رقم اللعبة 22380) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ.
3. انقر نقرًا مزدوجًا على `FalloutNewVegasArabic.exe`.
4. تأكّد من مجلد اللعبة (المجلد الذي فيه `FalloutNV.exe`). يكتشف البرنامج المجلد تلقائيًا من Steam عادةً؛ إن لم يظهر فاضغط **استعراض**.
5. اضغط **ثبّت التعريب**.
6. افتح اللعبة.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
FalloutNewVegasArabic.exe --install --game "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويأخذ نسخة احتياطية من كل ملف أصلي، ثم يثبّت التعريب. لا تُلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `FalloutNewVegasArabic.exe` نفسه واضغط **أزل التعريب**، أو نفّذ من موجه الأوامر داخل مجلد الحزمة:

```bat
FalloutNewVegasArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ خارج نطاق التعريب تمامًا.

## التحقق من الحزمة

```bat
certutil -hashfile Fallout_New_Vegas_Arabic_v1.0.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`.

## تحذير برامج الحماية

البرنامج لا يتصل بالإنترنت، ولا يحتاج صلاحيات مدير، ولا يكتب في سجل النظام. بعض برامج الحماية تنبّه على البرامج غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- لا توجد خانة لغة عربية منفصلة في اللعبة؛ تُستبدل النصوص الأصلية بالعربية.
- الصور والنصوص المطبوعة فيها تبقى كما هي.
- بعض النصوص الطويلة قد تُقص في الصناديق الضيقة.
- إن ظهرت مربعات مكان الحروف، أرسل صورة الشاشة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.0 — 2026-12-25

- الإصدار الأول: نصوص اللعبة بالعربية مع ضبط عرض النص العربي واتجاهه.

## الاعتمادات والحقوق

- **اللعبة:** Fallout: New Vegas — تطوير Obsidian Entertainment، نشر Bethesda Softworks.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Fallout: New Vegas (Steam): menus, settings, dialogue, messages, names and descriptions in Arabic, with correct Arabic text display and direction.

Install: close the game, unzip the pack, run `FalloutNewVegasArabic.exe`, check the game folder (found automatically) and press **ثبّت التعريب** (install). No Python needed. Remove with the same tool; verifying game files in Steam also works. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Fallout-New-Vegas-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.

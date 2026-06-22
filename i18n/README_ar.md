<!--
  LINK STATUS: PARTIAL. The Chrome Web Store listing is LIVE — every "Install"
  link points to it. The official website is NOT live yet, so every bare
  "Website" link still points to THIS GitHub repo as a non-broken placeholder.
  Swap in the real website URL the moment it goes live.

  How links are distinguishable:
    - Install links are the Chrome Web Store URL, ending with  ...?hl=<lang>  (live)
    - Website links are the bare repo URL  ...veo-automation-extension  (no ?hl, placeholder)

  One-shot swap of the website placeholder across all 45 README files (run from repo root):

    sed -i '' \
      -e 's|https://github.com/amzbase-com/veo-automation-extension|YOUR_WEBSITE_URL|g' \
      README.md i18n/README_*.md
-->

[![التثبيت من Chrome Web Store](https://img.shields.io/badge/⬇_التثبيت-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ar)
[![الموقع الإلكتروني](https://img.shields.io/badge/🌐_الموقع-زيارة-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — أتمتة Google Flow بالدُّفعات لمقاطع فيديو VEO 3 وصور Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** هي إضافة Chrome التي تُحوّل [Google Flow](https://labs.google/fx/tools/flow) إلى استوديو للتوليد بالدُّفعات. ضع مئات المطالبات في قائمة الانتظار، وولّد مقاطع فيديو **VEO 3** وصور **Nano Banana** بكميات كبيرة، ونزّل كل نتيجة تلقائيًا — لا داعي بعد الآن لمتابعة مطالبة واحدة في كل مرة.

**الكلمات المفتاحية التي يغطيها هذا الدليل:** أتمتة Google Flow · أتمتة VEO · توليد VEO 3 بالدُّفعات · مولّد صور Nano Banana بالدُّفعات · مولّد فيديو بالذكاء الاصطناعي بكميات كبيرة · تنزيل مقاطع فيديو VEO تلقائيًا · إضافة Chrome لـ Google Flow.

---

## 📑 جدول المحتويات

- [لماذا VEO Automation](#-لماذا-veo-automation)
- [الميزات الرئيسية](#-الميزات-الرئيسية)
- [التثبيت](#-التثبيت)
- [البدء السريع](#-البدء-السريع)
- [أوضاع التوليد](#️-أوضاع-التوليد)
- [مرجع الإعدادات](#️-مرجع-الإعدادات)
- [نصائح وأفضل الممارسات](#-نصائح-وأفضل-الممارسات)
- [استكشاف الأخطاء وإصلاحها](#-استكشاف-الأخطاء-وإصلاحها)
- [الأسئلة الشائعة](#-الأسئلة-الشائعة)
- [الخصوصية والأذونات](#-الخصوصية-والأذونات)
- [التسعير](#-التسعير)

---

## 🚀 لماذا VEO Automation

Google Flow أداة قوية، لكن الواجهة الرسمية تُجبرك على تشغيل **مطالبة واحدة في كل مرة** وتنزيل **ملف واحد في كل مرة**. إذا كنت تنتج محتوى على نطاق واسع — فيديو قصير، إبداعات تسويقية، لوحات قصصية، لقطات منتجات — فإن هذه الحلقة اليدوية هي عنق الزجاجة.

تزيل VEO Automation هذا العائق:

- **الصق قائمة، ثم انصرف.** أدخل عشرات أو مئات المطالبات، وتعالجها الإضافة بالتتابع، مع إعادة المحاولة، بينما تنشغل بشيء آخر.
- **مقاطع فيديو VEO 3 *وصور* Nano Banana في أداة واحدة.** معظم أدوات الأتمتة تتعامل مع الفيديو فقط. أما هذه فتعالج بالدُّفعات نماذج فيديو Google Flow ونموذج صور Nano Banana معًا من لوحة جانبية واحدة.
- **تُحفظ الملفات على القرص تلقائيًا.** يُعاد تسمية كل فيديو وصورة منتهية ويُحفظ في مجلد خاص بكل مشروع — دون ماراثون النقر بالزر الأيمن والحفظ.

إذا بحثت عن *أداة دُفعات لـ Google Flow*، أو *مولّد VEO 3 بكميات كبيرة*، أو طريقة لـ *تنزيل صور Nano Banana تلقائيًا*، فهذه الأداة مصممة لذلك تمامًا.

---

## ✨ الميزات الرئيسية

| الميزة | ما تفعله |
| --- | --- |
| 🚀 **قائمة انتظار بالدُّفعات** | أضف عددًا غير محدود من المطالبات إلى قائمة انتظار؛ تُشغَّل المهام واحدة تلو الأخرى تلقائيًا. |
| 📝 **نص إلى فيديو (VEO 3)** | الصق المطالبات أو حمّل ملف `.txt` يحتوي على مئات الأسطر لإنتاج مقاطع فيديو بكميات كبيرة. |
| 🖼️ **صورة إلى فيديو (VEO 3)** | حرّك الصور الثابتة باستخدام التحكم في الإطار الأول / الإطار الأخير. |
| 🎨 **نص إلى صورة (Nano Banana)** | ولّد صورًا من أوصاف نصية بالدُّفعات. |
| 🔄 **صورة إلى صورة (Nano Banana)** | حوّل أو حرّر الصور المرجعية على نطاق واسع. |
| 💾 **التنزيل التلقائي** | يحفظ مقاطع الفيديو والصور المنتهية على جهازك فورًا، منظّمة حسب مجلد المشروع. |
| 🔁 **إعادة المحاولة التلقائية** | تقطّع في الشبكة أو "فشل الإنشاء" من جانب Google؟ ينتظر ويعيد المحاولة تلقائيًا. |
| 🔗 **تسلسل المقاطع (Concat)** | اربط مقاطع مدتها 8 ثوانٍ في مقاطع فيديو أطول ومتواصلة. |
| ⚙️ **تخصيص عميق** | اختر النموذج، ونسبة العرض إلى الارتفاع (16:9 / 9:16 / 1:1)، وعدد المخرجات لكل مطالبة (1–4)، والتشغيل المتزامن، والتأخير لكل مطالبة. |
| 🌍 **7 لغات** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 التثبيت

### Chrome Web Store (موصى به)

1. افتح [**صفحة VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ar) على Chrome Web Store.
2. انقر على **إضافة إلى Chrome** ← **إضافة الإضافة**.
3. ثبّت الإضافة: انقر على أيقونة قطعة الأحجية في شريط أدوات Chrome، ثم على الدبوس بجانب **VEO Automation**، لتكون على بُعد نقرة واحدة في المرة القادمة.

> **التوافق:** Chrome 137+ (والمتصفحات المبنية على Chromium مثل Edge وBrave). تُفتح الإضافة كـ **لوحة جانبية** بجانب Google Flow.

---

## ⚡ البدء السريع

1. **افتح Google Flow.** اذهب إلى [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) وافتح (أو أنشئ) مشروعًا. تنشط الإضافة فقط على صفحات مشاريع Flow.
2. **افتح اللوحة الجانبية.** انقر على أيقونة VEO Automation. سجّل الدخول لفتح حصتك اليومية.
3. **اختر وضعًا.** اختر أحد أوضاع التوليد الخمسة (أدناه).
4. **أضف مطالباتك.** اكتبها، أو حمّل ملف `.txt`.
5. **انقر على تشغيل.** شاهد قائمة الانتظار تعالج كل مهمة، وتعيد المحاولة عند الأخطاء، وتنزّل النتائج تلقائيًا.

> ℹ️ **تنبيه بشأن شريط "تصحيح الأخطاء".** أثناء تشغيل الإضافة، يعرض Chrome في الأعلى شريطًا يقول *"… يجري تصحيح أخطائه"*. هذا ضروري: لا يقبل Google Flow سوى إدخالات المستخدم الحقيقية الموثوقة، لذا تقود الإضافة الصفحة عبر واجهة تصحيح الأخطاء الرسمية في Chrome. ليس هذا برنامجًا ضارًا — بل هو ثمن الأتمتة الموثوقة. لا تغلق الشريط أثناء تشغيل دُفعة.

---

## 🎛️ أوضاع التوليد

### 1. نص إلى فيديو — VEO 3

أنتج مقاطع فيديو مباشرة من النص بكميات كبيرة.

1. اختر **نص إلى فيديو**.
2. أدخل المطالبات في المربع (افصل بين كل مطالبة بـ **سطر فارغ**) **أو** انقر على **تحميل .txt** لاستيراد قائمة مطالبات.
3. اضبط المدة (مقطع واحد مدته 8 ثوانٍ، أو **Concat** لمقاطع فيديو أطول ومتسلسلة).
4. انقر على **تشغيل**.

**مثال على قائمة مطالبات:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. صورة إلى فيديو — VEO 3

امنح الإطارات الثابتة الحياة.

1. اختر **صورة إلى فيديو**.
2. انقر على **تحديد الصور** (التحديد المتعدد مدعوم) واسحبها لإعادة الترتيب حسب الاسم أو التاريخ أو ترتيب مخصص.
3. اكتب مطالبة لكل صورة (مفصولة بسطر فارغ).
4. اختر المدة، ثم انقر على **تشغيل**.

> **نصيحة:** استخدم إطارًا أول + إطارًا أخير للتحكم في كيفية بدء الحركة وانتهائها. اضبط 1–2 صورة لكل مطالبة في الإعدادات.

### 3. نص إلى صورة — Nano Banana

ولّد صورًا من الأوصاف بالدُّفعات.

1. اختر **نص إلى صورة**.
2. أدخل مطالبات صور مفصّلة (مفصولة بسطر فارغ).
3. اضبط نسبة العرض إلى الارتفاع وجودة الصورة في الإعدادات.
4. **تشغيل** — تُنزَّل كل صورة تلقائيًا بالدقة التي اخترتها (1K / 2K / 4K).

### 4. صورة إلى صورة — Nano Banana

حرّر أو أعد تصميم نمط الصور المرجعية على نطاق واسع.

1. اختر **صورة إلى صورة**.
2. حمّل الصور المصدر.
3. اكتب مطالبات التحويل (مثل *"الشخصية نفسها، زي سايبربانك، سطح مبنى ليلاً"*).
4. **تشغيل** لتوليد متغيرات بناءً على مراجعك.

> **مطابقة الشخصيات تلقائيًا حسب اسم الملف (اختياري):** سمِّ مراجعك `dog.png`، `cat.png`، `duck.png`. أي مطالبة تذكر *"كلب يلعب مع قطة"* تستدعي تلقائيًا `dog.png` و`cat.png`. مثالي للحفاظ على اتساق الشخصيات عبر سلسلة كاملة.

### 5. إدارة قائمة الانتظار

- اطّلع على كل مهمة معلّقة في **قائمة انتظار المطالبات**.
- **أزل** المهام التي لم تعد بحاجة إليها، أو **أوقف** دُفعة قيد التشغيل.
- تابع التقدّم في الوقت الفعلي لكل مطالبة.

---

## ⚙️ مرجع الإعدادات

افتح علامة التبويب **الإعدادات** لضبط السلوك.

**عام**
- **الوضع الافتراضي** — يُحدَّد تلقائيًا في كل مرة تفتح فيها اللوحة.
- **نسبة العرض إلى الارتفاع الافتراضية** — 16:9 أو 9:16 أو 1:1.
- **المخرجات لكل مطالبة** — 1–4 مقاطع فيديو/صور لكل مطالبة.
- **المطالبات المتزامنة** — شغّل 1–6 مطالبات في الوقت نفسه.
- **تأخير المطالبة** — انتظر 0–300 ثانية بين المطالبات لتخفيف حمل الخادم.

**النماذج**
- **نموذج الفيديو** — اختر نموذج VEO الخاص بك (مثل VEO 3 / VEO 3 Fast).
- **نموذج الصور** — Nano Banana لتحويل النص إلى صورة والصورة إلى صورة.

**التنزيل**
- **جودة الفيديو** — 720p أو 1080p أو إيقاف.
- **جودة الصورة** — 1K أو 2K أو 4K أو إيقاف.
- تُحفظ الملفات في مجلد التنزيلات الخاص بـ Chrome، مجلد فرعي واحد لكل مشروع.

**متقدم**
- **الحد الأقصى لإعادة المحاولات** — 1–20 محاولة عند الفشل.
- **إطار الفيديو الافتراضي** — 8 ثوانٍ أو Concat.
- **الحد الأقصى للصور لكل مطالبة** — يُضبط لكل وضع.
- **اللغة** — بدّل واجهة المستخدم بين 7 لغات.

---

## 💡 نصائح وأفضل الممارسات

**كتابة المطالبات**
- كن محددًا بشأن الموضوع والنمط وحركة الكاميرا والإضاءة.
- تميل المطالبات بالإنجليزية إلى أن تكون الأكثر موثوقية على Google Flow.
- افصل بين المطالبات بسطر فارغ واحد.

**الإنتاجية مقابل الاستقرار**
- خارج أوقات الذروة: ~3 مطالبات متزامنة تعمل جيدًا.
- في أوقات الذروة: اخفض إلى 2 وارفع التأخير إلى ~30 ثانية — أخطاء "فشل الإنشاء" أقل.
- المزيد من التزامن = أسرع لكن أقل استقرارًا؛ اضبطه حسب ذوقك.

**إدارة الأصول**
- سمِّ الصور المرجعية بوضوح لكي تعمل المطابقة التلقائية.
- التزم بصيغ PNG / JPG / GIF، ويفضّل أن يكون كل ملف أقل من 10 ميغابايت.

**الموثوقية**
- اترك **إعادة المحاولة التلقائية** مفعّلة للدُّفعات الليلية غير المراقبة.
- تأخير أعلى = حمل خادم أخف = أخطاء أقل.

---

## 🔧 استكشاف الأخطاء وإصلاحها

| العَرَض | السبب والحل |
| --- | --- |
| **الإضافة لا تفعل شيئًا** | يجب أن تكون على صفحة **مشروع** في Google Flow. تأكد من تفعيل الإضافة، وحدّث الصفحة، وأعد فتح اللوحة. |
| **"تعذّر إنشاء الفيديو"** | Google Flow محمّل بشكل زائد مؤقتًا. لا تقلق — تنتظر الإضافة وتعيد المحاولة كل ~30 ثانية حتى يتحرر مكان. |
| **مقاطع الفيديو/الصور لا تُنزَّل** | في Chrome: **الإعدادات ← التنزيلات ← أوقف** *"السؤال عن مكان حفظ كل ملف قبل تنزيله".* ثم أعد التحقق من جودة التنزيل في الإعدادات. |
| **"خطأ في السياسة"** | تجاوزت مطالبتك أو صورتك سياسة محتوى Google. تتخطى الأداة هذه المهمة وتنتقل إلى التالية تلقائيًا. |
| **التوليد يفشل باستمرار** | تحقق من اتصالك، وتأكد من صحة المطالبات، وارفع الحد الأقصى لإعادة المحاولات، وراجع وحدة تحكم المتصفح بحثًا عن أدلة. |
| **الصفحة صغّرت العرض من تلقاء نفسها** | متعمّد — تضبط الأداة التكبير لكي تتمكن من تحديد الأزرار بدقة. لا تغيّر التكبير يدويًا أثناء تشغيل دُفعة. |
| **شريط "يجري تصحيح أخطائه" لا يختفي** | متوقع أثناء التشغيل (انظر البدء السريع). يختفي عند انتهاء الدُّفعة أو عند إيقافك لها. |

---

## ❓ الأسئلة الشائعة

**هل VEO Automation مرتبطة بـ Google؟**
لا. إنها أداة مستقلة من طرف ثالث تؤتمت تطبيق الويب العام Google Flow. وهي غير مرتبطة بـ Google ولا معتمدة منها ولا متصلة بها.

**ما هو Nano Banana؟**
Nano Banana هو نموذج الصور المتاح عبر Google Flow. تتيح لك VEO Automation توليد صور Nano Banana بالدُّفعات وتنزيلها تلقائيًا — إلى جانب مقاطع فيديو VEO 3، من قائمة الانتظار نفسها.

**هل يمكنني حقًا توليد مئات مقاطع الفيديو دفعة واحدة؟**
نعم. حمّل ملف `.txt` يحتوي على مطالبات (أو الصق قائمة طويلة)، وتعالجها قائمة الانتظار واحدة تلو الأخرى مع إعادة محاولة تلقائية. تعتمد الإنتاجية العملية على حمل Google Flow وإعدادات التزامن والتأخير لديك.

**هل يعمل مع الفيديو العمودي القصير؟**
نعم — اضبط نسبة العرض إلى الارتفاع على **9:16** لـ TikTok / Reels / Shorts، و**16:9** لـ YouTube، أو **1:1** للمربّع.

**أين تذهب ملفاتي؟**
إلى مجلد التنزيلات الخاص بـ Chrome، منظّمة في مجلد فرعي واحد لكل مشروع، ويُعاد تسميتها تلقائيًا لتسهيل فرزها.

**هل أحتاج إلى مفتاح API؟**
لا. تقود جلسة Google Flow الخاصة بك والمسجَّل دخولها في المتصفح — دون الحاجة إلى مفتاح API منفصل أو حساب مطوّر.

**هل تُرسَل بياناتي إلى أي مكان؟**
تُعالَج مطالباتك وصورك ومقاطع الفيديو في متصفحك على Google Flow. تخزّن الإضافة الإعدادات محليًا. انظر [الخصوصية والأذونات](#-الخصوصية-والأذونات).

**ما المتصفحات المدعومة؟**
Chrome 137+ والمتصفحات المبنية على Chromium (Edge، Brave). اللوحة الجانبية مطلوبة.

---

## 🔒 الخصوصية والأذونات

- **تعمل في متصفحك.** تحدث الأتمتة في جلسة Google Flow الخاصة بك.
- **بيانات في حدودها الدنيا.** تُخزَّن الإعدادات في التخزين المحلي لـ Chrome. لا تبيع الإضافة محتواك الإبداعي ولا تجمعه.
- **أذونات محدودة النطاق.** يقتصر الوصول إلى المضيف على `labs.google/*` (لأتمتة Flow) والخادم الخلفي الخاص بالإضافة (لتسجيل الدخول والحصة).
- **يُستخدم إذن مصحّح الأخطاء** فقط لإرسال أحداث إدخال موثوقة إلى Google Flow، وهو ما تتطلبه الصفحة — انظر [البدء السريع](#-البدء-السريع).

التفاصيل الكاملة: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 التسعير

VEO Automation هي خدمة **مجانية مع ميزات مدفوعة (freemium)**:

- **مجاني** — حصة توليد يومية تتجدد كل يوم. مثالية للتجربة والاستخدام الخفيف.
- **Pro** — حصة أعلى أو غير محدودة للمستخدمين المتمكنين الذين يشغّلون دُفعات كبيرة.

سجّل الدخول داخل اللوحة الجانبية لرؤية حصتك الحالية. أدِر خطتك على [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 الروابط

- **التثبيت:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ar)
- **الموقع الإلكتروني:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_إخلاء مسؤولية: VEO Automation مشروع مستقل و**ليس** مرتبطًا بـ Google أو فريق Google Flow ولا معتمدًا منهما ولا متصلًا بهما. "VEO" و"Nano Banana" و"Google Flow" و"Google" علامات تجارية لشركة Google LLC. يخضع استخدام هذه الأداة لشروط خدمة Google._

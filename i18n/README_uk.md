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

[![Встановити з Chrome Web Store](https://img.shields.io/badge/⬇_Встановити-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=uk)
[![Вебсайт](https://img.shields.io/badge/🌐_Вебсайт-Відвідати-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Пакетна автоматизація Google Flow для відео VEO 3 та зображень Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** — це розширення для Chrome, яке перетворює [Google Flow](https://labs.google/fx/tools/flow) на студію пакетної генерації. Поставте в чергу сотні промптів, створюйте відео **VEO 3** та зображення **Nano Banana** масово й автоматично завантажуйте кожен результат — більше жодного догляду за кожним промптом окремо.

**Ключові слова, які охоплює цей посібник:** автоматизація Google Flow · автоматизація VEO · пакетна генерація VEO 3 · пакетний генератор зображень Nano Banana · масовий генератор AI-відео · автоматичне завантаження відео VEO · розширення Chrome для Google Flow.

---

## 📑 Зміст

- [Навіщо потрібен VEO Automation](#-навіщо-потрібен-veo-automation)
- [Ключові можливості](#-ключові-можливості)
- [Встановлення](#-встановлення)
- [Швидкий старт](#-швидкий-старт)
- [Режими генерації](#️-режими-генерації)
- [Довідник з налаштувань](#️-довідник-з-налаштувань)
- [Поради та найкращі практики](#-поради-та-найкращі-практики)
- [Усунення несправностей](#-усунення-несправностей)
- [Поширені запитання](#-поширені-запитання)
- [Конфіденційність та дозволи](#-конфіденційність-та-дозволи)
- [Тарифи](#-тарифи)

---

## 🚀 Навіщо потрібен VEO Automation

Google Flow потужний, але офіційний інтерфейс змушує запускати **один промпт за раз** і завантажувати **один файл за раз**. Якщо ви виробляєте контент у великих масштабах — короткі відео, маркетингові креативи, розкадрування, знімки продуктів — цей ручний цикл стає вузьким місцем.

VEO Automation усуває його:

- **Вставте список і йдіть у своїх справах.** Закиньте десятки чи сотні промптів, і розширення оброблятиме їх послідовно, з повторними спробами, поки ви займаєтеся чимось іншим.
- **Відео VEO 3 *та* зображення Nano Banana в одному інструменті.** Більшість автоматизацій працюють лише з відео. Ця ж обробляє пакетно як відеомоделі Google Flow, так і модель зображень Nano Banana — з однієї бічної панелі.
- **Файли автоматично потрапляють на диск.** Кожне готове відео й зображення перейменовується та зберігається в окрему папку проєкту — жодних марафонів зі збереженням через праву кнопку миші.

Якщо ви шукали *пакетний інструмент для Google Flow*, *масовий генератор VEO 3* або спосіб *автоматично завантажувати зображення Nano Banana*, це створено саме для цього.

---

## ✨ Ключові можливості

| Можливість | Що вона робить |
| --- | --- |
| 🚀 **Пакетна черга** | Додавайте необмежену кількість промптів до списку очікування; завдання виконуються одне за одним, автоматично. |
| 📝 **Текст-у-Відео (VEO 3)** | Вставляйте промпти або завантажте файл `.txt` із сотнями рядків, щоб масово створювати відео. |
| 🖼️ **Зображення-у-Відео (VEO 3)** | Оживляйте нерухомі зображення за допомогою керування початковим / кінцевим кадром. |
| 🎨 **Текст-у-Зображення (Nano Banana)** | Створюйте зображення з текстових описів масово. |
| 🔄 **Зображення-у-Зображення (Nano Banana)** | Трансформуйте чи редагуйте референсні зображення в масштабі. |
| 💾 **Автозавантаження** | Миттєво зберігає готові відео й зображення на вашому пристрої, упорядковані за папками проєктів. |
| 🔁 **Автоповтор** | Збій мережі чи "creation failed" на боці Google? Розширення чекає й повторює спробу автоматично. |
| 🔗 **Зчеплення кліпів (concat)** | Зшивайте 8-секундні сегменти в довші безперервні відео. |
| ⚙️ **Глибоке налаштування** | Обирайте модель, співвідношення сторін (16:9 / 9:16 / 1:1), кількість результатів на промпт (1–4), паралельність і затримку між промптами. |
| 🌍 **7 мов** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Встановлення

### Chrome Web Store (рекомендовано)

1. Відкрийте [**сторінку VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=uk) у Chrome Web Store.
2. Натисніть **Додати в Chrome** → **Додати розширення**.
3. Закріпіть розширення: клацніть значок пазла на панелі інструментів Chrome, потім шпильку поруч із **VEO Automation**, щоб наступного разу воно було за один клік.

> **Сумісність:** Chrome 137+ (а також браузери на базі Chromium, як-от Edge та Brave). Розширення відкривається як **бічна панель** поруч із Google Flow.

---

## ⚡ Швидкий старт

1. **Відкрийте Google Flow.** Перейдіть на [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) і відкрийте (або створіть) проєкт. Розширення активується лише на сторінках проєктів Flow.
2. **Відкрийте бічну панель.** Натисніть значок VEO Automation. Увійдіть, щоб розблокувати свою денну квоту.
3. **Оберіть режим.** Виберіть один із п'яти режимів генерації (нижче).
4. **Додайте свої промпти.** Введіть їх або завантажте файл `.txt`.
5. **Натисніть Run.** Спостерігайте, як черга обробляє кожне завдання, повторює спроби в разі помилок і автоматично завантажує результати.

> ℹ️ **Зверніть увагу на банер "debugging".** Поки розширення працює, Chrome показує вгорі смугу *"… is being debugged"*. Це необхідно: Google Flow приймає лише справжній, довірений ввід користувача, тому розширення керує сторінкою через офіційний інтерфейс налагодження Chrome. Це не зловмисне ПЗ — це ціна надійної автоматизації. Не закривайте банер, поки виконується пакет.

---

## 🎛️ Режими генерації

### 1. Текст-у-Відео — VEO 3

Масово створюйте відео прямо з тексту.

1. Виберіть **Text-to-Video**.
2. Введіть промпти у полі (розділяючи кожен промпт **порожнім рядком**) **або** натисніть **Upload .txt**, щоб імпортувати список промптів.
3. Установіть тривалість (один кліп 8 с або **Concat** для довших зчеплених відео).
4. Натисніть **Run**.

**Приклад списку промптів:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Зображення-у-Відео — VEO 3

Оживіть нерухомі кадри.

1. Виберіть **Image-to-Video**.
2. Натисніть **Select images** (підтримується множинний вибір) і перетягуйте, щоб упорядкувати за назвою, датою або власним порядком.
3. Напишіть промпт для кожного зображення (розділяючи порожнім рядком).
4. Оберіть тривалість, потім **Run**.

> **Порада:** Використовуйте початковий кадр + кінцевий кадр, щоб контролювати, як починається й завершується рух. Налаштуйте 1–2 зображення на промпт у Settings.

### 3. Текст-у-Зображення — Nano Banana

Створюйте зображення з описів, масово.

1. Виберіть **Text-to-Image**.
2. Введіть детальні промпти для зображень (розділяючи порожнім рядком).
3. Установіть співвідношення сторін та якість зображення в Settings.
4. **Run** — кожне зображення автоматично завантажується у вибраній вами роздільності (1K / 2K / 4K).

### 4. Зображення-у-Зображення — Nano Banana

Редагуйте або змінюйте стиль референсних зображень у масштабі.

1. Виберіть **Image-to-Image**.
2. Завантажте вихідні зображення.
3. Напишіть промпти трансформації (наприклад, *"same character, cyberpunk outfit, rooftop at night"*).
4. **Run**, щоб згенерувати варіації на основі ваших референсів.

> **Автоматичне зіставлення персонажів за іменем файлу (необов'язково):** назвіть свої референси `dog.png`, `cat.png`, `duck.png`. Промпт, у якому згадується *"dog playing with cat"*, автоматично підтягне `dog.png` та `cat.png`. Ідеально для збереження сталості персонажів у межах серії.

### 5. Керування чергою

- Переглядайте кожне завдання в очікуванні у **Prompt Queue**.
- **Видаляйте** завдання, які більше не потрібні, або **Зупиняйте** пакет, що виконується.
- Відстежуйте прогрес у реальному часі для кожного промпту.

---

## ⚙️ Довідник з налаштувань

Відкрийте вкладку **Settings**, щоб налаштувати поведінку.

**Загальні**
- **Default mode** — автоматично вибирається щоразу, коли ви відкриваєте панель.
- **Default aspect ratio** — 16:9, 9:16 або 1:1.
- **Outputs per prompt** — 1–4 відео/зображення на промпт.
- **Concurrent prompts** — виконуйте 1–6 промптів одночасно.
- **Prompt delay** — чекайте 0–300 с між промптами, щоб зменшити навантаження на сервер.

**Моделі**
- **Video model** — оберіть свою модель VEO (наприклад, VEO 3 / VEO 3 Fast).
- **Image model** — Nano Banana для текст-у-зображення та зображення-у-зображення.

**Завантаження**
- **Video quality** — 720p, 1080p або вимкнено.
- **Image quality** — 1K, 2K, 4K або вимкнено.
- Файли зберігаються в папку Downloads у Chrome, по одній підпапці на проєкт.

**Розширені**
- **Max retries** — 1–20 спроб у разі збою.
- **Default video frame** — 8 с або Concat.
- **Max images per prompt** — встановлюється для кожного режиму.
- **Language** — перемикайте інтерфейс між 7 мовами.

---

## 💡 Поради та найкращі практики

**Написання промптів**
- Будьте конкретними щодо об'єкта, стилю, руху камери та освітлення.
- Промпти англійською зазвичай найнадійніші в Google Flow.
- Розділяйте промпти одним порожнім рядком.

**Пропускна здатність vs. стабільність**
- У непікові години: ~3 паралельних промпти працюють добре.
- У години пік: знизьте до 2 і підніміть затримку до ~30 с — менше помилок "creation failed".
- Більша паралельність = швидше, але менш стабільно; налаштовуйте на свій смак.

**Керування ресурсами**
- Називайте референсні зображення чітко, щоб автоматичне зіставлення працювало.
- Дотримуйтеся PNG / JPG / GIF, бажано менше 10 МБ кожне.

**Надійність**
- Залишайте **Auto-retry** увімкненим для нічних пакетів без нагляду.
- Більша затримка = менше навантаження на сервер = менше збоїв.

---

## 🔧 Усунення несправностей

| Симптом | Причина та виправлення |
| --- | --- |
| **Розширення нічого не робить** | Ви маєте бути на сторінці **проєкту** Google Flow. Переконайтеся, що розширення увімкнено, оновіть сторінку та знову відкрийте панель. |
| **"Cannot create video"** | Google Flow тимчасово перевантажений. Не хвилюйтеся — розширення чекає й повторює спробу кожні ~30 с, поки не звільниться слот. |
| **Відео/зображення не завантажуються** | У Chrome: **Settings → Downloads → вимкніть** *"Ask where to save each file before downloading."* Потім перевірте якість завантаження в Settings. |
| **"Policy error"** | Ваш промпт чи зображення порушили політику вмісту Google. Інструмент пропускає це завдання й автоматично переходить до наступного. |
| **Генерація постійно зривається** | Перевірте з'єднання, переконайтеся, що промпти коректні, підніміть Max retries та перегляньте консоль браузера в пошуках підказок. |
| **Сторінка сама зменшила масштаб** | Це навмисно — інструмент регулює масштаб, щоб точно знаходити кнопки. Не змінюйте масштаб вручну, поки виконується пакет. |
| **Банер "Being debugged" не зникає** | Очікувано під час роботи (див. Швидкий старт). Він зникає, коли пакет завершується або ви його зупиняєте. |

---

## ❓ Поширені запитання

**Чи пов'язаний VEO Automation із Google?**
Ні. Це незалежний сторонній інструмент, який автоматизує публічний вебзастосунок Google Flow. Він не пов'язаний із Google, не схвалений ним і не має до нього стосунку.

**Що таке Nano Banana?**
Nano Banana — це модель зображень, доступна через Google Flow. VEO Automation дозволяє пакетно генерувати й автоматично завантажувати зображення Nano Banana разом із вашими відео VEO 3 — з однієї черги.

**Чи можу я справді згенерувати сотні відео одразу?**
Так. Завантажте файл `.txt` із промптами (або вставте довгий список), і черга оброблятиме їх одне за одним з автоматичними повторними спробами. Практична пропускна здатність залежить від навантаження Google Flow та ваших налаштувань паралельності/затримки.

**Чи працює це для коротких вертикальних відео?**
Так — установіть співвідношення сторін **9:16** для TikTok / Reels / Shorts, **16:9** для YouTube або **1:1** для квадратного.

**Куди потрапляють мої файли?**
До папки Downloads у Chrome, упорядковані в одну підпапку на проєкт, автоматично перейменовані для зручного сортування.

**Чи потрібен мені ключ API?**
Ні. Розширення керує вашою власною сесією Google Flow, у яку ви ввійшли в браузері — окремий ключ API чи обліковий запис розробника не потрібні.

**Чи кудись надсилаються мої дані?**
Ваші промпти, зображення та відео обробляються у вашому браузері в Google Flow. Розширення зберігає налаштування локально. Див. [Конфіденційність та дозволи](#-конфіденційність-та-дозволи).

**Які браузери підтримуються?**
Chrome 137+ та браузери на базі Chromium (Edge, Brave). Потрібна бічна панель.

---

## 🔒 Конфіденційність та дозволи

- **Працює у вашому браузері.** Автоматизація відбувається у вашій власній сесії Google Flow.
- **Мінімум даних.** Налаштування зберігаються в локальному сховищі Chrome. Розширення не продає й не збирає ваш творчий вміст.
- **Обмежені дозволи.** Доступ до хостів обмежений `labs.google/*` (для автоматизації Flow) та власним бекендом розширення (для входу та квоти).
- **Дозвіл налагоджувача** використовується виключно для надсилання довірених подій вводу в Google Flow, чого вимагає сторінка — див. [Швидкий старт](#-швидкий-старт).

Повні відомості: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Тарифи

VEO Automation працює за моделлю **freemium**:

- **Free** — денна квота генерації, яка скидається щодня. Чудово для ознайомлення та легкого використання.
- **Pro** — вища або необмежена квота для досвідчених користувачів, які запускають великі пакети.

Увійдіть у бічній панелі, щоб побачити свою поточну квоту. Керуйте своїм планом на [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Посилання

- **Встановлення:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=uk)
- **Вебсайт:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Застереження: VEO Automation — це незалежний проєкт, який **не** пов'язаний із Google чи командою Google Flow, не схвалений ними та не має до них стосунку. "VEO", "Nano Banana", "Google Flow" та "Google" є торговельними марками Google LLC. Використання цього інструмента регулюється умовами надання послуг Google._

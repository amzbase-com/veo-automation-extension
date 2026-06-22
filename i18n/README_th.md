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

[![ติดตั้งจาก Chrome Web Store](https://img.shields.io/badge/⬇_ติดตั้ง-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=th)
[![เว็บไซต์](https://img.shields.io/badge/🌐_เว็บไซต์-เยี่ยมชม-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — ทำงานอัตโนมัติแบบกลุ่มบน Google Flow สำหรับวิดีโอ VEO 3 และรูปภาพ Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** คือส่วนขยาย Chrome ที่เปลี่ยน [Google Flow](https://labs.google/fx/tools/flow) ให้เป็นสตูดิโอสร้างงานแบบกลุ่ม จัดคิวพรอมต์ได้นับร้อย สร้างวิดีโอ **VEO 3** และรูปภาพ **Nano Banana** แบบกลุ่ม และดาวน์โหลดทุกผลลัพธ์โดยอัตโนมัติ — ไม่ต้องมานั่งเฝ้าทีละพรอมต์อีกต่อไป

**คำสำคัญที่คู่มือนี้ครอบคลุม:** การทำงานอัตโนมัติบน Google Flow · VEO automation · การสร้าง VEO 3 แบบกลุ่ม · เครื่องมือสร้างรูปภาพ Nano Banana แบบกลุ่ม · เครื่องมือสร้างวิดีโอ AI แบบกลุ่ม · ดาวน์โหลดวิดีโอ VEO อัตโนมัติ · ส่วนขยาย Chrome สำหรับ Google Flow

---

## 📑 สารบัญ

- [ทำไมต้อง VEO Automation](#-ทำไมต้อง-veo-automation)
- [ฟีเจอร์หลัก](#-ฟีเจอร์หลัก)
- [การติดตั้ง](#-การติดตั้ง)
- [เริ่มต้นใช้งานอย่างรวดเร็ว](#-เริ่มต้นใช้งานอย่างรวดเร็ว)
- [โหมดการสร้างงาน](#-โหมดการสร้างงาน)
- [ข้อมูลอ้างอิงการตั้งค่า](#-ข้อมูลอ้างอิงการตั้งค่า)
- [เคล็ดลับและแนวปฏิบัติที่ดีที่สุด](#-เคล็ดลับและแนวปฏิบัติที่ดีที่สุด)
- [การแก้ปัญหา](#-การแก้ปัญหา)
- [คำถามที่พบบ่อย](#-คำถามที่พบบ่อย)
- [ความเป็นส่วนตัวและสิทธิ์การเข้าถึง](#-ความเป็นส่วนตัวและสิทธิ์การเข้าถึง)
- [ราคา](#-ราคา)

---

## 🚀 ทำไมต้อง VEO Automation

Google Flow นั้นทรงพลัง แต่ UI อย่างเป็นทางการบังคับให้คุณรัน **ทีละพรอมต์** และดาวน์โหลด **ทีละไฟล์** หากคุณผลิตเนื้อหาในปริมาณมาก — วิดีโอสั้น งานครีเอทีฟด้านการตลาด สตอรีบอร์ด ภาพถ่ายสินค้า — การทำซ้ำด้วยมือนั้นคือคอขวด

VEO Automation กำจัดมันออกไป:

- **วางรายการแล้วเดินจากไปได้เลย** ใส่พรอมต์เป็นสิบหรือเป็นร้อยรายการ แล้วส่วนขยายจะประมวลผลทีละรายการตามลำดับ พร้อมการลองใหม่ ในขณะที่คุณไปทำอย่างอื่น
- **ทั้งวิดีโอ VEO 3 *และ* รูปภาพ Nano Banana ในเครื่องมือเดียว** ระบบอัตโนมัติส่วนใหญ่แตะแค่วิดีโอ แต่ตัวนี้จัดการแบบกลุ่มได้ทั้งโมเดลวิดีโอของ Google Flow และโมเดลรูปภาพ Nano Banana จากแผงด้านข้างเดียว
- **ไฟล์ถูกบันทึกลงดิสก์โดยอัตโนมัติ** ทุกวิดีโอและรูปภาพที่เสร็จแล้วจะถูกเปลี่ยนชื่อและบันทึกลงในโฟลเดอร์แยกตามโปรเจกต์ — ไม่ต้องคลิกขวาบันทึกซ้ำ ๆ จนเหนื่อย

หากคุณเคยค้นหา *เครื่องมือทำงานแบบกลุ่มของ Google Flow*, *เครื่องมือสร้าง VEO 3 แบบกลุ่ม* หรือวิธี *ดาวน์โหลดรูปภาพ Nano Banana อัตโนมัติ* นี่คือสิ่งที่สร้างมาเพื่อสิ่งนั้นโดยเฉพาะ

---

## ✨ ฟีเจอร์หลัก

| ฟีเจอร์ | สิ่งที่มันทำ |
| --- | --- |
| 🚀 **คิวแบบกลุ่ม** | เพิ่มพรอมต์ลงในรายการรอได้ไม่จำกัด งานจะรันต่อเนื่องทีละงานโดยอัตโนมัติ |
| 📝 **ข้อความเป็นวิดีโอ (VEO 3)** | วางพรอมต์หรืออัปโหลดไฟล์ `.txt` ที่มีหลายร้อยบรรทัดเพื่อผลิตวิดีโอจำนวนมาก |
| 🖼️ **รูปภาพเป็นวิดีโอ (VEO 3)** | ทำให้ภาพนิ่งเคลื่อนไหวด้วยการควบคุมเฟรมเริ่มต้น / เฟรมสุดท้าย |
| 🎨 **ข้อความเป็นรูปภาพ (Nano Banana)** | สร้างรูปภาพจากคำอธิบายข้อความแบบกลุ่ม |
| 🔄 **รูปภาพเป็นรูปภาพ (Nano Banana)** | แปลงหรือแก้ไขรูปภาพอ้างอิงในปริมาณมาก |
| 💾 **ดาวน์โหลดอัตโนมัติ** | บันทึกวิดีโอและรูปภาพที่เสร็จแล้วลงเครื่องของคุณทันที จัดระเบียบตามโฟลเดอร์โปรเจกต์ |
| 🔁 **ลองใหม่อัตโนมัติ** | เน็ตสะดุดหรือ "creation failed" ที่ฝั่ง Google ใช่ไหม? มันจะรอและลองใหม่โดยอัตโนมัติ |
| 🔗 **การต่อคลิป (concat)** | เย็บส่วนต่าง ๆ ความยาว 8 วินาทีเข้าด้วยกันเป็นวิดีโอที่ยาวต่อเนื่อง |
| ⚙️ **ปรับแต่งเชิงลึก** | เลือกโมเดล อัตราส่วนภาพ (16:9 / 9:16 / 1:1) จำนวนผลลัพธ์ต่อพรอมต์ (1–4) ความขนาน และดีเลย์ต่อพรอมต์ |
| 🌍 **7 ภาษา** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский |

---

## 📥 การติดตั้ง

### Chrome Web Store (แนะนำ)

1. เปิด [**รายการ VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=th) บน Chrome Web Store
2. คลิก **Add to Chrome** → **Add extension**
3. ปักหมุดส่วนขยาย: คลิกไอคอนรูปจิ๊กซอว์ในแถบเครื่องมือของ Chrome แล้วคลิกหมุดข้าง **VEO Automation** เพื่อให้ครั้งหน้าเข้าถึงได้ในคลิกเดียว

> **ความเข้ากันได้:** Chrome 137+ (และเบราว์เซอร์ที่อิงกับ Chromium เช่น Edge และ Brave) ส่วนขยายจะเปิดเป็น **แผงด้านข้าง** อยู่ข้าง Google Flow

---

## ⚡ เริ่มต้นใช้งานอย่างรวดเร็ว

1. **เปิด Google Flow** ไปที่ [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) แล้วเปิด (หรือสร้าง) โปรเจกต์ ส่วนขยายจะทำงานเฉพาะบนหน้าโปรเจกต์ของ Flow เท่านั้น
2. **เปิดแผงด้านข้าง** คลิกไอคอน VEO Automation ลงชื่อเข้าใช้เพื่อปลดล็อกโควตารายวันของคุณ
3. **เลือกโหมด** เลือกหนึ่งในห้าโหมดการสร้างงาน (ด้านล่าง)
4. **เพิ่มพรอมต์ของคุณ** พิมพ์ลงไป หรืออัปโหลดไฟล์ `.txt`
5. **คลิก Run** ดูคิวประมวลผลแต่ละงาน ลองใหม่เมื่อเกิดข้อผิดพลาด และดาวน์โหลดผลลัพธ์โดยอัตโนมัติ

> ℹ️ **ข้อควรทราบเกี่ยวกับแถบ "debugging"** ขณะที่ส่วนขยายทำงาน Chrome จะแสดงแถบ *"… is being debugged"* ที่ด้านบน ซึ่งจำเป็น: Google Flow รับเฉพาะอินพุตของผู้ใช้ที่แท้จริงและน่าเชื่อถือเท่านั้น ดังนั้นส่วนขยายจึงควบคุมหน้าเว็บผ่านอินเทอร์เฟซ debugging อย่างเป็นทางการของ Chrome มันไม่ใช่มัลแวร์ — แต่เป็นต้นทุนของการทำงานอัตโนมัติที่เชื่อถือได้ อย่าปิดแถบนี้ขณะที่งานกลุ่มกำลังรันอยู่

---

## 🎛️ โหมดการสร้างงาน

### 1. ข้อความเป็นวิดีโอ — VEO 3

ผลิตวิดีโอจำนวนมากจากข้อความได้โดยตรง

1. เลือก **Text-to-Video**
2. ป้อนพรอมต์ในกล่อง (คั่นแต่ละพรอมต์ด้วย **บรรทัดว่าง**) **หรือ** คลิก **Upload .txt** เพื่อนำเข้ารายการพรอมต์
3. ตั้งความยาว (คลิปเดียว 8 วินาที หรือ **Concat** สำหรับวิดีโอที่ต่อกันยาวขึ้น)
4. คลิก **Run**

**ตัวอย่างรายการพรอมต์:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. รูปภาพเป็นวิดีโอ — VEO 3

ทำให้ภาพนิ่งมีชีวิต

1. เลือก **Image-to-Video**
2. คลิก **Select images** (รองรับการเลือกหลายภาพ) แล้วลากเพื่อจัดเรียงใหม่ตามชื่อ วันที่ หรือลำดับที่กำหนดเอง
3. เขียนพรอมต์หนึ่งอันต่อหนึ่งรูปภาพ (คั่นด้วยบรรทัดว่าง)
4. เลือกความยาว แล้ว **Run**

> **เคล็ดลับ:** ใช้เฟรมเริ่มต้น + เฟรมสุดท้ายเพื่อควบคุมว่าการเคลื่อนไหวจะเริ่มและจบอย่างไร ตั้งค่า 1–2 รูปภาพต่อพรอมต์ในการตั้งค่า

### 3. ข้อความเป็นรูปภาพ — Nano Banana

สร้างรูปภาพจากคำอธิบายแบบกลุ่ม

1. เลือก **Text-to-Image**
2. ป้อนพรอมต์รูปภาพแบบละเอียด (คั่นด้วยบรรทัดว่าง)
3. ตั้งอัตราส่วนภาพและคุณภาพรูปภาพในการตั้งค่า
4. **Run** — ทุกรูปภาพจะดาวน์โหลดอัตโนมัติที่ความละเอียดที่คุณเลือก (1K / 2K / 4K)

### 4. รูปภาพเป็นรูปภาพ — Nano Banana

แก้ไขหรือปรับสไตล์รูปภาพอ้างอิงในปริมาณมาก

1. เลือก **Image-to-Image**
2. อัปโหลดรูปภาพต้นฉบับ
3. เขียนพรอมต์การแปลง (เช่น *"same character, cyberpunk outfit, rooftop at night"*)
4. **Run** เพื่อสร้างรูปแบบต่าง ๆ จากภาพอ้างอิงของคุณ

> **จับคู่ตัวละครอัตโนมัติตามชื่อไฟล์ (ทางเลือก):** ตั้งชื่อภาพอ้างอิงของคุณว่า `dog.png`, `cat.png`, `duck.png` พรอมต์ที่กล่าวถึง *"dog playing with cat"* จะดึง `dog.png` และ `cat.png` เข้ามาโดยอัตโนมัติ เหมาะอย่างยิ่งสำหรับการคงตัวละครให้สม่ำเสมอตลอดทั้งซีรีส์

### 5. การจัดการคิว

- ดูทุกงานที่รออยู่ใน **Prompt Queue**
- **Remove** งานที่คุณไม่ต้องการแล้ว หรือ **Stop** งานกลุ่มที่กำลังรันอยู่
- ติดตามความคืบหน้าแบบเรียลไทม์ของแต่ละพรอมต์

---

## ⚙️ ข้อมูลอ้างอิงการตั้งค่า

เปิดแท็บ **Settings** เพื่อปรับพฤติกรรม

**ทั่วไป**
- **โหมดเริ่มต้น** — เลือกอัตโนมัติทุกครั้งที่คุณเปิดแผง
- **อัตราส่วนภาพเริ่มต้น** — 16:9, 9:16 หรือ 1:1
- **ผลลัพธ์ต่อพรอมต์** — วิดีโอ/รูปภาพ 1–4 รายการต่อพรอมต์
- **พรอมต์ที่รันพร้อมกัน** — รัน 1–6 พรอมต์ในเวลาเดียวกัน
- **ดีเลย์พรอมต์** — รอ 0–300 วินาทีระหว่างพรอมต์เพื่อลดภาระเซิร์ฟเวอร์

**โมเดล**
- **โมเดลวิดีโอ** — เลือกโมเดล VEO ของคุณ (เช่น VEO 3 / VEO 3 Fast)
- **โมเดลรูปภาพ** — Nano Banana สำหรับข้อความเป็นรูปภาพและรูปภาพเป็นรูปภาพ

**ดาวน์โหลด**
- **คุณภาพวิดีโอ** — 720p, 1080p หรือปิด
- **คุณภาพรูปภาพ** — 1K, 2K, 4K หรือปิด
- ไฟล์จะถูกบันทึกลงในโฟลเดอร์ Downloads ของ Chrome หนึ่งโฟลเดอร์ย่อยต่อหนึ่งโปรเจกต์

**ขั้นสูง**
- **จำนวนการลองใหม่สูงสุด** — ลองได้ 1–20 ครั้งเมื่อล้มเหลว
- **เฟรมวิดีโอเริ่มต้น** — 8 วินาที หรือ Concat
- **จำนวนรูปภาพสูงสุดต่อพรอมต์** — ตั้งค่าแยกตามโหมด
- **ภาษา** — สลับ UI ระหว่าง 7 ภาษา

---

## 💡 เคล็ดลับและแนวปฏิบัติที่ดีที่สุด

**การเขียนพรอมต์**
- ระบุให้เจาะจงเกี่ยวกับวัตถุ สไตล์ การเคลื่อนกล้อง และแสง
- พรอมต์ภาษาอังกฤษมักให้ผลที่เชื่อถือได้มากที่สุดบน Google Flow
- คั่นแต่ละพรอมต์ด้วยบรรทัดว่างหนึ่งบรรทัด

**ปริมาณงาน vs. ความเสถียร**
- ช่วงนอกเวลาเร่งด่วน: ~3 พรอมต์พร้อมกันทำงานได้ดี
- ช่วงเวลาเร่งด่วน: ลดเหลือ 2 และเพิ่มดีเลย์เป็น ~30 วินาที — ข้อผิดพลาด "creation failed" จะน้อยลง
- ความขนานมากขึ้น = เร็วขึ้นแต่เสถียรน้อยลง ปรับให้เข้ากับความชอบของคุณ

**การจัดการแอสเซต**
- ตั้งชื่อภาพอ้างอิงให้ชัดเจนเพื่อให้การจับคู่อัตโนมัติทำงานได้
- ใช้ PNG / JPG / GIF โดยควรมีขนาดต่ำกว่า 10 MB ต่อไฟล์

**ความน่าเชื่อถือ**
- เปิด **ลองใหม่อัตโนมัติ** ไว้สำหรับงานกลุ่มข้ามคืนที่ไม่มีคนเฝ้า
- ดีเลย์สูงขึ้น = ภาระเซิร์ฟเวอร์เบาลง = ความล้มเหลวน้อยลง

---

## 🔧 การแก้ปัญหา

| อาการ | สาเหตุและวิธีแก้ |
| --- | --- |
| **ส่วนขยายไม่ทำอะไรเลย** | คุณต้องอยู่บนหน้า **โปรเจกต์** ของ Google Flow ยืนยันว่าส่วนขยายเปิดใช้งานอยู่ รีเฟรช แล้วเปิดแผงใหม่ |
| **"Cannot create video"** | Google Flow มีภาระงานล้นชั่วคราว ไม่ต้องกังวล — ส่วนขยายจะรอและลองใหม่ทุก ~30 วินาทีจนกว่าจะมีช่องว่าง |
| **วิดีโอ/รูปภาพดาวน์โหลดไม่ได้** | ใน Chrome: **Settings → Downloads → ปิด** *"Ask where to save each file before downloading"* จากนั้นตรวจสอบคุณภาพการดาวน์โหลดในการตั้งค่าอีกครั้ง |
| **"Policy error"** | พรอมต์หรือรูปภาพของคุณกระตุ้นนโยบายเนื้อหาของ Google เครื่องมือจะข้ามงานนั้นและไปยังงานถัดไปโดยอัตโนมัติ |
| **การสร้างงานล้มเหลวอยู่เรื่อย ๆ** | ตรวจสอบการเชื่อมต่อของคุณ ยืนยันว่าพรอมต์ถูกต้อง เพิ่มจำนวนการลองใหม่สูงสุด และดูคอนโซลของเบราว์เซอร์เพื่อหาเบาะแส |
| **หน้าเว็บซูมออกเอง** | ตั้งใจ — เครื่องมือปรับการซูมเพื่อให้สามารถระบุตำแหน่งปุ่มได้อย่างแม่นยำ อย่าเปลี่ยนการซูมด้วยตนเองขณะที่งานกลุ่มกำลังรัน |
| **แถบ "Being debugged" ไม่ยอมหายไป** | เป็นเรื่องปกติขณะทำงาน (ดูที่เริ่มต้นใช้งานอย่างรวดเร็ว) มันจะหายไปเมื่องานกลุ่มเสร็จหรือเมื่อคุณหยุดมัน |

---

## ❓ คำถามที่พบบ่อย

**VEO Automation มีส่วนเกี่ยวข้องกับ Google หรือไม่?**
ไม่ มันเป็นเครื่องมือของบุคคลที่สามที่เป็นอิสระ ซึ่งทำงานอัตโนมัติบนเว็บแอป Google Flow สาธารณะ มันไม่มีส่วนเกี่ยวข้อง ไม่ได้รับการรับรอง และไม่ได้เชื่อมโยงกับ Google

**Nano Banana คืออะไร?**
Nano Banana คือโมเดลรูปภาพที่มีให้ใช้งานผ่าน Google Flow VEO Automation ให้คุณสร้างและดาวน์โหลดรูปภาพ Nano Banana แบบกลุ่มโดยอัตโนมัติ ควบคู่ไปกับวิดีโอ VEO 3 ของคุณ — จากคิวเดียวกัน

**ฉันสามารถสร้างวิดีโอนับร้อยรายการในคราวเดียวได้จริงหรือ?**
ได้ อัปโหลดไฟล์ `.txt` ของพรอมต์ (หรือวางรายการยาว ๆ) แล้วคิวจะประมวลผลทีละรายการพร้อมการลองใหม่อัตโนมัติ ปริมาณงานในทางปฏิบัติขึ้นอยู่กับภาระของ Google Flow และการตั้งค่าความขนาน/ดีเลย์ของคุณ

**ใช้งานได้กับวิดีโอแนวตั้งแบบสั้นหรือไม่?**
ได้ — ตั้งอัตราส่วนภาพเป็น **9:16** สำหรับ TikTok / Reels / Shorts, **16:9** สำหรับ YouTube หรือ **1:1** สำหรับแบบสี่เหลี่ยมจัตุรัส

**ไฟล์ของฉันไปอยู่ที่ไหน?**
ไปยังโฟลเดอร์ Downloads ของ Chrome จัดระเบียบเป็นหนึ่งโฟลเดอร์ย่อยต่อหนึ่งโปรเจกต์ เปลี่ยนชื่อให้โดยอัตโนมัติเพื่อให้จัดเรียงได้ง่าย

**ฉันต้องใช้คีย์ API หรือไม่?**
ไม่ มันควบคุมเซสชัน Google Flow ที่คุณลงชื่อเข้าใช้ของคุณเองในเบราว์เซอร์ — ไม่ต้องใช้คีย์ API แยกต่างหากหรือบัญชีนักพัฒนา

**ข้อมูลของฉันถูกส่งไปที่ไหนหรือไม่?**
พรอมต์ รูปภาพ และวิดีโอของคุณถูกประมวลผลในเบราว์เซอร์ของคุณบน Google Flow ส่วนขยายจัดเก็บการตั้งค่าไว้ในเครื่อง ดูที่ [ความเป็นส่วนตัวและสิทธิ์การเข้าถึง](#-ความเป็นส่วนตัวและสิทธิ์การเข้าถึง)

**รองรับเบราว์เซอร์ใดบ้าง?**
Chrome 137+ และเบราว์เซอร์ที่อิงกับ Chromium (Edge, Brave) จำเป็นต้องมีแผงด้านข้าง

---

## 🔒 ความเป็นส่วนตัวและสิทธิ์การเข้าถึง

- **ทำงานในเบราว์เซอร์ของคุณ** การทำงานอัตโนมัติเกิดขึ้นบนเซสชัน Google Flow ของคุณเอง
- **ข้อมูลน้อยที่สุด** การตั้งค่าถูกจัดเก็บใน Chrome local storage ส่วนขยายไม่ขายหรือเก็บเกี่ยวเนื้อหาสร้างสรรค์ของคุณ
- **สิทธิ์ที่จำกัดขอบเขต** การเข้าถึงโฮสต์ถูกจำกัดไว้ที่ `labs.google/*` (เพื่อทำงานอัตโนมัติบน Flow) และแบ็กเอนด์ของส่วนขยายเอง (สำหรับการลงชื่อเข้าใช้และโควตา)
- **สิทธิ์ debugger** ถูกใช้เพื่อส่งเหตุการณ์อินพุตที่น่าเชื่อถือไปยัง Google Flow เท่านั้น ซึ่งหน้าเว็บกำหนดให้ต้องมี — ดูที่ [เริ่มต้นใช้งานอย่างรวดเร็ว](#-เริ่มต้นใช้งานอย่างรวดเร็ว)

รายละเอียดทั้งหมด: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 ราคา

VEO Automation เป็นแบบ **ฟรีเมียม**:

- **ฟรี** — โควตาการสร้างงานรายวันที่รีเซ็ตทุกวัน เหมาะสำหรับการทดลองใช้และการใช้งานเบา ๆ
- **Pro** — โควตาที่สูงขึ้นหรือไม่จำกัดสำหรับผู้ใช้ระดับสูงที่รันงานกลุ่มขนาดใหญ่

ลงชื่อเข้าใช้ภายในแผงด้านข้างเพื่อดูโควตาปัจจุบันของคุณ จัดการแพ็กเกจของคุณได้ที่ [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 🌐 ลิงก์

- **ติดตั้ง:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=th)
- **เว็บไซต์:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_ข้อจำกัดความรับผิดชอบ: VEO Automation เป็นโปรเจกต์อิสระ และ **ไม่** มีส่วนเกี่ยวข้อง ไม่ได้รับการรับรอง หรือเชื่อมโยงกับ Google หรือทีม Google Flow "VEO", "Nano Banana", "Google Flow" และ "Google" เป็นเครื่องหมายการค้าของ Google LLC การใช้เครื่องมือนี้อยู่ภายใต้ข้อกำหนดในการให้บริการของ Google_

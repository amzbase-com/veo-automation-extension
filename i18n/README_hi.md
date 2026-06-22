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

[![Chrome Web Store पर डाउनलोड करें](https://img.shields.io/badge/⬇_इंस्टॉल-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hi)
[![वेबसाइट](https://img.shields.io/badge/🌐_वेबसाइट-देखें-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — VEO 3 वीडियो और Nano Banana छवियों के लिए बैच Google Flow ऑटोमेशन

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** वह Chrome एक्सटेंशन है जो [Google Flow](https://labs.google/fx/tools/flow) को एक बैच जनरेशन स्टूडियो में बदल देता है। सैकड़ों प्रॉम्प्ट कतार में लगाएँ, **VEO 3** वीडियो और **Nano Banana** छवियाँ थोक में बनाएँ, और हर परिणाम को स्वतः डाउनलोड करें — अब एक-एक प्रॉम्प्ट की निगरानी करने की जरूरत नहीं।

**यह गाइड जिन कीवर्ड को कवर करती है:** Google Flow ऑटोमेशन · VEO ऑटोमेशन · VEO 3 बैच जनरेशन · Nano Banana बैच इमेज जनरेटर · थोक AI वीडियो जनरेटर · VEO वीडियो स्वतः डाउनलोड · Google Flow Chrome एक्सटेंशन।

---

## 📑 विषय-सूची

- [VEO Automation क्यों](#-veo-automation-क्यों)
- [प्रमुख विशेषताएँ](#-प्रमुख-विशेषताएँ)
- [इंस्टॉलेशन](#-इंस्टॉलेशन)
- [क्विक स्टार्ट](#-क्विक-स्टार्ट)
- [जनरेशन मोड](#-जनरेशन-मोड)
- [सेटिंग्स संदर्भ](#-सेटिंग्स-संदर्भ)
- [टिप्स और बेस्ट प्रैक्टिस](#-टिप्स-और-बेस्ट-प्रैक्टिस)
- [समस्या-निवारण](#-समस्या-निवारण)
- [FAQ](#-faq)
- [गोपनीयता और अनुमतियाँ](#-गोपनीयता-और-अनुमतियाँ)
- [मूल्य निर्धारण](#-मूल्य-निर्धारण)

---

## 🚀 VEO Automation क्यों

Google Flow शक्तिशाली है, लेकिन आधिकारिक UI आपको **एक बार में एक ही प्रॉम्प्ट** चलाने और **एक बार में एक ही फ़ाइल** डाउनलोड करने पर मजबूर करता है। यदि आप बड़े पैमाने पर सामग्री बनाते हैं — शॉर्ट-फ़ॉर्म वीडियो, मार्केटिंग क्रिएटिव, स्टोरीबोर्ड, प्रोडक्ट शॉट — तो वह मैनुअल लूप ही अड़चन बन जाता है।

VEO Automation इसे हटा देता है:

- **एक सूची चिपकाएँ, चले जाएँ।** दर्जनों या सैकड़ों प्रॉम्प्ट डालें और एक्सटेंशन उन्हें क्रमवार, रिट्राई के साथ संसाधित करता है, जबकि आप कुछ और करते हैं।
- **VEO 3 वीडियो *और* Nano Banana छवियाँ एक ही टूल में।** अधिकांश ऑटोमेशन केवल वीडियो को छूते हैं। यह एक ही साइड पैनल से Google Flow के वीडियो मॉडल और Nano Banana इमेज मॉडल दोनों को बैच में चलाता है।
- **फ़ाइलें स्वतः डिस्क पर पहुँच जाती हैं।** हर तैयार वीडियो और छवि का नाम बदलकर प्रति-प्रोजेक्ट फ़ोल्डर में सहेज लिया जाता है — कोई राइट-क्लिक-सेव मैराथन नहीं।

यदि आपने *Google Flow बैच टूल*, *VEO 3 थोक जनरेटर*, या *Nano Banana छवियों को स्वतः डाउनलोड* करने का तरीका खोजा था, तो यह ठीक उसी के लिए बनाया गया है।

---

## ✨ प्रमुख विशेषताएँ

| विशेषता | यह क्या करती है |
| --- | --- |
| 🚀 **बैच कतार** | प्रतीक्षा सूची में असीमित प्रॉम्प्ट जोड़ें; कार्य एक के बाद एक, स्वतः चलते हैं। |
| 📝 **टेक्स्ट-टू-वीडियो (VEO 3)** | प्रॉम्प्ट चिपकाएँ या सैकड़ों पंक्तियों वाली `.txt` फ़ाइल अपलोड करके वीडियो का बड़े पैमाने पर उत्पादन करें। |
| 🖼️ **इमेज-टू-वीडियो (VEO 3)** | स्टार्ट-फ़्रेम / एंड-फ़्रेम नियंत्रण से स्थिर छवियों को सजीव करें। |
| 🎨 **टेक्स्ट-टू-इमेज (Nano Banana)** | टेक्स्ट विवरणों से थोक में छवियाँ बनाएँ। |
| 🔄 **इमेज-टू-इमेज (Nano Banana)** | संदर्भ छवियों को बड़े पैमाने पर रूपांतरित या संपादित करें। |
| 💾 **स्वतः डाउनलोड** | तैयार वीडियो और छवियों को तुरंत आपकी मशीन पर, प्रोजेक्ट फ़ोल्डर के अनुसार व्यवस्थित करके सहेजता है। |
| 🔁 **स्वतः रिट्राई** | नेटवर्क में रुकावट या Google की ओर से "creation failed"? यह प्रतीक्षा करता है और स्वतः फिर से प्रयास करता है। |
| 🔗 **क्लिप चेनिंग (concat)** | 8-सेकंड के सेगमेंट को जोड़कर लंबे, निरंतर वीडियो बनाएँ। |
| ⚙️ **गहरा अनुकूलन** | मॉडल, आस्पेक्ट रेशियो (16:9 / 9:16 / 1:1), प्रति प्रॉम्प्ट आउटपुट (1–4), समवर्तीता, और प्रति-प्रॉम्प्ट देरी चुनें। |
| 🌍 **7 भाषाएँ** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский। |

---

## 📥 इंस्टॉलेशन

### Chrome Web Store (अनुशंसित)

1. Chrome Web Store पर [**VEO Automation लिस्टिंग**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hi) खोलें।
2. **Add to Chrome** → **Add extension** पर क्लिक करें।
3. एक्सटेंशन को पिन करें: Chrome के टूलबार में पज़ल-पीस आइकन पर क्लिक करें, फिर **VEO Automation** के बगल वाले पिन पर, ताकि अगली बार यह एक क्लिक की दूरी पर हो।

> **संगतता:** Chrome 137+ (और Edge तथा Brave जैसे Chromium-आधारित ब्राउज़र)। एक्सटेंशन Google Flow के बगल में एक **साइड पैनल** के रूप में खुलता है।

---

## ⚡ क्विक स्टार्ट

1. **Google Flow खोलें।** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) पर जाएँ और कोई प्रोजेक्ट खोलें (या बनाएँ)। एक्सटेंशन केवल Flow प्रोजेक्ट पेजों पर सक्रिय होता है।
2. **साइड पैनल खोलें।** VEO Automation आइकन पर क्लिक करें। अपना दैनिक कोटा अनलॉक करने के लिए साइन इन करें।
3. **एक मोड चुनें।** पाँच जनरेशन मोड में से एक चुनें (नीचे)।
4. **अपने प्रॉम्प्ट जोड़ें।** उन्हें टाइप करें, या कोई `.txt` फ़ाइल अपलोड करें।
5. **Run पर क्लिक करें।** देखें कि कतार हर कार्य को संसाधित करती है, त्रुटियों पर फिर से प्रयास करती है, और परिणामों को स्वतः डाउनलोड करती है।

> ℹ️ **"debugging" बैनर के बारे में जानकारी।** जब एक्सटेंशन चलता है, तो Chrome ऊपर एक *"… is being debugged"* बार दिखाता है। यह आवश्यक है: Google Flow केवल वास्तविक, विश्वसनीय उपयोगकर्ता इनपुट स्वीकार करता है, इसलिए एक्सटेंशन Chrome के आधिकारिक डीबगिंग इंटरफ़ेस के माध्यम से पेज को चलाता है। यह मैलवेयर नहीं है — यह विश्वसनीय ऑटोमेशन की कीमत है। बैच चलते समय बैनर बंद न करें।

---

## 🎛️ जनरेशन मोड

### 1. टेक्स्ट-टू-वीडियो — VEO 3

सीधे टेक्स्ट से वीडियो का बड़े पैमाने पर उत्पादन करें।

1. **Text-to-Video** चुनें।
2. बॉक्स में प्रॉम्प्ट दर्ज करें (प्रत्येक प्रॉम्प्ट को एक **खाली पंक्ति** से अलग करें) **या** प्रॉम्प्ट सूची आयात करने के लिए **Upload .txt** पर क्लिक करें।
3. अवधि सेट करें (एकल 8s क्लिप, या लंबे चेन किए गए वीडियो के लिए **Concat**)।
4. **Run** पर क्लिक करें।

**उदाहरण प्रॉम्प्ट सूची:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. इमेज-टू-वीडियो — VEO 3

स्थिर फ़्रेम को जीवंत करें।

1. **Image-to-Video** चुनें।
2. **Select images** पर क्लिक करें (मल्टी-सेलेक्ट समर्थित) और नाम, तारीख, या कस्टम क्रम के अनुसार पुनर्व्यवस्थित करने के लिए खींचें।
3. प्रति छवि एक प्रॉम्प्ट लिखें (खाली-पंक्ति से अलग)।
4. अवधि चुनें, फिर **Run** करें।

> **टिप:** गति कैसे शुरू और समाप्त होती है, इसे नियंत्रित करने के लिए एक स्टार्ट फ़्रेम + एंड फ़्रेम का उपयोग करें। Settings में प्रति प्रॉम्प्ट 1–2 छवियाँ कॉन्फ़िगर करें।

### 3. टेक्स्ट-टू-इमेज — Nano Banana

विवरणों से, थोक में छवियाँ बनाएँ।

1. **Text-to-Image** चुनें।
2. विस्तृत छवि प्रॉम्प्ट दर्ज करें (खाली-पंक्ति से अलग)।
3. Settings में आस्पेक्ट रेशियो और छवि गुणवत्ता सेट करें।
4. **Run** — हर छवि आपके चुने गए रिज़ॉल्यूशन (1K / 2K / 4K) पर स्वतः डाउनलोड हो जाती है।

### 4. इमेज-टू-इमेज — Nano Banana

संदर्भ छवियों को बड़े पैमाने पर संपादित या पुनः-शैलीबद्ध करें।

1. **Image-to-Image** चुनें।
2. स्रोत छवियाँ अपलोड करें।
3. रूपांतरण प्रॉम्प्ट लिखें (उदा. *"same character, cyberpunk outfit, rooftop at night"*)।
4. अपने संदर्भों के आधार पर विविधताएँ बनाने के लिए **Run** करें।

> **फ़ाइलनाम से पात्रों का स्वतः-मिलान (वैकल्पिक):** अपने संदर्भों को `dog.png`, `cat.png`, `duck.png` नाम दें। एक प्रॉम्प्ट जो *"dog playing with cat"* का उल्लेख करता है, स्वतः `dog.png` और `cat.png` को खींच लेता है। एक शृंखला में पात्रों को सुसंगत रखने के लिए एकदम सही।

### 5. कतार प्रबंधन

- **Prompt Queue** में हर लंबित कार्य देखें।
- जिन कार्यों की अब आवश्यकता नहीं है उन्हें **Remove** करें, या चल रहे बैच को **Stop** करें।
- प्रति प्रॉम्प्ट रीयल-टाइम प्रगति ट्रैक करें।

---

## ⚙️ सेटिंग्स संदर्भ

व्यवहार को ट्यून करने के लिए **Settings** टैब खोलें।

**सामान्य**
- **डिफ़ॉल्ट मोड** — हर बार जब आप पैनल खोलते हैं तो स्वतः चयनित।
- **डिफ़ॉल्ट आस्पेक्ट रेशियो** — 16:9, 9:16, या 1:1।
- **प्रति प्रॉम्प्ट आउटपुट** — प्रति प्रॉम्प्ट 1–4 वीडियो/छवियाँ।
- **समवर्ती प्रॉम्प्ट** — एक ही समय में 1–6 प्रॉम्प्ट चलाएँ।
- **प्रॉम्प्ट देरी** — सर्वर लोड कम करने के लिए प्रॉम्प्ट के बीच 0–300s प्रतीक्षा करें।

**मॉडल**
- **वीडियो मॉडल** — अपना VEO मॉडल चुनें (उदा. VEO 3 / VEO 3 Fast)।
- **इमेज मॉडल** — टेक्स्ट-टू-इमेज और इमेज-टू-इमेज के लिए Nano Banana।

**डाउनलोड**
- **वीडियो गुणवत्ता** — 720p, 1080p, या बंद।
- **छवि गुणवत्ता** — 1K, 2K, 4K, या बंद।
- फ़ाइलें Chrome के Downloads फ़ोल्डर में सहेजी जाती हैं, प्रति प्रोजेक्ट एक सबफ़ोल्डर।

**उन्नत**
- **अधिकतम रिट्राई** — विफलता पर 1–20 प्रयास।
- **डिफ़ॉल्ट वीडियो फ़्रेम** — 8s या Concat।
- **प्रति प्रॉम्प्ट अधिकतम छवियाँ** — प्रति मोड सेट करें।
- **भाषा** — UI को 7 भाषाओं के बीच स्विच करें।

---

## 💡 टिप्स और बेस्ट प्रैक्टिस

**प्रॉम्प्ट लिखना**
- विषय, शैली, कैमरा गति, और प्रकाश के बारे में विशिष्ट रहें।
- Google Flow पर अंग्रेज़ी प्रॉम्प्ट सबसे विश्वसनीय होते हैं।
- प्रॉम्प्ट को एक खाली पंक्ति से अलग करें।

**थ्रूपुट बनाम स्थिरता**
- ऑफ-पीक: ~3 समवर्ती प्रॉम्प्ट अच्छा काम करते हैं।
- पीक घंटे: 2 तक कम करें और देरी को ~30s तक बढ़ाएँ — कम "creation failed" त्रुटियाँ।
- अधिक समवर्तीता = तेज़ लेकिन कम स्थिर; अपनी पसंद के अनुसार ट्यून करें।

**एसेट प्रबंधन**
- संदर्भ छवियों को स्पष्ट रूप से नाम दें ताकि स्वतः-मिलान काम करे।
- PNG / JPG / GIF पर ही रहें, आदर्श रूप से प्रत्येक 10 MB से कम।

**विश्वसनीयता**
- रात भर के अनदेखे बैचों के लिए **Auto-retry** चालू रखें।
- अधिक देरी = कम सर्वर लोड = कम विफलताएँ।

---

## 🔧 समस्या-निवारण

| लक्षण | कारण और समाधान |
| --- | --- |
| **एक्सटेंशन कुछ नहीं करता** | आपको किसी Google Flow **project** पेज पर होना चाहिए। पुष्टि करें कि एक्सटेंशन सक्षम है, रिफ़्रेश करें, और पैनल फिर से खोलें। |
| **"Cannot create video"** | Google Flow अस्थायी रूप से ओवरलोडेड है। चिंता न करें — एक्सटेंशन प्रतीक्षा करता है और हर ~30s पर फिर से प्रयास करता है जब तक कि कोई स्लॉट खाली न हो जाए। |
| **वीडियो/छवियाँ डाउनलोड नहीं होतीं** | Chrome में: **Settings → Downloads → बंद करें** *"Ask where to save each file before downloading."* फिर Settings में डाउनलोड गुणवत्ता दोबारा जाँचें। |
| **"Policy error"** | आपके प्रॉम्प्ट या छवि ने Google की कंटेंट पॉलिसी को ट्रिगर कर दिया। टूल उस कार्य को छोड़कर स्वतः अगले पर चला जाता है। |
| **जनरेशन बार-बार विफल होता है** | अपना कनेक्शन जाँचें, सत्यापित करें कि प्रॉम्प्ट मान्य हैं, Max retries बढ़ाएँ, और संकेतों के लिए ब्राउज़र कंसोल की समीक्षा करें। |
| **पेज स्वयं ज़ूम आउट हो गया** | जानबूझकर — टूल ज़ूम समायोजित करता है ताकि वह बटन को सटीक रूप से ढूँढ सके। बैच चलते समय मैन्युअल रूप से ज़ूम न बदलें। |
| **"Being debugged" बैनर नहीं हटता** | चलते समय अपेक्षित (क्विक स्टार्ट देखें)। बैच पूरा होने पर या आपके रोकने पर यह गायब हो जाता है। |

---

## ❓ FAQ

**क्या VEO Automation का Google से कोई संबंध है?**
नहीं। यह एक स्वतंत्र तृतीय-पक्ष टूल है जो सार्वजनिक Google Flow वेब ऐप को स्वचालित करता है। यह Google से संबद्ध, समर्थित, या जुड़ा हुआ नहीं है।

**Nano Banana क्या है?**
Nano Banana वह इमेज मॉडल है जो Google Flow के माध्यम से उपलब्ध है। VEO Automation आपको अपने VEO 3 वीडियो के साथ — उसी कतार से — Nano Banana छवियों को बैच-जनरेट और स्वतः डाउनलोड करने देता है।

**क्या मैं वाकई एक बार में सैकड़ों वीडियो बना सकता हूँ?**
हाँ। प्रॉम्प्ट की एक `.txt` फ़ाइल अपलोड करें (या एक लंबी सूची चिपकाएँ) और कतार उन्हें स्वतः रिट्राई के साथ एक-एक करके संसाधित करती है। व्यावहारिक थ्रूपुट Google Flow के लोड और आपकी समवर्तीता/देरी सेटिंग्स पर निर्भर करता है।

**क्या यह शॉर्ट-फ़ॉर्म वर्टिकल वीडियो के लिए काम करता है?**
हाँ — TikTok / Reels / Shorts के लिए आस्पेक्ट रेशियो **9:16** पर, YouTube के लिए **16:9**, या वर्गाकार के लिए **1:1** सेट करें।

**मेरी फ़ाइलें कहाँ जाती हैं?**
आपके Chrome Downloads फ़ोल्डर में, प्रति प्रोजेक्ट एक सबफ़ोल्डर में व्यवस्थित, स्वतः पुनः नामित ताकि उन्हें छाँटना आसान हो।

**क्या मुझे API कुंजी चाहिए?**
नहीं। यह ब्राउज़र में आपके अपने लॉग-इन Google Flow सत्र को चलाता है — किसी अलग API कुंजी या डेवलपर खाते की आवश्यकता नहीं।

**क्या मेरा डेटा कहीं भेजा जाता है?**
आपके प्रॉम्प्ट, छवियाँ, और वीडियो आपके ब्राउज़र में Google Flow पर संसाधित होते हैं। एक्सटेंशन सेटिंग्स को स्थानीय रूप से संग्रहीत करता है। देखें [गोपनीयता और अनुमतियाँ](#-गोपनीयता-और-अनुमतियाँ)।

**कौन-से ब्राउज़र समर्थित हैं?**
Chrome 137+ और Chromium-आधारित ब्राउज़र (Edge, Brave)। एक साइड पैनल आवश्यक है।

---

## 🔒 गोपनीयता और अनुमतियाँ

- **आपके ब्राउज़र में चलता है।** ऑटोमेशन आपके अपने Google Flow सत्र पर होता है।
- **न्यूनतम डेटा।** सेटिंग्स Chrome स्थानीय संग्रहण में संग्रहीत होती हैं। एक्सटेंशन आपकी रचनात्मक सामग्री को न बेचता है और न ही एकत्र करता है।
- **सीमित अनुमतियाँ।** होस्ट एक्सेस `labs.google/*` (Flow को स्वचालित करने के लिए) और एक्सटेंशन के अपने बैकएंड (साइन-इन और कोटा के लिए) तक सीमित है।
- **डीबगर अनुमति** का उपयोग केवल Google Flow को विश्वसनीय इनपुट इवेंट भेजने के लिए होता है, जिसकी पेज को आवश्यकता है — देखें [क्विक स्टार्ट](#-क्विक-स्टार्ट)।

पूर्ण विवरण: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 मूल्य निर्धारण

VEO Automation **फ्रीमियम** है:

- **फ्री** — एक दैनिक जनरेशन कोटा जो हर दिन रीसेट होता है। आज़माने और हल्के उपयोग के लिए बढ़िया।
- **Pro** — बड़े बैच चलाने वाले पावर उपयोगकर्ताओं के लिए अधिक या असीमित कोटा।

अपना वर्तमान कोटा देखने के लिए साइड पैनल के भीतर साइन इन करें। अपना प्लान [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension) पर प्रबंधित करें।

---

## 🌐 लिंक

- **इंस्टॉल:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hi)
- **वेबसाइट:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_अस्वीकरण: VEO Automation एक स्वतंत्र परियोजना है और Google या Google Flow टीम से संबद्ध, समर्थित, या जुड़ी हुई **नहीं** है। "VEO", "Nano Banana", "Google Flow", और "Google" Google LLC के ट्रेडमार्क हैं। इस टूल का उपयोग Google की सेवा शर्तों के अधीन है।_

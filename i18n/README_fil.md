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

[![I-install sa Chrome Web Store](https://img.shields.io/badge/⬇_I--install-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=fil)
[![Website](https://img.shields.io/badge/🌐_Website-Bisitahin-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Batch na Awtomasyon ng Google Flow para sa VEO 3 Video at Nano Banana na Larawan

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> Ang **VEO Automation** ay ang Chrome extension na ginagawang batch generation studio ang [Google Flow](https://labs.google/fx/tools/flow). Mag-queue ng daan-daang prompt, gumawa ng **VEO 3** na video at **Nano Banana** na larawan nang maramihan, at awtomatikong i-download ang bawat resulta — wala nang pag-aalaga ng isa-isang prompt.

**Mga keyword na sakop ng gabay na ito:** Google Flow automation · VEO automation · VEO 3 batch generation · Nano Banana batch image generator · bulk AI video generator · auto-download VEO videos · Google Flow Chrome extension.

---

## 📑 Talaan ng Nilalaman

- [Bakit VEO Automation](#-bakit-veo-automation)
- [Mga Pangunahing Feature](#-mga-pangunahing-feature)
- [Pag-install](#-pag-install)
- [Mabilisang Pagsisimula](#-mabilisang-pagsisimula)
- [Mga Mode ng Pagbuo](#-mga-mode-ng-pagbuo)
- [Reference ng mga Setting](#-reference-ng-mga-setting)
- [Mga Tip at Pinakamahusay na Kasanayan](#-mga-tip-at-pinakamahusay-na-kasanayan)
- [Pag-troubleshoot](#-pag-troubleshoot)
- [FAQ](#-faq)
- [Privacy at Mga Pahintulot](#-privacy-at-mga-pahintulot)
- [Presyo](#-presyo)

---

## 🚀 Bakit VEO Automation

Makapangyarihan ang Google Flow, ngunit pinipilit ka ng opisyal na UI na magpatakbo ng **isang prompt sa bawat pagkakataon** at mag-download ng **isang file sa bawat pagkakataon**. Kung gumagawa ka ng content sa malaking sukat — short-form video, marketing creative, storyboard, product shot — ang manwal na loop na iyon ang nagiging bottleneck.

Inaalis ito ng VEO Automation:

- **I-paste ang listahan, lumayo na.** I-drop ang dose-dosena o daan-daang prompt at sunud-sunod itong ipoproseso ng extension, kasama ang mga retry, habang ikaw ay may ginagawang iba.
- **VEO 3 na video *at* Nano Banana na larawan sa iisang tool.** Karamihan sa mga automation ay video lang ang hinahawakan. Ito ay nag-bbatch ng parehong Google Flow video models at ng Nano Banana image model mula sa iisang side panel.
- **Awtomatikong napupunta sa disk ang mga file.** Bawat tapos na video at larawan ay pinapalitan ng pangalan at ini-save sa per-project na folder — wala nang right-click-save na marathon.

Kung naghahanap ka ng *Google Flow batch tool*, *VEO 3 bulk generator*, o paraan para *awtomatikong i-download ang mga Nano Banana na larawan*, ito ay ginawa para mismo doon.

---

## ✨ Mga Pangunahing Feature

| Feature | Ano ang ginagawa nito |
| --- | --- |
| 🚀 **Batch queue** | Magdagdag ng walang limitasyong prompt sa isang waiting list; ang mga task ay tumatakbo nang sunud-sunod, awtomatiko. |
| 📝 **Text-to-Video (VEO 3)** | I-paste ang mga prompt o mag-upload ng `.txt` na file na may daan-daang linya para makagawa ng video nang maramihan. |
| 🖼️ **Image-to-Video (VEO 3)** | Bigyang-buhay ang mga still na larawan gamit ang start-frame / end-frame na kontrol. |
| 🎨 **Text-to-Image (Nano Banana)** | Bumuo ng mga larawan mula sa mga paglalarawan sa teksto nang maramihan. |
| 🔄 **Image-to-Image (Nano Banana)** | Baguhin o i-edit ang mga reference na larawan sa malaking sukat. |
| 💾 **Auto-download** | Agad na sine-save ang mga tapos na video at larawan sa iyong makina, nakaayos ayon sa project folder. |
| 🔁 **Auto-retry** | May network hiccup o "creation failed" sa panig ng Google? Maghihintay ito at awtomatikong magre-retry. |
| 🔗 **Clip chaining (concat)** | Pagdugtungin ang 8-segundong segment sa mas mahaba at tuloy-tuloy na video. |
| ⚙️ **Malalim na customization** | Pumili ng model, aspect ratio (16:9 / 9:16 / 1:1), output kada prompt (1–4), concurrency, at delay kada prompt. |
| 🌍 **7 na wika** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Pag-install

### Chrome Web Store (inirerekomenda)

1. Buksan ang [**listing ng VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=fil) sa Chrome Web Store.
2. I-click ang **Add to Chrome** → **Add extension**.
3. I-pin ang extension: i-click ang puzzle-piece na icon sa toolbar ng Chrome, pagkatapos ang pin sa tabi ng **VEO Automation**, para isang click na lang ito sa susunod.

> **Pagkakatugma:** Chrome 137+ (at mga Chromium-based na browser tulad ng Edge at Brave). Bumubukas ang extension bilang **side panel** sa tabi ng Google Flow.

---

## ⚡ Mabilisang Pagsisimula

1. **Buksan ang Google Flow.** Pumunta sa [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) at buksan (o gumawa ng) isang project. Nag-a-activate lang ang extension sa mga Flow project page.
2. **Buksan ang side panel.** I-click ang icon ng VEO Automation. Mag-sign in para i-unlock ang iyong pang-araw-araw na quota.
3. **Pumili ng mode.** Piliin ang isa sa limang mode ng pagbuo (sa ibaba).
4. **Idagdag ang iyong mga prompt.** I-type ang mga ito, o mag-upload ng `.txt` na file.
5. **I-click ang Run.** Panoorin ang queue na nagpoproseso ng bawat task, nagre-retry sa mga error, at awtomatikong nagda-download ng mga resulta.

> ℹ️ **Paalala tungkol sa "debugging" na banner.** Habang tumatakbo ang extension, nagpapakita ang Chrome ng *"… is being debugged"* na bar sa itaas. Kinakailangan ito: tumatanggap lang ang Google Flow ng tunay at pinagkakatiwalaang input ng user, kaya pinapatakbo ng extension ang page sa pamamagitan ng opisyal na debugging interface ng Chrome. Hindi ito malware — ito ang halaga ng maaasahang automation. Huwag isara ang banner habang tumatakbo ang isang batch.

---

## 🎛️ Mga Mode ng Pagbuo

### 1. Text-to-Video — VEO 3

Gumawa ng video nang maramihan diretso mula sa teksto.

1. Piliin ang **Text-to-Video**.
2. Maglagay ng mga prompt sa box (paghiwalayin ang bawat prompt ng **blangkong linya**) **o** i-click ang **Upload .txt** para mag-import ng listahan ng prompt.
3. Itakda ang tagal (iisang 8s na clip, o **Concat** para sa mas mahabang pinagdugtong na video).
4. I-click ang **Run**.

**Halimbawang listahan ng prompt:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Image-to-Video — VEO 3

Bigyang-buhay ang mga still na frame.

1. Piliin ang **Image-to-Video**.
2. I-click ang **Select images** (suportado ang multi-select) at i-drag para isaayos ayon sa pangalan, petsa, o custom na pagkakasunod-sunod.
3. Sumulat ng isang prompt kada larawan (pinaghihiwalay ng blangkong linya).
4. Pumili ng tagal, pagkatapos **Run**.

> **Tip:** Gumamit ng start frame + end frame para kontrolin kung paano magsisimula at magtatapos ang galaw. I-configure ang 1–2 larawan kada prompt sa Settings.

### 3. Text-to-Image — Nano Banana

Bumuo ng mga larawan mula sa mga paglalarawan, nang maramihan.

1. Piliin ang **Text-to-Image**.
2. Maglagay ng detalyadong image prompt (pinaghihiwalay ng blangkong linya).
3. Itakda ang aspect ratio at kalidad ng larawan sa Settings.
4. **Run** — awtomatikong nada-download ang bawat larawan sa iyong piniling resolution (1K / 2K / 4K).

### 4. Image-to-Image — Nano Banana

I-edit o baguhin ang istilo ng mga reference na larawan sa malaking sukat.

1. Piliin ang **Image-to-Image**.
2. Mag-upload ng mga source na larawan.
3. Sumulat ng mga prompt ng pagbabago (hal. *"same character, cyberpunk outfit, rooftop at night"*).
4. **Run** para bumuo ng mga variation batay sa iyong mga reference.

> **Awtomatikong itugma ang mga karakter ayon sa filename (opsyonal):** pangalanan ang iyong mga reference na `dog.png`, `cat.png`, `duck.png`. Ang prompt na bumabanggit ng *"dog playing with cat"* ay awtomatikong kumukuha ng `dog.png` at `cat.png`. Perpekto para mapanatiling pare-pareho ang mga karakter sa isang serye.

### 5. Pamamahala ng Queue

- Tingnan ang bawat nakabinbing task sa **Prompt Queue**.
- **Alisin** ang mga task na hindi mo na kailangan, o **Itigil** ang isang tumatakbong batch.
- Subaybayan ang real-time na progreso kada prompt.

---

## ⚙️ Reference ng mga Setting

Buksan ang tab na **Settings** para i-tune ang pag-uugali.

**Pangkalahatan**
- **Default mode** — awtomatikong napipili sa tuwing bubuksan mo ang panel.
- **Default aspect ratio** — 16:9, 9:16, o 1:1.
- **Output kada prompt** — 1–4 na video/larawan kada prompt.
- **Magkakasabay na prompt** — magpatakbo ng 1–6 na prompt nang sabay-sabay.
- **Prompt delay** — maghintay ng 0–300s sa pagitan ng mga prompt para pagaanin ang load ng server.

**Mga Model**
- **Video model** — piliin ang iyong VEO model (hal. VEO 3 / VEO 3 Fast).
- **Image model** — Nano Banana para sa text-to-image at image-to-image.

**Download**
- **Kalidad ng video** — 720p, 1080p, o naka-off.
- **Kalidad ng larawan** — 1K, 2K, 4K, o naka-off.
- Nase-save ang mga file sa Downloads folder ng Chrome, isang subfolder kada project.

**Advanced**
- **Max retries** — 1–20 na pagtatangka kapag nabigo.
- **Default video frame** — 8s o Concat.
- **Max na larawan kada prompt** — itakda kada mode.
- **Wika** — palitan ang UI sa pagitan ng 7 na wika.

---

## 💡 Mga Tip at Pinakamahusay na Kasanayan

**Pagsulat ng mga prompt**
- Maging tiyak sa subject, istilo, galaw ng kamera, at ilaw.
- Ang mga prompt sa English ay kadalasang pinakamaaasahan sa Google Flow.
- Paghiwalayin ang mga prompt ng iisang blangkong linya.

**Throughput vs. katatagan**
- Off-peak: gumagana nang maayos ang ~3 magkakasabay na prompt.
- Peak hours: bumaba sa 2 at taasan ang delay sa ~30s — mas kaunting "creation failed" na error.
- Mas maraming concurrency = mas mabilis ngunit hindi gaanong matatag; i-tune ayon sa gusto mo.

**Pamamahala ng mga asset**
- Pangalanan nang malinaw ang mga reference na larawan para gumana ang auto-matching.
- Manatili sa PNG / JPG / GIF, mas mainam na mas mababa sa 10 MB bawat isa.

**Pagiging maaasahan**
- Iwanang naka-on ang **Auto-retry** para sa mga hindi binabantayang batch sa magdamag.
- Mas mataas na delay = mas magaan na load ng server = mas kaunting pagkabigo.

---

## 🔧 Pag-troubleshoot

| Sintomas | Sanhi at solusyon |
| --- | --- |
| **Walang ginagawa ang extension** | Dapat ka nasa isang Google Flow **project** page. Tiyaking naka-enable ang extension, i-refresh, at buksang muli ang panel. |
| **"Cannot create video"** | Pansamantalang overloaded ang Google Flow. Huwag mag-alala — maghihintay ang extension at magre-retry kada ~30s hanggang may mabakanteng slot. |
| **Hindi nada-download ang mga video/larawan** | Sa Chrome: **Settings → Downloads → i-off** ang *"Ask where to save each file before downloading."* Pagkatapos suriing muli ang kalidad ng download sa Settings. |
| **"Policy error"** | Na-trigger ng iyong prompt o larawan ang content policy ng Google. Nilalaktawan ng tool ang task na iyon at awtomatikong lumilipat sa susunod. |
| **Patuloy na nabibigo ang pagbuo** | Suriin ang iyong koneksyon, tiyaking valid ang mga prompt, taasan ang Max retries, at suriin ang browser console para sa mga palatandaan. |
| **Kusang nag-zoom out ang page** | Sinadya — inaayos ng tool ang zoom para matumpak nitong matunton ang mga button. Huwag baguhin ang zoom nang manwal habang tumatakbo ang isang batch. |
| **Ayaw mawala ng "Being debugged" na banner** | Inaasahan habang tumatakbo (tingnan ang Mabilisang Pagsisimula). Mawawala ito kapag natapos ang batch o kapag inihinto mo ito. |

---

## ❓ FAQ

**Kaakibat ba ng Google ang VEO Automation?**
Hindi. Ito ay isang independyente at third-party na tool na nag-a-automate sa pampublikong Google Flow web app. Hindi ito kaakibat, inendorso, o konektado sa Google.

**Ano ang Nano Banana?**
Ang Nano Banana ay ang image model na available sa pamamagitan ng Google Flow. Pinapayagan ka ng VEO Automation na mag-batch-generate at awtomatikong mag-download ng mga Nano Banana na larawan kasabay ng iyong mga VEO 3 na video — mula sa iisang queue.

**Makakagawa ba talaga ako ng daan-daang video nang sabay-sabay?**
Oo. Mag-upload ng `.txt` na file ng mga prompt (o mag-paste ng mahabang listahan) at ipoproseso ng queue ang mga ito nang isa-isa na may awtomatikong retry. Ang praktikal na throughput ay depende sa load ng Google Flow at sa iyong mga setting ng concurrency/delay.

**Gumagana ba ito para sa short-form vertical na video?**
Oo — itakda ang aspect ratio sa **9:16** para sa TikTok / Reels / Shorts, **16:9** para sa YouTube, o **1:1** para sa square.

**Saan napupunta ang aking mga file?**
Sa iyong Chrome Downloads folder, nakaayos sa isang subfolder kada project, awtomatikong pinapalitan ng pangalan para madaling pagsunud-sunurin.

**Kailangan ko ba ng API key?**
Hindi. Pinapatakbo nito ang sarili mong naka-login na Google Flow session sa browser — walang hiwalay na API key o developer account na kailangan.

**Ipinapadala ba ang aking data kahit saan?**
Ang iyong mga prompt, larawan, at video ay pinoproseso sa iyong browser sa Google Flow. Ini-store ng extension ang mga setting nang lokal. Tingnan ang [Privacy at Mga Pahintulot](#-privacy-at-mga-pahintulot).

**Anong mga browser ang suportado?**
Chrome 137+ at mga Chromium-based na browser (Edge, Brave). Kailangan ng side panel.

---

## 🔒 Privacy at Mga Pahintulot

- **Tumatakbo sa iyong browser.** Nangyayari ang automation sa sarili mong Google Flow session.
- **Kaunting data.** Nakaimbak ang mga setting sa Chrome local storage. Hindi ibinebenta o inaani ng extension ang iyong creative content.
- **Limitadong mga pahintulot.** Ang host access ay limitado sa `labs.google/*` (para i-automate ang Flow) at sa sariling backend ng extension (para sa sign-in at quota).
- **Ang debugger permission** ay ginagamit lamang para magpadala ng pinagkakatiwalaang input event sa Google Flow, na kinakailangan ng page — tingnan ang [Mabilisang Pagsisimula](#-mabilisang-pagsisimula).

Kumpletong detalye: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Presyo

Ang VEO Automation ay **freemium**:

- **Libre** — isang pang-araw-araw na quota ng pagbuo na nire-reset bawat araw. Mahusay para subukan at para sa magaang paggamit.
- **Pro** — mas mataas o walang limitasyong quota para sa mga power user na nagpapatakbo ng malalaking batch.

Mag-sign in sa loob ng side panel para makita ang iyong kasalukuyang quota. Pamahalaan ang iyong plano sa [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Mga Link

- **I-install:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=fil)
- **Website:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Paunawa: Ang VEO Automation ay isang independyenteng proyekto at **hindi** kaakibat, inendorso, o konektado sa Google o sa Google Flow team. Ang "VEO", "Nano Banana", "Google Flow", at "Google" ay mga trademark ng Google LLC. Ang paggamit ng tool na ito ay sasailalim sa terms of service ng Google._
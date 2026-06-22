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

[![在 Chrome 線上應用程式商店下載](https://img.shields.io/badge/⬇_安裝-Chrome_線上應用程式商店-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=zh-TW)
[![官方網站](https://img.shields.io/badge/🌐_官方網站-前往-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation —— Google Flow 批次自動化，批次生成 VEO 3 影片與 Nano Banana 圖片

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** 是一款把 [Google Flow](https://labs.google/fx/tools/flow) 變成「批次生成工作室」的 Chrome 擴充功能。把上百條 prompt 丟進佇列，批次生成 **VEO 3** 影片和 **Nano Banana** 圖片，每個成果都自動下載到本機——再也不用守著電腦一條一條地點。

**本指南涵蓋的關鍵字：** Google Flow 自動化 · VEO 自動化（VEO automation）· VEO 3 批次生成 · Nano Banana 批次圖片產生器 · 批次 AI 影片產生器（bulk AI video generator）· 自動下載 VEO 影片 · Google Flow Chrome 擴充功能。

---

## 📑 目錄

- [為什麼選 VEO Automation](#-為什麼選-veo-automation)
- [核心功能](#-核心功能)
- [安裝方法](#-安裝方法)
- [快速上手](#-快速上手)
- [生成模式](#-生成模式)
- [設定項說明](#-設定項說明)
- [技巧與最佳實務](#-技巧與最佳實務)
- [疑難排解](#-疑難排解)
- [常見問題](#-常見問題)
- [隱私權與權限](#-隱私權與權限)
- [定價](#-定價)

---

## 🚀 為什麼選 VEO Automation

Google Flow 很強大，但官方介面逼你**一次只能跑一條 prompt**、**一次只能下載一個檔案**。如果你是大量產出內容的人——短影音、行銷素材、分鏡腳本、產品照——這套手動流程就是瓶頸。

VEO Automation 把瓶頸拿掉：

- **貼上清單，人就可以走開。** 丟進數十甚至上百條 prompt，擴充功能會依序處理，失敗自動重試，期間你可以去做別的事。
- **VEO 3 影片*和* Nano Banana 圖片，一個工具搞定。** 多數自動化工具只碰影片。這款從同一個側邊欄就能批次處理 Google Flow 的影片模型和 Nano Banana 圖片模型。
- **檔案自動落到硬碟。** 每支完成的影片和圖片都會重新命名並存到專屬的專案資料夾——免去一個個右鍵另存的折磨。

如果你在找 *Google Flow 批次工具*、*VEO 3 批量產生器*，或是想*自動下載 Nano Banana 圖片*，這就是為此打造的。

---

## ✨ 核心功能

| 功能 | 作用 |
| --- | --- |
| 🚀 **批次佇列** | 把無上限的 prompt 加進等待清單；任務一個接一個自動執行。 |
| 📝 **文字轉影片（VEO 3）** | 貼上 prompt，或上傳含數百行的 `.txt` 檔，大量生產影片。 |
| 🖼️ **圖片轉影片（VEO 3）** | 用起始影格／結束影格控制，讓靜態圖片動起來。 |
| 🎨 **文字轉圖片（Nano Banana）** | 從文字描述批次生成圖片。 |
| 🔄 **圖片轉圖片（Nano Banana）** | 大量轉換或編輯參考圖片。 |
| 💾 **自動下載** | 立即把完成的影片和圖片存到你的電腦，依專案資料夾分類整理。 |
| 🔁 **自動重試** | 網路卡頓或 Google 端「建立失敗」？它會等待並自動重試。 |
| 🔗 **片段串接（concat）** | 把 8 秒的片段縫合成更長的連續影片。 |
| ⚙️ **深度自訂** | 自選模型、長寬比（16:9／9:16／1:1）、每條 prompt 的輸出數（1–4）、並行數，以及每條 prompt 的延遲。 |
| 🌍 **7 種語言** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский。 |

---

## 📥 安裝方法

### Chrome 線上應用程式商店（建議）

1. 在 Chrome 線上應用程式商店開啟 [**VEO Automation 商店頁面**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=zh-TW)。
2. 點 **加到 Chrome** → **新增擴充功能**。
3. 釘選擴充功能：點 Chrome 工具列上的拼圖圖示，再點 **VEO Automation** 旁邊的釘選圖示，下次就能一鍵開啟。

> **相容性：** Chrome 137+（以及 Edge、Brave 等以 Chromium 為基礎的瀏覽器）。擴充功能會以**側邊欄**的形式開在 Google Flow 旁邊。

---

## ⚡ 快速上手

1. **開啟 Google Flow。** 前往 [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) 並開啟（或建立）一個專案。擴充功能只在 Flow 的專案頁面上才會啟用。
2. **開啟側邊欄。** 點 VEO Automation 圖示。登入以解鎖你的每日額度。
3. **選一種模式。** 從五種生成模式（見下）中擇一。
4. **加入你的 prompt。** 直接輸入，或上傳 `.txt` 檔。
5. **點 Run。** 看著佇列逐一處理每個任務、遇錯重試，並自動下載成果。

> ℹ️ **關於「偵錯中」橫幅的提醒。** 擴充功能執行時，Chrome 會在頂端顯示一條 *「… 正在進行偵錯」* 的列。這是必要的：Google Flow 只接受真實、受信任的使用者輸入，所以擴充功能會透過 Chrome 官方的偵錯介面來操作頁面。這不是惡意程式——這是可靠自動化的代價。批次執行期間請勿關閉該橫幅。

---

## 🎛️ 生成模式

### 1. 文字轉影片 —— VEO 3

直接從文字大量生產影片。

1. 選擇 **文字轉影片**。
2. 在方框中輸入 prompt（每條 prompt 之間以**空白行**分隔），**或**點 **上傳 .txt** 匯入 prompt 清單。
3. 設定時長（單一 8 秒片段，或用 **Concat** 串接成更長的影片）。
4. 點 **Run**。

**範例 prompt 清單：**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. 圖片轉影片 —— VEO 3

讓靜態影格活起來。

1. 選擇 **圖片轉影片**。
2. 點 **選擇圖片**（支援多選），並可依名稱、日期或自訂順序拖曳排序。
3. 為每張圖片寫一條 prompt（以空白行分隔）。
4. 選擇時長，再點 **Run**。

> **小技巧：** 用起始影格＋結束影格來控制動態的開頭與結尾。可在「設定」中設定每條 prompt 配 1–2 張圖片。

### 3. 文字轉圖片 —— Nano Banana

從描述批次生成圖片。

1. 選擇 **文字轉圖片**。
2. 輸入詳細的圖片 prompt（以空白行分隔）。
3. 在「設定」中設定長寬比與圖片品質。
4. **Run** —— 每張圖片都會以你選的解析度（1K／2K／4K）自動下載。

### 4. 圖片轉圖片 —— Nano Banana

大量編輯或重新風格化參考圖片。

1. 選擇 **圖片轉圖片**。
2. 上傳來源圖片。
3. 寫轉換 prompt（例如 *「same character, cyberpunk outfit, rooftop at night」*）。
4. **Run** 即可根據你的參考圖生成變體。

> **依檔名自動配對角色（選用）：** 把參考圖命名為 `dog.png`、`cat.png`、`duck.png`。一條提到 *「dog playing with cat」* 的 prompt 會自動帶入 `dog.png` 和 `cat.png`。非常適合在一個系列中維持角色一致。

### 5. 佇列管理

- 在 **Prompt 佇列** 中查看每一個待處理的任務。
- **移除** 不再需要的任務，或 **停止** 執行中的批次。
- 即時追蹤每條 prompt 的進度。

---

## ⚙️ 設定項說明

開啟 **設定** 分頁來調整行為。

**一般**
- **預設模式** —— 每次開啟面板時自動選取。
- **預設長寬比** —— 16:9、9:16 或 1:1。
- **每條 prompt 的輸出數** —— 每條 prompt 生成 1–4 支影片／圖片。
- **並行 prompt 數** —— 同時執行 1–6 條 prompt。
- **prompt 延遲** —— 每條 prompt 之間等待 0–300 秒，以減輕伺服器負載。

**模型**
- **影片模型** —— 選擇你的 VEO 模型（例如 VEO 3／VEO 3 Fast）。
- **圖片模型** —— 文字轉圖片與圖片轉圖片皆用 Nano Banana。

**下載**
- **影片品質** —— 720p、1080p，或關閉。
- **圖片品質** —— 1K、2K、4K，或關閉。
- 檔案存到 Chrome 的「下載」資料夾，每個專案一個子資料夾。

**進階**
- **最大重試次數** —— 失敗時嘗試 1–20 次。
- **預設影片影格** —— 8 秒或 Concat。
- **每條 prompt 的最大圖片數** —— 依模式分別設定。
- **語言** —— 在 7 種語言之間切換介面。

---

## 💡 技巧與最佳實務

**撰寫 prompt**
- 對主體、風格、運鏡與光線寫得具體一些。
- 在 Google Flow 上，英文 prompt 通常最穩定。
- 以單一空白行分隔各條 prompt。

**吞吐量 vs. 穩定度**
- 離峰時段：約 3 條並行 prompt 效果不錯。
- 尖峰時段：降到 2 條並把延遲拉高到約 30 秒——「建立失敗」的錯誤會變少。
- 並行越多＝越快但越不穩；依需求自行調整。

**管理素材**
- 把參考圖命名清楚，自動配對才會生效。
- 盡量使用 PNG／JPG／GIF，每張最好在 10 MB 以下。

**可靠度**
- 整夜無人看管的批次，請開啟 **自動重試**。
- 延遲越高＝伺服器負載越輕＝失敗越少。

---

## 🔧 疑難排解

| 症狀 | 原因與解法 |
| --- | --- |
| **擴充功能毫無反應** | 你必須在 Google Flow 的**專案**頁面上。確認擴充功能已啟用、重新整理，再重新開啟面板。 |
| **「無法建立影片」** | Google Flow 暫時過載了。別擔心——擴充功能會等待並每隔約 30 秒重試一次，直到有空檔。 |
| **影片／圖片無法下載** | 在 Chrome：**設定 → 下載 → 關閉** *「下載每個檔案前先詢問儲存位置」*。然後在「設定」中重新檢查下載品質。 |
| **「政策錯誤」** | 你的 prompt 或圖片觸發了 Google 的內容政策。工具會跳過該任務並自動處理下一個。 |
| **生成一直失敗** | 檢查網路連線、確認 prompt 是否有效、調高最大重試次數，並查看瀏覽器主控台尋找線索。 |
| **頁面自己縮小了** | 這是故意的——工具會調整縮放，以便精準定位按鈕。批次執行期間請勿手動更改縮放。 |
| **「正在進行偵錯」橫幅不消失** | 執行期間屬正常現象（見「快速上手」）。批次完成或你停止後就會消失。 |

---

## ❓ 常見問題

**VEO Automation 跟 Google 有關係嗎？**
沒有。它是一款獨立的第三方工具，用來自動化操作公開的 Google Flow 網頁應用程式。它與 Google 沒有任何隸屬、背書或關聯關係。

**Nano Banana 是什麼？**
Nano Banana 是 Google Flow 提供的圖片模型。VEO Automation 讓你能在同一個佇列中，與 VEO 3 影片一起批次生成並自動下載 Nano Banana 圖片。

**真的能一次生成上百支影片嗎？**
可以。上傳一個含 prompt 的 `.txt` 檔（或貼上一長串清單），佇列就會逐一處理並自動重試。實際吞吐量取決於 Google Flow 的負載，以及你的並行／延遲設定。

**它適用於直式短影音嗎？**
適用——把長寬比設成 **9:16** 給 TikTok／Reels／Shorts，**16:9** 給 YouTube，或 **1:1** 做正方形。

**我的檔案會存到哪裡？**
存到你的 Chrome「下載」資料夾，依每個專案分到一個子資料夾，並自動重新命名，方便整理。

**我需要 API 金鑰嗎？**
不需要。它操作的是你自己在瀏覽器中已登入的 Google Flow 工作階段——不需要另外的 API 金鑰或開發者帳號。

**我的資料會被傳到哪裡去嗎？**
你的 prompt、圖片和影片都在你的瀏覽器中於 Google Flow 上處理。擴充功能只在本機儲存設定。詳見 [隱私權與權限](#-隱私權與權限)。

**支援哪些瀏覽器？**
Chrome 137+ 以及以 Chromium 為基礎的瀏覽器（Edge、Brave）。需要側邊欄功能。

---

## 🔒 隱私權與權限

- **在你的瀏覽器中執行。** 自動化作業發生在你自己的 Google Flow 工作階段上。
- **最少量資料。** 設定儲存在 Chrome 本機儲存空間中。擴充功能不會販售或蒐集你的創作內容。
- **權限範圍受限。** 主機存取權僅限於 `labs.google/*`（用來自動化 Flow）以及擴充功能自有的後端（用於登入與額度）。
- **debugger 權限** 僅用於向 Google Flow 傳送受信任的輸入事件，這是該頁面所要求的——見 [快速上手](#-快速上手)。

完整細節：[https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 定價

VEO Automation 採 **freemium（免費增值）** 模式：

- **免費版** —— 每日重置的生成額度。適合試用與輕度使用。
- **Pro 版** —— 為跑大型批次的重度使用者提供更高或無上限的額度。

在側邊欄中登入即可查看你目前的額度。在 [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension) 管理你的方案。

---

## 🌐 連結

- **安裝：** [Chrome 線上應用程式商店](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=zh-TW)
- **官方網站：** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow：** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_免責聲明：VEO Automation 是一個獨立專案，與 Google 或 Google Flow 團隊**並無**任何隸屬、背書或關聯關係。「VEO」、「Nano Banana」、「Google Flow」與「Google」均為 Google LLC 的商標。使用本工具須遵守 Google 的服務條款。_

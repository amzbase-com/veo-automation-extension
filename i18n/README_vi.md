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

[![Cài đặt trên Chrome Web Store](https://img.shields.io/badge/⬇_Cài_đặt-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=vi)
[![Website](https://img.shields.io/badge/🌐_Website-Truy_cập-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Tự động hóa Google Flow hàng loạt cho video VEO 3 & hình ảnh Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** là tiện ích mở rộng Chrome biến [Google Flow](https://labs.google/fx/tools/flow) thành một xưởng tạo nội dung hàng loạt. Xếp hàng trăm prompt vào hàng đợi, tạo video **VEO 3** và hình ảnh **Nano Banana** với số lượng lớn, và tự động tải về mọi kết quả — không còn phải canh chừng từng prompt một.

**Các từ khóa hướng dẫn này bao quát:** tự động hóa Google Flow · tự động hóa VEO · tạo VEO 3 hàng loạt · trình tạo hình ảnh Nano Banana hàng loạt · trình tạo video AI số lượng lớn · tự động tải video VEO · tiện ích mở rộng Chrome cho Google Flow.

---

## 📑 Mục lục

- [Tại sao chọn VEO Automation](#-tại-sao-chọn-veo-automation)
- [Tính năng chính](#-tính-năng-chính)
- [Cài đặt](#-cài-đặt)
- [Bắt đầu nhanh](#-bắt-đầu-nhanh)
- [Các chế độ tạo nội dung](#️-các-chế-độ-tạo-nội-dung)
- [Tham khảo cài đặt](#️-tham-khảo-cài-đặt)
- [Mẹo & Thực hành tốt nhất](#-mẹo--thực-hành-tốt-nhất)
- [Khắc phục sự cố](#-khắc-phục-sự-cố)
- [Câu hỏi thường gặp](#-câu-hỏi-thường-gặp)
- [Quyền riêng tư & Quyền hạn](#-quyền-riêng-tư--quyền-hạn)
- [Giá cả](#-giá-cả)

---

## 🚀 Tại sao chọn VEO Automation

Google Flow rất mạnh mẽ, nhưng giao diện chính thức buộc bạn phải chạy **từng prompt một** và tải về **từng tệp một**. Nếu bạn sản xuất nội dung ở quy mô lớn — video ngắn, sáng tạo tiếp thị, storyboard, ảnh sản phẩm — vòng lặp thủ công đó chính là nút thắt cổ chai.

VEO Automation loại bỏ điều đó:

- **Dán danh sách, rồi đi làm việc khác.** Đưa vào hàng chục hoặc hàng trăm prompt và tiện ích sẽ xử lý chúng tuần tự, có thử lại, trong khi bạn làm việc khác.
- **Video VEO 3 *và* hình ảnh Nano Banana trong một công cụ.** Hầu hết các công cụ tự động hóa chỉ xử lý video. Công cụ này xử lý hàng loạt cả các mô hình video của Google Flow lẫn mô hình hình ảnh Nano Banana từ một bảng điều khiển bên duy nhất.
- **Tệp tự động lưu vào ổ đĩa.** Mỗi video và hình ảnh hoàn thành đều được đổi tên và lưu vào thư mục riêng theo từng dự án — không còn phải chuột-phải-lưu liên tục.

Nếu bạn từng tìm kiếm một *công cụ Google Flow hàng loạt*, một *trình tạo VEO 3 số lượng lớn*, hay một cách để *tự động tải hình ảnh Nano Banana*, thì đây chính là thứ được xây dựng cho điều đó.

---

## ✨ Tính năng chính

| Tính năng | Công dụng |
| --- | --- |
| 🚀 **Hàng đợi hàng loạt** | Thêm không giới hạn prompt vào danh sách chờ; các tác vụ chạy lần lượt, tự động. |
| 📝 **Văn bản thành Video (VEO 3)** | Dán prompt hoặc tải lên tệp `.txt` với hàng trăm dòng để sản xuất video hàng loạt. |
| 🖼️ **Hình ảnh thành Video (VEO 3)** | Làm sống động ảnh tĩnh bằng điều khiển khung đầu / khung cuối. |
| 🎨 **Văn bản thành Hình ảnh (Nano Banana)** | Tạo hình ảnh từ mô tả văn bản với số lượng lớn. |
| 🔄 **Hình ảnh thành Hình ảnh (Nano Banana)** | Biến đổi hoặc chỉnh sửa hình ảnh tham chiếu ở quy mô lớn. |
| 💾 **Tự động tải về** | Lưu ngay video và hình ảnh hoàn thành vào máy của bạn, sắp xếp theo thư mục dự án. |
| 🔁 **Tự động thử lại** | Mạng trục trặc hay "tạo thất bại" bên phía Google? Nó chờ và tự động thử lại. |
| 🔗 **Nối clip (concat)** | Ghép các đoạn 8 giây thành video liên tục dài hơn. |
| ⚙️ **Tùy chỉnh sâu** | Chọn mô hình, tỷ lệ khung hình (16:9 / 9:16 / 1:1), số kết quả mỗi prompt (1–4), số lượng chạy đồng thời, và độ trễ giữa các prompt. |
| 🌍 **7 ngôn ngữ** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Cài đặt

### Chrome Web Store (khuyến nghị)

1. Mở [**trang VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=vi) trên Chrome Web Store.
2. Nhấp **Thêm vào Chrome** → **Thêm tiện ích**.
3. Ghim tiện ích: nhấp vào biểu tượng mảnh ghép trên thanh công cụ của Chrome, rồi nhấp vào ghim cạnh **VEO Automation**, để lần sau chỉ cần một cú nhấp là dùng được.

> **Khả năng tương thích:** Chrome 137+ (và các trình duyệt dựa trên Chromium như Edge và Brave). Tiện ích mở ra dưới dạng **bảng điều khiển bên** cạnh Google Flow.

---

## ⚡ Bắt đầu nhanh

1. **Mở Google Flow.** Truy cập [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) và mở (hoặc tạo) một dự án. Tiện ích chỉ kích hoạt trên các trang dự án Flow.
2. **Mở bảng điều khiển bên.** Nhấp vào biểu tượng VEO Automation. Đăng nhập để mở khóa hạn mức hằng ngày của bạn.
3. **Chọn một chế độ.** Chọn một trong năm chế độ tạo nội dung (bên dưới).
4. **Thêm prompt của bạn.** Gõ vào, hoặc tải lên tệp `.txt`.
5. **Nhấp Chạy.** Theo dõi hàng đợi xử lý từng tác vụ, thử lại khi lỗi, và tự động tải về kết quả.

> ℹ️ **Lưu ý về thanh "gỡ lỗi".** Trong khi tiện ích chạy, Chrome hiển thị một thanh *"… đang được gỡ lỗi"* ở phía trên. Điều này là bắt buộc: Google Flow chỉ chấp nhận đầu vào thực sự, đáng tin cậy từ người dùng, nên tiện ích điều khiển trang qua giao diện gỡ lỗi chính thức của Chrome. Đây không phải phần mềm độc hại — đó là cái giá cho việc tự động hóa đáng tin cậy. Đừng đóng thanh này trong khi một lô đang chạy.

---

## 🎛️ Các chế độ tạo nội dung

### 1. Văn bản thành Video — VEO 3

Sản xuất video hàng loạt trực tiếp từ văn bản.

1. Chọn **Văn bản thành Video**.
2. Nhập prompt vào ô (phân tách mỗi prompt bằng một **dòng trống**) **hoặc** nhấp **Tải lên .txt** để nhập danh sách prompt.
3. Đặt thời lượng (clip 8 giây đơn lẻ, hoặc **Concat** cho video nối dài hơn).
4. Nhấp **Chạy**.

**Ví dụ danh sách prompt:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Hình ảnh thành Video — VEO 3

Thổi hồn vào các khung hình tĩnh.

1. Chọn **Hình ảnh thành Video**.
2. Nhấp **Chọn hình ảnh** (hỗ trợ chọn nhiều) và kéo để sắp xếp lại theo tên, ngày, hoặc thứ tự tùy chỉnh.
3. Viết một prompt cho mỗi hình ảnh (phân tách bằng dòng trống).
4. Chọn thời lượng, rồi **Chạy**.

> **Mẹo:** Dùng khung đầu + khung cuối để kiểm soát chuyển động bắt đầu và kết thúc như thế nào. Cấu hình 1–2 hình ảnh mỗi prompt trong phần Cài đặt.

### 3. Văn bản thành Hình ảnh — Nano Banana

Tạo hình ảnh từ mô tả, với số lượng lớn.

1. Chọn **Văn bản thành Hình ảnh**.
2. Nhập các prompt hình ảnh chi tiết (phân tách bằng dòng trống).
3. Đặt tỷ lệ khung hình và chất lượng hình ảnh trong phần Cài đặt.
4. **Chạy** — mỗi hình ảnh tự động tải về ở độ phân giải bạn đã chọn (1K / 2K / 4K).

### 4. Hình ảnh thành Hình ảnh — Nano Banana

Chỉnh sửa hoặc đổi phong cách hình ảnh tham chiếu ở quy mô lớn.

1. Chọn **Hình ảnh thành Hình ảnh**.
2. Tải lên hình ảnh nguồn.
3. Viết các prompt biến đổi (ví dụ *"cùng nhân vật, trang phục cyberpunk, sân thượng ban đêm"*).
4. **Chạy** để tạo các biến thể dựa trên hình ảnh tham chiếu của bạn.

> **Tự động khớp nhân vật theo tên tệp (tùy chọn):** đặt tên các hình ảnh tham chiếu là `dog.png`, `cat.png`, `duck.png`. Một prompt nhắc đến *"dog playing with cat"* sẽ tự động kéo `dog.png` và `cat.png` vào. Hoàn hảo để giữ nhân vật nhất quán xuyên suốt một loạt nội dung.

### 5. Quản lý hàng đợi

- Xem mọi tác vụ đang chờ trong **Hàng đợi Prompt**.
- **Xóa** các tác vụ bạn không còn cần, hoặc **Dừng** một lô đang chạy.
- Theo dõi tiến độ theo thời gian thực cho từng prompt.

---

## ⚙️ Tham khảo cài đặt

Mở tab **Cài đặt** để tinh chỉnh hành vi.

**Chung**
- **Chế độ mặc định** — được tự động chọn mỗi khi bạn mở bảng điều khiển.
- **Tỷ lệ khung hình mặc định** — 16:9, 9:16, hoặc 1:1.
- **Số kết quả mỗi prompt** — 1–4 video/hình ảnh mỗi prompt.
- **Số prompt đồng thời** — chạy 1–6 prompt cùng một lúc.
- **Độ trễ prompt** — chờ 0–300 giây giữa các prompt để giảm tải cho máy chủ.

**Mô hình**
- **Mô hình video** — chọn mô hình VEO của bạn (ví dụ VEO 3 / VEO 3 Fast).
- **Mô hình hình ảnh** — Nano Banana cho văn bản thành hình ảnh và hình ảnh thành hình ảnh.

**Tải về**
- **Chất lượng video** — 720p, 1080p, hoặc tắt.
- **Chất lượng hình ảnh** — 1K, 2K, 4K, hoặc tắt.
- Tệp lưu vào thư mục Tải về của Chrome, mỗi dự án một thư mục con.

**Nâng cao**
- **Số lần thử lại tối đa** — 1–20 lần khi thất bại.
- **Khung video mặc định** — 8 giây hoặc Concat.
- **Số hình ảnh tối đa mỗi prompt** — đặt theo từng chế độ.
- **Ngôn ngữ** — chuyển giao diện giữa 7 ngôn ngữ.

---

## 💡 Mẹo & Thực hành tốt nhất

**Viết prompt**
- Hãy cụ thể về chủ thể, phong cách, chuyển động máy quay, và ánh sáng.
- Prompt tiếng Anh thường đáng tin cậy nhất trên Google Flow.
- Phân tách các prompt bằng một dòng trống duy nhất.

**Thông lượng và độ ổn định**
- Giờ thấp điểm: ~3 prompt đồng thời hoạt động tốt.
- Giờ cao điểm: giảm xuống 2 và tăng độ trễ lên ~30 giây — ít lỗi "tạo thất bại" hơn.
- Càng nhiều đồng thời = càng nhanh nhưng kém ổn định hơn; điều chỉnh theo ý bạn.

**Quản lý tài nguyên**
- Đặt tên hình ảnh tham chiếu rõ ràng để việc tự động khớp hoạt động.
- Dùng PNG / JPG / GIF, lý tưởng là dưới 10 MB mỗi tệp.

**Độ tin cậy**
- Bật **Tự động thử lại** cho các lô chạy không giám sát qua đêm.
- Độ trễ cao hơn = tải máy chủ nhẹ hơn = ít thất bại hơn.

---

## 🔧 Khắc phục sự cố

| Triệu chứng | Nguyên nhân & cách khắc phục |
| --- | --- |
| **Tiện ích không làm gì cả** | Bạn phải ở trên trang **dự án** Google Flow. Xác nhận tiện ích đã được bật, làm mới, và mở lại bảng điều khiển. |
| **"Không thể tạo video"** | Google Flow tạm thời quá tải. Đừng lo — tiện ích chờ và thử lại mỗi ~30 giây cho đến khi có chỗ trống. |
| **Video/hình ảnh không tải về** | Trong Chrome: **Cài đặt → Tải về → tắt** *"Hỏi nơi lưu mỗi tệp trước khi tải về."* Sau đó kiểm tra lại chất lượng tải về trong phần Cài đặt. |
| **"Lỗi chính sách"** | Prompt hoặc hình ảnh của bạn đã vi phạm chính sách nội dung của Google. Công cụ bỏ qua tác vụ đó và tự động chuyển sang tác vụ tiếp theo. |
| **Việc tạo cứ liên tục thất bại** | Kiểm tra kết nối, xác minh prompt hợp lệ, tăng Số lần thử lại tối đa, và xem bảng điều khiển (console) của trình duyệt để tìm manh mối. |
| **Trang tự thu nhỏ** | Cố ý — công cụ điều chỉnh mức thu phóng để có thể định vị các nút chính xác. Đừng tự thay đổi mức thu phóng trong khi một lô đang chạy. |
| **Thanh "đang được gỡ lỗi" không biến mất** | Là điều bình thường khi đang chạy (xem Bắt đầu nhanh). Nó biến mất khi lô hoàn thành hoặc bạn dừng nó. |

---

## ❓ Câu hỏi thường gặp

**VEO Automation có liên kết với Google không?**
Không. Đây là một công cụ độc lập của bên thứ ba tự động hóa ứng dụng web công khai Google Flow. Nó không liên kết, không được chứng thực, và không có kết nối với Google.

**Nano Banana là gì?**
Nano Banana là mô hình hình ảnh có sẵn thông qua Google Flow. VEO Automation cho phép bạn tạo hàng loạt và tự động tải về hình ảnh Nano Banana cùng với video VEO 3 của bạn — từ cùng một hàng đợi.

**Tôi có thực sự tạo được hàng trăm video cùng lúc không?**
Có. Tải lên tệp `.txt` chứa các prompt (hoặc dán một danh sách dài) và hàng đợi sẽ xử lý chúng từng cái một với việc tự động thử lại. Thông lượng thực tế phụ thuộc vào tải của Google Flow cùng các thiết lập đồng thời/độ trễ của bạn.

**Nó có dùng được cho video dọc dạng ngắn không?**
Có — đặt tỷ lệ khung hình thành **9:16** cho TikTok / Reels / Shorts, **16:9** cho YouTube, hoặc **1:1** cho hình vuông.

**Tệp của tôi lưu vào đâu?**
Vào thư mục Tải về của Chrome, sắp xếp thành một thư mục con cho mỗi dự án, được đổi tên tự động để dễ phân loại.

**Tôi có cần khóa API không?**
Không. Nó điều khiển phiên Google Flow đã đăng nhập của chính bạn trong trình duyệt — không cần khóa API riêng hay tài khoản nhà phát triển.

**Dữ liệu của tôi có bị gửi đi đâu không?**
Prompt, hình ảnh, và video của bạn được xử lý trong trình duyệt của bạn trên Google Flow. Tiện ích lưu các thiết lập cục bộ. Xem [Quyền riêng tư & Quyền hạn](#-quyền-riêng-tư--quyền-hạn).

**Những trình duyệt nào được hỗ trợ?**
Chrome 137+ và các trình duyệt dựa trên Chromium (Edge, Brave). Cần có bảng điều khiển bên.

---

## 🔒 Quyền riêng tư & Quyền hạn

- **Chạy trong trình duyệt của bạn.** Việc tự động hóa diễn ra trên phiên Google Flow của chính bạn.
- **Dữ liệu tối thiểu.** Các thiết lập được lưu trong bộ nhớ cục bộ của Chrome. Tiện ích không bán hay thu thập nội dung sáng tạo của bạn.
- **Quyền giới hạn phạm vi.** Quyền truy cập host chỉ giới hạn ở `labs.google/*` (để tự động hóa Flow) và backend riêng của tiện ích (cho đăng nhập và hạn mức).
- **Quyền debugger** chỉ được dùng để gửi sự kiện đầu vào đáng tin cậy đến Google Flow, điều mà trang yêu cầu — xem [Bắt đầu nhanh](#-bắt-đầu-nhanh).

Chi tiết đầy đủ: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Giá cả

VEO Automation theo mô hình **freemium**:

- **Miễn phí** — một hạn mức tạo nội dung hằng ngày được đặt lại mỗi ngày. Tuyệt vời để dùng thử và sử dụng nhẹ nhàng.
- **Pro** — hạn mức cao hơn hoặc không giới hạn cho người dùng chuyên sâu chạy các lô lớn.

Đăng nhập trong bảng điều khiển bên để xem hạn mức hiện tại của bạn. Quản lý gói của bạn tại [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Liên kết

- **Cài đặt:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=vi)
- **Website:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Tuyên bố miễn trừ trách nhiệm: VEO Automation là một dự án độc lập và **không** liên kết, không được chứng thực, và không có kết nối với Google hay nhóm Google Flow. "VEO", "Nano Banana", "Google Flow", và "Google" là thương hiệu của Google LLC. Việc sử dụng công cụ này tuân theo điều khoản dịch vụ của Google._

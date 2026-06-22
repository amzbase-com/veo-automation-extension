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

[![Pasang dari Chrome Web Store](https://img.shields.io/badge/⬇_Pasang-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=id)
[![Situs Web](https://img.shields.io/badge/🌐_Situs_Web-Kunjungi-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Otomatisasi Batch Google Flow untuk Video VEO 3 & Gambar Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** adalah ekstensi Chrome yang mengubah [Google Flow](https://labs.google/fx/tools/flow) menjadi studio pembuatan batch. Antrekan ratusan prompt, hasilkan video **VEO 3** dan gambar **Nano Banana** secara massal, dan unduh otomatis setiap hasil — tidak perlu lagi menunggui satu prompt setiap saat.

**Kata kunci yang dibahas panduan ini:** otomatisasi Google Flow · otomatisasi VEO · pembuatan batch VEO 3 · generator gambar batch Nano Banana · generator video AI massal · unduh otomatis video VEO · ekstensi Chrome Google Flow.

---

## 📑 Daftar Isi

- [Mengapa VEO Automation](#-mengapa-veo-automation)
- [Fitur Utama](#-fitur-utama)
- [Pemasangan](#-pemasangan)
- [Mulai Cepat](#-mulai-cepat)
- [Mode Pembuatan](#️-mode-pembuatan)
- [Referensi Pengaturan](#️-referensi-pengaturan)
- [Tips & Praktik Terbaik](#-tips--praktik-terbaik)
- [Pemecahan Masalah](#-pemecahan-masalah)
- [FAQ](#-faq)
- [Privasi & Izin](#-privasi--izin)
- [Harga](#-harga)

---

## 🚀 Mengapa VEO Automation

Google Flow itu kuat, tetapi antarmuka resminya membuat Anda harus menjalankan **satu prompt setiap saat** dan mengunduh **satu file setiap saat**. Jika Anda memproduksi konten dalam skala besar — video pendek, materi pemasaran, storyboard, foto produk — loop manual itu menjadi penghambat.

VEO Automation menghilangkannya:

- **Tempel daftar, lalu tinggalkan.** Masukkan puluhan atau ratusan prompt, dan ekstensi memprosesnya secara berurutan, dengan percobaan ulang, sementara Anda mengerjakan hal lain.
- **Video VEO 3 *dan* gambar Nano Banana dalam satu alat.** Sebagian besar otomatisasi hanya menyentuh video. Yang ini membatch baik model video Google Flow maupun model gambar Nano Banana dari satu panel samping.
- **File tersimpan otomatis ke disk.** Setiap video dan gambar yang selesai diubah namanya dan disimpan ke folder per-proyek — tidak ada maraton klik-kanan-simpan.

Jika Anda mencari *alat batch Google Flow*, *generator massal VEO 3*, atau cara untuk *mengunduh otomatis gambar Nano Banana*, ini dibuat persis untuk itu.

---

## ✨ Fitur Utama

| Fitur | Apa fungsinya |
| --- | --- |
| 🚀 **Antrean batch** | Tambahkan prompt tanpa batas ke daftar tunggu; tugas berjalan satu demi satu, secara otomatis. |
| 📝 **Teks-ke-Video (VEO 3)** | Tempel prompt atau unggah file `.txt` dengan ratusan baris untuk memproduksi video secara massal. |
| 🖼️ **Gambar-ke-Video (VEO 3)** | Animasikan gambar diam menggunakan kontrol frame awal / frame akhir. |
| 🎨 **Teks-ke-Gambar (Nano Banana)** | Hasilkan gambar dari deskripsi teks secara massal. |
| 🔄 **Gambar-ke-Gambar (Nano Banana)** | Transformasikan atau edit gambar referensi dalam skala besar. |
| 💾 **Unduh otomatis** | Menyimpan video dan gambar yang selesai ke perangkat Anda secara instan, tertata per folder proyek. |
| 🔁 **Coba ulang otomatis** | Gangguan jaringan atau "pembuatan gagal" di sisi Google? Ia menunggu dan mencoba ulang secara otomatis. |
| 🔗 **Penggabungan klip (concat)** | Sambungkan segmen 8 detik menjadi video yang lebih panjang dan berkelanjutan. |
| ⚙️ **Penyesuaian mendalam** | Pilih model, rasio aspek (16:9 / 9:16 / 1:1), keluaran per prompt (1–4), konkurensi, dan jeda per prompt. |
| 🌍 **7 bahasa** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Pemasangan

### Chrome Web Store (disarankan)

1. Buka [**listing VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=id) di Chrome Web Store.
2. Klik **Tambahkan ke Chrome** → **Tambahkan ekstensi**.
3. Sematkan ekstensi: klik ikon potongan teka-teki di toolbar Chrome, lalu pin di sebelah **VEO Automation**, agar lain kali hanya satu klik saja.

> **Kompatibilitas:** Chrome 137+ (dan browser berbasis Chromium seperti Edge dan Brave). Ekstensi terbuka sebagai **panel samping** di sebelah Google Flow.

---

## ⚡ Mulai Cepat

1. **Buka Google Flow.** Kunjungi [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) dan buka (atau buat) sebuah proyek. Ekstensi hanya aktif di halaman proyek Flow.
2. **Buka panel samping.** Klik ikon VEO Automation. Masuk untuk membuka kuota harian Anda.
3. **Pilih mode.** Pilih salah satu dari lima mode pembuatan (di bawah).
4. **Tambahkan prompt Anda.** Ketik, atau unggah file `.txt`.
5. **Klik Jalankan.** Saksikan antrean memproses setiap tugas, mencoba ulang saat ada kesalahan, dan mengunduh hasil secara otomatis.

> ℹ️ **Perhatikan banner "debugging".** Saat ekstensi berjalan, Chrome menampilkan bilah *"… sedang di-debug"* di bagian atas. Ini diperlukan: Google Flow hanya menerima input pengguna yang asli dan tepercaya, jadi ekstensi mengendalikan halaman melalui antarmuka debugging resmi Chrome. Ini bukan malware — ini harga dari otomatisasi yang andal. Jangan tutup banner saat batch sedang berjalan.

---

## 🎛️ Mode Pembuatan

### 1. Teks-ke-Video — VEO 3

Produksi video secara massal langsung dari teks.

1. Pilih **Teks-ke-Video**.
2. Masukkan prompt di kotak (pisahkan setiap prompt dengan **baris kosong**) **atau** klik **Unggah .txt** untuk mengimpor daftar prompt.
3. Atur durasi (klip 8d tunggal, atau **Concat** untuk video tersambung yang lebih panjang).
4. Klik **Jalankan**.

**Contoh daftar prompt:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Gambar-ke-Video — VEO 3

Hidupkan frame diam.

1. Pilih **Gambar-ke-Video**.
2. Klik **Pilih gambar** (mendukung pilihan ganda) dan seret untuk mengurutkan ulang berdasarkan nama, tanggal, atau urutan khusus.
3. Tulis satu prompt per gambar (dipisahkan baris kosong).
4. Pilih durasi, lalu **Jalankan**.

> **Tips:** Gunakan frame awal + frame akhir untuk mengontrol bagaimana gerakan dimulai dan berakhir. Atur 1–2 gambar per prompt di Pengaturan.

### 3. Teks-ke-Gambar — Nano Banana

Hasilkan gambar dari deskripsi, secara massal.

1. Pilih **Teks-ke-Gambar**.
2. Masukkan prompt gambar yang detail (dipisahkan baris kosong).
3. Atur rasio aspek dan kualitas gambar di Pengaturan.
4. **Jalankan** — setiap gambar terunduh otomatis pada resolusi yang Anda pilih (1K / 2K / 4K).

### 4. Gambar-ke-Gambar — Nano Banana

Edit atau ubah gaya gambar referensi dalam skala besar.

1. Pilih **Gambar-ke-Gambar**.
2. Unggah gambar sumber.
3. Tulis prompt transformasi (mis. *"karakter yang sama, pakaian cyberpunk, atap pada malam hari"*).
4. **Jalankan** untuk menghasilkan variasi berdasarkan referensi Anda.

> **Cocokkan karakter otomatis berdasarkan nama file (opsional):** beri nama referensi Anda `dog.png`, `cat.png`, `duck.png`. Prompt yang menyebut *"dog playing with cat"* otomatis menarik `dog.png` dan `cat.png`. Sempurna untuk menjaga konsistensi karakter di seluruh seri.

### 5. Manajemen Antrean

- Lihat setiap tugas tertunda di **Antrean Prompt**.
- **Hapus** tugas yang tidak lagi Anda perlukan, atau **Hentikan** batch yang sedang berjalan.
- Lacak progres real-time per prompt.

---

## ⚙️ Referensi Pengaturan

Buka tab **Pengaturan** untuk menyetel perilaku.

**Umum**
- **Mode default** — terpilih otomatis setiap kali Anda membuka panel.
- **Rasio aspek default** — 16:9, 9:16, atau 1:1.
- **Keluaran per prompt** — 1–4 video/gambar per prompt.
- **Prompt bersamaan** — jalankan 1–6 prompt pada saat yang sama.
- **Jeda prompt** — tunggu 0–300d antar prompt untuk meringankan beban server.

**Model**
- **Model video** — pilih model VEO Anda (mis. VEO 3 / VEO 3 Fast).
- **Model gambar** — Nano Banana untuk teks-ke-gambar dan gambar-ke-gambar.

**Unduhan**
- **Kualitas video** — 720p, 1080p, atau nonaktif.
- **Kualitas gambar** — 1K, 2K, 4K, atau nonaktif.
- File tersimpan ke folder Unduhan Chrome, satu subfolder per proyek.

**Lanjutan**
- **Maksimal percobaan ulang** — 1–20 upaya saat gagal.
- **Frame video default** — 8d atau Concat.
- **Maksimal gambar per prompt** — atur per mode.
- **Bahasa** — alihkan antarmuka di antara 7 bahasa.

---

## 💡 Tips & Praktik Terbaik

**Menulis prompt**
- Jelaskan subjek, gaya, gerakan kamera, dan pencahayaan secara spesifik.
- Prompt berbahasa Inggris cenderung paling andal di Google Flow.
- Pisahkan prompt dengan satu baris kosong.

**Throughput vs. stabilitas**
- Di luar jam sibuk: ~3 prompt bersamaan bekerja baik.
- Jam sibuk: turunkan ke 2 dan naikkan jeda ke ~30d — lebih sedikit kesalahan "pembuatan gagal".
- Lebih banyak konkurensi = lebih cepat tetapi kurang stabil; setel sesuai selera.

**Mengelola aset**
- Beri nama gambar referensi dengan jelas agar pencocokan otomatis bekerja.
- Tetap gunakan PNG / JPG / GIF, idealnya masing-masing di bawah 10 MB.

**Keandalan**
- Biarkan **Coba ulang otomatis** aktif untuk batch malam hari tanpa pengawasan.
- Jeda lebih tinggi = beban server lebih ringan = lebih sedikit kegagalan.

---

## 🔧 Pemecahan Masalah

| Gejala | Penyebab & solusi |
| --- | --- |
| **Ekstensi tidak melakukan apa-apa** | Anda harus berada di halaman **proyek** Google Flow. Pastikan ekstensi diaktifkan, segarkan, dan buka kembali panel. |
| **"Tidak dapat membuat video"** | Google Flow sementara kelebihan beban. Jangan khawatir — ekstensi menunggu dan mencoba ulang setiap ~30d hingga ada slot yang tersedia. |
| **Video/gambar tidak terunduh** | Di Chrome: **Setelan → Unduhan → matikan** *"Tanyakan tempat menyimpan setiap file sebelum mengunduh."* Lalu periksa kembali kualitas unduhan di Pengaturan. |
| **"Kesalahan kebijakan"** | Prompt atau gambar Anda melanggar kebijakan konten Google. Alat melewati tugas itu dan beralih ke berikutnya secara otomatis. |
| **Pembuatan terus gagal** | Periksa koneksi Anda, verifikasi prompt valid, naikkan Maksimal percobaan ulang, dan tinjau konsol browser untuk petunjuk. |
| **Halaman memperkecil tampilan dengan sendirinya** | Disengaja — alat menyesuaikan zoom agar dapat menemukan tombol dengan tepat. Jangan ubah zoom secara manual saat batch berjalan. |
| **Banner "sedang di-debug" tidak hilang** | Wajar saat berjalan (lihat Mulai Cepat). Banner hilang saat batch selesai atau Anda menghentikannya. |

---

## ❓ FAQ

**Apakah VEO Automation berafiliasi dengan Google?**
Tidak. Ini adalah alat pihak ketiga independen yang mengotomatiskan aplikasi web publik Google Flow. Ia tidak berafiliasi dengan, didukung oleh, atau terhubung dengan Google.

**Apa itu Nano Banana?**
Nano Banana adalah model gambar yang tersedia melalui Google Flow. VEO Automation memungkinkan Anda membatch dan mengunduh otomatis gambar Nano Banana bersama video VEO 3 Anda — dari antrean yang sama.

**Apakah saya benar-benar bisa menghasilkan ratusan video sekaligus?**
Ya. Unggah file `.txt` berisi prompt (atau tempel daftar panjang) dan antrean memprosesnya satu per satu dengan percobaan ulang otomatis. Throughput praktis bergantung pada beban Google Flow dan pengaturan konkurensi/jeda Anda.

**Apakah berfungsi untuk video vertikal pendek?**
Ya — atur rasio aspek ke **9:16** untuk TikTok / Reels / Shorts, **16:9** untuk YouTube, atau **1:1** untuk persegi.

**Ke mana file saya disimpan?**
Ke folder Unduhan Chrome Anda, tertata dalam satu subfolder per proyek, diubah namanya secara otomatis agar mudah disortir.

**Apakah saya butuh kunci API?**
Tidak. Ia mengendalikan sesi Google Flow Anda sendiri yang sudah masuk di browser — tidak perlu kunci API terpisah atau akun developer.

**Apakah data saya dikirim ke mana pun?**
Prompt, gambar, dan video Anda diproses di browser Anda pada Google Flow. Ekstensi menyimpan pengaturan secara lokal. Lihat [Privasi & Izin](#-privasi--izin).

**Browser apa saja yang didukung?**
Chrome 137+ dan browser berbasis Chromium (Edge, Brave). Panel samping diperlukan.

---

## 🔒 Privasi & Izin

- **Berjalan di browser Anda.** Otomatisasi terjadi pada sesi Google Flow Anda sendiri.
- **Data minimal.** Pengaturan disimpan di penyimpanan lokal Chrome. Ekstensi tidak menjual atau memanen konten kreatif Anda.
- **Izin terbatas.** Akses host dibatasi pada `labs.google/*` (untuk mengotomatiskan Flow) dan backend ekstensi sendiri (untuk masuk dan kuota).
- **Izin debugger** digunakan semata-mata untuk mengirim event input tepercaya ke Google Flow, yang dibutuhkan halaman — lihat [Mulai Cepat](#-mulai-cepat).

Detail lengkap: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Harga

VEO Automation bersifat **freemium**:

- **Gratis** — kuota pembuatan harian yang disetel ulang setiap hari. Bagus untuk mencoba dan penggunaan ringan.
- **Pro** — kuota lebih tinggi atau tak terbatas untuk power user yang menjalankan batch besar.

Masuk di dalam panel samping untuk melihat kuota Anda saat ini. Kelola paket Anda di [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Tautan

- **Pasang:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=id)
- **Situs Web:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Penafian: VEO Automation adalah proyek independen dan **tidak** berafiliasi dengan, didukung oleh, atau terhubung dengan Google atau tim Google Flow. "VEO", "Nano Banana", "Google Flow", dan "Google" adalah merek dagang Google LLC. Penggunaan alat ini tunduk pada ketentuan layanan Google._

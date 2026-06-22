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

[![Chrome Web Store'dan İndir](https://img.shields.io/badge/⬇_Yükle-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=tr)
[![Web Sitesi](https://img.shields.io/badge/🌐_Web_Sitesi-Ziyaret_Et-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — VEO 3 Videoları ve Nano Banana Görselleri için Toplu Google Flow Otomasyonu

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation**, [Google Flow](https://labs.google/fx/tools/flow)'u toplu üretim stüdyosuna dönüştüren Chrome uzantısıdır. Yüzlerce istemi kuyruğa alın, **VEO 3** videoları ve **Nano Banana** görselleri toplu olarak üretin ve her sonucu otomatik indirin — artık her seferinde tek bir istemle uğraşmaya son.

**Bu kılavuzun kapsadığı anahtar kelimeler:** Google Flow otomasyonu · VEO otomasyonu · VEO 3 toplu üretim · Nano Banana toplu görsel üretici · toplu yapay zeka video üretici · VEO videolarını otomatik indir · Google Flow Chrome uzantısı.

---

## 📑 İçindekiler

- [Neden VEO Automation](#-neden-veo-automation)
- [Temel Özellikler](#-temel-özellikler)
- [Kurulum](#-kurulum)
- [Hızlı Başlangıç](#-hızlı-başlangıç)
- [Üretim Modları](#-üretim-modları)
- [Ayarlar Referansı](#️-ayarlar-referansı)
- [İpuçları ve En İyi Uygulamalar](#-ipuçları-ve-en-iyi-uygulamalar)
- [Sorun Giderme](#-sorun-giderme)
- [SSS](#-sss)
- [Gizlilik ve İzinler](#-gizlilik-ve-izinler)
- [Fiyatlandırma](#-fiyatlandırma)

---

## 🚀 Neden VEO Automation

Google Flow güçlüdür, ancak resmi arayüz sizi **her seferinde tek bir istemi** çalıştırmaya ve **her seferinde tek bir dosyayı** indirmeye zorlar. İçeriği büyük ölçekte üretiyorsanız — kısa formatlı video, pazarlama kreatifleri, storyboard'lar, ürün çekimleri — bu manuel döngü darboğaza dönüşür.

VEO Automation bunu ortadan kaldırır:

- **Bir liste yapıştırın, uzaklaşın.** Onlarca veya yüzlerce istemi bırakın; uzantı, siz başka bir şeyle uğraşırken bunları yeniden denemelerle birlikte sırayla işler.
- **VEO 3 video *ve* Nano Banana görselleri tek bir araçta.** Çoğu otomasyon yalnızca videoya dokunur. Bu araç, hem Google Flow video modellerini hem de Nano Banana görsel modelini tek bir yan panelden toplu işler.
- **Dosyalar otomatik olarak diske iner.** Biten her video ve görsel yeniden adlandırılır ve proje başına bir klasöre kaydedilir — sağ tıkla-kaydet maratonuna son.

Eğer bir *Google Flow toplu aracı*, bir *VEO 3 toplu üretici* veya *Nano Banana görsellerini otomatik indirmek* için bir yol aradıysanız, bu tam olarak bunun için yapıldı.

---

## ✨ Temel Özellikler

| Özellik | Ne işe yarar |
| --- | --- |
| 🚀 **Toplu kuyruk** | Bir bekleme listesine sınırsız istem ekleyin; görevler otomatik olarak birbiri ardına çalışır. |
| 📝 **Metinden Videoya (VEO 3)** | İstemleri yapıştırın veya videoları kitlesel üretmek için yüzlerce satırlık bir `.txt` dosyası yükleyin. |
| 🖼️ **Görselden Videoya (VEO 3)** | Başlangıç karesi / bitiş karesi kontrolü kullanarak sabit görselleri canlandırın. |
| 🎨 **Metinden Görsele (Nano Banana)** | Metin açıklamalarından toplu olarak görsel üretin. |
| 🔄 **Görselden Görsele (Nano Banana)** | Referans görselleri büyük ölçekte dönüştürün veya düzenleyin. |
| 💾 **Otomatik indirme** | Biten videoları ve görselleri anında, proje klasörüne göre düzenleyerek makinenize kaydeder. |
| 🔁 **Otomatik yeniden deneme** | Ağ kesintisi mi yoksa Google tarafında "oluşturma başarısız" mı? Bekler ve otomatik olarak yeniden dener. |
| 🔗 **Klip zincirleme (concat)** | 8 saniyelik bölümleri daha uzun, kesintisiz videolara birleştirin. |
| ⚙️ **Derin özelleştirme** | Model, en boy oranı (16:9 / 9:16 / 1:1), istem başına çıktı (1–4), eşzamanlılık ve istem başına gecikme seçin. |
| 🌍 **7 dil** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Kurulum

### Chrome Web Store (önerilen)

1. Chrome Web Store'daki [**VEO Automation kaydını**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=tr) açın.
2. **Chrome'a Ekle** → **Uzantı Ekle** düğmesine tıklayın.
3. Uzantıyı sabitleyin: Chrome'un araç çubuğundaki yapboz parçası simgesine, ardından **VEO Automation** yanındaki raptiyeye tıklayın; böylece bir sonraki sefer tek tıkla erişilebilir olsun.

> **Uyumluluk:** Chrome 137+ (ve Edge ve Brave gibi Chromium tabanlı tarayıcılar). Uzantı, Google Flow'un yanında bir **yan panel** olarak açılır.

---

## ⚡ Hızlı Başlangıç

1. **Google Flow'u açın.** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) adresine gidin ve bir proje açın (veya oluşturun). Uzantı yalnızca Flow proje sayfalarında etkinleşir.
2. **Yan paneli açın.** VEO Automation simgesine tıklayın. Günlük kotanızın kilidini açmak için oturum açın.
3. **Bir mod seçin.** Beş üretim modundan birini seçin (aşağıda).
4. **İstemlerinizi ekleyin.** Bunları yazın veya bir `.txt` dosyası yükleyin.
5. **Çalıştır'a tıklayın.** Kuyruğun her görevi işleyişini, hatalarda yeniden denemesini ve sonuçları otomatik indirmesini izleyin.

> ℹ️ **"Hata ayıklama" başlığı hakkında bilgi.** Uzantı çalışırken Chrome, üst kısımda *"… hata ayıklanıyor"* şeklinde bir çubuk gösterir. Bu gereklidir: Google Flow yalnızca gerçek, güvenilir kullanıcı girdisini kabul eder, bu yüzden uzantı sayfayı Chrome'un resmi hata ayıklama arayüzü üzerinden yönetir. Bu kötü amaçlı yazılım değildir — güvenilir otomasyonun bedelidir. Bir toplu iş çalışırken başlığı kapatmayın.

---

## 🎛️ Üretim Modları

### 1. Metinden Videoya — VEO 3

Videoları doğrudan metinden kitlesel üretin.

1. **Metinden Videoya**'yı seçin.
2. İstemleri kutuya girin (her istemi bir **boş satırla** ayırın) **veya** bir istem listesi içe aktarmak için **.txt yükle** düğmesine tıklayın.
3. Süreyi ayarlayın (tek 8 sn'lik klip veya daha uzun zincirlenmiş videolar için **Concat**).
4. **Çalıştır**'a tıklayın.

**Örnek istem listesi:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Görselden Videoya — VEO 3

Sabit kareleri hayata geçirin.

1. **Görselden Videoya**'yı seçin.
2. **Görselleri seç**'e tıklayın (çoklu seçim destekli) ve ada, tarihe veya özel sıraya göre yeniden sıralamak için sürükleyin.
3. Görsel başına bir istem yazın (boş satırla ayrılmış).
4. Süreyi seçin, ardından **Çalıştır**.

> **İpucu:** Hareketin nasıl başlayıp bittiğini kontrol etmek için bir başlangıç karesi + bitiş karesi kullanın. Ayarlar'da istem başına 1–2 görsel yapılandırın.

### 3. Metinden Görsele — Nano Banana

Açıklamalardan toplu olarak görsel üretin.

1. **Metinden Görsele**'yi seçin.
2. Ayrıntılı görsel istemleri girin (boş satırla ayrılmış).
3. Ayarlar'da en boy oranını ve görsel kalitesini ayarlayın.
4. **Çalıştır** — her görsel, seçtiğiniz çözünürlükte otomatik indirilir (1K / 2K / 4K).

### 4. Görselden Görsele — Nano Banana

Referans görselleri büyük ölçekte düzenleyin veya yeniden stillendirin.

1. **Görselden Görsele**'yi seçin.
2. Kaynak görselleri yükleyin.
3. Dönüşüm istemleri yazın (örn. *"aynı karakter, cyberpunk kıyafet, gece çatıda"*).
4. Referanslarınıza dayalı varyasyonlar üretmek için **Çalıştır**.

> **Karakterleri dosya adına göre otomatik eşleştirin (isteğe bağlı):** Referanslarınızı `dog.png`, `cat.png`, `duck.png` olarak adlandırın. *"dog playing with cat"* diye bahseden bir istem, otomatik olarak `dog.png` ve `cat.png`'yi çeker. Bir seri boyunca karakterleri tutarlı tutmak için mükemmel.

### 5. Kuyruk Yönetimi

- **İstem Kuyruğu**'nda bekleyen her görevi görün.
- Artık ihtiyaç duymadığınız görevleri **Kaldır**ın veya çalışan bir toplu işi **Durdur**un.
- İstem başına gerçek zamanlı ilerlemeyi takip edin.

---

## ⚙️ Ayarlar Referansı

Davranışı ayarlamak için **Ayarlar** sekmesini açın.

**Genel**
- **Varsayılan mod** — paneli her açtığınızda otomatik olarak seçilir.
- **Varsayılan en boy oranı** — 16:9, 9:16 veya 1:1.
- **İstem başına çıktı** — istem başına 1–4 video/görsel.
- **Eşzamanlı istemler** — aynı anda 1–6 istem çalıştırın.
- **İstem gecikmesi** — sunucu yükünü hafifletmek için istemler arasında 0–300 sn bekleyin.

**Modeller**
- **Video modeli** — VEO modelinizi seçin (örn. VEO 3 / VEO 3 Fast).
- **Görsel modeli** — metinden görsele ve görselden görsele için Nano Banana.

**İndirme**
- **Video kalitesi** — 720p, 1080p veya kapalı.
- **Görsel kalitesi** — 1K, 2K, 4K veya kapalı.
- Dosyalar Chrome'un İndirilenler klasörüne, proje başına bir alt klasör olarak kaydedilir.

**Gelişmiş**
- **Maksimum yeniden deneme** — başarısızlıkta 1–20 deneme.
- **Varsayılan video karesi** — 8 sn veya Concat.
- **İstem başına maks. görsel** — moda göre ayarlanır.
- **Dil** — arayüzü 7 dil arasında değiştirin.

---

## 💡 İpuçları ve En İyi Uygulamalar

**İstem yazma**
- Konu, stil, kamera hareketi ve aydınlatma konusunda spesifik olun.
- İngilizce istemler Google Flow'da genellikle en güvenilir olanlardır.
- İstemleri tek bir boş satırla ayırın.

**Verim ve kararlılık**
- Yoğun olmayan saatler: ~3 eşzamanlı istem iyi çalışır.
- Yoğun saatler: 2'ye düşürün ve gecikmeyi ~30 sn'ye yükseltin — daha az "oluşturma başarısız" hatası.
- Daha fazla eşzamanlılık = daha hızlı ama daha az kararlı; zevke göre ayarlayın.

**Varlıkları yönetme**
- Otomatik eşleştirmenin çalışması için referans görselleri net adlandırın.
- PNG / JPG / GIF kullanın, ideal olarak her biri 10 MB'ın altında olsun.

**Güvenilirlik**
- Gözetimsiz gece boyu toplu işler için **Otomatik yeniden deneme**'yi açık bırakın.
- Daha yüksek gecikme = daha hafif sunucu yükü = daha az hata.

---

## 🔧 Sorun Giderme

| Belirti | Neden ve çözüm |
| --- | --- |
| **Uzantı hiçbir şey yapmıyor** | Bir Google Flow **proje** sayfasında olmanız gerekir. Uzantının etkin olduğunu doğrulayın, sayfayı yenileyin ve paneli yeniden açın. |
| **"Video oluşturulamıyor"** | Google Flow geçici olarak aşırı yüklenmiş. Endişelenmeyin — uzantı bir yer açılana kadar her ~30 sn'de bir bekler ve yeniden dener. |
| **Videolar/görseller indirilmiyor** | Chrome'da: **Ayarlar → İndirilenler → kapatın** *"Her dosyayı indirmeden önce nereye kaydedileceğini sor."* Ardından Ayarlar'da indirme kalitesini yeniden kontrol edin. |
| **"İlke hatası"** | İsteminiz veya görseliniz Google'ın içerik ilkesini tetikledi. Araç o görevi atlar ve otomatik olarak bir sonrakine geçer. |
| **Üretim sürekli başarısız oluyor** | Bağlantınızı kontrol edin, istemlerin geçerli olduğunu doğrulayın, maksimum yeniden denemeyi yükseltin ve ipuçları için tarayıcı konsolunu inceleyin. |
| **Sayfa kendiliğinden uzaklaştırdı** | Kasıtlı — araç düğmeleri tam olarak bulabilmek için yakınlaştırmayı ayarlar. Bir toplu iş çalışırken yakınlaştırmayı elle değiştirmeyin. |
| **"Hata ayıklanıyor" başlığı kaybolmuyor** | Çalışma sırasında beklenir (bkz. Hızlı Başlangıç). Toplu iş bittiğinde veya siz durdurduğunuzda kaybolur. |

---

## ❓ SSS

**VEO Automation, Google ile bağlantılı mı?**
Hayır. Bu, herkese açık Google Flow web uygulamasını otomatikleştiren bağımsız bir üçüncü taraf aracıdır. Google ile bağlantılı, Google tarafından onaylanmış veya Google'a bağlı değildir.

**Nano Banana nedir?**
Nano Banana, Google Flow aracılığıyla kullanılabilen görsel modelidir. VEO Automation, Nano Banana görsellerini VEO 3 videolarınızla birlikte — aynı kuyruktan — toplu üretmenize ve otomatik indirmenize olanak tanır.

**Gerçekten bir seferde yüzlerce video üretebilir miyim?**
Evet. İstemlerden oluşan bir `.txt` dosyası yükleyin (veya uzun bir liste yapıştırın); kuyruk bunları otomatik yeniden denemelerle teker teker işler. Pratik verim, Google Flow'un yüküne ve eşzamanlılık/gecikme ayarlarınıza bağlıdır.

**Kısa formatlı dikey video için işe yarar mı?**
Evet — en boy oranını TikTok / Reels / Shorts için **9:16**, YouTube için **16:9** veya kare için **1:1** olarak ayarlayın.

**Dosyalarım nereye gidiyor?**
Chrome İndirilenler klasörünüze, proje başına bir alt klasör olarak düzenlenmiş ve kolayca sıralanabilmeleri için otomatik yeniden adlandırılmış olarak gider.

**Bir API anahtarına ihtiyacım var mı?**
Hayır. Tarayıcıda kendi oturum açmış Google Flow oturumunuzu yönetir — ayrı bir API anahtarı veya geliştirici hesabı gerekmez.

**Verilerim bir yere gönderiliyor mu?**
İstemleriniz, görselleriniz ve videolarınız Google Flow'da, tarayıcınızda işlenir. Uzantı ayarları yerel olarak saklar. Bkz. [Gizlilik ve İzinler](#-gizlilik-ve-izinler).

**Hangi tarayıcılar destekleniyor?**
Chrome 137+ ve Chromium tabanlı tarayıcılar (Edge, Brave). Bir yan panel gereklidir.

---

## 🔒 Gizlilik ve İzinler

- **Tarayıcınızda çalışır.** Otomasyon, kendi Google Flow oturumunuzda gerçekleşir.
- **Minimum veri.** Ayarlar Chrome yerel depolamasında saklanır. Uzantı, kreatif içeriğinizi satmaz veya toplamaz.
- **Kapsamı dar izinler.** Ana bilgisayar erişimi `labs.google/*` (Flow'u otomatikleştirmek için) ve uzantının kendi arka ucu (oturum açma ve kota için) ile sınırlıdır.
- **Hata ayıklayıcı izni**, yalnızca sayfanın gerektirdiği güvenilir girdi olaylarını Google Flow'a göndermek için kullanılır — bkz. [Hızlı Başlangıç](#-hızlı-başlangıç).

Tüm ayrıntılar: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Fiyatlandırma

VEO Automation **freemium**'dur:

- **Ücretsiz** — her gün sıfırlanan günlük bir üretim kotası. Denemek ve hafif kullanım için harika.
- **Pro** — büyük toplu işler çalıştıran güçlü kullanıcılar için daha yüksek veya sınırsız kota.

Mevcut kotanızı görmek için yan panelde oturum açın. Planınızı [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension) adresinden yönetin.

---

## 🌐 Bağlantılar

- **Yükle:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=tr)
- **Web Sitesi:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Sorumluluk Reddi: VEO Automation bağımsız bir projedir ve Google veya Google Flow ekibiyle bağlantılı, onlar tarafından onaylanmış veya onlara bağlı **değildir**. "VEO", "Nano Banana", "Google Flow" ve "Google", Google LLC'nin ticari markalarıdır. Bu aracın kullanımı Google'ın hizmet şartlarına tabidir._

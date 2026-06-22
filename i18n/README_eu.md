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

[![Chrome Web Store-en deskargatu](https://img.shields.io/badge/⬇_Instalatu-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=eu)
[![Webgunea](https://img.shields.io/badge/🌐_Webgunea-Bisitatu-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Google Flow-rako sorta-automatizazioa VEO 3 bideoetarako eta Nano Banana irudietarako

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** [Google Flow](https://labs.google/fx/tools/flow) sorta-sorkuntzako estudio bihurtzen duen Chrome luzapena da. Ipini ehunka prompt ilaran, sortu **VEO 3** bideoak eta **Nano Banana** irudiak masiboki, eta deskargatu automatikoki emaitza bakoitza — ez da gehiago prompt bakoitza banan-banan zaindu beharrik.

**Gida honek lantzen dituen gako-hitzak:** Google Flow automatizazioa · VEO automatizazioa · VEO 3 sorta-sorkuntza · Nano Banana sorta-irudi sortzailea · AA bideo sortzaile masiboa · VEO bideoen deskarga automatikoa · Google Flow Chrome luzapena.

---

## 📑 Aurkibidea

- [Zergatik VEO Automation](#-zergatik-veo-automation)
- [Ezaugarri nagusiak](#-ezaugarri-nagusiak)
- [Instalazioa](#-instalazioa)
- [Hasiera azkarra](#-hasiera-azkarra)
- [Sorkuntza moduak](#-sorkuntza-moduak)
- [Ezarpenen erreferentzia](#️-ezarpenen-erreferentzia)
- [Aholkuak eta jardunbide egokiak](#-aholkuak-eta-jardunbide-egokiak)
- [Arazoen konponketa](#-arazoen-konponketa)
- [Ohiko galderak](#-ohiko-galderak)
- [Pribatutasuna eta baimenak](#-pribatutasuna-eta-baimenak)
- [Prezioak](#-prezioak)

---

## 🚀 Zergatik VEO Automation

Google Flow indartsua da, baina interfaze ofizialak **prompt bat aldiko** exekutatzera eta **fitxategi bat aldiko** deskargatzera behartzen zaitu. Edukia eskala handian sortzen baduzu — formatu laburreko bideoa, marketin sorkuntza, storyboard-ak, produktu-argazkiak — esku-bidezko begizta hori da botila-lepoa.

VEO Automation-ek kentzen du:

- **Itsatsi zerrenda bat, eta joan.** Sartu dozenaka edo ehunka prompt eta luzapenak banan-banan prozesatzen ditu, berriz saiatzeekin, beste zerbait egiten duzun bitartean.
- **VEO 3 bideoa *eta* Nano Banana irudiak tresna bakarrean.** Automatizazio gehienek bideoa baino ez dute ukitzen. Honek Google Flow-en bideo-ereduak eta Nano Banana irudi-eredua sortatan prozesatzen ditu, alboko panel bakar batetik.
- **Fitxategiak diskoan automatikoki gordetzen dira.** Amaitutako bideo eta irudi bakoitza berrizendatu eta proiektuko karpeta batean gordetzen da — ez da eskuin-klik-gorde maratoirik.

*Google Flow sorta-tresna bat*, *VEO 3 sortzaile masiboa* edo *Nano Banana irudiak automatikoki deskargatzeko* modu bat bilatu baduzu, hau horretarako dago zehazki eraikia.

---

## ✨ Ezaugarri nagusiak

| Ezaugarria | Zer egiten duen |
| --- | --- |
| 🚀 **Sorta-ilara** | Gehitu mugarik gabeko prompt-ak itxaron-zerrendara; atazak banan-banan exekutatzen dira, automatikoki. |
| 📝 **Testutik bideora (VEO 3)** | Itsatsi prompt-ak edo igo ehunka lerro dituen `.txt` fitxategi bat bideoak masiboki ekoizteko. |
| 🖼️ **Iruditik bideora (VEO 3)** | Animatu irudi geldoak hasiera-fotograma / amaiera-fotograma kontrolaz baliatuz. |
| 🎨 **Testutik irudira (Nano Banana)** | Sortu irudiak testu-deskribapenetatik sortatan. |
| 🔄 **Iruditik irudira (Nano Banana)** | Eraldatu edo editatu erreferentzia-irudiak eskala handian. |
| 💾 **Deskarga automatikoa** | Amaitutako bideoak eta irudiak berehala gordetzen ditu zure makinan, proiektuko karpetaka antolatuta. |
| 🔁 **Berriz saiatze automatikoa** | Sareko etena edo "sorkuntzak huts egin du" Google-ren aldetik? Itxaron eta automatikoki berriz saiatzen da. |
| 🔗 **Klipak kateatzea (concat)** | Josi 8 segundoko segmentuak bideo jarraitu luzeagoak osatzeko. |
| ⚙️ **Pertsonalizazio sakona** | Aukeratu eredua, formatu-erlazioa (16:9 / 9:16 / 1:1), prompt bakoitzeko irteerak (1–4), konkurrentzia eta prompt bakoitzeko atzerapena. |
| 🌍 **7 hizkuntza** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instalazioa

### Chrome Web Store (gomendatua)

1. Ireki [**VEO Automation fitxa**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=eu) Chrome Web Store-n.
2. Egin klik **Gehitu Chromera** → **Gehitu luzapena**.
3. Ainguratu luzapena: egin klik Chrome-ren tresna-barrako puzzle-pieza ikonoan, eta gero **VEO Automation**-en ondoko ainguran, hurrengoan klik bakarrera egon dadin.

> **Bateragarritasuna:** Chrome 137+ (eta Chromium-ean oinarritutako nabigatzaileak, hala nola Edge eta Brave). Luzapena **alboko panel** gisa irekitzen da Google Flow-en ondoan.

---

## ⚡ Hasiera azkarra

1. **Ireki Google Flow.** Joan [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) helbidera eta ireki (edo sortu) proiektu bat. Luzapena Flow proiektu-orrietan baino ez da aktibatzen.
2. **Ireki alboko panela.** Egin klik VEO Automation ikonoan. Hasi saioa zure eguneko kuota desblokeatzeko.
3. **Aukeratu modu bat.** Aukeratu bost sorkuntza moduetako bat (behean).
4. **Gehitu zure prompt-ak.** Idatzi itzazu, edo igo `.txt` fitxategi bat.
5. **Egin klik Exekutatu.** Ikusi nola ilarak ataza bakoitza prozesatzen duen, akatsetan berriz saiatzen den eta emaitzak automatikoki deskargatzen dituen.

> ℹ️ **Kontuz "arazketa" bannerrarekin.** Luzapena exekutatzen ari den bitartean, Chrome-k *"… arazten ari da"* barra erakusten du goialdean. Hau beharrezkoa da: Google Flow-ek benetako erabiltzaile-sarrera fidagarria baino ez du onartzen, eta horregatik luzapenak orria Chrome-ren arazketa-interfaze ofizialaren bidez gidatzen du. Ez da malwarea — automatizazio fidagarriaren prezioa da. Ez itxi bannerra sorta bat exekutatzen ari den bitartean.

---

## 🎛️ Sorkuntza moduak

### 1. Testutik bideora — VEO 3

Ekoiztu bideoak masiboki testutik zuzenean.

1. Hautatu **Testutik bideora**.
2. Sartu prompt-ak koadroan (banandu prompt bakoitza **lerro huts** batekin) **edo** egin klik **Igo .txt** prompt-zerrenda bat inportatzeko.
3. Ezarri iraupena (8s-ko klip bakarra, edo **Concat** kateatutako bideo luzeagoetarako).
4. Egin klik **Exekutatu**.

**Prompt-zerrenda adibidea:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Iruditik bideora — VEO 3

Bizitu fotograma geldoak.

1. Hautatu **Iruditik bideora**.
2. Egin klik **Hautatu irudiak** (hautaketa anizkoitza onartzen da) eta arrastatu izenaren, dataren edo ordena pertsonalizatuaren arabera berrordenatzeko.
3. Idatzi prompt bat irudi bakoitzeko (lerro hutsez bananduta).
4. Aukeratu iraupena, eta gero **Exekutatu**.

> **Aholkua:** Erabili hasiera-fotograma + amaiera-fotograma mugimendua nola hasi eta amaitzen den kontrolatzeko. Konfiguratu 1–2 irudi prompt bakoitzeko Ezarpenetan.

### 3. Testutik irudira — Nano Banana

Sortu irudiak deskribapenetatik, sortatan.

1. Hautatu **Testutik irudira**.
2. Sartu irudi-prompt zehatzak (lerro hutsez bananduta).
3. Ezarri formatu-erlazioa eta irudi-kalitatea Ezarpenetan.
4. **Exekutatu** — irudi bakoitza automatikoki deskargatzen da aukeratutako bereizmenean (1K / 2K / 4K).

### 4. Iruditik irudira — Nano Banana

Editatu edo birmoldatu erreferentzia-irudiak eskala handian.

1. Hautatu **Iruditik irudira**.
2. Igo iturri-irudiak.
3. Idatzi eraldaketa-prompt-ak (adib. *"pertsonaia bera, cyberpunk jantzia, teilatua gauez"*).
4. **Exekutatu** zure erreferentzietan oinarritutako aldaerak sortzeko.

> **Pertsonaiak fitxategi-izenaren arabera automatikoki parekatzea (aukerakoa):** izendatu zure erreferentziak `dog.png`, `cat.png`, `duck.png`. *"dog playing with cat"* aipatzen duen prompt batek automatikoki `dog.png` eta `cat.png` ekartzen ditu. Aproposa pertsonaiak serie batean koherente mantentzeko.

### 5. Ilararen kudeaketa

- Ikusi atazak gainditzeko zain dauden guztiak **Prompt-ilaran**.
- **Kendu** behar ez dituzun atazak, edo **Gelditu** exekutatzen ari den sorta bat.
- Jarraitu denbora errealeko aurrerapena prompt bakoitzeko.

---

## ⚙️ Ezarpenen erreferentzia

Ireki **Ezarpenak** fitxa portaera doitzeko.

**Orokorra**
- **Modu lehenetsia** — automatikoki hautatzen da panela irekitzen duzun bakoitzean.
- **Formatu-erlazio lehenetsia** — 16:9, 9:16 edo 1:1.
- **Irteerak prompt bakoitzeko** — 1–4 bideo/irudi prompt bakoitzeko.
- **Prompt konkurrenteak** — exekutatu 1–6 prompt aldi berean.
- **Prompt-atzerapena** — itxaron 0–300s prompt-en artean zerbitzariaren karga arintzeko.

**Ereduak**
- **Bideo-eredua** — aukeratu zure VEO eredua (adib. VEO 3 / VEO 3 Fast).
- **Irudi-eredua** — Nano Banana testutik irudira eta iruditik irudira moduetarako.

**Deskarga**
- **Bideo-kalitatea** — 720p, 1080p edo desaktibatuta.
- **Irudi-kalitatea** — 1K, 2K, 4K edo desaktibatuta.
- Fitxategiak Chrome-ren Deskargak karpetan gordetzen dira, proiektu bakoitzeko azpikarpeta batean.

**Aurreratua**
- **Berriz saiatze gehienez** — 1–20 saiakera hutsegitean.
- **Bideo-fotograma lehenetsia** — 8s edo Concat.
- **Irudi gehienez prompt bakoitzeko** — ezarri moduaren arabera.
- **Hizkuntza** — aldatu interfazea 7 hizkuntzaren artean.

---

## 💡 Aholkuak eta jardunbide egokiak

**Prompt-ak idaztea**
- Izan zehatza gaiari, estiloari, kamera-mugimenduari eta argiztapenari dagokienez.
- Ingelesezko prompt-ak izaten dira fidagarrienak Google Flow-en.
- Banandu prompt-ak lerro huts bakar batekin.

**Errendimendua vs. egonkortasuna**
- Ordu lasaietan: ~3 prompt konkurrente ondo dabil.
- Ordu gainetan: jaitsi 2ra eta igo atzerapena ~30s-ra — "sorkuntzak huts egin du" akats gutxiago.
- Konkurrentzia gehiago = azkarrago baina egonkortasun gutxiago; doitu zure gustura.

**Aktiboak kudeatzea**
- Izendatu erreferentzia-irudiak argi parekatze automatikoak funtziona dezan.
- Erabili PNG / JPG / GIF, ahal dela 10 MB-tik beherakoak bakoitza.

**Fidagarritasuna**
- Utzi **Berriz saiatze automatikoa** aktibatuta gauez zaindu gabeko sortetarako.
- Atzerapen handiagoa = zerbitzariaren karga arinagoa = hutsegite gutxiago.

---

## 🔧 Arazoen konponketa

| Sintoma | Kausa eta konponbidea |
| --- | --- |
| **Luzapenak ez du ezer egiten** | Google Flow **proiektu** orri batean egon behar duzu. Egiaztatu luzapena gaituta dagoela, freskatu eta berrireki panela. |
| **"Ezin da bideoa sortu"** | Google Flow aldi baterako gainezka dago. Ez kezkatu — luzapenak itxaron eta ~30s-ro berriz saiatzen da tarte bat hutsik gelditu arte. |
| **Bideoak/irudiak ez dira deskargatzen** | Chrome-n: **Ezarpenak → Deskargak → desaktibatu** *"Galdetu non gorde fitxategi bakoitza deskargatu aurretik."* Ondoren egiaztatu berriro deskarga-kalitatea Ezarpenetan. |
| **"Politika-errorea"** | Zure prompt-ak edo irudiak Google-ren eduki-politika gainditu du. Tresnak ataza hori saltatu eta hurrengora pasatzen da automatikoki. |
| **Sorkuntzak huts egiten jarraitzen du** | Egiaztatu zure konexioa, egiaztatu prompt-ak baliozkoak direla, igo Berriz saiatze gehienez, eta begiratu nabigatzailearen kontsola arrastoen bila. |
| **Orria bere kabuz urrundu da (zoom-a)** | Nahita egina — tresnak zoom-a doitzen du botoiak zehaztasunez aurkitu ahal izateko. Ez aldatu zoom-a eskuz sorta bat exekutatzen ari den bitartean. |
| **"Arazten ari da" bannerra ez da desagertzen** | Espero dena exekutatzen ari den bitartean (ikus Hasiera azkarra). Sorta amaitzean edo gelditzean desagertzen da. |

---

## ❓ Ohiko galderak

**VEO Automation Google-rekin lotuta dago?**
Ez. Google Flow web-aplikazio publikoa automatizatzen duen hirugarrenen tresna independente bat da. Ez dago Google-rekin lotuta, ez du haren oniritzirik, ez du harekin loturarik.

**Zer da Nano Banana?**
Nano Banana Google Flow-en bidez eskuragarri dagoen irudi-eredua da. VEO Automation-ek Nano Banana irudiak sortatan sortzeko eta automatikoki deskargatzeko aukera ematen dizu, zure VEO 3 bideoekin batera — ilara beretik.

**Benetan sortu ditzaket ehunka bideo aldi berean?**
Bai. Igo prompt-en `.txt` fitxategi bat (edo itsatsi zerrenda luze bat) eta ilarak banan-banan prozesatzen ditu berriz saiatze automatikoekin. Errendimendu praktikoa Google Flow-en kargaren eta zure konkurrentzia/atzerapen ezarpenen araberakoa da.

**Formatu laburreko bideo bertikalerako balio du?**
Bai — ezarri formatu-erlazioa **9:16** TikTok / Reels / Shorts-erako, **16:9** YouTube-rako, edo **1:1** karratuetarako.

**Nora doaz nire fitxategiak?**
Zure Chrome Deskargak karpetara, proiektu bakoitzeko azpikarpeta batean antolatuta, automatikoki berrizendatuta sailkatzeko errazak izan daitezen.

**API gako bat behar dut?**
Ez. Nabigatzailean saioa hasita duzun zure Google Flow saioa gidatzen du — ez da API gako edo garatzaile-konturik behar.

**Nire datuak inora bidaltzen dira?**
Zure prompt-ak, irudiak eta bideoak zure nabigatzailean prozesatzen dira Google Flow-en. Luzapenak ezarpenak lokalki gordetzen ditu. Ikus [Pribatutasuna eta baimenak](#pribatutasuna-eta-baimenak).

**Zein nabigatzaile onartzen dira?**
Chrome 137+ eta Chromium-ean oinarritutako nabigatzaileak (Edge, Brave). Alboko panela beharrezkoa da.

---

## 🔒 Pribatutasuna eta baimenak

- **Zure nabigatzailean exekutatzen da.** Automatizazioa zure Google Flow saioan gertatzen da.
- **Datu gutxieneko.** Ezarpenak Chrome-ren biltegiratze lokalean gordetzen dira. Luzapenak ez du zure eduki sortzailerik saltzen edo biltzen.
- **Baimen mugatuak.** Ostalari-sarbidea `labs.google/*` (Flow automatizatzeko) eta luzapenaren beraren backend-era (saioa hasteko eta kuotarako) mugatuta dago.
- **Araztaile-baimena** Google Flow-i sarrera-gertaera fidagarriak bidaltzeko soilik erabiltzen da, orriak hala eskatzen baitu — ikus [Hasiera azkarra](#hasiera-azkarra).

Xehetasun guztiak: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Prezioak

VEO Automation **freemium** da:

- **Doan** — egunero berrezartzen den eguneroko sorkuntza-kuota bat. Aproposa probatzeko eta erabilera arinerako.
- **Pro** — kuota handiagoa edo mugagabea sorta handiak exekutatzen dituzten erabiltzaile aurreratuentzat.

Hasi saioa alboko panelean zure uneko kuota ikusteko. Kudeatu zure plana hemen: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Estekak

- **Instalatu:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=eu)
- **Webgunea:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Lege-oharra: VEO Automation proiektu independente bat da eta **ez** dago Google-rekin edo Google Flow taldearekin lotuta, ez du haien oniritzirik, ez du haiekin loturarik. "VEO", "Nano Banana", "Google Flow" eta "Google" Google LLC-ren marka komertzialak dira. Tresna honen erabilera Google-ren zerbitzu-baldintzen mende dago._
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

[![Lejupielādēt no Chrome Web Store](https://img.shields.io/badge/⬇_Instalēt-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=lv)
[![Vietne](https://img.shields.io/badge/🌐_Vietne-Apmeklēt-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Pakešu Google Flow automatizācija VEO 3 video un Nano Banana attēliem

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** ir Chrome paplašinājums, kas pārvērš [Google Flow](https://labs.google/fx/tools/flow) par pakešu ģenerēšanas studiju. Ievietojiet rindā simtiem uzvednes, ģenerējiet **VEO 3** video un **Nano Banana** attēlus lielos apjomos un automātiski lejupielādējiet katru rezultātu — vairs nav jāpieskata viena uzvedne pēc otras.

**Atslēgvārdi, ko aptver šī rokasgrāmata:** Google Flow automatizācija · VEO automatizācija · VEO 3 pakešu ģenerēšana · Nano Banana pakešu attēlu ģenerators · masveida AI video ģenerators · VEO video automātiska lejupielāde · Google Flow Chrome paplašinājums.

---

## 📑 Satura rādītājs

- [Kāpēc VEO Automation](#-kāpēc-veo-automation)
- [Galvenās funkcijas](#-galvenās-funkcijas)
- [Instalēšana](#-instalēšana)
- [Ātrais sākums](#-ātrais-sākums)
- [Ģenerēšanas režīmi](#-ģenerēšanas-režīmi)
- [Iestatījumu atsauce](#️-iestatījumu-atsauce)
- [Padomi un labākā prakse](#-padomi-un-labākā-prakse)
- [Problēmu novēršana](#-problēmu-novēršana)
- [BUJ](#-buj)
- [Konfidencialitāte un atļaujas](#-konfidencialitāte-un-atļaujas)
- [Cenas](#-cenas)

---

## 🚀 Kāpēc VEO Automation

Google Flow ir jaudīgs, bet oficiālā saskarne liek jums palaist **vienu uzvedni vienlaikus** un lejupielādēt **vienu failu vienlaikus**. Ja jūs veidojat saturu lielā mērogā — īsformāta video, mārketinga radošos materiālus, scenārijus, produktu kadrus — tas manuālais cikls ir vājais posms.

VEO Automation to novērš:

- **Ielīmējiet sarakstu un dodieties prom.** Ievietojiet desmitiem vai simtiem uzvednes, un paplašinājums apstrādā tās secīgi, ar atkārtotiem mēģinājumiem, kamēr jūs darāt kaut ko citu.
- **VEO 3 video *un* Nano Banana attēli vienā rīkā.** Lielākā daļa automatizāciju skar tikai video. Šī apvieno pakešās gan Google Flow video modeļus, gan Nano Banana attēlu modeli no vienota sānu paneļa.
- **Faili nonāk diskā automātiski.** Katrs pabeigtais video un attēls tiek pārdēvēts un saglabāts atsevišķā projekta mapē — bez ar peles labo pogu jāsaglabā maratona.

Ja jūs meklējāt *Google Flow pakešu rīku*, *VEO 3 masveida ģeneratoru* vai veidu, kā *automātiski lejupielādēt Nano Banana attēlus*, šis ir izveidots tieši tam.

---

## ✨ Galvenās funkcijas

| Funkcija | Ko tā dara |
| --- | --- |
| 🚀 **Pakešu rinda** | Pievienojiet neierobežotu skaitu uzvednes gaidīšanas sarakstam; uzdevumi tiek izpildīti viens pēc otra automātiski. |
| 📝 **Teksts-uz-video (VEO 3)** | Ielīmējiet uzvednes vai augšupielādējiet `.txt` failu ar simtiem rindu, lai masveidā ražotu video. |
| 🖼️ **Attēls-uz-video (VEO 3)** | Animējiet nekustīgus attēlus, izmantojot sākuma kadra / beigu kadra vadību. |
| 🎨 **Teksts-uz-attēlu (Nano Banana)** | Ģenerējiet attēlus no teksta aprakstiem lielos apjomos. |
| 🔄 **Attēls-uz-attēlu (Nano Banana)** | Pārveidojiet vai rediģējiet atsauces attēlus mērogā. |
| 💾 **Automātiska lejupielāde** | Saglabā pabeigtos video un attēlus jūsu ierīcē uzreiz, sakārtotus pa projektu mapēm. |
| 🔁 **Automātiska atkārtošana** | Tīkla traucējums vai "izveide neizdevās" Google pusē? Tā gaida un mēģina vēlreiz automātiski. |
| 🔗 **Klipu savienošana (concat)** | Sašujiet 8 sekunžu segmentus garākos nepārtrauktos video. |
| ⚙️ **Dziļa pielāgošana** | Izvēlieties modeli, malu attiecību (16:9 / 9:16 / 1:1), izvades skaitu uz uzvedni (1–4), vienlaicīgumu un aizkavi starp uzvednēm. |
| 🌍 **7 valodas** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instalēšana

### Chrome Web Store (ieteicams)

1. Atveriet [**VEO Automation ierakstu**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=lv) Chrome Web Store.
2. Noklikšķiniet uz **Pievienot pārlūkam Chrome** → **Pievienot paplašinājumu**.
3. Piespraudiet paplašinājumu: noklikšķiniet uz puzles gabaliņa ikonas Chrome rīkjoslā, pēc tam uz piespraudes blakus **VEO Automation**, lai nākamreiz tas būtu viena klikšķa attālumā.

> **Saderība:** Chrome 137+ (un Chromium balstītiem pārlūkiem, piemēram, Edge un Brave). Paplašinājums tiek atvērts kā **sānu panelis** blakus Google Flow.

---

## ⚡ Ātrais sākums

1. **Atveriet Google Flow.** Dodieties uz [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) un atveriet (vai izveidojiet) projektu. Paplašinājums aktivizējas tikai Flow projektu lapās.
2. **Atveriet sānu paneli.** Noklikšķiniet uz VEO Automation ikonas. Pierakstieties, lai atbloķētu savu dienas kvotu.
3. **Izvēlieties režīmu.** Izvēlieties vienu no pieciem ģenerēšanas režīmiem (zemāk).
4. **Pievienojiet savas uzvednes.** Ierakstiet tās vai augšupielādējiet `.txt` failu.
5. **Noklikšķiniet uz Palaist.** Vērojiet, kā rinda apstrādā katru uzdevumu, mēģina vēlreiz kļūdu gadījumā un automātiski lejupielādē rezultātus.

> ℹ️ **Brīdinājums par "atkļūdošanas" joslu.** Kamēr paplašinājums darbojas, Chrome augšpusē rāda joslu *"… tiek atkļūdots"*. Tas ir nepieciešams: Google Flow pieņem tikai īstu, uzticamu lietotāja ievadi, tāpēc paplašinājums vada lapu caur Chrome oficiālo atkļūdošanas saskarni. Tā nav ļaunatūra — tā ir uzticamas automatizācijas cena. Neaizveriet joslu, kamēr darbojas pakete.

---

## 🎛️ Ģenerēšanas režīmi

### 1. Teksts-uz-video — VEO 3

Masveidā ražojiet video tieši no teksta.

1. Izvēlieties **Teksts-uz-video**.
2. Ievadiet uzvednes lodziņā (atdaliet katru uzvedni ar **tukšu rindu**) **vai** noklikšķiniet uz **Augšupielādēt .txt**, lai importētu uzvednes sarakstu.
3. Iestatiet ilgumu (viens 8 s klips vai **Concat** garākiem savienotiem video).
4. Noklikšķiniet uz **Palaist**.

**Uzvednes saraksta piemērs:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Attēls-uz-video — VEO 3

Atdzīviniet nekustīgus kadrus.

1. Izvēlieties **Attēls-uz-video**.
2. Noklikšķiniet uz **Atlasīt attēlus** (atbalstīta vairāku atlase) un velciet, lai pārkārtotu pēc nosaukuma, datuma vai pielāgotas secības.
3. Uzrakstiet uzvedni katram attēlam (atdalītas ar tukšu rindu).
4. Izvēlieties ilgumu, pēc tam **Palaist**.

> **Padoms:** Izmantojiet sākuma kadru + beigu kadru, lai vadītu, kā kustība sākas un beidzas. Iestatījumos konfigurējiet 1–2 attēlus uz uzvedni.

### 3. Teksts-uz-attēlu — Nano Banana

Ģenerējiet attēlus no aprakstiem lielos apjomos.

1. Izvēlieties **Teksts-uz-attēlu**.
2. Ievadiet detalizētas attēlu uzvednes (atdalītas ar tukšu rindu).
3. Iestatiet malu attiecību un attēla kvalitāti iestatījumos.
4. **Palaist** — katrs attēls tiek automātiski lejupielādēts izvēlētajā izšķirtspējā (1K / 2K / 4K).

### 4. Attēls-uz-attēlu — Nano Banana

Rediģējiet vai pārstilizējiet atsauces attēlus mērogā.

1. Izvēlieties **Attēls-uz-attēlu**.
2. Augšupielādējiet avota attēlus.
3. Uzrakstiet pārveidošanas uzvednes (piem., *"tas pats personāžs, kiberpanka tērps, jumts naktī"*).
4. **Palaist**, lai ģenerētu variācijas, balstoties uz jūsu atsaucēm.

> **Automātiska personāžu saskaņošana pēc faila nosaukuma (pēc izvēles):** nosauciet savas atsauces `dog.png`, `cat.png`, `duck.png`. Uzvedne, kas piemin *"dog playing with cat"*, automātiski izmanto `dog.png` un `cat.png`. Lieliski piemērots personāžu konsekvences saglabāšanai sērijā.

### 5. Rindas pārvaldība

- Skatiet katru gaidāmo uzdevumu **uzvednes rindā**.
- **Noņemiet** uzdevumus, kas jums vairs nav vajadzīgi, vai **Apturiet** darbojošos paketi.
- Izsekojiet reāllaika progresu katrai uzvednei.

---

## ⚙️ Iestatījumu atsauce

Atveriet cilni **Iestatījumi**, lai pielāgotu uzvedību.

**Vispārīgi**
- **Noklusējuma režīms** — automātiski atlasīts katru reizi, kad atverat paneli.
- **Noklusējuma malu attiecība** — 16:9, 9:16 vai 1:1.
- **Izvades uz uzvedni** — 1–4 video/attēli uz uzvedni.
- **Vienlaicīgas uzvednes** — palaidiet 1–6 uzvednes vienlaikus.
- **Uzvednes aizkave** — gaidiet 0–300 s starp uzvednēm, lai atvieglotu servera slodzi.

**Modeļi**
- **Video modelis** — izvēlieties savu VEO modeli (piem., VEO 3 / VEO 3 Fast).
- **Attēla modelis** — Nano Banana teksta-uz-attēlu un attēla-uz-attēlu režīmam.

**Lejupielāde**
- **Video kvalitāte** — 720p, 1080p vai izslēgts.
- **Attēla kvalitāte** — 1K, 2K, 4K vai izslēgts.
- Faili tiek saglabāti Chrome Lejupielāžu mapē, viena apakšmape katram projektam.

**Papildu**
- **Maks. atkārtošanas** — 1–20 mēģinājumi kļūdas gadījumā.
- **Noklusējuma video kadrs** — 8 s vai Concat.
- **Maks. attēlu uz uzvedni** — iestatiet katram režīmam.
- **Valoda** — pārslēdziet saskarni starp 7 valodām.

---

## 💡 Padomi un labākā prakse

**Uzvednu rakstīšana**
- Esiet konkrēti par tēmu, stilu, kameras kustību un apgaismojumu.
- Angļu valodas uzvednes parasti ir visuzticamākās Google Flow.
- Atdaliet uzvednes ar vienu tukšu rindu.

**Caurlaidspēja pret stabilitāti**
- Ārpus pīķa: ~3 vienlaicīgas uzvednes darbojas labi.
- Pīķa stundās: samaziniet līdz 2 un palieliniet aizkavi līdz ~30 s — mazāk "izveide neizdevās" kļūdu.
- Vairāk vienlaicīguma = ātrāk, bet mazāk stabili; pielāgojiet pēc gaumes.

**Resursu pārvaldība**
- Skaidri nosauciet atsauces attēlus, lai automātiskā saskaņošana darbotos.
- Pieturieties pie PNG / JPG / GIF, ideālā gadījumā katrs zem 10 MB.

**Uzticamība**
- Atstājiet **Automātisko atkārtošanu** ieslēgtu nepieskatītām nakts paketēm.
- Lielāka aizkave = vieglāka servera slodze = mazāk neveiksmju.

---

## 🔧 Problēmu novēršana

| Simptoms | Cēlonis un risinājums |
| --- | --- |
| **Paplašinājums neko nedara** | Jums jābūt Google Flow **projekta** lapā. Pārliecinieties, ka paplašinājums ir iespējots, atsvaidziniet un atkārtoti atveriet paneli. |
| **"Nevar izveidot video"** | Google Flow ir īslaicīgi pārslogots. Neuztraucieties — paplašinājums gaida un mēģina vēlreiz aptuveni ik pēc 30 s, līdz atbrīvojas vieta. |
| **Video/attēli netiek lejupielādēti** | Chrome: **Iestatījumi → Lejupielādes → izslēdziet** *"Pirms lejupielādes jautāt, kur saglabāt katru failu."* Pēc tam pārbaudiet lejupielādes kvalitāti iestatījumos. |
| **"Politikas kļūda"** | Jūsu uzvedne vai attēls pārkāpa Google satura politiku. Rīks izlaiž šo uzdevumu un automātiski pāriet uz nākamo. |
| **Ģenerēšana pastāvīgi neizdodas** | Pārbaudiet savienojumu, pārliecinieties, ka uzvednes ir derīgas, palieliniet maks. atkārtošanu un pārskatiet pārlūka konsoli, meklējot pavedienus. |
| **Lapa pati no sevis attālinājās** | Tīši — rīks pielāgo tālummaiņu, lai varētu precīzi atrast pogas. Nemainiet tālummaiņu manuāli, kamēr darbojas pakete. |
| **"Tiek atkļūdots" josla nepazūd** | Sagaidāms darbības laikā (skatiet Ātro sākumu). Tā pazūd, kad pakete ir pabeigta vai jūs to apturat. |

---

## ❓ BUJ

**Vai VEO Automation ir saistīts ar Google?**
Nē. Tas ir neatkarīgs trešās puses rīks, kas automatizē publisko Google Flow tīmekļa lietotni. Tas nav saistīts ar Google, nav tā atbalstīts vai savienots ar to.

**Kas ir Nano Banana?**
Nano Banana ir attēlu modelis, kas pieejams caur Google Flow. VEO Automation ļauj jums pakešās ģenerēt un automātiski lejupielādēt Nano Banana attēlus kopā ar jūsu VEO 3 video — no vienas un tās pašas rindas.

**Vai es tiešām varu ģenerēt simtiem video vienlaikus?**
Jā. Augšupielādējiet `.txt` failu ar uzvednēm (vai ielīmējiet garu sarakstu), un rinda apstrādā tās vienu pēc otras ar automātiskiem atkārtotiem mēģinājumiem. Praktiskā caurlaidspēja atkarīga no Google Flow slodzes un jūsu vienlaicīguma/aizkaves iestatījumiem.

**Vai tas darbojas īsformāta vertikālajam video?**
Jā — iestatiet malu attiecību uz **9:16** TikTok / Reels / Shorts, **16:9** YouTube vai **1:1** kvadrātam.

**Kur nonāk mani faili?**
Jūsu Chrome Lejupielāžu mapē, sakārtoti vienā apakšmapē katram projektam, automātiski pārdēvēti, lai tos būtu viegli šķirot.

**Vai man ir vajadzīga API atslēga?**
Nē. Tas vada jūsu paša pieteikto Google Flow sesiju pārlūkā — nav vajadzīga atsevišķa API atslēga vai izstrādātāja konts.

**Vai mani dati tiek kaut kur nosūtīti?**
Jūsu uzvednes, attēli un video tiek apstrādāti jūsu pārlūkā Google Flow. Paplašinājums glabā iestatījumus lokāli. Skatiet [Konfidencialitāte un atļaujas](#-konfidencialitāte-un-atļaujas).

**Kuri pārlūki tiek atbalstīti?**
Chrome 137+ un Chromium balstīti pārlūki (Edge, Brave). Nepieciešams sānu panelis.

---

## 🔒 Konfidencialitāte un atļaujas

- **Darbojas jūsu pārlūkā.** Automatizācija notiek jūsu paša Google Flow sesijā.
- **Minimāli dati.** Iestatījumi tiek glabāti Chrome lokālajā krātuvē. Paplašinājums nepārdod un nevāc jūsu radošo saturu.
- **Ierobežotas atļaujas.** Resursdatora piekļuve ir ierobežota līdz `labs.google/*` (lai automatizētu Flow) un paša paplašinājuma aizmugursistēmai (pierakstīšanās un kvotas vajadzībām).
- **Atkļūdotāja atļauja** tiek izmantota tikai, lai sūtītu uzticamus ievades notikumus uz Google Flow, ko lapa pieprasa — skatiet [Ātro sākumu](#-ātrais-sākums).

Pilna informācija: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Cenas

VEO Automation ir **freemium**:

- **Bezmaksas** — dienas ģenerēšanas kvota, kas tiek atiestatīta katru dienu. Lieliski piemērota izmēģināšanai un vieglai lietošanai.
- **Pro** — augstāka vai neierobežota kvota jaudīgiem lietotājiem, kas palaiž lielas paketes.

Pierakstieties sānu panelī, lai redzētu savu pašreizējo kvotu. Pārvaldiet savu plānu vietnē [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Saites

- **Instalēt:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=lv)
- **Vietne:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Atruna: VEO Automation ir neatkarīgs projekts un **nav** saistīts ar Google vai Google Flow komandu, nav to atbalstīts vai savienots ar tiem. "VEO", "Nano Banana", "Google Flow" un "Google" ir Google LLC preču zīmes. Šī rīka lietošana ir pakļauta Google pakalpojumu sniegšanas noteikumiem._

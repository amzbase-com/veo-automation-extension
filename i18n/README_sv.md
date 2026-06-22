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

[![Installera från Chrome Web Store](https://img.shields.io/badge/⬇_Installera-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=sv)
[![Webbplats](https://img.shields.io/badge/🌐_Webbplats-Besök-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Batchautomatisering av Google Flow för VEO 3-videor och Nano Banana-bilder

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** är Chrome-tillägget som förvandlar [Google Flow](https://labs.google/fx/tools/flow) till en studio för batchgenerering. Köa hundratals prompter, generera **VEO 3**-videor och **Nano Banana**-bilder i stora mängder och ladda ner varje resultat automatiskt — slut på att vakta en prompt i taget.

**Sökord som denna guide täcker:** Google Flow-automatisering · VEO-automatisering · VEO 3-batchgenerering · Nano Banana batch-bildgenerator · AI-videogenerator i bulk · ladda ner VEO-videor automatiskt · Google Flow Chrome-tillägg.

---

## 📑 Innehållsförteckning

- [Varför VEO Automation](#-varför-veo-automation)
- [Huvudfunktioner](#-huvudfunktioner)
- [Installation](#-installation)
- [Snabbstart](#-snabbstart)
- [Genereringslägen](#-genereringslägen)
- [Inställningsreferens](#️-inställningsreferens)
- [Tips & bästa praxis](#-tips--bästa-praxis)
- [Felsökning](#-felsökning)
- [Vanliga frågor](#-vanliga-frågor)
- [Integritet & behörigheter](#-integritet--behörigheter)
- [Priser](#-priser)

---

## 🚀 Varför VEO Automation

Google Flow är kraftfullt, men det officiella gränssnittet tvingar dig att köra **en prompt i taget** och ladda ner **en fil i taget**. Om du producerar innehåll i stor skala — kortformatsvideor, marknadsföringsmaterial, storyboards, produktbilder — blir den manuella loopen flaskhalsen.

VEO Automation tar bort den:

- **Klistra in en lista, gå därifrån.** Släpp in dussintals eller hundratals prompter, så bearbetar tillägget dem i tur och ordning, med nya försök, medan du gör något annat.
- **VEO 3-video *och* Nano Banana-bilder i ett enda verktyg.** De flesta automatiseringar rör bara video. Den här batchar både Google Flows videomodeller och bildmodellen Nano Banana från en enda sidopanel.
- **Filer hamnar automatiskt på disken.** Varje färdig video och bild byter namn och sparas i en projektspecifik mapp — ingen högerklick-spara-maraton.

Om du sökte efter ett *Google Flow batchverktyg*, en *VEO 3 bulkgenerator* eller ett sätt att *automatiskt ladda ner Nano Banana-bilder*, är det här byggt för precis det.

---

## ✨ Huvudfunktioner

| Funktion | Vad den gör |
| --- | --- |
| 🚀 **Batchkö** | Lägg till obegränsat antal prompter i en väntelista; uppgifterna körs efter varandra, automatiskt. |
| 📝 **Text-till-video (VEO 3)** | Klistra in prompter eller ladda upp en `.txt`-fil med hundratals rader för att massproducera videor. |
| 🖼️ **Bild-till-video (VEO 3)** | Animera stillbilder med kontroll via startbildruta / slutbildruta. |
| 🎨 **Text-till-bild (Nano Banana)** | Generera bilder från textbeskrivningar i bulk. |
| 🔄 **Bild-till-bild (Nano Banana)** | Transformera eller redigera referensbilder i stor skala. |
| 💾 **Automatisk nedladdning** | Sparar färdiga videor och bilder direkt på din dator, ordnade per projektmapp. |
| 🔁 **Automatiskt nytt försök** | Nätverksglapp eller "creation failed" på Googles sida? Den väntar och försöker igen automatiskt. |
| 🔗 **Klippkedjning (concat)** | Foga samman 8-sekunderssegment till längre sammanhängande videor. |
| ⚙️ **Djup anpassning** | Välj modell, bildförhållande (16:9 / 9:16 / 1:1), utdata per prompt (1–4), samtidighet och fördröjning per prompt. |
| 🌍 **7 språk** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Installation

### Chrome Web Store (rekommenderas)

1. Öppna [**VEO Automation-listningen**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=sv) i Chrome Web Store.
2. Klicka på **Lägg till i Chrome** → **Lägg till tillägg**.
3. Fäst tillägget: klicka på pusselbitsikonen i Chromes verktygsfält och sedan på nålen bredvid **VEO Automation**, så att det är ett klick bort nästa gång.

> **Kompatibilitet:** Chrome 137+ (och Chromium-baserade webbläsare som Edge och Brave). Tillägget öppnas som en **sidopanel** bredvid Google Flow.

---

## ⚡ Snabbstart

1. **Öppna Google Flow.** Gå till [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) och öppna (eller skapa) ett projekt. Tillägget aktiveras bara på Flows projektsidor.
2. **Öppna sidopanelen.** Klicka på VEO Automation-ikonen. Logga in för att låsa upp din dagliga kvot.
3. **Välj ett läge.** Välj ett av de fem genereringslägena (nedan).
4. **Lägg till dina prompter.** Skriv in dem eller ladda upp en `.txt`-fil.
5. **Klicka på Kör.** Se kön bearbeta varje uppgift, göra nya försök vid fel och ladda ner resultat automatiskt.

> ℹ️ **Heads-up om "felsöknings"-bannern.** Medan tillägget körs visar Chrome en rad högst upp med *"… felsöks"*. Detta krävs: Google Flow accepterar bara genuin, betrodd användarinmatning, så tillägget styr sidan via Chromes officiella felsökningsgränssnitt. Det är inte skadlig kod — det är priset för pålitlig automatisering. Stäng inte bannern medan en batch körs.

---

## 🎛️ Genereringslägen

### 1. Text-till-video — VEO 3

Massproducera videor direkt från text.

1. Välj **Text-till-video**.
2. Ange prompter i rutan (separera varje prompt med en **tom rad**) **eller** klicka på **Ladda upp .txt** för att importera en promptlista.
3. Ställ in längd (en enskild 8-sekundersklipp eller **Concat** för längre kedjade videor).
4. Klicka på **Kör**.

**Exempel på promptlista:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Bild-till-video — VEO 3

Väck stillbilder till liv.

1. Välj **Bild-till-video**.
2. Klicka på **Välj bilder** (flerval stöds) och dra för att ändra ordning efter namn, datum eller egen ordning.
3. Skriv en prompt per bild (separerade med tom rad).
4. Välj längd och klicka sedan på **Kör**.

> **Tips:** Använd en startbildruta + slutbildruta för att styra hur rörelsen börjar och slutar. Konfigurera 1–2 bilder per prompt i Inställningar.

### 3. Text-till-bild — Nano Banana

Generera bilder från beskrivningar, i bulk.

1. Välj **Text-till-bild**.
2. Ange detaljerade bildprompter (separerade med tom rad).
3. Ställ in bildförhållande och bildkvalitet i Inställningar.
4. **Kör** — varje bild laddas ner automatiskt i den upplösning du valt (1K / 2K / 4K).

### 4. Bild-till-bild — Nano Banana

Redigera eller ändra stilen på referensbilder i stor skala.

1. Välj **Bild-till-bild**.
2. Ladda upp källbilder.
3. Skriv transformationsprompter (t.ex. *"samma karaktär, cyberpunk-outfit, tak på natten"*).
4. **Kör** för att generera varianter baserade på dina referenser.

> **Matcha karaktärer automatiskt via filnamn (valfritt):** namnge dina referenser `dog.png`, `cat.png`, `duck.png`. En prompt som nämner *"dog playing with cat"* hämtar automatiskt in `dog.png` och `cat.png`. Perfekt för att hålla karaktärer konsekventa genom en serie.

### 5. Köhantering

- Se varje väntande uppgift i **Promptkön**.
- **Ta bort** uppgifter du inte längre behöver, eller **Stoppa** en pågående batch.
- Följ förloppet per prompt i realtid.

---

## ⚙️ Inställningsreferens

Öppna fliken **Inställningar** för att finjustera beteendet.

**Allmänt**
- **Standardläge** — väljs automatiskt varje gång du öppnar panelen.
- **Standardbildförhållande** — 16:9, 9:16 eller 1:1.
- **Utdata per prompt** — 1–4 videor/bilder per prompt.
- **Samtidiga prompter** — kör 1–6 prompter samtidigt.
- **Promptfördröjning** — vänta 0–300 s mellan prompter för att minska serverbelastningen.

**Modeller**
- **Videomodell** — välj din VEO-modell (t.ex. VEO 3 / VEO 3 Fast).
- **Bildmodell** — Nano Banana för text-till-bild och bild-till-bild.

**Nedladdning**
- **Videokvalitet** — 720p, 1080p eller av.
- **Bildkvalitet** — 1K, 2K, 4K eller av.
- Filer sparas i Chromes nedladdningsmapp, en undermapp per projekt.

**Avancerat**
- **Max antal nya försök** — 1–20 försök vid fel.
- **Standard-videobildruta** — 8 s eller Concat.
- **Max antal bilder per prompt** — ställs in per läge.
- **Språk** — växla gränssnittet mellan 7 språk.

---

## 💡 Tips & bästa praxis

**Skriva prompter**
- Var specifik om motiv, stil, kamerarörelse och belysning.
- Engelska prompter tenderar att vara mest pålitliga på Google Flow.
- Separera prompter med en enda tom rad.

**Genomströmning kontra stabilitet**
- Utanför rusningstid: ~3 samtidiga prompter fungerar bra.
- Under rusningstid: gå ner till 2 och höj fördröjningen till ~30 s — färre "creation failed"-fel.
- Mer samtidighet = snabbare men mindre stabilt; justera efter smak.

**Hantera tillgångar**
- Namnge referensbilder tydligt så att automatisk matchning fungerar.
- Håll dig till PNG / JPG / GIF, helst under 10 MB styck.

**Tillförlitlighet**
- Låt **Automatiskt nytt försök** vara på för obevakade batcher över natten.
- Högre fördröjning = lättare serverbelastning = färre misslyckanden.

---

## 🔧 Felsökning

| Symptom | Orsak & åtgärd |
| --- | --- |
| **Tillägget gör ingenting** | Du måste befinna dig på en Google Flow-**projektsida**. Bekräfta att tillägget är aktiverat, uppdatera och öppna panelen igen. |
| **"Cannot create video"** | Google Flow är tillfälligt överbelastat. Oroa dig inte — tillägget väntar och försöker igen var ~30:e sekund tills en plats blir ledig. |
| **Videor/bilder laddas inte ner** | I Chrome: **Inställningar → Nedladdningar → stäng av** *"Fråga var varje fil ska sparas innan nedladdning."* Kontrollera sedan nedladdningskvaliteten i Inställningar igen. |
| **"Policy error"** | Din prompt eller bild bröt mot Googles innehållspolicy. Verktyget hoppar över den uppgiften och går automatiskt vidare till nästa. |
| **Genereringen misslyckas hela tiden** | Kontrollera din anslutning, verifiera att prompterna är giltiga, höj Max antal nya försök och granska webbläsarens konsol efter ledtrådar. |
| **Sidan zoomade ut av sig själv** | Avsiktligt — verktyget justerar zoomen så att det kan hitta knappar exakt. Ändra inte zoomen manuellt medan en batch körs. |
| **"Being debugged"-bannern försvinner inte** | Förväntat medan körning pågår (se Snabbstart). Den försvinner när batchen är klar eller du stoppar den. |

---

## ❓ Vanliga frågor

**Är VEO Automation knutet till Google?**
Nej. Det är ett oberoende tredjepartsverktyg som automatiserar den publika Google Flow-webbappen. Det är inte knutet till, godkänt av eller anslutet till Google.

**Vad är Nano Banana?**
Nano Banana är bildmodellen som finns tillgänglig via Google Flow. Med VEO Automation kan du batchgenerera och automatiskt ladda ner Nano Banana-bilder vid sidan av dina VEO 3-videor — från samma kö.

**Kan jag verkligen generera hundratals videor på en gång?**
Ja. Ladda upp en `.txt`-fil med prompter (eller klistra in en lång lista), så bearbetar kön dem en efter en med automatiska nya försök. Den praktiska genomströmningen beror på Google Flows belastning och dina inställningar för samtidighet/fördröjning.

**Fungerar det för vertikal kortformatsvideo?**
Ja — ställ in bildförhållandet på **9:16** för TikTok / Reels / Shorts, **16:9** för YouTube eller **1:1** för kvadratiskt.

**Vart hamnar mina filer?**
I din Chrome-nedladdningsmapp, ordnade i en undermapp per projekt, automatiskt omdöpta så att de är lätta att sortera.

**Behöver jag en API-nyckel?**
Nej. Det styr din egen inloggade Google Flow-session i webbläsaren — ingen separat API-nyckel eller utvecklarkonto krävs.

**Skickas mina data någonstans?**
Dina prompter, bilder och videor bearbetas i din webbläsare på Google Flow. Tillägget lagrar inställningar lokalt. Se [Integritet & behörigheter](#-integritet--behörigheter).

**Vilka webbläsare stöds?**
Chrome 137+ och Chromium-baserade webbläsare (Edge, Brave). En sidopanel krävs.

---

## 🔒 Integritet & behörigheter

- **Körs i din webbläsare.** Automatiseringen sker i din egen Google Flow-session.
- **Minimal data.** Inställningar lagras i Chromes lokala lagring. Tillägget säljer eller skördar inte ditt kreativa innehåll.
- **Avgränsade behörigheter.** Värdåtkomst är begränsad till `labs.google/*` (för att automatisera Flow) och tilläggets egen backend (för inloggning och kvot).
- **Felsökningsbehörigheten** används enbart för att skicka betrodda inmatningshändelser till Google Flow, vilket sidan kräver — se [Snabbstart](#-snabbstart).

Fullständiga detaljer: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Priser

VEO Automation är **freemium**:

- **Gratis** — en daglig genereringskvot som återställs varje dag. Perfekt för att prova och för lätt användning.
- **Pro** — högre eller obegränsad kvot för avancerade användare som kör stora batcher.

Logga in i sidopanelen för att se din aktuella kvot. Hantera ditt abonnemang på [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Länkar

- **Installera:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=sv)
- **Webbplats:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Friskrivning: VEO Automation är ett oberoende projekt och är **inte** knutet till, godkänt av eller anslutet till Google eller Google Flow-teamet. "VEO", "Nano Banana", "Google Flow" och "Google" är varumärken som tillhör Google LLC. Användning av detta verktyg omfattas av Googles användarvillkor._

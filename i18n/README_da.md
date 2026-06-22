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

[![Installer fra Chrome Web Store](https://img.shields.io/badge/⬇_Installer-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=da)
[![Website](https://img.shields.io/badge/🌐_Website-Besøg-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Batch-automatisering af Google Flow til VEO 3-videoer og Nano Banana-billeder

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** er Chrome-udvidelsen, der forvandler [Google Flow](https://labs.google/fx/tools/flow) til et studie til batch-generering. Sæt hundredvis af prompts i kø, generér **VEO 3**-videoer og **Nano Banana**-billeder i store mængder, og download automatisk hvert eneste resultat — slut med at passe én prompt ad gangen.

**Søgeord, som denne guide dækker:** Google Flow-automatisering · VEO-automatisering · VEO 3-batchgenerering · Nano Banana batch-billedgenerator · masse-AI-videogenerator · auto-download af VEO-videoer · Google Flow Chrome-udvidelse.

---

## 📑 Indholdsfortegnelse

- [Hvorfor VEO Automation](#-hvorfor-veo-automation)
- [Nøglefunktioner](#-nøglefunktioner)
- [Installation](#-installation)
- [Hurtig start](#-hurtig-start)
- [Genereringstilstande](#-genereringstilstande)
- [Indstillingsreference](#️-indstillingsreference)
- [Tips & bedste praksis](#-tips--bedste-praksis)
- [Fejlfinding](#-fejlfinding)
- [FAQ](#-faq)
- [Privatliv & tilladelser](#-privatliv--tilladelser)
- [Priser](#-priser)

---

## 🚀 Hvorfor VEO Automation

Google Flow er kraftfuldt, men den officielle brugerflade tvinger dig til at køre **én prompt ad gangen** og downloade **én fil ad gangen**. Hvis du producerer indhold i stor skala — kortformatvideo, marketingmateriale, storyboards, produktbilleder — bliver den manuelle løkke flaskehalsen.

VEO Automation fjerner den:

- **Indsæt en liste, og gå din vej.** Smid snesevis eller hundredvis af prompts ind, og udvidelsen behandler dem sekventielt med genforsøg, mens du laver noget andet.
- **VEO 3-video *og* Nano Banana-billeder i ét værktøj.** De fleste automatiseringer rører kun video. Denne batcher både Google Flows videomodeller og Nano Banana-billedmodellen fra ét enkelt sidepanel.
- **Filer lander automatisk på disken.** Hver færdig video og hvert billede omdøbes og gemmes i en mappe pr. projekt — ingen højreklik-og-gem-maraton.

Hvis du søgte efter et *Google Flow-batchværktøj*, en *VEO 3-massegenerator* eller en måde at *auto-downloade Nano Banana-billeder* på, er det præcis det, dette er bygget til.

---

## ✨ Nøglefunktioner

| Funktion | Hvad den gør |
| --- | --- |
| 🚀 **Batch-kø** | Tilføj ubegrænset mange prompts til en venteliste; opgaverne kører automatisk efter hinanden. |
| 📝 **Tekst-til-video (VEO 3)** | Indsæt prompts eller upload en `.txt`-fil med hundredvis af linjer for at masseproducere videoer. |
| 🖼️ **Billede-til-video (VEO 3)** | Giv stillbilleder liv med start-frame-/slut-frame-styring. |
| 🎨 **Tekst-til-billede (Nano Banana)** | Generér billeder ud fra tekstbeskrivelser i store mængder. |
| 🔄 **Billede-til-billede (Nano Banana)** | Transformér eller redigér referencebilleder i stor skala. |
| 💾 **Auto-download** | Gemmer færdige videoer og billeder på din maskine med det samme, organiseret efter projektmappe. |
| 🔁 **Auto-genforsøg** | Netværkshikke eller "creation failed" hos Google? Den venter og prøver igen automatisk. |
| 🔗 **Klipsammenkædning (concat)** | Sy 8-sekunders-segmenter sammen til længere, sammenhængende videoer. |
| ⚙️ **Dyb tilpasning** | Vælg model, billedformat (16:9 / 9:16 / 1:1), output pr. prompt (1–4), samtidighed og forsinkelse pr. prompt. |
| 🌍 **7 sprog** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Installation

### Chrome Web Store (anbefales)

1. Åbn [**VEO Automation-siden**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=da) i Chrome Web Store.
2. Klik på **Føj til Chrome** → **Tilføj udvidelse**.
3. Fastgør udvidelsen: klik på puslespilsbrik-ikonet i Chromes værktøjslinje og derefter på nålen ved siden af **VEO Automation**, så den er ét klik væk næste gang.

> **Kompatibilitet:** Chrome 137+ (og Chromium-baserede browsere som Edge og Brave). Udvidelsen åbner som et **sidepanel** ved siden af Google Flow.

---

## ⚡ Hurtig start

1. **Åbn Google Flow.** Gå til [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) og åbn (eller opret) et projekt. Udvidelsen aktiveres kun på Flow-projektsider.
2. **Åbn sidepanelet.** Klik på VEO Automation-ikonet. Log ind for at låse op for din daglige kvote.
3. **Vælg en tilstand.** Vælg en af de fem genereringstilstande (nedenfor).
4. **Tilføj dine prompts.** Skriv dem, eller upload en `.txt`-fil.
5. **Klik på Kør.** Se køen behandle hver opgave, prøve igen ved fejl og auto-downloade resultaterne.

> ℹ️ **Bemærkning om "debugging"-banneret.** Mens udvidelsen kører, viser Chrome en bjælke øverst med teksten *"… is being debugged"*. Det er nødvendigt: Google Flow accepterer kun ægte, betroet brugerinput, så udvidelsen styrer siden via Chromes officielle debugging-grænseflade. Det er ikke malware — det er prisen for pålidelig automatisering. Luk ikke banneret, mens et batch kører.

---

## 🎛️ Genereringstilstande

### 1. Tekst-til-video — VEO 3

Masseproducér videoer direkte fra tekst.

1. Vælg **Tekst-til-video**.
2. Indtast prompts i feltet (adskil hver prompt med en **tom linje**) **eller** klik på **Upload .txt** for at importere en prompt-liste.
3. Indstil varigheden (enkelt 8-sekunders-klip eller **Concat** til længere sammenkædede videoer).
4. Klik på **Kør**.

**Eksempel på prompt-liste:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Billede-til-video — VEO 3

Giv stillbilleder liv.

1. Vælg **Billede-til-video**.
2. Klik på **Vælg billeder** (multivalg understøttes), og træk for at omarrangere efter navn, dato eller egen rækkefølge.
3. Skriv en prompt pr. billede (adskilt af tom linje).
4. Vælg varighed, og klik derefter på **Kør**.

> **Tip:** Brug en start-frame + slut-frame til at styre, hvordan bevægelsen begynder og slutter. Konfigurér 1–2 billeder pr. prompt under Indstillinger.

### 3. Tekst-til-billede — Nano Banana

Generér billeder ud fra beskrivelser, i store mængder.

1. Vælg **Tekst-til-billede**.
2. Indtast detaljerede billed-prompts (adskilt af tom linje).
3. Indstil billedformat og billedkvalitet under Indstillinger.
4. **Kør** — hvert billede auto-downloades i den opløsning, du har valgt (1K / 2K / 4K).

### 4. Billede-til-billede — Nano Banana

Redigér eller omstilér referencebilleder i stor skala.

1. Vælg **Billede-til-billede**.
2. Upload kildebilleder.
3. Skriv transformations-prompts (f.eks. *"same character, cyberpunk outfit, rooftop at night"*).
4. **Kør** for at generere variationer baseret på dine referencer.

> **Match figurer automatisk efter filnavn (valgfrit):** navngiv dine referencer `dog.png`, `cat.png`, `duck.png`. En prompt, der nævner *"dog playing with cat"*, henter automatisk `dog.png` og `cat.png`. Perfekt til at holde figurer konsistente på tværs af en serie.

### 5. Køstyring

- Se hver ventende opgave i **Prompt-køen**.
- **Fjern** opgaver, du ikke længere har brug for, eller **stop** et kørende batch.
- Følg fremdriften i realtid pr. prompt.

---

## ⚙️ Indstillingsreference

Åbn fanen **Indstillinger** for at finjustere adfærden.

**Generelt**
- **Standardtilstand** — vælges automatisk, hver gang du åbner panelet.
- **Standardbilledformat** — 16:9, 9:16 eller 1:1.
- **Output pr. prompt** — 1–4 videoer/billeder pr. prompt.
- **Samtidige prompts** — kør 1–6 prompts på samme tid.
- **Prompt-forsinkelse** — vent 0–300 s mellem prompts for at lette serverbelastningen.

**Modeller**
- **Videomodel** — vælg din VEO-model (f.eks. VEO 3 / VEO 3 Fast).
- **Billedmodel** — Nano Banana til tekst-til-billede og billede-til-billede.

**Download**
- **Videokvalitet** — 720p, 1080p eller fra.
- **Billedkvalitet** — 1K, 2K, 4K eller fra.
- Filer gemmes i Chromes Downloads-mappe, én undermappe pr. projekt.

**Avanceret**
- **Maks. genforsøg** — 1–20 forsøg ved fejl.
- **Standard-videoframe** — 8 s eller Concat.
- **Maks. billeder pr. prompt** — indstilles pr. tilstand.
- **Sprog** — skift brugerfladen mellem 7 sprog.

---

## 💡 Tips & bedste praksis

**At skrive prompts**
- Vær specifik omkring motiv, stil, kamerabevægelse og belysning.
- Engelske prompts plejer at være de mest pålidelige på Google Flow.
- Adskil prompts med en enkelt tom linje.

**Gennemløb vs. stabilitet**
- Uden for spidsbelastning: ~3 samtidige prompts fungerer godt.
- I spidsbelastningstimer: gå ned til 2, og hæv forsinkelsen til ~30 s — færre "creation failed"-fejl.
- Mere samtidighed = hurtigere, men mindre stabilt; finjustér efter smag.

**Håndtering af aktiver**
- Navngiv referencebilleder tydeligt, så automatisk matchning virker.
- Hold dig til PNG / JPG / GIF, helst under 10 MB hver.

**Pålidelighed**
- Lad **Auto-genforsøg** være slået til ved uovervågede natbatches.
- Højere forsinkelse = lettere serverbelastning = færre fejl.

---

## 🔧 Fejlfinding

| Symptom | Årsag & løsning |
| --- | --- |
| **Udvidelsen gør ingenting** | Du skal være på en Google Flow-**projektside**. Bekræft, at udvidelsen er aktiveret, opdater siden, og åbn panelet igen. |
| **"Cannot create video"** | Google Flow er midlertidigt overbelastet. Bare rolig — udvidelsen venter og prøver igen ca. hvert 30. s, indtil der bliver en ledig plads. |
| **Videoer/billeder vil ikke downloade** | I Chrome: **Indstillinger → Downloads → slå fra** *"Spørg, hvor hver fil skal gemmes, før der downloades."* Tjek derefter downloadkvaliteten under Indstillinger igen. |
| **"Policy error"** | Din prompt eller dit billede udløste Googles indholdspolitik. Værktøjet springer den opgave over og går automatisk videre til den næste. |
| **Genereringen bliver ved med at fejle** | Tjek din forbindelse, bekræft at prompts er gyldige, hæv Maks. genforsøg, og gennemgå browserkonsollen for spor. |
| **Siden zoomede ud af sig selv** | Tilsigtet — værktøjet justerer zoom, så det præcist kan finde knapper. Ændr ikke zoom manuelt, mens et batch kører. |
| **"Being debugged"-banneret forsvinder ikke** | Forventet under kørsel (se Hurtig start). Det forsvinder, når batchet er færdigt, eller du stopper det. |

---

## ❓ FAQ

**Er VEO Automation tilknyttet Google?**
Nej. Det er et uafhængigt tredjepartsværktøj, der automatiserer den offentlige Google Flow-webapp. Det er ikke tilknyttet, godkendt af eller forbundet med Google.

**Hvad er Nano Banana?**
Nano Banana er billedmodellen, der er tilgængelig via Google Flow. VEO Automation lader dig batch-generere og auto-downloade Nano Banana-billeder sammen med dine VEO 3-videoer — fra den samme kø.

**Kan jeg virkelig generere hundredvis af videoer på én gang?**
Ja. Upload en `.txt`-fil med prompts (eller indsæt en lang liste), og køen behandler dem én efter én med automatiske genforsøg. Det praktiske gennemløb afhænger af Google Flows belastning og dine indstillinger for samtidighed/forsinkelse.

**Virker det til kortformat-lodret video?**
Ja — sæt billedformatet til **9:16** til TikTok / Reels / Shorts, **16:9** til YouTube eller **1:1** til kvadratisk.

**Hvor havner mine filer?**
I din Chrome Downloads-mappe, organiseret i én undermappe pr. projekt, automatisk omdøbt, så de er nemme at sortere.

**Har jeg brug for en API-nøgle?**
Nej. Den styrer din egen indloggede Google Flow-session i browseren — ingen separat API-nøgle eller udviklerkonto påkrævet.

**Sendes mine data nogen steder hen?**
Dine prompts, billeder og videoer behandles i din browser på Google Flow. Udvidelsen gemmer indstillinger lokalt. Se [Privatliv & tilladelser](#-privatliv--tilladelser).

**Hvilke browsere understøttes?**
Chrome 137+ og Chromium-baserede browsere (Edge, Brave). Et sidepanel er påkrævet.

---

## 🔒 Privatliv & tilladelser

- **Kører i din browser.** Automatiseringen sker på din egen Google Flow-session.
- **Minimale data.** Indstillinger gemmes i Chromes lokale lager. Udvidelsen sælger eller indsamler ikke dit kreative indhold.
- **Afgrænsede tilladelser.** Hostadgang er begrænset til `labs.google/*` (til at automatisere Flow) og udvidelsens eget backend (til login og kvote).
- **Debugger-tilladelsen** bruges udelukkende til at sende betroede inputhændelser til Google Flow, som siden kræver — se [Hurtig start](#-hurtig-start).

Fulde detaljer: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Priser

VEO Automation er **freemium**:

- **Gratis** — en daglig genereringskvote, der nulstilles hver dag. Perfekt til at prøve det af og let brug.
- **Pro** — højere eller ubegrænset kvote til superbrugere, der kører store batches.

Log ind i sidepanelet for at se din aktuelle kvote. Administrér dit abonnement på [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Links

- **Installer:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=da)
- **Website:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Ansvarsfraskrivelse: VEO Automation er et uafhængigt projekt og er **ikke** tilknyttet, godkendt af eller forbundet med Google eller Google Flow-teamet. "VEO", "Nano Banana", "Google Flow" og "Google" er varemærker tilhørende Google LLC. Brug af dette værktøj er underlagt Googles servicevilkår._

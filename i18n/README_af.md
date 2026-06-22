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

[![Installeer op Chrome Web Store](https://img.shields.io/badge/⬇_Install-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=af)
[![Webwerf](https://img.shields.io/badge/🌐_Website-Visit-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Bondel-outomatisering van Google Flow vir VEO 3-video's en Nano Banana-beelde

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** is die Chrome-uitbreiding wat [Google Flow](https://labs.google/fx/tools/flow) in 'n bondelgenerasiestudio verander. Stel honderde aanwysings in 'n tou, genereer **VEO 3**-video's en **Nano Banana**-beelde in grootmaat, en laai elke resultaat outomaties af — geen oppas van een aanwysing op 'n slag meer nie.

**Sleutelwoorde wat hierdie gids dek:** Google Flow-outomatisering · VEO-outomatisering · VEO 3-bondelgenerasie · Nano Banana-bondelbeeldgenerator · grootmaat-KI-videogenerator · outomatiese aflaai van VEO-video's · Google Flow Chrome-uitbreiding.

---

## 📑 Inhoudsopgawe

- [Waarom VEO Automation](#-waarom-veo-automation)
- [Kernfunksies](#-kernfunksies)
- [Installasie](#-installasie)
- [Vinnige Begin](#-vinnige-begin)
- [Generasiemodusse](#️-generasiemodusse)
- [Verwysing vir Instellings](#️-verwysing-vir-instellings)
- [Wenke & Beste Praktyke](#-wenke--beste-praktyke)
- [Probleemoplossing](#-probleemoplossing)
- [FAQ](#-faq)
- [Privaatheid & Toestemmings](#-privaatheid--toestemmings)
- [Pryse](#-pryse)

---

## 🚀 Waarom VEO Automation

Google Flow is kragtig, maar die amptelike koppelvlak laat jou **een aanwysing op 'n slag** uitvoer en **een lêer op 'n slag** aflaai. As jy inhoud op skaal vervaardig — kortvormvideo, bemarkingskreatief, draaiboeke, produkbeelde — is daardie handmatige siklus die bottelnek.

VEO Automation verwyder dit:

- **Plak 'n lys, stap weg.** Sit dosyne of honderde aanwysings in en die uitbreiding verwerk hulle opeenvolgend, met herpogings, terwyl jy iets anders doen.
- **VEO 3-video *en* Nano Banana-beelde in een hulpmiddel.** Die meeste outomatiserings raak slegs aan video. Hierdie een bondel beide Google Flow se videomodelle en die Nano Banana-beeldmodel vanuit 'n enkele sypaneel.
- **Lêers beland outomaties op die skyf.** Elke voltooide video en beeld word hernoem en in 'n gids per projek gestoor — geen regs-klik-stoor-marathon nie.

As jy gesoek het na 'n *Google Flow-bondelhulpmiddel*, 'n *VEO 3-grootmaatgenerator*, of 'n manier om *Nano Banana-beelde outomaties af te laai*, dan is dit presies daarvoor gebou.

---

## ✨ Kernfunksies

| Funksie | Wat dit doen |
| --- | --- |
| 🚀 **Bondeltou** | Voeg onbeperkte aanwysings by 'n waglys; take loop een na die ander, outomaties. |
| 📝 **Teks-na-Video (VEO 3)** | Plak aanwysings of laai 'n `.txt`-lêer met honderde reëls op om video's in grootmaat te vervaardig. |
| 🖼️ **Beeld-na-Video (VEO 3)** | Animeer stilbeelde met begin-raam- / eind-raam-beheer. |
| 🎨 **Teks-na-Beeld (Nano Banana)** | Genereer beelde uit teksbeskrywings in grootmaat. |
| 🔄 **Beeld-na-Beeld (Nano Banana)** | Transformeer of redigeer verwysingsbeelde op skaal. |
| 💾 **Outomatiese aflaai** | Stoor voltooide video's en beelde onmiddellik op jou masjien, georganiseer per projekgids. |
| 🔁 **Outomatiese herprobeer** | Netwerkhakkel of "creation failed" aan Google se kant? Dit wag en probeer outomaties weer. |
| 🔗 **Greepketting (concat)** | Voeg segmente van 8 sekondes saam tot langer aaneenlopende video's. |
| ⚙️ **Diep aanpassing** | Kies model, beeldverhouding (16:9 / 9:16 / 1:1), uitsette per aanwysing (1–4), gelyktydigheid en vertraging per aanwysing. |
| 🌍 **7 tale** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Installasie

### Chrome Web Store (aanbeveel)

1. Maak die [**VEO Automation-lys**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=af) in die Chrome Web Store oop.
2. Klik **Add to Chrome** → **Add extension**.
3. Speld die uitbreiding vas: klik op die legkaartstuk-ikoon in Chrome se nutsbalk, dan die speld langs **VEO Automation**, sodat dit volgende keer een klik weg is.

> **Verenigbaarheid:** Chrome 137+ (en Chromium-gebaseerde blaaiers soos Edge en Brave). Die uitbreiding maak as 'n **sypaneel** langs Google Flow oop.

---

## ⚡ Vinnige Begin

1. **Maak Google Flow oop.** Gaan na [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) en maak (of skep) 'n projek oop. Die uitbreiding aktiveer slegs op Flow-projekbladsye.
2. **Maak die sypaneel oop.** Klik op die VEO Automation-ikoon. Meld aan om jou daaglikse kwota te ontsluit.
3. **Kies 'n modus.** Kies een van die vyf generasiemodusse (hieronder).
4. **Voeg jou aanwysings by.** Tik hulle, of laai 'n `.txt`-lêer op.
5. **Klik Run.** Kyk hoe die tou elke taak verwerk, by foute weer probeer, en resultate outomaties aflaai.

> ℹ️ **Let op die "debugging"-baan.** Terwyl die uitbreiding loop, wys Chrome 'n *"… is being debugged"*-baan bo-aan. Dit is nodig: Google Flow aanvaar slegs egte, vertroude gebruikersinsette, dus dryf die uitbreiding die bladsy deur Chrome se amptelike ontfoutingskoppelvlak. Dit is nie wanware nie — dit is die prys van betroubare outomatisering. Moenie die baan toemaak terwyl 'n bondel loop nie.

---

## 🎛️ Generasiemodusse

### 1. Teks-na-Video — VEO 3

Vervaardig video's in grootmaat reguit uit teks.

1. Kies **Text-to-Video**.
2. Voer aanwysings in die boks in (skei elke aanwysing met 'n **leë reël**) **of** klik **Upload .txt** om 'n aanwysingslys in te voer.
3. Stel die duur in (enkele 8s-greep, of **Concat** vir langer gekettingde video's).
4. Klik **Run**.

**Voorbeeld-aanwysingslys:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Beeld-na-Video — VEO 3

Bring stilrame tot lewe.

1. Kies **Image-to-Video**.
2. Klik **Select images** (meervoudige keuse ondersteun) en sleep om te herorden volgens naam, datum of aangepaste volgorde.
3. Skryf 'n aanwysing per beeld (deur 'n leë reël geskei).
4. Kies die duur, dan **Run**.

> **Wenk:** Gebruik 'n beginraam + eindraam om te beheer hoe die beweging begin en eindig. Stel 1–2 beelde per aanwysing in Settings in.

### 3. Teks-na-Beeld — Nano Banana

Genereer beelde uit beskrywings, in grootmaat.

1. Kies **Text-to-Image**.
2. Voer gedetailleerde beeldaanwysings in (deur 'n leë reël geskei).
3. Stel beeldverhouding en beeldgehalte in Settings in.
4. **Run** — elke beeld laai outomaties af teen jou gekose resolusie (1K / 2K / 4K).

### 4. Beeld-na-Beeld — Nano Banana

Redigeer of herstileer verwysingsbeelde op skaal.

1. Kies **Image-to-Image**.
2. Laai bronbeelde op.
3. Skryf transformasie-aanwysings (bv. *"same character, cyberpunk outfit, rooftop at night"*).
4. **Run** om variasies te genereer op grond van jou verwysings.

> **Pas karakters outomaties op grond van lêernaam (opsioneel):** noem jou verwysings `dog.png`, `cat.png`, `duck.png`. 'n Aanwysing wat *"dog playing with cat"* noem, trek outomaties `dog.png` en `cat.png` in. Perfek om karakters konsekwent te hou regdeur 'n reeks.

### 5. Toubestuur

- Sien elke hangende taak in die **Prompt Queue**.
- **Verwyder** take wat jy nie meer nodig het nie, of **Stop** 'n lopende bondel.
- Volg intydse vordering per aanwysing.

---

## ⚙️ Verwysing vir Instellings

Maak die **Settings**-oortjie oop om gedrag fyn af te stel.

**Algemeen**
- **Verstekmodus** — outomaties gekies elke keer wat jy die paneel oopmaak.
- **Verstekbeeldverhouding** — 16:9, 9:16 of 1:1.
- **Uitsette per aanwysing** — 1–4 video's/beelde per aanwysing.
- **Gelyktydige aanwysings** — loop 1–6 aanwysings op dieselfde tyd.
- **Aanwysingsvertraging** — wag 0–300s tussen aanwysings om bedienerlas te verlig.

**Modelle**
- **Videomodel** — kies jou VEO-model (bv. VEO 3 / VEO 3 Fast).
- **Beeldmodel** — Nano Banana vir teks-na-beeld en beeld-na-beeld.

**Aflaai**
- **Videogehalte** — 720p, 1080p, of af.
- **Beeldgehalte** — 1K, 2K, 4K, of af.
- Lêers stoor na Chrome se Downloads-gids, een subgids per projek.

**Gevorderd**
- **Maks. herpogings** — 1–20 pogings by mislukking.
- **Verstekvideoraam** — 8s of Concat.
- **Maks. beelde per aanwysing** — stel per modus in.
- **Taal** — skakel die koppelvlak tussen 7 tale.

---

## 💡 Wenke & Beste Praktyke

**Aanwysings skryf**
- Wees spesifiek oor onderwerp, styl, kamerabeweging en beligting.
- Engelse aanwysings is geneig om die betroubaarste op Google Flow te wees.
- Skei aanwysings met 'n enkele leë reël.

**Deurset teenoor stabiliteit**
- Buite spitstye: ~3 gelyktydige aanwysings werk goed.
- Spitstye: laat sak na 2 en verhoog die vertraging tot ~30s — minder "creation failed"-foute.
- Meer gelyktydigheid = vinniger maar minder stabiel; stel na smaak af.

**Bestuur van bates**
- Noem verwysingsbeelde duidelik sodat outomatiese passing werk.
- Hou by PNG / JPG / GIF, verkieslik onder 10 MB elk.

**Betroubaarheid**
- Laat **Auto-retry** aan vir onbewaakte oornagbondels.
- Hoër vertraging = ligter bedienerlas = minder mislukkings.

---

## 🔧 Probleemoplossing

| Simptoom | Oorsaak & oplossing |
| --- | --- |
| **Uitbreiding doen niks** | Jy moet op 'n Google Flow-**projek**bladsy wees. Bevestig dat die uitbreiding geaktiveer is, herlaai, en maak die paneel weer oop. |
| **"Cannot create video"** | Google Flow is tydelik oorlaai. Moenie bekommerd wees nie — die uitbreiding wag en probeer elke ~30s weer totdat 'n gleuf vrykom. |
| **Video's/beelde wil nie aflaai nie** | In Chrome: **Settings → Downloads → skakel af** *"Ask where to save each file before downloading."* Kontroleer dan weer die aflaaigehalte in Settings. |
| **"Policy error"** | Jou aanwysing of beeld het Google se inhoudbeleid oortree. Die hulpmiddel slaan daardie taak oor en gaan outomaties na die volgende. |
| **Generasie bly misluk** | Kontroleer jou verbinding, verifieer dat aanwysings geldig is, verhoog Max retries, en hersien die blaaierkonsole vir leidrade. |
| **Die bladsy het vanself uitgezoom** | Doelbewus — die hulpmiddel pas zoem aan sodat dit knoppies presies kan opspoor. Moenie zoem handmatig verander terwyl 'n bondel loop nie. |
| **"Being debugged"-baan wil nie weggaan nie** | Verwag terwyl dit loop (sien Vinnige Begin). Dit verdwyn wanneer die bondel klaar is of jy dit stop. |

---

## ❓ FAQ

**Is VEO Automation met Google geaffilieer?**
Nee. Dit is 'n onafhanklike derdeparty-hulpmiddel wat die publieke Google Flow-webtoepassing outomatiseer. Dit is nie met Google geaffilieer, deur Google onderskryf of aan Google verbonde nie.

**Wat is Nano Banana?**
Nano Banana is die beeldmodel wat deur Google Flow beskikbaar is. VEO Automation laat jou Nano Banana-beelde langs jou VEO 3-video's in bondel genereer en outomaties aflaai — vanuit dieselfde tou.

**Kan ek werklik honderde video's gelyktydig genereer?**
Ja. Laai 'n `.txt`-lêer met aanwysings op (of plak 'n lang lys) en die tou verwerk hulle een vir een met outomatiese herpogings. Praktiese deurset hang af van Google Flow se las en jou gelyktydigheids-/vertraginginstellings.

**Werk dit vir kortvorm-vertikale video?**
Ja — stel die beeldverhouding op **9:16** vir TikTok / Reels / Shorts, **16:9** vir YouTube, of **1:1** vir vierkant.

**Waarheen gaan my lêers?**
Na jou Chrome Downloads-gids, georganiseer in een subgids per projek, outomaties hernoem sodat hulle maklik is om te sorteer.

**Het ek 'n API-sleutel nodig?**
Nee. Dit dryf jou eie aangemelde Google Flow-sessie in die blaaier — geen aparte API-sleutel of ontwikkelaarrekening nodig nie.

**Word my data enige plek heen gestuur?**
Jou aanwysings, beelde en video's word in jou blaaier op Google Flow verwerk. Die uitbreiding stoor instellings plaaslik. Sien [Privaatheid & Toestemmings](#-privaatheid--toestemmings).

**Watter blaaiers word ondersteun?**
Chrome 137+ en Chromium-gebaseerde blaaiers (Edge, Brave). 'n Sypaneel is nodig.

---

## 🔒 Privaatheid & Toestemmings

- **Loop in jou blaaier.** Outomatisering vind op jou eie Google Flow-sessie plaas.
- **Minimale data.** Instellings word in Chrome se plaaslike berging gestoor. Die uitbreiding verkoop of oes nie jou kreatiewe inhoud nie.
- **Beperkte toestemmings.** Gasheertoegang is beperk tot `labs.google/*` (om Flow te outomatiseer) en die uitbreiding se eie agterkant (vir aanmelding en kwota).
- **Die debugger-toestemming** word slegs gebruik om vertroude insetgebeurtenisse na Google Flow te stuur, wat die bladsy vereis — sien [Vinnige Begin](#-vinnige-begin).

Volle besonderhede: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Pryse

VEO Automation is **freemium**:

- **Free** — 'n daaglikse generasiekwota wat elke dag terugstel. Wonderlik om dit uit te probeer en vir ligte gebruik.
- **Pro** — hoër of onbeperkte kwota vir kragtige gebruikers wat groot bondels loop.

Meld in die sypaneel aan om jou huidige kwota te sien. Bestuur jou plan by [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Skakels

- **Installeer:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=af)
- **Webwerf:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Vrywaring: VEO Automation is 'n onafhanklike projek en is **nie** met Google of die Google Flow-span geaffilieer, deur hulle onderskryf of aan hulle verbonde nie. "VEO", "Nano Banana", "Google Flow" en "Google" is handelsmerke van Google LLC. Gebruik van hierdie hulpmiddel is onderworpe aan Google se diensvoorwaardes._

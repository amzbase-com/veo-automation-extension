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

[![Installeren in de Chrome Web Store](https://img.shields.io/badge/⬇_Installeren-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=nl)
[![Website](https://img.shields.io/badge/🌐_Website-Bezoeken-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Batchgewijze Google Flow-automatisering voor VEO 3-video's & Nano Banana-afbeeldingen

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** is de Chrome-extensie die [Google Flow](https://labs.google/fx/tools/flow) verandert in een studio voor batchgewijze generatie. Zet honderden prompts in de wachtrij, genereer **VEO 3**-video's en **Nano Banana**-afbeeldingen in bulk en download elk resultaat automatisch — geen prompt voor prompt meer babysitten.

**Trefwoorden die deze gids behandelt:** Google Flow-automatisering · VEO-automatisering · VEO 3 batchgeneratie · Nano Banana batch-afbeeldingsgenerator · bulk AI-videogenerator · VEO-video's automatisch downloaden · Google Flow Chrome-extensie.

---

## 📑 Inhoudsopgave

- [Waarom VEO Automation](#-waarom-veo-automation)
- [Belangrijkste functies](#-belangrijkste-functies)
- [Installatie](#-installatie)
- [Snelstart](#-snelstart)
- [Generatiemodi](#-generatiemodi)
- [Instellingenreferentie](#️-instellingenreferentie)
- [Tips & beste praktijken](#-tips--beste-praktijken)
- [Probleemoplossing](#-probleemoplossing)
- [FAQ](#-faq)
- [Privacy & machtigingen](#-privacy--machtigingen)
- [Prijzen](#-prijzen)

---

## 🚀 Waarom VEO Automation

Google Flow is krachtig, maar de officiële interface dwingt je om **één prompt tegelijk** uit te voeren en **één bestand tegelijk** te downloaden. Als je op grote schaal content produceert — korte video's, marketingcreatives, storyboards, productfoto's — wordt die handmatige lus de bottleneck.

VEO Automation neemt die weg:

- **Plak een lijst, loop weg.** Gooi er tientallen of honderden prompts in en de extensie verwerkt ze achtereenvolgens, met nieuwe pogingen, terwijl jij iets anders doet.
- **VEO 3-video *én* Nano Banana-afbeeldingen in één tool.** De meeste automatiseringen raken alleen video aan. Deze verwerkt zowel de videomodellen van Google Flow als het beeldmodel Nano Banana batchgewijs vanuit één zijpaneel.
- **Bestanden belanden automatisch op schijf.** Elke voltooide video en afbeelding wordt hernoemd en opgeslagen in een map per project — geen rechtsklik-opslaan-marathon meer.

Als je hebt gezocht naar een *Google Flow batch-tool*, een *VEO 3 bulkgenerator* of een manier om *Nano Banana-afbeeldingen automatisch te downloaden*, dan is dit daar precies voor gebouwd.

---

## ✨ Belangrijkste functies

| Functie | Wat het doet |
| --- | --- |
| 🚀 **Batch-wachtrij** | Voeg onbeperkt prompts toe aan een wachtlijst; taken lopen automatisch na elkaar. |
| 📝 **Tekst-naar-video (VEO 3)** | Plak prompts of upload een `.txt`-bestand met honderden regels om video's massaal te produceren. |
| 🖼️ **Afbeelding-naar-video (VEO 3)** | Breng stilstaande beelden tot leven met start-frame- / end-frame-besturing. |
| 🎨 **Tekst-naar-afbeelding (Nano Banana)** | Genereer afbeeldingen uit tekstbeschrijvingen in bulk. |
| 🔄 **Afbeelding-naar-afbeelding (Nano Banana)** | Transformeer of bewerk referentieafbeeldingen op schaal. |
| 💾 **Automatisch downloaden** | Slaat voltooide video's en afbeeldingen direct op je computer op, geordend per projectmap. |
| 🔁 **Automatisch opnieuw proberen** | Netwerkhapering of "aanmaken mislukt" aan Googles kant? Het wacht en probeert automatisch opnieuw. |
| 🔗 **Clip-aaneenschakeling (concat)** | Voeg segmenten van 8 seconden samen tot langere, doorlopende video's. |
| ⚙️ **Diepgaande aanpassing** | Kies model, beeldverhouding (16:9 / 9:16 / 1:1), uitvoer per prompt (1–4), gelijktijdigheid en vertraging per prompt. |
| 🌍 **7 talen** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Installatie

### Chrome Web Store (aanbevolen)

1. Open de [**VEO Automation-vermelding**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=nl) in de Chrome Web Store.
2. Klik op **Toevoegen aan Chrome** → **Extensie toevoegen**.
3. Maak de extensie vast: klik op het puzzelstukpictogram in de werkbalk van Chrome en daarna op de speld naast **VEO Automation**, zodat hij de volgende keer met één klik bereikbaar is.

> **Compatibiliteit:** Chrome 137+ (en op Chromium gebaseerde browsers zoals Edge en Brave). De extensie opent als een **zijpaneel** naast Google Flow.

---

## ⚡ Snelstart

1. **Open Google Flow.** Ga naar [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) en open (of maak) een project. De extensie wordt alleen geactiveerd op Flow-projectpagina's.
2. **Open het zijpaneel.** Klik op het VEO Automation-pictogram. Meld je aan om je dagelijkse quotum te ontgrendelen.
3. **Kies een modus.** Kies een van de vijf generatiemodi (hieronder).
4. **Voeg je prompts toe.** Typ ze in of upload een `.txt`-bestand.
5. **Klik op Uitvoeren.** Bekijk hoe de wachtrij elke taak verwerkt, bij fouten opnieuw probeert en resultaten automatisch downloadt.

> ℹ️ **Let op de "debugging"-banner.** Terwijl de extensie draait, toont Chrome bovenaan een balk met *"… wordt gedebugd"*. Dit is vereist: Google Flow accepteert alleen echte, vertrouwde gebruikersinvoer, dus stuurt de extensie de pagina aan via de officiële debugging-interface van Chrome. Het is geen malware — het is de prijs van betrouwbare automatisering. Sluit de banner niet terwijl een batch loopt.

---

## 🎛️ Generatiemodi

### 1. Tekst-naar-video — VEO 3

Produceer video's massaal rechtstreeks uit tekst.

1. Selecteer **Tekst-naar-video**.
2. Voer prompts in het vak in (scheid elke prompt met een **lege regel**) **of** klik op **.txt uploaden** om een promptlijst te importeren.
3. Stel de duur in (enkele clip van 8 s, of **Concat** voor langere aaneengeschakelde video's).
4. Klik op **Uitvoeren**.

**Voorbeeld van een promptlijst:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Afbeelding-naar-video — VEO 3

Breng stilstaande beelden tot leven.

1. Selecteer **Afbeelding-naar-video**.
2. Klik op **Afbeeldingen selecteren** (meervoudige selectie ondersteund) en sleep om te herordenen op naam, datum of eigen volgorde.
3. Schrijf één prompt per afbeelding (gescheiden door een lege regel).
4. Kies de duur en klik dan op **Uitvoeren**.

> **Tip:** Gebruik een start-frame + end-frame om te bepalen hoe de beweging begint en eindigt. Stel 1–2 afbeeldingen per prompt in bij Instellingen.

### 3. Tekst-naar-afbeelding — Nano Banana

Genereer afbeeldingen uit beschrijvingen, in bulk.

1. Selecteer **Tekst-naar-afbeelding**.
2. Voer gedetailleerde afbeeldingsprompts in (gescheiden door een lege regel).
3. Stel beeldverhouding en beeldkwaliteit in bij Instellingen.
4. **Uitvoeren** — elke afbeelding wordt automatisch gedownload in de door jou gekozen resolutie (1K / 2K / 4K).

### 4. Afbeelding-naar-afbeelding — Nano Banana

Bewerk of restyle referentieafbeeldingen op schaal.

1. Selecteer **Afbeelding-naar-afbeelding**.
2. Upload bronafbeeldingen.
3. Schrijf transformatieprompts (bijv. *"zelfde personage, cyberpunk-outfit, dak bij nacht"*).
4. **Uitvoeren** om varianten te genereren op basis van je referenties.

> **Personages automatisch matchen op bestandsnaam (optioneel):** geef je referenties de namen `dog.png`, `cat.png`, `duck.png`. Een prompt die *"dog playing with cat"* noemt, haalt automatisch `dog.png` en `cat.png` erbij. Perfect om personages consistent te houden door een serie heen.

### 5. Wachtrijbeheer

- Bekijk elke openstaande taak in de **Prompt-wachtrij**.
- **Verwijder** taken die je niet meer nodig hebt, of **stop** een lopende batch.
- Volg de voortgang per prompt in realtime.

---

## ⚙️ Instellingenreferentie

Open het tabblad **Instellingen** om het gedrag af te stemmen.

**Algemeen**
- **Standaardmodus** — automatisch geselecteerd telkens als je het paneel opent.
- **Standaard beeldverhouding** — 16:9, 9:16 of 1:1.
- **Uitvoer per prompt** — 1–4 video's/afbeeldingen per prompt.
- **Gelijktijdige prompts** — voer 1–6 prompts tegelijk uit.
- **Promptvertraging** — wacht 0–300 s tussen prompts om de serverbelasting te verlichten.

**Modellen**
- **Videomodel** — kies je VEO-model (bijv. VEO 3 / VEO 3 Fast).
- **Beeldmodel** — Nano Banana voor tekst-naar-afbeelding en afbeelding-naar-afbeelding.

**Download**
- **Videokwaliteit** — 720p, 1080p of uit.
- **Beeldkwaliteit** — 1K, 2K, 4K of uit.
- Bestanden worden opgeslagen in de Downloads-map van Chrome, één submap per project.

**Geavanceerd**
- **Max. nieuwe pogingen** — 1–20 pogingen bij een fout.
- **Standaard-videoframe** — 8 s of Concat.
- **Max. afbeeldingen per prompt** — per modus instelbaar.
- **Taal** — wissel de interface tussen 7 talen.

---

## 💡 Tips & beste praktijken

**Prompts schrijven**
- Wees specifiek over onderwerp, stijl, camerabeweging en belichting.
- Engelse prompts zijn doorgaans het betrouwbaarst op Google Flow.
- Scheid prompts met één enkele lege regel.

**Doorvoer vs. stabiliteit**
- Buiten piekuren: ~3 gelijktijdige prompts werkt goed.
- Tijdens piekuren: ga terug naar 2 en verhoog de vertraging naar ~30 s — minder "aanmaken mislukt"-fouten.
- Meer gelijktijdigheid = sneller maar minder stabiel; stem het af naar smaak.

**Assets beheren**
- Geef referentieafbeeldingen duidelijke namen zodat automatisch matchen werkt.
- Blijf bij PNG / JPG / GIF, idealiter elk onder de 10 MB.

**Betrouwbaarheid**
- Laat **Automatisch opnieuw proberen** aanstaan voor onbeheerde batches 's nachts.
- Hogere vertraging = lichtere serverbelasting = minder fouten.

---

## 🔧 Probleemoplossing

| Symptoom | Oorzaak & oplossing |
| --- | --- |
| **Extensie doet niets** | Je moet op een Google Flow-**projectpagina** zijn. Bevestig dat de extensie is ingeschakeld, vernieuw de pagina en open het paneel opnieuw. |
| **"Kan geen video maken"** | Google Flow is tijdelijk overbelast. Geen zorgen — de extensie wacht en probeert elke ~30 s opnieuw tot er een plek vrijkomt. |
| **Video's/afbeeldingen worden niet gedownload** | In Chrome: **Instellingen → Downloads → zet uit** *"Vragen waar elk bestand moet worden opgeslagen vóór het downloaden."* Controleer daarna de downloadkwaliteit opnieuw bij Instellingen. |
| **"Beleidsfout"** | Je prompt of afbeelding overtrad Googles inhoudsbeleid. De tool slaat die taak over en gaat automatisch naar de volgende. |
| **Generatie blijft mislukken** | Controleer je verbinding, verifieer dat de prompts geldig zijn, verhoog Max. nieuwe pogingen en bekijk de browserconsole voor aanwijzingen. |
| **De pagina is vanzelf uitgezoomd** | Bedoeld — de tool past de zoom aan zodat hij knoppen nauwkeurig kan vinden. Wijzig de zoom niet handmatig terwijl een batch loopt. |
| **"Wordt gedebugd"-banner verdwijnt niet** | Verwacht tijdens het draaien (zie Snelstart). Hij verdwijnt wanneer de batch klaar is of je hem stopt. |

---

## ❓ FAQ

**Is VEO Automation gelieerd aan Google?**
Nee. Het is een onafhankelijke tool van een derde partij die de openbare Google Flow-webapp automatiseert. Het is niet gelieerd aan, niet onderschreven door en niet verbonden met Google.

**Wat is Nano Banana?**
Nano Banana is het beeldmodel dat beschikbaar is via Google Flow. Met VEO Automation kun je Nano Banana-afbeeldingen batchgewijs genereren en automatisch downloaden — naast je VEO 3-video's, vanuit dezelfde wachtrij.

**Kan ik echt honderden video's tegelijk genereren?**
Ja. Upload een `.txt`-bestand met prompts (of plak een lange lijst) en de wachtrij verwerkt ze één voor één met automatische nieuwe pogingen. De praktische doorvoer hangt af van de belasting van Google Flow en je instellingen voor gelijktijdigheid/vertraging.

**Werkt het voor verticale korte video's?**
Ja — stel de beeldverhouding in op **9:16** voor TikTok / Reels / Shorts, **16:9** voor YouTube of **1:1** voor vierkant.

**Waar gaan mijn bestanden naartoe?**
Naar je Chrome Downloads-map, geordend in één submap per project, automatisch hernoemd zodat ze gemakkelijk te sorteren zijn.

**Heb ik een API-sleutel nodig?**
Nee. Het stuurt je eigen ingelogde Google Flow-sessie in de browser aan — geen aparte API-sleutel of ontwikkelaarsaccount vereist.

**Worden mijn gegevens ergens naartoe gestuurd?**
Je prompts, afbeeldingen en video's worden in je browser op Google Flow verwerkt. De extensie slaat instellingen lokaal op. Zie [Privacy & machtigingen](#-privacy--machtigingen).

**Welke browsers worden ondersteund?**
Chrome 137+ en op Chromium gebaseerde browsers (Edge, Brave). Een zijpaneel is vereist.

---

## 🔒 Privacy & machtigingen

- **Draait in je browser.** De automatisering vindt plaats in je eigen Google Flow-sessie.
- **Minimale gegevens.** Instellingen worden opgeslagen in de lokale opslag van Chrome. De extensie verkoopt of verzamelt je creatieve content niet.
- **Beperkte machtigingen.** Hosttoegang is beperkt tot `labs.google/*` (om Flow te automatiseren) en de eigen backend van de extensie (voor aanmelden en quotum).
- **De debugger-machtiging** wordt uitsluitend gebruikt om vertrouwde invoergebeurtenissen naar Google Flow te sturen, wat de pagina vereist — zie [Snelstart](#-snelstart).

Volledige details: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Prijzen

VEO Automation is **freemium**:

- **Gratis** — een dagelijks generatiequotum dat elke dag wordt gereset. Ideaal om uit te proberen en voor licht gebruik.
- **Pro** — hoger of onbeperkt quotum voor power-users die grote batches draaien.

Meld je aan in het zijpaneel om je huidige quotum te zien. Beheer je abonnement op [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Links

- **Installeren:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=nl)
- **Website:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Disclaimer: VEO Automation is een onafhankelijk project en is **niet** gelieerd aan, onderschreven door of verbonden met Google of het Google Flow-team. "VEO", "Nano Banana", "Google Flow" en "Google" zijn handelsmerken van Google LLC. Het gebruik van deze tool is onderworpen aan de servicevoorwaarden van Google._

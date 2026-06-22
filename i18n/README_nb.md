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

[![Installer fra Chrome Web Store](https://img.shields.io/badge/⬇_Installer-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=nb)
[![Nettsted](https://img.shields.io/badge/🌐_Nettsted-Besøk-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Batch-automatisering av Google Flow for VEO 3-videoer og Nano Banana-bilder

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** er Chrome-utvidelsen som gjør [Google Flow](https://labs.google/fx/tools/flow) om til et studio for batch-generering. Legg hundrevis av prompter i kø, generer **VEO 3**-videoer og **Nano Banana**-bilder i bulk, og last ned hvert eneste resultat automatisk — slutt på å passe én prompt om gangen.

**Søkeord denne veiledningen dekker:** Google Flow-automatisering · VEO-automatisering · VEO 3-batchgenerering · Nano Banana batch-bildegenerator · bulk-AI-videogenerator · automatisk nedlasting av VEO-videoer · Google Flow Chrome-utvidelse.

---

## 📑 Innholdsfortegnelse

- [Hvorfor VEO Automation](#-hvorfor-veo-automation)
- [Nøkkelfunksjoner](#-nøkkelfunksjoner)
- [Installasjon](#-installasjon)
- [Hurtigstart](#-hurtigstart)
- [Genereringsmoduser](#-genereringsmoduser)
- [Innstillingsreferanse](#️-innstillingsreferanse)
- [Tips & beste praksis](#-tips--beste-praksis)
- [Feilsøking](#-feilsøking)
- [FAQ](#-faq)
- [Personvern & tillatelser](#-personvern--tillatelser)
- [Priser](#-priser)

---

## 🚀 Hvorfor VEO Automation

Google Flow er kraftig, men det offisielle grensesnittet tvinger deg til å kjøre **én prompt om gangen** og laste ned **én fil om gangen**. Hvis du produserer innhold i stor skala — kortformatvideo, markedsføringsmateriell, storyboards, produktbilder — blir den manuelle løkken flaskehalsen.

VEO Automation fjerner den:

- **Lim inn en liste, og gå.** Slipp inn dusinvis eller hundrevis av prompter, og utvidelsen behandler dem sekvensielt, med nye forsøk, mens du gjør noe annet.
- **VEO 3-video *og* Nano Banana-bilder i ett verktøy.** De fleste automatiseringer berører bare video. Denne batcher både Google Flows videomodeller og bildemodellen Nano Banana fra ett enkelt sidepanel.
- **Filer havner automatisk på disk.** Hver ferdige video og bilde får nytt navn og lagres i en mappe per prosjekt — ingen høyreklikk-og-lagre-maraton.

Hvis du søkte etter et *Google Flow-batchverktøy*, en *VEO 3-bulkgenerator* eller en måte å *automatisk laste ned Nano Banana-bilder*, er det nettopp dette dette er bygget for.

---

## ✨ Nøkkelfunksjoner

| Funksjon | Hva den gjør |
| --- | --- |
| 🚀 **Batch-kø** | Legg til ubegrenset antall prompter i en venteliste; oppgavene kjører etter hverandre, automatisk. |
| 📝 **Tekst-til-video (VEO 3)** | Lim inn prompter eller last opp en `.txt`-fil med hundrevis av linjer for å masseprodusere videoer. |
| 🖼️ **Bilde-til-video (VEO 3)** | Gi stillbilder liv med start-frame-/slutt-frame-kontroll. |
| 🎨 **Tekst-til-bilde (Nano Banana)** | Generer bilder fra tekstbeskrivelser i bulk. |
| 🔄 **Bilde-til-bilde (Nano Banana)** | Transformer eller rediger referansebilder i stor skala. |
| 💾 **Automatisk nedlasting** | Lagrer ferdige videoer og bilder på maskinen din umiddelbart, organisert etter prosjektmappe. |
| 🔁 **Automatisk nytt forsøk** | Nettverksbrudd eller «creation failed» på Googles side? Den venter og prøver igjen automatisk. |
| 🔗 **Klippkjeding (concat)** | Sy sammen 8-sekunders segmenter til lengre, sammenhengende videoer. |
| ⚙️ **Dyp tilpasning** | Velg modell, sideforhold (16:9 / 9:16 / 1:1), utdata per prompt (1–4), samtidighet og forsinkelse per prompt. |
| 🌍 **7 språk** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Installasjon

### Chrome Web Store (anbefalt)

1. Åpne [**VEO Automation-oppføringen**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=nb) i Chrome Web Store.
2. Klikk **Legg til i Chrome** → **Legg til utvidelse**.
3. Fest utvidelsen: klikk på puslespillbrikke-ikonet i Chromes verktøylinje, og deretter på nålen ved siden av **VEO Automation**, slik at den er ett klikk unna neste gang.

> **Kompatibilitet:** Chrome 137+ (og Chromium-baserte nettlesere som Edge og Brave). Utvidelsen åpnes som et **sidepanel** ved siden av Google Flow.

---

## ⚡ Hurtigstart

1. **Åpne Google Flow.** Gå til [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) og åpne (eller opprett) et prosjekt. Utvidelsen aktiveres bare på Flow-prosjektsider.
2. **Åpne sidepanelet.** Klikk på VEO Automation-ikonet. Logg inn for å låse opp den daglige kvoten din.
3. **Velg en modus.** Velg en av de fem genereringsmodusene (nedenfor).
4. **Legg til promptene dine.** Skriv dem inn, eller last opp en `.txt`-fil.
5. **Klikk Kjør.** Se køen behandle hver oppgave, prøve på nytt ved feil og automatisk laste ned resultatene.

> ℹ️ **Merknad om «debugging»-banneret.** Mens utvidelsen kjører, viser Chrome en linje øverst med teksten *«… is being debugged»*. Dette er nødvendig: Google Flow godtar bare ekte, klarert brukerinndata, så utvidelsen styrer siden via Chromes offisielle feilsøkingsgrensesnitt. Det er ikke skadevare — det er prisen for pålitelig automatisering. Ikke lukk banneret mens en batch kjører.

---

## 🎛️ Genereringsmoduser

### 1. Tekst-til-video — VEO 3

Masseprodusér videoer rett fra tekst.

1. Velg **Tekst-til-video**.
2. Skriv inn prompter i feltet (skill hver prompt med en **tom linje**) **eller** klikk **Last opp .txt** for å importere en promptliste.
3. Angi varighet (enkelt 8-sekunders klipp, eller **Concat** for lengre sammenkjedede videoer).
4. Klikk **Kjør**.

**Eksempel på promptliste:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Bilde-til-video — VEO 3

Gi stillbilder liv.

1. Velg **Bilde-til-video**.
2. Klikk **Velg bilder** (flervalg støttes) og dra for å endre rekkefølge etter navn, dato eller egen rekkefølge.
3. Skriv én prompt per bilde (atskilt med tom linje).
4. Velg varighet, og deretter **Kjør**.

> **Tips:** Bruk en start-frame + slutt-frame for å styre hvordan bevegelsen begynner og slutter. Konfigurer 1–2 bilder per prompt i Innstillinger.

### 3. Tekst-til-bilde — Nano Banana

Generer bilder fra beskrivelser, i bulk.

1. Velg **Tekst-til-bilde**.
2. Skriv inn detaljerte bilde-prompter (atskilt med tom linje).
3. Angi sideforhold og bildekvalitet i Innstillinger.
4. **Kjør** — hvert bilde lastes ned automatisk i oppløsningen du har valgt (1K / 2K / 4K).

### 4. Bilde-til-bilde — Nano Banana

Rediger eller endre stil på referansebilder i stor skala.

1. Velg **Bilde-til-bilde**.
2. Last opp kildebilder.
3. Skriv transformasjonsprompter (f.eks. *«same character, cyberpunk outfit, rooftop at night»*).
4. **Kjør** for å generere varianter basert på referansene dine.

> **Match figurer automatisk etter filnavn (valgfritt):** gi referansene navn som `dog.png`, `cat.png`, `duck.png`. En prompt som nevner *«dog playing with cat»* henter automatisk inn `dog.png` og `cat.png`. Perfekt for å holde figurer konsekvente gjennom en serie.

### 5. Køstyring

- Se hver ventende oppgave i **Promptkøen**.
- **Fjern** oppgaver du ikke lenger trenger, eller **stopp** en batch som kjører.
- Følg fremdriften i sanntid per prompt.

---

## ⚙️ Innstillingsreferanse

Åpne fanen **Innstillinger** for å finjustere atferden.

**Generelt**
- **Standardmodus** — velges automatisk hver gang du åpner panelet.
- **Standard sideforhold** — 16:9, 9:16 eller 1:1.
- **Utdata per prompt** — 1–4 videoer/bilder per prompt.
- **Samtidige prompter** — kjør 1–6 prompter samtidig.
- **Prompt-forsinkelse** — vent 0–300 s mellom prompter for å lette serverbelastningen.

**Modeller**
- **Videomodell** — velg VEO-modellen din (f.eks. VEO 3 / VEO 3 Fast).
- **Bildemodell** — Nano Banana for tekst-til-bilde og bilde-til-bilde.

**Nedlasting**
- **Videokvalitet** — 720p, 1080p eller av.
- **Bildekvalitet** — 1K, 2K, 4K eller av.
- Filer lagres i Chromes Nedlastinger-mappe, én undermappe per prosjekt.

**Avansert**
- **Maks antall nye forsøk** — 1–20 forsøk ved feil.
- **Standard videoframe** — 8 s eller Concat.
- **Maks bilder per prompt** — angis per modus.
- **Språk** — bytt grensesnittet mellom 7 språk.

---

## 💡 Tips & beste praksis

**Skrive prompter**
- Vær spesifikk om motiv, stil, kamerabevegelse og lys.
- Engelske prompter pleier å være mest pålitelige på Google Flow.
- Skill prompter med én enkelt tom linje.

**Gjennomstrømning vs. stabilitet**
- Utenom rushtid: ~3 samtidige prompter fungerer godt.
- I rushtiden: gå ned til 2 og øk forsinkelsen til ~30 s — færre «creation failed»-feil.
- Mer samtidighet = raskere, men mindre stabilt; finjuster etter smak.

**Håndtere ressurser**
- Gi referansebilder tydelige navn slik at automatisk matching fungerer.
- Hold deg til PNG / JPG / GIF, helst under 10 MB hver.

**Pålitelighet**
- La **Automatisk nytt forsøk** være på for uovervåkede nattbatcher.
- Høyere forsinkelse = lettere serverbelastning = færre feil.

---

## 🔧 Feilsøking

| Symptom | Årsak & løsning |
| --- | --- |
| **Utvidelsen gjør ingenting** | Du må være på en Google Flow-**prosjektside**. Bekreft at utvidelsen er aktivert, oppdater siden og åpne panelet på nytt. |
| **«Cannot create video»** | Google Flow er midlertidig overbelastet. Ingen grunn til bekymring — utvidelsen venter og prøver på nytt omtrent hvert 30. s til en plass blir ledig. |
| **Videoer/bilder lastes ikke ned** | I Chrome: **Innstillinger → Nedlastinger → slå av** *«Spør hvor hver fil skal lagres før nedlasting.»* Sjekk deretter nedlastingskvaliteten i Innstillinger på nytt. |
| **«Policy error»** | Prompten eller bildet ditt utløste Googles innholdsretningslinjer. Verktøyet hopper over den oppgaven og går automatisk videre til neste. |
| **Genereringen fortsetter å feile** | Sjekk tilkoblingen din, bekreft at promptene er gyldige, øk Maks antall nye forsøk, og se gjennom nettleserkonsollen for spor. |
| **Siden zoomet ut av seg selv** | Tilsiktet — verktøyet justerer zoom slik at det kan finne knapper presist. Ikke endre zoom manuelt mens en batch kjører. |
| **«Being debugged»-banneret forsvinner ikke** | Forventet mens den kjører (se Hurtigstart). Det forsvinner når batchen er ferdig eller du stopper den. |

---

## ❓ FAQ

**Er VEO Automation tilknyttet Google?**
Nei. Det er et uavhengig tredjepartsverktøy som automatiserer den offentlige Google Flow-nettappen. Det er ikke tilknyttet, godkjent av eller forbundet med Google.

**Hva er Nano Banana?**
Nano Banana er bildemodellen som er tilgjengelig gjennom Google Flow. VEO Automation lar deg batch-generere og automatisk laste ned Nano Banana-bilder sammen med VEO 3-videoene dine — fra samme kø.

**Kan jeg virkelig generere hundrevis av videoer på én gang?**
Ja. Last opp en `.txt`-fil med prompter (eller lim inn en lang liste), og køen behandler dem én etter én med automatiske nye forsøk. Praktisk gjennomstrømning avhenger av Google Flows belastning og innstillingene dine for samtidighet/forsinkelse.

**Fungerer det for kortformat vertikal video?**
Ja — sett sideforholdet til **9:16** for TikTok / Reels / Shorts, **16:9** for YouTube, eller **1:1** for kvadratisk.

**Hvor havner filene mine?**
I Chrome Nedlastinger-mappen din, organisert i én undermappe per prosjekt, automatisk gitt nytt navn slik at de er enkle å sortere.

**Trenger jeg en API-nøkkel?**
Nei. Den styrer din egen innloggede Google Flow-økt i nettleseren — ingen separat API-nøkkel eller utviklerkonto kreves.

**Sendes dataene mine noe sted?**
Promptene, bildene og videoene dine behandles i nettleseren din på Google Flow. Utvidelsen lagrer innstillinger lokalt. Se [Personvern & tillatelser](#-personvern--tillatelser).

**Hvilke nettlesere støttes?**
Chrome 137+ og Chromium-baserte nettlesere (Edge, Brave). Et sidepanel kreves.

---

## 🔒 Personvern & tillatelser

- **Kjører i nettleseren din.** Automatiseringen skjer i din egen Google Flow-økt.
- **Minimalt med data.** Innstillinger lagres i Chromes lokale lagring. Utvidelsen verken selger eller høster ditt kreative innhold.
- **Avgrensede tillatelser.** Vertstilgang er begrenset til `labs.google/*` (for å automatisere Flow) og utvidelsens egen backend (for innlogging og kvote).
- **Debugger-tillatelsen** brukes utelukkende til å sende klarerte inndatahendelser til Google Flow, som siden krever — se [Hurtigstart](#-hurtigstart).

Fullstendige detaljer: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Priser

VEO Automation er **freemium**:

- **Gratis** — en daglig genereringskvote som tilbakestilles hver dag. Flott for å prøve det ut og lett bruk.
- **Pro** — høyere eller ubegrenset kvote for kraftbrukere som kjører store batcher.

Logg inn i sidepanelet for å se din nåværende kvote. Administrer abonnementet ditt på [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Lenker

- **Installer:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=nb)
- **Nettsted:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Ansvarsfraskrivelse: VEO Automation er et uavhengig prosjekt og er **ikke** tilknyttet, godkjent av eller forbundet med Google eller Google Flow-teamet. «VEO», «Nano Banana», «Google Flow» og «Google» er varemerker for Google LLC. Bruk av dette verktøyet er underlagt Googles vilkår for bruk._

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

[![Laadi alla Chrome Web Store'ist](https://img.shields.io/badge/⬇_Paigalda-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=et)
[![Veebisait](https://img.shields.io/badge/🌐_Veebisait-Külasta-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Google Flow' partii-automaatika VEO 3 videote ja Nano Banana piltide jaoks

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** on Chrome'i laiendus, mis muudab [Google Flow'](https://labs.google/fx/tools/flow) partii-genereerimise stuudioks. Pane järjekorda sajad viibad, genereeri **VEO 3** videoid ja **Nano Banana** pilte hulgi ning lae iga tulemus automaatselt alla — enam pole vaja iga viipa ükshaaval valvata.

**Märksõnad, mida see juhend katab:** Google Flow' automaatika · VEO automaatika · VEO 3 partii-genereerimine · Nano Banana partii-pildigeneraator · AI-videote masstootmine · VEO videote automaatne allalaadimine · Google Flow' Chrome'i laiendus.

---

## 📑 Sisukord

- [Miks VEO Automation](#-miks-veo-automation)
- [Põhifunktsioonid](#-põhifunktsioonid)
- [Paigaldamine](#-paigaldamine)
- [Kiirstart](#-kiirstart)
- [Genereerimisrežiimid](#-genereerimisrežiimid)
- [Sätete juhend](#️-sätete-juhend)
- [Nõuanded ja parimad praktikad](#-nõuanded-ja-parimad-praktikad)
- [Tõrkeotsing](#-tõrkeotsing)
- [KKK](#-kkk)
- [Privaatsus ja õigused](#-privaatsus-ja-õigused)
- [Hinnastamine](#-hinnastamine)

---

## 🚀 Miks VEO Automation

Google Flow on võimas, kuid ametlik kasutajaliides sunnib sind käivitama **ühe viipa korraga** ja laadima alla **ühe faili korraga**. Kui toodad sisu suures mahus — lühivideoid, turundusmaterjale, süžeeskeeme, tootepilte — siis see käsitsi tehtav tsükkel on kitsaskoht.

VEO Automation eemaldab selle:

- **Kleebi nimekiri ja lahku.** Lisa kümneid või sadu viipasid ja laiendus töötleb need järjest, koos kordustega, samal ajal kui sina tegeled millegi muuga.
- **VEO 3 video *ja* Nano Banana pildid ühes tööriistas.** Enamik automaatikatööriistu puudutab ainult videot. See töötleb hulgi nii Google Flow' videomudeleid kui ka Nano Banana pildimudelit ühelt küljepaneelilt.
- **Failid jõuavad kettale automaatselt.** Iga valminud video ja pilt nimetatakse ümber ning salvestatakse projektipõhisesse kausta — pole vaja parem-klõpsu-salvestamise maratoni.

Kui otsisid *Google Flow' partii-tööriista*, *VEO 3 hulgigeneraatorit* või võimalust *Nano Banana pilte automaatselt alla laadida*, on see ehitatud just selleks.

---

## ✨ Põhifunktsioonid

| Funktsioon | Mida see teeb |
| --- | --- |
| 🚀 **Partii-järjekord** | Lisa ootenimekirja piiramatult viipasid; ülesanded jooksevad üksteise järel, automaatselt. |
| 📝 **Tekst-videoks (VEO 3)** | Kleebi viibad või lae üles `.txt`-fail sadade ridadega, et videoid masstootmises luua. |
| 🖼️ **Pilt-videoks (VEO 3)** | Anima liikumatuid pilte algkaadri / lõppkaadri juhtimise abil. |
| 🎨 **Tekst-pildiks (Nano Banana)** | Genereeri pilte tekstikirjeldustest hulgi. |
| 🔄 **Pilt-pildiks (Nano Banana)** | Teisenda või redigeeri referentspilte suures mahus. |
| 💾 **Automaatne allalaadimine** | Salvestab valminud videod ja pildid kohe sinu masinasse, projektikaustade kaupa korrastatud. |
| 🔁 **Automaatne kordamine** | Võrgutõrge või „loomine ebaõnnestus" Google'i poolel? See ootab ja proovib automaatselt uuesti. |
| 🔗 **Klippide ahelana ühendamine (concat)** | Õmble 8-sekundilised lõigud kokku pikemateks pidevateks videoteks. |
| ⚙️ **Põhjalik kohandamine** | Vali mudel, kuvasuhe (16:9 / 9:16 / 1:1), väljundeid viipa kohta (1–4), samaaegsus ja viibadevaheline viivitus. |
| 🌍 **7 keelt** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Paigaldamine

### Chrome Web Store (soovitatav)

1. Ava Chrome Web Store'is [**VEO Automation'i kirje**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=et).
2. Klõpsa **Lisa Chrome'i** → **Lisa laiendus**.
3. Kinnita laiendus: klõpsa Chrome'i tööriistaribal pusletüki ikoonil, seejärel nööpnõelal **VEO Automation'i** kõrval, et see oleks järgmisel korral ühe klõpsu kaugusel.

> **Ühilduvus:** Chrome 137+ (ja Chromiumi-põhised brauserid nagu Edge ja Brave). Laiendus avaneb **küljepaneelina** Google Flow' kõrval.

---

## ⚡ Kiirstart

1. **Ava Google Flow.** Mine aadressile [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) ja ava (või loo) projekt. Laiendus aktiveerub ainult Flow' projektilehtedel.
2. **Ava küljepaneel.** Klõpsa VEO Automation'i ikoonil. Logi sisse, et avada oma päevane kvoot.
3. **Vali režiim.** Vali üks viiest genereerimisrežiimist (allpool).
4. **Lisa oma viibad.** Kirjuta need või lae üles `.txt`-fail.
5. **Klõpsa Käivita.** Vaata, kuidas järjekord töötleb iga ülesannet, proovib tõrgete korral uuesti ja laeb tulemused automaatselt alla.

> ℹ️ **Märkus „silumise" riba kohta.** Kui laiendus töötab, näitab Chrome ülaservas riba *„… on silumisel"*. See on vajalik: Google Flow aktsepteerib ainult ehtsat, usaldusväärset kasutaja sisendit, seega juhib laiendus lehte Chrome'i ametliku silumisliidese kaudu. See ei ole pahavara — see on usaldusväärse automaatika hind. Ära sulge riba, kui partii töötab.

---

## 🎛️ Genereerimisrežiimid

### 1. Tekst-videoks — VEO 3

Tooda videoid masstootmises otse tekstist.

1. Vali **Tekst-videoks**.
2. Sisesta viibad kastis (eralda iga viip **tühja reaga**) **või** klõpsa **Lae .txt üles**, et importida viibanimekiri.
3. Määra kestus (üks 8s klipp või **Concat** pikemate ahelvideote jaoks).
4. Klõpsa **Käivita**.

**Näidisviibanimekiri:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Pilt-videoks — VEO 3

Ärata liikumatud kaadrid ellu.

1. Vali **Pilt-videoks**.
2. Klõpsa **Vali pildid** (mitme valimine toetatud) ja lohista, et järjestada nime, kuupäeva või kohandatud järjekorra järgi.
3. Kirjuta viip iga pildi kohta (tühja reaga eraldatud).
4. Vali kestus, seejärel **Käivita**.

> **Nõuanne:** Kasuta algkaadrit + lõppkaadrit, et juhtida, kuidas liikumine algab ja lõpeb. Seadista sätetes 1–2 pilti viipa kohta.

### 3. Tekst-pildiks — Nano Banana

Genereeri pilte kirjeldustest, hulgi.

1. Vali **Tekst-pildiks**.
2. Sisesta detailsed pildiviibad (tühja reaga eraldatud).
3. Määra sätetes kuvasuhe ja pildikvaliteet.
4. **Käivita** — iga pilt laeb automaatselt alla sinu valitud lahutusvõimega (1K / 2K / 4K).

### 4. Pilt-pildiks — Nano Banana

Redigeeri või kujunda ümber referentspilte suures mahus.

1. Vali **Pilt-pildiks**.
2. Lae üles lähtepildid.
3. Kirjuta teisendusviibad (nt *„sama tegelane, küberpunk-riietus, katusel öösel"*).
4. **Käivita**, et genereerida variatsioone sinu referentside põhjal.

> **Tegelaste automaatne sobitamine failinime järgi (valikuline):** nimeta oma referentsid `dog.png`, `cat.png`, `duck.png`. Viip, mis mainib *„dog playing with cat"*, tõmbab automaatselt sisse `dog.png` ja `cat.png`. Suurepärane tegelaste järjepidevuse hoidmiseks seerias.

### 5. Järjekorra haldamine

- Näe iga ootel olevat ülesannet **Viibajärjekorras**.
- **Eemalda** ülesanded, mida sa enam ei vaja, või **Peata** töötav partii.
- Jälgi reaalajas edenemist iga viipa kohta.

---

## ⚙️ Sätete juhend

Ava vahekaart **Sätted**, et käitumist häälestada.

**Üldine**
- **Vaikerežiim** — automaatselt valitud iga kord, kui paneeli avad.
- **Vaikekuvasuhe** — 16:9, 9:16 või 1:1.
- **Väljundeid viipa kohta** — 1–4 videot/pilti viipa kohta.
- **Samaaegsed viibad** — käivita 1–6 viipa korraga.
- **Viiba viivitus** — oota viibade vahel 0–300s, et serveri koormust leevendada.

**Mudelid**
- **Videomudel** — vali oma VEO mudel (nt VEO 3 / VEO 3 Fast).
- **Pildimudel** — Nano Banana tekst-pildiks ja pilt-pildiks jaoks.

**Allalaadimine**
- **Videokvaliteet** — 720p, 1080p või väljas.
- **Pildikvaliteet** — 1K, 2K, 4K või väljas.
- Failid salvestuvad Chrome'i allalaadimiste kausta, üks alamkaust iga projekti kohta.

**Täpsem**
- **Maksimaalsed kordused** — 1–20 katset tõrke korral.
- **Vaikevideo kaader** — 8s või Concat.
- **Maksimaalselt pilte viipa kohta** — määra režiimi kaupa.
- **Keel** — vaheta kasutajaliidest 7 keele vahel.

---

## 💡 Nõuanded ja parimad praktikad

**Viibade kirjutamine**
- Ole konkreetne objekti, stiili, kaameraliikumise ja valgustuse osas.
- Ingliskeelsed viibad kipuvad olema Google Flow's kõige usaldusväärsemad.
- Eralda viibad ühe tühja reaga.

**Läbilaskevõime vs. stabiilsus**
- Väljaspool tipptunde: ~3 samaaegset viipa töötab hästi.
- Tipptundidel: langeta 2-le ja tõsta viivitus ~30s peale — vähem „loomine ebaõnnestus" tõrkeid.
- Rohkem samaaegsust = kiirem, kuid vähem stabiilne; häälesta oma maitse järgi.

**Varade haldamine**
- Nimeta referentspildid selgelt, et automaatne sobitamine toimiks.
- Jää PNG / JPG / GIF juurde, ideaalis alla 10 MB igaüks.

**Usaldusväärsus**
- Jäta **Automaatne kordamine** sisse järelevalveta öiste partiide jaoks.
- Suurem viivitus = väiksem serveri koormus = vähem tõrkeid.

---

## 🔧 Tõrkeotsing

| Sümptom | Põhjus ja lahendus |
| --- | --- |
| **Laiendus ei tee midagi** | Sa pead olema Google Flow' **projekti**lehel. Veendu, et laiendus on lubatud, värskenda leht ja ava paneel uuesti. |
| **„Ei saa videot luua"** | Google Flow on ajutiselt ülekoormatud. Ära muretse — laiendus ootab ja proovib iga ~30s tagant uuesti, kuni vaba koht tekib. |
| **Videod/pildid ei lae alla** | Chrome'is: **Sätted → Allalaadimised → lülita välja** *„Küsi enne allalaadimist, kuhu iga fail salvestada."* Seejärel kontrolli sätetes allalaadimiskvaliteeti uuesti. |
| **„Reeglirikkumine"** | Sinu viip või pilt rikkus Google'i sisureegleid. Tööriist jätab selle ülesande vahele ja liigub automaatselt järgmisele. |
| **Genereerimine ebaõnnestub pidevalt** | Kontrolli ühendust, veendu, et viibad on kehtivad, tõsta maksimaalseid kordusi ja vaata brauseri konsoolist vihjeid. |
| **Leht suurendas end ise välja** | Tahtlik — tööriist kohandab suurendust, et nuppe täpselt leida. Ära muuda suurendust käsitsi, kui partii töötab. |
| **„On silumisel" riba ei kao** | Oodatud, kui töötab (vaata Kiirstart). See kaob, kui partii lõpeb või sa selle peatad. |

---

## ❓ KKK

**Kas VEO Automation on Google'iga seotud?**
Ei. See on sõltumatu kolmanda osapoole tööriist, mis automatiseerib avalikku Google Flow' veebirakendust. See ei ole Google'iga seotud, Google'i poolt heaks kiidetud ega ühendatud.

**Mis on Nano Banana?**
Nano Banana on pildimudel, mis on saadaval Google Flow' kaudu. VEO Automation võimaldab sul Nano Banana pilte hulgi genereerida ja automaatselt alla laadida koos VEO 3 videotega — samast järjekorrast.

**Kas ma saan tõesti sadu videoid korraga genereerida?**
Jah. Lae üles viipade `.txt`-fail (või kleebi pikk nimekiri) ja järjekord töötleb need ükshaaval automaatsete kordustega. Praktiline läbilaskevõime sõltub Google Flow' koormusest ja sinu samaaegsuse/viivituse sätetest.

**Kas see töötab lühikese vertikaalse video jaoks?**
Jah — määra kuvasuhe **9:16** TikToki / Reelsi / Shortsi jaoks, **16:9** YouTube'i jaoks või **1:1** ruudu jaoks.

**Kuhu mu failid lähevad?**
Sinu Chrome'i allalaadimiste kausta, korrastatud üheks alamkaustaks iga projekti kohta, automaatselt ümber nimetatud, et neid oleks lihtne sorteerida.

**Kas mul on vaja API-võtit?**
Ei. See juhib sinu enda sisselogitud Google Flow' seanssi brauseris — eraldi API-võtit ega arendajakontot pole vaja.

**Kas mu andmed saadetakse kuhugi?**
Sinu viibad, pildid ja videod töödeldakse sinu brauseris Google Flow's. Laiendus salvestab sätted lokaalselt. Vaata [Privaatsus ja õigused](#-privaatsus-ja-õigused).

**Milliseid brausereid toetatakse?**
Chrome 137+ ja Chromiumi-põhised brauserid (Edge, Brave). Küljepaneel on nõutav.

---

## 🔒 Privaatsus ja õigused

- **Töötab sinu brauseris.** Automaatika toimub sinu enda Google Flow' seansis.
- **Minimaalsed andmed.** Sätted salvestatakse Chrome'i lokaalsesse salvestusruumi. Laiendus ei müü ega kogu sinu loomingulist sisu.
- **Piiratud õigused.** Hosti juurdepääs on piiratud aadressiga `labs.google/*` (Flow' automatiseerimiseks) ja laienduse enda taustasüsteemiga (sisselogimiseks ja kvoodiks).
- **Siluri õigust** kasutatakse ainult usaldusväärsete sisendsündmuste saatmiseks Google Flow'le, mida leht nõuab — vaata [Kiirstart](#-kiirstart).

Täielikud üksikasjad: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Hinnastamine

VEO Automation on **freemium**:

- **Tasuta** — päevane genereerimiskvoot, mis lähtestub iga päev. Suurepärane proovimiseks ja kergeks kasutuseks.
- **Pro** — suurem või piiramatu kvoot võimukasutajatele, kes käitavad suuri partiisid.

Logi küljepaneelil sisse, et näha oma praegust kvooti. Halda oma plaani aadressil [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Lingid

- **Paigalda:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=et)
- **Veebisait:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Lahtiütlus: VEO Automation on sõltumatu projekt ja **ei ole** Google'iga ega Google Flow' meeskonnaga seotud, nende poolt heaks kiidetud ega ühendatud. „VEO", „Nano Banana", „Google Flow" ja „Google" on Google LLC kaubamärgid. Selle tööriista kasutamine on Google'i teenusetingimuste alusel._

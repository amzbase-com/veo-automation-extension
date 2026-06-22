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

[![Įdiegti per Chrome Web Store](https://img.shields.io/badge/⬇_Install-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=lt)
[![Svetainė](https://img.shields.io/badge/🌐_Website-Visit-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — paketinė Google Flow automatika VEO 3 vaizdo įrašams ir Nano Banana paveikslėliams

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** yra Chrome plėtinys, kuris [Google Flow](https://labs.google/fx/tools/flow) paverčia paketinės generacijos studija. Sudarykite šimtų užklausų eilę, masiškai generuokite **VEO 3** vaizdo įrašus ir **Nano Banana** paveikslėlius bei automatiškai atsisiųskite kiekvieną rezultatą — nebereikia prižiūrėti vienos užklausos vienu metu.

**Šiame vadove aptariami raktažodžiai:** Google Flow automatika · VEO automatika · VEO 3 paketinė generacija · Nano Banana paketinis paveikslėlių generatorius · masinis AI vaizdo įrašų generatorius · automatinis VEO vaizdo įrašų atsisiuntimas · Google Flow Chrome plėtinys.

---

## 📑 Turinys

- [Kodėl VEO Automation](#-kodėl-veo-automation)
- [Pagrindinės funkcijos](#-pagrindinės-funkcijos)
- [Diegimas](#-diegimas)
- [Greita pradžia](#-greita-pradžia)
- [Generavimo režimai](#-generavimo-režimai)
- [Nustatymų žinynas](#️-nustatymų-žinynas)
- [Patarimai ir geriausia praktika](#-patarimai-ir-geriausia-praktika)
- [Trikčių šalinimas](#-trikčių-šalinimas)
- [DUK](#-duk)
- [Privatumas ir leidimai](#-privatumas-ir-leidimai)
- [Kainodara](#-kainodara)

---

## 🚀 Kodėl VEO Automation

Google Flow yra galingas, bet oficiali sąsaja verčia vykdyti **vieną užklausą vienu metu** ir atsisiųsti **vieną failą vienu metu**. Jei kuriate turinį dideliais kiekiais — trumpus vaizdo įrašus, rinkodaros kūrybą, siužetus, produktų kadrus — tas rankinis ciklas yra siaurasis taškas.

VEO Automation jį pašalina:

- **Įklijuokite sąrašą ir pasitraukite.** Įdėkite dešimtis ar šimtus užklausų, ir plėtinys jas apdoros nuosekliai, su pakartotiniais bandymais, kol jūs darysite ką nors kita.
- **VEO 3 vaizdo įrašai *ir* Nano Banana paveikslėliai viename įrankyje.** Dauguma automatikų liečia tik vaizdo įrašus. Šis paketu apdoroja ir Google Flow vaizdo įrašų modelius, ir Nano Banana paveikslėlių modelį iš vienos šoninės juostos.
- **Failai automatiškai patenka į diską.** Kiekvienas baigtas vaizdo įrašas ir paveikslėlis pervadinamas ir išsaugomas atskirame projekto aplanke — jokio dešiniojo paspaudimo ir įrašymo maratonų.

Jei ieškojote *Google Flow paketinio įrankio*, *VEO 3 masinio generatoriaus* ar būdo *automatiškai atsisiųsti Nano Banana paveikslėlius*, tai sukurta būtent tam.

---

## ✨ Pagrindinės funkcijos

| Funkcija | Ką ji daro |
| --- | --- |
| 🚀 **Paketinė eilė** | Pridėkite neribotą skaičių užklausų į laukimo sąrašą; užduotys vykdomos viena po kitos, automatiškai. |
| 📝 **Tekstas į vaizdo įrašą (VEO 3)** | Įklijuokite užklausas arba įkelkite `.txt` failą su šimtais eilučių, kad masiškai gamintumėte vaizdo įrašus. |
| 🖼️ **Paveikslėlis į vaizdo įrašą (VEO 3)** | Atgaivinkite nejudančius paveikslėlius naudodami pradinio kadro / pabaigos kadro valdymą. |
| 🎨 **Tekstas į paveikslėlį (Nano Banana)** | Masiškai generuokite paveikslėlius iš teksto aprašymų. |
| 🔄 **Paveikslėlis į paveikslėlį (Nano Banana)** | Transformuokite arba redaguokite referencinius paveikslėlius dideliais kiekiais. |
| 💾 **Automatinis atsisiuntimas** | Akimirksniu išsaugo baigtus vaizdo įrašus ir paveikslėlius jūsų kompiuteryje, sutvarkytus pagal projekto aplankus. |
| 🔁 **Automatinis pakartojimas** | Tinklo trikdis ar „kūrimas nepavyko" Google pusėje? Jis palaukia ir bando dar kartą automatiškai. |
| 🔗 **Klipų grandinė (sujungimas)** | Sujunkite 8 sekundžių segmentus į ilgesnius vientisus vaizdo įrašus. |
| ⚙️ **Gilus pritaikymas** | Pasirinkite modelį, kraštinių santykį (16:9 / 9:16 / 1:1), išvestis vienai užklausai (1–4), lygiagretumą ir delsą tarp užklausų. |
| 🌍 **7 kalbos** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Diegimas

### Chrome Web Store (rekomenduojama)

1. Atidarykite [**VEO Automation puslapį**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=lt) Chrome Web Store.
2. Spustelėkite **Pridėti prie Chrome** → **Pridėti plėtinį**.
3. Prisekite plėtinį: spustelėkite dėlionės piktogramą Chrome įrankių juostoje, tada smeigtuką prie **VEO Automation**, kad kitą kartą jis būtų vienu paspaudimu nutolęs.

> **Suderinamumas:** Chrome 137+ (ir Chromium pagrindu veikiančios naršyklės, tokios kaip Edge ir Brave). Plėtinys atsidaro kaip **šoninė juosta** šalia Google Flow.

---

## ⚡ Greita pradžia

1. **Atidarykite Google Flow.** Eikite į [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) ir atidarykite (arba sukurkite) projektą. Plėtinys aktyvuojasi tik Flow projektų puslapiuose.
2. **Atidarykite šoninę juostą.** Spustelėkite VEO Automation piktogramą. Prisijunkite, kad atrakintumėte savo dienos kvotą.
3. **Pasirinkite režimą.** Pasirinkite vieną iš penkių generavimo režimų (žemiau).
4. **Pridėkite savo užklausas.** Įveskite jas arba įkelkite `.txt` failą.
5. **Spustelėkite Vykdyti.** Stebėkite, kaip eilė apdoroja kiekvieną užduotį, kartoja klaidų atveju ir automatiškai atsisiunčia rezultatus.

> ℹ️ **Pastaba apie „derinimo" juostą.** Kol plėtinys veikia, Chrome viršuje rodo juostą *„… yra derinamas"*. Tai būtina: Google Flow priima tik tikrą, patikimą vartotojo įvestį, todėl plėtinys valdo puslapį per oficialią Chrome derinimo sąsają. Tai nėra kenkėjiška programa — tai patikimos automatikos kaina. Neuždarykite juostos, kol vyksta paketas.

---

## 🎛️ Generavimo režimai

### 1. Tekstas į vaizdo įrašą — VEO 3

Masiškai gaminkite vaizdo įrašus tiesiai iš teksto.

1. Pasirinkite **Tekstas į vaizdo įrašą**.
2. Įveskite užklausas laukelyje (atskirkite kiekvieną užklausą **tuščia eilute**) **arba** spustelėkite **Įkelti .txt**, kad importuotumėte užklausų sąrašą.
3. Nustatykite trukmę (vienas 8 s klipas arba **Concat** ilgesniems sujungtiems vaizdo įrašams).
4. Spustelėkite **Vykdyti**.

**Užklausų sąrašo pavyzdys:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Paveikslėlis į vaizdo įrašą — VEO 3

Atgaivinkite nejudančius kadrus.

1. Pasirinkite **Paveikslėlis į vaizdo įrašą**.
2. Spustelėkite **Pasirinkti paveikslėlius** (palaikomas kelių pasirinkimas) ir vilkdami pertvarkykite pagal pavadinimą, datą ar pasirinktinę tvarką.
3. Parašykite užklausą kiekvienam paveikslėliui (atskirtą tuščia eilute).
4. Pasirinkite trukmę, tada **Vykdyti**.

> **Patarimas:** Naudokite pradinį kadrą + pabaigos kadrą, kad valdytumėte, kaip prasideda ir baigiasi judesys. Nustatymuose sukonfigūruokite 1–2 paveikslėlius vienai užklausai.

### 3. Tekstas į paveikslėlį — Nano Banana

Masiškai generuokite paveikslėlius iš aprašymų.

1. Pasirinkite **Tekstas į paveikslėlį**.
2. Įveskite išsamias paveikslėlių užklausas (atskirtas tuščia eilute).
3. Nustatymuose nustatykite kraštinių santykį ir paveikslėlio kokybę.
4. **Vykdyti** — kiekvienas paveikslėlis automatiškai atsisiunčiamas jūsų pasirinkta raiška (1K / 2K / 4K).

### 4. Paveikslėlis į paveikslėlį — Nano Banana

Redaguokite arba perstilizuokite referencinius paveikslėlius dideliais kiekiais.

1. Pasirinkite **Paveikslėlis į paveikslėlį**.
2. Įkelkite šaltinio paveikslėlius.
3. Parašykite transformavimo užklausas (pvz., *„tas pats personažas, kiberpanko apranga, ant stogo naktį"*).
4. **Vykdyti**, kad generuotumėte variantus pagal savo referencijas.

> **Automatinis personažų atitikimas pagal failo pavadinimą (pasirinktinai):** pavadinkite savo referencijas `dog.png`, `cat.png`, `duck.png`. Užklausa, minintį *„dog playing with cat"*, automatiškai įtraukia `dog.png` ir `cat.png`. Idealu personažams išlaikyti nuoseklius per visą seriją.

### 5. Eilės valdymas

- Matykite kiekvieną laukiančią užduotį **Užklausų eilėje**.
- **Pašalinkite** užduotis, kurių jums nebereikia, arba **Sustabdykite** vykdomą paketą.
- Stebėkite realaus laiko eigą kiekvienai užklausai.

---

## ⚙️ Nustatymų žinynas

Atidarykite skirtuką **Nustatymai**, kad sureguliuotumėte elgseną.

**Bendrieji**
- **Numatytasis režimas** — automatiškai pasirenkamas kiekvieną kartą, kai atidarote skydelį.
- **Numatytasis kraštinių santykis** — 16:9, 9:16 arba 1:1.
- **Išvestys vienai užklausai** — 1–4 vaizdo įrašai/paveikslėliai vienai užklausai.
- **Lygiagrečios užklausos** — vykdykite 1–6 užklausas vienu metu.
- **Užklausų delsa** — palaukite 0–300 s tarp užklausų, kad sumažintumėte serverio apkrovą.

**Modeliai**
- **Vaizdo įrašų modelis** — pasirinkite savo VEO modelį (pvz., VEO 3 / VEO 3 Fast).
- **Paveikslėlių modelis** — Nano Banana režimams tekstas į paveikslėlį ir paveikslėlis į paveikslėlį.

**Atsisiuntimas**
- **Vaizdo įrašo kokybė** — 720p, 1080p arba išjungta.
- **Paveikslėlio kokybė** — 1K, 2K, 4K arba išjungta.
- Failai išsaugomi Chrome atsisiuntimų aplanke, po vieną poaplankį kiekvienam projektui.

**Išplėstiniai**
- **Maks. pakartotinių bandymų** — 1–20 bandymų nesėkmės atveju.
- **Numatytasis vaizdo įrašo kadras** — 8 s arba Concat.
- **Maks. paveikslėlių vienai užklausai** — nustatoma kiekvienam režimui.
- **Kalba** — perjunkite sąsają tarp 7 kalbų.

---

## 💡 Patarimai ir geriausia praktika

**Užklausų rašymas**
- Būkite tikslūs dėl objekto, stiliaus, kameros judesio ir apšvietimo.
- Angliškos užklausos paprastai yra patikimiausios Google Flow.
- Atskirkite užklausas viena tuščia eilute.

**Pralaidumas ir stabilumas**
- Ne piko metu: ~3 lygiagrečios užklausos veikia gerai.
- Piko valandomis: sumažinkite iki 2 ir padidinkite delsą iki ~30 s — mažiau „kūrimas nepavyko" klaidų.
- Daugiau lygiagretumo = greičiau, bet mažiau stabiliai; sureguliuokite pagal skonį.

**Išteklių valdymas**
- Aiškiai pavadinkite referencinius paveikslėlius, kad veiktų automatinis atitikimas.
- Laikykitės PNG / JPG / GIF, idealiu atveju iki 10 MB kiekvienas.

**Patikimumas**
- Palikite **Automatinį pakartojimą** įjungtą neprižiūrimiems naktiniams paketams.
- Didesnė delsa = mažesnė serverio apkrova = mažiau nesėkmių.

---

## 🔧 Trikčių šalinimas

| Simptomas | Priežastis ir sprendimas |
| --- | --- |
| **Plėtinys nieko nedaro** | Turite būti Google Flow **projekto** puslapyje. Patvirtinkite, kad plėtinys įjungtas, atnaujinkite ir vėl atidarykite skydelį. |
| **„Negalima sukurti vaizdo įrašo"** | Google Flow laikinai perkrautas. Nesijaudinkite — plėtinys palaukia ir bando dar kartą kas ~30 s, kol atsilaisvins vieta. |
| **Vaizdo įrašai/paveikslėliai neatsisiunčia** | Chrome: **Nustatymai → Atsisiuntimai → išjunkite** *„Klausti, kur išsaugoti kiekvieną failą prieš atsisiunčiant."* Tada Nustatymuose iš naujo patikrinkite atsisiuntimo kokybę. |
| **„Politikos klaida"** | Jūsų užklausa ar paveikslėlis pažeidė Google turinio politiką. Įrankis praleidžia tą užduotį ir automatiškai pereina prie kitos. |
| **Generavimas nuolat nepavyksta** | Patikrinkite savo ryšį, įsitikinkite, kad užklausos galiojančios, padidinkite Maks. pakartotinių bandymų ir peržiūrėkite naršyklės konsolę dėl užuominų. |
| **Puslapis pats sumažino mastelį** | Tyčia — įrankis koreguoja mastelį, kad galėtų tiksliai rasti mygtukus. Nekeiskite mastelio rankiniu būdu, kol vyksta paketas. |
| **„Yra derinamas" juosta neišnyksta** | Tikėtina veikimo metu (žr. Greita pradžia). Ji išnyksta, kai paketas baigiasi arba jį sustabdote. |

---

## ❓ DUK

**Ar VEO Automation susijęs su Google?**
Ne. Tai nepriklausomas trečiosios šalies įrankis, kuris automatizuoja viešąją Google Flow žiniatinklio programą. Jis nėra susijęs su, patvirtintas ar prijungtas prie Google.

**Kas yra Nano Banana?**
Nano Banana yra paveikslėlių modelis, pasiekiamas per Google Flow. VEO Automation leidžia paketu generuoti ir automatiškai atsisiųsti Nano Banana paveikslėlius kartu su jūsų VEO 3 vaizdo įrašais — iš tos pačios eilės.

**Ar tikrai galiu sugeneruoti šimtus vaizdo įrašų vienu metu?**
Taip. Įkelkite užklausų `.txt` failą (arba įklijuokite ilgą sąrašą), ir eilė apdoros jas vieną po kitos su automatiniais pakartotiniais bandymais. Praktinis pralaidumas priklauso nuo Google Flow apkrovos ir jūsų lygiagretumo/delsos nustatymų.

**Ar tai veikia trumpiems vertikaliems vaizdo įrašams?**
Taip — nustatykite kraštinių santykį į **9:16** TikTok / Reels / Shorts, **16:9** YouTube arba **1:1** kvadratiniam.

**Kur patenka mano failai?**
Į jūsų Chrome atsisiuntimų aplanką, sutvarkyti po vieną poaplankį kiekvienam projektui, automatiškai pervadinti, kad būtų lengva rūšiuoti.

**Ar man reikia API rakto?**
Ne. Jis valdo jūsų pačių prisijungtą Google Flow seansą naršyklėje — nereikia atskiro API rakto ar kūrėjo paskyros.

**Ar mano duomenys kur nors siunčiami?**
Jūsų užklausos, paveikslėliai ir vaizdo įrašai apdorojami jūsų naršyklėje Google Flow. Plėtinys saugo nustatymus vietoje. Žr. [Privatumas ir leidimai](#-privatumas-ir-leidimai).

**Kurios naršyklės palaikomos?**
Chrome 137+ ir Chromium pagrindu veikiančios naršyklės (Edge, Brave). Reikalinga šoninė juosta.

---

## 🔒 Privatumas ir leidimai

- **Veikia jūsų naršyklėje.** Automatika vyksta jūsų pačių Google Flow seanse.
- **Minimalūs duomenys.** Nustatymai saugomi Chrome vietinėje saugykloje. Plėtinys neparduoda ir nerenka jūsų kūrybinio turinio.
- **Apriboti leidimai.** Pagrindinio kompiuterio prieiga apribota iki `labs.google/*` (Flow automatizavimui) ir paties plėtinio vidinės sistemos (prisijungimui ir kvotai).
- **Derintuvo leidimas** naudojamas tik patikimiems įvesties įvykiams siųsti į Google Flow, kurių puslapis reikalauja — žr. [Greita pradžia](#-greita-pradžia).

Išsami informacija: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Kainodara

VEO Automation yra **freemium**:

- **Nemokama** — dienos generavimo kvota, kuri kasdien atsinaujina. Puiku išbandyti ir lengvam naudojimui.
- **Pro** — didesnė ar neribota kvota galingiems naudotojams, vykdantiems didelius paketus.

Prisijunkite šoninėje juostoje, kad pamatytumėte savo dabartinę kvotą. Valdykite savo planą [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Nuorodos

- **Įdiegti:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=lt)
- **Svetainė:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Atsakomybės apribojimas: VEO Automation yra nepriklausomas projektas ir **nėra** susijęs su, patvirtintas ar prijungtas prie Google ar Google Flow komandos. „VEO", „Nano Banana", „Google Flow" ir „Google" yra Google LLC prekės ženklai. Šio įrankio naudojimui taikomos Google paslaugų teikimo sąlygos._

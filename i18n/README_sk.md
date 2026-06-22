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

[![Nainštalovať z Chrome Web Store](https://img.shields.io/badge/⬇_Nainštalovať-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=sk)
[![Webová stránka](https://img.shields.io/badge/🌐_Webová_stránka-Navštíviť-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Dávková automatizácia Google Flow pre videá VEO 3 a obrázky Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** je rozšírenie pre Chrome, ktoré premieňa [Google Flow](https://labs.google/fx/tools/flow) na štúdio na dávkové generovanie. Zaraďte do frontu stovky promptov, generujte videá **VEO 3** a obrázky **Nano Banana** hromadne a automaticky stiahnite každý výsledok — koniec s opatrovaním jedného promptu po druhom.

**Kľúčové slová, ktoré tento návod pokrýva:** automatizácia Google Flow · automatizácia VEO · dávkové generovanie VEO 3 · dávkový generátor obrázkov Nano Banana · hromadný generátor AI videí · automatické sťahovanie videí VEO · rozšírenie Google Flow pre Chrome.

---

## 📑 Obsah

- [Prečo VEO Automation](#-prečo-veo-automation)
- [Kľúčové funkcie](#-kľúčové-funkcie)
- [Inštalácia](#-inštalácia)
- [Rýchly štart](#-rýchly-štart)
- [Režimy generovania](#-režimy-generovania)
- [Referencia nastavení](#️-referencia-nastavení)
- [Tipy & osvedčené postupy](#-tipy--osvedčené-postupy)
- [Riešenie problémov](#-riešenie-problémov)
- [Časté otázky](#-časté-otázky)
- [Súkromie & oprávnenia](#-súkromie--oprávnenia)
- [Ceny](#-ceny)

---

## 🚀 Prečo VEO Automation

Google Flow je výkonný, ale oficiálne rozhranie vás núti spúšťať **jeden prompt naraz** a sťahovať **jeden súbor naraz**. Ak vytvárate obsah vo veľkom rozsahu — krátke videá, marketingové kreatívy, scenáre, produktové zábery — táto manuálna slučka sa stáva úzkym hrdlom.

VEO Automation ho odstraňuje:

- **Vložte zoznam a odíďte.** Vhoďte desiatky alebo stovky promptov a rozšírenie ich spracuje postupne, vrátane opakovaní, kým robíte niečo iné.
- **Videá VEO 3 *aj* obrázky Nano Banana v jednom nástroji.** Väčšina automatizácií sa týka len videa. Táto dávkovo spracúva videomodely Google Flow aj obrázkový model Nano Banana z jediného bočného panela.
- **Súbory pristanú na disku automaticky.** Každé hotové video a obrázok sa premenuje a uloží do priečinka pre daný projekt — žiadny maratón pravého kliknutia a uloženia.

Ak ste hľadali *dávkový nástroj pre Google Flow*, *hromadný generátor VEO 3* alebo spôsob, ako *automaticky sťahovať obrázky Nano Banana*, toto je postavené presne na to.

---

## ✨ Kľúčové funkcie

| Funkcia | Čo robí |
| --- | --- |
| 🚀 **Dávkový front** | Pridajte neobmedzený počet promptov do zoznamu čakajúcich; úlohy sa spúšťajú jedna za druhou, automaticky. |
| 📝 **Text na video (VEO 3)** | Vložte prompty alebo nahrajte súbor `.txt` so stovkami riadkov na hromadnú výrobu videí. |
| 🖼️ **Obrázok na video (VEO 3)** | Oživte statické obrázky pomocou ovládania počiatočnej/koncovej snímky. |
| 🎨 **Text na obrázok (Nano Banana)** | Generujte obrázky z textových opisov hromadne. |
| 🔄 **Obrázok na obrázok (Nano Banana)** | Transformujte alebo upravujte referenčné obrázky vo veľkom rozsahu. |
| 💾 **Automatické sťahovanie** | Okamžite ukladá hotové videá a obrázky do vášho zariadenia, usporiadané podľa priečinka projektu. |
| 🔁 **Automatické opakovanie** | Výpadok siete alebo „creation failed“ na strane Googlu? Počká a automaticky to skúsi znova. |
| 🔗 **Reťazenie klipov (concat)** | Spojte 8-sekundové segmenty do dlhších súvislých videí. |
| ⚙️ **Hĺbkové prispôsobenie** | Vyberte model, pomer strán (16:9 / 9:16 / 1:1), výstupy na prompt (1–4), súbežnosť a oneskorenie na prompt. |
| 🌍 **7 jazykov** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Inštalácia

### Chrome Web Store (odporúčané)

1. Otvorte [**stránku VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=sk) v Chrome Web Store.
2. Kliknite na **Pridať do Chromu** → **Pridať rozšírenie**.
3. Pripnite rozšírenie: kliknite na ikonu puzzle na paneli s nástrojmi Chromu a potom na špendlík vedľa **VEO Automation**, aby ste ho nabudúce mali na jedno kliknutie.

> **Kompatibilita:** Chrome 137+ (a prehliadače založené na Chromiu, ako sú Edge a Brave). Rozšírenie sa otvára ako **bočný panel** vedľa Google Flow.

---

## ⚡ Rýchly štart

1. **Otvorte Google Flow.** Prejdite na [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) a otvorte (alebo vytvorte) projekt. Rozšírenie sa aktivuje len na stránkach projektov Flow.
2. **Otvorte bočný panel.** Kliknite na ikonu VEO Automation. Prihláste sa, aby ste odomkli svoju dennú kvótu.
3. **Vyberte režim.** Zvoľte jeden z piatich režimov generovania (nižšie).
4. **Pridajte svoje prompty.** Napíšte ich alebo nahrajte súbor `.txt`.
5. **Kliknite na Spustiť.** Sledujte, ako front spracúva každú úlohu, opakuje pri chybách a automaticky sťahuje výsledky.

> ℹ️ **Upozornenie na banner „debugging“.** Kým rozšírenie beží, Chrome zobrazuje hore lištu *„… is being debugged“*. Je to nevyhnutné: Google Flow akceptuje len skutočný, dôveryhodný používateľský vstup, takže rozšírenie ovláda stránku cez oficiálne rozhranie ladenia Chromu. Nie je to malvér — je to cena za spoľahlivú automatizáciu. Nezatvárajte banner, kým beží dávka.

---

## 🎛️ Režimy generovania

### 1. Text na video — VEO 3

Hromadne vyrábajte videá priamo z textu.

1. Vyberte **Text na video**.
2. Zadajte prompty do poľa (každý prompt oddeľte **prázdnym riadkom**) **alebo** kliknite na **Nahrať .txt** a importujte zoznam promptov.
3. Nastavte trvanie (jeden 8-sekundový klip alebo **Concat** pre dlhšie reťazené videá).
4. Kliknite na **Spustiť**.

**Príklad zoznamu promptov:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Obrázok na video — VEO 3

Oživte statické snímky.

1. Vyberte **Obrázok na video**.
2. Kliknite na **Vybrať obrázky** (podporovaný viacnásobný výber) a presúvaním zmeňte poradie podľa názvu, dátumu alebo vlastného poradia.
3. Napíšte jeden prompt na obrázok (oddelené prázdnym riadkom).
4. Zvoľte trvanie a potom **Spustiť**.

> **Tip:** Použite počiatočnú snímku + koncovú snímku na riadenie toho, ako pohyb začína a končí. Nastavte 1–2 obrázky na prompt v Nastaveniach.

### 3. Text na obrázok — Nano Banana

Generujte obrázky z opisov, hromadne.

1. Vyberte **Text na obrázok**.
2. Zadajte podrobné prompty pre obrázky (oddelené prázdnym riadkom).
3. Nastavte pomer strán a kvalitu obrázka v Nastaveniach.
4. **Spustiť** — každý obrázok sa automaticky stiahne vo zvolenom rozlíšení (1K / 2K / 4K).

### 4. Obrázok na obrázok — Nano Banana

Upravujte alebo meňte štýl referenčných obrázkov vo veľkom rozsahu.

1. Vyberte **Obrázok na obrázok**.
2. Nahrajte zdrojové obrázky.
3. Napíšte transformačné prompty (napr. *„same character, cyberpunk outfit, rooftop at night“*).
4. **Spustiť** na generovanie variácií na základe vašich referencií.

> **Automatické priraďovanie postáv podľa názvu súboru (voliteľné):** pomenujte svoje referencie `dog.png`, `cat.png`, `duck.png`. Prompt, ktorý spomína *„dog playing with cat“*, automaticky načíta `dog.png` a `cat.png`. Ideálne na udržanie konzistentnosti postáv naprieč sériou.

### 5. Správa frontu

- Pozrite si každú čakajúcu úlohu vo **Fronte promptov**.
- **Odstráňte** úlohy, ktoré už nepotrebujete, alebo **zastavte** bežiacu dávku.
- Sledujte priebeh v reálnom čase pre každý prompt.

---

## ⚙️ Referencia nastavení

Otvorte kartu **Nastavenia** na doladenie správania.

**Všeobecné**
- **Predvolený režim** — automaticky zvolený pri každom otvorení panela.
- **Predvolený pomer strán** — 16:9, 9:16 alebo 1:1.
- **Výstupy na prompt** — 1–4 videá/obrázky na prompt.
- **Súbežné prompty** — spustite 1–6 promptov naraz.
- **Oneskorenie promptu** — počkajte 0–300 s medzi promptmi na zníženie zaťaženia servera.

**Modely**
- **Videomodel** — vyberte svoj model VEO (napr. VEO 3 / VEO 3 Fast).
- **Obrázkový model** — Nano Banana pre text na obrázok a obrázok na obrázok.

**Sťahovanie**
- **Kvalita videa** — 720p, 1080p alebo vypnuté.
- **Kvalita obrázka** — 1K, 2K, 4K alebo vypnuté.
- Súbory sa ukladajú do priečinka Stiahnuté súbory v Chrome, jeden podpriečinok na projekt.

**Pokročilé**
- **Maximálny počet opakovaní** — 1–20 pokusov pri zlyhaní.
- **Predvolená snímka videa** — 8 s alebo Concat.
- **Max. obrázkov na prompt** — nastavené podľa režimu.
- **Jazyk** — prepínajte rozhranie medzi 7 jazykmi.

---

## 💡 Tipy & osvedčené postupy

**Písanie promptov**
- Buďte konkrétni, pokiaľ ide o subjekt, štýl, pohyb kamery a osvetlenie.
- Anglické prompty bývajú na Google Flow najspoľahlivejšie.
- Oddeľte prompty jedným prázdnym riadkom.

**Priepustnosť vs. stabilita**
- Mimo špičky: ~3 súbežné prompty fungujú dobre.
- V čase špičky: znížte na 2 a zvýšte oneskorenie na ~30 s — menej chýb „creation failed“.
- Väčšia súbežnosť = rýchlejšie, ale menej stabilné; dolaďte podľa potreby.

**Správa podkladov**
- Pomenujte referenčné obrázky zrozumiteľne, aby automatické priraďovanie fungovalo.
- Držte sa PNG / JPG / GIF, ideálne pod 10 MB každý.

**Spoľahlivosť**
- Nechajte **Automatické opakovanie** zapnuté pre nočné dávky bez dozoru.
- Vyššie oneskorenie = nižšie zaťaženie servera = menej zlyhaní.

---

## 🔧 Riešenie problémov

| Príznak | Príčina & riešenie |
| --- | --- |
| **Rozšírenie nič nerobí** | Musíte byť na **stránke projektu** Google Flow. Skontrolujte, či je rozšírenie zapnuté, obnovte stránku a znova otvorte panel. |
| **„Cannot create video“** | Google Flow je dočasne preťažený. Nebojte sa — rozšírenie počká a skúša znova približne každých 30 s, kým sa neuvoľní miesto. |
| **Videá/obrázky sa nesťahujú** | V Chrome: **Nastavenia → Stiahnuté súbory → vypnite** *„Pred stiahnutím každého súboru sa opýtať, kam ho uložiť.“* Potom znova skontrolujte kvalitu sťahovania v Nastaveniach. |
| **„Policy error“** | Váš prompt alebo obrázok spustil obsahové pravidlá Googlu. Nástroj túto úlohu preskočí a automaticky prejde na ďalšiu. |
| **Generovanie stále zlyháva** | Skontrolujte pripojenie, overte platnosť promptov, zvýšte Maximálny počet opakovaní a preštudujte konzolu prehliadača pre indície. |
| **Stránka sa sama oddialila** | Zámerne — nástroj upravuje priblíženie, aby dokázal presne nájsť tlačidlá. Nemeňte priblíženie manuálne, kým beží dávka. |
| **Banner „being debugged“ nezmizne** | Počas behu očakávané (pozri Rýchly štart). Zmizne, keď sa dávka dokončí alebo ju zastavíte. |

---

## ❓ Časté otázky

**Je VEO Automation prepojené s Googlom?**
Nie. Je to nezávislý nástroj tretej strany, ktorý automatizuje verejnú webovú aplikáciu Google Flow. Nie je prepojené s Googlom, schválené Googlom ani s ním spojené.

**Čo je Nano Banana?**
Nano Banana je obrázkový model dostupný cez Google Flow. VEO Automation vám umožňuje dávkovo generovať a automaticky sťahovať obrázky Nano Banana popri vašich videách VEO 3 — z toho istého frontu.

**Môžem naozaj generovať stovky videí naraz?**
Áno. Nahrajte súbor `.txt` s promptmi (alebo vložte dlhý zoznam) a front ich spracuje jeden po druhom s automatickými opakovaniami. Praktická priepustnosť závisí od zaťaženia Google Flow a vašich nastavení súbežnosti/oneskorenia.

**Funguje to pre krátke vertikálne video?**
Áno — nastavte pomer strán na **9:16** pre TikTok / Reels / Shorts, **16:9** pre YouTube alebo **1:1** pre štvorec.

**Kam idú moje súbory?**
Do priečinka Stiahnuté súbory v Chrome, usporiadané do jedného podpriečinka na projekt, automaticky premenované tak, aby sa dali ľahko triediť.

**Potrebujem API kľúč?**
Nie. Ovláda vašu vlastnú prihlásenú reláciu Google Flow v prehliadači — nie je potrebný samostatný API kľúč ani vývojárske konto.

**Posielajú sa moje údaje niekam?**
Vaše prompty, obrázky a videá sa spracúvajú vo vašom prehliadači na Google Flow. Rozšírenie ukladá nastavenia lokálne. Pozri [Súkromie & oprávnenia](#-súkromie--oprávnenia).

**Ktoré prehliadače sú podporované?**
Chrome 137+ a prehliadače založené na Chromiu (Edge, Brave). Vyžaduje sa bočný panel.

---

## 🔒 Súkromie & oprávnenia

- **Beží vo vašom prehliadači.** Automatizácia prebieha vo vašej vlastnej relácii Google Flow.
- **Minimum údajov.** Nastavenia sa ukladajú v lokálnom úložisku Chromu. Rozšírenie nepredáva ani nezhromažďuje váš kreatívny obsah.
- **Obmedzené oprávnenia.** Prístup k hostiteľovi je obmedzený na `labs.google/*` (na automatizáciu Flow) a vlastný backend rozšírenia (na prihlásenie a kvótu).
- **Oprávnenie debuggera** sa používa výhradne na odosielanie dôveryhodných vstupných udalostí do Google Flow, čo stránka vyžaduje — pozri [Rýchly štart](#-rýchly-štart).

Úplné podrobnosti: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Ceny

VEO Automation je **freemium**:

- **Zadarmo** — denná kvóta na generovanie, ktorá sa každý deň obnovuje. Skvelé na vyskúšanie a ľahké používanie.
- **Pro** — vyššia alebo neobmedzená kvóta pre pokročilých používateľov, ktorí spúšťajú veľké dávky.

Prihláste sa v bočnom paneli, aby ste videli svoju aktuálnu kvótu. Spravujte svoj plán na [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Odkazy

- **Inštalácia:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=sk)
- **Webová stránka:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Vyhlásenie o vylúčení zodpovednosti: VEO Automation je nezávislý projekt a **nie** je prepojený s Googlom ani tímom Google Flow, nimi schválený ani s nimi spojený. „VEO“, „Nano Banana“, „Google Flow“ a „Google“ sú ochranné známky spoločnosti Google LLC. Používanie tohto nástroja podlieha zmluvným podmienkam spoločnosti Google._

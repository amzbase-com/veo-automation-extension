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

[![Telepítés a Chrome Web Store-ból](https://img.shields.io/badge/⬇_Telepítés-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hu)
[![Weboldal](https://img.shields.io/badge/🌐_Weboldal-Meglátogatás-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Kötegelt Google Flow automatizálás VEO 3 videókhoz és Nano Banana képekhez

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> A **VEO Automation** az a Chrome-bővítmény, amely a [Google Flow](https://labs.google/fx/tools/flow) eszközt kötegelt generáló stúdióvá alakítja. Állítson sorba több száz promptot, hozzon létre **VEO 3** videókat és **Nano Banana** képeket tömegesen, és töltse le automatikusan minden eredményt — nincs többé promptonkénti dajkálás.

**Kulcsszavak, amelyeket ez az útmutató lefed:** Google Flow automatizálás · VEO automatizálás · VEO 3 kötegelt generálás · Nano Banana kötegelt képgenerátor · tömeges AI-videógenerátor · VEO videók automatikus letöltése · Google Flow Chrome-bővítmény.

---

## 📑 Tartalomjegyzék

- [Miért a VEO Automation](#-miért-a-veo-automation)
- [Fő funkciók](#-fő-funkciók)
- [Telepítés](#-telepítés)
- [Gyors kezdés](#-gyors-kezdés)
- [Generálási módok](#️-generálási-módok)
- [Beállítások referencia](#️-beállítások-referencia)
- [Tippek és bevált gyakorlatok](#-tippek-és-bevált-gyakorlatok)
- [Hibaelhárítás](#-hibaelhárítás)
- [GYIK](#-gyik)
- [Adatvédelem és engedélyek](#-adatvédelem-és-engedélyek)
- [Árazás](#-árazás)

---

## 🚀 Miért a VEO Automation

A Google Flow erőteljes, de a hivatalos felület arra kényszeríti, hogy **egyszerre csak egy promptot** futtasson, és **egyszerre csak egy fájlt** töltsön le. Ha nagy mennyiségben gyárt tartalmat — rövid videókat, marketinges kreatívokat, storyboardokat, termékfotókat —, ez a kézi körforgás a szűk keresztmetszet.

A VEO Automation eltünteti ezt:

- **Illessze be a listát, és menjen el.** Dobjon be tucatnyi vagy több száz promptot, és a bővítmény egymás után, újrapróbálkozásokkal feldolgozza őket, miközben Ön mással foglalkozik.
- **VEO 3 videók *és* Nano Banana képek egyetlen eszközben.** A legtöbb automatizálás csak a videóval foglalkozik. Ez egyetlen oldalsávból kötegelten kezeli mind a Google Flow videomodelljeit, mind a Nano Banana képmodellt.
- **A fájlok automatikusan a lemezre kerülnek.** Minden kész videót és képet átnevez és projektenkénti mappába ment — nincs jobbklikk-mentés maraton.

Ha *Google Flow kötegelt eszközre*, *VEO 3 tömeges generátorra* vagy a *Nano Banana képek automatikus letöltésének* módjára keresett rá, akkor ez pontosan ehhez készült.

---

## ✨ Fő funkciók

| Funkció | Mit csinál |
| --- | --- |
| 🚀 **Kötegelt sor** | Korlátlan számú promptot adhat hozzá egy várólistához; a feladatok automatikusan, egymás után futnak le. |
| 📝 **Szövegből videó (VEO 3)** | Illesszen be promptokat vagy töltsön fel egy több száz soros `.txt` fájlt videók tömeges előállításához. |
| 🖼️ **Képből videó (VEO 3)** | Keltsen életre állóképeket kezdő-keret / záró-keret vezérléssel. |
| 🎨 **Szövegből kép (Nano Banana)** | Generáljon képeket szöveges leírásokból, kötegelten. |
| 🔄 **Képből kép (Nano Banana)** | Alakítson át vagy szerkesszen referenciaképeket nagy mennyiségben. |
| 💾 **Automatikus letöltés** | A kész videókat és képeket azonnal a gépére menti, projektmappa szerint rendezve. |
| 🔁 **Automatikus újrapróbálkozás** | Hálózati zavar vagy „létrehozás sikertelen” a Google oldalán? Vár, és automatikusan újrapróbálkozik. |
| 🔗 **Klipek összefűzése (concat)** | Fűzzön össze 8 másodperces szakaszokat hosszabb, folyamatos videókká. |
| ⚙️ **Mély testreszabás** | Válasszon modellt, képarányt (16:9 / 9:16 / 1:1), kimeneteket promptonként (1–4), párhuzamosságot és promptonkénti késleltetést. |
| 🌍 **7 nyelv** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Telepítés

### Chrome Web Store (ajánlott)

1. Nyissa meg a [**VEO Automation oldalát**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hu) a Chrome Web Store-ban.
2. Kattintson a **Hozzáadás a Chrome-hoz** → **Bővítmény hozzáadása** lehetőségre.
3. Rögzítse a bővítményt: kattintson a kirakós ikonra a Chrome eszköztárában, majd a **VEO Automation** melletti gombostűre, hogy legközelebb egyetlen kattintással elérhető legyen.

> **Kompatibilitás:** Chrome 137+ (és Chromium-alapú böngészők, például Edge és Brave). A bővítmény **oldalsávként** nyílik meg a Google Flow mellett.

---

## ⚡ Gyors kezdés

1. **Nyissa meg a Google Flow-t.** Lépjen a [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) oldalra, és nyisson meg (vagy hozzon létre) egy projektet. A bővítmény csak a Flow projektoldalakon aktiválódik.
2. **Nyissa meg az oldalsávot.** Kattintson a VEO Automation ikonjára. Jelentkezzen be a napi kvótája feloldásához.
3. **Válasszon módot.** Válasszon az öt generálási mód közül (lent).
4. **Adja hozzá a promptjait.** Gépelje be őket, vagy töltsön fel egy `.txt` fájlt.
5. **Kattintson a Futtatás gombra.** Figyelje, ahogy a sor feldolgozza az egyes feladatokat, hibák esetén újrapróbálkozik, és automatikusan letölti az eredményeket.

> ℹ️ **Figyelmeztetés a „hibakeresés” sávval kapcsolatban.** Amíg a bővítmény fut, a Chrome egy *„… hibakeresése folyik”* sávot jelenít meg felül. Ez szükséges: a Google Flow csak valódi, megbízható felhasználói bevitelt fogad el, ezért a bővítmény a Chrome hivatalos hibakeresési felületén keresztül vezérli az oldalt. Ez nem rosszindulatú program — ez a megbízható automatizálás ára. Ne zárja be a sávot, amíg egy köteg fut.

---

## 🎛️ Generálási módok

### 1. Szövegből videó — VEO 3

Állítson elő videókat tömegesen, közvetlenül szövegből.

1. Válassza a **Szövegből videó** lehetőséget.
2. Írja be a promptokat a mezőbe (minden promptot **üres sorral** válasszon el) **vagy** kattintson a **.txt feltöltése** gombra egy promptlista importálásához.
3. Állítsa be az időtartamot (egyetlen 8 mp-es klip, vagy **Concat** hosszabb, összefűzött videókhoz).
4. Kattintson a **Futtatás** gombra.

**Példa promptlista:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Képből videó — VEO 3

Keltsen életre állóképeket.

1. Válassza a **Képből videó** lehetőséget.
2. Kattintson a **Képek kiválasztása** gombra (a többszörös kijelölés támogatott), és húzással rendezze át őket név, dátum vagy egyéni sorrend szerint.
3. Írjon egy promptot képenként (üres sorral elválasztva).
4. Válassza ki az időtartamot, majd kattintson a **Futtatás** gombra.

> **Tipp:** Használjon kezdő-keretet + záró-keretet annak vezérléséhez, hogyan kezdődik és végződik a mozgás. Állítson be 1–2 képet promptonként a Beállításokban.

### 3. Szövegből kép — Nano Banana

Generáljon képeket leírásokból, kötegelten.

1. Válassza a **Szövegből kép** lehetőséget.
2. Írjon be részletes kép-promptokat (üres sorral elválasztva).
3. Állítsa be a képarányt és a képminőséget a Beállításokban.
4. **Futtatás** — minden kép automatikusan letöltődik az Ön által választott felbontásban (1K / 2K / 4K).

### 4. Képből kép — Nano Banana

Szerkesszen vagy stilizáljon át referenciaképeket nagy mennyiségben.

1. Válassza a **Képből kép** lehetőséget.
2. Töltsön fel forrásképeket.
3. Írjon átalakító promptokat (pl. *„ugyanaz a karakter, cyberpunk ruhában, tetőn éjjel”*).
4. **Futtatás** a referenciái alapján készülő variációk generálásához.

> **Karakterek automatikus egyeztetése fájlnév alapján (opcionális):** nevezze el a referenciáit `dog.png`, `cat.png`, `duck.png` néven. Egy prompt, amely megemlíti, hogy *„dog playing with cat”*, automatikusan behúzza a `dog.png` és `cat.png` fájlokat. Tökéletes a karakterek konzisztens megtartásához egy sorozaton belül.

### 5. Sorkezelés

- Lássa az összes függőben lévő feladatot a **Prompt sorban**.
- **Távolítsa el** a már nem szükséges feladatokat, vagy **állítson le** egy futó köteget.
- Kövesse nyomon a haladást promptonként, valós időben.

---

## ⚙️ Beállítások referencia

Nyissa meg a **Beállítások** lapot a viselkedés finomhangolásához.

**Általános**
- **Alapértelmezett mód** — minden alkalommal automatikusan kiválasztva, amikor megnyitja a panelt.
- **Alapértelmezett képarány** — 16:9, 9:16 vagy 1:1.
- **Kimenetek promptonként** — 1–4 videó/kép promptonként.
- **Párhuzamos promptok** — egyszerre 1–6 prompt futtatása.
- **Prompt-késleltetés** — várjon 0–300 mp-et a promptok között a szerverterhelés csökkentéséhez.

**Modellek**
- **Videomodell** — válassza ki a VEO modelljét (pl. VEO 3 / VEO 3 Fast).
- **Képmodell** — Nano Banana a szövegből kép és a képből kép módokhoz.

**Letöltés**
- **Videominőség** — 720p, 1080p vagy kikapcsolva.
- **Képminőség** — 1K, 2K, 4K vagy kikapcsolva.
- A fájlok a Chrome Letöltések mappájába kerülnek, projektenként egy almappába.

**Speciális**
- **Maximális újrapróbálkozások** — 1–20 kísérlet hiba esetén.
- **Alapértelmezett videókeret** — 8 mp vagy Concat.
- **Maximális képek promptonként** — módonként beállítható.
- **Nyelv** — váltson a felület között 7 nyelven.

---

## 💡 Tippek és bevált gyakorlatok

**Promptok írása**
- Legyen pontos a témát, stílust, kameramozgást és megvilágítást illetően.
- Az angol promptok általában a legmegbízhatóbbak a Google Flow-n.
- A promptokat egyetlen üres sorral válassza el.

**Áteresztőképesség vs. stabilitás**
- Csúcsidőn kívül: ~3 párhuzamos prompt jól működik.
- Csúcsidőben: csökkentse 2-re, és emelje a késleltetést ~30 mp-re — kevesebb „létrehozás sikertelen” hiba.
- Több párhuzamosság = gyorsabb, de kevésbé stabil; hangolja ízlés szerint.

**Eszközök kezelése**
- Nevezze el egyértelműen a referenciaképeket, hogy az automatikus egyeztetés működjön.
- Maradjon a PNG / JPG / GIF formátumoknál, ideálisan egyenként 10 MB alatt.

**Megbízhatóság**
- Hagyja bekapcsolva az **Automatikus újrapróbálkozást** a felügyelet nélküli, éjszakai kötegekhez.
- Magasabb késleltetés = kisebb szerverterhelés = kevesebb hiba.

---

## 🔧 Hibaelhárítás

| Tünet | Ok és megoldás |
| --- | --- |
| **A bővítmény nem csinál semmit** | Egy Google Flow **projekt**oldalon kell lennie. Ellenőrizze, hogy a bővítmény engedélyezve van-e, frissítse az oldalt, és nyissa meg újra a panelt. |
| **„Nem hozható létre videó”** | A Google Flow átmenetileg túlterhelt. Semmi gond — a bővítmény vár, és körülbelül 30 mp-enként újrapróbálkozik, amíg egy hely fel nem szabadul. |
| **A videók/képek nem töltődnek le** | A Chrome-ban: **Beállítások → Letöltések → kapcsolja ki** a *„Letöltés előtt kérdezze meg minden fájl mentési helyét”* opciót. Majd ellenőrizze újra a letöltési minőséget a Beállításokban. |
| **„Szabályzati hiba”** | A promptja vagy képe megsértette a Google tartalomszabályzatát. Az eszköz kihagyja azt a feladatot, és automatikusan a következőre lép. |
| **A generálás folyamatosan sikertelen** | Ellenőrizze a kapcsolatát, győződjön meg a promptok érvényességéről, emelje a maximális újrapróbálkozások számát, és nézze át a böngésző konzolját nyomok után. |
| **Az oldal magától kicsinyített** | Szándékos — az eszköz módosítja a nagyítást, hogy pontosan megtalálja a gombokat. Ne módosítsa kézzel a nagyítást, amíg egy köteg fut. |
| **A „hibakeresés folyik” sáv nem tűnik el** | Futás közben ez várható (lásd Gyors kezdés). Eltűnik, amikor a köteg befejeződik, vagy Ön leállítja. |

---

## ❓ GYIK

**A VEO Automation kapcsolatban áll a Google-lel?**
Nem. Ez egy független, harmadik féltől származó eszköz, amely a nyilvános Google Flow webalkalmazást automatizálja. Nem áll kapcsolatban a Google-lel, nem támogatja a Google, és nincs összeköttetésben vele.

**Mi az a Nano Banana?**
A Nano Banana a Google Flow-n keresztül elérhető képmodell. A VEO Automation lehetővé teszi, hogy kötegelten generáljon és automatikusan letöltsön Nano Banana képeket a VEO 3 videói mellett — ugyanabból a sorból.

**Tényleg generálhatok több száz videót egyszerre?**
Igen. Töltsön fel egy `.txt` fájlt promptokkal (vagy illesszen be egy hosszú listát), és a sor egyesével dolgozza fel őket automatikus újrapróbálkozásokkal. A gyakorlati áteresztőképesség a Google Flow terhelésétől, valamint a párhuzamossági/késleltetési beállításaitól függ.

**Működik függőleges rövid videókhoz?**
Igen — állítsa a képarányt **9:16**-ra TikTok / Reels / Shorts esetén, **16:9**-re YouTube esetén, vagy **1:1**-re négyzet alakúhoz.

**Hová kerülnek a fájljaim?**
A Chrome Letöltések mappájába, projektenként egy almappába rendezve, automatikusan átnevezve, hogy könnyen rendezhetők legyenek.

**Szükségem van API-kulcsra?**
Nem. A böngészőben az Ön saját, bejelentkezett Google Flow munkamenetét vezérli — nincs szükség külön API-kulcsra vagy fejlesztői fiókra.

**Elküldik valahová az adataimat?**
A promptjai, képei és videói a böngészőjében, a Google Flow-n kerülnek feldolgozásra. A bővítmény a beállításokat helyben tárolja. Lásd [Adatvédelem és engedélyek](#-adatvédelem-és-engedélyek).

**Mely böngészők támogatottak?**
Chrome 137+ és Chromium-alapú böngészők (Edge, Brave). Oldalsáv szükséges.

---

## 🔒 Adatvédelem és engedélyek

- **A böngészőjében fut.** Az automatizálás az Ön saját Google Flow munkamenetében történik.
- **Minimális adat.** A beállítások a Chrome helyi tárolójában vannak tárolva. A bővítmény nem adja el és nem gyűjti be az Ön kreatív tartalmát.
- **Szűkre szabott engedélyek.** A gazdagép-hozzáférés a `labs.google/*` címre (a Flow automatizálásához) és a bővítmény saját háttérrendszerére (a bejelentkezéshez és a kvótához) korlátozódik.
- **A hibakereső engedély** kizárólag arra szolgál, hogy megbízható beviteli eseményeket küldjön a Google Flow-nak, amit az oldal megkövetel — lásd [Gyors kezdés](#-gyors-kezdés).

Teljes részletek: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Árazás

A VEO Automation **freemium**:

- **Ingyenes** — napi generálási kvóta, amely minden nap visszaáll. Kiváló kipróbáláshoz és könnyű használathoz.
- **Pro** — magasabb vagy korlátlan kvóta a nagy kötegeket futtató haladó felhasználóknak.

Jelentkezzen be az oldalsávban az aktuális kvótája megtekintéséhez. Kezelje a csomagját itt: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Hivatkozások

- **Telepítés:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hu)
- **Weboldal:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Jognyilatkozat: A VEO Automation egy független projekt, amely **nem** áll kapcsolatban a Google-lel vagy a Google Flow csapatával, nem támogatja őket, és nincs összeköttetésben velük. A „VEO”, „Nano Banana”, „Google Flow” és „Google” a Google LLC védjegyei. Az eszköz használata a Google szolgáltatási feltételei alá tartozik._

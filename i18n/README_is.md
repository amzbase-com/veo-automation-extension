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

[![Setja upp úr Chrome Web Store](https://img.shields.io/badge/⬇_Setja_upp-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=is)
[![Vefsíða](https://img.shields.io/badge/🌐_Vefsíða-Heimsækja-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Magnframleiðsla í Google Flow fyrir VEO 3 myndskeið og Nano Banana myndir

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** er Chrome-viðbótin sem breytir [Google Flow](https://labs.google/fx/tools/flow) í magnframleiðslustofu. Settu hundruð skipana í biðröð, framleiddu **VEO 3** myndskeið og **Nano Banana** myndir í magni og halaðu sjálfkrafa niður hverri útkomu — ekki lengur að passa eina skipun í einu.

**Leitarorð sem þessi handbók nær yfir:** Google Flow sjálfvirkni · VEO sjálfvirkni · VEO 3 magnframleiðsla · Nano Banana magnmyndaframleiðandi · magn-myndskeiðaframleiðandi með gervigreind · sjálfvirkt niðurhal á VEO myndskeiðum · Google Flow Chrome-viðbót.

---

## 📑 Efnisyfirlit

- [Hvers vegna VEO Automation](#-hvers-vegna-veo-automation)
- [Helstu eiginleikar](#-helstu-eiginleikar)
- [Uppsetning](#-uppsetning)
- [Fljótleg byrjun](#-fljótleg-byrjun)
- [Framleiðsluhamir](#️-framleiðsluhamir)
- [Stillingayfirlit](#️-stillingayfirlit)
- [Ráð og bestu venjur](#-ráð-og-bestu-venjur)
- [Bilanaleit](#-bilanaleit)
- [Algengar spurningar](#-algengar-spurningar)
- [Persónuvernd og heimildir](#-persónuvernd-og-heimildir)
- [Verðlagning](#-verðlagning)

---

## 🚀 Hvers vegna VEO Automation

Google Flow er öflugt, en opinbera viðmótið neyðir þig til að keyra **eina skipun í einu** og hala niður **einni skrá í einu**. Ef þú framleiðir efni í miklu magni — stutt myndskeið, markaðsefni, söguborð, vörumyndir — verður þessi handvirka lykkja að flöskuhálsi.

VEO Automation fjarlægir hann:

- **Límdu inn lista, gakktu burt.** Hentu inn tugum eða hundruðum skipana og viðbótin vinnur þær í röð, með endurtilraunum, á meðan þú gerir eitthvað annað.
- **VEO 3 myndskeið *og* Nano Banana myndir í einu tóli.** Flest sjálfvirkniverkfæri snerta aðeins myndskeið. Þetta vinnur bæði myndskeiðalíkön Google Flow og Nano Banana myndlíkanið í magni — úr einu hliðarspjaldi.
- **Skrárnar lenda sjálfkrafa á diskinum.** Hvert fullbúið myndskeið og mynd er endurnefnt og vistað í möppu fyrir hvert verkefni — engin hægrismells-vistunar-maraþon.

Ef þú leitaðir að *Google Flow magntóli*, *VEO 3 magnframleiðanda* eða leið til að *hala sjálfkrafa niður Nano Banana myndum*, þá er þetta byggt nákvæmlega fyrir það.

---

## ✨ Helstu eiginleikar

| Eiginleiki | Hvað hann gerir |
| --- | --- |
| 🚀 **Magnbiðröð** | Bættu ótakmörkuðum fjölda skipana í biðlista; verkefnin keyra hvert á eftir öðru, sjálfkrafa. |
| 📝 **Texti-í-myndskeið (VEO 3)** | Límdu inn skipanir eða halaðu upp `.txt` skrá með hundruðum lína til að fjöldaframleiða myndskeið. |
| 🖼️ **Mynd-í-myndskeið (VEO 3)** | Lífgaðu kyrrmyndir með stjórn á upphafsramma / endaramma. |
| 🎨 **Texti-í-mynd (Nano Banana)** | Framleiddu myndir úr textalýsingum í magni. |
| 🔄 **Mynd-í-mynd (Nano Banana)** | Umbreyttu eða breyttu viðmiðunarmyndum í stórum stíl. |
| 💾 **Sjálfvirkt niðurhal** | Vistar fullbúin myndskeið og myndir samstundis á vélina þína, raðað eftir verkefnamöppu. |
| 🔁 **Sjálfvirk endurtilraun** | Nettengingarhökt eða „sköpun mistókst“ hjá Google? Það bíður og reynir sjálfkrafa aftur. |
| 🔗 **Tenging myndbúta (concat)** | Saumaðu saman 8 sekúndna búta í lengri samfelld myndskeið. |
| ⚙️ **Djúp sérstilling** | Veldu líkan, myndhlutfall (16:9 / 9:16 / 1:1), útkomur á hverja skipun (1–4), samhliða keyrslu og töf milli skipana. |
| 🌍 **7 tungumál** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Uppsetning

### Chrome Web Store (mælt með)

1. Opnaðu [**VEO Automation skráninguna**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=is) í Chrome Web Store.
2. Smelltu á **Bæta við Chrome** → **Bæta við viðbót**.
3. Festu viðbótina: smelltu á púslukubbstáknið á tækjastiku Chrome, síðan á títuprjóninn við hlið **VEO Automation**, svo hún sé í einum smelli næst.

> **Samhæfni:** Chrome 137+ (og vafrar byggðir á Chromium eins og Edge og Brave). Viðbótin opnast sem **hliðarspjald** við hlið Google Flow.

---

## ⚡ Fljótleg byrjun

1. **Opnaðu Google Flow.** Farðu á [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) og opnaðu (eða búðu til) verkefni. Viðbótin virkjast aðeins á verkefnasíðum Flow.
2. **Opnaðu hliðarspjaldið.** Smelltu á VEO Automation táknið. Skráðu þig inn til að opna daglega kvótann þinn.
3. **Veldu ham.** Veldu einn af fimm framleiðsluhömunum (hér að neðan).
4. **Bættu við skipunum.** Sláðu þær inn eða halaðu upp `.txt` skrá.
5. **Smelltu á Keyra.** Horfðu á biðröðina vinna hvert verkefni, endurtaka við villur og hala sjálfkrafa niður útkomum.

> ℹ️ **Athugasemd um „villuleitar“-borðann.** Á meðan viðbótin keyrir sýnir Chrome borða efst með *„… er verið að villuleita“*. Þetta er nauðsynlegt: Google Flow samþykkir aðeins ósvikið, treyst notandainntak, svo viðbótin stýrir síðunni gegnum opinbert villuleitarviðmót Chrome. Þetta er ekki spilliforrit — það er verðið fyrir áreiðanlega sjálfvirkni. Ekki loka borðanum á meðan magnvinnsla er í gangi.

---

## 🎛️ Framleiðsluhamir

### 1. Texti-í-myndskeið — VEO 3

Fjöldaframleiddu myndskeið beint úr texta.

1. Veldu **Texti-í-myndskeið**.
2. Sláðu inn skipanir í reitinn (aðgreindu hverja skipun með **auðri línu**) **eða** smelltu á **Hala upp .txt** til að flytja inn skipanalista.
3. Stilltu lengd (einn 8s bútur, eða **Concat** fyrir lengri tengd myndskeið).
4. Smelltu á **Keyra**.

**Dæmi um skipanalista:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Mynd-í-myndskeið — VEO 3

Vektu kyrrmyndir til lífs.

1. Veldu **Mynd-í-myndskeið**.
2. Smelltu á **Velja myndir** (fjölval stutt) og dragðu til að endurraða eftir nafni, dagsetningu eða eigin röð.
3. Skrifaðu skipun fyrir hverja mynd (aðgreindar með auðri línu).
4. Veldu lengd og smelltu svo á **Keyra**.

> **Ráð:** Notaðu upphafsramma + endaramma til að stýra því hvernig hreyfingin byrjar og endar. Stilltu 1–2 myndir á hverja skipun í Stillingum.

### 3. Texti-í-mynd — Nano Banana

Framleiddu myndir úr lýsingum, í magni.

1. Veldu **Texti-í-mynd**.
2. Sláðu inn ítarlegar myndaskipanir (aðgreindar með auðri línu).
3. Stilltu myndhlutfall og myndgæði í Stillingum.
4. **Keyra** — hver mynd hleðst sjálfkrafa niður í þeirri upplausn sem þú valdir (1K / 2K / 4K).

### 4. Mynd-í-mynd — Nano Banana

Breyttu eða endurmótaðu viðmiðunarmyndir í stórum stíl.

1. Veldu **Mynd-í-mynd**.
2. Halaðu upp upprunamyndum.
3. Skrifaðu umbreytingarskipanir (t.d. *„sama persóna, cyberpunk-búningur, þak að nóttu“*).
4. **Keyra** til að framleiða tilbrigði byggð á viðmiðunum þínum.

> **Para persónur sjálfkrafa eftir skráarnafni (valfrjálst):** nefndu viðmiðanir þínar `dog.png`, `cat.png`, `duck.png`. Skipun sem nefnir *„hundur að leika við kött“* dregur sjálfkrafa inn `dog.png` og `cat.png`. Fullkomið til að halda persónum samkvæmum í gegnum heila röð.

### 5. Stýring biðraðar

- Sjáðu hvert verkefni í bið í **Skipanabiðröðinni**.
- **Fjarlægðu** verkefni sem þú þarft ekki lengur, eða **Stöðvaðu** keyrandi magnvinnslu.
- Fylgstu með framvindu í rauntíma fyrir hverja skipun.

---

## ⚙️ Stillingayfirlit

Opnaðu **Stillingar** flipann til að fínstilla hegðun.

**Almennt**
- **Sjálfgefinn hamur** — valinn sjálfkrafa í hvert sinn sem þú opnar spjaldið.
- **Sjálfgefið myndhlutfall** — 16:9, 9:16 eða 1:1.
- **Útkomur á hverja skipun** — 1–4 myndskeið/myndir á hverja skipun.
- **Samhliða skipanir** — keyrðu 1–6 skipanir á sama tíma.
- **Töf milli skipana** — bíddu 0–300s milli skipana til að létta álagi á þjóninn.

**Líkön**
- **Myndskeiðalíkan** — veldu VEO líkanið þitt (t.d. VEO 3 / VEO 3 Fast).
- **Myndlíkan** — Nano Banana fyrir texta-í-mynd og mynd-í-mynd.

**Niðurhal**
- **Myndskeiðagæði** — 720p, 1080p eða af.
- **Myndgæði** — 1K, 2K, 4K eða af.
- Skrár vistast í niðurhalsmöppu Chrome, ein undirmappa fyrir hvert verkefni.

**Ítarlegt**
- **Hámark endurtilrauna** — 1–20 tilraunir við bilun.
- **Sjálfgefinn myndskeiðarammi** — 8s eða Concat.
- **Hámark mynda á hverja skipun** — stillt fyrir hvern ham.
- **Tungumál** — skiptu viðmótinu milli 7 tungumála.

---

## 💡 Ráð og bestu venjur

**Að skrifa skipanir**
- Vertu nákvæm/ur um viðfang, stíl, myndavélahreyfingu og lýsingu.
- Enskar skipanir hafa tilhneigingu til að vera áreiðanlegastar á Google Flow.
- Aðgreindu skipanir með einni auðri línu.

**Afköst á móti stöðugleika**
- Utan álagstíma: ~3 samhliða skipanir virka vel.
- Á álagstímum: farðu niður í 2 og hækkaðu töfina í ~30s — færri „sköpun mistókst“ villur.
- Meiri samhliðun = hraðar en óstöðugra; fínstilltu eftir smekk.

**Að stýra eignum**
- Nefndu viðmiðunarmyndir skýrt svo sjálfvirk pörun virki.
- Haltu þig við PNG / JPG / GIF, helst undir 10 MB hver.

**Áreiðanleiki**
- Hafðu **Sjálfvirka endurtilraun** virka fyrir eftirlitslausar magnkeyrslur yfir nótt.
- Meiri töf = léttara álag á þjóninn = færri bilanir.

---

## 🔧 Bilanaleit

| Einkenni | Orsök og lausn |
| --- | --- |
| **Viðbótin gerir ekkert** | Þú verður að vera á **verkefnasíðu** Google Flow. Staðfestu að viðbótin sé virk, endurnýjaðu og opnaðu spjaldið aftur. |
| **„Get ekki búið til myndskeið“** | Google Flow er tímabundið ofhlaðið. Engar áhyggjur — viðbótin bíður og reynir aftur á ~30s fresti þar til pláss losnar. |
| **Myndskeið/myndir hala ekki niður** | Í Chrome: **Stillingar → Niðurhal → slökktu á** *„Spyrja hvar á að vista hverja skrá fyrir niðurhal.“* Athugaðu svo niðurhalsgæðin aftur í Stillingum. |
| **„Stefnuvilla“** | Skipun þín eða mynd braut innihaldsstefnu Google. Tólið sleppir því verkefni og fer sjálfkrafa á það næsta. |
| **Framleiðsla heldur áfram að mistakast** | Athugaðu tenginguna þína, staðfestu að skipanir séu gildar, hækkaðu Hámark endurtilrauna og skoðaðu vafrastjórnborðið eftir vísbendingum. |
| **Síðan minnkaði aðdráttinn af sjálfu sér** | Viljandi — tólið stillir aðdrátt svo það geti fundið hnappa nákvæmlega. Ekki breyta aðdrætti handvirkt á meðan magnvinnsla keyrir. |
| **„Verið að villuleita“-borðinn hverfur ekki** | Búist við honum á meðan keyrt er (sjá Fljótlega byrjun). Hann hverfur þegar magnvinnslunni lýkur eða þú stöðvar hana. |

---

## ❓ Algengar spurningar

**Er VEO Automation tengt Google?**
Nei. Það er sjálfstætt þriðju-aðila tól sem gerir opinberu Google Flow vefforritið sjálfvirkt. Það er ekki tengt, stutt af eða í neinu sambandi við Google.

**Hvað er Nano Banana?**
Nano Banana er myndlíkanið sem er aðgengilegt gegnum Google Flow. VEO Automation gerir þér kleift að magnframleiða og hala sjálfkrafa niður Nano Banana myndum samhliða VEO 3 myndskeiðunum þínum — úr sömu biðröð.

**Get ég virkilega framleitt hundruð myndskeiða í einu?**
Já. Halaðu upp `.txt` skrá með skipunum (eða límdu inn langan lista) og biðröðin vinnur þær eina af annarri með sjálfvirkum endurtilraunum. Raunhæf afköst fara eftir álagi á Google Flow og stillingum þínum á samhliðun/töf.

**Virkar það fyrir lóðrétt stutt myndskeið?**
Já — stilltu myndhlutfallið á **9:16** fyrir TikTok / Reels / Shorts, **16:9** fyrir YouTube eða **1:1** fyrir ferning.

**Hvert fara skrárnar mínar?**
Í niðurhalsmöppu Chrome, raðað í eina undirmöppu fyrir hvert verkefni, endurnefndar sjálfkrafa svo auðvelt sé að flokka þær.

**Þarf ég API-lykil?**
Nei. Það stýrir þinni eigin innskráðu Google Flow lotu í vafranum — enginn sérstakur API-lykill eða þróunaraðgangur nauðsynlegur.

**Eru gögnin mín send eitthvað?**
Skipanir þínar, myndir og myndskeið eru unnin í vafranum þínum á Google Flow. Viðbótin geymir stillingar staðbundið. Sjá [Persónuvernd og heimildir](#-persónuvernd-og-heimildir).

**Hvaða vafrar eru studdir?**
Chrome 137+ og vafrar byggðir á Chromium (Edge, Brave). Hliðarspjald er nauðsynlegt.

---

## 🔒 Persónuvernd og heimildir

- **Keyrir í vafranum þínum.** Sjálfvirknin gerist í þinni eigin Google Flow lotu.
- **Lágmarksgögn.** Stillingar eru geymdar í staðbundinni geymslu Chrome. Viðbótin selur ekki né safnar skapandi efni þínu.
- **Afmarkaðar heimildir.** Hýsilaðgangur er takmarkaður við `labs.google/*` (til að gera Flow sjálfvirkt) og bakenda viðbótarinnar sjálfrar (fyrir innskráningu og kvóta).
- **Villuleitarheimildin** er eingöngu notuð til að senda treyst inntaksatburði til Google Flow, sem síðan krefst — sjá [Fljótlega byrjun](#-fljótleg-byrjun).

Allar upplýsingar: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Verðlagning

VEO Automation er **freemium**:

- **Ókeypis** — daglegur framleiðslukvóti sem endurstillist á hverjum degi. Frábært til að prófa og fyrir létta notkun.
- **Pro** — hærri eða ótakmarkaður kvóti fyrir kröftuga notendur sem keyra stórar magnvinnslur.

Skráðu þig inn í hliðarspjaldinu til að sjá núverandi kvóta þinn. Stýrðu áskriftinni þinni á [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Tenglar

- **Setja upp:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=is)
- **Vefsíða:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Fyrirvari: VEO Automation er sjálfstætt verkefni og er **ekki** tengt, stutt af eða í sambandi við Google eða Google Flow teymið. „VEO“, „Nano Banana“, „Google Flow“ og „Google“ eru vörumerki Google LLC. Notkun þessa tóls er háð þjónustuskilmálum Google._

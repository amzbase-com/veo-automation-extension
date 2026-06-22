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

[![Nainstalovat z Chrome Web Store](https://img.shields.io/badge/⬇_Nainstalovat-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=cs)
[![Webové stránky](https://img.shields.io/badge/🌐_Webové_stránky-Navštívit-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Dávková automatizace Google Flow pro videa VEO 3 a obrázky Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** je rozšíření prohlížeče Chrome, které promění [Google Flow](https://labs.google/fx/tools/flow) v dávkové generovací studio. Zařaďte stovky promptů do fronty, generujte videa **VEO 3** a obrázky **Nano Banana** hromadně a automaticky stahujte každý výsledek — žádné další hlídání jednoho promptu po druhém.

**Klíčová slova, která tato příručka pokrývá:** automatizace Google Flow · automatizace VEO · dávkové generování VEO 3 · dávkový generátor obrázků Nano Banana · hromadný generátor AI videí · automatické stahování videí VEO · rozšíření Google Flow pro Chrome.

---

## 📑 Obsah

- [Proč VEO Automation](#-proč-veo-automation)
- [Klíčové funkce](#-klíčové-funkce)
- [Instalace](#-instalace)
- [Rychlý start](#-rychlý-start)
- [Režimy generování](#-režimy-generování)
- [Přehled nastavení](#️-přehled-nastavení)
- [Tipy a osvědčené postupy](#-tipy-a-osvědčené-postupy)
- [Řešení problémů](#-řešení-problémů)
- [Časté dotazy](#-časté-dotazy)
- [Soukromí a oprávnění](#-soukromí-a-oprávnění)
- [Ceny](#-ceny)

---

## 🚀 Proč VEO Automation

Google Flow je výkonný, ale oficiální rozhraní vás nutí spouštět **jeden prompt po druhém** a stahovat **jeden soubor po druhém**. Pokud tvoříte obsah ve velkém — krátká videa, marketingové kreativy, storyboardy, produktové záběry — stává se tato manuální smyčka úzkým hrdlem.

VEO Automation jej odstraňuje:

- **Vložte seznam a odejděte.** Vhoďte dovnitř desítky nebo stovky promptů a rozšíření je zpracuje postupně, včetně opakování, zatímco se věnujete něčemu jinému.
- **Videa VEO 3 *i* obrázky Nano Banana v jednom nástroji.** Většina automatizací se týká pouze videa. Tato zpracovává v dávkách jak video modely Google Flow, tak obrazový model Nano Banana z jediného bočního panelu.
- **Soubory přistávají na disku automaticky.** Každé hotové video a obrázek je přejmenován a uložen do složky pro daný projekt — žádný maraton ukládání pravým tlačítkem.

Pokud jste hledali *dávkový nástroj pro Google Flow*, *hromadný generátor VEO 3* nebo způsob, jak *automaticky stahovat obrázky Nano Banana*, pak je tohle postaveno přesně na to.

---

## ✨ Klíčové funkce

| Funkce | Co dělá |
| --- | --- |
| 🚀 **Dávková fronta** | Přidejte do čekací listiny neomezený počet promptů; úlohy běží jedna po druhé, automaticky. |
| 📝 **Text na video (VEO 3)** | Vložte prompty nebo nahrajte soubor `.txt` se stovkami řádků a vyrábějte videa hromadně. |
| 🖼️ **Obrázek na video (VEO 3)** | Oživte statické obrázky pomocí ovládání počátečního / koncového snímku. |
| 🎨 **Text na obrázek (Nano Banana)** | Generujte obrázky z textových popisů v dávkách. |
| 🔄 **Obrázek na obrázek (Nano Banana)** | Transformujte nebo upravujte referenční obrázky ve velkém měřítku. |
| 💾 **Automatické stahování** | Ukládá hotová videa a obrázky okamžitě do vašeho počítače, uspořádané podle složky projektu. |
| 🔁 **Automatické opakování** | Výpadek sítě nebo „vytvoření selhalo“ na straně Google? Počká a automaticky to zopakuje. |
| 🔗 **Řetězení klipů (concat)** | Spojte 8sekundové segmenty do delších plynulých videí. |
| ⚙️ **Hluboké přizpůsobení** | Vyberte model, poměr stran (16:9 / 9:16 / 1:1), výstupy na prompt (1–4), souběžnost a prodlevu mezi prompty. |
| 🌍 **7 jazyků** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instalace

### Chrome Web Store (doporučeno)

1. Otevřete [**záznam VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=cs) v Chrome Web Store.
2. Klikněte na **Přidat do Chromu** → **Přidat rozšíření**.
3. Připněte rozšíření: klikněte na ikonu puzzle na panelu nástrojů Chromu a poté na špendlík vedle **VEO Automation**, aby bylo příště na jedno kliknutí.

> **Kompatibilita:** Chrome 137+ (a prohlížeče založené na Chromiu, jako jsou Edge a Brave). Rozšíření se otevírá jako **boční panel** vedle Google Flow.

---

## ⚡ Rychlý start

1. **Otevřete Google Flow.** Přejděte na [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) a otevřete (nebo vytvořte) projekt. Rozšíření se aktivuje pouze na stránkách projektů Flow.
2. **Otevřete boční panel.** Klikněte na ikonu VEO Automation. Přihlaste se a odemkněte svou denní kvótu.
3. **Vyberte režim.** Zvolte jeden z pěti režimů generování (níže).
4. **Přidejte své prompty.** Napište je nebo nahrajte soubor `.txt`.
5. **Klikněte na Spustit.** Sledujte, jak fronta zpracovává každou úlohu, při chybách opakuje a automaticky stahuje výsledky.

> ℹ️ **Upozornění na banner „ladění“.** Když rozšíření běží, Chrome nahoře zobrazuje lištu *„… je laděn“*. To je nutné: Google Flow přijímá pouze skutečné, důvěryhodné vstupy uživatele, takže rozšíření řídí stránku přes oficiální ladicí rozhraní Chromu. Není to malware — je to cena za spolehlivou automatizaci. Nezavírejte banner, dokud běží dávka.

---

## 🎛️ Režimy generování

### 1. Text na video — VEO 3

Vyrábějte videa přímo z textu hromadně.

1. Vyberte **Text na video**.
2. Zadejte prompty do pole (oddělte každý prompt **prázdným řádkem**) **nebo** klikněte na **Nahrát .txt** a importujte seznam promptů.
3. Nastavte délku (jeden 8s klip nebo **Concat** pro delší řetězená videa).
4. Klikněte na **Spustit**.

**Příklad seznamu promptů:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Obrázek na video — VEO 3

Oživte statické snímky.

1. Vyberte **Obrázek na video**.
2. Klikněte na **Vybrat obrázky** (vícenásobný výběr podporován) a přetažením je seřaďte podle názvu, data nebo vlastního pořadí.
3. Napište prompt ke každému obrázku (oddělené prázdným řádkem).
4. Zvolte délku a poté **Spustit**.

> **Tip:** Použijte počáteční snímek + koncový snímek pro řízení, jak pohyb začíná a končí. V nastavení nakonfigurujte 1–2 obrázky na prompt.

### 3. Text na obrázek — Nano Banana

Generujte obrázky z popisů, v dávkách.

1. Vyberte **Text na obrázek**.
2. Zadejte podrobné obrazové prompty (oddělené prázdným řádkem).
3. V nastavení nastavte poměr stran a kvalitu obrázku.
4. **Spustit** — každý obrázek se automaticky stáhne ve vámi zvoleném rozlišení (1K / 2K / 4K).

### 4. Obrázek na obrázek — Nano Banana

Upravujte nebo přebarvujte referenční obrázky ve velkém měřítku.

1. Vyberte **Obrázek na obrázek**.
2. Nahrajte zdrojové obrázky.
3. Napište transformační prompty (např. *„stejná postava, kyberpunkový outfit, střecha v noci“*).
4. **Spustit** pro generování variant založených na vašich referencích.

> **Automatické párování postav podle názvu souboru (volitelné):** pojmenujte své reference `dog.png`, `cat.png`, `duck.png`. Prompt, který zmiňuje *„dog playing with cat“*, automaticky natáhne `dog.png` a `cat.png`. Ideální pro udržení konzistence postav napříč sérií.

### 5. Správa fronty

- Vidíte každou čekající úlohu ve **frontě promptů**.
- **Odeberte** úlohy, které již nepotřebujete, nebo **zastavte** běžící dávku.
- Sledujte průběh každého promptu v reálném čase.

---

## ⚙️ Přehled nastavení

Otevřete kartu **Nastavení** a vylaďte chování.

**Obecné**
- **Výchozí režim** — automaticky vybrán při každém otevření panelu.
- **Výchozí poměr stran** — 16:9, 9:16 nebo 1:1.
- **Výstupy na prompt** — 1–4 videa/obrázky na prompt.
- **Souběžné prompty** — spouštějte 1–6 promptů současně.
- **Prodleva mezi prompty** — čekejte 0–300 s mezi prompty pro odlehčení zátěže serveru.

**Modely**
- **Video model** — vyberte svůj model VEO (např. VEO 3 / VEO 3 Fast).
- **Obrazový model** — Nano Banana pro text na obrázek a obrázek na obrázek.

**Stahování**
- **Kvalita videa** — 720p, 1080p nebo vypnuto.
- **Kvalita obrázku** — 1K, 2K, 4K nebo vypnuto.
- Soubory se ukládají do složky Stažené soubory v Chromu, jedna podsložka na projekt.

**Pokročilé**
- **Maximum opakování** — 1–20 pokusů při selhání.
- **Výchozí snímek videa** — 8 s nebo Concat.
- **Max. obrázků na prompt** — nastavte pro každý režim.
- **Jazyk** — přepínejte rozhraní mezi 7 jazyky.

---

## 💡 Tipy a osvědčené postupy

**Psaní promptů**
- Buďte konkrétní ohledně předmětu, stylu, pohybu kamery a osvětlení.
- Anglické prompty bývají na Google Flow nejspolehlivější.
- Oddělujte prompty jediným prázdným řádkem.

**Propustnost vs. stabilita**
- Mimo špičku: ~3 souběžné prompty fungují dobře.
- Ve špičce: snižte na 2 a zvyšte prodlevu na ~30 s — méně chyb „vytvoření selhalo“.
- Vyšší souběžnost = rychlejší, ale méně stabilní; vyladěte podle potřeby.

**Správa souborů**
- Pojmenujte referenční obrázky jasně, aby automatické párování fungovalo.
- Držte se PNG / JPG / GIF, ideálně každý pod 10 MB.

**Spolehlivost**
- Nechte **Automatické opakování** zapnuté pro nehlídané dávky přes noc.
- Vyšší prodleva = nižší zátěž serveru = méně selhání.

---

## 🔧 Řešení problémů

| Příznak | Příčina a řešení |
| --- | --- |
| **Rozšíření nic nedělá** | Musíte být na stránce **projektu** Google Flow. Ověřte, že je rozšíření povoleno, obnovte stránku a znovu otevřete panel. |
| **„Nelze vytvořit video“** | Google Flow je dočasně přetížen. Nebojte se — rozšíření čeká a opakuje každých ~30 s, dokud se neuvolní místo. |
| **Videa/obrázky se nestahují** | V Chromu: **Nastavení → Stahování → vypněte** *„Před stažením se zeptat, kam uložit každý soubor.“* Poté znovu zkontrolujte kvalitu stahování v nastavení. |
| **„Chyba zásad“** | Váš prompt nebo obrázek narazil na zásady obsahu Google. Nástroj tuto úlohu přeskočí a automaticky přejde na další. |
| **Generování stále selhává** | Zkontrolujte připojení, ověřte, že jsou prompty platné, zvyšte maximum opakování a prohlédněte konzoli prohlížeče pro nápovědu. |
| **Stránka se sama oddálila** | Záměrné — nástroj upravuje přiblížení, aby mohl přesně lokalizovat tlačítka. Neměňte přiblížení ručně, dokud běží dávka. |
| **Banner „je laděn“ nezmizí** | Očekávané během běhu (viz Rychlý start). Zmizí, když dávka skončí nebo ji zastavíte. |

---

## ❓ Časté dotazy

**Je VEO Automation spojena s Google?**
Ne. Je to nezávislý nástroj třetí strany, který automatizuje veřejnou webovou aplikaci Google Flow. Není spojen s Google, není jím schválen ani s ním nijak nesouvisí.

**Co je Nano Banana?**
Nano Banana je obrazový model dostupný přes Google Flow. VEO Automation vám umožňuje hromadně generovat a automaticky stahovat obrázky Nano Banana spolu s vašimi videi VEO 3 — z téže fronty.

**Mohu opravdu vygenerovat stovky videí najednou?**
Ano. Nahrajte soubor `.txt` s prompty (nebo vložte dlouhý seznam) a fronta je zpracuje jeden po druhém s automatickým opakováním. Praktická propustnost závisí na zátěži Google Flow a vašem nastavení souběžnosti/prodlevy.

**Funguje to pro krátká vertikální videa?**
Ano — nastavte poměr stran na **9:16** pro TikTok / Reels / Shorts, **16:9** pro YouTube nebo **1:1** pro čtvercová videa.

**Kam se moje soubory ukládají?**
Do vaší složky Stažené soubory v Chromu, uspořádané do jedné podsložky na projekt, automaticky přejmenované, aby se daly snadno třídit.

**Potřebuji klíč API?**
Ne. Řídí vaši vlastní přihlášenou relaci Google Flow v prohlížeči — není potřeba žádný samostatný klíč API ani vývojářský účet.

**Posílají se moje data někam?**
Vaše prompty, obrázky a videa se zpracovávají ve vašem prohlížeči na Google Flow. Rozšíření ukládá nastavení lokálně. Viz [Soukromí a oprávnění](#-soukromí-a-oprávnění).

**Které prohlížeče jsou podporovány?**
Chrome 137+ a prohlížeče založené na Chromiu (Edge, Brave). Boční panel je nutný.

---

## 🔒 Soukromí a oprávnění

- **Běží ve vašem prohlížeči.** Automatizace probíhá ve vaší vlastní relaci Google Flow.
- **Minimum dat.** Nastavení se ukládají do místního úložiště Chromu. Rozšíření neprodává ani neshromažďuje váš kreativní obsah.
- **Omezená oprávnění.** Přístup k hostiteli je omezen na `labs.google/*` (pro automatizaci Flow) a vlastní backend rozšíření (pro přihlášení a kvótu).
- **Oprávnění ladicího programu** se používá výhradně k odesílání důvěryhodných vstupních událostí do Google Flow, což stránka vyžaduje — viz [Rychlý start](#-rychlý-start).

Úplné podrobnosti: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Ceny

VEO Automation je **freemium**:

- **Zdarma** — denní kvóta generování, která se každý den obnovuje. Skvělé pro vyzkoušení a lehké používání.
- **Pro** — vyšší nebo neomezená kvóta pro náročné uživatele spouštějící velké dávky.

Přihlaste se v bočním panelu a uvidíte svou aktuální kvótu. Spravujte svůj tarif na [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Odkazy

- **Instalace:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=cs)
- **Webové stránky:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Prohlášení: VEO Automation je nezávislý projekt a **není** spojen s Google ani týmem Google Flow, není jimi schválen ani s nimi nijak nesouvisí. „VEO“, „Nano Banana“, „Google Flow“ a „Google“ jsou ochranné známky společnosti Google LLC. Používání tohoto nástroje podléhá podmínkám služby Google._

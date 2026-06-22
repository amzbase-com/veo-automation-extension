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

[![Instaliraj iz Chrome Web Storea](https://img.shields.io/badge/⬇_Instaliraj-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hr)
[![Web-stranica](https://img.shields.io/badge/🌐_Web--stranica-Posjeti-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Skupna automatizacija Google Flowa za VEO 3 videozapise i Nano Banana slike

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** je proširenje za Chrome koje pretvara [Google Flow](https://labs.google/fx/tools/flow) u studio za skupno generiranje. Stavite stotine upita u red čekanja, generirajte **VEO 3** videozapise i **Nano Banana** slike u velikim količinama te automatski preuzmite svaki rezultat — kraj dadiljanju jednog po jednog upita.

**Ključne riječi koje ovaj vodič pokriva:** automatizacija Google Flowa · VEO automatizacija · skupno generiranje VEO 3 · skupni generator slika Nano Banana · masovni generator AI videozapisa · automatsko preuzimanje VEO videozapisa · Chrome proširenje za Google Flow.

---

## 📑 Sadržaj

- [Zašto VEO Automation](#-zašto-veo-automation)
- [Ključne značajke](#-ključne-značajke)
- [Instalacija](#-instalacija)
- [Brzi početak](#-brzi-početak)
- [Načini generiranja](#-načini-generiranja)
- [Referenca postavki](#️-referenca-postavki)
- [Savjeti & najbolje prakse](#-savjeti--najbolje-prakse)
- [Rješavanje problema](#-rješavanje-problema)
- [Česta pitanja](#-česta-pitanja)
- [Privatnost & dopuštenja](#-privatnost--dopuštenja)
- [Cijene](#-cijene)

---

## 🚀 Zašto VEO Automation

Google Flow je moćan, ali službeno sučelje vas tjera da pokrećete **jedan upit u isto vrijeme** i preuzimate **jednu datoteku u isto vrijeme**. Ako stvarate sadržaj u velikim razmjerima — kratke videozapise, marketinške kreative, scenarije, snimke proizvoda — ta ručna petlja postaje usko grlo.

VEO Automation ga uklanja:

- **Zalijepite popis i otiđite.** Ubacite desetke ili stotine upita i proširenje ih obrađuje uzastopno, uz ponovne pokušaje, dok vi radite nešto drugo.
- **VEO 3 videozapisi *i* Nano Banana slike u jednom alatu.** Većina automatizacija dotiče samo video. Ova skupno obrađuje i Google Flow video modele i Nano Banana model slika iz jedne bočne ploče.
- **Datoteke automatski završavaju na disku.** Svaki gotovi videozapis i slika preimenuju se i spremaju u mapu po projektu — bez maratona desnog klika i spremanja.

Ako ste tražili *alat za skupnu obradu Google Flowa*, *masovni generator VEO 3* ili način za *automatsko preuzimanje Nano Banana slika*, ovo je izgrađeno upravo za to.

---

## ✨ Ključne značajke

| Značajka | Što radi |
| --- | --- |
| 🚀 **Skupni red čekanja** | Dodajte neograničen broj upita na popis čekanja; zadaci se izvršavaju jedan za drugim, automatski. |
| 📝 **Tekst u videozapis (VEO 3)** | Zalijepite upite ili učitajte `.txt` datoteku sa stotinama redaka za masovnu proizvodnju videozapisa. |
| 🖼️ **Slika u videozapis (VEO 3)** | Oživite mirne slike pomoću kontrole početnog/završnog kadra. |
| 🎨 **Tekst u sliku (Nano Banana)** | Generirajte slike iz tekstualnih opisa u velikim količinama. |
| 🔄 **Slika u sliku (Nano Banana)** | Transformirajte ili uređujte referentne slike u velikim razmjerima. |
| 💾 **Automatsko preuzimanje** | Trenutačno sprema gotove videozapise i slike na vaše računalo, organizirane po mapi projekta. |
| 🔁 **Automatsko ponavljanje** | Smetnja u mreži ili „creation failed“ na Googleovoj strani? Pričeka i automatski pokuša ponovno. |
| 🔗 **Povezivanje isječaka (concat)** | Spojite segmente od 8 sekundi u dulje neprekinute videozapise. |
| ⚙️ **Duboka prilagodba** | Odaberite model, omjer slike (16:9 / 9:16 / 1:1), izlaze po upitu (1–4), istovremenost i kašnjenje po upitu. |
| 🌍 **7 jezika** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instalacija

### Chrome Web Store (preporučeno)

1. Otvorite [**stranicu VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hr) u Chrome Web Storeu.
2. Kliknite **Dodaj u Chrome** → **Dodaj proširenje**.
3. Prikvačite proširenje: kliknite ikonu slagalice na alatnoj traci Chromea, a zatim pribadaču pokraj **VEO Automation**, kako bi sljedeći put bilo na jedan klik.

> **Kompatibilnost:** Chrome 137+ (i preglednici temeljeni na Chromiumu poput Edgea i Bravea). Proširenje se otvara kao **bočna ploča** pokraj Google Flowa.

---

## ⚡ Brzi početak

1. **Otvorite Google Flow.** Idite na [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) i otvorite (ili stvorite) projekt. Proširenje se aktivira samo na stranicama projekta Flow.
2. **Otvorite bočnu ploču.** Kliknite ikonu VEO Automation. Prijavite se da otključate svoju dnevnu kvotu.
3. **Odaberite način rada.** Odaberite jedan od pet načina generiranja (u nastavku).
4. **Dodajte svoje upite.** Upišite ih ili učitajte `.txt` datoteku.
5. **Kliknite Pokreni.** Gledajte kako red čekanja obrađuje svaki zadatak, ponovno pokušava pri pogreškama i automatski preuzima rezultate.

> ℹ️ **Napomena o traci „debugging“.** Dok proširenje radi, Chrome prikazuje pri vrhu traku s tekstom *„… is being debugged“*. To je nužno: Google Flow prihvaća samo istinski, pouzdani korisnički unos, pa proširenje upravlja stranicom putem Chromeova službenog sučelja za otklanjanje pogrešaka. To nije zlonamjerni softver — to je cijena pouzdane automatizacije. Ne zatvarajte traku dok serija radi.

---

## 🎛️ Načini generiranja

### 1. Tekst u videozapis — VEO 3

Masovno proizvodite videozapise izravno iz teksta.

1. Odaberite **Tekst u videozapis**.
2. Unesite upite u okvir (odvojite svaki upit **praznim retkom**) **ili** kliknite **Učitaj .txt** za uvoz popisa upita.
3. Postavite trajanje (jedan isječak od 8 s ili **Concat** za dulje povezane videozapise).
4. Kliknite **Pokreni**.

**Primjer popisa upita:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Slika u videozapis — VEO 3

Oživite mirne kadrove.

1. Odaberite **Slika u videozapis**.
2. Kliknite **Odaberi slike** (podržan višestruki odabir) i povucite za promjenu redoslijeda po nazivu, datumu ili prilagođenom redoslijedu.
3. Napišite jedan upit po slici (odvojeno praznim retkom).
4. Odaberite trajanje, a zatim **Pokreni**.

> **Savjet:** Upotrijebite početni kadar + završni kadar za upravljanje time kako kretanje počinje i završava. Konfigurirajte 1–2 slike po upitu u Postavkama.

### 3. Tekst u sliku — Nano Banana

Generirajte slike iz opisa, u velikim količinama.

1. Odaberite **Tekst u sliku**.
2. Unesite detaljne upite za slike (odvojeno praznim retkom).
3. Postavite omjer slike i kvalitetu slike u Postavkama.
4. **Pokreni** — svaka se slika automatski preuzima u razlučivosti koju ste odabrali (1K / 2K / 4K).

### 4. Slika u sliku — Nano Banana

Uredite ili promijenite stil referentnih slika u velikim razmjerima.

1. Odaberite **Slika u sliku**.
2. Učitajte izvorne slike.
3. Napišite upite za transformaciju (npr. *„same character, cyberpunk outfit, rooftop at night“*).
4. **Pokreni** za generiranje varijacija na temelju vaših referenci.

> **Automatsko podudaranje likova prema nazivu datoteke (neobavezno):** nazovite svoje reference `dog.png`, `cat.png`, `duck.png`. Upit koji spominje *„dog playing with cat“* automatski povlači `dog.png` i `cat.png`. Savršeno za održavanje dosljednosti likova kroz seriju.

### 5. Upravljanje redom čekanja

- Pogledajte svaki zadatak na čekanju u **Redu upita**.
- **Uklonite** zadatke koji vam više ne trebaju ili **zaustavite** seriju koja se izvršava.
- Pratite napredak u stvarnom vremenu po upitu.

---

## ⚙️ Referenca postavki

Otvorite karticu **Postavke** za podešavanje ponašanja.

**Općenito**
- **Zadani način rada** — automatski se odabire svaki put kad otvorite ploču.
- **Zadani omjer slike** — 16:9, 9:16 ili 1:1.
- **Izlazi po upitu** — 1–4 videozapisa/slike po upitu.
- **Istovremeni upiti** — pokrenite 1–6 upita istovremeno.
- **Kašnjenje upita** — pričekajte 0–300 s između upita kako biste smanjili opterećenje poslužitelja.

**Modeli**
- **Video model** — odaberite svoj VEO model (npr. VEO 3 / VEO 3 Fast).
- **Model slike** — Nano Banana za tekst u sliku i sliku u sliku.

**Preuzimanje**
- **Kvaliteta videozapisa** — 720p, 1080p ili isključeno.
- **Kvaliteta slike** — 1K, 2K, 4K ili isključeno.
- Datoteke se spremaju u Chromeovu mapu Preuzimanja, jedna podmapa po projektu.

**Napredno**
- **Maks. ponovnih pokušaja** — 1–20 pokušaja u slučaju neuspjeha.
- **Zadani video kadar** — 8 s ili Concat.
- **Maks. slika po upitu** — postavlja se po načinu rada.
- **Jezik** — prebacujte sučelje među 7 jezika.

---

## 💡 Savjeti & najbolje prakse

**Pisanje upita**
- Budite precizni u pogledu objekta, stila, kretanja kamere i osvjetljenja.
- Upiti na engleskom obično su najpouzdaniji na Google Flowu.
- Odvojite upite jednim praznim retkom.

**Propusnost naspram stabilnosti**
- Izvan vršnih sati: ~3 istovremena upita dobro funkcioniraju.
- U vršnim satima: smanjite na 2 i povećajte kašnjenje na ~30 s — manje pogrešaka „creation failed“.
- Više istovremenosti = brže, ali manje stabilno; podesite po želji.

**Upravljanje materijalima**
- Jasno imenujte referentne slike kako bi automatsko podudaranje radilo.
- Držite se PNG / JPG / GIF, idealno svaka ispod 10 MB.

**Pouzdanost**
- Ostavite **Automatsko ponavljanje** uključeno za serije bez nadzora preko noći.
- Veće kašnjenje = manje opterećenje poslužitelja = manje neuspjeha.

---

## 🔧 Rješavanje problema

| Simptom | Uzrok & rješenje |
| --- | --- |
| **Proširenje ništa ne radi** | Morate biti na **stranici projekta** Google Flowa. Potvrdite da je proširenje omogućeno, osvježite stranicu i ponovno otvorite ploču. |
| **„Cannot create video“** | Google Flow je privremeno preopterećen. Bez brige — proširenje čeka i ponovno pokušava otprilike svakih 30 s dok se mjesto ne oslobodi. |
| **Videozapisi/slike se ne preuzimaju** | U Chromeu: **Postavke → Preuzimanja → isključite** *„Pitaj gdje spremiti svaku datoteku prije preuzimanja.“* Zatim ponovno provjerite kvalitetu preuzimanja u Postavkama. |
| **„Policy error“** | Vaš je upit ili slika aktivirao Googleova pravila o sadržaju. Alat preskače taj zadatak i automatski prelazi na sljedeći. |
| **Generiranje stalno ne uspijeva** | Provjerite svoju vezu, potvrdite da su upiti valjani, povećajte Maks. ponovnih pokušaja i pregledajte konzolu preglednika za naznake. |
| **Stranica se sama smanjila** | Namjerno — alat prilagođava zumiranje kako bi mogao precizno pronaći gumbe. Ne mijenjajte zumiranje ručno dok serija radi. |
| **Traka „being debugged“ ne nestaje** | Očekivano tijekom rada (vidi Brzi početak). Nestaje kad serija završi ili je zaustavite. |

---

## ❓ Česta pitanja

**Je li VEO Automation povezan s Googleom?**
Ne. To je neovisan alat treće strane koji automatizira javnu web-aplikaciju Google Flow. Nije povezan s Googleom, nema njegovu podršku niti je s njim na bilo koji način povezan.

**Što je Nano Banana?**
Nano Banana je model slika dostupan putem Google Flowa. VEO Automation vam omogućuje skupno generiranje i automatsko preuzimanje Nano Banana slika uz vaše VEO 3 videozapise — iz istog reda čekanja.

**Mogu li doista generirati stotine videozapisa odjednom?**
Da. Učitajte `.txt` datoteku s upitima (ili zalijepite dugačak popis) i red čekanja ih obrađuje jedan po jedan uz automatske ponovne pokušaje. Praktična propusnost ovisi o opterećenju Google Flowa i vašim postavkama istovremenosti/kašnjenja.

**Radi li za kratke vertikalne videozapise?**
Da — postavite omjer slike na **9:16** za TikTok / Reels / Shorts, **16:9** za YouTube ili **1:1** za kvadratni.

**Gdje završavaju moje datoteke?**
U vašoj Chrome mapi Preuzimanja, organizirane u jednu podmapu po projektu, automatski preimenovane tako da ih je lako razvrstati.

**Trebam li API ključ?**
Ne. Upravlja vašom vlastitom prijavljenom sesijom Google Flowa u pregledniku — nije potreban zaseban API ključ ni razvojni račun.

**Šalju li se moji podaci negdje?**
Vaši upiti, slike i videozapisi obrađuju se u vašem pregledniku na Google Flowu. Proširenje sprema postavke lokalno. Pogledajte [Privatnost & dopuštenja](#-privatnost--dopuštenja).

**Koji su preglednici podržani?**
Chrome 137+ i preglednici temeljeni na Chromiumu (Edge, Brave). Potrebna je bočna ploča.

---

## 🔒 Privatnost & dopuštenja

- **Radi u vašem pregledniku.** Automatizacija se odvija u vašoj vlastitoj sesiji Google Flowa.
- **Minimalni podaci.** Postavke se pohranjuju u lokalnu pohranu Chromea. Proširenje ne prodaje niti prikuplja vaš kreativni sadržaj.
- **Ograničena dopuštenja.** Pristup poslužitelju ograničen je na `labs.google/*` (za automatizaciju Flowa) i vlastiti backend proširenja (za prijavu i kvotu).
- **Dopuštenje za otklanjanje pogrešaka (debugger)** koristi se isključivo za slanje pouzdanih ulaznih događaja Google Flowu, što stranica zahtijeva — vidi [Brzi početak](#-brzi-početak).

Potpuni detalji: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Cijene

VEO Automation je **freemium**:

- **Besplatno** — dnevna kvota za generiranje koja se svaki dan ponovno postavlja. Sjajno za isprobavanje i laganu upotrebu.
- **Pro** — viša ili neograničena kvota za napredne korisnike koji pokreću velike serije.

Prijavite se u bočnoj ploči da vidite svoju trenutačnu kvotu. Upravljajte svojim planom na [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Poveznice

- **Instalacija:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=hr)
- **Web-stranica:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Odricanje od odgovornosti: VEO Automation je neovisan projekt i **nije** povezan s Googleom ni timom Google Flow, nema njihovu podršku niti je s njima na bilo koji način povezan. „VEO“, „Nano Banana“, „Google Flow“ i „Google“ zaštitni su znakovi tvrtke Google LLC. Upotreba ovog alata podliježe Googleovim uvjetima pružanja usluge._

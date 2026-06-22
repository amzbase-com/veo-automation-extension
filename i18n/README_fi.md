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

[![Asenna Chrome Web Storesta](https://img.shields.io/badge/⬇_Asenna-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=fi)
[![Verkkosivusto](https://img.shields.io/badge/🌐_Verkkosivusto-Vieraile-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Google Flow'n eräautomaatio VEO 3 -videoille ja Nano Banana -kuville

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** on Chrome-laajennus, joka muuttaa [Google Flow'n](https://labs.google/fx/tools/flow) erägeneroinnin studioksi. Aseta satoja kehotteita jonoon, generoi **VEO 3** -videoita ja **Nano Banana** -kuvia massoittain ja lataa jokainen tulos automaattisesti — ei enää yhden kehotteen vahtimista kerrallaan.

**Hakusanat, joita tämä opas kattaa:** Google Flow -automaatio · VEO-automaatio · VEO 3 -erägenerointi · Nano Banana -eräkuvageneraattori · massa-AI-videogeneraattori · VEO-videoiden automaattinen lataus · Google Flow Chrome -laajennus.

---

## 📑 Sisällysluettelo

- [Miksi VEO Automation](#-miksi-veo-automation)
- [Tärkeimmät ominaisuudet](#-tärkeimmät-ominaisuudet)
- [Asennus](#-asennus)
- [Pika-aloitus](#-pika-aloitus)
- [Generointitilat](#-generointitilat)
- [Asetusten viite](#️-asetusten-viite)
- [Vinkit & parhaat käytännöt](#-vinkit--parhaat-käytännöt)
- [Vianmääritys](#-vianmääritys)
- [UKK](#-ukk)
- [Yksityisyys & käyttöoikeudet](#-yksityisyys--käyttöoikeudet)
- [Hinnoittelu](#-hinnoittelu)

---

## 🚀 Miksi VEO Automation

Google Flow on tehokas, mutta virallinen käyttöliittymä pakottaa ajamaan **yhden kehotteen kerrallaan** ja lataamaan **yhden tiedoston kerrallaan**. Jos tuotat sisältöä suuressa mittakaavassa — lyhytvideoita, markkinointimateriaalia, kuvakäsikirjoituksia, tuotekuvia — tämä manuaalinen silmukka muodostuu pullonkaulaksi.

VEO Automation poistaa sen:

- **Liitä lista ja kävele pois.** Heitä joukkoon kymmeniä tai satoja kehotteita, ja laajennus käsittelee ne peräkkäin uudelleenyrityksineen, samalla kun teet jotain muuta.
- **VEO 3 -videot *ja* Nano Banana -kuvat yhdessä työkalussa.** Useimmat automaatiot koskevat vain videoita. Tämä eräkäsittelee sekä Google Flow'n videomallit että Nano Banana -kuvamallin yhdestä sivupaneelista.
- **Tiedostot tallentuvat levylle automaattisesti.** Jokainen valmis video ja kuva nimetään uudelleen ja tallennetaan projektikohtaiseen kansioon — ei hiiren oikealla napilla tallennusmaratonia.

Jos etsit *Google Flow -erätyökalua*, *VEO 3 -massageneraattoria* tai tapaa *ladata Nano Banana -kuvia automaattisesti*, tämä on rakennettu juuri siihen.

---

## ✨ Tärkeimmät ominaisuudet

| Ominaisuus | Mitä se tekee |
| --- | --- |
| 🚀 **Eräjono** | Lisää rajattomasti kehotteita odotuslistalle; tehtävät ajetaan automaattisesti peräkkäin. |
| 📝 **Teksti-videoksi (VEO 3)** | Liitä kehotteita tai lataa `.txt`-tiedosto, jossa on satoja rivejä, tuottaaksesi videoita massoittain. |
| 🖼️ **Kuva-videoksi (VEO 3)** | Herätä still-kuvat eloon alku- ja loppukehyksen hallinnalla. |
| 🎨 **Teksti-kuvaksi (Nano Banana)** | Generoi kuvia tekstikuvauksista massoittain. |
| 🔄 **Kuva-kuvaksi (Nano Banana)** | Muunna tai muokkaa viitekuvia suuressa mittakaavassa. |
| 💾 **Automaattinen lataus** | Tallentaa valmiit videot ja kuvat koneellesi heti, järjestettyinä projektikansion mukaan. |
| 🔁 **Automaattinen uudelleenyritys** | Verkkohäiriö tai "creation failed" Googlen päässä? Se odottaa ja yrittää uudelleen automaattisesti. |
| 🔗 **Leikkeiden ketjutus (concat)** | Yhdistä 8 sekunnin segmentit pidemmiksi yhtenäisiksi videoiksi. |
| ⚙️ **Syvä mukauttaminen** | Valitse malli, kuvasuhde (16:9 / 9:16 / 1:1), tulosteet kehotetta kohti (1–4), rinnakkaisuus ja kehotekohtainen viive. |
| 🌍 **7 kieltä** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Asennus

### Chrome Web Store (suositeltu)

1. Avaa [**VEO Automation -sivu**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=fi) Chrome Web Storessa.
2. Napsauta **Lisää Chromeen** → **Lisää laajennus**.
3. Kiinnitä laajennus: napsauta palapelin pala -kuvaketta Chromen työkalurivillä ja sitten nuppineulaa **VEO Automationin** vieressä, jotta se on yhden napsautuksen päässä ensi kerralla.

> **Yhteensopivuus:** Chrome 137+ (ja Chromium-pohjaiset selaimet kuten Edge ja Brave). Laajennus avautuu **sivupaneelina** Google Flow'n viereen.

---

## ⚡ Pika-aloitus

1. **Avaa Google Flow.** Mene osoitteeseen [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) ja avaa (tai luo) projekti. Laajennus aktivoituu vain Flow-projektisivuilla.
2. **Avaa sivupaneeli.** Napsauta VEO Automation -kuvaketta. Kirjaudu sisään avataksesi päivittäisen kiintiösi.
3. **Valitse tila.** Valitse jokin viidestä generointitilasta (alla).
4. **Lisää kehotteesi.** Kirjoita ne tai lataa `.txt`-tiedosto.
5. **Napsauta Suorita.** Seuraa, kuinka jono käsittelee jokaisen tehtävän, yrittää virheiden kohdalla uudelleen ja lataa tulokset automaattisesti.

> ℹ️ **Huomautus "debugging"-palkista.** Laajennuksen ollessa käynnissä Chrome näyttää yläreunassa palkin *"… is being debugged"*. Tämä on välttämätöntä: Google Flow hyväksyy vain aidon, luotetun käyttäjäsyötteen, joten laajennus ohjaa sivua Chromen virallisen virheenkorjausrajapinnan kautta. Se ei ole haittaohjelma — se on luotettavan automaation hinta. Älä sulje palkkia, kun erä on käynnissä.

---

## 🎛️ Generointitilat

### 1. Teksti-videoksi — VEO 3

Tuota videoita massoittain suoraan tekstistä.

1. Valitse **Teksti-videoksi**.
2. Syötä kehotteet kenttään (erota jokainen kehote **tyhjällä rivillä**) **tai** napsauta **Lataa .txt** tuodaksesi kehotelistan.
3. Aseta kesto (yksittäinen 8 s leike tai **Concat** pidemmille ketjutetuille videoille).
4. Napsauta **Suorita**.

**Esimerkki kehotelistasta:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Kuva-videoksi — VEO 3

Herätä still-kuvat eloon.

1. Valitse **Kuva-videoksi**.
2. Napsauta **Valitse kuvat** (monivalinta tuettu) ja vedä järjestääksesi ne uudelleen nimen, päivämäärän tai oman järjestyksen mukaan.
3. Kirjoita yksi kehote kuvaa kohti (tyhjällä rivillä erotettuna).
4. Valitse kesto ja napsauta sitten **Suorita**.

> **Vinkki:** Käytä alkukehystä + loppukehystä hallitaksesi, miten liike alkaa ja päättyy. Määritä 1–2 kuvaa kehotetta kohti Asetuksissa.

### 3. Teksti-kuvaksi — Nano Banana

Generoi kuvia kuvauksista massoittain.

1. Valitse **Teksti-kuvaksi**.
2. Syötä yksityiskohtaiset kuvakehotteet (tyhjällä rivillä erotettuna).
3. Aseta kuvasuhde ja kuvanlaatu Asetuksissa.
4. **Suorita** — jokainen kuva latautuu automaattisesti valitsemassasi resoluutiossa (1K / 2K / 4K).

### 4. Kuva-kuvaksi — Nano Banana

Muokkaa tai tyylittele uudelleen viitekuvia suuressa mittakaavassa.

1. Valitse **Kuva-kuvaksi**.
2. Lataa lähdekuvat.
3. Kirjoita muunnoskehotteet (esim. *"same character, cyberpunk outfit, rooftop at night"*).
4. **Suorita** generoidaksesi variaatioita viitteidesi pohjalta.

> **Hahmojen automaattinen sovitus tiedostonimen mukaan (valinnainen):** nimeä viitteesi `dog.png`, `cat.png`, `duck.png`. Kehote, joka mainitsee *"dog playing with cat"*, hakee automaattisesti `dog.png`- ja `cat.png`-tiedostot. Täydellinen pitämään hahmot yhtenäisinä sarjan läpi.

### 5. Jonon hallinta

- Näe jokainen odottava tehtävä **Kehotejonossa**.
- **Poista** tehtävät, joita et enää tarvitse, tai **pysäytä** käynnissä oleva erä.
- Seuraa edistymistä reaaliajassa kehotetta kohti.

---

## ⚙️ Asetusten viite

Avaa **Asetukset**-välilehti säätääksesi toimintaa.

**Yleiset**
- **Oletustila** — valitaan automaattisesti aina, kun avaat paneelin.
- **Oletuskuvasuhde** — 16:9, 9:16 tai 1:1.
- **Tulosteet kehotetta kohti** — 1–4 videota/kuvaa kehotetta kohti.
- **Samanaikaiset kehotteet** — aja 1–6 kehotetta samaan aikaan.
- **Kehoteviive** — odota 0–300 s kehotteiden välillä keventääksesi palvelinkuormaa.

**Mallit**
- **Videomalli** — valitse VEO-mallisi (esim. VEO 3 / VEO 3 Fast).
- **Kuvamalli** — Nano Banana teksti-kuvaksi- ja kuva-kuvaksi-tiloihin.

**Lataus**
- **Videon laatu** — 720p, 1080p tai pois.
- **Kuvan laatu** — 1K, 2K, 4K tai pois.
- Tiedostot tallentuvat Chromen Lataukset-kansioon, yksi alikansio projektia kohti.

**Lisäasetukset**
- **Enimmäisuudelleenyritykset** — 1–20 yritystä virheen sattuessa.
- **Oletusvideokehys** — 8 s tai Concat.
- **Enint. kuvia kehotetta kohti** — asetetaan tilakohtaisesti.
- **Kieli** — vaihda käyttöliittymä 7 kielen välillä.

---

## 💡 Vinkit & parhaat käytännöt

**Kehotteiden kirjoittaminen**
- Ole tarkka kohteen, tyylin, kameraliikkeen ja valaistuksen suhteen.
- Englanninkieliset kehotteet ovat yleensä luotettavimpia Google Flow'ssa.
- Erota kehotteet yhdellä tyhjällä rivillä.

**Läpäisykyky vs. vakaus**
- Ruuhka-aikojen ulkopuolella: ~3 samanaikaista kehotetta toimii hyvin.
- Ruuhka-aikoina: pudota arvoon 2 ja nosta viive ~30 s — vähemmän "creation failed" -virheitä.
- Enemmän rinnakkaisuutta = nopeampaa mutta epävakaampaa; säädä maun mukaan.

**Resurssien hallinta**
- Nimeä viitekuvat selkeästi, jotta automaattinen sovitus toimii.
- Pysy PNG / JPG / GIF -muodoissa, mieluiten alle 10 Mt kukin.

**Luotettavuus**
- Jätä **Automaattinen uudelleenyritys** päälle valvomattomille yön yli -erille.
- Suurempi viive = kevyempi palvelinkuorma = vähemmän epäonnistumisia.

---

## 🔧 Vianmääritys

| Oire | Syy & ratkaisu |
| --- | --- |
| **Laajennus ei tee mitään** | Sinun on oltava Google Flow -**projektisivulla**. Varmista, että laajennus on käytössä, päivitä sivu ja avaa paneeli uudelleen. |
| **"Cannot create video"** | Google Flow on tilapäisesti ylikuormittunut. Älä huoli — laajennus odottaa ja yrittää uudelleen noin 30 s välein, kunnes paikka vapautuu. |
| **Videot/kuvat eivät lataudu** | Chromessa: **Asetukset → Lataukset → poista käytöstä** *"Kysy ennen jokaisen tiedoston lataamista, mihin se tallennetaan."* Tarkista sitten latauslaatu Asetuksista uudelleen. |
| **"Policy error"** | Kehotteesi tai kuvasi laukaisi Googlen sisältökäytännön. Työkalu ohittaa kyseisen tehtävän ja siirtyy automaattisesti seuraavaan. |
| **Generointi epäonnistuu jatkuvasti** | Tarkista yhteytesi, varmista kehotteiden kelvollisuus, nosta Enimmäisuudelleenyrityksiä ja tutki selaimen konsolia vihjeiden varalta. |
| **Sivu loitontui itsestään** | Tarkoituksellista — työkalu säätää zoomausta löytääkseen painikkeet tarkasti. Älä muuta zoomia manuaalisesti, kun erä on käynnissä. |
| **"Being debugged" -palkki ei katoa** | Odotettavissa ajon aikana (katso Pika-aloitus). Se katoaa, kun erä valmistuu tai pysäytät sen. |

---

## ❓ UKK

**Onko VEO Automation yhteydessä Googleen?**
Ei. Se on riippumaton kolmannen osapuolen työkalu, joka automatisoi julkista Google Flow -verkkosovellusta. Se ei ole yhteydessä Googleen, Googlen hyväksymä tai liitoksissa Googleen.

**Mikä on Nano Banana?**
Nano Banana on Google Flow'n kautta käytettävissä oleva kuvamalli. VEO Automationilla voit erägeneroida ja automaattisesti ladata Nano Banana -kuvia VEO 3 -videoidesi rinnalla — samasta jonosta.

**Voinko todella generoida satoja videoita kerralla?**
Kyllä. Lataa `.txt`-tiedosto kehotteista (tai liitä pitkä lista), ja jono käsittelee ne yksi kerrallaan automaattisin uudelleenyrityksin. Käytännön läpäisykyky riippuu Google Flow'n kuormasta ja rinnakkaisuus-/viiveasetuksistasi.

**Toimiiko se lyhytmuotoiselle pystyvideolle?**
Kyllä — aseta kuvasuhteeksi **9:16** TikTokille / Reelsille / Shortsille, **16:9** YouTubelle tai **1:1** neliölle.

**Minne tiedostoni menevät?**
Chromen Lataukset-kansioon, järjestettyinä yhteen alikansioon projektia kohti, automaattisesti uudelleennimettyinä niin, että ne on helppo lajitella.

**Tarvitsenko API-avaimen?**
En. Se ohjaa omaa sisäänkirjautunutta Google Flow -istuntoasi selaimessa — erillistä API-avainta tai kehittäjätiliä ei tarvita.

**Lähetetäänkö tietojani minnekään?**
Kehotteesi, kuvasi ja videosi käsitellään selaimessasi Google Flow'ssa. Laajennus tallentaa asetukset paikallisesti. Katso [Yksityisyys & käyttöoikeudet](#-yksityisyys--käyttöoikeudet).

**Mitä selaimia tuetaan?**
Chrome 137+ ja Chromium-pohjaiset selaimet (Edge, Brave). Sivupaneeli vaaditaan.

---

## 🔒 Yksityisyys & käyttöoikeudet

- **Toimii selaimessasi.** Automaatio tapahtuu omassa Google Flow -istunnossasi.
- **Vähäiset tiedot.** Asetukset tallennetaan Chromen paikalliseen tallennustilaan. Laajennus ei myy tai kerää luovaa sisältöäsi.
- **Rajatut käyttöoikeudet.** Isäntäpääsy on rajattu osoitteeseen `labs.google/*` (Flow'n automatisointiin) ja laajennuksen omaan taustajärjestelmään (kirjautumiseen ja kiintiöön).
- **Debugger-käyttöoikeutta** käytetään yksinomaan luotettujen syötetapahtumien lähettämiseen Google Flow'lle, mitä sivu edellyttää — katso [Pika-aloitus](#-pika-aloitus).

Täydet tiedot: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Hinnoittelu

VEO Automation on **freemium**:

- **Ilmainen** — päivittäinen generointikiintiö, joka nollautuu joka päivä. Loistava kokeiluun ja kevyeen käyttöön.
- **Pro** — suurempi tai rajaton kiintiö tehokäyttäjille, jotka ajavat suuria eriä.

Kirjaudu sisään sivupaneelissa nähdäksesi nykyisen kiintiösi. Hallitse tilaustasi osoitteessa [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Linkit

- **Asenna:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=fi)
- **Verkkosivusto:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Vastuuvapauslauseke: VEO Automation on riippumaton projekti, eikä se ole yhteydessä Googleen tai Google Flow -tiimiin, näiden hyväksymä tai liitoksissa näihin. "VEO", "Nano Banana", "Google Flow" ja "Google" ovat Google LLC:n tavaramerkkejä. Tämän työkalun käyttö on Googlen käyttöehtojen alaista._

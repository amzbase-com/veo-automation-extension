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

[![Instal·la des de la Chrome Web Store](https://img.shields.io/badge/⬇_Instal·la-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ca)
[![Lloc web](https://img.shields.io/badge/🌐_Lloc_web-Visita-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Automatització per lots de Google Flow per a vídeos VEO 3 i imatges Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** és l'extensió de Chrome que converteix [Google Flow](https://labs.google/fx/tools/flow) en un estudi de generació per lots. Posa centenars de prompts a la cua, genera vídeos **VEO 3** i imatges **Nano Banana** de manera massiva i descarrega automàticament cada resultat — s'ha acabat haver de vigilar un prompt cada vegada.

**Paraules clau que cobreix aquesta guia:** automatització de Google Flow · automatització de VEO · generació per lots de VEO 3 · generador d'imatges per lots Nano Banana · generador massiu de vídeos amb IA · descàrrega automàtica de vídeos VEO · extensió de Chrome per a Google Flow.

---

## 📑 Taula de continguts

- [Per què VEO Automation](#-per-què-veo-automation)
- [Funcions principals](#-funcions-principals)
- [Instal·lació](#-installació)
- [Inici ràpid](#-inici-ràpid)
- [Modes de generació](#-modes-de-generació)
- [Referència de configuració](#️-referència-de-configuració)
- [Consells i bones pràctiques](#-consells-i-bones-pràctiques)
- [Resolució de problemes](#-resolució-de-problemes)
- [Preguntes freqüents](#-preguntes-freqüents)
- [Privadesa i permisos](#-privadesa-i-permisos)
- [Preus](#-preus)

---

## 🚀 Per què VEO Automation

Google Flow és potent, però la interfície oficial t'obliga a executar **un prompt cada vegada** i a descarregar **un fitxer cada vegada**. Si produeixes contingut a gran escala — vídeos curts, creativitats de màrqueting, storyboards, fotos de producte — aquest bucle manual és el coll d'ampolla.

VEO Automation l'elimina:

- **Enganxa una llista i marxa.** Posa-hi desenes o centenars de prompts i l'extensió els processa de manera seqüencial, amb reintents, mentre fas una altra cosa.
- **Vídeo VEO 3 *i* imatges Nano Banana en una sola eina.** La majoria d'automatitzacions només toquen el vídeo. Aquesta processa per lots tant els models de vídeo de Google Flow com el model d'imatge Nano Banana des d'un únic tauler lateral.
- **Els fitxers arriben al disc automàticament.** Cada vídeo i imatge acabats es reanomenen i es desen en una carpeta per projecte — sense la marató de fer clic dret i desar.

Si has buscat una *eina per lots de Google Flow*, un *generador massiu de VEO 3* o una manera de *descarregar automàticament imatges de Nano Banana*, està fet exactament per a això.

---

## ✨ Funcions principals

| Funció | Què fa |
| --- | --- |
| 🚀 **Cua per lots** | Afegeix prompts il·limitats a una llista d'espera; les tasques s'executen una darrere l'altra, automàticament. |
| 📝 **Text a vídeo (VEO 3)** | Enganxa prompts o puja un fitxer `.txt` amb centenars de línies per produir vídeos en massa. |
| 🖼️ **Imatge a vídeo (VEO 3)** | Anima imatges fixes amb control de fotograma inicial / fotograma final. |
| 🎨 **Text a imatge (Nano Banana)** | Genera imatges a partir de descripcions de text de manera massiva. |
| 🔄 **Imatge a imatge (Nano Banana)** | Transforma o edita imatges de referència a gran escala. |
| 💾 **Descàrrega automàtica** | Desa els vídeos i imatges acabats a la teva màquina a l'instant, organitzats per carpeta de projecte. |
| 🔁 **Reintent automàtic** | Un tall de xarxa o un "creation failed" al costat de Google? Espera i ho reintenta automàticament. |
| 🔗 **Encadenament de clips (concat)** | Uneix segments de 8 segons en vídeos continus més llargs. |
| ⚙️ **Personalització avançada** | Tria model, relació d'aspecte (16:9 / 9:16 / 1:1), sortides per prompt (1–4), concurrència i retard per prompt. |
| 🌍 **7 idiomes** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instal·lació

### Chrome Web Store (recomanat)

1. Obre la [**fitxa de VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ca) a la Chrome Web Store.
2. Fes clic a **Afegeix a Chrome** → **Afegeix l'extensió**.
3. Fixa l'extensió: fes clic a la icona de peça de trencaclosques a la barra d'eines de Chrome i després al pin al costat de **VEO Automation**, perquè la propera vegada la tinguis a un clic.

> **Compatibilitat:** Chrome 137+ (i navegadors basats en Chromium com Edge i Brave). L'extensió s'obre com un **tauler lateral** al costat de Google Flow.

---

## ⚡ Inici ràpid

1. **Obre Google Flow.** Ves a [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) i obre (o crea) un projecte. L'extensió només s'activa a les pàgines de projecte de Flow.
2. **Obre el tauler lateral.** Fes clic a la icona de VEO Automation. Inicia sessió per desbloquejar la teva quota diària.
3. **Tria un mode.** Escull un dels cinc modes de generació (a sota).
4. **Afegeix els teus prompts.** Escriu-los o puja un fitxer `.txt`.
5. **Fes clic a Executa.** Mira com la cua processa cada tasca, reintenta en cas d'error i descarrega els resultats automàticament.

> ℹ️ **Avís sobre el bàner de "depuració".** Mentre l'extensió s'executa, Chrome mostra una barra *"… s'està depurant"* a la part superior. Això és obligatori: Google Flow només accepta entrada d'usuari genuïna i de confiança, així que l'extensió controla la pàgina a través de la interfície oficial de depuració de Chrome. No és programari maliciós — és el preu d'una automatització fiable. No tanquis el bàner mentre un lot s'està executant.

---

## 🎛️ Modes de generació

### 1. Text a vídeo — VEO 3

Produeix vídeos en massa directament a partir de text.

1. Selecciona **Text a vídeo**.
2. Introdueix els prompts a la casella (separa cada prompt amb una **línia en blanc**) **o** fes clic a **Puja .txt** per importar una llista de prompts.
3. Estableix la durada (un sol clip de 8 s, o **Concat** per a vídeos encadenats més llargs).
4. Fes clic a **Executa**.

**Exemple de llista de prompts:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Imatge a vídeo — VEO 3

Dona vida a fotogrames fixos.

1. Selecciona **Imatge a vídeo**.
2. Fes clic a **Selecciona imatges** (admet selecció múltiple) i arrossega per reordenar per nom, data o ordre personalitzat.
3. Escriu un prompt per imatge (separat per línia en blanc).
4. Tria la durada i després **Executa**.

> **Consell:** Fes servir un fotograma inicial + un fotograma final per controlar com comença i acaba el moviment. Configura 1–2 imatges per prompt a Configuració.

### 3. Text a imatge — Nano Banana

Genera imatges a partir de descripcions, de manera massiva.

1. Selecciona **Text a imatge**.
2. Introdueix prompts d'imatge detallats (separats per línia en blanc).
3. Estableix la relació d'aspecte i la qualitat d'imatge a Configuració.
4. **Executa** — cada imatge es descarrega automàticament a la resolució que hagis triat (1K / 2K / 4K).

### 4. Imatge a imatge — Nano Banana

Edita o canvia l'estil d'imatges de referència a gran escala.

1. Selecciona **Imatge a imatge**.
2. Puja les imatges d'origen.
3. Escriu prompts de transformació (p. ex. *"same character, cyberpunk outfit, rooftop at night"*).
4. **Executa** per generar variacions basades en les teves referències.

> **Vincula personatges automàticament pel nom del fitxer (opcional):** anomena les teves referències `dog.png`, `cat.png`, `duck.png`. Un prompt que esmenti *"dog playing with cat"* incorpora automàticament `dog.png` i `cat.png`. Perfecte per mantenir els personatges consistents al llarg d'una sèrie.

### 5. Gestió de la cua

- Consulta totes les tasques pendents a la **Cua de prompts**.
- **Elimina** les tasques que ja no necessitis, o **Atura** un lot en execució.
- Fes un seguiment del progrés en temps real per cada prompt.

---

## ⚙️ Referència de configuració

Obre la pestanya **Configuració** per ajustar el comportament.

**General**
- **Mode per defecte** — seleccionat automàticament cada vegada que obres el tauler.
- **Relació d'aspecte per defecte** — 16:9, 9:16 o 1:1.
- **Sortides per prompt** — 1–4 vídeos/imatges per prompt.
- **Prompts concurrents** — executa 1–6 prompts alhora.
- **Retard entre prompts** — espera 0–300 s entre prompts per alleujar la càrrega del servidor.

**Models**
- **Model de vídeo** — tria el teu model VEO (p. ex. VEO 3 / VEO 3 Fast).
- **Model d'imatge** — Nano Banana per a text a imatge i imatge a imatge.

**Descàrrega**
- **Qualitat de vídeo** — 720p, 1080p o desactivada.
- **Qualitat d'imatge** — 1K, 2K, 4K o desactivada.
- Els fitxers es desen a la carpeta de Baixades de Chrome, una subcarpeta per projecte.

**Avançat**
- **Reintents màxims** — 1–20 intents en cas d'error.
- **Fotograma de vídeo per defecte** — 8 s o Concat.
- **Imatges màximes per prompt** — establert per mode.
- **Idioma** — canvia la interfície entre 7 idiomes.

---

## 💡 Consells i bones pràctiques

**Escriure prompts**
- Sigues específic sobre el subjecte, l'estil, el moviment de càmera i la il·luminació.
- Els prompts en anglès solen ser els més fiables a Google Flow.
- Separa els prompts amb una sola línia en blanc.

**Rendiment vs. estabilitat**
- Fora d'hores punta: ~3 prompts concurrents funcionen bé.
- Hores punta: baixa a 2 i puja el retard a ~30 s — menys errors de "creation failed".
- Més concurrència = més ràpid però menys estable; ajusta-ho al teu gust.

**Gestionar recursos**
- Anomena clarament les imatges de referència perquè la vinculació automàtica funcioni.
- Limita't a PNG / JPG / GIF, idealment de menys de 10 MB cadascuna.

**Fiabilitat**
- Deixa el **Reintent automàtic** activat per a lots nocturns sense supervisió.
- Més retard = menys càrrega del servidor = menys errors.

---

## 🔧 Resolució de problemes

| Símptoma | Causa i solució |
| --- | --- |
| **L'extensió no fa res** | Has d'estar en una pàgina de **projecte** de Google Flow. Confirma que l'extensió està activada, refresca i torna a obrir el tauler. |
| **"Cannot create video"** | Google Flow està temporalment sobrecarregat. No et preocupis — l'extensió espera i ho reintenta cada ~30 s fins que s'allibera una plaça. |
| **Els vídeos/imatges no es descarreguen** | A Chrome: **Configuració → Baixades → desactiva** *"Pregunta on desar cada fitxer abans de baixar-lo."* Després torna a comprovar la qualitat de descàrrega a Configuració. |
| **"Policy error"** | El teu prompt o imatge ha activat la política de contingut de Google. L'eina omet aquesta tasca i passa a la següent automàticament. |
| **La generació falla constantment** | Comprova la connexió, verifica que els prompts siguin vàlids, augmenta els Reintents màxims i revisa la consola del navegador per trobar pistes. |
| **La pàgina s'ha allunyat sola** | És intencionat — l'eina ajusta el zoom per poder localitzar els botons amb precisió. No canviïs el zoom manualment mentre un lot s'està executant. |
| **El bàner de "s'està depurant" no desapareix** | És previst mentre s'executa (vegeu Inici ràpid). Desapareix quan el lot acaba o l'atures. |

---

## ❓ Preguntes freqüents

**VEO Automation està afiliat a Google?**
No. És una eina independent de tercers que automatitza l'aplicació web pública de Google Flow. No està afiliat, avalat ni connectat amb Google.

**Què és Nano Banana?**
Nano Banana és el model d'imatge disponible a través de Google Flow. VEO Automation et permet generar per lots i descarregar automàticament imatges de Nano Banana juntament amb els teus vídeos VEO 3 — des de la mateixa cua.

**Realment puc generar centenars de vídeos alhora?**
Sí. Puja un fitxer `.txt` de prompts (o enganxa una llista llarga) i la cua els processa un per un amb reintents automàtics. El rendiment pràctic depèn de la càrrega de Google Flow i de la teva configuració de concurrència/retard.

**Funciona per a vídeo vertical de format curt?**
Sí — estableix la relació d'aspecte a **9:16** per a TikTok / Reels / Shorts, **16:9** per a YouTube, o **1:1** per a quadrat.

**On van els meus fitxers?**
A la carpeta de Baixades de Chrome, organitzats en una subcarpeta per projecte, reanomenats automàticament perquè siguin fàcils d'ordenar.

**Necessito una clau API?**
No. Controla la teva pròpia sessió de Google Flow amb sessió iniciada al navegador — no cal cap clau API separada ni compte de desenvolupador.

**S'envien les meves dades a algun lloc?**
Els teus prompts, imatges i vídeos es processen al navegador a Google Flow. L'extensió desa la configuració localment. Vegeu [Privadesa i permisos](#-privadesa-i-permisos).

**Quins navegadors són compatibles?**
Chrome 137+ i navegadors basats en Chromium (Edge, Brave). Cal un tauler lateral.

---

## 🔒 Privadesa i permisos

- **S'executa al teu navegador.** L'automatització passa a la teva pròpia sessió de Google Flow.
- **Dades mínimes.** La configuració es desa a l'emmagatzematge local de Chrome. L'extensió no ven ni recull el teu contingut creatiu.
- **Permisos limitats.** L'accés a hosts es limita a `labs.google/*` (per automatitzar Flow) i al backend propi de l'extensió (per a l'inici de sessió i la quota).
- **El permís de depurador** s'utilitza únicament per enviar esdeveniments d'entrada de confiança a Google Flow, cosa que la pàgina requereix — vegeu [Inici ràpid](#-inici-ràpid).

Detalls complets: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Preus

VEO Automation és **freemium**:

- **Gratuït** — una quota de generació diària que es reinicia cada dia. Ideal per provar-lo i per a un ús lleuger.
- **Pro** — quota superior o il·limitada per a usuaris avançats que executen lots grans.

Inicia sessió dins del tauler lateral per veure la teva quota actual. Gestiona el teu pla a [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Enllaços

- **Instal·la:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ca)
- **Lloc web:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Avís legal: VEO Automation és un projecte independent i **no** està afiliat, avalat ni connectat amb Google ni amb l'equip de Google Flow. "VEO", "Nano Banana", "Google Flow" i "Google" són marques comercials de Google LLC. L'ús d'aquesta eina està subjecte als termes del servei de Google._

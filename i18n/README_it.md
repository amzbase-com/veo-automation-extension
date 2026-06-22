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

[![Installa dal Chrome Web Store](https://img.shields.io/badge/⬇_Installa-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=it)
[![Sito web](https://img.shields.io/badge/🌐_Sito_web-Visita-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Automazione batch di Google Flow per video VEO 3 e immagini Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** è l'estensione per Chrome che trasforma [Google Flow](https://labs.google/fx/tools/flow) in uno studio per la generazione batch. Metti in coda centinaia di prompt, genera video **VEO 3** e immagini **Nano Banana** in blocco e scarica automaticamente ogni risultato — basta fare da babysitter a un prompt alla volta.

**Parole chiave trattate in questa guida:** automazione di Google Flow · automazione VEO · generazione batch VEO 3 · generatore batch di immagini Nano Banana · generatore di video AI in blocco · download automatico dei video VEO · estensione Chrome per Google Flow.

---

## 📑 Indice

- [Perché VEO Automation](#-perché-veo-automation)
- [Funzionalità principali](#-funzionalità-principali)
- [Installazione](#-installazione)
- [Avvio rapido](#-avvio-rapido)
- [Modalità di generazione](#-modalità-di-generazione)
- [Riferimento impostazioni](#-riferimento-impostazioni)
- [Consigli e best practice](#-consigli-e-best-practice)
- [Risoluzione dei problemi](#-risoluzione-dei-problemi)
- [FAQ](#-faq)
- [Privacy e autorizzazioni](#-privacy-e-autorizzazioni)
- [Prezzi](#-prezzi)

---

## 🚀 Perché VEO Automation

Google Flow è potente, ma l'interfaccia ufficiale ti costringe a eseguire **un prompt alla volta** e a scaricare **un file alla volta**. Se produci contenuti su larga scala — video in formato breve, creatività di marketing, storyboard, scatti di prodotto — quel ciclo manuale è il collo di bottiglia.

VEO Automation lo elimina:

- **Incolla un elenco e vai via.** Inserisci decine o centinaia di prompt e l'estensione li elabora in sequenza, con i tentativi ripetuti, mentre fai altro.
- **Video VEO 3 *e* immagini Nano Banana in un unico strumento.** La maggior parte delle automazioni si occupa solo di video. Questa elabora in batch sia i modelli video di Google Flow sia il modello di immagini Nano Banana da un unico pannello laterale.
- **I file finiscono sul disco automaticamente.** Ogni video e ogni immagine completati vengono rinominati e salvati in una cartella dedicata per ciascun progetto — niente più maratone di click destro e salva.

Se hai cercato uno *strumento batch per Google Flow*, un *generatore in blocco VEO 3* o un modo per *scaricare automaticamente le immagini Nano Banana*, è costruito esattamente per questo.

---

## ✨ Funzionalità principali

| Funzionalità | Cosa fa |
| --- | --- |
| 🚀 **Coda batch** | Aggiungi un numero illimitato di prompt a una lista d'attesa; le attività vengono eseguite una dopo l'altra, automaticamente. |
| 📝 **Testo-a-Video (VEO 3)** | Incolla i prompt o carica un file `.txt` con centinaia di righe per produrre video in massa. |
| 🖼️ **Immagine-a-Video (VEO 3)** | Anima immagini fisse usando il controllo fotogramma iniziale / fotogramma finale. |
| 🎨 **Testo-a-Immagine (Nano Banana)** | Genera immagini da descrizioni testuali in batch. |
| 🔄 **Immagine-a-Immagine (Nano Banana)** | Trasforma o modifica immagini di riferimento su larga scala. |
| 💾 **Download automatico** | Salva istantaneamente i video e le immagini completati sul tuo computer, organizzati per cartella di progetto. |
| 🔁 **Ripetizione automatica** | Un'interruzione di rete o un "creazione non riuscita" dal lato di Google? Attende e riprova automaticamente. |
| 🔗 **Concatenazione di clip (concat)** | Unisci segmenti di 8 secondi in video più lunghi e continui. |
| ⚙️ **Personalizzazione approfondita** | Scegli il modello, le proporzioni (16:9 / 9:16 / 1:1), gli output per prompt (1–4), la concorrenza e il ritardo per prompt. |
| 🌍 **7 lingue** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Installazione

### Chrome Web Store (consigliato)

1. Apri la [**scheda di VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=it) sul Chrome Web Store.
2. Fai clic su **Aggiungi a Chrome** → **Aggiungi estensione**.
3. Fissa l'estensione: fai clic sull'icona del puzzle nella barra degli strumenti di Chrome, poi sulla puntina accanto a **VEO Automation**, così la prossima volta sarà a portata di un solo clic.

> **Compatibilità:** Chrome 137+ (e browser basati su Chromium come Edge e Brave). L'estensione si apre come **pannello laterale** accanto a Google Flow.

---

## ⚡ Avvio rapido

1. **Apri Google Flow.** Vai su [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) e apri (o crea) un progetto. L'estensione si attiva solo nelle pagine dei progetti Flow.
2. **Apri il pannello laterale.** Fai clic sull'icona di VEO Automation. Accedi per sbloccare la tua quota giornaliera.
3. **Scegli una modalità.** Scegli una delle cinque modalità di generazione (di seguito).
4. **Aggiungi i tuoi prompt.** Digitali o carica un file `.txt`.
5. **Fai clic su Esegui.** Osserva la coda elaborare ogni attività, riprovare in caso di errori e scaricare automaticamente i risultati.

> ℹ️ **Avviso sul banner "debugging".** Mentre l'estensione è in esecuzione, Chrome mostra in alto una barra con *"… è in fase di debug"*. È necessario: Google Flow accetta solo input utente autentici e attendibili, quindi l'estensione controlla la pagina attraverso l'interfaccia di debug ufficiale di Chrome. Non è malware — è il prezzo di un'automazione affidabile. Non chiudere il banner mentre un batch è in esecuzione.

---

## 🎛️ Modalità di generazione

### 1. Testo-a-Video — VEO 3

Produci video in massa direttamente dal testo.

1. Seleziona **Testo-a-Video**.
2. Inserisci i prompt nella casella (separa ogni prompt con una **riga vuota**) **oppure** fai clic su **Carica .txt** per importare un elenco di prompt.
3. Imposta la durata (singola clip di 8 s, oppure **Concat** per video concatenati più lunghi).
4. Fai clic su **Esegui**.

**Esempio di elenco di prompt:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Immagine-a-Video — VEO 3

Dai vita ai fotogrammi fissi.

1. Seleziona **Immagine-a-Video**.
2. Fai clic su **Seleziona immagini** (selezione multipla supportata) e trascina per riordinare per nome, data o ordine personalizzato.
3. Scrivi un prompt per ogni immagine (separati da riga vuota).
4. Scegli la durata, poi **Esegui**.

> **Consiglio:** Usa un fotogramma iniziale + un fotogramma finale per controllare come inizia e finisce il movimento. Configura 1–2 immagini per prompt nelle Impostazioni.

### 3. Testo-a-Immagine — Nano Banana

Genera immagini dalle descrizioni, in batch.

1. Seleziona **Testo-a-Immagine**.
2. Inserisci prompt dettagliati per le immagini (separati da riga vuota).
3. Imposta le proporzioni e la qualità dell'immagine nelle Impostazioni.
4. **Esegui** — ogni immagine viene scaricata automaticamente alla risoluzione scelta (1K / 2K / 4K).

### 4. Immagine-a-Immagine — Nano Banana

Modifica o cambia lo stile delle immagini di riferimento su larga scala.

1. Seleziona **Immagine-a-Immagine**.
2. Carica le immagini di origine.
3. Scrivi prompt di trasformazione (es. *"stesso personaggio, outfit cyberpunk, tetto di notte"*).
4. **Esegui** per generare varianti basate sui tuoi riferimenti.

> **Abbina automaticamente i personaggi per nome file (facoltativo):** assegna ai tuoi riferimenti i nomi `dog.png`, `cat.png`, `duck.png`. Un prompt che menziona *"dog playing with cat"* richiama automaticamente `dog.png` e `cat.png`. Perfetto per mantenere i personaggi coerenti in una serie.

### 5. Gestione della coda

- Vedi ogni attività in sospeso nella **Coda dei prompt**.
- **Rimuovi** le attività che non ti servono più, oppure **arresta** un batch in esecuzione.
- Monitora l'avanzamento in tempo reale per ogni prompt.

---

## ⚙️ Riferimento impostazioni

Apri la scheda **Impostazioni** per regolare il comportamento.

**Generali**
- **Modalità predefinita** — selezionata automaticamente ogni volta che apri il pannello.
- **Proporzioni predefinite** — 16:9, 9:16 o 1:1.
- **Output per prompt** — 1–4 video/immagini per prompt.
- **Prompt simultanei** — esegui 1–6 prompt contemporaneamente.
- **Ritardo tra i prompt** — attendi 0–300 s tra un prompt e l'altro per alleggerire il carico del server.

**Modelli**
- **Modello video** — scegli il tuo modello VEO (es. VEO 3 / VEO 3 Fast).
- **Modello immagini** — Nano Banana per testo-a-immagine e immagine-a-immagine.

**Download**
- **Qualità video** — 720p, 1080p o disattivata.
- **Qualità immagine** — 1K, 2K, 4K o disattivata.
- I file vengono salvati nella cartella Download di Chrome, una sottocartella per ogni progetto.

**Avanzate**
- **Tentativi massimi** — 1–20 tentativi in caso di errore.
- **Fotogramma video predefinito** — 8 s o Concat.
- **Numero massimo di immagini per prompt** — impostabile per modalità.
- **Lingua** — cambia la lingua dell'interfaccia tra 7 lingue.

---

## 💡 Consigli e best practice

**Scrivere i prompt**
- Sii specifico riguardo a soggetto, stile, movimento di camera e illuminazione.
- I prompt in inglese tendono a essere i più affidabili su Google Flow.
- Separa i prompt con una singola riga vuota.

**Velocità vs. stabilità**
- Fuori dalle ore di punta: ~3 prompt simultanei funzionano bene.
- Nelle ore di punta: scendi a 2 e aumenta il ritardo a ~30 s — meno errori "creazione non riuscita".
- Maggiore concorrenza = più veloce ma meno stabile; regola a tuo piacimento.

**Gestire le risorse**
- Assegna nomi chiari alle immagini di riferimento perché l'abbinamento automatico funzioni.
- Resta su PNG / JPG / GIF, idealmente sotto i 10 MB ciascuna.

**Affidabilità**
- Lascia attiva la **Ripetizione automatica** per i batch notturni non presidiati.
- Ritardo maggiore = minore carico del server = meno errori.

---

## 🔧 Risoluzione dei problemi

| Sintomo | Causa e soluzione |
| --- | --- |
| **L'estensione non fa nulla** | Devi trovarti su una pagina di **progetto** di Google Flow. Verifica che l'estensione sia abilitata, aggiorna la pagina e riapri il pannello. |
| **"Impossibile creare il video"** | Google Flow è temporaneamente sovraccarico. Niente paura — l'estensione attende e riprova ogni ~30 s finché non si libera uno slot. |
| **I video/le immagini non si scaricano** | In Chrome: **Impostazioni → Download → disattiva** *"Chiedi dove salvare ciascun file prima di scaricarlo"*. Poi ricontrolla la qualità di download nelle Impostazioni. |
| **"Errore di policy"** | Il tuo prompt o la tua immagine ha violato le norme sui contenuti di Google. Lo strumento salta quell'attività e passa automaticamente alla successiva. |
| **La generazione continua a fallire** | Controlla la connessione, verifica che i prompt siano validi, aumenta i tentativi massimi e consulta la console del browser per individuare indizi. |
| **La pagina ha ridotto lo zoom da sola** | Intenzionale — lo strumento regola lo zoom per individuare i pulsanti con precisione. Non modificare lo zoom manualmente mentre un batch è in esecuzione. |
| **Il banner "in fase di debug" non scompare** | È previsto durante l'esecuzione (vedi Avvio rapido). Scompare quando il batch termina o lo arresti. |

---

## ❓ FAQ

**VEO Automation è affiliato a Google?**
No. È uno strumento di terze parti indipendente che automatizza la web app pubblica Google Flow. Non è affiliato, approvato o connesso a Google.

**Cos'è Nano Banana?**
Nano Banana è il modello di immagini disponibile tramite Google Flow. VEO Automation ti permette di generare in batch e scaricare automaticamente le immagini Nano Banana insieme ai tuoi video VEO 3 — dalla stessa coda.

**Posso davvero generare centinaia di video in una volta sola?**
Sì. Carica un file `.txt` di prompt (o incolla un lungo elenco) e la coda li elabora uno per uno con tentativi automatici. La velocità pratica dipende dal carico di Google Flow e dalle tue impostazioni di concorrenza/ritardo.

**Funziona per i video verticali in formato breve?**
Sì — imposta le proporzioni su **9:16** per TikTok / Reels / Shorts, **16:9** per YouTube o **1:1** per il formato quadrato.

**Dove finiscono i miei file?**
Nella tua cartella Download di Chrome, organizzati in una sottocartella per ogni progetto, rinominati automaticamente così da essere facili da ordinare.

**Mi serve una chiave API?**
No. Pilota la tua stessa sessione Google Flow già autenticata nel browser — non sono richiesti una chiave API separata né un account sviluppatore.

**I miei dati vengono inviati da qualche parte?**
I tuoi prompt, le immagini e i video vengono elaborati nel tuo browser su Google Flow. L'estensione memorizza le impostazioni localmente. Vedi [Privacy e autorizzazioni](#-privacy-e-autorizzazioni).

**Quali browser sono supportati?**
Chrome 137+ e browser basati su Chromium (Edge, Brave). È necessario un pannello laterale.

---

## 🔒 Privacy e autorizzazioni

- **Funziona nel tuo browser.** L'automazione avviene nella tua stessa sessione Google Flow.
- **Dati minimi.** Le impostazioni vengono memorizzate nella memoria locale di Chrome. L'estensione non vende né raccoglie i tuoi contenuti creativi.
- **Autorizzazioni circoscritte.** L'accesso agli host è limitato a `labs.google/*` (per automatizzare Flow) e al backend proprio dell'estensione (per l'accesso e la quota).
- **L'autorizzazione di debug** è usata esclusivamente per inviare eventi di input attendibili a Google Flow, che la pagina richiede — vedi [Avvio rapido](#-avvio-rapido).

Dettagli completi: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Prezzi

VEO Automation è **freemium**:

- **Gratuito** — una quota di generazione giornaliera che si reimposta ogni giorno. Ideale per provarlo e per un uso leggero.
- **Pro** — quota più alta o illimitata per utenti avanzati che eseguono grandi batch.

Accedi all'interno del pannello laterale per vedere la tua quota attuale. Gestisci il tuo piano su [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Link

- **Installa:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=it)
- **Sito web:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Avvertenza: VEO Automation è un progetto indipendente e **non** è affiliato, approvato o connesso a Google o al team di Google Flow. "VEO", "Nano Banana", "Google Flow" e "Google" sono marchi di Google LLC. L'uso di questo strumento è soggetto ai termini di servizio di Google._

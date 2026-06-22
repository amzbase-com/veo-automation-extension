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

[![Download on Chrome Web Store](https://img.shields.io/badge/⬇_Instalar-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=gl)
[![Website](https://img.shields.io/badge/🌐_Sitio_web-Visitar-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Automatización por lotes de Google Flow para vídeos VEO 3 e imaxes Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** é a extensión de Chrome que converte [Google Flow](https://labs.google/fx/tools/flow) nun estudo de xeración por lotes. Engade centos de prompts á cola, xera vídeos **VEO 3** e imaxes **Nano Banana** en masa, e descarga automaticamente todos os resultados — sen ter que vixiar un prompt cada vez.

**Palabras clave que cobre esta guía:** automatización de Google Flow · automatización de VEO · xeración por lotes de VEO 3 · xerador de imaxes por lotes Nano Banana · xerador masivo de vídeos con IA · descarga automática de vídeos VEO · extensión de Chrome para Google Flow.

---

## 📑 Índice

- [Por que VEO Automation](#-por-que-veo-automation)
- [Funcionalidades clave](#-funcionalidades-clave)
- [Instalación](#-instalación)
- [Inicio rápido](#-inicio-rápido)
- [Modos de xeración](#-modos-de-xeración)
- [Referencia de configuración](#️-referencia-de-configuración)
- [Consellos e boas prácticas](#-consellos-e-boas-prácticas)
- [Resolución de problemas](#-resolución-de-problemas)
- [Preguntas frecuentes](#-preguntas-frecuentes)
- [Privacidade e permisos](#-privacidade-e-permisos)
- [Prezos](#-prezos)

---

## 🚀 Por que VEO Automation

Google Flow é potente, pero a interface oficial obrígate a executar **un prompt cada vez** e descargar **un ficheiro cada vez**. Se produces contido a escala — vídeo de formato curto, creatividades de márketing, storyboards, fotos de produto — ese bucle manual é o pescozo de botella.

VEO Automation elimínao:

- **Pega unha lista e desentende.** Engade decenas ou centos de prompts e a extensión procésaos secuencialmente, con reintentos, mentres ti fas outra cousa.
- **Vídeo VEO 3 *e* imaxes Nano Banana nunha soa ferramenta.** A maioría das automatizacións só tocan o vídeo. Esta procesa por lotes tanto os modelos de vídeo de Google Flow como o modelo de imaxe Nano Banana dende un único panel lateral.
- **Os ficheiros aterran no disco automaticamente.** Cada vídeo e imaxe rematados renoméanse e gárdanse nunha carpeta por proxecto — sen maratóns de gardar co botón dereito.

Se buscabas unha *ferramenta de lotes para Google Flow*, un *xerador masivo de VEO 3* ou unha forma de *descargar automaticamente imaxes Nano Banana*, isto está feito exactamente para iso.

---

## ✨ Funcionalidades clave

| Funcionalidade | Que fai |
| --- | --- |
| 🚀 **Cola por lotes** | Engade prompts ilimitados a unha lista de espera; as tarefas execútanse unha tras outra, automaticamente. |
| 📝 **Texto a vídeo (VEO 3)** | Pega prompts ou sube un ficheiro `.txt` con centos de liñas para producir vídeos en masa. |
| 🖼️ **Imaxe a vídeo (VEO 3)** | Anima imaxes fixas usando control de fotograma inicial / fotograma final. |
| 🎨 **Texto a imaxe (Nano Banana)** | Xera imaxes a partir de descricións de texto en masa. |
| 🔄 **Imaxe a imaxe (Nano Banana)** | Transforma ou edita imaxes de referencia a escala. |
| 💾 **Descarga automática** | Garda os vídeos e imaxes rematados na túa máquina ao instante, organizados por carpeta de proxecto. |
| 🔁 **Reintento automático** | Un fallo de rede ou un «erro de creación» no lado de Google? Espera e reinténtao automaticamente. |
| 🔗 **Encadeamento de clips (concat)** | Une segmentos de 8 segundos en vídeos continuos máis longos. |
| ⚙️ **Personalización profunda** | Elixe modelo, relación de aspecto (16:9 / 9:16 / 1:1), saídas por prompt (1–4), concorrencia e atraso por prompt. |
| 🌍 **7 idiomas** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instalación

### Chrome Web Store (recomendado)

1. Abre a [**ficha de VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=gl) na Chrome Web Store.
2. Fai clic en **Engadir a Chrome** → **Engadir extensión**.
3. Fixa a extensión: fai clic na icona da peza de crebacabezas na barra de ferramentas de Chrome, e logo no pin xunto a **VEO Automation**, para que estea a un clic a próxima vez.

> **Compatibilidade:** Chrome 137+ (e navegadores baseados en Chromium como Edge e Brave). A extensión ábrese como **panel lateral** xunto a Google Flow.

---

## ⚡ Inicio rápido

1. **Abre Google Flow.** Vai a [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) e abre (ou crea) un proxecto. A extensión só se activa nas páxinas de proxecto de Flow.
2. **Abre o panel lateral.** Fai clic na icona de VEO Automation. Inicia sesión para desbloquear a túa cota diaria.
3. **Elixe un modo.** Escolle un dos cinco modos de xeración (abaixo).
4. **Engade os teus prompts.** Escríbeos, ou sube un ficheiro `.txt`.
5. **Fai clic en Executar.** Observa como a cola procesa cada tarefa, reinténtao cando hai erros e descarga os resultados automaticamente.

> ℹ️ **Aviso sobre o banner de «depuración».** Mentres a extensión funciona, Chrome mostra unha barra de *«… está sendo depurado»* na parte superior. Isto é necesario: Google Flow só acepta entrada de usuario auténtica e de confianza, así que a extensión controla a páxina a través da interface oficial de depuración de Chrome. Non é malware — é o prezo dunha automatización fiable. Non peches o banner mentres se executa un lote.

---

## 🎛️ Modos de xeración

### 1. Texto a vídeo — VEO 3

Produce vídeos en masa directamente a partir de texto.

1. Selecciona **Texto a vídeo**.
2. Introduce os prompts na caixa (separa cada prompt cunha **liña en branco**) **ou** fai clic en **Subir .txt** para importar unha lista de prompts.
3. Define a duración (un só clip de 8 s, ou **Concat** para vídeos encadeados máis longos).
4. Fai clic en **Executar**.

**Exemplo de lista de prompts:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Imaxe a vídeo — VEO 3

Dálle vida aos fotogramas fixos.

1. Selecciona **Imaxe a vídeo**.
2. Fai clic en **Seleccionar imaxes** (admite selección múltiple) e arrastra para reordenar por nome, data ou orde personalizada.
3. Escribe un prompt por imaxe (separados por liña en branco).
4. Elixe a duración e logo **Executar**.

> **Consello:** Usa un fotograma inicial + un fotograma final para controlar como comeza e remata o movemento. Configura 1–2 imaxes por prompt na Configuración.

### 3. Texto a imaxe — Nano Banana

Xera imaxes a partir de descricións, en masa.

1. Selecciona **Texto a imaxe**.
2. Introduce prompts de imaxe detallados (separados por liña en branco).
3. Define a relación de aspecto e a calidade de imaxe na Configuración.
4. **Executar** — cada imaxe descárgase automaticamente na resolución que elixiches (1K / 2K / 4K).

### 4. Imaxe a imaxe — Nano Banana

Edita ou redefine o estilo de imaxes de referencia a escala.

1. Selecciona **Imaxe a imaxe**.
2. Sube imaxes de orixe.
3. Escribe prompts de transformación (p. ex. *«mesmo personaxe, traxe ciberpunk, terraza pola noite»*).
4. **Executar** para xerar variacións baseadas nas túas referencias.

> **Empareja personaxes automaticamente polo nome de ficheiro (opcional):** nomea as túas referencias `dog.png`, `cat.png`, `duck.png`. Un prompt que mencione *«dog playing with cat»* incorpora automaticamente `dog.png` e `cat.png`. Perfecto para manter os personaxes consistentes ao longo dunha serie.

### 5. Xestión da cola

- Consulta todas as tarefas pendentes na **Cola de prompts**.
- **Elimina** as tarefas que xa non precises, ou **Detén** un lote en execución.
- Segue o progreso en tempo real de cada prompt.

---

## ⚙️ Referencia de configuración

Abre a pestana **Configuración** para axustar o comportamento.

**Xeral**
- **Modo predeterminado** — autoseleccionado cada vez que abres o panel.
- **Relación de aspecto predeterminada** — 16:9, 9:16 ou 1:1.
- **Saídas por prompt** — 1–4 vídeos/imaxes por prompt.
- **Prompts concorrentes** — executa 1–6 prompts ao mesmo tempo.
- **Atraso entre prompts** — agarda 0–300 s entre prompts para aliviar a carga do servidor.

**Modelos**
- **Modelo de vídeo** — elixe o teu modelo VEO (p. ex. VEO 3 / VEO 3 Fast).
- **Modelo de imaxe** — Nano Banana para texto a imaxe e imaxe a imaxe.

**Descarga**
- **Calidade de vídeo** — 720p, 1080p ou desactivada.
- **Calidade de imaxe** — 1K, 2K, 4K ou desactivada.
- Os ficheiros gárdanse na carpeta de Descargas de Chrome, unha subcarpeta por proxecto.

**Avanzado**
- **Máximo de reintentos** — 1–20 intentos en caso de fallo.
- **Fotograma de vídeo predeterminado** — 8 s ou Concat.
- **Máximo de imaxes por prompt** — defínese por modo.
- **Idioma** — cambia a interface entre 7 idiomas.

---

## 💡 Consellos e boas prácticas

**Escribir prompts**
- Sé específico sobre o suxeito, o estilo, o movemento de cámara e a iluminación.
- Os prompts en inglés adoitan ser os máis fiables en Google Flow.
- Separa os prompts cunha única liña en branco.

**Rendemento fronte a estabilidade**
- Fóra de horas punta: ~3 prompts concorrentes funcionan ben.
- En horas punta: baixa a 2 e sobe o atraso a ~30 s — menos erros de «erro de creación».
- Máis concorrencia = máis rápido pero menos estable; axústao ao teu gusto.

**Xestión de recursos**
- Nomea as imaxes de referencia con claridade para que o emparellamento automático funcione.
- Limítate a PNG / JPG / GIF, idealmente por baixo de 10 MB cada un.

**Fiabilidade**
- Deixa o **Reintento automático** activado para lotes nocturnos sen supervisión.
- Maior atraso = menor carga do servidor = menos fallos.

---

## 🔧 Resolución de problemas

| Síntoma | Causa e solución |
| --- | --- |
| **A extensión non fai nada** | Debes estar nunha páxina de **proxecto** de Google Flow. Confirma que a extensión está activada, recarga e reabre o panel. |
| **«Non se pode crear o vídeo»** | Google Flow está temporalmente sobrecargado. Non te preocupes — a extensión espera e reinténtao cada ~30 s ata que se libere un espazo. |
| **Os vídeos/imaxes non se descargan** | En Chrome: **Configuración → Descargas → desactiva** *«Preguntar onde gardar cada ficheiro antes de descargalo».* Logo revisa de novo a calidade de descarga na Configuración. |
| **«Erro de política»** | O teu prompt ou imaxe vulnerou a política de contido de Google. A ferramenta omite esa tarefa e pasa á seguinte automaticamente. |
| **A xeración segue fallando** | Comproba a túa conexión, verifica que os prompts son válidos, sobe o Máximo de reintentos e revisa a consola do navegador en busca de pistas. |
| **A páxina afastouse o zoom por si mesma** | Intencionado — a ferramenta axusta o zoom para poder localizar os botóns con precisión. Non cambies o zoom manualmente mentres se executa un lote. |
| **O banner de «sendo depurado» non desaparece** | Esperado mentres se executa (ver Inicio rápido). Desaparece cando remata o lote ou cando o detés. |

---

## ❓ Preguntas frecuentes

**Está VEO Automation afiliada a Google?**
Non. É unha ferramenta independente de terceiros que automatiza a aplicación web pública Google Flow. Non está afiliada, avalada nin conectada con Google.

**Que é Nano Banana?**
Nano Banana é o modelo de imaxe dispoñible a través de Google Flow. VEO Automation permíteche xerar por lotes e descargar automaticamente imaxes Nano Banana xunto cos teus vídeos VEO 3 — dende a mesma cola.

**Podo xerar realmente centos de vídeos á vez?**
Si. Sube un ficheiro `.txt` de prompts (ou pega unha lista longa) e a cola procésaos un por un con reintentos automáticos. O rendemento práctico depende da carga de Google Flow e da túa configuración de concorrencia/atraso.

**Funciona para vídeo vertical de formato curto?**
Si — define a relación de aspecto en **9:16** para TikTok / Reels / Shorts, **16:9** para YouTube, ou **1:1** para cadrado.

**Onde van os meus ficheiros?**
Á túa carpeta de Descargas de Chrome, organizados nunha subcarpeta por proxecto, renomeados automaticamente para que sexan doados de ordenar.

**Preciso unha clave de API?**
Non. Controla a túa propia sesión de Google Flow xa iniciada no navegador — non se require ningunha clave de API separada nin conta de desenvolvedor.

**Envíanse os meus datos a algún sitio?**
Os teus prompts, imaxes e vídeos procésanse no teu navegador en Google Flow. A extensión garda a configuración localmente. Consulta [Privacidade e permisos](#-privacidade-e-permisos).

**Que navegadores son compatibles?**
Chrome 137+ e navegadores baseados en Chromium (Edge, Brave). É necesario un panel lateral.

---

## 🔒 Privacidade e permisos

- **Execútase no teu navegador.** A automatización ocorre na túa propia sesión de Google Flow.
- **Datos mínimos.** A configuración gárdase no almacenamento local de Chrome. A extensión non vende nin recolle o teu contido creativo.
- **Permisos limitados.** O acceso ao host limítase a `labs.google/*` (para automatizar Flow) e ao propio backend da extensión (para o inicio de sesión e a cota).
- **O permiso de depurador** úsase unicamente para enviar eventos de entrada de confianza a Google Flow, que a páxina require — ver [Inicio rápido](#-inicio-rápido).

Detalles completos: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Prezos

VEO Automation é **freemium**:

- **Gratuíto** — unha cota de xeración diaria que se restablece cada día. Ideal para probala e para uso lixeiro.
- **Pro** — cota máis alta ou ilimitada para usuarios avanzados que executan grandes lotes.

Inicia sesión dentro do panel lateral para ver a túa cota actual. Xestiona o teu plan en [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Ligazóns

- **Instalar:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=gl)
- **Sitio web:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Aviso legal: VEO Automation é un proxecto independente e **non** está afiliado, avalado nin conectado con Google nin co equipo de Google Flow. «VEO», «Nano Banana», «Google Flow» e «Google» son marcas comerciais de Google LLC. O uso desta ferramenta está suxeito aos termos de servizo de Google._
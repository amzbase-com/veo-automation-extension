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

[![Instalar desde Chrome Web Store](https://img.shields.io/badge/⬇_Instalar-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=es)
[![Sitio web](https://img.shields.io/badge/🌐_Sitio_web-Visitar-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Automatización por lotes de Google Flow para vídeos VEO 3 e imágenes Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** es la extensión de Chrome que convierte [Google Flow](https://labs.google/fx/tools/flow) en un estudio de generación por lotes. Pon en cola cientos de prompts, genera vídeos **VEO 3** e imágenes **Nano Banana** de forma masiva y descarga automáticamente cada resultado: se acabó vigilar un prompt cada vez.

**Palabras clave que cubre esta guía:** automatización de Google Flow · automatización de VEO · generación por lotes de VEO 3 · generador de imágenes por lotes Nano Banana · generador masivo de vídeos con IA · descarga automática de vídeos VEO · extensión de Chrome para Google Flow.

---

## 📑 Tabla de contenidos

- [Por qué VEO Automation](#-por-qué-veo-automation)
- [Funciones principales](#-funciones-principales)
- [Instalación](#-instalación)
- [Inicio rápido](#-inicio-rápido)
- [Modos de generación](#️-modos-de-generación)
- [Referencia de ajustes](#️-referencia-de-ajustes)
- [Consejos y buenas prácticas](#-consejos-y-buenas-prácticas)
- [Solución de problemas](#-solución-de-problemas)
- [Preguntas frecuentes](#-preguntas-frecuentes)
- [Privacidad y permisos](#-privacidad-y-permisos)
- [Precios](#-precios)

---

## 🚀 Por qué VEO Automation

Google Flow es potente, pero la interfaz oficial te obliga a ejecutar **un prompt cada vez** y a descargar **un archivo cada vez**. Si produces contenido a escala —vídeo de formato corto, creatividades de marketing, storyboards, tomas de producto—, ese bucle manual es el cuello de botella.

VEO Automation lo elimina:

- **Pega una lista y márchate.** Suelta decenas o cientos de prompts y la extensión los procesa de forma secuencial, con reintentos, mientras tú haces otra cosa.
- **Vídeos VEO 3 *e* imágenes Nano Banana en una sola herramienta.** La mayoría de las automatizaciones solo abarcan vídeo. Esta procesa por lotes tanto los modelos de vídeo de Google Flow como el modelo de imagen Nano Banana desde un único panel lateral.
- **Los archivos llegan al disco automáticamente.** Cada vídeo e imagen terminado se renombra y se guarda en una carpeta por proyecto: nada de maratones de clic derecho y guardar.

Si buscabas una *herramienta de lotes para Google Flow*, un *generador masivo de VEO 3* o una forma de *descargar automáticamente imágenes Nano Banana*, esto está hecho exactamente para eso.

---

## ✨ Funciones principales

| Función | Qué hace |
| --- | --- |
| 🚀 **Cola por lotes** | Añade prompts ilimitados a una lista de espera; las tareas se ejecutan una tras otra, automáticamente. |
| 📝 **Texto a vídeo (VEO 3)** | Pega prompts o sube un archivo `.txt` con cientos de líneas para producir vídeos en masa. |
| 🖼️ **Imagen a vídeo (VEO 3)** | Anima imágenes fijas con control de fotograma inicial / fotograma final. |
| 🎨 **Texto a imagen (Nano Banana)** | Genera imágenes a partir de descripciones de texto de forma masiva. |
| 🔄 **Imagen a imagen (Nano Banana)** | Transforma o edita imágenes de referencia a escala. |
| 💾 **Descarga automática** | Guarda los vídeos e imágenes terminados en tu equipo al instante, organizados por carpeta de proyecto. |
| 🔁 **Reintento automático** | ¿Fallo de red o «creación fallida» del lado de Google? Espera y reintenta automáticamente. |
| 🔗 **Encadenado de clips (concat)** | Une segmentos de 8 segundos en vídeos continuos más largos. |
| ⚙️ **Personalización profunda** | Elige modelo, relación de aspecto (16:9 / 9:16 / 1:1), salidas por prompt (1–4), concurrencia y retardo por prompt. |
| 🌍 **7 idiomas** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instalación

### Chrome Web Store (recomendado)

1. Abre la [**ficha de VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=es) en Chrome Web Store.
2. Haz clic en **Añadir a Chrome** → **Añadir extensión**.
3. Fija la extensión: haz clic en el icono de la pieza de puzle en la barra de herramientas de Chrome y luego en la chincheta junto a **VEO Automation**, para que la tengas a un clic la próxima vez.

> **Compatibilidad:** Chrome 137+ (y navegadores basados en Chromium como Edge y Brave). La extensión se abre como un **panel lateral** junto a Google Flow.

---

## ⚡ Inicio rápido

1. **Abre Google Flow.** Ve a [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) y abre (o crea) un proyecto. La extensión solo se activa en las páginas de proyecto de Flow.
2. **Abre el panel lateral.** Haz clic en el icono de VEO Automation. Inicia sesión para desbloquear tu cuota diaria.
3. **Elige un modo.** Selecciona uno de los cinco modos de generación (más abajo).
4. **Añade tus prompts.** Escríbelos o sube un archivo `.txt`.
5. **Haz clic en Ejecutar.** Observa cómo la cola procesa cada tarea, reintenta ante errores y descarga los resultados automáticamente.

> ℹ️ **Aviso sobre el banner de «depuración».** Mientras la extensión se ejecuta, Chrome muestra en la parte superior una barra que dice *«… se está depurando»*. Esto es necesario: Google Flow solo acepta entradas de usuario genuinas y de confianza, por lo que la extensión controla la página a través de la interfaz de depuración oficial de Chrome. No es malware: es el precio de una automatización fiable. No cierres el banner mientras se ejecuta un lote.

---

## 🎛️ Modos de generación

### 1. Texto a vídeo — VEO 3

Produce vídeos en masa directamente a partir de texto.

1. Selecciona **Texto a vídeo**.
2. Introduce prompts en el cuadro (separa cada prompt con una **línea en blanco**) **o** haz clic en **Subir .txt** para importar una lista de prompts.
3. Establece la duración (un solo clip de 8 s o **Concat** para vídeos encadenados más largos).
4. Haz clic en **Ejecutar**.

**Lista de prompts de ejemplo:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Imagen a vídeo — VEO 3

Da vida a fotogramas fijos.

1. Selecciona **Imagen a vídeo**.
2. Haz clic en **Seleccionar imágenes** (admite selección múltiple) y arrástralas para reordenarlas por nombre, fecha u orden personalizado.
3. Escribe un prompt por imagen (separados por línea en blanco).
4. Elige la duración y luego pulsa **Ejecutar**.

> **Consejo:** Usa un fotograma inicial + un fotograma final para controlar cómo empieza y termina el movimiento. Configura 1–2 imágenes por prompt en Ajustes.

### 3. Texto a imagen — Nano Banana

Genera imágenes a partir de descripciones, de forma masiva.

1. Selecciona **Texto a imagen**.
2. Introduce prompts de imagen detallados (separados por línea en blanco).
3. Establece la relación de aspecto y la calidad de imagen en Ajustes.
4. **Ejecutar**: cada imagen se descarga automáticamente en la resolución que elijas (1K / 2K / 4K).

### 4. Imagen a imagen — Nano Banana

Edita o cambia el estilo de imágenes de referencia a escala.

1. Selecciona **Imagen a imagen**.
2. Sube imágenes de origen.
3. Escribe prompts de transformación (p. ej. *«mismo personaje, atuendo cyberpunk, azotea de noche»*).
4. **Ejecutar** para generar variaciones basadas en tus referencias.

> **Emparejar personajes automáticamente por nombre de archivo (opcional):** nombra tus referencias `dog.png`, `cat.png`, `duck.png`. Un prompt que mencione *«perro jugando con gato»* incorpora automáticamente `dog.png` y `cat.png`. Perfecto para mantener los personajes coherentes a lo largo de una serie.

### 5. Gestión de la cola

- Consulta cada tarea pendiente en la **Cola de prompts**.
- **Elimina** las tareas que ya no necesites o **detén** un lote en ejecución.
- Sigue el progreso en tiempo real de cada prompt.

---

## ⚙️ Referencia de ajustes

Abre la pestaña **Ajustes** para afinar el comportamiento.

**General**
- **Modo predeterminado** — se selecciona automáticamente cada vez que abres el panel.
- **Relación de aspecto predeterminada** — 16:9, 9:16 o 1:1.
- **Salidas por prompt** — 1–4 vídeos/imágenes por prompt.
- **Prompts simultáneos** — ejecuta 1–6 prompts al mismo tiempo.
- **Retardo entre prompts** — espera de 0–300 s entre prompts para aliviar la carga del servidor.

**Modelos**
- **Modelo de vídeo** — elige tu modelo VEO (p. ej. VEO 3 / VEO 3 Fast).
- **Modelo de imagen** — Nano Banana para texto a imagen e imagen a imagen.

**Descarga**
- **Calidad de vídeo** — 720p, 1080p o desactivada.
- **Calidad de imagen** — 1K, 2K, 4K o desactivada.
- Los archivos se guardan en la carpeta de Descargas de Chrome, una subcarpeta por proyecto.

**Avanzado**
- **Máximo de reintentos** — 1–20 intentos en caso de fallo.
- **Fotograma de vídeo predeterminado** — 8 s o Concat.
- **Máximo de imágenes por prompt** — configurable por modo.
- **Idioma** — cambia la interfaz entre 7 idiomas.

---

## 💡 Consejos y buenas prácticas

**Redactar prompts**
- Sé específico sobre el sujeto, el estilo, el movimiento de cámara y la iluminación.
- Los prompts en inglés suelen ser los más fiables en Google Flow.
- Separa los prompts con una sola línea en blanco.

**Rendimiento frente a estabilidad**
- Fuera de las horas punta: ~3 prompts simultáneos funcionan bien.
- En horas punta: baja a 2 y sube el retardo a ~30 s — menos errores de «creación fallida».
- Más concurrencia = más rápido pero menos estable; ajústalo a tu gusto.

**Gestionar los recursos**
- Nombra las imágenes de referencia con claridad para que funcione el emparejamiento automático.
- Cíñete a PNG / JPG / GIF, idealmente menos de 10 MB cada uno.

**Fiabilidad**
- Deja activado el **reintento automático** para lotes desatendidos durante la noche.
- Mayor retardo = menor carga del servidor = menos fallos.

---

## 🔧 Solución de problemas

| Síntoma | Causa y solución |
| --- | --- |
| **La extensión no hace nada** | Debes estar en una página de **proyecto** de Google Flow. Confirma que la extensión está habilitada, actualiza y vuelve a abrir el panel. |
| **«No se puede crear el vídeo»** | Google Flow está temporalmente sobrecargado. No te preocupes: la extensión espera y reintenta cada ~30 s hasta que se libere un hueco. |
| **Los vídeos/imágenes no se descargan** | En Chrome: **Ajustes → Descargas → desactiva** *«Preguntar dónde guardar cada archivo antes de descargarlo»*. Luego vuelve a comprobar la calidad de descarga en Ajustes. |
| **«Error de política»** | Tu prompt o imagen activó la política de contenido de Google. La herramienta omite esa tarea y pasa a la siguiente automáticamente. |
| **La generación falla constantemente** | Comprueba tu conexión, verifica que los prompts sean válidos, sube el máximo de reintentos y revisa la consola del navegador en busca de pistas. |
| **La página se alejó (zoom) sola** | Es intencionado: la herramienta ajusta el zoom para poder localizar los botones con precisión. No cambies el zoom manualmente mientras se ejecuta un lote. |
| **El banner de «se está depurando» no desaparece** | Es lo esperable durante la ejecución (consulta Inicio rápido). Desaparece cuando el lote termina o lo detienes. |

---

## ❓ Preguntas frecuentes

**¿VEO Automation está afiliado a Google?**
No. Es una herramienta independiente de terceros que automatiza la aplicación web pública de Google Flow. No está afiliada, respaldada ni conectada a Google.

**¿Qué es Nano Banana?**
Nano Banana es el modelo de imagen disponible a través de Google Flow. VEO Automation te permite generar por lotes y descargar automáticamente imágenes Nano Banana junto con tus vídeos VEO 3, desde la misma cola.

**¿De verdad puedo generar cientos de vídeos a la vez?**
Sí. Sube un archivo `.txt` de prompts (o pega una lista larga) y la cola los procesa uno por uno con reintentos automáticos. El rendimiento práctico depende de la carga de Google Flow y de tus ajustes de concurrencia/retardo.

**¿Funciona para vídeo vertical de formato corto?**
Sí — establece la relación de aspecto en **9:16** para TikTok / Reels / Shorts, **16:9** para YouTube o **1:1** para cuadrado.

**¿Adónde van mis archivos?**
A tu carpeta de Descargas de Chrome, organizados en una subcarpeta por proyecto, renombrados automáticamente para que sean fáciles de ordenar.

**¿Necesito una clave de API?**
No. Controla tu propia sesión de Google Flow con la que ya has iniciado sesión en el navegador: no se necesita ninguna clave de API independiente ni cuenta de desarrollador.

**¿Se envían mis datos a algún sitio?**
Tus prompts, imágenes y vídeos se procesan en tu navegador en Google Flow. La extensión almacena los ajustes localmente. Consulta [Privacidad y permisos](#-privacidad-y-permisos).

**¿Qué navegadores son compatibles?**
Chrome 137+ y navegadores basados en Chromium (Edge, Brave). Se requiere un panel lateral.

---

## 🔒 Privacidad y permisos

- **Se ejecuta en tu navegador.** La automatización ocurre en tu propia sesión de Google Flow.
- **Datos mínimos.** Los ajustes se guardan en el almacenamiento local de Chrome. La extensión no vende ni recopila tu contenido creativo.
- **Permisos acotados.** El acceso al host se limita a `labs.google/*` (para automatizar Flow) y al propio backend de la extensión (para el inicio de sesión y la cuota).
- **El permiso de depurador** se usa exclusivamente para enviar eventos de entrada de confianza a Google Flow, que la página requiere — consulta [Inicio rápido](#-inicio-rápido).

Detalles completos: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Precios

VEO Automation es **freemium**:

- **Gratis** — una cuota diaria de generación que se reinicia cada día. Ideal para probarlo y para un uso ligero.
- **Pro** — cuota mayor o ilimitada para usuarios avanzados que ejecutan grandes lotes.

Inicia sesión dentro del panel lateral para ver tu cuota actual. Gestiona tu plan en [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Enlaces

- **Instalar:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=es)
- **Sitio web:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Aviso legal: VEO Automation es un proyecto independiente y **no** está afiliado, respaldado ni conectado a Google ni al equipo de Google Flow. «VEO», «Nano Banana», «Google Flow» y «Google» son marcas comerciales de Google LLC. El uso de esta herramienta está sujeto a las condiciones de servicio de Google._

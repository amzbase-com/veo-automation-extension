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

[![Instalar na Chrome Web Store](https://img.shields.io/badge/⬇_Instalar-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=pt-BR)
[![Website](https://img.shields.io/badge/🌐_Site-Acessar-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Automação em Lote do Google Flow para Vídeos VEO 3 e Imagens Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** é a extensão do Chrome que transforma o [Google Flow](https://labs.google/fx/tools/flow) em um estúdio de geração em lote. Coloque centenas de prompts na fila, gere vídeos **VEO 3** e imagens **Nano Banana** em massa e baixe automaticamente cada resultado — chega de cuidar de um prompt por vez.

**Palavras-chave que este guia cobre:** automação do Google Flow · automação VEO · geração em lote VEO 3 · gerador de imagens em lote Nano Banana · gerador de vídeos de IA em massa · download automático de vídeos VEO · extensão do Chrome para Google Flow.

---

## 📑 Índice

- [Por que VEO Automation](#-por-que-veo-automation)
- [Principais recursos](#-principais-recursos)
- [Instalação](#-instalação)
- [Início rápido](#-início-rápido)
- [Modos de geração](#️-modos-de-geração)
- [Referência de configurações](#️-referência-de-configurações)
- [Dicas & boas práticas](#-dicas--boas-práticas)
- [Solução de problemas](#-solução-de-problemas)
- [FAQ](#-faq)
- [Privacidade & permissões](#-privacidade--permissões)
- [Preços](#-preços)

---

## 🚀 Por que VEO Automation

O Google Flow é poderoso, mas a interface oficial obriga você a executar **um prompt por vez** e baixar **um arquivo por vez**. Se você produz conteúdo em escala — vídeos de formato curto, peças de marketing, storyboards, fotos de produtos — esse ciclo manual vira o gargalo.

A VEO Automation o elimina:

- **Cole uma lista e vá embora.** Solte dezenas ou centenas de prompts e a extensão os processa em sequência, com novas tentativas, enquanto você faz outra coisa.
- **Vídeos VEO 3 *e* imagens Nano Banana em uma só ferramenta.** A maioria das automações só lida com vídeo. Esta processa em lote tanto os modelos de vídeo do Google Flow quanto o modelo de imagem Nano Banana, a partir de um único painel lateral.
- **Os arquivos chegam ao disco automaticamente.** Cada vídeo e imagem concluído é renomeado e salvo em uma pasta por projeto — sem maratona de clicar com o botão direito e salvar.

Se você procurou por uma *ferramenta de lote do Google Flow*, um *gerador em massa VEO 3* ou uma forma de *baixar automaticamente imagens Nano Banana*, foi exatamente para isso que ela foi feita.

---

## ✨ Principais recursos

| Recurso | O que ele faz |
| --- | --- |
| 🚀 **Fila em lote** | Adicione prompts ilimitados a uma lista de espera; as tarefas rodam uma após a outra, automaticamente. |
| 📝 **Texto para Vídeo (VEO 3)** | Cole prompts ou envie um arquivo `.txt` com centenas de linhas para produzir vídeos em massa. |
| 🖼️ **Imagem para Vídeo (VEO 3)** | Anime imagens estáticas usando controle de quadro inicial / quadro final. |
| 🎨 **Texto para Imagem (Nano Banana)** | Gere imagens a partir de descrições de texto em lote. |
| 🔄 **Imagem para Imagem (Nano Banana)** | Transforme ou edite imagens de referência em escala. |
| 💾 **Download automático** | Salva vídeos e imagens concluídos na sua máquina instantaneamente, organizados por pasta de projeto. |
| 🔁 **Nova tentativa automática** | Falha de rede ou "creation failed" do lado do Google? Ele aguarda e tenta novamente automaticamente. |
| 🔗 **Encadeamento de clipes (concat)** | Junte segmentos de 8 segundos em vídeos contínuos mais longos. |
| ⚙️ **Personalização profunda** | Escolha modelo, proporção (16:9 / 9:16 / 1:1), saídas por prompt (1–4), concorrência e atraso por prompt. |
| 🌍 **7 idiomas** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instalação

### Chrome Web Store (recomendado)

1. Abra a [**página da VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=pt-BR) na Chrome Web Store.
2. Clique em **Usar no Chrome** → **Adicionar extensão**.
3. Fixe a extensão: clique no ícone de peça de quebra-cabeça na barra de ferramentas do Chrome e, em seguida, no alfinete ao lado de **VEO Automation**, para que fique a um clique de distância na próxima vez.

> **Compatibilidade:** Chrome 137+ (e navegadores baseados em Chromium, como Edge e Brave). A extensão abre como um **painel lateral** ao lado do Google Flow.

---

## ⚡ Início rápido

1. **Abra o Google Flow.** Acesse [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) e abra (ou crie) um projeto. A extensão só é ativada nas páginas de projeto do Flow.
2. **Abra o painel lateral.** Clique no ícone da VEO Automation. Faça login para desbloquear sua cota diária.
3. **Escolha um modo.** Selecione um dos cinco modos de geração (abaixo).
4. **Adicione seus prompts.** Digite-os ou envie um arquivo `.txt`.
5. **Clique em Executar.** Acompanhe a fila processar cada tarefa, tentar novamente em caso de erros e baixar os resultados automaticamente.

> ℹ️ **Aviso sobre o banner de "depuração".** Enquanto a extensão roda, o Chrome mostra uma barra com *"… está sendo depurado"* no topo. Isso é necessário: o Google Flow só aceita entradas genuínas e confiáveis do usuário, então a extensão controla a página por meio da interface oficial de depuração do Chrome. Não é malware — é o preço de uma automação confiável. Não feche o banner enquanto um lote estiver em execução.

---

## 🎛️ Modos de geração

### 1. Texto para Vídeo — VEO 3

Produza vídeos em massa diretamente do texto.

1. Selecione **Texto para Vídeo**.
2. Insira prompts na caixa (separe cada prompt com uma **linha em branco**) **ou** clique em **Enviar .txt** para importar uma lista de prompts.
3. Defina a duração (clipe único de 8s ou **Concat** para vídeos encadeados mais longos).
4. Clique em **Executar**.

**Exemplo de lista de prompts:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Imagem para Vídeo — VEO 3

Dê vida a quadros estáticos.

1. Selecione **Imagem para Vídeo**.
2. Clique em **Selecionar imagens** (seleção múltipla suportada) e arraste para reordenar por nome, data ou ordem personalizada.
3. Escreva um prompt por imagem (separados por linha em branco).
4. Escolha a duração e clique em **Executar**.

> **Dica:** use um quadro inicial + quadro final para controlar como o movimento começa e termina. Configure 1–2 imagens por prompt nas Configurações.

### 3. Texto para Imagem — Nano Banana

Gere imagens a partir de descrições, em lote.

1. Selecione **Texto para Imagem**.
2. Insira prompts de imagem detalhados (separados por linha em branco).
3. Defina a proporção e a qualidade da imagem nas Configurações.
4. **Executar** — cada imagem é baixada automaticamente na resolução escolhida (1K / 2K / 4K).

### 4. Imagem para Imagem — Nano Banana

Edite ou reestilize imagens de referência em escala.

1. Selecione **Imagem para Imagem**.
2. Envie as imagens de origem.
3. Escreva prompts de transformação (ex.: *"mesmo personagem, traje cyberpunk, terraço à noite"*).
4. **Executar** para gerar variações com base nas suas referências.

> **Correspondência automática de personagens por nome de arquivo (opcional):** nomeie suas referências como `dog.png`, `cat.png`, `duck.png`. Um prompt que menciona *"dog playing with cat"* puxa automaticamente `dog.png` e `cat.png`. Perfeito para manter os personagens consistentes ao longo de uma série.

### 5. Gerenciamento da fila

- Veja cada tarefa pendente na **Fila de Prompts**.
- **Remova** tarefas que você não precisa mais ou **Pare** um lote em execução.
- Acompanhe o progresso em tempo real por prompt.

---

## ⚙️ Referência de configurações

Abra a aba **Configurações** para ajustar o comportamento.

**Geral**
- **Modo padrão** — selecionado automaticamente toda vez que você abre o painel.
- **Proporção padrão** — 16:9, 9:16 ou 1:1.
- **Saídas por prompt** — 1–4 vídeos/imagens por prompt.
- **Prompts simultâneos** — execute de 1 a 6 prompts ao mesmo tempo.
- **Atraso entre prompts** — aguarde de 0 a 300s entre os prompts para aliviar a carga do servidor.

**Modelos**
- **Modelo de vídeo** — escolha seu modelo VEO (ex.: VEO 3 / VEO 3 Fast).
- **Modelo de imagem** — Nano Banana para texto para imagem e imagem para imagem.

**Download**
- **Qualidade do vídeo** — 720p, 1080p ou desligado.
- **Qualidade da imagem** — 1K, 2K, 4K ou desligado.
- Os arquivos são salvos na pasta de Downloads do Chrome, uma subpasta por projeto.

**Avançado**
- **Máximo de tentativas** — 1–20 tentativas em caso de falha.
- **Quadro de vídeo padrão** — 8s ou Concat.
- **Máximo de imagens por prompt** — definido por modo.
- **Idioma** — alterne a interface entre 7 idiomas.

---

## 💡 Dicas & boas práticas

**Escrevendo prompts**
- Seja específico quanto a assunto, estilo, movimento de câmera e iluminação.
- Prompts em inglês tendem a ser os mais confiáveis no Google Flow.
- Separe os prompts com uma única linha em branco.

**Throughput vs. estabilidade**
- Fora de pico: ~3 prompts simultâneos funcionam bem.
- Horários de pico: reduza para 2 e aumente o atraso para ~30s — menos erros de "creation failed".
- Mais concorrência = mais rápido, porém menos estável; ajuste conforme sua preferência.

**Gerenciando os ativos**
- Nomeie as imagens de referência com clareza para que a correspondência automática funcione.
- Mantenha PNG / JPG / GIF, idealmente com menos de 10 MB cada.

**Confiabilidade**
- Deixe a **Nova tentativa automática** ligada para lotes noturnos sem supervisão.
- Maior atraso = menor carga no servidor = menos falhas.

---

## 🔧 Solução de problemas

| Sintoma | Causa & solução |
| --- | --- |
| **A extensão não faz nada** | Você precisa estar em uma página de **projeto** do Google Flow. Confirme que a extensão está ativada, atualize a página e reabra o painel. |
| **"Cannot create video"** | O Google Flow está temporariamente sobrecarregado. Não se preocupe — a extensão aguarda e tenta novamente a cada ~30s até liberar uma vaga. |
| **Vídeos/imagens não baixam** | No Chrome: **Configurações → Downloads → desative** *"Perguntar onde salvar cada arquivo antes de fazer o download."* Em seguida, verifique novamente a qualidade de download nas Configurações. |
| **"Policy error"** | Seu prompt ou imagem violou a política de conteúdo do Google. A ferramenta pula essa tarefa e passa para a próxima automaticamente. |
| **A geração fica falhando** | Verifique sua conexão, confira se os prompts são válidos, aumente o Máximo de tentativas e analise o console do navegador em busca de pistas. |
| **A página deu zoom out sozinha** | Intencional — a ferramenta ajusta o zoom para localizar os botões com precisão. Não altere o zoom manualmente enquanto um lote estiver em execução. |
| **O banner "está sendo depurado" não desaparece** | Esperado durante a execução (veja Início rápido). Ele some quando o lote termina ou quando você o interrompe. |

---

## ❓ FAQ

**A VEO Automation é afiliada ao Google?**
Não. É uma ferramenta independente de terceiros que automatiza o aplicativo web público Google Flow. Não é afiliada, endossada nem conectada ao Google.

**O que é a Nano Banana?**
Nano Banana é o modelo de imagem disponível por meio do Google Flow. A VEO Automation permite que você gere em lote e baixe automaticamente imagens Nano Banana junto com seus vídeos VEO 3 — a partir da mesma fila.

**Eu realmente consigo gerar centenas de vídeos de uma vez?**
Sim. Envie um arquivo `.txt` de prompts (ou cole uma lista longa) e a fila os processa um a um, com novas tentativas automáticas. O throughput prático depende da carga do Google Flow e das suas configurações de concorrência/atraso.

**Funciona para vídeos verticais de formato curto?**
Sim — defina a proporção como **9:16** para TikTok / Reels / Shorts, **16:9** para YouTube ou **1:1** para quadrado.

**Para onde vão meus arquivos?**
Para a sua pasta de Downloads do Chrome, organizados em uma subpasta por projeto, renomeados automaticamente para facilitar a ordenação.

**Preciso de uma chave de API?**
Não. Ela controla sua própria sessão do Google Flow já autenticada no navegador — sem chave de API separada ou conta de desenvolvedor.

**Meus dados são enviados para algum lugar?**
Seus prompts, imagens e vídeos são processados no seu navegador, no Google Flow. A extensão armazena as configurações localmente. Veja [Privacidade & permissões](#-privacidade--permissões).

**Quais navegadores são suportados?**
Chrome 137+ e navegadores baseados em Chromium (Edge, Brave). É necessário um painel lateral.

---

## 🔒 Privacidade & permissões

- **Roda no seu navegador.** A automação acontece na sua própria sessão do Google Flow.
- **Dados mínimos.** As configurações são armazenadas no armazenamento local do Chrome. A extensão não vende nem coleta seu conteúdo criativo.
- **Permissões restritas.** O acesso a hosts é limitado a `labs.google/*` (para automatizar o Flow) e ao backend próprio da extensão (para login e cota).
- **A permissão de depurador** é usada exclusivamente para enviar eventos de entrada confiáveis ao Google Flow, o que a página exige — veja [Início rápido](#-início-rápido).

Detalhes completos: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Preços

A VEO Automation é **freemium**:

- **Gratuito** — uma cota diária de geração que é renovada todos os dias. Ótimo para experimentar e para uso leve.
- **Pro** — cota maior ou ilimitada para usuários avançados que rodam grandes lotes.

Faça login dentro do painel lateral para ver sua cota atual. Gerencie seu plano em [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Links

- **Instalar:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=pt-BR)
- **Site:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Aviso legal: VEO Automation é um projeto independente e **não** é afiliado, endossado nem conectado ao Google ou à equipe do Google Flow. "VEO", "Nano Banana", "Google Flow" e "Google" são marcas registradas da Google LLC. O uso desta ferramenta está sujeito aos termos de serviço do Google._

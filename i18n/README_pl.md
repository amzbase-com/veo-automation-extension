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

[![Zainstaluj z Chrome Web Store](https://img.shields.io/badge/⬇_Zainstaluj-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=pl)
[![Strona internetowa](https://img.shields.io/badge/🌐_Strona-Odwiedź-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — wsadowa automatyzacja Google Flow dla wideo VEO 3 i obrazów Nano Banana

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** to rozszerzenie do Chrome, które zamienia [Google Flow](https://labs.google/fx/tools/flow) w studio generowania wsadowego. Ustaw w kolejce setki promptów, generuj masowo wideo **VEO 3** i obrazy **Nano Banana** oraz automatycznie pobieraj każdy wynik — koniec z pilnowaniem jednego promptu na raz.

**Słowa kluczowe, które obejmuje ten przewodnik:** automatyzacja Google Flow · automatyzacja VEO · generowanie wsadowe VEO 3 · wsadowy generator obrazów Nano Banana · masowy generator wideo AI · automatyczne pobieranie wideo VEO · rozszerzenie do Chrome dla Google Flow.

---

## 📑 Spis treści

- [Dlaczego VEO Automation](#-dlaczego-veo-automation)
- [Najważniejsze funkcje](#-najważniejsze-funkcje)
- [Instalacja](#-instalacja)
- [Szybki start](#-szybki-start)
- [Tryby generowania](#-tryby-generowania)
- [Opis ustawień](#️-opis-ustawień)
- [Wskazówki i najlepsze praktyki](#-wskazówki-i-najlepsze-praktyki)
- [Rozwiązywanie problemów](#-rozwiązywanie-problemów)
- [FAQ](#-faq)
- [Prywatność i uprawnienia](#-prywatność-i-uprawnienia)
- [Cennik](#-cennik)

---

## 🚀 Dlaczego VEO Automation

Google Flow jest potężny, ale oficjalny interfejs zmusza Cię do uruchamiania **jednego promptu na raz** i pobierania **jednego pliku na raz**. Jeśli tworzysz treści na dużą skalę — krótkie wideo, kreacje marketingowe, storyboardy, zdjęcia produktów — ta ręczna pętla staje się wąskim gardłem.

VEO Automation ją usuwa:

- **Wklej listę i odejdź.** Wrzuć dziesiątki lub setki promptów, a rozszerzenie przetworzy je po kolei, z ponawianiem prób, podczas gdy Ty zajmujesz się czymś innym.
- **Wideo VEO 3 *oraz* obrazy Nano Banana w jednym narzędziu.** Większość automatyzacji dotyka tylko wideo. To rozszerzenie przetwarza wsadowo zarówno modele wideo Google Flow, jak i model obrazów Nano Banana — z jednego panelu bocznego.
- **Pliki trafiają na dysk automatycznie.** Każde gotowe wideo i obraz jest zmieniane nazwą i zapisywane w folderze dla danego projektu — koniec z maratonem klikania prawym przyciskiem i zapisywania.

Jeśli szukałeś *narzędzia wsadowego do Google Flow*, *masowego generatora VEO 3* lub sposobu na *automatyczne pobieranie obrazów Nano Banana*, to narzędzie jest stworzone dokładnie do tego.

---

## ✨ Najważniejsze funkcje

| Funkcja | Co robi |
| --- | --- |
| 🚀 **Kolejka wsadowa** | Dodaj nieograniczoną liczbę promptów do listy oczekujących; zadania wykonują się jedno po drugim, automatycznie. |
| 📝 **Tekst-na-wideo (VEO 3)** | Wklej prompty lub prześlij plik `.txt` z setkami wierszy, aby masowo produkować wideo. |
| 🖼️ **Obraz-na-wideo (VEO 3)** | Ożyw nieruchome obrazy dzięki sterowaniu klatką początkową / końcową. |
| 🎨 **Tekst-na-obraz (Nano Banana)** | Generuj obrazy z opisów tekstowych w trybie wsadowym. |
| 🔄 **Obraz-na-obraz (Nano Banana)** | Przekształcaj lub edytuj obrazy referencyjne na dużą skalę. |
| 💾 **Automatyczne pobieranie** | Zapisuje gotowe wideo i obrazy na Twoim komputerze natychmiast, uporządkowane według folderu projektu. |
| 🔁 **Automatyczne ponawianie** | Zakłócenie sieci lub „creation failed” po stronie Google? Rozszerzenie czeka i ponawia próbę automatycznie. |
| 🔗 **Łączenie klipów (concat)** | Sklejaj 8-sekundowe segmenty w dłuższe, ciągłe wideo. |
| ⚙️ **Głęboka personalizacja** | Wybierz model, proporcje obrazu (16:9 / 9:16 / 1:1), liczbę wyników na prompt (1–4), współbieżność i opóźnienie między promptami. |
| 🌍 **7 języków** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 📥 Instalacja

### Chrome Web Store (zalecane)

1. Otwórz [**wpis VEO Automation**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=pl) w Chrome Web Store.
2. Kliknij **Dodaj do Chrome** → **Dodaj rozszerzenie**.
3. Przypnij rozszerzenie: kliknij ikonę puzzla na pasku narzędzi Chrome, a następnie pinezkę obok **VEO Automation**, aby następnym razem mieć je w zasięgu jednego kliknięcia.

> **Kompatybilność:** Chrome 137+ (oraz przeglądarki oparte na Chromium, takie jak Edge i Brave). Rozszerzenie otwiera się jako **panel boczny** obok Google Flow.

---

## ⚡ Szybki start

1. **Otwórz Google Flow.** Przejdź na [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) i otwórz (lub utwórz) projekt. Rozszerzenie aktywuje się tylko na stronach projektów Flow.
2. **Otwórz panel boczny.** Kliknij ikonę VEO Automation. Zaloguj się, aby odblokować swój dzienny limit.
3. **Wybierz tryb.** Wybierz jeden z pięciu trybów generowania (poniżej).
4. **Dodaj swoje prompty.** Wpisz je lub prześlij plik `.txt`.
5. **Kliknij Uruchom.** Obserwuj, jak kolejka przetwarza każde zadanie, ponawia próby przy błędach i automatycznie pobiera wyniki.

> ℹ️ **Uwaga o banerze „debugowania”.** Gdy rozszerzenie działa, Chrome wyświetla u góry pasek *„… jest debugowany”*. Jest to konieczne: Google Flow akceptuje tylko prawdziwe, zaufane dane wejściowe użytkownika, więc rozszerzenie steruje stroną poprzez oficjalny interfejs debugowania Chrome. To nie jest złośliwe oprogramowanie — to cena niezawodnej automatyzacji. Nie zamykaj banera, gdy partia jest w toku.

---

## 🎛️ Tryby generowania

### 1. Tekst-na-wideo — VEO 3

Masowo produkuj wideo bezpośrednio z tekstu.

1. Wybierz **Tekst-na-wideo**.
2. Wprowadź prompty w polu (oddziel każdy prompt **pustym wierszem**) **lub** kliknij **Prześlij .txt**, aby zaimportować listę promptów.
3. Ustaw czas trwania (pojedynczy 8-sekundowy klip lub **Concat** dla dłuższych, połączonych wideo).
4. Kliknij **Uruchom**.

**Przykładowa lista promptów:**

```
A lone lighthouse on a cliff at golden hour, waves crashing below, slow cinematic dolly-in.

A neon-lit Tokyo alley in the rain, reflections on wet asphalt, steam rising, handheld feel.

Aerial shot gliding over autumn forest, low morning fog between the trees, warm light.
```

### 2. Obraz-na-wideo — VEO 3

Ożyw nieruchome klatki.

1. Wybierz **Obraz-na-wideo**.
2. Kliknij **Wybierz obrazy** (obsługiwany jest wybór wielokrotny) i przeciągaj, aby zmienić kolejność według nazwy, daty lub własnego porządku.
3. Napisz prompt dla każdego obrazu (oddzielony pustym wierszem).
4. Wybierz czas trwania, a następnie **Uruchom**.

> **Wskazówka:** Użyj klatki początkowej + klatki końcowej, aby kontrolować, jak ruch się rozpoczyna i kończy. Skonfiguruj 1–2 obrazy na prompt w Ustawieniach.

### 3. Tekst-na-obraz — Nano Banana

Generuj obrazy z opisów, w trybie wsadowym.

1. Wybierz **Tekst-na-obraz**.
2. Wprowadź szczegółowe prompty obrazów (oddzielone pustym wierszem).
3. Ustaw proporcje obrazu i jakość obrazu w Ustawieniach.
4. **Uruchom** — każdy obraz pobiera się automatycznie w wybranej przez Ciebie rozdzielczości (1K / 2K / 4K).

### 4. Obraz-na-obraz — Nano Banana

Edytuj lub zmieniaj styl obrazów referencyjnych na dużą skalę.

1. Wybierz **Obraz-na-obraz**.
2. Prześlij obrazy źródłowe.
3. Napisz prompty przekształcające (np. *„ta sama postać, strój cyberpunkowy, dach o nocy”*).
4. **Uruchom**, aby wygenerować warianty na podstawie Twoich referencji.

> **Automatyczne dopasowywanie postaci po nazwie pliku (opcjonalnie):** nazwij swoje referencje `dog.png`, `cat.png`, `duck.png`. Prompt, który wspomina *„dog playing with cat”*, automatycznie wciąga `dog.png` i `cat.png`. Idealne do zachowania spójności postaci w całej serii.

### 5. Zarządzanie kolejką

- Zobacz każde oczekujące zadanie w **Kolejce promptów**.
- **Usuwaj** zadania, których już nie potrzebujesz, lub **zatrzymaj** uruchomioną partię.
- Śledź postęp w czasie rzeczywistym dla każdego promptu.

---

## ⚙️ Opis ustawień

Otwórz kartę **Ustawienia**, aby dostroić zachowanie.

**Ogólne**
- **Tryb domyślny** — automatycznie wybierany za każdym razem, gdy otwierasz panel.
- **Domyślne proporcje obrazu** — 16:9, 9:16 lub 1:1.
- **Wyniki na prompt** — 1–4 wideo/obrazy na prompt.
- **Równoczesne prompty** — uruchamiaj 1–6 promptów jednocześnie.
- **Opóźnienie promptu** — odczekaj 0–300 s między promptami, aby zmniejszyć obciążenie serwera.

**Modele**
- **Model wideo** — wybierz swój model VEO (np. VEO 3 / VEO 3 Fast).
- **Model obrazu** — Nano Banana dla tekst-na-obraz i obraz-na-obraz.

**Pobieranie**
- **Jakość wideo** — 720p, 1080p lub wyłączone.
- **Jakość obrazu** — 1K, 2K, 4K lub wyłączone.
- Pliki zapisują się w folderze Pobrane przeglądarki Chrome, jeden podfolder na projekt.

**Zaawansowane**
- **Maksymalna liczba ponowień** — 1–20 prób w razie niepowodzenia.
- **Domyślna klatka wideo** — 8 s lub Concat.
- **Maks. liczba obrazów na prompt** — ustawiana dla każdego trybu.
- **Język** — przełączaj interfejs między 7 językami.

---

## 💡 Wskazówki i najlepsze praktyki

**Pisanie promptów**
- Bądź konkretny co do tematu, stylu, ruchu kamery i oświetlenia.
- Prompty po angielsku zazwyczaj są najbardziej niezawodne w Google Flow.
- Oddzielaj prompty pojedynczym pustym wierszem.

**Przepustowość a stabilność**
- Poza godzinami szczytu: ~3 równoczesne prompty działają dobrze.
- W godzinach szczytu: zmniejsz do 2 i zwiększ opóźnienie do ~30 s — mniej błędów „creation failed”.
- Większa współbieżność = szybciej, ale mniej stabilnie; dostrój wedle uznania.

**Zarządzanie zasobami**
- Nazywaj obrazy referencyjne jednoznacznie, aby automatyczne dopasowywanie działało.
- Trzymaj się PNG / JPG / GIF, najlepiej poniżej 10 MB każdy.

**Niezawodność**
- Zostaw włączone **Automatyczne ponawianie** dla nienadzorowanych partii nocnych.
- Większe opóźnienie = mniejsze obciążenie serwera = mniej niepowodzeń.

---

## 🔧 Rozwiązywanie problemów

| Objaw | Przyczyna i rozwiązanie |
| --- | --- |
| **Rozszerzenie nic nie robi** | Musisz znajdować się na stronie **projektu** Google Flow. Upewnij się, że rozszerzenie jest włączone, odśwież stronę i ponownie otwórz panel. |
| **„Cannot create video”** | Google Flow jest chwilowo przeciążony. Bez obaw — rozszerzenie czeka i ponawia próbę co ~30 s, aż zwolni się miejsce. |
| **Wideo/obrazy nie chcą się pobierać** | W Chrome: **Ustawienia → Pobrane → wyłącz** *„Pytaj, gdzie zapisać każdy plik przed pobraniem”*. Następnie ponownie sprawdź jakość pobierania w Ustawieniach. |
| **„Policy error”** | Twój prompt lub obraz naruszył zasady dotyczące treści Google. Narzędzie pomija to zadanie i automatycznie przechodzi do następnego. |
| **Generowanie ciągle zawodzi** | Sprawdź połączenie, upewnij się, że prompty są prawidłowe, zwiększ maksymalną liczbę ponowień i przejrzyj konsolę przeglądarki w poszukiwaniu wskazówek. |
| **Strona sama się oddaliła (zoom)** | To celowe — narzędzie dostosowuje powiększenie, aby precyzyjnie lokalizować przyciski. Nie zmieniaj powiększenia ręcznie, gdy partia jest w toku. |
| **Baner „Being debugged” nie znika** | Tak ma być podczas działania (patrz Szybki start). Znika, gdy partia się zakończy lub gdy ją zatrzymasz. |

---

## ❓ FAQ

**Czy VEO Automation jest powiązane z Google?**
Nie. To niezależne narzędzie firmy trzeciej, które automatyzuje publiczną aplikację internetową Google Flow. Nie jest powiązane z Google, nie jest przez Google wspierane ani z nim połączone.

**Czym jest Nano Banana?**
Nano Banana to model obrazów dostępny poprzez Google Flow. VEO Automation pozwala Ci wsadowo generować i automatycznie pobierać obrazy Nano Banana wraz z Twoimi wideo VEO 3 — z tej samej kolejki.

**Czy naprawdę mogę wygenerować setki wideo naraz?**
Tak. Prześlij plik `.txt` z promptami (lub wklej długą listę), a kolejka przetworzy je jeden po drugim z automatycznym ponawianiem prób. Praktyczna przepustowość zależy od obciążenia Google Flow oraz Twoich ustawień współbieżności/opóźnienia.

**Czy działa to dla pionowego wideo w krótkiej formie?**
Tak — ustaw proporcje obrazu na **9:16** dla TikTok / Reels / Shorts, **16:9** dla YouTube lub **1:1** dla formatu kwadratowego.

**Gdzie trafiają moje pliki?**
Do folderu Pobrane w Chrome, uporządkowane w jeden podfolder na projekt, automatycznie zmieniane nazwą, aby łatwo je było sortować.

**Czy potrzebuję klucza API?**
Nie. Rozszerzenie steruje Twoją własną zalogowaną sesją Google Flow w przeglądarce — nie wymaga osobnego klucza API ani konta dewelopera.

**Czy moje dane są gdziekolwiek wysyłane?**
Twoje prompty, obrazy i wideo są przetwarzane w Twojej przeglądarce w Google Flow. Rozszerzenie przechowuje ustawienia lokalnie. Zobacz [Prywatność i uprawnienia](#-prywatność-i-uprawnienia).

**Które przeglądarki są obsługiwane?**
Chrome 137+ oraz przeglądarki oparte na Chromium (Edge, Brave). Wymagany jest panel boczny.

---

## 🔒 Prywatność i uprawnienia

- **Działa w Twojej przeglądarce.** Automatyzacja odbywa się w Twojej własnej sesji Google Flow.
- **Minimum danych.** Ustawienia są przechowywane w pamięci lokalnej Chrome. Rozszerzenie nie sprzedaje ani nie pozyskuje Twoich treści twórczych.
- **Ograniczone uprawnienia.** Dostęp do hostów jest ograniczony do `labs.google/*` (w celu automatyzacji Flow) oraz własnego zaplecza rozszerzenia (do logowania i limitu).
- **Uprawnienie debugera** jest używane wyłącznie do wysyłania zaufanych zdarzeń wejściowych do Google Flow, czego wymaga strona — zobacz [Szybki start](#-szybki-start).

Pełne szczegóły: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 Cennik

VEO Automation działa w modelu **freemium**:

- **Bezpłatny** — dzienny limit generowania, który resetuje się każdego dnia. Świetny do wypróbowania i lekkiego użytku.
- **Pro** — wyższy lub nieograniczony limit dla zaawansowanych użytkowników uruchamiających duże partie.

Zaloguj się w panelu bocznym, aby zobaczyć swój aktualny limit. Zarządzaj swoim planem na [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension).

---

## 🌐 Linki

- **Instalacja:** [Chrome Web Store](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=pl)
- **Strona internetowa:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_Zastrzeżenie: VEO Automation jest niezależnym projektem i **nie** jest powiązany z Google ani zespołem Google Flow, nie jest przez nich wspierany ani z nimi połączony. „VEO”, „Nano Banana”, „Google Flow” i „Google” są znakami towarowymi Google LLC. Korzystanie z tego narzędzia podlega warunkom korzystania z usług Google._

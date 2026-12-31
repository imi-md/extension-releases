<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md Archiwizator AI Markdown i Cytowań</h1>
  <p><strong>Archiwizuj czaty Gemini, ChatGPT, Claude i Perplexity z cytowaniami i otwieraj lokalne pliki Markdown offline ze wzorami i PDF.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <strong>Polski</strong>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Najnowsze wydanie (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">Bezpieczeństwo i uprawnienia</a> ·
    <a href="https://imi.md/extension?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl">Oficjalna strona</a> ·
    <a href="https://imi.md/local?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl">Obszar Web bez konta (/local)</a>
  </p>
</div>

![imi.md Archiwizator AI Markdown i Cytowań](../assets/pl/promo-marquee-1400x560.png)

---

## Oficjalne repozytorium wydań offline i weryfikacji SHA-256

To repozytorium udostępnia zweryfikowane kryptograficznie pakiety produkcyjne Manifest V3 rozszerzenia **imi.md Archiwizator AI Markdown i Cytowań** (identyczne bajt po bajcie z wydaniami w Chrome Web Store i Microsoft Edge Add-ons: 20 wbudowanych czcionek KaTeX, izolowana piaskownica Mermaid, zero zdalnego kodu i zewnętrznych CDN). Zgodne z **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi** oraz **Chromium 114+**.

---

## 1. Pobieranie i weryfikacja SHA-256 (`v0.2.1` — 2026-12-31)

| Plik wydania | Bezpośrednie pobieranie | Rozmiar | Suma SHA-256 / Przeznaczenie |
| :--- | :--- | :--- | :--- |
| **Produkcyjny pakiet ZIP z wersją *(Zalecany)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Stabilny URL najnowszego ZIP *(dla skryptów)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Sumy kontrolne GNU SHA-256** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Metadane JSON do odczytu maszynowego** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Jedno polecenie w terminalu: pobierz, sprawdź SHA-256 i rozpakuj

**macOS / Linux:**

```bash
mkdir -p ~/Extensions && cd ~/Extensions && \
curl -fsSLO https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip && \
curl -fsSLO https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt && \
grep "imi-md-chrome-extension-v0.2.1.zip" SHA256SUMS.txt | shasum -a 256 -c - && \
rm -rf ~/Extensions/imi-md && mkdir -p ~/Extensions/imi-md && \
unzip -q imi-md-chrome-extension-v0.2.1.zip -d ~/Extensions/imi-md
```

**Windows PowerShell:**

```powershell
$Expected = "9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012"
$Actual = (Get-FileHash .\imi-md-chrome-extension-v0.2.1.zip -Algorithm SHA256).Hash.ToLower()
if ($Actual -eq $Expected) { Write-Host "SHA-256 OK: $Actual" -ForegroundColor Green } else { throw "SHA-256 Mismatch!" }
Expand-Archive -Path .\imi-md-chrome-extension-v0.2.1.zip -DestinationPath "$HOME\Extensions\imi-md" -Force
```

---

## 2. Ilustrowana instrukcja instalacji offline (Chrome / Edge)

![Step 1](../assets/pl/tutorial-step1-install.png)

1. **Rozpakuj do stałego folderu**: Wypakuj `imi-md-chrome-extension-v0.2.1.zip` do trwałego katalogu (np. `~/Extensions/imi-md`) z plikiem `manifest.json` bezpośrednio w środku (**nie usuwaj tego folderu po instalacji**).
2. **Włącz Tryb dewelopera**: Otwórz `chrome://extensions` (lub `edge://extensions`) i włącz w prawym górnym rogu **„Tryb dewelopera”**.
3. **Kliknij „Załaduj rozpakowane”**: Wybierz wypakowany katalog `imi-md` i przypnij ikonę **imi.md** do paska narzędzi.

> **Aktualizacja bez utraty danych**: Aby zaktualizować rozszerzenie z zachowaniem lokalnej biblioteki, ustawień i połączonego konta, wypakuj i nadpisz pliki nowej wersji w **tym samym folderze** (`~/Extensions/imi-md`), a następnie kliknij **Odśwież (`↻`)** na karcie `chrome://extensions`.

---

## 3. Włącz lokalne renderowanie `file://` Markdown w 100% offline (`0` połączeń sieciowych)

![Step 2](../assets/pl/tutorial-step2-file-urls.png)

1. Na stronie `chrome://extensions` (lub `edge://extensions`) kliknij **„Szczegóły”** przy karcie **imi.md**.
2. Włącz przełącznik **„Zezwalaj na dostęp do adresów URL plików”**.
3. Otwórz lub przeciągnij dowolny lokalny plik `.md` lub `.mdx` do przeglądarki (`file:///sciezka/notatka.md`): **100% działania offline** z wbudowanymi wzorami KaTeX, izolowanymi diagramami Mermaid, interaktywnym spisem treści, bezkonfliktowym przełącznikiem czytników oraz wydrukiem wektorowego PDF z zakładkami.

---

## 4. Szczegółowe możliwości i zrzuty ekranu

| Lokalny czytnik Markdown działający w 100% offline | Archiwizacja rozmów AI (4 platformy) i cytowania akademickie |
| :---: | :---: |
| ![Lokalny czytnik Markdown działający w 100% offline](../assets/pl/screenshot-2-local-markdown.png) | ![Archiwizacja rozmów AI (4 platformy) i cytowania akademickie](../assets/pl/screenshot-3-ai-capture.png) |

| Panel sterowania popup (12 wbudowanych języków) | Wieloplatformowa zbiorcza synchronizacja historii |
| :---: | :---: |
| ![Panel sterowania popup (12 wbudowanych języków)](../assets/pl/screenshot-4-popup.png) | ![Wieloplatformowa zbiorcza synchronizacja historii](../assets/pl/screenshot-5-batch-sync.png) |

imi.md Archiwizator AI Markdown i Cytowań łączy dwa kluczowe narzędzia w jednym lekkim rozszerzeniu: archiwizację jednym kliknięciem z Gemini, ChatGPT, Claude i Perplexity oraz czytnik offline dla lokalnych plików Markdown na komputerze.

### ARCHIWIZACJA ROZMÓW Z AI

- Elastyczne zapisywanie: zachowaj jednym kliknięciem pojedynczą odpowiedź, cały wątek, zaznaczone wiadomości, raporty Deep Research lub dokumenty z panelu bocznego (takie jak Artifacts, Canvas i Pages).
- Czyste formatowanie: zachowuje nagłówki, bloki kodu, tabele, wzory matematyczne, diagramy Mermaid, ilustracje wektorowe, wygenerowane obrazy oraz numerowane przypisy bez psucia układu.
- Automatyczne śledzenie wątku: włącz śledzenie na żywo dla aktywnej rozmowy, aby nowe odpowiedzi automatycznie aktualizowały tę samą zarchiwizowaną notatkę.
- Zbiorcza synchronizacja historii: skanuj, filtruj i przyrostowo archiwizuj wcześniejsze rozmowy AI z podglądem postępu oraz funkcją pauzy i wznawiania.
- Akademickie linki do cytowań: twórz trwałe linki do odczytu z gotowymi cytowaniami APA, MLA, Chicago i BibTeX oraz weryfikowalnym skrótem SHA-256.
- Ochrona prywatności przed udostępnieniem: domyślnie ukrywa oryginalne prompty i bloki rozumowania w publicznych linkach oraz lokalnie sprawdza treść pod kątem przypadkowych kluczy API lub poufnych danych.

### LOKALNY CZYTNIK MARKDOWN OFFLINE

- Otwieraj lokalne pliki w Chrome: włącz opcję „Zezwalaj na dostęp do adresów URL plików” w szczegółach rozszerzenia, aby czytać lokalne pliki Markdown offline z przejrzystą typografią akademicką, wyborem kroju szeryfowego lub bezszeryfowego oraz motywem jasnym lub ciemnym.
- Wbudowane wzory i diagramy offline: wyświetla równania przy użyciu wbudowanych czcionek i renderuje diagramy Mermaid offline w odizolowanym widoku bez żadnych połączeń zewnętrznych.
- Wygodne narzędzia do czytania: podsumowanie metadanych, interaktywny spis treści, linki zwrotne między notatkami, podgląd obrazów w oknie lightbox, eksport tabel oraz wydruk wektorowego PDF z klikalnymi zakładkami.
- Bezkonfliktowa współpraca z innymi czytnikami: jeśli korzystasz już z innego rozszerzenia Markdown, możesz w dowolnym momencie wygodnie przełączać preferowany widok.
- Lokalna synchronizacja na urządzeniu: zapisuj pliki w lokalnej bibliotece przeglądarki, aby były zsynchronizowane z imi.md/local na tym samym urządzeniu bez wysyłania danych na serwer. Wysyłka do zaszyfrowanego skarbca w chmurze następuje wyłącznie na Twoje wyraźne polecenie.
- 12 wbudowanych języków: przełączaj się swobodnie między polskim, angielskim, niemieckim, francuskim, hiszpańskim, włoskim, portugalskim, niderlandzkim, chińskim (uproszczonym i tradycyjnym), japońskim i koreańskim.

### CO NOWEGO W WERSJI 0.2.1

- Dodano 7 nowych języków europejskich – łącznie dostępnych jest 12 języków interfejsu.
- Przebudowano wieloplatformową synchronizację zbiorczą dla większej szybkości, niezależnych ustawień platform i pewniejszego wznawiania.
- Wzmocniono izolację pamięci lokalnej i dodano w oknie popup przełącznik pozwalający w każdej chwili wyłączyć opcjonalne anonimowe statystyki użycia.

### PRYWATNOŚĆ I KONTROLA

Rozszerzenie nigdy nie odczytuje rozmów w tle i nigdy nie wysyła automatycznie lokalnych plików. Opcjonalne anonimowe statystyki nie zawierają danych osobowych ani treści dokumentów i można je wyłączyć w dowolnym momencie w oknie popup.

### Strona internetowa: https://imi.md/extension

### Pomoc i FAQ: https://imi.md/faq

### Polityka prywatności: https://imi.md/privacy

### Kontakt: support@imi.md

---

## 5. Ekosystem czystego tekstu, prywatność i wsparcie

`imi.md` odrzuca zamknięte formaty JSON: wszystkie notatki pozostają standardowymi plikami `.md`, współpracującymi z lokalnym obszarem OPFS bez rejestracji (`imi.md/local`) oraz szyfrowanym skarbcem `rclone` WebDAV.

- **Web & Extension Overview**: [https://imi.md/extension?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl](https://imi.md/extension?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl](https://imi.md/local?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl](https://imi.md/docs?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl](https://imi.md/security?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl](https://imi.md/faq?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl) · [https://imi.md/privacy?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl](https://imi.md/privacy?lang=pl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pl)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md AI Markdown- & Zitat-Archivierer</h1>
  <p><strong>Archiviere Gemini-, ChatGPT-, Claude- & Perplexity-Chats mit Zitaten und öffne lokale Markdown-Dateien offline mit Mathe & PDF.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <strong>Deutsch</strong><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Neuestes Release (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">Sicherheit & Berechtigungen</a> ·
    <a href="https://imi.md/extension?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de">Offizielle Website</a> ·
    <a href="https://imi.md/local?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de">Web-Workbench ohne Konto (/local)</a>
  </p>
</div>

![imi.md AI Markdown- & Zitat-Archivierer](../assets/de/promo-marquee-1400x560.png)

---

## Offizielles Offline-Release- & SHA-256-Verifizierungs-Repository

Dieses Repository verteilt kryptografisch geprüfte Manifest-V3-Produktionspakete von **imi.md AI Markdown- & Zitat-Archivierer** (byte-identisch mit Chrome Web Store und Microsoft Edge Add-ons: 20 lokale KaTeX-Schriften, isolierte Mermaid-Sandbox, kein Remote-Code, keine externen CDNs). Kompatibel mit **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi** und **Chromium 114+**.

---

## 1. Download & SHA-256-Prüfung (`v0.2.1` — 2026-12-31)

| Release-Datei | Direkt-Download | Größe | SHA-256-Prüfsumme / Zweck |
| :--- | :--- | :--- | :--- |
| **Versioniertes Produktions-ZIP *(Empfohlen)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Stabile Latest-ZIP-URL *(für Skripte)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **GNU SHA-256-Prüfsummen** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Maschinenlesbare Metadaten** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Terminal-Einzeiler: Download, SHA-256-Prüfung & Entpacken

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

## 2. Bebilderte Offline-Installationsanleitung (Chrome / Edge)

![Step 1](../assets/de/tutorial-step1-install.png)

1. **In dauerhaften Ordner entpacken**: Entpacke `imi-md-chrome-extension-v0.2.1.zip` in ein festes Verzeichnis (z. B. `~/Extensions/imi-md`), sodass `manifest.json` direkt darin liegt (**den Ordner nach der Installation nicht löschen**).
2. **Entwicklermodus aktivieren**: Öffne `chrome://extensions` (bzw. `edge://extensions`) und schalte oben rechts **„Entwicklermodus“** ein.
3. **„Entpackte Erweiterung laden“ klicken**: Wähle den entpackten `imi-md`-Ordner aus und hefte das **imi.md**-Symbol an deine Symbolleiste an.

> **Updates ohne Datenverlust**: Bei einem Update die neuen ZIP-Dateien einfach in **denselben Ordner** (`~/Extensions/imi-md`) überschreiben und unter `chrome://extensions` auf **Neu laden (`↻`)** klicken – deine lokale Offline-Bibliothek, Einstellungen und dein verbundenes Token bleiben vollständig erhalten.

---

## 3. Lokales `file://` Offline-Markdown-Rendering aktivieren (`0` Netzwerkanfragen)

![Step 2](../assets/de/tutorial-step2-file-urls.png)

1. Klicke unter `chrome://extensions` (oder `edge://extensions`) bei **imi.md** auf **„Details“**.
2. Aktiviere den Schalter **„Zugriff auf Datei-URLs zulassen“**.
3. Öffne beliebige lokale `.md`- oder `.mdx`-Dateien direkt im Browser (`file:///pfad/zur/notiz.md`): **100 % Offline-Rendering** mit 20 integrierten KaTeX-Schriften, isolierter Mermaid-Sandbox, interaktivem Inhaltsverzeichnis, friedlicher Viewer-Koexistenz und Vektor-PDF-Druck mit klickbaren Lesezeichen.

---

## 4. Funktionsübersicht & Screenshots

| Offline-Reader für lokale Markdown-Dateien | KI-Archivierung (4 Plattformen) & Akademische Zitate |
| :---: | :---: |
| ![Offline-Reader für lokale Markdown-Dateien](../assets/de/screenshot-2-local-markdown.png) | ![KI-Archivierung (4 Plattformen) & Akademische Zitate](../assets/de/screenshot-3-ai-capture.png) |

| Symbolleisten-Popup (12 integrierte Sprachen) | Plattformübergreifende Stapelsynchronisierung |
| :---: | :---: |
| ![Symbolleisten-Popup (12 integrierte Sprachen)](../assets/de/screenshot-4-popup.png) | ![Plattformübergreifende Stapelsynchronisierung](../assets/de/screenshot-5-batch-sync.png) |

imi.md AI Markdown- & Zitat-Archivierer vereint zwei fokussierte Markdown-Workflows in einer schlanken Erweiterung: Ein-Klick-Archivierung aus Gemini, ChatGPT, Claude und Perplexity sowie einen Offline-Reader für lokale Markdown-Dateien auf deinem Computer.

### KI-GESPRÄCHE ZUVERLÄSSIG ARCHIVIEREN

- Flexibles Speichern: Sichere einzelne Antworten, ganze Verläufe, ausgewählte Nachrichten, Deep-Research-Berichte oder Seitenpanel-Dokumente (wie Artifacts, Canvas und Pages) mit einem Klick.
- Saubere Formatierung: Behält Überschriften, Codeblöcke, Tabellen, mathematische Formeln, Mermaid-Diagramme, Vektorgrafiken, generierte Bilder und nummerierte Quellenangaben unverfälscht bei.
- Automatisches Thread-Folgen: Aktiviere die Live-Verfolgung für laufende Gespräche, damit neue Antworten automatisch dieselbe archivierte Notiz aktualisieren.
- Stapelsynchronisierung: Durchsuche, filtere und sichere ältere KI-Gespräche inkrementell mit Live-Fortschritt sowie Pause- und Fortsetzen-Steuerung.
- Akademische Zitat-Links: Erstelle dauerhafte Leselinks mit kopierfertigen APA-, MLA-, Chicago- und BibTeX-Zitaten samt überprüfbarem SHA-256-Inhaltsfingerabdruck.
- Datenschutz vor dem Teilen: Schwärzt deine ursprünglichen Prompts und Gedankengänge bei öffentlichen Links standardmäßig und prüft lokal auf versehentlich enthaltene API-Schlüssel oder Zugangsdaten.

### OFFLINE-READER FÜR LOKALE MARKDOWN-DATEIEN

- Lokale Dateien direkt in Chrome öffnen: Aktiviere in den Chrome-Erweiterungsdetails „Zugriff auf Datei-URLs zulassen“, um lokale Markdown-Dateien mit klarer akademischer Typografie, Serif-/Sans-Serif-Schrift und hellem oder dunklem Design offline zu lesen.
- Integrierte Offline-Mathematik und Diagramme: Rendert mathematische Formeln mit mitgelieferten Schriftarten und Mermaid-Diagramme offline in einer isolierten Ansicht ohne externe Netzwerkanfragen.
- Durchdachte Lesewerkzeuge: Bietet Frontmatter-Zusammenfassung, interaktives Inhaltsverzeichnis, Notiz-Backlinks, Bild-Lightbox, Tabellenexport und sauberen Vektor-PDF-Druck mit klickbaren Lesezeichen.
- Friedliche Koexistenz: Falls du bereits einen anderen Markdown-Viewer nutzt, kannst du jederzeit konfliktfrei zwischen den Ansichten wechseln.
- Geräteinterne Synchronisierung: Lokale Dateien bleiben in deiner Offline-Bibliothek und synchronisieren sich ohne Server-Upload direkt mit imi.md/local auf demselben Gerät. Ein Cloud-Upload erfolgt erst, wenn du ihn ausdrücklich startest.
- 12 Sprachen integriert: Jederzeit frei wählbar zwischen Deutsch, Englisch, Französisch, Spanisch, Italienisch, Portugiesisch, Niederländisch, Polnisch, Chinesisch (Kurz- und Langzeichen), Japanisch und Koreanisch.

### NEU IN VERSION 0.2.1

- Erweiterung auf 12 Sprachen durch 7 neue europäische Übersetzungen.
- Überarbeiteter plattformübergreifender Batch-Sync mit höherer Geschwindigkeit, isolierten Plattformeinstellungen und stabilerer Wiederaufnahme.
- Verstärkte lokale Speicherisolation, sicherere Vorschaugrenzen und ein Popup-Schalter zum jederzeitigen Deaktivieren optionaler anonymer Nutzungsstatistiken.

### DATENSCHUTZ & KONTROLLE

Die Erweiterung liest niemals heimlich KI-Gespräche im Hintergrund aus und lädt lokale Dateien niemals automatisch hoch. Optionale anonyme Nutzungsstatistiken enthalten weder personenbezogene Daten noch Dokumentinhalte und lassen sich jederzeit im Popup deaktivieren.

### Website: https://imi.md/extension

### Hilfe & FAQ: https://imi.md/faq

### Datenschutz: https://imi.md/privacy

### Kontakt: support@imi.md

---

## 5. Reintext-Ökosystem, Datenschutz & Support

`imi.md` verzichtet auf proprietären JSON-Lock-in: Alle Notizen bleiben reine `.md`-Dateien und arbeiten nahtlos mit unserer registrierungsfreien Browser-OPFS-Workbench (`imi.md/local`) sowie dem verschlüsselten `rclone`-WebDAV-Tresor zusammen.

- **Web & Extension Overview**: [https://imi.md/extension?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de](https://imi.md/extension?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de](https://imi.md/local?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de](https://imi.md/docs?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de](https://imi.md/security?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de](https://imi.md/faq?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de) · [https://imi.md/privacy?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de](https://imi.md/privacy?lang=de&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_de)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md AI Markdown- & Citatie-archiveerder</h1>
  <p><strong>Archiveer Gemini-, ChatGPT-, Claude- en Perplexity-chats met bronnen en open lokale Markdown offline met formules en PDF.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <strong>Nederlands</strong> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Nieuwste release (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">Beveiliging & machtigingen</a> ·
    <a href="https://imi.md/extension?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl">Officiële website</a> ·
    <a href="https://imi.md/local?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl">Web-werkruimte zonder account (/local)</a>
  </p>
</div>

![imi.md AI Markdown- & Citatie-archiveerder](../assets/nl/promo-marquee-1400x560.png)

---

## Officiële offline release- & SHA-256-verificatierepository

Deze repository distribueert cryptografisch geverifieerde Manifest V3-productiepakketten van **imi.md AI Markdown- & Citatie-archiveerder** (byte-voor-byte identiek aan Chrome Web Store en Microsoft Edge Add-ons: 20 meegeleverde KaTeX-lettertypen, geïsoleerde Mermaid-sandbox, geen externe code of CDN's). Compatibel met **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi** en **Chromium 114+**.

---

## 1. Downloaden & SHA-256-verificatie (`v0.2.1` — 2026-12-31)

| Releasebestand | Directe download | Grootte | SHA-256-checksum / Doel |
| :--- | :--- | :--- | :--- |
| **Productie-ZIP met versienummer *(Aanbevolen)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Stabiele Latest-ZIP-URL *(voor scripts)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **GNU SHA-256-checksums** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Machineleesbare JSON-metadata** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Terminal-oneliner: downloaden, SHA-256 controleren & uitpakken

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

## 2. Geïllustreerde offline installatiehandleiding (Chrome / Edge)

![Step 1](../assets/nl/tutorial-step1-install.png)

1. **Uitpakken naar een vaste map**: Pak `imi-md-chrome-extension-v0.2.1.zip` uit naar een permanente map (bijv. `~/Extensions/imi-md`) met `manifest.json` direct in de hoofdmap (**verwijder deze map niet na installatie**).
2. **Ontwikkelaarsmodus inschakelen**: Open `chrome://extensions` (of `edge://extensions`) en zet rechtsboven **"Ontwikkelaarsmodus"** aan.
3. **Klik op "Uitgepakte extensie laden"**: Selecteer de uitgepakte map `imi-md` en maak het **imi.md**-pictogram vast aan je werkbalk.

> **Updaten zonder gegevensverlies**: Om te updaten met behoud van je offline bibliotheek, instellingen en gekoppelde token: pak de nieuwe ZIP uit en overschrijf de bestanden in **exact dezelfde map** (`~/Extensions/imi-md`) en klik op **Opnieuw laden (`↻`)** in `chrome://extensions`.

---

## 3. Lokale `file://` Markdown-weergave 100% offline inschakelen (`0` netwerkverzoeken)

![Step 2](../assets/nl/tutorial-step2-file-urls.png)

1. Klik op `chrome://extensions` (of `edge://extensions`) bij **imi.md** op **"Details"**.
2. Zet de schakelaar **"Toegang tot bestands-URL's toestaan"** aan.
3. Open of sleep een lokaal `.md`- of `.mdx`-bestand naar je browser (`file:///pad/notitie.md`): **100% offline weergave** met KaTeX-formules, geïsoleerde Mermaid-diagrammen, interactieve inhoudsopgave, vreedzame samenwerking met andere viewers en strakke vector-PDF-export met bladwijzers.

---

## 4. Kernfuncties & schermafbeeldingen

| 100% offline lokale Markdown-reader | AI-gespreksarchivering (4 platforms) & academische citaties |
| :---: | :---: |
| ![100% offline lokale Markdown-reader](../assets/nl/screenshot-2-local-markdown.png) | ![AI-gespreksarchivering (4 platforms) & academische citaties](../assets/nl/screenshot-3-ai-capture.png) |

| Popup-bedieningspaneel (12 ingebouwde talen) | Platformoverstijgende batch-synchronisatie |
| :---: | :---: |
| ![Popup-bedieningspaneel (12 ingebouwde talen)](../assets/nl/screenshot-4-popup.png) | ![Platformoverstijgende batch-synchronisatie](../assets/nl/screenshot-5-batch-sync.png) |

imi.md AI Markdown- & Citatie-archiveerder combineert twee gerichte Markdown-workflows in één lichte extensie: met één klik archiveren vanuit Gemini, ChatGPT, Claude en Perplexity, plus een offline reader voor lokale Markdown-bestanden op je computer.

### AI-GESPREKKEN ARCHIVEREN

- Flexibel opslaan: leg met één klik een los antwoord, een volledig gesprek, geselecteerde berichten, Deep Research-rapporten of zijpaneeldocumenten (zoals Artifacts, Canvas en Pages) vast.
- Schone opmaak behouden: behoudt koppen, codeblokken, tabellen, wiskundige formules, Mermaid-diagrammen, vectorillustraties, gegenereerde afbeeldingen en genummerde bronverwijzingen zonder gebroken opmaak.
- Automatisch volgen: schakel live volgen in voor lopende gesprekken zodat nieuwe antwoorden automatisch dezelfde gearchiveerde notitie bijwerken.
- Batch-synchronisatie van geschiedenis: scan, filter en back-up eerdere AI-gesprekken incrementeel met live voortgang en pauzeer- of hervatfunctie.
- Academische citatielinks: maak permanente leeslinks met kant-en-klare APA-, MLA-, Chicago- en BibTeX-citaties plus een verifieerbare SHA-256-inhoudsvingerafdruk.
- Privacybescherming voor het delen: verbergt je oorspronkelijke prompts en redeneerblokken standaard bij openbare links en controleert lokaal op per ongeluk opgenomen API-sleutels of inloggegevens.

### OFFLINE LOKALE MARKDOWN-READER

- Lokale bestanden direct openen in Chrome: schakel "Toegang tot bestands-URL's toestaan" in bij de extensiedetails om lokale Markdown-bestanden offline te lezen met heldere academische typografie, serif- of sans-serif-lettertypen en licht of donker thema.
- Ingebouwde offline wiskunde en diagrammen: toont wiskundige formules met meegeleverde lettertypen en rendert Mermaid-diagrammen offline in een geïsoleerde weergave zonder externe netwerkverzoeken.
- Doelgerichte leeshulpmiddelen: met frontmatter-overzicht, interactieve inhoudsopgave, backlinks tussen notities, afbeeldingslightbox, tabelexport en strakke vector-PDF-afdrukken met klikbare bladwijzers.
- Vreedzame samenwerking met andere viewers: gebruik je al een andere Markdown-viewer? Schakel op elk moment zonder conflicten tussen beide weergaven.
- Lokale synchronisatie op het apparaat: sla bestanden op in je offline browserbibliotheek om ze zonder serverupload gesynchroniseerd te houden met imi.md/local op hetzelfde apparaat. Uploaden naar je versleutelde cloudkluis gebeurt alleen als je daar bewust voor kiest.
- 12 ingebouwde talen: wissel altijd tussen Nederlands, Engels, Duits, Frans, Spaans, Italiaans, Portugees, Pools, Vereenvoudigd en Traditioneel Chinees, Japans en Koreaans.

### NIEUW IN VERSIE 0.2.1

- Uitgebreid naar 12 talen met 7 nieuwe Europese vertalingen.
- Verbeterde platformoverstijgende batch-synchronisatie met hogere snelheid, gescheiden platforminstellingen en stabieler herstel.
- Versterkte isolatie van lokale opslag en een nieuwe schakelaar in de popup om optionele anonieme gebruiksstatistieken uit te zetten.

### PRIVACY EN CONTROLE

De extensie leest nooit stiekem AI-gesprekken op de achtergrond en uploadt lokale bestanden nooit automatisch. Optionele anonieme gebruiksstatistieken bevatten geen persoonsgegevens of documentinhoud en kunnen op elk moment in de popup worden uitgeschakeld.

### Website: https://imi.md/extension

### Hulp & FAQ: https://imi.md/faq

### Privacybeleid: https://imi.md/privacy

### Contact: support@imi.md

---

## 5. Platte-tekst-ecosysteem, privacy & ondersteuning

`imi.md` voorkomt elke vorm van vendor lock-in: al je notities blijven standaard `.md`-bestanden die direct samenwerken met de lokale OPFS-werkruimte zonder registratie (`imi.md/local`) en versleutelde `rclone` WebDAV-synchronisatie.

- **Web & Extension Overview**: [https://imi.md/extension?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl](https://imi.md/extension?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl](https://imi.md/local?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl](https://imi.md/docs?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl](https://imi.md/security?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl](https://imi.md/faq?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl) · [https://imi.md/privacy?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl](https://imi.md/privacy?lang=nl&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_nl)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

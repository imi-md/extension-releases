<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md Archiviatore IA Markdown e Citazioni</h1>
  <p><strong>Archivia chat di Gemini, ChatGPT, Claude e Perplexity con citazioni e apri file Markdown locali offline con formule, grafici e PDF.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <strong>Italiano</strong> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Ultima versione (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">Sicurezza e permessi</a> ·
    <a href="https://imi.md/extension?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it">Sito ufficiale</a> ·
    <a href="https://imi.md/local?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it">Workbench Web senza account (/local)</a>
  </p>
</div>

![imi.md Archiviatore IA Markdown e Citazioni](../assets/it/promo-marquee-1400x560.png)

---

## Repository ufficiale di rilascio offline e verifica SHA-256

Questo repository distribuisce i pacchetti Manifest V3 di produzione verificati tramite SHA-256 di **imi.md Archiviatore IA Markdown e Citazioni** (identici byte per byte a Chrome Web Store e Microsoft Edge Add-ons: 20 font KaTeX inclusi, sandbox Mermaid isolata, zero codice remoto e zero CDN esterne). Compatibile con **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi** e **Chromium 114+**.

---

## 1. Download e verifica SHA-256 (`v0.2.1` — 2026-12-31)

| File di rilascio | Download diretto | Dimensione | Impronta SHA-256 / Scopo |
| :--- | :--- | :--- | :--- |
| **ZIP di produzione con versione *(Consigliato)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **ZIP URL stabile *(per script)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Checksum GNU SHA-256** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Metadati JSON leggibili da macchina** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Comando terminale: scarica, verifica SHA-256 ed estrai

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

## 2. Guida illustrata all’installazione offline (Chrome / Edge)

![Step 1](../assets/it/tutorial-step1-install.png)

1. **Estrai in una cartella permanente**: Estrai `imi-md-chrome-extension-v0.2.1.zip` in una directory fissa (es. `~/Extensions/imi-md`) con `manifest.json` direttamente nella radice (**non eliminare la cartella dopo l’installazione**).
2. **Attiva la Modalità sviluppatore**: Apri `chrome://extensions` (o `edge://extensions`) e attiva **«Modalità sviluppatore»**.
3. **Clicca su «Carica estensione non pacchettizzata»**: Seleziona la cartella `imi-md` estratta e fissa l’icona **imi.md** sulla barra degli strumenti.

> **Aggiornamenti senza perdita di dati**: Per aggiornare mantenendo libreria locale, preferenze e token collegato, sovrascrivi i file del nuovo ZIP nella **stessa cartella** (`~/Extensions/imi-md`) e clicca su **Ricarica (`↻`)** in `chrome://extensions`.

---

## 3. Abilita la lettura locale `file://` Markdown 100% offline (`0` richieste di rete)

![Step 2](../assets/it/tutorial-step2-file-urls.png)

1. In `chrome://extensions` (o `edge://extensions`), clicca su **«Dettagli»** nella scheda **imi.md**.
2. Attiva l’interruttore **«Consenti l’accesso agli URL dei file»**.
3. Apri o trascina qualsiasi file `.md` o `.mdx` locale nel browser (`file:///percorso/nota.md`): rendering **100% offline** con formule KaTeX, diagrammi Mermaid isolati, indice TOC, convivenza pacifica con altri lettori e stampa PDF vettoriale con segnalibri cliccabili.

---

## 4. Funzionalità principali e screenshot

| Lettore Markdown locale 100% offline | Archiviazione IA (4 piattaforme) e citazioni accademiche |
| :---: | :---: |
| ![Lettore Markdown locale 100% offline](../assets/it/screenshot-2-local-markdown.png) | ![Archiviazione IA (4 piattaforme) e citazioni accademiche](../assets/it/screenshot-3-ai-capture.png) |

| Pannello popup (12 lingue integrate) | Sincronizzazione batch multipiattaforma |
| :---: | :---: |
| ![Pannello popup (12 lingue integrate)](../assets/it/screenshot-4-popup.png) | ![Sincronizzazione batch multipiattaforma](../assets/it/screenshot-5-batch-sync.png) |

imi.md Archiviatore IA Markdown e Citazioni unisce due flussi di lavoro essenziali in un'estensione leggera: archiviazione in un clic da Gemini, ChatGPT, Claude e Perplexity, più un lettore offline per i file Markdown sul tuo computer.

### ARCHIVIA LE CONVERSAZIONI IA

- Salvataggio flessibile: acquisisci con un clic una singola risposta, un'intera conversazione, turni selezionati, report Deep Research o documenti nel pannello laterale (come Artifacts, Canvas e Pages).
- Formattazione intatta: preserva titoli, blocchi di codice, tabelle, formule matematiche, diagrammi Mermaid, grafici vettoriali, immagini generate e riferimenti numerati senza rovinare l'impaginazione.
- Aggiornamento automatico del thread: attiva il monitoraggio dal vivo su una chat in corso così le nuove risposte aggiornano automaticamente la stessa nota archiviata.
- Sincronizzazione batch della cronologia: scansiona, filtra e salva in modo incrementale le conversazioni IA precedenti con avanzamento in tempo reale, pausa e ripresa.
- Link di citazione accademica: crea link permanenti con citazioni pronte da copiare in formato APA, MLA, Chicago e BibTeX più un'impronta verificabile SHA-256.
- Protezione della privacy prima della condivisione: oscura per impostazione predefinita i prompt originali e i blocchi di ragionamento nei link pubblici, e controlla localmente l'eventuale presenza di chiavi API o credenziali.

### LETTORE MARKDOWN LOCALE OFFLINE

- Apri file locali in Chrome: attiva «Consenti l'accesso agli URL dei file» nei dettagli dell'estensione per leggere i file Markdown offline con tipografia accademica curata, font serif o sans-serif e tema chiaro o scuro.
- Matematica e diagrammi offline: visualizza formule con font inclusi e renderizza diagrammi Mermaid offline in una vista isolata senza richieste di rete esterne.
- Strumenti di lettura completi: include riepilogo dei metadati, indice interattivo, backlink tra note, lightbox per immagini, esportazione di tabelle e stampa PDF vettoriale con segnalibri cliccabili.
- Convivenza pacifica: se usi già un altro lettore Markdown, puoi passare da un visualizzatore all'altro in qualsiasi momento senza conflitti.
- Sincronizzazione locale sul dispositivo: salva i file nella libreria offline del browser per restare sincronizzato con imi.md/local sullo stesso dispositivo senza caricare nulla su server esterni. Il caricamento sul cloud crittografato avviene solo su tua scelta esplicita.
- 12 lingue integrate: passa liberamente tra italiano, inglese, tedesco, francese, spagnolo, portoghese, olandese, polacco, cinese semplificato, cinese tradizionale, giapponese e coreano.

### NOVITÀ DELLA VERSIONE 0.2.1

- Supporto esteso a 12 lingue con 7 nuove localizzazioni europee.
- Sincronizzazione batch multipiattaforma riprogettata per maggiore velocità, configurazioni isolate per piattaforma e ripresa più stabile.
- Isolamento rafforzato dello spazio locale e nuovo selettore nel popup per disattivare in ogni momento le statistiche anonime opzionali.

### PRIVACY E CONTROLLO

L'estensione non legge mai le chat in background e non carica mai automaticamente i tuoi file locali. Le statistiche d'uso anonime opzionali non contengono dati personali né contenuti dei documenti e possono essere disattivate in qualsiasi momento dal popup.

### Sito web: https://imi.md/extension

### Guida e FAQ: https://imi.md/faq

### Informativa sulla privacy: https://imi.md/privacy

### Contatto: support@imi.md

---

## 5. Ecosistema puro testo, privacy e supporto

`imi.md` rifiuta ogni lock-in proprietario: tutte le note restano file `.md` standard compatibili con lo spazio OPFS locale senza registrazione (`imi.md/local`) e il cloud WebDAV crittografato compatibile con `rclone`.

- **Web & Extension Overview**: [https://imi.md/extension?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it](https://imi.md/extension?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it](https://imi.md/local?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it](https://imi.md/docs?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it](https://imi.md/security?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it](https://imi.md/faq?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it) · [https://imi.md/privacy?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it](https://imi.md/privacy?lang=it&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_it)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

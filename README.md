<div align="center">
  <img src="./assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md AI Markdown & Citation Archiver</h1>
  <p><strong>Archive Gemini, ChatGPT, Claude & Perplexity chats with citations, and preview local .md files offline with math, diagrams & PDF.</strong></p>
  <p>
    <strong>English</strong> · <a href="./i18n/README.zh-CN.md">简体中文</a> · <a href="./i18n/README.zh-TW.md">繁體中文</a> · <a href="./i18n/README.ja.md">日本語</a> · <a href="./i18n/README.ko.md">한국어</a> · <a href="./i18n/README.de.md">Deutsch</a><br/><a href="./i18n/README.fr.md">Français</a> · <a href="./i18n/README.es.md">Español</a> · <a href="./i18n/README.it.md">Italiano</a> · <a href="./i18n/README.pt-BR.md">Português (BR)</a> · <a href="./i18n/README.pt-PT.md">Português (PT)</a> · <a href="./i18n/README.nl.md">Nederlands</a> · <a href="./i18n/README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Latest Release (<code>v0.2.1</code>)</a> ·
    <a href="./SECURITY.md">Security & Permissions</a> ·
    <a href="https://imi.md/extension?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases">Official Website</a> ·
    <a href="https://imi.md/local?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases">Try Web Workbench (/local)</a>
  </p>
</div>

![imi.md AI Markdown & Citation Archiver](./assets/en/promo-marquee-1400x560.png)

---

## Official Offline Release & SHA-256 Verification Repository

This repository distributes deterministic, cryptographically verified Manifest V3 production archives of **imi.md AI Markdown & Citation Archiver** (byte-for-byte identical to our Chrome Web Store and Microsoft Edge Add-ons submissions) for developers, researchers, and environments without direct Chrome Web Store access. Compatible with **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi**, and **Chromium 114+**.

---

## 1. Download & SHA-256 Verification (`v0.2.1` — 2026-12-31)

| Release Asset | Direct Download | Size | SHA-256 / Purpose |
| :--- | :--- | :--- | :--- |
| **Versioned Production ZIP *(Recommended)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Evergreen Latest ZIP *(Stable URL for scripts)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **GNU SHA-256 Checksums** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Machine-Readable Release Metadata** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Terminal One-Liner: Download, Verify SHA-256 & Extract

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

## 2. Illustrated Offline Installation Guide (Chrome / Edge / Brave / Arc)

![Step 1](./assets/en/tutorial-step1-install.png)

1. **Extract to a Permanent Folder**: Unzip `imi-md-chrome-extension-v0.2.1.zip` into a permanent local directory such as `~/Extensions/imi-md` (macOS/Linux) or `C:\Users\<you>\Extensions\imi-md` (Windows). Confirm `manifest.json` sits directly inside that folder, and **do not delete the folder** after loading.
2. **Enable Developer Mode**: Open `chrome://extensions` (or `edge://extensions` in Microsoft Edge) and turn ON **Developer mode** (`开发者模式`).
3. **Click `Load unpacked`**: Select your extracted `imi-md` folder, then pin the **imi.md** icon to your browser toolbar.

> **Seamless Zero-Data-Loss Upgrades**: Chromium derives an unpacked extension's local ID from its **exact folder path**. To upgrade to future releases without losing your local Markdown library, theme settings, batch checkpoints, or paired `imi.md` token: extract and overwrite the new ZIP files into the **same folder** (`~/Extensions/imi-md`), then click the **Reload (`↻`)** icon on `chrome://extensions`.

---

## 3. Enable `file://` Offline Local Markdown Rendering (`0` Network Requests)

![Step 2](./assets/en/tutorial-step2-file-urls.png)

1. On `chrome://extensions` (or `edge://extensions`), click **Details** on the **imi.md** extension card.
2. Scroll down and toggle ON **Allow access to file URLs** (in Microsoft Edge, check **Allow access to file URLs**).
3. Open or drag any local `.md` or `.mdx` file directly into your browser (`file:///path/to/note.md`): renders **100% offline** with 20 bundled KaTeX `.woff2` math fonts, an isolated Manifest V3 Mermaid diagram sandbox, interactive TOC, peaceful coexistence switcher with other Markdown viewers, two-way device-local sync with `imi.md/local`, and clean white-paper vector PDF export with clickable H1–H3 bookmarks. *(Prefer not enabling `file://`? Click **Open Local Workspace** in the popup anytime.)*

---

## 4. Feature Breakdown & Visual Tour

| Offline Local Markdown Reader & Workspace | 4-Platform AI Archiving & Verifiable Academic Citations |
| :---: | :---: |
| ![Offline Local Markdown Reader & Workspace](./assets/en/screenshot-2-local-markdown.png) | ![4-Platform AI Archiving & Verifiable Academic Citations](./assets/en/screenshot-3-ai-capture.png) |

| Toolbar Control Center (12 UI Languages) | Cross-Platform Historical Batch Sync |
| :---: | :---: |
| ![Toolbar Control Center (12 UI Languages)](./assets/en/screenshot-4-popup.png) | ![Cross-Platform Historical Batch Sync](./assets/en/screenshot-5-batch-sync.png) |

imi.md AI Markdown & Citation Archiver combines two focused Markdown workflows in one lightweight extension: one-click archiving from Gemini, ChatGPT, Claude, and Perplexity, plus an offline reader for local Markdown files on your computer.

### ARCHIVE AI CONVERSATIONS

- Flexible saving: capture a single reply, a full conversation, selected turns, Deep Research reports, or side-panel documents (such as Artifacts, Canvas, and Pages) in one click.
- Clean formatting preserved: keeps headings, code blocks, tables, math formulas, Mermaid diagrams, vector illustrations, generated images, and numbered references intact without broken copy-paste layout.
- Automatic thread follow: turn on live follow for an ongoing conversation so new replies update the same archived note automatically.
- Batch history sync: scan, filter, and incrementally back up your historical AI conversations with live progress tracking and pause or resume controls.
- Academic citation links: create permanent reading links with ready-to-copy APA, MLA, Chicago, and BibTeX citations plus a verifiable SHA-256 content fingerprint.
- Privacy guardrails before sharing: redacts your original prompts and reasoning blocks by default when creating public links, and checks locally for accidental API keys or private credentials before publishing.

### OFFLINE LOCAL MARKDOWN READER & WORKSPACE

- Read local files directly in Chrome: turn on "Allow access to file URLs" in Chrome's extension details to open and render local Markdown files offline with clean academic typography, serif or sans-serif fonts, and light or dark themes.
- Built-in offline math and diagrams: renders math equations using packaged fonts and renders Mermaid diagrams offline inside an isolated view without external network requests.
- Focused reading tools: includes a document frontmatter summary, interactive table of contents, note backlinks, image lightbox preview, table export, and clean vector PDF printing with clickable bookmarks.
- Peaceful coexistence with other viewers: if you already use another Markdown viewer extension, you can switch cleanly between viewers at any time without conflict.
- Device-local workspace sync: save local files into your browser's offline library to stay in sync with imi.md/local on the same device without uploading anything to a server. Notes are uploaded to your encrypted imi.md cloud vault only when you explicitly choose to sync.
- 12 built-in languages: switch anytime between English, Simplified Chinese, Traditional Chinese, Japanese, Korean, German, French, Spanish, Italian, Portuguese, Dutch, and Polish.

### WHAT'S NEW IN VERSION 0.2.1

- Expanded interface support to 12 languages with 7 new European localizations.
- Upgraded cross-platform batch sync for higher throughput, isolated per-platform settings, and smoother recovery.
- Strengthened local storage isolation, file preview boundaries, and added a popup toggle to turn optional anonymous usage statistics on or off anytime.

### PRIVACY & CONTROL

The extension never reads AI conversations silently in the background and never uploads your local files automatically. Archiving runs only when you click save, start Batch Sync, or turn on Auto-Follow for a specific thread. Local files remain on your device unless you explicitly choose to upload or share them. Optional anonymous usage statistics contain no personal details or document contents and can be disabled anytime in the popup.

### Website: https://imi.md/extension

### Help & FAQ: https://imi.md/faq

### Privacy Policy: https://imi.md/privacy

### Contact: support@imi.md

---

## 5. Pure-Text Ecosystem, Privacy & Support

`imi.md` refuses proprietary block-JSON lock-in. Every archived AI thread and note stays a standard `.md` file with relative `./assets/*` attachments—ready for our zero-signup browser OPFS workbench (`imi.md/local`) or encrypted cloud sync via OwnCloud-compatible `rclone` WebDAV (`rclone sync / bisync / mount`).

- **Web & Extension Overview**: [https://imi.md/extension?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases](https://imi.md/extension?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases](https://imi.md/local?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases](https://imi.md/docs?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases)
- **Security Architecture & Audit**: [`SECURITY.md`](./SECURITY.md) · [https://imi.md/security?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases](https://imi.md/security?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](./CHANGELOG.md) · [`SHA256SUMS.txt`](./SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases](https://imi.md/faq?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases) · [https://imi.md/privacy?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases](https://imi.md/privacy?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

<div align="center">
  <img src="./assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md AI Markdown &amp; Citation Archiver</h1>
  <p><strong>100% Offline Local <code>file://</code> Markdown Reader (KaTeX · Sandboxed Mermaid · Bookmark Vector PDF) &amp; High-Fidelity AI Conversation Archiver for Gemini, ChatGPT, Claude, and Perplexity</strong></p>
  <p>
    <strong>English</strong> · <a href="./README.zh-CN.md"><strong>简体中文（离线安装与开启 file:// 图文教程）</strong></a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Latest Release (<code>v0.2.1</code>)</a> ·
    <a href="#1-download--sha-256-verification">Download &amp; SHA-256</a> ·
    <a href="#2-illustrated-offline-installation-guide">Unpacked Install Guide</a> ·
    <a href="#3-enable-file-offline-local-markdown-rendering">Enable <code>file://</code> Tutorial</a> ·
    <a href="./SECURITY.md">Security &amp; Permissions</a> ·
    <a href="https://imi.md/extension?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases">Official Website</a> ·
    <a href="https://imi.md/local?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases">Try Web Workbench (Zero Signup)</a>
  </p>
</div>

![imi.md AI Markdown & Citation Archiver Banner](./assets/en/promo-marquee-1400x560.png)

---

## Why This Repository Exists

This official release repository distributes deterministic, cryptographically checksummed Manifest V3 production builds of **imi.md AI Markdown & Citation Archiver** for developers, researchers, security-conscious power users, and networks without direct access to the Chrome Web Store.

Every `.zip` published here is byte-for-byte identical to our verified store production bundle (`dist-prod/`):
- **Zero remote code & zero external CDNs**: Ships 20 local `.woff2` KaTeX math fonts and an origin-isolated Manifest V3 Mermaid diagram sandbox inside the archive.
- **Zero `localhost` / dev endpoints**: Stripped and audited at build time.
- **Browser-universal**: Works out of the box on **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi**, and **Chromium 114+**.
- **12 built-in UI languages**: English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Français, Español, Italiano, Português, Nederlands, and Polski.

---

## 1. Download & SHA-256 Verification

### Latest Production Release: `v0.2.1` (2026-12-31)

| Asset | Direct Download Link | Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Versioned Production ZIP** *(Recommended)* | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Evergreen Latest ZIP** *(Stable URL for scripts)* | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **GNU SHA-256 Checksums** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `180` bytes | Standard `shasum -a 256 -c` manifest |
| **Machine-Readable Metadata** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.5 KiB` | JSON release & security metadata |

### Verify Integrity in Terminal

**macOS / Linux (One-liner download, SHA-256 verification & extraction into `~/Extensions/imi-md`):**

```bash
mkdir -p ~/Extensions && cd ~/Extensions && \
curl -fsSLO https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip && \
curl -fsSLO https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt && \
grep "imi-md-chrome-extension-v0.2.1.zip" SHA256SUMS.txt | shasum -a 256 -c - && \
rm -rf ~/Extensions/imi-md && mkdir -p ~/Extensions/imi-md && \
unzip -q imi-md-chrome-extension-v0.2.1.zip -d ~/Extensions/imi-md && \
echo "Verified and extracted to ~/Extensions/imi-md"
```

**Windows PowerShell:**

```powershell
$Expected = "9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012"
$Actual = (Get-FileHash .\imi-md-chrome-extension-v0.2.1.zip -Algorithm SHA256).Hash.ToLower()
if ($Actual -eq $Expected) { Write-Host "SHA-256 Verified OK: $Actual" -ForegroundColor Green } else { throw "SHA-256 Mismatch!" }
Expand-Archive -Path .\imi-md-chrome-extension-v0.2.1.zip -DestinationPath "$HOME\Extensions\imi-md" -Force
```

---

## 2. Illustrated Offline Installation Guide

![Step 1: Unzip Release Archive and Load Unpacked Extension](./assets/en/tutorial-step1-install.png)

1. **Extract to a Permanent Folder**: Unzip `imi-md-chrome-extension-v0.2.1.zip` into a permanent local directory such as `~/Extensions/imi-md` (macOS/Linux) or `C:\Users\<you>\Extensions\imi-md` (Windows).
   > **Important**: Confirm `manifest.json` sits directly inside the selected folder. Chromium loads unpacked extensions live from this directory, so **do not delete or move the folder** after loading.
2. **Open Extension Management & Enable Developer Mode**:
   - **Google Chrome / Brave / Arc / Vivaldi**: Navigate to `chrome://extensions` and toggle **Developer mode** ON in the top-right corner.
   - **Microsoft Edge**: Navigate to `edge://extensions` and toggle **Developer mode** ON in the left sidebar (or top-right).
3. **Click `Load unpacked`**: Select your extracted `imi-md` folder. An interactive 12-language welcome guide opens automatically, and you can pin the **imi.md** icon from the toolbar puzzle menu.

### Seamless Zero-Data-Loss Upgrades

Chromium derives an unpacked extension's local ID from its **absolute folder path**. Whenever a new release (`v0.2.2+`) comes out:
1. Extract and overwrite the new ZIP files into the **exact same folder path** (`~/Extensions/imi-md`).
2. Click the **Reload (`↻`)** button on the extension card in `chrome://extensions` / `edge://extensions`.
3. Your offline Markdown library, reader theme preferences, batch sync checkpoints, and paired `imi.md` token remain 100% preserved.

---

## 3. Enable `file://` Offline Local Markdown Rendering

By browser security design, Chromium disables local `file://` access for all extensions until you explicitly opt in. Turning this on upgrades your browser into a **100% offline academic Markdown & diagram reader**:

![Step 2: Enable Allow access to file URLs for Offline Local Markdown Rendering](./assets/en/tutorial-step2-file-urls.png)

1. On `chrome://extensions` (or `edge://extensions`), click **Details** on **imi.md AI Markdown & Citation Archiver**.
2. Scroll down and toggle ON **Allow access to file URLs** (in Microsoft Edge, check the **Allow access to file URLs** checkbox).
3. Open or drag any local `.md`, `.markdown`, or `.mdx` file directly into a browser tab (`file:///path/to/document.md`):
   - **100% Offline Math & Diagrams**: Renders LaTeX equations (`$...$` / `$$...$$`) with 20 bundled KaTeX fonts and renders `mermaid` code blocks inside an isolated offline Manifest V3 sandbox (`0` network requests, works completely air-gapped).
   - **Academic Typography & White-Paper Vector PDF**: Switch between serif and sans-serif typography, light and dark themes, interactive TOC outline, frontmatter metadata cards, note backlinks, CSV table export, and print clean white-paper vector PDFs with clickable H1–H3 bookmarks.
   - **Peaceful Coexistence Switcher**: Already have another Markdown viewer extension installed? Built-in coexistence controls let you switch between `imi.md` and other viewers cleanly without extension conflicts.
   - **Prefer Not Enabling `file://` URLs?** You can still click **Open Local Workspace** inside the `imi.md` toolbar popup anytime and drag local `.md` files directly into the built-in offline workspace.

---

## 4. Core Capabilities & Visual Tour

### A. 100% Offline Local `file://` Markdown Reader & Workspace

![Offline Local Markdown Workspace](./assets/en/screenshot-2-local-markdown.png)

- Direct `file://` rendering plus a standalone offline Local Markdown Workspace synced silently on-device with [`https://imi.md/local`](https://imi.md/local?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases) (zero automatic server upload; one-click optional cloud sync when needed).

### B. High-Fidelity AI Conversation Archiving & Academic Citations (4 Platforms)

![AI Conversation Capture and Academic Citation Card](./assets/en/screenshot-3-ai-capture.png)

- **4 Supported AI Platforms**: **Google Gemini**, **ChatGPT**, **Claude**, and **Perplexity**.
- **Granular Capture**: Save a single reply, selected turns, an entire thread, **Deep Research** reports, or side-panel documents (**Claude Artifacts**, **ChatGPT Canvas**, **Gemini Canvas**, **Perplexity Pages**).
- **Lossless Formatting & Assets**: Preserves tables, fenced code blocks, multi-line prompts, KaTeX math, Mermaid diagrams, 2× Retina rasterized inline SVGs (paired with collapsible XML source), generated images, and numbered source citations.
- **Verifiable Citations & Privacy Guardrails**: Generates permanent reading links with one-click **APA**, **MLA**, **Chicago**, and **BibTeX** citations + **SHA-256** content fingerprints. Strips user prompts and thinking blocks by default on public shares and runs an on-device **Secret Scanner** (API keys, PATs, JWTs, PEM private keys) before publishing.

### C. Toolbar Control Center & Cross-Platform Historical Batch Sync

| Toolbar Popup Control Center | Multi-Platform Batch Sync Workbench |
| :---: | :---: |
| ![Toolbar Popup](./assets/en/screenshot-4-popup.png) | ![Batch Sync Workbench](./assets/en/screenshot-5-batch-sync.png) |

- Scan, filter, diff, and incrementally back up hundreds of historical conversations across ChatGPT, Claude, Perplexity, and Gemini with pause/resume, rate-limit cooldowns, and unattended recovery.

---

## 5. Pure-Text Ecosystem: Web Workbench & `rclone` WebDAV

`imi.md` refuses proprietary block-JSON lock-in. Every archived AI conversation and note stays a standard `.md` file with relative `./assets/*` attachments:

- **Zero-Signup Browser Workbench ([`imi.md/local`](https://imi.md/local?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases))**: Free, 100% browser-local OPFS + IndexedDB workspace supporting folder drag-and-drop, Obsidian `[[WikiLinks]]`, and two-way local sync with this extension.
- **Encrypted Cloud Vault & Native `rclone` WebDAV ([`imi.md/docs`](https://imi.md/docs?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases))**: Free accounts include `100 MiB` of per-tenant `AES-256-GCM` envelope-encrypted storage and an OwnCloud-compatible WebDAV endpoint (`rclone sync / bisync / mount` straight into your local Obsidian vault).

---

## 6. Security, Privacy & Support

- **Security & Permissions Audit**: See [`SECURITY.md`](./SECURITY.md) and [`https://imi.md/security`](https://imi.md/security?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases)
- **Release History & Checksums**: See [`CHANGELOG.md`](./CHANGELOG.md) and [`SHA256SUMS.txt`](./SHA256SUMS.txt)
- **Documentation & FAQ**: [`https://imi.md/docs`](https://imi.md/docs?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases) · [`https://imi.md/faq`](https://imi.md/faq?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases)
- **Privacy Policy**: [`https://imi.md/privacy`](https://imi.md/privacy?utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases)
- **Bug Reports & Support**: Open an [Issue](https://github.com/imi-md/extension-releases/issues) in this repository or email **support@imi.md**.

<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md AI 對話歸檔與本機 Markdown 閱讀器</h1>
  <p><strong>一鍵歸檔 Gemini、ChatGPT、Claude 與 Perplexity 對話及學術引用，並離線渲染本機 Markdown 檔案，支援公式、圖表與 PDF 匯出。</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">最新生產發佈包 (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">權限與隱私安全說明</a> ·
    <a href="https://imi.md/extension?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw">官方網站</a> ·
    <a href="https://imi.md/local?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw">免註冊線上工作台 (/local)</a>
  </p>
</div>

![imi.md AI 對話歸檔與本機 Markdown 閱讀器](../assets/zh_TW/promo-marquee-1400x560.png)

---

## GitHub 官方離線發佈與 SHA-256 驗證儲存庫

本儲存庫提供經過密碼學雜湊驗證的 **imi.md AI 對話歸檔與本機 Markdown 閱讀器** Manifest V3 正式版壓縮包（與 Chrome 線上應用程式商店及 Microsoft Edge 附加元件商店版本完全一致，內建 20 個離線 KaTeX 數學字型與隔離 Mermaid 沙箱，零遠端程式碼、零外部 CDN）。完整相容 **Google Chrome**、**Microsoft Edge**、**Arc**、**Brave** 與 **Vivaldi**。

---

## 一、離線包下載與 SHA-256 驗證（`v0.2.1` — 2026-12-31）

| 發佈檔案 | 直接下載 | 檔案大小 | SHA-256 雜湊值 / 說明 |
| :--- | :--- | :--- | :--- |
| **含版本號正式 ZIP 包 *(推薦下載)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **固定檔名最新版直連 *(適合自動化腳本)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **GNU SHA-256 驗證清單** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **機器可讀版本中繼資料** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### 終端機一鍵下載、驗證 SHA-256 並解壓縮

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

## 二、圖文分步離線安裝教學（Chrome / Edge 通用）

![Step 1](../assets/zh_TW/tutorial-step1-install.png)

1. **解壓縮至固定資料夾**：將 `imi-md-chrome-extension-v0.2.1.zip` 解壓縮至固定本機目錄（如 `~/Extensions/imi-md` 或 `D:\Extensions\imi-md`），確認資料夾第一層直接包含 `manifest.json`，安裝後**請勿刪除該資料夾**。
2. **開啟「開發人員模式」**：在瀏覽器開啟 `chrome://extensions`（或 Edge 的 `edge://extensions`），開啟右上角 **「開發人員模式」**。
3. **點擊「載入未封裝項目」**：選取剛才解壓縮的 `imi-md` 資料夾，並將 **imi.md** 圖示釘選至工具列。

> **無損升級技巧（100% 保留本機離線文庫與連結狀態）**: 升級新版本時請勿先移除擴充功能：直接將新版 ZIP 解壓縮並**覆寫至原本同一個資料夾**（`~/Extensions/imi-md`），再於 `chrome://extensions` 點擊 **重新載入（`↻`）**，本機文庫、排版設定與帳號權杖即可完整保留。

---

## 三、開啟 `file://` 本機 `.md` 純離線高解析渲染教學（零網路連線）

![Step 2](../assets/zh_TW/tutorial-step2-file-urls.png)

1. 在 `chrome://extensions`（或 `edge://extensions`）點擊 **imi.md** 卡片上的 **「詳細資料」**。
2. 向下捲動並開啟 **「允許存取檔案網址」**（Edge 為勾選 **「允許存取檔案 URL」**）。
3. 直接雙擊或拖曳電腦上的任意 `.md` / `.mdx` 檔案進入瀏覽器分頁（`file:///path/to/note.md`），即可在 **0 外部網路連線**下離線渲染 KaTeX 數學公式、隔離 Mermaid 圖表、互動式目錄、多擴充功能和平共存切換，並匯出附帶可點擊書籤的白底向量 PDF。

---

## 四、核心功能詳解與實機截圖

| 100% 離線本機 Markdown 閱讀器與工作台 | 四大 AI 平台高保真歸檔與學術引用卡片 |
| :---: | :---: |
| ![100% 離線本機 Markdown 閱讀器與工作台](../assets/zh_TW/screenshot-2-local-markdown.png) | ![四大 AI 平台高保真歸檔與學術引用卡片](../assets/zh_TW/screenshot-3-ai-capture.png) |

| 工具列控制面板（內建 12 種介面語言） | 跨平台歷史對話批次同步工作台 |
| :---: | :---: |
| ![工具列控制面板（內建 12 種介面語言）](../assets/zh_TW/screenshot-4-popup.png) | ![跨平台歷史對話批次同步工作台](../assets/zh_TW/screenshot-5-batch-sync.png) |

imi.md AI 對話歸檔與本機 Markdown 閱讀器結合兩大核心流程：一鍵歸檔來自 Gemini、ChatGPT、Claude 與 Perplexity 的對話內容，以及在電腦本機離線高解析閱讀 Markdown 檔案。

### 高保真歸檔 AI 對話

- 彈性儲存方式：一鍵儲存單則回覆、完整對話、勾選的指定輪次、深度研究報告，或側邊欄文件（如 Artifacts、Canvas、Pages）。
- 完整保留排版與附件：標題層級、程式碼區塊、表格、數學公式、Mermaid 圖表、向量插圖、生成圖片與編號參考來源皆原樣保留。
- 對話自動跟隨：為持續進行的研究對話開啟自動跟隨，後續新回覆會自動更新至同一份歸檔筆記。
- 跨平台歷史批次同步：掃描、篩選並增量備份歷史 AI 對話，即時顯示進度並支援暫停與續傳。
- 一鍵學術引用連結：建立永久公開閱讀連結，內建 APA、MLA、Chicago、BibTeX 一鍵複製與可驗證的 SHA-256 內容指紋。
- 分享前隱私防護：建立公開連結時預設隱藏原始提問與思考過程，並於本機自動檢查意外包含的 API 金鑰或機密憑證。

### 離線本機 Markdown 閱讀器與工作台

- 直接在 Chrome 閱讀本機檔案：在 Chrome 擴充功能詳情頁開啟「允許存取檔案網址」後，即可離線開啟並渲染本機 Markdown 檔案，支援襯線與無襯線排版及淺色/深色主題。
- 內建離線公式與圖表：使用內建字體渲染數學公式，並在獨立隔離檢視中完全離線渲染 Mermaid 圖表，無須任何外部網路連線。
- 專注閱讀與匯出工具：包含文件屬性摘要、互動式目錄大綱、筆記反向連結、圖片燈箱預覽、表格匯出，以及附帶可點擊書籤的白底向量 PDF 列印匯出。
- 與其他閱讀擴充功能和平共存：若已安裝其他 Markdown 檢視工具，隨時可一鍵切換偏好，互不衝突。
- 本機工作區即時雙向同步：將本機檔案存入瀏覽器離線文庫後，可與同裝置上的 imi.md/local 靜默雙向同步，全程零上傳；僅在你明確點擊同步時才會加密上傳至 imi.md 雲端庫。
- 內建 12 種介面語言：支援繁體中文、簡體中文、英文、日文、韓文及七種歐洲語言自由切換。

### v0.2.1 升級重點

- 新增 7 種歐洲語言，完整支援 12 種介面語言。
- 全面升級跨平台批次同步流程，隔離各平台設定並提升同步效率與中斷復原穩定度。
- 強化本機儲存隔離與檔案預覽安全邊界，並於彈出面板新增可選匿名使用統計開關。

### 隱私與自主掌控

本擴充功能絕不在背景靜默讀取 AI 對話，也絕不自動上傳你的本機檔案。所有歸檔僅在你主動點擊儲存、啟動批次同步或為指定對話開啟自動跟隨時才會執行。可選匿名使用統計不含任何個人資料或文件內容，隨時可於彈出面板關閉。

### 官方網站：https://imi.md/extension

### 說明與常見問題：https://imi.md/faq

### 隱私權政策：https://imi.md/privacy

### 聯絡信箱：support@imi.md

---

## 五、純文字零鎖定生態、隱私安全與技術支援

`imi.md` 拒絕私有格式綁架，所有歸檔對話與筆記皆保持標準 `.md` 與相對路徑附件，可搭配免註冊本機 OPFS 工作台（`imi.md/local`）與原生相容 `rclone` 的加密 WebDAV 雲端空間無縫協作。

- **Web & Extension Overview**: [https://imi.md/extension?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw](https://imi.md/extension?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw](https://imi.md/local?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw](https://imi.md/docs?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw](https://imi.md/security?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw](https://imi.md/faq?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw) · [https://imi.md/privacy?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw](https://imi.md/privacy?lang=zh-TW&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_tw)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

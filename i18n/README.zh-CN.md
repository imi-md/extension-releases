<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md AI 对话归档与本地 Markdown 阅读器</h1>
  <p><strong>一键归档 Gemini、ChatGPT、Claude 和 Perplexity 对话与学术引用，并离线渲染本地 Markdown 文件，支持公式、图表与 PDF 导出。</strong></p>
  <p>
    <a href="../README.md">English</a> · <strong>简体中文</strong> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">最新生产发布包 (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">权限与隐私安全白皮书</a> ·
    <a href="https://imi.md/extension?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn">官方介绍页</a> ·
    <a href="https://imi.md/local?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn">免安装在线工作台 (/local)</a>
  </p>
</div>

![imi.md AI 对话归档与本地 Markdown 阅读器](../assets/zh_CN/promo-marquee-1400x560.png)

---

## GitHub 官方离线发布与 SHA-256 校验仓

本仓库面向无法直连 Chrome 应用商店的国内科研人员、高校师生与开发者，以及注重哈希安全审计的极客用户，官方分发与 Chrome Web Store / Microsoft Edge Add-ons 字节级完全一致的 Manifest V3 生产构建包（内置 20 个离线 KaTeX 数学字体与隔离沙箱 Mermaid，零远程代码、零外部 CDN）。原生兼容 **Google Chrome**、**Microsoft Edge**、**Arc**、**Brave**、**Vivaldi**（Chromium 114+）。

---

## 一、离线包下载与 SHA-256 校验（`v0.2.1` — 2026-12-31）

| 发布资产 | 直链下载 | 文件大小 | SHA-256 校验指纹 / 用途 |
| :--- | :--- | :--- | :--- |
| **带版本号生产 ZIP 包 *(推荐下载)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **固定文件名最新版直链 *(适合脚本自动化)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **标准 GNU SHA-256 校验清单** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **机器可读版本与安全元数据** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### 终端一键下载、校验 SHA-256 并解压至固定目录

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

## 二、图文分步离线安装教程（Chrome / Edge 通用）

![Step 1](../assets/zh_CN/tutorial-step1-install.png)

1. **先解压 ZIP 到固定目录**：将 `imi-md-chrome-extension-v0.2.1.zip` 解压至长期保留的本地目录（如 macOS/Linux 的 `~/Extensions/imi-md` 或 Windows 的 `D:\Extensions\imi-md`）。请确认打开该文件夹第一层就能直接看到 `manifest.json`，**切勿直接拖拽未解压的 `.zip`**，安装后也**请勿删除该文件夹**。
2. **开启「开发者模式」**：Chrome / Brave / Arc 地址栏输入 `chrome://extensions` 打开右上角 **「开发者模式」**；Microsoft Edge 输入 `edge://extensions` 打开 **「开发人员模式」**。
3. **点击「加载已解压的扩展程序」**：选中刚才解压好的 `imi-md` 文件夹，随后在浏览器右上角拼图菜单中将 **imi.md** 固定（Pin）到工具栏。

> **无损升级技巧（100% 保留本地离线文库与绑定令牌）**: Chromium 会根据解压目录的**绝对路径**生成固定的本地扩展 ID。后续升级新版本时，请勿先移除扩展——直接将新版 ZIP 解压**覆盖写入原先同一个文件夹**（`~/Extensions/imi-md`），再在 `chrome://extensions` 点击卡片上的 **刷新按钮（`↻`）**，所有本地文库、主题偏好、同步断点与已绑定账号将 100% 无损保留。

---

## 三、开启 `file://` 本地 `.md` 纯离线高清渲染教程（断网零请求）

![Step 2](../assets/zh_CN/tutorial-step2-file-urls.png)

1. 在 `chrome://extensions`（或 `edge://extensions`）中点击 **imi.md** 扩展卡片上的 **「详情」**（Edge 为 **「详细信息」**）。
2. 向下滚动开启 **「允许访问文件网址」**（英文为 `Allow access to file URLs`；Edge 勾选 **「允许访问文件 URL」**）。
3. 直接**双击**或**将电脑任意 `.md` / `.mdx` 文件拖入浏览器标签页**（`file:///path/to/note.md`）：全程 **0 网络请求、0 遥测上报**，离线高清呈现 LaTeX 公式、隔离沙箱 Mermaid 架构图、交互目录大纲（TOC）、多扩展和平共存切换器、同设备 `imi.md/local` 双向同步，以及带可点击 H1–H3 书签的白底矢量 PDF 导出。*（若不想开启 `file://` 权限，也可随时点击工具栏弹窗中的「打开本地工作台」拖入文件离线阅读。）*

---

## 四、核心能力详解与实机截图

| 100% 离线本地 Markdown 阅读工作台 | 四大 AI 平台高保真归档与学术引用卡片 |
| :---: | :---: |
| ![100% 离线本地 Markdown 阅读工作台](../assets/zh_CN/screenshot-2-local-markdown.png) | ![四大 AI 平台高保真归档与学术引用卡片](../assets/zh_CN/screenshot-3-ai-capture.png) |

| 工具栏控制中心（内置 12 种界面语言） | 跨平台历史对话批量扫描与增量同步 |
| :---: | :---: |
| ![工具栏控制中心（内置 12 种界面语言）](../assets/zh_CN/screenshot-4-popup.png) | ![跨平台历史对话批量扫描与增量同步](../assets/zh_CN/screenshot-5-batch-sync.png) |

imi.md AI 对话归档与本地 Markdown 阅读器将两大高频工作流合二为一：一键归档来自 Gemini、ChatGPT、Claude 和 Perplexity 的高质量对话，以及在电脑本地离线高清阅读 Markdown 文件。

### 高保真归档 AI 对话

- 灵活保存方式：一键保存单条回答、完整会话、勾选的指定轮次、深度研究报告，或侧栏文档（如 Artifacts、Canvas、Pages）。
- 完整保留排版与附件：标题层级、代码块、表格、数学公式、Mermaid 图表、矢量插图、生成图片与编号参考来源原样留存，告别复制粘贴错乱。
- 会话自动跟随：为持续推进的研究对话开启自动跟随，后续新回复会自动更新到同一篇归档笔记。
- 跨平台历史批量同步：扫描、筛选并增量备份历史 AI 对话，实时显示进度并支持暂停与断点续传。
- 一键学术引用链接：生成永久公开阅读链接，内置 APA、MLA、Chicago、BibTeX 一键复制及可验证的 SHA-256 内容指纹。
- 分享前隐私防护：创建公开链接时默认隐藏原始提问与思考过程，并在本地自动检查意外包含的 API 密钥或私密凭据。

### 离线本地 Markdown 阅读器与工作台

- 直接在 Chrome 阅读本地文件：在 Chrome 扩展详情页开启「允许访问文件网址」后，即可离线打开并渲染本地 Markdown 文件，支持衬线与无衬线学术排版及浅色/深色主题。
- 内置离线公式与图表：使用内置字体渲染数学公式，并在独立隔离视图中完全离线渲染 Mermaid 图表，无需任何外部网络请求。
- 专注阅读与导出工具：提供文档属性摘要、可交互目录大纲、笔记反向链接、图片灯箱放大、表格导出，以及带可点击书签的纯净白底矢量 PDF 打印导出。
- 与其他阅读扩展和平共存：如果已安装其他 Markdown 阅读插件，可随时一键切换偏好，互不冲突。
- 本机工作区实时双向同步：将本地文件存入浏览器离线文库后，可与同设备的 imi.md/local 静默双向同步，全程零上传；仅在你明确点击同步时才会加密上传至 imi.md 云端库。
- 内置 12 种界面语言：支持简体中文、繁体中文、英语、日语、韩语以及德、法、西、意、葡、荷、波兰语自由切换。

### v0.2.1 升级亮点

- 新增 7 种欧洲语言界面，现已完整支持 12 种语言。
- 全面重构跨平台批量同步引擎，隔离各平台独立配置并大幅提升同步速度与断点恢复稳定性。
- 进一步加固本地存储隔离与文件预览安全边界，并在弹窗提供可选匿名使用统计开关，可随时关闭。

### 隐私与掌控权

本扩展绝不在后台静默读取 AI 对话，也绝不自动上传你的本地文件。归档仅在你主动点击保存、启动批量同步或为当前对话开启自动跟随时执行。本地文件始终留在你的设备上，除非你明确选择上传或分享。可选的匿名使用统计不包含任何个人信息或文档内容，随时可在弹窗中关闭。

### 官方网站：https://imi.md/extension

### 帮助与常见问题：https://imi.md/faq

### 隐私政策：https://imi.md/privacy

### 联系邮箱：support@imi.md

---

## 五、纯文本无锁定生态、隐私安全与反馈支持

`imi.md` 坚守「读之有味，取之无锁」——拒绝私有 Block JSON 格式锁定，所有归档对话与笔记均为标准 `.md` 与相对路径附件，可无缝配合免注册浏览器本地 OPFS 工作台（`imi.md/local`）以及原生兼容 `rclone sync / bisync / mount` 的加密 WebDAV 云空间使用。

- **Web & Extension Overview**: [https://imi.md/extension?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn](https://imi.md/extension?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn](https://imi.md/local?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn](https://imi.md/docs?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn](https://imi.md/security?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn](https://imi.md/faq?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn) · [https://imi.md/privacy?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn](https://imi.md/privacy?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh_cn)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

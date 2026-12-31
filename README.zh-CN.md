<div align="center">
  <img src="./assets/icon-128.png" width="88" height="88" alt="imi.md 图标" />
  <h1>imi.md AI 对话归档与本地 Markdown 离线阅读器</h1>
  <p><strong>100% 纯离线本地 <code>file://</code> Markdown 阅读工作台（离线 KaTeX 公式 · 隔离沙箱 Mermaid · 带书签白底矢量 PDF）+ 四大 AI 平台（Gemini / ChatGPT / Claude / Perplexity）高保真归档与学术引用扩展</strong></p>
  <p>
    <a href="./README.md"><strong>English</strong></a> · <strong>简体中文</strong>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">最新生产发布包 (<code>v0.2.1</code>)</a> ·
    <a href="#一离线包下载与-sha-256-校验">下载与 SHA-256 校验</a> ·
    <a href="#二图文分步离线安装教程chrome--edge-通用">图文离线安装教程</a> ·
    <a href="#三开启-file-本地-md-纯离线高清渲染教程">开启 <code>file://</code> 教程</a> ·
    <a href="./SECURITY.md">权限与隐私安全白皮书</a> ·
    <a href="https://imi.md/extension?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh">官方介绍页</a> ·
    <a href="https://imi.md/local?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh">免安装在线体验 (/local)</a>
  </p>
</div>

![imi.md AI 对话归档与离线本地 Markdown 阅读器](./assets/zh_CN/promo-marquee-1400x560.png)

---

## 为什么提供 GitHub 官方离线发布仓？

针对**无法直连 Chrome 应用商店**的国内科研人员、高校师生与开发者，以及习惯对浏览器插件做哈希审计与源码级目录核验的极客用户，本仓库官方同步分发经严格校验的 Manifest V3 生产发布包（与提交至 Chrome Web Store 和 Microsoft Edge Add-ons 的生产包字节级完全一致）：

- **100% 离线零外链依赖**：压缩包内自带 20 个打包 `.woff2` KaTeX 数学字体与独立无同源权限的 Manifest V3 Mermaid 渲染沙箱，**断网环境也能完美渲染复杂数学公式与架构图**。
- **纯净生产构建**：构建期已剥离全部 `localhost` 调试权限与开发切换栏，零远程代码加载、零第三方统计 SDK。
- **全 Chromium 浏览器通用**：原生兼容 **Google Chrome**、**Microsoft Edge**、**Arc**、**Brave**、**Vivaldi**（Chromium 114+）。
- **内置 12 种界面语言**：简体中文、繁體中文、English、日本語、한국어、德、法、西、意、葡、荷、波兰语一键切换。

---

## 一、离线包下载与 SHA-256 校验

### 最新稳定版：`v0.2.1`（2026-12-31）

| 发布资产 | 直链下载地址 | 文件大小 | SHA-256 校验指纹 |
| :--- | :--- | :--- | :--- |
| **带版本号生产 ZIP 包** *(推荐下载)* | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` 字节) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **固定文件名最新版直链** *(适合脚本自动化)* | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` 字节) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **标准校验清单文件** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `180` 字节 | 支持 `shasum -a 256 -c` 自动比对 |
| **机器可读版本元数据** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.5 KiB` | 供收录榜单与版本检测脚本读取 |

### 终端一键下载、校验并解压到固定目录

**macOS / Linux 终端（自动校验 SHA-256 并解压至 `~/Extensions/imi-md`）：**

```bash
mkdir -p ~/Extensions && cd ~/Extensions && \
curl -fsSLO https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip && \
curl -fsSLO https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt && \
grep "imi-md-chrome-extension-v0.2.1.zip" SHA256SUMS.txt | shasum -a 256 -c - && \
rm -rf ~/Extensions/imi-md && mkdir -p ~/Extensions/imi-md && \
unzip -q imi-md-chrome-extension-v0.2.1.zip -d ~/Extensions/imi-md && \
echo "校验通过并已解压至 ~/Extensions/imi-md"
```

**Windows PowerShell（校验 SHA-256 并解压至 `%USERPROFILE%\Extensions\imi-md`）：**

```powershell
$Expected = "9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012"
$Actual = (Get-FileHash .\imi-md-chrome-extension-v0.2.1.zip -Algorithm SHA256).Hash.ToLower()
if ($Actual -eq $Expected) { Write-Host "SHA-256 校验一致: $Actual" -ForegroundColor Green } else { throw "SHA-256 校验不匹配！" }
Expand-Archive -Path .\imi-md-chrome-extension-v0.2.1.zip -DestinationPath "$HOME\Extensions\imi-md" -Force
```

---

## 二、图文分步离线安装教程（Chrome / Edge 通用）

![第一步：解压离线发布包并加载到浏览器](./assets/zh_CN/tutorial-step1-install.png)

1. **先解压 ZIP 到固定目录**：将下载好的 `imi-md-chrome-extension-v0.2.1.zip` 解压到一个**长期保留、不会被清理软件误删的固定目录**（例如 macOS 的 `~/Extensions/imi-md` 或 Windows 的 `D:\Extensions\imi-md`）。
   > **防踩坑重点**：请确认点进该文件夹后**第一层就能直接看到 `manifest.json`**（部分 Windows 解压软件会多套一层同名文件夹，加载时请选择直接含 `manifest.json` 的那一层）；安装完成后**切勿删除该文件夹**，也不要直接把未解压的 `.zip` 拖入浏览器。
2. **打开扩展管理页并开启「开发者模式」**：
   - **Chrome / Brave / Arc**：在地址栏输入 `chrome://extensions` 回车，打开页面右上角的 **「开发者模式」** 开关。
   - **Microsoft Edge**：在地址栏输入 `edge://extensions` 回车，打开左侧栏（或右上角）的 **「开发人员模式」** 开关。
3. **点击「加载已解压的扩展程序」**：在弹出的文件选择器中选中刚才解压好的 `imi-md` 文件夹。安装成功后会自动弹出交互式欢迎引导页；建议点击浏览器右上角拼图图标，将 **imi.md** 固定（Pin）到工具栏。

### 后续版本无损升级技巧（100% 保留本地文库与绑定状态）

Chromium 会根据解压文件夹的**绝对路径**生成固定的本地扩展 ID。未来升级新版本（如 `v0.2.2+`）时：
1. 直接将新版 ZIP 解压并**覆盖写入原先同一个目录**（如 `~/Extensions/imi-md`），**不要先点「移除」扩展**。
2. 回到 `chrome://extensions` 或 `edge://extensions`，点击 `imi.md` 卡片右下角的 **刷新图标（`↻`）**。
3. 你的本地离线 Markdown 文库、字体/主题偏好、批量同步断点记录以及已绑定的 `imi.md` 账号令牌将 **100% 原地无损保留**！

---

## 三、开启 `file://` 本地 `.md` 纯离线高清渲染教程

出于浏览器底层安全机制，所有 Chromium 扩展默认无法读取本地 `file://` 路径，需手动开启一次开关即可把浏览器升级为 **断网零请求的本地 Markdown 阅读与 PDF 排版利器**：

![第二步：开启允许访问文件网址解锁本地 .md 离线高清阅读](./assets/zh_CN/tutorial-step2-file-urls.png)

1. 在 `chrome://extensions`（或 `edge://extensions`）页面，找到 **imi.md AI 对话归档与本地 Markdown 阅读器**，点击卡片上的 **「详情」**（Edge 为 **「详细信息」**）。
2. 向下滚动，找到并开启 **「允许访问文件网址」**（英文界面为 `Allow access to file URLs`；Edge 中文界面勾选 **「允许访问文件 URL」**）。
3. 现在，直接**双击**或**将电脑上的任意 `.md` / `.markdown` / `.mdx` 文件拖入浏览器窗口**（形如 `file:///Users/你的名字/notes/paper.md`）：
   - **断网级公式与架构图渲染**：内置 20 个打包 KaTeX 离线字体与隔离沙箱 Mermaid 引擎，全程 **0 外部网络请求、0 遥测上报**。
   - **学术级排版与白底书签矢量 PDF**：支持衬线（宋/Source Serif）与无衬线一键切换、深青墨（`shiva`）/ 暖纸白（`odin`）主题、交互式目录大纲（TOC）、YAML Frontmatter 属性卡片、反向链接、表格防注入 CSV 导出，以及深色模式下自动切换白底纸面且带可点击 H1–H3 书签的矢量 PDF 导出。
   - **多扩展和平共存切换器**：电脑里同时装了其他 Markdown 预览插件？内置共存切换条可随时在页面右上角一键切换渲染器，绝不抢占冲突。
   - **不想开启 `file://` 开关？** 也可随时点击工具栏 `imi.md` 图标，在弹窗中点击 **「打开本地工作台」**，直接将本地 `.md` 文件拖入内置离线工作区阅读。

---

## 四、核心功能实机预览

### 1. 100% 离线本地 Markdown 阅读工作台（本机双向同步 `imi.md/local`）

![离线本地 Markdown 阅读与工作台](./assets/zh_CN/screenshot-2-local-markdown.png)

- 存入扩展离线文库的笔记可与同浏览器上的 [`https://imi.md/local`](https://imi.md/local?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh) 静默双向同步（纯本机浏览器存储互通，零服务端上传；需要跨设备同步时可一键加密上云）。

### 2. 四大 AI 平台高保真归档 + 一键学术引用与隐私护栏

![AI 对话高保真归档与学术引用卡片](./assets/zh_CN/screenshot-3-ai-capture.png)

- **原生覆盖四大主流 AI**：**Google Gemini**、**ChatGPT**、**Claude**、**Perplexity**。
- **全形态一键抓取**：支持单条回答、自由勾选多轮问答、完整长会话、**Deep Research 深度研究报告**，以及侧栏文档（**Claude Artifacts**、**ChatGPT Canvas**、**Gemini Canvas**、**Perplexity Pages**）。
- **无损排版与图表留存**：完整保留各级标题、代码块、复杂表格、多行原始提问换行、KaTeX 数学公式、Mermaid 流程图、2× 高清矢量化内联 SVG（附可折叠 XML 源码）、生成图片附件及编号引用来源。
- **可验证学术引用与本地密钥扫描**：一键生成永久公开阅读链接，直接复制 **APA / MLA / Chicago / BibTeX** 标准学术引用格式与 **SHA-256 内容指纹**；公开分享默认剥离原始 Prompt 与思考过程，并在本机运行 **Secret Scanner** 自动检测拦截意外包含的 API Key、PAT 或私钥。

### 3. 工具栏控制中心与跨平台历史对话批量同步

| 工具栏控制中心（含本地工作台与隐私开关） | 四大平台历史记录批量扫描与增量同步工作台 |
| :---: | :---: |
| ![工具栏控制中心](./assets/zh_CN/screenshot-4-popup.png) | ![跨平台历史批量同步](./assets/zh_CN/screenshot-5-batch-sync.png) |

---

## 五、纯文本无锁定生态：免注册 `/local` 与 `rclone` WebDAV

`imi.md` 坚持 **「意味，只需纯文本 · 读之有味，取之无锁」**——拒绝任何私有 Block JSON 格式绑架，所有归档笔记与附件均为标准 `.md` 与相对路径资源：

- **免注册浏览器零上传工作台（[`imi.md/local`](https://imi.md/local?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh)）**：永久免费，100% 运行在浏览器本地 OPFS + IndexedDB，支持拖入整个 Obsidian 文件夹或 `.zip`，原生支持 `[[WikiLinks]]` 三级路径消歧与 ELK Mermaid 图表。
- **租户信封加密云空间与原生 `rclone` WebDAV（[`imi.md/docs`](https://imi.md/docs?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh)）**：注册免费享 `100 MiB` 64KiB 分块 `AES-256-GCM` 加密空间，一行 `rclone sync / bisync / mount` 命令直连本地 Obsidian 笔记库。

---

## 六、安全审计、版本日志与问题反馈

- **权限边界与隐私安全说明**：[`SECURITY.md`](./SECURITY.md) · [`https://imi.md/security`](https://imi.md/security?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh)
- **版本更新台账与历史校验值**：[`CHANGELOG.md`](./CHANGELOG.md) · [`SHA256SUMS.txt`](./SHA256SUMS.txt)
- **完整文档与常见问题**：[`https://imi.md/docs`](https://imi.md/docs?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh) · [`https://imi.md/faq`](https://imi.md/faq?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh)
- **隐私政策**：[`https://imi.md/privacy`](https://imi.md/privacy?lang=zh-CN&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_zh)
- **Bug 反馈与建议**：欢迎直接在本仓库提交 [GitHub Issue](https://github.com/imi-md/extension-releases/issues) 或发送邮件至 **support@imi.md**。

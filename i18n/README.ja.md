<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md AI 会話アーカイブ＆オフライン Markdown ビューア</h1>
  <p><strong>Gemini・ChatGPT・Claude・Perplexity の会話を引用付きで保存。ローカルの Markdown も数式・図表・PDF 出力付きでオフライン表示。</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">最新リリース (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">セキュリティと権限</a> ·
    <a href="https://imi.md/extension?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja">公式サイト</a> ·
    <a href="https://imi.md/local?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja">登録不要 Web ワークベンチ (/local)</a>
  </p>
</div>

![imi.md AI 会話アーカイブ＆オフライン Markdown ビューア](../assets/ja/promo-marquee-1400x560.png)

---

## 公式オフライン配布＆SHA-256 検証リポジトリ

本リポジトリでは、Chrome ウェブストアおよび Microsoft Edge アドオンに提出された本番ビルドと完全に同一の Manifest V3 パッケージ（20種の内蔵 KaTeX フォント・分離 Mermaid サンドボックス同梱、外部 CDN・リモートコード一切なし）を SHA-256 チェックサム付きで配布しています。**Google Chrome**、**Microsoft Edge**、**Brave**、**Arc**、**Vivaldi**（Chromium 114+）に対応しています。

---

## 1. ダウンロードと SHA-256 検証（`v0.2.1` — 2026-12-31）

| 配布ファイル | 直接ダウンロード | サイズ | SHA-256 チェックサム / 用途 |
| :--- | :--- | :--- | :--- |
| **バージョン付き本番 ZIP *(推奨)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **最新版固定 URL ZIP *(スクリプト用)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **SHA-256 チェックサム一覧** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **機械可読リリースメタデータ** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### ターミナルでダウンロード・SHA-256 検証・展開を一括実行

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

## 2. 図解オフラインインストール手順（Chrome / Edge 共通）

![Step 1](../assets/ja/tutorial-step1-install.png)

1. **固定フォルダに展開**：`imi-md-chrome-extension-v0.2.1.zip` を削除されない永続的なフォルダ（例：`~/Extensions/imi-md`）に展開し、直下に `manifest.json` があることを確認します（**導入後もこのフォルダは削除しないでください**）。
2. **デベロッパー モードを有効化**：`chrome://extensions`（Edge は `edge://extensions`）を開き、右上の **「デベロッパー モード」**（Edge は「開発者モード」）をオンにします。
3. **「パッケージ化されていない拡張機能を読み込む」をクリック**：展開した `imi-md` フォルダを選択し、ツールバーに **imi.md** アイコンをピン留めします。

> **データを維持したままアップデートする方法**: 新しいバージョンへ更新する際は、拡張機能を削除せず**同じフォルダパス**（`~/Extensions/imi-md`）に新しい ZIP の中身を上書き展開し、`chrome://extensions` で **更新アイコン（`↻`）** をクリックしてください。オフラインライブラリや設定、アカウント連携トークンがそのまま引き継がれます。

---

## 3. `file://` ローカル `.md` 完全オフライン描画の有効化（外部通信ゼロ）

![Step 2](../assets/ja/tutorial-step2-file-urls.png)

1. `chrome://extensions`（または `edge://extensions`）で **imi.md** カードの **「詳細」** をクリックします。
2. スクロールして **「ファイルの URL へのアクセスを許可する」** をオンにします。
3. PC 内の任意の `.md` / `.mdx` ファイルをブラウザに直接開くかドラッグ＆ドロップ（`file:///path/to/note.md`）すると、**外部ネットワーク通信ゼロ**で KaTeX 数式、分離 Mermaid 図表、インタラクティブ目次、他拡張との共存切替、しおり付き白紙ベクター PDF 出力を完全オフラインで利用できます。

---

## 4. 主な機能とスクリーンショット

| 完全オフラインのローカル Markdown リーダー | 4大 AI 会話アーカイブ＆学術引用カード |
| :---: | :---: |
| ![完全オフラインのローカル Markdown リーダー](../assets/ja/screenshot-2-local-markdown.png) | ![4大 AI 会話アーカイブ＆学術引用カード](../assets/ja/screenshot-3-ai-capture.png) |

| ツールバーポップアップ（12言語 UI 対応） | マルチプラットフォーム履歴一括同期 |
| :---: | :---: |
| ![ツールバーポップアップ（12言語 UI 対応）](../assets/ja/screenshot-4-popup.png) | ![マルチプラットフォーム履歴一括同期](../assets/ja/screenshot-5-batch-sync.png) |

imi.md AI 会話アーカイブ＆オフライン Markdown ビューアは、Gemini、ChatGPT、Claude、Perplexity からのワンクリック保存と、PC 内のローカル Markdown ファイルを高品質に読むオフラインビューアを 1 つに統合しています。

### AI 会話を高精度にアーカイブ

- 柔軟な保存モード：単一の回答、スレッド全体、チェックした発言、Deep Research レポート、サイドパネル文書（Artifacts、Canvas、Pages など）をワンクリックで保存できます。
- レイアウトと添付をそのまま維持：見出し、コードブロック、表、数式、Mermaid 図、ベクター図版、生成画像、番号付き参考文献を崩さず変換します。
- スレッド自動追従：継続中のリサーチ会話で自動追従をオンにすると、新しい回答が同じアーカイブノートに自動で追記されます。
- 履歴の一括同期：過去の AI 会話をスキャン・絞り込みし、進捗確認や一時停止・再開を行いながら差分バックアップできます。
- 学術引用リンク：APA、MLA、Chicago、BibTeX 形式をワンクリックコピーできる恒久的な閲覧リンクと検証可能な SHA-256 フィンガープリントを発行します。
- 共有前のプライバシー保護：公開リンク作成時は元のプロンプトや思考過程を初期設定で非表示にし、誤って含まれた API キーや秘密情報をローカルで事前検知します。

### 完全オフラインのローカル Markdown リーダー

- ローカルファイルを Chrome で直接表示：Chrome の拡張機能詳細で「ファイルの URL へのアクセスを許可する」を有効にすると、ローカルの Markdown ファイルを美しい組版（セリフ／サンセリフ切替、ライト／ダーク対応）で完全オフライン表示できます。
- オフライン数式＆図表表示：内蔵フォントによる数式レンダリングと、外部通信を行わない分離ビューでの Mermaid 図描画に対応しています。
- 快適な読書・書き出し機能：フロントマター要約、インタラクティブな目次、バックリンク、画像ライトボックス、表エクスポート、しおり付きの白紙ベクター PDF 印刷を備えています。
- 他のビューアとの共存切替：別の Markdown ビューア拡張機能をご利用中でも、競合せずいつでもスムーズに切り替えられます。
- 端末内ワークスペース同期：ブラウザ内のオフラインライブラリに保存したノートは、サーバーへ一切アップロードせず同一端末の imi.md/local と双方向同期します。クラウド保管庫へのアップロードは明示的に同期を選択した場合のみ行われます。
- 12言語の UI に対応：日本語・英語・簡体字中国語・繁体字中国語・韓国語に加え、欧州7言語をいつでも切り替えられます。

### v0.2.1 の主なアップデート

- 欧州7言語を新たに追加し、合計12言語のインターフェースに対応。
- 全プラットフォーム対応の一括同期エンジンを刷新し、プラットフォーム別の設定分離と高速・高信頼な同期を実現。
- ローカル保存の分離とファイル表示の安全境界を強化し、任意の匿名利用統計をいつでもオフにできるスイッチをポップアップに追加。

### プライバシーと管理

バックグラウンドで AI 会話を無断収集したり、ローカルファイルを自動アップロードしたりすることは一切ありません。保存や同期はユーザー操作時のみ実行されます。任意の匿名利用統計に個人情報や文書内容は含まれず、ポップアップからいつでも無効化できます。

### 公式サイト：https://imi.md/extension

### ヘルプ＆FAQ：https://imi.md/faq

### プライバシーポリシー：https://imi.md/privacy

### お問い合わせ：support@imi.md

---

## 5. プレーンテキスト・エコシステムとサポート

`imi.md` は独自 JSON ロックインを排除し、すべてのノートと添付を標準 `.md` ファイルとして保持します。登録不要のブラウザ内 OPFS ワークベンチ（`imi.md/local`）や OwnCloud 互換 `rclone` WebDAV 暗号化クラウド保管庫とシームレスに連携できます。

- **Web & Extension Overview**: [https://imi.md/extension?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja](https://imi.md/extension?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja](https://imi.md/local?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja](https://imi.md/docs?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja](https://imi.md/security?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja](https://imi.md/faq?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja) · [https://imi.md/privacy?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja](https://imi.md/privacy?lang=ja&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ja)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

# Security, Permissions & Privacy Architecture

`imi.md AI Markdown & Citation Archiver` is engineered around **strict user-triggered execution, zero remote code, and 100% offline local file rendering**.

## 1. Cryptographic Release Verification

Every production ZIP published under [GitHub Releases](https://github.com/imi-md/extension-releases/releases) is deterministically packaged from our verified production Manifest V3 bundle (`dist-prod/`, zero `localhost` origins, zero source maps) and accompanied by `SHA256SUMS.txt`.

Always verify your downloaded archive before loading it unpacked:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows PowerShell
Get-FileHash .\imi-md-chrome-extension-v0.2.1.zip -Algorithm SHA256
```

## 2. Zero Remote Code & Zero External CDNs

- **20 Bundled KaTeX Fonts**: All `.woff2` math fonts reside inside `assets/katex-fonts/` within the extension archive.
- **Origin-Isolated Mermaid Sandbox**: Diagrams render inside `sandbox/mermaid-renderer.html` under Manifest V3 `sandbox.pages` isolation (zero access to `chrome.*` APIs, cookies, or web origins, and zero network requests).
- **Zero Third-Party Analytics SDKs**: No Google Tag Manager, Sentry, Segment, or external script tags are bundled inside the extension.

## 3. Minimal Manifest V3 Permissions

| Permission / Host | Scope | Exact Runtime Boundary |
| :--- | :--- | :--- |
| `storage` | Local device only | Stores reader preferences, offline Markdown library index, batch checkpoints, and optional scoped `imi_pat_*` token in `chrome.storage.local` / `chrome.storage.session` (never `chrome.storage.sync`). |
| `alarms` | Maintenance & Batch Sync | Purges expired temporary preview bundles every 5 minutes and manages user-started Batch Sync recovery timers. |
| `tabs` | User-initiated navigation | Opens post-install welcome guide once, opens Local Markdown Workspace or account pairing tab, and monitors user-started Batch Sync worker tabs. |
| `file:///*` | **Opt-in (disabled by default)** | Inactive until the user manually toggles **Allow access to file URLs** in browser extension details. Strictly scoped via `include_globs` to Markdown extensions (`.md`, `.markdown`, `.mdown`, `.mkd`, `.mkdn`, `.mdx`). Renders 100% offline with **zero network requests and zero telemetry**. |
| 4 AI Platforms (`chatgpt.com`, `claude.ai`, `gemini.google.com`, `perplexity.ai`) | User-triggered only | Injects "Save to imi.md" controls and extracts conversation DOM/attachments **only** when you click Save, run Batch Sync, or enable Auto-Follow on a specific thread. Never scrapes background tabs or browsing history. |
| `imi.md` / `quni.md` | First-party vault & local sync | Pairs your account via `/app/extension-connect`, bridges browser-local sync with `https://imi.md/local` (zero server upload), uploads user-requested encrypted cloud archives, and forwards optional PII-free feature-count telemetry (which can be disabled anytime in Popup settings). |

## 4. Built-in Pre-Share Privacy Guardrails

- **Prompt & Reasoning Redaction**: When creating public academic citation links, your original user prompts and model thinking blocks are stripped by default unless explicitly opted in.
- **Local Secret Scanner**: Scans Markdown on-device before cloud share creation to flag accidental OpenAI/Anthropic/AWS API keys, GitHub PATs, JWTs, or PEM private keys.

## 5. Reporting Security Issues

If you discover a security or privacy vulnerability in the extension or `imi.md`, please report it responsibly to **support@imi.md** (Subject: `[Security] imi.md Extension`). Full architectural details are published at [https://imi.md/security](https://imi.md/security) and [https://imi.md/privacy](https://imi.md/privacy).

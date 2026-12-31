# Changelog

All notable production releases of **imi.md AI Markdown & Citation Archiver** distributed via this repository, Chrome Web Store, and Microsoft Edge Add-ons.

---

## [v0.2.1] — 2026-12-31

- **Package**: `imi-md-chrome-extension-v0.2.1.zip` (`2,674,214` bytes, 138 entries)
- **SHA-256**: `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012`

### Added
- **12 Built-in UI Languages & 13 Store Locales**: Added German, French, Spanish, Italian, Portuguese, Dutch, and Polish alongside English, Simplified Chinese, Traditional Chinese, Japanese, and Korean.
- **Opt-Out PII-Free Usage Statistics Toggle**: Added a clear toggle inside the toolbar Popup settings to enable or disable anonymous feature-count statistics anytime (`file://` local Markdown previews remain strictly zero-network and zero-telemetry).

### Improved & Fixed
- **Decoupled Direct-API Batch Sync Engine**: Refactored historical Batch Sync across ChatGPT, Claude, Perplexity, and Gemini with per-platform isolated state, Port keepalive/abort guards, and dual-stage capture/upload pipelines.
- **Peaceful Coexistence Favicon Sync**: Synchronized `file://` `<head>` favicons cleanly with `HostDisplayMode` when switching between `imi.md` and other installed Markdown viewer extensions.
- **Hardened Local Storage & Production Bundle**: Stripped all `localhost` development endpoints and hid the dev environment bar in production builds.

---

## [v0.2.0] — 2026-12-28

### Added
- **100% Offline Local `file://` Markdown Viewer & Workspace**: Direct browser rendering for local `.md` files with 20 packaged KaTeX `.woff2` math fonts, isolated Manifest V3 offline Mermaid diagram sandbox (`sandbox/mermaid-renderer.html`), YAML frontmatter cards, interactive TOC, note backlinks, image lightbox, table CSV export, and clean white-paper vector PDF export with clickable H1–H3 bookmarks.
- **Multi-Extension Peaceful Coexistence Switcher**: Detects other installed Markdown viewer extensions on `file://` pages and lets users switch preferred viewers cleanly with one click.
- **Two-Way Device-Local Sync with `imi.md/local`**: Syncs offline browser library notes silently with `https://imi.md/local` on the same browser with zero server upload.
- **Enhanced ChatGPT Deep Research & Multi-Line Prompts**: Preserved `pre-wrap` prompt newlines and Deep Research report widgets.

---

## [v0.1.0] — 2026-12-28

### Added
- Initial Manifest V3 production release supporting one-click Markdown archiving from **Google Gemini**, **ChatGPT**, **Claude**, and **Perplexity** (replies, full threads, selective turns, Artifacts, Canvas, Pages).
- Academic citation generator (**APA**, **MLA**, **Chicago**, **BibTeX**) with verifiable **SHA-256** content fingerprints, default prompt redaction, and on-device **Secret Scanner**.

<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md AI 대화 아카이브 및 오프라인 Markdown 뷰어</h1>
  <p><strong>Gemini, ChatGPT, Claude, Perplexity 대화를 인용과 함께 저장하고, 로컬 Markdown 파일을 수식·다이어그램·PDF 내보내기로 오프라인 미리보기하세요.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">최신 릴리스 (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">보안 및 권한 안내</a> ·
    <a href="https://imi.md/extension?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko">공식 웹사이트</a> ·
    <a href="https://imi.md/local?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko">무가입 웹 워크벤치 (/local)</a>
  </p>
</div>

![imi.md AI 대화 아카이브 및 오프라인 Markdown 뷰어](../assets/ko/promo-marquee-1400x560.png)

---

## 공식 오프라인 배포 및 SHA-256 검증 저장소

이 저장소는 Chrome 웹 스토어 및 Microsoft Edge 추가 기능 스토어에 제출된 프로덕션 빌드와 바이트 단위로 동일한 Manifest V3 패키지(20개 내장 KaTeX 수식 글꼴 및 격리된 Mermaid 샌드박스 포함, 원격 코드 및 외부 CDN 제로)를 SHA-256 체크섬과 함께 배포합니다. **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi**(Chromium 114+)를 모두 지원합니다.

---

## 1. 다운로드 및 SHA-256 무결성 검증 (`v0.2.1` — 2026-12-31)

| 릴리스 파일 | 직접 다운로드 | 크기 | SHA-256 해시 / 용도 |
| :--- | :--- | :--- | :--- |
| **버전 명시 프로덕션 ZIP *(권장)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **고정 파일명 최신 ZIP *(스크립트용)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **GNU SHA-256 체크섬 목록** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **기계 판독용 릴리스 메타데이터** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### 터미널 원라이너: 다운로드, SHA-256 검증 및 압축 해제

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

## 2. 그림으로 보는 오프라인 설치 가이드 (Chrome / Edge 공통)

![Step 1](../assets/ko/tutorial-step1-install.png)

1. **영구적인 고정 폴더에 압축 해제**: `imi-md-chrome-extension-v0.2.1.zip`을 `~/Extensions/imi-md` 등 삭제되지 않는 고정 폴더에 풀고 바로 아래에 `manifest.json`이 있는지 확인하세요(**설치 후 폴더를 삭제하지 마세요**).
2. **개발자 모드 켜기**: 주소창에 `chrome://extensions`(Edge는 `edge://extensions`)를 입력하고 우측 상단 **"개발자 모드"**를 켭니다.
3. **"압축해제된 확장 프로그램을 로드합니다" 클릭**: 압축을 푼 `imi-md` 폴더를 선택한 뒤 도구 모음에 **imi.md** 아이콘을 고정하세요.

> **데이터 손실 없는 업그레이드 팁**: 새 버전이 출시되면 기존 확장 프로그램을 제거하지 말고 **동일한 폴더 경로**(`~/Extensions/imi-md`)에 새 ZIP 파일을 덮어써 압축 해제한 뒤 `chrome://extensions`에서 **새로고침(`↻`)** 아이콘을 누르세요. 로컬 라이브러리, 테마 설정, 연결된 계정 토큰이 100% 그대로 유지됩니다.

---

## 3. `file://` 로컬 `.md` 완전 오프라인 렌더링 켜기 (네트워크 요청 0)

![Step 2](../assets/ko/tutorial-step2-file-urls.png)

1. `chrome://extensions`(또는 `edge://extensions`)에서 **imi.md** 카드의 **"세부정보"**를 클릭합니다.
2. 아래로 스크롤하여 **"파일 URL에 대한 액세스 허용"** 스위치를 켭니다.
3. 컴퓨터의 `.md` / `.mdx` 파일을 브라우저로 직접 열거나 끌어다 놓으면(`file:///path/to/note.md`) **외부 네트워크 요청 0건**으로 KaTeX 수식, 격리된 Mermaid 다이어그램, 목차(TOC), 다른 뷰어와의 공존 전환, 클릭 가능한 북마크 벡터 PDF 인쇄를 100% 오프라인으로 사용할 수 있습니다.

---

## 4. 주요 기능 및 스크린샷

| 100% 오프라인 로컬 Markdown 리더 및 워크스페이스 | 4대 AI 대화 고정밀 아카이빙 및 학술 인용 카드 |
| :---: | :---: |
| ![100% 오프라인 로컬 Markdown 리더 및 워크스페이스](../assets/ko/screenshot-2-local-markdown.png) | ![4대 AI 대화 고정밀 아카이빙 및 학술 인용 카드](../assets/ko/screenshot-3-ai-capture.png) |

| 도구 모음 제어판 (12개 언어 UI 내장) | 크로스 플랫폼 대화 기록 일괄 동기화 |
| :---: | :---: |
| ![도구 모음 제어판 (12개 언어 UI 내장)](../assets/ko/screenshot-4-popup.png) | ![크로스 플랫폼 대화 기록 일괄 동기화](../assets/ko/screenshot-5-batch-sync.png) |

imi.md AI 대화 아카이브 및 오프라인 Markdown 뷰어는 Gemini, ChatGPT, Claude, Perplexity 대화의 원클릭 아카이빙과 로컬 Markdown 파일 오프라인 뷰어를 하나의 가벼운 확장 프로그램으로 통합했습니다.

### AI 대화 고정밀 아카이빙

- 유연한 저장 방식: 단일 답변, 전체 스레드, 선택한 대화 턴, 심층 리서치 보고서, 사이드 패널 문서(Artifacts, Canvas, Pages 등)를 원클릭으로 저장합니다.
- 원본 서식 완벽 유지: 제목, 코드 블록, 표, 수식, Mermaid 다이어그램, 벡터 도표, 생성 이미지, 번호 매김 참고문헌을 깨짐 없이 보존합니다.
- 대화 자동 추적: 진행 중인 리서치 스레드에서 자동 추적을 켜면 새 답변이 같은 아카이브 문서에 자동으로 업데이트됩니다.
- 일괄 기록 동기화: 과거 AI 대화 목록을 스캔하고 필터링해 실시간 진행률 확인 및 일시 정지·재개와 함께 증분 백업할 수 있습니다.
- 즉시 학술 인용 링크: APA, MLA, Chicago, BibTeX 인용 원클릭 복사와 검증 가능한 SHA-256 콘텐츠 지문이 포함된 영구 읽기 링크를 생성합니다.
- 공유 전 개인정보 보호: 공개 링크 생성 시 원본 프롬프트와 추론 블록을 기본으로 가려주며, 게시 전 실수로 포함된 API 키나 비밀 자격 증명을 로컬에서 미리 검사합니다.

### 오프라인 로컬 Markdown 리더 및 워크스페이스

- Chrome에서 로컬 파일 직접 열기: Chrome 확장 프로그램 세부정보에서 "파일 URL에 대한 액세스 허용"을 켜면 세리프/산세리프 서체와 라이트/다크 테마로 로컬 Markdown 파일을 오프라인 렌더링합니다.
- 내장 오프라인 수식 및 다이어그램: 내장 글꼴로 수식을 렌더링하고 외부 네트워크 요청 없는 격리된 보기에서 Mermaid 다이어그램을 오프라인으로 표시합니다.
- 집중 읽기 및 내보내기 도구: 문서 속성 요약, 인터랙티브 목차, 노트 백링크, 이미지 라이트박스, 표 내보내기, 클릭 가능한 북마크가 포함된 깔끔한 벡터 PDF 인쇄를 지원합니다.
- 다른 뷰어 확장과 평화로운 공존: 이미 다른 Markdown 뷰어를 사용 중이더라도 충돌 없이 언제든 원하는 뷰어로 전환할 수 있습니다.
- 기기 내 워크스페이스 양방향 동기화: 브라우저 오프라인 라이브러리에 저장한 파일은 서버 업로드 없이 같은 기기의 imi.md/local과 동기화됩니다. 클라우드 보관함 업로드는 사용자가 직접 동기화를 선택할 때만 암호화 전송됩니다.
- 12개 인터페이스 언어 지원: 한국어, 영어, 중국어(간체·번체), 일본어 및 7개 유럽 언어를 언제든 전환할 수 있습니다.

### v0.2.1 새로운 기능

- 유럽 7개 언어를 추가하여 총 12개 언어 인터페이스를 지원합니다.
- 플랫폼별 설정 격리와 고속·고안정 파이프라인으로 크로스 플랫폼 일괄 동기화를 대폭 개선했습니다.
- 로컬 저장소 격리 및 파일 미리보기 보안 경계를 강화하고, 팝업에서 선택형 익명 사용 통계를 언제든 켜고 끌 수 있도록 했습니다.

### 개인정보 보호 및 제어

이 확장 프로그램은 백그라운드에서 AI 대화를 몰래 수집하거나 로컬 파일을 자동 업로드하지 않습니다. 선택형 익명 사용 통계에는 개인정보나 문서 내용이 포함되지 않으며 팝업에서 언제든 끌 수 있습니다.

### 웹사이트: https://imi.md/extension

### 도움말 및 FAQ: https://imi.md/faq

### 개인정보 처리방침: https://imi.md/privacy

### 문의: support@imi.md

---

## 5. 순수 텍스트 생태계, 개인정보 보호 및 지원

`imi.md`는 독점 블록 JSON 잠금을 거부하며 모든 노트와 첨부파일을 표준 `.md` 파일로 보존합니다. 가입이 필요 없는 브라우저 로컬 OPFS 워크벤치(`imi.md/local`) 및 `rclone` 호환 암호화 WebDAV 클라우드 보관함과 완벽하게 연동됩니다.

- **Web & Extension Overview**: [https://imi.md/extension?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko](https://imi.md/extension?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko](https://imi.md/local?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko](https://imi.md/docs?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko](https://imi.md/security?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko](https://imi.md/faq?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko) · [https://imi.md/privacy?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko](https://imi.md/privacy?lang=ko&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_ko)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

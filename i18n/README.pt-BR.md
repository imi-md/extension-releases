<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md Arquivador IA Markdown e Citações</h1>
  <p><strong>Arquive conversas do Gemini, ChatGPT, Claude e Perplexity com citações e visualize arquivos Markdown offline com fórmulas e PDF.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <strong>Português (BR)</strong> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Versão mais recente (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">Segurança e permissões</a> ·
    <a href="https://imi.md/extension?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br">Site oficial</a> ·
    <a href="https://imi.md/local?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br">Workbench Web sem cadastro (/local)</a>
  </p>
</div>

![imi.md Arquivador IA Markdown e Citações](../assets/pt_BR/promo-marquee-1400x560.png)

---

## Repositório oficial de distribuição offline e verificação SHA-256

Este repositório distribui pacotes Manifest V3 de produção verificados por SHA-256 do **imi.md Arquivador IA Markdown e Citações** (idênticos byte a byte às versões da Chrome Web Store e Microsoft Edge Add-ons: 20 fontes KaTeX integradas, sandbox Mermaid isolado, zero código remoto e zero CDNs externas). Compatível com **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi** e **Chromium 114+**.

---

## 1. Download e verificação SHA-256 (`v0.2.1` — 2026-12-31)

| Arquivo da release | Download direto | Tamanho | Hash SHA-256 / Finalidade |
| :--- | :--- | :--- | :--- |
| **ZIP de produção com versão *(Recomendado)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **ZIP com URL estável *(para scripts)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Checksums GNU SHA-256** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Metadados JSON legíveis por máquina** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Terminal em um comando: baixar, verificar SHA-256 e extrair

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

## 2. Guia ilustrado de instalação offline (Chrome / Edge)

![Step 1](../assets/pt_BR/tutorial-step1-install.png)

1. **Extrair em uma pasta permanente**: Extraia `imi-md-chrome-extension-v0.2.1.zip` em uma pasta fixa (ex. `~/Extensions/imi-md`) contendo `manifest.json` na raiz (**não exclua esta pasta após instalar**).
2. **Ativar o Modo do desenvolvedor**: Abra `chrome://extensions` (ou `edge://extensions`) e ative **«Modo do desenvolvedor»**.
3. **Clicar em «Carregar sem compactação»**: Selecione a pasta `imi-md` extraída e fixe o ícone **imi.md** na barra do navegador.

> **Atualização sem perda de dados**: Para atualizar preservando sua biblioteca offline, tema e conta conectada, extraia e sobrescreva os novos arquivos na **mesma pasta** (`~/Extensions/imi-md`) e clique em **Recarregar (`↻`)** em `chrome://extensions`.

---

## 3. Ativar leitura local `file://` de Markdown 100% offline (`0` chamadas de rede)

![Step 2](../assets/pt_BR/tutorial-step2-file-urls.png)

1. Em `chrome://extensions` (ou `edge://extensions`), clique em **«Detalhes»** no cartão do **imi.md**.
2. Ative a opção **«Permitir acesso aos URLs do arquivo»**.
3. Abra ou arraste qualquer arquivo `.md` ou `.mdx` local para o navegador (`file:///caminho/nota.md`): renderização **100% offline** com fórmulas KaTeX, diagramas Mermaid isolados, sumário interativo, convivência harmoniosa com outros visualizadores e exportação em PDF vetorial com marcadores.

---

## 4. Recursos detalhados e capturas de tela

| Leitor e espaço Markdown local 100% offline | Arquivamento de IA (4 plataformas) e citações acadêmicas |
| :---: | :---: |
| ![Leitor e espaço Markdown local 100% offline](../assets/pt_BR/screenshot-2-local-markdown.png) | ![Arquivamento de IA (4 plataformas) e citações acadêmicas](../assets/pt_BR/screenshot-3-ai-capture.png) |

| Central de controle popup (12 idiomas integrados) | Sincronização histórica em lote multiplataforma |
| :---: | :---: |
| ![Central de controle popup (12 idiomas integrados)](../assets/pt_BR/screenshot-4-popup.png) | ![Sincronização histórica em lote multiplataforma](../assets/pt_BR/screenshot-5-batch-sync.png) |

imi.md Arquivador IA Markdown e Citações reúne dois fluxos essenciais em uma extensão leve: arquivamento em um clique no Gemini, ChatGPT, Claude e Perplexity, além de um leitor offline para arquivos Markdown no seu computador.

### ARQUIVE CONVERSAS DE IA

- Salvamento flexível: capture com um clique uma resposta individual, a conversa inteira, turnos selecionados, relatórios Deep Research ou documentos do painel lateral (como Artifacts, Canvas e Pages).
- Formatação preservada: mantém títulos, blocos de código, tabelas, fórmulas matemáticas, diagramas Mermaid, gráficos vetoriais, imagens geradas e referências numeradas sem quebrar o layout.
- Acompanhamento automático: ative o modo ao vivo em conversas em andamento para que novas respostas atualizem automaticamente a mesma nota arquivada.
- Sincronização em lote do histórico: escaneie, filtre e faça backup incremental de conversas antigas com progresso em tempo real e controle de pausa ou retomada.
- Links de citação acadêmica: crie links permanentes de leitura com citações prontas para copiar em APA, MLA, Chicago e BibTeX e impressão digital verificável SHA-256.
- Proteção antes de compartilhar: oculta por padrão seus prompts originais e blocos de raciocínio em links públicos, além de verificar localmente chaves de API ou credenciais acidentais.

### LEITOR MARKDOWN LOCAL OFFLINE

- Abra arquivos locais no Chrome: ative «Permitir acesso aos URLs do arquivo» nos detalhes da extensão para ler arquivos Markdown offline com tipografia acadêmica, fontes serif ou sans-serif e tema claro ou escuro.
- Matemática e diagramas offline: renderiza equações com fontes integradas e diagramas Mermaid offline em uma visualização isolada sem chamadas de rede externas.
- Ferramentas de leitura focadas: resumo de metadados, sumário interativo, backlinks entre notas, lightbox de imagens, exportação de tabelas e impressão em PDF vetorial com marcadores clicáveis.
- Convivência harmoniosa: se você já usa outro visualizador Markdown, pode alternar entre eles sem conflitos a qualquer momento.
- Sincronização local no dispositivo: salve arquivos na biblioteca offline do navegador para mantê-los sincronizados com imi.md/local no mesmo dispositivo sem enviar dados para nenhum servidor. O envio ao cofre criptografado na nuvem acontece apenas quando você solicita.
- 12 idiomas integrados: alterne livremente entre português, inglês, alemão, francês, espanhol, italiano, holandês, polonês, chinês simplificado, chinês tradicional, japonês e coreano.

### NOVIDADES DA VERSÃO 0.2.1

- Suporte ampliado para 12 idiomas com 7 novas localizações europeias.
- Sincronização em lote multiplataforma aprimorada com maior velocidade, configurações isoladas por plataforma e retomada mais estável.
- Isolamento reforçado do armazenamento local e novo botão no popup para ativar ou desativar estatísticas de uso anônimas.

### PRIVACIDADE E CONTROLE

A extensão nunca lê conversas em segundo plano nem envia arquivos locais automaticamente. As estatísticas de uso anônimas opcionais não contêm dados pessoais nem conteúdo de documentos e podem ser desativadas a qualquer momento no popup.

### Site: https://imi.md/extension

### Ajuda e FAQ: https://imi.md/faq

### Política de privacidade: https://imi.md/privacy

### Contato: support@imi.md

---

## 5. Ecossistema em texto puro, privacidade e suporte

O `imi.md` rejeita formatos proprietários fechados: todas as notas permanecem arquivos `.md` padrão compatíveis com o espaço local OPFS sem cadastro (`imi.md/local`) e com o cofre WebDAV criptografado via `rclone`.

- **Web & Extension Overview**: [https://imi.md/extension?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br](https://imi.md/extension?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br](https://imi.md/local?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br](https://imi.md/docs?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br](https://imi.md/security?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br](https://imi.md/faq?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br) · [https://imi.md/privacy?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br](https://imi.md/privacy?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_br)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

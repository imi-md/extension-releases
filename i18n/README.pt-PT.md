<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md Arquivador IA Markdown e Citações</h1>
  <p><strong>Arquive conversas do Gemini, ChatGPT, Claude e Perplexity com citações e visualize ficheiros Markdown offline com fórmulas e PDF.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <strong>Português (PT)</strong> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Versão mais recente (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">Segurança e permissões</a> ·
    <a href="https://imi.md/extension?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt">Website oficial</a> ·
    <a href="https://imi.md/local?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt">Espaço Web sem registo (/local)</a>
  </p>
</div>

![imi.md Arquivador IA Markdown e Citações](../assets/pt_BR/promo-marquee-1400x560.png)

---

## Repositório oficial de distribuição offline e verificação SHA-256

Este repositório distribui pacotes Manifest V3 de produção verificados por SHA-256 do **imi.md Arquivador IA Markdown e Citações** (idênticos byte a byte às submissões da Chrome Web Store e Microsoft Edge Add-ons: 20 tipos de letra KaTeX integrados, sandbox Mermaid isolada, zero código remoto e zero CDNs externas). Compatível com **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi** e **Chromium 114+**.

---

## 1. Transferência e verificação SHA-256 (`v0.2.1` — 2026-12-31)

| Ficheiro de lançamento | Transferência direta | Tamanho | Hash SHA-256 / Finalidade |
| :--- | :--- | :--- | :--- |
| **ZIP de produção com versão *(Recomendado)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **ZIP com URL estável *(para scripts)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Somas de verificação GNU SHA-256** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Metadados JSON legíveis por máquina** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Comando único no terminal: transferir, verificar SHA-256 e extrair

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

1. **Extrair numa pasta permanente**: Extraia `imi-md-chrome-extension-v0.2.1.zip` para uma diretoria fixa (ex. `~/Extensions/imi-md`) com `manifest.json` na raiz (**não elimine esta pasta após a instalação**).
2. **Ativar o Modo de programador**: Abra `chrome://extensions` (ou `edge://extensions`) e ative **«Modo de programador»** / **«Modo do desenvolvedor»**.
3. **Clicar em «Carregar expandida» / «Carregar sem compactação»**: Selecione a pasta `imi-md` extraída e fixe o ícone **imi.md** na barra de ferramentas.

> **Atualizações sem perda de dados**: Para atualizar mantendo a sua biblioteca offline, preferências e conta associada, extraia e substitua os ficheiros na **mesma pasta** (`~/Extensions/imi-md`) e clique em **Recarregar (`↻`)** em `chrome://extensions`.

---

## 3. Ativar leitura local `file://` de Markdown 100% offline (`0` pedidos de rede)

![Step 2](../assets/pt_BR/tutorial-step2-file-urls.png)

1. Em `chrome://extensions` (ou `edge://extensions`), clique em **«Detalhes»** no cartão do **imi.md**.
2. Ative a opção **«Permitir acesso a URLs de ficheiros»**.
3. Abra ou arraste qualquer ficheiro `.md` ou `.mdx` local para o navegador (`file:///caminho/nota.md`): apresentação **100% offline** com equações KaTeX, diagramas Mermaid isolados, índice interativo, convivência sem conflitos com outros leitores e impressão em PDF vetorial com marcadores.

---

## 4. Funcionalidades principais e capturas de ecrã

| Leitor Markdown local 100% offline | Arquivamento de IA (4 plataformas) e citações académicas |
| :---: | :---: |
| ![Leitor Markdown local 100% offline](../assets/pt_BR/screenshot-2-local-markdown.png) | ![Arquivamento de IA (4 plataformas) e citações académicas](../assets/pt_BR/screenshot-3-ai-capture.png) |

| Painel de controlo popup (12 idiomas integrados) | Sincronização histórica em lote multiplataforma |
| :---: | :---: |
| ![Painel de controlo popup (12 idiomas integrados)](../assets/pt_BR/screenshot-4-popup.png) | ![Sincronização histórica em lote multiplataforma](../assets/pt_BR/screenshot-5-batch-sync.png) |

imi.md Arquivador IA Markdown e Citações reúne dois fluxos essenciais numa extensão leve: arquivamento num clique a partir do Gemini, ChatGPT, Claude e Perplexity, bem como um leitor offline para ficheiros Markdown no seu computador.

### ARQUIVE CONVERSAS DE IA

- Gravação flexível: capture num clique uma resposta individual, toda a conversa, turnos selecionados, relatórios Deep Research ou documentos do painel lateral (como Artifacts, Canvas e Pages).
- Formatação preservada: mantém títulos, blocos de código, tabelas, fórmulas matemáticas, diagramas Mermaid, ilustrações vetoriais, imagens geradas e referências numeradas sem quebrar a apresentação.
- Acompanhamento automático: ative o acompanhamento em direto numa conversa ativa para que novas respostas atualizem automaticamente a mesma nota arquivada.
- Sincronização em lote do histórico: analise, filtre e faça cópias incrementais das suas conversas anteriores com progresso em tempo real e controlo de pausa ou retoma.
- Ligações de citação académica: crie ligações permanentes de leitura com citações prontas a copiar em APA, MLA, Chicago e BibTeX e impressão digital verificável SHA-256.
- Proteção antes de partilhar: oculta por predefinição os seus prompts originais e blocos de raciocínio em ligações públicas, e verifica localmente chaves de API ou credenciais acidentais.

### LEITOR MARKDOWN LOCAL OFFLINE

- Abra ficheiros locais no Chrome: ative «Permitir acesso a URLs de ficheiros» nos detalhes da extensão para ler ficheiros Markdown offline com tipografia académica cuidada, tipos de letra serif ou sans-serif e tema claro ou escuro.
- Matemática e diagramas offline: apresenta equações com tipos de letra integrados e renderiza diagramas Mermaid offline numa vista isolada sem pedidos externos.
- Ferramentas de leitura focadas: resumo de metadados, índice interativo, ligações inversas entre notas, lightbox de imagens, exportação de tabelas e impressão em PDF vetorial com marcadores clicáveis.
- Convivência sem conflitos: se já utiliza outro visualizador Markdown, pode alternar livremente entre leitores a qualquer momento.
- Sincronização local no dispositivo: guarde ficheiros na biblioteca offline do navegador para os manter sincronizados com imi.md/local no mesmo dispositivo sem carregar nada para servidores externos. O carregamento para o cofre encriptado na nuvem acontece apenas quando o escolhe explicitamente.
- 12 idiomas integrados: alterne livremente entre português, inglês, alemão, francês, espanhol, italiano, neerlandês, polaco, chinês simplificado, chinês tradicional, japonês e coreano.

### NOVIDADES DA VERSÃO 0.2.1

- Suporte alargado a 12 idiomas com 7 novas localizações europeias.
- Sincronização em lote multiplataforma melhorada com maior rapidez, definições isoladas por plataforma e recuperação mais fiável.
- Isolamento reforçado do armazenamento local e novo interruptor no popup para ativar ou desativar estatísticas de utilização anónimas.

### PRIVACIDADE E CONTROLO

A extensão nunca lê conversas em segundo plano nem carrega ficheiros locais automaticamente. As estatísticas de utilização anónimas opcionais não contêm dados pessoais nem conteúdos de documentos e podem ser desativadas a qualquer momento no popup.

### Website: https://imi.md/extension

### Ajuda e FAQ: https://imi.md/faq

### Política de privacidade: https://imi.md/privacy

### Contacto: support@imi.md

---

## 5. Ecossistema de texto simples, privacidade e suporte

O `imi.md` recusa qualquer bloqueio proprietário: todas as notas permanecem ficheiros `.md` padrão compatíveis com o espaço local OPFS sem registo (`imi.md/local`) e com o cofre WebDAV encriptado via `rclone`.

- **Web & Extension Overview**: [https://imi.md/extension?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt](https://imi.md/extension?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt](https://imi.md/local?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt](https://imi.md/docs?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt](https://imi.md/security?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt](https://imi.md/faq?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt) · [https://imi.md/privacy?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt](https://imi.md/privacy?lang=pt&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_pt_pt)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

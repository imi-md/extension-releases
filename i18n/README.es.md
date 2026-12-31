<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md Archivador IA Markdown y Citas</h1>
  <p><strong>Archiva chats de Gemini, ChatGPT, Claude y Perplexity con citas y abre archivos Markdown locales sin conexión con fórmulas y PDF.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><a href="./README.fr.md">Français</a> · <strong>Español</strong> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Última versión (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">Seguridad y permisos</a> ·
    <a href="https://imi.md/extension?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es">Sitio web oficial</a> ·
    <a href="https://imi.md/local?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es">Espacio Web sin registro (/local)</a>
  </p>
</div>

![imi.md Archivador IA Markdown y Citas](../assets/es/promo-marquee-1400x560.png)

---

## Repositorio oficial de distribución sin conexión y verificación SHA-256

Este repositorio distribuye paquetes Manifest V3 de producción verificados con SHA-256 de **imi.md Archivador IA Markdown y Citas** (idénticos byte a byte a los publicados en Chrome Web Store y Microsoft Edge Add-ons: 20 fuentes KaTeX locales, sandbox Mermaid aislado, cero código remoto y cero CDN externas). Compatible con **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi** y **Chromium 114+**.

---

## 1. Descarga y verificación SHA-256 (`v0.2.1` — 2026-12-31)

| Archivo de lanzamiento | Descarga directa | Tamaño | Checksum SHA-256 / Uso |
| :--- | :--- | :--- | :--- |
| **ZIP de producción con versión *(Recomendado)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **ZIP con URL estable *(para scripts)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Sumas de verificación GNU SHA-256** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Metadatos JSON legibles por máquina** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Terminal en un paso: descargar, verificar SHA-256 y descomprimir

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

## 2. Guía ilustrada de instalación sin conexión (Chrome / Edge)

![Step 1](../assets/es/tutorial-step1-install.png)

1. **Extraer en una carpeta permanente**: Descomprime `imi-md-chrome-extension-v0.2.1.zip` en un directorio fijo (ej. `~/Extensions/imi-md`) con `manifest.json` directamente en la raíz (**no elimines esta carpeta tras instalar**).
2. **Activar el Modo de desarrollador**: Abre `chrome://extensions` (o `edge://extensions`) y activa **«Modo de desarrollador»**.
3. **Pulsar «Cargar descomprimida»**: Selecciona la carpeta `imi-md` extraída y fija el icono de **imi.md** en tu barra de herramientas.

> **Actualización sin pérdida de datos**: Para actualizar conservando tu biblioteca local, ajustes y cuenta vinculada, descomprime y sobrescribe la nueva versión en **la misma carpeta** (`~/Extensions/imi-md`) y pulsa **Actualizar (`↻`)** en `chrome://extensions`.

---

## 3. Activar lectura local `file://` de Markdown 100 % sin conexión (`0` peticiones de red)

![Step 2](../assets/es/tutorial-step2-file-urls.png)

1. En `chrome://extensions` (o `edge://extensions`), haz clic en **«Detalles»** dentro de la tarjeta de **imi.md**.
2. Activa la opción **«Permitir acceso a las URL de archivo»**.
3. Abre o arrastra cualquier archivo `.md` o `.mdx` local al navegador (`file:///ruta/nota.md`): renderizado **100 % sin conexión** con fórmulas KaTeX, diagramas Mermaid aislados, tabla de contenidos, convivencia con otros visores e impresión en PDF vectorial con marcadores.

---

## 4. Características principales y capturas

| Lector y espacio Markdown local 100 % sin conexión | Archivado de IA (4 plataformas) y citas académicas |
| :---: | :---: |
| ![Lector y espacio Markdown local 100 % sin conexión](../assets/es/screenshot-2-local-markdown.png) | ![Archivado de IA (4 plataformas) y citas académicas](../assets/es/screenshot-3-ai-capture.png) |

| Panel de control en barra (12 idiomas integrados) | Sincronización histórica por lotes multiplataforma |
| :---: | :---: |
| ![Panel de control en barra (12 idiomas integrados)](../assets/es/screenshot-4-popup.png) | ![Sincronización histórica por lotes multiplataforma](../assets/es/screenshot-5-batch-sync.png) |

imi.md Archivador IA Markdown y Citas combina dos flujos de trabajo esenciales en una extensión ligera: archivado en un clic desde Gemini, ChatGPT, Claude y Perplexity, junto con un lector sin conexión para archivos Markdown en tu ordenador.

### ARCHIVA CONVERSACIONES DE IA

- Guardado flexible: captura en un clic una respuesta individual, una conversación completa, turnos seleccionados, informes de Deep Research o documentos del panel lateral (como Artifacts, Canvas y Pages).
- Formato impecable: conserva encabezados, bloques de código, tablas, fórmulas matemáticas, diagramas Mermaid, gráficos vectoriales, imágenes generadas y referencias numeradas sin perder el diseño.
- Seguimiento automático: activa el seguimiento en vivo en conversaciones activas para que las nuevas respuestas actualicen automáticamente la misma nota archivada.
- Sincronización por lotes: escanea, filtra y respalda de forma incremental tu historial de conversaciones con progreso en tiempo real y control de pausa o reanudación.
- Enlaces con citas académicas: genera enlaces permanentes de lectura con citas listas para copiar en APA, MLA, Chicago y BibTeX más una huella verificable SHA-256.
- Protección antes de compartir: oculta por defecto tus prompts originales y bloques de razonamiento al crear enlaces públicos, y revisa localmente si hay claves API o credenciales accidentales.

### LECTOR MARKDOWN LOCAL SIN CONEXIÓN

- Abre archivos locales en Chrome: activa «Permitir acceso a las URL de archivo» en los detalles de la extensión para leer archivos Markdown sin conexión con tipografía académica clara, fuentes serif o sans-serif y tema claro u oscuro.
- Fórmulas y diagramas integrados: muestra ecuaciones matemáticas con fuentes incluidas y renderiza diagramas Mermaid sin conexión en una vista aislada sin solicitudes externas.
- Herramientas de lectura enfocadas: incluye resumen de metadatos, tabla de contenidos interactiva, enlaces inversos, visor lightbox de imágenes, exportación de tablas e impresión PDF vectorial con marcadores clicables.
- Convivencia sin conflictos: si ya usas otro visor de Markdown, puedes alternar limpiamente entre visores en cualquier momento.
- Sincronización local en el dispositivo: guarda archivos en la biblioteca sin conexión del navegador para mantenerlos sincronizados con imi.md/local en el mismo dispositivo sin subir nada a ningún servidor. Solo se suben a tu bóveda cifrada cuando eliges sincronizar explícitamente.
- 12 idiomas integrados: cambia fácilmente entre español, inglés, alemán, francés, italiano, portugués, neerlandés, polaco, chino simplificado, chino tradicional, japonés y coreano.

### NOVEDADES DE LA VERSIÓN 0.2.1

- Ampliación a 12 idiomas con 7 nuevas localizaciones europeas.
- Sincronización por lotes renovada para mayor velocidad, configuraciones independientes por plataforma y recuperación más fiable.
- Mayor aislamiento del almacenamiento local y un nuevo interruptor en el popup para desactivar cuando quieras las estadísticas de uso anónimas.

### PRIVACIDAD Y CONTROL

La extensión nunca lee tus chats en segundo plano ni sube archivos locales automáticamente. Las estadísticas de uso anónimas opcionales no incluyen datos personales ni contenido de documentos y pueden desactivarse en cualquier momento desde el popup.

### Sitio web: https://imi.md/extension

### Ayuda y FAQ: https://imi.md/faq

### Política de privacidad: https://imi.md/privacy

### Contacto: support@imi.md

---

## 5. Ecosistema de texto plano, privacidad y soporte

`imi.md` evita cualquier bloqueo de formato propietario: tus notas siguen siendo archivos `.md` estándar compatibles con el espacio OPFS local sin cuenta (`imi.md/local`) y sincronización WebDAV cifrada con `rclone`.

- **Web & Extension Overview**: [https://imi.md/extension?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es](https://imi.md/extension?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es](https://imi.md/local?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es](https://imi.md/docs?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es](https://imi.md/security?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es](https://imi.md/faq?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es) · [https://imi.md/privacy?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es](https://imi.md/privacy?lang=es&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_es)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

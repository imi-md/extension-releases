<div align="center">
  <img src="../assets/icon-128.png" width="88" height="88" alt="imi.md icon" />
  <h1>imi.md Archiveur IA Markdown et Citations</h1>
  <p><strong>Archivez vos échanges Gemini, ChatGPT, Claude et Perplexity avec citations et lisez vos fichiers Markdown hors ligne avec PDF.</strong></p>
  <p>
    <a href="../README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a><br/><strong>Français</strong> · <a href="./README.es.md">Español</a> · <a href="./README.it.md">Italiano</a> · <a href="./README.pt-BR.md">Português (BR)</a> · <a href="./README.pt-PT.md">Português (PT)</a> · <a href="./README.nl.md">Nederlands</a> · <a href="./README.pl.md">Polski</a>
  </p>
  <p>
    <a href="https://github.com/imi-md/extension-releases/releases/latest">Dernière version (<code>v0.2.1</code>)</a> ·
    <a href="../SECURITY.md">Sécurité et permissions</a> ·
    <a href="https://imi.md/extension?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr">Site officiel</a> ·
    <a href="https://imi.md/local?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr">Atelier Web sans compte (/local)</a>
  </p>
</div>

![imi.md Archiveur IA Markdown et Citations](../assets/fr/promo-marquee-1400x560.png)

---

## Dépôt officiel de distribution hors ligne & vérification SHA-256

Ce dépôt distribue les archives Manifest V3 de production vérifiées par SHA-256 de **imi.md Archiveur IA Markdown et Citations** (strictement identiques aux paquets Chrome Web Store et Microsoft Edge Add-ons : 20 polices KaTeX locales, bac à sable Mermaid isolé, zéro code distant, zéro CDN externe). Compatible avec **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, **Vivaldi** et **Chromium 114+**.

---

## 1. Téléchargement & vérification SHA-256 (`v0.2.1` — 2026-12-31)

| Fichier de publication | Téléchargement direct | Taille | Empreinte SHA-256 / Usage |
| :--- | :--- | :--- | :--- |
| **Archive ZIP versionnée *(Recommandé)*** | [**`imi-md-chrome-extension-v0.2.1.zip`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/imi-md-chrome-extension-v0.2.1.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **URL stable dernière version *(pour scripts)*** | [**`imi-md-chrome-extension-latest.zip`**](https://github.com/imi-md/extension-releases/releases/latest/download/imi-md-chrome-extension-latest.zip) | `2.55 MiB` (`2,674,214` bytes) | `9809babedbcd5dfac1f9d5103089b2b74c1fdb61b59554f5830083d2b4746012` |
| **Sommes de contrôle GNU SHA-256** | [**`SHA256SUMS.txt`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/SHA256SUMS.txt) | `202` bytes | `shasum -a 256 -c SHA256SUMS.txt` |
| **Métadonnées JSON lisibles par machine** | [**`release-manifest.json`**](https://github.com/imi-md/extension-releases/releases/download/v0.2.1/release-manifest.json) | `1.7 KiB` | JSON release &amp; security metadata |

### Commande terminal : télécharger, vérifier SHA-256 et extraire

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

## 2. Guide illustré d’installation hors ligne (Chrome / Edge)

![Step 1](../assets/fr/tutorial-step1-install.png)

1. **Extraire dans un dossier permanent** : Décompressez `imi-md-chrome-extension-v0.2.1.zip` dans un dossier fixe (ex. `~/Extensions/imi-md`) contenant directement `manifest.json` (**ne supprimez pas ce dossier après l’installation**).
2. **Activer le Mode développeur** : Ouvrez `chrome://extensions` (ou `edge://extensions`) et activez **« Mode développeur »**.
3. **Cliquer sur « Charger l’extension non empaquetée »** : Sélectionnez votre dossier `imi-md` puis épinglez l’icône **imi.md** à la barre d’outils.

> **Mises à jour sans perte de données**: Pour mettre à jour vers une nouvelle version tout en conservant votre bibliothèque locale, vos préférences et votre jeton `imi.md`, extrayez et écrasez les fichiers dans **exactement le même dossier** (`~/Extensions/imi-md`) puis cliquez sur **Actualiser (`↻`)** dans `chrome://extensions`.

---

## 3. Activer le rendu Markdown local `file://` 100 % hors ligne (`0` requête réseau)

![Step 2](../assets/fr/tutorial-step2-file-urls.png)

1. Dans `chrome://extensions` (ou `edge://extensions`), cliquez sur **« Détails »** sur la carte **imi.md**.
2. Activez l’option **« Autoriser l’accès aux URL de fichier »**.
3. Ouvrez ou glissez n’importe quel fichier `.md` ou `.mdx` local dans votre navigateur (`file:///chemin/note.md`) pour un rendu **100 % hors ligne** avec équations KaTeX, diagrammes Mermaid isolés, sommaire interactif, coexistence sans conflit avec d’autres lecteurs et impression PDF vectorielle avec signets.

---

## 4. Fonctionnalités détaillées & captures d’écran

| Lecteur et espace Markdown local 100 % hors ligne | Archivage IA (4 plateformes) & citations académiques |
| :---: | :---: |
| ![Lecteur et espace Markdown local 100 % hors ligne](../assets/fr/screenshot-2-local-markdown.png) | ![Archivage IA (4 plateformes) & citations académiques](../assets/fr/screenshot-3-ai-capture.png) |

| Centre de contrôle popup (12 langues intégrées) | Synchronisation historique par lots multiplateforme |
| :---: | :---: |
| ![Centre de contrôle popup (12 langues intégrées)](../assets/fr/screenshot-4-popup.png) | ![Synchronisation historique par lots multiplateforme](../assets/fr/screenshot-5-batch-sync.png) |

imi.md Archiveur IA Markdown et Citations réunit deux usages essentiels dans une extension légère : l'archivage en un clic depuis Gemini, ChatGPT, Claude et Perplexity, ainsi qu'un lecteur hors ligne pour vos fichiers Markdown locaux.

### ARCHIVER VOS CONVERSATIONS IA

- Sauvegarde flexible : capturez en un clic une réponse unique, un fil complet, des tours sélectionnés, des rapports Deep Research ou des documents latéraux (Artifacts, Canvas, Pages).
- Mise en forme préservée : conserve titres, blocs de code, tableaux, formules mathématiques, diagrammes Mermaid, illustrations vectorielles, images générées et références numérotées sans perte de structure.
- Suivi automatique de discussion : activez le suivi en direct pour qu'une conversation en cours mette automatiquement à jour la même note archivée.
- Synchronisation par lots : analysez, filtrez et sauvegardez de façon incrémentale votre historique de conversations IA avec suivi en temps réel, pause et reprise.
- Liens de citation académique : créez des liens de lecture permanents avec citations prêtes à copier (APA, MLA, Chicago, BibTeX) et empreinte vérifiable SHA-256.
- Garde-fous de confidentialité : masque par défaut vos prompts initiaux et blocs de raisonnement lors d'un partage public, et vérifie localement l'absence de clés API ou d'identifiants sensibles.

### LECTEUR MARKDOWN LOCAL HORS LIGNE

- Ouvrez vos fichiers locaux dans Chrome : activez « Autoriser l'accès aux URL de fichier » dans les détails de l'extension pour lire vos fichiers Markdown hors ligne avec une typographie soignée, polices avec ou sans empattement et thème clair ou sombre.
- Maths et diagrammes hors ligne : affiche les équations grâce aux polices intégrées et rend les diagrammes Mermaid hors ligne dans une vue isolée sans aucune requête externe.
- Outils de lecture complets : résumé des métadonnées, sommaire interactif, rétroliens entre notes, visionneuse d'images, export de tableaux et impression PDF vectorielle avec signets cliquables.
- Coexistence sereine : si vous utilisez déjà une autre extension de lecture Markdown, basculez librement entre lecteurs sans conflit.
- Synchronisation locale sur l'appareil : vos fichiers enregistrés dans la bibliothèque hors ligne se synchronisent directement avec imi.md/local sur le même appareil sans aucun envoi serveur. L'envoi vers votre coffre cloud chiffré n'a lieu que sur votre action explicite.
- 12 langues intégrées : choisissez librement parmi 12 langues dont le français, l'anglais, l'allemand, l'espagnol, l'italien, le portugais, le néerlandais, le polonais, le chinois simplifié, le chinois traditionnel, le japonais et le coréen.

### NOUVEAUTÉS DE LA VERSION 0.2.1

- Ajout de 7 langues européennes pour un total de 12 langues disponibles.
- Refonte de la synchronisation par lots multiplateforme pour des sauvegardes plus rapides, stables et isolées par plateforme.
- Renforcement de l'isolation du stockage local et ajout d'un interrupteur dans le popup pour activer ou désactiver les statistiques d'utilisation anonymes.

### CONFIDENTIALITÉ ET CONTRÔLE

L'extension ne lit jamais vos conversations en arrière-plan et ne téléverse jamais vos fichiers locaux automatiquement. Les statistiques anonymes optionnelles ne contiennent aucune donnée personnelle ni aucun contenu de document et peuvent être désactivées à tout moment.

### Site web : https://imi.md/extension

### Aide et FAQ : https://imi.md/faq

### Politique de confidentialité : https://imi.md/privacy

### Contact : support@imi.md

---

## 5. Écosystème texte brut, confidentialité & assistance

`imi.md` refuse tout verrouillage propriétaire : chaque note reste un fichier `.md` standard compatible avec l’atelier local OPFS sans inscription (`imi.md/local`) et la synchronisation WebDAV chiffrée via `rclone`.

- **Web & Extension Overview**: [https://imi.md/extension?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr](https://imi.md/extension?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr)
- **Zero-Signup Local OPFS Workbench**: [https://imi.md/local?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr](https://imi.md/local?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr)
- **Documentation & `rclone` WebDAV Guide**: [https://imi.md/docs?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr](https://imi.md/docs?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr)
- **Security Architecture & Audit**: [`SECURITY.md`](../SECURITY.md) · [https://imi.md/security?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr](https://imi.md/security?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr)
- **Changelog & SHA-256 Ledger**: [`CHANGELOG.md`](../CHANGELOG.md) · [`SHA256SUMS.txt`](../SHA256SUMS.txt)
- **FAQ & Privacy Policy**: [https://imi.md/faq?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr](https://imi.md/faq?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr) · [https://imi.md/privacy?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr](https://imi.md/privacy?lang=fr&utm_source=github&utm_medium=release_repo&utm_campaign=extension_releases_fr)
- **Issues & Support**: [GitHub Issues](https://github.com/imi-md/extension-releases/issues) · **support@imi.md**

<p align="center">
  <a href="LICENSE"><img alt="Licence de Handy : MIT" src="https://img.shields.io/badge/Handy-MIT-5242de?style=flat-square"></a>
  <a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0"><img alt="Poids : Apache 2.0" src="https://img.shields.io/badge/Poids-Apache%202.0-5242de?style=flat-square"></a>
  <a href="https://rust-lang.org/fr/"><img alt="Rust" src="https://img.shields.io/badge/Rust-202239?style=flat-square&amp;logo=rust"></a>
  <a href="https://v2.tauri.app/"><img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-202239?style=flat-square&amp;logo=tauri"></a>
  <a href="https://github.com/Soflutionltd/DicteeLocale/releases"><img alt="Téléchargements cumulés des installateurs sur GitHub" src="https://img.shields.io/github/downloads/Soflutionltd/DicteeLocale/total?label=T%C3%A9l%C3%A9chargements&amp;style=flat-square&amp;color=137862"></a>
</p>

<p align="center">
  <img src="docs/brand/dicteelocale.svg" width="100%" alt="DicteeLocale : votre voix, en texte. Directement sur votre ordinateur.">
</p>

<p align="center">
  <a href="#versions"><strong>Téléchargement</strong></a> ·
  <a href="#cadence">Cadence V1</a> ·
  <a href="#mesures">Comparatif en français</a> ·
  <a href="#confidentialite">Confidentialité</a>
</p>

Placez le curseur dans un message, une note ou un document. Maintenez votre raccourci, parlez, puis relâchez. **Votre texte apparaît au curseur.** Après le téléchargement initial du modèle, la reconnaissance vocale fonctionne sans connexion.

<a id="versions"></a>

## Téléchargement

<p align="center">
  <a href="https://github.com/Soflutionltd/DicteeLocale/releases/download/v0.10.7-beta.1/DicteeLocale-0.10.7-universal.zip"><img src="docs/brand/mac.svg" width="312" alt="Télécharger DicteeLocale pour Mac, Apple Silicon et Intel (ZIP)"></a>
  <a href="https://github.com/Soflutionltd/DicteeLocale/releases/download/v0.10.5-beta.1/DicteeLocale_0.10.5_x64-setup.exe"><img src="docs/brand/windows.svg" width="312" alt="Télécharger DicteeLocale pour Windows x64 (EXE)"></a>
</p>

**Mac** · [Bêta 0.10.7](https://github.com/Soflutionltd/DicteeLocale/releases/tag/v0.10.7-beta.1) signée par Soflution et notarisée par Apple. Décompressez le ZIP et glissez DicteeLocale dans Applications. Le même fichier fonctionne sur les Mac à puce Apple et les Mac Intel.

**Windows** · [Bêta 0.10.5](https://github.com/Soflutionltd/DicteeLocale/releases/tag/v0.10.5-beta.1) non signée. Windows peut signaler un éditeur inconnu ou bloquer le lancement. Le bouton télécharge l’EXE. [MSI pour les postes administrés](https://github.com/Soflutionltd/DicteeLocale/releases/download/v0.10.5-beta.1/DicteeLocale_0.10.5_x64_en-US.msi).

Au premier lancement, autorisez le micro, sélectionnez votre langue et téléchargez le modèle (2,35 Go). Sur Mac, autorisez aussi l’accessibilité pour insérer le texte dans vos applications.

Les mises à jour sont manuelles. Les notes de version indiquent les empreintes SHA-256. Le compteur additionne les téléchargements, pas les utilisateurs uniques.

<p align="center">
  <img src="docs/brand/accueil.png" width="720" alt="Accueil sur Mac avec des exemples fictifs de dictées et de statistiques hebdomadaires.">
</p>

## À votre façon

- **Raccourcis.** Maintenez une touche ou appuyez une fois pour démarrer et une seconde fois pour terminer. Sur Mac, vous pouvez aussi réserver un bouton de souris.
- **Dictionnaire.** Ajoutez les noms et les termes techniques que vous utilisez souvent.
- **Corrections.** Retirez les hésitations et choisissez comment écrire vos expressions, par exemple « DicteeLocale » pour « dictée locale ».
- **Textes rapides.** Dites « ma signature » pour insérer une formule complète. Dans « je vais modifier ma signature », elle ne se déclenche pas.
- **Historique.** Retrouvez vos dictées, copiez une transcription ou importez un fichier audio.

<a id="cadence"></a>

## Cadence V1

**Cadence V1** est le moteur de dictée de DicteeLocale. Il détecte la voix, transcrit sur votre ordinateur et applique vos corrections avant d’insérer le texte au curseur.

En français, Cadence conserve davantage de silence autour des pauses. Sur Mac, il peut relier deux dictées successives au même endroit par une espace, une virgule ou un point. Pour la dictée de texte, il évite de calculer les horodatages de chaque mot.

Le traitement audio repose sur **Rust** et transcribe.cpp. Le calcul utilise Metal sur les Mac à puce Apple, le processeur sur les Mac Intel et Vulkan sur les PC compatibles. L’application utilise **Tauri 2, React et TypeScript**.

<a id="mesures"></a>

## Comparatif en français

**Cadence V1 a réduit le temps de calcul médian de 5,4 % sans changer le texte.** Sur 96 extraits traités dans les deux modes, la médiane passe de **203,1 ms** avec les horodatages automatiques de Cohere Transcribe 2 Q8 à **192,1 ms** en mode texte. Cadence termine plus tôt dans 82 cas sur 96.

### Précision et taille

Nous avons transcrit deux fois **676 extraits, soit 17 854 mots** du corpus [FLEURS français de Google](https://huggingface.co/datasets/google/fleurs) sur un MacBook M2 Max avec Metal. Le taux d’erreur compte les mots ajoutés, omis ou remplacés. Plus il est bas, mieux c’est.

| Configuration                        | Taille du modèle | Erreurs de mots | Taux d’erreur |
| :----------------------------------- | ---------------: | --------------: | ------------: |
| **Cadence V1**                       |      **2,35 Go** |         **583** |   **3,265 %** |
| [Cohere Transcribe 2 Q8][cohere]     |          2,35 Go |             583 |       3,265 % |
| [Whisper Large V3 Turbo Q8][whisper] |           886 Mo |           1 019 |       5,707 % |
| Cohere 2 Q4_K_M                      |          1,40 Go |             579 |       3,243 % |
| [Parakeet Ultra Q8_0][parakeet]      |          0,74 Go |             871 |       4,878 % |
| Cohere 2 Nano Q8_0                   |          0,53 Go |             887 |       4,968 % |
| [Canary 180M Flash Q8_0][canary]     |          0,22 Go |           1 733 |       9,707 % |

**Face à Whisper Large V3 Turbo**, Cadence V1 fait 436 erreurs de moins sur ce corpus français, soit **42,8 % de moins**. En contrepartie, son modèle est **2,65 fois plus lourd**. Les deux passages de Whisper ont produit les mêmes textes, sans échec.

**Cadence V1 et Cohere Q8** ont produit les mêmes 676 textes, ponctuation et majuscules comprises. Les deux lignes utilisent les mêmes poids : la première mesure notre mode texte, la seconde la configuration de référence avant optimisation. Le test sur fichiers ne mesure ni les pauses au micro, ni les corrections personnelles, ni le collage.

**Parakeet Ultra** produit 288 erreurs de plus, mais son modèle est environ 3,2 fois plus léger. Sur un essai séparé de 96 paires, Parakeet est plus rapide en médiane (119 ms contre 191 ms pour Cadence). Au 95ᵉ percentile, l’avantage s’inverse (410 ms contre 291 ms).

<details>
<summary>Protocole et limites des mesures</summary>

Tests des 11 et 12 décembre 2026, en français, sans réécriture par IA. Les tailles correspondent aux poids téléchargés, pas à l’application ni à la mémoire vive. Le taux d’erreur est calculé sur l’ensemble des mots après normalisation de la casse, des espaces, des apostrophes et de la ponctuation. L’unique échec de Canary est compté comme une transcription vide.

Pour isoler le coût des horodatages, nous avons traité un extrait sur sept après échauffement, modèle chargé, en alternant l’ordre de passage. Une compilation était en cours pendant une partie du test. Le gain observé ne prédit ni le délai total jusqu’au curseur ni les performances d’un autre ordinateur.

Le test de [Whisper Turbo en GGUF Q8_0](https://huggingface.co/handy-computer/whisper-large-v3-turbo-gguf/tree/18ada752005f5fddef499256f9a458d0b37a203a) s’est déroulé séparément, hors ligne, sur les mêmes fichiers dans le même ordre. Les conditions de charge différaient : nous ne comparons donc pas sa vitesse à celle de Cadence. Nous n’avons pas de mesure comparable pour Wispr Flow.

</details>

<a id="confidentialite"></a>

## Confidentialité

La reconnaissance et vos corrections personnelles restent sur votre ordinateur. Vous choisissez la durée de conservation de l’historique et le comportement du presse-papiers. Si vous configurez et activez un service de réécriture distant, le texte à reformuler est envoyé à ce service.

## Crédits et licences

DicteeLocale est une adaptation indépendante de [Handy](https://github.com/cjpais/Handy) de CJ Pais, sous [licence MIT](LICENSE). Ce dépôt est consacré à la présentation et à la distribution de DicteeLocale. Il ne contient pas le code source de l’application.

Cadence V1 utilise les poids de reconnaissance de [Cohere Transcribe 2][cohere] (Apache 2.0), au [format GGUF Q8_0](https://huggingface.co/handy-computer/cohere-transcribe-2.0-gguf), sans réentraînement. Corpus de mesure : [FLEURS · CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[cohere]: https://huggingface.co/CohereLabs/cohere-transcribe-2.0
[whisper]: https://huggingface.co/openai/whisper-large-v3-turbo
[parakeet]: https://huggingface.co/moondream/parakeet-ultra
[canary]: https://huggingface.co/nvidia/canary-180m-flash

---

<div align="center">

<a href="https://soflution.com/"><img src="docs/brand/soflution-logo.png" width="54" alt="Soflution"></a>

### Made with ❤️ by [Soflution](https://soflution.com/)

Want to help? [Report a bug](https://github.com/Soflutionltd/DicteeLocale/issues) with a fictional example, suggest a feature or share DicteeLocale with someone who wants to dictate offline.

[Soflution on GitHub](https://github.com/Soflutionltd) &nbsp; · &nbsp; [@Soflutionltd on X](https://x.com/Soflutionltd) &nbsp; · &nbsp; [Website](https://soflution.com/) &nbsp; · &nbsp; [Back to downloads](#versions)

</div>

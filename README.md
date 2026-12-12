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
  <a href="#versions"><strong>Installation</strong></a> ·
  <a href="#cadence">Le moteur Cadence</a> ·
  <a href="#mesures">Mesures en français</a> ·
  <a href="#confidentialite">Confidentialité</a>
</p>

Placez le curseur dans un message, une note ou un document. Maintenez votre raccourci, parlez, puis relâchez. **Votre texte apparaît au curseur.** Après le téléchargement initial du modèle, la reconnaissance vocale fonctionne sans connexion.

<a id="versions"></a>

## Télécharger pour Windows x64

<p align="center">
  <a href="https://github.com/Soflutionltd/DicteeLocale/releases/download/v0.10.5-beta.1/DicteeLocale_0.10.5_x64-setup.exe"><img src="https://img.shields.io/badge/%E2%86%93%20Installer%20sur%20Windows-EXE%20%C2%B7%2017%2C28%20Mo-5546E8?style=for-the-badge&amp;labelColor=382BB7" alt="Télécharger pour Windows x64, EXE, 17,28 Mo"></a>
  <a href="https://github.com/Soflutionltd/DicteeLocale/releases/download/v0.10.5-beta.1/DicteeLocale_0.10.5_x64_en-US.msi"><img src="https://img.shields.io/badge/%E2%86%93%20Administration-MSI%20%C2%B7%2033%2C10%20Mo-40415C?style=for-the-badge&amp;labelColor=202239" alt="Télécharger pour un déploiement administré, MSI, 33,10 Mo"></a>
</p>

**Bêta 0.10.5 non signée.** Windows peut signaler un éditeur inconnu ou bloquer le lancement. [Notes de version et empreintes SHA-256](https://github.com/Soflutionltd/DicteeLocale/releases/tag/v0.10.5-beta.1).

Choisissez **l’EXE** pour une installation classique. Le MSI est une alternative pour les postes administrés. Au premier lancement, autorisez le micro, sélectionnez votre langue et téléchargez le modèle (2,35 Go). Essayez votre raccourci dans la zone de démonstration.

Les mises à jour de cette bêta sont manuelles. Le compteur additionne les téléchargements de fichiers, pas les utilisateurs uniques. La version macOS pour Apple Silicon reste en test privé.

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

## Cadence

Cadence est notre moteur de dictée. Il associe la détection de la voix, la reconnaissance locale et vos règles de rédaction. Le traitement audio repose sur **Rust**. L’application utilise **Tauri 2, React et TypeScript**.

La reconnaissance s’appuie sur les poids de [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0), un modèle de 2 milliards de paramètres au [format GGUF Q8_0](https://huggingface.co/handy-computer/cohere-transcribe-2.0). Le calcul utilise transcribe.cpp avec Metal sur Apple Silicon et Vulkan sur les PC compatibles.

Nous avons adapté la chaîne de dictée, sans réentraîner le modèle. Le mode texte évite de calculer les horodatages inutiles. En français, la capture conserve davantage de silence autour des pauses. Sur Mac, deux dictées successives au même endroit peuvent être reliées par une espace, une virgule ou un point.

<a id="mesures"></a>

## Mesures en français

**676 extraits, 17 854 mots de référence.** Nous avons transcrit deux fois chaque extrait du corpus [FLEURS français de Google](https://huggingface.co/datasets/google/fleurs) sur un MacBook M2 Max avec Metal, sans réécriture par IA. Le taux d’erreur compte les mots ajoutés, omis ou remplacés. Plus il est bas, mieux c’est.

| Configuration                    | Taille du modèle | Erreurs de mots | Taux d’erreur |
| :------------------------------- | ---------------: | --------------: | ------------: |
| **Cadence · Cohere 2 Q8_0**      |      **2,35 Go** |         **583** |   **3,265 %** |
| Cohere 2 Q4_K_M                  |          1,40 Go |             579 |       3,243 % |
| [Parakeet Ultra Q8_0][parakeet]  |          0,74 Go |             871 |       4,878 % |
| Cohere 2 Nano Q8_0               |          0,53 Go |             887 |       4,968 % |
| [Canary 180M Flash Q8_0][canary] |          0,22 Go |           1 733 |       9,707 % |

**Précision et taille.** Sur cet échantillon, notre configuration produit 288 erreurs de moins que Parakeet Ultra, pour un modèle environ 3,2 fois plus lourd. Cohere Q4 fait quatre erreurs de moins que Q8. Cet écart ne suffit pas à départager les deux variantes pour tous les usages.

**Vitesse.** Sur un essai séparé de 96 paires d’extraits, Parakeet Ultra est plus rapide en médiane (119 ms contre 191 ms). Au 95ᵉ percentile, l’avantage s’inverse (410 ms contre 291 ms). Ces mesures portent sur le calcul seul, modèle chargé, sans micro ni insertion de texte. Elles ne prédisent pas les performances sous Windows.

Tests des 11 et 12 décembre 2026. La version 0.10.5 a reproduit les 583 erreurs de la configuration Q8 sur deux passages identiques, sans échec de transcription. Un échec de Canary est compté comme une transcription vide. Les tailles indiquent le poids des fichiers, pas la mémoire vive ni la taille de l’application. Nous n’avons pas de mesure comparable pour Wispr Flow.

<a id="confidentialite"></a>

## Confidentialité

La reconnaissance et vos corrections personnelles restent sur votre ordinateur. Vous choisissez la durée de conservation de l’historique et le comportement du presse-papiers. Si vous configurez et activez un service de réécriture distant, le texte à reformuler est envoyé à ce service.

## Crédits et licences

DicteeLocale est une adaptation indépendante de [Handy](https://github.com/cjpais/Handy) de CJ Pais, sous [licence MIT](LICENSE). Ce dépôt est consacré à la présentation et à la distribution de DicteeLocale. Il ne contient pas le code source de l’application.

[Cohere Transcribe 2 · Apache 2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) · [FLEURS · CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[parakeet]: https://huggingface.co/moondream/parakeet-ultra
[canary]: https://huggingface.co/nvidia/canary-180m-flash

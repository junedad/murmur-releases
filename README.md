<p align="center">
  <img src=".github/readme/banner.png" alt="Murmur — réunions transcrites et résumées, en local." width="100%">
</p>

<p align="center">
  <sub>macOS 26 · Apple Silicon (M1 ou plus récent) · 16 Go de mémoire conseillés · 7 à 21 Go de modèles · hors ligne</sub><br>
  <sub><a href="https://github.com/junedad/murmur-releases/releases/latest">Dernière version</a> · <a href="#installer">Installer</a> · <a href="#premier-lancement">Premier lancement</a> · <a href="#mises-à-jour">Mises à jour</a></sub>
</p>

Murmur enregistre une réunion sur deux pistes, la transcrit, sépare les voix, la résume et range une note dans le dossier de votre choix. Sans bot dans l'appel, sans serveur : aucun audio ni transcript ne quitte votre Mac. Ce dépôt ne contient que l'app construite ; le code est privé.

## En bref

| Étape | Comment |
|---|---|
| **Capture** | Votre micro et l'audio des autres, chacun sur sa piste. Fin de réunion détectée. |
| **Transcription** | Cohere Transcribe 2.0 sur l'appareil, le modèle d'Apple en relais. |
| **Qui parle** | Les voix sont séparées puis reconnues d'une réunion à l'autre ; l'extension Meet lit les noms. |
| **Résumé** | Un modèle local par Ollama : TL;DR, décisions, engagements, points à revoir. |
| **Qualité** | Light, Balanced ou Best : Murmur conseille selon la mémoire du Mac et télécharge ce qu'il faut. Sous 16 Go : transcript et notes, sans résumé. |
| **Note** | Dans le dossier de votre choix : vault Obsidian, base Brewing, iCloud, Documents… |

## Installer

```sh
curl -fsSL https://github.com/junedad/murmur-releases/releases/latest/download/Murmur.zip -o /tmp/Murmur.zip && ditto -x -k /tmp/Murmur.zip /Applications && open /Applications/Murmur.app
```

Murmur n'est pas notarisé par Apple : téléchargé par un navigateur, macOS le bloque. Par le navigateur quand même : décompresser, glisser dans Applications, l'ouvrir une fois, puis **Réglages Système › Confidentialité et sécurité › Ouvrir quand même**.

## Premier lancement

| Étape | Ce qu'on y règle |
|---|---|
| **Vous** | Votre prénom, le dossier des notes et leur format. |
| **Modèles et outils** | Le niveau conseillé pour votre Mac et les outils : ce qui manque s'installe en un clic. |
| **Autorisations** | Micro, notifications, agenda (facultatif). |
| **Google Meet** | L'extension qui lit qui parle dans les sous-titres (facultative), en trois gestes. |

Montré au premier lancement, même sur un Mac déjà réglé : vos réglages sont repris et ce qui est là apparaît « détecté », sans rien retélécharger. À retrouver dans **Murmur › Set-up guide…**

## Mises à jour

| Quoi | Détail |
|---|---|
| **Quand** | Une recherche par jour, ou tout de suite par **Settings › About** (« Réglages › Mises à jour » jusqu'à la 1.1.1). Installée après un clic, jamais pendant un enregistrement. |
| **Contrôle** | Chaque version porte la somme SHA-256 de son archive, vérifiée avant l'installation. |
| **Autorisations** | macOS peut redemander le micro et l'audio des autres : l'app n'est signée que localement. |

<sub>Murmur est un projet personnel, sans télémétrie. Les versions et leurs notes : <a href="https://github.com/junedad/murmur-releases/releases">Releases</a>.</sub>

# Murmur — versions

Murmur enregistre vos réunions (votre micro et l'audio des autres, sur deux pistes), les transcrit, sépare les voix, les résume et range une note dans le dossier de votre choix. **Tout se passe sur votre Mac, hors ligne** : aucun audio ni transcript ne quitte la machine.

Ce dépôt ne contient que les versions construites de l'app. Le code est privé.

## Prérequis

- Un Mac Apple Silicon (M1 ou plus récent), **macOS 26 ou plus**.
- ~10 Go libres pour le modèle de résumé, téléchargé au premier lancement.

## Installer

Dans le Terminal :

```bash
curl -fsSL https://github.com/junedad/murmur-releases/releases/latest/download/Murmur.zip -o /tmp/Murmur.zip && ditto -x -k /tmp/Murmur.zip /Applications && open /Applications/Murmur.app
```

Pourquoi le Terminal : Murmur n'est pas notarisé par Apple. Téléchargé par un navigateur, macOS le bloque (« Murmur ne peut pas être ouvert »). Si vous passez quand même par le navigateur : décompresser, glisser Murmur dans Applications, l'ouvrir une fois, puis **Réglages Système › Confidentialité et sécurité › Ouvrir quand même**.

## Premier lancement

Quatre étapes courtes, montrées au premier lancement, même si Murmur était déjà réglé sur ce Mac (vos réglages sont alors repris, et ce qui est déjà installé apparaît « détecté », sans rien retélécharger) :

1. **Vous** : votre prénom, le dossier où ranger les notes (n'importe quel dossier : un vault Obsidian, iCloud, Documents…) et leur format.
2. **Les modèles et les outils**, tous locaux : le modèle de transcription d'Apple, senko pour séparer et reconnaître les voix, Ollama et son modèle de langue pour résumer. Ce qui manque s'installe en un clic. En option : whisper (transcription qualité) et l'anti-écho.
3. **Les autorisations** : micro, notifications, agenda (facultatif).
4. **Google Meet** (facultatif) : l'extension qui lit qui parle dans les sous-titres, installée en trois gestes.

On les retrouve plus tard dans **Murmur › Vérifier l'installation…**.

## Mises à jour

Murmur cherche une nouvelle version une fois par jour (Réglages › Mises à jour) et s'installe après un clic, jamais pendant un enregistrement. Chaque version porte la somme SHA-256 de son archive, vérifiée avant l'installation.

Après une mise à jour, macOS peut redemander l'accès au micro et à l'audio des autres : l'app n'est signée que localement.

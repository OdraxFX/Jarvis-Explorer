<img src="images/icone.png" width="96" alt="">

# Jarvis

**L'explorateur de fichiers pensé pour les vidéastes, sur Mac et Windows.**

Le Finder et l'Explorateur Windows sont faits pour tout le monde. Jarvis est fait pour ceux qui passent leurs journées dans des dossiers de rushs : tu vois tes plans tout de suite, au bon format, tu retrouves les réglages de la caméra sans ouvrir de logiciel, et tu sais où en est chaque projet.

Il est développé par un monteur vidéo, à partir de ses besoins de tous les jours : vider une carte, trier, renommer, archiver sur un disque dur et vérifier que rien ne s'est perdu en route.

> **Version bêta.** Garde toujours une sauvegarde de tes rushs.

![Jarvis avec un dossier de rushs ouvert](images/jarvis.png)

## Télécharger

| | Fichier | Compatible |
|---|---|---|
| **Mac** | [Dernière version, fichier `mac.zip`](../../releases/latest) | Puces Apple (M1 et plus récent), pas les Mac Intel |
| **Windows** | [Dernière version, fichier `Setup.exe`](../../releases/latest) | Windows 10 et 11, 64 bits |

La version Windows est toute récente et n'a pas encore été testée sur un vrai PC : essaie-la d'abord sur des copies, pas sur tes seuls originaux.

## Ce que fait Jarvis

**Voir ses rushs**
- Vignettes des vidéos et photos à leur vrai format, portrait compris
- Survole un clip pour le parcourir sans l'ouvrir
- Les fichiers XML des caméras Sony sont rangés à part, ou masqués

**Connaître ses fichiers**
- Vidéo : codec, 4:2:2 ou 4:2:0, cadence, ralenti, débit, timecode
- Couleur : profil (S-Log3, Rec.709…), gamut et LUT de la caméra
- Caméra Sony : appareil, objectif, ISO, vitesse, ouverture et balance des blancs, même sans les fichiers XML
- Sur un dossier entier : tous les réglages comptés, pour repérer le clip différent des autres
- Photo : ouverture, vitesse, ISO, focale

**Organiser ses projets**
- Étiquettes En cours, À valider, Validé et Archivé
- Onglets, accès rapide, et chaque dossier garde son affichage et son tri
- Renommage direct sur le fichier, un par un ou par lot, avec annulation
- Clic droit complet, avec symboles et couleurs

**Copier sans stress**
- Courbe de vitesse, temps restant, pause et file d'attente
- Vérification en option : la copie est relue et comparée à l'original, octet par octet
- Lors d'un déplacement vers un autre disque, l'original n'est supprimé qu'une fois tout copié

**Faire de la place**
- Analyse du disque en liste ou en roue, avec les plus gros fichiers en premier
- Repère les fichiers temporaires de Premiere et After Effects

## Installer sur Mac

1. Double-clique sur le zip, puis glisse **Jarvis** dans **Applications**.
2. Ouvre Jarvis. macOS le bloque, car l'app n'est pas signée par un compte développeur Apple.
3. Va dans **Réglages Système › Confidentialité et sécurité**, descends, et clique sur **Ouvrir quand même**.

Si macOS dit que l'app est « endommagée », ouvre le Terminal et colle :

```bash
xattr -cr /Applications/Jarvis.app
```

## Installer sur Windows

1. Lance le fichier `Jarvis-Setup` téléchargé.
2. Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis **Exécuter quand même**. L'app n'est pas signée.

L'installation se fait dans ton profil, sans droits administrateur.

## Différences entre Mac et Windows

Certaines fonctions n'existent que sur Mac : Coup d'œil, Actions rapides, menu Partager, couleurs de dossiers du Finder.

## Signaler un bug

Ouvre un ticket dans [Issues](../../issues) avec ta version (en bas à droite dans Jarvis), ton système et ce que tu faisais.

## Licences

Jarvis © 2026 Lilian Copet, tous droits réservés. Le code source n'est pas publié.
Jarvis utilise [Electron](https://www.electronjs.org) (MIT), [Koffi](https://koffi.dev) (MIT) et [FFmpeg](https://ffmpeg.org), livré comme programme séparé avec sa licence.

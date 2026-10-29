<p align="right"><a href="EN-Creating-assets">🇬🇧 Read in English</a></p>

# Créer des assets pour ArchRust

ArchRust peut afficher **vos** textures et jouer **vos** sons à la place de ceux du jeu, sans toucher
aux fichiers du client et sans recompiler quoi que ce soit. Il suffit de déposer un fichier dans le
bon dossier : le client le reconnaît **pendant la partie**.

> Cette page s'adresse aux créateurs. La liste des identifiants est sur la page
> [[IDs des assets|FR-IDs-des-assets]], le format complet des packs sur
> [[Packs et manifeste|FR-Packs-et-manifeste]].

## En bref

```text
ArchRust.exe
assets/
├── textures/        ← vos textures et images d'interface
│   └── b00060aa.png    remplace la texture « b00060aa »
└── sounds/          ← vos sons
    └── ui/click.wav    remplace le son « sound/ui/click.wav »
```

1. trouvez l'**ID** de l'asset à remplacer ;
2. créez votre fichier et **nommez-le avec cet ID** ;
3. déposez-le dans `assets/textures/` ou `assets/sounds/` ;
4. quelques secondes plus tard, le jeu l'affiche (un message `[système] packs rechargés` le confirme
   dans la discussion).

Retirez le fichier : l'original revient, toujours sans relancer le jeu.

## Les dossiers

Le dossier `assets/` est à côté de `ArchRust.exe` (dans « Client ArchRust » pour les joueurs, à la
racine du dépôt pour les développeurs). Le client le crée au premier lancement, avec une notice
`LISEZMOI.txt`.

| Dossier | Ce qu'on y dépose | Formats |
|---|---|---|
| `assets/textures/` | textures des modèles, du sol, du ciel, des effets ; icônes ; images d'interface | PNG, DDS, BMP, JPEG, TGA, TIFF |
| `assets/sounds/` | effets sonores, sons d'interface, ambiances, musiques | WAV, MP3 |

Dans chacun, on peut déposer :

| Quoi | Comment le client le lit |
|---|---|
| un **fichier seul** | il rejoint le pack implicite `assets-textures` ou `assets-sounds` |
| un **dossier** | un pack (son nom = le nom du dossier) |
| une **archive** `.zip` ou `.ahp` | un pack, comme un dossier |

Un dossier ou une archive qui contient un `patch.toml` suit son manifeste ; sinon, **chaque fichier
remplace l'asset qui porte son nom**.

## Étape 1 : trouver l'ID de l'asset

Chaque asset du client a un **ID** : le nom sous lequel le jeu le connaît déjà dans ses tables et ses
modèles. Trois façons de le trouver :

- **le catalogue** : `ArchRust.exe assets catalogue` écrit `assets/catalogue/textures.csv` et
  `sons.csv`, la liste complète (environ 26 800 textures et 4 800 sons), à ouvrir dans un tableur ;
- **depuis un modèle** : `ArchRust.exe inspect model character b0000060.ecl` affiche les textures
  qu'il utilise (`matériaux : B00060AA`) ;
- **par la famille** : les noms suivent des règles (personnages `a…`, sol `a…t`, icônes `l…`, ciel
  `sky000NN`…), détaillées sur [[IDs des assets|FR-IDs-des-assets]].

## Étape 2 : partir de l'original

Extrayez l'asset d'origine pour respecter son gabarit (placement des UV, durée d'un son) :

```bash
ArchRust.exe extract texture b00060aa b00060aa-original.png
ArchRust.exe inspect texture b00060aa        # taille, format, transparence
ArchRust.exe extract sound sound/ui/block.wav block-original.wav
```

> **Droits** : ces fichiers extraits appartiennent à l'éditeur du jeu. Ils servent de modèle de travail,
> mais ne doivent pas être partagés, ni tels quels ni retouchés. Ne publiez que vos propres créations.

## Étape 3 : créer

### Textures

- **Même nom que l'ID**, extension libre : `b00060aa.png`, `b00060aa.dds`… (casse indifférente).
- **Toute taille** : une texture de 4096 × 4096 remplace une 1024 × 1024 ; les coordonnées UV
  restent celles du modèle, donc gardez les **proportions** et le **placement** de l'original.
- **Transparence** : l'alpha est respecté. Le jeu masque les pixels presque transparents (alpha
  inférieur à 30 %) sur les modèles.
- **Images d'interface et de minicarte** : même nom **et** même extension que l'original (`ac_base.png`, `map1728a.png`). La mise en
  page reste celle du client : l'image est étirée dans sa case d'origine.
- Les sous-dossiers d'un pack ne servent qu'à ranger : `mon-pack/sol/a0057aab.png` remplace bien
  `a0057aab`.

### Sons

- L'ID d'un son est son **chemin sous `sound/`** : `ui/click.wav`, `bgm/hft_001.mp3`,
  `effect/aa0000.wav`.
- Dans `assets/sounds/`, les dossiers `bgm/`, `effect/`, `stream/` et `ui/` sont ceux du client :
  `assets/sounds/bgm/hft_001.mp3` remplace la musique `sound/bgm/hft_001.mp3`.
- Dans un pack (un dossier à vous), un son posé à la racine remplace ce nom **dans n'importe quel
  dossier** : `mes-sons/click.wav` remplace `sound/ui/click.wav` comme `sound/effect/click.wav`.
- WAV ou MP3 ; OGG et FLAC ne sont pas lus.

## Étape 4 : déposer et vérifier en jeu

Déposez le fichier pendant que le jeu tourne. Le client examine `assets/` et `patches/` toutes les
deux secondes et applique un changement dès que le dossier ne bouge plus (une copie en cours n'est pas
lue à moitié). Tout se met à jour en direct :

| Asset | Prise en compte |
|---|---|
| textures des personnages, PNJ, monstres, objets | immédiate |
| sol | les secteurs se reconstruisent en quelques images |
| images d'interface, minicarte | au prochain affichage |
| sons | à leur prochaine lecture (`/sound <chemin>` pour écouter tout de suite) |
| musique en cours | au prochain changement de musique |
| modèles glTF (`[[models]]`) | au prochain chargement du personnage ou de l'objet |

Le journal du client (`RUST_LOG=archrust_engine::assets=debug`) indique quel pack fournit chaque
fichier : `sound/ui/click.wav fourni par le pack assets-sounds`.

## Étape 5 : regrouper et partager

Quand vous avez plusieurs fichiers, rangez-les dans un **dossier** (un pack) et donnez-lui un
manifeste `patch.toml` pour lui donner un nom, une version, un auteur et une priorité :

```toml
[patch]
id = "armures-hd"
name = "Armures HD"
version = "1.0.0"
author = "Vous"
description = "Armures par défaut redessinées"
```

Sans liste `[[textures]]` ni `[[sounds]]`, le manifeste se contente de décrire le pack ; pour garder
la reconnaissance automatique par le nom des fichiers, ne mettez pas de manifeste. Les règles
complètes (motifs `*`, priorités, archives `.ahp`) sont sur [[Packs et manifeste|FR-Packs-et-manifeste]].

Pour partager : compressez le dossier en `.zip` (ou `ArchRust.exe patch build <dossier> <pack>.ahp`
s'il a un manifeste). Le joueur le dépose tel quel dans `assets/textures/` ou `assets/sounds/`.

## Exemple complet

Remplacer l'armure par défaut du guerrier humain (TID 96) :

```bash
ArchRust.exe inspect model character b0000060.ecl     # → matériaux : B00060AA
ArchRust.exe extract texture b00060aa gabarit.png      # 1024 × 1024, gabarit des UV
# … dessiner sa version en respectant le gabarit …
copy mon-armure.png "assets\textures\b00060aa.png"     # le jeu l'applique en quelques secondes
```

## Questions fréquentes

**Mon fichier n'apparaît pas.** Vérifiez le nom (l'ID, sans faute) ; pour une image d'interface,
l'extension compte aussi. Le message `[système] packs rechargés` doit apparaître dans la discussion.
Un fichier illisible (image corrompue) est signalé dans le journal et le jeu passe au pack suivant.

**Deux packs remplacent le même asset.** Le plus prioritaire gagne ; l'ordre se règle dans
**Options → Packs de ressources** (voir [[Packs et manifeste|FR-Packs-et-manifeste]]).

**Peut-on ajouter un asset entièrement nouveau ?** Pas encore : un pack **remplace** un asset que le
client connaît déjà. Des IDs réservés aux créations, appelables depuis les tables du jeu, sont prévus.

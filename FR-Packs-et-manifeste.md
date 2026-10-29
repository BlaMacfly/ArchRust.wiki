<p align="right"><a href="EN-Packs-and-manifest">🇬🇧 Read in English</a></p>

# Packs et manifeste

Un **pack** est un ensemble d'assets livrés ensemble : un dossier ou une archive. Cette page décrit
les dossiers où les poser, le manifeste `patch.toml`, l'ordre entre packs et le partage. Pour un
premier asset, commencez par [[Créer des assets|FR-Creer-des-assets]].

## Où poser un pack

| Dossier | Contenu | Manifeste | Pris en compte |
|---|---|---|---|
| `assets/textures/` | textures, images d'interface | facultatif | en cours de jeu |
| `assets/sounds/` | sons | facultatif | en cours de jeu |
| `patches/` | packs de tout type (textures, sons, modèles, fichiers) | **obligatoire** | en cours de jeu |
| `free-assets/` | pack officiel d'ArchRust | obligatoire | au démarrage |

Tous sont à côté de `ArchRust.exe`. Dans `assets/` et `patches/`, un pack est un **dossier** ou une
**archive** (`.zip` ou `.ahp` dans `assets/`, `.ahp` dans `patches/`).

## Pack sans manifeste (`assets/` seulement)

Le client déduit le contenu des noms de fichiers :

- `assets/textures/` : chaque image (PNG, DDS, BMP, JPEG, TGA, TIFF) remplace la texture dont l'ID est
  son nom sans extension, et l'image d'interface qui porte exactement son nom ;
- `assets/sounds/` : chaque WAV ou MP3 remplace le son dont l'ID est son chemin dans le pack
  (`ui/click.wav`) ; posé à la racine du pack, il remplace ce nom dans tous les dossiers de sons.

Les fichiers posés directement dans `assets/textures/` ou `assets/sounds/` forment les packs
implicites `assets-textures` et `assets-sounds`. Dans `assets/sounds/`, les dossiers `bgm/`,
`effect/`, `stream/` et `ui/` sont des chemins du client, pas des packs.

## Le manifeste `patch.toml`

À la racine du pack. Seule la section `[patch]` avec `id` et `name` est obligatoire.

```toml
[patch]
id = "mon-pack"                 # identifiant unique et stable (de préférence le nom du dossier)
name = "Mon pack"               # nom affiché
version = "1.0.0"
author = "Moi"
description = "Ce que fait le pack"
category = "graphics"           # "graphics", "sounds" ou "mixed" ; absent : déduit du contenu
priority = 50                   # plus grand = appliqué par-dessus les autres packs des joueurs
min_archrust = "0.1"            # version minimale du client ; un client plus ancien le signale
homepage = "https://…"          # facultatif

[[textures]]                    # remplace une texture par son ID
match = "a0057aab"              # ID exact, ou motif avec * (ex. "a0057*", "*t" = tout le sol)
file = "textures/a0057aab.png"
scale = 1.0                     # facteur d'échelle des coordonnées de texture (défaut 1)

[[models]]                      # remplace un modèle par un glTF/GLB
match = "character/a0000060.ecl"
file = "modeles/humain.glb"
scale = 100.0                   # glTF en mètres → unités ArchLord (≈ cm)

[[files]]                       # remplace un fichier du client par son chemin (interface, tables…)
path = "texture/ui/ac_base.png"
file = "interface/ac_base.png"

[[sounds]]                      # remplace un son par son ID (chemin sous sound/)
path = "ui/block.wav"
file = "sons/bip.wav"
```

Chaque section `[[…]]` se répète autant que voulu. Avec un manifeste, **seul ce qu'il déclare** est
utilisé : les autres fichiers du dossier sont ignorés.

## Ordre entre les packs

Pour chaque asset, le client cherche :

1. dans les packs des joueurs (`assets/`, `patches/`), du plus prioritaire au moins prioritaire
   (`priority`, puis l'ordre alphabétique des `id`) ; les packs sans manifeste ont la priorité 0 ;
2. dans le pack officiel `free-assets/` ;
3. dans les données d'origine du client.

Le premier qui fournit l'asset l'emporte. Un fichier absent ou illisible est signalé dans le journal et
le pack suivant est essayé.

## Activer, désactiver, ordonner

En jeu, **Options** (Échap ou `/reglages`) → **Packs de ressources** :

- deux listes, **Graphismes** et **Sons** ; une case par pack pour l'activer ou le désactiver ;
- **Haut** / **Bas** pour changer son ordre ;
- au survol : description, auteur, catégorie, priorité, contenu ; problèmes en rouge (fichier
  manquant, client trop ancien) ;
- **Rétablir la configuration par défaut**.

Ces choix sont enregistrés dans `saved-variables/packs.toml` et s'appliquent au prochain démarrage
(les packs déposés, eux, s'appliquent tout de suite).

## Partager un pack

- sans manifeste : compressez le dossier en `.zip` ;
- avec manifeste : `ArchRust.exe patch build <dossier> <pack>.ahp` vérifie les fichiers et construit
  l'archive ; `ArchRust.exe patch check <dossier>` vérifie seulement.

Le joueur dépose l'archive telle quelle dans `assets/textures/`, `assets/sounds/` ou `patches/`.

**Ne partagez que des créations dont vous avez les droits.** Un pack ne doit contenir aucun fichier
extrait du client ArchLord, même retouché.

## Formats et limites

| Asset | Formats | Limites |
|---|---|---|
| Textures | PNG, DDS, BMP, JPEG, TGA, TIFF ; toute taille | les UV restent celles du modèle |
| Images d'interface | idem | même nom et même extension ; la mise en page reste celle du client |
| Sons | WAV, MP3 | OGG et FLAC non lus |
| Modèles | glTF / GLB (`[[models]]`) | **statiques** : pas de squelette ni d'animation |
| Tables `ini` | format d'origine, par `[[files]]` | à manier avec prudence |
| Shaders | WGSL (`[[shaders]]`) | déclarés, pas encore appliqués par le moteur |

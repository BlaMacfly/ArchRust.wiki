<p align="right"><a href="EN-Asset-IDs">🇬🇧 Read in English</a></p>

# IDs des assets

Chaque asset du client ArchLord (texture, image d'interface, son) a un **ID** : le nom sous lequel les
tables (`ItemTemplateAll.ini`, `charactertemplateclient.ini`, `skyset.ini`…) et les modèles RenderWare
le désignent déjà. ArchRust reprend ces noms tels quels : un pack qui fournit un fichier portant un ID
remplace l'asset partout où le jeu l'utilise, sans toucher aux tables.

## Les trois sortes d'ID

| Sorte | Forme de l'ID | Exemple | Fichier à déposer |
|---|---|---|---|
| **Texture** | nom RenderWare, **sans extension** | `b00060aa` | `assets/textures/b00060aa.png` (extension libre) |
| **Image lue par chemin** (interface, minicarte) | nom du fichier **avec** son extension | `ac_base.png`, `map1728a.png` | `assets/textures/ac_base.png` (même extension) |
| **Son** | chemin sous `sound/` | `ui/click.wav` | `assets/sounds/ui/click.wav` |

Les IDs ne tiennent compte ni de la casse ni du dossier où le client range la texture
(`texture/character`, `texture/world/high`…) : `B00060AA`, `b00060aa` et une texture de qualité
« high » ou « low » sont le même asset.

## Le catalogue

```bash
ArchRust.exe assets catalogue                 # ou : archrust assets catalogue <dossier>
```

écrit dans `assets/catalogue/` (ou le dossier donné) deux tableaux UTF-8, séparés par `;`, lisibles
dans un tableur :

| Fichier | Colonnes |
|---|---|
| `textures.csv` | `id` ; `famille` ; `source` (dossiers du client qui la contiennent) ; `octets` |
| `sons.csv` | `id` ; `famille` ; `source` (dossier, ou pack `.pk` pour les effets) ; `octets` |

Le catalogue est tiré **de votre client** : il n'est pas publié (les noms et tailles décrivent les
données de l'éditeur). Pour le client Archonia, il compte environ 26 800 textures et 4 800 sons.

## Familles et conventions de nom

### Textures

| Famille (`famille`) | Nombre | Forme des noms | Exemples | Contenu |
|---|---|---|---|---|
| `character` | ~7 400 | `a{n}aa`, `a{n}ab`…, `b{n}aa`…, `d{n}aa`… | `a00055ab`, `b00060aa`, `d01fb1ac` | personnages, PNJ, monstres ; `b…` = vêtements par défaut d'une race, `d…` = panoplies d'armure |
| `item` | ~7 200 | `l{n}` | `l0000c2b` | icônes d'objets de l'inventaire |
| `object` | ~5 000 | `h{n}aa`… | `h2b400ab` | décor : bâtiments, arbres, rochers |
| `ui` | ~2 500 | nom de fichier complet | `ac_base.png`, `adashicon.png` | images de l'interface |
| `skill` | ~2 100 | `p…`, `q…`, `r…` | `r0000081`, `q00004d4` | icônes de compétences |
| `effect` | ~900 | `k…`, `s…`, noms en clair | `k1b7400aa`, `oread_lv1` | effets visuels, ailes |
| `world` | ~780 | `a{n}t` | `a0b0700t` | textures du sol |
| `minimap` | ~740 | `map{n}{lettre}.png` (extension comprise) | `map1728a.png` | minicarte, par morceaux |
| `worldmap` | 90 | `wmap{n}` | `wmap0058` | carte du monde |
| `etc` | ~70 | noms en clair | `sky00001`, `grass_orc_01` | ciel (`sky000NN`), herbes, divers |

Deux cas particuliers ne figurent pas dans le catalogue :

- **cartes de couleurs des secteurs** : `R{x},{y}` (ex. `R325,389`), une par secteur du monde,
  128 × 128 ; elles teintent le sol ;
- **variantes de qualité** : `texture/character/high`, `medium`, `low` contiennent les mêmes IDs que
  `texture/character`. Un seul fichier les remplace toutes.

Le ciel, par exemple : `sky00000` (bande d'horizon), `sky00001` (lune), `sky00005` (astre orangé),
`sky00002`, `sky00003`, `sky00009`, `sky00010` (nuages). La table `skyset.ini` donne, pour chaque
région et chaque heure, lesquels sont affichés.

### Sons

| Famille | Nombre | Forme de l'ID | Exemple | Contenu |
|---|---|---|---|---|
| `effect` | ~4 500 | `effect/{pack}{n}.wav` | `effect/aa0000.wav` | effets sonores (rangés dans les packs `sound/effect/*.pk`) |
| `ui` | ~140 | `ui/{nom}.wav` | `ui/alarm2.wav` | sons d'interface |
| `stream` | ~65 | `stream/{nom}.mp3` | `stream/a_cav_d.mp3` | ambiances (suffixe `_d` jour, `_e` aube, `_n` soir, `_m` nuit) |
| `bgm` | ~65 | `bgm/{nom}.mp3` | `bgm/hft_001.mp3` | musiques |

Un effet sonore se remplace comme un fichier isolé, même s'il est rangé dans un pack `.pk` du client.

## Trouver l'ID de ce qu'on voit en jeu

| On cherche… | Méthode |
|---|---|
| la texture d'un modèle | `ArchRust.exe inspect model character <modèle>.ecl` → `matériaux : …` |
| le modèle d'un personnage | colonne `DFF` de `charactertemplateclient.ini` (TID du personnage) |
| la texture d'un équipement | colonnes `BASE_DFF` et `TEXTURE` d'`ItemTemplateAll.ini` |
| la musique d'une région | `skyset.ini`, clés `HH_BackGroundMusic` (tranches horaires `00`, `05`, `07`, `13`, `19`, `21`) |
| une texture précise | `ArchRust.exe extract texture <id> apercu.png` pour la regarder |
| un son précis | `/sound <chemin>` en jeu pour l'écouter |

`ArchRust.exe inspect table <fichier.ini>` affiche une table du client en clair.

## Résolution

Pour chaque asset demandé par le jeu, le client cherche dans cet ordre :

1. les packs des joueurs (`assets/`, `patches/`), du plus prioritaire au moins prioritaire ;
2. le pack officiel `free-assets/` ;
3. les données d'origine du client.

Le premier qui fournit l'ID l'emporte. Un fichier absent ou illisible est signalé dans le journal et le
pack suivant est essayé : un pack défectueux ne casse pas le jeu.

## À venir : IDs de créations

Aujourd'hui, un pack **remplace** un asset existant. Pour **ajouter** des assets nouveaux (une
texture que seule une nouvelle ligne de table utiliserait), une plage d'IDs réservée aux créations,
déclarée dans un registre que le client et le serveur ArchCore liront tous deux, est à l'étude.

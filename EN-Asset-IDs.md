<p align="right"><a href="FR-IDs-des-assets">🇫🇷 Lire en français</a></p>

# Asset IDs

Every asset of the ArchLord client (texture, UI image, sound) has an **ID**: the name by which the
tables (`ItemTemplateAll.ini`, `charactertemplateclient.ini`, `skyset.ini`…) and RenderWare models
already refer to it. ArchRust uses these names as they are: a pack that supplies a file bearing an ID
replaces the asset everywhere the game uses it, without touching the tables.

## The three kinds of ID

| Kind | ID form | Example | File to drop |
|---|---|---|---|
| **Texture** | RenderWare name, **without extension** | `b00060aa` | `assets/textures/b00060aa.png` (any extension) |
| **Image read by path** (UI, minimap) | file name **with** its extension | `ac_base.png`, `map1728a.png` | `assets/textures/ac_base.png` (same extension) |
| **Sound** | path under `sound/` | `ui/click.wav` | `assets/sounds/ui/click.wav` |

IDs ignore case and the folder where the client stores the texture (`texture/character`,
`texture/world/high`…): `B00060AA`, `b00060aa` and a "high" or "low" quality texture are the same
asset.

## The catalogue

```bash
ArchRust.exe assets catalogue                 # or: archrust assets catalogue <folder>
```

writes two UTF-8, `;`-separated tables into `assets/catalogue/` (or the given folder), readable in a
spreadsheet:

| File | Columns |
|---|---|
| `textures.csv` | `id`; `famille` (family); `source` (client folders holding it); `octets` (bytes) |
| `sons.csv` | `id`; `famille`; `source` (folder, or `.pk` pack for effects); `octets` |

The catalogue is drawn **from your client**: it is not published (names and sizes describe the
publisher's data). For the Archonia client it lists about 26,800 textures and 4,800 sounds.

## Families and naming

### Textures

| Family (`famille`) | Count | Name form | Examples | Content |
|---|---|---|---|---|
| `character` | ~7,400 | `a{n}aa`, `a{n}ab`…, `b{n}aa`…, `d{n}aa`… | `a00055ab`, `b00060aa`, `d01fb1ac` | characters, NPCs, monsters; `b…` = a race's default clothes, `d…` = armour sets |
| `item` | ~7,200 | `l{n}` | `l0000c2b` | inventory item icons |
| `object` | ~5,000 | `h{n}aa`… | `h2b400ab` | scenery: buildings, trees, rocks |
| `ui` | ~2,500 | full file name | `ac_base.png`, `adashicon.png` | interface images |
| `skill` | ~2,100 | `p…`, `q…`, `r…` | `r0000081`, `q00004d4` | skill icons |
| `effect` | ~900 | `k…`, `s…`, plain names | `k1b7400aa`, `oread_lv1` | visual effects, wings |
| `world` | ~780 | `a{n}t` | `a0b0700t` | ground textures |
| `minimap` | ~740 | `map{n}{letter}.png` (extension included) | `map1728a.png` | minimap, in pieces |
| `worldmap` | 90 | `wmap{n}` | `wmap0058` | world map |
| `etc` | ~70 | plain names | `sky00001`, `grass_orc_01` | sky (`sky000NN`), grass, misc |

Two special cases are not in the catalogue:

- **sector colour maps**: `R{x},{y}` (e.g. `R325,389`), one per world sector, 128 × 128; they tint the
  ground;
- **quality variants**: `texture/character/high`, `medium`, `low` hold the same IDs as
  `texture/character`. One file replaces them all.

The sky, for instance: `sky00000` (horizon band), `sky00001` (moon), `sky00005` (orange star),
`sky00002`, `sky00003`, `sky00009`, `sky00010` (clouds). The `skyset.ini` table gives, for each region
and each hour, which ones are shown.

### Sounds

| Family | Count | ID form | Example | Content |
|---|---|---|---|---|
| `effect` | ~4,500 | `effect/{pack}{n}.wav` | `effect/aa0000.wav` | sound effects (stored in the `sound/effect/*.pk` packs) |
| `ui` | ~140 | `ui/{name}.wav` | `ui/alarm2.wav` | interface sounds |
| `stream` | ~65 | `stream/{name}.mp3` | `stream/a_cav_d.mp3` | ambiences (suffix `_d` day, `_e` dawn, `_n` evening, `_m` night) |
| `bgm` | ~65 | `bgm/{name}.mp3` | `bgm/hft_001.mp3` | music |

A sound effect is replaced like a standalone file, even though the client stores it in a `.pk` pack.

## Finding the ID of what you see in game

| Looking for… | How |
|---|---|
| a model's texture | `ArchRust.exe inspect model character <model>.ecl` → `matériaux : …` |
| a character's model | `DFF` column of `charactertemplateclient.ini` (the character's TID) |
| an equipment texture | `BASE_DFF` and `TEXTURE` columns of `ItemTemplateAll.ini` |
| a region's music | `skyset.ini`, `HH_BackGroundMusic` keys (time slots `00`, `05`, `07`, `13`, `19`, `21`) |
| a given texture | `ArchRust.exe extract texture <id> preview.png` to look at it |
| a given sound | `/sound <path>` in game to listen to it |

`ArchRust.exe inspect table <file.ini>` prints a client table in clear text.

## Resolution

For each asset the game asks for, the client looks in this order:

1. the players' packs (`assets/`, `patches/`), from highest to lowest priority;
2. the official `free-assets/` pack;
3. the client's original data.

The first one supplying the ID wins. A missing or unreadable file is reported in the log and the next
pack is tried: a broken pack never breaks the game.

## Coming next: creation IDs

Today a pack **replaces** an existing asset. To **add** new assets (a texture that only a new table
row would use), an ID range reserved for creations, declared in a registry that both the client and
the ArchCore server would read, is being studied.

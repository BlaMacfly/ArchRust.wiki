<p align="right"><a href="FR-Creer-des-assets">🇫🇷 Lire en français</a></p>

# Creating assets for ArchRust

ArchRust can show **your** textures and play **your** sounds instead of the game's, without touching
the client files and without compiling anything. Drop a file in the right folder: the client picks it
up **while you play**.

> This page is for creators. The list of identifiers is on [[Asset IDs|EN-Asset-IDs]], the full pack
> format on [[Packs and manifest|EN-Packs-and-manifest]].

## In short

```text
ArchRust.exe
assets/
├── textures/        ← your textures and UI images
│   └── b00060aa.png    replaces texture "b00060aa"
└── sounds/          ← your sounds
    └── ui/click.wav    replaces sound "sound/ui/click.wav"
```

1. find the **ID** of the asset to replace;
2. create your file and **name it after that ID**;
3. drop it into `assets/textures/` or `assets/sounds/`;
4. a few seconds later the game shows it (a `[système] packs rechargés` message confirms it in the
   chat).

Remove the file: the original comes back, still without restarting the game.

## The folders

The `assets/` folder sits next to `ArchRust.exe` (in "Client ArchRust" for players, at the root of the
repository for developers). The client creates it on first launch, with a `LISEZMOI.txt` notice.

| Folder | What goes there | Formats |
|---|---|---|
| `assets/textures/` | model, ground, sky and effect textures; icons; UI images | PNG, DDS, BMP, JPEG, TGA, TIFF |
| `assets/sounds/` | sound effects, UI sounds, ambiences, music | WAV, MP3 |

In each one you can drop:

| What | How the client reads it |
|---|---|
| a **single file** | it joins the implicit pack `assets-textures` or `assets-sounds` |
| a **folder** | a pack (named after the folder) |
| a `.zip` or `.ahp` **archive** | a pack, like a folder |

A folder or archive containing a `patch.toml` follows its manifest; otherwise **each file replaces
the asset that bears its name**.

## Step 1: find the asset ID

Every client asset has an **ID**: the name the game already knows it by in its tables and models.
Three ways to find it:

- **the catalogue**: `ArchRust.exe assets catalogue` writes `assets/catalogue/textures.csv` and
  `sons.csv`, the full list (about 26,800 textures and 4,800 sounds), to open in a spreadsheet;
- **from a model**: `ArchRust.exe inspect model character b0000060.ecl` shows the textures it uses
  (`matériaux : B00060AA`);
- **by family**: names follow rules (characters `a…`, ground `a…t`, icons `l…`, sky `sky000NN`…),
  detailed on [[Asset IDs|EN-Asset-IDs]].

## Step 2: start from the original

Extract the original asset to keep its template (UV layout, sound length):

```bash
ArchRust.exe extract texture b00060aa b00060aa-original.png
ArchRust.exe inspect texture b00060aa        # size, format, transparency
ArchRust.exe extract sound sound/ui/block.wav block-original.wav
```

> **Rights**: these extracted files belong to the game's publisher. Use them as a working template,
> but never share them, neither as they are nor edited. Only publish your own creations.

## Step 3: create

### Textures

- **Same name as the ID**, any extension: `b00060aa.png`, `b00060aa.dds`… (case-insensitive).
- **Any size**: a 4096 × 4096 texture replaces a 1024 × 1024 one; UV coordinates stay those of the
  model, so keep the original's **proportions** and **layout**.
- **Transparency**: alpha is honoured. The game hides nearly transparent pixels (alpha below 30%) on
  models.
- **UI and minimap images**: same name **and** same extension as the original (`ac_base.png`, `map1728a.png`). The layout stays the
  client's: the image is stretched into its original slot.
- Subfolders of a pack are only for tidying: `my-pack/ground/a0057aab.png` does replace `a0057aab`.

### Sounds

- A sound's ID is its **path under `sound/`**: `ui/click.wav`, `bgm/hft_001.mp3`,
  `effect/aa0000.wav`.
- In `assets/sounds/`, the `bgm/`, `effect/`, `stream/` and `ui/` folders are the client's:
  `assets/sounds/bgm/hft_001.mp3` replaces the music `sound/bgm/hft_001.mp3`.
- In a pack (a folder of yours), a sound at its root replaces that name **in any folder**:
  `my-sounds/click.wav` replaces `sound/ui/click.wav` as well as `sound/effect/click.wav`.
- WAV or MP3; OGG and FLAC are not read.

## Step 4: drop and check in game

Drop the file while the game is running. The client looks at `assets/` and `patches/` every two seconds
and applies a change once the folder has stopped moving (a copy in progress is never read half-way).
Everything updates live:

| Asset | When it shows |
|---|---|
| character, NPC, monster and object textures | immediately |
| ground | sectors rebuild within a few frames |
| UI images, minimap | next time they are drawn |
| sounds | next time they play (`/sound <path>` to listen right away) |
| music already playing | at the next music change |
| glTF models (`[[models]]`) | next time the character or object loads |

The client log (`RUST_LOG=archrust_engine::assets=debug`) tells which pack supplies each file:
`sound/ui/click.wav fourni par le pack assets-sounds`.

## Step 5: bundle and share

Once you have several files, put them in a **folder** (a pack) and give it a `patch.toml` manifest to
set a name, version, author and priority:

```toml
[patch]
id = "hd-armours"
name = "HD armours"
version = "1.0.0"
author = "You"
description = "Redrawn default armours"
```

Without `[[textures]]` or `[[sounds]]` lists, the manifest only describes the pack; to keep automatic
recognition by file name, leave the manifest out. The full rules (`*` patterns, priorities, `.ahp`
archives) are on [[Packs and manifest|EN-Packs-and-manifest]].

To share: zip the folder (or `ArchRust.exe patch build <folder> <pack>.ahp` if it has a manifest).
Players drop it as is into `assets/textures/` or `assets/sounds/`.

## Full example

Replace the human warrior's default armour (TID 96):

```bash
ArchRust.exe inspect model character b0000060.ecl     # → matériaux : B00060AA
ArchRust.exe extract texture b00060aa template.png     # 1024 × 1024, UV template
# … draw your version following the template …
copy my-armour.png "assets\textures\b00060aa.png"      # the game applies it within seconds
```

## FAQ

**My file does not show.** Check the name (the exact ID); for a UI image the extension matters too.
The `[système] packs rechargés` message should appear in the chat. An unreadable file (corrupted
image) is reported in the log and the game falls back to the next pack.

**Two packs replace the same asset.** The higher-priority one wins; set the order in **Options →
Packs de ressources** (see [[Packs and manifest|EN-Packs-and-manifest]]).

**Can I add a brand-new asset?** Not yet: a pack **replaces** an asset the client already knows. IDs
reserved for creations, callable from the game tables, are planned.

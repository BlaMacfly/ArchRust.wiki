<p align="right"><a href="FR-Packs-et-manifeste">🇫🇷 Lire en français</a></p>

# Packs and manifest

A **pack** is a set of assets shipped together: a folder or an archive. This page describes the
folders to put them in, the `patch.toml` manifest, the order between packs and sharing. For a first
asset, start with [[Creating assets|EN-Creating-assets]].

## Where to put a pack

| Folder | Content | Manifest | Applied |
|---|---|---|---|
| `assets/textures/` | textures, UI images | optional | while playing |
| `assets/sounds/` | sounds | optional | while playing |
| `patches/` | any kind of pack (textures, sounds, models, files) | **required** | while playing |
| `free-assets/` | official ArchRust pack | required | at startup |

All of them sit next to `ArchRust.exe`. In `assets/` and `patches/`, a pack is a **folder** or an
**archive** (`.zip` or `.ahp` in `assets/`, `.ahp` in `patches/`).

## Pack without a manifest (`assets/` only)

The client infers the content from the file names:

- `assets/textures/`: each image (PNG, DDS, BMP, JPEG, TGA, TIFF) replaces the texture whose ID is its
  name without extension, and the UI image bearing exactly its name;
- `assets/sounds/`: each WAV or MP3 replaces the sound whose ID is its path in the pack
  (`ui/click.wav`); at the root of the pack, it replaces that name in every sound folder.

Files placed directly in `assets/textures/` or `assets/sounds/` form the implicit packs
`assets-textures` and `assets-sounds`. In `assets/sounds/`, the `bgm/`, `effect/`, `stream/` and
`ui/` folders are client paths, not packs.

## The `patch.toml` manifest

At the root of the pack. Only the `[patch]` section with `id` and `name` is required.

```toml
[patch]
id = "my-pack"                  # unique, stable identifier (ideally the folder name)
name = "My pack"                # display name
version = "1.0.0"
author = "Me"
description = "What the pack does"
category = "graphics"           # "graphics", "sounds" or "mixed"; missing: inferred from the content
priority = 50                   # higher = applied over the other players' packs
min_archrust = "0.1"            # minimum client version; an older client reports it
homepage = "https://…"          # optional

[[textures]]                    # replaces a texture by its ID
match = "a0057aab"              # exact ID, or a pattern with * (e.g. "a0057*", "*t" = all the ground)
file = "textures/a0057aab.png"
scale = 1.0                     # texture coordinate scale (default 1)

[[models]]                      # replaces a model with a glTF/GLB
match = "character/a0000060.ecl"
file = "models/human.glb"
scale = 100.0                   # glTF in metres → ArchLord units (≈ cm)

[[files]]                       # replaces a client file by its path (UI, tables…)
path = "texture/ui/ac_base.png"
file = "ui/ac_base.png"

[[sounds]]                      # replaces a sound by its ID (path under sound/)
path = "ui/block.wav"
file = "sounds/beep.wav"
```

Each `[[…]]` section can be repeated as often as needed. With a manifest, **only what it declares** is
used: the other files of the folder are ignored.

## Order between packs

For each asset, the client looks:

1. in the players' packs (`assets/`, `patches/`), from highest to lowest priority (`priority`, then
   the alphabetical order of `id`); packs without a manifest have priority 0;
2. in the official `free-assets/` pack;
3. in the client's original data.

The first one supplying the asset wins. A missing or unreadable file is reported in the log and the
next pack is tried.

## Enable, disable, reorder

In game, **Options** (Esc or `/reglages`) → **Packs de ressources**:

- two lists, **Graphics** and **Sounds**; a checkbox per pack to enable or disable it;
- **Haut** / **Bas** (up / down) to change its order;
- on hover: description, author, category, priority, content; problems in red (missing file, client
  too old);
- **Rétablir la configuration par défaut** (restore defaults).

These choices are saved in `saved-variables/packs.toml` and apply on the next startup (dropped packs,
on the other hand, apply right away).

## Sharing a pack

- without a manifest: zip the folder;
- with a manifest: `ArchRust.exe patch build <folder> <pack>.ahp` checks the files and builds the
  archive; `ArchRust.exe patch check <folder>` only checks.

Players drop the archive as is into `assets/textures/`, `assets/sounds/` or `patches/`.

**Only share creations you hold the rights to.** A pack must not contain any file extracted from the
ArchLord client, even edited.

## Formats and limits

| Asset | Formats | Limits |
|---|---|---|
| Textures | PNG, DDS, BMP, JPEG, TGA, TIFF; any size | UVs stay those of the model |
| UI images | same | same name and extension; the layout stays the client's |
| Sounds | WAV, MP3 | OGG and FLAC not read |
| Models | glTF / GLB (`[[models]]`) | **static**: no skeleton or animation |
| `ini` tables | original format, via `[[files]]` | handle with care |
| Shaders | WGSL (`[[shaders]]`) | declared, not applied by the engine yet |

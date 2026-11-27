# 🎨 Pellizzola Brothers (textures & sprites)

**Asset library for Pellizzola Brothers.** Contains all block sprites, enemy sprites, interactive items, character designs, backdrops and UI elements.

![Assets](https://img.shields.io/badge/Asset%20Library-PNG%20Sprites-important)
![Organization](https://img.shields.io/badge/Organized-By%20Category-blueviolet)
![Format](https://img.shields.io/badge/Format-PNG%20%2B%20Spritesheets-9cf)
![License](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)

## Table of Contents

- [Directory Structure](#directory-structure)
- [Asset Inventory](#asset-inventory)
  - [Blocks (Structural)](#blocks-structural)
  - [Interactives (Collectibles)](#interactives-collectibles)
  - [Enemies](#enemies)
  - [Characters](#characters)
  - [Backdrops](#backdrops)
  - [UI & Icons](#ui--icons)
- [Naming Conventions](#naming-conventions)
- [Adding New Assets](#adding-new-assets)
- [Asset Format Specifications](#asset-format-specifications)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)
- [Related Projects](#related-projects)

## Directory Structure

```
textures/
├── blocks/              Block sprites, 00.png to 11.png, in column order
├── enemies/             Enemy & hazard sprites
├── interactives/        Collectibles (pizza, coin, energy drink)
├── characters/          Player & NPC sprites
├── backdrops/           Scene background images
├── ui/                  UI panels, HUD elements
├── sheets/              Spritesheets: blocks, entities, player
└── README.md            This file
```

## Asset Inventory

### Blocks (Structural)

**Location:** `blocks/` directory
**Spritesheet:** `sheets/blocks.png` (critical — column order is the contract)

`blocks/` holds one PNG per block, numbered in column order. `sheets/blocks.png` packs them left to right into one 32 px row, and the column order defines block IDs. An ID is the block's column plus one, because `000` is air:

| Block ID | Name | File | Notes |
|----------|------|------|-------|
| 1 | Brick | `blocks/00.png` | Basic solid block |
| 2 | Floor Block | `blocks/01.png` | Horizontal surface |
| 3 | Ice Floor Block | `blocks/02.png` | Icy surface |
| 4 | Exclamation Block | `blocks/03.png` | Destructible block; an entity |
| 5 | Arrow Sign | `blocks/04.png` | Passthrough directional sign; an entity |
| 6 | Sponge | `blocks/05.png` | Soft block |
| 7 | Gravel | `blocks/06.png` | Heavy solid block |
| 8 | Frozen Floor Block | `blocks/07.png` | Ice variant |
| 9 | Ice Exclamation Block | `blocks/08.png` | Icy destructible; an entity |
| 10 | Note Block | `blocks/09.png` | Musical/bouncy block |
| 11 | Sand | `blocks/10.png` | Desert theme |
| 12 | End Sign | `blocks/11.png` | Unique goal block, one per level; an entity |

The start, diamond, silver and cloud blocks were removed in the restructure, and the lucky, gold and bronze blocks were removed before it.

**⚠️ CRITICAL:** The column order of `sheets/blocks.png` **is the contract** for block IDs. Changing it changes what every ID means.

### Interactives (Collectibles)

**Location:** `interactives/` directory

Collectibles are entities, not block tiles. Each one is a directory of frames, `00.png` being the idle one:

| Folder | Effect |
|--------|--------|
| `interactives/pizza/` | Health/points |
| `interactives/coin/` | Currency/collectible |
| `interactives/energy_drink/` | Stamina/boost |

Block IDs 43–46 once held collectibles. They stay reserved and must not be given to a block. The star (46) was removed with its sprite.

### Enemies

**Location:** `enemies/` directory

Hazardous entities that damage the player, each a directory of frames:

| Folder | Behavior |
|--------|----------|
| `enemies/chapeleira/` | Floating witch-like enemy |
| `enemies/erick/` | Jumping monkey enemy |
| `enemies/pranta/` | Plant-like enemy |
| `enemies/tux/` | Sliding penguin enemy |
| `enemies/bullet/` | Projectile hazard |

The gombacrack sprites were removed from the library.

### Characters

**Location:** `characters/` directory

Playable and NPC character sprites, each a directory of frames. `characters/pellizzola/` is the player (`sheets/player.png`).

### Backdrops

**Location:** `backdrops/` directory

Full-screen or full-height scene backgrounds. The library ships one, `backdrops/00.png`.

### UI & Icons

**Location:** `ui/` directory

Larger UI elements (menus, win and lose scenes).

---

## Naming Conventions

Follow these rules when adding new assets:

### File Naming
- **Lowercase with underscores**: `energy_drink/`, `main_menu.png`
- **No spaces or special chars** (except underscore)
- **Descriptive**: `frozen_floor.png` is clear; `ff.png` is not
- **Frames**: `00.png`, `01.png`, … in walk order, so `00.png` is the idle frame

### Directory Organization
- **Category folders:**
  - `blocks/` — structural tiles, numbered in column order
  - `interactives/` — collectibles
  - `enemies/` — hazards and enemies
  - `characters/` — player and NPCs
  - `backdrops/` — scenes
  - `ui/` — interface elements

### Spritesheet Column Order
- Block files are numbered `NN.png` in column order, so a new block takes the next free number
- **Never insert a column in the middle** — always append new blocks at the end or rebuild the entire sheet

---

## Adding New Assets

### Adding a New Block Tile

1. **Create the PNG sprite** (recommended: 32×32 px, transparent background)
2. **Place it in `blocks/`** with the next number (`12.png`)
3. **Update `sheets/blocks.png`**:
   - Open in an image editor (Photoshop, GIMP, Aseprite)
   - Append the new sprite as a new column (maintain row height)
   - Save as PNG (8-bit or 32-bit with transparency)
4. **Assign a block ID**: the number plus one (`12.png` is `13`)

### Adding a New Enemy or Collectible

1. **Create a folder** in `enemies/` or `interactives/` with its frames as `00.png`, `01.png`, …
2. **Rebuild `sheets/entities.png`** with `convert.py`. It packs folders in alphabetical order, so a new folder shifts the rows after it.

### Adding a New Backdrop

**Place the PNG** in `backdrops/` (see Backdrop Format).

---

## Asset Format Specifications

### Sprite Format
- **Format:** PNG with transparency (RGBA)
- **Color depth:** 8-bit indexed or 32-bit full color (transparency channel required)
- **Dimensions:** 32×32 px for blocks and most entities (`erick`'s frames are 64×64).
- **Compression:** PNG, lossless — no JPG
- **Background:** Transparent (0 alpha for empty areas)

### Spritesheet Format (`sheets/blocks.png`)
- **Format:** PNG with transparency
- **Layout:** Single row, one column per block
- **Column width:** 32 px per block
- **Row height:** 32 px
- **Spacing:** 0 px (no gaps between columns)
- **Order:** Column N holds `blocks/(N-1).png`, so block ID = column + 1

### Backdrop Format
- **Format:** PNG (transparency optional)
- **Dimensions:** Landscape, at least 1080×720 px (2× recommended for HiDPI)
- **Aspect ratio:** 16:9 or 3:2
- **Compression:** Lossless PNG

---

## Known Limitations

- **Spritesheet brittleness:** Inserting a column in the middle of `sheets/blocks.png` shifts all subsequent block IDs. Always append or rebuild the entire sheet.
- **Single character sheet:** `sheets/player.png` packs only `characters/pellizzola/`.

---

## Contributing

Contributions welcome! When adding or updating assets:

1. **Sprite quality:**
   - Use consistent pixel art style across the category
   - Test sprites at 2× and 0.5× scale to verify readability
   - Provide clear, opaque backgrounds (or transparent where appropriate)

2. **Documentation:**
   - Update this README's asset inventory if adding a new category or block ID
   - Include a commit message explaining the asset's purpose and block ID

---

## License

Except where otherwise noted, all assets in this repository are licensed under **All Rights Reserved**. Individual asset licensing may vary — see the `LICENSE` file at the repository root for details.

Sprites are property of the Pellizzola Brothers project and may not be used without permission.

---

## Related Projects

- [studio](https://github.com/pellizzola-brothers/studio)
- [game](https://github.com/pellizzola-brothers/game)
- [website](https://github.com/pellizzola-brothers/website)

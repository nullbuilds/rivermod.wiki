## Overview

This page outlines what is known about the various files in Riverworld's installation. Custom [ImHex] patterns are provided for files which are at least partially understood.

Being developed by a French studio, most of the game's files are written using French abbreviations. To aid in modding, [translations](#translations) for common abbreviations are provided as a reference.

**Legend:**
|  |  |
|:--:|:---|
| ✔️ | The file and its contents are completely understood |
| 💡 | The file's purpose and/or contents are partially known |
| 🚧 | The purpose and/or contents of the file are assumed but not yet proven |
| ❌ | The file's purpose and contents are unknown |

| File(s) | Analysis |
|:---|:--:|
| [📄`*.ASM`](#asm) | 💡 |
| [📄`*.BAK`](#bak) | 💡 |
| [📄`*.COL`](#col) | 🚧 |
| [📄`*.EXE`](#exe) | 💡 |
| [📄`*.HNS`](#hns) | ✔️ |
| [📄`*.LIN`](#lin) | ❌ |
| [📄`*.MAP`](#map) | ❌ |
| [📄`*.ME`](#me) | ✔️ |
| [📄`*.PNG`](#png) | 💡 |
| [📄`*.RAW`](#raw) | 🚧 |
| [📄`*.SPR`](#spr) | 🚧 |
| [📄`*.TRK`](#trk) | ❌ |
| [📄`*.WAV`](#wav) | 💡 |
| [📄`*.WWW`](#www) | 🚧 |
| [📄`*.XXX`](#xxx) | 💡 |
| [📄`*.XY`](#xy) | ❌ |
| [📄`*.ZON`](#zon) | ❌ |
| [📄`*.ZZZ`](#zzz) | 🚧 |
| [📄`CONFIG.L*`](#configl) | ❌ |
| [📄`GAME.DEF`](#gamedef) | 💡 |
| [📄`MAP0*.SAV`](#map0sav) | 💡 |
| [📄`MORPHOLO`](#morpholo) | ❌ |
| [📄`phrase*.txt`](#phrasetxt) | ✔️ |
| [📄`river.htm`](#riverhtm) | ✔️ |
| [📄`RIVER0*0.SAV`](#river00sav) | 💡 |
| [📄`Riverworld.ini`](#riverworldini) | 💡 |
| [📄`TOTALMAP.L*`](#totalmapl) | 💡 |
| [📄`Uninst.isu`](#uninstisu) | ✔️ |
| [📁`BORD/`](#bord) | 💡 |
| [📁`DATA/`](#data) | 💡 |
| [📁`EDITOR/`](#data) | 🚧 |
| [📁`GFX/`](#gfx) | 💡 |
| [📁`GIFS/`](#gifs) | 💡 |
| [📁`River/`](#river) | ✔️ |
| [📁`SCPE/`](#scpe) | ✔️ |
| [📁`Setup5/`](#setup5) | 💡 |
| [📁`Setup6/`](#setup6) | 🚧 |
| [📁`TABS/`](#tabs) | 🚧 |
| [📁`WAV/`](#wav) | 💡 |
| [📁`xxx/`](#xxx) | 💡 |

## File details

### 📄`*.ASM`

Stores the definitions for one of the game's 4 levels. Levels are one-indexed with the digit following the `L` indicating the level number (ex `LEVEL2.ASM` is the terrain data for level 2).

Most of this file's contents are not understood; however, it is known to set specify which [`TOTALMAP.L*`](#totalmapl) file will be used for the level's terrain, the list of textures to paint the terrain with, and which sky texture to load.

Some additional details from testing:

* You can change which character the player controls by changing the `TYPEPERSO` field of anyone to `PLAYER` and changing Burton's to `IA` or `IAFREE`
* You can change the starting health of NPCs
* You can change the model used for the grailstone per territory
* You can change who owns each territory
* You can change the models used for a resource
* You can change weapons/worker/vehicle costs
* You can change the cost of research

### 📄`*.BAK`

`GIFS/L1.bak` is the only file with this extension in the game and it appears to be a copy of `GIFS/L1.PNG`. This is very likely to be a standard backup file created by a text editor (like Multi-Edit) that was never intended to be included with the game. It is not believed to be used by the game.

### 📄`*.COL`

Believed to contain a color palette containing an arbitrary number of RGB colors using 8-bit channels. If true, it is suspected that such files are used to replace the colors of another image at runtime; additionally, the sequential naming of these files suggests the palette of the target image would be changed multiple times using different palettes to animate it.

### 📄`*.EXE`

`XWORLD.EXE` is the build of Riverworld using DirectX for rendering. Details of the game's memory and code are not known. `WWORLD.EXE` is the build of Riverworld using Glide/3DFX for rendering. Details of the game's memory and code are not known.

At least `XWORLD.EXE` (`WWORLD.EXE` not tested) contains strings implying the game has a cheat menu with, at minimum, the ability to switch levels. It is not currently known how, if at all, this menu can be accessed.

### 📄`*.HNS`

Custscene files formatted using Cryo's [HNM6 format][hnm6]. While complex and proprietary to Cryo, others have already reverse-engineered it and fully documented how it works. During gameplay, these files are streamed directly from the Riverworld CD from the `hnm/` directory.

### 📄`*.ME`

These files are related to a programming text editor called [Multi-Edit][multi-edit]. They were almost certainly included in the game installer by mistake and are not likely to be used.

### 📄`*.PNG`

Typical PNG images. Spot checking some files has led to the assumption that all of Riverworld's PNGs use 8-bit color channels in indexed color mode with no interlacing or alpha channel. It is unknown if Riverworld supports any other PNG format.

### 📄`*.RAW`

Believed to be a square image whose bytes represent indices into a color palette. It is suspected that the [`.COL`](#col) files are the palettes for these images. Regardless, it isn't clear what these images represent or if they even are used as images at all by the game (as opposed to be 2D arrays of data that happen to form an image).

### 📄`*.XXX`

These files store most, if not all, of the game's 3D models and are known to include vertices, normals, and material flag data. It is not currently known how animation data for these models is stored.

Most models are split into many smaller sub-objects within a single file; however, some files also contain multiple copies of what appears to be the same set of objects but shifted slightly off-center. The purpose of these duplicated objects is unknown.

### 📄`MAP0*.SAV`

:bookmark_tabs: [ImHex pattern](https://github.com/nullbuilds/rivermod/blob/main/resources/filetype-patterns/totalmap.hexpat)

Terrain save data for one of the game's 10 save slots in the same format as the [`TOTALMAP.L*`](#totalmapl) files. Save slots are zero-indexed with each index corresponding to a slot on the game's save/load screen with the top slot being 0. The second digit of the filename indicates the slot number (ex `MAP04.SAV` for slot 5). Each file is accompanied by a [`RIVER0*0.SAV`](#river00sav) file of the same slot number which contains the rest of the slot's save data.

When loading a save, the contents of this file are used instead of the corresponding map's `TOTALMAP.L*` file.

### 📄`RIVER0*0.SAV`

:bookmark_tabs: [ImHex pattern](https://github.com/nullbuilds/rivermod/blob/main/resources/filetype-patterns/river_sav.hexpat)

Primary save data for one of the game's 10 save slots. Save slots are zero-indexed with each index corresponding to a slot on the game's save/load screen with the top slot being 0. The middle digit of the filename indicates the slot number (ex `RIVER040.SAV` for slot 5). Each file is accompanied by a [`MAP0*.SAV`](#map0sav) file of the same slot number which contains the terrain data not included in this file.

How to read the majority of this file's contents is unknown.

### 📄`Riverworld.ini`

:bookmark_tabs: [ImHex pattern](https://github.com/nullbuilds/rivermod/blob/main/resources/filetype-patterns/riverworld_ini.hexpat)

Created dynamically by the installer and tells the game which drive to check for it's CD. The purpose of one byte in the file is unknown.

### 📄`TOTALMAP.L*`

:bookmark_tabs: [ImHex pattern](https://github.com/nullbuilds/rivermod/blob/main/resources/filetype-patterns/totalmap.hexpat)

Stores terrain data for one of the game's 4 levels. Levels are one-indexed with the digit following the `L` indicating the level number (ex `TOTALMAP.L2` is the terrain data for level 2).

The game's terrain is represented as a 512x512 grid of cells. Each cell is a quad split into two triangles from the top-left vertex to the bottom-right allowing each vertex of the quad to be at a different height; however, the terrain file only contains the height of one corner of each cell with the rest being computed (see [Vertex height calculation](#vertex-height-calculation)). Each cell is also assigned a texture using an zero-based index into the list of textures defined in the [`LEVEL*.ASM`](#asm) file which references this terrain file. Additionally, each cell is assigned several flags; however, the exact purpose of each flag is not fully understood.

#### Terrain traversal

The terrain's height does not appear to impact gameplay in any way. Characters and ground-based vehicles are snapped to the surface of the the terrain under them and are capable of traversing vertical cliffs with no side-effects. Additionally, the game does not set any automatic boundaries at the edges of the terrain. Assuming the edge cells are flagged as traversable in this file, characters are capable of walking past the edges of the terrain and wrapping around to the opposite side of the level (see [Vertex height calculation](#vertex-height-calculation)).

#### Vertex height calculation

The height value of a terrain cell stored in this file is backwards. A value of 0 indicates the maximum height while a value of 255 is the lowest. The unit of height and scale relative to the game's models is not known.

The grid of cells form a 513x513 mesh of vertices with each height value calculated as follows:
* The left and right top vertices of every cell on the first row are 0
* The bottom-left vertex of the first cell in the first row is also 0
* The bottom-left vertex of every other cell in the first column is set to the height of the bottom-right vertex of the last cell in the previous row
* The bottom-right vertex of every cell is set to the height defined in the file

In-game, the terrain is repeated horizontally with a one row offset so the vertices align. The game also displays infinite cells before and after the first and last rows respectively; however, these cells are rendered as though their heights were set to 0 and always use a texture index of 0 with exception of the the first cell after the last row which gets its bottom-right vertex height from the last cell of the last row (ie following the same logic as if it were a normal row).

### 📁`GIFS/`

Misleadingly, this directory primarily contains [.PNG](#png) files for the game's models. No .GIF files are present. UV-mapped PNGs in this directory all appear to be 256x256.

Also contains many sequentially named [.COL](#col) files.

It is speculated that Cryo used "GIFS" for the directory name since PNG was a relatively new format at the time.

### 📁`Setup5/`

The contents of this directory primarily contain menu UI elements for the game including those seemingly for the advertised multiplayer mode; however, there is no menu option within the game to start a multiplayer session and it is believed to have been cancelled before release. That said, [early reviews](https://www.game-over.net/review/october/river/) of the game claim that Cryo did release a standalone multiplayer version.

## Translations

### Ages/resources

* bois: wood
* boi: wood
* pier: stone
* pie: stone
* bron: bronze
* ferr: iron
* fer: iron
* poud: gun powder
* char: coal
* elec: electrical
* petr: oil
* pet: oil
* uran: uranium
* cybe: cyber
* stel: stellar
* brut: raw
* gise: deposit
* pois: fish
* ress: resource

### Buildings

* graal: grailstone
* depo: store
* forge: workshop
* forg: workshop
* atel: armory
* hang: civil port
* garde: watchtower
* gard: watchtower
* aero: airport
* ecol: laboratory
* hutp: house
* vila: house
* usin: civil factory
* usim: military factory
* mura: wall

### Weapons/tools/equipment

* jave: javelin
* bouc: shield
* mass: club
* armu: armor
* fusi: rifle
* boulet: bullet

### Vehicles

* rado: raft
* avio: plane
* fort: fortress
* freg: frigate
* soni: super-sonic aircraft
* grav: anti-grav vehicle
* vais: transporter

[imhex]: https://imhex.werwolv.net/
[hnm6]: https://wiki.multimedia.cx/index.php/HNM6
[multi-edit]: https://en.wikipedia.org/wiki/Multi-Edit

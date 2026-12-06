<p align="center">
  <img src="launcher/src/assets/logo.png" width="140" alt="Leila">
</p>

<h1 align="center">Leila V2</h1>

<h2 align="center">Now runs on AMD and NVIDIA cards</h2>

<p align="center">
  <b>Your game on PC with one click.</b><br>
  By tshado.
</p>

<p align="center">
  Leila V2 is the community's open work collected in one place, with our patches on top.
</p>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [leila.exe](../../releases) | Open `leila.exe` → pick your game folder → press Play |
| **Linux x64** | [Leila-Linux-x64.run](../../releases) | `chmod +x` → run installer |

## How to use

1. Download `leila.exe` from Releases.
2. Open it and pick your game folder.
3. Press Play.

That's all. Leila picks good starting settings for your PC the first time it opens. The first start builds the shaders, with progress shown. Everything else can be changed in the launcher.

Leila does not include the game or any of its files. You need your own copy.

## Features

**Launcher**

- One portable exe, no installer.
- Starting settings picked for your PC, so the first start already looks and runs its best.
- Quick settings on the Play page: graphics, upscaling, frame generation and frame rate, one click each.
- NVIDIA DLSS on RTX cards, AMD FSR upscaling and FSR frame generation on every other card.
- DLSS frame generation on RTX 30 cards through [MFG Unlocker](https://github.com/dashdogy/MFG-Unlocker), set up for you (experimental).
- Shaders built before the first start, and again only when an update changes them.
- A check of what your PC needs (Visual C++ runtime, drivers, memory, page file, free space) with one-click fixes where possible.
- A frame rate estimate from your own past runs.

**In the game**

- Leila's own look for every in-game box, the frame rate line and the stats panel.
- **Mod menu** (F4): heal and armour, wanted level, time of day, weather and more. It can be switched off in Settings.
- **F1**: save export and import, key bindings, the frame rate line and the stats panel.
- Story saves also written as readable JSON.
- Ray-traced lighting for fast PCs (off by default).
- Fixes for AMD cards: no driver crash when the pipeline cache loads, no device resets from copy work.
- Leila's name and icon on the game window and the taskbar.

## Requirements

- Windows 10 or 11, 64-bit
- A CPU with AVX2
- A Direct3D 12 graphics card with a recent driver (NVIDIA, AMD or Intel)
- 16 GB of RAM at least (32 GB recommended), and a page file of 24 GB or more on 16 GB
- An SSD with room for the shader cache

## License

GNU General Public License v3.0. See `LICENSE`.

## Disclaimer

Leila does not provide the game or any of its files, and is not affiliated with or endorsed by the game's publisher.

<!-- CeriumCore repository overview -->

<div align="center">

<img src="https://i.ibb.co/FL52490W/330-20261118105806.png" alt="CeriumCore logo" width="112">

# CeriumCore

**A modular core for texture packs and Lua plugins in Blockman GO**

A client-side toolkit for managing game textures, plugins, profiles and diagnostics in 5v5 Brawl.

[![Version](https://img.shields.io/badge/version-1.14%20Nebula-79C99A?style=flat-square&logo=github)](https://vforge.pythonanywhere.com/pack/35)
[![Build](https://img.shields.io/badge/build-11400-343B45?style=flat-square)]()
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Emulator-343B45?style=flat-square&logo=android)]()
[![License](https://img.shields.io/badge/license-Custom%20Terms-343B45?style=flat-square)](TERMS.md)

[Download](https://vforge.pythonanywhere.com/pack/35) · [Documentation](docs/) · [Changelog](CHANGELOG.md) · [Terms](TERMS.md)

</div>

---

## Overview

CeriumCore runs as a script inside the Blockman GO game package for **5v5 Brawl**. It provides a single in-game interface for texture packs, Lua plugins and utility features.

### Features

| Area | Capabilities |
| --- | --- |
| Texture packs | Manage and apply packs for Engine 1 and Engine 2 independently |
| Lua plugins | Run plugins through the built-in plugin manager and SDK |
| Profiles | Save settings and the selected texture pack |
| Utilities | Backup, reset, dump, diagnostics and ZIP validation |
| Interface | Russian and English languages, five themes, scaling and launcher position |
| Overlay | In-game FPS display |
| Markup | Colored and gradient text in texture-pack descriptions |

> **Compatibility:** CeriumCore is designed for **5v5 Brawl**. It is not expected to run in other Blockman GO games without manual porting.

## Installation

1. Download the CeriumCore archive from [VForge](https://vforge.pythonanywhere.com/pack/35).
2. Copy it to the following directory:

   ```text
   /storage/emulated/0/Android/data/com.sandboxol.blockymods/files/Download/SandboxOL/BlockManv2/map_temp/g20368480/
   ```

3. Replace the existing `g20368480.zip` with the downloaded archive. A file manager such as MT Manager can be used.
4. Launch **5v5 Brawl**. The **CERIUM** launcher button should appear in-game.

For the full walkthrough, see the [Russian installation guide](docs/INSTALL_RU.md) or [English installation guide](docs/INSTALL_EN.md).

## Managing content

### Texture packs

1. Download a texture pack from VForge.
2. Extract its files into `g20368480/cerium-texture/`.
3. Make sure the folder contains `texturepack.zip` and `manifest.json`. A `preview.png` file is optional.
4. In the game, open **CERIUM → PACKS → APPLY**.
5. Wait for the pack to load, then leave and re-enter the game.

### Lua plugins

1. Extract the plugin into `g20368480/cerium-scripts/`.
2. Make sure the folder contains `script.lua`. A `manifest.json` file is optional.
3. Open **CERIUM → PLUGINS** and select **RUN**.

Plugins are started manually. The legacy ON/OFF activation toggle is not part of the current release.

## Nebula 1.14

The current release is **CeriumCore 1.14 Nebula**, build **11400**.

- Cerium Markup 0.1 for colored and gradient pack descriptions.
- UTF-8-safe gradient rendering.
- Update checks from the CeriumCore menu.
- Improved pack description rendering.
- Simplified plugin workflow with manual execution.

See the [full changelog](CHANGELOG.md) for release history.

## FAQ

### Which platforms are supported?

CeriumCore is intended for Android and Android emulators, including BlueStacks, LDPlayer and NoxPlayer. iOS is not supported because the required game files are not accessible in the same way.

### Texture packs are not being applied. What should I check?

Verify the installation directory, confirm that the main archive is named `g20368480.zip`, check that the pack contains `texturepack.zip`, and make sure you are running **5v5 Brawl**.

### Is third-party Lua code safe?

Lua plugins are executable code. Only install plugins from sources you trust and review their contents when possible. The availability of a plugin or pack on a hosting platform should not be treated as a guarantee of safety.

## Documentation and project links

- [Documentation](docs/)
- [Installation — Russian](docs/INSTALL_RU.md)
- [Installation — English](docs/INSTALL_EN.md)
- [Changelog](CHANGELOG.md)
- [Terms of use](TERMS.md)
- [VForge project page](https://vforge.pythonanywhere.com/pack/35)
- [Telegram](https://t.me/korobkageri)
- [YouTube](https://youtube.com/@missgeraa)

## License

CeriumCore is distributed under custom terms. Read [TERMS.md](TERMS.md) before using or redistributing the project.

- Original author: **MissGera**
- Development assisted by **DeepSeek**, **Claude** and **ChatGPT**
- VForge: [vforge.pythonanywhere.com](https://vforge.pythonanywhere.com)

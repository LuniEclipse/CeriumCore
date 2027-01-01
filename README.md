![CeriumCore banner](https://i.ibb.co/FL52490W/330-20261118105806.png)

<div align="center">

# CeriumCore

**Ядро для текстур-паков и Lua-плагинов в Blockman GO**  
**A core for texture packs and Lua plugins in Blockman GO**

A modular in-game toolkit for 5v5 Brawl.

[![Version](https://img.shields.io/badge/version-1.14%20Nebula-8BCEB0?style=flat-square&logo=github)](https://vforge.pythonanywhere.com/pack/35)
[![Build](https://img.shields.io/badge/build-11400-64748B?style=flat-square&logo=git)]()
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Emulator-65A9D6?style=flat-square&logo=android)]()
[![Language](https://img.shields.io/badge/languages-RU%20%7C%20EN-A78BFA?style=flat-square&logo=googletranslate)]()
[![License](https://img.shields.io/badge/license-Custom%20Terms-D6A65C?style=flat-square)](TERMS.md)

[Download / Скачать](https://vforge.pythonanywhere.com/pack/35) · [Documentation / Документация](docs/) · [Changelog](CHANGELOG.md) · [Terms](TERMS.md)

</div>

---

<div align="center">

## 🇷🇺 Русская версия

*Информация о проекте на русском языке*

</div>

## О проекте

**CeriumCore** — ядро, работающее как скрипт внутри игрового архива Blockman GO. Оно предоставляет единый интерфейс для управления текстурами, Lua-плагинами и дополнительными инструментами в режиме **5v5 Brawl**.

### Возможности

| Раздел | Возможности |
| --- | --- |
| Текстуры | Установка и применение паков для Engine 1 и Engine 2 независимо друг от друга |
| Lua-плагины | Ручной запуск плагинов через встроенный менеджер и SDK |
| Профили | Сохранение настроек и выбранного текстур-пака |
| Инструменты | Резервное копирование, сброс, дамп, диагностика и проверка ZIP |
| Интерфейс | Русский и английский языки, пять тем, масштаб и положение лаунчера |
| FPS | Отображение FPS прямо в игре |
| Cerium Markup | Цветной и градиентный текст в описаниях текстур-паков |

> **Совместимость:** CeriumCore предназначен для **5v5 Brawl**. Работа в других играх Blockman GO не поддерживается без ручного переноса.

## Установка

1. Скачайте архив CeriumCore со страницы [VForge](https://vforge.pythonanywhere.com/pack/35).
2. Скопируйте его в каталог:

   ```text
   /storage/emulated/0/Android/data/com.sandboxol.blockymods/files/Download/SandboxOL/BlockManv2/map_temp/g20368480/
   ```

3. Замените существующий `g20368480.zip` скачанным архивом. Для этого можно использовать файловый менеджер, например MT Manager.
4. Запустите **5v5 Brawl**. В игре должна появиться кнопка **CERIUM**.

Подробные инструкции: [установка на русском](docs/INSTALL_RU.md) · [installation in English](docs/INSTALL_EN.md).

## Работа с контентом

### Текстур-паки

1. Скачайте текстур-пак с VForge.
2. Распакуйте его содержимое в `g20368480/cerium-texture/`.
3. Убедитесь, что в папке находятся `texturepack.zip` и `manifest.json`. Файл `preview.png` необязателен.
4. В игре откройте **CERIUM → PACKS → APPLY**.
5. Дождитесь применения пака, затем выйдите из игры и зайдите снова.

### Lua-плагины

1. Распакуйте плагин в `g20368480/cerium-scripts/`.
2. В папке должен находиться `script.lua`. Файл `manifest.json` необязателен.
3. Откройте **CERIUM → PLUGINS** и нажмите **RUN**.

Плагины запускаются вручную. Старый переключатель ON/OFF в текущей версии не используется.

## Nebula 1.14

Текущий релиз — **CeriumCore 1.14 Nebula**, build **11400**.

- Cerium Markup 0.1 для цветного и градиентного текста в описаниях паков.
- UTF-8-safe отрисовка градиентов.
- Проверка обновлений из меню CeriumCore.
- Улучшенное отображение описаний текстур-паков.
- Упрощённая система плагинов с ручным запуском.

Полная история изменений находится в [CHANGELOG.md](CHANGELOG.md).

## Частые вопросы

### На каких платформах работает CeriumCore?

CeriumCore предназначен для Android и Android-эмуляторов, включая BlueStacks, LDPlayer и NoxPlayer. iOS не поддерживается из-за ограниченного доступа к необходимым файлам игры.

### Текстуры не применяются. Что проверить?

Проверьте путь установки, имя основного архива — `g20368480.zip` — наличие `texturepack.zip` внутри папки пака и то, что вы запустили именно **5v5 Brawl**.

### Безопасно ли устанавливать сторонние Lua-плагины?

Lua-плагины содержат исполняемый код. Устанавливайте плагины только из источников, которым доверяете, и по возможности проверяйте их содержимое. Размещение файла на платформе не гарантирует его безопасность.

---

<div align="center">

## 🇬🇧 English version

*Project information in English*

</div>

## About

**CeriumCore** is a core that runs as a script inside the Blockman GO game package. It provides an in-game interface for managing textures, Lua plugins and utility features in **5v5 Brawl**.

### Features

| Area | Capabilities |
| --- | --- |
| Texture packs | Manage and apply packs for Engine 1 and Engine 2 independently |
| Lua plugins | Run plugins through the built-in manager and SDK |
| Profiles | Save settings and the selected texture pack |
| Utilities | Backup, reset, dump, diagnostics and ZIP validation |
| Interface | Russian and English, five themes, scaling and launcher position |
| FPS | In-game FPS display |
| Cerium Markup | Colored and gradient text in pack descriptions |

> **Compatibility:** CeriumCore is designed for **5v5 Brawl**. Other Blockman GO games are not supported without manual porting.

## Installation

1. Download the CeriumCore archive from [VForge](https://vforge.pythonanywhere.com/pack/35).
2. Copy it to:

   ```text
   /storage/emulated/0/Android/data/com.sandboxol.blockymods/files/Download/SandboxOL/BlockManv2/map_temp/g20368480/
   ```

3. Replace the existing `g20368480.zip` with the downloaded archive. A file manager such as MT Manager can be used.
4. Launch **5v5 Brawl**. The **CERIUM** button should appear in-game.

See the [English installation guide](docs/INSTALL_EN.md) or [Russian installation guide](docs/INSTALL_RU.md).

## Managing content

### Texture packs

1. Download a texture pack from VForge.
2. Extract its contents into `g20368480/cerium-texture/`.
3. Make sure the folder contains `texturepack.zip` and `manifest.json`. The `preview.png` file is optional.
4. In-game, open **CERIUM → PACKS → APPLY**.
5. Wait for the pack to apply, then leave and re-enter the game.

### Lua plugins

1. Extract the plugin into `g20368480/cerium-scripts/`.
2. Make sure the folder contains `script.lua`. The `manifest.json` file is optional.
3. Open **CERIUM → PLUGINS** and select **RUN**.

Plugins are started manually. The legacy ON/OFF toggle is not used in the current release.

## Nebula 1.14

The current release is **CeriumCore 1.14 Nebula**, build **11400**.

- Cerium Markup 0.1 for colored and gradient pack descriptions.
- UTF-8-safe gradient rendering.
- Update checks from the CeriumCore menu.
- Improved texture-pack description rendering.
- Simplified plugin workflow with manual execution.

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

## FAQ

### Which platforms are supported?

CeriumCore is intended for Android and Android emulators, including BlueStacks, LDPlayer and NoxPlayer. iOS is not supported because the required game files are not accessible in the same way.

### Texture packs are not being applied. What should I check?

Verify the installation directory, confirm that the main archive is named `g20368480.zip`, check that the pack contains `texturepack.zip`, and make sure you are running **5v5 Brawl**.

### Is third-party Lua code safe?

Lua plugins contain executable code. Install plugins only from sources you trust and review their contents when possible. Hosting a file on a platform does not guarantee that it is safe.

## Project links

- [Documentation](docs/)
- [Installation — English](docs/INSTALL_EN.md)
- [Installation — Russian](docs/INSTALL_RU.md)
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

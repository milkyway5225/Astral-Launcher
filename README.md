<div align="center">

# 🌌 Astral Launcher

**A fast, lightweight, and custom-designed Minecraft launcher.**

[![Platform](https://shields.io)](https://microsoft.com)
[![Minecraft](https://shields.io)](https://minecraft.net)
[![Release](https://shields.io)](https://github.com)
[![License](https://shields.io)](LICENSE)

*Forget bloated and sluggish launchers. Astral is built for speed, clean custom aesthetics, and getting you into your favorite builds in seconds—no installation or Python setup required.*

[Download Latest (.exe)](https://github.com) • [Report Bug](https://github.com) • [Discord Server](https://discord.gg)

</div>

---

## ✨ Key Features

* ⚡ **Portable & Ready to Play** — Distributed as a standalone `.exe` build. Just download, launch, and play.
* 📦 **Astral Builds Support** — Dedicated `astral_builds` directory for seamless management of custom modpacks and server builds.
* 🧩 **Multi-Version & Loader Ready** — Full support for Vanilla, Fabric, Forge, and NeoForge versions.
* 🎨 **Bespoke UI & Custom Assets** — Handcrafted interface with custom backgrounds (`home`, `settings`, `versions`), typography, and dynamic state buttons.
* 🎛️ **Smart Settings & Memory Control** — Dedicated settings tab for RAM allocation, nickname setup, and client configuration.
* 🔒 **Clean Game Isolation** — Keeps all runtime files, mods, libraries, and logs neatly organized inside a self-contained `game/` directory.

---

## 📸 Preview

<div align="center">
  <img src="assets/background/home.png" alt="Astral Launcher Main Screen" width="750"/>
  <br>
  <i>Main dashboard and quick-launch panel</i>
</div>

---

## 🚀 Quick Start

No dependencies, no installers, no hassle:

1. Go to the [**Releases**](https://github.com) page.
2. Download the latest **`AstralLauncher.exe`** archive/executable.
3. Place it in a dedicated folder and run **`AstralLauncher.exe`**.
4. Enter your nickname, allocate RAM in **Settings**, and hit **Play**!

---

## 🛠️ Built With

* **Core:** Python & `minecraft-launcher-lib`
* **UI Framework:** PyQt (designed in Qt Designer)
* **Packaging:** Compiled to standalone Windows executable

---

## 📁 Project Structure (Source)

```text
astral-launcher/
├── assets/                 # UI graphics, fonts, and design sources
│   ├── background/         # Screen backgrounds & PSD sources (home, settings, versions)
│   ├── other/              # UI state icons (build_play.png, build_stop.png)
│   └── font.ttf            # Custom launcher typography
├── game/                   # Isolated Minecraft client directory (auto-generated)
│   ├── astral_builds/      # Custom Astral modpacks & builds
│   ├── mods/               # Client modifications
│   ├── versions/           # Installed Minecraft & loader versions
│   └── runtime/            # Bundled Java runtimes
├── logs/                   # Launcher diagnostic logs
├── launch_game.py          # Core Minecraft launch & version handling logic
├── main.py                 # Application entry point & event controllers
├── main.ui                 # Qt Designer XML layout source
└── ui_main.py              # Compiled Python UI module
```

---

<div align="center">
  Built with ❤️ for the Minecraft community. If you like this project, give it a ⭐!
</div>

# Dont‑Starve‑Together‑Overlay

**Author:** futurewolfline

A lightweight overlay that displays real‑time statistics and resource information while you play *Don’t Starve Together*.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The overlay provides a non‑intrusive heads‑up display that tracks key game metrics such as health, hunger, sanity, and resource counts. It runs alongside the game and updates automatically, helping you stay informed without pausing or switching windows.

---

## Features

- **Real‑time data** – continuously refreshed stats while the game is running.
- **Customizable layout** – choose which panels to show and where they appear on screen.
- **Lightweight** – minimal impact on performance.
- **Open‑source** – code is publicly available for review and improvement.
- **Cross‑platform** – works on Windows and macOS (requires .NET 6+).

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?logo=github" alt="Download"></a>

2. Run the installer and follow the on‑screen instructions.

3. After installation, launch the overlay before starting *Don’t Starve Together*.

---

## Usage

- **Start the overlay** from the Start menu or the desktop shortcut.
- **Launch the game** as usual. The overlay will detect the running process and begin displaying data.
- **Toggle panels** with the hotkeys defined in the configuration file (default: `F9` to hide/show).

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bug‑fix.
3. Submit a pull request with a clear description of the changes.

Please adhere to the existing code style and include tests for new functionality where applicable.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

Enjoy a clearer view of your survival stats and focus on thriving in the wilderness!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```
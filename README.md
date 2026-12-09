<div align="center">

<img src="missys-app/icon.jpg" width="128" alt="Controller ToolBox icon">

# Controller ToolBox (CTB)

**One place to set up every controller on your Nintendo Switch: Bluetooth, USB and Joy-Con.**

Per-game and per-controller profiles, remaps, macros, turbo, gyro aim, stick and trigger tuning, adaptive triggers,
light bars and a full controller tester. It's a homebrew app with an Ultrahand overlay, built on modified
[Mission Control](https://github.com/ndeadly/MissionControl) and [sys-con](https://github.com/o0Zz/sys-con).

![Platform](https://img.shields.io/badge/platform-Nintendo%20Switch%20(Atmosph%C3%A8re)-e60012)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Status](https://img.shields.io/badge/status-beta-orange)

[Download](../../releases/latest) · [Source](../../releases/latest) · [Features](docs/FEATURES.md) · [Install](docs/INSTALL.md) · [Build](docs/BUILDING.md) · [Changelog](CHANGELOG.md) · [Credits](CREDITS.md)

</div>

---

> [!WARNING]
> **Beta.** CTB replaces your Mission Control and sys-con with its own builds, and some features have not been
> tested on every controller or firmware yet. Read [Install](docs/INSTALL.md) first, and back up your SD card's
> `atmosphere/contents` and `config` folders before you install.

<!-- Screenshots: put Album captures in docs/images/ and remove this comment.
<p align="center">
  <img src="docs/images/home.jpg" width="49%" alt="Home screen">
  <img src="docs/images/controls.jpg" width="49%" alt="Controls page">
</p>
<p align="center">
  <img src="docs/images/test.jpg" width="49%" alt="Controller test">
  <img src="docs/images/overlay.jpg" width="49%" alt="Overlay">
</p>
-->

## What it does

| | |
|---|---|
| **Profiles** | Settings for every game, for each homebrew app or emulator game, for each controller, or for all of them. They switch on their own when the game starts. |
| **Controls** | Remap buttons, turbo, recorded macros, a shift layer, SL / SR, and keyboard and mouse as a controller. |
| **Sticks** | Dead zones, sensitivity, response curves, CTB's own stick calibration, flick stick, mouse aim, and a stick as a touch pointer. |
| **Gyro** | Gyro aim, gyro as a touch-screen pointer, and which Joy-Con the gyro comes from. |
| **Triggers** | Analog L2 / R2 for homebrew and emulators, with dead zone, range and curve. DualSense adaptive triggers, with 10 zones, presets and preset files. |
| **Lights** | Light bar colours and animations, the HOME button light, Joy-Con colours and controller icon colours. |
| **Rumble** | Strength, Xbox trigger motors, HD rumble patterns and rumble songs (`.mid` / `.txt`). |
| **Controller test** | Buttons, sticks, motion, rumble, touchpad and the Joy-Con IR camera. |
| **Overlay** | Quick toggles, an on-screen touch controller, the touch reticle and pointer, an inputs viewer, macro recording and profile pop-ups. Runs over any game. |
| **Joy-Con tools** | [JoyOff](https://github.com/sthetix/JoyOff) built in: storage mode, diagnostics and colour backups. |
| **For developers** | A client library and SDK that give homebrew and emulators analog triggers, touchpads, gyro pointer and per-game profiles, plus an SDL2 bridge and a PC stand-in. |

The full list is in **[docs/FEATURES.md](docs/FEATURES.md)**.

## Controllers

- **Bluetooth (Mission Control):** DualSense / Edge, DualShock 4, DualShock 3, Xbox One S / X and Elite Series 2
  (Bluetooth Classic firmware), Wii Remote and its extensions, Wii U Pro, 8BitDo, and many Android / PC pads. Switch
  Pro Controller and Joy-Con are passed straight to the console.
- **USB (sys-con):** DualSense / Edge, DualShock 4 / 3, PlayStation Classic, Xbox (original, 360, One, Series X|S, and
  the Wireless Adapter), Steam Controller (2026), SInput pads, Switch-style USB pads, GameCube adapters, and any
  other USB HID gamepad, wheel or arcade stick. USB keyboard and mouse are experimental.
- **Joy-Con and Pro Controller:** their own profiles, gyro, rumble, colours and tools.

What each connection supports, and what it can't do, is listed in [docs/FEATURES.md](docs/FEATURES.md#controllers).

## Requirements

- A Switch running [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere/releases). Mission Control 0.16.1 needs
  Atmosphère 1.12.2 or newer on firmware 23.5.0+.
- For the overlay: [Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay) (it includes nx-ovlloader).
- Don't also install upstream Mission Control or sys-con. CTB's builds of them replace those.

## Install

1. Download `CTB-<version>-SD.zip` from [Releases](../../releases/latest).
2. Extract it to the root of your SD card. Let the folders merge, and overwrite files when asked.
3. Fully restart the console (Power > Restart).
4. Open **Controller ToolBox** from the Homebrew Menu. The quick start guide shows on the first start.

Your own `settings.ini`, sys-con `config.ini` and `missioncontrol.ini` are never in the zip, so updating keeps them.
Updating, going back to upstream and troubleshooting are covered in **[docs/INSTALL.md](docs/INSTALL.md)**.

## Source code

The complete source code of every version is attached to its [release](../../releases) as
`CTB-<version>-Source-Code.zip`, next to the SD card zip. It contains:


| Folder | What it is | License |
|---|---|---|
| `missys-app/` | The Controller ToolBox app (`MisSys-Control.nro`) | GPL-3.0-or-later |
| `missys-overlay/` | The overlay (`MisSys-Control.ovl`), with libultrahand in `lib/` | GPL-2.0-or-later (built: GPL-2.0) |
| `MissionControl/` | Modified Mission Control 0.16.1: the Bluetooth side | GPL-2.0 |
| `sys-con/` | Modified sys-con 2.1.3: the USB side | GPL-3.0 |
| `client/` | Client library homebrew and emulators use (`mctrig.c/.h`, easy layer, PC stand-in) | GPL-2.0-or-later |
| `examples/` | An example app for homebrew developers | GPL-3.0 |
| `joyoff/` | JoyOff 1.5.0 by sthetix, unchanged | LGPL-3.0 |
| `trigger_test/`, `open_ultrahand/` | Trigger test app, and an app that opens Ultrahand without a controller | GPL-3.0 |
| `config/`, `rumble-songs/` | Example trigger presets and rumble songs that go on the SD card | GPL-3.0 |
| `licenses/` | Every license text and third-party notice; the release zip puts it on the SD card | |
| `docs/` | Features, install, build and developer docs | |

The code and paths still use the project's old working name, **MisSys** (`MisSys-Control.nro`,
`config/MisSys-Control/`, `missys_*`). That is the same project, and the names stay so existing settings keep working.

## Building

devkitPro (`switch-dev`) on Windows (MSYS2), Linux or macOS. In short:

Download `CTB-<version>-Source-Code.zip` from [Releases](../../releases/latest) and unzip it. Then:

```sh
pacman -S switch-dev switch-libjpeg-turbo switch-sdl2 switch-sdl2_ttf switch-curl switch-zlib switch-mbedtls
bash build.sh                 # everything; the summary at the end says OK per part
bash make_sd.sh --release     # release/CTB-<version>-SD.zip + SHA256SUMS.txt
```

Full steps, optional parts and the cloud / PC checks are in **[docs/BUILDING.md](docs/BUILDING.md)**.

## Reporting a problem

Open an [issue](../../issues/new/choose) and include your firmware, Atmosphère and CTB versions, the controller and
how it's connected. For hangs and controller problems, a log helps:

- sys-con: `/config/sys-con/log.txt`
- Controller log: turn on **Settings > Debug tools**, then **Overlay > Debug > Save log**. Files go to
  `/config/MisSys-Control/logs/`.

CTB writes no logs of its own unless you turn on Debug tools.

## Credits

CTB stands on other people's work, most of all **Mission Control** by ndeadly, **sys-con** by cathery and o0Zz,
**Atmosphère** by SciresM and the Atmosphère-NX team, **Ultrahand / libultrahand** by ppkantorski, **libtesla** by
WerWolv, **JoyOff** by sthetix, and **libnx** / **devkitPro**. Everyone involved, and every license, is listed in
**[CREDITS.md](CREDITS.md)**.

## License

Controller ToolBox is free software under the [GNU GPL v3 or later](LICENSE). The overlay and the client library are
GPL-2.0-or-later, so they can be used with libultrahand (GPL-2.0). Mission Control stays GPL-2.0 and sys-con stays
GPL-3.0, with CTB's changes listed in each one's `CTB-CHANGES.md`. Every bundled library keeps its own license.
[licenses/README.txt](licenses/README.txt) lists them program by program, and [CREDITS.md](CREDITS.md) says who
made what.

CTB is not affiliated with or endorsed by Nintendo, Sony, Microsoft or any controller maker. All trademarks belong to
their owners.

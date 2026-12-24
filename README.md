<div align="center">

<img src="icon.jpg" width="128" alt="Controller ToolBox icon">

# Controller ToolBox (CTB)

**Set up every controller on your Nintendo Switch in one place: Bluetooth, USB and Joy-Con.**

Per-game profiles, remaps, macros, turbo, gyro aim, analog triggers, an on-screen touch controller, light bars and a
controller tester. A homebrew app plus an Ultrahand overlay, built on modified
[Mission Control](https://github.com/ndeadly/MissionControl) (Bluetooth) and [sys-con](https://github.com/o0Zz/sys-con) (USB).

![Platform](https://img.shields.io/badge/platform-Nintendo%20Switch%20(Atmosph%C3%A8re)-e60012)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Status](https://img.shields.io/badge/status-beta-orange)

[Download](../../releases/latest) · [Install](#install) · [Features](#what-it-does) · [Known issues](#known-issues) · [Changelog](CHANGELOG.md) · [Credits](CREDITS.md)

</div>

---

> [!IMPORTANT]
> **Update Atmosphère first: [1.12.3 or newer](https://github.com/Atmosphere-NX/Atmosphere/releases).**
> **You don't need to update your console's firmware.** Stay on the version you have; firmware up to 23.6.0 works.

> [!WARNING]
> **Beta, use at your own risk.** CTB replaces Mission Control and sys-con with its own builds. It has been tested
> with Joy-Con, DualShock 4 and DualSense (Bluetooth and USB) only. Back up your SD card's `atmosphere`, `config` and
> `switch` folders before installing.

## Before you start

1. **Atmosphère 1.12.3 or newer** — [download](https://github.com/Atmosphere-NX/Atmosphere/releases). CTB contains
   Mission Control 0.16.2, which is built for it.
   - On firmware 23.6.0 it's a must: with an older Atmosphère the console can crash or freeze while starting.
   - On older firmware, update Atmosphère too, and leave the firmware as it is.
   - If you start through Hekate, keep it up to date as well (firmware 23.6.0 needs Hekate 6.5.6). The Atmosphère zip
     replaces `atmosphere/reboot_payload.bin`; if you had your Hekate file there, put it back.
2. **[Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay)** — only for the overlay (on-screen
   controller, quick menu). It includes nx-ovlloader.
3. **A backup** of `atmosphere`, `config` and `switch` on your SD card.
4. **No upstream Mission Control or sys-con** on top: CTB's builds replace them.

## Install

1. Download **`CTB-<version>-SD.zip`** from [Releases](../../releases/latest).
2. Extract it to the root of your SD card. Let folders merge and overwrite files.
3. Fully restart the console (Power > Restart).
4. Open **Controller ToolBox** from the Homebrew Menu. The welcome screen guides you.

Updating keeps your settings: your own `settings.ini`, sys-con `config.ini` and `missioncontrol.ini` are never in the
zip.

**Going back:** install the official Mission Control and sys-con release zips over CTB's and restart. To remove the rest,
delete `switch/MisSys-Control.nro`, `switch/.overlays/MisSys-Control.ovl` and `config/MisSys-Control/`.

**Bluetooth controllers don't work after installing?** Check that Atmosphère is 1.12.3 or newer and that you restarted.
`atmosphere/contents/010000000000bd00/mitm.lst` must be there with the two lines `btdrv` and `btm`; don't delete it.

## Downloads (each release)

| File | What it is |
|---|---|
| `CTB-<version>-SD.zip` | **CTB itself:** the app, the overlay, and CTB's Mission Control and sys-con. Start here. |
| `CTB-<version>-Emu-<name>.zip` | **Optional emulators with CTB built in.** Extract to the SD card root like CTB. |
| `CTB-<version>-Source-Code.7z` | The complete source code of this release. |
| `CTB-<version>-Emulator-Patches.7z` | The source changes CTB made to each emulator, the touch pad kit and PC build scripts. |
| `SHA256SUMS.txt` | Checksums of every file. |

`.7z` files open with Windows 11's File Explorer or 7-Zip.

### Emulators

Each emulator belongs to its own developers (see [Credits](CREDITS.md)). CTB adds analog L2 / R2, per-game CTB
profiles, the DualSense / DualShock 4 touchpad as the touch screen, and CTB's on-screen controller.
**No BIOS files, firmware, keys, ROMs or games are included.**

- **Tested:** ARMSX2 (PS2), DuckStation (PS1), Flycast (Dreamcast), Model 2, Supermodel (Model 3), pFBNeo (arcade),
  UAE4ALL2 (Amiga), D.Smile (V.Smile), Yokoi (Game & Watch).
- **New, not tested on a console yet:** YabaSanshiro (Saturn), Nezumiiruka (GameCube / Wii), Dolphin NX
  (GameCube / Wii), Cemu NX (Wii U), Vita3K NX (Vita), Dekopon (3DS, based on Azahar).

Report problems with these builds to CTB, not to the emulators' developers.

## What it does

| | |
|---|---|
| **Profiles** | Settings for every game, each homebrew or emulator game, each controller, or all of them. They switch on their own when a game starts. |
| **Controls** | Button remaps, turbo, recorded macros, a shift layer, SL / SR, keyboard and mouse as a controller. |
| **Sticks** | Dead zones, sensitivity, response curves, stick calibration, flick stick, mouse aim, stick as a touch pointer. |
| **Gyro** | Gyro aim and pointer, tilt / shake to press, per-axis tuning of the motion games get. A grip on the rails can use the Switch's own gyro. |
| **Triggers** | Analog L2 / R2 for homebrew and emulators (dead zone, range, curve). DualSense adaptive triggers with presets. |
| **Lights & colors** | Light bars and animations, the HOME button light, Joy-Con colors, and controller colors the console's own screens show. |
| **Rumble** | Strength, Xbox trigger motors, HD rumble patterns and rumble songs. |
| **Controller test** | Buttons, sticks, motion, rumble, touchpad and the Joy-Con IR camera. |
| **Overlay** | Quick toggles, on-screen touch controller (with gyro to games), touch pointer, inputs viewer, macro recording, profile pop-ups. |
| **Joy-Con tools** | [JoyOff](https://github.com/sthetix/JoyOff) built in: storage mode, diagnostics, color backups. |
| **For developers** | A client library that gives homebrew and emulators analog triggers, touchpads, gyro pointer and per-game profiles. |

## Controllers

- **Bluetooth (Mission Control):** DualSense / Edge, DualShock 4 / 3, Xbox One S / X and Elite 2 (Bluetooth Classic
  firmware), Wii Remote, Wii U Pro, 8BitDo and many Android / PC pads. Joy-Con and Pro Controller pass straight through.
- **USB (sys-con):** DualSense / Edge, DualShock 4 / 3, Xbox (original, 360, One, Series, Wireless Adapter), Steam
  Controller, SInput pads, GameCube adapters and other USB HID gamepads, wheels and arcade sticks.
- **Joy-Con and Pro Controller:** their own profiles, gyro, rumble, colors and tools.

## Known issues

- PS3 controllers (DualShock 3) can crash the console over Bluetooth (error 2011-0301). Use them over USB for now.
- sys-con's Full mode (USB rumble and motion, on-screen controller gyro) is opt-in.
- Only Nintendo controllers can wake the console from sleep.
- Bluetooth LE Xbox controllers (Series, or One on LE firmware) work over USB only.
- Games can't be started from inside CTB.
- Emulator touch controls can end up behind the HOME Menu.

## Reporting a problem

Open an [issue](../../issues) with your firmware, Atmosphère and CTB versions, the controller and how it's
connected. Logs help: `/config/sys-con/log.txt`, and the controller log (**Settings > Debug tools**, then
**Overlay > Debug > Save log**, saved to `/config/MisSys-Control/logs/`). CTB writes no logs unless Debug tools is on.

## Disclosure

- **Made with AI help.** CTB was written with Claude Code (Anthropic's AI coding assistant), guided and tested by the
  project's author. Review the source before trusting it with your setup.
- **Not official.** CTB is not affiliated with or endorsed by the Mission Control, sys-con, Atmosphère, Ultrahand,
  JoyOff or emulator developers, or by Nintendo, Sony, Microsoft or any controller maker. All trademarks belong to
  their owners. Please don't report CTB problems to those projects.
- **No piracy.** CTB doesn't include or link to BIOS files, firmware, keys, ROMs or games.

## Credits

CTB is built on other people's work, most of all **Mission Control** by ndeadly, **sys-con** by cathery and o0Zz,
**Atmosphère** by SciresM and the Atmosphère-NX team, **Ultrahand / libultrahand** by ppkantorski, **libtesla** by
WerWolv, **JoyOff** by sthetix, **Console Gyro Bridge** by Pianist13r and **libnx / devkitPro**. Each emulator
belongs to its own developers. Everyone and every license: **[CREDITS.md](CREDITS.md)**.

## Source code and license

Every release has its complete source (`CTB-<version>-Source-Code.7z`) and the emulator changes
(`CTB-<version>-Emulator-Patches.7z`). CTB is free software under the [GNU GPL v3 or later](LICENSE). The overlay and
client library are GPL-2.0-or-later, Mission Control stays GPL-2.0 and sys-con GPL-3.0 (CTB's changes are listed in
each one's `CTB-CHANGES.md`). Every bundled library keeps its own license;
the texts are in the `licenses` folder of the source, and on the SD card in `config/MisSys-Control/licenses/`.

| Folder | What it is | License |
|---|---|---|
| `missys-app/` | The app (`MisSys-Control.nro`) | GPL-3.0-or-later |
| `missys-overlay/` | The overlay (`MisSys-Control.ovl`), with libultrahand | GPL-2.0-or-later (built: GPL-2.0) |
| `MissionControl/` | Modified Mission Control 0.16.2 (Bluetooth) | GPL-2.0 |
| `sys-con/` | Modified sys-con 2.1.3 (USB) | GPL-3.0 |
| `client/` | Client library for homebrew and emulators | GPL-2.0-or-later |
| `joyoff/` | JoyOff 1.5.0 by sthetix, unchanged | LGPL-3.0 |

The code still uses the project's old working name, **MisSys** (`MisSys-Control.nro`, `config/MisSys-Control/`),
so existing settings keep working.

**Building:** devkitPro (`switch-dev`) on Windows (MSYS2), Linux or macOS — `bash build.sh`, then
`bash make_sd.sh --release`. Full steps: `BUILD.txt` in the source.

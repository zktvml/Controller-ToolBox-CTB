# Credits and licenses

## Built on

- **[Mission Control](https://github.com/ndeadly/MissionControl)** by ndeadly. CTB's Bluetooth side is a fork of it.
- **[sys-con](https://github.com/o0Zz/sys-con)** by cathery, maintained by o0Zz. CTB's USB side is a fork of it.
- **[Atmosphère and Atmosphère-libs](https://github.com/Atmosphere-NX)** by SciresM and the Atmosphère-NX team: the
  custom firmware, and the libraries Mission Control is built with.
- **[Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay)** and **libultrahand** by ppkantorski,
  built on **[libtesla](https://github.com/WerWolv/libtesla)** by WerWolv. With **nx-ovlloader** (WerWolv,
  ppkantorski), they're the overlay menu and loader CTB's overlay runs in.
- **[JoyOff](https://github.com/sthetix/JoyOff)** by sthetix, built in as CTB's Joy-Con tools.
- **Console Gyro Bridge** by Pianist13r (GPL-3.0): the idea and method behind CTB's console gyro in sys-con.
- **[libnx](https://github.com/switchbrew/libnx)** by switchbrew, and the **[devkitPro](https://devkitpro.org)**
  toolchain.

## Libraries

- **SDL2** and **SDL2_ttf** ([libsdl.org](https://libsdl.org)): the app's screen, touch and text.
- **[HIDDataInterpreter](https://github.com/o0Zz/HIDDataInterpreter)** by o0Zz: how sys-con reads generic USB
  controllers.
- **[inih](https://github.com/benhoyt/inih)** by Ben Hoyt: settings files in sys-con.
- **stb_image** by Sean Barrett: game and app icons.
- **[libchdr](https://github.com/rtissera/libchdr)**, with miniz, zstd and dr_libs: reading CHD disc images for the
  emulator games list.
- **Noto** fonts.

## Ideas and thanks

- **[DualSense Haptic Designer](https://github.com/Jellybit/DualSense-Haptic-Designer)** by Jellybit: the trigger
  preset format and effect encodings.
- **[Nintendo_Switch_Reverse_Engineering](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering)** by
  dekuNukem, and the [switchbrew wiki](https://switchbrew.org).
- **SAxense** by Sdore, and **dualsense-bridge** by vingt-2: research into DualSense haptics over Bluetooth.
- **[KeyX](https://github.com/TOM-BadEN/KeyX)** by TOM-BadEN: turbo, macros and remapping ideas, and the macro file
  format CTB records in.
- **[hidpoll](https://github.com/saad-script/hidpoll)** by saad-script: the polling rate shown on Status.
- **Flycast** (flyinghead), **ARMSX2-NX** (PalindromicBreadLoaf), **DuckStation** (Stenzek; Switch port by RSDuck,
  duckstation-nx by JohnJames29), and the other Switch emulator ports CTB's patches target — Supermodel NX, pFBNeo,
  Model 2 NX, NetherSX2 NX, YabaSanshiro NX, Nezumiiruka, Dolphin NX, Cemu NX, Vita3K NX, Dekopon, DrasticDS NX,
  D.Smile, Yokoi and UAE4ALL2 — each by its own team.
- PhantomCtrl (KazekiKitten), Nintendo_Switch_Button_Remap, SwitchTurboHzTester, JoyVibe, gamepad-overlay,
  sys-notif-LED, Macros-NX and sys-botbase (olliz0r). Ideas only, no code taken.

## Emulators released with CTB

These emulators are other people's work. CTB only adds its features to them (its changes are in each release's
`CTB-<version>-Emulator-Patches.7z`); each keeps its own license. No BIOS files, firmware, keys, ROMs or games are
included.

| Emulator | System | Made by | Source |
|---|---|---|---|
| ARMSX2 | PlayStation 2 | ARMSX2 Team, PalindromicBreadLoaf | [ARMSX2-NX](https://github.com/PalindromicBreadLoaf/ARMSX2-NX) |
| DuckStation | PlayStation | Stenzek; Switch port by RSDuck | [RSDuck/duckstation](https://github.com/RSDuck/duckstation) |
| Flycast | Dreamcast / NAOMI | flyinghead; Switch port by M4xw | [flycast](https://github.com/flyinghead/flycast) |
| Model 2 NX | Sega Model 2 | ToniiSound | [model2-nx](https://github.com/toniisound/model2-nx) |
| Supermodel NX | Sega Model 3 | ToniiSound (Supermodel by Bart Trzynadlowski, Ian Curtis et al.) | [supermodel-nx](https://github.com/toniisound/supermodel-nx) |
| pFBNeo | Arcade | Cpasjuste (FinalBurn Neo team) | [pemu](https://github.com/Cpasjuste/pemu) |
| UAE4ALL2 HD | Amiga | theheroGAC | [UAE4ALL2-HD-SWITCH](https://github.com/theheroGAC/UAE4ALL2-HD-SWITCH) |
| D.Smile | V.Smile | SenseiFromClubPenguin | [D.Smile_nx](https://github.com/1timewire1/D.Smile_nx) |
| Yokoi | Game & Watch | SenseiFromClubPenguin | [Yokoi](https://github.com/1timewire1/Yokoi_Game_-_Watch_emulator_switch) |
| YabaSanshiro NX | Sega Saturn | Thorhax (YabaSanshiro by devMiyax) | [yabasanshiro-nx](https://github.com/Thorhax/yabasanshiro-nx) |
| Nezumiiruka | GameCube / Wii | Dolphin Emulator Project, PalindromicBreadLoaf | [nezumiiruka](https://github.com/PalindromicBreadLoaf/nezumiiruka) |
| Dolphin NX | GameCube / Wii | naga (Dolphin Emulator Project) | [NaGaa95](https://github.com/NaGaa95) |
| Cemu NX | Wii U | naga (Cemu team) | [Cemu-nx](https://github.com/NaGaa95/Cemu-nx) |
| Vita3K NX | PlayStation Vita | naga (Vita3K team) | [NaGaa95](https://github.com/NaGaa95) |
| Dekopon | Nintendo 3DS | PalindromicBreadLoaf (based on Azahar) | [dekopon](https://github.com/PalindromicBreadLoaf/dekopon) |

## Disclosure

CTB was written with Claude Code (Anthropic's AI coding assistant), guided and tested by the project's author. It is
not affiliated with or endorsed by any project or company named on this page.

## Licenses

CTB as a whole is free software under the **GNU GPL v3 or later** ([LICENSE](LICENSE)). Some parts use other
licenses, because they come from other projects or have to work inside them. The full list, program by program, is
in `licenses/README.txt` in the source. That folder also has every license text and
`THIRD-PARTY-NOTICES.txt`, and the release zip puts the same files on the SD
card in `/config/MisSys-Control/licenses/`.

The license files named below are in each release's source archive (`CTB-<version>-Source-Code.7z`).

| Part | License | License file |
|---|---|---|
| CTB app, trigger test, Open Ultrahand, examples, tools, build scripts | GPL-3.0-or-later | [LICENSE](LICENSE) |
| CTB overlay (`missys-overlay/source/`) | GPL-2.0-or-later; the built overlay is GPL-2.0 | `missys-overlay/LICENSE` |
| CTB client library (`client/`), SDL bridge (`sdl-bridge/`) | GPL-2.0-or-later | `client/LICENSE` |
| Shared headers (`missys_tuning.hpp`, `missys_recorder.hpp`) | GPL-2.0-or-later | `licenses/README.txt` |
| Mission Control 0.16.2, with CTB's changes | GPL-2.0 | `MissionControl/LICENSE`, changes: `MissionControl/CTB-CHANGES.md` |
| sys-con 2.1.3, with CTB's changes | GPL-3.0 | `sys-con/LICENSE`, changes: `sys-con/CTB-CHANGES.md` |
| Atmosphère-libs | GPL-2.0 | `MissionControl/lib/Atmosphere-libs/` |
| libultrahand / libtesla, with CTB's changes | GPL-2.0 (libultra also CC-BY-4.0) | `missys-overlay/lib/libultrahand/LICENSE`, `SUB_LICENSE`, `CTB-CHANGES.md` |
| JoyOff 1.5.0 | LGPL-3.0 with GPL-3.0 terms (Joy-Con Toolkit parts MIT, art CC BY-SA 4.0) | `joyoff/COPYING*` |
| libnx | ISC | `sys-con/external/libnx/LICENSE.md` |
| HIDDataInterpreter, with CTB's changes | MIT | `sys-con/external/HIDDataInterpreter/LICENSE` |
| inih | BSD-3-Clause | `licenses/THIRD-PARTY-NOTICES.txt` |
| libchdr; miniz; zstd; LZMA SDK; dr_flac | BSD-3-Clause; MIT; BSD-3-Clause; public domain; public domain | `missys-app/libchdr/`, notices |
| SDL2, SDL2_ttf | zlib | notices |
| FreeType | FreeType License | notices |
| HarfBuzz, libpng, zlib, bzip2, Mesa, libdrm_nouveau, Expat (devkitPro libraries, as linked) | MIT / libpng / zlib / bzip2 / MIT | notices |
| stb_image, stb_truetype; cJSON | public domain or MIT; MIT | notices |
| Noto Sans, Noto Sans Arabic | OFL-1.1 | `licenses/OFL-1.1.txt` |

Mission Control and sys-con are separate programs (sysmodules) that CTB's app and overlay talk to. Each keeps its own
license. Their full source, with CTB's changes listed, is in each release's source zip.

Portions of this software are copyright © The FreeType Project (www.freetype.org). All rights reserved.

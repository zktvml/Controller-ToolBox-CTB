# Controller ToolBox 0.6.23 — changelog since 0.5.89

From **0.5.90** to **0.6.23** (app 0.6.23, overlay 0.2.81, Mission Control 0.16.2 base, sys-con 2.1.3 base).
Newest first. Settings carry over: names on screen changed in 0.5.97/0.5.98, 0.6.18 and 0.6.19, but every setting,
file and key you already have still works.

> **Update Atmosphère to 1.12.3 or newer first** (since 0.5.95). Your console's firmware can stay as it is.

---

## Summary: everything new since 0.5.89

Since 0.5.89, CTB has grown from a trigger-and-remap tool into a full controller toolkit for the Switch. It now
supports firmware 23.6.0 and runs sys-con's Full mode (USB rumble and motion) without the old hang. PlayStation pads
use one profile over Bluetooth and USB, Joy-Con pairs get their own profiles, and every controller shows up in one
tidy list with a picture in its own colors. Bluetooth pads keep the colors you give them, and the console's own
screens show them. There are new stick, trigger, tilt, shake and gyro tools for every controller, and from 0.6.19 the motion a game gets can be tuned per
axis (sensitivity, invert, dead zone, smoothing, axis swap, drift correction, accelerometer). The on-screen
controller follows your Controls settings, can send gyro to games (Joy-Con or the console's own gyro, from Console
Gyro Bridge by Pianist13r), and is drawn inside DS, 3DS, Vita, Wii U and GameCube emulators. Patched emulators can
be built on a PC with no internet, and 15 of them are now released ready to use. Names follow common PC / Android
tools, and about 860 more texts are translated. 0.6.16 – 0.6.23 haven't been tested on a console yet.

The notes below describe how things work today. Features that were changed again in a later version are described
only as they work now.

### Stability and compatibility
- **sys-con Full mode motion fixed (0.6.15):** a game could skip about every other motion sample from USB pads; sys-con now marks samples the firmware's way, keeps one slot free, and gives the console sensor back when it shuts down.
- **sys-con Full mode (USB rumble & motion) no longer hangs.** The next game froze after one closed; fixed in 0.6.07, with a watchdog and better logs. Full is now the recommended mode: Standard users are asked once, new installs choose on the welcome screen, and the prompt says what to do if it ever hangs.
- **Firmware up to 23.6.0:** Mission Control 0.16.2. Update Atmosphère to 1.12.3 or newer; a firmware update isn't needed.
- sys-con: Turtle Beach Rematch Core support. A sys-con session leak fixed. IR camera test no longer leaves the Joy-Con camera on.

### Controller lists (Controls, Triggers, Controller Color)
- A **picture of each controller** in its own colors (Joy-Con shell colors read while they're on the console; Bluetooth pads from Mission Control, USB models from sys-con), names lined up in one column.
- Simple tags: *– Player 1*, *– Player 1, in pair*. Pairs above single Joy-Con; single Joy-Con last. Arrows show when the list continues.
- **PlayStation pads (DualSense, DualSense Edge, DualShock 4): one entry and one profile for Bluetooth and USB by default** (0.6.18); plugged in, it is the same controller everywhere, Controller Color too (0.6.20). Plugging in the cable while on Bluetooth keeps the same settings. *Bluetooth only / USB only* still separates them; existing USB-only settings were copied over once.
- **All Bluetooth & USB controllers** is one entry with the same choice. All Nintendo controllers stays its own entry.
- **Keyboard & mouse** is its own entry (while one is plugged in or has settings).
- From a game, the list is the same as without one, plus *Every controller (this game)*, and per-game *All Bluetooth* / *All USB*.
- Joy-Con, pairs, Pro Controller and All Nintendo controllers have no Touchpad, Touch indicator, Keyboard & mouse or Stick calibration tabs.

### Joy-Con
- **Joy-Con pairs** are recognized reliably and can be **made by hand**. A pair gets its own Controls *and* Triggers profiles, macros, rename and forget. *Joined Joy-Con*: *Pair's own settings* or *Each Joy-Con's settings*, also on All Nintendo controllers.
- **Joy-Con on console** gets its own Triggers profile and no longer takes a detached Joy-Con's settings.
- *Disable attached Joy-Con* explains who it's for.
- Controller test shows either half's motion in a pair.

### Motion and gyro
- **Motion sent to the game, per axis (0.6.19)** — Controls > Gyro, for Bluetooth and USB pads: *Gyro sensitivity*, *Invert gyro* (Pitch / Roll / Yaw, any mix), *Gyro dead zone*, *Gyro smoothing*, *Swap axes* (for games expecting a sideways or upright hold), *Drift correction* (learns and removes drift while the pad lies still), *Accelerometer sensitivity* and *Invert accelerometer*. *Per axis…* sets Pitch, Roll and Yaw (and accelerometer X / Y / Z) apart. Gyro aim keeps its own settings. (Joy-Con and Pro Controller motion goes to the console directly, so their pages don't have this.)
- **Gyro aim: Turn axis (0.6.19)** — Yaw (turn), Roll (lean like a steering wheel) or Player space (either works, however the pad is tipped).
- **Console gyro (0.6.15, sys-con Full mode)** — a port of **Console Gyro Bridge by Pianist13r** (GPL-3.0): a pad on the rails with no motion sensor gets the Switch's own gyro. Per game: Auto / Always the console's / Off.

### New tools (Bluetooth and USB alike)
- **Sticks:**
  - directions: any, left/right only, up/down only, **8 or 4 directions (snap)**
  - **invert**, **swap sticks**, **axial or round dead zone**
  - **ring button** (run / walk)
  - **D-pad moves a stick**
- **Gyro:** gyro axes, gyro acceleration, **pause while the stick moves**.
- **Motion to buttons:** **tilt to press**, and **shake to press** on any controller with motion.
- **Triggers:** a full pull of L2/R2 presses a button; **gas/brake on the right stick for every controller**, also with on/off ZL/ZR (with a ramp).
- Response curve, flick stick and gyro "both" now reach the game on every driver.

### Colors and lights
- **Controller Color covers every controller,** including Bluetooth pads, connected or off. It always opens on the controller that has the menu (0.6.18).
- Joy-Con / Pro Controller: CTB shows the colors it wrote until the console catches up after a restart; color schemes without grips give the grips the body color (0.6.18).
- **Colors for Bluetooth pads stick:** Mission Control writes them into the pad's memory.
- **One color for Bluetooth and USB** on a linked DualSense/DualShock 4.
- New Bluetooth pads start in realistic colors (DualSense white, DualShock 4 and Xbox black).
- ***Show these colors on the console* is on by default (0.6.21):** Bluetooth pads present themselves as an official Pro Controller, so Controllers / Change Grip/Order draw your colors instead of black. Turn it off for a pad that misbehaves; never accept a controller update for one.
- Pro Controller grips CTB wrote are remembered (by serial number), and Joy-Con / Pro Controller pictures show newly written colors right away (0.6.22).
- **One backup list with JoyOff** (`/switch/JoyOff/`): back up, pick and restore from either page.
- **HOME button light:** Pulse, Heartbeat, Flash, Wave, with speed, brightest and darkest.
- **DualSense (Bluetooth):** mic button light and player LED brightness.
- **Xbox button light (USB):** Bright / Dim / Off.

### On-screen controller
- **Gyro reaches games (0.6.17, Full mode):** its motion (Joy-Con on the console, else the console's own gyro) is written into the game's controller memory like a USB pad's. It never reached games before.
- **Gyro & tilt tab (0.6.18–0.6.19):** Gyro sensitivity, Invert gyro, Gyro dead zone, Gyro smoothing, Swap axes, Drift correction, accelerometer settings and a *Gyro per axis* group, for both *Pass to game* and *Gyro to right stick*. Console gyro row is here too.
- **Settings regrouped (0.6.18):** Layout & look, Buttons, Sticks, Gyro & tilt, Macros & turbo, Menu & touch, Profile — each group with its own heading.
- **Pop-ups at game start (0.6.18):** the "who is playing" screen no longer gets stray taps or loses its highlight.
- **Inside emulators (0.6.15):** DrasticDS, Dekopon, Vita3K, Vista, Cemu and Dolphin NX draw the on-screen controller themselves (DS, 3DS / New 3DS, Vita, Wii U GamePad, GameCube layouts). Touches that miss its buttons go to the game, with no screen freeze. *Where it goes* and *Show / hide with a combo* options.
- **Its Controls settings now apply** (remaps, turbo, macros, sticks, gas/brake), and its Buttons tab edits its own remaps.
- **Stays in the Homebrew Menu and forwarders.**
- Quick start panel.
- Editor in 4 pages; Edit opens reliably; the Menu row sits further from Menu.
- Rotate goes clockwise; face buttons turn with the D-pad.
- Theme-colored sticks, wheel and aim area. **Stick knob color** (also per stick) and **Pressed color**.
- **Press animations** (Ring, Shrink, Pulse, Flash).
- Game touch area outline styles; *Show touch areas (debug)*; opacity slider.
- Obeys Quick toggles. Tabs reordered.

### Menus and app
- **Quick toggles in CTB** (Settings), shared with the overlay.
- Status: Sysmodule manager shows Bluetooth/USB logos and hides the overlay loader. *Join or split Joy-Con…* is one row.
- A game's menu: Controls first, then Export… (what to export).
- *Rumble* and *ZL / ZR* are separate tabs.
- Pickers show every key (L/R page, L3 sort).
- JoyOff: *Refresh* and *Shipping mode for all* at the top.
- **CTB's profile pop-up** is off for new installs (updaters asked once).
- Debug items only with Debug tools on.

### Names and languages
- **0.6.18–0.6.19:** about 200 more texts renamed to common PC / Android / console names (before / after list in `0.6.18-WORDING-BEFORE-AFTER.txt`); motion settings use Sensitivity, Dead zone, Smoothing, Invert, Swap axes, Drift correction, Pitch / Roll / Yaw. 89 new texts translated in 0.6.19.
- **Common controller-tool names** (Toggle buttons, Triggers to stick, Sysmodule manager, Analog ZL/ZR emulation, Impulse triggers, Haptic feedback, Input display, Button mapping wizard, Controller Color, Shipping mode…) and US spelling. Settings carry over.
- **670 more texts translated** (Spanish, Portuguese, Japanese, Chinese, Arabic). **The overlay follows the app's language** (except Arabic).

### Emulators
- **Ready-to-use downloads (0.6.23):** one zip per emulator on the release page. Tested: ARMSX2, DuckStation, Flycast, Model 2, Supermodel (now 1.5.3), pFBNeo, UAE4ALL2, D.Smile, Yokoi. New, not tested on a console yet: YabaSanshiro, Nezumiiruka, Dolphin NX, Cemu NX, Vita3K NX, Dekopon (3DS). No BIOS files, keys, ROMs or games included.
- **"+ CTB" / "-CTB"** in the Homebrew Menu for every patched emulator (0.6.23: all of them); CTB > Status shows them green.
- **Offline PC builds (0.6.15–0.6.18):** Vita3K NX, Cemu NX, Dolphin NX and Dekopon with every download included, MSYS2 tools (85 packages) and devkitPro packages, one build script each.
- **Fixed for newer PC tools (0.6.19):** the touch pad kit fixes YabaSanshiro for cmake 4.4 and Nezumiiruka's mako check for Python 3.12+ by itself; Cemu's patch no longer stops with "conflicting declaration … ShowMode".

### For developers
- **DEVELOPERS-PATCHING-GUIDE.txt:** patching homebrew and emulators step by step. CTB-SDK.zip builds without internet.
- Client library: Joy-Con pair profiles and the *Joy-Con on console* per-game profile. Rebuild emulators to get them.
- Emulator updates without internet (offline source zips).

---

# Version by version

## 0.6.23 — review pass
- **Fixed:** a DualSense / DualShock 4 whose Bluetooth address sys-con couldn't read over USB used the USB model's settings while CTB showed and edited its own profile. sys-con now uses the same profile when it's the only paired pad of that model sharing one (its light bar too).
- **Fixed:** *Emulated controller type > Pro Controller* picked the Nintendo type after 0.6.21.
- **Fixed:** Controller Color couldn't write a linked pad's colors before Mission Control had its memory file; its USB colors are written now.
- **Fixed:** a Joy-Con picture could keep a written color forever if the Joy-Con was recolored elsewhere.
- Every CTB emulator build says "+ CTB" / "-CTB" (Cemu, Dolphin, Vita3K, Dekopon, DuckStation and Flycast didn't); sys-con's own app shows its authors and version.
- About 85 more texts translated, including the *Show these colors* help.

## 0.6.22 — grips and pictures
- Pro Controller grips CTB wrote are kept by serial number and shown in Controller Color (the console never reports grips; grips written before 0.6.22 need setting once more).
- Joy-Con, pair and Pro Controller pictures in Controls / Triggers show the colors just written until the console reports them after a reconnect.

## 0.6.21 — colors on the console by default
- *Show these colors on the console* is on by default: Bluetooth pads present themselves as an official Pro Controller, so Controllers / Change Grip/Order draw their colors. Off writes it back to the black licensed type for that pad. Reconnect pads once after updating.

## 0.6.20 — one PlayStation pad, not "Bluetooth" and "USB"
- sys-con works out a plugged-in pad's profile again once it has read its Bluetooth address (it could keep the USB model's).
- Controls / Triggers open the pad's own entry while it's plugged in; Controller Color lists it once, with no "(Bluetooth)" / "(USB)", and writes its colors for both.

## 0.6.19 — motion per axis
- **New: Motion sent to the game** (Bluetooth and USB pads, Controls > Gyro): Gyro sensitivity, Invert gyro (Pitch / Roll / Yaw, any mix), Gyro dead zone, Gyro smoothing, Swap axes, Drift correction (Auto, when still), Accelerometer sensitivity, Invert accelerometer, and *Per axis…* (Pitch / Roll / Yaw sensitivity, dead zone, smoothing; accelerometer X / Y / Z). Not on Joy-Con / Pro Controller pages.
- **New: Turn axis** for gyro aim: Yaw, Roll or Player space.
- **On-screen controller:** Gyro strength → *Gyro sensitivity*, Gyro direction → *Invert gyro* (now any axes; 0.6.18's X / Y / both still read the same), Gyro steadiness → *Gyro dead zone*; new Gyro smoothing, Swap axes, Drift correction, accelerometer rows and a *Gyro per axis* group. Gyro to right stick uses the per-axis settings too.
- Not added on purpose: a recenter for the game's motion (the console works it out itself; games have their own recenter).
- **Fixed:** while a finger on the touchpad paused motion, a tuned accelerometer could jump; drift correction no longer learns during that pause. Invalid motion readings can't get stuck in the smoothing / drift state.
- **Emulators:** Cemu's patch fixed ("conflicting declaration … ShowMode"); the touch pad kit's `--build` fixes YabaSanshiro (cmake 4.4) and Nezumiiruka (Python 3.12+) by itself.
- 89 new texts translated (Spanish, Portuguese, Japanese, Chinese, Arabic).

## 0.6.18 — one profile for Bluetooth and USB, tidier on-screen settings
- **PlayStation pads use one profile over Bluetooth and USB by default** (triggers, Controls, light bar, colors). *Bluetooth only / USB only* still separates them. Once, a paired pad's USB-only settings were copied into its profile.
- **Controller Color:** opens on the controller that has the menu; Joy-Con / Pro Controller show the colors CTB wrote until the console catches up; schemes without grips give the grips the body color.
- **On-screen controller:** settings regrouped into Layout & look, Buttons, Sticks, Gyro & tilt (new tab), Macros & turbo, Menu & touch, Profile. Gyro strength, direction and the new steadiness work for both *Pass to game* and *Gyro to right stick*.
- **Fixed:** starting a game with the on-screen controller open sent stray taps to the "who is playing" screen and hid its highlight; sys-con now spots those pop-ups within a quarter second.
- Controller test explains how to turn on motion for the on-screen controller.
- **Wording:** 201 texts renamed to common PC / Android / console names (`0.6.18-WORDING-BEFORE-AFTER.txt`).

## 0.6.17 — on-screen controller gyro reaches games
- **Fixed (there since 0.5.74):** the on-screen controller's motion went only to fields games never read. In Full mode it is now written into the game's controller memory like a USB pad's, every 5 ms (Joy-Con on the console, else the console's own gyro).
- With Joy-Con attached, they are player 1 and the on-screen controller player 2; detach them (or set Attached Joy-Con to Off) to make it player 1.

## 0.6.16 — console gyro for the on-screen controller
- The on-screen controller's *Console gyro in this game* row was unreachable (no Gyro tab); it's now on its Sticks tab.
- *Always the console's* now applies to the on-screen controller too.

## 0.6.15 — on-screen controller in emulators, console gyro
- **On-screen controller drawn inside** DrasticDS, Dekopon, Vita3K, Vista, Cemu and Dolphin NX (DS, 3DS / New 3DS, Vita, Wii U GamePad, GameCube layouts). Missed touches go to the game; it hides with the emulator's menu. *Where it goes* and *Show / hide with a combo* options. "+ CTB" after the author.
- **Console gyro** (sys-con Full mode): port of **Console Gyro Bridge by Pianist13r** (GPL-3.0). A pad on the rails without motion gets the Switch's gyro; per game Auto / Always the console's / Off; off for everything in Sys-con settings. Uses 512 KB of sys-con's memory.
- **Fixed (Full mode):** USB pads' motion samples are marked the firmware's way (games skipped about every other one), one slot stays free, the console sensor is given back on reconnect and shutdown.
- **Offline PC builds:** Vita3K NX, Cemu NX and Dolphin NX with every download; MSYS2 tools (85 packages); switch-libelf for devkitPro.
- NetherSX2 package updated to the current on-screen pad core.

## 0.6.14 — colors that stick, one backup list
- **Fixed:** colors set for a connected Bluetooth pad (DualSense…) were sometimes forgotten, grips included. Mission Control now writes them into the pad's memory itself, then the console's copies are updated.
- **Controller Color:** the controller you're using is first in the list and already picked (a DualSense user no longer gets attached Joy-Con first). A controller you pick by hand stays picked.
- **One color backup list with JoyOff** (`/switch/JoyOff/`, JoyOff's file format): Controller Color gets *Back up colors*, a *Backup* list (JoyOff's, CTB's and older CTB backups) and *Restore this backup*. Joy-Con backups show on both pages and in the JoyOff app.
- **JoyOff:** *Refresh* and *Shipping mode for all* are at the top of the page (no scrolling).
- *Show these colors on the console* stays opt-in until tested more.

## 0.6.13 — Controller Color for Bluetooth pads
- Controller Color lists Bluetooth pads (DualSense, DualShock 4, Xbox…), connected or off.
- **New (experimental, per pad, off by default):** *Show these colors on the console*. The pad presents itself as an official Pro Controller so Controllers and Change Grip/Order draw its colors instead of black.
- **One color for Bluetooth and USB:** a DualSense/DualShock 4 set to one profile gets the same colors over both.
- New Bluetooth pads start in colors like the real controller: DualSense white, DualShock 4 black, Xbox black. Pads still on Mission Control's untouched grey get them once.
- Emulators: a per-game profile for Joy-Con on the console uses *Joy-Con on console* (after rebuilding the emulator).

## 0.6.12 — Joy-Con on console in Triggers
- *Joy-Con on console* is in Triggers' controller list (every game and per game). Their analog L2/R2 (from *Analog ZL/ZR emulation* or a stick) use it instead of each Joy-Con's own profile.

## 0.6.11 — lists, Full mode, new tools
- **Controller lists:** connected entries say *– Player 1*; a Joy-Con in a pair *– Player 1, in pair*. "not connected" / "not joined now" are gone. A joined pair now shows both Joy-Con as connected.
- DualSense/DualShock 4 pictures use their USB color when nothing else is known.
- **Keyboard & mouse** is its own entry in *Which controller* (shown while one is plugged in or has settings), not a tab on every pad's page.
- Joy-Con, pairs, Pro Controller and All Nintendo controllers: no Touchpad or Touch indicator tab.
- Status: *Overlays (nx-ovlloader)* is no longer in the Sysmodule manager.
- **sys-con Full mode (USB rumble & motion) is recommended now:** people on Standard are asked once, with what to do if it ever hangs. New installs choose on the welcome screen. Connection mode lists Full first.
- **New tools:**
  - Stick directions: any, left/right only, up/down only, **8 directions (snap)**, **4 directions (snap)**.
  - **Stick invert** (up/down, left/right, both) and **Swap sticks**.
  - **Dead zone shape:** round or axial.
  - **Gyro pauses while the stick moves.**
  - **Motion to buttons** tab: Tilt to press (moved from Gyro) and **Shake to press**, now for any controller with motion.
- **Developers:** new `DEVELOPERS-PATCHING-GUIDE.txt` (also in CTB-SDK.zip), a step-by-step guide to patching homebrew and emulators.

## 0.6.10 — review pass
- Fixed: a Mission Control color file could win over a Joy-Con's real colors in the pictures.
- Fixed: some non-Sony "Wireless Controller" pads were taken for a DualShock 4.
- Fixed: Controller Color re-picked the controller after a touch on the menu.
- Fixed: forgetting a DualSense left it as the owner of its USB page.

## 0.6.09 — pictures and "All" entries
- Joy-Con show their real shell color in lists, read while they're on the console.
- No Bluetooth/USB logos on single controllers.
- **All Bluetooth & USB controllers** is one entry with a *Both / Bluetooth / USB* choice. *Both* writes every change to USB too, and offers to copy one side to the other if they differ.
- Controller Color follows the controller that has the menu.
- *Disable attached Joy-Con* says in yellow who it's for.

## 0.6.08 — PlayStation pads: Bluetooth and USB as one
- A DualSense / DualSense Edge / DualShock 4 is one entry in Controls and Triggers. Picking it asks: *Bluetooth and USB (one profile)*, *Bluetooth only*, *USB only*.
- *Sync Bluetooth and USB…* (Profile tab) replaces "Same settings for Bluetooth & USB".

## 0.6.07 — Full mode hang fixed
- **Fixed the sys-con Full (MITM) mode hang:** after a game closed, the next one froze before its logo. sys-con kept copies of a game's memory handles, so the closed game never went away.
- Controller pictures in the controller's colors, lined up in one column. A single Joy-Con is drawn as its half of a pair.
- In Status, A on a Joy-Con card opens its Controls. Old Joy-Con notes removed.

## 0.6.06 — pictures, watchdog, new tools
- sys-con Full mode: a watchdog and more log lines (they found the 0.6.07 fix).
- Controller lists: a picture of each controller, wider list, extra actions two per line. Names *Joy-Con (L/-)* / *Joy-Con (R/+)*.
- **New tools:**
  - Stick ring button (run/walk).
  - One axis per stick.
  - D-pad moves a stick.
  - Gyro axes and gyro acceleration.
  - Tilt to press.
  - Full pull of L2/R2 presses a button.
- Menus:
  - *Rumble & triggers* split into Rumble and ZL/ZR.
  - A game's Rename became Export… (the name moved to Controls > Profile); Export asks what to export.
  - *Join or split Joy-Con…* as one row.
  - HOME light rows simplified.
  - Profile pop-ups asked once more (if on), saying each is a small file on the SD card.
- Fixes:
  - Joy-Con on the console no longer take a detached Joy-Con's settings.
  - Response curve, flick stick and gyro "both" reach the game on every driver.
  - Controls export includes per-controller parts of a game.

## 0.6.05
- Joy-Con pairs in Triggers in both modes, with *Make a Joy-Con pair…*. "Joined Joy-Con" choices renamed (*Pair's own settings* / *Each Joy-Con's settings*).
- Pickers show every key (L/R page, L3 sort).
- **On-screen controller:**
  - Tabs reordered.
  - Press animation styles (Ring, Shrink, Pulse, Flash) with strength, size and length.
  - *Show touch areas (debug)*.
- Controller test: a Joy-Con pair shows either half's motion.
- sys-con Full mode: a session leak fixed.

## 0.6.04
- Fixed: Joy-Con pairs vanished after switching "Joined Joy-Con". *Joined Joy-Con* is also on All Nintendo controllers.
- **Joy-Con pairs get Triggers profiles** (analog L2/R2 from a stick, dead zone, curve).
- On-screen controller: **Pressed color**.
- Lists: up/down arrows where the list continues. Single Joy-Con listed last.

## 0.6.03
- Developer kit (CTB-SDK.zip) builds without internet. Its README says what players need and the client library's license.

## 0.6.02
- Joy-Con pairs: macros, rename and forget work. Rename/Forget also list pairs, the on-screen controller and Joy-Con on console.
- Fixed: the IR camera test left the Joy-Con's camera on (the Joy-Con stopped responding).
- **HOME button light:** new patterns (Pulse, Heartbeat, Flash, Wave), speed, brightest and darkest. A stray blink in Breathing fixed.
- **DualSense (Bluetooth):** mic button light (Off, On, Pulsing, While held, Toggle) and player LED brightness.

## 0.6.01
- Build fix for 0.6.00 (the settings app didn't compile).

## 0.6.00
- On-screen controller: sticks, steering wheel and aim area follow the theme. New **Stick knob color**, also per stick.

## 0.5.99
- On-screen controller: the Menu row opens further below Menu, so a quick second tap can't hit Edit. *Edit delay* removed.

## 0.5.98 — wording and translations
- US spelling everywhere.
- Clearer names: *Theme* / *Layout*, *Standard* / *Full* USB modes, *Rotate*.
- 670 more texts translated (Spanish, Portuguese, Japanese, Chinese, Arabic).
- **The overlay follows the app's language** (Arabic stays English: no Arabic font in the overlay).

## 0.5.97 — common names
- Features renamed to the terms other controller tools use: *Toggle buttons*, *Triggers to stick*, *Sysmodule manager*, *Analog ZL/ZR emulation*, *Impulse triggers*, *Haptic feedback*, *Player indicator LEDs*, *Touch indicator*, *Input display*, *Button mapping wizard*, *Emulated controller type*, *Controller Color*, *Shipping mode*, and more. Settings are unchanged.

## 0.5.96
- CTB's profile pop-up is off for new installs; updaters are asked once.

## 0.5.95 — firmware 23.6.0
- **Mission Control 0.16.2**, built for Atmosphère 1.12.3. Adds firmware 23.6.0; older firmware keeps working.
- sys-con: Turtle Beach Rematch Core support.

## 0.5.94
- On-screen controller rotated: face buttons turn with the D-pad.
- Game touch area outline styles.
- **Quick toggles in CTB** (Settings), obeyed by the on-screen controller too.
- Emulator updates without internet (offline source zips).

## 0.5.93
- Fixed: the on-screen controller vanished in the Homebrew Menu and forwarders after an emulator ran.
- Rotate goes clockwise.
- Edit opens on the first tap.
- Quick start panel.
- Editor in 4 pages.
- Touch button can't be hidden.
- The buggy swipe area is gone (the game touch area stays).
- Opacity slider.
- Debug items show only with Debug tools on (one switch shared by CTB and the overlay).

## 0.5.92
- **Xbox button light (USB):** Bright / Dim / Off.

## 0.5.91
- Fixed: joined Joy-Con pairs didn't show in Controls.
- **Make a Joy-Con pair…** by hand.

## 0.5.90
- A game's menu: Controls first; Rename explained.
- From a game, *Which controller* lists the same controllers as without one (new All Bluetooth / All USB per game).
- **Fixed:** the on-screen controller's Controls were saved but never applied. Remaps, turbo, macros, sticks and gas/brake now work.
- **Gas/brake on the right stick for every controller**, also with on/off ZL/ZR, with a "full gas after" ramp.
- Joy-Con pairs recognized without product ids (the same player LED is enough).

---

*Testing:* every version was checked with compile checks, unit tests and fuzzers on a PC. 0.5.90 – 0.6.15 were also used on a console; 0.6.16 – 0.6.23 haven't been yet.

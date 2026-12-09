# Changelog

Newest first. The versions are CTB's (the app's `APP_VERSION`). Mission Control and sys-con keep their upstream
version numbers: Mission Control 0.16.1 and sys-con 2.1.3.

## Unreleased

- (add changes here as you make them, then move them under the new version when you release)

## 0.5.89

**Controllers**
- **Joy-Con pair profiles (not working yet):** settings of its own for two joined Joy-Con are in this build, but
  don't work at the moment - a fix is coming. Single Joy-Con work as before, each with its own settings.
- "Pair or reorder controllers" starts empty like the console's Change Grip/Order: L + R on each controller in turn.
- "Attached Joy-Con (experimental)" is off by default, sits under Full settings, and says what it is for: Off / In
  the games below / In every game.

**Colours**
- The colour picker has two views: Grid (square + hue strip) and Sliders (red, green, blue, hue, saturation,
  value). Every part is selected with A first; B on a changed edit asks Keep / Undo. The D-pad goes both ways between
  the parts, and the part you're on has a thick ring.
- USB pad colours: "Quick change" (random looks and colours, swaps) removed.

**On-screen controller**
- A change from CTB is drawn whole at once (it showed only on buttons you pressed).
- No SD card check while you play: CTB tells the overlay about a change through sys-con.

## 0.5.88

Everything since 0.5.41, in short:

**Controllers**
- **sys-con 2.1.3** merged (Betop / Genius pads, Xbox 360 wireless receivers, SET_REPORT rumble, homebrew forwarders
  in mitm mode).
- A USB pad the console drops (a game's "press L + R" screen, Change Grip/Order) comes back with any face button, as
  the console's own controllers do.
- **Joy-Con:** join two single Joy-Con into one controller and split them again (Status page). Joy-Con on the
  console are switched off while another controller plays a game, so they don't take a player.
- One name per controller everywhere; rename and forget any controller (L3 / R3 in a list).
- A new USB pad's "show it as" question only on the home screen, answered in place.

**On-screen controller**
- Many layouts (Racing, Shooter, Fighting, Arcade, one-handed, NES, Sega, PS1, Atari), analog ZL / ZR bars (0-100 %
  by where your finger is), floating sticks, aim area, swipes, tilt to steer, gyro with Joy-Con or a Lite, portrait
  use (Turn), themes, saved looks and saved layouts.
- Colours for all buttons at once, each button, and each D-pad button; text colours too (symbols included).
- Its settings as tabs in Controls and Triggers that fit on the screen; changes show on an open controller while
  CTB is changing them (and nothing is checked otherwise).
- The editor (Menu > Edit) has pages: Place, Colors, Buttons, Save. A tap picks a button, a second touch drags it;
  sizes show in %; Done and Undo stand out; Done asks before dropping unsaved changes.
- Touch and Gyro show a bar when on. Emulator touch pads have their own page in the overlay menu.

**Colours**
- A colour picker everywhere a colour is set (light bars, USB pad colours, the on-screen controller, CTB's theme):
  square, hue strip, R / G / B sliders, saved colours (exportable), `#RRGGBB` or `255,128,0`, a Default button and
  hotkeys. The old sliders are gone.
- USB pad colours: a picture that matches the Controllers screen, and one "Quick change" row (random looks or
  colours, buttons that stand out, swaps).
- JoyOff's colour writing is hidden; its colour backups and restore stay.

**Safety and logs**
- sys-con's log is off by default, like every log CTB writes (Settings > Debug tools).
- mitm (USB rumble and motion) stays opt-in: its stability has improved but it is still being tested.
- Sleep and wake, crashes and freezes found in testing fixed; fuzzing and static checks over every part.
- Starting games from inside CTB is switched off for now. Game effects (CTB FX) are archived for now.

## 0.5.41

- The on-screen controller no longer closes on Ultrahand's swipe; use its Exit or the combo. The touch reticle and
  inputs viewer keep the swipe.
- Status shows a hand symbol instead of "TOUCH" next to emulators with a touch controller.

## 0.5.40

- License files, notices and change lists for every part (see `licenses/README.txt`).
- The app's Credits > Licenses shows CTB's GPL notice and every library.
- The release zip uses standard paths that unzip on any system.

## 0.5.39

- Fixed: in emulators built with CTB's client library, `curve = nan` in `settings.ini` made a trigger read only 0% or
  100%.
- Fixed: turning off Debug tools in the app now stops Mission Control's in-memory controller log at once.
- Fixed: two texts still called sys-con's mitm mode the default. It's opt-in, and hiddbg is the default.
- New: `bash make_sd.sh --release` makes the public SD zip with checksums.

## 0.5.38

- Every log CTB itself writes is now opt-in, under one switch: **Settings > Debug tools**. It's off by default.
  - That covers the controller log, the input recorder, test profiles and JoyOff's TXT log.
  - sys-con's and Mission Control's own logs are unchanged, as their authors set them.

## 0.5.37

- USB writes now wait up to 3 s (0.5.36 used 1 s), so slow-to-start pads aren't turned away.
- A broken motion axis zeroes only that axis.

## 0.5.36

- **Bluetooth (Mission Control):** fixed crashes and memory errors found by fuzzing every controller decoder.
  - A device claiming to be a Nintendo pad with oversized reports.
  - Wii Remote memory replies longer than asked.
  - Reports Mission Control didn't know.
  - The MCU update reply.
  - Virtual controller memory reads out of range, which could also grow `spi_flash.bin` without limit.
- **DualSense player lights** now match the player number. They were off by one.
- **Clone pads with zero motion calibration** no longer break motion until they reconnect.
- **Sleep:** fixed a way USB could hang going into sleep.
  - A USB write now has a time limit.
  - sys-con now keeps the USB service awake until its controllers are released.

## 0.5.35

- Settings with `curve = nan` are rejected, in the sysmodules and the app.
- Recorded macros clamp stick values.
- More fuzz tests for sys-con's drivers and the settings reader.

## 0.5.34

- sys-con's USB descriptor parser was hardened against malformed controllers, with regression tests.

## 0.5.33

- sys-con does nothing while the console sleeps.
- Mission Control's Bluetooth thread got a larger stack.
- The app warns when a profile section name is too long for the settings reader.

## 0.5.32

- sys-con updated to **2.1.2** (heap fix).
- **Sleep and wake hardening:** Mission Control's timer work waits until the console is fully awake.
- sys-con logs `Power:` lines at its normal log level, so a sleep hang can be traced.

## 0.5.31

- sys-con's **mitm mode is now opt-in** (Sys-con page, with a warning).
  - If you were on mitm, CTB switches you to hiddbg once and tells you.

## 0.5.30

- Overlay screens only exit on a swipe made with a finger on the screen, not from the touchpad or the pointer.

## 0.5.29

- Lighter swipe detection in the overlay screens.

## 0.5.28

- Ultrahand's swipe-to-open works from CTB's overlay screens.

## 0.5.27

- Settings were reorganised.
- The welcome keeps a copy of your old settings first.
- The credits page was reordered.

## 0.5.26

- sys-con updated to **2.1.1**, with an option to leave Nintendo USB devices to the console.
- The overlay screens always exit back to Ultrahand.

## 0.5.25 and earlier

These were private development builds: the developer kit, the output API, the stick pointer, the USB button wizard,
Xbox trigger rumble, per-Nintendo-controller profiles, the gyro pointer, JoyOff built in and more. See
[docs/FEATURES.md](docs/FEATURES.md) for what they added up to.

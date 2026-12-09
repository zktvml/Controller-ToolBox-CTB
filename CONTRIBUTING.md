# Contributing

Thanks for helping. A few things keep CTB working.

- **Open an issue** with your idea or fix. The source is in each release's `CTB-<version>-Source-Code.zip`. Attach your
  changed files, or a patch, to the issue.
- **Mission Control and sys-con are forks.** Keep their upstream behaviour unless changing it is the point. Fixes
  that also apply upstream are worth sending to [ndeadly](https://github.com/ndeadly/MissionControl) or
  [o0Zz](https://github.com/o0Zz/sys-con) too.
- **Keep shared copies identical.** That means `missys_tuning.hpp` (3 copies), `missys_recorder.hpp` (2) and
  `client/mctrig.c/.h` (run `bash sync_client.sh`). `build.sh` warns when they drift.
- **Nothing writes to the SD card during gameplay.** Settings are written only when the user changes something. CTB's
  own logs stay behind Debug tools, off by default.
- **New user-facing text** goes into the translation files in `missys-app/romfs/lang/` (`English<TAB>translation`,
  one line each), or is noted as English-only.
- **Say what you tested.** Write which console, firmware and controller, or "not tested on a console".
- By contributing you agree your code is licensed like the folder it goes in (see [CREDITS.md](CREDITS.md)).

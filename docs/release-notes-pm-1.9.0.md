# Pirate's Moon Rebuild 1.9.0 (2026-12-18)

A lost graphics device closes the game and says why, quitting can no longer
crash while the sounds are freed, and a short start screen shows the setup
keys.

## New

- **A TURRET PITCH option, for modders,** off by default. A turret in
  `aiTurrets.zrd` may have a `PITCH low high` line (in degrees, -90 to 90)
  beside `YAW` under `LIMITS`, to set how far it aims down and up. The
  original lets every turret aim from straight down to straight up. With the
  option off, or without the line, nothing changes. It is `turretpitch=1` in
  `mw3.cfg`, or `--turret-pitch` for one run.
- **A short start screen.** For about five seconds before the game's first
  picture, it shows the keys that open the setup and the settings menu. Any
  key, click or pad button skips it.
- **Finding the game looks in Downloads too.** When no installed copy or disc
  is found, the setup looks for the disc images and zips Pirate's Moon is
  usually downloaded as, by name or size, in Downloads (on Windows and Linux
  also the Desktop and Documents). On the Mac it reads only Downloads, so
  macOS asks you once at most.
- **The setup reads Nero (.nrg) disc images,** as well as .iso, .cue and .bin,
  and .img.
- **Installs and updates check files faster** on the Mac and Windows, and a
  Mac update is 2 to 4 seconds faster: its disk image, already checked against
  the signed list, isn't checked a second time.

## Fixed

- **A lost graphics device closes the game and says why** (issue #25). When
  the graphics driver gives up mid-mission (on Windows, Direct3D 12 drops the
  device), the game used to crash inside SDL on its next step. It now stops
  drawing, says that the graphics driver stopped responding, and closes. The
  crash log also gives SDL's last error, so a report can be traced.
- **Quitting can no longer crash while the sounds are freed.** A set of sounds
  loaded twice could, at quit, look again at a smaller set it holds after that
  set was already freed. Every set is now unloaded before any is freed.

## Versions

- Pirate's Moon: 1.9.0. Your pilots, saves, settings, mods and game files are
  kept.

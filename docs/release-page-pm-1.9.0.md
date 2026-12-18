Pirate's Moon on its own (mw3pm), without the launcher. The BattleTech launcher installs and updates it from this page.

## Download

- **Windows:** `Mech3-PM-Setup-v1.9.0.exe` (or `Mech3-PM-v1.9.0-win64.zip`, or `Mech3-PM-v1.9.0-win64-portable.zip`
  for a copy that keeps everything in its own folder)
- **Mac:** `Mech3-PM-v1.9.0-mac.dmg`
- **Linux:** `Mech3-PM-v1.9.0-x86_64.AppImage`

The `PM-Rebuild-*` and `mw3pm-*` files are the same files under their old names, for copies of 1.4.2 and earlier to
update themselves.

## What's new

- **A lost graphics device closes the game and says why,** instead of crashing inside SDL (issue #25). The crash
  log also gives SDL's last error, so a report can be traced.
- **Quitting can no longer crash while the sounds are freed.**
- **A TURRET PITCH option for modders,** off by default: a `PITCH low high` line (degrees, -90 to 90) beside `YAW`
  in a turret's `LIMITS` in `aiTurrets.zrd` limits how far it aims down and up. `turretpitch=1` in `mw3.cfg` or
  `--turret-pitch`.
- **A short start screen,** about five seconds before the game's first picture, shows the keys that open the setup
  and settings menu. Any key, click or pad button skips it.
- **Finding the game looks in Downloads too.** When no installed copy or disc is found, the setup looks for the
  disc images and zips Pirate's Moon is usually downloaded as, by name or size, in Downloads (on Windows and Linux
  also the Desktop and Documents). On the Mac it reads only Downloads, so macOS asks you once at most.
- **The setup reads Nero (.nrg) disc images.**
- **Installs and updates check files faster** on the Mac and Windows, and a Mac update is 2 to 4 seconds faster.

Installing over an earlier version keeps your pilots, saves, settings and mods.

Full notes: [release-notes-pm-1.9.0.md](https://github.com/telltaleatheist/mech3-pm-re/blob/pm-v1.9.0/docs/release-notes-pm-1.9.0.md).
`SHA256SUMS` and `SHA256SUMS.sig` are under Assets.

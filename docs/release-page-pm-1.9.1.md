Pirate's Moon on its own (mw3pm), without the launcher. The BattleTech launcher installs and updates it from this page.

## Download

- **Windows:** `Mech3-PM-Setup-v1.9.1.exe` (or `Mech3-PM-v1.9.1-win64.zip`, or `Mech3-PM-v1.9.1-win64-portable.zip`
  for a copy that keeps everything in its own folder)
- **Mac:** `Mech3-PM-v1.9.1-mac.dmg`
- **Linux:** `Mech3-PM-v1.9.1-x86_64.AppImage`

The `PM-Rebuild-*` and `mw3pm-*` files are the same files under their old names, for copies of 1.4.2 and earlier to
update themselves.

## What's new

- **Music from some disc images played as white noise** (mw3-re issue #29). It now plays as it should, also when it was
  already set up.
- **Music from a zipped disc image:** when the game and the music were in one `.bin` file, none was set up, and the game
  didn't say so. It now plays. If your copy has no music, pick the same `.zip` with ADD FROM MY DISC: in the launcher it
  is under GAME FILES; if you start the game on its own, hold Shift while it starts.
- **Music in MP3, FLAC or Ogg files is used** when your disc image has it that way.
- **Windows Setup:** if Windows shuts down while the game is updating, the game still works afterwards and simply
  updates again.
- **Setting the game up again now keeps your own files:** one you added stays where it was, and a game file you changed
  goes to a "kept files" folder. Before, they were deleted.
- **CHECK MY FILES no longer adds its list of files to your own copy of the game:** it keeps the list in your data folder
  instead.
- **Choosing another copy of the game files no longer deletes what you had added to the earlier copy:** I move it to
  "kept files" first.
- **On a Mac, updates from 1.9.1 on keep files you put inside the app** the same way. The update to 1.9.1 itself may not
  do it yet, so copy them out first.
- **A long path to your game files no longer runs off the setup screen.**
- **A and B on a controller are the ones printed on it** in the setup and its menu, on a Nintendo controller too.
- **I fixed controllers that stayed dead during setup:** one that was connected or found while setup was already at work
  didn't respond until setup was over.
- **The UPGRADES page's switches stay inside their frame** and scroll, with the arrows at its edge or the mouse wheel.
- **Linux: without Vulkan, the game's own setup no longer leads to the BattleTech launcher's main screen.**
- **On Windows, the game's log now includes its error messages.** Before, they were lost in a normal start, so a log
  sent with a report could lack the reason for a problem.

Installing over an earlier version keeps your pilots, saves, settings and mods.

Full notes: [release-notes-pm-1.9.1.md](https://github.com/telltaleatheist/mech3-pm-re/blob/pm-v1.9.1/docs/release-notes-pm-1.9.1.md).
`SHA256SUMS` and `SHA256SUMS.sig` are under Assets.

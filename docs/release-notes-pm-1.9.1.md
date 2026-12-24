# Pirate's Moon Rebuild 1.9.1 (2026-12-24)

Music that played as white noise now plays as it should, and the game keeps the
files you add to it.

## Fixed

- **Music that played as white noise** (mw3-re issue #29). Music from some
  disc images played as white noise. It now plays as it should, also when it
  was already set up.
- **Music from a zipped disc image.** When the game and the music were in one
  `.bin` file, none was set up, and the game didn't say so. It now plays. If
  your copy has no music, pick the same `.zip` with ADD FROM MY DISC: in the
  launcher it is under GAME FILES; if you start the game on its own, hold Shift
  while it starts. Music files you added yourself stay as they are.
- **Music in MP3, FLAC or Ogg files is used** when your disc image has it that
  way. Before, setup turned it into noise.
- **Windows Setup: an interrupted update leaves a working game.** If Windows
  shuts down while the game is updating, the game still works afterwards and
  simply updates again. Only an update from 1.4.2 or earlier that moves the
  game to its new folder, stopped at one moment, can still leave no game: your
  saves stay, and running the Setup again installs it.
- **Setting the game up again now keeps your own files:** one you added stays
  where it was, and a game file you changed goes to a "kept files" folder.
  Before, they were deleted.
- **CHECK MY FILES no longer adds its list of files to your own copy of the
  game.** It keeps the list in your data folder instead.
- **Choosing another copy of the game files no longer deletes what you had
  added to the earlier copy:** I move it to "kept files" first. If an earlier
  version set that copy up and left no list of its files, I leave the whole
  copy where it is.
- **On a Mac, updates from 1.9.1 on keep files you put inside the app** the
  same way. The update to 1.9.1 itself may not do it yet, so copy them out
  first.
- **A long path to your game files no longer runs off the setup screen.**
- **A and B on a controller are the ones printed on it** in the setup and its
  menu, on a Nintendo controller too.
- **I fixed controllers that stayed dead during setup:** one that was
  connected or found while setup was already at work didn't respond until
  setup was over.
- **The UPGRADES page's switches stay inside their frame:** seven show at a
  time, and the arrows at its edge or the mouse wheel scroll to the rest.
- **Linux: without Vulkan, the game's own setup stays the game's.** BACK and
  TRY AGAIN could lead to the BattleTech launcher's main screen, where UPDATE
  would have put the launcher in the game's place.
- **On Windows, the game's log now includes its error messages.** Before, they
  were lost in a normal start, so a log sent with a report could lack the
  reason for a problem.

## Versions

- Pirate's Moon: 1.9.1. Your pilots, saves, settings, mods and game files are
  kept.

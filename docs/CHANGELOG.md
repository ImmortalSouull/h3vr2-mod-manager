# H3VR2 Mod Manager — changelog

*Русский: [CHANGELOG.ru.md](CHANGELOG.ru.md)*

Every public version of the Mod Manager, the newest first. Files and checksums are in the notes of each version.

## 1.3.0.1 (27 December 2026)

Game: 20261215C · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.3.0.1)

### Changed
- **Mods of any size.** The Mod Manager no longer has a limit on how big a mod may be, for Venture (`.qmod`) and for RETUBED
  (`.zip`): dropped on the window, chosen with the button, opened by double-click or taken from the catalog.
- **A big file is read piece by piece,** so it does not fill the memory of your PC. The window says which file it is checking.
- **Not enough free space?** The manager says so, with how much is needed and how much is free. The mod you had stays.
- **Going back to an earlier version** works for big Venture mods too. An earlier version of a mod over 256 MB is kept only if
  at least 10 GB stay free on your disk, so these copies never fill it up.

### Fixed
- **Big mods were refused as "damaged" or "too big"** although the file was fine. For Venture it depended on the size after
  unpacking (256 MB), so even a file of about 100 MB could be refused. Dropped files stopped at 200 MB, and downloads from the
  catalog at 256 MB. All of these limits are gone.

## 1.3.0 (24 December 2026)

Game: 20261215C · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.3.0)

### New
- **RETUBED**, the PC VR version of the game, works as well as Venture. The manager finds it by itself, turns its mods on,
  installs, updates, switches and removes them, opens their settings and keeps their earlier versions. H3MP2 and Cursed come
  for both games.
- **Venture or RETUBED?** If you have both, the manager asks at start which one you play in. You can change over at any time on
  the Status and Mods pages. Tools → "Ask at start" turns the question off and sets a default.
- **H3MP2 1.2.0 and Cursed 1.7.6** are in the catalog and in the editions. Once they are installed, their settings pages show
  their new options: "Snatch from hands" for your server, mixed calibers in one hand, big handfuls and fast loading.
- **A second style**, like the bunker in the game: Options → Style (without H3MP2: Tools → Style). The classic one stays
  the default, with your theme and colours. With H3MP2 1.2.0 the wrist menu in the game follows your choice.
- **Compatibility with a friend** (Play page, with H3MP2): send each other a line of text, and the manager says whether you can
  play together and which mods differ. It also works between Venture and RETUBED.
- **The game closed because memory ran out?** The Status page now says so and what helps, for the PC's memory and for the
  graphics card. It also warns before the start when little memory is left.
- **Host page:** when a player was not let in, you see why.
- **Your player code** (Help page): a random code that goes with the error reports instead of your nickname. Quote it when you
  report a bug, and the author finds your reports. You can copy it or make a new one.

### Changed
- **"Earlier versions" of a mod** was a small round arrow, easy to miss. Now it is a button with words, in the list and on the
  mod's own page, also for a mod that is off. Its window says which version is in the game and what putting another one
  back does.
- The other buttons that were only a picture have words too: remove a mod, reload the catalog, delete a profile, reset a
  colour, light or dark.
- **Profiles** work in RETUBED too. One saved in Venture turns on the same mods and settings there, and the other way round.
- **Error messages** say what happened, with which file, and what to do. Text that is cut off shows in full under the mouse.
- **The server you run from the manager** passes every message on the moment it arrives. Before, one could wait up to 15 ms there.

### Privacy
- Nicknames, account ids, IP addresses and paths with your user name are taken out of the error reports on your PC, before
  they are sent.
- A shared profile no longer carries your nickname, server address or player code.
- The switch "Send diagnostic reports to the author" is on the Help page for everybody. With H3MP2 it was only on Options.
- For now, while H3MP2 is being made faster, memory and FPS readings after every game with it and the size of the PC's RAM are
  sent too. The same switch turns this off.

### Bug fixes

#### Installing, updating and switching mods
- **A mod you turned off stays off:** after an update, after a repair, when you go back to an earlier version and when
  another mod needs it. The manager then tells you which mod is off. Before, all of these turned it on again.
- **An interrupted installation breaks nothing:** after a power cut, a full disk or a closed manager you have the old version
  or the new one, whole. What was half-written is cleared at the next start.
- **The version an update replaces is always kept** under "Earlier versions". Before, it was lost if you had put it in without
  the manager.
- When another program holds a mod's file, the manager waits a moment and then names the file and the program. Before, the mod
  could be called damaged.
- Mods with write-protected files can be updated and removed.
- If a release was replaced on GitHub while the window was open, every try ended with "damaged" or "download failed" until you
  started the manager again. Now the next press asks GitHub again.

#### Mod loader and repair
- Installing the loader checks the free disk space first. If it fails, it names the exact reason (no space, no access, which
  program holds the file), and the game stays as it was.
- Write-protected game files no longer stop the installation.
- A repair that did not work says why, and the manager asks again before it starts the game. Before, it said "Files fixed: 0"
  and started the game with the wrong files.
- The first button of an edition names the mod it installs. In the editions with Cursed and with Hands of a Pro it said H3MP2,
  though the right mod went in.

#### Settings
- **The colours of your nickname and of the wrist menu** work now (with H3MP2 1.2.0 or newer), and a new colour replaces the
  old one.
- What you write into `h3mp2.cfg` by hand stays: nickname, address, language, and `sentry = 0`, which turns the reports off.
  Before, an update or a changed option could write over it.
- A settings file that cannot be read, or is suddenly empty, is left alone, and the manager says so. Before, it was written
  anew with the default values.
- One settings file that cannot be written no longer stops the whole page, or the settings of your other Venture account.
- What you type in the first seconds after the start (a code, the server's name) no longer disappears.
- If the manager cannot save its own settings, it says so.

#### Playing together (Play and Host pages)
- A nickname or a report with a broken letter no longer freezes the Host page.
- Your server can end in any way ("Stop server", "Exit" at the icon next to the clock, Windows shutting down): the game then goes
  back to the server you joined last. Before, this worked only with "Stop server" in the window.
- The server keeps your rules when the game is writing the settings file at that moment. Before, it could fall back to the
  default rules.
- Two servers on one PC both show up under "Servers on your network".

#### Profiles, save copies and journal (Tools page)
- Applying or deleting a profile no longer misses one that is there.
- A profile with an empty settings file no longer empties yours.
- Two save copies made in the same second no longer overwrite each other.
- The journal is up to date every time you open the page.

#### The program itself
- It closes at once when GitHub does not answer, and the check for updates takes less time.
- Starting the setup twice, opening a mod file while the program starts, or starting it right after closing: you get one window.
- An interrupted update of the manager leaves a program that works.
- It fits on small screens with 125 % scaling and more.
- When you remove it, its cache goes too.
- A game that you closed yourself, or a long one played while the manager was closed, is no longer reported to the author as a
  crash.

## 1.1.9 (17 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.9)

### Fixed
- Long save-copy labels (German) now wrap instead of being cut off.
- The journal can no longer mix up lines when an install and the automatic save copy write at the same time.

### New
- Settings pages are ready for the next versions of our mods; the new rows appear only once those versions are installed.

## 1.1.8 (16 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.8)

### Fixed
- When the game file can't be read and the game is out of date, the manager now says so: update or reinstall H3VR2
  in Venture, then press Install again. The error report also says why the file didn't read.

### New
- Save copies are listed by date with what made them: automatic, by hand, or before a restore.
- The README in the zip has a "What's new" section.
- `H3VR2 Mod Manager.exe <file.qmod> --yes` installs a mod without the "Install?" question (for mod authors' test builds).
- Small layout fixes on the Tools page; plainer wording of the diagnostics switch.

## 1.1.7 (16 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.7)

### New
- Profiles: when a profile has mods you don't have and the catalog has them, the manager offers to install them
  ("Install and apply") and then applies the profile again. Mods that are not in the catalog are listed.

### Fixed
- The manager's own automatic tests no longer send anything to the error reports.

## 1.1.6 (16 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.6)

### New
- Automatic save backup: once a day, when the manager starts and the game is closed, it copies every account's saves
  if they changed since the last automatic copy. The newest 5 automatic copies are kept; your own copies are never removed.
  Tools → Backup of the saves lists them, and any of them can be restored.
- The journal (Tools) also shows the manager's own updates: from which version to which.
- Turning a mod off shows a red notice, so on and off are easy to tell apart.

## 1.1.5 (16 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.5)

### New
- The H3MP2 edition carries [H3MP2 1.0.1](https://github.com/ImmortalSouull/h3mp2/releases/tag/v1.0.1): a clear notice
  when another player has an item from a mod you don't have.
- Managers from H3MP2 1.0.0 move to this channel by themselves (through the H3MP2 1.0.1 release); right after that
  move, Windows' list of programs shows the right number again on the first start.

Everything else is as in [1.1.4](releases/v1.1.4.md). The other editions only get the new number.

## 1.1.4 (16 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.4)

### New
- The edition with [H3MP2](https://github.com/ImmortalSouull/h3mp2) (multiplayer) and Cursed is now released here too,
  under the Mod Manager's own number, like the other editions.
- Error reports now include Venture's game log: every line of our mods, the game's errors and freezes, the frame rate and
  crashes. Each mod's lines go to that mod's author. Games played while the app was closed are sent at its next start.
  Paths with your user name and IP addresses are hidden. The same switch turns it off: Help page → **Send diagnostic
  reports to the author**.

### Fixed
- Installing the mod loader failed with "cannot write" when another program still held the game file (for example
  Venture just after closing). The app now waits a few seconds, and if the file stays busy it names the program that holds it.
- A game patched by an old loader on an older game version, with no original kept, now gets a clear message: update the
  game in Venture first.

## 1.1.3 (15 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.3)

### Fixed
- With Venture, a mod you turned off could still load into the game: Venture sometimes keeps a mod's file in the game folder for good.
  Turning a mod off or removing it now takes its own files out of the game in every account. Files that are not that mod's are not touched.
- The install check finds a turned-off mod whose file is still in the game, and "Fix" removes it.
  The check runs at start and before "Play".

## 1.1.2 (15 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.2)

### New
- A settings page for one more of our mods, shown when that mod is installed. Each setting says when it takes effect
  (at once, on the next visit to the range, when the device is worn again, or after a game restart).
- Settings written by a mod in its own number format (`0.80`, `60.0`) are recognised on the settings pages.

## 1.1.1 (15 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.1)

### Fixed
- A mod opened with the program (double-click on a `.qmod`, "Open with", or a shortcut) while the program started
  minimized: the "Install this mod?" question stayed hidden in the taskbar and the mod was never installed. Now the
  window always comes up and flashes when it is started with a mod to install.
- The included instructions no longer carry a version number of their own.

## 1.1.0 (15 December 2026, first release on its own page)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases/tag/v1.1.0)

### What it does
- Finds the game and Venture by itself; adds the mod loader to your own copy of the game and keeps the original.
- Mods page: add `.qmod` files, switch mods on and off, remove them; dependencies come by themselves.
- Settings pages for Hands of a Pro and Cursed; changes apply in a running game.
- Tools: install check with a fix (also before you start the game), rollback of each mod to one of its 3 previous
  versions, a journal of every change, mod profiles, backup and restore of your saves, "Collect logs" in one zip.
- Themes, 5 languages (English, Русский, Polski, Deutsch, Español), self-update.
- Error reports to the author (can be turned off on the Help page).

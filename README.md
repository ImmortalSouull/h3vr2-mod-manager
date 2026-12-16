# H3VR2 Mod Manager

**English** | [Русский](README.ru.md) | [Polski](README.pl.md) | [Deutsch](README.de.md) | [Español](README.es.md)

A mod manager for **Hot Dogs, Horseshoes & Hand Grenades 2** (the Quest build) played on PC through **Venture**.
One button puts the mod loader into your own copy of the game; then add mods (`.qmod`), switch them on and off and
remove them in one window. No command line, no Android tools.

**Current version: 1.1.7.** Downloads: [Releases](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases) · Nexus Mods (link below once the game page is approved).

> Made with AI (Claude) under the author's direction and tested by the author. Not affiliated with the game's
> developers, Meta or Venture. No game files are stored or distributed here.

![](docs/images/mm_status_en.jpg)

![](docs/images/mm_mods_en.jpg)

## Editions

| File | What is inside |
|---|---|
| `H3VR2-Mod-Manager-<ver>.zip` | The Mod Manager and the mod loader, **no mods** |
| `H3VR2-Mod-Manager-prohands-<ver>.zip` | + [H3VR2: Hands of a Pro](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro) (tactical hand animations) |
| `H3VR2-Mod-Manager-cursed-<ver>.zip` | + [H3VR2: Cursed](https://github.com/ImmortalSouull/h3vr2-cursed) (any round, magazine and attachment fits anything) |
| `H3VR2-Mod-Manager-h3mp2-<ver>.zip` | + [H3MP2](https://github.com/ImmortalSouull/h3mp2) (co-op and PvP multiplayer) and Cursed |

Every edition is the same program and updates itself to the next version of the same edition. A collection with all
our mods will follow.

## What it does

- Finds the game and Venture by itself (any drive, any Venture version).
- **Install loader**: adds the mod loader to **your** copy of the game and keeps the original; **Restore original game** undoes it.
- Mods page: add a `.qmod` (button, drag and drop or double-click the file), see what it is and what it needs,
  switch mods on and off, remove them. Dependencies come by themselves.
- Settings pages for our mods (Hands of a Pro, Cursed) with switches and sliders.
- Tells you when the game, Venture or the Mod Manager has a newer version, and updates itself.
- 5 languages: English, Русский, Polski, Deutsch, Español.
- **Tools:** install check with a fix (also right before you start the game), rollback of each mod to one of its 3 previous versions, a journal of every change, mod profiles, backup and restore of your saves, "Collect logs" in one zip.
- Themes with your own colours.
- **Catalog:** an open [catalog of H3VR2 mods](https://github.com/ImmortalSouull/h3vr2-mod-catalog) inside the program: install with one click, any author can suggest their mod.

## Requirements

- Windows 10 or 11 (the window uses Microsoft Edge WebView2, part of Windows).
- Your own purchased copy of H3VR2, game version **20261210B**, in **Venture 0.3.0 (Alpha)**.
- **PC / Venture only.** The modded game does not run on a standalone Quest.

## Installation

1. Download the zip of the edition you want from Releases (or Nexus Mods), unpack it and run the `Setup.exe` inside.
   Windows may say "unknown publisher": **More info → Run anyway**. It installs itself into
   `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (no admin rights) with Desktop and Start menu shortcuts.
2. Close Venture and press **Install** (the edition with a mod installs that mod too).
3. Start H3VR2 in Venture.

Undo: Mods page → **Restore original game**, or Windows Settings → Apps → H3VR2 Mod Manager → Uninstall.
The game files never leave your PC.

## Error reports (can be turned off)

While the app is open it sends its log to the author (Sentry, stored in the EU): what it does (installs, mods,
errors), which pages and buttons you open (never what you type), the app, game, Venture and Windows versions.
From the game it also sends Venture's game log: every line of our mods, the game's errors and freezes, the
frame rate and crashes (games played while the app was closed go at its next start).
Paths with your user name and IP addresses are hidden. No game files, saves or account data are sent.
Turn it off: Help page → **Send diagnostic reports to the author**.

## Help

Game log: `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`. App log: Help page → **Program logs**.
Problems with the app: Nexus Mods Bugs tab / comments, GitHub Issues or Discord **immortal_souul**.
Problems with other people's mods: tell their authors.

## How it was made (how AI was used)

The program's code was written by the AI assistant **Claude** (Anthropic) under my direction. I decided what it
must do and how it looks, and tested every version on my own PC and headset. No AI-generated art, models,
textures or audio are included.

## License

© 2026 ImmortalSouull. All rights reserved — H3VR2 Mod Manager is **not open source**. It is published only here on
GitHub and on its Nexus Mods page. You may use it and show it in videos and streams (name the program, its author
ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads,
modified versions, translations and reusing the code need my permission — Discord: **immortal_souul**. Other
people's mods belong to their authors. Full terms: [LICENSE](LICENSE); third-party parts:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

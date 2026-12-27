# H3VR2 Mod Manager

**English** | [Русский](README.ru.md) | [Polski](README.pl.md) | [Deutsch](README.de.md) | [Español](README.es.md)

A mod manager for **Hot Dogs, Horseshoes & Hand Grenades 2** played on PC through **Venture** (the Quest build) or
**RETUBED** (the game rebuilt for PC VR).
One button puts the mod loader into your own copy of the game; then add mods, switch them on and off and
remove them in one window. No command line, no Android tools.

**Current version: 1.3.0.1.** Downloads: [Releases](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases) · Nexus Mods (link below once the game page is approved).
Changelog of every version: [docs/CHANGELOG.md](docs/CHANGELOG.md).

> Made with AI (Claude) under the author's direction and tested by the author. Not affiliated with the game's
> developers, Meta or Venture. No game files are stored or distributed here.

![](docs/images/mm_status_en.jpg)

![](docs/images/mm_mods_en.jpg)

![](docs/images/mm_new_en.jpg)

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

- Finds the game, Venture and RETUBED by itself (any drive). If you have both, it asks at start which one you play in; you can pick a default.
- **Install loader**: adds the mod loader to **your** copy of the game and keeps the original; **Restore original game** undoes it.
- Mods page: add a mod, `.qmod` for Venture or `.zip` for RETUBED (button, drag and drop or double-click the file), see what it is and what it needs,
  switch mods on and off, remove them. Dependencies come by themselves.
- Settings pages for our mods (H3MP2, Cursed, Hands of a Pro) with switches and sliders.
- Tells you when the game, Venture or the Mod Manager has a newer version, and updates itself.
- 5 languages: English, Русский, Polski, Deutsch, Español.
- **Play page (with H3MP2):** join a server on your network or by a friend's code, and check that you and a friend have the same mods (send each other a line of text; it works between Venture and RETUBED too).
- **Tools:** install check with a fix (also right before you start the game), going back to one of a mod's 3 previous versions (Mods page, the "Earlier versions" button), a journal of every change, mod profiles, backup and restore of your saves, "Collect logs" in one zip.
- Two styles (Options → Style; without H3MP2: Tools → Style): the classic one with themes and your own colours, and a new one like the game's bunker. The wrist menu in the game follows it (with H3MP2 1.2.0 or newer).
- **Catalog:** an open [catalog of H3VR2 mods](https://github.com/ImmortalSouull/h3vr2-mod-catalog) inside the program: install with one click, any author can suggest their mod.

## Requirements

- Windows 10 or 11 (the window uses Microsoft Edge WebView2, part of Windows).
- Your own purchased copy of H3VR2, game version **20261215C**, in **Venture 0.3.0** or newer or in **RETUBED** built from that version.
- **PC only.** The modded game does not run on a standalone Quest.

## Installation

1. Download the zip of the edition you want from Releases (or Nexus Mods), unpack it and run the `Setup.exe` inside.
   Windows may say "unknown publisher": **More info → Run anyway**. It installs itself into
   `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (no admin rights) with Desktop and Start menu shortcuts.
2. Venture: close it and press **Install loader**. In an edition with a mod the button names it, for example **Install loader and Cursed**, and puts it in too.
   RETUBED: let it build the game once, then press **Turn mods on** and **Install** next to the mod on the Mods page.
3. Start H3VR2.

Undo: Mods page → **Restore original game**, or Windows Settings → Apps → H3VR2 Mod Manager → Uninstall.
The game files never leave your PC.

## Error reports (can be turned off)

While the app is open it sends its log to the author (Sentry, stored in the EU): what it does (installs, mods,
errors), which pages and buttons you open (never what you type), the app, game, Venture and Windows versions.
From the game it also sends Venture's game log: every line of our mods, the game's errors and freezes, the
frame rate and crashes (games played while the app was closed go at its next start).
Temporarily, while H3MP2 is being optimised, memory and FPS readings after every game with it and the PC's amount of RAM are sent too.
Nicknames, account ids, IP addresses and paths with your user name are taken out on your PC, before sending; reports
carry a random code instead (Help → Diagnostics and privacy; you can make a new one). No game files, saves or account data are sent.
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

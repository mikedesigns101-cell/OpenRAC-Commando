# OpenRAC: Commando

**OpenRAC: Commando** is a standalone test build of [OpenRAC](https://github.com/OpenRAC/OpenRAC), the fan-made PC port of *Ratchet & Clank: Going Commando*, with our mod **RAC 2: Commando Protocol** built in.

It is an unofficial, non-commercial fan project. It is not affiliated with Insomniac Games, Sony Interactive Entertainment or the OpenRAC team.

> **This download contains nothing from the game.** You need your own legal copy of the disc. The installer reads your disc and builds everything on your PC.

## What you need

- **Your own copy of the game as an ISO:** *Ratchet & Clank: Going Commando*, NTSC-U (North America), version 1.01 (`SCUS-97268`). Other versions (PAL, other revisions) do not work yet. The installer checks your disc and tells you.
- **Windows 10 or 11**, 64-bit.
- **About 10 GB of free space** (about 6 GB if the ISO is on the same drive as the install folder).
- Nothing else. Python and every tool the installer needs come inside the download.

## How to install

1. Download `OpenRAC.Commando.zip` from the newest build on the [Releases page](../../releases).
2. Unzip the whole **OpenRAC Commando** folder somewhere you can write, for example `D:\Games\OpenRAC Commando`. Do not use *Program Files* or a cloud-synced folder.
3. Double-click **`Install.bat`** and pick your ISO (or drop the ISO onto `Install.bat`).
4. Wait about 5 minutes. The installer:
   - checks that the disc is the right version,
   - unpacks your disc into the `data` folder,
   - gets the levels ready,
   - builds the mod's new models from your own disc,
   - creates the **OpenRAC Commando** shortcut on your desktop.
5. Play from the desktop shortcut, or with **`Play OpenRAC Commando.bat`**.

If Windows says the program is unknown, choose **More info** and then **Run anyway**. The build is not signed.

**`Play without the mod.bat`** runs the original game with the mod turned off. It uses the same saves.

If you move the folder, run `Install.bat` again. It only remakes the shortcut.

## What is in this build

- **Hologram HUD.** A new vendor screen, weapon wheel and pause menu. You can switch back to the game's own HUD at any time in *Options → Commando Protocol*.
- **Weapon evolutions.** The Lancer keeps growing after its last level: **Mega**, **Ultra** and **Assault**. Each one changes how the weapon plays, and each has its own upgrade scene. The Chopper and the Blitz Gun have evolutions too.
- **Commando enemies.** Elite versions of the game's enemies, built from parts of other enemies, with their own attacks. Every attack has a warning and can be dodged.
- **Amalgams on Oozla.** Two new swamp enemies: the Mortar and the Fumigator.
- **A changed Oozla.** A locked Megacorp cache you will come back for, more swamp life, and the first weapon quest.
- **English and Spanish.**

## Known issues

This is an early test build. Expect bugs.

- Some new weapon and enemy models still show the original game model. The weapon or enemy works the same; only the look is missing. More models are added with every build.
- The Chopper's weapon quest on Oozla can be hard to finish.
- The game window title still says OpenRAC.
- Only the NTSC-U v1.01 disc works.
- Most of the testing so far is on the first two planets, Oozla and Maktar.

## Reporting a bug

Tell us what you were doing, on which planet, and send:

- `install_log.txt` from the install folder, for install problems;
- the newest `.log` file in the `data` folder (and anything in `data\crashes`), for game problems.

## How it works, and why there is nothing from the game here

Every new model in the mod starts from models that are on the game's disc. Those belong to their owners, so we do not ship them. Instead the download carries **recipes**: which model to take from your disc, which parts to add, where they go and how to repaint them. The installer follows those recipes on your PC, with your disc, and checks every model it builds. If a model cannot be built, the game simply shows its original model.

## Source code and licenses

- The game executable and the install tools are built from our fork of OpenRAC. `COMMIT.txt` in the download names the exact commit. OpenRAC's code is licensed as its repository states (GPL-3.0-or-later for the port); see the `licenses` folder.
- Fork: <https://github.com/mikedesigns101-cell/OpenRAC>
- The `licenses` folder also holds the licenses of Python, NumPy, Pillow and the other third-party parts.

*Ratchet & Clank* is a trademark of Sony Interactive Entertainment. This project is a fan work made for learning. Please support the official games.

## Thanks

To the OpenRAC team and community, whose work makes this possible.

# OpenRAC: Commando

**OpenRAC: Commando** is a standalone test build of [OpenRAC](https://github.com/OpenRAC/OpenRAC), the fan-made PC port of *Ratchet & Clank: Going Commando*, with our mod **RAC 2: Commando Protocol** built in.

It is an unofficial, non-commercial fan project. It is not affiliated with Insomniac Games, Sony Interactive Entertainment or the OpenRAC team.

> **This download contains nothing from any game.** You need your own legal copies of three discs. The app reads them and builds everything on your PC.

## What you need

- **Your own copies of three games, as ISO files, all NTSC-U (North America):**
  - *Ratchet & Clank: Going Commando*, version 1.01 (`SCUS-97268`). This is the game you play.
  - *Ratchet & Clank 3: Up Your Arsenal* (`SCUS-97353`).
  - *Ratchet: Deadlocked* (`SCUS-97465`).

  PAL and other versions do not work. The app checks each disc and tells you.
- **Windows 10 or 11**, 64-bit.
- **About 15 GB of free space,** besides your three ISO files.

## How to install

1. Download `OpenRAC-Commando_x.y.z_x64-setup.exe` from the newest build on the [Releases page](../../releases/latest) and run it.
2. Open **OpenRAC Commando** from the Start menu, set the game up with your Going Commando ISO, and choose the other two ISOs under **Your three discs**.
3. Press **Get ready and play**. The first time, the app checks your discs, unpacks what it needs, gets the levels ready and builds the mod's models. This takes about 20 to 45 minutes, depending on your computer.

If Windows says the program is unknown, choose **More info** and then **Run anyway**. The build is not signed by a publisher.

The app has a switch to turn the mod off and play the original game, and it **updates itself**: new builds arrive in *Settings → Updates*. It installs next to the OpenRAC Launcher and keeps its own settings and saves. If you had a version up to 0.2.16, the update asks you for the two new discs; your saved game, armour and camera settings are kept.

## What is in this build

- **Nine armour suits that Ratchet really wears,** collected piece by piece: bought at the new armour stands, won or found. Each gives bonuses when you wear its pieces.
- **Weapon evolutions.** Weapons keep growing after their last level: **Mega** and beyond. Each form changes how the weapon plays.
- **Gadgetron weapon forms.** A second line of four forms for the Lancer and for the Gravity Bomb.
- **A Deadlocked line** for the Lancer, with four forms of its own.
- **A new weapon wheel, vendor screen and pause menu,** drawn like the game. Other screen styles are in *Options → Commando Protocol*.
- **Weapon quests** to earn the evolved forms, and the **Megapedia** to look them up.
- **Megacorp contracts:** optional jobs on the planets.
- **Commando enemies.** Elite versions of the game's enemies, built from parts of other enemies, with their own attacks to learn.
- **Amalgams on Oozla.** Two new swamp enemies: the Mortar and the Fumigator.
- **Planet conditions** that change how you fight on some planets. You can turn them off.
- **English and Spanish** in the mod's own texts.

## Known issues

This is an early test build. Expect bugs.

- If the app cannot build one of the mod's weapon or enemy models, the game shows the original model for it. It works the same.
- The Pulse Rifle can shoot over short enemies.
- The game window title still says OpenRAC.
- Only the NTSC-U discs named above work. Only tested on one PC so far.

## Reporting a bug

Tell us what you were doing, on which planet, and send:

- the log from the app (the **Logs** tile on the game's page).

## How it works, and why there is nothing from the game here

Every new model in the mod starts from models that are on the games' discs. Those belong to their owners, so we do not ship them. Instead the download carries **recipes**: which model to take from your discs, which parts to add, where they go and how to repaint them. The installer follows those recipes on your PC, with your discs, and checks every model it builds. If a model cannot be built, the game simply shows its original model.

## Source code and licenses

- The game executable and the install tools are built from our fork of OpenRAC. The app is built from the `commando/launcher` branch of the fork. OpenRAC's code is licensed as its repository states (GPL-3.0-or-later for the port); see the `licenses` folder.
- Fork: <https://github.com/mikedesigns101-cell/OpenRAC>
- The `licenses` folder also holds the licenses of Python, NumPy, Pillow and the other third-party parts.

*Ratchet & Clank* is a trademark of Sony Interactive Entertainment. This project is a fan work made for learning. Please support the official games.

## Thanks

To the OpenRAC team and community, whose work makes this possible.

To Slim Cognito, for the [RAC2 Model Swap Framework](https://github.com/slimcognitohimself/slim-gc-model-swap-framework). Our model builder uses its parts code (MIT License, see the `licenses` folder) to bring in models from the player's own copies of Ratchet 3 and Deadlocked, and its approach shaped how we build the new armors.

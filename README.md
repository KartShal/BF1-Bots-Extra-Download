# BF1 Bots Extra

A free add-on for the **Battlefield 1 offline bot mod**. It adds a settings window with extra options for matches against bots. Made for fun.

**[Download BF1-Bots-Extra.zip](https://github.com/KartShal/BF1-Bots-Extra-Download/releases/latest)** (open "Assets" and click the zip, not "Source code")

This is a test release: tried on one computer, mostly on Sinai Desert, Conquest.

## What it does

- Unlimited reserve ammo, or grenades and gadgets that refill on a timer
- More tanks, planes and horses on Sinai Desert (Conquest)
- More elite kits, elite classes in the deploy screen, optional x2 elite armor
- Faster respawn, shorter or longer matches (score x0.5 / x2 / x3 / x5 or your own number)
- Short victory scene: the next match starts about 25 seconds sooner
- Weapon settings: magazine, rate of fire, reload, recoil, spread and more
- Own settings for each map and mode
- Elite bots and bot behaviour settings (both need the community AI patch `bf1_bot-Optimize` v0.5.21, not included)
- A menu window that fits your screen; drag its edges to resize it
- Menu languages: English, Russian, Spanish

Newer options (short victory scene in its final form, weather choice, fire mode, overheat, Infiltrator artillery, most bot behaviour settings) have not been tested in game yet.

## Read this first

- **Offline only.** Do not use it in official online matches, your account can be banned. Press "Remove mod" before you play online.
- **The game and the bot mod are not included.** This is only an add-on.
- The bot mod is not ours. On the test computer, Windows Defender flagged its `dinput8.dll` as a trojan (`Trojan:Win32/Ravartar!rfn`). We could not find out whether it is a false alarm. Installing it is your own decision.
- The bot mod keeps your EA email and password as plain text in `config.txt` in the game folder. Never send that file or your game folder to anyone. Use a separate password and turn on two-step verification.

## What you need

1. **Battlefield 1** for PC. Tested only on the Steam version from before the December 2026 update; the bot mod may not work after it.
2. **The offline bot mod BF1BOT 3779779 PRE-ALPHA v0.3**, installed and already working (the game folder has `BF1OFFLINE.exe`).
3. **Frosty Mod Manager 1.0.6.3** from the [official releases page](https://github.com/CadeEvs/FrostyToolsuite/releases). Just unpack it. Do not press "Launch" inside it.
4. **BF1-Bots-Extra.zip** from this page.
5. Windows administrator rights (asked when installing and removing).

## How to install

1. Download `BF1-Bots-Extra.zip`.
2. Right-click the zip, choose **Properties**, tick **Unblock** if you see it, press **OK**.
3. Extract it into a simple folder, for example `C:\BF1-Extra`.
4. Double-click **START.bat**. A settings window opens.
5. Choose the language (top right) and tick what you want. If a folder field is empty, press **...** and pick the game folder or the Frosty folder.
6. Press **Install**, click **Yes** in the Windows prompt and wait for **DONE**. The first time can take several minutes.
7. Press **PLAY**. Always start the game with this button.

Set the number of bots in the bot mod's settings, or type in the game chat: `!setbot 64`

After changing a tick, close the game and press **Install** again.

## How to update

1. Close the game and the settings window.
2. Download the new `BF1-Bots-Extra.zip` and extract it over the old folder. Your choices stay.
3. Open **START.bat** and press **Install** again.

## How to remove

Press **Remove mod** in the window, or run `UNINSTALL.bat`. Do not delete the `ModData` folder by hand.

## If something goes wrong

- Crash or freeze: untick options one by one and press **Install** again. Start with elite classes and elite kits, then Sinai vehicles, then ammo.
- Nothing changed: start the game with the **PLAY** button.
- To report a problem, [open an issue](https://github.com/KartShal/BF1-Bots-Extra-Download/issues): map, mode, what was ticked, when it broke. **Never attach `config.txt`.**

More details about every option are in `README_EN.txt` and `README_ES.txt` inside the zip.

## Credits

Made by KartShal together with [Claude](https://claude.com/claude-code), an AI by Anthropic. In-game testing by KartShal.

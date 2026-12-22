# BF1 Bots Extra

A free add-on for the **Battlefield 1 offline bot mod**. It adds a settings window with extra options for matches against bots. Made for fun.

**[Download BF1-Bots-Extra.zip](https://github.com/KartShal/BF1-Bots-Extra-Download/releases/latest)** (open "Assets" and click the zip, not "Source code")

This is a test release: tried on two computers, mostly on Sinai Desert, Conquest. It works with bot mod **v0.5.1**, **v0.5** and **v0.4** (game with the December 2026 update) and **v0.3** (game before it).

## What it does

- Unlimited reserve ammo, or grenades and gadgets that refill on a timer
- More tanks, planes and horses on Sinai Desert (Conquest)
- More elite kits, elite classes in the deploy screen, optional x2 elite armor
- New class: Juggernaut (off at first; its name shows only in the Russian game). It can take the weapons of the elite classes, two gadgets of your choice, melee weapons and perks
- Respawn speed x3, x5 or x10, for you and the bots alike
- Shorter or longer matches (score x0.5 / x2 / x3 / x5 or your own number)
- Short victory scene: the next match starts about 25 seconds sooner
- Weapon settings: magazine, rate of fire, reload, recoil, spread, two fire modes for every gun and more
- Vehicle settings: health, speed, weapons, abilities and plane handling
- Weather for the whole match: sun, overcast, rain, fog or storm
- Own settings for each map and mode
- **Smarter bots and elite bots** on v0.4 and v0.5 with the community AI patch (not included, [install steps below](#smarter-bots-and-elite-bots-v04-and-v05)), with its settings in our menu
- **Play with friends** (v0.4 and v0.5): one of you hosts, the others join by address. Tried with two players on v0.4
- **Dedicated server** (v0.5 with AI patch 0.8.0, v0.5.1 with 0.8.1): the bots run in a separate program with no window, so your game does not slow down. [Steps below](#dedicated-server-v05-and-v051)
- On v0.3: elite bots and bot behaviour settings with the AI patch v0.5.21
- A menu window that fits your screen; drag its edges to resize it
- Menu languages: English, Russian, Spanish

Not tested in game yet: playing with friends on v0.5, most settings of the v0.4 AI patch one by one, vehicle settings, respawn x5 and x10, weather choice, overheat, Infiltrator artillery, short victory scene in its final form, most bot behaviour settings. Not tested on bot mod v0.4 yet: grenade and gadget cooldown, the custom C96.

## Read this first

- **Bots alone or with friends by a direct address. Never on official EA servers**, your account can be banned. Press "Remove mod" before you play there.
- **The game and the bot mod are not included.** This is only an add-on.
- The bot mod is not ours. On the test computer, Windows Defender flagged the `dinput8.dll` of v0.3 as a trojan (`Trojan:Win32/Ravartar!rfn`). It did not flag the one of v0.4 on 14 December 2026; it flagged the one of v0.5 when unpacked on 20 December 2026 (`Trojan:Win32/Wacatac.B!ml`). We could not find out whether it is a false alarm. Installing it is your own decision.
- The bot mod keeps your EA email and password as plain text in `config.txt` in the game folder. Never send that file or your game folder to anyone. Use a separate password and turn on two-step verification.

## What you need

1. **Battlefield 1** for PC. Tested only on the Steam version.
2. **The offline bot mod**, installed and already working. One of these versions:
   - **v0.5.1**, **v0.5** or **v0.4** (BF1BOT 5161504 Alpha, the game folder has `bf1_no_drm.exe`): need the game **with** the December 2026 update. v0.5 and v0.5.1 only change the bot mod's `dinput8.dll`; saves of v0.4 do not carry over to v0.5, saves of v0.5 are kept in v0.5.1
   - **v0.3** (BF1BOT 3779779 PRE-ALPHA, the game folder has `BF1OFFLINE.exe`): needs the game **before** that update. Do not let Steam update it: Properties > Updates > only when I launch it

   The menu sees which version you have. If both are there, it starts v0.5/v0.4.
3. **BF1-Bots-Extra.zip** from this page.
4. Windows administrator rights (asked when installing and removing).

You do not need to download Frosty Mod Manager: since v1.8 the files the installer needs are inside the zip.

## How to install

1. Download `BF1-Bots-Extra.zip`.
2. Right-click the zip, choose **Properties**, tick **Unblock** if you see it, press **OK**.
3. Extract it into a simple folder, for example `C:\BF1-Extra`.
4. Double-click **START.bat**. A settings window opens.
5. Choose the language (top right) and tick what you want. If the game folder is empty, press **...** and pick it.
6. Press **Install**, click **Yes** in the Windows prompt and wait for **DONE**. The first time, and the first time after a game update, takes a couple of minutes; later it is much faster.
7. Press **PLAY**. Always start the game with this button.

Set the number of bots in the bot mod's settings (or, with the AI patch, in "AI patch settings"), or type in the game chat: `!setbot 64`

After changing a tick, close the game and press **Install** again. Respawn speed, score and weather need no Install, just press **PLAY**. After a game update always press **Install** again.

## Smarter bots and elite bots (v0.4 and v0.5)

This needs the community patch [BF1BOT AI Patch](https://github.com/moom1zzziii-glitch/bf1_bot-Optimize) by moom1zzziii-glitch (MIT license). It is not ours. Each bot mod needs its own patch version:

- bot mod **v0.4**: patch **0.7.9**
- bot mod **v0.5**: patch **0.8.0** (0.7.9 does not work with v0.5)
- bot mod **v0.5.1**: patch **0.8.1** (0.8.0 does not know v0.5.1)

On 22 December 2026 the author's releases page had only 0.7.9. **Test builds** of the other two, with the patch's MIT license and checksums, are on our pages: 0.8.1 in [v2.5](https://github.com/KartShal/BF1-Bots-Extra-Download/releases/tag/v2.5), 0.8.0 in [v2.4](https://github.com/KartShal/BF1-Bots-Extra-Download/releases/tag/v2.4). **They are not official.** We built 0.8.0 ourselves from the author's source. 0.8.1 is a development build that we did not make: its source is not published; we compared its files with 0.8.0 and found only the support of v0.5.1 and repairs. Tried on one or two computers only: the bots, elite bots and our mods work. Please tell us in the Issues how it works for you (not the patch's author), and use the author's own release as soon as there is one. Next to each build is `BF1BOT-AI-Patch-v<version>-console-RU-EN.zip`: the patch's console in English and Russian (install the patch from its own zip, then open `CONSOLE.bat` from the console zip's folder).

**If you had our 0.8.0 and install 0.8.1:** first rename `dinput8.dll` to `dinput8.dll.old` in the folders `BF1BOT_Alpha_Solo`, `BF1BOT_Alpha_Server` and `BF1BOT_Alpha_Client` inside the game folder (those you have), otherwise 0.8.1 stops with an error. Do not rename the `dinput8.dll` in the game folder itself: that one is the bot mod.

1. Close the game. Download the patch of the right version: 0.7.9 from [the patch's releases](https://github.com/moom1zzziii-glitch/bf1_bot-Optimize/releases), 0.8.1 (`BF1BOT-AI-Patch-v0.8.1-win-x64-development.zip`) or 0.8.0 from our pages above.
2. Extract the whole zip into a new folder in **Downloads** or on the **Desktop**.
3. Double-click `一键安装.bat` ("one-click install"). Its window is in Chinese. It normally runs by itself; if it asks something, press Enter. If it says it has no permission, right-click the file and choose **Run as administrator**. Close the patch's console if it opens.
4. Open our **START.bat**. The tick **AI patch for bots** is now shown and on. **Not shown?** Then the patch is not installed in this game folder: its version does not match the bot mod, `一键安装.bat` was not run or stopped with an error, the antivirus removed a file from `BF1BOT_Alpha_Solo`, or the menu points to another game folder.
5. Press **AI patch settings...** at the top: number of bots, elite bots (classes, how many per team), with patch 0.8.0 elite classes for you too, accuracy, medics and support, damage, bans, vehicles, behaviour. Settings the patch does not support for your bot mod are grey. If the window asks for the patch folder, pick the one you ran `一键安装.bat` from. Press **Save**, then **PLAY**.

Elite bots use the kits of the map, no extra mods are needed. Known problem of patch 0.8.1: after leaving a match to the main menu the next match can have no bots; restart the game before the next match. To remove the patch, run its `一键卸载还原.bat`. The patch has no bot speech. At every save it keeps a copy of its settings, with your EA email and password, in its folder: do not share that folder.

## Play with friends (v0.4 and v0.5)

Tried with two players on v0.4 over Tailscale; not yet on v0.5. No server is set up, the bot mod does it itself.

- Every player needs their own bought Battlefield 1 of the same version, the same bot mod version and this add-on with the same ticks, weapon and vehicle settings (the window shows the name of the mod set, it must match).
- Host: **Play with friends...** at the bottom of the menu, copy your address, **Start as host**, enter a map as usual.
- Friend: **Play with friends...**, type the address, **Connect**, after the host is in the map.
- Use your home network or a virtual one (Radmin VPN, ZeroTier, Tailscale). Do not open a port on your router: the bot mod is a closed program that Windows Defender has flagged.
- The AI patch does not work in this mode.
- If your friend sees a black screen and a long loading, the host opens **Play with friends...**: the menu shows whether Windows Firewall blocks the game and gives the fix commands.

## Dedicated server (v0.5 and v0.5.1)

Tried on one computer: the server starts and you can join it from the same computer. Not tested yet: friends on the dedicated server, and whether every mod of this add-on is on the server.

- Not tried yet with v0.5.1 and patch 0.8.1.
- Install the AI patch for your bot mod (see above), open **Play with friends...**: the card **Dedicated server** is shown.
- Press **Start server** (it takes up to a minute), then **Join my own server**. Friends press **Connect** with your address as usual.
- **Server panel** opens the server's page in the browser (http://127.0.0.1:10721).
- Start the server from our menu, not from the patch's console: there, patch 0.8.0 refuses its own client when mods are on ("Please launch the game from your distribution platform" and EA App opens). Our menu works around it.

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

## Source code

All of the project (tools, notes, history) is open: **[BF1-Bots-Extra-Source](https://github.com/KartShal/BF1-Bots-Extra-Source)**. Our own code is under the MIT license. Fork it and continue it in your own way, no need to ask.

## Credits

Made by KartShal together with [Claude](https://claude.com/claude-code), an AI by Anthropic. In-game testing by KartShal.

The zip includes 11 unchanged files of [Frosty Toolsuite](https://github.com/CadeEvs/FrostyToolsuite) 1.0.6.3 by CadeEvs and contributors, under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).

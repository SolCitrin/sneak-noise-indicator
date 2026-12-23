# Noise and Light Level Indicators

## Description
Sneaking in Skyrim is guesswork. Did that step make a noise? Is running in boots too loud? Did the guard hear the bow? Is this shadow dark enough? It's all vibes.

Noise and Light Level Indicators puts two small meters beside your crosshair while you sneak: one for noise, one for light. They show exactly what the game itself works out.

**New in 1.1.0:** a light meter, right next to the noise meter, so you can see how well the dark hides you. I'm sorry it took me so long to get this one out. Thank you for waiting. Support for Skyrim 1.5.97 is planned.

The mod has a new name too: it was called Sneak Noise Indicator. Its files and its page in the Mod Configuration menu still carry the old name.

**Noise:** the more of its nine steps light up, the louder you are. It counts how fast you move, the weight of your armour, Muffle and other effects, and loud actions like a weapon swing, a spell or a bow shot.

**Light:** the longer and warmer the bar, the more light falls on you. Blue is dark, warm yellow is bright. Use one meter or both.

They show only while you sneak, and hide in menus, conversations and loading screens.

See Installation instructions below for how to set it up.

**Download:** the zip on this repository's Releases page. This repository holds the downloads and the bug reports; the source code is not public.

## Who is this for
Players who sneak a lot and want to know how loud and how visible they really are, without guessing or testing it on the town guard. I don't like when games hide information and tell you "that's totally how it works, trust us bro."

I made it for my own stealth archer in LoreRim, where the sneak settings are not the ones the game shipped with. The meters read the game's live numbers, so they show what your own setup does. It works in vanilla just as well though.

## Main features
- **A noise meter:** nine steps from quiet (pale) to near (amber) to loud (red). Each step is about one and a half times as loud as the one before.
- **A light meter:** how much light falls on you where you stand, from deep blue (dark) to warm yellow (bright). It sits just outside the noise meter. While you move, a dark part on top shows how much easier moving makes you to see. Invisible? Then only an empty outline is left.
- **The game's own sums:** moving, running, armour weight, Muffle and similar effects, and actions such as swinging, casting and shooting. A loud action keeps its steps lit for as long as the game counts it, which it turns out is shockingly long at times.
- **Rain sign:** with Dynamic Weather and Time Based Detection installed, a small cloud shows while rain makes you harder to hear, and the noise meter takes it into account.
- **Two shapes:** arcs or flat bars, turned to any side of the crosshair. Left of the crosshair by default.
- **Settings in the game:** each meter has its own switch and opacity. Shape, rotation, size and position apply to both. All in the Mod Configuration menu, with a live preview. Changes are kept for every save.
- **Out of the way:** shows only while sneaking. Hidden in menus, conversations, loading screens and while the HUD is off.
- **Prisma UI or Magelight UI:** works with either one. I use Prisma primarily.
- **Bug report:** one button packs the logs into one .zip for you to send.
- **Small footprint:** one light plugin (ESL) that holds only the settings page. No changes to the game's code, nothing in the world.

## Good to know about light
The game's idea of light is not always what your eyes tell you. In vanilla Skyrim, the shade of a house at noon can hide you better than the open street at midnight. That is not a bug in the meter: it shows the number the game uses.

## Requirements
- Skyrim 1.6.1170 or 1.7.104 (the newest Steam version). Tested on both. Not for Skyrim 1.5.97 yet, and not for Skyrim VR.
- SKSE64 (Skyrim Script Extender) for your game version. Tested with 2.2.6 on 1.6.1170.
- Address Library for SKSE Plugins (All in One). Tested with version 11.
- Prisma UI - Next-Gen Web UI Framework or Magelight UI 1.10.0 or newer. Tested with Prisma UI 1.4.1 and Magelight UI 1.11.0.
- SkyUI for the settings page. Without it the meters still work; change the settings in SneakNoiseIndicator.ini instead.

## Recommended Companion Mods
Sneaking by light works much better in LoreRim than in the plain game. These two mods are part of the reason, together with LoreRim's own stealth rules. Each also works on its own.
- **Lux:** takes out most of the light that comes from nowhere in dungeons and houses. Dungeons get darker for enemies too, and what lights you up is mostly a real flame, lamp or opening.
- **Dynamic Weather and Time Based Detection:** outdoors at night, light gives you away only half as much, and rain makes enemies hear you worse (the meter's rain sign shows when). It works right away. Leave its night slider "Ambient Detection Rate Multiplier" alone: in its own menu that slider changes the wrong setting. If you add its Settings Loader, set the slider to 50.

## Compatibility
- **Dynamic Weather and Time Based Detection** - With it installed, the noise meter follows its rain changes and the rain sign shows while it lowers enemy hearing. Without it, rain changes nothing and no cloud shows. Tested with 2.1.4 in LoreRim.
- **Mods that change sneak settings** (Requiem, LoreRim and others) - The meters read the game's live settings, so their changes show up on them. Tested in LoreRim.
- **Prisma UI and Magelight UI** - Prisma UI is used first. With only Magelight UI installed, it uses that; the ini can switch the order (iUIMod).

## Installation instructions
1. Install the requirements above first.
2. Install this mod with your mod manager and enable SneakNoiseIndicator.esp.
3. Sneak. The meters show left of the crosshair.
4. Change their look, or switch one off, in the Mod Configuration menu, under Sneak Noise Indicator.

Updating from 1.0.0: install 1.1.0 in place of it. Your settings are kept.

Settings you change in the game are kept in Documents\My Games\Skyrim Special Edition\SKSE\SneakNoiseIndicator_Settings.ini and apply to every save. Delete that file to go back to the defaults.

Taking a picture of the meters: the game's own Print Screen key leaves them out. Win+Alt+Print Screen (Windows) gets them in.

Tested with Mod Organizer 2. Not tested with Vortex.

Installing by hand: copy everything in the archive except README.txt into your Skyrim "Data" folder, then enable SneakNoiseIndicator.esp.

Safe to add mid-playthrough.

## Known issue
**On some PCs the mod switches itself off.** This happens when your Windows user name, or the path to your Documents folder, has letters that your PC's language setting doesn't cover: for example a Russian, Polish or Chinese name on an English Windows. SKSE may then say at the start that a DLL plugin has failed to load correctly, and no meter ever shows. Version 1.0.0 has this problem too. The next version will fix it.

Until then, a Windows setting gets around it (Windows 10 and 11):
1. Press Win+R, type intl.cpl and press Enter. The Region window opens.
2. Open the Administrative tab and click "Change system locale...".
3. Tick "Beta: Use Unicode UTF-8 for worldwide language support" and click OK.
4. Restart Windows.

This setting is for the whole PC, not only for Skyrim, and some older programs can show wrong letters with it. To switch it back, untick the box in the same place and restart again.

## Bug reports
1. In the Mod Configuration menu, open Sneak Noise Indicator, page Help.
2. **Create bug report** packs everything needed into one .zip and shows it in Windows Explorer behind the game (Alt+Tab).
3. **Report on GitHub**, on the same page, opens a new issue here: fill in the form and drag the .zip into it.

Your Windows user name and your character's name are taken out of the report before it is made.

## Licence
Patches, translations and add-ons welcome: credit SolCitrin. Mod lists and mod packs may include it. Please don't re-upload the mod itself without asking me first. Never sell it.

## Shout outs
- StarkMP, for Prisma UI.
- Severause, for Magelight UI.
- Zzyxz, for the MIT CommonLibSSE-NG, and Ryan-rsm-McKenzie, for the original CommonLibSSE.
- The author of Dynamic Weather and Time Based Detection. No code was used; the rain sign reads its setting.
- The SKSE team and the SkyUI team.

## User appreciation
- Goodwick - suggested a light meter (1.1.0).
- WallRockTree - suggested settings without an esp, and asked good questions about other stealth mods.

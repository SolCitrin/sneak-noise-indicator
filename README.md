# Sneak Noise Indicator

## Description
Sneaking in Skyrim is guesswork. Did that step make a noise? Is running in boots too loud? Did the guard hear the bow? It's all vibes.

Sneak Noise Indicator puts a small meter beside your crosshair while you sneak. The more of its nine steps light up, the louder you are. It shows exactly what the game itself works out: how fast you move, the weight of your armour, Muffle and other effects, and loud actions like a weapon swing, a spell or a bow shot.

It shows only while you sneak, and hides in menus, conversations and loading screens.

See Installation instructions below for how to set it up.

**Download:** the zip on this repository's Releases page. This repository holds the downloads and the bug reports; the source code is not public.

## Who is this for
Players who sneak a lot and want to know how loud they really are, without guessing or testing it on the town guard. I don't like when games hide information and tell you "that's totally how it works, trust us bro." 

I made it for my own stealth archer in LoreRim, where the sneak settings are not the ones the game shipped with. The meter reads the game's live numbers, so it shows what your own setup does. It works in vanilla just as well though.

## Main features
- **A noise meter:** nine steps from quiet (pale) to near (amber) to loud (red). Each step is about one and a half times as loud as the one before.
- **The game's own sums:** moving, running, armour weight, Muffle and similar effects, and actions such as swinging, casting and shooting. A loud action keeps its steps lit for as long as the game counts it, which it turns out is shockingly long at times.
- **Rain sign:** with Dynamic Weather and Time Based Detection installed, a small cloud shows while rain makes you harder to hear, and the meter takes it into account. 
- **Two shapes:** an arc or a flat bar, turned to any side of the crosshair. Left of the crosshair by default.
- **Settings in the game:** shape, rotation, size, opacity and position, all in the Mod Configuration menu, with a live preview. Changes are kept for every save.
- **Out of the way:** shows only while sneaking. Hidden in menus, conversations, loading screens and while the HUD is off.
- **Prisma UI or Magelight UI:** works with either one. I use Prisma primarily.
- **Bug report:** one button packs the logs into one .zip for you to send.
- **Light:** one light plugin (ESL) that holds only the settings page. No changes to the game's code, nothing in the world.

## Requirements
- Skyrim 1.6.1170 or 1.7.104 (the newest Steam version). Tested on 1.6.1170 only. Not for Skyrim SE 1.5.97 or Skyrim VR.
- SKSE64 (Skyrim Script Extender) for your game version. Tested with 2.2.6.
- Address Library for SKSE Plugins (All in One). Tested with version 11.
- Prisma UI - Next-Gen Web UI Framework or Magelight UI 1.10.0 or newer. Tested with Prisma UI 1.4.1 and Magelight UI 1.11.0.
- SkyUI for the settings page. Without it the meter still works; change the settings in SneakNoiseIndicator.ini instead.

## Recommended Companion Mods
- **Dynamic Weather and Time Based Detection:** makes rain lower how well enemies hear you, and turns on the rain sign of this mod.

## Compatibility
- **Dynamic Weather and Time Based Detection** - With it installed, the meter follows its rain changes and the rain sign shows while it lowers enemy hearing. Without it, rain changes nothing and no cloud shows. Tested with 2.1.4 in LoreRim.
- **Mods that change sneak noise settings** (Requiem, LoreRim and others) - The meter reads the game's live settings, so their changes show up on it. Tested in LoreRim.
- **Prisma UI and Magelight UI** - Prisma UI is used first. With only Magelight UI installed, it uses that; the ini can switch the order (iUIMod).

## Installation instructions
1. Install the requirements above first.
2. Install this mod with your mod manager and enable SneakNoiseIndicator.esp.
3. Sneak. The meter shows left of the crosshair.
4. Change its look in the Mod Configuration menu, under Sneak Noise Indicator.

Settings you change in the game are kept in Documents\My Games\Skyrim Special Edition\SKSE\SneakNoiseIndicator_Settings.ini and apply to every save. Delete that file to go back to the defaults.

Tested with Mod Organizer 2. Not tested with Vortex.

Installing by hand: copy everything in the archive except README.txt into your Skyrim "Data" folder, then enable SneakNoiseIndicator.esp.

Safe to add mid-playthrough.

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
Nobody yet. Report a bug or suggest a feature, and your name goes here.

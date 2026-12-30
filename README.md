# Sneak Noise and Light Indicators

## Description
Sneaking in Skyrim is guesswork. Did that step make a noise? Is running in boots too loud? Did the guard hear the bow? Is this shadow dark enough? It's all vibes.

Sneak Noise and Light Indicators puts two small meters beside your crosshair while you sneak: one for noise, one for light. They show exactly what the game itself works out.

**New in 1.5.0:** a meter editor. Give each meter its own place, size, shape and colours with the mouse, over a still picture of your game. It needs Prisma UI - Next-Gen Web UI Framework or Magelight UI. Without either, the simple settings stay as they are.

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
- **A light meter:** how much light falls on you where you stand, from deep blue (dark) to warm yellow (bright). It sits just outside the noise meter, unless you move it in the editor. While you move, a dark part on top shows how much easier moving makes you to see. Invisible? Then only an empty outline is left.
- **The game's own sums:** moving, running, armour weight, Muffle and similar effects, and actions such as swinging, casting and shooting. A loud action keeps its steps lit for as long as the game counts it, which it turns out is shockingly long at times.
- **Rain sign:** with Dynamic Weather and Time Based Detection installed, a small cloud shows while rain makes you harder to hear, and the noise meter takes it into account.
- **Two shapes:** arcs or flat bars, turned to any side of the crosshair. Left of the crosshair by default.
- **Settings in the game:** each meter has its own switch and opacity. Shape, rotation, size and position apply to both. All in the Mod Configuration menu or in SKSE Menu Framework, with a live preview. Changes are kept for every save. Both menus change the same settings, so use whichever you like. The meters themselves are the same either way.
- **A meter editor:** on the settings page "Advanced Customization", switch it on and press "Open the meter editor". Move, resize, turn and colour each meter with the mouse, or start from a ready-made look, one of them a ring around a mini-map. The game stands still while it is open. Switch it off and the simple settings count again; what you made is kept. Opacity stays on the settings page. Needs Prisma UI - Next-Gen Web UI Framework or Magelight UI.
- **Out of the way:** shows only while sneaking. Hidden in menus, conversations, loading screens and while the HUD is off.
- **Prisma UI, Magelight UI or neither:** without a UI mod, Skyrim's own UI (Flash) draws the meters. "Drawn by" on the settings page shows which one is at work and lets you pick another. I use Prisma primarily.
- **Bug report:** one button packs the logs into one .zip for you to send.
- **Small footprint:** one light plugin (ESL) that holds only the Mod Configuration menu page. With SKSE Menu Framework you don't need it. No changes to the game's code, nothing in the world.

## Good to know about light
The game's idea of light is not always what your eyes tell you. In vanilla Skyrim, the shade of a house at noon can hide you better than the open street at midnight. That is not a bug in the meter: it shows the number the game uses.

## Requirements
- Skyrim 1.5.97, 1.6.1170 or 1.7.104 (the newest Steam version). Tested on all three; 1.5.97 only by script, in a small setup. Not for Skyrim VR.
- SKSE64 (Skyrim Script Extender) for your game version. Tested with 2.0.20 on 1.5.97, 2.2.6 on 1.6.1170 and 2.3.1 on 1.7.104.
- Address Library for SKSE Plugins (All in One). Tested with versions 11 and 13.
- Optional: Prisma UI - Next-Gen Web UI Framework, or Magelight UI 1.10.0 or newer. Without either, Skyrim's own UI draws the meters, but there is no meter editor. Tested with Prisma UI 1.4.1 on 1.6.1170, Prisma UI 1.5.1 on 1.5.97 and 1.7.104, and Magelight UI 1.11.0 (not on 1.5.97).
- Optional: SkyUI or SKSE Menu Framework, for the settings page. Without either the meters still work; change the settings in SneakNoiseIndicator.ini instead.

## Recommended Companion Mods
Sneaking by light works much better in LoreRim than in the plain game. These two mods are part of the reason, together with LoreRim's own stealth rules. Each also works on its own.
- **Lux:** takes out most of the light that comes from nowhere in dungeons and houses. Dungeons get darker for enemies too, and what lights you up is mostly a real flame, lamp or opening.
- **Dynamic Weather and Time Based Detection:** outdoors at night, light gives you away only half as much, and rain makes enemies hear you worse (the meter's rain sign shows when). It works right away. Leave its night slider "Ambient Detection Rate Multiplier" alone: in its own menu that slider changes the wrong setting. If you add its Settings Loader, set the slider to 50.

## Compatibility
- **Dynamic Weather and Time Based Detection** - With it installed, the noise meter follows its rain changes and the rain sign shows while it lowers enemy hearing. Without it, rain changes nothing and no cloud shows. Tested with 2.1.4 in LoreRim.
- **SKSE Menu Framework** - Adds a settings page for this mod to its window. The plugin file is then optional. Tested with 3.18 and 3.24, but not on Skyrim 1.5.97.
- **Baked Goods - Skyrim Engine Fixes** - It repairs how the game counts the noise of loud actions. The noise meter sees that repair and follows it. Tested with 1.9.4. On Skyrim 1.5.97 the meter can't see the repair, so swings, spells and shots may show differently from what the game counts.
- **Mods that change sneak settings** (Requiem, LoreRim and others) - The meters read the game's live settings, so their changes show up on them. Tested in LoreRim.
- **Prisma UI and Magelight UI** - Prisma UI is used first, then Magelight UI, then Skyrim's own UI. "Drawn by" on the settings page changes that; it works after you restart the game. Some mods bring Magelight UI along (SeverActions 4.9.3, for example), so you may have it without knowing.
- **Screens that are not 16:9** - The Flash meter was tried in the game on a 16:9 screen only. If it sits in the wrong place on yours, move it on the settings page and tell me.

## Known issues
- With the Flash meter, a reskin made of changed arc.css and arc.js files doesn't show. Those two files are only used with Prisma UI and Magelight UI.
- On Skyrim 1.5.97 the noise meter can't see the repair in Baked Goods - Skyrim Engine Fixes (see Compatibility).
- The meter editor needs Prisma UI or Magelight UI. With the Flash meter you have the simple settings only.
- The meter editor is made for the mouse. It was not tested with a controller.
- The picture behind the editor can miss things that other mods draw over the screen, such as a mini-map in the first seconds in a new place. Close the editor and open it again for a new picture.
- The "Mini-map ring" look was fitted around one mini-map on a 1920 x 1080 screen. Around another map you may have to move or resize it.
- A reskin with its own older arc.js ignores what you made in the editor.

## Installation instructions
1. Install the requirements above first.
2. Install this mod with your mod manager. The installer asks which settings page you want:
   - **Mod Configuration menu (SkyUI):** installs SneakNoiseIndicator.esp too. Enable it.
   - **SKSE Menu Framework only:** no .esp. Needs SKSE Menu Framework.
3. Sneak. The meters show left of the crosshair.
4. To move the meters, change their look or switch one off, open the settings page. Under "Shape and place" you can turn, resize and move them.
5. For more, open the page "Advanced Customization", switch it on and press "Open the meter editor". It needs Prisma UI - Next-Gen Web UI Framework or Magelight UI. Every change is saved. Esc closes it.
   - With SkyUI: press Escape, choose Mod Configuration, then Sneak Noise and Light Indicators.
   - With SKSE Menu Framework: open its window, then Sneak Noise and Light Indicators.

Updating from an older version: install 1.5.0 in place of it. Your settings are kept. Its files are still called SneakNoiseIndicator.

Settings you change in the game are kept in Documents\My Games\Skyrim Special Edition\SKSE\SneakNoiseIndicator_Settings.ini and apply to every save. Delete that file to go back to the defaults.

What you make in the meter editor is kept in SneakNoiseIndicator_Look.json in the same folder.

Taking a picture of the meters: with Prisma UI or Magelight UI, the game's own Print Screen key leaves them out. Win+Alt+Print Screen (Windows) gets them in.

Tested with Mod Organizer 2. Not tested with Vortex.

Installing by hand: copy what is inside the archive's "Main" folder into your Skyrim "Data" folder. For the page in the Mod Configuration menu, do the same with "Menu plugin" and enable SneakNoiseIndicator.esp.

Safe to add mid-playthrough.

## Bug reports
1. Open Sneak Noise and Light Indicators, page Help, in the Mod Configuration menu or in SKSE Menu Framework.
2. **Create bug report** packs everything needed into one .zip and shows it in Windows Explorer behind the game (Alt+Tab).
3. **Report on GitHub**, on the same page, opens a new issue here: fill in the form and drag the .zip into it.

Your Windows user name, your PC's name and your characters' names are taken out of the report before it is made. No script catches everything, so have a quick look inside before you post it. It also lists your mods and your PC's hardware.

**Bug reports from 1.0.0, 1.1.0 and 1.2.0** can still hold the name of another of your characters, your PC's name or, in rare cases, your Windows user name. If you posted one, delete that .zip and make a new one with the newest version.

## Licence
Patches, translations, add-ons and reskins welcome: credit SolCitrin and list this mod as required. A reskin may include changed copies of arc.css and arc.js, no other files of this mod. Mod lists and mod packs may include it. Please don't re-upload the mod itself without asking me first. Never sell it.

## Shout outs
- StarkMP, for Prisma UI.
- Severause, for Magelight UI.
- Zzyxz, for the MIT CommonLibSSE-NG, and Ryan-rsm-McKenzie, for the original CommonLibSSE.
- The author of Dynamic Weather and Time Based Detection. No code was used; the rain sign reads its setting.
- The author of SKSE Menu Framework. No code was used.
- The SKSE team and the SkyUI team.

## User appreciation
- Goodwick - suggested a light meter (1.1.0).
- WallRockTree - suggested settings without an esp (1.2.0), the installer and the mod's new name (1.2.1), and asked good questions about other stealth mods, and general useful advice.
- elowenn and mct2155 - asked for Skyrim 1.5.97 (1.3.0).
- Sorlomon - asked for a version that needs no UI mod (1.4.0).
- Goodwick and jimspaz21 - asked for more looks (1.5.0).
- brianadragon - asked for meters around a mini-map (1.5.0).

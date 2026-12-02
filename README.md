<p align="center"><img src="launcher/assets/header.png" alt="In Memory of Monolith Productions - Shogo: Mobile Armor Division" width="640"></p>

# Shogo VR

**Play Shogo: Mobile Armor Division (1998) in a PC VR headset.**

**Shogo VR** is an **unofficial VR mod** for Shogo : Mobile Armor Division, it is a mod unaffiliated with Monolith Productions or any of its affiliates and subsidiaries. 

**It's free**, and you need your own copy of the game.



https://youtu.be/d2rjNoYvyQU



> **THIS MOD IS NOT MADE BY OR SUPPORTED BY Monolith Productions, or any of its affiliates and subsidiaries.**

**Created by:** *[Brandon Withington] — [brandon.f.withington@gmail.com]*

<p align="center"><img src="launcher/assets/banner.jpg" alt="Shogo VR" width="640"></p>

## Features

- **True stereo 3D** with 6DoF head tracking, and a world scale calibrated for on foot and in a mech.

- **Motion controllers:** aim with your hand, two-handed aiming, snap or smooth turning, left-handed mode, transforming your mech, and easier ladders. Supports Meta Quest/Rift, Valve Index, HTC Vive and Windows Mixed Reality controllers.

- **A sharp HUD** on its own floating panel, with menus, cutscenes and loading screens on a floating screen.

- **Your body** when you look down, Sanjuro or your mech, animated as you move.
   
- **Left handed mode**
  
- **Proper VR hands with multiple poses** Including open hand, finger point, finger trigger pull, fist, and the OK hand signal.
  
- **Two handed weapons** all weapons except for the akimbo pistols can be two-handed. _Hand positioning on your secondary hand is still WIP and a little wonky at the moment._
  
- **Haptic feedback & recoil simulation**
  
- **Easy to use VR weapon wheel** to help you swap weapons in the heat of combat!

- **Picture quality:** frames go straight from the game's renderer to the headset, so your monitor doesn't limit them. On top of that come sharpening, upscaling and an optional comfort vignette.

- **A left-eye window** on the desktop, for recording and streaming.

- **An outside the game VR settings and rebindable button mapping menu**

  <p align="center"><img src="launcher/assets/settings_menu.png" alt="Shogo VR" width="640"></p>

  - **Note :** Your VR settings are also available in-game under *Options → vr settings*. Changes apply while you play.

  - Your button rebinding can be done from the launcher in its own tab as seen below : 

    <p align="center"><img src="launcher/assets/rebind_menu.png" alt="Shogo VR" width="640"></p>


* Configurable picture quality settings

  <p align="center"><img src="launcher/assets/picture_settings.png" alt="Shogo VR" width="640"></p>

## Requirements

- Your own copy of **Shogo: Mobile Armor Division v2.2** ([Steam](https://store.steampowered.com/) or [GOG](https://www.gog.com/)).
- A **PC VR** headset with SteamVR, and SteamVR set as the OpenXR runtime (*SteamVR → Settings → OpenXR → Set SteamVR as OpenXR Runtime*).
  - *(At the moment I have currently only tested this with SteamVR + OpenXR)*
  - *If you are playing with a Quest 3 or Quest 2 I heavily recommend playing through via Steamlink or a wired connection, at the moment using **Virtual Desktop** causes the whole game to render **upside down**.*
  
- Shogo running in a window. With dgVoodoo 2, set *Appearance* to *Windowed*; the mod takes care of the window's size.

## Install and play

SHOGO VR - installing by hand

1. Copy the ShogoVR folder from my latest GitHub release into your Shogo folder - the one
   with Client.exe in it (for example ...\GOG Galaxy\Games\Shogo - Mobile
   Armor Division, or ...\steamapps\common\Shogo Mobile Armor Division).
   
   It should look something like this : 
<img width="970" height="780" alt="image" src="https://github.com/user-attachments/assets/4335049e-ad6d-420d-9cae-a86d34458738" />

Inside the folder, you should have ShogoVR.exe and ShogoVRBridge.exe

<img width="696" height="525" alt="image" src="https://github.com/user-attachments/assets/a3d92d44-b62f-4bb8-84c1-d5fcbd36400f" />


ShogoVR.exe is now only a settings window. It no longer starts the game. 

**you'll start Shogo the normal way with your Shogo.exe file, with `-rez ShogoVR` added to Shogo's launcher's Advanced command-line**

   
2. Open Shogo's own launcher (Shogo.exe), click Advanced..., put
   -rez ShogoVR in the Command-Line box, tick "Always specify these
   command-line parameters" and click OK.
   
<img width="1589" height="965" alt="image" src="https://github.com/user-attachments/assets/575ad459-335b-4c55-a03b-c0db0cf329c9" />

3. Make sure you have SteamVR on and have connected your headset via Steamlink or via wired connection. 


4. Start Shogo from the normal launcher 
<img width="434" height="382" alt="image" src="https://github.com/user-attachments/assets/f63ac04c-2046-4d6f-82ea-ca1dcea4fcaa" />

5. Enjoy Shogo in VR :)

**Important Note : Do NOT run ShogoVRBridge.exe manually, or manually close it when you're finished with your play session. ShogoVR.exe manages ShogoVRBridge automatically so that you don't have to!**

Duplicate windows of ShogoVRBridge will lead to unintended weird interactions and glitches. Closing ShogoVRBridge while actively playing ShogoVR will also cause unintended glitches and return the game back to flat mode.

**To uninstall**, obliterate the shogoVR folder and it's gone.

The installer and launcher aren't code-signed. If Windows shows "Windows protected your PC", choose *More info → Run anyway*.

## Controls (Touch layout; others are similar)

| Action | Button | Action | Button |
|---|---|---|---|
| Aim | right hand | Fire | right trigger |
| Move | left stick | Turn / change weapon | right stick |
| Jump | A | Crouch | B (hold) |
| Transform (mech) | tap B | Next weapon | right grip |
| Menu | left menu button | Mission log | X |
| Weapon list | Y or left grip | recenter | left stick click |

- **Left-handed mode** mirrors all of this.
- **Two-handed aiming:** hold your other hand in front of the gun, along the barrel.
- **Ladders:** stick forward climbs up, back climbs down.
- **Transforming** presses the key bound to *Vehicle mode toggle* (*Options → Keyboard*), so that action needs a key.
- **Remapping:** buttons can be changed in the launcher's own dedicated remapping page as seen below : 
  <p align="center"><img src="launcher/assets/rebind_menu.png" alt="Shogo VR" width="640"></p>

## Image Quality Inside of Your Headset

Personally I have found these settings to produce a very clear image inside of the headsets that I have tested with. That said I do not have perfect eyesight; your standards for a clear image may differ from mine. You can adjust these values if you wish. 
<p align="center"><img src="launcher/assets/picture_settings.png" alt="Shogo VR" width="640"></p>

A note on this page : 

- "Video memory dgVoodoo" : the mod sets dgVoodoo's emulated video memory to 2 GB, because its 256 MB default makes textures blurrier the longer you play. Your original `dgVoodoo.conf` is kept as `dgVoodoo.conf.shogovr-backup`. 2gb seems to be a good sweet spot, any higher may introduce some instability but you are welcome to try it.

## Troubleshooting

Your new `ShogoVR` folder holds four logs, each rewritten every run. Please attach them to bug reports:

- `ShogoVR_launch.log`: what the launcher did.
- `ShogoVRBridge.log`: window, focus, capture and settings.
- `ShogoVR_game.log`: player mode, camera FOV, zoom, resolution and renderer events.
- `ShogoVR_crash` : a crash dump file


If you find that you are disconnected from your (Sanjuro's body) press the left thumbstick down, that is your default recenter button. You can rebind it in the settings menu
<img width="933" height="638" alt="image" src="https://github.com/user-attachments/assets/c1d9c73e-4151-493c-b70c-97307ac503e8" />


If it helps, I find that these settings in particular can be the cause of a lot of crashes, generally speaking 2gb of video memory should be stable. Allocating more memory can lead to instability.


An additional note, when ShogoVR crashes, there might be a left over ShogoVRBridge process that you will need to end in your task manager. It does not have a window so it is really easy to miss.

If you can, please attach the logs to bug reports where relevant:

- `ShogoVR_launch.log`: what the launcher did.
- `ShogoVRBridge.log`: window, focus, capture and settings.
- `ShogoVR_game.log`: player mode, camera FOV, zoom, resolution and renderer events.
- `ShogoVR_crash` : a crash dump file

It'll really help me solve any issues you may encounter!

## Known Issues

* ~~Often the launcher after installation and upon first launch will not be able to launch ShogoVR properly.~~
  * ~~10/3/2026 Still occurring~~

* ~~The launcher will often not launch ShogoVR properly (lol), see above on how to launch the mod without the ShogoVR launcher~~
  
* The game can and will crash at random.
  * 10/3/2026 Added a crash reporter to help diagnose random crashes
    
* Game often crashes after attempting to load a save file too quickly
   * Game will often crash after pressing buttons during the loading process
  
* The game will sometimes crash in the menu

* VR body simulation is a bit wonky
  * MCAs have a lot of geometry that clips into your face

* ~~Crouch in pilot/Sanjuro mode seems to be busted / not bound correctly at the moment~~
  * ~~It does work and is correctly bound, only your view point does not change to give you the feeling that you are crouching, will fix!~~

* ~~Clarity still needs some work~~
  * Fixed with release 1.1.2

* ~~Transforming from vehicle mode back to mech mode will bug your MCA's body animations (I recommend disabling the body in the options when this happens for now)~~
  * ~~It appears to fix itself after a couple minutes?~~ Fixed in 1.2

* Selecting the "display" option in your settings menu will crash the game outright, avoid it at all costs for now
* Virtual Desktop displays the game entirely upside down
* ~~Launcher error `0xC0000005` is related to the launcher crashing~~
* Vignetting does not seem to work properly
* ~~Alt-tabbing is super likely to cause the game to crash~~ Fixed in 1.2
* ~~Weapon wheel does not work properly while in an MCA~~ Fixed in 1.2
* ~~With Quest 3 & Quest 2 controllers there seems to be no way to bring up the in-game menu....~~
  * ~~**TODO: Make buttons rebindable & accessible from the launcher**~~


## What's in this repository

| Folder | Contents |
|---|---|
| `bridge/` | The headset bridge: a standalone 64-bit OpenXR program that shows the game in the headset and reads the controllers. |
| `launcher/` | The launcher, settings window and installer (Win32, no dependencies), with their artwork and icon. |
| `game/` | The mod's own game-side source files (stereo rendering, VR menu, direct capture). |
| `tools/leakcheck.py` | Checks that nothing from Monolith's source has slipped into this repository. |
| `tools/makepayload.py` | Packs the files the installer carries into `payload.bin`, which the installer builder embeds (see `launcher/BUILD.txt`). |

**Not included:** Monolith's Shogo source code. The VR game code (`CShell.dll`) is built from Monolith's Shogo v2.2 source release. Its licence lets mods be shared free of charge but forbids redistributing the source, so `CShell.dll` ships only in compiled form, inside the zip. For the same reason, the edits that connect `game/` into Monolith's own files aren't and won't be published here.

Building: `bridge/` and `launcher/` build with Visual Studio or MinGW-w64; see `launcher/BUILD.txt`. The installer is made by `ShogoVR-InstallerBuilder.exe` from a compiled `CShell.dll` plus an `AUTHORS.txt`.


## Website listings
Below are a couple webpages with useful information about ShogoVR, and great VR modding communities, check them out!
* https://unflatvr.com/game/pcvr/shogo-vr-brandonw24/
* https://pcvrcentral.com/mods/shogo-mobile-armor-division-shogo-vr

## Legal

- **Unofficial and free.** This mod is not made by or supported by Monolith Productions or any of its affiliates and subsidiaries. It may not be sold or used commercially in any way.
- **Your own copy required.** It works only with a full copy of Shogo, no game files are included, and no game executable is modified.
- **Monolith's rights.** As the Shogo source licence requires, distributing this mod grants Monolith Productions an irrevocable, royalty-free right to use and distribute it.
- **Artwork.** Shogo: Mobile Armor Division, its logo and artwork belong to their respective owners. They're used only to identify the game this mod is for.
- **This repository's own code:** MIT licence, see [LICENSE](LICENSE).
- **Third-party code:** see [NOTICE.md](NOTICE.md). It covers the Khronos OpenXR headers (Apache 2.0) and the AMD FidelityFX CAS-based sharpening (MIT). dgVoodoo 2 is not included.

## In memory of Monolith Productions

Shogo was made by Monolith Productions in 1998, and in 1999 they released its source code so players could keep building on it. This mod exists because of that generosity. Thank you.


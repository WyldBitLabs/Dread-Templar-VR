# Dread Templar VR

**Free, unofficial OpenXR mod for [Dread Templar on Steam](https://store.steampowered.com/app/1334730/)** · Public beta **0.3.4** · [Deutsch](README.de.md)

Keep one pistol trained on the doorway and fire the other down a side passage. Each pistol follows its own controller, with a separate trigger, crosshair and shot trail. Look around independently while you move through the level in stereoscopic 3D.

**[Download the Windows x64 mod](https://github.com/WyldBitLabs/Dread-Templar-VR/releases/download/v0.3.4/DreadTemplarVR-0.3.4-Windows-x64.zip)** · [Release notes](https://github.com/WyldBitLabs/Dread-Templar-VR/releases/tag/v0.3.4) · [Installation](#installation) · [Controls](#controls) · [Report a bug](https://github.com/WyldBitLabs/Dread-Templar-VR/issues)

| Independent aim | VR Settings | M10 shot trail |
|:---:|:---:|:---:|
| [![1911 pistols aimed at separate targets](dual-1911.png)](dual-1911.png) | [![English crosshair, weapon, HUD and turning options](vr-settings.png)](vr-settings.png) | [![Left M10 firing across the corridor](m10-trail.png)](m10-trail.png) |

*In-game test captures with simulated controllers. The tutorial images are from 0.3.3 and the English settings panel is from 0.3.4.*

## Installation

You need your own Steam copy of Dread Templar, Windows x64, an active OpenXR runtime and two motion controllers. The mod targets Steam build `10486300` and Direct3D 11.

1. Close the game. In your Steam Library, right-click **Dread Templar** and choose **Manage → Browse local files**.
2. Get `DreadTemplarVR-0.3.4-Windows-x64.zip` from [Releases](https://github.com/WyldBitLabs/Dread-Templar-VR/releases/tag/v0.3.4). GitHub’s automatic *Source code* downloads contain the project page and images only.
3. Open `Spielordner` in the ZIP and copy **everything inside it** to the game folder. You should see `winhttp.dll` next to `DreadTemplar.exe`. The loader is included.
4. Connect your headset and controllers, start the game normally through Steam and face forward. Briefly press and release both thumbsticks to recenter.

**Already using BepInEx 5 x64?** Back up your existing plugins. If the loader is compatible, copy only `BepInEx/plugins/DreadTemplarVR` from inside `Spielordner`. Keep your configuration and other plugins.

## Controls

| Input | In game |
|---|---|
| Left stick | Move relative to your view. Hold the stick button to crouch or dive. |
| Right stick | Turn left or right. Push up or down to cycle weapons. |
| Right trigger | Fire the right pistol, attack with other weapons or select a menu item. |
| Left trigger | Fire the left pistol or switch modes with other weapons. |
| Right grip | Interact with switches and save points. |
| Left grip | Pause, go back or resume. |
| A / B | Jump / dash. In menus, confirm / go back. |
| X / Y | Reload / activate slow motion. |
| Right stick button | Tap to switch between the 1911 and M10 when both are available outside the tutorial. Hold for the desktop view. |
| Both stick buttons | Tap together to recenter. Hold for 1.2 seconds to open VR Settings. |

**Dual wielding.** Hold one trigger to keep firing that pistol. Hold both to alternate. The pair shares ammo and the game’s firing rate.

**Katanas.** Aim with the right controller and pull the right trigger to attack. For a throw, pull the left trigger first, then the right. The game uses its original attack animations.

## VR Settings

Select **VR Settings** below the main or pause menu, or press **F1**. Point at an arrow and pull the right trigger. You can also use the left stick to select a row and adjust its value. Changes save automatically.

- **Crosshair** — Choose the shape, color and size. Set **Shape** to **Off** to hide both sights while keeping the menu pointer.
- **Hands & Arms** — **Except Shotguns** hides the support arm and firing hand on both shotguns. Choose **On** or **Off** for all weapons. Adjust **Weapon Scale** separately.
- **HUD** — Move health, armor and ammo to the top or bottom. **Off** also hides on-screen tips.
- **Turning** — Adjust **Snap Angle** from 5° to 90° or **Turn Speed** from 30°/s to 360°/s in Smooth Turn.

## Beta notes and troubleshooting

Menus appear on a virtual screen. The world switches to stereo during gameplay. The layout is right-handed. Arm positions are estimated, so alignment can vary by weapon. Headset testing on 0.3.3 reached E1M2. The English settings update in 0.3.4 was tested in the game with simulated controllers. The full campaign and other headset setups still need testing.

- **Only the monitor shows the game** — Check your active OpenXR runtime, connect the headset and press **F9** to retry.
- **Upside-down menu or view** — **F2** flips the game menu. **F3** flips both eye images.
- **Aim feels too high or low** — Use **F6 / F7** to adjust the pitch. **Shift + F5** toggles the arms while keeping weapons visible.
- **Remove the mod** — Close the game and move `BepInEx/plugins/DreadTemplarVR` outside the plugins folder. Keep shared loader files if you use other mods.

[Open an issue](https://github.com/WyldBitLabs/Dread-Templar-VR/issues) with your headset, controllers, OpenXR runtime, level, weapon and steps to reproduce the problem. Remove any personal paths or names from log excerpts.

## Credits

This is an independent fan project. The game is sold separately. Thanks to [King-EJ](https://github.com/King-EJ/UNITY-VR-MOD-KIT) for the Unity VR Mod Kit, Astien for the OpenXR bridge, and the [BepInEx](https://github.com/BepInEx/BepInEx) and [HarmonyX](https://github.com/BepInEx/HarmonyX) teams. The bridge is distributed free of charge under its noncommercial terms. Keep the third-party notices and licenses included in the release.

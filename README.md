# Enhanced Inventory

Enhanced Inventory replaces the original inventory grid in Shadows of Doubt with a scrollable, list-based inventory while preserving the game's visual identity and native inventory interactions.

![Enhanced Inventory Screenshot](https://github.com/Apothekarii/EnhancedInventory/blob/main/SODEI111220262.png)

## Features

- Scrollable inventory with item names, (native) icons.
- Configurable carrying capacity (via config file).
- Native Sync Disk capacity bonus compatability.
- Dedicated item preview with (native) images and preserved item descriptions from the vanilla menu.
- Right-click context menu for dropping, placing, scanning and inspecting items.
- Integrated curreny and lockpick/hairpin counters.
- Native interface (vanilla friendly) graphics and audio feedback.

![Enhanced Inventory GIF-Showcase](https://raw.githubusercontent.com/Apothekarii/EnhancedInventory/main/SOD%20Enhanced%20Inventory%200.1.0%20showcasereadme.gif)

## Carrying Capacity

The default base carrying capacity is 6.

The base carrying capacity can be configured from 1 to 30 (via the R2Modman native config editor). Configuration changes require a game restart.

## Installation

Select **Shadows of Doubt** in r2modman, choose a profile, and install **EnhancedInventory** by **Apothekarii** from the online package list. r2modman installs the declared BepInEx IL2CPP dependency. Launch the game with **Start modded**.

## Configuration

Configuration file: `sod.enhanced.inventory.cfg`

The file is created under `BepInEx/config/` in the active profile when the mod first loads. To change it, close the game, open the r2modman Config Editor for that profile, edit and save the file, then start the game again. The package does not include a replacement configuration file.

| Setting              | Default | Description                                      |
| -------------------- | ------- | ------------------------------------------------ |
| Enabled              | true    | Enables Enhanced Inventory.                      |
| BaseCarryingCapacity | 6       | Base carrying capacity before Sync Disk bonuses. |
| TraceContextAudio    | false   | Enables audio-related diagnostic logging.        |

## Controls

- Left-click an item to equip it.
- Left-click an equipped item again to unequip it (aka switch to "nothing")
- Right-click an item to open its context menu.
- Scroll to navigate the inventory list (if you have enough items that you can scroll).
- Press Escape to close the inventory.
- Use the arrow keys for all of the above actions.

## Requirements

- Shadows of Doubt
- BepInEx IL2CPP

This package declares `BepInEx-BepInExPack_IL2CPP-6.0.788` as its loader dependency. HarmonyX and Il2CppInterop are provided by the loader stack.

## Supported Game Version

The supported version is the Windows x64 Steam build **26483926 (42.05)**. Enhanced Inventory disables itself if the game build fingerprints do not match. Other game builds and platforms are outside the verified compatibility scope.

## Compatibility

- Enhanced Inventory is a standalone modification. It calls native game resources and should be compatible with most (or even all) resource mods that use the same file paths (but no guarantee, I haven't tested extensively).
- I haven't tested this mod with a controller, as I skipped handicrafting in kindergarden and successively had to choose between life long habituation to either mouse and keyboard or console controller'ish devices. I chose the former, as you can see.
- If I ever release the other mod I work on, this version of the enhanced inventory will probably deactivate itself because of certain compatability issues. Either I'll be smart and it won't come to that, or you'll know why this mod keeps functioning. I'm very slow though, as I'm a nurse working on the ICU, don't expect me to be fast pls... qwq

## Known Issues

- You can still rebind any item ten-key pads, but only the permanent inventory items will show the actual binded number (which are regularly binded from 1-4). The List items just won't have any visual indicator which key is binded, but'll work fine.
- Each regular inventory item currently has a weight of 1, because I was to lazy making a complex carry weight system and as a place holder for future updates just gave every item therefore the same weight value. Permanent equipment does not contribute to carrying weight. Sync Disk bonuses increase the total carrying capacity.


## Uninstallation

Before removing the mod, keep a backup of your save. While the mod is active, put carried items in a persistent location, save under a new name, and reload that save to check that the items are still there. Close the game and disable or uninstall Enhanced Inventory in the r2modman profile. Start the intended profile and check the prepared save before continuing. Keep the original backup.

## License

Enhanced Inventory is licensed under the MIT License. See the LICENSE.md file for details.

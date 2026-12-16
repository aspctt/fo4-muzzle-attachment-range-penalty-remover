# <p align=center style="text-align: center;"> Muzzle Attachment Range Penalty Remover </p>

<p align="center" style="text-align: center;">
	<img alt="Version" src="https://img.shields.io/badge/Version-1.4.0-orange">
	<img alt="Available for" src="https://img.shields.io/badge/Available_for-Old--Gen_|_Next--Gen_|_Anniversary-blue">
	<img alt="License" src="https://img.shields.io/badge/License-All_rights_reserved-red">
</p>

<p align="center" style="text-align: center;">
	<a href="https://www.nexusmods.com/fallout4/mods/54728"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact-minimal/available/nexusmods_vector.svg" alt="Available on Nexus Mods"></a>
	<a href="https://github.com/aspctt/fo4-muzzle-attachment-range-penalty-remover"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact-minimal/available/github_vector.svg" alt="Available on GitHub"></a>
</p>

<p align="center" style="text-align: center;">
	<img alt="A suppressed 10mm pistol in the workbench, at 53 range in vanilla and 113 with the mod" src="docs/img/readme.webp">
</p>

## Description

Muzzle Attachment Range Penalty Remover, MARPR for short, takes the range penalty off bayonets, muzzle brakes and compensators, and turns the suppressor's penalty into a bonus of the same size. A 10mm pistol with 83 range keeps all of it with a compensator, and a suppressor takes it to 113 where vanilla drops it to 53.

There is no plugin. MARPR is a pair of [RobCo Patcher](https://www.nexusmods.com/fallout4/mods/69798) INI files that pick the attachments by name when the game loads, so modded weapons get the same treatment as long as their attachments use the usual names.

## Features

* **Bayonets, muzzle brakes and compensators** lose their minimum and maximum range penalty. Any weapon mod with "Bayonet" or "Compensator" in its name counts, and so does any with both "Muzzle" and "Brake".
* **Suppressors add range** instead of taking it away, by the same amount vanilla takes. "Silencer" counts as well.
* **The Minigun's Shredder and the Missile Launcher's Stabilizer** lose their penalty too. Their names give nothing away, so they are picked by form ID.
* **Far Harbor, Nuka-World and Creation Club weapons** follow the same rules, with no separate files.
* **An optional Flamer patch** sets the Compression Nozzle's range to 2048, four times the 512 it has in vanilla.
* **No plugin**, so it takes no load order slot.

Laser muzzles keep their penalty, the Gyro Compensating Lens included. MARPR goes by the name, and that name never says Compensator.

## Requirements

* Fallout 4 on old-gen (1.10.163), Next-Gen or Anniversary, with no DLC needed.
* [RobCo Patcher](https://www.nexusmods.com/fallout4/mods/69798), and through it [Fallout 4 Script Extender (F4SE)](https://www.nexusmods.com/fallout4/mods/42147) and [Runtime Database](https://www.nexusmods.com/fallout4/mods/108394).

## Installation

Install the 1.4.0 file from [Nexus Mods](https://www.nexusmods.com/fallout4/mods/54728?tab=files) with a mod manager. The installer always puts in the main INI and offers the Flamer patch as an option. To install by hand, copy the `F4SE` folder from `01 Main File` into `Data`, and the one from `02 Optional Patches` too if you want the Flamer patch.

Load order does not matter, since there is no plugin to sort.

## Working From Source

`Mod` holds the release exactly as it is zipped: the FOMOD installer in `fomod`, and the two folders it installs from, each laid out like the game's `Data` folder. Link `01 Main File` into Mod Organizer 2 as a mod, or copy its `F4SE` folder into `Data`, to play the current state. A release zips the contents of `Mod` as they are, with no archives to build.

`Mod` is identical to the 1.4.0 release. The plugin-based 1.3.1, which Nexus still offers as the Next-Gen file, is not in the repository.

## Licensing

The INI files, the installer and the rest of my work here are all rights reserved, on the same terms as the [Nexus page](https://www.nexusmods.com/fallout4/mods/54728). See [LICENSE](./LICENSE).

* You are free to:
	- Use : download the mod and play it in your own game.
* Under the following terms:
	- No uploads : do not upload it, or any part of it, to other sites, under any circumstances.
	- Ask first : get my permission before modifying it, using its assets, making a fork or parallel version, or modifying it with generative AI.
	- No conversions : do not convert it to work on other games.
	- No money : do not use its assets in mods that are sold or that earn Donation Points.

RobCo Patcher belongs to Zzyxzz and is not included here; see [NOTICE](./NOTICE).

## Credits

### Core Team

* aspctt: INI patches, installer, project lead

### Dependencies and tools

* Zzyxzz: [RobCo Patcher](https://www.nexusmods.com/fallout4/mods/69798), which makes the changes in game

### Acknowledgements

* No Lowered Suppressor and Bayonet Range: the mod MARPR was made to replace, since removed from Nexus Mods.
* Bethesda Game Studios: for Fallout 4 and the Creation Kit.

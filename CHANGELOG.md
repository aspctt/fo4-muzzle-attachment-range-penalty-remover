# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.2] - 2026-12-20

### Changed

- Reworded the installer's option descriptions

## [1.5.1] - 2026-12-18

### Added

- Workbench descriptions lose their range penalty text, and suppressors say "Improved range." with the +30 bonus or "Better range." with +15; this matches English texts only
- The Flamer patch's Compression Nozzle says "Superior range." instead of "Reduced range."

### Changed

- RobCo Patcher 6.3.0 or newer is required, the first version that can change descriptions

## [1.5.0] - 2026-12-17

### Added

- Installer options for each attachment type, so bayonets, muzzle brakes, compensators, gyro compensating lenses and the Shredder and Stabilizer can each be left out
- Installer choices for suppressors: +30 range as before, +15 range or no penalty, or none of them to keep vanilla's -30

### Changed

- The main INI is split into one INI per installer option, so remove 1.4.0 before updating instead of merging over it
- The installer lists aspctt as the author, and its description matches the Nexus summary

### Removed

- The installer's unused Far Harbor, Nuka-World and Creation Club images

### Fixed

- The Gyro Compensating Lens and Quantum Gyro Compensating Lens on laser weapons kept their range penalty, since the compensator filter looks for "Compensator"
- Muzzle brakes that other mods spell "Muzzle Break" kept their range penalty

## [1.4.0] - 2025-03-06

### Changed

- The changes are made by RobCo Patcher INI files instead of plugins, so attachments from DLCs, the Creation Club and other mods are covered as long as their names match; RobCo Patcher is now required
- The installer drops its Far Harbor, Nuka-World and Creation Club choices, since the main INI covers them all
- Released as the old-gen file on Nexus, while Next-Gen stayed on 1.3.1

### Removed

- `MARPR.esp`, `MARPR-FH.esp`, `MARPR-NW.esp`, `MARPR-CC.esp` and `MARPR-Flamer.esp`; the Flamer patch is an INI as well now

## [1.3.1] - 2024-06-04

### Fixed

- Installing with Vortex

## [1.3.0] - 2024-05-29

### Added

- A plugin for the Pipe Grenade Launcher and Chinese Grenade Launcher from the Next-Gen Creation Club content

## [1.2.0] - 2021-10-07

### Added

- A FOMOD installer
- Separate plugins for Far Harbor and Nuka-World
- An optional patch that makes the Flamer's Compression Nozzle raise its range instead of lowering it

## [1.1.0] - 2021-09-27

### Fixed

- A basic but crucial mistake in 1.0.0

## [1.0.0] - 2021-09-27

First release, as a DLC and a no-DLC file.

[Unreleased]: https://github.com/aspctt/fo4-muzzle-attachment-range-penalty-remover/commits/main

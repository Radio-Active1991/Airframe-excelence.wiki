# Installation and updates

## Requirements

- Windows x64 with Flyout **0.2504** and MelonLoader **0.7.3 Open-Beta / .NET 6**.
- Install MelonLoader separately from its [official instructions](https://melonwiki.xyz/). No game assets or game DLLs are included.
- For the recommended Manager workflow, use [Flyout Mod Manager 2.1.0](Flyout-Mod-Manager) on Windows 10/11 with .NET Framework 4.8.

## Install with Flyout Mod Manager

1. Close Flyout. Download [the full runtime ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.19/Airframe-Excelence-0.11.19-Manager-2.1.zip).
2. Choose the [portable Manager](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.19/Flyout-Mod-Manager-2.1.0-Portable.zip) or [setup edition](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.19/Flyout-Mod-Manager-2.1.0-Setup.exe). Run it, open the runtime ZIP and check both installation paths.
3. Choose the [modules and add-ons](Modules-and-Add-ons) you want. The Helper is required. Both nozzle packs require Propulsion, listed as **Turbines, Bleed, Hydraulics and Stability Assist**. Surface Finishes requires only the Helper.
4. Confirm Install / Update. After the operation completes, start Flyout and check for **Airframe Excelence 0.11.19** in the log.

## Updating older installations

| Previous installation | Recommended migration |
| --- | --- |
| Managed 0.11.18 or 0.11.19-test.1 through test.3 | Open the full runtime ZIP directly. Update the Helper, your installed modules and your enabled nozzle packs together. |
| Modular 0.11.18-test.3 through test.11 | Open the full runtime ZIP directly in Manager 2.1. |
| 0.11.17 or earlier, managed as one single package | Extract the **Helper-Migration** ZIP inside `Migration/` of the full runtime archive. Install it first, then install the full archive while Flyout is closed. |
| 0.11.18-test.2 old modular layout | Install the regular **Migration** ZIP first, then the full archive. |
| Manually installed / not tracked by the manager | Back up the old mod and remove only its obsolete files. Keep unrelated mods and saved aircraft. |

The migration step releases the old tracked ownership of files moved into optional components. Do not run both migration packages for the same update. Keep the legacy part names and texture paths for saved aircraft.

## Manual installation

The [runtime ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.19/Airframe-Excelence-0.11.19-Manager-2.1.zip) contains separate component folders. Its `flyout-mod.json` is the authoritative mapping. Copy the **contents** of each selected subfolder to the corresponding destination below.

| Component subfolder | Destination |
| --- | --- |
| `Mods` | Flyout game folder / `Mods` |
| `Modules` | Flyout game folder / `UserData/AirframeExcelence/Modules` |
| `Nozzles` | Flyout game folder / `UserData/AirframeExcelence/Nozzles` |
| `Parts` | `%USERPROFILE%/AppData/LocalLow/Stonext Games/Flyout/Mods/Parts` |

Keep the Helper and dependencies. Do not install the old FlyoutSystems DLL or a monolithic copy alongside the new release. The manager is strongly recommended for managing upgrades and optional components. Manual installs are not automatically tracked.

The matching [GPL source ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.19/Airframe-Excelence-0.11.19-Source.zip) is not the runtime package. See [License and Source](License-and-Source).

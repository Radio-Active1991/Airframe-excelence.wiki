# Installation and updates

## Requirements

- Windows x64; tested with Flyout **0.2504** and MelonLoader **0.7.3 Open-Beta / .NET 6**.
- Install MelonLoader separately from its [official instructions](https://melonwiki.xyz/). No game assets or game DLLs are included.
- For the recommended Manager workflow, use [Flyout Mod Manager 2.1.0](Flyout-Mod-Manager) on Windows 10/11 with .NET Framework 4.8.

## Recommended: install with Mod Manager

1. Close Flyout. Download [the full runtime ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Airframe-Excelence-0.11.18-Manager-2.1.zip).
2. Choose the [portable Manager](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Flyout-Mod-Manager-2.1.0-Portable.zip) or [setup edition](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Flyout-Mod-Manager-2.1.0-Setup.exe). Run it, open the runtime ZIP and check both installation paths.
3. Choose the [modules and add-ons](Modules-and-Add-ons) you want. The Helper is required. The nozzle packs require Propulsion; the Surface Finishes add-on requires the Helper.
4. Confirm Install / Update. After the operation completes, start Flyout and check for **Airframe Excelence 0.11.18** in the log.

## Updating older installations

| Previous installation | Recommended migration |
| --- | --- |
| Modular 0.11.18-test.3 through test.11 | Open the full runtime ZIP directly in Manager 2.1. |
| 0.11.17 or earlier, managed as one single package | Extract the **Helper-Migration** ZIP inside `Migration/` of the full runtime archive. Install it first, then install the full archive while Flyout is closed. |
| 0.11.18-test.2 old modular layout | Use the regular **Migration** ZIP (not Helper-Migration) first; then the full archive. |
| Manually installed / not tracked by the manager | Back up the old mod and identify/remove only its obsolete files before installing the new package; do not delete unrelated mods or aircraft. |

The migration step releases the old tracked ownership of files moved into optional components. Do not run both migration packages for the same update. Keep the legacy part names and texture paths for saved aircraft.

## Manual installation

The [runtime ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Airframe-Excelence-0.11.18-Manager-2.1.zip) contains separate component folders. Its `flyout-mod.json` is the authoritative mapping. Copy the **contents** of the relevant subfolders to these destinations:

| Component subfolder | Destination |
| --- | --- |
| `Mods` | Flyout game folder / `Mods` |
| `Modules` | Flyout game folder / `UserData/AirframeExcelence/Modules` |
| `Nozzles` | Flyout game folder / `UserData/AirframeExcelence/Nozzles` |
| `Parts` | `%USERPROFILE%/AppData/LocalLow/Stonext Games/Flyout/Mods/Parts` |

Keep the Helper and dependencies. Do not install the old FlyoutSystems DLL or a monolithic copy alongside the new release. The manager is strongly recommended for managing upgrades and optional components; manual installs are not automatically tracked.

The matching [GPL source ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.18/Airframe-Excelence-0.11.18-Source.zip) is not the runtime package. See [License and Source](License-and-Source).

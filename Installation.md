# Installation and updates

## Requirements

- Windows x64 with Flyout **0.2504** and MelonLoader **0.7.3 Open-Beta / .NET 6**.
- Install MelonLoader separately from its [official instructions](https://melonwiki.xyz/). No game assets or game DLLs are included.
- For the recommended Manager workflow, use [Flyout Mod Manager 2.1.0](Flyout-Mod-Manager) on Windows 10/11 with .NET Framework 4.8.

Choose one method. A managed installation lets you select individual components. The [manual installation](Installation#manual-installation) includes everything. Keep using your existing method when updating.

## Install with Flyout Mod Manager

1. Close Flyout. Download [the full runtime ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.20/Airframe-Excelence-0.11.20-Manager-2.1.zip).
2. Choose the [portable Manager](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.20/Flyout-Mod-Manager-2.1.0-Portable.zip) or [setup edition](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.20/Flyout-Mod-Manager-2.1.0-Setup.exe). Run it, open the runtime ZIP and check both installation paths.
3. Choose the [modules and add-ons](Modules-and-Add-ons) you want. The Helper is required. Select **Mechanical Parts** for the Linear Servo, Spring Bearing and Spring Damper. Both nozzle packs require Propulsion, listed as **Turbines, Bleed, Hydraulics and Stability Assist**. Surface Finishes requires only the Helper.
4. Confirm Install / Update. After the operation completes, start Flyout and check for **Airframe Excelence 0.11.20** in the log.

## Updating older installations

| Previous installation | Recommended migration |
| --- | --- |
| Managed 0.11.19, 0.11.20-test.1 or 0.11.20-test.2 | Open the full Manager ZIP directly. Update the Helper, modules and add-ons together. |
| Managed 0.11.18 or 0.11.19-test.1 through test.3 | Open the full runtime ZIP directly. Update the Helper, your installed modules and your enabled nozzle packs together. |
| Modular 0.11.18-test.3 through test.11 | Open the full runtime ZIP directly in Manager 2.1. |
| 0.11.17 or earlier, managed as one single package | Extract the **Helper-Migration** ZIP inside `Migration/` of the full runtime archive. Install it first, then install the full archive while Flyout is closed. |
| 0.11.18-test.2 old modular layout | Install the regular **Migration** ZIP first, then the full archive. |
| Manual installation | Follow the manual steps below. To switch to the Manager, back up and remove only the old Airframe files before creating a managed installation. |

The migration step releases the old tracked ownership of files moved into optional components. Do not run both migration packages for the same update. Keep the legacy part names and texture paths for saved aircraft.

## Manual installation

1. Close Flyout and back up your previous Airframe files. Extract the [full manual ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.20/Airframe-Excelence-0.11.20-Manual.zip) to a temporary folder. Open `READ-ME-FIRST.txt`.
2. Open `1-Game` and copy **both** `Mods` and `UserData` into the folder containing `Flyout.exe`. Keep the `FlyoutSystems` folder name for shared textures.
3. Press **Win + R**, paste `%USERPROFILE%\AppData\LocalLow\Stonext Games\Flyout` and press Enter. Open `2-LocalLow` in the extracted ZIP and copy the `Mods` folder into this Flyout user folder.
4. Merge folders and replace matching Airframe files. Leave unrelated mods and aircraft alone. Keep the numbered folders in the temporary location.
5. Restart Flyout and select **FS Spring Bearing** in the editor. Look for its stiffness and damping controls. If the model appears without controls, use [these checks](Troubleshooting#missing-mechanical-controls).

### Check the destination folders

| Starting folder | One file to look for |
| --- | --- |
| Folder containing `Flyout.exe` | `Mods\AirframeExcelence.dll` |
| Folder containing `Flyout.exe` | `UserData\AirframeExcelence\Modules\AirframeExcelence.Structures.dll` |
| Folder containing `Flyout.exe` | `Mods\FlyoutSystems\Textures\EngineMetals.png` |
| LocalLow Flyout folder | `Mods\Parts\FS Spring Bearing\config.txt` |

Keep one copy of each DLL. Move obsolete Airframe or FlyoutSystems DLLs to a backup outside the game. Keep the `FlyoutSystems` texture folder in place.

The [matching source ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.20/Airframe-Excelence-0.11.20-Source.zip) contains the code and build tools. Use one of the two runtime packages above to play. See [License and Source](License-and-Source).

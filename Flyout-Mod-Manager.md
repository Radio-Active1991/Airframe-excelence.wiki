# Flyout Mod Manager 2.1.0

A small Windows installer and management utility for Flyout mods, modules and add-ons. It reads the declarative `flyout-mod.json` file included in supported mod ZIPs and knows which files belong in the game folder and the LocalLow user folder.

## Downloads

| Edition | How to use |
| --- | --- |
| [Portable ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.20/Flyout-Mod-Manager-2.1.0-Portable.zip) | Extract the ZIP and run `FlyoutModInstaller.exe` with its `.config` file beside it. |
| [Setup EXE](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.20/Flyout-Mod-Manager-2.1.0-Setup.exe) | Run setup and choose Install / Repair. It installs for your Windows account and creates a Start menu shortcut. |

Both editions contain the same Manager 2.1.0. They share the management records, logs and backups in your local Windows account. Windows 10/11 and .NET Framework 4.8 are required.

## Installing Airframe Excelence

1. Close Flyout and open the [runtime ZIP](https://github.com/Radio-Active1991/Airframe-excelence/releases/download/v0.11.20/Airframe-Excelence-0.11.20-Manager-2.1.zip) in the Manager.
2. Verify the game and LocalLow folders and choose the desired components. Required dependencies are shown automatically.
3. Confirm Install / Update. The manager can enable, disable or uninstall tracked components later. Review the confirmation before making changes.

**Updating from 0.11.18, 0.11.19 or a 0.11.20 test build?** Keep Manager 2.1.0 and open the full 0.11.20 Manager package directly. Update the Helper, your selected modules and their add-ons in the same operation. For springs, dampers and servos, enable **Mechanical Parts**. For the TF30, Olympus or RB199, select **Turbines, Bleed, Hydraulics and Stability Assist** and **NATO Nozzle Pack**.

Use the package ending in `-Manager-2.1.zip` for managed installations. The separate [manual ZIP](Installation#manual-installation) is for copying files by hand.

The Manager blocks file changes while Flyout is running. It retains backups and logs for managed operations, but cannot automatically track files installed manually. Removing the Manager itself does not remove installed mods or its existing records.

See [Installation](Installation) for the old single-package migration and [Modules and Add-ons](Modules-and-Add-ons) for component dependencies.

# Installation and updates

## Requirements

- Windows x64 and a working Flyout installation.
- The release was built against **Flyout 0.2504** and tested with **MelonLoader 0.7.3 Open-Beta / .NET 6**.
- Install MelonLoader separately using its official instructions: https://melonwiki.xyz/ . Flyout and MelonLoader are not included.

## Install with Flyout Mod Installer

1. Close Flyout and download **Airframe-Excelence-0.11.14.zip** from [Releases](https://github.com/Radio-Active1991/Airframe-excelence/releases/latest).
2. Open the complete ZIP using **Open ZIP...** in Flyout Mod Installer.
3. Confirm the game and Flyout user folders, then choose **Install / Update**. The included `flyout-mod.json` maps `Mods` into the game's `Mods` folder and `Parts` into the user's `Mods/Parts` folder.
4. Start Flyout and look for **Airframe Excelence 0.11.14** in the log.

## Install manually

1. Close Flyout.
2. Download **Airframe-Excelence-X.XX.XX.zip** from the [release page](https://github.com/Radio-Active1991/Airframe-excelence/releases).
3. Copy the contents of the package's **Mods** folder into the game's **Mods** folder, next to the MelonLoader installation.
4. Copy the 23 folders inside the package's **Parts** folder into your Flyout mod-parts directory. The usual location is:

   `%USERPROFILE%\AppData\LocalLow\Stonext Games\Flyout\Mods\Parts`

5. Start Flyout and check the log for **Airframe Excelence 0.11.14**.

Do not copy the package's `Parts` directory into the game's `Mods` directory. The DLL/textures and the part folders have different destinations.

## Updating from Flyout Systems

Remove the previous **FlyoutSystems.dll** from the game's Mods directory before adding **AirframeExcelence.dll**. Do not load both DLLs together. Remove old standalone FuelLinks/BleedThrusters DLLs if they are still installed; those systems are already included.

Keep `Mods/FlyoutSystems/Textures/`. This internal folder name is deliberately retained. Keep the legacy `FS ...`, `BT ...` and `Fuel Links ...` part-folder names as well: saved aircraft refer to those paths. New branding does not require rebuilding aircraft or rewiring their inputs.

Merge the supplied part folders and replace their matching files. Preserve unrelated mods. Catalog images live under each part's **Texture/icon.png**; copying only the DLL will not install missing part models or icons.

## Which download?

Use the named runtime ZIP, not GitHub's automatically generated source archive, for normal installation. The separate **Source** ZIP is for the GPL source and rebuild tools. It is not an extra game mod and should not be installed into the game's Mods folder.

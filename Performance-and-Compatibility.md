# Performance and compatibility

The release is built against **Flyout 0.2504 / MelonLoader 0.7.1 Open-Beta**. Later game updates can change native fields or methods and require a matching mod update.

Controller update rates are configurable. Start with the default rate and increase it only when the controlled system needs faster response. Multiple boxes and expensive graphs still add work; there is no universal FPS guarantee.

Logic graphs compile on load/apply, use bounded node/output counts and evaluate only required branches. Editors do not draw their graphs when closed. Propulsion/device lookup uses lifecycle registration and caches where possible. The Boxer closure reuses one cached mesh variant and adds no renderer. These implementation choices reduce avoidable overhead but are not a measured FPS claim for your aircraft.

Keep only one version of the combined DLL installed. Stock input mirror controls remain available; do not assume the mod automatically repairs every external controller/mixer arrangement. Mods that patch the same native systems can interact; report the actual combination and log if a conflict occurs.

Back up important aircraft before testing updates. Resource paths and saved settings from Flyout Systems are intentionally retained. `FlyoutSystems` inside a texture path or an `FS` part name is a compatibility identifier, not evidence that the old DLL should stay installed.

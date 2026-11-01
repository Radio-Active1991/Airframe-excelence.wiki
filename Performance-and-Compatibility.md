# Performance and compatibility

The release is built against **Flyout 0.2504 / MelonLoader 0.7.1 Open-Beta**. Later game updates can change native fields or methods and require a matching mod update.

Controller update rates are configurable. Start with the default rate and increase it only when the controlled system needs faster response. Multiple boxes and expensive graphs still add work; there is no universal FPS guarantee.

Logic graphs compile on load/apply, use bounded node/output counts and evaluate only required branches. Editors do not draw their graphs when closed. Propulsion/device lookup uses lifecycle registration and caches where possible. The Boxer closure reuses one cached mesh variant and adds no renderer. These implementation choices reduce avoidable overhead but are not a measured FPS claim for your aircraft.

Keep only one version of the combined DLL installed. Stock input mirror controls remain available; do not assume the mod automatically repairs every external controller/mixer arrangement. Mods that patch the same native systems can interact; report the actual combination and log if a conflict occurs.

Back up important aircraft before testing updates. Resource paths and saved settings from Flyout Systems are intentionally retained. `FlyoutSystems` inside a texture path or an `FS` part name is a compatibility identifier, not evidence that the old DLL should stay installed.

## Changes in 0.11.10

The force allocator computes each device wrench column once per fit. Propulsion sensors are sampled once per control step; redundant body/outlet queries are reduced. Empty Logic/Sequence registries return before native flight queries. Stable flight wings reuse preparation and their registry view, while native lifecycle changes still invalidate them. Painting/material synchronization remains active.

In an isolated six-device allocator benchmark, median solve time fell from **0.0152 ms to 0.0081 ms** (about 46%). All 2,450 sampled outputs matched the earlier solver exactly. This excludes Unity/native work, graphics and other mods, so it is not a whole-game FPS percentage.

In the author's **Test Vtol** setup, the reported **1% low rose from 17 FPS to 41 FPS** with the performance update included in 0.11.10. This is one user-reported setup, not a universal gain or an isolated attribution for each edit. Overlays can define 1% low differently.

For comparisons, use the same warmed-up aircraft, camera/FOV, scene, assist mode and other mods. Keep Flyout in the foreground with simulation running. Pause/background frames and measurements during extra build/diagnostic work are different conditions. Whole-process FPS/GC counters alone cannot assign a cost to one mod.

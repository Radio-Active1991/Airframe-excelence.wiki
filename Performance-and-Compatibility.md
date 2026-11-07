# Performance and compatibility

The release is built against **Flyout 0.2504 / MelonLoader 0.7.1 Open-Beta**. Later game updates can change native fields or methods and require a matching mod update.

Controller update rates are configurable. Start with the default rate and increase it only when the controlled system needs faster response. Multiple boxes and expensive graphs still add work; there is no universal FPS guarantee.

Logic graphs compile on load/apply, use bounded node/output counts and evaluate only required branches. Editors do not draw their graphs when closed. Propulsion/device lookup uses lifecycle registration and caches where possible. The Boxer closure reuses one cached mesh variant and adds no renderer. These implementation choices reduce avoidable overhead but are not a measured FPS claim for your aircraft.

Keep only one version of the combined DLL installed. Stock input mirror controls remain available; do not assume the mod automatically repairs every external controller/mixer arrangement. Mods that patch the same native systems can interact; report the actual combination and log if a conflict occurs.

Back up important aircraft before testing updates. Resource paths and saved settings from Flyout Systems are intentionally retained. `FlyoutSystems` inside a texture path or an `FS` part name is a compatibility identifier, not evidence that the old DLL should stay installed.

## Changes in 0.11.11

- Compile used-input masks once and reuse the validated graph during Apply. Unreferenced Equation inputs do not trigger sensor reads. Formula text is compiled outside the evaluation loop.
- Reuse mechanical-joint and turbine-nozzle snapshots until membership changes, including safe iteration when callbacks add/remove an entry.
- Cache logic editor node lookups, gate lists and labels; recheck formula syntax when its text changes.
- Refresh mechanical, bleed-nozzle, rocket and motor/CVT information text at **10 Hz** with an immediate first display. Existing motor/CVT command synchronization remains each frame; physics, forces and actuator/animation timing are unchanged.
- Avoid native time queries for empty Sequence/Logic info-window lists and skip idle Logic lifecycle work when no processor or flight cleanup is pending.

The author confirmed the tested features in-game. **10,784 assertions** passed across logic, formula/smoothing/cache, native-axis and device boundary suites. One maximum mixed graph completed **100,000 evaluations in about 48 ms**, allocating **zero managed bytes** in that evaluation loop. Cached snapshot reads also allocated zero bytes after warm-up. These checks exclude game graphics and native simulation; they do not mean the entire mod has zero allocations or imply a particular FPS gain.

The built release passed **85 native-hook checks** and an audit of **6,155 reachable Unity wrapper calls**, with no unavailable paths. No new FPS/1% low comparison is available for 0.11.11.

## Changes in 0.11.10

The force allocator computes each device wrench column once per fit. Propulsion sensors are sampled once per control step; redundant body/outlet queries are reduced. Empty Logic/Sequence registries return before native flight queries. Stable flight wings reuse preparation and their registry view, while native lifecycle changes still invalidate them. Painting/material synchronization remains active.

In an isolated six-device allocator benchmark, median solve time fell from **0.0152 ms to 0.0081 ms** (about 46%). All 2,450 sampled outputs matched the earlier solver exactly. This excludes Unity/native work, graphics and other mods, so it is not a whole-game FPS percentage.

In the author's **Test Vtol** setup, the reported **1% low rose from 17 FPS to 41 FPS** with the performance update included in 0.11.10. This is one user-reported setup, not a universal gain or an isolated attribution for each edit. Overlays can define 1% low differently.

For comparisons, use the same warmed-up aircraft, camera/FOV, scene, assist mode and other mods. Keep Flyout in the foreground with simulation running. Pause/background frames and measurements during extra build/diagnostic work are different conditions. Whole-process FPS/GC counters alone cannot assign a cost to one mod.

# Performance and compatibility

The release is built against **Flyout 0.2504 / MelonLoader 0.7.3 Open-Beta**. Later game updates can change native fields or methods and require a matching mod update.

## Nozzle update in 0.11.19

The nozzle renderer computes the deformation weights when it loads a model. It can update the nozzle leaves and the reverser mechanism separately while the mounting hardware stays fixed. The same saved designs, controls and texture maps still work.

Offline checks covered 20 module combinations, 1,010 reverser positions and 8,415 TF30 profile samples across nine openings. The twelve DLLs and nineteen meshes rebuilt byte for byte from the source archive. Five installation and upgrade paths passed with Manager 2.1.0. No new in-game frame rate or 1% low measurement was taken for this release.

## General performance

Surface textures load when first used. Material groups share the cached textures for each finish, and the mod applies them through Flyout's material update events.

Controller update rates are configurable. Start with the default rate and increase it only when the controlled system needs faster response. Multiple boxes and expensive graphs still add work; there is no universal FPS guarantee.

Logic graphs compile on load/apply, use bounded node/output counts and evaluate only required branches. Editors do not draw their graphs when closed. Propulsion/device lookup uses lifecycle registration and caches where possible. The Boxer closure reuses one cached mesh variant and adds no renderer. These implementation choices reduce avoidable overhead but are not a measured FPS claim for your aircraft.

Keep only one version of the combined DLL installed. Stock input mirror controls remain available; do not assume the mod automatically repairs every external controller/mixer arrangement. Mods that patch the same native systems can interact; report the actual combination and log if a conflict occurs.

Back up important aircraft before testing updates. Resource paths and saved settings from Flyout Systems are intentionally retained. `FlyoutSystems` inside a texture path or an `FS` part name is a compatibility identifier, not evidence that the old DLL should stay installed.

## Changes in 0.11.15–0.11.17

The following controlled offline comparisons use production code from the earlier and later game-mod builds with a simulated native boundary.

| Scenario | Earlier | Optimized |
|---|---:|---:|
| Paint-group setup calls, 10,000 editor updates with the same nozzle and finish | 50,000 | 0 |
| Bleed-nozzle input setup calls, two nozzles and 1,000 physics steps | 3,000 | 0 |
| Custom-axis list accesses, 10,000 read/write pairs and 35 axes | 1,460,000 | 20,000 |
| Native craft array reads, 21 buoyancy-marker updates with 1,000 parts | 21,000 | 1,000 |
| Part-root reads, eight filling lift cells and four storage tanks | 29 | 13 |
| Atmosphere reads for gas transfer and buoyancy in the same step | 16 | 8 |
| Craft-root reads across three phases with two logic processors | 18 | 3 |

The airship uses a cached craft membership list while marker positions and fill remain current. Gas transfer reuses storage selection and same-step atmosphere data while preserving supply order. GPS vector calculations and Logic Processor passes reuse intermediates. No matched in-game FPS or 1% low measurement is available for this release. These counters describe the tested code paths; complete game performance depends on the scene, craft and other installed mods.

## Changes in 0.11.12

| Area | Avoidable work | Change |
|---|---|---|
| Closed custom editors | Repeated Unity blocker/null/activation calls after a window had been opened | Logic, Sequence and Propulsion editors return before native calls when closed; the blocker changes activation only on an open/close transition |
| Gun start delay | Default-zero guns registered a live delay state; callbacks checked native object state before ownership | Register positive delays only; managed lookup rejects unrelated solvers before Unity calls |
| Muzzle callbacks | Single/untracked guns performed native validity checks on entry/cleanup | Managed count/lookup/activity guards precede native work; twin/Gatling behavior remains unchanged |
| Magazine consumption | Every stock magazine resolved a native Part while any box was registered | Module-pointer registry identifies owned boxes first; native GetAmmo and sentinel behavior are preserved; replacement/destruction updates the registry |
| CVT energy correction | New List, HashSet, array/frame and LINQ work per native gear solve | Reuse per-device frame storage, refill it from live connections each solve, and sum the same energies directly |
| Rocket fuel/nozzle work from the accepted test series | Repeated fuel-supply buffers and static nozzle geometry calculations | Reuse buffers and cached design geometry; priority, fuel changes and native launch scope remain checked |

The new production CVT frame passed **30,004 checks** over **10,000 changing topologies**, duplicates, null/disconnected/destroyed shafts and before/after solver speeds. Energy values matched the reference exactly. A separate **10,000 warm-iteration** collection comparison allocated **24,240,000 managed bytes** in the reference collection path and **0** in reused production storage. Native wrappers, game physics and graphics were excluded. Capacity growth on first use or a larger topology can still allocate.

The compiled release also verifies that closed editors return before Unity calls, untracked weapon/magazine callbacks return before native ownership queries, and the CVT frame still reads live connections each step. Existing force allocation, cached registry snapshots, compiled logic/formula dependencies and throttled information-text refresh remain in use. Native binding and regression reports are generated under Verification during the release check.

## Practical limits

There is **no new in-game FPS or 1% low measurement for 0.11.12**. The author confirmed the preceding test-series features in-game; the final additional optimizations were checked offline and against installed native metadata. Earlier reports of 17 → 41 FPS 1% lows belong to the 0.11.10 Test Vtol comparison and must not be attributed to these new edits.

The whole mod does not have zero allocations. Native wrappers, scene changes, graph compilation, diagnostics, UI text and asset rebuilding can allocate. More controllers, missiles, projectiles, particles, physics joints or very high fire rates still add work. Force/sensor freshness, live shaft topology, native callbacks, paint repair and actuator updates were retained rather than reduced to obtain a synthetic score.

For a useful game comparison, use the same warmed-up aircraft, camera/FOV, location, assist state, other mods and foreground simulation. Avoid comparing paused/background samples with an active foreground run. Whole-process counters alone cannot assign all cost to one mod.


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

## 0.11.18 modular release

The Helper loads the installed module files; optional add-ons contribute their own game assets. The accepted test.11 in-game display baseline was rebuilt as stable 0.11.18. Component profile and game-wrapper checks, graphical pose tests, dependency/migration fixture installs and deterministic source rebuilds passed. No new game-wide FPS measurement was performed.

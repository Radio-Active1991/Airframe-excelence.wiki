# Weapons and magazines

## Stock Gun and Drum Mag ranges

The normal stock editors retain their existing controls and native solver. Airframe Excelence expands these ranges:

| Setting | Range in 0.11.12 |
|---|---|
| Gun caliber | 5–160 mm |
| Drum Mag caliber | 5–160 mm |
| Gun fire rate | Stock minimum through 15,000 rounds/minute |
| Gun barrel length | Stock minimum through 10 m |
| Gun Fire start delay s | 0–10 seconds, decimals accepted |

Match magazine and gun caliber. High fire rates, barrel counts and many active projectiles still cost game simulation time; extending a slider does not make those workloads free.

## AE Box Magazine

Place **AE Box Magazine** from **WEP** and connect it using the normal weapon/ammunition setup. Set caliber, rows, columns, layers and fill:

| Control | Meaning | Limits |
|---|---|---|
| Rows | Cartridge positions vertically; box height | 1–200 |
| Columns | Cartridge positions across; box width | 1–1,000 |
| Layers | Cartridges behind one another; box depth | 1–10 |
| Caliber | Matching gun caliber | 5–160 mm |

**Capacity = rows × columns × layers.** An 8 × 12 × 2 layout holds **192 rounds**; the maximum is **2,000,000**. Fill sets the initially loaded fraction. Size follows a simplified cartridge envelope and wall thickness; mass includes the shell and loaded rounds. These are game approximations, not detailed real cartridge dimensions. Large layouts at large caliber create a correspondingly large/heavy box.

The model uses fixed-complexity geometry, not one object per cartridge. Case, lid and hardware can be painted separately. A genuine native **DrumMagazine / IAmmoContainer** module exposes ammunition to stock weapons and compatible third-party readers. The tested Cockpit reader sees usable ammunition and capacity, excluding the stock reserved entry. Other mods still need to support that native interface; this is not a guarantee for every external ammo reader.

Save/load, duplicate and mirror operations retain settings. If the part or icon is missing, install the Parts assets as well as the DLL; see [Installation](Installation).

## Firing positions

- One barrel retains stock behavior.
- Two barrels alternate between their actual muzzle positions.
- Three or more barrels use a fixed upper Gatling firing point relative to the whole gun mount. Spinning the barrel bundle does not rotate this firing point; rotating/moving the whole model does.

The mod changes the relevant muzzle/effect placement around native firing. Native projectile solving, cadence, heat, ammunition and recoil calculation remain authoritative.

## Trigger-start delay

Set **Fire start delay s**, for example **0.10**. Each trigger press must stay active for that interval before firing can begin. Releasing early cancels the pending start; the next press starts a fresh delay. Once firing starts, the delay does not change intervals between shots. **0** keeps immediate firing.

The delay uses simulation time, so pause does not count down. Native Gatling spool-up and projectile updates can continue while the firing start is gated. Apply/confirm the field and save the aircraft.

## Missiles

See [Engines and Nozzles](Engines-and-Nozzles) for liquid-rocket Missile Core integration and the new RCS ring. [Logic Processor](Logic-Processor) documents the read-only **Next missile core ID** input.

## Flare dispensers

The Logic and Sequence controllers can send individual in-game pulses to all native dispensers or to a selected part. [Radar, RWR and Flare Outputs](Radar-RWR-and-Flare-Outputs)

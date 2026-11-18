# List Of Equipment Names For Use With Slots
Use the name before the "-" in a ModSlot's **Default Equipment**. Everything after the "-" is the item's tags, for reference when setting up the slot's tags. A slot takes an item when the item has all of the slot's tags, so a `small` + `turret` slot takes any small turret.

This list is from the game data the AssetCreator ships with (`Assets/AssetCreator/Data/bgvr2-moddata.json`, game data 0.257). The Mod Builder's **Validate** checks your defaults against that file.

Cost is in credits. Energy is the reactor energy the part uses. Weapon damage is per shot, cooldown is in seconds, range is in meters.

## Turrets

| | Name | Tags | Cost | Energy | Type | Damage | Fire mode | Cooldown | Range | DPS |
|---|---|---|---|---|---|---|---|---|---|---|
| ![](images/equipment/eq-hbt.png) | **HBT**<br>Heavy Beam Turret | large/beam/turret | 40,000 | 120 | beam | 60 energy | alpha | 15 | 10,000 | 48 |
| ![](images/equipment/eq-hbt2p.png) | **HBT2P**<br>Heavy Pulse Beam Turret | large/beam/turret | 60,000 | 100 | beam | 60 energy | burst | 10 | 10,000 | 21.8 |
| ![](images/equipment/eq-hct2b.png) | **HCT2B**<br>Heavy Burst Cannon Turret | large/cannon/turret | 40,000 | 80 | projectile | 660 kinetic | burst | 20 | 15,000 | 60 |
| ![](images/equipment/eq-hct3.png) | **HCT3**<br>Heavy Cycling Cannon Turret | large/cannon/turret | 60,000 | 80 | projectile | 500 kinetic | cycle | 10 | 18,000 | 50 |
| ![](images/equipment/eq-hrt.png) | **HRT**<br>Heavy Railgun Turret | large/rail/turret | 60,000 | 130 | projectile | 700 kinetic | alpha | 20 | 20,000 | 35 |
| ![](images/equipment/eq-lact.png) | **LACT**<br>Light Auto Cannon Turret | small/turret | 8,000 | 15 | beam | 8 kinetic | alpha | 2 | 2,500 | 32 |
| ![](images/equipment/eq-lbt.png) | **LBT**<br>Light Beam Turret | small/beam/turret | 10,000 | 30 | beam | 12 energy | alpha | 8 | 5,000 | 12 |
| ![](images/equipment/eq-lbt2p.png) | **LBT2P**<br>Light Pulse Beam Turret | small/beam/turret | 9,000 | 25 | beam | 16 energy | burst | 2.5 | 5,000 | 6.4 |
| ![](images/equipment/eq-lct.png) | **LCT**<br>Light Cannon Turret | small/cannon/turret | 5,000 | 15 | projectile | 60 kinetic | alpha | 2 | 5,000 | 30 |
| ![](images/equipment/eq-lct2b.png) | **LCT2B**<br>Light Burst Cannon Turret | small/cannon/turret | 6,000 | 20 | projectile | 50 kinetic | burst | 3 | 5,000 | 25 |
| ![](images/equipment/eq-lct4.png) | **LCT4**<br>Light Cycling Cannon Turret | small/cannon/turret | 6,000 | 25 | projectile | 10 kinetic | cycle | 0.5 | 5,000 | 20 |
| ![](images/equipment/eq-lmt2.png) | **LMT2**<br>Light Missile Turret | small/missile/turret | 7,000 | 20 | missile | 50 explosive | cycle | 4 | 7,000 | 12.5 |
| ![](images/equipment/eq-lpdbt.png) | **LPDBT**<br>Light Point Defense Beam Turret | small/pd/beam/turret/utility | 10,000 | 40 | beam | 0.8 energy | alpha | 0.5 | 7,000 | 6 |
| ![](images/equipment/eq-lutm.png) | **LUTM**<br>Light Mining Turret | small/beam/turret/utility/mining | 10,000 | 35 | beam | 5 energy | alpha | 2 | 10,000 | 50 |
| ![](images/equipment/eq-mbt.png) | **MBT**<br>Medium Beam Turret | medium/beam/turret | 20,000 | 75 | beam | 14 energy | alpha | 7 | 7,500 | 24 |
| ![](images/equipment/eq-mbt2p.png) | **MBT2P**<br>Medium Pulse Beam Turret | medium/beam/turret | 25,000 | 60 | beam | 60 energy | burst | 6 | 7,500 | 14.8 |
| ![](images/equipment/eq-mct.png) | **MCT**<br>Medium Cannon Turret | medium/cannon/turret | 15,000 | 40 | projectile | 480 kinetic | alpha | 8 | 10,000 | 60 |
| ![](images/equipment/eq-mct2b.png) | **MCT2B**<br>Medium Dual Cannon Turret | medium/cannon/turret | 15,000 | 40 | projectile | 180 kinetic | burst | 8 | 10,000 | 36 |
| ![](images/equipment/eq-mct3b.png) | **MCT3B**<br>Medium Tripple Cannon Turret | medium/cannon/turret | 20,000 | 50 | projectile | 128 kinetic | burst | 10 | 10,000 | 33.4 |
| ![](images/equipment/eq-mict.png) | **MICT**<br>Medium Ion Cannon Turret | medium/ion/cannon/turret | 25,000 | 70 | projectile | 180 ion | alpha | 6 | 7,500 | 30 |
| ![](images/equipment/eq-mrt.png) | **MRT**<br>Medium Railgun Turret | medium/rail/turret | 30,000 | 65 | projectile | 270 kinetic | alpha | 12 | 15,000 | 22.5 |

## Launchers

| | Name | Tags | Cost | Energy | Type | Damage | Fire mode | Cooldown | Range | DPS |
|---|---|---|---|---|---|---|---|---|---|---|
| ![](images/equipment/eq-ablative-chaff.png) | **Ablative Chaff** | small/launcher | 12,000 | 25 | Creates a cloud of highly abrasive particles that destroys cannon projectiles. | | | | | |
| ![](images/equipment/eq-hml3b.png) | **HML3B**<br>Heavy Burst Launcher | large/missile/launcher | 30,000 | 60 | missile | 350 explosive | burst | 30 | 10,000-30,000 | 33.3 |
| ![](images/equipment/eq-hml5.png) | **HML5**<br>Heavy Missile Launcher | large/missile/launcher | 40,000 | 70 | missile | 750 explosive | cycle | 25 | 10,000-40,000 | 30 |
| ![](images/equipment/eq-lml.png) | **LML**<br>Light Missile Launcher | small/missile/launcher | 8,000 | 15 | missile | 80 explosive | cycle | 5 | 5,000-15,000 | 16 |
| ![](images/equipment/eq-lml3b.png) | **LML3B**<br>Light Volley Missile Launcher | small/missile/launcher | 12,000 | 20 | missile | 40 explosive | burst | 7.5 | 3,000-10,000 | 13.3 |
| ![](images/equipment/eq-lrl.png) | **LRL**<br>Light Rocket Launcher | small/rocket/launcher | 7,000 | 12 | missile | 120 explosive | cycle | 3 | 7,000 | 40 |
| ![](images/equipment/eq-mml3.png) | **MML3**<br>Medium Missile Launcher | medium/missile/launcher | 20,000 | 30 | missile | 345 explosive | cycle | 15 | 8,000-25,000 | 23 |
| ![](images/equipment/eq-mml6b.png) | **MML6B**<br>Medium Volley Missile Launcher | medium/missile/launcher | 15,000 | 40 | missile | 120 explosive | burst | 40 | 5,000-20,000 | 17.3 |
| ![](images/equipment/eq-scattering-cloud.png) | **Scattering Cloud** | small/launcher | 12,000 | 25 | Creates a cloud of reflective particles that stops beam weapons from passing through. | | | | | |

## Engine Slot

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-efficient-engine-mk1.png) | **Efficient Engine MK1** | engine | 5,000 | 35 | Increases fuel efficiency of the fleet. |
| ![](images/equipment/eq-efficient-engine-mk2.png) | **Efficient Engine MK2** | engine | 10,000 | 60 | Increases fuel efficiency of the fleet. |
| ![](images/equipment/eq-efficient-engine-mk3.png) | **Efficient Engine MK3** | engine | 20,000 | 85 | Increases fuel efficiency of the fleet. |
| ![](images/equipment/eq-impulse-engine-mk1.png) | **Impulse Engine MK1** | engine | 4,200 | 30 | Increases maxium speed. |
| ![](images/equipment/eq-impulse-engine-mk2.png) | **Impulse Engine MK2** | engine | 8,000 | 55 | Increases maxium speed. |
| ![](images/equipment/eq-impulse-engine-mk3.png) | **Impulse Engine MK3** | engine | 18,000 | 115 | Increases maxium speed. |
| ![](images/equipment/eq-jump-engine-mk1.png) | **Jump Engine MK1** | engine | 5,000 | 35 | Increases jump range of the fleet. |
| ![](images/equipment/eq-jump-engine-mk2.png) | **Jump Engine MK2** | engine | 10,000 | 60 | Increases jump range of the fleet. |
| ![](images/equipment/eq-jump-engine-mk3.png) | **Jump Engine MK3** | engine | 20,000 | 85 | Increases jump range of the fleet. |

## Reactor Slot

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-l50-reactor-booster.png) | **L50 Reactor Booster** | large/reactor | 5,500 | 0 | Increases max energy. |
| ![](images/equipment/eq-l60-reactor-booster.png) | **L60 Reactor Booster** | large/reactor | 5,500 | 0 | Increases max energy. |
| ![](images/equipment/eq-large-charging-reactor.png) | **Large Charging Reactor** | large/reactor | 30,000 | 120 | Improves energy charging rate. |
| ![](images/equipment/eq-large-expanded-reactor.png) | **Large Expanded Reactor** | large/reactor | 32,000 | 0 | Increases base energy. |
| ![](images/equipment/eq-m30-reactor-booster.png) | **M30 Reactor Booster** | medium/reactor | 5,500 | 0 | Increases max energy. |
| ![](images/equipment/eq-m40-reactor-booster.png) | **M40 Reactor Booster** | medium/reactor | 5,500 | 0 | Increases max energy. |
| ![](images/equipment/eq-medium-charging-reactor.png) | **Medium Charging Reactor** | medium/reactor | 15,000 | 60 | Improves energy charging rate. |
| ![](images/equipment/eq-medium-expanded-reactor.png) | **Medium Expanded Reactor** | medium/reactor | 14,000 | 0 | Increases base energy. |
| ![](images/equipment/eq-s10-reactor-booster.png) | **S10 Reactor Booster** | small/reactor | 5,500 | 0 | Increases max energy. |
| ![](images/equipment/eq-s20-reactor-booster.png) | **S20 Reactor Booster** | small/reactor | 5,500 | 0 | Increases max energy. |
| ![](images/equipment/eq-small-charging-reactor.png) | **Small Charging Reactor** | small/reactor | 4,500 | 35 | Improves energy charging rate. |
| ![](images/equipment/eq-small-expanded-reactor.png) | **Small Expanded Reactor** | small/reactor | 5,500 | 0 | Increases base energy. |

## Shield Slot

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-adaptive-shield-mk1.png) | **Adaptive Shield MK1** | shield | 5,000 | 25 | Improves shield strength. |
| ![](images/equipment/eq-adaptive-shield-mk2.png) | **Adaptive Shield MK2** | shield | 10,000 | 50 | Improves shield strength. |
| ![](images/equipment/eq-adaptive-shield-mk3.png) | **Adaptive Shield MK3** | shield | 20,000 | 100 | Improves shield strength. |
| ![](images/equipment/eq-deflector-shield-mk1.png) | **Deflector Shield MK1** | shield | 5,000 | 25 | Increases shield damage reduction. |
| ![](images/equipment/eq-deflector-shield-mk2.png) | **Deflector Shield MK2** | shield | 10,000 | 50 | Increases shield damage reduction. |
| ![](images/equipment/eq-deflector-shield-mk3.png) | **Deflector Shield MK3** | shield | 20,000 | 100 | Increases shield damage reduction. |
| ![](images/equipment/eq-reinforced-shield-1000.png) | **Reinforced Shield 1000** | shield | 5,000 | 100 | Improves shield strength. |
| ![](images/equipment/eq-reinforced-shield-200.png) | **Reinforced Shield 200** | shield | 5,000 | 20 | Improves shield strength. |
| ![](images/equipment/eq-reinforced-shield-400.png) | **Reinforced Shield 400** | shield | 5,000 | 40 | Improves shield strength. |
| ![](images/equipment/eq-reinforced-shield-600.png) | **Reinforced Shield 600** | shield | 5,000 | 60 | Improves shield strength. |
| ![](images/equipment/eq-reinforced-shield-800.png) | **Reinforced Shield 800** | shield | 5,000 | 80 | Improves shield strength. |
| ![](images/equipment/eq-shield-charger-mk1.png) | **Shield Charger MK1** | shield | 5,500 | 25 | Improves shield regeneration. |
| ![](images/equipment/eq-shield-charger-mk2.png) | **Shield Charger MK2** | shield | 13,000 | 55 | Improves shield regeneration. |
| ![](images/equipment/eq-shield-charger-mk3.png) | **Shield Charger MK3** | shield | 25,000 | 130 | Improves shield regeneration. |

## Armor Slot

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-bulk-armor-mk1.png) | **Bulk Armor MK1** | armor | 6,500 | 20 | Increases overall hull percentage points. |
| ![](images/equipment/eq-bulk-armor-mk2.png) | **Bulk Armor MK2** | armor | 15,000 | 40 | Increases overall hull percentage points. |
| ![](images/equipment/eq-bulk-armor-mk3.png) | **Bulk Armor MK3** | armor | 45,000 | 80 | Increases overall hull percentage points. |
| ![](images/equipment/eq-plate-armor-200.png) | **Plate Armor 200** | armor | 5,500 | 25 | Increases hull hit points. |
| ![](images/equipment/eq-plate-armor-400.png) | **Plate Armor 400** | armor | 12,000 | 50 | Increases hull hit points. |
| ![](images/equipment/eq-plate-armor-800.png) | **Plate Armor 800** | armor | 25,000 | 100 | Increases hull hit points. |
| ![](images/equipment/eq-reactive-armor-mk1.png) | **Reactive Armor MK1** | armor | 8,000 | 30 | Increases hull damage resistance. |
| ![](images/equipment/eq-reactive-armor-mk2.png) | **Reactive Armor MK2** | armor | 18,000 | 60 | Increases hull damage resistance. |
| ![](images/equipment/eq-reactive-armor-mk3.png) | **Reactive Armor MK3** | armor | 40,000 | 120 | Increases hull damage resistance. |

## Offense Slot

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-beam-amplifier.png) | **Beam Amplifier** | offense | 12,000 | 60 | Improves beam weapons damage. |
| ![](images/equipment/eq-missile-amplifier.png) | **Missile Amplifier** | offense | 15,000 | 60 | Improves missile weapons damage. |
| ![](images/equipment/eq-projectile-amplifier.png) | **Projectile Amplifier** | offense | 12,000 | 60 | Improves projectile weapons damage. |
| ![](images/equipment/eq-weapons-control-system.png) | **Weapons Control System** | offense | 8,500 | 40 | Improves weapon cycle rates. |
| ![](images/equipment/eq-weapons-targeting.png) | **Weapons Targeting** | offense | 10,000 | 55 | Improves weapon damage. |

## Defense Slot

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-harden-armor.png) | **Harden Armor** | defense | 10,000 | 100 | Increase damage reduction for a short time. |
| ![](images/equipment/eq-redundant-systems.png) | **Redundant Systems** | defense | 10,000 | 25 | Increases subsystem damage resistance. |
| ![](images/equipment/eq-system-recovery.png) | **System Recovery** | defense | 20,000 | 45 | Slowly repairs subsystem damage over time. |

## Support Slot

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-advanced-astrometrics.png) | **Advanced Astrometrics** | support | 35,000 | 100 | Greatly increases detection range for new sectors and distant signals. |
| ![](images/equipment/eq-advanced-cargo.png) | **Advanced Cargo** | support | 10,000 | 30 | Improves cargo storage capacity. |
| ![](images/equipment/eq-advanced-sensors.png) | **Advanced Sensors** | support | 11,000 | 85 | Greatly increases sensor range. |
| ![](images/equipment/eq-cargo-container.png) | **Cargo Container** | support | 5,000 | 15 | Improves cargo storage capacity. |
| ![](images/equipment/eq-expanded-cargo.png) | **Expanded Cargo** | support | 2,500 | 5 | Improves cargo storage capacity. |
| ![](images/equipment/eq-improved-astrometrics.png) | **Improved Astrometrics** | support | 15,000 | 55 | Increase detection range for new sectors and distant signals. |
| ![](images/equipment/eq-improved-sensors.png) | **Improved Sensors** | support | 5,000 | 40 | Increase sensor range. |
| ![](images/equipment/eq-prospecting-scanner.png) | **Prospecting Scanner** | support | 15,000 | 62.5 | Analizes the mineral composition of asteroids to determine the exact contents. |
| ![](images/equipment/eq-shield-transfer.png) | **Shield Transfer** | support | 10,000 | 62.5 | Transfers shield strength to the friendly target. |
| ![](images/equipment/eq-stationlink-interface.png) | **StationLink Interface** | support/stationLink | 250,000 | 150 | Allows station trading and upgrade interactions without needing to dock. |

## Hangar Slot
Give the slot the `hangar` tag. Custom squadrons from [Custom Fighters](Custom-Fighters) go here too.

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-boarding-bay.png) | **Boarding Bay** | hangar/ignoreShields | 20,000 | 250 | Launches a shuttle that invades and disables enemy subsystems or repairs friendly systems. |
| ![](images/equipment/eq-bomber-bay.png) | **Bomber Bay** | hangar/bomber | 15,000 | 75 | Launches a squadron of missile bombers. |
| ![](images/equipment/eq-fighter-bay.png) | **Fighter Bay** | hangar/fighter | 10,000 | 50 | Launches a squadron of beam interceptors. |
| ![](images/equipment/eq-gunship-bay.png) | **Gunship Bay** | hangar/gunship | 30,000 | 75 | Launches a squadron of cannon gunships. |
| ![](images/equipment/eq-miner-bay.png) | **Miner Bay** | hangar/miner | 15,000 | 75 | Launches a squadron of mining drones. |

## Special Equipment
Special weapons and abilities. Give the slot the `special` tag. These can't be swapped out by players in the ship config.

| | Name | Tags | Cost | Energy | Description |
|---|---|---|---|---|---|
| ![](images/equipment/eq-dual-burst-cannons.png) | **Dual Burst Cannons** | special | 30,000 | 112.5 | Accurate particle cannons. |
| ![](images/equipment/eq-gravity-snare.png) | **Gravity Snare** | special | 15,000 | 37.5 | Captures the target in a slowing beam. |
| ![](images/equipment/eq-guardian-shield.png) | **Guardian Shield** | special | 40,000 | 0 | Large coverage protective shield. |
| ![](images/equipment/eq-havok-burst.png) | **Havok Burst** | special | 45,000 | 150 | Large volley scatter particle cannon. |
| ![](images/equipment/eq-ion-missile.png) | **Ion Missile** | special | 15,000 | 112.5 | Tracking anti shield missile. |
| ![](images/equipment/eq-lancer-beam.png) | **Lancer Beam** | special/ignoreShields | 25,000 | 150 | Shield piercing beam. |
| ![](images/equipment/eq-longshot-array.png) | **Longshot Array** | special | 10,000 | 150 | Long range beam weapon. |
| ![](images/equipment/eq-missile-barrage.png) | **Missile Barrage** | special | 25,000 | 150 | Large volume missile volley. |
| ![](images/equipment/eq-missile-guidance.png) | **Missile Guidance** | special | 15,000 | 37.5 | Improves missile tracking. |
| ![](images/equipment/eq-missile-redirect.png) | **Missile Redirect** | special | 15,000 | 22.5 | Redirects enemy missiles to target. |
| ![](images/equipment/eq-mounted-railgun.png) | **Mounted Railgun** | special | 40,000 | 120 | Fires an accurate hyper kinetic projectile. |
| ![](images/equipment/eq-multi-lock-missiles.png) | **Multi-Lock Missiles** | special | 50,000 | 150 | Fires a volley of missiles at all targets in the area. |
| ![](images/equipment/eq-particle-cannon.png) | **Particle Cannon** | special | 45,000 | 150 | Semi-accurate particle cannon burst. |
| ![](images/equipment/eq-rapid-railgun.png) | **Rapid Railgun** | special | 65,000 | 150 | Near instant cycling railgun limited only by energy capacity. |
| ![](images/equipment/eq-shield-swap.png) | **Shield Swap** | special | 25,000 | 250 | Swaps shield health with target. |
| ![](images/equipment/eq-torpedo-launcher.png) | **Torpedo Launcher** | special | 25,000 | 150 | Fires a high damage tracking torpedo. |

## Bridges
Use one of these in ModShip's **Bridge Name**. Small bridges suit corvettes and destroyers, medium suit frigates and cruisers, large suit battlecruisers and up.

* h1 small
* h1b small
* h2 small
* h3 small
* h4 small
* h5 med
* h6 med
* h7 large
* h8 large
* hi3 small
* hi6 med
* holo cic

See [Stock Ships](Stock-Ships) for the bridge, stats and slots of each stock ship.

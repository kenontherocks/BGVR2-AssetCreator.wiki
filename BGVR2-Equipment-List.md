# List Of Equipment Names For Use With Slots
Use the name before the "-" in a ModSlot's **Default Equipment**. Everything after the "-" is the item's tags, for reference when setting up the slot's tags. A slot takes an item when the item has all of the slot's tags, so a `small` + `turret` slot takes any small turret.

This list is from the game data the AssetCreator ships with (`Assets/AssetCreator/Data/bgvr2-moddata.json`, game data 0.257). The Mod Builder's **Validate** checks your defaults against that file.

## Turrets
* HBT - large/beam/turret (Heavy Beam Turret)
* HBT2P - large/beam/turret (Heavy Pulse Beam Turret)
* HCT2B - large/cannon/turret (Heavy Burst Cannon Turret)
* HCT3 - large/cannon/turret (Heavy Cycling Cannon Turret)
* HRT - large/rail/turret (Heavy Railgun Turret)
* LACT - small/turret (Light Auto Cannon Turret)
* LBT - small/beam/turret (Light Beam Turret)
* LBT2P - small/beam/turret (Light Pulse Beam Turret)
* LCT - small/cannon/turret (Light Cannon Turret)
* LCT2B - small/cannon/turret (Light Burst Cannon Turret)
* LCT4 - small/cannon/turret (Light Cycling Cannon Turret)
* LMT2 - small/missile/turret (Light Missile Turret)
* LPDBT - small/pd/beam/turret/utility (Light Point Defense Beam Turret)
* LUTM - small/beam/turret/utility/mining (Light Mining Turret)
* MBT - medium/beam/turret (Medium Beam Turret)
* MBT2P - medium/beam/turret (Medium Pulse Beam Turret)
* MCT - medium/cannon/turret (Medium Cannon Turret)
* MCT2B - medium/cannon/turret (Medium Dual Cannon Turret)
* MCT3B - medium/cannon/turret (Medium Tripple Cannon Turret)
* MICT - medium/ion/cannon/turret (Medium Ion Cannon Turret)
* MRT - medium/rail/turret (Medium Railgun Turret)

## Launchers
* Ablative Chaff - small/launcher
* HML3B - large/missile/launcher (Heavy Burst Launcher)
* HML5 - large/missile/launcher (Heavy Missile Launcher)
* LML - small/missile/launcher (Light Missile Launcher)
* LML3B - small/missile/launcher (Light Volley Missile Launcher)
* LRL - small/rocket/launcher (Light Rocket Launcher)
* MML3 - medium/missile/launcher (Medium Missile Launcher)
* MML6B - medium/missile/launcher (Medium Volley Missile Launcher)
* Scattering Cloud - small/launcher

## Engine Slot
* Efficient Engine MK1 - engine (Increases fuel efficiency of the fleet)
* Efficient Engine MK2 - engine (Increases fuel efficiency of the fleet)
* Efficient Engine MK3 - engine (Increases fuel efficiency of the fleet)
* Impulse Engine MK1 - engine (Increases maxium speed)
* Impulse Engine MK2 - engine (Increases maxium speed)
* Impulse Engine MK3 - engine (Increases maxium speed)
* Jump Engine MK1 - engine (Increases jump range of the fleet)
* Jump Engine MK2 - engine (Increases jump range of the fleet)
* Jump Engine MK3 - engine (Increases jump range of the fleet)

## Reactor Slot
* L50 Reactor Booster - large/reactor (Increases max energy)
* L60 Reactor Booster - large/reactor (Increases max energy)
* Large Charging Reactor - large/reactor (Improves energy charging rate)
* Large Expanded Reactor - large/reactor (Increases base energy)
* M30 Reactor Booster - medium/reactor (Increases max energy)
* M40 Reactor Booster - medium/reactor (Increases max energy)
* Medium Charging Reactor - medium/reactor (Improves energy charging rate)
* Medium Expanded Reactor - medium/reactor (Increases base energy)
* S10 Reactor Booster - small/reactor (Increases max energy)
* S20 Reactor Booster - small/reactor (Increases max energy)
* Small Charging Reactor - small/reactor (Improves energy charging rate)
* Small Expanded Reactor - small/reactor (Increases base energy)

## Shield Slot
* Adaptive Shield MK1 - shield (Improves shield strength)
* Adaptive Shield MK2 - shield (Improves shield strength)
* Adaptive Shield MK3 - shield (Improves shield strength)
* Deflector Shield MK1 - shield (Increases shield damage reduction)
* Deflector Shield MK2 - shield (Increases shield damage reduction)
* Deflector Shield MK3 - shield (Increases shield damage reduction)
* Reinforced Shield 1000 - shield (Improves shield strength)
* Reinforced Shield 200 - shield (Improves shield strength)
* Reinforced Shield 400 - shield (Improves shield strength)
* Reinforced Shield 600 - shield (Improves shield strength)
* Reinforced Shield 800 - shield (Improves shield strength)
* Shield Charger MK1 - shield (Improves shield regeneration)
* Shield Charger MK2 - shield (Improves shield regeneration)
* Shield Charger MK3 - shield (Improves shield regeneration)

## Armor Slot
* Bulk Armor MK1 - armor (Increases overall hull percentage points)
* Bulk Armor MK2 - armor (Increases overall hull percentage points)
* Bulk Armor MK3 - armor (Increases overall hull percentage points)
* Plate Armor 200 - armor (Increases hull hit points)
* Plate Armor 400 - armor (Increases hull hit points)
* Plate Armor 800 - armor (Increases hull hit points)
* Reactive Armor MK1 - armor (Increases hull damage resistance)
* Reactive Armor MK2 - armor (Increases hull damage resistance)
* Reactive Armor MK3 - armor (Increases hull damage resistance)

## Offense Slot
* Beam Amplifier - offense (Improves beam weapons damage)
* Missile Amplifier - offense (Improves missile weapons damage)
* Projectile Amplifier - offense (Improves projectile weapons damage)
* Weapons Control System - offense (Improves weapon cycle rates)
* Weapons Targeting - offense (Improves weapon damage)

## Defense Slot
* Harden Armor - defense (Increase damage reduction for a short time)
* Redundant Systems - defense (Increases subsystem damage resistance)
* System Recovery - defense (Slowly repairs subsystem damage over time)

## Support Slot
* Advanced Astrometrics - support
* Advanced Cargo - support (Improves cargo storage capacity)
* Advanced Sensors - support (Greatly increases sensor range)
* Cargo Container - support (Improves cargo storage capacity)
* Expanded Cargo - support (Improves cargo storage capacity)
* Improved Astrometrics - support
* Improved Sensors - support (Increase sensor range)
* Prospecting Scanner - support
* Shield Transfer - support (Transfers shield strength to the friendly target)
* StationLink Interface - support

## Hangar Slot
Give the slot the `hangar` tag. Custom squadrons from [Custom Fighters](Custom-Fighters) go here too.
* Boarding Bay - hangar
* Bomber Bay - hangar/bomber (Launches a squadron of missile bombers)
* Fighter Bay - hangar/fighter (Launches a squadron of beam interceptors)
* Gunship Bay - hangar/gunship (Launches a squadron of cannon gunships)
* Miner Bay - hangar/miner (Launches a squadron of mining drones)

## Special Equipment
Special weapons and abilities. Give the slot the `special` tag. These can't be swapped out by players in the ship config.
* Dual Burst Cannons - special (Accurate particle cannons)
* Gravity Snare - special (Captures the target in a slowing beam)
* Guardian Shield - special (Large coverage protective shield)
* Havok Burst - special (Large volley scatter particle cannon)
* Ion Missile - special (Tracking anti shield missile)
* Lancer Beam - special (Shield piercing beam)
* Longshot Array - special (Long range beam weapon)
* Missile Barrage - special (Large volume missile volley)
* Missile Guidance - special (Improves missile tracking)
* Missile Redirect - special (Redirects enemy missiles to target)
* Mounted Railgun - special (Fires an accurate hyper kinetic projectile)
* Multi-Lock Missiles - special (Fires a volley of missiles at all targets in the area)
* Particle Cannon - special (Semi-accurate particle cannon burst)
* Rapid Railgun - special
* Shield Swap - special (Swaps shield health with target)
* Torpedo Launcher - special (Fires a high damage tracking torpedo)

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

## Stock Ships
For reference, the bridge each stock ship uses:

* Gunship Corvette - h2 small (corvette)
* Corvette - h1 small (corvette)
* Mining Frigate - hi3 small (mining/frigate/civil)
* Heavy Corvette - h1b small (corvette)
* Rail Cutter - h1b small (destroyer)
* Missile Destroyer - h4 small (destroyer)
* Light Destroyer - h3 small (destroyer)
* Missile Frigate - h5 med (frigate)
* Cargo Frigate - hi3 small (frigate/transport/cargo/civil)
* Shield Frigate - h4 small (frigate)
* Assault Frigate - h5 med (frigate)
* Armored Carrier - h6 med (carrier/frigate)
* Escort Frigate - h4 small (frigate)
* Utility Barge - hi6 med (cruiser/transport/civil)
* Heavy Frigate - h6 med (frigate)
* Barrage Cruiser - h5 med (cruiser)
* Escort Carrier - h5 med (carrier/cruiser)
* Super Freighter - hi6 med (cruiser/transport/cargo/civil)
* Bulk Cruiser - hi6 med (cruiser/transport/cargo/civil)
* Assault Cruiser - h6 med (cruiser)
* Missile Cruiser - h5 med (cruiser)
* Rail Cruiser - h6 med (cruiser)
* Heavy Cruiser - h5 med (cruiser)
* Guardian Cruiser - h6 med (cruiser)
* Battlecruiser - h8 large (battlecruiser)
* Fleet Carrier - h7 large (carrier/cruiser)
* Assault Carrier - h7 large (battlecruiser/carrier)
* Battle Carrier - h8 large (carrier/battleship)
* Battleship - h7 large (battleship)
* Heavy Carrier - h6 med (battlecruiser/carrier)
* Dreadnought - h8 large (dreadnought)

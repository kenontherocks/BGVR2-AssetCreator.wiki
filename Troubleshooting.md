# Troubleshooting - this ain't working, wtf
Here are some things to check if something is not working right. Run **Validate** in the Mod Builder first, it catches most of these.

### My model is pink in the game, wtf
A material is missing or isn't using a URP shader. Use **Universal Render Pipeline/Lit**, Simple Lit or Unlit, and make sure every mesh has a material.

### My ship only shows up in one eye in VR, wtf
Same thing: a custom shader. Switch to a standard URP shader.

### My ship isn't in the game, wtf
* Check **Options > Mods > Load mods** is on.
* Check the folder: `mods\my-ship\mod.json` has to sit right inside the mod's folder, not a folder deeper.
* Check the ship's **Factions** include the faction whose shipyard you're at.
* Look in `Player.log` (in `AppData\LocalLow\SpaceOwl Games\BattleGroupVR2`) for mod errors.

### My ship turned into a stock destroyer, wtf
A save or fleet has your ship, but your mod isn't installed or didn't load. The game puts a stock destroyer in its place until the mod is back.

### Validate says body must stay at position 0, rotation 0, scale 1
Reset **body**'s transform, then move, rotate or scale your model inside it instead.

### Validate says my default equipment doesn't exist
The name has to match the [BGVR2 Equipment List](BGVR2-Equipment-List) exactly, or the **Title** of one of your mod's weapons or fighters.

### Validate says my bridge isn't a stock bridge
Pick one from the [bridge list](BGVR2-Equipment-List#bridges).

### No Quest bundle got built, wtf
Install **Android Build Support** for Unity 6000.2.9f1 in Unity Hub (Installs, gear icon, Add modules), then restart Unity.

### My turrets don't turn, wtf
Your weapon model needs a child called **turret** under **body**, and firepoints called **fp1**, **fp2**... under the barrel.

### My turrets are floating off the hull, wtf
The turret spawns exactly at the slot's position, so move the slot onto the hull. Check the slot isn't scaled or rotated strangely.

### My shield bubble is tiny/huge, wtf
Press **Auto Size** in the Mod Builder. Ship Size sets the shield bubble.

### Ships can't dock at my station, wtf
Add **ModDock** points under **body** with the blue arrow pointing away from the hull, and make sure the approach line isn't going through your station.

### AUTOSIGN can't find Steam, wtf
Start Steam and sign in, then try again. AUTOSIGN is optional anyway.

# Join the Discord
Modding support: https://discord.gg/4aCZ56W

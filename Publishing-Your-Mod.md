# Publishing To mod.io
BattleGroupVR2 uses mod.io for both PC and Quest. Players browse and install mods from **Options > Mods > Browse** without leaving the game.

### 1) Build your mod for both platforms
In the Mod Builder, tick **Windows (PCVR)** and **Android (Quest)** and press **BUILD MOD**. You get two upload files in the `Mods` folder:
* `my-ship-windows.zip`
* `my-ship-oculus.zip`

### 2) Sign in on mod.io and open the BattleGroupVR2 page
### 3) Add a new mod
Use your `preview.png` as the logo, then write a summary and description.

### 4) Upload the files
* `my-ship-windows.zip` as a file for the **Windows** platform
* `my-ship-oculus.zip` as a file for the **Oculus** platform

### 5) Submit
New mods may be reviewed before players can see them.

# Updating Your Mod
1. Bump **Mod Version** on ModShip (or **Version** on a crew pack).
2. Build again.
3. Upload both new zips.

Keep the **Class Id** the same, or players' saves lose your ship.

# Game Updates
Each mod remembers which ModKit version built it. The game loads mods with the same major version, so a mod built with ModKit 1.4 still loads in a game on 1.11. If the major version changes, grab the new AssetCreator and rebuild.

# Join the Discord
Modding support: https://discord.gg/4aCZ56W

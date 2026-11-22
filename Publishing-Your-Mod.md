# Publishing To mod.io
BattleGroupVR2 uses mod.io for both PC and Quest. Players browse and install mods from **Options > Mods > Browse** without leaving the game.

### 1) Build your mod for both platforms
In the Mod Builder, tick **Windows (PCVR)** and **Android (Quest)** and press **BUILD MOD**. You get two upload files in the `Mods` folder:
* `my-ship-windows.zip`
* `my-ship-oculus.zip`

### 2) Sign in on mod.io and open the BattleGroupVR2 page
Go to [mod.io/g/bgvr2](https://mod.io/g/bgvr2), sign in, then press **Add > Mod** at the top right.

### 3) Create the mod profile
![](images/modio-add-mod.png)

* **Mod name** and **Summary** are required. The summary is the one-paragraph blurb players see in the in-game browser.
* **Mod listing image** is the logo. Use your `preview.png` from the build (16:9, at least 512x288).
* **Description** is the long text on the mod's page. Say what the ship is, its role and anything special about it.

Further down, pick the **Type** tag that matches the `type` in your mod.json: **Ship**, **Weapons**, **Bridge**, **Mission** (missions and campaigns), **Crew** or **Music**. The in-game mods list (**Options > Mods**) filters by this tag with the filter button next to Prev/Next. Untagged mods only show under **All** and **Other**.

If your mod may go in a mod.io collection, tick **Allow in collections** under **Community options**. Mods created through the mod.io API have it off.

Then pick the visibility:

![](images/modio-add-mod-tags.png)

Choose **Private** while you test, so only you and your team can see it. Switch to **Public** when it's ready. Press **Create Mod**, then go through **Add media** (screenshots) and **Reuse permissions**.

### 4) Upload the files
The last step is **Upload file(s)**. You can also get there later from your mod's settings: **Files > Add a new file**.

![](images/modio-add-file.png)

Upload each zip as its own file and tick only its platform:
* `my-ship-windows.zip` with **Windows** ticked
* `my-ship-oculus.zip` with **Oculus** ticked

![](images/modio-add-file-details.png)

Put the same **Version** you set in the Mod Builder, and list your changes in **Changelog**. Agree to the terms and upload.

### 5) Check both platforms are live
Once both files are uploaded and scanned, the File manager shows a tick under **Win** for the Windows zip and under **Oculus** for the Quest zip:

![](images/modio-file-manager.png)

New mods may be reviewed before players can see them. After that, players find your mod in **Options > Mods > Browse**, and the game downloads the right file for their platform.

# Updating Your Mod
1. Bump **Mod Version** on ModShip (or **Version** on a crew pack).
2. Build again.
3. Upload both new zips.

Keep the **Class Id** the same, or players' saves lose your ship.

# Game Updates
Each mod remembers which ModKit version built it. The game loads mods with the same major version, so a mod built with ModKit 1.4 still loads in a game on 1.11. If the major version changes, grab the new AssetCreator and rebuild.

# Join the Discord
Modding support: https://discord.gg/4aCZ56W

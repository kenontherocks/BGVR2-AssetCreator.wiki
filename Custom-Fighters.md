# Making A Custom Fighter Squadron
A fighter squadron is a hangar item like the stock Fighter Bay. The craft are still the game's fighters with the same AI, formations and co-op, only the model, engine glow, stats and weapon change.

### 1) Create a fighter from the template
Select your ship prefab, then **Tools > BGVR2 > New Fighter From Template**. This makes a placeholder craft and a laser for it next to your ship, and adds both to the ship's **Fighters** and **Weapons** lists.

### 2) Put your model in
![](images/fighter-scene.png)
![](images/fighter-hierarchy.png)

```
My Fighter Wing    ModFighter
├─ body            your model, nose along +Z, about 10-20m long
├─ engine flares   optional, empty points at the nozzles
└─ holo            optional, low poly copy for the holomap
```
Keep each craft under about 3,000 triangles. Six or more fly at once.

To make the **holo** model, select the prefab and use **Tools > BGVR2 > Make Holo Model (selected fighter)**.

### 3) Fill out ModFighter
* **Archetype**: Fighter (dogfighter), Bomber (anti-ship missiles) or Gunship (heavier cannons)
* **Title** is the hangar item's name, and what you type into the hangar slot's **Default Equipment**
* **Cost**, **Health**, **Speed**: 0 uses the stock value
* **Squadron Size**: craft per squadron, up to 12 (stock is 6)
* **Weapon**: a stock small weapon like `LBT`, `LCT` or `LML`, or one of your mod's weapons
* Death sounds, an engine loop, and flare colour options
* **Hit Radius** (meters) is the sphere around the craft that shots have to hit. Leave it at 0 to keep the stock sphere (6 m for fighters, 7 m for bombers and gunships). To fill it in from your model, right-click the **ModFighter** component and pick **Fit Hit Radius To Model**, or select one or more fighter prefabs and use **Tools > BGVR2 > Fit Fighter Hit Radius (selected prefabs)**. Both measure the renderers under **body**. The scene view draws the radius as a green wire sphere. Try it on the **Sample Fighter Wing** from [Samples](Samples).

> [!WARNING]
> **If your mod's weapons are mainly projectiles (bolts, cannons) rather than beams or missiles, make fighter hit radii huge, several times the model's size, or almost nothing will ever hit your fighters.**

The **ModFighter** inspector shows the same warning at the top, with your model's radius (half its longest side) and buttons that set **Hit Radius** to the model radius, x2 or x4.

### 4) Give your ship a hangar
Add a slot with the `hangar` tag and set its **Default Equipment** to your squadron's **Title**.

# Join the Discord
Modding support: https://discord.gg/4aCZ56W

# Making Custom Bridge Crew
A crew pack replaces how the crew at the bridge consoles look. They keep their voices and chatter, and play the game's own seated animation on your model. Players pick a pack in **Options > Mods > Bridge crew**.

### 1) Start a crew pack
**Tools > BGVR2 > New Crew From Template**. This makes `Assets/Workspace/my-crew/` with a **crew-pack** asset and a template crew member. Fill in the crew-pack asset: Pack Id (lowercase letters, numbers and dashes), Pack Name, Version, Author and Description.

### 2) Import your character
Your model needs a Humanoid rig: select the model file, go to **Rig** and set **Animation Type** to **Humanoid**. Check that the bone mapping is green.

### 3) Set up the crew prefab
![](images/crew-scene.png)

* The root holds **ModCrew** and an **Animator** with your model's avatar. The game swaps in its own animations.
* Feet at the root's origin, facing **+Z** toward the console.
* Between 1.5m and 2.1m tall.
* No lights or cameras.

On **ModCrew**:
* **Crew Id**: unique inside the pack
* **Display Name**: shown in menus
* **Roles**: which consoles they sit at. **Helm** (pilot, front of the bridge), **Tactical**, **Coms**, or **Misc** for every other console. If a pack has nobody for a role, its other crew fill in.
* **Gender** picks the voice for Misc crew. Helm, Tactical and Coms keep their own voices.

### 4) Add more crew
Open the Mod Builder's crew section and press **Add crew model** for each character. Every crew prefab in the pack folder goes in the pack.

### 5) Check the fit
**At console** drops a crew member onto a stand-in console and chair at the game's real size, so you can see if they float, sink or clip.

### 6) Build it
![](images/builder-crew.png)

**Validate**, **Preview**, then **BUILD CREW PACK**. Install and publish it the same way as a ship.

### Keep them light
Up to nine crew sit on a bridge at once:
* Under 15,000 triangles (30,000 is the hard limit)
* 2 materials or fewer
* 2 skinned meshes or fewer
* 75 bones or fewer (drop finger, face and twist bones)
* Textures 2048px or smaller

# Join the Discord
Modding support: https://discord.gg/4aCZ56W

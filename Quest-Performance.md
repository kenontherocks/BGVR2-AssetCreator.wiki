# Quest Performance
Quest players see dozens of ships at once on a phone chip, so one heavy mod drops the frame rate for everyone in the battle. **Validate** warns you about these budgets.

## Budgets
* **Ships**: 60,000 triangles for everything under **body**
* **Fighter craft**: about 3,000 triangles each
* **Textures**: 2048px max
* **Bridge crew**: see [Custom Bridge Crew](Custom-Bridge-Crew)

## Do
* Run **Merge Meshes**, then **Generate LODs** on every ship. Merging cuts your ship to one draw call per material, and the LODs are what the game shows most of the time. Low and Medium graphics settings use the lower detail LODs, and the holomap uses the lowest.
* Use as few materials as you can. Pack textures into one atlas where possible.
* Use URP Lit or Simple Lit.
* Keep colliders simple, a few boxes.
* Test on a Quest if you have one. A ship that's fine on PC can still be too heavy there.

## Don't
* Use custom shaders. They show pink or render in one eye.
* Put lights in your model, or use **Add Light** on bolts for rapid-fire weapons.
* Use 4K textures.
* Leave lots of separate meshes under **body** without merging them.

# Join the Discord
Modding support: https://discord.gg/4aCZ56W

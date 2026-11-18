# Making A Custom Station
A station is a ship that doesn't move, offers a stock station's services, and can show up in the open world in place of a stock station. Set up your model the same way as a ship first: [How To Make A Custom Ship](How-To-Make-A-Custom-Ship).

### 1) Start from a ship
**Tools > BGVR2 > New Ship From Template** and put your station model under **body**.

### 2) Make it a station
On **ModShip**:
* Change the **Tags** from `ship` to `station`.
* Set **Max Speed** to 0.
* Leave **Bridge Name** empty. Stations don't have a bridge.

Engine and reactor slots aren't needed. You can still give a station turrets.

### 3) Add a ModStation component to the root
* **Profile** picks which stock station's services it offers:
  * **Admin**: missions, recruiting, market or repair, insurance
  * **Mining**: shipyard, equipment, repair, market
  * **Refinery**: refinement, equipment, repair
  * **Trading Post**: market, missions, equipment or recruiting
  * **Shipyard**: ships, repair, equipment, build and rebuild
  * **Smuggler Outpost**: black market, missions
* **Appear In Open World**: when a sector makes a station of this type, it sometimes uses yours instead.
* **Open World Chance**: how often that happens, 0 to 1. 0.25 is one in four.

### 4) Add docking points
![](images/station-scene.png)
![](images/station-hierarchy.png)

The **Sample Station** in [Samples](Samples) has one dock of each kind.

Ships dock at empty objects under **body** that have a **ModDock** component. The game puts its standard dock at each one.
* Put the point on the hull where ships should dock.
* Rotate it so the **blue arrow (+Z) points away from the station**. That's the way ships come in. The scene view draws a 300m approach line, keep it clear of your own hull.
* **Public Dock**: any ship can dock. Turn it off for a player-only dock.
* **Hide Visual**: hides the standard dock model and vents. Ships still dock there as usual. Use this when your model has its own docking bay or arm.

### 5) Build it
Same as a ship: Mod Builder, **Validate**, **Preview**, **BUILD MOD**. Stations cost 3x a ship with the same stats when **Auto Stats** is on.

# Join the Discord
Modding support: https://discord.gg/4aCZ56W

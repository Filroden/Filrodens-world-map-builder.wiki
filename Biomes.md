> Part of [[Map Making Tools]]

# Biomes (Climate)

Biomes are generated automatically depending on the latitude, terrain, temperature profile and moisture profile. It also accounts for prevailing wind patterns, tracking geographical orographic lift (rain shadows). Once generated, the biomes can be edited by the user.

![Biomes](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tool-biomes.png)

## Climate Settings

- **Global Temperature:** Determine how warm or cold the overall global climate is. Lower the value to create ice worlds and raise it to create desert worlds.
- **Season:** Determine the current season. Set a value of 0 for Spring/Autumn, and a value of -1 or 1 for Summer/Winter (by hemisphere).

## Moisture Settings

- **Global Moisture:** Determine how wet or dry the overall climate is.
- **Scale:** Determine the "size" of the moisture distribution, from large consistent areas to very changeable and detailed variations within small areas.

## Edit Biomes

Use the edit tools to place your own biomes. Brush tools work similarly to brush tools in graphics packages.

- **Brush Size:** The radius of the brush tool.
- **Brush Strength:** How quickly the brush is applied.
- **Brush Feather:** How much the brush is blended with the surrounding terrain. Feathering increases towards the edges of the brush.
- **Select Biome**: Select which biome type to paint. The list is grouped by placement (see [Biome placement](#biome-placement)), and includes Deep Ocean, Shallow Ocean and Pack Ice as well as any custom biomes you have created in [[Style Library]]. A biome is only painted where its placement allows: an underwater biome only on the seabed, a land biome only on land.
- **Erase Biome**: A separate brush icon next to **Paint Biome**. Switches the brush to clear a hand-painted or Pack Ice biome override back to whatever the terrain would normally calculate there, without needing to repaint over it with another biome.

## Custom Biome Auto-Generation Rules

Painting is great for one-off touches, but if you want a custom biome to appear automatically, wherever the map's elevation, moisture and temperature happen to produce the right climate, give it its own auto-generation rules instead. Once a custom biome has rules, it takes part in procedural generation exactly like a built-in biome.

Open the **Biome Rule Editor** from the button in this sidebar (you'll need at least one custom biome created first - see [[Style Library]]). It lists every custom biome you've created, followed by the module's built-in default biomes shown greyed out at the bottom for reference.

![Custom Biomes Rules](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tools-biomes-custom-rules.png)

- **Rows and ranges:** Each biome can have one or more rules, listed top to bottom - the first rule whose elevation, moisture and temperature ranges all match a given point wins. Drag a range's handles to set its bounds; click the small **+** next to a track to add a second, independent range on that one axis, or the small **×** on a range once there's more than one to remove it again.
- **When to add a range vs. a whole new rule:** If only one axis genuinely needs a second band (say, a biome that suits both very cold and very hot temperatures, but only at high elevation with low moisture either way), add a second range on that axis alone with the **+** next to its track. If more than one axis needs to change together (cold-and-dry in one combination, hot-and-wet in another), use **+ Add independent rule** instead to add a whole new row, so the two combinations can't cross-match each other.
- **Elevation zone quick-picks:** **Underwater**, **Lowland**, **Upland**, **Highland** and **Mountain** buttons snap a range straight onto that named band, relative to the map's own sea level (shown as a dashed reference line on the elevation track). These are just a shortcut for dragging - the numbers themselves are all that's stored, so the bands are a helpful guide rather than a hard rule.
- **Priority:** Use the up/down arrows next to a custom biome's name to move its rules earlier or later in the evaluation order relative to your other custom biomes' rules.
- **Defaults are a guaranteed fallback:** the built-in biomes always stay active underneath your custom rules, so there's no way to leave part of the map without a biome. If none of your rules match a given point, it simply falls back to whichever default biome would normally apply there.
- **Preview Rule Coverage:** the small eye icon button next to the **Biome Rule Editor** button doesn't open anything - hover over it instead, and every area of the current map currently relying on a default biome (rather than one of your own rules) highlights in magenta. Release to clear the highlight. This is checked against your map's actual generated terrain, so "no highlights" means no gaps on this map with its current settings - reseeding or changing the climate sliders can still expose a gap elsewhere.
- **Accept or Cancel:** changes only take effect once you click **Accept**, which also updates the map immediately. **Cancel** (or closing the dialogue) discards everything you changed. Rule changes don't use up a step in the map's undo/redo history, the same as any other generation setting - use **Cancel** if you want to back out of an edit in progress.

## Biome placement

Every biome has a placement, which decides where on the map it can appear:

- **Land only:** on dry land. Most built-in biomes.
- **Underwater only:** on the bed of the sea or a lake, seen through the water. Deep Ocean and Shallow Ocean are underwater biomes, placed by the depth of the water unless you paint over them.
- **Overwater only:** on top of the water, hiding the seabed beneath it. Pack Ice is an overwater biome, and forms wherever the water is cold enough to freeze.
- **Land and underwater**, or **Land and overwater:** on dry land and on or under the water.

Set a custom biome's placement with the **Placement** setting when editing it in [[Style Library]]. Painting and auto-generation rules only place a biome where its placement allows, and it is never shown anywhere else: a rule for an underwater biome is skipped on land, so the next matching rule applies there instead. Custom biomes made before version 3.0.0 are land biomes, or land and overwater biomes if they were set to render solid over water.

The **Biome Layers** button in the map controls turns land biomes (including overwater biomes such as Pack Ice) and sea biomes on and off separately (see [[Map Canvas]]).

> The biome brush cannot yet paint underwater or overwater biomes onto lakes, but auto-generation rules and the default biomes do reach them. A land biome painted over a lake is not shown on it.

---

Next: **[[Terrain Features]]** — rivers respond to the terrain and biome moisture, so they're generated after these.

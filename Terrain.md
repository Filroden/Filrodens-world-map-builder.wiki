> Part of [[Map Making Tools]]

# Terrain

The terrain is generated automatically based on your chosen **Generation Engine** (see [[Creating and Managing Maps]]). Once the base topography is established, it can be freely sculpted using the terrain brushes.

**Terrain Tools for the Standard Terrain Procedural Engine**

![Terrain (for Standard engine)](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tool-terrain.png)

### Engine Parameters

Depending on your selected engine, different sliders will be available to tune the procedural generation:

- **Global Settings (Standard / Flat only)**
  - **Sea Level:** Set the baseline sea level. This updates the map to show the new coastline. (Note: Advanced (Tectonics) and Guided engines handle sea level mathematically to preserve tectonic and vector boundaries).

- **Map Transform (Standard only)**
  - Use the zoom and nudge buttons to change your position in the infinite procedural model. Both groups feature a central reset button to return you to the original coordinates.

- **Topographical Detail (Standard only)**
  - **Detail:** Determines how smooth or intricate the rocky detail of the model will be. Higher values take longer to generate but yield highly detailed textures.
  - **Stretch:** Higher values stretch mid-elevations while compressing high and low elevations, allowing for larger, flatter plains.

- **Tectonic Generation (Advanced (Tectonics) v2 only)**
  - **Tectonic Plates:** Controls the number of tectonic plates. Each plate is either buoyant continental crust or sinking ocean floor, so the plates decide where the continents lie. Where plates collide they raise mountain ranges on land and trenches at sea; where they pull apart they open rift valleys on land and mid-ocean ridges at sea. Changing the number of plates reshapes the continents, but adding or removing a single plate changes only a small part of the map.
  - **Continental Grouping:** Adjusts the balance of land and sea. Higher values flood more of the map; lower values leave more land and merge landmasses together.

- **Coastline (Advanced (Tectonics) v2 and Guided v2)**
  - **Coastal Fracture:** Bends and distorts the edges of the continents. Higher values create undulating bays, inlets, peninsulas and small islands, while lower values keep landmasses rounder and smoother. This is the main control over the shape of the coast.
  - **Land**
    - **Coastal Plains:** The width of a band of low, gently rolling land along the coast before the land starts to rise. Set to 0 to let the terrain rise straight from the shore.
    - **Continent Scale:** How far inland the land takes to reach its full height, beyond the **Coastal Plains**. Lower values create steep coastal mountains; higher values create broad, gradual slopes. Islands smaller than this rise over their own size instead, so they still have hills.
  - **Sea**
    - **Continental Shelf:** The width of a band of shallow sea along the coast, beyond which the seabed falls steeply to the deep ocean floor. Set to 0 for coasts that drop straight into deep water.
    - **Ocean Scale:** How far out the seabed takes to fall to the deep ocean floor, beyond the **Continental Shelf**. Lower values create abrupt drops into deep water; higher values create broad, gradual slopes and shallower seas between nearby coasts.
    - **Mid-Ocean Ridges:** How high the mid-ocean ridges rise from the deep ocean floor. On Guided maps they run down the middle of the ocean between continents (small islands do not create them); on Advanced (Tectonics) maps they form where plates pull apart under the ocean. Set to 0 for a flat ocean floor.
  - **Land & Sea**
    - **Detail:** Adds high-frequency detail. Low values create rolling hills; high values create jagged, rocky peaks.
    - **Erosion:** Determines the physical size of the features. Low values give rugged features while high values create smoother, eroded terrain.

  **Coastal Fracture**, **Coastal Plains**, **Continental Shelf**, **Continent Scale** and **Ocean Scale** are all measured against a map 1,000 pixels across and scaled to your map's size, so the same values give the same world at any resolution (a larger map simply adds finer detail). For the band widths, each 0.1 is 10 pixels on a 1,000 pixel map. None of these settings except **Coastal Fracture** moves the coastline itself.

- **Older maps (Advanced (Tectonics) v1 and Guided v1)**
  - Maps made before version 3.0.0 of the module keep the settings they were made with until you update them (see [Updating Older Maps](Creating-and-Managing-Maps#updating-older-maps)). Both show **Coastal Fracture**, **Continental Shelf** (which dictates the steepness of the coastal drop-off into the ocean, rather than a band width), **Detail** and **Erosion**. Guided v1 has a single **Continent Scale**, which controls how far inland the terrain must travel before reaching its maximum peak height and also affects the coastline. Advanced (Tectonics) v1 has **Tectonic Plates** (which adds mountain ridges and valleys without significantly changing the coastline) and **Continental Grouping**. The coastline settings on these maps are fixed sizes in pixels, so they have less effect the larger the map.

> **Tip on Performance:** Keep the **Detail** slider at the default (or lower) for rapid prototyping. Increase it to 8 or 10 right before exporting the final image to yield highly detailed textures. For the Advanced (Tectonics) and Guided engines, the heavy macro-math means generation takes longer than on the Standard engine, but the results are highly realistic. Since version 3.0.0 this work is shared between your computer's processor cores, so even large maps usually generate in a few seconds.

### Edit Terrain

Regardless of the engine used to generate the base map, you can always use the non-destructive edit tools to manually sculpt the topography. Brush tools work similarly to those in standard graphics packages:

- **Brush Size:** The radius of the brush tool.
- **Brush Strength:** How quickly the brush is applied.
- **Brush Feather:** How much the brush is blended with the surrounding terrain. Feathering increases towards the edges of the brush.

**Brush Strength** and **Brush Feather** are hidden while the **Roughen Terrain** brush is selected, since it always lays the same texture.

**Brush Modes:**

- **Raise Terrain:** This brush increases the elevation of the terrain beneath it.
- **Lower Terrain:** This brush reduces the elevation of the terrain beneath it.
- **Smooth Terrain**: This brush pulls the ground towards the average of the ground around it, flattening fine detail (including any roughness) while keeping broader shapes. At full **Brush Strength** one pass removes most fine detail; repeated passes flatten larger shapes too. Like **Roughen Terrain**, it never moves the coastline: land stays land and sea stays sea, so you can smooth right up to and across a coast.
- **Roughen Terrain**: This brush gives the ground a fine, natural texture. It only ever adds the texture once: going over ground that is already rough changes nothing, and it fades out at the edge of the brush so a roughened patch blends into the ground around it. **Smooth Terrain** removes the texture and **Roughen Terrain** puts it back. **Raise Terrain** and **Lower Terrain** keep whatever texture the ground has. The texture fades out towards the coast so it never moves the coastline, and it is laid out across the world rather than the map, so a roughened area looks the same on a regional map (with finer detail added).
- **Slope Up**: This brush takes the starting elevation and then increases elevation as you move away from that point.
- **Level Terrain**: This brush levels the terrain to match the elevation where you first click, smoothly feathering into the surrounding landscape. The levelled ground keeps the same fine texture **Roughen Terrain** gives, so it looks flat rather than featureless; use **Smooth Terrain** afterwards if you want it perfectly smooth.
- **Slope Down**: This brush takes the starting elevation and then decreases elevation as you move away from that point.

> **Note:** **Smooth Terrain** and **Level Terrain** changed in version 3.0.0 of the module. Strokes painted before then replay exactly as they were painted, so existing maps do not change; only new strokes use the new behaviour.

---

Next: **[[Biomes]]** — biomes depend on the terrain, so it's worth sculpting terrain first.

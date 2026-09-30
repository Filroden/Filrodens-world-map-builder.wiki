# Creating and Managing Maps

### Generating a New Map

![Creating a New Map](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tool-create-new-map.png)

1. On the **Create New Map** tool, select your preferred **Generation Engine**.

   > **Important:** The generation engine is only responsible for creating the initial base terrain. Once the base map is generated, all other tools (terrain brushes, biomes, hydrology, regions, infrastructure, and labels) function identically across all models. Regional maps can be created from maps made with any engine except the original Guided v1 and Advanced (Tectonics) v1 (see [Updating Older Maps](#updating-older-maps)).

2. Enter a map seed or generate a random seed, set the map resolution and the latitude range it represents, and click **Create New Map**.

   > **Note:** If you have unsaved changes on the existing map you will be prompted to save or discard them.

3. [Optional] Select a grid to display. By default, the grid layer is disabled in the map canvas controls. To see the grid, simply toggle the grid icon in the map controls. The grid size can't go below 20 pixels, the smallest grid Foundry allows; a map saved with a smaller grid opens with a 20 pixel grid.

Creating a new map will procedurally generate a terrain, moisture and temperature model for the world, and calculate appropriate biomes. It is recommended that you work through each map tool in turn to edit the map — see **[[Getting Started]]** for a suggested order.

### Choosing a Generation Engine

- **Standard:** Creates endless, classic procedural terrain.
  - When to use: Best for rapid prototyping, infinite panning/scrolling to find the perfect landmass, and when you intend to zoom in and extract high-resolution Regional Maps.

- **Advanced (Tectonics):** Simulates tectonic plates, which decide where the continents lie. Each plate is either buoyant continental crust or sinking ocean floor. Where plates collide they raise mountain ranges on land and trenches at sea; where they pull apart they open rift valleys on land and mid-ocean ridges at sea. Coastlines are shaped in the same way as Guided maps, with inlets, bays and small islands.
  - When to use: Best for creating realistic, world-scale maps with natural geological formations when you don't have a particular shape in mind. Change the seed or the number of plates until you find continents you like. Does not support infinite panning.

- **Guided:** Allows you to draw vector shapes using the **Draw Land Mask** and **Draw Ocean Mask** (lakes/inland seas) tools. The engine generates procedural terrain inside your vector boundaries, resulting in landmasses where you drew them, but with highly organic, domain-warped coastlines. Mid-ocean ridges rise between your continents. If you would rather not start from a blank map, the module can draw random shapes, or a whole random map, for you to edit (see [Drawing Guided Land Masses](#drawing-guided-land-masses)).
  - When to use: Best when you have a specific world shape in mind (e.g., recreating an existing campaign map or drawing a specific archipelago) but want the engine to handle the realistic texturing and coastal erosion. Does not support infinite panning.

- **Flat:** Generates a blank canvas just above sea level.
  - When to use: Best when you want to hand-paint the entire world from scratch using the terrain brushes.
  - **Textured ground:** With Flat selected, the **Create New Map** tool shows a **Textured ground** checkbox. Tick it, then select **Create New Map**, to start with a fine, natural texture instead of perfectly flat ground (the same texture the **Roughen Terrain** brush gives, see [[Terrain]]). **Smooth Terrain** removes it and **Roughen Terrain** puts it back.

#### Engine versions

The Guided and Advanced (Tectonics) engines show a version number in the **Generation Engine** list, for example **Guided v2** or **Advanced (Tectonics) v2**. New maps always use the latest version. When you open a map made with an earlier version, the list shows the version that map was made with, and the map keeps generating exactly as it always has until you choose to update it (see [Updating Older Maps](#updating-older-maps)).

- **Advanced (Tectonics) v2** is a new engine. Advanced (Tectonics) v1 (the original tectonic engine) builds different terrain from the same seed and settings.
- **Guided v2** places land where your land masks are, as Guided v1 does, but shapes the coast and the ocean differently: deeper oceans, a band of shallow sea and a band of coastal plains along the coast, separate scales for land and sea, and mid-ocean ridges. Its coastline settings are also measured against a 1000 pixel map and scaled to your map's size, so the same settings give the same world at any resolution. See [[Terrain]] for the settings.

### Drawing Guided Land Masses

If you choose the **Guided** engine, you need to draw the shapes the terrain generates inside. This is done from the **Create New Map** tool, using the **Land Masks** section that appears once Guided is selected.

1. Click **Edit Land Mask** to enter edit mode. A toolbar appears above the map.
2. Choose which kind of shape you're about to draw with the two buttons at the left of the toolbar:
   - **Draw Land Mask (+)** — the engine generates a landmass inside this shape.
   - **Draw Ocean Mask (-)** — cuts a hole out of the guided terrain instead, for inland seas, lakes, or carving a bay or strait out of a land shape you've already drawn.
3. Click on the canvas to place nodes and build up the polygon. Right-click to finish the shape, or simply click the land or ocean button to switch modes - either one finishes your current shape automatically before starting the next. A shape needs at least three nodes: if you stop drawing before then, it is discarded.
4. Repeat for as many land and ocean shapes as you need. Overlapping shapes are fine - an ocean shape cuts into whatever land shapes are underneath it. You can drag any node to reshape a mask, or hold `Shift` and drag any node to move the whole mask.
   - To get started quickly, let the module draw shapes for you with the two buttons after the land and ocean buttons:
     - **Random Shape** (shuffle icon) adds one random shape of the type you have selected. Some shapes run off the edge of the map. With **Draw Ocean Mask (-)** selected, the shape is always placed over existing land, so there must be some land on the map first.
     - **Random Map** (globe icon) adds a whole map of land and sea: landmasses as land shapes, with ocean shapes for the lakes and inland seas inside them. Usually more of the map is land than sea.
   - Both add to the shapes already on the map rather than replacing them, and each click can be undone in one step. The new shapes are ordinary land masks, so you can move their nodes, delete them, or draw your own alongside them.
5. Each shape appears in the **Land Masks** list in the sidebar, with a green line if it is land or a red line if it is ocean. From the list you can zoom to a shape, edit its details, or delete it individually. Use the **Delete All Land Masks** button below the list to clear every shape at once and start over.
6. To rename a shape, or change it from land to ocean (or the other way round), click its **Edit Details** button in the list, or double-click any of its nodes on the canvas. Give it a name and choose its type in the dialogue that opens.
7. Click **Finish Editing** when you're done. The engine regenerates terrain inside your land shapes with organic, domain-warped coastlines, and treats ocean shapes as ocean or lake.

> **Tip:** Your land masks set where the land is, not what it looks like. To change the look of the terrain, such as how broken up the coastline is, how wide the coastal plains and shallow seas are, or how high the land rises, use the next tool, [[Terrain]].

Land masks are one of the things the base terrain is built from, so the whole map's terrain is regenerated after each change to one (see the [[FAQ]] for what does and does not regenerate the whole map). On a large map this can take a few seconds. To place or drag several nodes without waiting after each one, click the pause toggle in the toolbar (next to the **Apply Changes** button) to pause automatic terrain generation. Your changes are then collected, and applied when you click **Apply Changes** or turn the toggle back on. Automatic generation is always turned back on when you finish editing or change tool.

### Generating Regional Maps

It is possible to create new, high-resolution maps based on a cropped area of existing maps. All terrain edits and vector features are preserved, and the new maps are nested as children under their parent map in the manager. The regional map adds finer detail to the coastlines, terrain and biome borders as you zoom in, while keeping the overall shape of the world. It also keeps a copy of the parent's terrain just beyond its left and right edges, so rain shadows along those edges fall as they do on the parent: a regional map whose edge cuts through a mountain range still has the range's rain shadow, even though the range itself is outside the map. (Regional maps made before version 3.0.0 have no such copy, and updating them cannot add one. To get it, create the regional map again from its parent.)

> **Note:** Once created, the new regional map and the original map are completely independent of each other. Changes to one will not affect the other.

Regional maps can be created from Standard, Flat, Guided v2 and Advanced (Tectonics) v2 maps. A map made with Advanced (Tectonics) v1 or Guided v1 must be updated first (see [Updating Older Maps](#updating-older-maps)).

1. With the existing map loaded, open the crop window:
   - **Standard, Flat and Advanced (Tectonics) maps:** select the **Create Regional Map from Existing Map** button at the bottom of the **Create New Map** tool.
   - **Guided maps:** select **Edit Land Mask**, then the crop button in the toolbar (after the land, ocean and random buttons). All of the parent's land masks are copied into the regional map, including any that lie outside the crop, so land that extends beyond the crop still generates as it does on the parent.

   This will open a toolbar and display a crop window.

2. In the toolbar, change the resolution of the width of the new map (height will be calculated automatically).

3. On the map canvas, drag the corners of the crop window to resize it, and drag it into position. The toolbar will update to show the calculated map resolution and the new latitude ranges of the map. When you let go of the crop window it snaps to the map's grid (unless the map is gridless), so the new map's grid lines up exactly with the original's: its top-left corner moves to the nearest grid corner (on a hex grid, the nearest point where the hex pattern repeats, every two rows or columns), and its size is adjusted very slightly so the new grid is the original's scaled up. The new map's height follows from the crop's shape.

   ![Map Crop Tool](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/map-crop-tool.png)

4. Once you are happy, click the **Generate Map** button. If the map has never been saved, or has unsaved changes, you will first be asked to save it: a regional map is listed under the saved map it was created from, and is created from the map as you see it, so the saved map must match. You will then be asked for a new map name. The map will then be created and saved. You can load it in the **Manage Maps** tool (see [[Map Management Tools]]) where it will appear as a child of the original map.

5. Fine tune points of interest pins and labels. Points of Interest pins (infrastructure) and labels will be positioned at the same centred position of the original map but because the font/icon size is smaller (relative to the map) they will now be slightly offset.

### Updating Older Maps

Version 3.0.0 of the module introduced new terrain engines (see [Engine versions](#engine-versions)), replaced fault lines with new tectonic features (see [[Terrain Features]]) and fixed how rain shadows are placed on regional maps. Maps made before then are never changed without asking: they keep generating exactly as they did until you choose to update them.

#### The update dialogue

When you load a map that an update would change, a dialogue opens and lists exactly what would change for that map:

- **Advanced (Tectonics) v1 maps:** the map is rebuilt with Advanced (Tectonics) v2, which is a new engine. The continents, coastlines, mountain ranges and oceans are built afresh from the same seed and settings, and nothing of the current layout is kept (land may become sea and sea may become land). Everything you placed on the map (pins, routes, regions, labels, rivers and terrain brush strokes) stays exactly where it is, so it may no longer fit the new land. Only update a tectonic map you are happy to rework.
- **Guided v1 maps:** your land masks stay the same, but the coast and ocean are shaped by Guided v2: oceans become deeper, **Continental Shelf** becomes the width of a band of shallow sea, a new **Coastal Plains** setting adds a band of low land along the coast, and mid-ocean ridges rise between continents. The new **Ocean Scale** setting starts at your current **Continent Scale** value. If the map is not 1000 pixels across, its coastline settings are also scaled to its size, and **Coastal Fracture** is lowered (the dialogue shows the old and new values) to keep your coastline close to its current shape.
- **Regional maps:** the map is brought into line with its parent. Rain shadows were placed too far downwind on older regional maps, so some forests, grasslands and deserts move to match the parent map. Standard regional maps may also gain finer terrain detail, such as more intricate coastlines, without changing the overall shape of the land. Any fault lines and hotspot chains are widened to their width on the parent map and drawn at its scale (they were narrower than on the parent, with their texture and volcanoes at a different scale). A regional map is only offered the update if it would actually change.
- **Maps with fault lines:** the fault lines are converted into the new tectonic features: convergent faults become simple mountain ranges, divergent faults become rifts, and hotspots become hotspot chains running from their oldest volcano to their youngest. Slip faults are removed, since there is no equivalent tectonic feature. The converted features look different from the originals, so check them after updating and adjust their settings as needed. A Standard or Flat map with fault lines is offered the update for its fault lines alone.

Choose **Update Map** to apply the update, or **Keep Original** to leave the map as it is.

> **Important:** The update is not saved automatically. After updating, check the map: if you are happy with it, save it to keep the update; if not, reload the map without saving and it returns to exactly how it was.

#### Keeping the original

If you keep the original, the map continues to work exactly as before, with its original engine and settings. You can go on editing, saving and exporting it as normal. The only thing you cannot do is create a regional map from an Advanced (Tectonics) v1 or Guided v1 map, since a new regional map always uses the latest engines and would not match it. On these maps the crop button is unavailable (on a Guided v1 map its tooltip explains why), and updating the map makes it available.

The dialogue opens each time you load the map. To stop it, tick **Don't ask again for this map** before closing the dialogue. This choice is saved to the map straight away, even if you don't save your other changes.

#### Updating later

If a map can be updated, an **Update Map to latest engine(s)** button appears at the top of the **Create New Map** tool. It applies the same update as the dialogue, whether or not you chose **Don't ask again for this map**, and, as with the dialogue, you need to save the map to keep it.

Maps that an update would not change (for example, Standard and Flat maps that are not regional maps) are never offered one, and work exactly as they always have.

---

See also: **[[Map Making Tools]]** for sculpting the terrain once it's generated, and the [[FAQ]] for tips on working at higher resolutions.

# Creating and Managing Maps

### Generating a New Map

![Creating a New Map](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tool-create-new-map.png)

1. On the "Create New Map" tool, select your preferred Generation Engine.

   > Important: The generation engine is only responsible for creating the initial base terrain. Once the base map is generated, all other tools (terrain brushes, biomes, hydrology, regions, infrastructure, and labels) function identically across all models. The only tool restricted by your choice of engine is the "Generate Regional Map" feature, which is only supported by the Standard and Flat engines.

2. Enter a map seed or generate a random seed, set the map resolution and the latitude range it represents, and click "Create New Map".

   > Note: If you have unsaved changes on the existing map you will be prompted to save or discard them.

3. [Optional] Select a grid to display. By default, the grid layer is disabled in the map canvas controls. To see the grid, simply toggle the grid icon in the map controls.

Creating a new map will procedurally generate a terrain, moisture and temperature model for the world, and calculate appropriate biomes. It is recommended that you work through each map tool in turn to edit the map — see **[[Getting Started]]** for a suggested order.

### Choosing a Generation Engine

- **Standard:** Creates endless, classic procedural terrain.
  - When to use: Best for rapid prototyping, infinite panning/scrolling to find the perfect landmass, and when you intend to zoom in and extract high-resolution Regional Maps.

- **Advanced (Tectonic):** Simulates tectonic plates that crash together to form supercontinents, ocean trenches, and mountain ridges, before upscaling and fracturing the coastlines.
  - When to use: Best for creating realistic, massive world-scale maps with natural geological formations. Does not support Regional Map extraction or infinite panning.

- **Guided:** Allows you to draw vector shapes using the "Add Land" and "Remove Land" (lakes/inland seas) tools. The engine generates procedural terrain inside your vector boundaries, resulting in landmasses where you drew them, but with highly organic, domain-warped coastlines.
  - When to use: Best when you have a specific world shape in mind (e.g., recreating an existing campaign map or drawing a specific archipelago) but want the engine to handle the realistic texturing and coastal erosion. Does not support Regional Map extraction or infinite panning.

- **Flat:** Generates a blank canvas just above sea level.
  - When to use: Best when you want to hand-paint the entire world from scratch using the terrain brushes.

### Drawing Guided Land Masses

If you choose the **Guided** engine, you need to draw the shapes the terrain generates inside. This is done from the Scene tool (the same "Create New Map" tool), using the Land Masks section that appears once Guided is selected.

1. Click **Edit Land Mask** to enter edit mode.
2. Choose which kind of shape you're about to draw:
   - **Add Land** — the engine generates a landmass inside this shape.
   - **Remove Land** — cuts a hole out of the guided terrain instead, for inland seas, lakes, or carving a bay or strait out of an Add Land shape you've already drawn.
3. Click on the canvas to place nodes and build up the polygon. Right-click to finish the shape, or simply click Add Land or Remove Land to switch modes - either one finishes your current shape automatically before starting the next.
4. Repeat for as many Add and Remove shapes as you need. Overlapping shapes are fine - a Remove shape cuts into whatever Add shapes are underneath it.
5. Each shape appears in the Land Masks list in the sidebar, where you can zoom to it or delete it individually. Use the **Delete All Land Masks** button below the list to clear every shape at once and start over.
6. Click **Finish Editing** when you're done. The engine regenerates terrain inside your Add shapes with organic, domain-warped coastlines, and treats Remove shapes as ocean or lake.

### Generating Regional Maps

It is possible to create new, high-resolution maps based on a cropped area of existing maps. All terrain edits and vector features are preserved, and the new maps are nested as children under their parent map in the manager.

> **Note:** Once created, the new regional map and the original map are completely independent of each other. Changes to one will not affect the other.

1. With the existing map loaded, select the "Create Regional Map from Existing Map" button at the bottom of the "Create New Map" tool. This will open a toolbar and display a crop window.

2. In the toolbar, change the resolution of the width of the new map (height will be calculated automatically).

3. On the map canvas, drag the corners of the crop window to resize it, and drag it into position. The toolbar will update to show the calculated map resolution and the new latitude ranges of the map.

   ![Map Crop Tool](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/map-crop-tool.png)

4. Once you are happy, click the "Generate Map" button. You will be asked for a new map name. The map will then be created and saved. You can load it in the [[Map Management Tools]] "Manage Maps" tool where it will appear as a child of the original map.

5. Fine tune river positions, points of interest pins and labels.
   - The additional terrain detail is likely to create new routes for rivers so you may need to edit the terrain slightly to allow rivers to continue their original paths.
   - Points of Interest pins (infrastructure) and labels will be positioned at the same centred position of the original map but because the font/icon size is smaller (relative to the map) they will now be slightly offset.

---

See also: **[[Map Making Tools]]** for sculpting the terrain once it's generated, and the [[FAQ]] for tips on working at higher resolutions.

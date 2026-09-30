# Module Settings

## 3D View

Use the **3D View** tool to see your 2D cartography in 3D. The map is draped over your custom topography as you see it on the map canvas: biomes on land and on the seabed, the water coloured by depth with your water settings, and rivers (custom rivers included) painted onto the ground. Lakes lie flat at their surface, and Pack Ice sits on top of the sea. Layers you have turned off in the map controls stay off, and the **Water** layer also removes the sea's surface. Slopes are shaded by the scene's own lighting rather than the map's relief shading. This feature is purely visual and included for fun. It will not update to any changes made until it is toggled again.

> While **3D View** is enabled, the sidebar and map tools are hidden.

## Reference Images

You can load a reference image to act as a guide when creating your map. Please make sure you have permission to use any map used as a reference.

![Reference Images](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tool-reference-image.png)

1. Use the **Reference Image** tool.
2. Select the file using the file picker.
3. Use the mouse `left click` while the reference tool is enabled to quickly move the image and use `SHIFT + Scroll Wheel` to scale it.
4. Use the zoom and D-Pad buttons to fine tune its scale and position.
5. The reference image can be toggled on and off using the tools in the bottom right of the map canvas (see [[Map Canvas]]).

Reference images will be automatically excluded from any export. See the [[FAQ]] for tips on using a reference image to recreate an existing map.

## Map Configuration

You can change some of the map configuration settings.

### Visuals

- **Contour Interval:** Change the elevation interval between contours.
- **Relief Shading:** Shades slopes as if lit from the north-west, so hills, valleys and seabed features stand out, with or without biomes. Higher values give stronger shading, and 0 turns it off. Flat ground is not shaded. The setting is saved with each map, and changing it updates the map straight away (nothing is regenerated).
- **Seabed Relief:** How much of the relief shading still shows through deep water. At 0 the shape of the sea floor fades with depth; at 1 its ridges and trenches stay as sharp as on land.
- **Active Biome Opacity:** Set the opacity of the biome layer when it is the active tool.
- **Inactive Biome Opacity:** Set the opacity of the biome layer when it is not the active tool. This is useful if you want the terrain to be more visible through the biome colours.
- **Region Opacity:** Set the opacity of the regions drawn with the **Regions** tool.

### Water

These settings change how the sea and lakes look, and update the map straight away. They are saved with each map.

- **Water Tint:** The hue of the water, from blue-green through blue to blue-violet. Depth still decides how light or dark the water is.
- **Water Saturation:** How strong the water's colour is.
- **Water Clarity:** How deep you can see into the water. Higher values show more of the seabed and its biomes further from the shore.

### Hydrology

These settings change where rivers rise and how they are drawn (see [[Terrain Features]]). They are saved with each map.

- **Spring Altitude (Min):** How far above sea level the land must be for a river to rise there. Higher values keep river sources to hills and mountains, and away from low plains and the coast.
- **Spring Moisture (Min):** How moist the land must be for a river to rise there. Higher values keep river sources out of drier land, such as deserts.
- **River Width:** Scales how wide every river is drawn. Rivers still start narrow and widen as tributaries join them.
- **River Meander:** How much rivers meander where the land is flat. At 0 they never meander; above 1 they also meander on gentler slopes.

River sources are placed afresh every time the rivers are worked out, so changing **Spring Altitude (Min)** or **Spring Moisture (Min)** moves them straight away. River sources you have added, removed or moved yourself are kept.

> **Note:** the **Max Lake Size** setting has been removed. The largest lake is now the same share of the world at any map size or zoom, so a regional map allows the same lakes as its parent, and a lake that fills up breaks out and its river flows on. Maps made before version 3.0.0 of the module keep the **Max Lake Size** they saved (and the river sources they saved) until you update them (see [[Creating and Managing Maps]]).

### Climate

- **Altitude Cooling Mod:** Sets an altitude above which glaciers form on mountains.
- **Freezing Threshold:** Sets the temperature threshold for when rivers and lakes freeze.

---

See also: **[[Style Library]]** for custom biome colours, Quick Styles, and pin icons (including exporting/importing them), and **[[Map Making Tools]]** for where these settings are used.

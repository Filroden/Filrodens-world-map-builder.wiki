# Map Management Tools

## Exporting to an external PNG

This tool exports a flat PNG image of your map which can be saved and shared anywhere.

1. Use the **Export to PNG** tool found near the bottom of the toolbar to export all *visible* layers as a PNG image. The module will automatically hide any reference image. This is a temporary feature until more export tools are added.

## Exporting to a Scene

This tool exports the map directly into a playable Foundry scene. It will create:

- A base map containing all layers set to **Player** visibility. It will configure the grid, disable token vision, and enable global illumination.
- An overlay map tile containing any layers set to **GM** visibility.
- A journal with a page for every visible feature on the map.
- Map pins for all visible regions and infrastructure features, linked directly to their journal page.
- If the map has a grid, a hidden summary of every grid cell's biome, terrain and other properties, written onto the scene for other modules and game systems to read. This has no effect on anything you see or do in Foundry — see **[[Grid Cell Data]]** if you're building a module or system that wants to use it.

**How to export:**

> **Note:** Re-exporting a map to an existing scene is a non-destructive process for the canvas. It will safely update the background and grid without deleting any walls, lighting, or tokens already placed on the scene. Re-exporting journals will overwrite existing content if that option is selected.

1. Open the **Export to Scene** tool to launch the dialogue.

   ![Scene Export Dialogue](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/export-to-scene.png)

2. Name the scene (defaults to the current map name).
3. Use the folder browser to select a directory in your `world` data folder to save the map images.
4. Select if you want to generate the associated journal and map pins.
5. If updating an existing scene, choose whether to overwrite the existing journal. *(Warning: Overwriting will delete any edits made manually to the journal made directly through normal Foundry tools).*

   ![Exported Scene showing linked journal](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/exported-scene.png)

6. Select if you want to extract the GM-only overlay tile.

When you click **Confirm**, the interface will lock to prevent changes during the extraction process. When completed, your canvas will switch to view the new scene.

> **Note:** FoundryVTT Version 14 offers no way to completely hide map tiles from a GM's view, only from players. The module "Tile Sort" by TheRipper93 enables that feature.

## Saving a Map

1. Use the **Save Map** tool found near the bottom of the toolbar.

   > If the map has not been saved before it will ask for a filename. If it has been saved before it will show the map name in the tooltip. Saved maps are found in the compendium called **Filroden's World Map Builder** as Journals. If the map has been saved before, it will save any changes to the existing map inside the compendium.

2. To keep your changes as a new map instead, use the **Save Map As...** tool next to it. It asks for a name (suggesting the current map's name followed by "(Copy)") and saves the map as a new map in the compendium. The map you loaded is left exactly as it was last saved, and the new map becomes the open map, so any later **Save Map** goes to the new map.

3. Each map is saved as a data file inside the journal. The journal also shows the map's generation and display settings, a count of each kind of feature on the map, and each biome's colour and placement. It is rewritten every time you save the map. **Important:** Save often!

   ![Journal Page for Exported Map](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/map-export-journal.png)

## Loading an Existing Map

![Manage Maps](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tools-manage-maps.png)

1. Use the **Manage Maps** tool to see all saved maps (this is the same list of maps found in the compendium).
2. Click the **Load** button on the map.
3. Alternatively, if you have an exported JSON file, use the button at the bottom of the sidebar to import it.

> **Note:** If the map was made with an earlier version of the module and the latest terrain engines would change it, a dialogue opens once the map has loaded, explaining what would change and offering to update it. Nothing changes unless you choose to update, and an update is only kept if you then save the map. See [Updating Older Maps](Creating-and-Managing-Maps#updating-older-maps) for details.

**Other Tools**: The second button on each map (the "kebab" icon) opens a menu which has the following additional tools:

- **Rename:** Rename the map.
- **Duplicate:** Create a copy of the map. This is useful if you want to create versions of the map for winter and summer.
- **Export JSON:** Export the map data into a JSON file. This allows you to share maps with others.
- **Delete:** Delete the map. This can also be done inside the normal Foundry compendium.

---

See also: **[[Creating and Managing Maps]]** for how Regional Maps appear here as children of their parent map, and for updating maps made with earlier versions of the module.

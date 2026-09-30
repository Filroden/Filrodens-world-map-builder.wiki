# Map Canvas

The main window in the module shows the current map.

Hold `Right Click` (or the middle mouse button) and drag to move the map, and use the `Scroll Wheel` to zoom in and out.

## Canvas Actions Hint

While the mouse is over the map, the bottom left corner (bottom right for right-to-left languages) lists what you can do with the mouse and keyboard at that moment: moving and zooming the map, then the actions of the tool and mode you are using (for example, placing points, finishing a line, or `Shift` + drag to move a whole region). Each action is on its own line and names what it acts on, and the list grows upwards. On a Mac, use `Cmd` wherever the list says `Ctrl`.

While you hold a pin, label, decoration or shape with the mouse, the list changes to show what you can do with it, such as scrolling to rotate a label or `Shift` + scroll to resize it.

In the 3D view, drag to rotate the view, right-drag to pan and scroll to zoom.

## Map Preview Information

As you move the mouse pointer over the map, a display of the elevation, moisture, temperature values and biome type will show in the top left corner of the map.

## Undo / Redo History

- There are undo and redo buttons in the top right corner of the map. These will step back or forward through the global edit history.
- Each button's tooltip shows how many steps are currently available (e.g. "Undo (4)"), and the button is disabled whenever there's nothing left to undo or redo.
- Hovering over the undo or redo button will show which area of the map and what type of feature will be changed if you press it.
- Undo and redo can also be accessed through their standard keyboard shortcuts (for Windows undo is `Ctrl + Z` and redo is `Ctrl + Y` or `Ctrl + Shift + Z`).
- Undo/redo history only covers edits made in your current session - loading a saved map always starts with a clean history, even if the map itself contains a lot of painted detail.

## Map Controls

There are map controls in the bottom right corner of the map (only visible when the mouse is inside the map canvas), in four groups.

![Map Controls](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/map-controls.png)

- The first three icons toggle different views of the map: the player-visible features, GM-visible features and hidden features.
- The **Terrain Layers** and **Biome Layers** buttons each open a list of layers, which you can turn on or off one at a time or all together with **All**:
  - **Terrain Layers:** **Elevation** (the ground's height, and the depth of the water), **Relief Shading** and **Water**.
  - **Biome Layers:** **Land** (land biomes, and biomes that sit on the water such as Pack Ice) and **Sea** (biomes on the seabed).

  A button is fully lit when all of its layers are on, and partly lit (with a dashed border) when only some are. Every layer is on when a map opens, and choosing the **Terrain** or **Biomes** tool turns on the layers that tool works on. Press `Escape` or click elsewhere to close a list.
- The next group of icons toggle different layers on or off: infrastructure, regions, labels and cartography decorations.
- The next three icons toggle specific information layers: contour lines (including the shoreline around the sea), the map grid, a map reference image.
- The final three icons allow you to zoom in and out, and to reset the map so it fills the window.

> **Important:** The toggle states of the layers (including the contours and grid layers) determines what will be exported (either as a PNG or as a scene). See [[Map Management Tools]] for exporting.

---

See also: **[[Getting Started]]** for how the canvas fits into a full mapping session, and **[[Map Making Tools]]** for the editing tools that work on top of it.

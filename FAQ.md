# FAQ

## A note on performance

Terrain, moisture, temperature, biomes and rivers are all calculated from one another, so the module has to keep them consistent after every edit. Since version 2.5.0 it works out what an edit actually changed and recalculates and redraws only that part of the map. The result is identical to regenerating the whole map, only much quicker.

These edits only recalculate the area they change:

- Terrain brush strokes, and undoing or redoing them.
- Adding, moving or deleting fault lines, custom rivers and river source pins (and their nodes), changing a fault's strength, and undoing or redoing any of these.

For example, on a 3210 x 2400 map with over 7,000 brush strokes and 46 custom rivers, finishing a brush stroke or moving a custom river node takes about a fifth of a second. Before 2.5.0 the same edits took six to seven seconds. An edit that changes a large area takes longer because more has to be redrawn. An edit that moves the map's highest point (raising terrain above the current peak, or lowering the peak itself) takes longer still, because land is shaded relative to the highest point and so the whole map has to be redrawn.

These actions still run the full procedural generation engine over the whole map, and replay every terrain brush stroke in order:

- Loading a map.
- Changing the seed, the generation engine, the map size, the sea level, or any of the terrain, climate and river sliders.
- Adding, editing or deleting custom biomes.
- Editing land masks in Guided mode.

The full engine can be computationally heavy, particularly at larger resolutions. Maps of 1000x1000 pixels process very quickly. Maps of 4000x4000 pixels look beautiful, but may take a few seconds to calculate even on powerful PCs. On a map with a long brush history, replaying the strokes is the largest part of that time, and it is about four times faster in 2.5.0 than before.

The questions below go into more detail on specific performance and behaviour quirks. If you want the full technical story of how the changes in 2.5.0 work, it is written up in the [performance write-up on the repository's Discussions page](https://github.com/Filroden/Filrodens-world-map-builder/discussions/25).

## Why do my maps look different in v2+ compared to in v1?

What you are seeing is a difference in how biomes are being procedurally generated as a result of orographic lift (rain shadows caused by mountain ranges). In v1, there was a bug which caused orographic lift to only consider the procedurally-generated elevation model. If you used any tool to edit the terrain (terrain brushes, custom rivers or tectonic faults), these would not be taken into account. In addition, the original strength of the orographic lift was using a fixed value which did not change with the map's resolution or its scale. Both these were fixed in v2. This means procedurally generated biomes will look a little different (more realistic), particularly on maps that have a lot of terrain edits.

Note that because orographic lift is scaled, biomes in regional maps should still look the same as the original map from which they were created.

## Why do some procedural rivers look slightly different after updating to 2.5.0?

When a procedural river reaches a point where several neighbouring pixels are equally low, it has to pick one, and it uses a random number to do so. Before 2.5.0 every river drew its random numbers from one shared sequence, which meant that changing one river (for example by moving a river source pin or editing a fault) gave every river traced after it a different sequence, and rivers all over the map could take new routes. Each river now has its own sequence, which depends only on the map's seed and where that river starts.

The side effect is that on an existing map, a river that had a choice between equally low pixels may now make a different one. The differences are small (I could not see any meaningful difference on any of my maps). If a river you were happy with has moved, you can lock it in place with the Custom River tool (see [[Terrain Features]]).

The benefit is that editing one river, fault or river source pin no longer changes unrelated rivers elsewhere on the map. Only rivers connected to the edit (because they merge with it or drain into the same lake) can change, along with any river whose own path or catchment you have reshaped.

## Why is there a pause after I finish an edit?

When you finish a stroke, move a node or undo an edit, the module waits for two seconds before it recalculates, so that a quick run of edits triggers one recalculation instead of one for each edit. The brush shows its effect as you paint, and the calculations that depend on it (moisture, biomes, rivers and shading) run once you pause. Moving one of the terrain or climate sliders has a shorter pause of under a second. The times quoted in the performance note above do not include this pause.

If you are placing or dragging many nodes and do not want the terrain to update after each one, use the pause toggle in the toolbar of the Terrain Features tool or, in Guided mode, the Scene tool. With the toggle off, changes are collected and applied when you press **Apply Changes** or turn the toggle back on (see [[Terrain Features]]). Pausing lasts only for the current tool and edit session, and turns itself back on when you change tool or finish editing.

## Can I import my own map?

You can bring in any image as a reference (see [[Module Settings]]), and it will be shown as a canvas overlay. You can then use the **Flat** terrain engine to generate a flat landscape slightly higher than sea level. From here, you can use the terrain edit tools to sculpt your topography to match your reference image. Biomes will still be calculated automatically, but these can also be edited using the Biome brush (see [[Biomes]]).

## Will you add the ability to load a Digital Elevation Model (DEM) or a greyscale elevation map to generate the terrain?

No. This is still being considered. The main issue is that for the module to faithfully recreate the map when it is loaded would mean saving the DEM or image with the map. This adds a lot of file size to each map save (which are Foundry Journal pages).

## Why is it taking longer and longer for the terrain to regenerate when I make a new edit?

Before version 2.5.0 this was expected. Once an edit was complete, all terrain brush strokes were replayed in chronological order, so the more strokes you made, the longer every edit took, and hand-drawing an entire map at a high resolution could easily generate thousands of strokes.

From 2.5.0 the module keeps a copy of the terrain with every brush stroke already applied, and updates it as strokes are finished, undone and redone. Ordinary edits no longer replay the history, so the number of strokes on a map no longer slows them down.

The strokes are still replayed in full when the whole map is regenerated (see the note on performance above), so a map with a very long history is slower to load, and slower when you change the seed, the sea level or a slider. Undo can also fall back to a full replay: the module keeps the data it needs to undo strokes within a memory limit (64 MB at most, less on very large maps), and if you have made so many strokes that the data for the oldest ones was dropped, undoing one of those replays the history instead.

## Does the module use more memory than it used to?

Yes. Keeping edits quick means keeping extra copies of the terrain. On a 3210 x 2400 map that is about 38 MB for the copy of the terrain with every brush stroke applied, up to 64 MB for undo data, and a 31 MB working copy used to find what an edit changed, which is released after 30 seconds without an edit. Smaller maps use less. If the browser cannot supply the memory, the module falls back to the slower method instead of failing.

## Do you have any tips for how to improve performance?

Edits are now quick at any resolution, but anything that regenerates the whole map (see the note on performance above) still takes longer the larger the map is. So it is still worth creating your initial terrain map at a lower resolution, such as 1600 x 1200, using the **Standard** or **Flat** terrain engines. This reduces the computational power required to calculate the terrain and biomes while you experiment with the seed, the sliders and the overall shape. Once you have your topography, custom rivers, and tectonic faults (which physically deform the terrain) in place, you can generate a high-resolution regional map from it (see [[Creating and Managing Maps]]). Instead of cropping a small area, expand the crop box to cover the entire map and increase the target resolution. The module will automatically upscale the map, calculating more granular detail while perfectly preserving your custom features. Once you are working at this higher resolution, loading the map and changing the seed or a slider will take proportionally longer, but brush strokes and edits to rivers and faults stay quick.

A few other habits help:

- Make your terrain and slider decisions before your fine-detail brush work, because every slider change regenerates the whole map and replays your strokes.
- Use the pause toggle (see above) when you are placing or dragging many nodes.
- Remember that the time an edit takes grows with the area it changes, so a large sweeping stroke costs more than a small one.

## How can I see how long things are taking?

After every full render, brush stroke, undo, redo, and climate or features refresh, the module writes a summary to the browser console (press F12 to open the developer tools and look for the summary, which follows lines starting with `World Map Builder |`). It lists each phase of the work with its time and its share of the total. If you report a performance problem, including that summary and your map's resolution is very helpful.

## Why did my custom river create a massive, unnatural canyon?

The procedural hydrology engine mathematically forces water to flow downhill. If you draw a custom river route directly over a high mountain range, the engine will cut a gorge deep enough through that terrain to ensure the river never flows upwards. To avoid extreme canyons, try to route your rivers through natural valleys, or use the terrain Lower/Level brushes to flatten the path before drawing the river.

## Why do my rivers suddenly change their path when I edit the terrain?

Procedural rivers (those flowing from the automatically generated springs) calculate the path of least resistance downhill to the coast or a lake. If you use the terrain brushes to raise a hill, carve a valley, or smooth a slope anywhere near a river's path, you alter the underlying topography. The hydrology engine recalculates the most natural route based on your new landscape, which will sometimes divert the water down a new valley.

From version 2.5.0, this only happens to rivers whose path or catchment you have actually reshaped. Editing one river, fault or river source pin no longer changes the routes of unrelated rivers elsewhere on the map.

> Tip: If you need a river to stay in an exact, permanent location regardless of how you sculpt the nearby terrain, use the Custom River tool instead (see [[Terrain Features]]). Custom rivers physically carve their own channels into the landscape, whereas procedural rivers simply adapt to the landscape as it currently exists.

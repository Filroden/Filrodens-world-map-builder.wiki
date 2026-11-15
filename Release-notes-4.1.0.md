# Release notes 4.1.0

Everything that changed in version 4.1.0 of Filroden's World Map Builder. The overview is the one in the module's version history; the sections after it list every feature, improvement and fix.

> ▶ **Watch what's new:** [the 4.1 update video](https://youtu.be/zU7Yp4fWfjQ) (about 2½ min), with narration and subtitles.

## Overview

Version 4.1.0 brings terrain version 3 and makes the land's shape easier to control. The main changes are:

- **Drawn rivers that follow the land:** a custom river winds within a corridor round the line you draw, in a broad valley, like any other river.
- **Hotspot islands with the look of the land:** a hotspot chain's islands are shaped like the rest of the land, with coastal plains and coastlines of their own.
- **Land masks with their own coast:** each Guided land mask can have its own coastal fracture, coastal plains and continental shelf, and masks can be put in order.
- **Custom biomes with their own numbers:** a custom biome opens in the inspector and can give Generate its own farming, open ground, travel cost and raider risk.
- **Advanced (tectonics) is the default engine,** and Standard is renamed Legacy generation.

> Note: new maps are made with terrain version 3. A version 2 map with no hotspot chain, no custom river and no range, rift or subduction zone of three points or more moves to version 3 as it opens, and looks exactly as before. A map with any of these is offered the update in the terrain update dialogue, since they change; until you accept it, it regenerates exactly as before.

## Features

- **Drawn rivers that follow the land:** on a version 3 map, a custom river is traced like any other river, from the higher end of its line, within a corridor around the line you draw, in a broad valley lowered into the land, and widens from a stream to its Width along the line. The river inspector gains **Corridor width** (3 to 15 river widths, 10 by default) and **Cut through high ground**, which cuts a gorge where the line crosses higher ground. Regional maps carry over each river's direction and the flow it enters with.
- **Hotspot islands with the look of the land:** on a version 3 map, a hotspot chain's islands stay where the chain is drawn but are shaped like the rest of the land, with a coastal plain, the terrain's own detail and a coast that wanders with Coastal fracture. The lava-flow texture stays along the coast, the sea floor round them is smooth with narrow shallows, and their summits stay within the land's heights.
- **Custom biomes with their own numbers:** custom biomes now open in the inspector (name, code, colour, placement, Behaves like, the rule editor and Delete), and can give Generate their own numbers with **Own numbers**: a slider each for Farming, Open ground, Travel cost and Raider risk. A number a biome leaves out comes from Behaves like.
- **Land masks with their own coast:** on a Guided map of version 2 or later, each land mask can have its own **Coastal fracture**, **Coastal plains** and **Continental shelf**, set in its inspector, so one coast can be rugged and another smooth, or one shore can have wide shallows and another drop straight into deep water. Each setting follows the map's Terrain panel until you tick it, and where masks overlap, the one lower in the list decides. A mask's settings fade into the land around it, or stop at its edge with **Sharp edge**. The sea takes the settings of the nearest coast. A new type of mask, **Coast only** (a new mode on the bar), adds no land and changes only the coast inside it. A map whose masks have no settings of their own is generated exactly as before.
- **Land masks in order:** the Land masks list now shows the masks in their own order rather than by name, since a mask lies on top of those above it. Drag a mask's grab handle, or press Up or Down on it, to move it.

## Improvements

- **Advanced (tectonics) is the default engine** for new maps, and the web version's first map. The engine list is now Advanced (tectonics), Guided, Flat and Legacy generation, and every engine is named with its terrain version (for example **Guided v3**).
- **Standard is renamed Legacy generation.** A map with no engine saved opens as Legacy generation, exactly as before.
- **Smooth lines that never loop:** on a version 3 map, fault lines, tectonic features and custom rivers follow a curve through their points that no longer loops where two points are close together. Custom rivers are now drawn along the curve their terrain follows rather than as straight lines, and a click on a line is tested against the line as drawn.
- **Coastal fracture slider:** the slider is on a curve, so its low end, where the coastline changes fastest, takes half of its travel. A saved value is kept exactly until the slider moves.
- **Fault line thickness:** now runs up to 15% of the map's width, with a new fault at 5% of it, on the bar and in the inspector; a fault already thicker keeps its thickness. The strength hint explains what strength does for a hotspot chain.
- **Farming and Raider risk:** Farming now scales herds as well as crops, so land that farms nothing feeds no one, and Raiders is renamed **Raider risk**, how readily the people of unheld land turn to raiding.
- **Routes under the trade layer:** every route is drawn fainter while the Trade layer is shown, so hand-placed routes no longer stand out above the trade lines, and at full strength once it is hidden.

## Bug fixes

- **A map keeps the unit its old scale bar named:** a map made before version 4.0.0 now takes its unit exactly as its scale bar named it, Miles included. It is no longer switched to km with a notice when it opens. A map already saved in version 4.0.0 with km keeps km; to call its unit something else, rename it in New map, under Generation.
- **Lock keeps its tick:** the Lock checkbox in the pin, route and region inspectors no longer unticks itself after the inspector redraws.
- **No fill keeps the colour:** clearing No fill on a region, a region style or in Mass edit gives the fill back the colour it had, instead of black.
- **Custom biome lists:** adding, editing or deleting a custom biome now updates the bar's biome list straight away.
- **Raider risk hint:** the hint text is corrected.
- **Updating an original tectonic map:** the terrain update dialogue no longer says it updates to version 2.

## Under the hood

- New terrain version 3 (`FILRODENSWMB.TERRAIN_VERSION.REVISION_3`). Each version 2 rule stays gated at version 2, so version 2 maps regenerate bit for bit.
- New `RiverCorridor` traces version 3 custom rivers; new `CatmullRom` is the one curve helper for the canvas, the click test, fault terrain and river carving (uniform before version 3, centripetal from it).
- New `MaskSettings` works out each mask setting as a field of differences from the map's value, so land no mask reaches is shaped exactly as before; with no mask overriding anything there are no fields at all. New `ListReorder` puts the Land masks list in order.
- `GENERATOR.BIOME_PROPERTIES` lists the biome properties once for the model, the inspector and `MapRules`; new `BiomeEditor` replaces the custom biome dialogue. New `RangeCurve` puts a slider on a power curve. New `FillMemory` keeps a fill's colour through No fill.
- New browser test (`tests/browser`) clicking every inspector checkbox in Chromium.

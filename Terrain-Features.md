> Part of [[Map Making Tools]]

# Terrain Features

- **Rivers and Lakes:** Rivers rise automatically wherever the land is high enough and moist enough, and run downhill to the sea or into another river (see [Rivers and lakes](#rivers-and-lakes)).
- **Custom Rivers:** Draw your own rivers with a line tool. A custom river runs exactly along your line and the ground is shaped into a valley around it (see [Custom rivers](#custom-rivers)).
- **Tectonic Features:** Mountain ranges, subduction zones, rifts and volcanic hotspot chains can be drawn using line tools and layered over your terrain (see [Tectonic features](#tectonic-features)). Maps made before version 3.0.0 of the module use the original fault lines instead (see [Fault lines on older maps](#fault-lines-on-older-maps)).

![Terrain Features](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tool-terrain-features.png)

## Edit Terrain Features

- **Add New River Source:** Click to add a river source of your own. A river rises there whatever the land and climate are like.
- **Draw Custom River:** Draw a line for a river to follow (see [Custom rivers](#custom-rivers)).
- **Draw Fault Line:** Draw a line to add a tectonic feature (or, on older maps, a fault line).

While you edit terrain features, every river source placed automatically is shown as a red ring:

- **Remove a river source:** `CTRL + left-click` (`CMD + left-click` on macOS) the ring. A Removed River Source pin marks the spot, and no river rises there any more. `CTRL + left-click` the pin to bring the river source back.
- **Move a river source:** drag the ring to where you want the river to rise. It becomes a river source of your own at that spot, and a Removed River Source pin is left where it was.

River sources you have added yourself are removed with `CTRL + left-click` and moved by dragging, like any other pin.

For custom rivers:

- **River width:** Choose how wide the river is where it starts (small, medium, large and extra large). It widens further as other rivers join it.

For fault lines:

- **Tectonic Fault Type:** Choose the feature you want to add.
- **Range Style:** Shown when **Mountain Range** is selected (see [Mountain Range](#mountain-range)).
- **Fault Line Thickness:** Choose how far the feature spreads from its line, from 10 to 400 pixels (up to 1,000 in the fault's edit dialogue). For a hotspot chain, this is the width of the band its islands lie in.
- **Fault Line Strength:** Choose how pronounced the feature is: the height of a mountain range or of a subduction zone's volcanoes, the depth of a rift, or the height of a hotspot chain's youngest volcanoes.

Every other setting for a feature is in its edit dialogue: double-click the line, or use its edit button in the side panel's list of fault lines.

For both rivers and fault lines:

- **Toggle Live Terrain Generation:** Toggles live terrain generation on or off. While it is on, the terrain is updated about two seconds after your last edit, so a quick run of edits results in a single update. Only the part of the map that changed is recalculated, so most edits are applied in a fraction of a second, even on large maps.
- **Apply Changes:** When the toggle is off, if any changes are made that could affect the terrain, this button allows them to be manually applied. This helps you create or edit the river or fault lines without constantly generating terrain changes.

Turning live terrain generation off only lasts for the current tool and edit session. It turns itself back on when you change tool or finish editing. Guided mode's land mask toolbar has the same toggle and button (see [[Creating and Managing Maps]]).

## Rivers and lakes

Rivers are worked out from the terrain and climate every time the map is refreshed, so they always match the land as it is now.

- **Where rivers rise:** river sources are placed from the map's seed wherever the land is at least **Spring Altitude (Min)** above sea level and at least as moist as **Spring Moisture (Min)** (both in the **Map Configuration** settings, see [[Module Settings]]). They are not saved with the map: only the river sources you add, remove or move yourself are saved (see [Edit Terrain Features](#edit-terrain-features)). So when you edit the terrain or change these settings, the river sources move with the land straight away, and none rise in the sea.
- **How rivers run:** a river follows the lie of the land downhill until it reaches the sea or joins another river. A river that runs beside another joins it rather than running alongside it.
- **Lakes:** where a river runs into a hollow, water pools into a lake. Once the lake is full, the river breaks out through the lowest ground around it and flows on. A river only ends in a lake in a wide hollow with no outlet for a long way, or leaves the map where its only way out is off the edge. A small hollow below sea level inland, cut off from the sea, is treated as a lake rather than the sea, so a river runs through it.
- **How rivers look:** a river starts narrow at its source and widens as it flows and as tributaries join it. It narrows where it falls steeply, widens where the land is flat, and meanders across plains. A large river widens at its mouth, and can split into a delta where it reaches the sea across flat land. A river is drawn straight across a small pool on its course, and stops at a larger lake.
- **Colour:** rivers are drawn as water, in the same tint as the sea and lakes, and frozen rivers are drawn as ice. They are part of the **Water** layer, so the **Terrain Layers** list shows and hides them with the sea and lakes (see [[Map Canvas]]).

The **River Width** and **River Meander** settings (in the **Map Configuration** settings, see [[Module Settings]]) set how wide every river is drawn and how much rivers meander on flat land.

> **Note:** a regional map has the same river sources as its parent map within its area, and rivers flowing in from outside enter at its edge as wide as they were on the parent map. The rivers flowing in are worked out when the regional map is created. If you later change the parent map's rivers, create the regional map again to bring them up to date.

## Custom rivers

A custom river runs exactly along the line you draw, from its higher end to its lower end. It stops where the line reaches the sea or runs into another river. If your line ends on land, the river carries on downhill from the end of the line until it reaches the sea or another river, just as any other river does.

A custom river is drawn in the same way as any other river. Rivers that run into it join it, and it widens as they do. It keeps to your line without meandering, and meanders as usual once it carries on beyond the end of your line.

The ground along your line is lowered into a gentle valley, so the river sits below its banks. The valley keeps the texture of the land around it and fades out into the untouched land at its edges. Where your line crosses higher ground, the valley is cut deeper, so the river never has to flow uphill (see the [[FAQ]]).

## River changes when you update an older map

Maps made before version 3.0.0 of the module keep their original rivers until you update them (see [[Creating and Managing Maps]]):

- Their river sources were saved as pins the first time the map was made, so the source settings no longer affected them.
- A custom river carved a channel down the line, and a river source was placed at its highest point. The river was wherever that source's river ran.

Updating an older map removes the river source pins it saved and places river sources afresh from the land and climate, as on a new map. River sources you added yourself are kept. Custom rivers then run along their lines and are shaped into valleys, as described above. Many rivers take a different course after updating, so check them afterwards.

## Tectonic features

A tectonic feature reshapes the terrain around a line you draw, in the way the real process would: raising a mountain range, cutting a trench beside a chain of volcanoes, opening a rift valley, or building a chain of volcanic islands. Each feature is worked out from the terrain beneath it, so it takes on the character of the land or seabed it crosses.

![Improved Tectonic Features in v3+](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/improved-fault-line-tools.png)

### Which way a line runs

The direction you draw a line in matters for a subduction zone and a hotspot chain. Symbols along the line show the direction, using the standard symbols of geological maps:

| Feature | Symbol |
| :--- | :--- |
| Mountain Range | Triangles on both sides |
| Subduction Zone | Triangles on the side where the volcanoes rise |
| Rift | Ticks on both sides |
| Hotspot Chain | Arrowheads pointing towards the youngest volcano |

- **Subduction Zone:** the volcanoes rise on the side anticlockwise from the direction you drew in (on your left as you walk along the line from its first point), and the trench lies on the other side.
- **Hotspot Chain:** the first point is the oldest end and the last point is the youngest.

To turn a feature round without redrawing it, tick **Reversed** in its edit dialogue. Untick it to return the feature to the direction it was drawn in.

### Mountain Range

A mountain range where two plates collide. Its height is set by **Fault Line Strength** and its width by **Fault Line Thickness**, and it fades out smoothly towards its ends and edges. The **Range Style** select (in the toolbar and the edit dialogue) chooses its character:

- **Simple:** the land's own hills and valleys are raised and enlarged, so the range grows out of the terrain around it. On smooth ground it adds hills of its own.
- **Fold Belt:** long parallel ridges and valleys running along the range, like the Zagros or the Appalachians.
- **Rugged:** sharp ridges and deep valleys running down from a crest, like the Alps or the Himalaya.

### Subduction Zone

One plate sliding beneath another. On the side where the plate sinks, a deep trench runs along the line with a low rise beyond it. On the other side, the ground climbs over a forearc to a chain of stratovolcanoes (volcanic islands at sea, or a line of volcanoes along a coastal range on land). Its width varies a little along its length, never beyond the **Fault Line Thickness** you set.

- **Arc Distance:** how far from the trench the volcanoes rise, as a share of the width.
- **Trench Depth:** how deep the trench cuts into the seabed.

### Rift

Land being pulled apart. The rift is a chain of tilted blocks: along each stretch, one side drops at a single steep scarp and the other falls in smaller steps, and the steep side swaps from one side to the other along the rift. The floor is partly filled with sediment and its shoulders are raised. Its width varies a little along its length, never beyond the **Fault Line Thickness** you set. Where the floor drops below sea level it floods.

- **Floor Texture:** how rough the rift floor is, from smooth sediment (0) to young lava fields and small fault blocks (1).
- **Volcanoes:** how many volcanoes rise on the floor and shoulders. Set to 0 for none.

### Hotspot Chain

A chain of volcanoes left behind as a plate moves over a hotspot, modelled on Hawaii. The youngest volcanoes are tall, active islands with a summit crater. Towards the oldest end they sink, round off and erode into smaller islands, then become atolls at sea level and finally seamounts below it. The hotspot's output rises and falls over time, so busy periods leave clusters of large islands and quiet periods leave long empty stretches.

- **Fault Line Thickness:** the width of the band the chain's volcanoes lie in. A young island is about a third of it across its radius, so set the thickness to about three times the island size you want.
- **Spacing:** the typical distance between volcanoes, in island sizes. Low values merge neighbouring volcanoes into larger islands.
- **Spacing Change:** negative values crowd the volcanoes together towards the young end; positive values spread them out, as if the plate sped up.
- **Scatter:** how far volcanoes stray either side of the line.
- **Variation:** how much island sizes and the gaps between them vary.
- **Pulses:** how much the hotspot's output rises and falls along the chain.
- **Composite Islands:** how often extra volcanoes grow on an island's flanks and merge with it into one larger island.
- **Drowned Share:** the share of the chain, from its oldest end, that has sunk below the sea as atolls and seamounts.

> **Tip:** seamounts and drowned atolls are under water, so they are easiest to see in the elevation view.

### Using tectonic features well

Tectonic features add to the terrain that is already there rather than replacing it. They look their best where the terrain already suits the process, and out of place where it does not. Before drawing one, look at the land or seabed it will cross and ask whether that feature could have formed there.

**Good places for each feature:**

- **Mountain Range:** along ground that is already high or hilly (a **Simple** range enlarges the hills it finds), along the line where two landmasses would have met, or to make more of a range the Advanced (Tectonics) engine has already raised.
- **Subduction Zone:** along a coast that faces the open ocean, drawn so that the ocean is on the trench side. The trench forms offshore and the volcanoes rise along the coast, as in the Andes or Japan. Drawn across open ocean, it makes an island arc such as the Aleutians or the Lesser Antilles.
- **Rift:** across the interior of a continent or a high plateau, as in East Africa. If the rift should open into the sea, draw it on past the coast, since a rift rises back to the ground level at its ends.
- **Hotspot Chain:** across open ocean, where its islands build up from the seabed, as Hawaii's do. On land it builds broad volcanic domes and cones over the ground.

**Places that look wrong:**

- A subduction zone or hotspot chain drawn through an existing mountain range. The trench cuts a valley through the peaks, and the volcanoes sit on the range instead of rising from it.
- A subduction zone across the middle of a continent, which carves a long trench through the land with nothing on either side to explain it.
- A rift across deep ocean, which only digs a ditch in the seabed. On Guided v2 and Advanced (Tectonics) v2 maps the engine already builds mid-ocean ridges where the seabed pulls apart.
- Two features laid over each other. Each feature is worked out from the terrain beneath all the fault lines, so where two overlap their effects are added together rather than one building on the other (a hotspot chain across a rift does not fill the rift). Keep overlaps to their edges.

> **Note:** a tectonic feature can raise terrain above 100% elevation or lower it below 0% where the process calls for it, such as a high range or a deep trench.

> **Note:** the first time a feature is worked out, it can take a few seconds on a large map. After that, editing one feature only recalculates that feature, and edits elsewhere on the map only recalculate a feature if they change the terrain beneath it.

## Fault lines on older maps

Maps made before version 3.0.0 of the module keep the original fault lines, and look exactly as they always have:

- **Convergent:** raises a ridge along the line. It fades out smoothly to nothing at its edge.
- **Divergent:** lowers a valley along the line. It fades out smoothly to nothing at its edge.
- **Slip:** offsets the terrain sideways along the line.
- **Hotspot:** a chain of volcanic domes that shrink from the first point to the last.

Updating an older map to the latest terrain engines (see [[Creating and Managing Maps]]) converts its fault lines into tectonic features: convergent faults become simple mountain ranges, divergent faults become rifts, and hotspots become hotspot chains running from their oldest volcano to their youngest. Slip faults are removed, since there is no equivalent tectonic feature. The converted features look different from the originals, so check them after updating and adjust their settings as needed.

> **Note:** when you create a regional map, fault lines and tectonic features are widened to match the zoom, so they look as they do on the parent map: the same width in the world, the same texture and the same volcanoes. A feature is kept if it reaches into the cropped area, even when its line lies outside it, and it keeps its whole line so it is laid out as on the parent. Features cut by the edge of a regional map can differ slightly from the parent. (Regional maps made before version 3.0.0 of the module are offered this as an update; see [[Creating and Managing Maps]].)

> **Note:** by default, no terrain feature automatically generates a label. If you want to add a label, e.g., to a river or fault line, add a custom label using the [[Labels]] tool.

See the [[FAQ]] for why custom rivers can sometimes cut unexpectedly deep valleys, why rivers can change course after a terrain edit, and which edits are applied quickly and which regenerate the whole map.

---

Next: **[[Infrastructure]]**.

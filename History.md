> Part of [[Map Making Tools]]

# History

The **History** tool shows your map as it was in its earlier ages. When a [[Generate]] run passes through several ages, it keeps each earlier age in brief: its realms, its towns and castles, its roads, its names and its peoples. Choose an age and the map is drawn as it was then, with that age's realms, places, roads and names in place of the present's.

History is for looking back, not a step in making the map. It sits in the **Explore** stage of the rail, after Finish, with [[Travel]], and no **Next** leads to it. Nothing is edited while it is open, and leaving it shows the present map again.

<!-- screenshot: history-overview | History tool on a three-age world map with Age 2 chosen: the Ages, In brief, Realms and What changed sections, and the map showing Age 2's realms, towns, roads and names, 1,600px, dark teal -->

![History on the tutorial's world in Age 1, with that age's realms, towns, roads and names.](images/history/history-overview.png)

*History on the tutorial's world in Age 1, with that age's realms, towns, roads and names.*

## Before you start

The tool needs a run with more than one age. Add ages in the Generate tool's **Ages** section and generate again (see [Ages](Generate#ages)). With no run, or a run of one age, the panel says how to make one.

A regional map shows the history of the map it was cut from, over its own area, before it is generated itself (or without ever being generated): each age's realms, places, castles and roads on the regional map, and what changed on it. Its ages give no count of people, since its realms' people reach beyond its edges. A regional map generated itself shows its own run's ages. A regional map cut before version 4.3.0 shows no history until it is cut again.

## The panel

### Ages

Every age of the last run, oldest first, each with its era and strife. The last is the present. Choose one to see it. The tool opens on the age you chose last (at first, the age before the present), and your choice is saved with the map.

### In brief

The age's era and strife, its **Events** (if it had any), and how many realms, places and castles it had, with its population.

### Realms

The age's realms, most populous first, each with its colour, name, capital and population. Click a realm to centre the map on it.

A realm with the ⊗ mark is gone by the present: no realm of today carries it on. A realm carries on as the present realm that holds its capital or, failing that, most of its land.

### What changed

For an earlier age, what changed **by** the age after it; for the present, **since** the age before:

- **Realms that fell** and **Realms that rose**, by name;
- **Places founded** and **Places lost**;
- with cultures, each people's **share of the land** then and after ("19% to 49%").

### Export this age

**Export image** saves the map as the tool shows it, through the same dialogue as the [[Export]] tool. The image is named with the age ("Westmarch, age 2"), so a set of images can tell your world's story. The present can be exported here too.

## The map of an age

While an earlier age is shown:

- **Realms** are drawn as the map's own realm level is: its fills, borders, territorial waters and label look. A realm that carried on to the present has that realm's colour and name, so a realm keeps its look from age to age; one that did not has the name the generator gave it and a colour of its own.
- **Places** are pins in the map's styles for their tiers: a realm's capital, city, large town, town and castle. Each has the name it had then. A town that lasts keeps its name through the ages; one gone by the present was named in the language of the people living there at the time.
- **Roads** are drawn in the map's **Main road** style. The run keeps only an earlier age's roads, not its river trade or sea lanes.
- The present's regions, routes and pins are hidden. Terrain, rivers, contours, the grid, cartography and your own labels stay.

While the present is shown in the tool, the map's regions and pins are drawn as usual, but its routes give way to the run's roads in the Main road style, so every age's roads look alike. Leaving the tool brings the map's own routes back.

The map controls work as usual:

- **Regions:** **Fills** and the realm level's row apply to the age's realms.
- **Detail** and **Symbol size** apply to its places and names, and **Avoid overlaps** to its names.
- **Thematic layers:** **Culture** shows the age's peoples (each place wholly its main culture, since an age keeps no mix). **Population**, **Capacity**, **Cleared land**, **Danger** and **Trade** are kept for the present only and cannot be chosen; the layer you had chosen comes back when you leave the tool.

The information bar names the realm under the pointer.

## Tips

- A run with a peoples event (an invasion, arrival, migration or colonisation) shows the most change: choose **Culture** in the Thematic layers menu and step through the ages to watch a people spread.
- Lower the **Detail** level to see an age's realms and great cities on a busy world map.
- Export each age in turn to make a series of maps for your players.
- A civil war, collapse or dynastic union in an age shows in **What changed** by the realms that fell and rose.

---

**Related:** [[Generate]], [[Cultures]], [[Map Canvas]], [[Export]]

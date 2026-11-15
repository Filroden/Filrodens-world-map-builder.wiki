<!-- An updating page for one release. Its sections, kept the same from release to release: what happens on opening an older map; Summary (the checklist); step-by-step sections, the most important first, each saying what is new, why it matters for an older map and what to do; regional maps; what stays as it was. Linked from the release notes page and VERSION.md row of its release, the update video and the sidebar. -->

# Updating to 4.3.0

Version 4.3.0 of the module changes how [[Generate]] builds a map's people, realms and routes, and how [[Travel]] times a journey. This page is for maps made before 4.3.0: what happens when you open one, and how to bring it up to date with the new features, step by step.

You don't have to do any of it. An older map opens and works exactly as before, and you can do each step when you are ready.

## When you open an older map

Nothing on the map changes. Its towns, realms, routes and names stay as the last run made them, since a saved run never runs again. What shows that the map is older:

- The Generate tool's **Generation** section has an **older generator** badge, with a hint saying what generating again brings.
- The map keeps the older generator's rules wherever they are worked out: [[Travel]] keeps its times, without climbs, winds or seasons (the panel says so in the Season section's place), and a regional map's **Fill in** fills in as before.
- A run made before 4.3.0 shows **out of date** only for the changes it did before (the terrain, climate, rivers and Generate's settings). From the first run in 4.3.0, a change to the routes, settlement pins, Political regions, drawn rivers and features or influences it read shows too, and undoing the change clears it.

## Summary

1. **Save a copy first** (**Duplicate** in [[Maps]]), to compare with afterwards.
2. **Lock or edit what you want to keep** from the last run, including names.
3. **Move your own realms, duchies and counties into the Political set**, if they are in a set of your own.
4. **Check your pins' styles:** settlement pins are now built on.
5. **Generate again.**
6. **Cut your regional maps again** from the generated map.
7. **Show your custom rivers' names**, and give river labels of your own the **River** style.
8. **Hand moved labels back** with **Place automatically** where you want the map to place them.
9. Then, if you wish, try [[Influences]], the new eras and events, and a culture's climate from biomes.

## 1. Before you generate again

Generating again uses every new rule at once, and most places move a little or are named anew, so first:

- **Save a copy** of the map with **Duplicate** in [[Maps]], so you can compare the two or go back.
- **Lock** what you like of the last run (its lock button in the Pins, Routes or Regions list, or **Lock** in its inspector's **Generated** section), or edit it. Anything edited or locked is kept, with its name, as before (see [Generate again: what is kept](Generate#generate-again-what-is-kept)).

**Names:** from 4.3.0 each place, castle and realm is named from its own place on the map, so its name stays put when other places come and go. The price is that the first run in 4.3.0 names every generated place anew. Lock the places and realms whose names you want to keep before you generate.

## 2. Your own realms, duchies and counties

Generate now builds round the realms, duchies and counties of the **Political** set: each keeps exactly the land you painted, and the run fills the land round and inside it with its own. It reads only the Political set, and only Generate makes one, so regions you painted before the map had a run sit in a set of your own and are not read.

- To bring them in, use **Move to Political set…** on a region (its **⋮** menu or inspector) or on a whole layer (its heading's **⋮** menu or inspector), and choose **Realm**, **Duchy** or **County**. With no Political set on the map, one is made with Generate's three layers.
- A duchy in no realm of yours, or a county in no duchy or realm of yours, has an **Independent** choice. Unticked (how every older region reads), Generate treats it as one of its own: a realm may take it whole, but never cut through it. Tick it to make it a state of its own.
- **Change rank…** makes a Political realm, duchy or county one of the other two.

See [Regions and Generate](Regions#regions-and-generate).

## 3. Your settlement pins and routes

**Settlement pins:** if a pin of your own has a settlement style (**Capital**, **City**, **Large town**, **Town**, **Fortified town**, **Port** or **Castle**) then Generate builds a settlement of that kind on it, in every age, and the run writes what it made there into the pin's **Generated** section. Before you generate, check that your pins use settlement styles if you want them included in the Generate run: a landmark styled as a castle becomes a castle. After the run, the Generation section lists any pins it could not build on, by reason: on water (often a pin left in the sea when a coastline moved), on land too small, a port pin where ships cannot load, or a capital pin that did not become a realm's seat.

Use [[Mass edit|Map-Making-Tools#mass-edit]] if you want to change the style of many settlements at the same time.

**Routes:** every road, sea route and river route you drew can now carry trade, and the run lays no road of its own along it. Nothing to do, except to check that the routes you drew are the ones you mean.

See [Your own pins, regions and routes](Generate#your-own-pins-regions-and-routes).

## 4. Generate again

**Generate again** in the [[Generate]] tool. The **older generator** badge goes, and the map follows every 4.3.0 rule:

- **Ports** only where a town's own ground meets the sea or a lake, with their pins on the coast, and towns on navigable rivers beside their river. More fishing on the coasts, and ports of call along long sea lanes, give a coast more ports than before (about half as many again).
- **Settlement pins** built on, **Political regions** built round, and **hand-drawn routes** carrying trade (steps 2 and 3).
- **Names** that stay put (step 1).
- **Travel** times that follow the climbs and descents, the prevailing winds and the season (see [[Travel]]).
- Each realm's **ruling culture**, in its **Generated** section.

Then look the map over: realms, towns and roads move, more on some maps than others. Undo brings back the run before.

## 5. New things to try

None of these is needed, and none changes an older map until you use it:

- **[[Influences]]:** paint where the land should feed more or fewer people, or be safer or more dangerous, and generate again.
- **Eras and events:** an age can now be a **Dark age**, an **Age of expansion** or an **Age of advancement**, and hold several events: invasions, arrivals, migrations and colonisations, plagues, famines and disasters, collapses, civil wars and dynastic unions, trade booms and trade wars, some at a place you choose on the map. An age with an invasion or arrival keeps it, as its one event. See [Ages](Generate#ages).
- **A culture's climate:** cultures made before 4.3.0 open with their temperature, moisture and height ranges as one climate zone, and give the same run as before. Switch a culture's **Climate** to **Biomes** and tick the biomes it is at home in, and it settles them wherever they grow. See [[Cultures]].

## 6. Regional maps

A regional map follows the generator of the map it was cut from. A regional map cut from an older map keeps the older rules (its ports stand inland, its travel times leave out climbs, winds and seasons, and Fill in fills in as before), even after you generate the parent again. So:

1. Generate the parent map again (steps 1 to 4), and save it.
2. Cut the regional map again (see [Regional maps](New-map#regional-maps)). The new cut carries the parent's Generate settings (its world, ages and events), its influences and its history over its area, and its ports and river towns move onto its own coasts and rivers when it first opens.
3. **Fill in** the new regional map: Fill in now builds round every settlement pin on it (carried from the parent or drawn on the regional map, villages and market towns too), and names its villages so they keep their names when you fill in again.

While a regional map holds its parent's run, Generate is off on it (**fill in only**), and the World and Ages sections are shown read only. This includes a regional map you generated yourself before 4.3.0. To generate a regional map as a map of its own, use **Clone as new** on its card in [[Maps]] and generate the copy.

Regional maps cut before 4.3.0 show no history and keep their parent's older figures until you cut them again.

## 7. Labels you moved by hand

A pin's, route's or region's label you moved by hand keeps its place, whatever moves round it, and a regional map scales that place with its zoom, so on a regional map such labels can end up away from their pins. To hand a label back to the map's own placement, use **Place automatically** in its **Label** section (in its owner's inspector or its own). For many at once, mass edit the pins, routes or regions: when any chosen label was moved, the label fields end with **Position** ("Position (12 moved)"), where **Place automatically** hands them all back. See [[Labels]].

## 8. River names

**Custom rivers** now have names on the map, drawn along their course (see [A custom river's name](Rivers-and-faults#a-custom-rivers-name)). On an older map their names are hidden, so nothing changes and no river is named twice:

- **To show a custom river's name**, set its label's visibility in the river's inspector, use its eye in the [[Labels]] list (filter **Of rivers**), or mass edit several in the **Custom rivers** list. A name you show keeps the look of an older label (**Custom**); give it the **River** label style to match the map's other river names. A river drawn from now on starts with its name shown, in the River style.
- **Rivers you already named with labels of your own:** **Name natural features** leaves a river alone only when a label of yours inside it has the **River** label style, or a custom river with its name shown follows it. If your own river labels have another style, it names those rivers as well. To keep your names:
  1. Find your labels in the [[Labels]] list (filter **Standalone**, **Made by** **Hand-made**, and search by name), and mass edit them into the **River** style.
  2. If **Name natural features** has already named those rivers, delete its names for them (filter **Of natural features**).
  3. Run **Name natural features** again: it leaves those rivers to your labels.

  Or, for a river you drew as a custom river, delete your label and show the custom river's own name instead: **Name natural features** then leaves the river to it, and takes away an unchanged name of its own there.

## What stays as it was

- The terrain, biomes and rivers: 4.3.0 changes no terrain engine.
- An older map's towns, realms, routes and names, until you generate again.
- Travel times on an older map, until you generate again.
- Regions in sets of your own, which Generate never reads.

---

**Related:** [[Generate]], [[Influences]], [[Regions]], [[Routes and pins]], [[Cultures]], [[Travel]], [[Labels]], [[Rivers and faults]], [[New map]]

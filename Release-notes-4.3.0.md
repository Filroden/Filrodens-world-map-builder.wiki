# Release notes 4.3.0

Everything that changed in version 4.3.0 of Filroden's World Map Builder. The overview is the one in the module's version history; the sections after it list every feature, improvement and fix.

> ▶ **Watch what's new:** [the 4.3 update video](https://youtu.be/QzetVXjMZik) (about 4 min), with narration and subtitles.

## Overview

Version 4.3.0 lets Generate build round what you put on the map yourself, steers it with painted influences, and gives travel the lie of the land, the winds and the seasons. The main changes are:

- **Built round your own map:** a pin in a settlement style becomes that settlement, the realms, duchies and counties you paint in the Political set keep exactly their land, and the routes you draw carry the trade. **Move to Political set…** brings in regions painted before the map had a run.
- **Influences:** a new tool paints where the land should feed more or fewer people, or be safer or more dangerous, and the next run follows the painting.
- **Eras and events:** a dark age, an age of expansion and an age of advancement, and several events per age (invasions, migrations, plagues, famines, disasters, civil wars, collapses, dynastic unions, trade booms and trade wars), some at a place you choose on the map.
- **A culture's climate from its biomes:** a culture is at home in the climate of the biomes you choose, or in climate zones you set, and each realm names its ruling culture.
- **Ports on the water, and names that stay put:** ports stand where ships can reach the shore, and each place is named from its own place on the map, so its name stays when others come and go.
- **Travel through the seasons:** climbs are slower than descents, ships sail faster with the wind, winter closes the high passes and frozen seas, and the information bar gives the time there and back.
- **Regional maps that follow their world:** a regional map carries its parent's settings, influences and history, its ports move onto its own coasts, and Fill in builds round every settlement pin on it.
- **Custom rivers' names** drawn along their course, and **Place automatically** for labels moved by hand.

> Note: existing maps are unchanged. A map made before version 4.3.0 keeps the older generator's rules (its towns, realms and names, and its travel times and Fill in) until you generate it again; the Generate tool marks it **older generator**. See [[Updating to 4.3.0]] for bringing a map up to date step by step, including its regional maps, the regions you painted before it had a run, labels you moved by hand and rivers you named yourself.

## Features

- **Settlement pins built on:** a pin of your own in the Capital, City, Large town, Town, Fortified town, Port or Castle style is a place Generate builds a settlement of that kind on, in every age, whatever the spacing and however poor its land (a city in a desert lives by trade). A capital pin is a realm's seat. The pin stays yours, never moved or renamed, and its inspector's **Generated** section shows what the run made of it. Pins the run could not build on are listed in the Generate panel by reason.
- **Your own realms, duchies and counties:** the regions of the Political set a run keeps are built round, each keeping exactly its painted land, with generated duchies and counties filling a realm you drew. A duchy or county standing alone has an **Independent** choice: a state of its own, or one of Generate's own units that a realm may take whole but never cut through. **Move to Political set…** brings regions in from a set of your own (one region, or a whole layer, as a realm, duchy or county, making the Political set if the map has none), and **Change rank…** makes a realm, duchy or county one of the other two.
- **Your own routes carry trade:** the roads, sea routes and river routes you draw (and generated ones you keep) carry the run's trade in every age, a river route drawn over land as a navigable river. Generate lays no road of its own along them, and the **Trade** layer draws their trade along their lines.
- **Influences:** a new tool before Generate paints, with a brush like Terrain's (Raise, Lower and Erase, with strength and feather), where the land should feed more or fewer people (from 30% to 338%) or be safer or more dangerous (bandit country is a threat to the land round it, even in a quiet heartland). Shown over the run's Capacity or Danger layer, or the land's capacity worked out without a run. Optional: Generate works without any influences being painted.
- **Eras and events:** three new eras (**Dark age**, **Age of expansion** and **Age of advancement**), and several events per age in four groups: **Peoples** (invasion, arrival, migration, colonisation), **Hardship** (plague, famine, disaster), **Realms** (collapse, civil war, dynastic union) and **Prosperity** (trade boom, trade war). A disaster, realm event or trade war can act at a place you choose on the map. Ages are now a list, each opening in the inspector with its era, strife and events, every change one step of undo.
- **A culture's climate from biomes or zones:** a culture is at home in the climate of the biomes you choose (worked out from the map at every run, so it follows later changes), or in climate zones you set in the biome rule editor. Zones far apart (snow and rainforest) do not take in the climates between them. A warning shows when they take in most of the land.
- **Ruling culture:** each realm's **Generated** section names its ruling culture (the culture of the people at its capital).
- **Travel: climbs, winds and seasons:** a climb takes longer than the descent (Naismith's rule), ships sail up to 25% faster downwind and 40% slower upwind, and a **Season** choice (All year, Summer, Winter) closes snowbound land and ice and slows snowy land and cold seas. The information bar gives the time **There** and **Back**, and the way to the pointer shows on Shift+Click (or **Show the way to the pointer**).
- **Custom rivers' names:** a custom river's name is drawn along its course, with a **Random name** button and a label section in its inspector, its label in the Labels list (filter **Of rivers**), and mass edit and mass delete in the Custom rivers list. **Name natural features** leaves a river to a custom river whose name is shown.
- **Place automatically:** a pin's, route's, region's or river's label you moved by hand can be handed back to the map's own placement, one at a time or in mass edit's new **Position** row.

## Improvements

- **Ports on the water:** a town loads ships only where its own ground meets the sea or a lake, so no port stands inland; port pins stand on the coast and towns on navigable rivers beside their river. Coasts fish more and long sea lanes put in at ports of call, so a coast has more ports than before.
- **Names that stay put:** each place, castle and realm is named from its own place on the map, so its name stays when other places come and go (the first run on an older map names every generated place anew).
- **Out of date, and undo:** a Generate run shows out of date once the routes, settlement pins, Political regions, drawn rivers and features or influences it read change, and undoing the change clears it. Renaming or restyling changes nothing.
- **Regional maps:** a regional map carries its parent's Generate settings (world, ages and events), its influences and its history:
  - **History** works on it before it is generated.
  - Ports and river towns move onto the regional map's own coasts and rivers when the map first opens, since its coastline shifts a little as it gains detail.
  - While it holds its parent's run, Generate is unavailable (**fill in only**). Its settings show as read only; **Clone as new** makes a copy of its own that can be generated.
  - **Fill in** builds around every settlement pin on it, names its villages by place, and shows out of date if any change is made to the map that would affect it.
- **Default name style:** the Generate panel's name style is always shown, naming whatever no culture covers.
- **Drawn regions' figures:** a region of your own in the Political set shows what the last run made of it in its **Generated** section, and kept generated regions have their figures brought up to date.
- **A culture's colour and name** apply to the map at once, without marking the run out of date.
- **The culture editor** folds its People, Habitat and Homelands sections.

## Bug fixes

- Deleting the last entry from a list in an inspector (a zone, a biome) is now saved.

## Under the hood

- **Generator revision 2:** `GENERATOR.REVISION` is 2, and the map saves `generatorRevision` (absent reads as 1; a regional map takes its parent's). `GeneratorRevision.rules(revision)` gives each rule's switch (`portWaterShare`, `fishingDensity`, `callKm`, `shorePins`, `seats`, `userRegions`, `userRoutes`, `idNames`, `travelCosts`); revision 1's give exactly the run of before, checked by an identity test.
- New generator modules `UserRealms` (building realms round the map's own units), `UserRoutes`, `AgeEvents`, `CultureClimate`, `InfluenceLevels` and `LandCapacity`. The payload gains `seats`, `routes`, `userRegions`, `influences` and `travelClimate`.
- New saved fields: `influences` (encoded as the level owners are), `infillInputs`, `shoresPlaced`, `travel.season`; on a pin `modelled`; on a region `independent`, `parentFromRun` and `modelled`; on a culture's habitat `climate`, `biomes` and `zones`; on an age `id` and `events` (the old `event` read as a list of one); on a run `inputs` (a fingerprint of the map's own items it read, `RunInputs`) and `seats`; on a realm's `generated` record `rulingCulture`; on a custom river `label`, `nameSource` and `nameRoll`. A regional map's `parentRun` carries the run's `settings`, `ages` and `history`. Each has a `MapRules` rule and an input-safety case.
- New `RiverLabels`, `ShoreRelay`, `InfluenceView`, `InfluencePainter`, `AgeEditor` and `AgeEventRows`; `TravelTime.travelConditions` and `travelTo`.

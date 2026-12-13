# Guide index

The one source for each guide's "read when" line. The skill's guide list, the `describe_capabilities` index and each resource's description copy these lines exactly. Edit them here only.

## How to read a guide

Read each with `describe_capabilities` and `guide: "<name>"`, at `hazard-and-hex://guides/<name>`, or in the skill's `guides/` files.

## The guides

- `new-map`: read right after `create_map`: the whole build, in order.
- `layout`: read to grow a saved map's frame.
- `levels`: read for more than one level.
- `platforms`: read for stands, a balcony, a bridge, a ramp, a hatch or a stair between floors.
- `spiral-stairs`: read to add spiral stairs.
- `lighting`: read for night scenes or changes to lights.
- `fights`: read to change a saved map's fight.
- `toys/<place>`: read the closest place before a fight plan: `tavern`, `camp-forest`, `cave-mine`, `tomb`, `stockade`, `desert`, `coast`, `town-docks`, `ships`, `forge`, `elsewhere`.
- `details`: read to change a saved map's furniture, routes, callouts or markers.
- `terrain`: read for a swamp, a sewer or ice, or to change a saved map's ground.
- `walls`: read when you build or change barriers, their openings or roofs.
- `object-placement`: read for heaps of rocks, crystals, fungus or supplies, cobwebs, boats or hanging things, or to change saved objects.
- `natural-edges`: read for a stream, a river or a wall's natural edges.
- `objects/<theme>`: read only if the shared object words lack a thing (`objectWords.themes`).
- `secrets`: read when anything is DM-only: hidden ways, traps, sealed places.
- `booklet`: read to change a saved map's Encounter Guide.
- `loot`: read to place a find or a prize.
- `edits`: read to change a saved map.
- `repairs`: read when a save is refused or you patch a saved Encounter Guide.

## Each toys guide's own line

The skill and the capabilities index carry the one `toys/<place>` line above. Each toys resource's description is its own line here, which is also that file's first line.

- `toys/tavern`: read when a fight is set in a tavern, an inn or a hall.
- `toys/camp-forest`: read when a fight is set in a camp or a forest.
- `toys/cave-mine`: read when a fight is set in a cave or a mine.
- `toys/tomb`: read when a fight is set in a tomb or a crypt.
- `toys/stockade`: read when a fight is set at a stockade or a small fort.
- `toys/desert`: read when a fight is set in a desert or at an oasis.
- `toys/coast`: read when a fight is set on a coast or at a lighthouse.
- `toys/town-docks`: read when a fight is set in a town or on the docks.
- `toys/ships`: read when a fight is set on a ship or between ships.
- `toys/forge`: read when a fight is set in a forge.
- `toys/elsewhere`: read when no other place fits, or the fight has frozen water or a mill.

## Each objects guide's own line

The skill and the capabilities index carry the one `objects/<theme>` line above, and the default answer's `objectWords.themes` names each theme in a line. Each objects resource's description is its own line here, which is also that file's first line. The build writes this section and the objects guides from the biome list; change the list, not them.

- `objects/town`: read when you need selling goods, street lighting, signs, carts and public water beyond the shared object words.
- `objects/house`: read when you need seating, cooking, washing, storage and music beyond the shared object words.
- `objects/dungeon`: read when you need burials, traps, ritual objects and treasure beyond the shared object words.
- `objects/caves`: read when you need mining, tunnel supports, nests and rock formations beyond the shared object words.
- `objects/wilds`: read when you need camping, fallen trees, packs and outdoor obstacles beyond the shared object words.
- `objects/fort`: read when you need defences, siege weapons and training beyond the shared object words.
- `objects/ships`: read when you need steering, anchoring, rigging and ship weapons beyond the shared object words.
- `objects/farm`: read when you need livestock, crops, hauling and water control beyond the shared object words.
- `objects/workshop`: read when you need crafting, smithing, weaving and displaying goods beyond the shared object words.
- `objects/arcane`: read when you need study, alchemy, observation and magic beyond the shared object words.

## Served only where the skill is missing

- `skill`: read first without the hazard-and-hex skill: the map-making steps.

# Furniture, entrances and callouts

Read to change a saved map's furniture, routes, callouts or markers.

## Furniture and where things go

Furnish every room for what it's for, not only where the fight is, and keep open floor to move and fight: about one object per three squares of floor (more in a storeroom), or one per eight in a yard (`courtyard`), up to about 40. Tavern: bar counter, tables, chairs, benches, barrels, fireplace. Kitchen: cook stove, kitchen table, cupboard, grain sacks, barrels. Guard room: table, chairs, weapon rack, plank bunks. Barracks: beds or bedrolls, chests, weapon rack. Storeroom: crates, barrels, grain sacks. Workshop: workbench, crates, brazier. Bedroom: bed, chest, desk, chair. Shrine: altar, statue, braziers, benches. `check_map` lists a room with almost nothing in it, under `roomFindings`.

- Things heap: one big piece with a few medium and small ones, against a wall or in a corner, never spaced evenly over the floor. A ready-made group (`supply heap`, `reading nook`, `rock fall`) is one object the save builds into a heap; read `object-placement`.
- Crates, barrels and sacks usually cluster tightly at walls or corners. Group sizes and chosen corners usually vary between rooms and stalls.
- Room middles usually stay open around tables, altars, pillars or fires.
- Routes between ways in usually stay clear.
- Market stalls usually cluster or line edges, facing inward; goods sit beside or behind, with room for customers ahead. Rows usually leave the middle open.
- In ruins, rubble usually spills from the break in a wall.
- Beds usually stand head to a wall.
- Cots and bedrolls usually ring a campfire, roughly one to three squares centre to centre.
- Tents usually ring the fire a little further out, doors toward it.
- Trees usually form clumps of mixed sizes. In woodland, tree clusters often leave gaps you can see through between them.
- Treasure chests usually sit at the back, farthest from the main way in.
- Chairs, stools and benches usually face a nearby table, desk, bar counter or fire. The server turns a chair saved with its back to a table to face it. A lone chair faces what it's for: a fire, a desk or a window.
- A throne or other seat of power sits centred at the head of the room or the top of its stairs, facing the main way in.
- Statues that flank a door or tunnel face whoever approaches it.

Vary these arrangements to suit each place.

When a fireplace, bar back, shrine or other showpiece could stand on more than one wall, prefer a north or west wall, where both views see its face. If the room needs it elsewhere, leave it there.

Join paths to routes, doors and landings; dead ends usually reach something visible. A `wagon`, a handcart (`cart`) and stores usually sit beside routes, and an obstruction has a visible reason, such as a `fallen tree`. Show the routes, the drops and the toys.

## Ways in

A cave, dungeon or building map has one main way in from off the map, where the party arrives: a cave mouth, a gate, stairs from above. Every other passage, door or tunnel ends on the map or opens onto the outside drawn on it, such as a back door onto the yard or a second cave mouth onto the hillside, so the party never walks off into a place the DM has no map for. Only a plain ask for a way off the map, such as an escape route off the edge or a road that leaves, earns a second one. When the DM asks for several ways in ("tunnels in from two sides", "a back door"), bring one in from off the map and open each other onto an outside drawn on the map, such as a hillside, a ravine or a yard. An outdoor map, such as a forest road or a coast, may run off the edge anywhere. `check_map` names each extra route off the map's edge under `mapFindings`.

For a stair that comes from off the map, run the room's floor out to the map edge and put the landing over it, touching the edge.

Every place has a visible main entrance; make the only way in a secret one only when the DM asks. Every place people stand needs a real way in that the party can walk to from where they arrive: rooms, caves, courtyards, buildings on outdoor maps, and raised floors such as a dais, a deck or a walkway. A way in is a door (open, closed or locked), a gap, stairs, a ladder, a ramp, a slope or a step of a foot or less. A roof counts as a place only when stairs, a ladder, a ramp or a bridge lead onto it. `check_map` lists each place with no way in under `interiorAccess`, with a hint that names it, says why and gives the fix. A place sealed on purpose is in `secrets`.

Add a second way in where the place would really have one: roughly one, perhaps two on a big map. Save it as real geometry that ends on the map, such as a crack in a wall or a hole above a cave leading to a deeper room. The access check proves walking routes only: a squeeze, or a climb or drop of more than a foot, stays unverified, and a room's verdict comes from its proved way in. Outside a walled room, a climb or drop of 5 ft or less with nothing else in the way (a stage, a pond, a sunken garden) is only a `climb-without-stairs` note, as is anything walked to from there; such notes never hold the map back. A key in the Encounter Guide and a jump prove no walking route. When nothing walks in from the map's edge and that edge is water, the party arrives by boat over the open sea (not water behind a sea wall with no mouth) at the lowest shore within a foot of the water or deck within 15 ft of it. A boat lands over a rail of 4 ft at most, never through a wall, even at a gate (give a sea gate a dock or a strip of shore), and never across lava; everything higher needs stairs, a ladder, a plank or a slope from there.

Describe each secondary way in as a `secret: true` feature of the Encounter Guide area it opens into: where it is, where it leads and how it might be used. A callout may point there. A main entrance needs no callout.

## Callouts and markers

A callout is an `annotations` entry the DM sees beside the map in the editor. Call out the two to five best things at this table: toys, the prize the party came for, and a find worth hunting for. When a map has an item that players can pick up and use (a potion, an improvised weapon, etc.), one callout names the item itself: "Grab the potion of growth". Each callout names one thing drawn on the map and the fun thing a player can do with it, in everyday words: "Shove foes into the roaring hearth". Pick toys that work the way they look (tip it, cut it, kick it, smash it, light it, swing on it, shove someone into it). The control is the thing itself or touches it, never a crank, pin or lever across the room. A fall or a blast sets the party back; it never kills on one pull. Name things as they're drawn: a water gate, not a sluice. A trap the DM must place may take one of those places, named plainly: "Trip wire drops the net". Keep `text` to six words and forty characters, with no colons or numbers; dice, DCs and damage go in the Encounter Guide.

A callout about one physical thing names it in `subject: {featureId}`, which draws the callout's arrow to it and keeps it from being deleted. Its `note` may name the area or creature it belongs to.

Markers are the DM's pieces. Put an enemy marker where each foe the Encounter Guide counts starts, unless the DM asks for none (for "1 per PC", place them for the party size the DM gave, or four if none). A marker's `label` never draws on the map. On an enemy marker, set `tier` to "boss" for the fight's leader and "elite" for a tougher lieutenant; leave it off for ordinary foes. Add a start marker only when the DM asks to plan where the party starts: one for the party, or one per player only when they begin apart (each locked in a different cell, say). Label each player's own start with that player's or character's name alone, and only when the DM gives it; the party's one start keeps no label. `check_map` reports routes from a start marker under `dmStartRoutes`. A start marker or a note never counts as a way in.

```json
{"markers":[{"id":"start","kind":"marker","levelId":"level-1","marker":"start","position":[2,2],"support":"ground"}]}
```

A complete callout:

```json
{"annotations":[{"id":"note-wire","kind":"annotation","levelId":"level-1","geometry":{"type":"point","x":4,"y":2},"text":"Trip wire drops the net"}]}
```

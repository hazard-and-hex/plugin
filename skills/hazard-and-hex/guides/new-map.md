# New map

Read right after `create_map`: the whole build, in order.

For several levels, read `levels` too. Read another guide only for a feature this one leaves to it, where it names it. The examples fit a 19 by 13 grass map with one level, sent in the short forms a save fills in: on a one-level map, leave out every `kind` and `levelId`.

## Contents

1. Size
2. The fight
3. Ground, water and caves
4. Walls, doors and roofs
5. Raised floors and stairs
6. Objects
7. Furnishing, ways in, callouts and markers
8. The Encounter Guide

## 1. Size

The map prints at one square per inch on sheets of 7 by 10 squares, whatever the paper; talk to the DM about sheets. A room or camp fits two sheets and a typical fight four to six. Go past eight only when the request needs the room (a village, several places to fight through, a long fixed distance); on one level, twelve is the most unless the DM names a size, and `check_map` warns above eight. With several levels these sizes are each level's panel, and the whole map may take up to 24 sheets (`levels`).

Pick a sweet spot, wide × tall (turn it for a tall map): 1 sheet 8–10 × 6–7; 2 sheets 11–13 × 8–10 or 16–19 × 6–7; 3 sheets 17–20 × 8–10; 4 sheets 16–19 × 11–13 or 23–26 × 8–10; 6 sheets 17–20 × 16–19 or 26–29 × 11–13; 8 sheets 23–26 × 16–19 or 35–38 × 11–13; 9 sheets 27–29 × 17–20; 12 sheets 35–38 × 17–20. Round numbers cost sheets: 20 by 20 prints on nine, 19 by 19 on six. The clean lengths, the longest side on 1 to 8 sheets along it: 10, 19, 29, 38, 48, 57, 67, 76 along a sheet's long edge; 7, 13, 20, 26, 33, 39, 46, 52 along its short edge.

When the DM names their mat or screen, fill it exactly at one square per inch, rounded down and turned to suit the place: a 24 by 36 inch mat is a 36 by 24 map on 16 sheets; 1400 by 1050 pixels at 70 a square is 20 by 15. Print takes up to 24 sheets; past that, build the largest map inside it whose `printedTotal` is 24 or fewer. A paper size or a distance in the story is not a size to fill.

The drawing's border runs inside the map's outer square: keep that ring for scenery. Every door, connector, platform, object and callout sits inside it, so the playable area is two squares less each way. Only a boundary wall or fence crosses it. Keep buildings about half a square in from the playable edge. Forest, water, rock, a road or a river that reaches the playable edge runs on to the map's edge. Leave one playable corner clear of captions, bridges, stairs, objects, walls, ledges, trails and roads for the compass. The border, title and compass are the drawing's job: draw none of them. Given a free choice, put tall things (a tower, a cliff, a great tree) north or west of what stands beside them.

Shape to the ask. Cramped, narrow, tight or sneaky: passages one square wide with a few two-square spots to pass, rooms three to five squares across. A chase or a maze: lanes that bend, branch and dead-end, straight runs of about six squares or less. A back door opens on another side from the front. A round room, cavern or tower: a point about every square of its edge, 24 to 48 in all, rooms set off it facing the middle, each door on a straight stretch of wall at least its width.

Choose the light before the first save; read `lighting` for night scenes.

## 2. The fight

Then read the closest `toys/<place>`.

- Plain fight: cover, hiding spots and enemies that use them, with two to four toys. Win by beating the enemies.
- Fight with a goal: build the reachable objective, save it in `intent`, and give a noncombat solution in the Encounter Guide when asked.
- Changing fight: build each requested change as one short rule the DM can run.

Keep the DM's creatures. Add goals, timers, arrivals or changes only when asked or clearly implied; offer extras at hand-over. Save purpose in `intent`, mechanics in the Encounter Guide.

Make moving worth it: a short exposed route and a slower safe one, a bypass round each chokepoint, and height, water and blocked ground that make standing still costly. High ground gives sightlines and exposed drops; railings go only where the place would have them. Sight-blocking cover is big enough to hide its users. A cuttable crossing keeps another route unless the request wants a trap; rubble leaves a way round or through. At most one clock or timed mechanism per room. A set piece threatens only part of the party in one hit unless the DM asks otherwise.

A toy earns a turn instead of an attack. Each one:

1. Costs an action or move that could have been an attack, and pays better: a condition, push, lost route, chain reaction or lasting ground change, not small bonus damage.
2. Works for both sides. The enemy often uses it first; put that on its card's `fights` line.
3. Is visible and reachable near routes or the objective. A trap hides its mechanism but shows a clue (read `secrets` for traps).
4. Has one line with a DC and dice from below, in the game's own conditions. Track only "used", "burning" or "blocked".
5. Adds something beyond the standard rules. Flipping tables, climbing, barring doors, throwing bottles, falls and swimming use the game rules: draw them and name heights.

Use two to four toys, counting traps, contested items and set pieces (more on big maps and boss fights; none when the DM asks for no mechanics). Pick toys that work the way they look, from what this place would hold. Use a drawing word only for the same kind of thing at table size; if no word draws a toy, pick another. State its area in words ("the 10-ft square under the chandelier"); the map draws no blast zones, so holes, rubble and burning floor go in the Encounter Guide's rules. A hidden useful item keeps its container public; a secret Encounter Guide feature names both, and a rule says how to use it.

Numbers. Without a party level, write toy damage as one die per party level, in full: `1d6 fire damage per party level`. Given a level, print the rolled dice (`4d6`) and nothing else. Minor, the condition is the payoff: `1d4 per party level`. Meaningful: `1d6`. Heavy (a dropped weight, a furnace): `1d8`. Devastating (a boulder, an explosion, lava): `1d10` or `1d12 per party level`. DCs are fixed: 10 easy, 12 most toys, 13 a big set piece, 15 a hidden clue; tune them a little only when the DM gives a level. Falls are 1d6 per 10 ft; potions, scrolls, spells and named magic items use the game's own text. A toy can do no damage: a restraint, a blinding, a route closed.

The `toys/<place>` guides use these rule families by name:

- **Fire.** Coals kicked at you: 1d6 per party level and blinded (Con 10) until the end of your next turn, once. A hearth: 1d6 per party level and prone on entry, 1d4 per party level to start a turn in it. A furnace: 1d8 then 1d6. Lava or molten iron: 1d12 on entry and every turn still in it (1d6 for the crane's pool). Burning oil or a fire barrier: 1d4 per party level to enter or start there, 3 rounds. Out by moving to a safe square.
- **Drop.** A heavy thing falls on a 10-ft square or along a 10-ft line: DC 13 Dex save or 1d8 bludgeoning per party level and prone (half, no prone, on a success). Rubble or cover afterwards. One drop.
- **Roll.** It rolls in a straight line (30 ft; 60 ft down a trap corridor): DC 13 Dex save or 1d8 bludgeoning per party level and prone (1d10 for a trap boulder, 1d6 for a cart). It stops as cover. One use.
- **Swing.** An action and DC 10 Acrobatics: 20 ft through the air to a square the rope reaches; land on someone and take a free shove attempt. Fail: hang, or drop as the geometry says. Anyone can cut the line.
- **Slick.** Enter at more than a walk, or get shoved in: DC 12 Dex save or prone.
- **Burst.** A powder keg: flame within 5 ft sets it off, 1d8 fire per party level to everything within 10 ft, DC 13 Dex save for half; kegs within 10 ft go in the same blast, one save for the lot.
- **Tangle.** Restrained until an action and DC 10 to 12 Strength, or an adjacent ally frees you (an action; 5 slashing cuts a net).
- **Fast water.** A state another toy turns on (a dam, a lock, a flood): start a turn in it, DC 12 Strength (Athletics) or carried 20 ft downstream and prone; one check a turn. Still and deep water use the game's swimming rules; say the depth and where the ladder is.

## 3. Ground, water and caves

Each level's `baseTerrain` fills its extent, and `regions` lay ground on top: at any point the last region listed wins its whole environment. List roads, trails and water after the ground they cross, forest included; `reorder_regions` lifts one saved too early. A region's `environment` may be just its material: `"grass"`, `"dirt"`, `"stone_floor"`, `"wood_floor"` and `"underdark_floor"` save flat at 0 ft and walkable, `"lava"` blocked. Water, mud, sand, snow, ice, gravel and `jungle_floor` also need `traversal`: `{"material":"mud","traversal":"difficult"}`. Give every edge nature made (forest, banks, caves, sand and mud patches, ponds) `naturalEdges: "all"` and a polygon of 6 to 10 points with the bends drawn in; built things keep straight edges. A trail through a forest:

```json
{"features":[{"id":"forest","geometry":{"type":"polygon","points":[[2,2.5],[5,2],[9,2.5],[14,2],[14.5,5],[14,12],[8,11.5],[2,12]]},"environment":{"material":"grass","traversal":"difficult","vegetation":{"kind":"forest","density":"dense","heightFeet":20,"opacity":"opaque"}},"name":"Old wood","naturalEdges":"all"},{"id":"trail","geometry":{"type":"polygon","points":[[2,6],[5,5.6],[8,6.4],[11,6],[14,6.4],[14,8],[11,7.6],[8,8],[5,7.4],[2,7.8]]},"environment":"dirt","role":"trail","naturalEdges":"all"}]}
```

Water: `shallow_water` to wade (ankle-deep walks `normal`; waist-deep is `difficult`), `deep_water` with `traversal: "difficult"` to swim, `blocked` water nobody crosses; lava is always `blocked`. The map paints water that touches in one colour, so the water's colour never shows depth: when depth matters, write where and how deep in a feature of that area in the Encounter Guide, and never tell the DM the map shows it. Water that flows on (a pool into a stream, water under a bridge) is regions touching edge to edge, never with dry floor between. An object stands across a join only where both sides are the same water at one `surfaceFeet`. A bank more than a foot above passable water is a drop into it; to climb out, add stairs or a ladder. A stream or a river: read `natural-edges`. A swamp, a sewer, frozen water or a sunken pool: read `terrain`.

A chasm is a region with `"environment":{"kind":"void","material":"chasm"}`; a bridge across it lands on supported floor at each end. A cliff is two regions at two heights (`"profile":{"kind":"flat","feet":10}` on the higher); a ladder up it puts its top end a quarter square inside the higher region. Cliff tops and chasm landings take role `clearing` or `trail`, `cavern` in a cave. A slope climbs at most 100 ft a square. Walking needs 5 ft of width and headroom; diagonals 5 ft wide pass, corner contact and narrow doors don't; `check_map` proves the routes.

A hill, ridge, mound or rise is raised ground: a flat top at 5 to 10 ft with role `clearing`, a `slope` region down each side people walk up (high end on the top's edge, low end at the ground's height) and a cliff on any steep side. Give the sloped sides the same run. A square hill reads as built, so cut each corner between two sloped sides at 45 degrees and give the cut its own slope, its `start` on the top's cut edge and its `end` half the run out from that `start` in both x and y: each side's slope stays a rectangle, the cut's slope fills the four-sided gap between two of them, and every seam meets at one height. Bend a cliff's edge freely, and give every hill region `naturalEdges: "all"`. The way up is a `trail` region about a square wide. It winds up one sloped side in a gentle S or one switchback, inside that side's slope and saved with that side's `profile` (on the top it holds the top's height), so its heights match the ground. Then it crests the top and runs on toward where people go (the door, the fold, the camp), ending a square or two short of it so it fades into the grass there, never stopping at the top's edge. When the DM asks for a hill, build one; if you can't, say so at hand-over. A 10 ft hill with a cliff to the north:

```json
{"features":[{"id":"hill","geometry":{"type":"polygon","points":[[6,3],[7.6,2.4],[9.5,2.6],[11.4,2.2],[13,3],[13,5],[11.5,6.5],[7.5,6.5],[6,5]]},"environment":{"material":"grass","profile":{"kind":"flat","feet":10}},"role":"clearing","name":"Hilltop","naturalEdges":"all"},{"id":"hill-west","geometry":{"type":"rect","x":3,"y":3,"width":3,"height":2},"environment":{"material":"grass","profile":{"kind":"slope","start":[6,3],"end":[3,3],"startFeet":10,"endFeet":0}},"naturalEdges":"all"},{"id":"hill-southwest","geometry":{"type":"polygon","points":[[6,5],[7.5,6.5],[7.5,9.5],[3,5]]},"environment":{"material":"grass","profile":{"kind":"slope","start":[6,5],"end":[4.5,6.5],"startFeet":10,"endFeet":0}},"naturalEdges":"all"},{"id":"hill-south","geometry":{"type":"rect","x":7.5,"y":6.5,"width":4,"height":3},"environment":{"material":"grass","profile":{"kind":"slope","start":[7.5,6.5],"end":[7.5,9.5],"startFeet":10,"endFeet":0}},"naturalEdges":"all"},{"id":"hill-southeast","geometry":{"type":"polygon","points":[[11.5,6.5],[13,5],[16,5],[11.5,9.5]]},"environment":{"material":"grass","profile":{"kind":"slope","start":[13,5],"end":[14.5,6.5],"startFeet":10,"endFeet":0}},"naturalEdges":"all"},{"id":"hill-east","geometry":{"type":"rect","x":13,"y":3,"width":3,"height":2},"environment":{"material":"grass","profile":{"kind":"slope","start":[13,3],"end":[16,3],"startFeet":10,"endFeet":0}},"naturalEdges":"all"},{"id":"hill-path","geometry":{"type":"polygon","points":[[10.45,4.55],[10.1,4.75],[9.95,5.3],[9.95,5.9],[10.1,6.5],[9.9,7],[8.9,7.25],[8,7.9],[7.9,8.9],[8.2,9.5],[9.5,9.5],[9.2,8.95],[9.2,8.5],[9.7,8.25],[10.7,7.95],[11.3,7.25],[11.3,6.5],[11.15,5.9],[11.05,5.25],[10.85,4.7]]},"environment":{"material":"dirt","profile":{"kind":"slope","start":[7.5,6.5],"end":[7.5,9.5],"startFeet":10,"endFeet":0}},"role":"trail","naturalEdges":"all"}]}
```

A cave starts from a rock base, `{"kind":"solid","material":"solid_rock","baseFeet":0,"heightFeet":20}`: carve ground regions out of it, each with a `ceilingProfile`, and run the mouth's ground to the map's edge. An opening never clears rock. Cut a cell or store hole off a cave as its own ground region sharing an edge with the cave, with one wall across its mouth. Use Underdark ground only when the DM asks for the Underdark. A cavern:

```json
{"features":[{"id":"cave","geometry":{"type":"polygon","points":[[2.5,2],[5,1.6],[7.4,2.4],[8,4.2],[7.6,6.4],[5.8,7.8],[3.4,7.6],[2,5.8],[1.8,3.6]]},"environment":"stone_floor","role":"cavern","naturalEdges":"all","ceilingProfile":{"kind":"flat","feet":10}}]}
```

Role `corridor` draws dressed-stone walls, for built passages. A broad patch of brush, rubble, scree, oil or caltrops is a region `treatment` such as `{"kind":"walk_through_hazard","appearance":"oil"}` on walkable ground; it changes only the look, so save movement in `traversal` and damage in the Encounter Guide. Save rough ground as what makes it rough (a `rubble`, `scree` or `brush` treatment, or `mud`), never as bare floor marked `difficult`. Never draw people or save them as ground: a foe is an enemy marker, a crowd a rule in the Encounter Guide saying where it is (`{area:<id>}`) and what it does; other animals are objects.

## 4. Walls, doors and roofs

Build walls and doors from `barriers` and `openings`, never object words. A wall's vertices may be bare points: on its first save they become `v0`, `v1`, … in order, and a door names two vertices one after the other in `segment`, with `offsetFeet` from the first. Doors are shut unless the place or the story says open. A closed or locked door needs `"closure":{"traversal":"blocked","opacity":"opaque"}`. `leaves` is 1 when left out, 2 for double doors, 0 for an open gap (always `open`, with no `closure` or `form`). `form` is `plank` when left out, or `reinforced_timber`, `solid_slab`, `barred` (a door of bars) or `portcullis` (a gate that lifts; closed, its `closure` is `see_through`). A cell door is `plank` or `reinforced_timber`, closed, with a `see_through` closure. A wall and its door:

```json
{"features":[{"id":"hall-wall","barrier":"wall","vertices":[[2,2],[9,2],[9,7],[2,7]],"closed":true,"thicknessFeet":1,"heightFeet":10,"support":"ground","traversal":"blocked","opacity":"opaque","material":"wood"},{"id":"hall-door","opening":"doorway","barrier":"hall-wall","segment":{"from":"v1","to":"v2"},"offsetFeet":10,"widthFeet":5,"sillFeet":0,"apertureHeightFeet":7,"state":"closed","closure":{"traversal":"blocked","opacity":"opaque"}}]}
```

Resending a wall as bare points keeps a vertex's id only at its saved point: to keep a door on a vertex that moves, send the wall's vertices with their ids (`{"id":"v1","point":[9,2]}`).

Walls may meet: end one on another's line or corner, or cross it, at 30 degrees or more, and the drawing joins them. Save each stretch of wall once: never lay one wall along another or draw two rooms as rings sharing a side (leave the shared side out of one), and never end a wall in a door or window. A wall ending at a door's or gate's edge stays half its thickness clear of the opening.

Set `material` to what the wall is built from: `stone` (castles, towers, temples, manors, dungeons; the default), `rough_stone` (ruins, field walls, huts), `brick` (town buildings, sewers), `wood` (houses, shops, taverns, barns, partitions, ship hulls), `log` (cabins, frontier forts; a palisade, whose yard takes role `courtyard`), `wattle` (woven or living-wood shelters), `earth` (desert and adobe). `condition` `worn` or `ruined` changes only the look. Railings, parapets and fences take no material; battlements are `crenellated: true` on a parapet.

Every building needs a roof: put `"roof":{"form":"gable","material":"slate"}` on one room region inside each ring of walls; the server works out the rest. Forms: `gable`, `hip`, `pyramid`, `shed` on square corners, `cone`, `dome` on round ones, `flat`, or `open` for a roofless ruin; materials: shingle, thatch, slate, tile, wood, canvas. A roof people walk on or a wall walk: read `walls`.

## 5. Raised floors and stairs

A `platform` adds a floor with real `thicknessFeet`. Bridges, ramps and stairs are connectors, each end landing fully on its support at the same height; a ladder gives access and holds nothing up. Crossing in plan joins nothing. Ground under a bridge is playable only with 5 ft of headroom. Raised platforms usually save `supportKind`: `boarded_base` for a walled fort or tower, `open_posts` for a lookout, stilt hut or pier (it may stand over water), `hung` for a bracketed balcony. `boarded_base`, `solid_base` and `rock` are solid to the ground, so they need ground under every part. A ladder or stair onto a platform ends on an edge of its floor, never inside it; a ladder runs square to that edge, a stair keeps both ends parallel to it.

Each stair end opens onto a clear square of floor at its own height, never into a wall, off a ledge or through a door. A stair is held up by what it touches: a wall, the rock or the thing it climbs. Put it in its own stairwell exactly its size, with one long side on a wall, or with its top step on the edge of the dais, deck or ledge it climbs. Never free in a room, over a drop, or a sliver off a wall: touch the wall or leave a whole square (a stair beside a wall on y = 6 has its side at y = 6.1). Every stair is one square wide; a flight for one storey runs about 10 ft, two squares long, with 8 risers. Steps up a climbing passage fill it wall to wall, the passage one square wide there; steps up to a dais or stage go on its front edge, centred on the way in. When either way costs the room nothing, climb toward the north or west. For where each kind of place puts its stair, and a stair between floors, read `platforms`. A dais and its steps:

```json
{"features":[{"id":"dais","footprint":{"type":"rect","x":6,"y":3,"width":6,"height":3},"profile":{"kind":"flat","feet":2},"material":"stone_floor","traversal":"normal","thicknessFeet":2,"supportKind":"solid_base","role":"dais"},{"id":"dais-steps","connector":"stairs","traversal":"normal","material":"stone_floor","thicknessFeet":0.5,"risers":2,"from":{"support":"ground","segment":[[8.5,7],[9.5,7]]},"to":{"support":"dais","segment":[[8.5,6],[9.5,6]]}}]}
```

Stands for an arena or a theatre, a hatch, a ship's deck, a drawbridge or a ramp: read `platforms`.

## 6. Objects

The default answer's `objectWords` lists the shared words that draw, with their usual sizes; if they lack what you need, read `objects/<theme>` by purpose. Save the word you mean: a word that doesn't draw is left off the map, and the save names the nearest words that do. Never tell the DM Hazard & Hex can't draw something unless a save left it out. An object's word picks its drawing; its `name` is what players see and never changes the drawing. Put the kind in the word: "dragon skull", "summoning circle".

For a listed word or sized form, leave out `widthFeet`, `depthFeet`, `heightFeet`, `rotationDegrees`, `support`, `traversal` and `opacity`: the save fills its usual size, rotation 0, ground (liquid for a word that floats) and its usual movement; rocks, crystals, fungus and bones take their own size and turn. Explicit values win. An alias, a state word ("cold campfire") or a damaged word ("overturned cart") sends its own size, traversal and opacity. At rotation 0, width runs along x and depth along y, turning clockwise; a chair, throne or statue faces down the map (+y) at 0, left at 90, up at 180, right at 270.

Against a wall, set a thing's centre half the wall's thickness plus half its size across the wall off the wall's line (a `wall sconce` on a 1 ft wall: 0.25 square off a north or south wall). A fire's state goes in its word ("cold campfire", "roaring bonfire"): lit where people live, cold where they don't. Damage goes in the word too, but draws only for the words the `objectWords` rule names, plus `overturned wagon` and `overturned cart`. A powder keg is a `barrel` with `explosive: true`. Hang a thing (`hangs: true`, a cage, a lamp, a chandelier) only when the DM asks for one, over open floor. A control that works a toy draws as a `lever`, `winch`, `ship's wheel` or `hanging chain` beside what it moves; a crank, pin or valve doesn't draw, so pick a toy that needs none. Lay `study clutter` or `kitchen clutter` inside a table's footprint with `traversal: "normal"`. Cobwebs, timber supports, boats and more: read `object-placement`.

An object an Encounter Guide rule names is usually at least two-thirds of a square across, so the DM finds it at a glance. Keep roads and trails clear unless the DM asks for a blocked way. A powder keg beside an ordinary barrel, and a chair facing its table:

```json
{"features":[{"id":"barrel","object":"barrel","position":[3,3]},{"id":"keg","object":"barrel","explosive":true,"position":[4,3],"name":"Powder keg"},{"id":"table","object":"table","position":[7,4]},{"id":"chair","object":"chair","position":[7,3],"rotationDegrees":0}]}
```

## 7. Furnishing, ways in, callouts and markers

Furnish every room for what it's for, keeping open floor to move and fight: about one object per three squares of floor (more in a storeroom), one per eight in a yard, up to about 40 a room. Tavern: bar counter, tables, chairs, benches, barrels, fireplace. Kitchen: cook stove, kitchen table, cupboard, grain sacks, barrels. Guard room: table, chairs, weapon rack, plank bunks. Barracks: beds or bedrolls, chests, weapon rack. Storeroom: crates, barrels, grain sacks. Workshop: workbench, crates, brazier. Bedroom: bed, chest, desk, chair. Shrine: altar, statue, braziers, benches. `check_map` lists a near-empty room under `roomFindings`.

Heap things, one big piece with medium and small ones, against walls and in corners, never spaced evenly; room middles and the routes between ways in stay open. A ready-made group is one object the save builds into such a heap at the wall nearest its spot: `rock fall`, `crystal outcrop` or `fungus bed` (about one per 30 to 40 squares of cave), `supply heap`, `reading nook` (read `object-placement`). Beds stand head to a wall; chairs face their table, desk, counter or fire; a throne sits at the head of the room facing the way in; treasure sits at the back; market stalls line edges facing inward; cots and tents ring a campfire; trees form mixed clumps. A showpiece (a fireplace, a bar back, a shrine) goes on a north or west wall when it could go on several. Paths join routes, doors and landings; an obstruction has a visible reason, such as a `fallen tree`.

Ways in. A cave, dungeon or building map has one main way in from off the map, where the party arrives; every other passage, door or tunnel ends on the map or opens onto the outside drawn on it. Only a plain ask for a way off the map (an escape route off the edge, a road that leaves) earns a second; asked for several ways in ("tunnels in from two sides"), bring one from off the map and open the others onto a drawn hillside, ravine or yard. An outdoor map may run off the edge anywhere. Every place has a visible main entrance (a secret one only when the DM asks), and every place people stand, raised floors included, has a real way in the party can walk to: a door, a gap, stairs, a ladder, a ramp, a slope or a step of a foot or less. `check_map` names each place with none, and each extra route off the edge. Add a second way in where the place would have one (roughly one, perhaps two on a big map), as real geometry that ends on the map, and describe it as a `secret: true` feature of the Encounter Guide area it opens into. A stair from off the map: run the floor to the map's edge and put the landing on it. With no walking way in and water at the edge, the party lands by boat at the lowest shore within a foot of the water or deck within 15 ft of it. Anything DM-only (a hidden door, tunnel or trap, a place sealed on purpose): read `secrets`.

A callout is an `annotations` entry the DM sees beside the map. Call out the two to five best things at this table: toys, the prize, a find worth hunting, an item a player can grab and use ("Grab the potion of growth"). Each names one drawn thing and the fun thing to do with it ("Shove foes into the roaring hearth"): at most six words and forty characters, no colons or numbers; dice go in the Encounter Guide. Point it at its thing with `subject: {"featureId": "<id>"}`.

Markers are the DM's pieces: an `enemy` marker where each foe the Encounter Guide counts starts (for "1 per PC", the party size the DM gave, or four). On an enemy marker, set `tier` to "boss" for the fight's leader and "elite" for a tougher lieutenant; leave it off for ordinary foes. A marker's `label` never draws. Add a `start` marker only when the DM asks to plan where the party starts: one for the party, or one per player only when they begin apart (each locked in a different cell, say). Label each player's own start with that player's or character's name alone, and only when the DM gives it; the party's one start keeps no label. A callout and an enemy:

```json
{"features":[{"id":"note-keg","geometry":{"type":"point","x":4,"y":2},"text":"Kick the keg into the fire","subject":{"featureId":"keg"}},{"id":"boss","marker":"enemy","position":[12,6],"support":"ground","label":"Bandit chief","tier":"boss"}]}
```

## 8. The Encounter Guide

The map's private `plan`, the pages the DM runs the table from. Save it last with `put_encounter_plan`; it replaces any saved one, and its answer carries the map's `check` (from 300 objects it doesn't: run `check_map`). A place with no fight gets an `opening` and one or a few areas with features, and no creatures, rules or `combat`. The server refuses a field one character over its limit, naming each; aim at about three-quarters:

| Field | Limit | Aim |
|---|---:|---:|
| `opening` | 400 | 300 |
| Area `title`, `senses` | 40, 90 | 30, 70 |
| Feature `lead`, `text` | 40, 200 | 30, 150 |
| Rule `when`, `then` | 60, 300 | 45, 220 |
| Link | 120 | 90 |
| Creature `name`, `count` | 40 | 30 |
| Creature `look`, `breaks` | 120 | 90 |
| Creature `wants`, `fights` | 200 | 150 |
| Creature `stats` | 600 | 450 |
| Blows word, example, item line | 24, 160, 160 | 20, 120, 120 |

Up to 24 areas and 16 creatures; each area up to 8 features, 5 rules and 3 links; Blows up to 8 words in each list, 3 examples and 10 items. A page fills first: an area's page holds about four features and two rules beside one creature card without `stats`; each further card first listed there costs about a feature and a rule, and a card with `stats` half the page. Split a bigger place into two areas. A save that runs over a page names the parts (`detail.lines`): cut a line or two more than `overBy`, top first, keeping hazards, motives and Blows whole. A refused key (the list of area titles): shorten every too-wide title, and in two columns cut at least `detail.cutLines`.

On a one-level map an area may leave out `levelId`. Adapt this example's fiction and bounds:

```json
{"format":"booklet-2","opening":"A windy ford on the north road, held by toll guards who take a cut of every crossing. The party can pay, talk their way past, or shove a guard into the cold water.","areas":[{"id":"ford","title":"Toll ford","senses":"Cold wind, rushing water, wet wool and woodsmoke.","bounds":{"type":"rect","x":1,"y":1,"width":10,"height":8},"features":[{"lead":"Toll hut","text":"Two stools and a cash box holding 14 silver."},{"lead":"The ford","text":"Knee-deep and fast over slick stones; difficult terrain."},{"lead":"Rope rail","text":"Strung across the ford on two posts. Frayed through near the far bank.","secret":true}],"rules":[{"when":"If someone is shoved into the ford,","then":"DC 12 Strength save or fall prone in the water and get swept 10 ft downstream. Take 1d4 cold damage per party level, once."}],"creatures":["guards"]}],"creatures":[{"id":"guards","name":"Toll guard","look":"Patched wool coat, a spear and a tin whistle on a string.","count":"1 per PC","wants":"Two silver a head, or a story good enough to laugh at.","fights":"Holds the ford with spears and shoves foes into the water.","breaks":"Yields when half of them drop, or when paid double."}],"combat":{"words":{"verbs":["strike","shove"],"locations":["arm","shoulder"],"effects":["cloth tears","water splashes"]},"examples":["You [strike] its [arm]; [cloth tears]."],"items":[{"name":"Spear","owner":{"kind":"creature","id":"guards"},"lines":["The spear cuts your sleeve and grazes your arm."]}]}}
```

Areas go in walking order from the main entrance, secrets included; outdoors usually needs one to three. Each has `id`, `title`, `senses` and one locator: `spans`, the region and platform IDs it covers (no two areas share one), or `bounds` in squares covering only that area. Name another area as `{area:<id>}` in prose, never a typed room number and never in titles, names, leads, triggers or counts; it prints as "room 4".

- `opening`: up to three plain sentences, as a DM would pitch the fight to a friend; the last usually starts "The party can". Leave out how the fight starts and what winning or losing means. A place with no fight just says what it is.
- `senses`: two to twelve words, each a smell, sound, temperature, air or light.
- `features`: one object in the bold `lead`, one useful fact in `text`; `secret: true` for what the players haven't found.
- `rules`: toys first; `when` opens the sentence ("If someone is shoved into the hearth,"), `then` carries on with the effect, test and difficulty, both outcomes, when damage lands, how often, how long and the escape.
- `links`: an area an effect from elsewhere reaches names that rule.
- Creatures: list each in the `creatures` of every area it's in. A card has `name` (plain), `look` (one sentence), `count` as a formula ("1 per PC") unless the DM fixed a number, `wants`, `fights` (its tactics here), `breaks`. Leave `stats` out unless the DM gave a system and level and the creature isn't in that system's book as-is.
- `combat` (Blows, exactly when there are creatures): `words` fit to these bodies, one to three `examples` with slot words in square brackets (brackets nowhere else), and one `items` entry per weapon or ability, each line a resolved hit spoken to its target; at most ten items.

Write DM notes in plain, vivid words, never read-aloud ("you see"), and only what the drawing can't show. Finish what you start: a trap has a trigger, an effect and a clue; a find is a secret feature naming container and item, with the container as its `subject` so the container's card on the map shows it, plus a rule; an effect that changes the ground says how in its area, and areas it reaches link to it. Use only the system, party size and level the DM gave. A find to grab mid-fight: read `loot`. `check_map`'s advice on the opening, senses and plain words is optional.

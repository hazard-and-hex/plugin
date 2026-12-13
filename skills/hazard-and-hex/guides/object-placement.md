# Placing objects

Read for heaps of rocks, crystals, fungus or supplies, cobwebs, boats or hanging things, or to change saved objects.

## Heaps, not sprinkles

Great battle maps heap things: one big piece with a few medium and small ones, tight against a wall or in a corner, with the middle open to fight in and clear paths between the ways in. Things spaced evenly over a floor, each one square and all facing one way, look sown like seed.

- Place a ready-made group as one object: `rock fall`, `crystal outcrop`, `fungus bed`, `supply heap` or `reading nook`, with only its `id` and `position` (and `levelId` on a map with several levels), a square or two from the wall you want it against. The save builds it from drawings that draw: a big piece and smaller ones, each turned its own way, backed onto the wall or corner nearest that spot (on open floor, heaped round it), clear of walls, doors, stairs, markers and what's already there, with a 5-ft path past it. Groups build on the ground only, never on a platform or deck. It saves the parts as `<id>-1` (the big piece) to `<id>-n`, each an ordinary object; send the group again to move it, or delete the parts to remove it. In a narrow spot it builds smaller; where even that would close the way, the save refuses it and says what's in the way; with no room at all, it saves only the big piece there, for the save to check.
- Leave out the size and turn of `rock pile`, `boulder`, `rubble`, `stones`, `crystal cluster`, `mushrooms`, `bone pile` and `rock column`: each new one takes its own, the same every save, and a saved one keeps its size and turn when re-sent short. Send them only to set one.
- Dress a cave with about one group per 30 to 40 squares of floor, mostly at its walls: a `rock fall` where the roof came down, a `fungus bed` by water, a `crystal outcrop` in a corner. A storeroom wants a `supply heap` or two, a library or study a `reading nook`.
- `check_map` lists a room or cave whose rocks look stamped (one size at one turn), a cave whose things are spread evenly, and a near-empty cave, under `roomFindings`.

## Each object

Usually save an object named by an Encounter Guide rule at least about two-thirds of a square across in plan, so the DM can find it at a glance.

Keep roads and trails clear: no plants, rocks, trunks or other obstacles on them unless the DM asks for a blocked way, such as a `fallen tree` across it.

A control that works a toy draws as a `lever`, `winch`, `ship's wheel` or `hanging chain` when it is that kind of thing, and sits on or beside what it moves. A crank, wheel, pump, pin, valve, switch, pull, handle or pulley doesn't draw yet, so a save leaves it off the map: pick a toy that works without one.

`describe_capabilities` lists the shared object words that draw (`objectWords`), with their usual sizes, and one line per theme; if those lack what you need, choose `objects/<theme>` by purpose. Save the word you mean. If Hazard & Hex can't draw it, the save leaves it off the map and names the nearest drawings. Never tell the DM Hazard & Hex can't draw something unless a save left it out. An object's word picks its drawing; its `name` is what players see and never changes the drawing. Put the kind in the word: "dragon skull", "summoning circle". For a listed word, omit `widthFeet`, `depthFeet`, `heightFeet`, `rotationDegrees` and `support` to use its usual size, rotation 0 and ground, or liquid for a word marked "floats"; rocks, crystals, fungus and bones take their own size and turn instead (above). The server saves the full values. Send any of those fields to override it, and always send traversal and opacity. Use the exact word or sized form listed in the object guides. Any other name that draws (an alias, or a state name such as "cold campfire") needs `widthFeet`, `depthFeet` and `heightFeet`, and uses rotation 0 and ground, or liquid when the word it draws as floats; "rowboat" also has its own size, 10 x 4 x 2 feet. A shared drawing never supplies an alias's size. At rotation 0, width runs along X and depth along Y, and positive turns clockwise. A chair, throne or statue faces down the map (+y) at rotation 0, left at 90, up at 180 and right at 270; check the facing with `render_blueprint`.

Against a wall, set the centre of a thing that stands or hangs there half the wall's thickness plus half its size across the wall (at rotation 0: its depth on a north or south wall, its width on an east or west one) off the wall's line: for a `wall sconce` on a 1 ft wall, 1.25 ft (0.25 square) on a north or south wall, 1.5 ft (0.3 square) on an east or west one.

Put a fire's state in its object word ("cold campfire", "smouldering brazier", "roaring bonfire"): lit where people live or work, cold in an abandoned place. Damage goes there too ("overturned bench"), but draws only for the words the `objectWords` rule names; any other damaged word is left off the map. An `overturned wagon` or `overturned cart` draws too: the broken cart, on its side with its load spilled. These state names need width, depth and height unless the whole name is listed with its own size.

A `cobweb` fills the north-west corner of its footprint at `rotationDegrees` 0; set `rotationDegrees` to 90 for a north-east corner, 180 for south-east and 270 for south-west. Set its centre in from both walls by half the wall's thickness plus half its size, never on the corner point. A `spanning cobweb` hangs across a passage.

A powder keg is a `barrel` with `explosive: true`; an oil cask is a plain `barrel`. `explosive` absent or false means ordinary; only saved true allows the oil-leak drawing. Names and Encounter Guide text cannot enable it. The cue adds no area, damage, trigger or movement effect; mechanics stay in the Encounter Guide. An ordinary barrel beside an explosive barrel:

```json
{"objects":[{"id":"ordinary-barrel","kind":"object","levelId":"level-1","object":"barrel","position":[3,3],"traversal":"blocked","opacity":"opaque"},{"id":"explosive-barrel","kind":"object","levelId":"level-1","object":"barrel","explosive":true,"position":[5,3],"traversal":"blocked","opacity":"opaque"}]}
```

Hang a thing only when the DM asks for one hanging: a cage on a chain, a hanging lamp, a chandelier. Never add one yourself, chandeliers included. Save it with `hangs: true` and its height where it hangs from, the ceiling or the beam; the map draws it on chains, its shadow on the floor apart from it. A hanging cage is a `cage` and a hanging lamp a `lantern`, each with `hangs: true`. Without it a thing stands. Never set it on a thing against a wall: a tapestry, banner, sconce or trophy already hangs there. For now, hang it over open floor: nothing can be saved under it, and it needs floor beneath.

A scenery boat floats with `support: "liquid"` and holds nothing up. A boat people fight on is a `deck` platform (`platforms` shows one).

```json
{"objects":[{"id":"boat","kind":"object","levelId":"level-1","object":"rowboat","position":[5,5],"widthFeet":5,"depthFeet":10,"traversal":"blocked","opacity":"opaque"}],"levels":[{"id":"level-1","name":"Ground","floorHeightFeet":0,"extent":{"x":0,"y":0,"width":19,"height":13},"baseTerrain":{"kind":"liquid","material":"deep_water","surfaceFeet":0,"traversal":"blocked"},"approach":"exterior"}]}
```

Save `timber supports` across the tunnel. A single set is as wide as the tunnel and 2 ft along it (10 x 2 in a 10 ft tunnel); a run is as wide as the tunnel and its timbered length along it, longer than the tunnel is wide (10 x 30 is six sets, one every 5 ft).

Lay `study clutter` (books, papers, a candle) or `kitchen clutter` (plates, bread, meat, bottles) on a table, desk, counter or shelf: save it inside that furniture's footprint, where it may overlap it, with `traversal: "normal"`, and it draws on top. Alone on the floor it draws spilled; make that `difficult` if it slows people.


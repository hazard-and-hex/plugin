# Platforms, bridges, stairs and hatches

Read for stands, a balcony, a bridge, a ramp, a hatch or a stair between floors.

## Raised platforms

Platforms, bridges, ramps and stairs add surfaces to stand on, with real thickness; a ladder gives access and holds nothing up. Each end of a bridge, ramp or stairs lands fully on its support at the same height. Crossing over or under in plan joins nothing: a bridge over a road never lets you step from one to the other. In the deck example below, the bridge leaves 7.5 ft beneath it. Ground under any bridge is playable only where there is 5 ft of headroom. A castle drawbridge is a `bridge` in `wood_floor` with `drawbridge: true`, one end at the gate: it draws lowered, with its chains, and crosses like any bridge. `role` changes no physics.

Raised platforms usually save `supportKind`: walled fort/tower = `boarded_base`; lookout/treehouse on legs = `open_posts`; bracketed balcony = `hung`. `boarded_base`, `solid_base` and `rock` are solid to the ground, so they need ground (not water or a chasm) under every part; `open_posts` can stand over water, as a pier or a stilt hut does. A ship's `deck` platform usually leaves `supportKind` out, so it floats and draws with no posts. An enterable room beneath needs real walls/openings, not a body kind. A balcony sits inside the walls it hangs from; a whole floor is its own level. A ladder or stair reaching a platform ends on an edge of its floor (the outline, or an open hatch's rim unless the body is `boarded_base`, `solid_base` or `rock`), never inside the solid floor; a ladder runs square to that edge, and a climbing stair or ramp keeps both ends parallel to it: for a roof spanning x 10–15, y 6–12, a ladder from the street has `to.position` [12.5, 12] and `from.position` [12.5, 12.2].

A platform's parts can leave a gap for a ladder or a hatch; objects can't span the hole. Deck parts leave an open gap for the ladder here:

```json
{"platforms":[{"id":"deck","kind":"platform","levelId":"level-1","role":"deck","footprint":{"type":"parts","parts":[{"type":"rect","x":2,"y":2,"width":8,"height":2},{"type":"rect","x":2,"y":8,"width":8,"height":2},{"type":"rect","x":2,"y":4,"width":3,"height":4},{"type":"rect","x":7,"y":4,"width":3,"height":4}]},"profile":{"kind":"flat","feet":8},"material":"wood_floor","traversal":"normal","thicknessFeet":1}],"connectors":[{"id":"bridge","kind":"connector","levelId":"level-1","connector":"bridge","traversal":"normal","material":"wood_floor","thicknessFeet":0.5,"from":{"levelId":"level-1","support":"deck","segment":[[5,6],[5,7]]},"to":{"levelId":"level-1","support":"deck","segment":[[7,6],[7,7]]}},{"id":"ladder","kind":"connector","levelId":"level-1","connector":"ladder","traversal":"normal","opacity":"see_through","widthFeet":5,"depthFeet":1,"from":{"levelId":"level-1","support":"ground","position":[7,5]},"to":{"levelId":"level-1","support":"deck","position":[7,5]}}]}
```

A ship seen only from its top deck usually uses one `deck` platform with a `polygon` footprint shaped like a hull: a pointed bow, sides that bow out, about three times as long as wide. A wreck usually keeps that hull with a gap in its rail; follow the DM when they ask for another shape (a barge, a wreck broken in two). A ship with decks below builds each deck as its own level, with a hull-shaped floor region; read `levels`.

A hatch on one level sits in a platform: `opening: "hatch"`, the platform as `support`, an `aperture` inside the platform's parts and clear of other holes and steps, and a state of `open`, `closed` or `locked`. Closed and locked hatches are flush panels you can walk on; an open one removes the floor. A hatch alone gives no way down: add a ladder or stairs. A ship's cargo hatch, shown on one level (for a hold the party can enter, make the hold its own level; read `levels`):

```json
{"platforms":[{"id":"cargo-deck","kind":"platform","levelId":"level-1","role":"deck","footprint":{"type":"polygon","points":[[4,0],[5.5,2.5],[6,5],[5.5,10],[5,12],[3,12],[2.5,10],[2,5],[2.5,2.5]]},"profile":{"kind":"flat","feet":10},"material":"wood_floor","traversal":"normal","thicknessFeet":1}],"openings":[{"id":"cargo-hatch","kind":"opening","levelId":"level-1","opening":"hatch","support":"cargo-deck","aperture":{"type":"rect","x":3,"y":3,"width":2,"height":2},"state":"open"}],"connectors":[{"id":"hold-ladder","kind":"connector","levelId":"level-1","connector":"ladder","traversal":"normal","opacity":"see_through","widthFeet":3,"depthFeet":0.5,"from":{"levelId":"level-1","support":"ground","position":[4,4]},"to":{"levelId":"level-1","support":"cargo-deck","position":[5,4]}}]}
```

## Stands

For an arena, a stadium, an amphitheatre or a theatre, send the seating as one `stands` item in `put_features`. The save builds its rows and aisle steps and keeps those, never the item: a read gives the rows. The drawing draws each row's seats and a shadow on every step, so add no bench objects on the rows.

- The item names `id`, `kind: "stands"`, `levelId`, `front`, `faces`, `rows`, `rowDepth`, `frontFeet` and `riseFeet`. `front` is the front row's front edge along the floor, as points in squares: two for a straight run, more for an arc, and with `closed: true` a ring round the floor (a point a corner; up to 24 sides, and the save refuses more). `faces` is a point on the floor the seats look at: the rows climb away from it.
- Usually `rows: 3`, `rowDepth: 1.5` (a seat and a walkway; under 1 square nobody can walk it) and `riseFeet: 2.5`. `frontFeet` is the front row's height above the floor: in an arena usually 6 to 10 ft, behind a wall 3 ft taller than it, so the sand is a pit.
- The ranges: `front` 2 to 25 points (24 sides at most; a gate doesn't count), `rows` 1 to 12, `rowDepth` up to 10 squares, `frontFeet` up to 100, `riseFeet` up to 20, `gateWidth` and `aisleWidth` up to 10 squares.
- `aisles` and `gates` list sides of `front`, counted from 0 (side 0 runs from the first point to the second). An aisle is steps one square wide up that side's middle, from the front row to the top: 4 to 6 serve a ring. A gate is a tunnel under the rows at that side's middle, 2 squares wide unless `gateWidth` says otherwise. A side takes an aisle or a gate, never both.
- Every aisle is a flight up every row, and the drawing can only afford so many. With the pit wall, on a floor up to 40 squares across, these draw: 3 rows with an aisle on every side of a ring of up to 12 sides, or with up to 6 aisles on 16 sides; 4 rows with up to 6 aisles on 12 sides; and one or two gates with any of them. More rows take fewer aisles. The save measures the whole map, refuses more and says what to cut.
- The rows are saved as platforms `<id>-row-1` (the front row), `<id>-row-2` and so on, with `-a`, `-b` after the number where gates cut a ring into stretches. Name a row's ID as the `support` of what stands on it. Sent again with the same `id`, the item replaces its rows; name any row, stair or slab it no longer makes in `deleteFeatureIds`.
- Add a way up from outside or a gate passage: stairs or a ladder to the front or back row.
- An arena's gates usually open onto a market: leave 8 to 12 squares outside one gate for `market stall`s in rows facing a street, `awning`s along the stands' outer wall, a `cart` or `wagon` or two, and crates, barrels and sacks beside them.

Three rows facing a stage to the north, with one aisle:

```json
{"features":[{"id":"stands","kind":"stands","levelId":"level-1","name":"Stands","front":[[2,8],[17,8]],"faces":[9.5,4],"rows":3,"rowDepth":1.5,"frontFeet":2.5,"riseFeet":2.5,"aisles":[0]}]}
```

For seating the item can't describe, build the rows by hand: one platform a row with `role: "stands"`, `solid_base`, `stone_floor` and as thick as it is high, each row one rise above the row in front. An aisle is a flight of `stairs` per riser, its foot on the lower row half a row back from the riser, its top on the next row's front edge, with 4 risers. Over a tunnel, give each row its own platform, `role: "stands"`, 1 ft thick, with no `supportKind`, so the way through stays open beneath.

The same three rows and their aisle built by hand:

```json
{"platforms":[{"id":"row-1","kind":"platform","levelId":"level-1","name":"Front row","role":"stands","footprint":{"type":"rect","x":2,"y":8,"width":15,"height":1.5},"profile":{"kind":"flat","feet":2.5},"material":"stone_floor","traversal":"normal","thicknessFeet":2.5,"supportKind":"solid_base"},{"id":"row-2","kind":"platform","levelId":"level-1","name":"Middle row","role":"stands","footprint":{"type":"rect","x":2,"y":9.5,"width":15,"height":1.5},"profile":{"kind":"flat","feet":5},"material":"stone_floor","traversal":"normal","thicknessFeet":5,"supportKind":"solid_base"},{"id":"row-3","kind":"platform","levelId":"level-1","name":"Back row","role":"stands","footprint":{"type":"rect","x":2,"y":11,"width":15,"height":1.5},"profile":{"kind":"flat","feet":7.5},"material":"stone_floor","traversal":"normal","thicknessFeet":7.5,"supportKind":"solid_base"}],"connectors":[{"id":"aisle-1","kind":"connector","levelId":"level-1","connector":"stairs","traversal":"normal","from":{"levelId":"level-1","support":"row-1","segment":[[9,8.75],[10,8.75]]},"to":{"levelId":"level-1","support":"row-2","segment":[[9,9.5],[10,9.5]]},"material":"stone_floor","thicknessFeet":0.5,"risers":4},{"id":"aisle-2","kind":"connector","levelId":"level-1","connector":"stairs","traversal":"normal","from":{"levelId":"level-1","support":"row-2","segment":[[9,10.25],[10,10.25]]},"to":{"levelId":"level-1","support":"row-3","segment":[[9,11],[10,11]]},"material":"stone_floor","thicknessFeet":0.5,"risers":4}]}
```

## Stairs

The server checks the rules that always hold and names the stair that breaks one; fix what it says. Each end opens onto a clear square of floor at its own height, never into a wall, off a ledge or through a door. A stair between floors comes up inside the upper floor's walls, railing or parapet, through one hole over the whole flight (guide `levels`), unless it is an outside stair up the building's wall.

**Where a stair goes.** A stair is held up by what it touches: a wall, the rock, or the thing it climbs. `check_map` names a stair that touches nothing, stands over a drop, or sits a sliver off a wall.

Give every stair one of these homes:

- **Its own stairwell** (the usual one in a dungeon, cellar, cave or tower): a slot exactly as wide and as long as the flight, with wall or rock on both long sides, cut off the edge of a room or cave. Its closed end is the stair's top; its open end is the foot.
- **Along a wall** (the usual one in a house, inn or hall): one long side on the wall for the whole flight, the foot beside the room's door with a clear square before it, the top toward the corner. In a round room it curves along the wall.
- **The edge of what it climbs** (a dais, stage, deck, terrace or ledge): the top step is that edge. Put the flight at an end of the edge against the side wall, or in the middle of the front facing the way in. Up a tall ledge, run it along the rock beside the ledge.
- **Outdoors:** along the face of the slope or cliff, rock on the uphill side; or square to a door, one square wide.

Never:

- free in a room or cave with floor on both long sides. Only a show stair in a great hall stands out from the wall: centred on the back wall, its top against the wall or the gallery.
- over a chasm, pit, lava or water, or in a `void` area, even between floating islands. A bridge crosses a gap, and a stair climbs on an island's edge. A stair down a chasm runs along its wall.
- a strip of floor narrower than a square between a stair and a wall, beside it or past its top. Touch the wall or leave a whole square. A wall is 1 ft thick on its line, so a stair beside a wall on y = 6 has its side at y = 6.1.

**Size.** Every stair is one square wide. A flight for one storey runs about 10 feet, two squares, with 8 risers; it may end on a one-square landing. Turn only on a landing. A climb of more than 15 ft turns on a one-square landing or is a spiral stair.

**Both floors.** On the floor it climbs from, the top stands against a wall the floor above doesn't have (the end of its stairwell, a doorway in line), or stops a whole square short. On the floor above, the hole is the flight's footprint on the same wall, its long sides and low end closed by the wall or a railing, and a clear square of floor lies past the top. Stairs between three floors share one well.

Put it where that kind of place puts it:

- House, inn, shop: along a wall of the main room or in its own closet beside it; the cellar stair in a back corner or behind a door.
- Keep, tower: curving along the round wall, or a spiral in a corner turret.
- Dungeon, tomb, cellar complex: in a passage between rooms, wall to wall.
- Cave: in a neck between caves, in a cut through a ledge's face, or along the cavern wall beside the ledge. A stair to another level is a slot cut into the rock off the cavern's edge, rock on both sides on both levels. Never a flight in the open cavern, and never a void to make room for it.
- Temple: front steps on the centre line, one square wide; the crypt stair to one side.
- Library: a small stair in a corner (often behind a bookcase), ladders along the shelves.
- On a ship, hatch stairs go down the middle of the deck under a hatch (or a ladder does), and short stairs climb to each raised deck at its corners, against the hull.
- Great hall, the one exception: a show stair on the centre line of the back wall, its head against the wall or gallery.

Within one floor:

- Where a corridor or cave passage climbs, the steps usually fill it wall to wall, one square wide: narrow the passage to one square there. This is the commonest stair on one floor.
- Steps up to a raised deck, terrace, gallery or ledge usually go at its ends against the side walls, often a pair on a long edge.
- Steps up to a dais, altar or stage usually go on its front edge, centred on the aisle or door, one square wide.

Outside:

- Entrance steps usually meet the door square to the wall, centred on it, one square wide.
- A stair up to an upper door, wall walk or terrace usually runs along the wall or edge, its top at the door or the walk's end.
- Sometimes steps fill a cave mouth or a gap in a wall, or go down into water at a path's end.

When a stair could run either way at no cost to the room, have it climb toward the north or west: the side and isometric views look from the south-east, and a stair climbing away from them reads best. The rules above come first.

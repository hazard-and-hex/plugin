# Levels

Read for more than one level.

## When a map gets more levels

Add a level only when the DM asks: build each floor, storey, cellar, basement, deck or "level" they ask for as its own level, joined to the next by stairs or a ladder. A tower with three floors is three levels. A sloping cave can stay on one level.

Name each level in words alone, as "Cellar", not "B1 · Cellar" or "Second Floor: Library": the map numbers the levels itself, 1 for the floor at height 0, 2 and up above it, B1 for the first level below. Put the floor the party walks in on at height 0, even when the rest of the map is dug down below it.

Size the whole picture, not each level, to fill whole sheets. Each level is a panel the size of the frame, in one picture: two side by side, three stacked, four in a 2 by 2 grid, turned if that is closer to square. The picture prints on overlapping 7 by 10 sheets, so keep its sides at or just under the clean lengths in `new-map`: two 13 by 10 levels stack to 13 by 20 on six sheets, at 13 by 9 to 13 by 18 on four. Frame the largest level tightly. Send the first save with `maxSheets: 24`, where print stops: above it nothing is saved and `printedTotal` says how many sheets it needs; shrink the frame and each level's extent in the draft's `changes`, keeping `maxSheets: 24`; never raise it. `check_map` warns above eight sheets per panel or 24 total.

Heights on a level are local to its floor; the server adds the level's `floorHeightFeet` once. Leave a level's `context` out: the next lower level with `approach: "exterior"` already shows faintly under it. A `context` may name only such a level. Usually place ladders and hatches by a wall. Where people walk past a hole, and on the rim a ladder's top stands on, keep more than one square of clear floor between the hole and the wall: a one-square strip beside a wall is too narrow to walk or step off onto.

A ladder down through a floor: a cellar at site height -10 under a ground floor at 0. The `floor_hole` is on the upper level and names the level below. The ladder's top (`to`) stands on the hole's rim. Its foot (`from`) stands on the lower floor under the hole, usually 0.1 to 1 square in from that rim. A leaning ladder sent top first is saved foot first; `endsSwapped` in the answer says so. The lower level has a room under the hole. Here the wall is north of the hole at y 2, and the ladder's top is on the south rim at y 4. This example saves as it stands.

```json
{"levels":[{"id":"ground-floor","name":"Ground Floor","floorHeightFeet":0,"extent":{"x":12,"y":0,"width":5,"height":6},"baseTerrain":{"kind":"ground","material":"wood_floor","profile":{"kind":"flat","feet":0},"traversal":"normal","vegetation":{"kind":"none"}},"approach":"exterior"},{"id":"cellar","name":"Cellar","floorHeightFeet":-10,"extent":{"x":12,"y":1,"width":5,"height":5},"baseTerrain":{"kind":"solid","material":"solid_rock","baseFeet":0,"heightFeet":10},"approach":"via-links"}],"regions":[{"kind":"region","levelId":"cellar","environment":{"kind":"ground","material":"stone_floor","profile":{"kind":"flat","feet":0},"traversal":"normal","vegetation":{"kind":"none"}},"role":"room","ceilingProfile":{"kind":"flat","feet":8},"id":"cellar-room","name":"Cellar","geometry":{"type":"rect","x":13,"y":2,"width":3,"height":3}}],"barriers":[{"id":"north-wall","kind":"barrier","levelId":"ground-floor","barrier":"wall","support":"ground","vertices":[{"id":"west","point":[13,2]},{"id":"east","point":[16,2]}],"closed":false,"thicknessFeet":1,"heightFeet":10,"traversal":"blocked","opacity":"opaque"}],"openings":[{"id":"trapdoor-hole","kind":"opening","levelId":"ground-floor","opening":"floor_hole","support":"ground","aperture":{"type":"rect","x":14,"y":3,"width":1,"height":1},"belowLevelId":"cellar"}],"connectors":[{"id":"cellar-ladder","kind":"connector","levelId":"cellar","connector":"ladder","traversal":"normal","opacity":"see_through","widthFeet":2.5,"depthFeet":0.5,"from":{"levelId":"cellar","support":"ground","position":[14.5,3.7]},"to":{"levelId":"ground-floor","support":"ground","position":[14.5,4]},"through":["trapdoor-hole"]}]}
```

A stair between levels lands each end on its own level's floor, and one `floor_hole` on the upper level covers the whole flight: for a stair from [[3,6],[4,6]] up to [[3,3],[4,3]], a hole at x 3, y 3, 1 wide and 3 high, named in the stair's `through`. A spiral stair's end off its radial by rounding is laid on the radial when it saves, and the move is listed in `moved`; send those values if you send the feature again. If a save refuses a stair or ladder between levels, send its `detail.fix`.

A spiral stair between levels: start and end its turn on 0, 90, 180 or 270 degrees so each landing is exact in short numbers, from the inner edge to the outer edge along its radial. One `floor_hole` on the upper level covers the turn: round a post it reaches the center; round an open well it is a band over the treads (spiral-stairs guide). Spirals stacked on one center stop at a landing on each floor; the next starts past it. A 270-degree turn up a tower, as one `put_features` on a map whose upper level is `upper-floor` at 10 feet:

```json
{"features":[{"id":"stair-well","levelId":"upper-floor","opening":"floor_hole","support":"ground","belowLevelId":"ground-floor","aperture":{"type":"polygon","points":[[6,6],[6,4.75],[4.75,4.75],[4.75,7.25],[7.25,7.25],[7.25,6]]}},{"id":"spiral-stair","levelId":"ground-floor","connector":"spiral_stairs","traversal":"normal","material":"stone_floor","thicknessFeet":0.5,"center":[6,6],"postRadiusFeet":1,"outerRadiusFeet":6,"startAngleDegrees":0,"sweepDegrees":270,"risers":16,"from":{"levelId":"ground-floor","support":"ground","segment":[[6.2,6],[7.2,6]]},"to":{"levelId":"upper-floor","support":"ground","segment":[[6,5.8],[6,4.8]]},"through":["stair-well"]}]}
```

A hatch between levels names its `floor_hole` as `hole` and omits `support` and `aperture`. For the stairs each kind of place uses, and for a platform, balcony or hatch, read `platforms`.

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

Connect supported ends: a hole or a shaft on its own is no way down. A shaft or a drop in `levelLinks` is a one-way link the access check doesn't prove; a drop runs from the upper level to the lower. For an upper entrance that is truly off the map, run stairs or a passage to a supported landing at its height that reaches the map's edge. Give a cave, dungeon or building map one way in from off the map unless the request seals it (guide `details`); other levels are reached from inside. With no walking way in and water at the map's edge, the party lands by boat at the lowest shore or deck. For a swim out to a wreck, save the water between as `deep_water` with `traversal: "difficult"`. When the check proves the whole route, it needs no waiver; when it can't, add one in `secrets` (guide `secrets`).

The whole-map picture shows every level; look at that. Render one level only to check a detail, one picture at a time.

## A lift in a mine shaft or well

Use a `lift` connector for a cage or bucket on a rope. First save one `shaft` in `levelLinks`, with a matching `floor_hole` on every floor it crosses; the shaft can end on the lowest floor. Put the carrier's rectangular `footprint` inside that shaft. Give it `form: "cage"` or `"bucket"`, `shaft: "<shaft-id>"`, and supported boarding points in `from`, `stops` and `to`, lowest to highest. Each point has `levelId`, `support` and `position`; it stands on ground or a platform at the carrier's edge. Serve each level at most once. Use `stops: []` for two levels and `parkedAt: "<served-level-id>"` for where it waits. Read the complete saving example at `describe_capabilities` with `schema: "/examples/connector/lift"`.

Keep the carrier at least one square wide and deep, with five feet of clear air above it along its travel. Leave supported boarding ledges touching its edge, outside any hatch panel. For a shaft with a ladder as well, put the ladder against one shaft wall, name the same `shaft` on it, and keep its body outside the carrier's path. A ladder joins two levels, so a ladder the whole way down a shaft through three levels is two ladders at the same spot: each names the `shaft` and stands against the same shaft wall; on a floor the shaft carries on through, the ladder's end stands on the hole's rim (for a shaft at x 4 to 7, x 7). A lift belongs to its lowest level: `levelId` is `from.levelId`. The lift carries people both ways between its served levels wherever it is parked. A closed hatch shuts that route in the saved map; the access check can open it and says so. `traversal: "blocked"` stops the lift. Objects and markers cannot use the lift as their support.

The map draws the cage or bucket from above in the shaft on its `parkedAt` level, and its rope running down the open shaft on each floor above it; a floor below shows the shaft without it. Do not add a cage or bucket object to stand in for it.

## Two floors: the inn

A stacked building usually keeps its outer walls in the same place from floor to floor; change the outline where the building has a setback or an overhang. Give each upper storey a `ground` base with a wood or stone floor and an `extent` covering only that floor. Use a solid-rock base for a level carved into rock.

Ground Floor at site height 0 and Upstairs at 10 each use `ground` with `wood_floor` at local 0. Ground Floor rooms have `ceilingProfile` at local 9; the yard has none. The 9-to-10-foot band is unknown, not invented slab or earth. Upstairs walls and furniture stand on its `ground`. An upstairs `floor_hole` names Ground Floor in `belowLevelId`, cuts its ceiling over the aperture, and is listed in the stairs' `through`; connect supported landings through clear air. An upstairs ceiling still bounds that air. The cut has a floor edge, no rock face or wall below. A 10-foot wall does not collide with a ceiling profile; a real slab does. Use no second whole-floor platform. Only a floor with a visible underside, such as a balcony, needs a slab over void with explicit thickness and a matching ceiling below where applicable.

A connector between levels belongs to either end's level, and each end stands on its own level's ground or platform. A cellar uses a solid base and carved rooms with ceilings. Carved rooms that touch open into one room; keep rooms apart with a square of rock and join them by a passage one or two squares wide. Carve the stairwell exactly as wide and as long as its flight, with no strip beside it or past its top; leave five feet of walking headroom, using the floor hole to clear the upper treads.

## Attics and roofs

Add a requested attic, or an upper floor smaller than the ground (a tower, an upstairs over a yard), as a level whose `extent` covers only its floor in shared XY. Join it through a `floor_hole` by stairs or ladder. Save the roof on a room of the floor below (guide `walls`). Roofs draw in colour around upper floors and add no walkable support.

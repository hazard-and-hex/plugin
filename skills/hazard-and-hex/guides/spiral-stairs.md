# Spiral stairs

Read to add spiral stairs.

## Spiral stairs

Spiral stairs save treads round a central post, or round an open well with `openWell: true`. `center` and landings are in squares; radii and thickness in feet. Zero degrees points right, and a positive sweep turns clockwise, up to 330 degrees either way. `postRadiusFeet` is where the treads start: the post's edge, or the well's. Landings lie on the start and end radial edges, fully on their support, each from the inner edge to the outer edge. Keep platforms outside the turn and the post. The treads show the turn, so the drawing needs no arrows. One turn reaches a landing; for a taller climb, link turns through a middle landing.

A single half turn reaches a ten-foot landing:

```json
{"platforms":[{"id":"spiral-landing","kind":"platform","levelId":"level-1","footprint":{"type":"rect","x":3.5,"y":3,"width":1.3,"height":2},"profile":{"kind":"flat","feet":10},"material":"wood_floor","traversal":"normal","thicknessFeet":1,"supportKind":"hung"}],"connectors":[{"id":"spiral-stairs","kind":"connector","levelId":"level-1","connector":"spiral_stairs","traversal":"normal","from":{"levelId":"level-1","support":"ground","segment":[[5.2,5],[6.2,5]]},"to":{"levelId":"level-1","support":"spiral-landing","segment":[[4.8,5],[3.8,5]]},"center":[5,5],"postRadiusFeet":1,"outerRadiusFeet":6,"startAngleDegrees":0,"sweepDegrees":180,"risers":16,"material":"wood_floor","thicknessFeet":0.5}]}
```

For a taller climb, link two turns through a wider middle landing:

```json
{"platforms":[{"id":"spiral-landing","kind":"platform","levelId":"level-1","footprint":{"type":"rect","x":2.2,"y":3,"width":2.6,"height":2},"profile":{"kind":"flat","feet":10},"material":"wood_floor","traversal":"normal","thicknessFeet":1,"supportKind":"hung"},{"id":"upper-landing","kind":"platform","levelId":"level-1","footprint":{"type":"rect","x":0.5,"y":3,"width":1.3,"height":2},"profile":{"kind":"flat","feet":20},"material":"wood_floor","traversal":"normal","thicknessFeet":1,"supportKind":"hung"}],"connectors":[{"id":"spiral-stairs","kind":"connector","levelId":"level-1","connector":"spiral_stairs","traversal":"normal","from":{"levelId":"level-1","support":"ground","segment":[[5.2,5],[6.2,5]]},"to":{"levelId":"level-1","support":"spiral-landing","segment":[[4.8,5],[3.8,5]]},"center":[5,5],"postRadiusFeet":1,"outerRadiusFeet":6,"startAngleDegrees":0,"sweepDegrees":180,"risers":16,"material":"wood_floor","thicknessFeet":0.5},{"id":"upper-spiral","kind":"connector","levelId":"level-1","connector":"spiral_stairs","traversal":"normal","from":{"levelId":"level-1","support":"spiral-landing","segment":[[2.2,5],[3.2,5]]},"to":{"levelId":"level-1","support":"upper-landing","segment":[[1.8,5],[0.8,5]]},"center":[2,5],"postRadiusFeet":1,"outerRadiusFeet":6,"startAngleDegrees":0,"sweepDegrees":180,"risers":16,"material":"wood_floor","thicknessFeet":0.5}]}
```

Between levels, each landing stands on its own level's floor, exactly on its radial edge from the inner edge to the outer edge: start and end the turn on 0, 90, 180 or 270 degrees so its numbers are short. A `floor_hole` on the upper level covers the flight and stops at both radial edges, so the top lands on floor; round a small post, a rectangle over the turn does. A half turn up to `upper-floor` at 10 feet, as one `put_features`:

```json
{"features":[{"id":"stair-well","levelId":"upper-floor","opening":"floor_hole","support":"ground","belowLevelId":"ground-floor","aperture":{"type":"rect","x":4.75,"y":6,"width":2.5,"height":1.25}},{"id":"spiral-stair","levelId":"ground-floor","connector":"spiral_stairs","traversal":"normal","material":"stone_floor","thicknessFeet":0.5,"center":[6,6],"postRadiusFeet":1,"outerRadiusFeet":6,"startAngleDegrees":0,"sweepDegrees":180,"risers":16,"from":{"levelId":"ground-floor","support":"ground","segment":[[6.2,6],[7.2,6]]},"to":{"levelId":"upper-floor","support":"ground","segment":[[5.8,6],[4.8,6]]},"through":["stair-well"]}]}
```

## Round a tower's wall

For a stair winding up inside a tower's wall, give each spiral `openWell: true`, treads at least 5 ft wide, and `outerRadiusFeet` at least half a foot inside the wall's face. Put one flight on each floor round the same `center`. Each flight ends on a landing: a quarter turn of floor along the wall before the next floor's flight starts. Each end runs its whole radial, from `postRadiusFeet` to `outerRadiusFeet`, and every flight starts and ends on 0, 90, 180 or 270 degrees, so each end's numbers are exact: an end short of its radial, or rounded off it, saves but leaves no way up. Each upper floor gets a `floor_hole` over the flight below it only, never over the landing: a band with corners every 10°, the outer ones at 1.005 × `outerRadiusFeet` from the center, the inner ones on `postRadiusFeet`. If the save refuses the hole, send the hole in the refusal's `detail.fix` or `detail.example`.

Floors `ground-floor` at 0 ft, `upper-floor` at 10 ft and `top-floor` at 20 ft; treads 10 to 15 ft round [8,8]; the wall's inner face at least 3.1 squares out. The first flight and its hole, as one `put_features`:

```json
{"features":[{"id":"well-upper-floor","levelId":"upper-floor","opening":"floor_hole","support":"ground","belowLevelId":"ground-floor","aperture":{"type":"polygon","points":[[4.98,8],[5.03,7.48],[5.17,6.97],[5.39,6.49],[5.69,6.06],[6.06,5.69],[6.49,5.39],[6.97,5.17],[7.48,5.03],[8,4.98],[8,6],[7.65,6.03],[7.32,6.12],[7,6.27],[6.71,6.47],[6.47,6.71],[6.27,7],[6.12,7.32],[6.03,7.65],[6,8]]}},{"id":"wall-stair-1","levelId":"ground-floor","connector":"spiral_stairs","traversal":"normal","material":"stone_floor","thicknessFeet":0.5,"center":[8,8],"postRadiusFeet":10,"outerRadiusFeet":15,"openWell":true,"startAngleDegrees":180,"sweepDegrees":90,"risers":16,"from":{"levelId":"ground-floor","support":"ground","segment":[[6,8],[5,8]]},"to":{"levelId":"upper-floor","support":"ground","segment":[[8,6],[8,5]]},"through":["well-upper-floor"]}]}
```

The second flight starts a quarter turn past where the first ends: that quarter is the landing. It and its hole:

```json
{"features":[{"id":"well-top-floor","levelId":"top-floor","opening":"floor_hole","support":"ground","belowLevelId":"upper-floor","aperture":{"type":"polygon","points":[[11.02,8],[10.97,8.52],[10.83,9.03],[10.61,9.51],[10.31,9.94],[9.94,10.31],[9.51,10.61],[9.03,10.83],[8.52,10.97],[8,11.02],[8,10],[8.35,9.97],[8.68,9.88],[9,9.73],[9.29,9.53],[9.53,9.29],[9.73,9],[9.88,8.68],[9.97,8.35],[10,8]]}},{"id":"wall-stair-2","levelId":"upper-floor","connector":"spiral_stairs","traversal":"normal","material":"stone_floor","thicknessFeet":0.5,"center":[8,8],"postRadiusFeet":10,"outerRadiusFeet":15,"openWell":true,"startAngleDegrees":0,"sweepDegrees":90,"risers":16,"from":{"levelId":"upper-floor","support":"ground","segment":[[10,8],[11,8]]},"to":{"levelId":"top-floor","support":"ground","segment":[[8,10],[8,11]]},"through":["well-top-floor"]}]}
```

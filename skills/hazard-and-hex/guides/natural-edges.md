# Natural edges

Read for a stream, a river or a wall's natural edges.

Use natural edges on every edge nature made: caves, banks, forest, groves, sand, gravel and mud patches, ponds and tide pools. Keep straight edges for built things. Natural places usually use polygons of 6 to 10 points, with the bends drawn in. Round ones take more points (guide `layout`). `naturalEdges`: unique in-range outgoing polygon indices, zero-based. Remap indices when reversing or reordering points. `naturalToNext: true` marks a barrier vertex's outgoing edge, including a closed barrier's closing edge; never on an open barrier's last vertex. Omit to keep ink; `naturalEdges: []` clears flags. The flags change only the drawing: they roughen the ink by at most about 0.15 of a square, in both views, and not at a join or a chasm rim. Geometry, movement, sight, support and contact stay as saved. Later regions hide earlier edges and own the boundaries they share.

Shape water the same way on every map. Give a stream's banks a bend or a change of width every 2 to 3 squares. A region lying over a stream (a ford, shallows) marks the banks it shares natural, like the stream's. Water pieces join edge to edge at the same width; a change of width slants over a square or more and is marked natural, and a wider piece never leaves a square end exposed beside a narrower one. Keep water inside the cave or room it runs through.

A cave wall and a creek with two natural banks on the base example's open ground:

```json
{"regions":[{"id":"creek","kind":"region","levelId":"level-1","geometry":{"type":"polygon","points":[[5,1],[7,1],[7.5,3],[7,5],[7.5,7],[7,9],[5,9],[5.5,7],[5,5],[5.5,3]]},"environment":{"kind":"liquid","material":"shallow_water","surfaceFeet":0,"traversal":"normal"},"naturalEdges":[1,2,3,4,6,7,8,9]}],"barriers":[{"id":"cave-wall","kind":"barrier","levelId":"level-1","barrier":"wall","vertices":[{"id":"a","point":[2,2],"naturalToNext":true},{"id":"b","point":[2,6]}],"closed":false,"thicknessFeet":1,"heightFeet":10,"support":"ground","traversal":"blocked","opacity":"opaque"}]}
```

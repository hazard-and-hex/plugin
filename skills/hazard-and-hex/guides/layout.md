# Layout

Read to grow a saved map's frame.

Guide examples are fragments for a 19 by 13 grass base whose level is `level-1`; fit them into your map.

Choose the light before the first save; read `lighting` for night scenes.

## Size in sheets

The map prints at one square per inch on sheets of 7 by 10 squares, whatever paper the DM uses, so the map's size is what prints. Talk to the DM about sheets, never paper.

On one level, a single room or camp fits two sheets and a typical fight four to six. Go past eight only when the request needs the room (a village, several places to fight through, a long fixed distance); twelve is the most unless the DM names a size, and `check_map` warns above eight. Maps with several levels run bigger (`levels`).

When the DM names the size of their mat or screen, in any unit, a one-level map fills it at one square per inch, rounded down to whole squares and turned to suit the place: a 24 by 36 inch mat, or a 2 by 3 foot one, is a 36 by 24 map on 16 sheets; 60 by 90 centimetres is 35 by 23; 1400 by 1050 pixels at 70 a square is 20 by 15. Fill it exactly rather than picking a sweet spot. Print takes up to 24 sheets; for a bigger size, build the largest map inside it whose `printedTotal` is 24 or fewer (a 3 by 4 foot table fills best as 39 by 36 on 24 sheets; 48 by 36 needs 30). A printer paper size is not a size to fill; the map tiles across sheets. A distance in the story, such as a 200-foot bridge, is not a named size.

Pick a size from the sweet spots. Round numbers cost sheets: 20 and 30 sit one past the clean lengths 19 and 29, so 20 by 20 prints on nine sheets and 19 by 19 on six. 19 wide by 13 tall fills four sheets in landscape.

| Sheets | Sweet spots, wide × tall (turn for a tall map) |
|---:|---|
| 1 | 8–10 × 6–7 |
| 2 | 11–13 × 8–10, 16–19 × 6–7 |
| 3 | 17–20 × 8–10 |
| 4 | 16–19 × 11–13, 23–26 × 8–10 |
| 6 | 17–20 × 16–19, 26–29 × 11–13 |
| 8 | 23–26 × 16–19, 35–38 × 11–13 |
| 9 | 27–29 × 17–20 |
| 12 | 35–38 × 17–20 |

| Clean lengths: sheets along a side | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Long edge | 10 | 19 | 29 | 38 | 48 | 57 | 67 | 76 |
| Short edge | 7 | 13 | 20 | 26 | 33 | 39 | 46 | 52 |

## Shape to the ask

When the DM says cramped, narrow, tight or sneaky, passages are usually one square (5 ft) wide, with a few two-square spots to pass, and rooms three to five squares across. For a chase through alleys or a maze, lanes usually bend, branch and dead-end, with blocks of different sizes and setbacks and straight runs of about six squares or less. A back door usually opens on a different side from the front, into a yard or a lane behind the building. Follow the DM's requested scale and routes.

For a round room, cavern or tower, give its outline a point about every square of its edge, 24 to 48 points in all, and set rooms off it round the curve, each turned to face the middle. Leave each door a straight stretch of wall at least its width.

## The edge

The drawing puts an inset border inside the map's outer square all round. Keep that square, the ring, for scenery: every door, connector, platform, object and callout sits inside it, so the playable area is two squares less each way. A boundary wall or fence may cross the ring to the map's edge to show it carries on; every other wall stays inside. Where the map allows, keep buildings and other structures about half a square in from the playable area's edge; the open ground between is still playable.

Let scenery run off the map: a forest, water, rock, road or river that reaches the playable area's edge continues to the map's edge, and the drawing ends it at the border. A cave's ring is rock, a field's is the field, a river's is water or bank.

Given a free choice, put tall things (a tower, a cliff, a great tree) north or west of what stands beside them, so they don't hide it from the south-east.

The drawing also sets a compass inside the border, on a quiet corner of the playable area: clear of captions, bridges, stairs, objects, walls, ledge edges, trails and roads (water, forest and rock are fine); it is left out if no corner is clear. Leave a quiet corner for it. The map's name is shown under the map in the editor, never on the map and never printed. The border, title and compass are the drawing's job, so draw none of them into the map; `set_map_frame` turns one off only when the DM asks.


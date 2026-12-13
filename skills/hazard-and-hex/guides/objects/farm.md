# Objects: farms and fields

Read when you need livestock, crops, hauling and water control beyond the shared object words.

These words draw, beside the shared words in `describe_capabilities` (`objectWords`); each has its usual width x depth x height in feet, its traversal and its opacity. Omit `widthFeet`, `depthFeet`, `heightFeet`, `rotationDegrees`, `support`, `traversal` and `opacity` to save the usual size, rotation 0, ground, traversal and opacity. Explicit values win. Use these exact words or sized forms; aliases and state words need their own size, traversal and opacity.

- difficult opaque: hay bale 4x2x2, round hay bale 5x5x4
- blocked see_through: scarecrow 6x2.5x6.5, pig 4.5x2.5x2.5, goat 5x2.5x2.5, dog 4.5x4x1.5, beehive 2.5x2.5x3, water trough 6x2.5x2.5, wheelbarrow 5x2.5x2.5, hen cage 5x5x4, beast cage 7.5x5x5
- blocked opaque: chicken coop 10x5x5, cow 8x3.5x5, horse 8.5x3.5x6, water gate 7x2.5x6, water wheel 15x5x12, wagon 10x5x6
- normal see_through: chickens 5x5x1.5
- difficult see_through: sheep 10x10x3

A `wagon` faces east at rotation 0 (90 south, 180 west, 270 north), its two shafts reaching out in front of its bed inside its own footprint. To hitch a horse, save a `horse` on its own between the shafts: turned 180 from the wagon, its centre 1.4 squares ahead of the wagon's centre for a 10 ft wagon (half a square more for each 5 ft longer). Only the bed blocks, so the save takes it there.

A `water wheel` stands on its edge in a mill race: save its whole footprint on the water, its long side along the mill's wall and as close to it as the water runs. It blocks movement and sight.

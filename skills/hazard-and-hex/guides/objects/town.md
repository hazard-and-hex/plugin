# Objects: towns and markets

Read when you need selling goods, street lighting, signs, carts and public water beyond the shared object words.

These words draw, beside the shared words in `describe_capabilities` (`objectWords`); each has its usual width x depth x height in feet, its traversal and its opacity. Omit `widthFeet`, `depthFeet`, `heightFeet`, `rotationDegrees`, `support`, `traversal` and `opacity` to save the usual size, rotation 0, ground, traversal and opacity. Explicit values win. Use these exact words or sized forms; aliases and state words need their own size, traversal and opacity.

- blocked opaque: market stall 10x6x8, wagon 10x5x6, notice board 6x2.5x6, chimney 3x3x5, bell 3x3x5, tarp 8x6x3
- blocked see_through: fountain 10x10x6, water trough 6x2.5x2.5, lamp post 2x2x10, signpost 5x5x7, wheelbarrow 5x2.5x2.5, forge 5x4x3.5, anvil 3.5x2x3
- normal see_through: awning 10x4x8
- difficult opaque: hay bale 4x2x2, round hay bale 5x5x4

A `wagon` faces east at rotation 0 (90 south, 180 west, 270 north), its two shafts reaching out in front of its bed inside its own footprint. To hitch a horse, save a `horse` on its own between the shafts: turned 180 from the wagon, its centre 1.4 squares ahead of the wagon's centre for a 10 ft wagon (half a square more for each 5 ft longer). Only the bed blocks, so the save takes it there.

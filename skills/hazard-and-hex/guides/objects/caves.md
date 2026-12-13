# Objects: caves and mines

Read when you need mining, tunnel supports, nests and rock formations beyond the shared object words.

These words draw, beside the shared words in `describe_capabilities` (`objectWords`); each has its usual width x depth x height in feet, its traversal and its opacity. Omit `widthFeet`, `depthFeet`, `heightFeet`, `rotationDegrees`, `support`, `traversal` and `opacity` to save the usual size, rotation 0, ground, traversal and opacity. Explicit values win. Use these exact words or sized forms; aliases and state words need their own size, traversal and opacity.

- blocked opaque: rock column 3x3x12, minecart 4x3x3.5, open jewel chest 2x1.5x1.5, strongbox 2x1.5x1.5
- normal see_through: mine track 20x5x0.05, timber supports 15x5x7, lever 3.5x3.5x3, bedroll 6x3x0.5
- difficult see_through: cocoon 5x5x2, eggs 3x3x1, straw nest 7.5x7.5x2, stones 5x5x0.5, treasure pile 5x3x1.5
- blocked see_through: forge 5x4x3.5, anvil 3.5x2x3, hen cage 5x5x4, beast cage 7.5x5x5
